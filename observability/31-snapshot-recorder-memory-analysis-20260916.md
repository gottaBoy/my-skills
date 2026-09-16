# snapshot_recorder 大数据内存写入与丢帧分析

分析日期：`2026-09-16`。

状态：`analysis/unverified`。源码分析已记录，现场根因与性能收益尚未验证。

配套文档：[优化实施方案](32-snapshot-recorder-optimization-plan-20260916.md)。

范围：当前工作区 `src/data_loop/snapshot_recorder`，重点是 `clip_from_record_all=false` 的 ring-buffer 模式。
分析期间工作区曾更新；下文依据重新读取后的 H.264 + MCAP + 文件级 Zstd 实现，核心节点最近一次提交为 `99ce7d40f`。
没有修改业务代码。没有车端运行数据，分析环境也没有 `ros2` 命令，因此这是一份源码分析，不是实测性能报告。

## 1. 结论

1. 当前的“ring buffer”是 `std::deque<BufferedMessage>`，不是预分配、固定字节容量的循环缓冲区。
2. 普通消息入队是逐条追加共享指针和元数据，不是追加整段 payload，不会因为 append 而反复复制全部历史数据。
3. 但 payload 的内存写入发生在更上游。按仓库配置的 ROS2 Jazzy + Fast DDS 路径，上游实现包含临时缓冲扩容、两次整条序列化消息的 memcpy；H.264 还会在回调中完整反序列化。
4. 最大的确定性阻塞风险是：事件导出全过程持有与收包共用的 `buffer_mutex_`，包括扫描、解析 schema、压缩、文件写入和批量释放。
5. 收包使用单线程 executor，订阅使用默认深度为 5 的 SensorDataQoS。一个回调等待上述锁，就可能让所有 Topic 的待处理消息在 DDS 中堆积和淘汰。
6. 不能仅凭另一个 `ros2 topic hz` 正常认定 recorder 已经收到所有数据；也不能仅凭 bag Hz 不稳认定 payload 真的缺失。必须区分源端、DDS 接收、回调、入队、窗口筛选、成功写出、回放统计。

## 2. 项目实际能力与当前模式

- 支持内存窗口事件录制，以及从滚动 record_all 文件裁剪两个模式。
- 支持规则触发、前后窗口、Topic 白名单/黑名单与 OTA 配置。
- 当前配置启用 ring-buffer 模式：`clip_from_record_all: false`。
- 当前默认窗口：前 10 秒、后 10 秒、H.264 关键帧额外预留 4 秒。
- 当前默认输出到 `/dev/shm/snapshot_recorder/events`。
- 事件输出后由后台 Python 进程处理上传，配置默认启用加密。
- 同一时间只允许一个事件录制；忙时新的触发会被拒绝，不会自动合并事件。

依据：[配置](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/config/snapshot_recorder.yaml:119)、[触发门控](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/src/snapshot_recorder_node.cpp:525)、[上传启动](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/src/upload_executor.cpp:18)。

README 中“Zero-Copy Input”和“触发后立即刷出历史、继续写未来”的描述不能直接代表当前实现。当前实现等待 post 窗口结束，随后集中导出；H.264 接收过程中存在完整反序列化。

## 3. 完整数据路径

```text
发布者 / DDS transport
    |
    v
DDS reader history：KeepLast(5), BestEffort
    |
    v
executor take serialized message
    | Fast DDS 上游路径：临时 FastBuffer + 两次整条 memcpy
    v
generic_callback(msg)
    | 获取回调执行时间
    | 获取 buffer_mutex_
    | H.264：完整反序列化，只读取 key_frame
    | 普通消息：保存 shared_ptr
    | deque.push_back(元数据)
    | 解锁
    | IDLE：再次加锁，pop_front 释放过期消息
    v
进程堆上的历史窗口
    |
    | trigger，停止正常过期清理，继续收 post 窗口
    v
后台线程等待到事件截止
    | 获取同一个 buffer_mutex_，直到整个导出函数结束
    | 扫描 H.264 关键帧
    | 逐条过滤、注册 schema/channel、writer.write
    | MCAP 不分 chunk
    | 文件级 Zstd(level=1)
    | 顺序写 data.mcap.tmp
    | pop_front 清掉 <= 事件结束时间的历史
    | 解锁
    v
writer.close + Zstd 收尾/flush + rename
    |
    v
后台上传 / 加密
```

注意：`writer.close()` 在 ring-buffer 锁之外，但绝大部分消息写出、压缩，以及历史释放都在锁内。

## 4. “append”到底追加了什么

### 4.1 当前不是大块字节拼接

[入队代码](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/src/snapshot_recorder_node.cpp:459)：

```cpp
std::lock_guard<std::mutex> lock(buffer_mutex_);
BufferedMessage bm;
bm.message = msg;
bm.topic_name = topic_name;
bm.type_name = type_name;
bm.received_time = now;
// H.264 路径还会执行完整反序列化。
ring_buffer_.push_back(std::move(bm));
```

- `bm.message = msg` 共享已有消息对象的所有权，不在这里复制整条 payload。
- `push_back(std::move(bm))` 追加一条描述符，不是把 payload 拼到一个不断增长的 byte vector。
- deque 不需要在每次追加时搬移历史 payload；这不是 O(历史总字节数) 的 append。
- 但是每条消息都会保存 Topic/type 字符串，可能产生字符串堆分配，还有 shared_ptr 引用计数更新和 deque 元数据分配。
- “队列里只有一个指针”不等于内存只占一个指针：它持有的整个 SerializedMessage 缓冲会一直存活到所有引用释放。
- 代码没有预分配 payload pool、固定字节 ring、字节上限、消息数上限或大消息拒绝策略。

[描述符定义](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/include/snapshot_recorder/snapshot_recorder_node.hpp:53)包含 shared_ptr、两个 string、Time、两个 bool。其实际 sizeof 依赖目标 ABI 和标准库，不能从源码宣称固定为某个字节数。

### 4.2 deque 自身的分配大小不是传感器写入大小

deque 是分段容器。以 GCC/libstdc++ 实现为例，默认段目标约 512 字节，元素较大时段里只能放少数元素；这是**描述符段**，不是“每次只缓存 512 字节传感器数据”。其他标准库可能使用不同策略。[U7]

偶尔扩展段或指针表会增加 allocator 开销，但不会搬移所有已经保存的 payload。
因此需要分别测量：

- `sizeof(BufferedMessage)` 与元数据分配；
- `SerializedMessage` 的 `buffer_length`，实际有效载荷长度；
- `buffer_capacity`，已分配载荷容量；
- DDS 自身和反序列化临时对象的额外内存。

## 5. 大数据真正的复制与分配

仓库 Docker 配置选择 Jazzy 和 `rmw_fastrtps_cpp`，但车端实际 RMW、版本、补丁仍需核验。

依据：[镜像](/Users/minyi/workspace/autodrive/aura/docker/aura_base/Dockerfile:7)、[运行环境](/Users/minyi/workspace/autodrive/aura/docker/docker_run.sh:234)。

### 5.1 回调之前就发生整条数据复制

核对上游 Jazzy 实现：

1. `GenericSubscription::create_serialized_message()` 创建一个初始容量为 0 的 SerializedMessage。[U1]
2. Fast DDS serialized-take 路径创建临时 `FastBuffer`。
3. `TypeSupport::deserialize()` 的 CDR_BUFFER 分支将 DDS payload memcpy 到临时 FastBuffer。[U2]
4. `_take_serialized_message()` 扩容 ROS serialized buffer，再从临时 FastBuffer memcpy 到它。[U3]
5. 然后才进入本项目的 generic_callback。

因此“generic_callback 内没有 memcpy”不能证明端到端没有复制。
这两次复制是对所核对上游实现的结论，不是对所有 RMW、所有 ROS2 版本或车端自定义实现的保证。

假设某消息序列化大小为 S，这段接收路径搬运的复制载荷约为 2S。
按逻辑读写量计算，是约 2S 读 + 2S 写；不能把这个数字直接当成实测 DRAM 流量，因为缓存、分配器和硬件实现会影响真实总线访问。

还需要满足单线程处理预算：`sum(f_i × t_take_and_callback_i) + 定时器/清理占用 < 1 秒/秒`。
这里的耗时应包含回调前的 take、复制与分配。即使平均值满足预算，关键帧突发和 p99/max 停顿仍可能超过浅队列的承受范围。

### 5.2 H.264 又增加一次全消息物化

[读取 key_frame](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/src/snapshot_recorder_node.cpp:43)创建临时 `H264Data` 并执行 `deserialize_message()`。

[H264Data.msg](/Users/minyi/workspace/autodrive/aura/src/messages/camera_msgs/msg/H264Data.msg:1)包含：

```text
Header header
uint8[] frame_data
bool key_frame
```

代码虽然只使用末尾的 bool，却构造了整个消息和帧数据数组。
这不是 H.264 视频解码，但仍有大数组的分配、填充和释放，而且发生在收包线程和 buffer_mutex_ 内。
多路相机、较大的关键帧、CPU 调度紧张时，这个额外成本需要优先测量。

### 5.3 SHM 不自动等于本链路零拷贝

仓库 Fast DDS XML 配置同时定义 SHM 和 UDP，historyMemoryPolicy 为 DYNAMIC。
transport 共享内存与“应用通过 loan 持有同一块 payload”不是同一个概念；上述 serialized-take 代码仍有复制。

XML 中的 SHM segment/transport buffer 大小也不是 snapshot_recorder 的 ring-buffer 容量。
依据：[Fast DDS 配置](/Users/minyi/workspace/autodrive/aura/boards/ros2/fastdds_profile.xml:14)。

## 6. 每次到底写多大

| 层次 | 当前粒度 | 大小如何确定 |
| --- | --- | --- |
| DDS -> ROS serialized message | 一条完整消息 | S = serialized.buffer_length |
| ring-buffer 入队 | 一条描述符 | sizeof(BufferedMessage) + 元数据分配；持有 S 对应容量 |
| H.264 关键帧检查 | 一条完整 H264Data | 帧数组等字段大小，不是只读取 1 byte |
| MCAP writer API | 一条 ROS 消息 | payload S，加 MCAP 记录元信息 |
| MCAP 逻辑记录 | 一个 Message record | S + 31 字节，不含首次 schema/channel 和文件级附加记录 |
| Zstd 输出 | 压缩器本轮产生的数据 | 0 到 output_buffer_.size()，不是固定 S |
| ofstream -> 内核 | 实际系统调用 | 由流缓冲和实现决定，需要 strace 实测 |
| 事件总导出 | 窗口内所有选中消息 | 约 B_selected × 窗口，另加关键帧预留 |

MCAP Message record 的 31 字节来自 opcode 1、record length 8、channel 2、sequence 4、logTime 8、publishTime 8。
上游 writer 分别向 sink 传入这些字段和 payload，**不能把一次 writer.write(msg) 当成一次 write(2)**。[U8]

### 6.1 当前没有配置 1 MiB/4 MiB 的 MCAP chunk

[writer 配置](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/src/snapshot_recorder_node.cpp:718)：

```cpp
writer_options.noChunking = true;
writer_options.compression = mcap::Compression::None;
```

这只关闭 MCAP 内部 chunk 和 chunk 压缩，外部 `ZstdSink` 仍压缩整个 MCAP 字节流。
当前 ring-buffer 分支直接调用 `mcap::McapWriter`，不是 rosbag2 recorder 的缓存写入路径。
因此不能指望修改 rosbag2 `--max-cache-size` 或存储插件的 chunk 配置自动改变这里的行为。

### 6.2 Zstd 缓冲与实际 write 大小

[ZstdSink](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/src/snapshot_recorder_node.cpp:61)：

- 输出缓冲容量为 `ZSTD_CStreamOutSize()`。
- 每次调用 `ZSTD_compressStream2(..., ZSTD_e_continue)`。
- 每轮将 `destination.pos` 字节交给 ofstream。
- 没有逐条消息强制 flush；结束时 `ZSTD_e_end` 和 `output_.flush()`。

以 Zstd v1.5.5 源码为例，建议输出缓冲是 131591 字节，约 128.5 KiB；这是**容量示例**，不是每次系统调用的固定长度。车端应打印实际 API 返回值。[U9]

MCAP metadata 的小段 sink 调用不一定造成小段 syscall，Zstd 与 ofstream 都影响聚合行为。
当前代码没有逐条 fsync，但最终性能仍需区分压缩 CPU、流处理调用成本和实际文件系统写入。

### 6.3 文件是不是 append

`std::ofstream(path, std::ios::binary | std::ios::trunc)` 表示新建/截断临时文件，再沿文件位置顺序写。

- 是“在新事件文件上连续写”的效果。
- 不是 `std::ios::app`/O_APPEND 地向已有历史文件续写。
- 不会每写一条就重写前面的文件。
- 最后 rename 为 data.mcap。
- 文件名虽然是 `.mcap`，当前内容却是文件级 Zstd 包装；分析工具需要先识别/解压，不能默认它是直接可读的原始 MCAP。

## 7. 内存容量如何计算

定义：

```text
B = sum(各 Topic 的实际平均 serialized bytes/message × Hz)
F = sum(各 Topic 的 Hz)
C = sum(仍被持有的 SerializedMessage.buffer_capacity)
```

当前正常保留时长是 `pre_trigger_duration_s + max(0, h264_preroll_s)`。
清理函数对所有 Topic 使用同一阈值，不只给 H.264 多保留 4 秒。

当前默认、订阅已经预热且触发及时到达时：

```text
常态 payload                  ≈ B × 14 秒
事件等待结束、开始导出前 payload ≈ B × 24 秒
描述符数量                    ≈ F × 相应秒数
```

这不是硬上限：启动/触发延迟、线程调度、配置变化和不同事件窗口都会改变峰值。
导出期间如果收包被锁阻塞，新增数据主要积压在 DDS，不应误算成持续稳定进入 deque。

| 总输入带宽 | 14 秒有效 payload | 24 秒有效 payload |
| --- | --- | --- |
| 50 MiB/s | 700 MiB | 1200 MiB |
| 100 MiB/s | 1400 MiB | 2400 MiB |
| 200 MiB/s | 2800 MiB | 4800 MiB |
| 500 MiB/s | 7000 MiB | 12000 MiB |

这些都是算例，不是车端实测数据，并且不含下面这些成本：

```text
进程 payload capacity 与有效 length 的差
+ Topic/type 字符串、deque 和 shared_ptr 对象
+ DDS history/transport 和接收临时缓冲
+ H.264 反序列化临时数组
+ MCAP/Zstd 工作内存
+ /dev/shm 中已有和正在生成的事件文件
+ 加密输出、上传缓冲、其他业务内存
```

Linux 的 `/dev/shm` 通常挂载 tmpfs；文件会占内存，并可能使用 swap，需用 findmnt 核实车端挂载。[U10]
因此“写内存文件系统”并不能消除内存压力，只是避免了普通块设备的部分 I/O 路径。
加密默认开启，可能同时存在原文件与 `.enc` 文件；上传配置为 50 MiB 分片、最多 4 个并发分片，相关内存也需要纳入预算，不能把 200 MiB 当作整个上传流程的严格上限。

另外，默认空 allowlist 表示允许所有非排除 Topic；只给某一条规则增加 allowlist，并不必然收窄全局订阅集合。
依据：[策略并集](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/src/recording_policy.cpp:158)。

## 8. 丢帧与 Hz 不稳的原因排序

### 8.1 首要结构性问题：导出持有收包锁

[锁从这里获取](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/src/snapshot_recorder_node.cpp:772)，直到函数末尾才释放。
这个范围涵盖所有历史扫描、schema 读取、逐条写出、压缩和历史删除。

事件有 W 字节，导出有效吞吐为 V，则：

```text
持锁时间 ≈ 扫描/过滤/schema 耗时 + W/V + 批量释放耗时
```

即使有效导出达到 1 GiB/s，2 GiB 窗口仍需约 2 秒，仅用于说明量级，不是当前硬件实测。
这与 5 条 DDS 队列能承受的停顿完全不是一个量级。

重点限制：导出在 post 窗口结束后开始，因此这个问题主要造成后续实时收包断档和下一个事件缺帧。
它不能单独解释“首次事件导出前，其已收集窗口内部就持续缺帧”。后者需要优先查接收路径、QoS、回调负载和统计口径。

### 8.2 单线程和深度 5 的组合放大任何停顿

[main.cpp](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/src/main.cpp:8)调用 `rclcpp::spin(node)`，官方实现使用 SingleThreadedExecutor。[U5]
[订阅](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/src/snapshot_recorder_node.cpp:413)采用 `SensorDataQoS()`，其默认是 KeepLast(5)、BestEffort、Volatile。[U4]

队列最初为空时，停顿容忍量级为：

```text
T_queue ≈ depth / topic_hz
```

| 单 Topic 频率 | 深度 5 对应的时间量级 |
| --- | --- |
| 10 Hz | 500 ms |
| 30 Hz | 167 ms |
| 100 Hz | 50 ms |
| 200 Hz | 25 ms |

这不是严格保证，实际还取决于已有积压、到达相位、DDS 资源限制和 transport 状态。
一个高频 Topic 的 generic_callback 等锁，其他 Topic、触发、配置和发现回调也不能在这个 executor 线程上继续运行。

仅把 executor 改成多线程也不够：默认互斥 callback group 不会自动并发执行；即使拆组，所有收包仍争用同一把长时间持有的锁。[U6]

### 8.3 没有触发也可能出现的持续瓶颈

- 序列化接收路径的整条 memcpy 与分配发生在回调之前。
- H.264 全消息反序列化发生在接收回调内。
- 每条消息的 Topic/type 字符串复制与消息对象生命周期产生额外分配/释放。
- IDLE 下每条消息先入队加锁，再清理加锁；过期消息析构也在锁内。
- 2 秒一次的 Topic 发现/订阅协调也在默认 executor 上执行。
- 总吞吐高、瞬时关键帧/点云尺寸大、内存接近容量、系统调度延迟高时，平均 CPU 不满也可能出现短时丢帧。

应同时看每秒字节数 B、每秒消息数 F 和瞬时最大消息，不能只看 Hz。
大消息主要增加复制和内存容量成本；大量小消息则可能主要受 executor、分配器、元数据和系统调用固定成本限制。

### 8.4 当前导出会破坏后续事件的历史

[导出后清理](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/src/snapshot_recorder_node.cpp:878)删除所有 `received_time <= event_end` 的历史，不只是“过期”历史。
紧接着再次触发时，新事件的 pre 窗口可能需要这些已经被删除的数据。
这是窗口保留语义造成的缺失，不是内存 append 慢。

### 8.5 时间戳抖动与实际缺帧必须分开

- `received_time` 是 generic_callback 开始执行时的 `this->now()`，不是硬件采样时刻，也不是 DDS 到达时刻。
- MCAP 的 logTime 和 publishTime 都被设置成这个值。
- MCAP sequence 被设置为 0，不能用它直接检查帧号连续性。
- 调度延迟后集中处理若干消息，可以形成不均匀的 MCAP 时间间隔，即使原始消息 header.stamp 仍很均匀。
- 当前线程读取 now 后还可能等待锁，因此这个时间也不等于真正完成入队的时间。
- H.264 会从合适的关键帧开始，可能多保留窗口之前的数据，或略过窗口开头不能独立解码的帧。
- 用单个 Topic 数量除以整个多 Topic bag 的总时长，可能因关键帧额外历史而低估频率。
- 事件边界按回调时间筛选，源端时间在窗口内但延迟处理到窗口外的消息可能不被选中。

依据：[入队时间](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/src/snapshot_recorder_node.cpp:459)、[MCAP 时间与 sequence](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/src/snapshot_recorder_node.cpp:856)、[关键帧起点](/Users/minyi/workspace/autodrive/aura/src/data_loop/snapshot_recorder/src/snapshot_recorder_node.cpp:799)。

### 8.6 与性能无关但需要排除的写出问题

- Schema 找不到或某条 writer.write 失败，只记录警告并继续，随后历史仍可能被删除。
- 允许录制的 H.264 Topic 找不到关键帧时，当前函数直接 return，可能导致整个事件没有消息，而不只是该相机缺帧。
- ZstdSink 检查 Zstd 返回值，但没有对每次 ofstream.write/flush 显式检查流状态；存储空间耗尽可能不能及时反映到 written_messages。
- 事件规则过滤、刚新建订阅尚未预热、pre_s 大于实际保留时长，也会使期望帧数与写出帧数不同。

## 9. 应该怎样改 append 与缓存架构

### P0：先去掉秒级临界区

建议原则：

```text
收包线程：
  take -> 最小化描述符构造 -> 短锁追加 -> 返回

事件线程：
  短锁取得不可变消息/分段引用 -> 解锁
  锁外筛选、schema、压缩、写文件、释放事件引用

缓存过期：
  按时间/字节预算移出已过期引用
  尽量在锁外批量释放大对象
```

短期可以在锁内复制所需 shared_ptr 描述符，payload 不做深拷贝。
但复制所有描述符仍是 O(N)，Topic/type 字符串也可能分配；大规模时应采用不可变分段或批次引用，使锁内工作接近 O(段数)。

不能简单把整个 ring_buffer swap 给 writer 后清空活动历史，否则虽然解除了 I/O 锁，下一事件需要的 pre 历史仍会丢失。
连续窗口保留和事件引用应分别管理；事件结束不应无条件删除仍在下一窗口保留范围内的数据。

### P1：减少持续接收路径的额外物化

- 使用经过校验的 CDR reader，在尊重长度、对齐、字节序与边界的前提下跳过 frame_data，只读取 key_frame，避免构造整个视频数组。
- 也可在事件工作线程中处理关键帧判定，但要保留足够原始历史并评估重复事件扫描成本。
- 不要直接硬编码 CDR 字节偏移，字段布局和变长 Header/数组会使这种实现脆弱。
- 将 Topic/type/schema 注册为稳定的共享元数据，ring descriptor 只保存 topic_id、时间和消息引用。
- schema 在订阅阶段或首次使用时缓存，避免每个事件每个 Topic 再次读取文件并解析。

### P1：引入字节预算，而不是只设置秒数

至少需要区分：

```text
active_ring_bytes
pinned_event_bytes
dds_budget_bytes
staging_file_budget_bytes
upload_budget_bytes
```

每个缓冲应同时有时间策略与字节上限。达到上限时必须有明确的降级行为和计数：拒绝新事件、缩短窗口、按优先级丢弃，或转入持续录盘模式。
“把预触发时间设成 10 秒”本身不能保证内存不会耗尽。
估算容量用 payload length，检查真实预算用 capacity、RSS 和系统 tmpfs/DDS 占用，避免漏算和重复计算。

### P2：是否换成真正的 byte ring / 内存池

| 方案 | 收益 | 代价与限制 |
| --- | --- | --- |
| 保留 shared_ptr 队列，缩短锁 | 改动较小、不增加 payload 拷贝 | 接收层分配和复制仍存在 |
| 预分配描述符 ring | 元数据容量可控、减少容器分配 | 不消除 payload 分配，需要正确管理被事件引用的槽位 |
| payload slab/pool，按大小分档 | 减少大块分配抖动、便于容量控制 | 必须接入接收分配路径才能充分获益 |
| 拷贝进自有 byte ring | 连续访问和内存上限更明确 | 若接收缓冲已存在，会新增一次 S 级 memcpy |
| loan/shared-memory ownership | 有机会减少 payload 复制 | 需中间件、消息类型和 rclcpp 路径共同支持，不是改 push_back 就能实现 |

变长大消息通常更适合固定大小分段池加描述符，而不是一个无限增长的 vector。
记录需要处理跨段、最大消息、wrap、未完成写入和事件引用生命周期；被导出引用的内存不能直接覆盖。

分段池尺寸应基于 S_p95/S_p99/S_max、目标批量字节和允许延迟实测选择，没有通用“固定 4 MiB 最优”。
如果一个消息大于普通段，应有多段或大对象路径；如果一条消息接近整个 ring 容量，则必须明确拒绝或降级。

如果需要攒批，应同时设置字节阈值与时间阈值，任一达到即提交，而不是一直等满大块。
例如 B=200 MiB/s、允许攒批延迟 5 ms，对应平均约 1 MiB 数据，只能作为测试起点；Topic 突发、单条大消息以及低流量时的超时提交都需要处理。
对已有 shared_ptr 的 ring，攒一批引用不应变成重新拷贝一批 payload。

### P2：QoS 和线程模型

- 队列深度预算可从 `ceil(topic_hz × 可接受最大停顿秒数) + burst margin` 开始。
- 例如希望 100 Hz Topic 容忍 0.5 秒暂停，仅基本排队就需要约 50 条，另加突发余量；如果每条 2 MiB，约 100 MiB/Topic 的 payload 排队预算就不可忽略。
- 增大深度不能修复长期消费速率低于生产速率，也不应拿它掩盖秒级导出锁。
- Reliability 必须匹配发布者；不能统一强设 reliable，否则 best-effort 发布者与 reliable 订阅者可能不兼容。
- MultiThreadedExecutor 必须配合 callback group 划分；修改并发模型时，还要检查订阅表、策略、参数和 ring 的线程安全。

### P2：文件写入批量化

先用 syscall tracing 确认小写是否真正落到内核；没有证据前，不要因为 MCAP 内部多次 handleWrite 就断定“小 write(2) 过多”。
如果确认文件路径固定成本明显，再对比 MCAP 原生 chunk 压缩与当前外层 Zstd 流，测试有限的块大小和延迟预算。
文件批量写入必须在锁外，不能为了凑一个大块而长时间阻塞订阅线程。

## 10. 车端验证方案

### 10.1 先核对运行的到底是不是这份实现

```bash
ros2 param get /snapshot_recorder clip_from_record_all
ros2 param get /snapshot_recorder output_root
ros2 param get /snapshot_recorder pre_trigger_duration_s
ros2 param get /snapshot_recorder h264_preroll_s
ros2 node info /snapshot_recorder
ros2 topic info -v /实际异常Topic
printenv RMW_IMPLEMENTATION
findmnt -T /dev/shm/snapshot_recorder/events
df -h /dev/shm
```

节点名字、路径应以现场实际部署为准。还需要检查二进制构建版本和 ROS/RMW 软件包版本。

### 10.2 必须新增的观测点

每个 Topic 用周期聚合输出，避免逐帧日志制造新瓶颈：

| 指标 | 用途 |
| --- | --- |
| received_count / enqueued_count | 回调到入队是否一致 |
| message_length p50/p95/p99/max | 真实每条写入大小 |
| message_capacity 与 retained_bytes | 真实保留容量 |
| callback_duration p99/max | 回调处理成本 |
| buffer_lock_wait p99/max | 是否被导出卡住 |
| prune_count / prune_duration | 是否在批量释放时停顿 |
| export_lock_hold / export_duration | 导出临界区实际长度 |
| selected/written/failed/filtered 每 Topic 计数 | 区分筛选与写出丢失 |
| 源端序号/时间戳/发布者标识 | 判断消息是否真正缺失 |
| RSS、tmpfs、可用内存、调度延迟 | 判断系统资源竞争 |

只在 generic_callback 入口打时间不能测到前面的 take/memcpy；这部分需要 profiler 或 ROS tracing。
可考虑把回调扩展为接收 `rclcpp::MessageInfo`，记录 publisher_gid、publication_sequence_number 和 DDS source/received timestamp；已核对的 Fast DDS 路径填充了这些字段。[U3]
序号应按发布者区分，发布者重启要重新建基线；其他 RMW 可能报告某些字段不受支持，时间比较也必须确认时钟一致。
DDS message_lost 事件可以作为辅助，但不要把它当成所有阶段消息丢失的唯一完整计数。

现有 metrics_exporter 主要是磁盘、上传和事件指标，不能证明收包完整性。

### 10.3 建议的分组测试

1. 相同 Topic 集合，无 trigger：测持续接收、分配、H.264 物化和清理。
2. 单次 trigger：对齐事件截止、导出持锁和每个 Topic 的 gap。
3. 多次相邻 trigger：验证前一事件清理是否破坏后一事件 pre 窗口。
4. 逐步增加大数据 Topic：分别记录 F、B、S_max，区分消息数瓶颈和字节数瓶颈。
5. 对照 H.264 Topic 订阅开/关：定位全消息反序列化成本，注意总输入负载也随之变化。
6. 优化为锁外导出后复测：确认长 gap 是否消失，再决定是否需要内存池和更深 DDS 队列。
7. 输入中带稳定源端序号，对比源端与选中窗口的最终 MCAP，而不是只比较回放 hz。

### 10.4 低侵入观察与短时性能采样

```bash
pidstat -u -r -w -t -p "$PID" 1
perf record -F 49 -g -p "$PID" -- sleep 15
timeout 5s strace -f -tt -T \
  -e trace=write,writev,pwrite64,fsync,fdatasync \
  -p "$PID" -o /tmp/snapshot-write.trace
```

这些命令是现场验证建议，本次未执行。需要相应系统工具和权限；perf/尤其 strace 会扰动实时负载，应在可控复现环境短时使用。
检查 memcpy、allocator、H.264 deserialize、ZSTD_compressStream2、futex 等热点，并结合具体调用栈和时间关联判断，不能只看函数名。

## 11. 最终判断

当前首要问题不是“deque append 会不会搬移整个历史 buffer”，答案是不会。
真正需要关注的是：

```text
回调前整条复制/分配
+ H.264 回调内完整反序列化
+ 单线程 executor
+ 深度 5 的 DDS history
+ 事件持锁扫描/压缩/写出/释放
+ 没有字节容量上限
+ 回调时间与采样时间混用
```

建议优先顺序：

1. 加入逐 Topic 计数、消息大小、锁等待/持有时间，确定缺失发生的阶段。
2. 导出移到锁外，保留下一事件所需历史，避免长临界区和破坏性清理。
3. 去掉 H.264 全 payload 反序列化和重复 schema/字符串工作。
4. 用真实 B/F/S_max 建立字节预算，再配置 DDS 深度和线程模型。
5. 根据 profiler 决定是否投入 payload pool、分段 byte ring 或更深的中间件零拷贝改造。

## 参考实现

外部来源用于核对依赖实现。Jazzy/main/master 分支可能继续变化，部署诊断应记录车端实际版本或 commit。

- [U1] rclcpp GenericSubscription：`https://raw.githubusercontent.com/ros2/rclcpp/jazzy/rclcpp/src/rclcpp/generic_subscription.cpp`
- [U2] Fast DDS TypeSupport：`https://raw.githubusercontent.com/ros2/rmw_fastrtps/jazzy/rmw_fastrtps_shared_cpp/src/TypeSupport_impl.cpp`
- [U3] Fast DDS serialized take：`https://raw.githubusercontent.com/ros2/rmw_fastrtps/jazzy/rmw_fastrtps_shared_cpp/src/rmw_take.cpp`
- [U4] SensorDataQoS：`https://docs.ros.org/en/jazzy/p/rclcpp/generated/classrclcpp_1_1SensorDataQoS.html`
- [U5] rclcpp spin 实现：`https://raw.githubusercontent.com/ros2/rclcpp/jazzy/rclcpp/src/rclcpp/executors.cpp`
- [U6] Callback groups：`https://raw.githubusercontent.com/ros2/ros2_documentation/jazzy/source/How-To-Guides/Using-callback-groups.rst`
- [U7] libstdc++ deque：`https://raw.githubusercontent.com/gcc-mirror/gcc/master/libstdc%2B%2B-v3/include/bits/stl_deque.h`
- [U8] MCAP writer：`https://raw.githubusercontent.com/foxglove/mcap/main/cpp/mcap/include/mcap/writer.inl`
- [U9] Zstd v1.5.5 streaming compressor：`https://raw.githubusercontent.com/facebook/zstd/v1.5.5/lib/compress/zstd_compress.c`
- [U10] Linux tmpfs：`https://docs.kernel.org/filesystems/tmpfs.html`
