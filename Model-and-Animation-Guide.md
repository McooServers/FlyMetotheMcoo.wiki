# Blockbench 模型、纹理与动画

本页说明如何制作能被平台正确加载的 `.bbmodel`：格式版本、模型朝向、比例、纹理、物理动画变量
与 LOD。

---

## 1. 支持的 Blockbench 格式

| 项目 | 要求 |
| :--- | :--- |
| `meta.format_version` | **4.0–5.0**；推荐 **4.10** 或 **5.0** |
| `meta.model_format` | 必须为 **`"free"`** |
| 导出类型 | Blockbench **Free Model**（不是 Java Block/Item、不是 Bedrock 几何） |
| 文件扩展名 | `.bbmodel` |
| 文件大小 | ≤ 4 MiB |

- `4.0–4.8` 可以加载，但服务端会记录兼容警告：`event=model.compat`。
- 低于 `4.0`、高于 `5.0`，或 `model_format` 不是 `free`，整包隔离：`FORMAT_UNSUPPORTED`。
- **Blockbench 5.0** 允许把骨骼元数据放在顶层 `groups[]`，`outliner[]` 节点可以只含 `uuid` / `isOpen` / `children`；平台按 UUID 合并 `groups[]` 后再构建骨骼树，不需要手动降级模型。
- 4.9 / 4.10 仍是兼容性最好的导出目标；使用 5.0 时请确认没有超出平台的元素、骨骼与面数上限。

### 1.1 必需结构

```text
{
  "meta": {
    "format_version": "4.10",
    "model_format": "free"
  },
  "resolution": { "width": 64, "height": 64 },
  "textures": [
    { "uuid": "...", "id": "...", "name": "biplane.png" }
  ],
  "elements": [ ... ],
  "outliner": [ ... ],
  "groups": [ ... ],           // Blockbench 5.0 可选：顶层骨骼元数据
  "animations": [ ... ]        // 可选
}
```

校验点：

- `meta.format_version`、`meta.model_format` 必须存在；
- `resolution.width` / `height` > 0 且 ≤ 4096；
- `textures[]` 每项必须有 `uuid`、`id`、`name`；
- `textures[].source`（base64 内嵌纹理）**允许存在但会被忽略**，外部 PNG 才是事实源；
- `elements[]` 的 `type` 只能是 `cube` 或 `mesh`；未知类型会警告并跳过；
- `outliner[]` 是骨骼/元素树；5.0 的 `groups[]` 按 UUID 合并进对应 outliner 节点；
- `animations[]` 可选，格式遵循 Blockbench 动画结构。

---

## 2. 模型朝向、原点与比例

### 2.1 朝向

建议让载具**正面朝 +Z**：

- Minecraft 实体的 `yaw = 0` 面向 +Z（南）；
- 平台不会替你做额外的 180° 翻转；
- 如果模型在游戏里“倒着飞”，请在 Blockbench 里把整个模型旋转 180° 后重新导出。

侧倾、俯仰由平台根据物理姿态应用，模型本身不需要预烘焙这些旋转。

### 2.2 原点

- 模型原点应位于载具的**旋转中心**，通常与碰撞箱原点一致；
- `hitbox` / `boundingBoxes` 的坐标都相对这个原点；
- `y = 0` 是载具的基准高度，`passengerPositions.y` 也从这里算起；
- 建议先在 Blockbench 里把模型底部对齐到 `y = 0`，再调整座位与碰撞箱。

### 2.3 比例

- Blockbench Free 模型的标准换算：**16 单位 = 1 格**；
- 按 16 单位/格建模时，`model.scale = 1.0` 即原始大小；
- 如果模型整体偏大或偏小，优先在 Blockbench 里缩放，再用 `model.scale` 微调；
- `model.scale` 会同时影响世界渲染与碰撞箱的视觉匹配，但**不会**自动改碰撞箱数值，二者需要
  手动保持一致。

### 2.4 GUI 3D 预览

机库中的 3D 预览使用与世界中相同的模型。自 `26.27.41+26.2` 起，仓库主舞台与全部载具卡片
都会按 `.bbmodel` 的真实包围球**自动居中并自适应缩放**，大翼展模型不会偏移或被裁切。

从 `26.37.69+26.2` 起，预览用客户端渲染时钟逐帧更新模型动画。主旋翼和尾桨按模型设定的转轴、方向和速率连续转动。关闭「预览自动旋转」可固定观察视角。

| 字段 | 作用 |
| :--- | :--- |
| `model.preview_scale` | 兼容保留字段，默认 1.0；预览已自动缩放，无需手动设置 |
| `model.preview_offset` | 兼容保留字段，默认 `[0,0,0]`；预览已自动居中，无需手动设置 |

说明：`preview_scale` 与 `preview_offset` 会被解析器接受并保存在定义中，但不会改变当前预览
画面。模型在预览与世界中复用同一份 `.bbmodel` 与纹理；如果模型在预览框里占比仍不合适，请优先
调整 Blockbench 中的模型尺寸。

### 2.5 地面载具建模规范

- **朝向**：车头朝 **`+Z`**，车身 **`+X`** 为左侧（`yaw = 0` 面向 `+Z` 时的驾驶员左手侧）。社区
  模型常见车头朝 `-Z`，可用 `model.yaw_offset = 180` 修正，或在 Blockbench 中烘焙后保持 `0`。
- **高度基准**：轮胎**底面**对齐到 `y = 0`。`ground.wheel_positions[].y` 是**轮轴中心**高度（实际载具包通常取 `wheel_radius`），不是轮底；两者不要混用。整体偏高/偏低时优先用 `model.origin_offset`
  平移模型，再重算座位、碰撞箱与轮位。
- **车轮**：四个轮组建议命名为 `wheel_fl` / `wheel_fr` / `wheel_rl` / `wheel_rr` 并挂在独立骨骼下，
  由 `wheel_spin` 驱动连续转动；前轮另用 `wheel_steer` 驱动转向，悬挂上下位移使用
  `suspension_fl` / `suspension_fr` / `suspension_rl` / `suspension_rr`。
- **2 层方向盘**：方向盘必须拆成两层骨骼——父骨骼承载转向柱倾角与盘面法线，子骨骼只做绕盘面
  法线的平转。平转子骨骼用 `steering_wheel`（×180°）驱动；单骨骼直接把整盘绕世界轴转动会在
  倾斜方向盘上产生错误进动。
- **骨骼灯锚点**：每个灯面、灯条或灯具做成独立骨骼/mesh，对象名与 `lights/*.json` 的
  `objectName` 完全一致。命中骨骼时，平台在 `BBModelRenderer.ObjectRenderHook#onBone` 回调内
  按**骨骼局部坐标**挂载光斑/光锥：`blendableComponents[].pos` 不要填模型世界坐标，也不随
  `model.scale` 缩放；若声明 `center`，实际偏移为 `pos - center`。
- **安全灯与转向灯**：刹车灯、倒车灯、左右转向灯与双闪灯条建议配置 `independent: true`，让它们在
  `L` 大灯关闭时仍能点亮；周期闪烁使用 `8_8_0_cycle` 亮度变量。

---

## 3. 纹理

### 3.1 放置与命名

```text
textures/
└─ biplane.png
```

对应定义：

```jsonc
"model": {
  "file": "biplane.bbmodel",
  "textures": [
    { "name": "biplane.png", "file": "biplane.png" }
  ]
}
```

- `name` 建议与 `.bbmodel` 中 `textures[].name` 一致；
- `file` 必须是小写安全文件名，以 `.png` 结尾；
- 平台按以下顺序查找：
  1. `textures/<file>`
  2. `textures/entity/<file>`
  3. 根目录 `<file>`
  4. `assets/flymetothemcoo/textures/entity/<file>`

### 3.2 限制

| 项目 | 限制 |
| :--- | :--- |
| 格式 | PNG（校验签名与 IHDR，不只看扩展名） |
| 宽高 | 每边 ≤ **2048** |
| 文件名 | `^[a-z0-9_.-]+$`，≤ 128 字符 |
| 子目录穿越 | 禁止 |
| 缺失 | 整包隔离：`texture_missing` |

### 3.3 建议

- 64×64 或 128×128 通常足够；更大纹理只在确有细节需求时使用；
- 保持纹理为像素风、关闭抗锯齿；
- 不要把多套载具的纹理塞进一个包；
- 如果使用 IA 的纹理，必须遵守 GPL-3.0 与署名要求。

---

## 4. 物理动画变量

### 4.1 变量清单

平台在每帧渲染前写入以下 **52 个变量**，Blockbench 关键帧表达式可以用它们驱动动画：

- **11 个活动变量**：由遥测与客户端插值每帧写入；
- **6 个保留变量**：IA 兼容，当前恒为 0；
- **12 个执行器/操纵杆变量**：每帧先清零，再由服务端权威状态与本地输入插值写入；
- **20 个地面物理变量**：由 10 Hz 地面遥测经客户端平滑后写入，非地面载具每帧归零；
- **3 个自动信号变量**：`turn_left` / `turn_right` / `hazard`，由服务端自动转向与双闪状态驱动，只读。

下表把成对变量合并展示；实际注册名共 **52 个**。其中 `vehicle.jsonc` 的 `animation.variables`
只允许覆盖前 **49 个**（29 个基础变量 + 20 个地面变量），3 个自动信号变量不接受常量覆盖。

| 变量 | 来源 | 说明 |
| :--- | :--- | :--- |
| `time` | 渲染时间（秒） | 持续增长，可用于周期动画 |
| `engine_rotation` | 引擎累计旋转 | 螺旋桨/涡轮旋转 |
| `pressing_interpolated_x` | 平滑横向输入 | 左/右转向量，约 `[-1, 1]` |
| `pressing_interpolated_y` | 平滑油门输入 | 油门量，约 `[0, 1]` |
| `pressing_interpolated_z` | 平滑俯仰输入 | 抬头/低头量，约 `[-1, 1]` |
| `yaw` | 载具偏航角 | 度 |
| `pitch` | 载具俯仰角 | 度 |
| `roll` | 载具滚转角 | 度 |
| `velocity_x` | 速度 X | 格/tick 量级 |
| `velocity_y` | 速度 Y | 格/tick 量级 |
| `velocity_z` | 速度 Z | 格/tick 量级 |
| `turret_yaw` | 炮塔偏航 | 保留，恒 0（武器不启用） |
| `turret_pitch` | 炮塔俯仰 | 保留，恒 0 |
| `turret_cooldown` | 炮塔冷却 | 保留，恒 0 |
| `balloon_pitch` | 气球俯仰 | 保留，恒 0（气囊不启用） |
| `balloon_roll` | 气球滚转 | 保留，恒 0 |
| `chest` | 宝箱开合 | 保留，恒 0 |
| `door_l` / `door_r` | 左/右门执行器进度 | 动态，`0`–`1`，服务端门状态插值 |
| `sidedoor_l` / `sidedoor_r` | 侧门/舱门执行器进度 | 动态，`0`–`1` |
| `landing_gear` | 起落架收放进度 | 动态，`0`–`1` |
| `gear_hatch` | 起落架舱盖开合进度 | 动态，`0`–`1` |
| `gear_state` | 起落架当前状态快照 | 动态，`0`–`1`，供离散表达式判断 |
| `lever_stick` / `lever_stick_z` | 驾驶杆横向/纵向位移 | 动态，输入插值 |
| `stick` / `stick_animation` | 驾驶杆姿态/动画总线 | 动态，输入插值 |
| `throttle` | 油门杆位移 | 动态，输入插值 |
| `wheel_spin` | 车轮累计旋转角 | 地面，度，连续外推 |
| `wheel_steer` | 前轮标准化转向 | 地面，`[-1, 1]`；A 左转为正、D 右转为负 |
| `steering_wheel` | 方向盘标准化转向 | 地面，`[-1, 1]`；乘 180 得盘面转角（度） |
| `speed` | 总速度 | 地面，m/s，非负 |
| `forward_speed` | 纵向速度 | 地面，m/s，倒车为负 |
| `brake` / `handbrake` | 脚刹 / 手刹状态 | 地面，`0` / `1` |
| `drift_angle` | 侧滑角 | 地面，度 |
| `body_pitch_dyn` | 加速抬头 / 刹车点头 | 地面，度 |
| `body_roll_dyn` | 过弯动态侧倾 | 地面，度 |
| `suspension_fl` / `suspension_fr` | 前左 / 前右悬挂行程 | 地面 |
| `suspension_rl` / `suspension_rr` | 后左 / 后右悬挂行程 | 地面 |
| `on_ground` | 接地状态 | 地面，`0` / `1` |
| `headlights` | 大灯总开关 | 地面/灯光，`0` / `1`，仅跟随 `L`，不依赖 AGL |
| `brake_lights` | 刹车灯 | 地面/灯光，脚刹或手刹点亮 |
| `reverse_lights` | 倒车灯 | 地面/灯光，倒车点亮 |
| `turn_left` / `turn_right` | 自动左 / 右转向灯 | 地面/灯光，只读；双闪时两侧同时为 1 |
| `hazard` | 低耐久自动双闪 | 地面/灯光，只读；耐久严格 `< 20%` |
| `hood` / `trunk` | 机盖 / 后备箱预留 | 地面，默认 0 |

说明：

- 52 个变量全部可用于关键帧表达式；炮塔、气球、宝箱相关变量当前恒为 0，动画会静止。
- `animation.variables` 的白名单只有 49 个：3 个自动信号变量由服务端位标志驱动，写入常量会以
  `UNKNOWN_ANIMATION_VARIABLE` 拒绝整包。
- 变量名区分大小写，必须完全一致。
- 执行器/操纵杆变量由 `ClientActuatorController` 与输入插值每帧写入，不来自
  `animation.variables` 常量；每帧渲染前会先清零，避免上一位载具的数值泄漏到下一辆。
- 地面变量由 `ProxyGroundTelemetryPayload`（≤10 Hz）经 `GroundTelemetrySmoother` 插值后写入；
  飞行载具每帧归零，禁止跨载具复用上一帧值。
- 如果在 `vehicle.jsonc` 的 `animation.variables` 中覆盖变量，值必须是有限数字；未知变量在
  schema v4 下会整包拒绝（`UNKNOWN_ANIMATION_VARIABLE`）。

### 4.2 三角面与多边形 mesh

平台完整支持 Blockbench Free 模型中的三角形与超过 4 顶点的多边形：

- 3 顶点面按退化四边形 `(v0, v1, v2, v2)` 提交。重复顶点不产生面积，UV 与法线顺序保持不变。
- 4 顶点面按普通四边形提交。
- **超过 4 顶点**按扇形三角化：以第 0 个顶点为扇心，依次拆成
  `(0, i, i+1, i+1)` 的退化四边形。
- 退化三角形（重复或共线顶点）会使用有限兜底法线 `(0, 1, 0)`，不会产生 NaN 或整帧渲染异常。
- 三角化后的每个三角形仍计入模型总面数（上限 **3000**）；顶点很多的多边形请预留面数预算。
- 平台内部保证 QUADS 管线始终收到 4 个顶点；作者不需要手动拆分，但应控制总面数。

### 4.3 动画器解析规则（制作舱门/起落架必读）

平台为每个渲染对象查找动画器时遵循两条规则：

1. **UUID 精确命中优先**：只要 animator 的 UUID 与对象 UUID 一致，就直接使用它。
2. **名称回退只对骨骼生效**：仅当当前对象是 `BBBone`（骨骼）时，才允许用 animator 的
   `name` 回退匹配；mesh / cube 叶节点永远不会按名称回退。

这样可以兼容 Blockbench 重建 outliner 后产生的 UUID 漂移，同时避免“骨骼 animator 被门 mesh
再执行一次”：如果 mesh 也按名称回退，门会绕自己的 `origin = 0` 再旋转一次，直接被甩到机头。

制作可互动舱门/起落架的建议：

- 把活动部件放进**独立骨骼**（例如 `DoorL`、`GearL`），骨骼的 pivot / origin 放在铰链处；
- 门/起落架的面作为该骨骼的子 mesh，不要给 mesh 本身设置旋转关键帧；
- animator 目标选骨骼，变量写 `door_l` / `landing_gear`；
- 在 Blockbench 中确认活动件类型是 bone（outliner 中的文件夹），而不是只含一个 mesh 的组；
- 若活动件仍不动，先检查对象类型与 pivot，再检查变量名是否在白名单内。

### 4.4 加法发光灯具的模型面命名约定

- 每个灯面/灯具做成**独立 bone 或 mesh**，对象名与 `lights/*.json` 的 `objectName`
  **完全一致**（大小写不敏感，可包含 `&` 等字符）。
- 没有强制前缀或后缀；关键是精确对象名匹配。推荐命名如 `light_nav_left`、`light_taxi`、
  `light_landing_&`，并避免与机身 mesh 重名。
- `emissive: true` 会把该对象（若是骨骼则包含其子树）的灯面用纯白/指定颜色加色重绘，并设为
  全亮。因此**不要把灯面和机身放在同一个 mesh**，否则整块机身都会发光。
- 灯具可以挂在任意活动骨骼下，位置与朝向会跟随门、起落架、螺旋桨等动画骨骼变换。
- 光斑/光锥不在模型面里绘制，由 `blendableComponents` 的 `pos` / `axis` / `flare*` /
  `beam*` 声明。
- 所有灯面仍计入模型总面数上限。

### 4.5 螺旋桨模糊盘与半透明部件

**螺旋桨模糊盘**

- 实体桨叶与模糊盘分别是两个独立骨骼：`blade_bone` 与 `blur_bone`；
- 模糊盘通常是一个与桨盘同轴的圆盘 mesh，纹理使用径向模糊/透明贴图；
- 平台按归一化功率在 `blur_start`（默认 `0.35`）到 `blur_full`（默认 `0.75`）之间交叉淡化：
  低于起点只画桨叶，超过终点只画模糊盘；
- 模糊盘骨骼不要承担额外的偏航/俯仰动画，保持与桨叶同轴即可。

**半透明部件**

- 挡风玻璃、座舱罩等半透明面放进独立骨骼或独立元素，名称写进
  `render.translucent_parts`（精确匹配，大小写不敏感）；
- 这些部件会使用 `entityTranslucent` 渲染，适合带 alpha 的玻璃纹理；
- 透明部件与模糊盘同样计入模型面数与纹理预算；不要把整块机身设为半透明。

---

## 5. mXparser 表达式

IA 的 `.bbmodel` 动画允许关键帧值是表达式字符串，平台用 mXparser 求值。

### 5.1 在哪里写

在 Blockbench 动画模式中，选中骨骼，把关键帧的位置/旋转/缩放值替换为表达式。导出的
`.bbmodel` 中对应：

```json
"keyframes": [
  {
    "time": 0,
    "data_points": [
      { "x": "0", "y": "0", "z": "engine_rotation" }
    ]
  }
]
```

部分 Blockbench 版本不支持直接在 UI 里输入任意表达式；此时可以先导出，再用文本编辑器修改
`data_points` 的字符串值，平台会正常求值。

### 5.2 常用示例

**螺旋桨持续旋转**（绕前进轴）：

```text
engine_rotation
```

**副翼随转向偏转**：

```text
pressing_interpolated_x * 20
```

左右副翼方向相反时，另一侧写：

```text
-pressing_interpolated_x * 20
```

**方向舵随转向偏转**（通常绕 Y 轴）：

```text
-pressing_interpolated_x * 15
```

**升降舵随俯仰输入偏转**：

```text
pressing_interpolated_z * 15
```

**机身随物理俯仰轻微摆动**：

```text
pitch * 0.1
```

**高速抖动**：

```text
sin(time * 720) * velocity_x * 0.5
```

**引擎怠速震动**：

```text
sin(time * 360) * (0.2 + pressing_interpolated_y * 0.8)
```

### 5.3 表达式规则

- 支持 mXparser 的常用函数：`sin`、`cos`、`tan`、`abs`、`min`、`max`、`sqrt`、`pow` 等；
- 旋转通道的表达式结果会被平台按**度**解释，渲染时再转换为弧度；
- `sin` / `cos` 等三角函数的参数按 mXparser 默认的**弧度**计算；
- 表达式必须能求出有限数值；NaN/无穷会被渲染层忽略；
- 不要写 Java 代码或引用不存在的变量；
- 表达式越简单，每帧求值越便宜。

### 5.4 轴向提醒

不同模型的骨骼轴向不同。上面的正负号与轴只是示例，实际需要：

1. 在 Blockbench 里确认骨骼的旋转轴；
2. 先在游戏里观察方向；
3. 调整正负号或换轴；
4. 重新导出并 reload。

---

## 6. LOD

平台支持两级 LOD：

- 骨骼名 **`lod0`**：近处高细节；
- 骨骼名 **`lod1`**：远处低细节；
- 切换距离由 `model.lod_distance` 控制（默认 48 格，`0` 表示禁用 LOD）。

建议：

- 把高面数细节（铆钉、细杆、内饰）放在 `lod0`；
- 把远看仍需要的轮廓放在 `lod1`；
- 如果没有 `lod1` 骨骼，平台会优雅回退，不会崩溃；
- 面数上限仍然是全模型合计 3000，LOD 不会放宽这个限制。

---

## 7. 模型检查清单

导出前逐项确认：

- [ ] Blockbench 模型类型是 **Free**；
- [ ] `format_version` 在 **4.0–5.0**（5.0 的顶层 `groups[]` 已受支持）；
- [ ] 正面朝 **+Z**，地面模型车身 **+X** 为左侧；
- [ ] 原点在旋转中心，底部（地面模型为轮胎底面）大致对齐 `y = 0`；
- [ ] 纹理是 PNG，宽高 ≤ 2048；
- [ ] 所有纹理文件都在包内且文件名小写；
- [ ] 总面数 ≤ 3000，elements ≤ 512，骨骼 ≤ 256（三角化后的面也计入）；
- [ ] 坐标绝对值 ≤ 4096；
- [ ] 动画变量名与 52 个注册变量完全一致；`animation.variables` 只覆盖 49 个可写变量；
- [ ] 活动舱门/起落架是独立骨骼，pivot 在铰链处，mesh 不自行旋转；
- [ ] 灯具对象名与 `lights/*.json` 的 `objectName` 完全一致，且未与机身共用 mesh；
- [ ] 地面灯锚点使用骨骼局部坐标（`onBone`），未混用模型世界坐标；
- [ ] 方向盘为两层骨骼（倾角父骨 + 平转子骨）；
- [ ] 螺旋桨模糊盘与半透明部件名称与 `render` 配置一致；
- [ ] 螺旋桨、副翼、方向舵、前轮的轴向与正负号已在游戏里验证；
- [ ] 如果使用 IA 资产，已保留 GPL-3.0 与署名。
