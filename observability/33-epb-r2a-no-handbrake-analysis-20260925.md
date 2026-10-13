# 33 · 远控切智驾（R→A）后手刹未拉起、页面无手刹显示 分析

- **状态**：`analysis/root-cause-identified`（代码级已收敛，详见 §13；**未修改制动相关业务代码**）
  - **首轮已确证**：软件层"R→A 时不请求驻车"；页面两个灯的判据。
  - **首轮未确证**：实际把 EPB 拉起来的是谁；以及"偶发失败"的具体条件。
  - **第二轮已确证（2026-10-09，详见 §11）**：
    1. 拉起者是 **ADCU 自己**（CAN 上有 `ADCU_ParkingBrkCtrlPosReq = 100.4`），**推翻**首轮"最可能是 VCU 自身逻辑"的猜测；
    2. `epb_requested_mode` → CAN `ADCU_EPBCtrlModReq` **不是布尔，是"EPB 控制等级"**（`0`=No Request / `1`=L2 / `2`=L3 **驻车不生效** / `3`=L4 **驻车生效**）—— 本仓从未发出过"生效"等级；
    3. "离开 R 时驻车"在全仓**无责任归属**；三条路径的**完整条件清单**见 §5（已重写）；
    4. **"页面显示未拉起" = 读错反馈通路 + 把过渡态当未拉起**（CGW 两路 EPB 反馈全仓零消费者，见 §11.4）—— 修正首轮 §8.2 的结论；
    5. 值语义勘误：`vcu_epb_park_brk_st` 稳态"未拉起"是 **0**，**`2` = releasing（正在释放）**，不是"释放"稳态；
    6. 另发现风险：`ads_tasks_v2` 删掉了 `epb_control_active` 赋值（见 §11.6）。
  - **第三轮关键定性（2026-10-09，详见 §12）**：
    1. **现场口径澄清**：司机说的"没有手刹" = **远控页面上的手刹灯没亮**，不是"车没驻车"；
    2. 页面灯的判据是 `Number(vcuEpbParkBrkSts) === 1`（`hudEpbOn`，`VehicleRemoteDeck.vue:3663`），**与 DBC 值域不匹配** —— `2`（正在释放）/`3`（正在拉起）这两个**真实动作状态**都被显示成"未拉起"（见 §12.1）；
    3. **不对称的根因（第三轮修正后）**：`R→A` 灯灭、`A→R` 灯亮。而 R 模式 e2e 发 `pd_ctrl_msg_`（`ModReq=1 / Pos=100.4` = **请求**），A 模式发 `out_msg_`（`ModReq=0 / Pos=0` = **不请求**）⇒ **一进 A 模式 ADCU 就撤单**（见 §12.2）；
    4. **所以"灯灭"是真机行为不是显示 bug**：`A→R` 灯亮 / `R→A` 灯灭 说明 payload 与状态 WS 都是通的（断了会冻结），⇒ 反馈确实 ≠ 1 = 手刹真的没拉起（见 §12.5）；
    5. 另发现两条把兜底路径堵死的代码：`GetArbitratedMrcStatus()` 的 **PD 断链超时 → MRC1 被 `if (false && …)` 硬关闭**；`ping_joystick()` 要求 `joystick_rx_seen_`（收到过至少一帧手柄帧）才武装看门狗 ⇒ **"手柄全程不在线"这个最该报警的情形恰好不报警**（见 §12.3）。
  - **第四轮最终定位（2026-10-10，详见 §13）—— 结论已收敛**：
    1. **`ads_tasks` 排除嫌疑**：仓库 5 个车型配置**全部**用 `ads_tasks ads_tasks.launch`（= v1），**没有任何文件引用 `ads_tasks_v2.launch`** ⇒ 第二轮 §11.6 的"v2 删了 `epb_control_active`"推断**撤回**；
    2. **R 段缺总闸**：`pd_ctrl_msg_.epb_control_active` 只有 3 个写入点 —— `:1110` 写 false、**`:1285` 写 true（仅"非驾驶帧"分支）**、**`:1383` 被注释掉（就在"驾驶帧"分支里）** ⇒ R 模式下总闸没有任何一处会置 true；一旦被 `SetDefaultValueForPDCtrl()` 清成 false，**只有重新切一次模式**（产生通知帧）才能恢复；
    3. **A 段缺请求**：A 模式发 `out_msg_`，其 `epb_requested_mode` **唯一写入点写 0**（恒 `No Request`）、`parking_brake_percent_cmd` **只有 PNC 转发**才非 0 ⇒ A 模式从设计上就没有"驻车"的表达能力；
    4. 两处叠加 ⇒ **R→A 之后手刹起不来是必然，不是偶发**；"切好多次才好"= 靠重新切模式触发通知帧把 R 段总闸打开。
  - **本轮未修改任何代码**（按要求"暂时不用修"）；候选修法见 §13.6。
  - **仍未确证**：VCU 对 `ADCU_EPBCtrlModReq = 0 (No Request)` 的实际语义（§13.5 第 1 条）。
- **数据日期**：2026-09-25（日志文件名后缀 `20260925014019`）
- **分析日期**：2026-10-09 起；末次更新 **2026-10-10**
- **涉及组件**：`ztd_cloud_driving`(车端) / `e2e_control` / `truck_trailer_pnc` / `ads_pnc_manager` / `ads_foreman` / `chassis_d_plus` / `uss_fusion` / `parallel-driving-manager-ui`(前端)

---

## 0. TL;DR

| 问题 | 答案 | 证据等级 |
|---|---|---|
| R→A 这个动作会不会请求驻车？ | **不会**。e2e 收到 `drive_mode != DRIVE_R` 的帧后在 `SetDefaultValueForPDCtrl(); return;` 就返回了，帧里的 `stop_flag=BRAKE` / `epb_cmd` 根本没被处理 | 确证（代码 + 日志） |
| 为什么"有制动"？ | A 模式下 e2e 发布的是 `out_msg_`，其中 `xbr_deceleration` 由 ADS 路径决定；ADS 活跃而规划消息不新鲜时会给 **-1.0 兜底制动**。XBR 与 EPB 两条通道**无任何联动** | 确证（结构）+ 分支待 PNC 日志确认 |
| 为什么"没有手刹"？ | **两段缺口叠加**（§13.3）：① **R 段** —— `pd_ctrl_msg_.epb_control_active` 在"驾驶帧"路径**没有任何写入点**（`:1383` 被注释），一旦被清成 false 就只有重新切一次模式才能恢复 ⇒ T04 帧整帧复位；② **A 段** —— `out_msg_` 的 `epb_requested_mode` 恒 `0 (No Request)`、`parking_brake_percent_cmd` 只有 PNC 转发才非 0 ⇒ A 模式没有驻车请求能力 | 确证（代码，两轮收敛） |
| 是页面/上报值的问题吗？ | **是，而且这就是司机的报障口径**。司机说"没有手刹"= **远控页面的手刹灯没亮**（三轮澄清）。而页面判据 `=== 1` 与 DBC 值域不匹配：`2`（正在释放）/`3`（正在拉起）都显示成"未拉起"。加上 CGW 那两路反馈**全仓零消费者**、页面只读 VCU 那一路（见 §11.4 / §12.1） | 确证（代码 + DBC + 现场信号 + 司机口径） |
| 那到底是谁把 EPB 拉起来的？ | **ADCU 自己**（第二轮 CAN trace 修正）。总线上有 `ADCU_ParkingBrkCtrlPosReq = 100.4` 且 `VCU_EPBParkBrkSt = Parking brake applied` —— **推翻**首轮"最可能是 VCU 自身逻辑"的猜测 | 确证（CAN trace + DBC） |
| 为什么"切换好多次才能正常"？ | 因为"驻车"是**条件触发**而非状态触发：全仓只有 3 条路径能请求驻车，且每次 R→A 都会清零（`cached_epb_cmd_=0` + `SetDefaultValueForPDCtrl()`）。而 R 模式下 ADCU 还在**持续下"释放"命令**（`epb_cmd=0` = 显式写 0），所以反复期间手刹灯长时间是灭的（见 §5 / §11.3 / §12.2） | 确证（代码 + 日志） |

> **总结论（§13）**：**"离开 R 时驻车"在全仓没有任何责任归属。** 更具体地说，`epb` 的"总闸"与"请求"分散在两条消息里、各缺一半 ——
> **R 模式（`pd_ctrl_msg_`）：总闸缺**（驾驶帧路径不置位，只有"非驾驶帧"能打开）＋ 有请求（页面 `epb_cmd=1`）；
> **A 模式（`out_msg_`）：总闸有**（ads_tasks v1）＋ **请求缺**（`ModReq` 恒 `0 (No Request)`、`Pos` 只靠 PNC 转发）。
> ⇒ **R→A 之后手刹起不来是必然；页面灯灭是如实显示。**

---

## 1. 现象（现场反馈）

- 期望：**远控（R）切到智驾（A）后手刹应该拉起，同时有制动效果**。
- 实际：切换后**有制动效果，但手刹未成功拉起**；车上手刹灯与远控页面手刹状态**都显示"未拉起"**。
- 后续反复切换若干次后，手刹又能正常拉起。
- 现场提供的"信号看起来已拉起"的时刻：`01:43:11`、`01:43:19`。

---

## 2. 前置：时钟对齐（重要）

同一事件在车端日志与平台消息里的时间戳**存在常数偏移**：

| 事件 | 车端 epoch | 平台 payload 时间戳 | 差值 |
|---|---|---|---|
| `onTakeover` | `1790271786.105` | `2026-09-25 01:42:29.053` | ≈ 37 s（按下方基准） |
| `onRelease` | `1790277086.214` | `2026-09-25 03:10:49.162` | 同上 |

两处的**差值是常数**（车端Δ=5300.10 s，payloadΔ=5300.11 s），即两端时钟频率一致、仅存在固定偏移。

本地时间换算基准（以 ROS 日志目录名 `2026-09-25-01-40-28` 为最硬锚点）：

```
本地时间 ≈ epoch − 1790265590   （±10 s）
例：1790271786 ≈ 01:43:15
```

**结论与建议**：跨源对时（前端/平台事件 ↔ 车端日志）会系统性错开 **40 s 左右**，排查"间歇性"问题极易误判。**建议把车端与平台时钟统一**（NTP）后再做跨源时间线。本文所有结论均以 **epoch** 为准。

---

## 3. 关键时间线（epoch / 推算本地时间）

| epoch | 推算本地 | 来源 | 事件 | EPB 反馈 |
|---|---|---|---|---|
| 1790271786.105 | 01:43:15.4 | vehicle | `onTakeover` ×2 | **1（拉起）** |
| 1790271786.511 | 01:43:15.8 | vehicle | `driveMode=2` 进 R | 1 |
| 1790271786.729 | 01:43:16.0 | vehicle | 页面 `{"controlType":"epb","epb_cmd":0}` | 1 |
| **1790271786.783** | 01:43:16.1 | uss_fusion | **`epb 1→2` 释放** | 2 |
| 1790271787.543 | 01:43:16.9 | e2e | keepalive（`joystick_status=255`） | 2 |
| **1790271789.818** | 01:43:19.1 | vehicle | **`driveMode=1` → `离开远控模式，清空灯光/喇叭/手刹缓存 + MRC`** | 2 |
| **1790271789.827** | 01:43:19.1 | e2e | **`mode switched 2 -> 1`（R→A 生效）** | 2 |
| 1790271790.925 | 01:43:20.2 | vehicle | `[MRC] status: 1→0` | 其后被拉回 1（未记录） |
| 1790271792.131 | 01:43:21.4 | vehicle | `driveMode=2` 进 R | 1 |
| **1790271792.283** | 01:43:21.6 | uss_fusion | **`epb 1→2` 释放** | 2 |
| 1790271793.225 | 01:43:22.6 | vehicle | `[MRC] status: 0→1`（**MRC0**） | 2 |
| 1790271797.830/.847 | 01:43:27.2 | vehicle/e2e | `driveMode=1` / `mode switched 2 -> 1` | 被拉回 1 |
| 1790271799.932 | 01:43:29.3 | vehicle | `driveMode=2` | 1 |
| **1790271800.083** | 01:43:29.4 | uss_fusion | **`epb 1→2` 释放** | 2 |
| 1790271823.887 / 1828.867 / 1832.507 / 1834.407 / 1859.207 / 1862.567 | 01:43:53 ~ 01:44:32 | e2e | 继续反复 `2->1` / `1->2` | 每次进 R 释放 |
| 1790271828.983 / 1834.582 / 1862.682 | 同上 | uss_fusion | `epb 1→2` | 2 |
| **1790271913.167** | **01:44:42.5** | e2e | **首次 `MRC1 is triggering… (effective_mrc=2)`** | — |
| 1790271914.216 | 01:44:43.5 | vehicle | `[MRC] 1→2`（`PUB_TOPIC_FREQ_CAMERA10_COMPRESSED_IMAGE`，speed=8.1） | — |
| 1790271921.856 | 01:44:51.2 | e2e | `MRC Recovery Check … epb_requested_mode: 0, parking_brake_percent_cmd: 0.0`（每 100 ms 刷） | — |
| 1790271922.903 | 01:44:52.2 | vehicle | `[MRC] 2→1`（speed=0.0） | — |
| **1790271925.156** | **01:44:54.5** | e2e | **`… epb_requested_mode: 1, parking_brake_percent_cmd: 100.4`** ← 驻车请求首次出现（MRC1 + 静止） | — |
| 1790271932.183 / 1943.482 / 2021.703 / … | 01:45:01 ~ | uss_fusion | 之后每 10–60 s 一次 `1→2`（说明每次都曾被拉回 1） | — |
| 1790272044.977 → 2195.688 | 01:47:14 → 01:49:45 | pnc_manager | **本会话首次真正的任务执行**（`GLOBAL_PLANNED → LOCAL_EXECUTING → TASK_COMPLETED`） | — |
| 1790276426.894 | 03:00:26.1 | vehicle | `[MRC] 1→2`（`PUB_TOPIC_TIMEOUT_CAMERA10_COMPRESSED_IMAGE`） | — |
| 1790277086.214 | 03:11:54.4 | vehicle | `onRelease` | — |

**现场两个时间点（`01:43:11` / `01:43:19`）落在哪里**：分别是"接管前的驻车中"与"R→A 生效瞬间"，**两个时刻 EPB 反馈都是 1（拉起）**——与现场"这两点 epb 信号显示已拉起"一致。它们**之后 1~2 s 内**才出现 `epb 1→2`（释放）。

**另外一条重要事实**：uss 日志只记录"释放"（`1→2`），而它记录的**每一次**都是 `previous_epb=1`。`previous_epb_state_{0}` 初值为 0（`uss_fusion_activity.h:140`），因此可推断：**每次"进 R 释放"之前，EPB 都被拉起过**（即 R→A 期间确实有东西把它拉起来了，而且大多数时候成功）。

---

## 4. 代码走读：R→A 逐步发生了什么

### 4.1 车端 `ztd_cloud_driving`

`cloud_driving_vehicle.cpp` `handle_driveMode()`：

1. `cached_drive_mode_ == 2 && mode != 2` → 清空灯光/喇叭/**手刹**缓存（`cached_epb_cmd_ = 0`）+ `mrc_cloud_ = 0` + `reset_joystick_monitor()`，日志 `离开远控模式，清空灯光/喇叭/手刹缓存 + MRC`。
2. `cached_drive_mode_ = 1`，构造通知帧并发布：
   `drive_mode=1, joystick_status=0, stop_flag=PD_STOP_FLAG_BRAKE(32)`；**因为 `cached_drive_mode_ != 2`，不拷贝 epb/灯光缓存 → `epb_cmd = 0`**。
   日志证据：`1790271789.819 PDriving msg: drive_mode=1, joystick_status=0, …, stop_flag=32, hbh=0, lbh=0 …`

> **注**：`epb_cmd` 的清零语义是"**释放**手刹"，与"应当拉起"相反；不过对本次现象它不是直接原因（见 §5）。

### 4.2 e2e `e2e_control_v2` `PDrivingControlCallback()`

收到上述帧后的实际执行顺序：

```cpp
last_pd_msg_time_ = now();                                   // 仅刷新时间戳
if (msg->joystick_status == PD::PD_HEARTBEAT) { …; return; } // 本帧不是 heartbeat
if (msg->drive_mode != driving_mode_) {                      // 2 → 1 成立
    const bool is_explicit_cloud_cmd = (msg->joystick_status == 0);   // true
    ApplyDriveModeFromCommand(msg->drive_mode);              // driving_mode_ <- 1
}
if (msg->drive_mode != PD::DRIVE_R) {                        // 成立
    SetDefaultValueForPDCtrl();                              // 清 pd_ctrl_msg_
    return;                                                  // ← 在此返回
}
// ↓ 下面处理 stop_flag / joystick_status / epb_cmd 的代码，本帧根本不会执行
```

**关键结论**：R→A 那一帧在 e2e 里**只做两件事：切模式 + 清掉 PD 控制块**。
它**既不产生制动请求，也不产生驻车请求**；帧里的 `stop_flag=BRAKE`、`joystick_status=0` 都没有被消费。

（`SetDefaultValueForPDCtrl()` 清了 `epb_control_active`、`xbr_deceleration`、转向/油门等，但**不清** `epb_requested_mode` / `parking_brake_percent_cmd`。）

### 4.3 A 模式发布的是 `out_msg_`，不是 `pd_ctrl_msg_`

`TimerCallback()` 按模式选择发布哪条消息（`:906-940`）：

| `driving_mode_` | 发布的消息 |
|---|---|
| `0` (M) | `out_msg_`（`SetDefaultValueForControlInfo()` 后，`adcu_driving_mode_status=0`） |
| `>= MRC1` | `mrc_msg_`（`ApplyMrcSafetyResponse()` 生效时优先） |
| `1` (A) | `out_msg_`（`adcu_driving_mode_status=1`） |
| `2` (R) | `pd_ctrl_msg_`（`adcu_driving_mode_status=2`） |

因此 R→A 之后，**页面的 `epb_cmd` 通道（写在 `pd_ctrl_msg_`）结构上就断了**。

### 4.4 A 模式下 `out_msg_` 的制动/驻车字段来源

`UpdateTruckTrailerTorqueAndXbr()`（每 20 ms 调一次）：

| 分支 | 条件 | `xbr_deceleration` | `parking_brake_percent_cmd` |
|---|---|---|---|
| 1 | `isAutoDrivingLongitudinalActive() && !HasFreshTruckTrailerMsg()` | **-1.0（兜底制动）** | 不写（保持上次值） |
| 2 | `… && isLongActuatorEnterWireMode()` | 来自 PNC 消息 | **来自 PNC 消息** |
| 3 | 上面都不满足 | **0** | **0（显式清零）** |
| 4 | ADS 不活跃 | 0（`SetDefaultValueForLongitudinalControlInfo()`） | 0 |

而 `out_msg_` 的 EPB 三个字段写入点：

| 字段 | 写入点 | A 模式结果 |
|---|---|---|
| `epb_requested_mode` | **只有** `SetDefaultValueForEpbControlInfo()`，写 0（`:671`） | **恒 0** |
| `parking_brake_percent_cmd` | `SetDefaultValueForEpbControlInfo()`→0；`UpdateTruckTrailerTorqueAndXbr()`→继承 PNC 消息（`:567`），否则 0 | 只有 PNC 显式请求才非 0 |
| `epb_control_active` | `SetDefaultValueForEpbControlInfo()`→false；`RecvTruckTrailerPncInfo()`→取 PNC 消息字段（`:264`） | 取决于 PNC |

> e2e 自己判定"手刹是否真正拉起"用的是**三件套齐**（`RecvMrcStatusInfo`，`:318-321`）：
> `epb_control_active && epb_requested_mode == PD_ON && parking_brake_percent_cmd == 100.4`
> 而 `epb_requested_mode` 在 A 模式恒 0 ⇒ e2e 自己永远认不出"A 模式已驻车"。
> ⚠️ **第二轮修正**：这里说的"结构上无法驻车"应读作"**e2e 自检契约不认**"——A 模式的请求**能**上总线（只要总闸开）；但总线上的 `ADCU_EPBCtrlModReq` 恒为 `0 = No Request`，与 `Pos = 100.4` 语义矛盾。等级语义见 **§11.2**。

---

## 5. 全仓"谁能拉起手刹"的完整清单（第二轮重写）

### 5.0 前提：光有"请求"还不够，必须过 CAN 层的总闸

`chassis_d_plus` 的 `Logical_T04_ADCU_EPB()`（`data_process.cc:1180-1199`）把 e2e 的消息翻成 CAN `0x18f3a49e`：

```cpp
if (ads_total_switch && epb_control_active) {   // ← 总闸：不开就整帧 RestoreDefaultValueById
    ADCU_EPBCtrlEnableSwt = ADCU_EPBCtrlAutoReq = epb_control_active;
    ADCU_EPBCtrlModReq    = epb_requested_mode;            // ← "等级"（不是布尔，见 §11.2）
    ADCU_ParkingBrkCtrlPosReq = parking_brake_percent_cmd;  // ← "拉多少"（100.4 = 拉到底）
} else {
    RestoreDefaultValueById(frame.can_id);      // 整帧回 DBC 默认：Deactive / 0 / 0
}
```

因此一条路径"成立"= **① 消息选对 + ② 总闸开 + ③ 三个字段值齐**。

### 5.1 三条路径的完整条件

| # | 路径 | 触发条件 | 故障时段（1790271786~1790271835）是否成立 |
|---|---|---|---|
| ① | 页面 `epb_cmd=1` → e2e `pd_ctrl_msg_`（`:1408-1415`） | 见 ①-1~①-6 | ❌ 页面全程只发过 `epb_cmd=0`；且该时段无手柄帧（`[remotejoystick] 本窗 0`） |
| ② | PNC PARK / 紧急停车 → `AutoControlLogicalInterface.parking_brake_percent_cmd=100.4`（`truck_trailer_pnc/controller_node.py:783/837/919/925`）→ e2e `out_msg_`（`:567`） | 见 ②-1~②-4 | ❌ **`ads_pnc_manager` 日志确证：该时段 `PNC State` 全程 IDLE，从未进入执行/PARK**；且 `Foreman rejected notification (success=false)` @10 Hz |
| ③ | e2e MRC1 安全响应 → `mrc_msg_.parking_brake_percent_cmd=100.4`（`:808`） | 见 ③-1~③-2 | ❌ 该时段 `effective_mrc` 全程 = 1（MRC0）。e2e 日志每 20 ms 刷 `MRC active result=1 (pd=0 health=1 …)` |

#### 路径 ① 页面手刹按钮（R 模式）—— 现场实际命中的就是这条

| # | 条件 | 说明 | 代码 |
|---|---|---|---|
| ①-1 | 车已在 R 模式（`cached_drive_mode_ == 2`） | 否则页面下发的 `epb_cmd` 被丢弃，日志打"忽略灯光/喇叭指令" | `cloud_driving_vehicle.cpp:883` |
| ①-2 | 页面下发 `{"controlType":"epb","epb_cmd":1}` | 写入 `cached_epb_cmd_` | 同上 |
| ①-3 | **之后至少要来一帧 `joystick_status == PD_DRIVING(=1)` 的手柄帧** | ⚠️ **最容易漏的一条**。模式变化通知帧是 `joystick_status = 0`（代码注释：*non-driving state, e2e applies brake and waits for joystick*），会被 e2e 提前 `return`，手刹命令**直接丢弃** | `e2e_control_v2.cc:1290` |
| ①-4 | 这期间不能切回 A | 一切走就 `cached_epb_cmd_=0`（`cloud_driving_vehicle.cpp:626`）+ `SetDefaultValueForPDCtrl()`（`e2e:1263`），前面的功夫全废 | 同上 |
| ①-5 | e2e 的 `driving_mode_` 仍是 2 | 否则 `TimerCallback` 发的是 `out_msg_`/`mrc_msg_`，这条链不通 | `e2e:934` |
| ①-6 | 之前已有一帧把 `pd_ctrl_msg_.epb_control_active = true` | 总闸（进入 R 的模式通知帧会做，`:1285`）；`SetDefaultValueForPDCtrl()` 会把它清 false（`:1110`） | `e2e:1285` |

→ 上总线：`EnableSwt=Active`、`ModReq=1 (L2)`、`Pos=100.4`

#### 路径 ② PNC 自动驻车（A 模式可用）

| # | 条件 | 说明 | 代码 |
|---|---|---|---|
| ②-1 | PNC 进入 `PARK` 阶段**且已等够 1.3 s** | `PARK_EPB_DELAY_S = 1.3`、`PARK_EPB_BRAKE_PERCENT = 100.4` | `controller_node.py:57/59/782` |
| ②-1b | 或安全/紧急停车 + `_safety_park_brake_ready` | 触发式紧急驻车 | `:837 / :919 / :925` |
| ②-2 | ADS 任务层为 `ACTIVE` | 总闸 `out_msg_.epb_control_active=true`（`ShouldActivateControl()`：A/R 模式或 AD 按钮） | `ads_tasks.cc:90/102/164`、`e2e:264` |
| ②-3 | PNC 消息在 **1.0 s** 内新鲜 | `kTruckTrailerMsgTimeoutSec = 1.0` —— 过期规划不算 | `e2e:638~646` |
| ②-4 | 三个执行器都已进 wire mode | `vcu_vcu_pt_ctrl_auto_sts && vcu_curr_gear_ctrl_mod && vcu_xbr_ctrl_auto_sts` | `e2e:656` |

→ 上总线：`EnableSwt=Active`、**`ModReq=0 (No Request)`**、`Pos=100.4`

#### 路径 ③ MRC1 紧急驻车（A/R 都可用）

| # | 条件 | 说明 | 代码 |
|---|---|---|---|
| ③-1 | `effective_mrc >= MRC1` | 枚举 `NORMAL=0, MRC0=1, MRC1=2, MRC2=3`；由 `health_arbitrator` + 车端证据（`JOYSTICK_IDLE_TIMEOUT` / `CLOUD_PAGE_MRC1_ERROR`）裁决 | `e2e:421~434, 780` |
| ③-2 | **`\|车速\| < 0.3 m/s`** | 必须先停住才会下发 100.4 | `e2e:806~808` |

→ 上总线：`EnableSwt=Active`、**`ModReq=0`**、`Pos=100.4`

> 注：`mrc_status_pd_` 走的 `/zeron/mrc/status` 已被车端**强制置 0**（`cloud_driving_vehicle.cpp`：*This topic stays at 0 to avoid a duplicate fast-path*），MRC 实际经 `health_arbitrator` 的 `/zeron/health_manager/health_arbitrator/mrc_status` 进入 e2e。

**ADS 侧（`ads_foreman`）完全不参与驻车**：整份日志里没有任何 `brake` / `xbr` / `EPB` 字样；状态机只有任务级（`INIT=0, IDLE=1, FAULT=2, INPROGRESS=3, DEGRADED=4, FINISHED=5, FAILED=6`），故障时段一直 IDLE，且反复 `FAILED → IDLE`。

**结论**：**没有第 4 条路径。** 三条路径在故障时段**全部不成立**，可解释"没有手刹"；而"后来又能拉起"是路径 ① 命中（见 §11.3 的日志反证）。

---

## 6. 为什么"有制动"

- **XBR 通道**：R 模式 `stop_flag=BRAKE` → e2e `xbr=-1.5`；A/M 模式 ADS 活跃而规划消息不新鲜 → e2e 强制 `xbr=-1.0`（`:558-561`）。
- **EPB 通道**：只在 §5 三条路径之一成立时才有请求。
- 两者在本仓代码里**没有任何联动** —— 这就是"有制动、无手刹"能同时出现的直接原因。

制动灯之类"看起来在制动"的来源是 XBR（**降级/兜底**制动），不是驻车。

---

## 7. 实际是谁把 EPB 拉起来的（第二轮已解，首轮结论被推翻）

首轮的推断是"§5 三条路径都不成立 ⇒ 最可能是 VCU 自身逻辑"。**第二轮 CAN trace 推翻了它。**

CAN 曲线上（同一时刻）：

| 信号 | 值 | 含义 |
|---|---|---|
| `ADCU_EPBCtrlEnableSwt` | `Active` | ADCU 已接管 EPB（总闸开） |
| `ADCU_EPBCtrlAutoReq` | `Auto` | 同上 |
| `ADCU_ParkingBrkCtrlPosReq` | **`100.4`** | **ADCU 自己在下"拉到底"命令**（DBC 换算：factor 0.4 → raw 251 = `ParkingBrakeSet`） |
| `ADCU_DrivingModeStatus` | `Autonomous driving` | 当时是智驾模式 |
| `VCU_EPBParkBrkSt` | `Parking brake applied` | VCU 反馈：已拉起 |

⇒ **拉起者是 ADCU 自己（我们的软件栈），不是 VCU 的自发逻辑。** VCU 只是执行者，`0x98f3a49e` 上的命令确实存在。

那为什么 §5 里三条路径当时都不成立？—— 因为 §5 的"故障时段"和这条 trace **不是同一时刻**：§3 的时间线显示在该时段内每次进 R 之前 EPB 都被拉回 1，本身就说明**当时确实有路径命中过**（最可能是路径 ①，见 §11.3 的日志反证）。

**仍未解**：trace 上没有 `ADCU_EPBCtrlModReq` 这一行 —— 需要补上，才能确认 §11.2 的"等级位恒 0 / 只发 L2"在实车上是什么表现。

---

## 8. 值语义与页面显示链路（"是不是上报值的问题"）

### 8.1 `vcu_epb_park_brk_st` 不是 0/1 布尔（第二轮：值表已取得，首轮描述有误）

DBC 真值表（`D_PLUS_VCU_CGW_A1D1_V2.5_20260423.dbc`，CAN `2566111783`）：

```
VAL_ 2566111783 VCU_EPBParkBrkSt
  0 = Parking brake not applied      1 = Parking brake applied
  2 = Parking brake releasing        3 = Parking brake applying
  4 = Secondary braking active       5 = XBR braking active
  14 = In error                      15 = Unavailable
```

- uss_fusion 日志（80+ 次）：`chassis received: epb=2, previous_epb=1, brake=0, previous_brake=0`
- 代码注释（`uss_fusion_activity.cpp:296-304`）：`// EPB state 2 is the active release state.`
- ⇒ **`1 = 已拉起`；`2 = 正在释放（过渡态）`；稳态"未拉起"是 `0`**。首轮把它写成"`2 = 释放`"**不准确**（`2` 是过渡态，不是稳态）。
- 车端注释写 `0=off, 1=on`（`cloud_driving_vehicle.cpp:1392`）、前端文案写 `0=未拉起 1=拉起`（`HudAuxStatusRow.vue:14`）—— **文案系统性缺失 2/3/4/5**。
- 前端判据 `Number(vcuEpbParkBrkSts) === 1`（`VehicleRemoteDeck.vue:4157-4160`、`detail/index.vue:2427`）在 0/1 上判读正确，**但在 `2`（正在释放）和 `3`（正在拉起）上会把"已拉起/过渡中"判成"未拉起"** —— 这是 §11.4 现象成立的判据侧原因。

### 8.2 页面两个灯读的是两个独立字段

| 页面元素 | 判据 | 上报字段 / 来源 |
|---|---|---|
| 制动灯 `hudBrakeLit` | `vcu_brk_prs_fa_left > 12 \|\| vcu_brk_prs_ra1_left > 12`（滞回 `<6` 灭）`VehicleRemoteDeck.vue:4076-4077` | `data_process.cc:466-469` ← CAN `VCU_BrkPrsFALeft/RA1Left`（**液压制动压力**） |
| EPB/手刹灯 `hudEpbOn` | `Number(vcuEpbParkBrkSts) === 1` `VehicleRemoteDeck.vue:3663` | `data_process.cc:588` ← CAN `VCU_EPBParkBrkSt`（**驻车状态**） |

**因此 "有制动 + 无手刹" 是真实的物理组合（液压有压力、驻车未拉起），不是显示串了、也不是上报值报错。**

> ⚠️ **第二轮修正**：上面这个结论只对"制动灯 + 手刹灯同时亮/灭"这一层成立。当**底盘侧真的已驻车（CGW 两路 = 1）而页面仍显示"未拉起"**时，问题就在显示链路 —— 见 **§11.4**（CGW 那两路反馈全仓零消费者 + 判据 `=== 1` 把过渡态判成未拉起）。
>
> ⚠️ **第三轮修正（现场口径澄清）**：司机说的"没有手刹"就是**这个灯没亮**。所以本节的"不是显示问题"要改成：**"有制动 + 无手刹"的物理组合判断仍然成立；但"灯没亮"本身就是判据问题**（`=== 1` 与 DBC 值域不匹配，`2`/`3` 被打成"未拉起"）。详见 **§12.1**。

### 8.3 上报侧确有三个缺陷（首轮认为"不是本次现象的原因"）

1. **只上报了 VCU 那一路 EPB**：payload 只有 `{"vcu_epb_park_brk_sts", c.vcu_epb_park_brk_st}`（`cloud_driving_vehicle.cpp:1393`），没有 `cgw_epb_park_brk_st`、`vcu_parking_brake_swt_st`、`cgw_parking_brake_swt_st` → 云端无法交叉验证两路，也看不到手刹**开关**状态。
   ⚠️ **第二轮修正：这条就是"页面显示未拉起"的直接成因**，不再是"仅会误导排查"。详见 §11.4。
2. **`adcu_spd_req` / `adcu_ext_acc_demand` 被硬编码为 0**（`cloud_driving_vehicle.cpp:1312-1313`），而前端 tooltip 仍写"点亮：`vcu_xbr_ctrl_auto_sts=1` 且 `adcu_ext_acc_demand<-0.1`"（`VehicleRemoteDeck.vue:769`、`HudAuxStatusRow.vue:14`）→ **文案与实现不一致，排查时必被误导**。（油门灯 tooltip 同样是旧判据 `adcu_spd_req>0`，实现用的是 `vcu_drv_req_pct_tq >= 1.2`。）
3. **`vcu_epb_park_brk_st` 值语义文档缺失 2**（见 8.1）。

### 8.4 唯一"上报值会让显示与实际不一致"的场景

断链期间车端 `report_property` 会**静默失败**（`cloud_driving_client.cpp` `_send_message()` 在 socket 无效时直接 `return false`，无日志），payload 完全不发，页面会停留在最后一次收到的值。若怀疑此场景，需要"页面截图时刻 + 该时刻平台 `chassis_status` 序列"。

---

## 9. 要收口还差什么（第三轮更新）

按性价比排序：

1. ✅ **CAN trace（已完成，见 §7 / §11.1）**：`ADCU_ParkingBrkCtrlPosReq` 与 `VCU_EPBParkBrkSt` 已对齐 → 结论是"**命令发了、也执行了**"。
   ➡️ **下一步**：把 **`ADCU_EPBCtrlModReq`** 也加进同一条 trace（这是"等级"位，见 §11.2）。
2. ✅ **`truck_trailer_pnc`**：条件与常量已从代码确认（`PARK_EPB_DELAY_S=1.3`、`PARK_EPB_BRAKE_PERCENT=100.4`）；故障时段 PNC 全程 IDLE 已由日志确证。
3. **VCU 侧说明（现为最关键的待办）**：具体要问三件事 ——
   - `ADCU_EPBCtrlModReq = 0 (No Request)` 时，`ADCU_ParkingBrkCtrlPosReq = 100.4` 会不会被执行？
   - `1 (L2 Req)` 时驻车是否生效？还是必须 `3 (L4 Req)`？
   - `2 (L3 Req)` 的"驻车不生效"是字面意思吗？
4. **现场"失败那一次"的原始数据**（本文档分析的时段里，每次 R→A 之后 EPB 都被拉回 1，与"失败"不符，需要重新定位失败时刻）。
5. **同一时刻 4 个 EPB 反馈值对齐**（第二轮新增，用于定死 §11.4 / §12.5）：
   `vcu_epb_park_brk_st` + `cgw_epb_park_brk_st` + `vcu_parking_brake_swt_st` + `cgw_parking_brake_swt_st`。
   现场已给出 **三个 = 1 / 1 / 1**（含 `vcu_epb_park_brk = 1`，见 §12.0）—— 但那一帧是 `mode = 2`（R），正是"R 模式在请求驻车"的**正常样本**（§12.4），不是报障时刻。
6. ✅ **"报障那一刻"到底是显示还是真机行为**：已由现场给的不对称性确定 —— `A→R` 灯亮 / `R→A` 灯灭 ⇒ payload 与状态 WS 都是通的 ⇒ **灯灭 = 反馈确实 ≠ 1**（§12.5）。
   ➡️ **仍建议补**：报障那几秒的 `vcu_epb_park_brk_st` 曲线，确认它是 `0`（未驻车）还是 `2`/`3`（过渡态）—— 这决定要不要同时改判据（§12.6 第 1 条）。
7. （可选）平台侧导同一时刻的 `vcu_epb_park_brk_sts` / `vcu_brk_prs_fa_left` / `vcu_brk_prs_ra1_left`，与 uss 日志比对。
8. **确认车上跑的是 `ads_tasks_v1` 还是 `v2`**（§11.6）。

---

## 10. 候选修法（**均未实施**，需产品/e2e/安全/VCU 共同定责）

| 方案 | 内容 | 代价 / 风险 |
|---|---|---|
| A | **e2e** 在 `drive_mode` 离开 R 且车速 ≈ 0 时显式请求驻车 | 最贴合需求；属制动相关改动，需 e2e + 安全评审 |
| A′ | 请求驻车时**把 `epb_requested_mode` 写成 DBC 认可的"生效"等级**（现为 `3 = L4 Req`，待 VCU 确认），并补齐 `SetMRCInit()` 里漏掉的这个字段（第二轮新增，见 §11.2） | 与 A 同批做；一行代码但语义关键 |
| B | **PNC** 把"离开远控"当一次 PARK 事件处理（复用现成 `PARK_EPB_DELAY_S` 逻辑） | 改动集中在 PNC；仍需补齐 `epb_requested_mode`（同 A′ 的契约问题） |
| C | **页面/车端** 切 A 时下发 `epb_cmd=1`；同时改掉车端 R→A 把 `cached_epb_cmd_` 清 0 的行为 | 作为兜底，依赖页面在线且逻辑正确；不解决"谁负责"的问题 |
| D | 统一 EPB 接口契约（VCU 认哪几个字段、`ADCU_EPBCtrlModReq` 各等级含义）并**修文档/文案** | 不影响行为，零风险，建议先做 |
| E | **修显示**（第二轮新增，第三轮细化见 §12.6）：判据不能用 `=== 1` —— `2`（正在释放）/`3`（正在拉起）应视为过渡态而非"未拉起"；或改用 `parking_brake_swt_st`（驻车**实际**状态）；并把 `cgw_*` 两路一起上报以支持交叉验证 | 纯显示/上报改动，不碰制动逻辑，可独立上线 |
| F | **恢复兜底通道**（第三轮新增，见 §12.3）：① 评估 `GetArbitratedMrcStatus()` 里 `if (false && …)` 关掉 PD 断链超时→MRC1 是否应该恢复；② `ping_joystick()` 的 `joystick_rx_seen_` 前置条件让"手柄从未上线"永不报警 —— 应改为进入 R 后即启动看门狗（自 `remote_mode_start_steady_ms_` 计时） | 涉及 MRC/安全判定，需健康管理 + 安全评审 |

**推荐（第三轮修正后）**：**A′ 已升级为根因修法**（详见 §12.6 第 0 条）—— 不做它，`R→A` 必然掉手刹。建议顺序：先做 D + E（零风险、消除误导），同时启动 A′（连同 §12.6 第 0b 条清理残留值）；F 需安全评审；C 只作兜底。

---

## 11. 第二轮续查（2026-10-09）—— 根因收口

- **本轮输入**：(a) 现场 CAN trace 截图；(b) 底盘信号 `cgw_parking_brake_swt_st = 1`、`cgw_epb_park_brk_st = 1`。

### 11.1 值是怎么流的（完整链路）

```mermaid
flowchart TD
    A["页面 手刹按钮"] -->|"WebSocket epb_cmd=1"| B["车端 ztd_cloud_driving"]
    B -->|"ParallelDrivingControl<br/>/zeron/parallel_driving/control_info"| C["e2e_control"]
    D["PNC 规划"] -->|"AutoControlLogicalInterface<br/>/zeron/truck_trailer_control/logical_control_info"| C
    E["health_arbitrator"] -->|"MRCStatus<br/>/zeron/health_manager/health_arbitrator/mrc_status"| C
    F["ads_tasks_v1"] -->|"ads_total_switch / steer / long / epb_control_active"| C
    C -->|"每 20ms 按模式选一条消息<br/>/zeron/e2e_control/logical_control_info"| G["chassis_d_plus"]
    G -->|"CAN 0x18f3a49e (T04_ADCU_EPB)"| H["VCU / EPB"]
    H -->|"VCU_EPBParkBrkSt / VCU_ParkingBrakeSwtSts"| I["页面 / uss_fusion"]
```

e2e 每 20 ms 按当前模式"挑一条消息"发布（`e2e_control_v2.cc` `TimerCallback:906-940`）：

| 当前模式 | 发哪条 | 总闸 `epb_control_active` | `Pos`（拉多少） | `ModReq`（等级） |
|---|---|---|---|---|
| M 手动 | `out_msg_` | `SetDefaultValueForEpbControlInfo()` → false，**整帧回默认** | 0 | 0 |
| A 智驾 | `out_msg_` | 来自 `ads_tasks` 的 `epb_control_active` | 仅 PNC 且 §5 ②-3/②-4 满足时 | **恒 0** |
| R 远控 | `pd_ctrl_msg_` | 进入 R 的通知帧置 true（`:1285`） | 页面 `epb_cmd=1` → 100.4 | 页面 `epb_cmd=1` → **1 (L2)** |
| MRC1 | `mrc_msg_` | `SetMRCInit()` 置 true（`:763`） | 车速 <0.3 时 → 100.4 | **恒 0**（`SetMRCInit()` 从未写这个字段） |

### 11.2 【重要】`epb_requested_mode` 被当成布尔用，但 DBC 定义它是"控制等级"

DBC 真值表（CAN `2566104222`，`D_PLUS_VCU_CGW_A1D1_V2.5_20260423.dbc`）：

```
VAL_ 2566104222 ADCU_EPBCtrlModReq
  0 = No Request
  1 = L2 Req（单CAN可控）
  2 = L3 Req（单/双CAN可控，驻车不生效）   ← 明写"不生效"
  3 = L4 Req（单/双CAN可控，驻车生效）     ← 明写"生效"
  4 = L5 Req                              5 = Recovery mode
```

代码里 `epb_requested_mode` 只有 **3 个写入点**：

| 消息 | 写入点 | 值 | 映射到 DBC |
|---|---|---|---|
| `out_msg_` | `e2e_control_v2.cc:671`（`SetDefaultValueForEpbControlInfo`）—— **唯一写入点** | `0` | **No Request** |
| `mrc_msg_` | **从未写入** → 默认 0 | `0` | **No Request** |
| `pd_ctrl_msg_` | `:1410` / `:1413` | `PD_ON` = **1** | **L2 Req** |

⇒ **结论：ADCU 从未发出过 DBC 明确标注"驻车生效"的 `3 = L4 Req`。** A 模式 / MRC 下这一位恒为 `0 = No Request`，与同一帧里的 `Pos = 100.4 (Set)` **语义自相矛盾**。

这解释了为什么"命令发了、反馈有时 applied 有时不是"：VCU 拿到的是矛盾输入，行为取决于它自己的兜底逻辑（**待 VCU 确认**，见 §9 第 3 条）。

### 11.3 为什么"切换好多次才能正常"

1. **切换本身不拉手刹**：R→A 那一帧在 e2e 的 `if (msg->drive_mode != PD::DRIVE_R) { SetDefaultValueForPDCtrl(); return; }`（`:1263`）被丢弃，帧里的 `epb_cmd` / `stop_flag` 都没被读。
2. **每次切走都清零**：车端 `cached_epb_cmd_ = 0`（`cloud_driving_vehicle.cpp:626`）+ e2e `SetDefaultValueForPDCtrl()`（含 `epb_control_active = false`，`:1110`）⇒ 上一轮凑到的进度作废，必须重来。
3. **路径 ① 的 ①-3 依赖手柄状态**：模式变化帧 `joystick_status = 0` 会被 e2e 提前 `return`，**必须再等一帧 `PD_DRIVING` 的手柄帧**，手刹命令才会被处理。
4. **日志反证（关键）**：`01:44:54` e2e 打印 `epb_requested_mode: 1, parking_brake_percent_cmd: 100.4` —— 这行日志打印的是 `pd_ctrl_msg_`（`RecvMrcStatusInfo:306-313`），而 `epb_requested_mode` **只有 `pd_ctrl_msg_` 会被写成 1**（`mrc_msg_` 从未写过它，`out_msg_` 只写 0）⇒ **当时真正生效的是路径 ①（页面 `epb_cmd=1` + 手柄帧），不是 MRC。**
5. 同一时段的 `MRC1 is triggering`（`01:44:42.5`）触发原因是 `PUB_TOPIC_FREQ_CAMERA10_COMPRESSED_IMAGE`（相机话题频率，与切换无关），且当时 **speed = 8.1** ⇒ 路径 ③ 的 ③-2 不满足，这条 MRC1 并没有下发 100.4。

⇒ **"切好多次才正常"的真相：不是切换拉起了手刹，而是切换给了路径 ① 凑时序的机会；每次切走又清零，所以只能反复撞。**

### 11.4 【重要】"页面显示未拉起"的原因：读错反馈通路 + 把过渡态当未拉起

现场提供 `cgw_parking_brake_swt_st = 1`、`cgw_epb_park_brk_st = 1`（**CGW 两路都表明已驻车**），但页面显示"未拉起"。原因如下。

#### (1) CGW 那两路在软件里没有任何消费者

| 环节 | 读的字段 | 代码 |
|---|---|---|
| 车端上报 | **只发 `vcu_epb_park_brk_st`** → payload `vcu_epb_park_brk_sts` | `cloud_driving_vehicle.cpp:1393` |
| 前端判据 | `vcu_epb_park_brk_sts`，`n === 1 ? 1 : 0` | `VehicleRemoteDeck.vue:4157-4160`、`detail/index.vue:2427` |
| `uss_fusion` | `msg->vcu_epb_park_brk_st` | `uss_fusion_activity.cpp:250` |
| **`cgw_epb_park_brk_st` / `cgw_parking_brake_swt_st`** | **全仓零消费者** | 仅定义 `ChassisInfo.msg:227-228` + 生产 `data_process.cc:610-611` |

⇒ **"CGW = 1（已驻车）"这条信息在链路里不起任何作用** —— 它既不能让页面变绿，也不能推翻"页面显示未拉起"。

#### (2) 两个字段语义不同，页面用"执行动作"字段做二值判断

| CAN 信号 | ChassisInfo 字段 | DBC 注释 | 值域 |
|---|---|---|---|
| `*_EPBParkBrkSt` | `*_epb_park_brk_st` | 驻车状态（**执行动作**） | 0 not applied / 1 applied / **2 releasing** / **3 applying** / 4 secondary braking / 5 XBR braking / 15 unavailable |
| `*_ParkingBrakeSwtSts` | `*_parking_brake_swt_st` | 驻车**实际**状态 | 0 未驻车 / 1 驻车 / 3 无效 |

页面判据 `n === 1 ? 1 : 0` ⇒ **`2`（正在释放）与 `3`（正在拉起）都被判成"未拉起"**。

#### (3) 日志正好对上了

uss 反复记录 `chassis received: epb=2, previous_epb=1` ⇒ `vcu_epb_park_brk_st` 从 1 变 **2（releasing）**；而 CGW 那一路是 **1（applied）**。**两路不一致，系统只跟 VCU 走。**

#### (4) 结论与待补数据

| 层 | 结论 |
|---|---|
| 手刹到底拉没拉起来 | **拉起来了**（CGW 两路 = 1 / 1），并印证 §3 的"每次进 R 之前 EPB 都是 1" |
| 为什么显示"未拉起" | **不是没拉起，而是**：① 只读 VCU 那一路；② 判据是 `=== 1`；③ VCU 那一路当时处于 `2 = releasing` 过渡态 |

**定死的最后一格数据**（同一时刻 4 值对齐）：

| 信号 | 已知 |
|---|---|
| `cgw_epb_park_brk_st` | **1** |
| `cgw_parking_brake_swt_st` | **1** |
| `vcu_epb_park_brk_st` | ❓（uss 日志显示过 2） |
| `vcu_parking_brake_swt_st` | ❓ |

- 若 `vcu_epb_park_brk_st` = **2 / 3** → 判据问题 + 两路不一致（最可能）
- 若 = **1** → 上报链路断过（§8.4：`report_property` 静默失败）
- 若 = **0** → VCU / CGW 真实不一致，需 ECU 方解释

### 11.5 与首轮结论的关系：这是**串联的两层**

| 层 | 问题 | 状态 |
|---|---|---|
| **请求层** | 软件有没有发出驻车请求？ | §5 三条路径的条件；**R→A 时无责任归属** |
| **显示层** | 已经驻车了，页面能不能显示出来？ | §11.4：**只读 VCU 那一路 + 过渡态当未拉起** |

两件事互不矛盾：CGW = 1 说明**这一轮请求层是成功的**；"看起来没拉起"发生在显示层。首轮把两件事混在一层讨论，是 §8.2 结论偏差的来源。

### 11.6 顺手发现的风险：`ads_tasks_v1` vs `v2`

- `ads_tasks_v1`（`ads_tasks.cc:98-102`）：`UpdateControlOutput()` 会设 `epb_control_active = enable`。
- `ads_tasks_v2`（`ads_tasks_v2.cc:198-200`）：只设 `ads_total_switch / steer_control_active / longitudinal_control_active`，**`epb_control_active` 这行被删掉了**。
- 仓库内所有 `src/system_config/configs/*/aura.yaml` 启动的都是 `ads_tasks ads_tasks.launch` → **`ads_tasks_v1`**。

⚠️ **若某台车跑的是 `ads_tasks_v2.launch`**：`out_msg_.epb_control_active` 恒为 false ⇒ `Logical_T04_ADCU_EPB` 的总闸永不开 ⇒ **A 模式的驻车请求（路径 ②）在 CAN 层完全发不出去**，只剩路径 ① 和 ③。

> ❌ **第四轮撤回**：已核实仓库 5 个车型配置**全部**用 `ads_tasks ads_tasks.launch`（v1），**没有任何文件引用 `ads_tasks_v2.launch`** ⇒ 本节的"v2 删了那行"推断**不成立**。最终定位改为 **e2e 侧的 `pd_ctrl_msg_.epb_control_active` 写入点缺失**（§13.2）。本节保留作为历史记录。

---

## 12. 第三轮续查（2026-10-09）—— 报障重新定性：是"页面手刹灯没亮"

### 12.0 现场口径（本轮输入）

- 司机报的"没有手刹" = **远控页面上的手刹图标没有亮起**，不是"车没有驻车"。
- 现场 Foxglove 曲线的关键时刻：

| 面板 | 消息时间戳 (epoch) | 内容 |
|---|---|---|
| `chassis_info_master` | `1790271881.583921907` | `cgw_parking_brake_swt=1`、`cgw_epb_park_brk=1`、**`vcu_epb_park_brk=1`** |
| `e2e_control/driving_mode` | `1790271882.435726381` | `mode = 2`（R） |
| `e2e_control/logical_control_info` | `1790271882.483` | `ads_total_switch: false` |

⚠️ 三个面板**不是同一时刻**（chassis 比 e2e 早 ~0.9 s）；且 `driving_mode` 的 `header stamp = 0`，Foxglove 显示的是**接收时间**，与 `chassis_info`（用 header stamp）**时间轴口径不同**。

⏱️ **时钟换算勘误**：用 §2 给的基准 `本地 ≈ epoch − 1790265590` 回算 §3 表里**自己**的行，后半段对不上 —— `1790271786` 差 +0.7 s、`1790271913` 差 **+40.7 s**、`1790272044` 差 **+21.0 s**、`1790276426` 差 +10.8 s、`1790277086` 差 **−18.2 s**。⇒ **偏移不是常数，而是在 −18 s ~ +41 s 之间漂移**，§2 的"固定偏移 ±10 s"不成立，跨源对时请改用日志自带的本地时间戳。

### 12.1 页面手刹灯的完整取数链（确证）——判据与 DBC 值域不匹配

```
CAN 2566111783  VCU_EPBParkBrkSt
  → ChassisInfo.vcu_epb_park_brk_st                 (data_process.cc:588)
  → payload {"vcu_epb_park_brk_sts", ...}            (cloud_driving_vehicle.cpp:1393)
  → applyChassisStatusToVehicleStatus()              (VehicleRemoteDeck.vue:4036 / 4157-4160)
        patch.vcuEpbParkBrkSts = (n === 1 ? 1 : 0)
  → hudEpbOn = Number(vcuEpbParkBrkSts) === 1        (VehicleRemoteDeck.vue:3663)
  → :epb-on="hudEpbOn"   ×5
```

| `vcu_epb_park_brk_st` | DBC 含义 | 页面灯 | 判定 |
|---|---|---|---|
| 0 | Parking brake not applied | 灭 | ✔ 正确 |
| **1** | Parking brake applied | **亮** | ✔ 正确 |
| **2** | **Parking brake releasing（正在释放）** | **灭** | ✘ **误判** |
| **3** | **Parking brake applying（正在拉起）** | **灭** | ✘ **误判** |
| 4 / 5 | 二级制动 / XBR braking | 灭 | 待定 |

⇒ **判据是死板的 `=== 1`，没有滞回、没有过渡态处理**；`2`/`3` 是"手刹正在动作"的真实状态，被显示成"未拉起"。这就是"偶发看起来没拉起"的直接原因。

补充：`applyChassisStatusToVehicleStatus()` 里**没有模式门控**，每条 `chassis_status` 都会更新（`requestAnimationFrame` 批量刷新）；但 `patch` 只在 `epbRaw != null && epbRaw !== ''` 时更新 ⇒ **字段缺失时会保留上一次的值**，所以从页面上看不出"没收到"。

### 12.2 不对称的真正原因：R 模式发"请求"，A 模式发"不请求"

> ⚠️ **本节替换第三轮初稿的错误结论**。初稿写的是"R 模式下 ADCU 一直在主动下'释放'命令"——**方向反了**。它只在"确实来了 `joystick_status == PD_DRIVING` 的驾驶帧、且 `epb_cmd=0`"时才成立；司机报障的场景里没有这种帧，R 模式反而在**保持**驻车请求。这正是 `A→R` 有手刹的原因。
>
> ➡️ **第四轮修正（§13.2）**：本节把不对称归因为"两条消息的能力差异"只对了一半 —— 实际上 **R 模式自己也有缺口**：`pd_ctrl_msg_.epb_control_active` 在"驾驶帧"路径**没有任何写入点**（`:1383` 被注释），一旦被清成 false 就只能靠"重新切一次模式"恢复。最终结论见 **§13**。

**现场观测（决定性线索）**：`R→A` 后页面手刹灯**灭**；`A→R` 后**亮**。两个方向在 CAN 上的差别只有一组字段：

| | R 模式 | A 模式 |
|---|---|---|
| e2e 发布的消息 | `pd_ctrl_msg_` | `out_msg_` |
| `epb_control_active`（总闸） | `true`（进入 R 的非驾驶帧 `:1285` 置位） | 来自 `ads_tasks`（v1 = ACTIVE → true） |
| `epb_requested_mode` → `ADCU_EPBCtrlModReq` | **`1` = L2 Req（请求）** | **`0` = No Request（不请求）** |
| `parking_brake_percent_cmd` → `ADCU_ParkingBrkCtrlPosReq` | **`100.4` = Set** | **`0` = NotSet** |
| 车端结果 | 手刹拉起 | **手刹放开** |

**A 模式为什么写不出非零值（代码确证）**：

- `out_msg_.epb_requested_mode` 的**唯一写入点**是 `SetDefaultValueForEpbControlInfo()`（`e2e_control_v2.cc:671`），写 **0**；
- `out_msg_.parking_brake_percent_cmd` 只有 PNC 进 PARK 才非 0（`controller_node.py:783/837/919/925`），PNC 常态写 0（`:754/904`）；
- `mrc_msg_.epb_requested_mode` **从未被写入**（`SetMRCInit()` 只设 `epb_control_active`）。

⇒ 无论总闸开还是不开，A 模式发出去的都是 **`ModReq=0 / Pos=0`**（不开则 `RestoreDefaultValueById`，默认值同样是 0）。
⇒ **一进 A 模式，ADCU 就把驻车请求撤销了 —— 这是必然，不是偶发。**（此结论与车端跑 `ads_tasks_v1` 还是 `v2` 无关。）

**A→R 为什么"有"（以及为什么不可靠）**：
`SetDefaultValueForPDCtrl()`（R→A 时调用，`:1096-1120`）清了 `ads_total_switch / longitudinal / steer / epb_control_active / body`，但**没有清** `epb_requested_mode` / `parking_brake_percent_cmd`。
⇒ 早先页面按手刹时被写进去的 `1 / 100.4` **活过了 R→A**，切回 R 后又随 `pd_ctrl_msg_` 继续上 CAN ⇒ 手刹拉起。
**这是残留值在起作用，不是设计**：一旦有另一帧 `joystick_status == PD_DRIVING` 且 `epb_cmd=0` 的驾驶帧把它覆盖成 `0`，R 模式也会没有手刹，只能靠司机重按。

**关于 uss 日志"每次进 R 就 `epb 1→2`"**：那是**有驾驶帧到达时**（`epb_cmd=0` ⇒ e2e 显式写 `0.0f` = 释放）造成的，与 `A→R` 能保持住并不矛盾 —— 取决于"那一轮有没有驾驶帧"。

**③ 每次切换都清零，不给任何路径攒条件的机会。**
`cached_epb_cmd_` / `joystick_rx_seen_` / `mrc_cloud_` / `cached_drive_mode_` 在每次模式变化时被重置 ⇒ 上一轮攒到的都不作废重来（见 §11.3）。

### 12.3 两条把兜底路径堵死的代码（本轮新发现）

**新发现 1：PD 断链超时 → MRC1 的通道被硬关闭**（`e2e_control_v2.cc:436-446`）：

```cpp
// ── Path 2: R mode PD connection-loss timeout → MRC1 ──
if (driving_mode_ == 2) {
    const double pd_age = (now - last_pd_msg_time_).seconds();
    if (false && pd_age > kPdConnectionLossTimeoutSec && …) {   // ← 第一个条件就是 false
```

**新发现 2：手柄看门狗在"从没收到过手柄帧"时不武装**（`cloud_driving_vehicle.cpp` `ping_joystick()`）：

```cpp
if (cached_drive_mode_ != 2) return;
if (!joystick_rx_seen_.load() || last_ms <= 0) return;   // ★ 没收到过手柄帧 → 永不检测
gap = …; joy_sm_.on_tick(gap);                            // 这里才是真正的超时判定
```

而 `reset_joystick_monitor()` 会把 `joystick_rx_seen_` 清 false，它被调用的地方包括**进 R、离开 R、检测到 R→A、onTakeover、onRelease、断链重连**。

⇒ **反复切换期间 `joystick_rx_seen_` 被反复清零，而手柄又一直没发帧 ⇒ 看门狗从不触发 ⇒ `JOYSTICK_IDLE_TIMEOUT` 这个 MRC1 证据永远不上报。**
叠加：`/zeron/mrc/status` 被车端固定置 0（⇒ `mrc_status_pd_` 恒 0）、Path 2 被 `if(false)` 关、页面也没下发 MRC1 ⇒ **`effective_mrc` 恒为 MRC0(=1)** ⇒ **路径 ③ 永不成立**。

**最该报警的情形（手柄全程不在线）恰好是唯一不报警的情形。**

### 12.4 与截图那一帧的关系（它现在是"正例"，不是"波峰"）

`1790271881.58` 那一帧：`/zeron/e2e_control/driving_mode` = **`mode = 2`（R）**，三路 EPB 反馈都是 `1`。

⇒ **完全符合 §12.2**：R 模式在请求驻车（`ModReq=1 / Pos=100.4`）⇒ 手刹拉起 ⇒ 灯亮。
⇒ 所以这张截图不是"恰好被 VCU 保持住的波峰"，而是 **R 模式正常工作的样本** —— 它反证了"R 模式在释放"的旧结论是错的。

同一波里 `logical_control_info.ads_total_switch = false`（`1790271882.483`）：说明**该帧总闸是关的**（`Logical_T04_ADCU_EPB` 会走 `RestoreDefaultValueById` ⇒ `Pos=0`）。这与"R 模式在请求"不冲突，但说明**请求在亚秒级反复开关** —— 需要把 `ads_total_switch`、`ADCU_ParkingBrkCtrlPosReq`、`VCU_EPBParkBrkSt` 三条同刻叠轴才能看清（三个面板时间戳相差 ~0.9 s，不能直接并列比较）。

### 12.5 结论：不是显示问题，是 A 模式真的没请求驻车

**先排除显示层（用现场给的不对称本身）**：

- `A→R` 灯亮 / `R→A` 灯灭 ⇒ **灯会随模式变化** ⇒ 状态 WS 与 payload 都是通的（若 payload 断了，灯会**冻结**在某一状态不变，不会跟着模式走）；
- 页面状态 WS **不依赖控制会话**：`initWebSocket()`（`VehicleRemoteDeck.vue:5175`）只按 `deviceId` 建链，A 模式下仍在收 `chassis_status`；
- 页面判据是 `hudEpbOn = Number(vcuEpbParkBrkSts) === 1`（`:3663`），取数链见 §12.1。

⇒ **灯灭 = `vcu_epb_park_brk_st` 确实 ≠ 1 = 车端手刹确实没在拉起状态。**

| 层 | 问题 | 严重度 |
|---|---|---|
| **① 功能性缺陷（根因）** | **A 模式的 `out_msg_` 无法表达驻车请求** —— `epb_requested_mode` 恒 `0 = No Request`、`parking_brake_percent_cmd` 恒 0 ⇒ ADCU 在 A 模式对 VCU 说"我不请求驻车" | ★★★ 真机行为 |
| **② 责任缺口** | "离开 R 时驻车"全仓**无责任归属**（3 条路径全是条件触发，没有状态触发） | ★★★ 需求落空 |
| **③ 判据缺陷** | `=== 1` 把 `2`（正在释放）/`3`（正在拉起）过渡态也显示成"未拉起" —— 会**放大**现象、误导排查 | ★ 次要，建议修 |

**仍需 VCU 确认一句话**：`ADCU_EPBCtrlModReq = 0 (No Request)` 是否等于"ADCU 放弃 EPB 控制 ⇒ 请自行释放"？若 VCU 认这个语义，A 模式必然掉手刹，修法就必须在 e2e 侧把请求补回去（§12.6 第 0 条）。

### 12.6 最小改动（不碰制动逻辑，可独立上线）

| # | 改动 | 位置 | 风险 |
|---|---|---|---|
| **0** | **【根因】让 A 模式能表达驻车请求**：离开 R 且车速 ≈ 0 时，在 `out_msg_` 里给出 `epb_requested_mode = 生效等级` + `parking_brake_percent_cmd = 100.4`，并**停止**用 `SetDefaultValueForEpbControlInfo()` 无条件把它清零 —— 这是唯一能让 R→A 真的驻车的改法 | `e2e_control_v2.cc:671 / 586 / 808` + `TimerCallback` | 高（制动相关，需 e2e + 安全评审） |
| **0b** | **收干净残留值**：`SetDefaultValueForPDCtrl()` 一并清 `pd_ctrl_msg_.epb_requested_mode` / `parking_brake_percent_cmd`，避免"A→R 靠巧合有手刹" | `e2e_control_v2.cc:1096-1120` | 中（会改变现有 R 模式行为，需回归验证） |
| 1 | 判据纳入过渡态：`n === 1 \|\| n === 3` → 亮；或对 `2` 保持上一次状态以避免释放过程闪灭；或改用 `parking_brake_swt_st`（驻车**实际**状态） | `VehicleRemoteDeck.vue:3663/4160`、`detail/index.vue:2142/2430` | 极低（纯显示） |
| 2 | payload 补 `vcu_parking_brake_swt_st` / `cgw_epb_park_brk_st` / `cgw_parking_brake_swt_st`，支持交叉验证 | `cloud_driving_vehicle.cpp:1393` 附近 | 极低（只加上报） |
| 3 | 文案补全值域（现只写 `0=未拉起 1=拉起`） | `HudAuxStatusRow.vue:14` 等 tooltip | 零 |

---

## 13. 第四轮（2026-10-10）—— 最终根因（代码级收敛）

> 本轮**只做定位与核实，未修改任何代码**（按要求"暂时不用修"）。
> 本节**取代** §11.6、§12.2 的结论；§12.5 / §12.6 也需按 §13.3 / §13.6 补全 —— §12.5 只说了"A 段没请求"，**漏了"R 段缺总闸"这一半**。

### 13.1 排除 `ads_tasks`：所有车型配置都跑 v1

| 车型配置 | ads_tasks 启动命令 |
|---|---|
| `arch_tztek-orin` | `roslaunch ads_tasks ads_tasks.launch` |
| `arch_szsctech/ZSD-GQ-Data` | `ros2 launch ads_tasks ads_tasks.launch` |
| `arch_szsctech/ZSD-DP001` | 同上 |
| `arch_szsctech/ZSD-GQ-Test` | 同上 |
| `arch_szsctech/ZSD-DP002` | 同上 |

- `ads_tasks.launch` → `exec="ads_tasks_v1"`、`namespace="ads_tasks"`、参数 `cfg/cfg.yaml`
- 全仓**没有任何文件引用 `ads_tasks_v2.launch`**（只 grep 到它自己的定义文件）
- 两份 cfg 的发布话题都是绝对名 `/zeron/ads_tasks/task_info`（`cfg.yaml:7`、`cfg_v2.yaml:9`），与 e2e 的订阅名（`e2e_control_v2.cc:64`）一致 ⇒ **无命名/命名空间错配**
- v1 的 `UpdateControlOutput(enable)` **四字段同源同值**（`ads_tasks.cc:98-102`），`enable = (control_state_ == ACTIVE)`

⇒ **§11.6 的"v2 删了 `epb_control_active`"推断撤回。**

⚠️ 推论：**在 v1 下"`ads_total_switch/steer/long` 三 true + `epb_control_active` false"这个组合不可能由 ads_tasks 产生**（四字段同源）。截图里出现的这个组合只能有 §13.3 列的两条解释。

### 13.2 ★ 真正的缺口：`pd_ctrl_msg_.epb_control_active` 在"驾驶帧"路径没有写入点

`pd_ctrl_msg_.epb_control_active` 的**全部写入点只有 3 处**（`e2e_control_v2.cc`）：

| 行 | 代码 | 所在分支 |
|---|---|---|
| `:1110` | `pd_ctrl_msg_.epb_control_active = false;` | `SetDefaultValueForPDCtrl()`（R→A / 收到非 R 帧 / 刹车接管） |
| **`:1285`** | `pd_ctrl_msg_.epb_control_active = true;` | **`joystick_status != PD_DRIVING` 的"非驾驶帧"分支** |
| `:1383` | `// pd_ctrl_msg_.epb_control_active = true;` | **"驾驶帧"分支 —— 被注释掉了** |

而同一"驾驶帧"分支里，其它四个字段是**明确置 true 的**（`:1279-1282`）：

```cpp
pd_ctrl_msg_.ads_total_switch            = true;
pd_ctrl_msg_.longitudinal_control_active = true;
pd_ctrl_msg_.steer_control_active        = true;
pd_ctrl_msg_.body_control_active         = true;
// pd_ctrl_msg_.epb_control_active        ← :1383 被注释
```

⇒ **R 模式下 epb 总闸没有任何一处会置 `true`：**

1. 进 R 的**模式通知帧**（`joystick_status=0`）走"非驾驶帧"分支 ⇒ 会置 true ✅
2. 之后的**每一帧驾驶帧都不置位** ⇒ 沿用上一次的值
3. 一旦被 `SetDefaultValueForPDCtrl()` 清成 false（R→A 时），**驾驶帧永远救不回来**
4. `publish_pd_keepalive()` 发的 `PD_HEARTBEAT` **也不行** —— e2e 在 `PDrivingControlCallback` 开头就 `return`（`:1235-1241`），根本不碰 `pd_ctrl_msg_`

**⇒ 唯一出路是"重新切一次模式"（产生通知帧）。这就是"切好多次才正常"的机制；也解释了 e2e 重启后（`pd_ctrl_msg_` 全新 = false，且车端不会重发通知帧）为什么 R 也没手刹。**

### 13.3 两处缺口叠加 —— 最终根因

| 模式 | 发布的消息 | 总闸 `epb_control_active` | 驻车请求 `ModReq / Pos` |
|---|---|---|---|
| **R** | `pd_ctrl_msg_` | **缺** —— 驾驶帧路径无写入点（`:1383` 被注释）；只有"非驾驶帧"能打开，清掉后必须再切一次模式 | 有（页面 `epb_cmd=1` → `1 / 100.4`） |
| **A** | `out_msg_` | 有（ads_tasks v1 在 ACTIVE 时给 true） | **缺** —— `epb_requested_mode` 唯一写入点写 0（恒 `No Request`）；`Pos` 只有 PNC 转发才非 0 |

> **R→A 之后手刹起不来，是因为两段都断：R 段常常连总闸都没打开（e2e 缺陷），A 段则必然没有驻车请求（`out_msg_` 表达不出驻车）。**

**截图那个"三 true + `epb_control_active=false`"组合的两条解释**：

| # | 解释 | 判定 |
|---|---|---|
| 1 | 那帧是 **R 模式的 `pd_ctrl_msg_`**：`ads_total_switch/steer/long` 由 `:1279-1282` 置 true，`epb_control_active` 因 `:1383` 被注释而保持 false | **与 §13.2 完全吻合，最可能** |
| 2 | 那帧是 A 模式的 `out_msg_` ⇒ 说明 ads_tasks 真给了"三 true 一 false" ⇒ 但 v1 不可能（§13.1）⇒ 矛盾 ⇒ 须上車确认实际 launch | 需现场核实 |

**判据（一眼定死）**：看同刻 `logical_control_info.adcu_driving_mode_status` —— `0/1` ⇒ `out_msg_`；`2` ⇒ `pd_ctrl_msg_`。（`mrc_msg_` 的值是 `driving_mode_`，1 或 2。）

### 13.4 A 模式：只有 PNC 能"拉手刹"（需求侧）

| CAN 信号 | 源字段 | A 模式的值 | 谁写它 |
|---|---|---|---|
| `ADCU_EPBCtrlEnableSwt` | `epb_control_active` | true（ads_tasks v1 = ACTIVE）⇒ **总闸开** | `RecvAdsTasksInfo` |
| `ADCU_EPBCtrlModReq` | `epb_requested_mode` | **恒 `0` = No Request** | 唯一写入点 `SetDefaultValueForEpbControlInfo()` = 0 |
| `ADCU_ParkingBrkCtrlPosReq` | `parking_brake_percent_cmd` | **只有 PNC 给了 100.4 才非 0** | `:567` 从 PNC 继承 / `:586` 清 0 / `:674` 清 0 |

**PNC 什么时候给 100.4**（`truck_trailer_pnc/controller_node.py`）：

| 触发 | 位置 |
|---|---|
| 进入 `PARK` 阶段且等待 `PARK_EPB_DELAY_S = 1.3 s` 后 | `:782`（常量 `:57/59`） |
| 安全停车 / 紧急停车且 `_safety_park_brake_ready` | `:837 / :919 / :925` |
| **正常行驶** | **写 `0.0`**（`:754 / :904`） |

**即使 PNC 给了 100.4，还要同时满足 4 个条件**（否则 `:586` 会把 `Pos` 清 0）：

1. ADS 纵向活跃（`isAutoDrivingLongitudinalActive()`）
2. PNC 消息新鲜（`HasFreshTruckTrailerMsg()`，`kTruckTrailerMsgTimeoutSec = 1.0`）
3. 三个执行器都在 wire mode（`isLongActuatorEnterWireMode()`）
4. CAN 门：`ads_total_switch && epb_control_active`

⇒ **R→A 之后 PNC 处于正常行驶/待命状态，不会因为"切到 A"就去 PARK** ⇒ **手刹必然起不来**（不是偶发）。§5 已用日志确证该时段 **PNC 全程 IDLE**。

### 13.5 仍未确证 / 待办（均为“取证/确认”，不含代码改动）

| # | 事项 | 怎么查 |
|---|---|---|
| 1 | **【唯一外部依赖】VCU 对 `ADCU_EPBCtrlModReq = 0 (No Request)` 的语义** —— 是"放弃 EPB 控制、请自行释放"，还是"不门控、只看 `Pos`"？ | 问 VCU；或对比"PNC 请求 100.4"在 A 模式下成功/失败的 CAN 曲线 |
| 2 | 那一帧 `logical_control_info` 到底是 `pd_ctrl_msg_` 还是 `out_msg_` | 看同刻 `adcu_driving_mode_status`（0/1 ⇒ out；2 ⇒ pd） |
| 3 | R 模式下 `ADCU_EPBCtrlEnableSwt` 是否为 `Deactive` | CAN trace（这是 §13.2 的直接验证） |
| 4 | `/zeron/ads_tasks/task_info` 的四个字段（**已在 record_topics 里**） | 现场包；若出现"三 true 一 false"⇒ 必须上車确认实际 launch |
| 5 | 报障那几秒的 `vcu_epb_park_brk_st` 曲线 | 区分 §12.5 的两种可能（判据已由不对称性缩小） |

### 13.6 候选修法（**本轮均未实施**）

| # | 改动 | 位置 | 备注 |
|---|---|---|---|
| **R-1** | **取消 `:1383` 的注释**，或把 `epb_control_active` 的置位移到"R 分支"公共位置 | `e2e_control_v2.cc:1383`（或 `:1279` 附近） | **最小、最直接命中 R 段缺口** |
| R-2 | `SetDefaultValueForPDCtrl()` 一并清 `epb_requested_mode / parking_brake_percent_cmd`，消除"A→R 靠残留值" | `e2e_control_v2.cc:1096-1120` | 会改变现有 R 行为，需回归验证 |
| **A-1** | **让 A 模式能表达驻车**：离开 R 且车速 ≈ 0 时，在 `out_msg_` 里给出 `epb_requested_mode = 生效等级` + `parking_brake_percent_cmd = 100.4`，并停止无条件清零 | `e2e_control_v2.cc:671 / 586 / 674` + `TimerCallback` | 命中需求侧根因；需 e2e + 安全评审 |
| A-2 | 或由 **PNC** 把"离开远控"当一次 PARK 事件处理（复用 `PARK_EPB_DELAY_S`） | `controller_node.py` | 改动集中在 PNC |
| D | 修页面判据 / 补上报（纳入 `2`/`3` 过渡态；补 `cgw_*` 两路、`parking_brake_swt_st`） | `VehicleRemoteDeck.vue:3663/4160`、`cloud_driving_vehicle.cpp:1393` | 零风险，建议先做 |
| F | 恢复两条被堵死的兜底通道（`if (false && …)`、`joystick_rx_seen_` 前置条件） | `e2e_control_v2.cc:442`、`cloud_driving_vehicle.cpp` `ping_joystick()` | 需安全评审 |

---

## 附录 A · 本次会话另一条线的修复（云链路误判重连，已改代码）

与本主题无关但同期完成，记录以备追溯（详见对应提交）：

| 项 | 内容 | 文件 |
|---|---|---|
| A1 | 主循环 `sleep 100ms` → `5ms`（消除所有 wall timer 的 ~107 ms 量化；MRC1 实测 942 ms 的成因） | `ztd_cloud_driving/examples/cloud_driving_vehicle.cpp`（`main()`） |
| A2 | 帧体获得**独立 deadline**（原来与帧头共用 1 s 绝对 deadline，导致空闲链路上"帧头落在窗口末尾"即误判断链）；失败日志补 `received=X/Y`、`header_receive_us`、`body_receive_us`、`peer_closed`；帧头半读 → 判错位断链 | `cloud_driving_client.cpp` `_receive_message()` / `_socket_recv_all_until()` |
| A3 | 发送超时容忍：仅在**零字节写入**时按连续计数（3 次）判死；**已写入部分字节**仍立即断链（对端流已错位） | `cloud_driving_client.cpp` `_socket_send_all_until()` / `_handle_send_failure()` |
| A4 | `authenticated_` 拆为 `authenticated_` + `registered_`（`is_link_ready()` 需两者；AES 开关仍挂 `registered_`，线上行为不变） | `cloud_driving_client.hpp/.cpp` |
| A5 | `mrc_cloud_` 收敛：非零值只在远控会话中缓存（`in_remote_control_session()`）+ 重连清零 | `cloud_driving_vehicle.cpp` |
| A6 | MRC 证据源：`JOYSTICK_IDLE_TIMEOUT` 与 `CLOUD_PAGE_MRC1_ERROR` 由 `else if` 拆为两个独立 `if` | `cloud_driving_vehicle.cpp` |
| A7 | 重连策略：运行中失联**立即重连**，只有这一轮重新建链失败才退避 `connect_retry_interval_s` | `cloud_driving_vehicle.cpp`（`main()`） |
| A8 | 断链主动补发一帧 `R + PD_EXIT + brake`（`handle_link_loss()` → 复用 `release_remote_session`），让 e2e 走确定的"手柄失活"分支 | `cloud_driving_vehicle.cpp` |

> 上述改动**未编译验证**（本机无 ROS2/colcon），需在 aura 构建中确认。

## 附录 B · 关键检索命令

```bash
# 车端：R→A 与手刹缓存
grep -n '离开远控模式\|driveMode 缓存\|服务\|处理] MRC' cloud_driving_vehicle_*.log

# e2e：模式切换 / MRC / 驻车字段
grep -nE 'mode switched|MRC1 is triggering|MRC Recovery Check|MRC active result' e2e_control_*.log

# uss：EPB 释放（1→2）与制动压力
grep -n 'EPB release window started\|chassis received: epb=' uss_fusion_*.log

# ADS 任务层：状态与拒绝
grep -nE 'Transitioning from|Directly skipping|rejected notification' ads_foreman_*.log pnc_manager_*.log
```

第二轮新增（代码侧定位）：

```bash
# 【1】EPB 三个字段的写入点：只有这 3 处会写 epb_requested_mode
grep -n "epb_requested_mode" aura/src/control/e2e_control/src/e2e_control_v2.cc

# 【2】CAN 层总闸（决定整帧是否回默认）
grep -n "Logical_T04_ADCU_EPB" -A 22 aura/src/chassis_d_plus/src/data_process.cc

# 【3】DBC 真值表：等级语义 + 反馈值域（乱码时用 iconv -f GBK -t UTF-8 过一遍）
grep -h -E 'VAL_ .*(ADCU_EPBCtrlModReq|VCU_EPBParkBrkSt|CGW_EPBParkBrkSt|ParkingBrakeSwtSts)' \
  aura/src/chassis_d_plus/cfg/D_PLUS_VCU_CGW_A1D1_V2.5_20260423.dbc

# 【4】CGW 那两路是否有人消费（预期：只有定义 + 生产，无消费者）
grep -rn "cgw_epb_park_brk_st\|cgw_parking_brake_swt_st" --include='*.cc' --include='*.py' --include='*.vue' .

# 【5】ads_tasks v1/v2 的 epb_control_active 差异（v2 缺这一行）
grep -rn "epb_control_active" aura/src/ads_tasks/

# 【6】确认车上跑的是哪个 launch（预期 ads_tasks_v1）
grep -rn "ads_tasks" aura/src/system_config/configs/*/aura.yaml
```

第三轮新增（页面灯判据 + 兜底通道）：

```bash
# 【7】页面手刹灯的判据（只有 ===1 才亮）
grep -rn "hudEpbOn\|vcuEpbParkBrkSts" zeron-cloud-web/src/modules/parallel-driving-manager-ui/

# 【8】PD 断链超时 → MRC1 是否被关闭（预期看到 if (false && …)）
grep -n "Path 2: R mode PD connection-loss timeout" -A 12 \
  aura/src/control/e2e_control/src/e2e_control_v2.cc

# 【9】手柄看门狗是否被 joystick_rx_seen_ 挡住
grep -n "joystick_rx_seen_" aura/src/ztd/ztd_network/ztd_cloud_driving/examples/cloud_driving_vehicle.cpp

# 【10】epb_cmd==0 是"显式释放"还是"无操作"
grep -n "epb_requested_mode" -B 3 -A 4 aura/src/control/e2e_control/src/e2e_control_v2.cc
```

CAN trace 上建议同时加载的信号（按重要性）：

```
ADCU_EPBCtrlEnableSwt          # 总闸
ADCU_EPBCtrlModReq             # ★ 等级（0/1/2/3）—— 第一、二轮都缺这个
ADCU_ParkingBrkCtrlPosReq      # 拉多少（100.4 = Set；0 = NotSet/释放）
ADCU_DrivingModeStatus         # 当时模式
VCU_EPBParkBrkSt               # ★ VCU 反馈（页面灯读的就是它）
VCU_ParkingBrakeSwtSts         # VCU 实际驻车状态
CGW_EPBParkBrkSt               # CGW 反馈（无人消费，但用于对照）
CGW_ParkingBrakeSwtSts         # CGW 实际驻车状态
```

⚠️ 分析"页面灯不亮"时，**不要用 Foxglove 里的峰值时刻**：要取**报障那几秒**的 `VCU_EPBParkBrkSt` 曲线，看它是 `0` / `2` / `3` 还是稳定在 `1`（见 §12.5 的二选一）。

第四轮新增（§13：两处缺口定位与配置核实）：

```bash
# 【11】ads_tasks 到底跑哪个版本（预期：全部是 ads_tasks.launch = v1）
cd aura/src/system_config/configs && grep -rn "ads_tasks.*\.launch" --include='aura.yaml' .
grep -rn "ads_tasks_v2" aura/src/ --include='*.yaml' --include='*.launch'   # 预期：只有定义文件本身

# 【12】发布/订阅话题名是否一致（预期都是绝对名 /zeron/ads_tasks/task_info）
grep -n "pub_ads_tasks_info_name" aura/src/ads_tasks/cfg/cfg.yaml aura/src/ads_tasks/cfg/cfg_v2.yaml

# 【13】★ R 段缺口的直接证据：pd_ctrl_msg_.epb_control_active 的全部写入点（预期只有 3 处）
grep -n "pd_ctrl_msg_.epb_control_active" aura/src/control/e2e_control/src/e2e_control_v2.cc
#   预期：1110 = false（SetDefaultValueForPDCtrl）
#         1285 = true （仅“非驾驶帧”分支）
#         1383 = 被注释掉（就在“驾驶帧”分支里）★

# 【14】A 段缺口的直接证据：out_msg_.epb_requested_mode 的写入点（预期只有一处，写 0）
grep -n "out_msg_.epb_requested_mode\|out_msg_.parking_brake_percent_cmd" aura/src/control/e2e_control/src/e2e_control_v2.cc
```

分析时报障时刻必须同时看的三个字段：

```
logical_control_info.adcu_driving_mode_status    # ★ 0/1 ⇒ out_msg_(A/M) ; 2 ⇒ pd_ctrl_msg_(R)
logical_control_info.epb_control_active          # 总闸
logical_control_info.epb_requested_mode          # 等级位（A 模式恒 0）
logical_control_info.parking_brake_percent_cmd   # 拉多少（A 模式只靠 PNC）
```
