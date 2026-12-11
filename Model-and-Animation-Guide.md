# Blockbench 模型、纹理与动画

本页说明如何制作能被平台正确加载的 `.bbmodel`：格式版本、模型朝向、比例、纹理、物理动画变量
与 LOD。

---

## 1. 支持的 Blockbench 格式

| 项目 | 要求 |
| :--- | :--- |
| `meta.format_version` | **4.0–4.10**；推荐 **4.9 / 4.10** |
| `meta.model_format` | 必须为 **`"free"`** |
| 导出类型 | Blockbench **Free Model**（不是 Java Block/Item、不是 Bedrock 几何） |
| 文件扩展名 | `.bbmodel` |
| 文件大小 | ≤ 4 MiB |

- `4.0–4.8` 可以加载，但服务端会记录兼容警告：`event=model.compat`。
- 低于 `4.0`、高于 `4.10`，或 `model_format` 不是 `free`，整包隔离：`FORMAT_UNSUPPORTED`。
- Blockbench 的 `4.10` 与 `4.9` 是当前主推荐版本。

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
  "animations": [ ... ]        // 可选
}
```

校验点：

- `meta.format_version`、`meta.model_format` 必须存在；
- `resolution.width` / `height` > 0 且 ≤ 4096；
- `textures[]` 每项必须有 `uuid`、`id`、`name`；
- `textures[].source`（base64 内嵌纹理）**允许存在但会被忽略**，外部 PNG 才是事实源；
- `elements[]` 的 `type` 只能是 `cube` 或 `mesh`；未知类型会警告并跳过；
- `outliner[]` 是骨骼/元素树；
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

| 字段 | 作用 |
| :--- | :--- |
| `model.preview_scale` | 兼容保留字段，默认 1.0；预览已自动缩放，无需手动设置 |
| `model.preview_offset` | 兼容保留字段，默认 `[0,0,0]`；预览已自动居中，无需手动设置 |

说明：`preview_scale` 与 `preview_offset` 会被解析器接受并保存在定义中，但不会改变当前预览
画面。模型在预览与世界中复用同一份 `.bbmodel` 与纹理；如果模型在预览框里占比仍不合适，请优先
调整 Blockbench 中的模型尺寸。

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

平台在每帧渲染前写入以下 **17 个变量**，Blockbench 关键帧表达式可以用它们驱动动画。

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
| `turret_yaw` | 炮塔偏航 | 保留，恒 0 |
| `turret_pitch` | 炮塔俯仰 | 保留，恒 0 |
| `turret_cooldown` | 炮塔冷却 | 保留，恒 0 |
| `balloon_pitch` | 气球俯仰 | 保留，恒 0 |
| `balloon_roll` | 气球滚转 | 保留，恒 0 |
| `chest` | 宝箱开合 | 保留，恒 0 |

说明：

- 17 个变量全部可用；炮塔、气球、宝箱相关变量当前恒为 0，动画会静止。
- 变量名区分大小写，必须完全一致。
- 如果在 `vehicle.jsonc` 的 `animation.variables` 中覆盖变量，值必须是有限数字；未知变量在
  schema v3 下会整包拒绝。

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
- 面数上限仍然是全模型合计 2000，LOD 不会放宽这个限制。

---

## 7. 模型检查清单

导出前逐项确认：

- [ ] Blockbench 模型类型是 **Free**；
- [ ] `format_version` 在 **4.0–4.10**；
- [ ] 正面朝 **+Z**；
- [ ] 原点在旋转中心，底部大致对齐 `y = 0`；
- [ ] 纹理是 PNG，宽高 ≤ 2048；
- [ ] 所有纹理文件都在包内且文件名小写；
- [ ] 总面数 ≤ 2000，elements ≤ 512，骨骼 ≤ 256；
- [ ] 坐标绝对值 ≤ 4096；
- [ ] 动画变量名与白名单完全一致；
- [ ] 螺旋桨、副翼、方向舵的轴向与正负号已在游戏里验证；
- [ ] 如果使用 IA 资产，已保留 GPL-3.0 与署名。