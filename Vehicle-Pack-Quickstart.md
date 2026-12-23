# 载具包快速入门

本页教你从一个空文件夹开始，做一个能被服务器加载、能被客户端看到并驾驶的载具包。

想先试飞或试驾，可从[发行附件](https://github.com/McooServers/FlyMetotheMcoo/releases/tag/v26.74.145%2B26.2) 下载 `public-example-packs.zip`，解压外层后取得 `双翼机_v1.1.0.zip`、`竹跃机_v1.1.0.zip`、`水滴_v1.0.5.zip` 与地面示例包 `福特野马65_v1.1.0.zip`。将需要的 `.zip` 原样放入服务端 `config/flymetothemcoo/packs/`，再执行 `/flymetothemcoo reload`（其中 `水滴_v1.0.5.zip` 仅可在末地召唤）。 [飞行与航天器操控](Controls-and-Gameplay#29-航天器操控) · [地面载具操控](Controls-and-Gameplay#210-地面载具操控)

> 一个包 = 一个载具 = 一个 `.zip`。不要做“合集包”。

---

## 1. 核心原则

1. **1 包 1 载具**：一个 `.zip` 只声明一个载具定义。
2. **只放服务端**：载具包由服主手动投放，玩家不能在 GUI 上传。
3. **服务端是唯一事实源**：包只描述“载具是什么”，实例状态由服务端保存。
4. **单包故障隔离**：某个包解析失败只影响它自己，其他载具照常运行。
5. **配置驱动**：新增或删除载具不需要改 Java 代码。

---

## 2. 标准目录结构

```text
双翼机_v1.0.0.zip
├─ manifest.json              # 必需：包清单（或 manifest.jsonc，二选一；version 必须为 1.0.0）
├─ vehicle.jsonc              # 必需：载具定义（或 vehicle.json，由 manifest.entry 指定）
├─ models/
│  └─ biplane.bbmodel         # 必需：Blockbench 模型
├─ textures/
│  └─ biplane.png             # 模型引用的 PNG 纹理
├─ lights/
│  └─ lights.json             # 可选：舱门/航行灯/光锥等灯光定义
├─ sounds/
│  └─ engine/
│     └─ engine_loop.ogg      # 可选：动态循环引擎音效
├─ lang/
│  ├─ zh_cn.json              # 可选：中文名称与简介
│  └─ en_us.json              # 可选：英文名称与简介
├─ LICENSE                    # 可选但强烈建议
└─ README.txt                 # 可选
```

补充说明：

- 模型和纹理也可以直接放在包根目录（示例包就是这样）；渲染时会按以下顺序查找：
  - 模型：`models/<file>` → `objects/<file>` → `assets/flymetothemcoo/objects/<file>` → 根目录 `<file>`
  - 纹理：`textures/<file>` → `textures/entity/<file>` → 根目录 `<file>` → `assets/flymetothemcoo/textures/entity/<file>`
- 推荐仍然使用 `models/` 与 `textures/`，目录更清晰。
- `lights/*.json` 只在包内启用 `actuators.lights.enabled` 时校验与分发；`sound.assets[].file`
  必须放在 `sounds/` 下并以 `.ogg` 结尾。
- `lang/<locale>.json` 中的 `<locale>` 只能包含小写字母、数字与下划线，例如 `zh_cn`、`en_us`。
- 不要把 `.zip` 再包一层：**`manifest.json` 必须位于压缩包根目录**。

---

## 3. 五步制作一个载具包

### 第 1 步：准备 Blockbench 模型与 PNG 纹理

1. 用 Blockbench 建一个 `Free` 模型。
2. 导出为 `.bbmodel`（不是 OBJ、不是 Java Block/Item）。
3. 导出或另存纹理为 `.png`。
4. 把模型放到 `models/`，纹理放到 `textures/`。
5. 文件名只用小写字母、数字、下划线、点与短横线，例如 `biplane.bbmodel`、`biplane.png`。

模型格式版本必须在 **4.0–5.0**，推荐 **4.10** 或 **5.0**，且 `meta.model_format` 必须为 `"free"`。
详细要求见 [Blockbench 模型、纹理与动画](Model-and-Animation-Guide)。

地面载具包建议先用仓库内的离线清洗脚本检查模型：

```text
python tools/prepare_ground_bbmodel.py <输入.bbmodel> --out-dir <输出目录> --ground-center --bind-ground-vars
```

脚本会 `--ground-center` 把轮胎底面拉到 `y = 0` 并水平居中，`--bind-ground-vars` 绑定前轮并生成 `ground_drive` 地面驾驶动画；可选 `--downgrade-410` 把 Blockbench 5.0 顶层 `groups[]` 合并为 4.10 outliner，`--rotate-y-180` 把车头修正烘焙进几何与动画。先干跑确认没有面数、骨骼或坐标超限，再打包。使用自定义模型时，仍需保证车头朝 `+Z`、轮位与 `ground.wheel_positions` 一致。

### 第 2 步：写 `manifest.json`

在包根目录创建 `manifest.json`：

```json
{
  "pack_format": 1,
  "pack_id": "example_biplane",
  "version": "1.0.0",
  "name": "Biplane Pack",
  "author": "YourName",
  "license": "All-Rights-Reserved",
  "vehicle_type": "AIR",
  "entry": "vehicle.jsonc",
  "minecraft_version": "26.2",
  "description": "A classic biplane."
}
```

字段含义、长度限制与错误码见 [`manifest.json` 清单规范](Manifest-Reference)。

关键约束：

- `pack_format` 必须是 `1`。
- `pack_id` 只能是小写字母、数字、下划线、点、短横线；不能是 `minecraft` 或 `flymetothemcoo`。
- `vehicle_type` 只能是 `AIR` 或 `GROUND`，并且必须与 `vehicle.jsonc` 的 `type` 完全一致。
- `entry` 只能是 `vehicle.jsonc` 或 `vehicle.json`，且该文件必须存在。

### 第 3 步：写 `vehicle.jsonc`

最小可用示例（固定翼、主世界、煤炭燃料）：

```jsonc
{
  "schema_version": 4,
  "id": "example_biplane:biplane",
  "type": "AIR",
  "flight_profile": "AIRPLANE",

  "display": {
    "name": "Biplane",
    "name_key": "vehicle.example_biplane.biplane.name",
    "description": "A classic biplane."
  },

  "model": {
    "file": "biplane.bbmodel",
    "textures": [
      { "name": "biplane.png", "file": "biplane.png" }
    ],
    "scale": 1.0,
    "lod_distance": 48.0
  },

  "proxy": {
    "entity": "minecraft:happy_ghast",
    "baby": true,
    "glow_color": "red"
  },

  "hitbox": {
    "width": 1.75,
    "height": 0.85
  },

  "research": { "levels": 5 },

  "craft": {
    "materials": [
      { "tag": "#minecraft:planks", "count": 8 },
      { "item": "minecraft:iron_ingot", "count": 4 }
    ]
  },

  "repair": {
    "materials": [
      { "item": "minecraft:iron_ingot", "count": 2 }
    ],
    "health_per_batch": 60.0
  },

  "fuel_system": {
    "enabled": true,
    "capacity": 100.0,
    "blocks_per_fuel": 40.0,
    "accepted": [
      { "item": "minecraft:coal", "count": 1, "fuel_value": 1.0 }
    ]
  },

  // 引擎音效（可选；省略按 flight_profile 选择，"" 表示静音）
  "sound": {
    "engine": "propeller",
    "engine_start": "engine_start",
    "volume": 0.35,
    "pitch": 1.0
  },

  "limits": {
    "max_health": 120.0,
    "min_durability": 1.0,
    "allowed_dimensions": ["minecraft:overworld"]
  }
}
```

注意：`id` 的前缀必须与 `manifest.pack_id` 完全一致。上面 `pack_id = example_biplane`，
所以 `id` 必须是 `example_biplane:biplane`。

完整字段字典见 [`vehicle.jsonc` 完整配置字典](Vehicle-Config-Reference)。

#### 可选扩展：舱门、起落架、灯光、模糊盘与音效

固定翼和直升机都可以按需追加以下区块（省略即不启用）：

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
      "auto_close_on_mount": true,
      "auto_close_on_engine_start": true,
      "open_sound": "doorplaneopen",
      "close_sound": "doorplaneclose"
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
},

"render": {
  "translucent_parts": ["windshield"],
  "propeller_blurs": [
    { "blade_bone": "propeller", "blur_bone": "blur_propeller",
      "blur_start": 0.35, "blur_full": 0.75 }
  ]
},

// 现代 physics 块：只放平台扩展键，不要塞 IA 旧物理键
"physics": {
  "engine_reaction_speed": 72.0,
  "ground_taxi_speed": 4.5
}
```

要播放自定义多段 RPM 引擎音，在 `sound` 中追加：

```jsonc
"sound": {
  "engine": "",
  "engine_start": "",
  "volume": 0.6,
  "loop_profile": {
    "start_key": "engine_start_ogg",
    "bands": [
      { "center": 0.2, "width": 0.3, "pitch_min": 0.9, "pitch_max": 1.2,
        "volume": 0.8, "exterior": "engine_2000", "interior": "engine_2000_in" }
    ],
    "interior_mix": 0.6,
    "exterior_mix": 1.0
  },
  "assets": [
    { "key": "engine_2000", "file": "sounds/engine/engine_2000.ogg" },
    { "key": "engine_2000_in", "file": "sounds/engine/engine_2000_in.ogg" },
    { "key": "engine_start_ogg", "file": "sounds/engine/engine_start.ogg" }
  ]
}
```

注意事项：

- 门的 `variable` 只能使用平台动画变量（`door_l`、`door_r`、`sidedoor_l`、`sidedoor_r`）；
- 活动舱门/起落架必须做成**独立骨骼**，pivot 放在铰链处，详见
  [Blockbench 模型、纹理与动画](Model-and-Animation-Guide#4-物理动画变量)；
- `lights/*.json` 中的 `objectName` 必须与模型中独立的灯具对象名一致；
- `sound.assets` 的每个 `file` 必须位于 `sounds/` 下、以 `.ogg` 结尾；
- 想完全使用自定义 OGG 时，把 `engine` / `engine_start` 设为 `""`，避免叠加内置预设音。

#### 地面载具包要点

地面包与飞行包共用同一套清单和定义格式，区别在于：

- `manifest.vehicle_type` 与定义 `type` 都写 `"GROUND"`；`flight_profile` 只允许缺省的 `GROUND_BASIC`，不要写 `AIRPLANE` / `HELICOPTER`。
- `proxy.entity` 必须是 `minecraft:minecart`（`baby` 忽略，`glow_color` 用 `yellow`）。
- 用 `ground` 节声明物理与四轮；未声明时按 `STREET` 模板运行。示例：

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
  ]
}
```

- `wheel_positions` 顺序为 FL/FR/RL/RR，`y` 是轮轴中心高度；四个轮位与模型轮组、`wheel_radius`、`wheelbase`、`track_width` 应对齐。
- 驾驶键位由平台统一：`W` 前进油门、`Space` 专用脚刹、`S` 刹车/停稳倒车、`A`/`D` 转向、`Left Shift` 漂移手刹、`W+Space`/`W+Shift` 弹射起步、`L` 大灯、`G` 喇叭、`R` 下车。包内无需再声明键位。
- **可选高级调校**：在 `ground` 中声明 `tuning_bounds`（5 轴 `[min, max]` 子区间）即可收窄或锁定改装工坊滑块；声明 `drivetrain` 后工坊会出现「驱动与差速器」模块：

```jsonc
"ground": {
  "tuning_bounds": {
    "gear_ratio": [-0.6, 0.6],
    "brake_bias": [-0.3, 0.3]
  },
  "drivetrain": {
    "layout": "RWD",
    "lsd_accel": 0.35,
    "lsd_coast": 0.15
  }
}
```

- `layout` 只能是 `FWD`/`RWD`/`AWD`；`FWD`/`RWD` 不得写 `front_torque_ratio`，仅 `AWD` 可设 `front_torque_ratio`（`0.05`–`0.95`）；`lsd_accel`/`lsd_coast` 均为 `0`–`1`。
- 灯光用 `headlight`、`brake_light`、`reverse_light`、`turn_left_light`、`turn_right_light`、`hazard_light` 与 `8_8_0_cycle` 亮度变量；安全灯建议 `independent: true`，详见[灯光定义](Vehicle-Config-Reference#182-lights--载具灯光)。
- 需要轰油门时在 `sound.loop_profile` 中设置 `rev` 指向 `sound.assets` 的 OGG；之后由客户端自动在起步、补油、漂移出弯与中段冲刺时调度长短轰，无需玩家手动拉转。越野吉普等不需要轰油门的车型留空即可。
- **燃料建议显式列出 `fuel_system.accepted` 物品数组**（如煤、木炭、煤块），维护页才能显示真实图标与准确件数；`"vanilla_furnace_fuel"` 预设仍兼容，但只会以煤炭图标兜底。
- 地面包不需要 `altitude`、`afterburner`、`flight_simulator` 或 `trails`；这些键只为同一套 schema 的飞行包保留。

### 第 4 步：写 `lang/zh_cn.json`

```json
{
  "vehicle.example_biplane.biplane.name": "双翼机",
  "vehicle.example_biplane.biplane.description": "均衡、灵活、容易上手的经典双翼飞行载具。"
}
```

对应的英文文件 `lang/en_us.json`：

```json
{
  "vehicle.example_biplane.biplane.name": "Biplane",
  "vehicle.example_biplane.biplane.description": "A balanced, agile classic biplane."
}
```

解析顺序（客户端）：

```text
lang/<当前语言>.json 的 name_key
  → 平台语言文件中的同键
  → display.name
  → id
```

`description` 同理。语言文件是可选的；没有它时直接显示 `display.name` / `display.description`。

### 第 5 步：打包、投放、reload

确认 `manifest.json` 在压缩包根目录，然后打包：

**Windows PowerShell（在包目录内执行）：**

```powershell
Compress-Archive -Path .\* -DestinationPath '..\双翼机_v1.0.0.zip' -Force
```

**macOS / Linux（在包目录内执行）：**

```bash
zip -r '../双翼机_v1.0.0.zip' . -x '.*' -x '__MACOSX/*'
```

将 `双翼机_v1.0.0.zip` 放到服务端的载具包目录。

```text
config/flymetothemcoo/packs/双翼机_v1.0.0.zip
```

执行：

```text
/flymetothemcoo reload
```

看到以下日志即表示成功：

```text
event=pack.loaded pack=双翼机_v1.0.0.zip id=example_biplane:biplane type=AIR assets=4
```

进服后按 `V` 打开机库，应该能看到新载具。

---

## 4. 命名规则

| 对象 | 规则 | 示例 |
| :--- | :--- | :--- |
| 压缩包外部文件名 | **`<包名>_v<version>.zip`**：汉字、小写英文字母、数字、点、下划线、连字符；`<version>` 必须与 `manifest.version` 严格一致 | `双翼机_v1.0.0.zip` |
| `pack_id` | `^[a-z0-9_.-]+$`，≤ 64 字符 | `example_biplane` |
| 定义 ID | `^[a-z0-9_.-]+:[a-z0-9_./-]+$`，≤ 128 字符 | `example_biplane:biplane` |
| 定义 ID 的命名空间 | 必须等于 `manifest.pack_id` | `example_biplane:` |
| 模型/纹理文件名 | `^[a-z0-9_.-]+$`，≤ 128 字符，必须小写 | `biplane.bbmodel` |
| 语言文件名 | `<locale>.json`，locale 为 `^[a-z0-9_]+$` | `zh_cn.json` |

**每次修改包内容都必须递增 `manifest.version` 并重命名 ZIP。** 升级同一载具时先删除旧版本号文件，再放入新版本号文件；运行时仍兼容 `水滴.zip` 这类旧式无版本号文件名，但新制与公开发布包一律版本化。中文外部文件名需要 `26.44.83+26.2` 或更新服务端。模型、纹理及包内路径继续使用表中的格式。

禁止事项：

- 命名空间不能是 `minecraft`。
- 第三方包不能使用 `flymetothemcoo` 命名空间（平台保留）。
- 文件名避免大写字母、空格和反斜杠，路径不能包含 `..` 段或使用绝对路径。
- `vehicle_id` 不能以 `/` 开头或结尾，不能出现空路径段或 `//`。

---

## 5. 打包避坑与硬性安全上限

### 5.1 最常见的三个错误

1. **多套了一层父文件夹**
   - 错误：`双翼机_v1.0.0.zip/example_biplane/manifest.json`
   - 正确：`双翼机_v1.0.0.zip/manifest.json`
2. **同时放了 `manifest.json` 和 `manifest.jsonc`**
   - 会整包拒绝，错误码 `AMBIGUOUS_MANIFEST`。
3. **同时放了 `vehicle.jsonc` 和 `vehicle.json`**
   - `pack_format=1` 时，`manifest.entry` 指定哪个就读哪个，另一个只警告；
   - 没有 `entry` 的旧包会整包拒绝 `AMBIGUOUS_ENTRY`。

### 5.2 硬性安全上限（完全按实现）

| 项目 | 上限 | 超限表现 |
| :--- | ---: | :--- |
| 单个 `.zip` 文件 | **16 MiB** | `ARCHIVE_TOO_LARGE` |
| 解压后总字节 | **32 MiB** | `ARCHIVE_UNCOMPRESSED_TOO_LARGE` |
| 单条目解压大小 | **8 MiB** | `ZIP_ENTRY_TOO_LARGE` / `PACK_FILE_TOO_LARGE` |
| `manifest.json(c)` | **64 KiB** | `PACK_FILE_TOO_LARGE` |
| `vehicle.json(c)` | **512 KiB** | `PACK_FILE_TOO_LARGE` |
| 每个 `lang/*.json` | **64 KiB** | `PACK_FILE_TOO_LARGE` |
| 每个 `lights/*.json` | **64 KiB**，最多 **64** 条灯光 | `LIGHTS_TOO_LARGE` / `LIGHTS_INVALID` |
| `.bbmodel` 文件 | **4 MiB** | `PACK_FILE_TOO_LARGE` |
| 每个 `.ogg` | **1 MiB** | `PACK_FILE_TOO_LARGE` / `SOUND_INVALID` |
| 单包 `.ogg` 合计 | **8 MiB** | `SOUND_INVALID` |
| 压缩包条目总数 | **128**（含目录条目） | `ARCHIVE_TOO_MANY_ENTRIES` |
| 路径深度 | **6** 段 | 路径校验失败 |
| 单条目压缩比 | **200:1**（仅大于 64 KiB 的条目） | `COMPRESSION_RATIO_EXCEEDED` |
| PNG 纹理宽高 | **2048 × 2048** | `texture_invalid` |
| 模型总面数 | **3000** | `MODEL_TOO_MANY_FACES` |
| 模型 elements | **512** | `MODEL_TOO_MANY_ELEMENTS` |
| 模型骨骼 | **256** | `MODEL_TOO_MANY_BONES` |
| 模型坐标绝对值 | **4096** | `MODEL_COORDINATE_OUT_OF_RANGE` |
| `actuators.doors` | **4** 扇 | `ACTUATORS_INVALID` |
| `render.propeller_blurs` | **8** 项 | `RENDER_INVALID` |
| `render.translucent_parts` | **32** 项 | `RENDER_INVALID` |
| `sound.assets` | **64** 个 key | `SOUND_INVALID` |
| `sound.loop_profile.bands` | **16** 层 | `SOUND_INVALID` |
| `craft.materials` / `repair.materials` | 各 **10** 种 | `MATERIALS_TOO_MANY` |
| manifest JSON 深度 | **8** | `JSON_DEPTH_EXCEEDED` |
| vehicle JSON 深度 | **32** | `JSON_DEPTH_EXCEEDED` |

其他安全规则：

- 禁止 `.class`、`.jar`、`.js`、`.mjs`、`.cjs`、`.sh`、`.bat`、`.cmd`、`.ps1`、`.exe`、
  `.dll`、`.so`、`.dylib`，以及任何 `META-INF/` 内容。
- 禁止符号链接条目、加密条目、重复条目名（大小写不敏感）。
- 禁止路径穿越、Windows 盘符、反斜杠、NUL 与控制字符。
- 文件名必须在 zip 内保持唯一（大小写不敏感）。
- `.ogg` 必须以 `OggS` 魔数开头；平台只校验头部与大小，不调用解码器。
- `lights/*.json` 与音频资产同样参与 SHA-256 去重分发，多个包可共享同一份内容。

### 5.3 不要把这些塞进包

- `.DS_Store`、`Thumbs.db`、`__MACOSX/`、编辑器备份文件；
- 源工程文件（`.bbproj`）、分层文件、PSD；
- 与模型无关的演示截图或大图；
- 未压缩的 WAV/FLAC；音频请转成 Ogg Vorbis（`.ogg`），并控制单文件 ≤ 1 MiB；
- 多个载具共用一个包。

---

## 6. 许可与版权

- 每个包都**必须**在 `manifest.json` 声明 `author` 与 `license`。
- 第三方载具包是独立的数据/资产作品，可以自行选择许可（如 `MIT`、`CC-BY-4.0`、
  `GPL-3.0-only`、`All-Rights-Reserved`）。
- 如果模型、纹理或动画来自 ImmersiveAircraft 或其修改版，必须保留 **GPL-3.0** 许可与
  对 **Luke100000 / Immersive Aircraft** 的署名，并在包内附 `LICENSE` 或 `credits`。
- 包内不得包含 Java 字节码或任何可执行内容。
- 平台只校验声明是否存在与格式是否合法，不提供法律裁决；公开分发前请自行确认授权。

---

## 7. 下一步

- 字段细节：[`manifest.json` 清单规范](Manifest-Reference)
- 全部配置项：[`vehicle.jsonc` 完整配置字典](Vehicle-Config-Reference)
- 模型与动画：[Blockbench 模型、纹理与动画](Model-and-Animation-Guide)
- 手感调校与完整模板：[物理参数调校与示例模板](Physics-and-Examples)
- 报错排查：[指令、热加载与常见问题](Commands-and-FAQ)
