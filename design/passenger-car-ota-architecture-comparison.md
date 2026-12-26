# 乘用车 OTA 架构对比与缺口清单

日期：2026-12-26
范围：当前 ZOTA 平台与乘用车整车 OTA 目标架构
参考项目：`zota-repo`、`zota-server/HawkBit`、`aura-ota-agent`、`zota-cli`

## 一、结论先行

当前 ZOTA 已经具备较强的智驾域软件 OTA、Docker/配置/标定分发、AURIX MCU UDP 刷写、车辆库存、兼容性管理、远程诊断和监控审计基础。

当前系统更接近：

```text
智驾域软件 OTA / 车端制品执行平台
```

乘用车整车 OTA 还需要补齐：

```text
整车 OTM 编排
+ 真实车辆状态
+ DoIP/UDS ECU 刷写
+ Linux A/B
+ 断电恢复
+ 安全启动
+ 灰度运营
+ 法规审计闭环
```

推荐保留现有：

```text
zota-repo + zota-server/HawkBit + zota-agent
```

不再新增第二套 OTA 云端，重点将 `zota-agent` 从“制品执行器”演进为“整车 OTA Master”，并通过 UA、DoIP/UDS 和 ECU Adapter 连接各域控与 ECU。

## 二、架构对比

| 维度 | 当前 ZOTA | 乘用车目标方案 | 主要差距 |
| --- | --- | --- | --- |
| 云端角色 | zota-repo 管版本，HawkBit 管分发 | 增加整车 Release、Campaign 和灰度门禁 | Campaign 与健康门禁需增强 |
| 车端角色 | Agent 按 `part` 执行升级 | Agent 作为整车 OTM，统一编排 ECU | 缺少整车级 OTM |
| 升级对象 | Docker、archive、标定、systemd、AURIX | Linux 域控、MCU、网关、传感器、配置和标定 | DoIP/UDS/A-B 不完整 |
| 发布描述 | Manifest + Software Module | Manifest v2，包含依赖、关键等级、激活组、回滚策略 | 缺少完整整车语义 |
| 版本管理 | 车辆库存和兼容矩阵 | VIN、硬件、ECU 版本、能力和整车基线 | ECU 级版本采集需加强 |
| 调度 | 多模块顺序执行 | DAG、总线资源锁、最大并发和激活屏障 | 依赖调度不完整 |
| 前置条件 | 基础 Pre-flight | P 挡、车速、电量、温度、充电、HMI 确认和 OTA 模式 | 真实车辆信号接入不足 |
| 回滚 | Docker/文件类局部回滚 | A/B、Bootloader、MCU Bank、整车救援 | 跨类型事务恢复不统一 |
| 安全 | mTLS、SHA、Cosign、PKCS#7 | Secure Boot、签名、反回滚和密钥轮换 | 信任链未完全闭环 |
| 灰度 | HawkBit Rollout | 1%/5%/25%/100% 自动推进和暂停 | 缺少健康指标门禁 |
| 可观测性 | Metrics、日志、审计 | VIN 级阶段、错误码、版本漂移和救援闭环 | 需要统一 OTA 事件模型 |
| 量产验证 | 单测、Lab、部分 E2E | HIL、断电、断网、刷写失败、启动失败和规模压测 | 实车验证仍是主要缺口 |

## 三、目标架构

```mermaid
flowchart TB
    subgraph Build["研发与发布"]
        SCM["Git / 源码"]
        CI["CI/CD 构建与测试"]
        SIGN["KMS/HSM 签名"]
        SBOM["SBOM / CVE / 合规扫描"]
        SCM --> CI
        CI --> SIGN
        CI --> SBOM
    end

    subgraph Cloud["云端 OTA 平台"]
        REPO["zota-repo\n版本目录 / 硬件 / 兼容矩阵"]
        RELEASE["Release Bundle\n整车发布包 / 基线 / 依赖"]
        CAMPAIGN["Campaign Manager\n审批 / 灰度 / 暂停 / 回滚"]
        HAWKBIT["zota-server / HawkBit\nDDI / MGMT / Target / DS / Rollout"]
        ARTIFACT["Harbor / TOS / CDN\n镜像 / 固件 / 标定 / 配置"]
        IAM["IAM / RBAC / 审计"]
        OBS["Metrics / Logs / Trace"]
    end

    subgraph Vehicle["车辆端"]
        OTM["zota-agent / Vehicle OTM\n云端连接与整车编排"]
        INVENTORY["车辆版本与硬件清单"]
        PRE["车辆状态与前置条件\nP挡 / 车速 / 电量 / 温度 / 网络"]
        CONSENT["HMI / 用户确认 / 预约升级"]
        PLAN["依赖分析与升级计划\nDAG / 并发 / 资源锁"]
        STORE["事务持久化\n断电恢复 / 幂等 / 审计"]
        DOWNLOAD["下载器\n断点续传 / 分片 / Hash"]
        MODE["OTA 模式\n进程静默 / 电源 / 重启"]
        HEALTH["激活与健康检查"]
        RECOVERY["回滚 / 救援 / 人工接管"]

        UA1["智驾域 UA"]
        UA2["座舱域 UA"]
        GATEWAY["DoIP Gateway"]
        UDS["UDS / DoIP / CAN"]
        MCU["MCU / Switch / ECU"]
        AB["Linux A/B 分区"]
        BL["Bootloader / Secure Boot"]
    end

    SCM --> CI
    SIGN --> REPO
    SBOM --> REPO
    CI --> ARTIFACT
    REPO --> RELEASE
    RELEASE --> CAMPAIGN
    CAMPAIGN --> HAWKBIT
    ARTIFACT --> HAWKBIT
    IAM --> REPO
    IAM --> CAMPAIGN
    HAWKBIT <-->|"DDI Poll / Feedback"| OTM

    OTM --> INVENTORY
    OTM --> PRE
    OTM --> CONSENT
    OTM --> PLAN
    OTM --> STORE
    OTM --> DOWNLOAD
    OTM --> MODE
    OTM --> HEALTH
    OTM --> RECOVERY

    PLAN --> UA1
    PLAN --> UA2
    PLAN --> GATEWAY
    UA1 --> AB
    UA2 --> AB
    GATEWAY --> UDS
    UDS --> MCU
    MCU --> BL
    AB --> BL
    OTM --> OBS
    CAMPAIGN --> OBS
```

## 四、端到端落地流程

### 1. 构建与发布

```text
代码提交
  -> 编译
  -> 单元测试
  -> 集成测试
  -> 生成镜像/固件/标定包
  -> SBOM 与漏洞扫描
  -> KMS/HSM 签名
  -> 上传 Harbor/TOS
  -> 注册 zota-repo
```

每个制品至少包含：

```text
module
version
artifact_url
sha256
signature
hardware_scope
vehicle_scope
dependencies
rollback_version
security_version
build_id
sbom
```

### 2. 整车发布包

Manifest 需要从“制品列表”扩展为“整车升级计划”：

```yaml
version: 2.0.1
vehicle_type: passenger-car-x
hardware_profile: gateway-v3-adas-v2

components:
  - name: adas
    type: swupdate
    version: 3.2.0
    critical: true
    dependencies: []
    activation_group: adas
    rollback: automatic

  - name: body-mcu
    type: mcu_uds
    version: 1.8.2
    critical: true
    dependencies:
      - adas >= 3.2.0
    activation_group: body

policy:
  max_parallel: 2
  require_driver_consent: true
  allow_partial_success: false
  require_vehicle_parked: true
```

### 3. 云端任务编排

```text
选择车型/硬件范围
  -> 检查兼容矩阵
  -> 选择目标车辆
  -> 生成灰度批次
  -> 发布审批
  -> 创建 Rollout
  -> 下发 HawkBit Distribution Set
  -> 监控反馈
  -> 自动暂停、推进或回滚
```

### 4. 车辆端升级

```text
发现任务
  -> 获取车辆版本与硬件清单
  -> 校验 Manifest 签名
  -> 兼容性检查
  -> 预约时间或等待用户确认
  -> 车辆前置条件检查
  -> 下载与断点续传
  -> Hash/签名校验
  -> 生成本车升级计划
  -> 进入 OTA 模式
  -> 按依赖图执行升级
  -> 重启与激活
  -> Bootloader/应用健康检查
  -> 更新整车版本基线
  -> 上报结果
```

## 五、核心设计

### 1. Master、UA、Bootloader 分工

```text
OTA Master：任务、状态机、车辆状态、依赖调度、整车激活和结果上报
UA：域控本地下载、刷写、重启、版本确认和域控级恢复
Bootloader：镜像验签、分区切换、启动确认和底层回滚
```

当前 `zota-agent` 可以承担 Master 的基础角色，但必须新增整车编排层，不能只依赖 `MultiModeHandler` 逐个执行模块。

### 2. 统一状态机

```text
Idle
 -> Inventorying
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

异常状态：

```text
Paused
FailedRecoverable
Recovery
PartiallySucceeded
ManualIntervention
Cancelled
```

必须分开建模：

```text
任务状态
车辆状态
ECU 状态
```

车辆不在 P 挡或电量不足，应进入 `WaitingForConditions`，不能直接判定任务永久失败。

### 3. 调度模型

采用 DAG 和资源锁：

```text
网关升级
  -> 智驾域控
      -> Camera
      -> Radar

座舱域控
  -> 独立并行
```

调度器必须支持依赖、最大并发、CAN/FlexRay/DoIP 资源锁、带宽限制、域控重启互斥、失败传播、超时重试、幂等和断电恢复。

### 4. 可靠性模型

所有升级类型统一记录：

```text
task_id
component_id
phase
current_version
target_version
download_offset
backup_ref
attempt_count
last_error
generation
recovery_action
```

持久化提交顺序：

```text
写临时文件
 -> 校验
 -> fsync/fdatasync
 -> rename
 -> fsync 父目录
```

开机恢复：

```text
读取事务
 -> 判断中断阶段
 -> 对账实际版本
 -> 清理临时文件
 -> 继续、回滚或进入救援
```

### 5. 乘用车安全策略

关键 ECU：升级失败后必须保留旧版本、禁止切换到未知状态，或者进入安全恢复。

非关键 ECU：允许局部失败，但不能影响车辆基本驾驶，后续重新安排升级。

不能通过简单的“某 ECU 不计入最终结果”解决兼容问题，必须定义关键等级、兼容矩阵、降级策略、激活策略和驾驶影响评估。

## 六、当前 ZOTA 已具备的能力

| 能力 | 当前基础 |
| --- | --- |
| HawkBit DDI/MGMT 对接 | 已具备 |
| Target、Distribution Set、Rollout | 已具备 |
| zota-repo 版本目录 | 已具备基础能力 |
| 车辆硬件清单 | 已具备基础能力 |
| 兼容性规则 | 已具备基础能力 |
| Docker 容器 OTA | 已具备 Cosign、SafeSwitch、健康检查 |
| Archive/配置文件升级 | 已具备 |
| 标定包分发 | 已具备基础能力 |
| systemd 服务升级 | 已具备 |
| Agent 自升级 | 已具备代码能力 |
| AURIX UDP MCU 刷写 | 已具备代码和 CLI |
| Pre-flight 检查 | 已具备基础能力 |
| 远程诊断 | 已具备部分命令 |
| EOL 产线检测 | 已具备 |
| PKI/证书 Bootstrap | 已具备 |
| Prometheus/Grafana | 已具备基础监控 |
| K8s/ArgoCD | 已具备基础部署能力 |

## 七、缺口清单

### P0：量产阻断项

1. 整车 OTM/UA 标准接口；
2. Manifest v2 和整车基线模型；
3. Linux A/B 真实车辆验证；
4. DoIP/UDS/CAN 真实刷写链路；
5. MCU 刷写后的读回校验和回滚策略；
6. 车辆真实状态信号和 OTA 模式接入；
7. 全类型统一事务和断电恢复；
8. Secure Boot 和反回滚；
9. 签名、密钥和证书轮换闭环；
10. HawkBit、数据库和制品存储 HA；
11. HIL 与真实车辆故障注入测试。

### P1：影响运营效率

1. 灰度发布自动推进和自动暂停；
2. 成功率、回滚率和启动失败率门禁；
3. 差分包生成和完整镜像校验；
4. VIN 级版本漂移检测；
5. 车端能力自动上报；
6. HMI 用户确认真实接入；
7. OTA 失败自动关联远程诊断；
8. 统一错误码和升级事件模型；
9. 车辆离线、断网和重试策略；
10. 多域控和多 ECU 依赖调度。

### P2：平台完善项

1. ISO 21434、UN R155、UN R156 证据闭环；
2. GB/T 32960 相关上报；
3. SBOM、CVE 和许可证检查；
4. Casdoor/RBAC 权限体系；
5. 发布审批和双人复核；
6. 长期审计归档；
7. CDN、制品去重和成本优化；
8. 车队运营 Dashboard；
9. 失败车辆自动生成售后任务；
10. 升级路径 DAG 可视化。

## 八、推荐实施顺序

### Phase 0：统一契约

完成 Manifest v2、版本基线、兼容矩阵、Master-UA 接口、错误码、状态机、回滚契约和能力上报。

### Phase 1：打通一条真实整车链路

选择一款乘用车，打通：

```text
T-Box/OTA Master
 -> Linux 域控 A/B
 -> DoIP Gateway
 -> 一个真实 MCU
 -> Bootloader
```

完成断电、断网、验签失败、刷写失败和启动失败测试。

### Phase 2：云端 Campaign 生产化

完成车型筛选、硬件筛选、审批、灰度、自动暂停、健康门禁、自动回滚、版本漂移和失败车辆管理。

### Phase 3：生产加固

完成 Secure Boot、Anti-Rollback、HA、CDN、SBOM/CVE、R155/R156、HIL、规模压测和真实车队先导发布。

## 九、量产验收标准

1. 所有制品必须签名，签名失败不得继续；
2. 所有升级目标必须通过车型、硬件和版本兼容性检查；
3. 车辆状态不满足时进入等待，不误判为永久失败；
4. Linux 域控支持 A/B 升级和启动失败回滚；
5. 至少有一条真实 DoIP/UDS ECU 刷写链路；
6. 断电发生在每个关键阶段后，车辆都能恢复到可解释状态；
7. 刷写成功和应用启动成功必须分别确认；
8. 非关键 ECU 失败不能影响车辆基本运行；
9. 灰度异常可以自动暂停；
10. 云端能查到每辆车的当前版本、目标版本、失败阶段和救援状态；
11. 支持离线、断网、重试、幂等和重复任务；
12. 具备完整的 R155/R156/ISO 21434 审计证据。

## 十、最终设计判断

当前 ZOTA 不需要推倒重来，推荐的演进关系是：

```text
zota-repo：版本目录、兼容矩阵、整车基线、Release Bundle

zota-server/HawkBit：唯一车辆 OTA 分发通道

zota-agent：从制品执行器升级为整车 OTA Master

UA/Adapter：承接域控、Linux A/B、DoIP/UDS、MCU、标定和配置升级

Bootloader：负责 Secure Boot、A/B、启动确认和底层回滚
```

最关键的下一步不是继续增加新的 `part` 类型，而是建立整车级的：

```text
版本基线
+ 依赖调度
+ 车辆状态
+ 安全门禁
+ 断电恢复
+ 激活确认
+ 灰度运营
```

> 说明：本文基于当前 ZOTA 代码和项目文档整理。代码中已存在的能力仍需以真实硬件、HIL、断电和规模测试结果作为最终量产依据。
