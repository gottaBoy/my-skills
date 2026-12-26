# OTA Sprint 0/1 可执行任务清单

目标：项目启动后的前 10 个工作日，完成契约、模拟器和首条真实链路的开发准备。

## 使用约束

- 每个任务必须有一名主责和一名备份负责人。
- AI 产出只能进入 `AI-Draft`，经过具名工程师评审后才能进入 `Implementing`。
- 本清单只冻结开发输入，不在 10 个工作日内承诺全车量产。
- 任何车型、ECU、Bootloader 或诊断信息缺失，都必须登记为阻塞项。

## Sprint 0：范围和契约，D1-D5

| ID | 任务 | 主责 | AI 可做 | 交付物 | 验收标准 |
| --- | --- | --- | --- | --- | --- |
| S0-01 | 确认车型/市场/车辆类型/首期 ECU | PM/车型架构 | 生成问题清单和依赖图 | Scope v1 | 车型、硬件、网络、ECU 和发布范围签字 |
| S0-02 | 建立标准适用性矩阵 | SUMS/安全 | 条款抽取和证据候选 | Standard Matrix v1 | 每项标准有适用性、证据、责任人和截止时间 |
| S0-03 | 盘点 ZOTA 现有能力 | 架构/OTM | 代码/文档索引和差距初稿 | Capability Gap v1 | 每项已有能力有代码/文档证据或标记待验证 |
| S0-04 | 冻结 Vehicle Inventory | 架构/云端 | Schema、样例和校验器草稿 | inventory.schema | VIN、硬件、ECU、版本、分区、安全版本字段有来源 |
| S0-05 | 冻结 Vehicle Baseline | 架构/云端 | 对账脚本和差异报告 | baseline.schema | 当前/目标基线和版本漂移语义无歧义 |
| S0-06 | 冻结 Manifest v2 | 架构/云端 | Schema、样例和 lint 规则 | manifest.schema | 依赖、资源、激活、回滚和证据字段齐全 |
| S0-07 | 冻结状态/事件/错误码 | OTM/云端/QA | 状态图、边界用例和错误码候选 | state/event/error v1 | 任务、车辆、ECU 三类状态分离 |
| S0-08 | 建立 ECU Capability Registry | BSP/诊断 | 从现有文档生成能力清单 | ecu-capability v1 | 明确 A/B、回滚、读回、Boot 状态和救援能力 |
| S0-09 | 完成 TARA/功能安全影响初稿 | 安全/功能安全 | 攻击面和依赖扫描 | risk-register v1 | 关键 ECU、风险、控制措施和验证人明确 |
| S0-10 | Sprint 0 评审 | PM/架构 | 生成决策记录草稿 | Decision Log v1 | 未决事项有主责、截止时间和阻塞等级 |

## Sprint 1：模拟端到端，D6-D10

| ID | 任务 | 主责 | AI 可做 | 交付物 | 验收标准 |
| --- | --- | --- | --- | --- | --- |
| S1-01 | 定义 Master-UA-Adapter 接口 | OTM/UA/诊断 | 生成 Mock、接口文档和契约测试 | API v1 | 请求含 task/component/generation/deadline |
| S1-02 | 实现虚拟 Linux A/B Adapter | QA/OTM/BSP | 代码、测试和故障脚本草稿 | virtual-linux-adapter | 支持写槽、切槽、启动失败和回退模拟 |
| S1-03 | 实现虚拟 DoIP/UDS ECU | QA/诊断 | 负响应和超时场景生成 | virtual-ecu | 支持成功、NRC、断连、校验失败和版本不符 |
| S1-04 | 实现 OTM 状态机最小版本 | OTM | 状态代码、单测和迁移覆盖 | otm-state-machine | 能从任务接受走到成功/恢复/人工接管 |
| S1-05 | 实现计划/DAG 最小版本 | OTM/架构 | 拓扑排序、循环依赖和资源冲突测试 | plan-builder | 循环依赖和资源冲突在安装前拒绝 |
| S1-06 | 实现事务快照和幂等键 | OTM | 持久化代码和重启测试草稿 | transaction-manager | 重复请求不产生第二次安装动作 |
| S1-07 | 建立云端 Release/反馈 Mock | 云平台 | API Mock、测试数据和查询脚本 | release-feedback-mock | Desired/Observed/Execution/Evidence 可查询 |
| S1-08 | 建立 CI 基础门禁 | SRE/DevSecOps | Workflow 草稿、扫描规则和报告摘要 | CI v1 | schema、编译、静态检查、单测和契约测试可运行 |
| S1-09 | 跑通模拟端到端 | QA/OTM/云平台 | 日志聚类和失败根因候选 | E2E report v1 | 成功、拒绝、超时、恢复四条路径有证据 |
| S1-10 | 冻结真实台架接入计划 | BSP/诊断/车型 | 设备清单和接口差距初稿 | Bench Plan v1 | Linux、Gateway、MCU、镜像、窗口和负责人齐全 |

## 任务状态和关闭条件

```text
Backlog
 -> AI-Draft
 -> Human-Reviewed
 -> Implementing
 -> ContractVerified
 -> SimulatorVerified
 -> BenchReady
 -> Done
```

每个任务关闭必须包含：

- 主责和备份负责人；
- 设计/接口链接；
- AI 使用记录或明确标记未使用；
- 测试命令和结果；
- 日志/报告/证据链接；
- 已知限制和下一阶段风险。

## 第 10 天必须得到的结果

```text
1. 一个确定的车型/市场/车辆类型范围
2. 一套可校验的 Inventory/Baseline/Manifest/State/Event 契约
3. 一个 ECU 能力和回滚目录
4. 一个可运行的虚拟 Linux/DoIP/UDS 环境
5. 一个能恢复的 OTM 状态机最小实现
6. 一条云端 -> OTM -> 虚拟 ECU -> 反馈的模拟链路
7. 一套 CI 基础质量门禁
8. 一份已预约的真实台架接入计划
```
