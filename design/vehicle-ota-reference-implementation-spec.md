# 车辆 OTA 参考实施规格

日期：2026-12-26
依据：`design/vehicle-ota-ai-native-delivery-plan.md`、`design/passenger-car-ota-implementation-backlog.md`
目标：将现有 ZOTA 演进为可被开发、测试、审计和量产 Gate 直接使用的整车 OTA 实施规格

## 一、实施决策

### 1.1 保留现有平台边界

不新增第二套 OTA 云端，保留现有平台的职责边界：

```text
zota-repo
  版本目录、制品元数据、车型硬件、兼容矩阵、整车基线

zota-server/HawkBit
  车辆 Target、Distribution Set、DDI 分发、Rollout 和反馈通道

zota-agent
  车端 OTA Master、任务状态机、调度、下载、事务恢复和结果上报

UA / Adapter
  Linux A/B、DoIP/UDS、MCU/ECU、标定、配置和域控本地升级

Bootloader
  镜像验签、启动确认、A/B 槽位切换、Anti-Rollback 和底层回退
```

### 1.2 车端模块边界

`zota-agent` 不再由单一的 `part` Handler 隐式串行控制全部动作，建议拆成以下逻辑模块：

```text
Cloud Connector
  -> Task Normalizer
  -> Inventory Manager
  -> Policy Engine
  -> Plan Builder
  -> DAG Scheduler
  -> Resource Manager
  -> Download Manager
  -> Transaction Manager
  -> Adapter Runtime
  -> Activation Manager
  -> Health Manager
  -> Recovery Manager
  -> Event Reporter
```

模块可以先在同一进程内实现，但接口必须隔离，后续才能按 ECU、域控或安全边界拆分进程。

### 1.3 量产最小闭环

首个车型只要求打通以下链路：

```text
Release Bundle
  -> HawkBit Distribution Set
  -> OTA Master
  -> Linux Domain A/B
  -> DoIP Gateway
  -> 一个真实 MCU/ECU
  -> 启动确认和版本读回
  -> 断电恢复和失败救援
```

在该链路通过 Gate 之前，不扩展第二套云端、第二种任务真相或大量 ECU 类型。

## 二、逻辑架构

```mermaid
flowchart TB
    subgraph Supply[研发与供应链]
        CODE[源码与配置]
        BUILD[CI 构建/测试]
        SCAN[SBOM/CVE/许可证]
        SIGN[KMS/HSM 签名]
        CODE --> BUILD
        BUILD --> SCAN
        BUILD --> SIGN
    end

    subgraph Cloud[OTA 云端]
        REPO[zota-repo\n版本/兼容/基线]
        RELEASE[Release Builder\nManifest v2]
        CAMPAIGN[Campaign/Release Gate]
        HAWKBIT[HawkBit\nDDI/Target/Rollout]
        ARTIFACT[制品仓库/CDN]
        EVIDENCE[审计证据库]
        SIGN --> REPO
        SCAN --> EVIDENCE
        REPO --> RELEASE
        RELEASE --> CAMPAIGN
        ARTIFACT --> HAWKBIT
        CAMPAIGN --> HAWKBIT
    end

    subgraph Vehicle[车辆端]
        CONNECTOR[Cloud Connector]
        OTM[OTA Master]
        INV[Inventory/Baseline]
        POLICY[Policy/Pre-flight]
        PLAN[Plan Builder/DAG]
        TX[Transaction/Recovery]
        DOWNLOAD[Download/Verify]
        MODE[OTA Mode/Power]
        ACTIVATE[Activation/Health]
        UA[UA/Adapter Runtime]
        CONNECTOR <--> OTM
        OTM --> INV
        OTM --> POLICY
        OTM --> PLAN
        OTM --> TX
        OTM --> DOWNLOAD
        OTM --> MODE
        OTM --> ACTIVATE
        PLAN --> UA
        UA --> TX
    end

    subgraph ECU[执行对象]
        LINUX[Linux A/B]
        GATEWAY[DoIP Gateway]
        UDS[UDS]
        MCU[MCU/ECU]
        BOOT[Bootloader/Secure Boot]
        UA --> LINUX
        UA --> GATEWAY
        GATEWAY --> UDS
        UDS --> MCU
        LINUX --> BOOT
        MCU --> BOOT
    end

    HAWKBIT <--> CONNECTOR
    OTM --> EVIDENCE
```

## 三、核心数据契约

所有契约先以 JSON Schema/YAML Schema 固化，再生成 Java/C++/TypeScript 模型和契约测试。字段命名可以适配现有代码，但语义不可在不同模块中重新解释。

### 3.1 Manifest v2

以下是逻辑示例，不代表最终车型的所有字段：

```yaml
api_version: ota.manifest/v2
release_id: passenger-x-2027.01.001
vehicle:
  model: passenger-x
  hardware_profiles:
    - gateway-v3-adas-v2
  market: CN
  min_agent_version: 2.4.0
security:
  signing_key_id: ota-release-2027
  security_version: 42
  signature_ref: sha256:...
policy:
  criticality: vehicle
  require_user_consent: true
  require_parked: true
  allow_partial_success: false
  max_parallel: 2
  download_deadline: 2027-02-01T00:00:00Z
  install_deadline: 2027-02-10T00:00:00Z
components:
  - id: adas-linux
    type: linux_ab
    target: adas-domain
    version: 3.2.0
    artifact:
      uri: https://artifact.example/adas-3.2.0.squashfs
      sha256: sha256:...
      size: 123456789
      signature_ref: sha256:...
    criticality: safety_relevant
    dependencies: []
    activation_group: adas
    resources:
      - domain: adas
        mode: exclusive
      - bus: doip-1
        mode: exclusive
    rollback:
      strategy: bootloader_previous_slot
      max_attempts: 1
  - id: body-mcu
    type: mcu_uds
    target: body-controller
    version: 1.8.2
    artifact:
      uri: https://artifact.example/body-1.8.2.bin
      sha256: sha256:...
      size: 456789
      signature_ref: sha256:...
    criticality: vehicle_critical
    dependencies:
      - component: adas-linux
        condition: installed
    activation_group: body
    resources:
      - bus: can-body
        mode: exclusive
    rollback:
      strategy: ecu_native
      max_attempts: 1
```

Manifest 必须满足：

| 规则 | 要求 |
| --- | --- |
| 唯一性 | `release_id`、组件 `id`、版本和制品 hash 组合唯一 |
| 完整性 | Manifest 本体、组件清单和制品引用都在签名覆盖范围内 |
| 兼容性 | 车型、硬件、Agent 版本、安全版本和 ECU 能力可验证 |
| 可执行性 | 依赖、资源、激活组、超时和失败策略明确 |
| 可恢复性 | 每个组件都有回滚、重试或人工接管策略 |
| 可审计性 | 能追溯到构建、SBOM、签名、审批和测试证据 |

### 3.2 Vehicle Inventory

```yaml
vin: LXXXXXXXXXXXXXXX
vehicle_model: passenger-x
hardware_profile: gateway-v3-adas-v2
agent:
  version: 2.4.0
  capabilities: [linux_ab, doip, uds, mcu_udp]
components:
  - id: adas-linux
    ecu_address: 0x1001
    hardware_version: adas-v2
    software_version: 3.1.5
    bootloader_version: 1.2.0
    security_version: 41
    active_slot: A
    health: healthy
  - id: body-mcu
    ecu_address: 0x720
    hardware_version: body-v4
    software_version: 1.8.0
    bootloader_version: 2.0.1
    security_version: 12
    active_slot: native
    health: healthy
signals:
  source: vehicle-signal-adapter-v1
  observed_at: 2026-12-26T12:00:00Z
  validity_ms: 1000
  gear: P
  vehicle_speed_kph: 0
  battery_soc: 78
  charging: false
  network: online
```

Inventory 不是一次性静态文件。每个字段必须记录来源、采集时间、有效期、校验方式和异常默认值。

### 3.3 统一事件

```json
{
  "event_id": "evt-uuid",
  "event_type": "component.health_checked",
  "schema_version": 1,
  "occurred_at": "2026-12-26T12:00:00Z",
  "vin": "LXXXXXXXXXXXXXXX",
  "task_id": "task-uuid",
  "release_id": "passenger-x-2027.01.001",
  "component_id": "adas-linux",
  "phase": "health_check",
  "state": "success",
  "current_version": "3.2.0",
  "target_version": "3.2.0",
  "error": null,
  "attempt": 1,
  "evidence_ref": "evidence://task-uuid/health.json"
}
```

事件要求：

- `event_id` 全局唯一，重复上报幂等；
- `task_id + component_id + phase + generation` 可定位一次执行；
- 事件不可覆盖，只能追加更正事件；
- 错误必须包含统一错误码、原始错误、阶段和恢复动作；
- 事件产生和上报时间分离，离线时必须保留原始发生时间。

### 3.4 统一错误对象

```json
{
  "code": "OTA-UDS-0x72-VERIFY_FAILED",
  "category": "verification",
  "retryable": false,
  "severity": "critical",
  "source": "ecu-adapter",
  "raw_code": "0x72",
  "message_key": "uds.verify_failed",
  "recovery_action": "manual_intervention",
  "context": {
    "ecu": "body-controller",
    "phase": "installing",
    "attempt": 1
  }
}
```

禁止只上报自由文本。自由文本可以放在日志中，状态机、云端、HMI 和售后必须使用稳定错误码。

## 四、车端状态机

### 4.1 主任务状态

```text
Idle
  -> Inventorying
  -> Validating
  -> WaitingForSchedule
  -> WaitingForConditions
  -> Downloading
  -> Verifying
  -> ReadyToInstall
  -> Installing
  -> Activating
  -> HealthChecking
  -> Success
```

异常分支：

```text
任何可暂停阶段 -> Paused
可重试错误 -> RetryScheduled
不可恢复的组件错误 -> Recovery
恢复失败或关键 ECU 不一致 -> ManualIntervention
用户取消/任务过期 -> Cancelled
允许部分成功的非关键组件失败 -> PartiallySucceeded
```

### 4.2 状态迁移规则

| 当前状态 | 事件 | 下一状态 | 关键动作 |
| --- | --- | --- | --- |
| `Idle` | 收到任务 | `Inventorying` | 创建任务事务和 generation |
| `Inventorying` | 清单完成 | `Validating` | 读取车型、硬件、ECU 和安全版本 |
| `Validating` | 不兼容 | `Cancelled` | 上报不可执行原因，不下载制品 |
| `Validating` | 可兼容 | `WaitingForSchedule` | 保存计划快照和策略版本 |
| `WaitingForSchedule` | 到达窗口 | `WaitingForConditions` | 检查用户/车队授权 |
| `WaitingForConditions` | 条件不满足 | `WaitingForConditions` | 保留任务和制品，带退避重试 |
| `WaitingForConditions` | 条件满足 | `Downloading` | 锁定任务和下载资源 |
| `Downloading` | 完成 | `Verifying` | 校验大小、hash、签名和安全版本 |
| `Verifying` | 校验成功 | `ReadyToInstall` | 固化可安装快照 |
| `ReadyToInstall` | 进入安装 | `Installing` | 进入 OTA 模式，申请资源锁 |
| `Installing` | 所有组件完成 | `Activating` | 按激活组安排重启和切槽 |
| `Activating` | 重启完成 | `HealthChecking` | 检查启动、进程、信号和版本 |
| `HealthChecking` | 全部通过 | `Success` | 提交新整车基线并上报 |
| `Installing` | 可恢复失败 | `Recovery` | 执行重试、回滚或救援策略 |
| `Recovery` | 失败 | `ManualIntervention` | 冻结任务和关键写操作 |
| 任意可暂停状态 | 断网/窗口关闭 | `Paused` | 保存事务，不丢失已完成阶段 |

### 4.3 状态机不变量

以下规则必须在代码、契约测试和日志审计中同时成立：

1. 未通过签名、兼容性和前置条件检查，不得进入 `Installing`；
2. 未持久化阶段快照，不得执行不可逆动作；
3. 未完成启动和健康检查，不得提交目标版本和整车基线；
4. `Success` 只能由 `HealthChecking` 产生，不能由下载器或 UDS 传输层直接产生；
5. 关键 ECU 进入 `ManualIntervention` 后，不得自动覆盖其状态；
6. 任务重启、重复 DDI 和重复事件不得产生第二次不可幂等的刷写动作。

## 五、Master-UA-Adapter 接口

以下为逻辑接口，实际可以映射到 Unix Domain Socket、gRPC、DDS 或现有 IPC。接口必须包含 `request_id`、`task_id`、`component_id`、`generation` 和 `deadline`。

### 5.1 生命周期接口

```text
inventory(request) -> inventory(response)
prepare(request) -> prepare(response)
download(request) -> progress stream
verify(request) -> verify(response)
install(request) -> progress stream
activate(request) -> activate(response)
health_check(request) -> health(response)
recover(request) -> recover(response)
cancel(request) -> cancel(response)
```

### 5.2 Adapter 请求要求

```json
{
  "request_id": "req-uuid",
  "task_id": "task-uuid",
  "component_id": "body-mcu",
  "generation": 3,
  "deadline": "2027-01-02T01:00:00Z",
  "desired_version": "1.8.2",
  "artifact_ref": "artifact://sha256:...",
  "policy_ref": "policy://release-id",
  "resume_token": "opaque-token"
}
```

### 5.3 接口语义

| 要求 | 规则 |
| --- | --- |
| 幂等 | 相同 `task_id/component_id/generation` 重复请求返回同一执行事实 |
| 超时 | 每个阶段有独立 deadline，不能无限等待 |
| 进度 | 进度是观测信息，不作为成功事实 |
| 成功 | 必须包含校验、启动/复位和版本确认结果 |
| 失败 | 必须返回统一错误对象、原始码、重试建议和恢复动作 |
| 重启 | UA 或 Adapter 重启后通过事务和实际版本恢复，不重新猜测状态 |
| 版本 | 接口有 schema version，旧客户端不能静默解释新字段 |
| 权限 | 安装、激活、恢复分别校验权限和 OTA 模式 |

## 六、调度和恢复实现

### 6.1 计划生成

计划生成必须在安装前完成，不允许边执行边临时决定依赖：

```text
读取 Manifest
  -> 校验车型/硬件/版本/安全等级
  -> 过滤当前已满足组件
  -> 展开依赖和激活组
  -> 检测循环依赖
  -> 分配总线/带宽/磁盘/域控资源
  -> 计算并发层级
  -> 生成 immutable Plan Snapshot
```

计划快照至少包含：

```text
plan_id
manifest_hash
inventory_hash
policy_hash
nodes
edges
resource_locks
activation_groups
failure_policy
created_at
```

车辆清单、Manifest 或策略发生变化时，不能覆盖旧计划，必须创建新的 `generation` 并重新评估。

### 6.2 资源锁

资源锁至少覆盖：

- CAN/FlexRay/DoIP 通道；
- Gateway 诊断会话；
- 域控重启和电源状态；
- 下载带宽和磁盘空间；
- 同一 ECU 的读写权限；
- OTA 模式下被静默的业务进程。

锁要求租约、持有者、过期时间、恢复策略和审计记录。进程崩溃后不能遗留永久锁，也不能在不确认原执行状态时直接抢占。

### 6.3 失败传播

| 组件类型 | 失败默认策略 | 是否允许后继执行 |
| --- | --- | --- |
| 安全相关/关键驾驶 ECU | 停止、回滚或人工接管 | 不允许 |
| Gateway | 停止整车任务，进入恢复 | 不允许 |
| 非关键配置 | 记录局部失败，按策略继续 | 由依赖决定 |
| 标定包 | 校验失败则停止对应功能组 | 由车型策略决定 |
| 可独立升级的座舱应用 | 可部分成功 | 允许不相关分支继续 |

“允许部分成功”必须来自已签名的车型策略，不能由 Agent 在运行时自行放宽。

### 6.4 事务持久化

建议的事务记录：

```json
{
  "task_id": "task-uuid",
  "generation": 3,
  "plan_id": "plan-uuid",
  "phase": "installing",
  "component_id": "adas-linux",
  "current_version": "3.1.5",
  "target_version": "3.2.0",
  "active_slot": "A",
  "target_slot": "B",
  "download_offset": 123456,
  "attempt_count": 1,
  "last_error": null,
  "recovery_action": "none",
  "updated_at": "2026-12-26T12:00:00Z"
}
```

持久化提交顺序：

```text
写临时文件
  -> 写完整内容
  -> 校验 checksum
  -> fsync/fdatasync
  -> rename 到正式文件
  -> fsync 父目录
  -> 更新内存引用
```

开机恢复顺序：

```text
读取最新合法事务
  -> 扫描临时文件和槽位
  -> 读取实际软件/Boot 状态
  -> 对账事务与实际版本
  -> 判断继续、回滚、重试、暂停或人工接管
  -> 写入恢复决策和证据
```

禁止根据单个损坏文件或单个日志文本直接判定“升级成功”。至少需要事务、Bootloader、应用健康和版本清单中的两个独立事实源，关键 ECU 还需要 Bootloader/诊断确认。

## 七、安全和标准实施映射

| 工程控制 | 技术实现 | 标准/证据 |
| --- | --- | --- |
| 目标车辆限制 | 车型/硬件/ECU 能力/版本兼容矩阵 | ISO 24089、R156 更新适用性 |
| 制品完整性 | hash、签名、Manifest 签名覆盖范围 | R155、21434、供应链证据 |
| 启动信任 | Secure Boot、A/B、启动确认 | 21434、车型安全方案 |
| 防降级 | 安全版本计数器、Anti-Rollback | R155、21434、Bootloader 证据 |
| 诊断安全 | UDS SecurityAccess、DoIP 路由和会话控制 | ISO 14229、ISO 13400 |
| 车辆安全状态 | 前置条件、OTA 模式、进程静默、安全下电 | ISO 26262 影响分析 |
| 更新过程 | 计划、测试、审批、发布、记录和事件 | R156、ISO 24089、SUMS |
| 事件处理 | 失败分类、恢复、救援、审计和复盘 | R155 CSMS、R156 |
| 供应链 | SBOM、CVE、许可证、密钥和构建证明 | 21434、ISO 24089 |

### 7.1 签名边界

建议至少分离：

```text
Root of Trust Key
  -> Release Metadata Key
      -> Manifest/Release Bundle Key
          -> Artifact Signing Key
```

车端只信任受控根证书，业务 Agent 不持有生产私钥。签名服务返回签名证据和 key id，Release 记录中保存签名输入 hash、时间、操作者、审批和工具版本。

### 7.2 AI 安全边界

AI 可以生成测试和静态分析报告，但以下动作必须具有人类二次确认：

- 修改安全版本或 Anti-Rollback 参数；
- 修改关键 ECU 的 `criticality` 和 `allow_partial_success`；
- 变更签名覆盖范围或信任根；
- 关闭灰度暂停门禁；
- 让任务从 `ManualIntervention` 回到自动执行；
- 修改车辆实际版本、整车基线或救援结果。

## 八、云端和车端实施顺序

### 8.1 云端

```text
1. 在 zota-repo 增加 VehicleInventory、Baseline、Compatibility 和 Manifest v2
2. 增加 Release Builder，把制品列表转换为签名的 Release Bundle
3. 映射到 HawkBit Distribution Set，建立唯一 task_id/release_id
4. 增加 VIN 级状态、组件阶段、错误和证据查询
5. 增加 Campaign、健康门禁、暂停和恢复
6. 增加审计证据、SBOM、签名和发布审批关联
```

### 8.2 车端

```text
1. 为现有 Agent 增加状态、事务和事件模型
2. 把现有 part handler 包装为 Adapter，不立即重写所有执行逻辑
3. 先实现模拟 Adapter 和虚拟 ECU
4. 实现 Plan Builder、DAG Scheduler 和资源锁
5. 接入 Linux A/B 和真实 Bootloader
6. 接入 DoIP/UDS 和一个真实 MCU/ECU
7. 接入车辆信号、OTA 模式和安全下电
8. 完成启动恢复、版本对账、HIL 和实车先导
```

### 8.3 迁移策略

不建议一次性重写现有 Agent。建议使用兼容层：

```text
Legacy Part Handler
  -> Adapter Facade
      -> 新 OTM Scheduler / Transaction Manager
```

迁移顺序：

1. 先给现有 Docker、archive、配置和 AURIX handler 增加统一 Adapter 接口；
2. 保留原 handler 的实际执行逻辑，用新事务和事件包装；
3. 通过模拟器验证新状态机和旧执行器的组合；
4. 再替换 Linux A/B、DoIP/UDS 和 MCU 的真实执行器；
5. 最后移除只支持旧 `part` 的编排逻辑。

## 九、CI/CD 和质量门禁

### 9.1 Pull Request 门禁

```text
Schema/接口兼容检查
  -> 编译和静态检查
  -> SAST/SCA/许可证扫描
  -> 单元测试
  -> 契约测试
  -> 模拟 ECU 集成测试
  -> AI 生成变更检测和人工评审
```

禁止以下 PR 直接合并：

- 修改 Manifest、状态机、签名、Bootloader 或安全版本但没有架构/安全评审；
- 只有 AI 生成说明，没有测试证据；
- 变更错误码却没有云端/HMI/售后兼容测试；
- 变更 Adapter 接口却没有版本协商和旧客户端测试。

### 9.2 Release Candidate 门禁

```text
构建可重复性
  -> SBOM/CVE/许可证
  -> 制品 hash 和签名
  -> Manifest 兼容性
  -> 版本/回滚策略
  -> HIL 关键用例
  -> 断电/断网/验签失败矩阵
  -> 指标阈值
  -> 人工 Release Review
```

### 9.3 Production 发布门禁

- Release Bundle、制品、签名、审批和测试证据完整；
- 目标车辆集合经过车型/硬件/版本/能力过滤；
- 灰度批次有暂停阈值和人工联系人；
- 关键 ECU 失败、救援和售后工单路径已演练；
- 未关闭的 P0 安全、恢复、一致性问题为零；
- 发布委员会对残余风险和放量范围签字。

## 十、故障注入矩阵

### 10.1 车端故障

| 故障点 | 期望结果 | 证据 |
| --- | --- | --- |
| 下载中断网 | 保留偏移，退避后续传 | 事务、日志、云端事件 |
| 下载中磁盘满 | 停止写入，释放临时文件或进入恢复 | 磁盘指标、错误码、恢复状态 |
| hash 不匹配 | 拒绝安装，删除不可信制品 | 验签日志、错误码 |
| 签名无效 | 不进入安装 | 安全事件和审计记录 |
| 条件不满足 | 保持等待，任务不丢失 | 车辆状态和任务状态 |
| OTA 模式进入失败 | 不执行刷写，恢复业务 | 进程状态和 HMI/车队事件 |
| 安装阶段进程重启 | 读取事务并恢复，不重复刷写 | 恢复决策 |
| A/B 写盘中断 | 保留旧槽位可启动 | Bootloader 状态、启动日志 |
| 切槽后首次启动失败 | 回到旧槽位或进入救援 | Bootloader 和健康检查 |
| UDS 负响应 | 按错误码重试或恢复 | 原始 NRC、统一错误码 |
| 总线断连 | 释放/恢复诊断会话，不误报成功 | DoIP/UDS 事件 |
| ECU 版本读回不符 | 不提交组件成功 | Inventory 和版本读回 |

### 10.2 云端故障

| 故障点 | 期望结果 |
| --- | --- |
| HawkBit 重复下发 | 车端幂等，不重复刷写 |
| 反馈重复或乱序 | 事件按 event_id/generation 去重和排序 |
| Campaign 服务重启 | 批次和门禁状态从持久化恢复 |
| 数据库只读或短暂不可用 | 不丢已签名 Release 和车辆事实，恢复后继续 |
| 指标超过暂停阈值 | 自动停止新车进入批次，保留在途任务策略 |
| 版本漂移 | 标记异常，不自动篡改实际版本 |
| 错误码未知 | 进入兼容兜底，保留原始错误，不伪造成功 |

### 10.3 商用车/乘用车特有故障

| 场景 | 乘用车预期 | 商用车预期 |
| --- | --- | --- |
| 用户/司机拒绝 | 保留任务，等待下一窗口 | 保留车队策略，不能影响运输任务 |
| 长时间离线 | 到期前继续，过期需重新授权 | 支持车队窗口和场站补偿 |
| 车辆开始行驶 | 停止安装或保持安全状态 | 不影响当前运输任务，延迟到维保窗口 |
| 非关键 ECU 失败 | 按用户提示和售后策略处理 | 允许局部失败，但创建车队工单 |
| 关键 ECU 失败 | 进入安全限制/救援 | 必须有安全降级和运营处置策略 |

## 十一、首个 10 个工作日执行清单

这是项目启动后可以直接分派的最小清单：

| 时间 | 任务 | 主责 | 输出 | 完成标准 |
| --- | --- | --- | --- | --- |
| D1 | 确认车型、市场、乘用/商用属性和首期 ECU | PM/车型架构 | Scope v1 | 所有参与方签字 |
| D1-D2 | 生成标准适用性矩阵 | SUMS/安全 | Standard Matrix | 标准、条款、证据和负责人有对应关系 |
| D2-D3 | 盘点现有 zota-repo/HawkBit/Agent/Handler | 架构/OTM | Capability Gap | 每项已有能力有代码/文档证据或标记待验证 |
| D3-D4 | 冻结 Inventory/Baseline/Manifest v2 草案 | 架构/云端 | Schema v0 | 通过 schema lint 和示例校验 |
| D4-D5 | 冻结状态、错误码和事件草案 | OTM/云端/QA | State/Event v0 | 状态迁移和终态没有歧义 |
| D5-D6 | 输出 Master-UA-Adapter 接口和 Mock | OTM/UA/诊断 | API v0、Mock | 可在本机运行契约测试 |
| D6-D7 | 准备虚拟 ECU 和故障脚本 | QA/HIL/诊断 | Simulator v0 | 能模拟成功、超时、NRC、断连和版本不符 |
| D7-D8 | 输出安全/功能安全影响初稿 | 安全/功能安全 | TARA/Safety Impact v0 | 关键 ECU、风险和安全状态有人确认 |
| D8-D9 | 选定首条真实 Linux/DoIP/MCU 链路 | BSP/诊断/车型 | Bench Plan | 设备、接口、镜像和窗口已确认 |
| D9-D10 | 完成 Sprint 1 评审 | PM/架构/QA | Decision Log、Backlog v1 | P0 任务可进入开发，未决项有责任人和截止时间 |

## 十二、实施完成定义

一个 P0 任务只有同时满足以下条件才可以标记为 `Done`：

```text
需求/标准引用明确
  -> 设计和接口有人批准
  -> AI 输出已记录（如使用）
  -> 代码/配置已合并
  -> 单测/契约/集成测试通过
  -> 关联故障场景有预期结果
  -> 台架或实车证据已归档
  -> 监控、错误码和恢复动作已验证
  -> 责任人和评审人具名
```

下列状态不能标记为完成：

- “代码已经生成，但还没有硬件验证”；
- “日志看起来成功，但没有版本读回”；
- “人工改数据库后任务显示成功”；
- “测试失败可以让售后处理”；
- “AI Agent 给出结论，但没有人签字”；
- “只验证正常路径，没有断电、断网和安全失败”。

## 十三、下一步落地顺序

```text
第一步：用本文第十一节完成 10 个工作日启动清单
第二步：完成 Inventory/Baseline/Manifest/State/Event 契约
第三步：用 Adapter Facade 包装现有 part handler
第四步：用虚拟 ECU 跑通 OTM/DAG/事务/事件闭环
第五步：接入一个真实 Linux A/B、DoIP Gateway 和 MCU
第六步：完成断电、验签、启动失败和版本漂移验证
第七步：通过 HIL 和内部实车 Gate
第八步：按乘用车或商用车策略进入受控先导
```

最终标准不是“系统能下载软件”，而是：

```text
目标可证明、过程可控制、结果可确认、失败可恢复、责任可追溯。
```
