# 物理参数调校与示例模板

本页列出 `properties` 下全部 26 个物理键、四种飞行剖面的差异，并提供两个完整可复制的示例包
配置（双翼机与竹跃机）。

> 物理方程来自 ImmersiveAircraft 26.2（GPL-3.0）的移植。平台只把差异参数化，不会按载具 ID
> 写特判。

---

## 1. 全部 26 个物理键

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

### 1.1 常见“写了但无效”的键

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

---

## 2. 四种飞行剖面

`flight_profile` 只作用于 `type = AIR`：

| 剖面 | 核心差异 | 适合 | 起手参数来源 |
| :--- | :--- | :--- | :--- |
| `AIRPLANE` | 前进速度产生升力；滑翔明显；地面需要推力 | 双翼机、轻型飞机 | IA `biplane` |
| `ROTORCRAFT` | `verticalSpeed` 提供垂直推力；可低速爬升 | 旋翼机、直升机 | IA `gyrodyne` |
| `AIRSHIP` | 垂直浮力 + 极慢引擎响应；滚转小 | 飞艇、浮空船 | IA `airship` |
| `QUADCOPTER` | 输入步进更细；姿态控制独立；低速灵活 | 四轴、无人机 | IA `quadrocopter` |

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

> 以上来自 IA 26.2 官方数据，是最稳妥的起点。先复制一份能飞的参数，再一次只改一个值，
> 每次改完都进游戏试飞。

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
| 刹车更猛 | 降低 `brakeFactor` |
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
  "schema_version": 3,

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

  // 允许 Mcoo-Flight-Simulator 接管输入
  "flight_simulator": {
    "supported": true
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
  "schema_version": 3,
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

  // 引擎音效：竹跃机专用预设
  "sound": {
    "engine": "propeller_bamboo_hopper",
    "engine_start": "engine_start_bamboo_hopper",
    "volume": 0.35,
    "pitch": 1.0
  },

  // 翼尖烟花尾迹（真实翼尖坐标）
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
- [ ] 确认 `allowed_dimensions` 与目标服务器一致；
- [ ] 确认 `fuel_system.capacity × blocks_per_fuel` 满足续航需求；
- [ ] 确认 `collision_safe_speed` 与 `collision_damage_scale` 符合难度预期；
- [ ] 确认 `model.scale`、`hitbox`、`passengerPositions` 三者视觉一致；
- [ ] 确认没有使用 `driftDrag`、`maxRoll`、`maxPitch`、`fuelConsumption` 等无效键。