# `manifest.json` 清单规范

`manifest.json`（或 `manifest.jsonc`）是载具包的入口清单。它告诉平台：这是什么包、属于哪种
载具、定义文件在哪里、由谁制作、以什么许可分发。

> 包根必须存在 `manifest.json` 或 `manifest.jsonc`，且**只能存在一个**。
> 两者同时存在会整包拒绝：`AMBIGUOUS_MANIFEST`。
>
> 公开示例包见 [发行附件](https://github.com/McooServers/FlyMetotheMcoo/releases/tag/v26.74.145%2B26.2)（`双翼机_v1.1.0.zip`、`竹跃机_v1.1.0.zip`、`水滴_v1.0.5.zip`、`福特野马65_v1.1.0.zip`）。外部文件名必须是 `<包名>_v<version>.zip`，且版本号与本文档的 `version` 严格一致。

---

## 1. 完整字段表

| 字段 | 类型 | 必需 | 默认 | 约束与说明 |
| :--- | :--- | :--- | :--- | :--- |
| `pack_format` | int | 是 | — | 包格式版本。当前固定为 **1**。缺失视为旧包 `0`；大于 1 → `PACK_FORMAT_UNSUPPORTED` |
| `pack_id` | string | 是 | — | 包命名空间，`^[a-z0-9_.-]+$`，≤ 64 字符；不能是 `minecraft` / `flymetothemcoo`；必须与定义 ID 前缀一致 |
| `version` | string | 是 | — | 包自身版本，非空，≤ 32 字符；建议语义化，如 `1.0.0`。**必须与 ZIP 外部文件名 `<包名>_v<version>.zip` 中的版本号严格一致** |
| `name` | string | 是 | — | 包显示名，非空，≤ 64 字符 |
| `author` | string | 是 | — | 作者署名，非空，≤ 128 字符 |
| `license` | string | 是 | — | 许可标识，非空，≤ 64 字符（如 `MIT`、`CC-BY-4.0`、`GPL-3.0-only`、`All-Rights-Reserved`） |
| `vehicle_type` | string | 是 | — | 只能是 `AIR` 或 `GROUND`；必须与 `vehicle.jsonc` 的 `type` 一致 |
| `entry` | string | 是 | — | 只能是 `vehicle.jsonc` 或 `vehicle.json`；指向的文件必须存在 |
| `minecraft_version` | string | 否 | `26.2` | 若声明则必须是 `26.2`，否则 `MC_VERSION_MISMATCH` |
| `min_platform_version` | string | 否 | 空 | 声明包所需的最低平台版本；目前作为声明与展示信息保存，不参与拒绝 |
| `description` | string | 否 | 空 | 包简介，≤ 512 字符 |
| `homepage` | string | 否 | 空 | 仅展示，不抓取；必须以 `http://` 或 `https://` 开头，≤ 256 字符 |
| `credits` | string | 否 | 空 | 额外致谢，≤ 512 字符 |

未知字段会被记录一次警告，但**不会**导致包被拒绝，以便未来向后兼容。

> 当前平台使用网络协议 v4 与定义 schema 4，但 `pack_format` 仍固定为 `1`。三者独立演进：
> 协议升级不需要改包格式，schema 升级也不需要改 manifest 字段。

所有字段都不能包含：
- `file://` 引用；
- 以 `/` 开头的路径；
- 反斜杠 `\`；
- `..` 路径段。

---

## 2. 字段详解

### 2.1 `pack_format`

```json
"pack_format": 1
```

- 当前平台只支持 `pack_format = 1` 的新式包。
- 缺失 `pack_format` 时按旧包 `0` 处理；旧包没有 manifest 必需字段，不推荐继续使用。
- 大于 1 的包会被整包隔离，避免未来格式被旧平台误读。

### 2.2 `pack_id`

```json
"pack_id": "example_biplane"
```

`pack_id` 同时是：

- 载具定义 ID 的命名空间；
- 客户端缓存与资产归属的命名依据；
- 冲突检测与日志定位的依据。

因此：

```json
// manifest.json
"pack_id": "example_biplane"

// vehicle.jsonc
"id": "example_biplane:biplane"
```

两者前缀必须完全一致，否则 `DEFINITION_ID_NAMESPACE_MISMATCH`。

保留命名空间：

- `minecraft`：原版保留，禁止使用；
- `flymetothemcoo`：平台开发/兼容回退保留，第三方包禁止使用。

### 2.3 `version`

包作者自己的版本号。建议使用语义化版本：

```text
MAJOR.MINOR.PATCH
```

平台不强制语义化，但要求非空且不超过 32 字符。更新模型或数值时建议递增，便于服主识别。

**外部文件名必须同步携带同一个版本号**：

```text
双翼机_v1.1.0.zip     ← 文件名版本
manifest.json: "version": "1.1.0"   ← 必须完全一致
```

每次修改包内容都要递增 `version` 并重命名 ZIP。升级时先删除同一载具的旧版本号文件，再放入新版本号文件；两个版本同时存在会声明同一个定义 ID，后加载的包被隔离，旧包可能继续生效。运行时仍兼容旧式无版本号文件名（如 `水滴.zip`），但仓库与公开发布物一律使用 `<包名>_v<version>.zip`。

### 2.4 `name` / `author` / `license`

| 字段 | 用途 |
| :--- | :--- |
| `name` | 包显示名（不等同于载具显示名）。载具名请写在 `vehicle.jsonc` 的 `display` 与 `lang/*.json` |
| `author` | 作者署名；会展示在载具详情/关于信息中 |
| `license` | 许可声明；服主据此判断是否允许使用与分发 |

**`author` 与 `license` 是强制字段。** 缺少任一字段都会导致整包拒绝：

```text
MANIFEST_INVALID: missing required pack field: author
MANIFEST_INVALID: missing required pack field: license
```

### 2.5 `vehicle_type`

```json
"vehicle_type": "AIR"
```

- `AIR`：飞行载具，使用飞行物理求解器，代理实体为幼年快乐恶魂；
- `GROUND`：地面载具，代理实体为矿车。

必须与定义中的 `type` 完全一致：

```text
VEHICLE_TYPE_MISMATCH: manifest=AIR definition=GROUND
```

### 2.6 `entry`

```json
"entry": "vehicle.jsonc"
```

只能取两个值之一：

- `vehicle.jsonc`
- `vehicle.json`

建议使用 `.jsonc`，因为支持 `//` 与 `/* */` 注释，便于给参数写说明。

如果 `manifest.entry` 指向的文件不存在：

```text
ENTRY_MISSING: vehicle.jsonc
```

如果包内同时存在两个文件，但 `entry` 指定了其中一个，另一个会被忽略并记录一次警告；
这是允许的，但不建议这样做。

### 2.7 `minecraft_version`

```json
"minecraft_version": "26.2"
```

- 省略时默认按 `26.2` 处理；
- 声明了其他版本会整包拒绝：

```text
MC_VERSION_MISMATCH: 1.21.1
```

### 2.8 `min_platform_version`

```json
"min_platform_version": "26.31.63+26.2"
```

用于告诉服主“这个包需要至少哪个平台版本”。当前实现会解析并保存该字段，但不据此拒绝加载；
如果你的包依赖较新的字段，仍建议声明，方便服主升级。

### 2.9 `description` / `homepage` / `credits`

```json
"description": "A classic biplane with balanced handling.",
"homepage": "https://example.com/my-pack",
"credits": "Model by A, physics tuning by B."
```

- `description` ≤ 512 字符；
- `homepage` ≤ 256 字符，且必须以 `http://` 或 `https://` 开头；
- `credits` ≤ 512 字符。

这些字段只用于展示，不会影响载具逻辑。

---

## 3. 完整可复制示例

### 3.1 飞行载具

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
  "min_platform_version": "26.31.63+26.2",
  "description": "Sample biplane AIR vehicle pack.",
  "homepage": "https://github.com/McooServers/FlyMetotheMcoo",
  "credits": "ImmersiveAircraft by Luke100000 (GPL-3.0)."
}
```

### 3.2 地面载具

```json
{
  "pack_format": 1,
  "pack_id": "example_kart",
  "version": "1.0.0",
  "name": "Kart Pack",
  "author": "YourName",
  "license": "CC-BY-4.0",
  "vehicle_type": "GROUND",
  "entry": "vehicle.jsonc",
  "minecraft_version": "26.2",
  "description": "A simple ground vehicle."
}
```

对应的定义 ID 必须是：

```json
"id": "example_kart:kart"
```

地面载具的代理实体必须是矿车：

```json
"proxy": {
  "entity": "minecraft:minecart",
  "glow_color": "yellow"
}
```

---

## 4. 常见错误码与排查

| 错误码 / 日志 | 原因 | 修复 |
| :--- | :--- | :--- |
| `AMBIGUOUS_MANIFEST` | 同时存在 `manifest.json` 与 `manifest.jsonc` | 删除其中一个 |
| `PACK_FORMAT_UNSUPPORTED` | `pack_format` 大于 1 | 改成 `1` |
| `MANIFEST_INVALID: missing pack_id` | 缺少 `pack_id` | 补上小写命名空间 |
| `MANIFEST_INVALID: version is required` | 缺少 `version` 或超过 32 字符 | 补上 `1.0.0` |
| `MANIFEST_INVALID: name is required` | 缺少 `name` 或超过 64 字符 | 补上包名 |
| `MANIFEST_INVALID: missing required pack field: author` | 缺少 `author` | 补上作者 |
| `MANIFEST_INVALID: missing required pack field: license` | 缺少 `license` | 补上许可 |
| `MANIFEST_INVALID: vehicle_type is required` | 缺少 `vehicle_type` | 写 `AIR` 或 `GROUND` |
| `MANIFEST_INVALID: entry is required for pack_format=1` | 缺少 `entry` | 写 `vehicle.jsonc` |
| `MANIFEST_INVALID: entry must be vehicle.jsonc or vehicle.json` | `entry` 指向其他文件 | 改成两个合法值之一 |
| `MANIFEST_INVALID: unsafe reference in ...` | 字段包含 `..`、反斜杠、绝对路径或 `file://` | 删除不安全的引用 |
| `MANIFEST_INVALID: homepage must start with http:// or https://` | 主页地址非法 | 补全协议 |
| `MC_VERSION_MISMATCH` | `minecraft_version` 不是 `26.2` | 改成 `26.2` 或删除该字段 |
| `PACK_ID_INVALID` | `pack_id` 含大写/空格/非法字符或超长 | 用小写字母、数字、`_`、`.`、`-` |
| `PACK_ID_RESERVED` | 使用了 `minecraft` 或 `flymetothemcoo` | 换一个命名空间 |
| `VEHICLE_TYPE_INVALID` | `vehicle_type` 不是 `AIR` / `GROUND` | 改成两者之一 |
| `VEHICLE_TYPE_MISMATCH` | manifest 与定义的类型不一致 | 统一两处 |
| `ENTRY_MISSING` | `entry` 指向的文件不存在 | 检查文件名与层级 |
| `AMBIGUOUS_ENTRY` | 旧包同时存在 `vehicle.jsonc` 与 `vehicle.json`，且没有 `entry` | 只保留一个，或升级到 `pack_format=1` 并写明 `entry` |
| `duplicate_definition_id` | 两个包声明了同一个定义 ID | 改掉其中一个 ID 或删除冲突包 |
| `UNSAFE_ARCHIVE` | 包文件名不合规、符号链接、非普通文件 | 重命名并重新打包 |
| `DUPLICATE_ENTRY` | zip 内存在大小写不敏感的重名条目 | 删除重复文件 |
| `EXECUTABLE_CONTENT_FORBIDDEN` | 包内含可执行内容或 `META-INF/` | 删除这些文件 |

> 这些错误在控制台的 `event=pack.isolated ... detail=...` 行中可见。单包失败不会影响其他包。