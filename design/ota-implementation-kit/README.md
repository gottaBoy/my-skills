# OTA 实施模板包

本目录提供首个车型 OTA 项目的可执行模板：

| 文件 | 用途 |
| --- | --- |
| `manifest-v2.example.yaml` | 整车 Release/组件描述示例 |
| `state-machine.yaml` | 车端任务状态、迁移和不变量示例 |
| `release-gate-checklist.md` | 从候选版本到生产先导的发布门禁 |
| `sprint-0-1-backlog.md` | 前 10 个工作日的直接分派任务 |

这些文件是工程模板，不是某个车型的生产配置。正式使用前必须完成车型、ECU、Bootloader、诊断、电源、安全和合规评审。

## 使用顺序

```text
1. 复制 Manifest 示例并替换车型/ECU/制品/策略字段
2. 用 state-machine.yaml 生成 OTM 状态迁移契约测试
3. 用 Sprint 0/1 清单冻结接口、模拟器和测试环境
4. 用 release-gate-checklist.md 约束每个候选版本
5. 在真实车辆先导前，将所有模板变成带版本的项目基线
```

## 不得直接复制的字段

- 签名 key id、证书和信任根；
- ECU 地址、SecurityAccess 参数和诊断凭据；
- `allow_partial_success`、`criticality`、`rollback.strategy`；
- 电量、温度、车速和 OTA 模式阈值；
- 灰度暂停阈值和远程救援权限。
