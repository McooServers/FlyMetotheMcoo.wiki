# 物理参数调校与示例模板

本页列出 26 个 Immersive Aircraft 物理键、平台扩展键、六种飞行剖面与三种地面剖面的差异，并提供双翼机、竹跃机、直升机、航天器与地面载具的配置示例。

> 物理方程来自 ImmersiveAircraft 26.2（GPL-3.0）的移植。平台只把差异参数化，不会按载具 ID
> 写特判。

---

## 1. 物理键总表

### 1.1 26 个 IA 物理键

| 键 | 默认值 | 建议范围 | 单位 | 含义与调校建议 |
| :--- | ---: | :--- | :--- | :--- |
| `engineSpeed` | `0.0` | `0.0`–`1.0` | 系数 | 最大前进速度 ≈ `engineSpeed × 500` 格/秒；推力与油门平方相关 |
| `verticalSpeed` | `0.0` | `0.0`–`1.0` | 格/tick | 旋翼/浮空垂直推力；`ROTORCRAFT` / `AIRSHIP` / `QUADCOPTER` 使用 |
| `yawSpeed` | `0.0` | `0.0`–`20.0` | 度/tick | 偏航角速度；越大转弯越灵敏 |
| `pitchSpeed` | `0.0` | `0.0`–`20.0` | 度/tick | 离地后的俯仰角速度 |
| `pushSpeed` | `0.0` | `0.0`–`1.0` | 格/tick | 地面低速推进/倒车辅助 |
| `brakeFactor` | `0.95` | `0.0`–`1.0` | 比例 | 刹车后速度保留比例；`1.0` 表示几乎不减速 |
| `acceleration` | `1.0` | `0.05`–`10.0` | 倍率 | 引擎响应速度；越小越“肉” |
| `durability` | `1.0` | `0.1`–`100.0` | 除数 | IA 兼容字段；当前平台的碰撞伤害由 `limits.collision_*` 控制，不按此键缩放 |
| `fireResistance` | `0.0` | `0.0`–`1.0` | 比例 | IA 兼容字段；当前平台未实现独立的火焰伤害路径，保留解析 |
| `fuel` | `1.0` | `0.0`–`100.0` | 倍率 | IA 旧燃料倍率；启用 `blocks_per_fuel` 后**不影响实际耗油** |
| `friction` | `0.015` | `0.0`–`1.0` | 比例 | 速度与机头对齐阻力；越大越“粘” |
| `glideFactor` | `0.0` | `0.0`–`1.0` | 比例 | 下降换前向速度的滑翔增益 |
| `lift` | `0.0` | `0.0`–`1.0` | 比例 | 速度向机头方向重定向的升力 |
| `rollFactor` | `0.0` | `0.0`–`90.0` | 倍率 | 横向输入产生的滚转角 |
| `groundPitch` | `0.0` | `0.0`–`30.0` | 度 | 地面姿态回正强度 |
| `stabilizer` | `0.0` | `0.0`–`1.0` | 比例 | 每 tick 俯仰稳定衰减 |
| `wind` | `0.0` | `0.0`–`1.0` | 敏感度 | 天气/速度风扰动 |
| `mass` | `1.0` | `0.1`–`100.0` | 惯量 | 风扰动噪声的时间尺度分母；越大越稳 |
| `hud` | `-1.0` | `-1.0`–`1.0` | 开关 | IA 驾驶舱 HUD 兼容字段；平台不启用 |
| `dials` | `-1.0` | `-1.0`–`1.0` | 开关 | IA 仪表盘兼容字段；平台不启用 |
| `groundFriction` | `0.95` | `0.0`–`1.0` | 比例 | 地面速度衰减 |
| `waterFriction` | `0.9` | `0.0`–`1.0` | 比例 | 水中速度衰减 |
| `lavaFriction` | `0.7` | `0.0`–`1.0` | 比例 | 岩浆速度衰减 |
| `rotationDecay` | `0.97` | `0.0`–`1.0` | 比例 | 输入插值旋转衰减 |
| `horizontalDecay` | `0.97` | `0.0`–`1.0` | 比例 | 水平速度每 tick 衰减；越接近 1 惯性越大 |
| `verticalDecay` | `0.97` | `0.0`–`1.0` | 比例 | 垂直速度每 tick 衰减 |

### 1.2 常见“写了但无效”的键

以下键在 IA 26.2 数据文件中出现过，但**不是** `VehicleStat` 的真实键，平台会按未知键警告并
忽略：

- `driftDrag`
- `maxRoll`
- `maxPitch`
- `fuelConsumption`
- `fraction`（IA 官方竹跃机数据中的拼写错误）
- `wasterFriction`（同上）

另外，`durability`、`fireResistance`、`hud`、`dials` 是真实的 IA 兼容键，但当前平台求解器
不读取它们（承伤由 `limits` 碰撞参数控制，HUD/仪表盘由平台自己的 HUD 取代）。保留它们不会
报错，但也不会改变手感。

### 1.3 平台扩展键（写在 `properties`）

| 键 | 默认值 | 范围 | 单位 | 含义与调校建议 |
| :--- | ---: | :--- | :--- | :--- |
| `helicopterAutoThrottle` | `0.0` | `0` / `1` | 开关 | `1`：有驾驶员时自动把油门从 0 平滑升到 100%，无人时目标回 0 |
| `helicopterSpinUpSeconds` | `2.5` | `0.05`–`30` | 秒 | 自动油门 0 → 100% 的爬升时长 |
| `helicopterTiltResponse` | `1.0` | `0.1`–`4` | 倍率 | `HELICOPTER` 的俯仰/滚转姿态响应 |
| `helicopterStrafeSpeed` | `0.0` | `0`–`1` | 系数 | 横向移动速度；`0` 表示只保留前飞 |
| `helicopterForwardBoost` | `1.0` | `0.1`–`4` | 倍率 | 直升机前飞推力倍率 |
| `helicopterBrakeAcceleration` | `10.0` | `2`–`24` | m/s² | 松杆速度反馈的最大制动加速度。纵向使用配置上限的 85%，侧向使用 100% |
| `helicopterAttitudeDamping` | `0.90` | `0.35`–`0.95` | 阻尼比 | 松杆姿态参考的阻尼比，较低值允许更明显的回摆 |
| `helicopterClimbSpeed` | `5.5` | `0.5`–`16` | m/s | 普通模式满输入目标爬升速度 |
| `helicopterDescentSpeed` | `4.5` | `0.5`–`16` | m/s | 普通模式满输入目标下降速度 |
| `groundTaxiSpeed` | 不配置 | `0`–`20` | m/s | 地面零油门稳态滑行速度；JSON 写作 `ground_taxi_speed`，推荐放在 `physics`，放在 `properties` 也会识别 |

- 直升机未启用 `helicopterAutoThrottle` 时，驾驶员上车后目标转速直接设为满转，实际功率按引擎响应逐步上升。
- 表中的制动、阻尼和升降速度设置用于普通直升机。普通俯仰与侧倾在按键、反打和松键时限制角速度及其变化，松手后按余速反倾制动并收平。已协商特技通道的附属可单独控制机身轴和左右横移，见[飞控 API](Flight-Control-API#轴单位与能力)。
- `helicopterStrafeSpeed` 大于零的直升机在工作功率下允许侧移。低速给侧移更多操控量，高速给偏航更多操控量。

### 1.4 `physics` 平台扩展键

```jsonc
"physics": {
  "engine_reaction_speed": 72.0,
  "ground_taxi_speed": 4.5,
  "takeoff_roll_distance": 28,
  "landing_brake_distance": 42
}
```

| 键 | 默认值 | 范围 | 单位 | 说明 |
| :--- | ---: | :--- | :--- | :--- |
| `engine_reaction_speed` | `0` | `0`–`1000` | 系数 | 引擎功率响应速度；`<= 0` 时沿用 `acceleration` 推导公式 |
| `ground_taxi_speed` | 不配置 | `0`–`20` | m/s | 地面零油门稳态滑行速度；不配置则沿用旧 `pushSpeed` 公式 |
| `takeoff_roll_distance` | 不配置 | `1`–`1024` | 格 | 固定翼在干燥平地从静止全油门到抬轮的标称距离 |
| `landing_brake_distance` | 不配置 | `1`–`1024` | 格 | 固定翼以参考速度触地后全刹至停稳的标称距离 |

- 表中字段可和原有 `properties` 一起声明。`engineSpeed`、`rollFactor` 等 IA 旧键应写在 `properties`。
- `engine_reaction_speed` 的读取优先级：`physics.engine_reaction_speed` >
  `properties.engine_reaction_speed`；
- `ground_taxi_speed` 配置后，地面前进/后退会平滑收敛到该速度，每 tick 最大变化
  `0.4 m/s`，稳态不受 `groundFriction` / `horizontalDecay` 影响；
- `ground_taxi_speed = 0.0` 表示地面前后输入严格不产生水平位移，适合“旋翼工作时不能自行
  前滑”的直升机。

---

## 2. 飞行与地面剖面

`flight_profile` 只作用于 `type = AIR`；地面载具使用独立的 `ground.profile`：

| 剖面 | 核心差异 | 适合 | 起手参数来源 |
| :--- | :--- | :--- | :--- |
| `AIRPLANE` | 前进速度产生升力；滑翔明显；地面需要推力 | 双翼机、轻型飞机 | IA `biplane` |
| `ROTORCRAFT` | `verticalSpeed` 提供垂直推力；可低速爬升 | 旋翼机、直升机 | IA `gyrodyne` |
| `AIRSHIP` | 垂直浮力 + 极慢引擎响应；滚转小 | 飞艇、浮空船 | IA `airship` |
| `QUADCOPTER` | 输入步进更细；姿态控制独立；低速灵活 | 四轴、无人机 | IA `quadrocopter` |
| `HELICOPTER` | 自动油门/总距、姿态响应、侧移与前飞增益；低速悬停稳定 | 直升机 | 平台 `HELICOPTER` 剖面 + `helicopter*` 扩展键 |
| `SPACESHIP` | 独立升降、推进、倒车与横移，松开输入后减速悬停 | 航天器 | 水滴样例 |

### 2.1 `AIRPLANE` 推荐起手

```jsonc
"properties": {
  "fuel": 1.25,
  "yawSpeed": 5.0,
  "pitchSpeed": 4.0,
  "engineSpeed": 0.0275,
  "friction": 0.001,
  "horizontalDecay": 0.995,
  "verticalDecay": 0.995,
  "groundFriction": 0.85,
  "brakeFactor": 0.98,
  "pushSpeed": 0.03,
  "glideFactor": 0.05,
  "lift": 0.15,
  "rollFactor": 45.0,
  "groundPitch": 4.0,
  "wind": 0.025,
  "mass": 1.0
}
```

### 2.2 `ROTORCRAFT` 推荐起手

```jsonc
"properties": {
  "stabilizer": 0.3,
  "yawSpeed": 5.0,
  "pitchSpeed": 5.0,
  "engineSpeed": 0.3,
  "pushSpeed": 0.3,
  "verticalSpeed": 0.04,
  "lift": 0.1,
  "rollFactor": 30.0,
  "wind": 0.05,
  "mass": 4.0,
  "groundFriction": 0.8,
  "horizontalDecay": 0.925,
  "verticalDecay": 0.9
}
```

### 2.3 `AIRSHIP` 推荐起手

```jsonc
"properties": {
  "stabilizer": 0.1,
  "yawSpeed": 5.0,
  "engineSpeed": 0.02,
  "verticalSpeed": 0.025,
  "glideFactor": 0.0,
  "lift": 0.1,
  "rollFactor": 5.0,
  "wind": 0.05,
  "mass": 3.0,
  "groundFriction": 0.5,
  "horizontalDecay": 0.97,
  "verticalDecay": 0.925
}
```

### 2.4 `QUADCOPTER` 推荐起手

```jsonc
"properties": {
  "fuel": 0.5,
  "stabilizer": 0.1,
  "yawSpeed": 0.15,
  "pitchSpeed": 1.5,
  "engineSpeed": 0.0325,
  "verticalSpeed": 0.0325,
  "glideFactor": 0.0,
  "lift": 0.1,
  "rollFactor": 15.0,
  "wind": 0.0125,
  "mass": 1.0,
  "groundFriction": 0.25,
  "horizontalDecay": 0.9,
  "verticalDecay": 0.8
}
```

### 2.5 `HELICOPTER` 推荐起手与调校

下面是一段可直接复制的通用直升机配置（`vehicle.jsonc` 片段），包含物理键、自动油门、
地面滑行与三个执行器区块：

```jsonc
{
  "flight_profile": "HELICOPTER",

  "properties": {
    "engineSpeed": 0.026,
    "verticalSpeed": 0.035,
    "yawSpeed": 2.15,
    "pitchSpeed": 1.5,
    "rollFactor": 18.0,
    "acceleration": 1.2,
    "mass": 2.0,
    "groundFriction": 0.9,
    "horizontalDecay": 0.94,
    "verticalDecay": 0.9,
    "helicopterAutoThrottle": 1.0,
    "helicopterSpinUpSeconds": 2.5,
    "helicopterTiltResponse": 1.35,
    "helicopterStrafeSpeed": 0.045,
    "helicopterForwardBoost": 1.2
  },

  "physics": {
    "engine_reaction_speed": 64.0,
    "ground_taxi_speed": 0.0
  },

  "actuators": {
    "doors": [
      {
        "id": "left",
        "variable": "door_l",
        "move_ticks": 10,
        "reach": 3.0,
        "closed_hitbox": { "center": [0.0, 0.8, 0.0], "half": [0.4, 0.6, 0.2] },
        "open_hitbox": { "center": [0.1, 0.9, 0.5], "half": [0.5, 0.7, 0.3] },
        "auto_close_on_mount": true,
        "auto_close_on_engine_start": true
      }
    ],
    "landing_gear": {
      "enabled": true,
      "deployed_by_default": true,
      "move_ticks": 10
    },
    "lights": {
      "enabled": true,
      "default_on": false,
      "definition_file": "lights/lights.json",
      "lod_distance": 96.0
    }
  }
}
```

调校顺序建议：

1. **先定悬停**：`verticalSpeed` 决定总距推力，中型机可从 `0.03`–`0.04` 起手；太小提不起来，
   太大轻点 `Space` 就窜高。
2. **再定油门手感**：`helicopterAutoThrottle = 1` 时用 `helicopterSpinUpSeconds` 控制升速，
   `2`–`4` 秒较自然；想要手动油门就设为 `0`。
3. **姿态响应**：`helicopterTiltResponse` 建议 `1.2`–`1.5`；`rollFactor` 建议 `12`–`25`，
   过大时 `A`/`D` 会像战斗机一样翻滚。
4. **平移**：`helicopterStrafeSpeed` `0.03`–`0.06` 提供轻微侧移；`helicopterForwardBoost`
   `1.1`–`1.3` 让前飞更果断。前飞需要先建立较高功率。
5. **地面**：`ground_taxi_speed = 0.0` 可确保旋翼工作时直升机不会自行前滑；需要地面滑行时改成
   `3`–`6`。
6. **音效**：用 `sound.loop_profile.bands` 的 `center` 对应不同功率区间（例如 0.2/0.5/0.8），
   让悬停、爬升与巡航听到不同的音层。

> 以上数据中，2.1–2.4 来自 IA 26.2 官方数据，2.5 是平台扩展的通用起手值。先复制一份能飞的
> 参数，再一次只改一个值，每次改完都进游戏试飞。

### 2.6 `SPACESHIP` 配置

在 `type: AIR` 的载具定义中设置 `flight_profile: SPACESHIP`，并在 `properties` 中配置以下数值。

| 键 | 默认 | 范围 | 单位 |
| --- | ---: | ---: | --- |
| `spaceshipForwardSpeed` | 45 | 0.5–55 | m/s |
| `spaceshipReverseSpeed` | 10 | 0.5–55 | m/s |
| `spaceshipStrafeSpeed` | 10 | 0.5–55 | m/s |
| `spaceshipVerticalSpeed` | 8 | 0.5–30 | m/s |
| `spaceshipAcceleration` | 42 | 1–100 | m/s² |
| `spaceshipBraking` | 36 | 1–100 | m/s² |

加力只提高正向推进目标。多方向输入会先合成速度向量，再按平台 55 m/s 上限等比缩放。为扩展操控设置有限且为正的 `yawSpeed`、`pitchSpeed` 和 `rollFactor`。航空器速度灯可使用亮度变量 `flight_speed`，它在地面或遥测无效时为 0，离地速度从 0 到 8 m/s 时从 0 线性增至 1。模型可用 `meta.fly_hide_in_first_person: true` 在驾驶员第一人称隐藏机身、灯和尾迹。

水滴的完整配置和可编辑模型见[对应源码](https://github.com/McooServers/FlyMetotheMcoo/tree/v26.43.83%2B26.2/examples/droplet)。

### 2.7 地面载具三剖面

`type = "GROUND"` 使用 `ground` 节，整节省略时按 `STREET` 模板。下表是 `GroundPhysicsConfig.java` 的默认值对比；任意字段都可以在同一节内覆盖，完整字段见[配置字典](Vehicle-Config-Reference#21-ground--地面物理)。

| 参数 | `STREET` | `RACE` | `OFFROAD` | 说明 |
| :--- | ---: | ---: | ---: | :--- |
| `step_height` | 0.5 | 0.0 | 1.0 | 半砖/楼梯、平地、整格攀爬 |
| `max_forward_speed` | 28 | 36 | 21 | m/s |
| `max_reverse_speed` | 8 | 9 | 7.5 | m/s |
| `acceleration` | 7.5 | 9.5 | 5.8 | m/s² |
| `braking` | 14 | 17 | 12.5 | m/s² |
| `engine_braking` | 1.6 | 2.0 | 1.8 | m/s² |
| `handbrake_decel` | 11 | 10 | 12 | m/s² |
| `turn_rate_max` | 90 | 105 | 78 | °/s |
| `turn_rate_high_speed_factor` | 0.55 | 0.60 | 0.48 | 高速转向衰减 |
| `steering_smoothing` | 0.35 | 0.42 | 0.28 | 转向平滑 |
| `grip` | 0.90 | 0.88 | 0.82 | 正常横向抓地 |
| `drift_grip` | 0.52 | 0.34 | 0.48 | 手刹横向抓地 |
| `drift_yaw_gain` | 1.25 | 1.45 | 1.18 | 漂移转向增益（纯耗散） |
| `suspension_travel` | 0.14 | 0.08 | 0.36 | 悬挂行程（格） |
| `suspension_stiffness` / `suspension_damping` | 0.55 / 0.78 | 0.85 / 0.92 | 0.28 / 0.66 | 悬挂弹簧刚度 / 阻尼（`[0.05, 1]`） |
| `body_pitch_factor` / `body_roll_factor` | 0.45 / 0.55 | 0.35 / 0.40 | 0.36 / 0.42 | 动态俯仰 / 侧倾 |
| `mass_kg` | 1300 | 1150 | 1650 | kg |
| `rolling_resistance` / `drag_coefficient` | 0.018 / 0.42 | 0.015 / 0.35 | 0.025 / 0.55 | 滚阻 / 风阻 |
| `surface_friction_sensitivity` | 0.85 | 1.0 | 0.45 | 方块摩擦差异敏感度 |
| `launch_speed_ratio` | 0.38 | 0.48 | 0.30 | 满蓄力弹射初速占极速比例 |

调校建议：

- **先对齐模型与轮位**：`wheel_positions` 的 `y` 是轮轴中心高度，实际载具包通常取 `wheel_radius`；四轮顺序为 FL/FR/RL/RR，车头 `+Z`。轮位与实际轮组偏差过大会让姿态、悬挂和接地判定失真。
- **台阶高度**：`step_height` 是权威 step-up 上限。`RACE` 的 `0.0` 表示完全不能上台阶；`STREET` 可上 0.5 格半砖/楼梯；`OFFROAD` 可上 1.0 格整格。高速越障由求解器的子步进保证，不靠放大碰撞箱。
- **踏板分工**：`W` 只给前进油门，`Space` 是专用脚刹（线性刹停、不触发漂移、不自动倒车），`S` 是脚刹并在停稳后转倒车；调校 `braking` 与 `engine_braking` 时先分别验证脚刹刹停距离和松油门滑行，避免把两种减速度混在一起。
- **抓地与漂移**：`grip` 越低越容易侧滑；`drift_grip` 只在手刹时生效，`drift_yaw_gain` 只放大漂移转向，不提供额外推力。`Left Shift` 是纯手刹而非刹车：按住 `W + Shift` 会保留漂移动量，松开后 `driftCarryover` 保留侧向惯性，约 1.25 秒自然回抓。想让连续漂移更顺，优先微调 `drift_grip`，不要靠提高 `drift_yaw_gain` 硬拽车头。
- **极速与转向**：提高 `max_forward_speed` 时，建议同步降低 `turn_rate_high_speed_factor` 或提高 `grip`，避免高速转向过于敏感。LI 级本地驾驶员使用 `1.4 tick` 低延迟回放，调校「转向灵敏」会以 ±70% 权重改变转向机响应。
- **悬挂与动态姿态**：`suspension_travel` 控制车轮上下行程，`suspension_stiffness` 与 `suspension_damping` 控制二阶弹簧-阻尼的软硬与回弹（`OFFROAD` 偏软吸震、`RACE` 紧致硬朗，`STREET` 居中）；跨台阶时客户端还会按剖面同步叠加纯视觉世界 Y 吸震；`body_pitch_factor` / `body_roll_factor` 只改变加速抬头、刹车点头和过弯侧倾的视觉载荷，不改变轨迹。
- **弹射起步**：`launch_speed_ratio` 建议保持在 0.30–0.50；超过 0.7 会被拒绝。原地按住 `W + Space` 或 `W + Shift` 均可蓄力，`launch_charge_seconds` 默认 1.5 秒，缩短会让弹射更突然。
- **地形与摩擦**：`surface_friction_sensitivity` 放大不同方块摩擦系数的影响；`OFFROAD` 较低，铺装路与草地的差异更柔和。
- **调校流程**：一次只改一个值，`/flymetothemcoo reload` 后收纳并重新召唤载具，再实测直线加速、`Space` 脚刹刹停、半砖/整格台阶、`W + Shift` 连续漂移、松手刹惯性延续与弹射起步。

### 2.8 高级调校与传动（29 轴 / 5 轴）

载具包可以只声明可调范围，把具体数值交给玩家在游戏内的「高级改装工坊」调整。地面每辆实例最多 29 轴，航空 5 轴；所有调校都由服务端按包边界重新校验后持久化。

#### 2.8.1 `ground.tuning_bounds` — 地面 5 轴基础边界

```jsonc
"ground": {
  "tuning_bounds": {
    "gear_ratio": [-0.5, 0.5],
    "drift_balance": [-0.4, 0.6],
    "brake_bias": [-0.3, 0.3],
    "suspension": [-0.2, 0.2],
    "steering_ratio": [0.0, 0.0]
  }
}
```

- 每个轴是闭合 `[min, max]`，取值 `[-1, 1]` 且 `min <= max`；`[0, 0]` 表示锁定。
- 缺省轴继承 `ground.profile` 的默认子区间；完全不写 `tuning_bounds` 的旧包行为不变。
- 21 个高级轴（胎压、低扭、外倾/束角、防倾杆、弹簧、压缩/回弹、车高、下压力、刹车偏置/力度、LSD 预载）通过工坊调节，但同样受 `drivetrain` 与载具类型约束。

#### 2.8.2 `ground.drivetrain` — 驱动形式与限滑差速器

```jsonc
"ground": {
  "drivetrain": {
    "layout": "AWD",
    "front_torque_ratio": 0.4,
    "lsd_accel": 0.3,
    "lsd_coast": 0.15
  }
}
```

| 字段 | 类型 | 默认 | 范围 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `layout` | string | 必填 | `FWD` / `RWD` / `AWD` | 驱动布局 |
| `front_torque_ratio` | float | `0.5` | `[0.05, 0.95]` | **仅 AWD 可写**，前轴扭矩占比 |
| `lsd_accel` | float | `0` | `[0, 1]` | 加速时限滑锁止，`0` 为开放式差速器 |
| `lsd_coast` | float | `0` | `[0, 1]` | 滑行时限滑锁止 |

- 未声明该块的旧包保持原有单一驱动行为；声明后 `GroundPhysicsSolver` 按四轮附着与限滑差速结算有效驱动力与左右偏航力矩。
- `FWD`/`RWD` 不得写 `front_torque_ratio`（固定为 1/0）；写错会以 `GROUND_INVALID` 整包拒绝。
- 工坊的「驱动与差速器」模块只在声明 `drivetrain` 后出现；AWD 额外开放前轴扭矩分配，LSD 轴对三种布局均开放。

#### 2.8.3 `physics.tuning_bounds` — 航空 5 轴边界

```jsonc
"physics": {
  "tuning_bounds": {
    "gear_ratio": [-0.4, 0.4],
    "drift_balance": [-0.5, 0.5],
    "brake_bias": [-0.3, 0.3],
    "suspension": [-0.4, 0.4],
    "steering_ratio": [-0.2, 0.2]
  }
}
```

- 语法与 `ground.tuning_bounds` 完全一致；缺省按 `flight_profile` 使用内置保守模板。
- 5 轴在 `AIRPLANE`/`AIRSHIP`、旋翼/直升机、`SPACESHIP` 三类剖面下语义不同，详见[飞行附属 API](Flight-Control-API#航空性能调教与外部编辑器api-19)。
- 航空实例的 3 个差速器轴始终归零；`reload` 收窄边界后已有调校会自动 clamp。

#### 2.8.4 持久化与分享

调校按**每辆载具实例**写入世界 `SavedData`，不是包内数据。玩家可在工坊导出 `.txt`/`.json`/`.jsonc` 预设到 `config/flymetothemcoo/tunings/<vehicle_id>/`，或使用 `FMTM2:`（兼容 `FMTM1:`）剪贴板分享码跨服分享。原厂 `STOCK` 与未调校状态零偏差。

---

## 3. 调校方法

### 3.1 先定“极速”

`engineSpeed` 决定上限：

```text
理论最大速度 ≈ engineSpeed × 500 格/秒
```

例如：

| `engineSpeed` | 理论极速 |
| ---: | ---: |
| `0.02` | 10 格/秒 |
| `0.0275` | 13.75 格/秒 |
| `0.04` | 20 格/秒 |

先定极速，再调加速与阻力。

### 3.2 再定“响应”

| 目标 | 调整 |
| :--- | :--- |
| 起步更快 | 提高 `acceleration` |
| 更“重” | 降低 `acceleration`，提高 `mass` |
| 转弯更快 | 提高 `yawSpeed`，适度提高 `rollFactor` |
| 更稳 | 提高 `stabilizer`，降低 `wind` |
| 滑翔更远 | 提高 `glideFactor`、`lift` |
| 固定翼落地后更快停稳 | 缩短 `physics.landing_brake_distance` |
| 空中收油或沿用 IA 地面刹车时更快减速 | 降低 `brakeFactor` |
| 惯性更大 | `horizontalDecay` / `verticalDecay` 更接近 1 |

### 3.3 最后定“容错”

- 新手向：`collision_safe_speed` 调高（如 7–10），`collision_damage_scale` 调低；
- 硬核向：`collision_safe_speed` 调低，`collision_damage_scale` 调高；
- 完全不受伤：`collision_damage_scale = 0`；
- 任何撞击都受伤：`collision_safe_speed = 0`。

### 3.4 燃料续航

```text
满油续航 = fuel_system.capacity × fuel_system.blocks_per_fuel 格
```

例如 `capacity = 100`、`blocks_per_fuel = 40` → 理论 4000 格。

注意：`properties.fuel` 在启用 `blocks_per_fuel` 后不再影响耗油；真正的耗油由
`blocks_per_fuel` 决定。

### 3.5 固定翼跑道调校

在干燥平地测试从静止加到全油门的滑跑，并在抬轮参考速度附近接地后持续全刹。可先用 `d = v² / (2a)` 估算距离，其中 `v` 为测试速度，`a` 为目标加减速度。成品需要按游戏内实跑调校。发行附带的示例包使用以下值。

| 示例包 | 起飞滑跑（格） | 落地全刹（格） |
| :--- | ---: | ---: |
| `双翼机_v1.1.0.zip` | 28 | 42 |
| `竹跃机_v1.1.0.zip` | 20 | 28 |

以更高速度接地时，应留出更长的全刹空间。 [参考速度与热加载规则](Vehicle-Config-Reference#201-固定翼起降距离)

---

## 4. 完整示例一：双翼机

### 4.1 `manifest.json`

```json
{
  "pack_format": 1,
  "pack_id": "example_biplane",
  "version": "1.0.0",
  "name": "Biplane Pack",
  "author": "McooServers / ImmersiveAircraft",
  "license": "GPL-3.0-only",
  "vehicle_type": "AIR",
  "entry": "vehicle.jsonc",
  "minecraft_version": "26.2",
  "description": "A classic biplane with balanced handling."
}
```

### 4.2 `vehicle.jsonc`

```jsonc
{
  // 定义格式版本
  "schema_version": 4,

  // 命名空间必须与 manifest.pack_id 一致
  "id": "example_biplane:biplane",
  "type": "AIR",
  "flight_profile": "AIRPLANE",

  // 显示信息：优先读取 lang/zh_cn.json 中的 name_key
  "display": {
    "name": "Biplane",
    "name_key": "vehicle.example_biplane.biplane.name",
    "description": "A balanced classic biplane.",
    "description_key": "vehicle.example_biplane.biplane.description"
  },

  // 模型与纹理
  "model": {
    "file": "biplane.bbmodel",
    "textures": [
      { "name": "biplane.png", "file": "biplane.png" }
    ],
    "scale": 1.0,
    "lod_distance": 48.0
  },

  // 原版代理实体：AIR 必须使用幼年快乐恶魂
  "proxy": {
    "entity": "minecraft:happy_ghast",
    "baby": true,
    "glow_color": "red",
    "max_passengers": 1,
    "owner_only": true
  },

  // 统一主碰撞箱
  "hitbox": {
    "width": 1.75,
    "height": 0.85
  },

  // 局部碰撞箱：机身与左右机翼
  "boundingBoxes": [
    { "width": 1.0, "height": 0.7, "x": 0.0,   "y": 0.65, "z": 1.125 },
    { "width": 1.0, "height": 0.7, "x": 2.25,  "y": 0.65, "z": 1.125 },
    { "width": 1.0, "height": 0.7, "x": -2.25, "y": 0.65, "z": 1.125 }
  ],

  // 单驾驶员座位与第一人称相机偏移
  "passengerPositions": [
    [
      {
        "x": 0.0,
        "y": 0.375,
        "z": -0.6,
        "cameraOffsetX": 0.0,
        "cameraOffsetY": 0.2,
        "cameraOffsetZ": 0.1
      }
    ]
  ],

  // 第三人称距离
  "camera": {
    "third_person": {
      "distance": 4.0
    }
  },

  // 绝对 Y 高度上限
  "altitude": {
    "max_y": 330.0
  },

  // 加力：速度 ×1.4，燃料消耗 ×2.0
  "afterburner": {
    "enabled": true,
    "speed_multiplier": 1.4,
    "fuel_multiplier": 2.0
  },

  // 允许普通飞控和自主飞控接管输入，独立三轴能力由平台按剖面与参数判定
  "flight_simulator": {
    "supported": true
  },

  // 引擎响应、地面滑行与固定翼起降距离
  "physics": {
    "engine_reaction_speed": 72.0,
    "ground_taxi_speed": 4.5,
    "takeoff_roll_distance": 28,
    "landing_brake_distance": 42
  },

  // 引擎音效：IA 螺旋桨预设（客户端本地播放，服务端零注册）
  "sound": {
    "engine": "propeller",
    "engine_start": "engine_start",
    "volume": 0.35,
    "pitch": 1.0
  },

  // IA 物理参数：以官方 biplane 为起点
  "properties": {
    "fuel": 1.25,
    "yawSpeed": 5.0,
    "pitchSpeed": 4.0,
    "engineSpeed": 0.0275,
    "friction": 0.001,
    "horizontalDecay": 0.995,
    "verticalDecay": 0.995,
    "groundFriction": 0.85,
    "brakeFactor": 0.98,
    "pushSpeed": 0.03,
    "glideFactor": 0.05,
    "lift": 0.15,
    "rollFactor": 45.0,
    "groundPitch": 4.0,
    "wind": 0.025,
    "mass": 1.0
  },

  // 研发：5 级经验
  "research": { "levels": 5 },

  // 制造材料：原版标签 + 精确物品
  "craft": {
    "materials": [
      { "tag": "#minecraft:planks", "count": 8 },
      { "item": "minecraft:iron_ingot", "count": 4 }
    ]
  },

  // 维修：2 铁锭恢复 60 耐久
  "repair": {
    "materials": [
      { "item": "minecraft:iron_ingot", "count": 2 }
    ],
    "health_per_batch": 60.0
  },

  // 燃料：煤/木炭，每件 +1，满油 100 点 = 4000 格
  "fuel_system": {
    "enabled": true,
    "capacity": 100.0,
    "blocks_per_fuel": 40.0,
    "accepted": [
      { "item": "minecraft:coal", "count": 1, "fuel_value": 1.0 },
      { "item": "minecraft:charcoal", "count": 1, "fuel_value": 1.0 }
    ]
  },

  // 上限：120 耐久，仅主世界，5 格/秒以下撞击不受伤
  "limits": {
    "max_owned": 1,
    "max_health": 120.0,
    "min_durability": 1.0,
    "allowed_dimensions": ["minecraft:overworld"],
    "collision_safe_speed": 5.0,
    "collision_damage_scale": 3.0
  }
}
```

### 4.3 `lang/zh_cn.json`

```json
{
  "vehicle.example_biplane.biplane.name": "双翼机",
  "vehicle.example_biplane.biplane.description": "各方面均衡的经典双翼飞行载具。"
}
```

### 4.4 `lang/en_us.json`

```json
{
  "vehicle.example_biplane.biplane.name": "Biplane",
  "vehicle.example_biplane.biplane.description": "A balanced classic biplane."
}
```

---

## 5. 完整示例二：竹跃机

### 5.1 `manifest.json`

```json
{
  "pack_format": 1,
  "pack_id": "example",
  "version": "1.0.0",
  "name": "Sky Hopper Pack",
  "author": "McooServers / ImmersiveAircraft",
  "license": "GPL-3.0-only",
  "vehicle_type": "AIR",
  "entry": "vehicle.jsonc",
  "minecraft_version": "26.2",
  "description": "A light bamboo aircraft for cruising."
}
```

### 5.2 `vehicle.jsonc`

```jsonc
{
  "schema_version": 4,
  "id": "example:sky_hopper",
  "type": "AIR",
  "flight_profile": "AIRPLANE",

  "display": {
    "name": "Sky Hopper",
    "name_key": "vehicle.example.sky_hopper.name",
    "description": "A light bamboo aircraft for cruising.",
    "description_key": "vehicle.example.sky_hopper.description"
  },

  "model": {
    "file": "bamboo_hopper.bbmodel",
    "textures": [
      { "name": "bamboo_hopper.png", "file": "bamboo_hopper.png" }
    ],
    "scale": 1.0,
    "lod_distance": 48.0
  },

  "proxy": {
    "entity": "minecraft:happy_ghast",
    "baby": true,
    "glow_color": "red",
    "max_passengers": 1,
    "owner_only": true
  },

  "hitbox": {
    "width": 3.0,
    "height": 1.5
  },

  "boundingBoxes": [
    { "width": 1.1, "height": 1.0,   "x": 0.0,  "y": 0.0,  "z": 2.0 },
    { "width": 1.1, "height": 0.375, "x": 3.0,  "y": 1.65, "z": 1.0 },
    { "width": 1.1, "height": 0.375, "x": -3.0, "y": 1.65, "z": 1.0 }
  ],

  "passengerPositions": [
    [
      {
        "x": 0.0,
        "y": 0.625,
        "z": 0.9375,
        "cameraOffsetX": 0.0,
        "cameraOffsetY": 0.25,
        "cameraOffsetZ": 0.35
      }
    ]
  ],

  "camera": {
    "third_person": { "distance": 6.0 }
  },

  "altitude": { "max_y": 320.0 },

  "afterburner": {
    "enabled": true,
    "speed_multiplier": 1.35,
    "fuel_multiplier": 2.2
  },

  "flight_simulator": { "supported": true },

  // 引擎响应、地面滑行与固定翼起降距离
  "physics": {
    "engine_reaction_speed": 60.0,
    "ground_taxi_speed": 4.0,
    "takeoff_roll_distance": 20,
    "landing_brake_distance": 28
  },

  // 引擎音效：竹跃机专用预设
  "sound": {
    "engine": "propeller_bamboo_hopper",
    "engine_start": "engine_start_bamboo_hopper",
    "volume": 0.35,
    "pitch": 1.0
  },

  // 客户端翼尖尾迹，本地坐标贴合翼尖
  "trails": [
    { "x": -6.5, "y": 1.65, "z": 0.35, "min_speed": 4.0, "interval": 1, "lifetime": 20, "spread": 0.04 },
    { "x": 6.5, "y": 1.65, "z": 0.35, "min_speed": 4.0, "interval": 1, "lifetime": 20, "spread": 0.04 }
  ],

  // 竹跃机比双翼机更轻、滑翔更好、转向更柔
  "properties": {
    "fuel": 1.5,
    "yawSpeed": 3.5,
    "pitchSpeed": 3.5,
    "engineSpeed": 0.025,
    "acceleration": 0.8,
    "friction": 0.001,
    "horizontalDecay": 0.99,
    "verticalDecay": 0.985,
    "brakeFactor": 0.96,
    "pushSpeed": 0.02,
    "glideFactor": 0.075,
    "lift": 0.18,
    "rollFactor": 30.0,
    "groundPitch": 1.0,
    "wind": 0.04,
    "mass": 2.0,
    "groundFriction": 0.85,
    "waterFriction": 0.95
  },

  "research": { "levels": 3 },

  "craft": {
    "materials": [
      { "item": "minecraft:bamboo", "count": 16 },
      { "item": "minecraft:string", "count": 8 }
    ]
  },

  "repair": {
    "materials": [
      { "item": "minecraft:bamboo", "count": 4 }
    ],
    "health_per_batch": 50.0
  },

  // 满油 150 × 30 = 4500 格
  "fuel_system": {
    "enabled": true,
    "capacity": 150.0,
    "blocks_per_fuel": 30.0,
    "accepted": [
      { "item": "minecraft:coal", "count": 1, "fuel_value": 1.0 },
      { "item": "minecraft:charcoal", "count": 1, "fuel_value": 1.0 }
    ]
  },

  "limits": {
    "max_owned": 1,
    "max_health": 100.0,
    "min_durability": 1.0,
    "allowed_dimensions": ["minecraft:overworld"],
    "collision_safe_speed": 7.0,
    "collision_damage_scale": 3.0
  }
}
```

### 5.3 `lang/zh_cn.json`

```json
{
  "vehicle.example.sky_hopper.name": "竹跃机",
  "vehicle.example.sky_hopper.description": "轻盈稳定的竹制飞行载具，适合短途巡航与探索。"
}
```

---

## 6. 调校检查清单

- [ ] 先复制官方参数，不要从全 0 开始；
- [ ] 一次只改一个参数；
- [ ] 每次修改后 reload 并进游戏试飞；
- [ ] 极速、爬升、转弯、滑翔、刹车逐项验证；
- [ ] 直升机额外验证自动油门升速、悬停、侧移与前飞；
- [ ] 确认 `physics.ground_taxi_speed` 的稳态速度符合预期，且不受地面摩擦漂移；
- [ ] 地面包已确认 `ground.profile`、`step_height`、四轮 `wheel_positions` 与模型轮组一致；
- [ ] 地面包已实测 `W` 油门、`Space` 脚刹刹停、`S` 停稳倒车、`W + Shift` 连续漂移、松手刹惯性延续与 `W+Space`/`W+Shift` 弹射；
- [ ] 声明了 `ground.tuning_bounds` / `ground.drivetrain` 的包已在改装工坊验证滑块范围、驱动分配图与「恢复原厂」零偏差；
- [ ] 航空包声明 `physics.tuning_bounds` 后已实测 5 轴工坊、剖面语义与 `reload` 后的自动 clamp；
- [ ] 地面包已实测直线加速、刹停倒车、台阶跨越、手刹漂移与弹射起步；
- [ ] `allowed_dimensions` 与目标服务器一致；
- [ ] 确认 `fuel_system.capacity × blocks_per_fuel` 满足续航需求；
- [ ] 确认 `collision_safe_speed` 与 `collision_damage_scale` 符合难度预期；
- [ ] 确认 `model.scale`、`hitbox`、`passengerPositions` 三者视觉一致；
- [ ] 确认没有使用 `driftDrag`、`maxRoll`、`maxPitch`、`fuelConsumption` 等无效键。
