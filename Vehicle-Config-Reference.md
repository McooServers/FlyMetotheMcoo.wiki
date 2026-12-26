# `vehicle.jsonc` 完整配置字典

`vehicle.jsonc` 是载具定义文件，决定载具的类型、外观、物理手感、碰撞箱、座位、相机、经济与
燃料。本页按区块解释每个字段的类型、默认值、范围和实际效果。

> 当前 schema 版本为 **4**。`schema_version` 为 `1`/`2`/`3` 的旧定义会在内存中迁移；大于 `4`
> 会被整包拒绝（`SCHEMA_UNSUPPORTED`）。迁移不会写回你的原文件。

---

## 1. JSONC 语法

`manifest.json(c)`、`vehicle.json(c)`、`lang/*.json` 都会先经过 JSONC 预处理：

- 支持 `//` 行注释；
- 支持 `/* ... */` 块注释；
- 支持尾随逗号（`}` / `]` 前最后一个逗号）；
- 注释必须正确闭合，字符串内的 `//`、`/*` 不会被误删；
- **重复键会导致整包拒绝**：`DUPLICATE_JSON_KEY`；
- UTF-8 编码，允许并剥离 BOM。

---

## 2. 顶层标识

| 字段 | 类型 | 必需 | 默认 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `schema_version` | int | 是 | `1`（确实缺失时） | 当前必须为 `4`；`1`/`2`/`3` 会迁移；`>4` 拒绝 |
| `id` | string | 是 | — | `<pack_id>:<vehicle_id>`，必须与 `manifest.pack_id` 前缀一致 |
| `type` | string | 是 | — | `AIR` 或 `GROUND`，必须与 `manifest.vehicle_type` 一致 |
| `flight_profile` | string | 否 | AIR `AIRPLANE` / GROUND `GROUND_BASIC` | 仅 AIR 可用的飞行模型预设 |

### 2.1 `id`

```jsonc
"id": "example_biplane:biplane"
```

语法：

```text
^[a-z0-9_.-]+:[a-z0-9_./-]+$
```

约束：

- 总长度 ≤ 128；
- 不能有空格、大写字母、控制字符、反斜杠；
- `pack_id` 与 `vehicle_id` 都不能为空；
- `vehicle_id` 不能以 `/` 开头或结尾，不能有 `..` 或空路径段；
- 命名空间不能是 `minecraft` 或 `flymetothemcoo`。

错误码：

```text
DEFINITION_ID_INVALID
DEFINITION_ID_NAMESPACE_MISMATCH
```

### 2.2 `type`

| 值 | 物理 | 代理实体 | 默认发光色 |
| :--- | :--- | :--- | :--- |
| `AIR` | 飞行求解器 | `minecraft:happy_ghast`（幼年） | 红色 |
| `GROUND` | 地面求解器 | `minecraft:minecart` | 黄色 |

`GROUND` 不与 `AIR` 混用飞行参数；`flight_simulator`、加力等飞行相关配置在 GROUND 上不会启用。
地面专用参数在 [`ground` 节](#21-ground--地面物理) 声明；`properties` / `physics` 的飞行键在地面载具上不生效。

### 2.3 `flight_profile`

只对 `type = AIR` 有意义：

| 值 | 含义 | 控制特点 |
| :--- | :--- | :--- |
| `AIRPLANE` | 固定翼飞机 | 需要前进速度产生升力；滑翔与俯仰控制明显 |
| `ROTORCRAFT` | 旋翼机 | 使用 `verticalSpeed` 垂直推力；可低速悬停/爬升 |
| `AIRSHIP` | 飞艇 | 垂直浮力 + 缓慢引擎响应；滚转很小 |
| `QUADCOPTER` | 四轴 | 输入步进更细；偏航与姿态控制独立，低速灵活 |
| `HELICOPTER` | 直升机 | 自动油门/总距、俯仰与滚转姿态、侧移与前飞增益；支持 `helicopter*` 扩展键 |
| `SPACESHIP` | 航天器 | 独立升降、前进、倒车与横移，松开推进和升降输入后减速至悬停。 [物理参数](Physics-and-Examples#26-spaceship-配置) |

兼容别名：

- `GYRODYNE` → `ROTORCRAFT`
- `QUADROCOPTER` → `QUADCOPTER`

`GROUND` 只允许 `GROUND_BASIC`。

错误码：`FLIGHT_PROFILE_INVALID`。

---

## 3. `display` — 显示名称与简介

| 字段 | 类型 | 必需 | 默认 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `name` | string | 否 | `id` | 默认显示名；多语言缺失时的兜底 |
| `name_key` | string | 否 | 空 | i18n 键，必须匹配 `^[a-z0-9_.-]+$` |
| `description` | string | 否 | 空 | 默认简介，≤ 512 字符 |
| `description_key` | string | 否 | 空 | i18n 键，规则同 `name_key` |
| `performance_summary` | object | 否 | 自动生成 | 可选的三个字符串：`max_speed`、`max_altitude`、`durability` |

```jsonc
"display": {
  "name": "Biplane",
  "name_key": "vehicle.example_biplane.biplane.name",
  "description": "A balanced classic biplane.",
  "description_key": "vehicle.example_biplane.biplane.description",
  "performance_summary": {
    "max_speed": "约 13 格/秒",
    "max_altitude": "绝对 Y 330",
    "durability": "120"
  }
}
```

### 3.1 与 `lang/*.json` 的协作

客户端解析顺序：

```text
lang/<当前语言>.json 中 name_key 的值
  → 平台语言文件中的同名键
  → display.name
  → id
```

`description` 同理。

语言文件示例：

```json
{
  "vehicle.example_biplane.biplane.name": "双翼机",
  "vehicle.example_biplane.biplane.description": "均衡、灵活、容易上手的经典双翼飞行载具。"
}
```

注意：

- `name_key` 只允许小写字母、数字、下划线、点、短横线；
- 语言文件是可选的；没有时直接显示 `name` / `description`；
- 语言文件会作为资产参与 SHA-256 差量同步，修改后需要 reload 才能让客户端刷新。

错误码：`DISPLAY_INVALID`。

---

## 4. `model` — 模型、纹理与预览

| 字段 | 类型 | 必需 | 默认 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `file` | string | 是 | — | `.bbmodel` 文件名；必须小写安全文件名 |
| `textures` | array / object | 否 | 从模型推导 | 纹理映射；数组 `[{name,file}]` 或对象 `{name:file}` |
| `scale` | float | 否 | `1.0` | 世界渲染整体缩放 |
| `lod_distance` | float | 否 | `48.0` | LOD 切换距离（格）；`0` 表示禁用 LOD |
| `preview_scale` | float | 否 | `1.0` | 兼容保留；3D 预览已按真实包围球自动缩放，无需手动设置 |
| `preview_offset` | array[3] | 否 | `[0,0,0]` | 兼容保留；3D 预览已自动居中，无需手动设置 |
| `yaw_offset` | float | 否 | `0.0` | 模型局部偏航修正（度），范围 `-360`–`360`；社区 `-Z` 车头模型填 `180`，几何顶点保持不动 |
| `origin_offset` | array[3] | 否 | `[0,0,0]` | 模型局部原点平移（格），每分量 `-16`–`16`；在偏航修正前应用 |

```jsonc
"model": {
  "file": "biplane.bbmodel",
  "textures": [
    { "name": "biplane.png", "file": "biplane.png" }
  ],
  "scale": 1.0,
  "lod_distance": 48.0,
  "yaw_offset": 0.0,
  "origin_offset": [0.0, 0.0, 0.0]
}
```

约束：

- `file` 必须以 `.bbmodel` 结尾；
- 每个纹理 `file` 必须以 `.png` 结尾；
- 文件名只能包含 `a-z0-9_.-`，≤ 128 字符；
- 路径会按包内安全文件名解析，不允许子目录穿越；
- `model.texture`（单字符串）是旧字段，仍兼容但会警告，建议改用 `textures`。

`yaw_offset` 与 `origin_offset` 只修正模型渲染与 3D 预览，**不会**旋转或平移碰撞箱、座位、相机和灯光定义坐标；它们用于把社区模型（常见车头朝 `-Z`）对齐到平台约定（车头 `+Z`），或把轮胎底面精确对齐到实体 `y = 0`。`origin_offset` 在偏航修正之前应用。

自 `26.27.41+26.2` 起，机库卡片与主舞台的 3D 预览会按 `.bbmodel` 的真实包围球自动居中并
自适应缩放，大翼展模型不会偏移或裁切。`preview_scale` / `preview_offset` 只为兼容旧包保留，
不改变当前预览画面，**无需手动填写**；如果模型占比仍不合适，请优先在 Blockbench 中调整模型
尺寸。

错误码：`MODEL_INVALID`、`ASSET_FILE_INVALID`、`texture_missing`、`texture_invalid`。

模型与纹理的详细规范见 [Blockbench 模型、纹理与动画](Model-and-Animation-Guide)。

---

## 5. `animation` — 动画变量覆盖

| 字段 | 类型 | 必需 | 默认 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `name` | string | 否 | 空（首个动画） | 选择 `.bbmodel` 的 `animations[].name`，≤ 128 字符；找不到时回退首个动画 |
| `speed` | float | 否 | `1.0` | 动画时间倍率，范围 `0.1`–`10.0` |
| `variables` | object | 否 | 空 | 变量名 → 有限数字常量；用于调试 |

```jsonc
"animation": {
  "name": "ground_drive",
  "speed": 1.0,
  "variables": {
    "engine_rotation": 0.0
  }
}
```

规则：

- 平台按 `animation.name` 选择动画（未声明或找不到时用 `animations[0]`），按 `speed` 缩放时间；
- 动画自身的循环方式写在 `.bbmodel` 的 `animations[].loop`：`loop` 或空值循环播放，`once` / `hold` 在 `length` 后保持末帧；
- `animation.variables` 的键必须在**可覆盖白名单**内（29 个基础变量 + 20 个地面物理变量，共 49 个，见 [动画指南](Model-and-Animation-Guide#4-物理动画变量)）；
- 3 个自动信号变量 `turn_left` / `turn_right` / `hazard` 由服务端遥测驱动，可被模型表达式读取，但**不**接受 `animation.variables` 常量覆盖；
- 值必须是有限数字；未知变量在 schema v4 下会整包拒绝：`UNKNOWN_ANIMATION_VARIABLE`；
- 非数字值或 `speed` 越界：`ANIMATION_VARIABLE_INVALID` / `ANIMATION_INVALID`。

当前实现按选定动画播放，并由物理遥测每帧写入变量。执行器变量由服务端权威状态与本地插值驱动，地面变量由 10 Hz 地面遥测经客户端平滑后写入，**不要**期望用 `animation.variables` 手动驱动它们。

---

## 6. `proxy` — 原版代理实体

| 字段 | 类型 | 必需 | 默认 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `entity` | string | 否 | AIR `minecraft:happy_ghast` / GROUND `minecraft:minecart` | 只允许与类型匹配的原版实体 |
| `baby` | boolean | 否 | AIR `true`；GROUND 忽略 | AIR 必须是幼年形态 |
| `glow_color` | string | 否 | AIR `red` / GROUND `yellow` | 只允许 `red` 或 `yellow` |
| `max_passengers` | int | 否 | `1` | 当前固定单驾驶员；大于 1 会警告并钳制 |
| `owner_only` | boolean | 否 | `true` | 必须为 `true`；`false` 整包拒绝 |

```jsonc
"proxy": {
  "entity": "minecraft:happy_ghast",
  "baby": true,
  "glow_color": "red",
  "max_passengers": 1,
  "owner_only": true
}
```

错误码：

```text
PROXY_ENTITY_INVALID
PROXY_BABY_REQUIRED
PROXY_GLOW_INVALID
PROXY_OWNER_ONLY_REQUIRED
```

> 平台不注册任何自定义实体。代理实体只负责承载位置、旋转与统一碰撞箱；玩家看到的载具外形由
> 客户端模组渲染，纯原版客户端只看到代理实体本身。

---

## 7. `hitbox` 与 `boundingBoxes` — 碰撞箱

### 7.1 `hitbox`（统一主碰撞箱）

| 字段 | 类型 | 默认 | 说明 |
| :--- | :--- | :--- | :--- |
| `width` | float | `0`（未指定） | 统一 AABB 宽度（格） |
| `height` | float | `0`（未指定） | 统一 AABB 高度（格） |

显式宽高 > 0 时，直接作为统一碰撞箱，优先于 `boundingBoxes` 推导。

### 7.2 `boundingBoxes`（局部碰撞箱）

```jsonc
"boundingBoxes": [
  { "width": 1.0, "height": 0.7, "x": 0.0,   "y": 0.65, "z": 1.125 },
  { "width": 1.0, "height": 0.7, "x": 2.25,  "y": 0.65, "z": 1.125 },
  { "width": 1.0, "height": 0.7, "x": -2.25, "y": 0.65, "z": 1.125 }
]
```

- 最多 **64** 项；
- 每项 `width` / `height` 必须 > 0；
- `x` / `y` / `z` 是相对载具原点的**中心偏移**；
- 坐标绝对值 ≤ 4096。

### 7.3 统一 AABB 推导

```text
halfWidth = max(|x| + width/2, |z| + width/2)
top       = max(y + height/2)
bottom    = min(0, min(y - height/2))
unifiedW  = 2 × halfWidth
unifiedH  = top - bottom
```

结果钳制到 **0.5–4.0** 格。若两项都未声明，则使用按类型预设的兜底尺寸：

- AIR：`1.75 × 0.85`
- GROUND：`1.2 × 0.9`

### 7.4 实际效果

统一碰撞箱会同时作用于：

- 服务端碰撞与方块放置校验；
- 装了 Mod 的客户端中的实体尺寸；
- 机库调试显示。

纯原版客户端只看到原版代理自身尺寸，但服务端仍按统一 AABB 拦截方块放置并回滚，载具不会被
方块卡入或窒息掉血。

错误码：`BOUNDING_BOXES_TOO_MANY`、`BOUNDING_BOX_INVALID`、`HITBOX_INVALID`。

---

## 8. `passengerPositions` 与 `camera` — 驾驶位与相机

### 8.1 `passengerPositions`

结构是“布局 → 座位”的嵌套数组。当前平台只使用**第 0 个布局的第 0 个座位**：

```jsonc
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
]
```

| 字段 | 类型 | 默认（AIR / GROUND） | 说明 |
| :--- | :--- | :--- | :--- |
| `x` / `y` / `z` | float | AIR `0 / 0.625 / 0.9375`；GROUND `0 / 0.3 / 0` | 座位相对载具原点偏移 |
| `cameraOffsetX` / `Y` / `Z` | float | AIR `0 / 0.25 / 0.35`；GROUND `0 / 0.15 / 0` | 第一人称眼位偏移 |

兼容别名 `seats`；两者同时存在时 `passengerPositions` 优先并记录一次警告。

当前为单驾驶员：多余的布局或座位会被忽略，只记录一次警告。

### 8.2 `camera`

```jsonc
"camera": {
  "first_person": {
    "x": 0.0,
    "y": 0.2,
    "z": 0.1,
    "eye_height": 0.72
  },
  "third_person": {
    "distance": 4.0,
    "y_offset": 0.0,
    "pitch_offset": 0.0
  },
  "mouse_flight": {
    "enabled_by_default": false,
    "sensitivity": 1.0,
    "deadzone": 0.005
  }
}
```

| 字段 | 默认 | 范围 | 说明 |
| :--- | :--- | :--- | :--- |
| `first_person.x/y/z` | 座位 `cameraOffset*` | `-4`–`4` | 第一人称眼位相对载具原点偏移 |
| `first_person.eye_height` | `0.85 × 碰撞箱高度` | `0.1`–碰撞箱高度 | 眼高；影响相机与下机安全位置 |
| `third_person.distance` | AIR `6.0` / GROUND `2.5` | `1.0`–`16.0` | 第三人称基础距离；客户端距离倍率会再乘 |
| `third_person.y_offset` | `0.0` | `-4`–`4` | 第三人称垂直偏移 |
| `third_person.pitch_offset` | `0.0` | `-30`–`30` | 第三人称俯仰偏移（度） |
| `mouse_flight.enabled_by_default` | `false` | — | 解析保留；客户端以本地「设置 → 操作」为准，包内值不会强制开启鼠标飞行 |
| `mouse_flight.sensitivity` | `1.0` | `0.1`–`10.0` | 鼠标飞行灵敏度倍率，与客户端灵敏度相乘 |
| `mouse_flight.deadzone` | `0.005` | `0.0`–`0.5` | 鼠标飞行死区比例；`0.005` = 0.5%，对应约 0.9° 偏航 / 0.45° 俯仰 |

兼容字段：

- `first_person_offset_x/y/z`：等价于 `first_person.x/y/z`；
- `third_person_distance` / `thirdPersonDistance`：等价于 `third_person.distance`。

相机复用 ImmersiveAircraft 的坐标变换与第一/第三人称逻辑，平台只注入包内参数。

---

## 9. `altitude` — 绝对高度上限

```jsonc
"altitude": {
  "max_y": 330.0
}
```

| 字段 | 类型 | 默认 | 范围 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `max_y` | double | `256.0` | `-64.0`–`2048.0` | 绝对世界 Y 坐标上限 |

- 物理步进后 `y` 会被钳制到 `max_y`；
- 接近上限时反向垂直速度会按剩余距离衰减；
- 到顶后继续抬头会被抑制；
- 兼容别名 `limits.max_altitude_y`（旧字段，会警告并让位于 `altitude.max_y`）。

错误码：`ALTITUDE_OUT_OF_RANGE`。

---

## 10. `afterburner` — 加力

```jsonc
"afterburner": {
  "enabled": true,
  "speed_multiplier": 1.5,
  "fuel_multiplier": 2.0
}
```

| 字段 | 类型 | 默认 | 范围 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `enabled` | boolean | `false` | — | 是否启用；启用后机库出现加力开关 |
| `speed_multiplier` | float | `1.5` | `1.0`–`5.0` | 推力/最大速度倍率；开启后满油门稳态极速应达到该倍率 ±5% |
| `fuel_multiplier` | float | `2.0` | `1.0`–`10.0` | 燃料消耗倍率；真实乘算到距离耗油与怠速耗油，燃料系统关闭时忽略 |
| `max_heat` | float | `0.0` | `0.0`–`100.0` | 预留过热度；当前解析但不改变行为 |

开关状态按实例持久化，收纳/重连后保留。

---

## 11. `flight_simulator` — 模拟飞行软兼容

```jsonc
"flight_simulator": {
  "supported": true
}
```

| 字段 | 类型 | 默认 | 说明 |
| :--- | :--- | :--- | :--- |
| `supported` | boolean | AIR `true` / GROUND `false` | 允许飞控附属为这类载具提交控制输入 |

`AIR` 载具默认允许接管。设为 `false` 后，普通飞控和自主飞控都无法接管，仅读取姿态的 HUD 仍可工作。`GROUND` 不启用飞控。已有载具包无需新增三轴开关。

API 1.2 起取消机库逐实例开关。已通过握手、正在驾驶且有新鲜遥测时，平台先尝试启用的自主飞控，再尝试普通飞控。各附属自行决定是否接管，全部让出时同一 tick 恢复原生输入。关闭 `supported` 后仍可读取仪表。

独立三轴要求客户端与服务端协商成功，剖面为 `AIRPLANE`、`HELICOPTER`、`ROTORCRAFT` 或 `SPACESHIP`，且 `yawSpeed`、`pitchSpeed`、`rollFactor` 均为有限正数。关闭飞行附属时，航天器仍可使用协商后的原生横移。`AIRSHIP` 和 `QUADCOPTER` 使用基础输入。 [飞行附属开发指南](Flight-Control-API)

---

## 12. `research` / `craft` / `repair` — 经济

### 12.1 `research`

```jsonc
"research": { "levels": 5 }
```

| 字段 | 类型 | 必需 | 范围 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `levels` | int | 是（包模式） | `>= 0` | 解锁所需玩家经验等级；`0` 为免费 |

解锁立即生效，无冷却、无队列、不可取消、不返还经验。

### 12.2 `craft`

```jsonc
"craft": {
  "materials": [
    { "tag": "#minecraft:planks", "count": 8 },
    { "item": "minecraft:iron_ingot", "count": 4 }
  ]
}
```

| 字段 | 类型 | 必需 | 说明 |
| :--- | :--- | :--- | :--- |
| `materials` | array | 是 | 非空，最多 **10** 项；每项恰好包含 `item` 或 `tag` 之一 |
| `item` | string | 条件 | 完整物品 ID，如 `minecraft:iron_ingot` |
| `tag` | string | 条件 | 以 `#` 开头的标签，如 `#minecraft:planks` |
| `count` | int | 否（默认 1） | `>= 1` |

规则：

- 解锁弹窗每行最多展示 10 个材料槽；超过 10 项整包拒绝 `MATERIALS_TOO_MANY`；
- 所有材料在背包中全部充足才允许提交；
- 服务端一次性原子扣除，提交状态记录到玩家档案；
- 制造立即生成实例，初始为 `STORED`；
- 不可取消、不返还材料。

### 12.3 `repair`

```jsonc
"repair": {
  "materials": [
    { "item": "minecraft:iron_ingot", "count": 2 }
  ],
  "health_per_batch": 60.0
}
```

| 字段 | 类型 | 必需 | 说明 |
| :--- | :--- | :--- | :--- |
| `materials` | array | 是 | 规则同 `craft.materials`，最多 **10** 项 |
| `health_per_batch` | float | 是（v4 包模式） | `> 0`；每次维修恢复的耐久，超过上限时钳制 |

维护弹窗同样每行最多展示 10 个材料槽，鼠标悬停会显示原版物品 Tooltip；超过 10 项整包拒绝
`MATERIALS_TOO_MANY`。耐久已满时按钮禁用。

错误码：`MATERIAL_INVALID`、`ITEM_ID_INVALID`、`REPAIR_INVALID`、`MATERIALS_TOO_MANY`。

---

## 13. `fuel_system` — 燃料

```jsonc
"fuel_system": {
  "enabled": true,
  "capacity": 100.0,
  "blocks_per_fuel": 40.0,
  "accepted": [
    { "item": "minecraft:coal", "count": 1, "fuel_value": 1.0 },
    { "item": "minecraft:charcoal", "count": 1, "fuel_value": 1.0 },
    { "tag": "#minecraft:coals", "count": 1, "fuel_value": 1.0 }
  ]
}
```

| 字段 | 类型 | 必需 | 默认 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `enabled` | boolean | 否 | `true` | `false` 时隐藏燃料条与加注入口 |
| `capacity` | float | 是（启用时） | 无；旧包 `100.0` | 燃料上限，`> 0` |
| `blocks_per_fuel` | float | 与 `consumption` 至少一个 | `40.0`（两者都省略时） | 每 1 单位燃料可飞行的格数，`> 0` |
| `consumption` | float | 与 `blocks_per_fuel` 至少一个 | 无；旧包 `1.5` | 旧版按秒消耗率；仅当未声明 `blocks_per_fuel` 时回退 |
| `accepted` | string / array | 是（启用时） | 无 | `vanilla_furnace_fuel` 预设，或非空条目数组 |

### 13.1 `accepted` 两种写法

**推荐：显式物品数组**

```jsonc
"accepted": [
  { "item": "minecraft:coal", "count": 1, "fuel_value": 1.0 },
  { "item": "minecraft:charcoal", "count": 1, "fuel_value": 1.0 },
  { "item": "minecraft:coal_block", "count": 1, "fuel_value": 9.0 }
]
```

显式数组让维护页的燃料槽显示**真实物品图标**、悬停 Tooltip 与准确件数；三款地面载具包均采用这种写法。公开发布的示例包包含 `双翼机_v1.1.0.zip`、`竹跃机_v1.1.0.zip`、`水滴_v1.0.5.zip`（飞行）与 `福特野马65_v1.1.1.zip`（地面 `STREET` 示例）。

**预设（兼容）：**

```jsonc
"accepted": "vanilla_furnace_fuel"
```

展开为 MC 26.2 原版熔炉燃料表。每个有效燃料物品 **+1 点燃料**（按 `burnDuration > 0`
判断是否为合法熔炉燃料）。预设字符串仍被接受，客户端会以煤炭图标和「任意熔炉燃料」名称兜底，
但无法逐项显示真实燃料图标，因此新包建议显式列出数组。

| 字段 | 类型 | 默认 | 说明 |
| :--- | :--- | :--- | :--- |
| `item` / `tag` | string | — | 恰好一个；`tag` 可省略 `#`，平台会补 |
| `count` | int | `1` | 每次加注消耗的件数，`>= 1` |
| `fuel_value` | float | `1.0` | 每次加注获得的燃料点数，`> 0` |

服务端按声明顺序选择第一个背包可满足的条目，原子扣除并加注。

### 13.2 距离耗油公式

```text
distanceBurn = 本 tick 实际移动距离 / blocks_per_fuel × 加力燃料倍率
idleBurn     = 0.0002 × engineTarget × 加力燃料倍率
burnPerTick  = max(distanceBurn, idleBurn)
```

- `engineTarget > 0` 时才耗油；
- 滑翔（`engineTarget == 0`）不耗油；
- 燃料耗尽后引擎失效，需加注恢复。

错误码：

```text
FUEL_INVALID
FUEL_SYSTEM_INCOMPLETE
```

---

## 14. `limits` — 上限、维度与碰撞

```jsonc
"limits": {
  "max_owned": 1,
  "max_health": 120.0,
  "min_durability": 1.0,
  "allowed_dimensions": ["minecraft:overworld"],
  "collision_safe_speed": 5.0,
  "collision_damage_scale": 3.0
}
```

| 字段 | 类型 | 默认 | 范围 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `max_owned` | int | `1` | `1`–`100` | 每名玩家该定义的最大拥有数 |
| `max_health` | float | `100.0` | `1.0`–`100000.0` | 满耐久 |
| `min_durability` | float | `1.0` | `0.0`–`max_health` | 耐久下限；到达后停机但可维修 |
| `allowed_dimensions` | string / array | `["minecraft:overworld"]` | 1+ 个合法维度 | 允许召唤的维度 |
| `stall_speed` | float | 不提供 | `(0, 55]` m/s | 仅固定翼可声明的失速告警参考速度。仅供仪表使用，未配置时 `stallSpeed()` 返回 `NaN` |
| `collision_safe_speed` | float | `5.0` | `>= 0`（格/秒） | 不扣耐久的安全撞击速度 |
| `collision_damage_scale` | float | `3.0` | `>= 0` | 超过安全速度后每超 1 格/秒的伤害基数 |

### 14.1 `allowed_dimensions`

支持三种写法：

```jsonc
"allowed_dimensions": "overworld"
```

```jsonc
"allowed_dimensions": ["overworld", "the_nether", "the_end"]
```

```jsonc
"allowed_dimensions": ["minecraft:overworld", "mypack:custom_dimension"]
```

简写映射：

| 简写 | 完整 ID |
| :--- | :--- |
| `overworld` | `minecraft:overworld` |
| `nether` / `the_nether` | `minecraft:the_nether` |
| `end` / `the_end` | `minecraft:the_end` |

规则：

- 解析时 trim、转小写、去重保序；
- 显式空数组、非字符串元素、`..`、空路径段或超过 128 字符 → `LIMITS_INVALID`；
- 顶层 `allowed_dimensions` 也接受，优先级低于 `limits.allowed_dimensions`；
- 当前维度不在列表中时召唤返回 `DIMENSION_NOT_ALLOWED`。

### 14.2 碰撞伤害

```text
excess = 撞击速度 - collision_safe_speed
damage = excess × collision_damage_scale × (1 + excess × 0.08)
```

- 撞击速度 ≤ 安全速度：**0 伤害**；
- 超过后严格递增且超线性；
- 服务端按 0.5 秒冷却结算；
- 耐久最低收敛到 `min_durability`，不会销毁载具。

`0` 是合法值：

- `collision_safe_speed = 0`：任何撞击都会受伤；
- `collision_damage_scale = 0`：关闭碰撞伤害。

### 14.3 `collision` 顶层别名

```jsonc
"collision": {
  "safe_speed": 5.0,
  "damage_scale": 3.0
}
```

同时存在时，`limits.collision_*` 优先；未声明的单项各自回退到别名或默认值。

### 14.4 已废弃字段

- `destroy_confirm_seconds`：D9 已移除主动销毁；出现时警告并忽略；
- `limits.max_altitude_y`：旧高度字段，改用 `altitude.max_y`；
- `time_seconds` / `queue_size`：v3+ 中整包拒绝 `DEPRECATED_SCHEDULING_FIELD`；
- `instant`：v3+ 中警告并忽略（平台恒为即时）。

---

## 15. `properties` — 物理参数

`properties` 包含 ImmersiveAircraft 的 26 个物理键与直升机扩展键。从 `26.37.70+26.2` 起，普通直升机可配置松杆制动加速度、回摆阻尼以及爬升和下降速度。引擎响应、地面滑行和固定翼起降距离见本页[第 20 节](#20-physics--引擎响应与地面滑行)。缺失键使用默认值。参数表与直升机示例见 [物理参数调校与示例模板](Physics-and-Examples)。

规则：

- 只能是数值；字符串、数组、对象会被警告并忽略；
- 未知键会警告但不会导致拒绝；
- `physics` 是旧别名；两者同时存在时 `properties` 优先；
- 现代 `physics` 块承载第 20 节列出的平台扩展键。写入 IA 旧物理键会触发迁移告警。
- 旧字段 `driftDrag`、`fraction`、`wasterFriction` 等不会报错，但也不会生效。

---

## 16. `trails` — 翼尖尾迹与车轮粒子

`trails` 数组用载具本地坐标定义发射点。固定翼的点放在左右翼尖，装 Mod 的客户端沿历史姿态绘制从窄带扩散、卷绕并渐隐的白色雾迹。其他飞行剖面和地面车轮使用原版 `minecraft:firework` 粒子。

```jsonc
"trails": [
  {
    "x": -3.75,      // 相对载具中心左右偏移（格）
    "y": 0.25,       // 相对载具中心上下偏移（格）
    "z": 0.6,        // 相对载具中心前后偏移（格）
    "min_speed": 4.0,// 最低触发速度（格/秒）
    "interval": 1,   // 采样或发射间隔（tick）
    "lifetime": 24,  // 尾迹可见寿命（tick，20 = 1 秒）
    "spread": 0.04   // 尾迹扰动或粒子随机散布（格）
  },
  {
    "x": 3.75, "y": 0.25, "z": 0.6,
    "min_speed": 4.0, "interval": 1, "lifetime": 24, "spread": 0.04
  }
]
```

| 字段 | 类型 | 默认 | 范围 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `x` / `y` / `z` | float | 必填 | 有限数 | 发射点相对载具中心的局部坐标（格），随 `yaw`/`pitch`/`roll` 旋转 |
| `min_speed` | float | `AIR: 4.0` / `GROUND: 2.0` | `>= 0`（格/秒） | 低于此速度时不发射 |
| `interval` | int | `1` | `1`–`20` tick | 采样或粒子发射间隔 |
| `lifetime` | int | `20` | `2`–`100` tick | 可见寿命，省略时用 IA `length / 2` 回退 |
| `spread` | float | `0.04` | `0.0`–`1.0` 格 | 固定翼下游扰动幅度，或其他尾迹的粒子散布半径 |

规则：

- 每辆最多声明 **16** 个发射点。省略 `trails` 或留空表示没有尾迹。
- 固定翼在离地后开始记录，触地后已有雾迹逐渐消散。高速尾迹更长，可见历史最长 72 格。地面载具着地行驶且速度达标时发射车轮粒子。
- IA 旧视觉字段 `size`、`rotate`、`gray` 保留兼容解析，渲染时忽略。
- 非对象条目、非有限坐标、负 `min_speed` 或 `spread`、超过 16 条均触发 `TRAILS_INVALID`。

---

## 17. `sound` — 引擎音效（客户端本地）

`sound` 是可选块。省略时按 `flight_profile` 选择默认预设；把字段写成空字符串 `""` 可静音。
音频只在装了本 Mod 的客户端本地播放，服务端不注册任何 `SoundEvent`，纯原版客户端完全静音。

```jsonc
"sound": {
  "engine": "propeller_bamboo_hopper",
  "engine_start": "engine_start_bamboo_hopper",
  "volume": 0.35,
  "pitch": 1.0
}
```

| 字段 | 类型 | 必需 | 默认 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `engine` | string | 否 | 按 `flight_profile` | 循环脉冲音色预设；`""` 表示静音 |
| `engine_start` | string | 否 | 按 `flight_profile` | 启动提示音预设；`""` 表示不播放 |
| `volume` | float | 否 | 按 profile | 基础音量倍率，`0.0`–`2.0` |
| `pitch` | float | 否 | 按 profile | 基础音高倍率，`0.25`–`2.0` |
| `loop_profile` | object | 否 | 无 | 动态 OGG 多段 RPM 循环音配置，见 17.2 |
| `assets` | array | 否 | 空 | 自定义 OGG 绑定，最多 64 个 key，见 17.2 |

### 17.1 内置预设音与脉冲节奏

允许的内置预设：

- 循环引擎：`propeller`、`propeller_bamboo_hopper`、`propeller_small`、`propeller_tiny`、
  `woosh`、`warship`；
- 启动音：`engine_start`、`engine_start_bamboo_hopper`、`engine_start_warship`。

缺省映射：

| `flight_profile` | `engine` | `engine_start` | `volume` / `pitch` |
| :--- | :--- | :--- | :--- |
| `AIRPLANE` | `propeller` | `engine_start` | `0.35` / `1.0` |
| `AIRSHIP` | `propeller_small` | `engine_start` | `0.35` / `1.0` |
| `ROTORCRAFT` | `woosh` | `woosh` | `0.35` / `1.0` |
| `HELICOPTER` | `woosh` | `engine_start` | `0.40` / `1.0` |
| `QUADCOPTER` | `propeller_tiny` | `engine_start` | `0.35` / `1.0` |
| `GROUND_BASIC` | `propeller_small` | `engine_start` | `0.30` / `0.85` |

说明：

- 客户端按 `enginePower` / `engineTarget` 以脉冲方式播放：油门越高脉冲越密，音量与音高随动力
  上扬，加力时进一步增强；`volume` / `pitch` 只是基础倍率；
- 上下载具仍播放原版鞍具音效，不受 `sound` 影响；
- 非法预设、非有限数值或越界 `volume` / `pitch` 会以 `SOUND_INVALID` 拒绝整个包；
- 音频资产来自 Immersive Aircraft（GPL-3.0），署名要求见发布物中的 `NOTICE`。

### 17.2 动态 OGG 多段 RPM 循环音

除预设音外，包还可以提供自己的 `.ogg` 音频，并按 RPM/油门分层混合。整段配置由
`loop_profile` 与 `assets` 两个可选子块组成：

```jsonc
"sound": {
  "engine": "",
  "engine_start": "",
  "volume": 0.6,
  "loop_profile": {
    "start_key": "engine_start_ogg",
    "stop_key": "",
    "sputter_key": "",
    "crank_key": "",
    "crank_inside_key": "",
    "distant_start": 24.0,
    "far_distant_start": 64.0,
    "max_distance": 140.0,
    "interior_mix": 0.6,
    "exterior_mix": 1.0,
    "bands": [
      {
        "center": 0.2, "width": 0.3,
        "pitch_min": 0.9, "pitch_max": 1.2, "volume": 0.8,
        "exterior": "engine_2000",
        "interior": "engine_2000_in",
        "distant": "engine_2000_far",
        "far_distant": "engine_2000_more"
      }
    ]
  },
  "assets": [
    { "key": "engine_start_ogg", "file": "sounds/engine/engine_start.ogg" },
    { "key": "engine_2000", "file": "sounds/engine/engine_2000.ogg" },
    { "key": "engine_2000_in", "file": "sounds/engine/engine_2000_in.ogg" },
    { "key": "engine_2000_far", "file": "sounds/engine/engine_2000_far.ogg" },
    { "key": "engine_2000_more", "file": "sounds/engine/engine_2000_more.ogg" }
  ]
}
```

| 字段 | 类型 | 默认 | 约束 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `loop_profile.start_key` / `stop_key` / `sputter_key` / `crank_key` / `crank_inside_key` | string | 空 | 必须存在于 `sound.assets` 的 key | 启动/停止/熄火/启动机（外/内）单发音 |
| `loop_profile.rev` | string | 空 | 必须存在于 `sound.assets` 的 key；仅 `GROUND` 生效 | `Space`（或 `W + Shift` 蓄力）驱动的轰油门循环 OGG；空表示该车型不轰油门 |
| `loop_profile.rev_volume` | float | `1.0` | `[0, 2]` | 轰油门音量乘数 |
| `loop_profile.rev_cooldown_ticks` | integer | `24` | `[1, 200]` | 两次轰油门的最小间隔，默认 24 tick ≈ 1.2 秒 |
| `loop_profile.bands[]` | array | 空 | ≤ **16** 层 | 按 RPM 层混合的循环音 |
| `bands[].exterior` / `interior` / `distant` / `far_distant` | string | 空 | 资产 key；缺失层回退 `exterior` | 外/内/远/更远四距离层 |
| `bands[].center` / `width` | float | `0.5` / `0.5` | `[0,1]`；`width > 0` | 该层生效的 RPM 中心与三角带宽 |
| `bands[].pitch_min` / `pitch_max` | float | `1.0` / `1.0` | `[0.01, 8]` | 转速 → 音高的线性范围 |
| `bands[].volume` | float | `1.0` | `[0, 4]` | 该层音量倍率 |
| `loop_profile.distant_start` / `far_distant_start` / `max_distance` | float | `24` / `64` / `140` | `[0, 512]` | 距离层切换点与最大可听距离（格） |
| `loop_profile.interior_mix` / `exterior_mix` | float | `1.0` / `1.0` | `[0, 2]` | 座舱内/外部监听音量乘数；安静座舱可设 `0.1–0.3` |
| `sound.assets[]` | array | 空 | ≤ **64** 项 | 自定义音频绑定 |
| `sound.assets[].key` | string | 必填 | `^[a-z0-9_.-]+$`，≤ 64 | 音效引用键 |
| `sound.assets[].file` | string | 必填 | 必须位于 `sounds/**/*.ogg` | 包内音频路径 |

规则与行为：

- 每层权重使用三角函数 `max(0, 1 - |rpm - center| / width)`，因此相邻层可以平滑交叉淡化；
- `pitch` 在该层自己的 `pitch_min` 与 `pitch_max` 之间按 RPM 线性插值；
- 音频必须为合法 Ogg Vorbis（`OggS` 魔数），**单文件 ≤ 1 MiB、单包合计 ≤ 8 MiB**；
- 客户端按 SHA-256 从服务端差量拉取并写入缓存，播放时流式解码；服务端仍然零 `SoundEvent`
  注册，未装客户端不接收该 payload；
- 想完全使用自定义 OGG 时，把顶层 `engine` 与 `engine_start` 设为 `""`，否则会叠加内置
  预设音；
- 缺失引用的 key 回退为空或预设音，不会让物理或渲染失败；越界数值、重复 key、非 `.ogg`
  路径会以 `SOUND_INVALID` 拒绝整个包。
- **地面轰油门（`rev`）**：`Space`（或手刹蓄力时的 `W + Shift`）在驾驶员座上驱动一段循环 OGG。
  点按完成一次短轰并淡出；长按持续拉转，在约 3.5 秒的红线附近保持呼吸，松开后平滑淡出。
  未配置 `rev` 的车型（如越野吉普）按 `Space` 安静加速。`rev` 的 key 仍走 `sound.assets` 的内容寻址
  分发，服务端只通过 `proxy_sound_rev` 声明 key、音量和冷却，不注册任何 `SoundEvent`。

---

## 18. `actuators` — 舱门、灯光与起落架

`actuators` 是可选块，整段省略时零执行器、零额外状态。三个子块相互独立，可以只启用其中一个。

```jsonc
"actuators": {
  "doors": [
    {
      "id": "left",
      "variable": "door_l",
      "move_ticks": 10,
      "reach": 3.0,
      "closed_hitbox": { "center": [0.0, 1.0, 0.0], "half": [0.4, 0.7, 0.2] },
      "open_hitbox": { "center": [0.1, 1.1, 0.5], "half": [0.5, 0.8, 0.3] },
      "auto_close_on_mount": false,
      "auto_close_on_engine_start": true,
      "open_sound": "doorplaneopen",
      "close_sound": "doorplaneclose"
    }
  ],
  "lights": {
    "enabled": true,
    "default_on": false,
    "definition_file": "lights/lights.json",
    "lod_distance": 96.0
  },
  "landing_gear": {
    "enabled": true,
    "deployed_by_default": true,
    "gear_variable": "landing_gear",
    "hatch_variable": "gear_hatch",
    "move_ticks": 10
  }
}
```

### 18.1 `doors` — 可互动舱门

| 字段 | 类型 | 默认 | 约束 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `id` | string | 必填 | `^[a-z0-9_.-]+$`，≤ 64，同一包内唯一 | 舱门标识，用于日志与状态位 |
| `variable` | string | 空 | 必须是动态动画变量 | 驱动骨骼动画；建议写 `door_l`/`door_r`/`sidedoor_l`/`sidedoor_r`。省略时会退化为 `id`，通常不在白名单而失败 |
| `move_ticks` | int | `10` | `1`–`200`；`0` 取默认 | 开/关动画时长 |
| `reach` | float | `3.0` | `1.0`–`8.0` | 服务端射线交互距离（格），服务端会留少量延迟余量 |
| `closed_hitbox` | object | 默认包围盒 | `center`/`half` 或 `center_x/y/z`、`half_x/y/z` | 关门状态的命中盒 |
| `open_hitbox` | object | 同 `closed_hitbox` | 同上 | 开门状态的命中盒；两状态之间按进度插值 |
| `auto_close_on_mount` | boolean | `false` | — | 车主上车时自动关门 |
| `auto_close_on_engine_start` | boolean | `true` | — | 引擎从停止进入运转时自动关门 |
| `open_sound` / `close_sound` | string | 空 | ≤ 128 字符 | 客户端本地播放的开门/关门音；不注册 `SoundEvent` |

- 最多 **4** 扇门；超过、重复 `id`、非法命中盒 → `ACTUATORS_INVALID` / `DOOR_INVALID`。
- 准星右键门命中盒即可请求开关；请求经服务端校验归属、距离与 `requestId` 去重后才会改变状态。
- 门的开关进度、命中盒与音效都由客户端按服务端权威状态插值；每扇门的状态位持久化在实例的
  `actuatorFlags` 中（bit0–3）。
- 活动门必须做成独立骨骼，pivot 放在铰链处；不要把门面塞进机身骨骼，否则旋转中心错误。

### 18.2 `lights` — 载具灯光

| 字段 | 类型 | 默认 | 约束 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `enabled` | boolean | `false` | — | 是否启用灯光系统（启用后 `L` 键有效） |
| `default_on` | boolean | `false` | — | 新实例的默认灯光状态 |
| `definition_file` | string | 空 | 归一化为 `lights/<安全文件名>.json` | 包内灯光定义；非空时文件必须存在，为空时只保留开关状态、不加载任何灯具 |
| `lod_distance` | float | `96.0` | `>= 0` | 超过该距离停止渲染灯光（格） |

- 灯光定义最大 **64 KiB**、最多 **64** 个条目；缺失文件 → `LIGHTS_MISSING`，超限 →
  `LIGHTS_TOO_LARGE` 或 `LIGHTS_INVALID`。
- 灯光状态持久化在 `actuatorFlags` 的 bit4，重连与重启后恢复。

**`lights/*.json` 灯光定义格式**

文件可以是根数组、`{"lights":[...]}` 包装，或单个对象：

```jsonc
[
  {
    "objectName": "nav_light_left",
    "emissive": true,
    "color": "FF3030",
    "center": [0.0, 0.0, 0.0],
    "brightnessAnimations": [
      { "variable": "lights_on", "animationType": "visibility", "clampMin": 0.0, "clampMax": 1.0 }
    ],
    "blendableComponents": [
      { "pos": [0.0, 0.0, 0.0], "axis": [1.0, 0.0, 0.0],
        "flareWidth": 0.6, "flareHeight": 0.6, "beamDiameter": 0.0, "beamLength": 0.0 }
    ]
  }
]
```

| 字段 | 类型 | 默认 | 说明 |
| :--- | :--- | :--- | :--- |
| `objectName` | string | 必填 | 模型对象名，精确匹配（大小写不敏感，可含 `&`），≤ 128 字符 |
| `emissive` | boolean | `false` | 为 `true` 时该对象（或其骨骼子树）的灯面用纯色加色重绘，并设为全亮 |
| `independent` | boolean | `false` | 关闭机身灯开关时，该灯具仍可按自身亮度动画显示 |
| `color` | string | `FFFFFF` | 6 位 RGB；支持 `"RRGGBB"` 或 `"#RRGGBB"`；也可写 `color_rgb` 整数 |
| `center` | float[3] | 可省略 | 组件 `pos` 的参照中心（模型空间）；省略时使用灯具对象局部中心 |
| `brightnessAnimations[]` | array | 空 | ≤ 8 项亮度/可见性条件 |
| `blendableComponents[]` | array | 空 | ≤ 8 项光斑/光锥组件 |

`brightnessAnimations[]` 每项：

| 字段 | 类型 | 默认 | 说明 |
| :--- | :--- | :--- | :--- |
| `variable` | string | 必填 | 条件变量名；前缀 `!` 表示取反；未知变量在运行时按 0 处理 |
| `animationType` | string | `visibility` | `visibility` / `inhibitor` / `translation` |
| `clampMin` / `clampMax` | float | `0` / `1` | 结果钳制范围；顺序反了会自动交换 |
| `axis` | float[3] | `[0,1,0]` | `translation` 类型的移动轴 |
| `offset` | float | `0` | 平移或阈值偏移 |

**地面灯光变量（`brightnessAnimations[].variable`）**

| 变量 | 点亮条件 |
| :--- | :--- |
| `headlight` / `headlights` | `L` 大灯总开关；不依赖离地高度 |
| `brake_light` / `brake_lights` | 脚刹或手刹 |
| `reverse_light` / `reverse_lights` | 正在倒车 |
| `turn_left_light` / `turn_right_light`（别名 `turn_signal_left/right`、`left/right_turn_light`） | 自动左/右转向；双闪时两侧同时为 1 |
| `hazard_light` / `hazard_lights` | 耐久严格 `< 20%` 的自动双闪 |
| `8_8_0_cycle` | 周期修饰：8 tick 亮、8 tick 灭、相位偏移 0 |

以 `_cycle` 结尾的变量按名称末三段解析为 `on_off_offset`（单位 tick），例如 `8_8_0_cycle` 表示亮 8 tick、灭 8 tick、无相位偏移。缺失或非法段求值为 0，不会向渲染器注入 `NaN`。转向灯与双闪灯条应配置 `independent: true`，否则机身大灯关闭时不会闪烁；左右与前后灯条共用同一周期变量即可保证绝对同相。

**骨骼灯锚点**

`objectName` 既可命中 cube/mesh，也可命中**骨骼组名**（如 `mustang2`、`jeep-body`）。命中骨骼时，灯光渲染器通过 `BBModelRenderer.ObjectRenderHook#onBone` 在骨骼局部变换内挂载光斑/光锥，`blendableComponents[].pos` 按**骨骼局部坐标**解释；若声明 `center`，则按 `pos - center` 换算，未声明时直接使用 `pos`。因此灯锚点坐标不要混用模型世界坐标，也不随 `model.scale` 缩放。

`blendableComponents[]` 每项：

| 字段 | 类型 | 默认 | 说明 |
| :--- | :--- | :--- | :--- |
| `pos` | float[3] | `[0,0,0]` | 组件锚点（模型空间），与 `center` 的差值作为局部偏移 |
| `axis` | float[3] | `[0,1,0]` | 光斑朝向与光锥方向 |
| `flareWidth` / `flareHeight` | float | `0` | 光斑尺寸；任一为 0 时不画光斑 |
| `beamDiameter` / `beamLength` | float | `0` | 光锥直径/长度；任一为 0 时不发射光锥 |

- 灯具可挂在任意活动骨骼下，位置与朝向会跟随门、起落架和动画骨骼同步变换。
- 光斑与光锥使用平台自有的 GPL-3.0 加色发光管线（`BlendFunction.LIGHTNING`），不写 raw
  OpenGL，也不注册 `Light` / `ParticleType` 等同步 registry。
- 建议把每个灯面/灯具做成**独立 mesh 或骨骼**，对象名与 `objectName` 完全一致；不要把灯面与
  机身混在同一个 mesh，否则 `emissive` 会把整块机身重绘成发光。

### 18.3 `landing_gear` — 可收放起落架

| 字段 | 类型 | 默认 | 约束 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `enabled` | boolean | `false` | — | 是否启用（启用后 `G` 键有效） |
| `deployed_by_default` | boolean | `true` | — | 首次召唤时是否放下 |
| `gear_variable` | string | `landing_gear` | 必须是动态动画变量 | 起落架收放进度变量 |
| `hatch_variable` | string | `gear_hatch` | 必须是动态动画变量 | 起落架舱盖开合进度变量 |
| `move_ticks` | int | `10` | `1`–`200`；`0` 取默认 | 收放动画时长 |

- 起落架状态持久化在 `actuatorFlags` 的 bit5；HUD 与屏幕提示会显示当前状态。
- 起落架完全按数据驱动：平台不关心载具是轮式、滑橇还是浮筒，只驱动声明的变量。
- 变量名不在白名单或 `move_ticks` 越界 → `ACTUATORS_INVALID` / `LANDING_GEAR_INVALID`。

---

## 19. `render` — 半透明部件与螺旋桨模糊盘

```jsonc
"render": {
  "translucent_parts": ["windshield", "canopy_glass"],
  "propeller_blurs": [
    {
      "blade_bone": "propeller",
      "blur_bone": "blur_propeller",
      "blur_start": 0.35,
      "blur_full": 0.75
    }
  ]
}
```

| 字段 | 类型 | 默认 | 约束 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `translucent_parts` | string[] | 空 | ≤ **32** 项 | 按骨骼/元素名精确匹配（大小写不敏感），用半透明管线渲染 |
| `propeller_blurs` | array | 空 | ≤ **8** 项 | 螺旋桨实体桨叶与模糊盘绑定 |
| `propeller_blurs[].blade_bone` | string | 必填 | 非空骨骼名 | 实体桨叶骨骼 |
| `propeller_blurs[].blur_bone` | string | 必填 | 非空骨骼名 | 模糊盘骨骼 |
| `propeller_blurs[].blur_start` / `blur_full` | float | `0.35` / `0.75` | `0 <= start < full <= 1` | 模糊盘开始显现/完全显现的归一化功率阈值 |

- 半透明部件（挡风玻璃、座舱罩等）在模型中必须是独立骨骼或独立元素，名称与列表完全一致；
- 模糊盘在 `blur_start` 到 `blur_full` 之间淡入，实体桨叶同步淡出；超过 `blur_full` 后只画
  模糊盘，适合高速旋转；
- 列表超限、名称为空、阈值不满足 `start < full` → `RENDER_INVALID`。

---

## 20. `physics` — 引擎响应与地面滑行

现代 `physics` 块只承载平台扩展键；IA 的 26 个物理键仍写在 `properties` 中。

```jsonc
"physics": {
  "engine_reaction_speed": 72.0,
  "ground_taxi_speed": 4.5,
  "takeoff_roll_distance": 28,
  "landing_brake_distance": 42,
  "tuning_bounds": {
    "gear_ratio": [-0.4, 0.4],
    "drift_balance": [-0.5, 0.5]
  }
}
```

| 字段 | 类型 | 默认 | 范围 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `engine_reaction_speed` | float | `0` | `0`–`1000` | 引擎功率响应速度；`<= 0` 时沿用 `acceleration` 推导公式 |
| `ground_taxi_speed` | float | 不配置 | `0`–`20`（m/s） | 地面零油门稳态滑行速度；不配置则沿用旧 `pushSpeed` 公式 |
| `takeoff_roll_distance` | number | 不配置 | `1`–`1024` 格 | 固定翼从静止全油门滑跑到抬轮参考速度的标称距离 |
| `landing_brake_distance` | number | 不配置 | `1`–`1024` 格 | 固定翼以抬轮参考速度触地后全刹到停稳的标称距离 |
| `tuning_bounds` | object | 剖面内置模板 | 每轴 `[min, max]`，`[-1, 1]` | **AIR 载具**的 5 轴航空调校边界；轴键为 `gear_ratio`、`drift_balance`、`brake_bias`、`suspension`、`steering_ratio`（与 `ground.tuning_bounds` 同构），`[0, 0]` 锁定该轴。缺省按 `flight_profile` 使用保守模板 |

- `ground_taxi_speed` 配置后，地面零油门且按前进/后退轴时，水平速度会平滑收敛到该值，
  **稳态不受 `groundFriction` / `horizontalDecay` 影响**；`0.0` 表示地面前后输入严格不产生
  水平位移（直升机在地面工作转速下也不会自行前滑）。
- `engine_reaction_speed` 的读取优先级：`physics.engine_reaction_speed` >
  `properties.engine_reaction_speed`。
- 仅使用表中平台扩展键时可与 `properties` 同时声明。`engineSpeed`、`rollFactor` 等 IA 旧键仍按旧别名迁移并告警。

### 20.1 固定翼起降距离

两个距离字段从服务端 `26.41.78+26.2` 起生效。它们只适用于 `type: AIR` 且 `flight_profile: AIRPLANE` 的定义，可独立设置。省略的字段沿用相应的 IA 行为。

起飞距离以静止、直线、干燥平地和全油门为基准。已有地速、引擎起转和跑道条件会影响实际滑跑。刹车距离以接地后立即全刹为基准，实际距离随接地速度的平方变化。

抬轮参考速度取正常标称极速 `engineSpeed × 500` 的 70% 和 `2.1 / lift` 中较大值，并限制在 8–35 m/s。`lift` 不为正时只参考正常标称极速。非有限值、越界值或在其他剖面填写任一起降距离时，服务端隔离该包。更新 ZIP 后执行 `/flymetothemcoo reload`，已召唤的载具可收纳后重新召唤应用配置。

---

## 21. `ground` — 地面物理

`type: "GROUND"` 的 `vehicle.jsonc` 可声明根键 `ground`。整节省略时使用 `STREET` 模板，旧包保持 100% 向后兼容；`AIR` 不消费本节。`profile` 只选择默认模板，任意字段都可在同一节内覆盖。非法枚举、`NaN`/`Infinity`、越界值或非 4 个三元组的 `wheel_positions` 会以 `GROUND_INVALID` 拒绝该包。

| 字段 | 含义 | STREET / RACE / OFFROAD 默认 | 合法范围 |
| :--- | :--- | :--- | :--- |
| `profile` | 默认模板 | `STREET` | `STREET` / `RACE` / `OFFROAD` |
| `step_height` | 可跨越台阶高度（格） | 0.5 / 0.0 / 1.0 | `[0, 1.5]` |
| `max_forward_speed` | 前进极速（m/s） | 28 / 36 / 21 | `[1, 80]` |
| `max_reverse_speed` | 倒车极速（m/s） | 8 / 9 / 7.5 | `[0, 40]` |
| `acceleration` | 驱动加速度（m/s²） | 7.5 / 9.5 / 5.8 | `[0.5, 40]` |
| `braking` | 脚刹减速度（m/s²） | 14 / 17 / 12.5 | `[0.5, 60]` |
| `engine_braking` | 松油门发动机制动（m/s²） | 1.6 / 2.0 / 1.8 | `[0, 20]` |
| `handbrake_decel` | 手刹减速度（m/s²） | 11 / 10 / 12 | `[0, 60]` |
| `turn_rate_max` | 最大转向角速度（°/s） | 90 / 105 / 78 | `[5, 360]` |
| `turn_rate_high_speed_factor` | 高速转向衰减系数 | 0.55 / 0.60 / 0.48 | `[0, 0.95]` |
| `steering_smoothing` | 转向平滑系数 | 0.35 / 0.42 / 0.28 | `[0.01, 1]` |
| `grip` | 正常横向抓地 | 0.90 / 0.88 / 0.82 | `[0.05, 1]` |
| `drift_grip` | 手刹横向抓地 | 0.52 / 0.34 / 0.48 | `[0.05, 1]` |
| `drift_yaw_gain` | 漂移转向增益（纯耗散，无 Boost） | 1.25 / 1.45 / 1.18 | `[0.5, 3]` |
| `surface_friction_sensitivity` | 方块摩擦敏感度 | 0.85 / 1.0 / 0.45 | `[0, 1.5]` |
| `suspension_travel` | 悬挂行程（格） | 0.14 / 0.08 / 0.36 | `[0, 1]` |
| `suspension_stiffness` | 悬挂弹簧刚度（越低越软、吸震越慢） | 0.55 / 0.85 / 0.28 | `[0.05, 1]` |
| `suspension_damping` | 悬挂弹簧阻尼（抑制回弹振荡） | 0.78 / 0.92 / 0.66 | `[0.05, 1]` |
| `body_pitch_factor` | 动态俯仰载荷系数 | 0.45 / 0.35 / 0.36 | `[0, 2]` |
| `body_roll_factor` | 动态横滚载荷系数 | 0.55 / 0.40 / 0.42 | `[0, 2]` |
| `mass_kg` | 质量（kg） | 1300 / 1150 / 1650 | `[100, 10000]` |
| `rolling_resistance` | 滚动阻力 | 0.018 / 0.015 / 0.025 | `[0, 0.2]` |
| `drag_coefficient` | 风阻系数 | 0.42 / 0.35 / 0.55 | `[0, 2]` |
| `steering_deadzone` | 转向死区 | 0.03 | `[0, 0.5]` |
| `climb_speed` | 台阶/贴地最大抬升（格/tick） | 0.28 | `[0.02, 1]` |
| `wheel_radius` | 车轮半径（格） | 0.45 | `[0.1, 2]` |
| `wheelbase` | 轴距（格） | 2.6 | `[0.5, 10]` |
| `track_width` | 轮距（格） | 1.5 | `[0.5, 10]` |
| `body_length` | 碰撞足迹整车长度（格），用于多子盒纵列防车头穿墙；`0` 或省略时按四轮外缘自动推导 | 0（自动） | `[0, 16]` |
| `tire_type` | 可选轮胎预设（`DEFAULT` / `ROAD` / `RACE` / `OFFROAD` / `SNOW`）；`DEFAULT` 普通驾驶保持传统中心摩擦、漂移使用 `ROAD` 四轮表，显式指定后普通与漂移均按四轮表计算 | `DEFAULT` | 枚举值 |
| `max_pitch_deg` | 最终俯仰限幅（°） | 32 | `[1, 89]` |
| `max_roll_deg` | 最终横滚限幅（°） | 26 | `[1, 89]` |
| `launch_control_enabled` | 启用原地拉转弹射起步 | `true` | 布尔 |
| `launch_charge_seconds` | `W+Space` / `W+Shift` 满蓄力所需秒数 | 1.5 | `[0.3, 5.0]` |
| `launch_speed_ratio` | 满蓄力释放时获得的极速比例 | 0.38 / 0.48 / 0.30 | `[0.0, 0.7]` |
| `wheel_positions` | 4 个 `[x,y,z]`，顺序 FL/FR/RL/RR，车头 `+Z` | 前轴 `z=+wheelbase/2`、后轴 `-wheelbase/2`；左右轮对称分布在 `±track_width/2` | 恰 4 个三元组，坐标 `[-32, 32]` |
| `tuning_bounds` | 5 轴基础调校边界对象：`gear_ratio`、`drift_balance`、`brake_bias`、`suspension`、`steering_ratio` | 各剖面内置子区间 | 每轴 `[min, max]` 在 `[-1, 1]` 内且 `min <= max`；`[0, 0]` 锁定该轴；缺省轴继承 `profile` 模板 |
| `drivetrain` | 可选的驱动形式与限滑差速器对象；未声明时保持旧单一驱动行为 | 不配置 | `layout` 必填 `FWD`/`RWD`/`AWD`；`FWD`/`RWD` 固定前轴扭矩 1/0 且禁止写 `front_torque_ratio`；`AWD` 的 `front_torque_ratio` 为 `[0.05, 0.95]`（缺省 0.5）；`lsd_accel`/`lsd_coast` 为 `[0, 1]`（缺省 0） |

```jsonc
"ground": {
  "profile": "OFFROAD",
  "max_forward_speed": 22.0,
  "step_height": 1.0,
  "wheel_positions": [
    [-0.75, 0.45, 1.3],
    [ 0.75, 0.45, 1.3],
    [-0.75, 0.45, -1.3],
    [ 0.75, 0.45, -1.3]
  ],
  // 可选：收窄或锁定改装工坊的 5 个基础轴
  "tuning_bounds": {
    "gear_ratio": [-0.6, 0.6],
    "steering_ratio": [-0.2, 0.2]
  },
  // 可选：声明驱动形式与限滑差速器，工坊才会出现「驱动与差速器」
  "drivetrain": {
    "layout": "AWD",
    "front_torque_ratio": 0.4,
    "lsd_accel": 0.3,
    "lsd_coast": 0.15
  }
}
```

- `wheel_positions[].y` 是**轮轴中心高度**，不是地面高度；实际载具包通常取 `wheel_radius`，地面接触由求解器按 `wheel_radius` 与地形采样计算。四个轮位必须与模型轮组逐一对应。
- 未声明 `wheel_positions` 时，平台按 `wheelbase` / `track_width` 生成对称四轮。
- `launch_control_enabled = false` 时，`W+Space` / `W+Shift` 只保留普通脚刹与手刹，不蓄力、不弹射。
- `tuning_bounds` 只决定**改装工坊滑块的可调范围**，不改变原厂物理值；缺省轴继承 `profile` 模板，`[0, 0]` 表示锁定。完全不声明该块时行为与旧包一致。
- `drivetrain` 是 opt-in：未声明时保持历史单一驱动行为；`FWD` / `RWD` 的 `front_torque_ratio` 固定为 `1` / `0` 且不得显式书写，仅 `AWD` 可设 `[0.05, 0.95]`；`lsd_accel` / `lsd_coast` 为 `[0, 1]`（缺省 `0`，开放式差速器）。声明后 `GroundPhysicsSolver` 按四轮附着与限滑差速结算驱动力与偏航力矩。
- 载具包 `reload` 后若收窄 `tuning_bounds` 或移除 `drivetrain`，该车已有调校会自动 clamp 并持久化自愈；服务端会统计到 `已修正调校实例`。
- 地面物理参数只影响 `GROUND`；飞行载具仍使用 `properties` 与 `physics`。地面包不需要也不应声明 `altitude`、`afterburner`、`flight_simulator` 或 `trails`（保留仅用于同 schema 兼容）。

---

## 22. 兼容字段与迁移

| 旧字段 | 新写法 | 行为 |
| :--- | :--- | :--- |
| `physics`（含 IA 旧键） | `properties` | 兼容并警告；`properties` 优先；只含现代扩展键时不告警 |
| `model.texture` | `model.textures` | 兼容并警告 |
| `model.lod` | `model.lod_distance` | 忽略旧布尔值 |
| `seats` | `passengerPositions` | 兼容并警告 |
| `limits.max_altitude_y` | `altitude.max_y` | 兼容并警告 |
| `craft.instant` / `repair.instant` | 删除 | 警告并忽略 |
| `destroy_confirm_seconds` | 删除 | 警告并忽略 |
| `time_seconds` / `queue_size` | 删除 | v4 整包拒绝 |

旧包（`schema_version` 1/2/3、无 manifest 的 `pack_format=0`）会在内存中迁移到 v4。迁移不会
写回原文件；建议尽快改成显式的 v4 写法，避免依赖默认值。

---

## 23. 常见校验错误速查

| 错误码 | 常见原因 |
| :--- | :--- |
| `SCHEMA_UNSUPPORTED` | `schema_version` 大于 4 |
| `DEFINITION_ID_INVALID` | `id` 含非法字符、长度超限或没有命名空间 |
| `DEFINITION_ID_NAMESPACE_MISMATCH` | `id` 前缀与 `pack_id` 不一致 |
| `VEHICLE_TYPE_INVALID` / `VEHICLE_TYPE_MISMATCH` | `type` 非法或与 manifest 不一致 |
| `FLIGHT_PROFILE_INVALID` | 使用了不支持的飞行预设，或 GROUND 用了飞行预设 |
| `DISPLAY_INVALID` | `name_key` / `description_key` 含非法字符，或简介超过 512 字符 |
| `MODEL_INVALID` | 缺少 `model.file`、扩展名错误、纹理文件非法 |
| `ASSET_FILE_INVALID` | 资源文件名含大写/路径/超长 |
| `texture_missing` / `texture_invalid` | 纹理不存在、不是 PNG、尺寸超过 2048 |
| `MODEL_TOO_MANY_FACES` / `ELEMENTS` / `BONES` | 模型过于复杂 |
| `FORMAT_UNSUPPORTED` | 模型格式不在 4.0–5.0，或 `model_format` 不是 `free` |
| `PROXY_ENTITY_INVALID` | 代理实体与载具类型不匹配 |
| `PROXY_BABY_REQUIRED` | AIR 载具的 `baby` 不是 `true` |
| `PROXY_OWNER_ONLY_REQUIRED` | `owner_only` 不是 `true` |
| `BOUNDING_BOX_INVALID` | 碰撞箱宽高 ≤ 0 或坐标超限 |
| `HITBOX_INVALID` | `hitbox` 宽高为负或非有限数 |
| `ALTITUDE_OUT_OF_RANGE` | `altitude.max_y` 不在 -64–2048 |
| `FUEL_INVALID` | `blocks_per_fuel` ≤ 0、`fuel_value` ≤ 0、条目同时有 item 和 tag |
| `FUEL_SYSTEM_INCOMPLETE` | v4 包缺少 `capacity` / `accepted`，或 `blocks_per_fuel` 与 `consumption` 都没写（v3 同规则） |
| `LIMITS_INVALID` | `allowed_dimensions` 空数组/非法元素，或碰撞参数为负/非数字 |
| `TRAILS_INVALID` | `trails` 不是数组、超过 16 个发射点、坐标超出 ±16 或参数为负 |
| `SOUND_INVALID` | 内置预设不存在、`volume` / `pitch` 越界、`bands`/`assets` 超限、音频 key 重复或 `.ogg` 非法 |
| `GROUND_INVALID` | `ground` 字段越界/非有限、`profile` 非法、`wheel_positions` 不是恰好 4 个三元组；`tuning_bounds` 轴不是 `[min, max]` 或越界；`drivetrain.layout` 非法、`FWD`/`RWD` 写了 `front_torque_ratio`、`AWD` 前轴扭矩不在 `[0.05, 0.95]`、LSD 不在 `[0, 1]` |
| `ANIMATION_INVALID` | `animation.name` 超过 128 字符，或 `animation.speed` 不在 `0.1`–`10.0` |
| `REPAIR_INVALID` | `health_per_batch` 缺失或 ≤ 0 |
| `MATERIAL_INVALID` | 材料条目同时有 `item` 和 `tag`，或两者都为空，或 `count` < 1 |
| `MATERIALS_TOO_MANY` | `craft.materials` 或 `repair.materials` 超过 10 项 |
| `ACTUATORS_INVALID` | `actuators` 结构错误、门超过 4 扇、变量不在白名单、命中盒非法 |
| `DOOR_INVALID` | 门 `id` / `variable` 非法、`move_ticks` / `reach` 越界、音效键过长 |
| `LANDING_GEAR_INVALID` | 起落架变量名非法或 `move_ticks` 越界 |
| `LIGHTS_INVALID` | 灯光 JSON 结构/字段非法、颜色不是 6 位 RGB、组件超限或坐标越界 |
| `LIGHTS_MISSING` | `actuators.lights.enabled = true` 但 `definition_file` 指向的文件不存在 |
| `LIGHTS_TOO_LARGE` | 灯光 JSON 超过 64 KiB |
| `RENDER_INVALID` | `translucent_parts` / `propeller_blurs` 超限、名称为空或阈值不满足 `start < full` |
| `PHYSICS_INVALID` | 平台物理字段数值越界或非有限，或在固定翼以外的剖面配置起降距离 |
| `UNKNOWN_ANIMATION_VARIABLE` | `animation.variables` 或执行器变量使用了 49 个可覆盖白名单之外的键（3 个自动信号变量只读） |
| `ANIMATION_VARIABLE_INVALID` | 动画变量值不是有限数字 |
| `JSON_TYPE_INVALID` | 字段类型写错（例如对象写成数组） |
| `JSON_DEPTH_EXCEEDED` | JSON 嵌套过深（vehicle 最大 32） |
| `DUPLICATE_JSON_KEY` | 同一个对象里出现重复键 |

> 所有错误都会写入 `event=pack.isolated` 或 `event=pack.reject` 日志。单包失败不影响其他包。
