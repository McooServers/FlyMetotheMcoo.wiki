# 指令、热加载与常见问题

从 `26.35.68+26.2` 起，玩家在本地用 `/fmtm`，管理员在服务端继续用 `/flymetothemcoo`。安装客户端 Mod 后，管理员也可以在聊天框里直接执行管理指令。

> **升级时请检查快捷指令和宏。** 把 `garage`、`mouseflight`、`hud` 的前缀改为 `/fmtm`。客户端不再注册旧前缀的别名。服务器脚本里的 `reload`、`list`、`give`、`remove`、`summon`、`store` 保持原样。

---

## 1. 玩家指令

客户端安装本 Mod 后即可使用，无需 OP 权限。纯原版客户端没有这些指令。

| 指令 | 说明 |
| :--- | :--- |
| `/fmtm garage` | 打开机库，等同于默认键 `V`，需要客户端安装 HiOre |
| `/fmtm mouseflight` | 驾驶时切换鼠标飞行，等同于 `/fmtm mouseflight toggle` |
| `/fmtm mouseflight on` | 开启鼠标飞行 |
| `/fmtm mouseflight off` | 关闭鼠标飞行 |
| `/fmtm mouseflight toggle` | 切换鼠标飞行 |
| `/fmtm hud topleft` | HUD 移到左上 |
| `/fmtm hud topright` | HUD 移到右上 |
| `/fmtm hud bottomleft` | HUD 移到左下 |
| `/fmtm hud bottomright` | HUD 移到右下（默认） |
| `/fmtm hud off` | 隐藏 HUD，重新指定任一角落即可显示 |

飞控附属临时接管镜头时，鼠标飞行会暂停。驾驶期间仍可用 `M` 或 `/fmtm mouseflight` 改变开关，镜头交还后按最新选择生效。

---

## 2. 管理员指令

服务端管理指令需要 **OP 等级 2** 或更高权限。下表用游戏内写法，服务器控制台输入时去掉开头的 `/`。`<玩家>` 指一名在线玩家。

| 指令 | 说明 |
| :--- | :--- |
| `/flymetothemcoo reload` | 重新扫描并热加载载具包，同时刷新 `config/flymetothemcoo/server.json`；逐行中文/英文分色反馈 |
| `/flymetothemcoo list` | 列出当前已加载的定义（ID、类型、显示名、研发/制造/维修数量、拥有上限） |
| `/flymetothemcoo list <玩家>` | 查看该玩家的解锁、收藏与所有实例（状态、耐久、燃料、开关、统计） |
| `/flymetothemcoo give <玩家> <定义ID>` | 解锁并发放一个已收纳的实例，启用燃料时加满，受拥有上限限制 |
| `/flymetothemcoo remove <玩家> <实例UUID>` | 删除指定实例；若已召唤则同时移除代理实体 |
| `/flymetothemcoo summon <玩家> <实例UUID>` | 为玩家召唤指定实例 |
| `/flymetothemcoo store <玩家>` | 收纳该玩家当前 ACTIVE 实例 |
| `/flymetothemcoo store <玩家> <实例UUID>` | 收纳指定实例 |

### 2.1 发放载具用定义 ID

先列出服务端已加载的定义。假设列表里有 `example_biplane:biplane`，可以按下面的顺序给在线玩家 `Steve` 发放一架双翼机。

```text
/flymetothemcoo list
/flymetothemcoo give Steve example_biplane:biplane
/flymetothemcoo list Steve
```

- 输入 `/flymetothemcoo give Steve`，再敲一个空格并按 `Tab`，可从当前已加载的定义中补全 ID。游戏内给自己发放时可以把 `Steve` 换成 `@s`。
- 含 `:` 的完整 ID 可以直接输入。省略命名空间时只会补上 `flymetothemcoo:`，因此 `biplane` 会解析为 `flymetothemcoo:biplane`，找不到示例包的定义。
- `give` 的定义 ID 和 `summon`、`store`、`remove` 的实例 UUID 都可以裸写，也兼容成对的单引号或双引号。只需把 ID 放在命令末尾。

### 2.2 召唤、收纳和删除用实例 UUID

同一种定义可以造出多架载具。复制 `give` 成功消息括号中的 UUID，或从 `/flymetothemcoo list Steve` 的目标行复制 `instance=` 后面的值。把下面的 `<实例UUID>` 整段替换掉，去掉尖括号。

```text
/flymetothemcoo summon Steve <实例UUID>
/flymetothemcoo store Steve
```

`store Steve` 收纳 Steve 当前已召唤的载具，也可指定它的 UUID。**`remove` 会删除该实例**，只想暂时收回载具请用 `store`。

### 2.3 管理员试飞快捷指令

从 `26.38.71+26.2` 起，游戏内 OP 等级 2 的管理员可用以下指令。

| 客户端命令 | 服务端原命令 | 效果 |
| :--- | :--- | :--- |
| `/fmtm unlockall` | `/flymetothemcoo unlockall` | 解锁服务端已加载的所有车型。每种尚未拥有的车型发放一台满状态的收纳实例，打开机库即可选。重复执行不会发放重复载具 |
| `/fmtm restore` | `/flymetothemcoo restore` | 补满自己正在驾驶或已召唤的载具燃料和耐久。无当前载具时显示提示 |

这些命令只作用于执行者。发放和补满均不消耗经验、物品或维修材料。客户端命令会把请求交给服务端核验。

### 2.4 管理员操作也会写审计日志

所有变更类指令都会输出类似：

```text
event=admin.give actor=Steve target=Alex def=example_biplane:biplane instance=<uuid>
event=admin.remove actor=Steve target=Alex instance=<uuid> def=... proxy=true
event=admin.summon actor=Steve target=Alex instance=<uuid> def=... proxy=123
event=admin.store actor=Steve target=Alex instance=<uuid> def=...
event=admin.unlockall actor=Steve unlocked=3 granted=2
event=admin.restore actor=Steve instance=<uuid> def=... fuel=100.0 health=100.0
```

---

## 3. 热加载日志解读

### 3.1 正常加载

命令回复改为**每行一个状态**，并使用颜色区分（控制台与纯原版客户端显示中文，英文客户端自动显示英文）：

```text
[FlyMe] 载具包与服务端配置重载完成
  已加载载具包：2
  加载错误：0
  已移除载具包：0
  已清理代理实体：0
  已清理载具实例：0
  已修正调校实例：0
```

颜色规则：数量为 `0` 的整行显示**灰色**，避免抢占视觉焦点；非零时已加载为绿色、加载错误为红色、已移除为黄色、清理代理/实例为橙金色、修正调校为青色。有错误时会在下方附最多 5 条红色摘要，超出部分提示“还有 N 条错误，详见服务端日志”。

控制台仍同步输出事件日志：

```text
event=pack.loaded pack=双翼机_v1.1.0.zip id=example_biplane:biplane type=AIR assets=4
event=admin.reload actor=Server loaded=2 errors=0 removed=0 proxiesRemoved=0 instancesRemoved=0 tuningsSanitized=0
```

含义：

- `pack`：压缩包文件名；
- `id`：定义 ID；
- `type`：`AIR` / `GROUND`；
- `assets`：模型 + 纹理 + 语言 + 音频 + 灯光文件总数；
- `definition(s)` / `已加载载具包`：当前生效定义总数；
- `pack asset(s)`：按 SHA-256 去重后的资产总数；
- `removed` / `已移除载具包`：本次被清理的定义数；
- `errors` / `加载错误`：被隔离的包数；
- `proxiesRemoved` / `instancesRemoved`：删除包后清理的代理实体与实例数；
- `tuningsSanitized` / `已修正调校实例`：`reload` 收紧 `tuning_bounds` 或移除 `drivetrain` 后，被自动 clamp 的实例数。

### 3.2 单包隔离

```text
event=pack.isolated pack=broken.zip detail=event=pack.reject archive=broken.zip reason=FUEL_SYSTEM_INCOMPLETE
```

含义：`broken.zip` 被跳过，其他包正常加载。如果它之前有有效快照，会继续使用旧快照。

### 3.3 重复定义 ID

```text
event=pack.reject reason=duplicate_definition_id id=example:sky_hopper owner=a.zip conflict=b.zip
```

含义：两个包声明了同一个 ID；字典序靠前的 `a.zip` 胜出，`b.zip` 被隔离。**同名载具升级时同时保留新旧两个版本号 ZIP 就会触发这条**：先删旧版本文件，再放新版本文件。

### 3.4 旧包迁移

```text
event=pack.legacy archive=old.zip pack_format=0
event=pack.migrate source=... from=2 to=3
event=vehicle.deprecated_field source=... field=physics
```

含义：旧格式被兼容解析。建议尽快改成 `pack_format=1` + `schema_version=4`。

### 3.5 管理员 reload 汇总

控制台事件日志：

```text
event=admin.reload actor=Server loaded=2 errors=0 removed=0 proxiesRemoved=0 instancesRemoved=0 tuningsSanitized=0
```

游戏内另会收到 §3.1 的逐行分色中文摘要。`reload` 每次都会一并重新读取 `config/flymetothemcoo/server.json`；修改 `broadcastVehicleDestroyed` 后无需重启服务器。

### 3.6 执行器、灯光与音频日志

```text
event=actuator.action player=Steve instance=<uuid> action=0 target=1 flags=18 state=door=1:true
event=actuator.reject player=Steve entity=123 action=0 target=1 requestId=42 reason=not_owner
event=lights.warning archive=lights.zip file=lights/lights.json detail=...
event=audio.dynamic_play_failed sha256=<hash> loop=<key> msg=...
```

- `actuator.action`：服务端接受了门/灯光/起落架请求；`flags` 是持久化的执行器状态位；
- `actuator.reject`：归属、距离、频率、重放或包未启用等原因被拒绝；
- `lights.warning`：灯光 JSON 中的非致命问题（例如亮度动画被截断）；
- `audio.dynamic_play_failed`：客户端动态 OGG 解码/播放失败，检查文件是否为合法 Vorbis。

---

## 4. 常见问题

### 4.1 载具名称在哪里改？

改包内 `lang/zh_cn.json` / `lang/en_us.json` 中 `display.name_key` 对应的值。
如果没有语言文件，改 `vehicle.jsonc` 的 `display.name`。

修改后：

1. 重新打包；
2. 放到 `packs/`；
3. `/flymetothemcoo reload`；
4. 客户端重新进服或等待资产同步。

### 4.2 为什么客户端显示英文或原始键名？

按顺序检查：

1. `lang/zh_cn.json` 是否存在且 JSON 合法；
2. 文件名是否严格为 `zh_cn.json`（小写、下划线）；
3. `display.name_key` 是否与语言文件中的键完全一致；
4. 客户端语言是否切换到了中文；
5. 客户端是否已经同步到新的语言文件（看 `[packlang]` 日志或手动“同步服务端模型”）。

如果键名非法（含大写、空格、中文），包会被拒绝：`DISPLAY_INVALID`。

### 4.3 为什么模型显示占位或看不见？

可能原因：

- 客户端未安装本 Mod（纯原版只显示代理实体）；
- 模型文件不存在或文件名与 `model.file` 不一致；
- 模型不是 `free` 格式、格式版本不在 4.0–5.0；
- 模型面数/骨骼/坐标超限；
- 纹理缺失或超过 2048×2048；
- 客户端资产还没同步完成。

看客户端日志中的 `[modelcache]` 与服务端 `event=pack.isolated`。

### 4.4 为什么某个维度无法召唤？

检查 `limits.allowed_dimensions`。默认只允许主世界：

```jsonc
"allowed_dimensions": ["minecraft:overworld"]
```

要允许下界与末地：

```jsonc
"allowed_dimensions": ["overworld", "the_nether", "the_end"]
```

修改后需要 reload。

### 4.5 纯原版玩家看到什么？

- 空中载具：幼年快乐恶魂，红色发光；
- 地面载具：矿车，黄色发光；
- 看不到载具模型、动画、HUD 或机库；
- 但服务端仍按统一碰撞箱拦截方块放置并回滚，载具不会被方块卡伤。

这是零注册表污染的明确边界，不是故障。

### 4.6 为什么召唤提示“请先落地”？

服务端要求玩家 `onGround()` 才允许召唤。跳起、下落、游泳或站在载具上时都可能失败。

### 4.7 为什么召唤提示“此处空间不足”？

服务端会在玩家前方 16 格内依次尝试多个候选位置，每个位置都检查碰撞箱是否与方块冲突。
狭窄矿洞、室内或贴墙时容易失败。换一个开阔位置再试。

### 4.8 燃料为什么加不进去？

- 载具包的 `fuel_system.accepted` 中没有你背包里的物品；
- 燃料已满；
- 物品数量不足 `count`；
- 燃料系统在包中被禁用（`enabled: false`）。

### 4.9 为什么按住加注没有连续补充？

按住按钮 0.4 秒后才会开始重复，每 2 tick 一次。快速点击只加一次。确认使用的是「维护」弹窗中的
「加注燃料」按钮，而不是其他按钮。

### 4.10 耐久归零会销毁载具吗？

不会。耐久降到 `min_durability` 后引擎失效、载具停机，但仍可维修与收纳。平台没有主动销毁
功能，也不存在“销毁确认倒计时”。

### 4.11 载具掉进虚空怎么办？

平台不会把载具判定为“永久销毁”。如果代理实体丢失，服务端在启动或重连自愈时会把对应实例
恢复为 `STORED`。实例数据在世界存档中；若整段区块数据损坏，请从备份恢复。

### 4.12 客户端缓存在哪里？可以手动删吗？

```text
config/flymetothemcoo/cache/<serverCacheKey>/
```

可以删除。下次进服会重新下载缺失资产。不要手动往缓存里塞文件：文件名是 SHA-256，内容不符
会被校验并删除。

### 4.13 为什么改了包但游戏里没变化？

1. 确认改的是服务端 `packs/` 里的 zip，而不是本地工程目录；
2. 确认重新打包后替换了旧 zip；
3. 执行 `/flymetothemcoo reload`；
4. 看日志是 `pack.loaded` 还是 `pack.isolated`；
5. 客户端重新进服或手动同步。

如果包解析失败，平台会保留旧快照，所以游戏里看起来“没变化”其实是新包被隔离了。

### 4.14 两个包能合并成一个吗？

不能。平台按 1 包 1 载具设计。一个包声明多个定义不是受支持的形式。

### 4.15 删除包会返还材料吗？

不会。删除定义会清理实例、代理实体、解锁、已提交制造与收藏，但**不返还**材料与经验。

### 4.16 为什么机库打不开？

- 客户端没有安装 HiOre（>= 26.56.79+26.2）；
- 客户端没有安装本 Mod；
- 服务端与客户端协议版本不匹配；
- 当前不在游戏内（例如在主菜单）。

### 4.17 支持光影吗？

支持 Sodium 与 Iris。载具使用 26.2 标准渲染管线与 LOD，不使用 raw OpenGL。若遇到渲染异常，
先确认 Sodium/Iris 版本支持 26.2，再逐个关闭排查。

### 4.18 HUD 默认在哪？

默认右下角。用 `/fmtm hud topleft` 移到左上角，`/fmtm hud off` 隐藏，`/fmtm hud bottomright` 恢复到右下角。也可以在机库「设置 → 显示 → HUD 四角位置」修改。

即使关闭角落数值 HUD，低燃料/低耐久阈值触发时屏幕顶部仍会显示脉冲告警横幅（低燃料琥珀黄、
低耐久赤红，带剩余百分比）；可在机库仓库页按实例关闭对应告警开关。

### 4.19 一个玩家能拥有几架？

由每个载具包的 `limits.max_owned` 决定，默认 1，最大 100。同时只有 1 架处于 ACTIVE 状态；
召唤新载具会自动收纳旧载具。

### 4.20 载具会记住上次的位置吗？

实例会持久化维度、坐标、姿态、耐久、燃料、开关与统计。重新召唤时由服务端选择当前位置附近的
合法落点；已收纳实例的数据不会丢失。

### 4.21 为什么未装客户端听不到引擎音、看不到灯光？

引擎音效（包括动态 OGG）与灯光都是**客户端 Mod 在本地播放/渲染**的能力：

- 服务端不注册任何 `SoundEvent` / `Light` / `ParticleType`；
- 未装客户端不会收到相关 payload，因此完全静音、也看不到灯面/光斑/光锥；
- 纯原版客户端只看到发光的代理实体，这是零注册表污染的边界，不是故障。

### 4.22 为什么右键舱门没有反应？

按顺序检查：

1. 包里是否声明了 `actuators.doors`，且该门 `variable` 是 `door_l` / `door_r` /
   `sidedoor_l` / `sidedoor_r` 之一；
2. 准星是否真正命中门的 `closed_hitbox` / `open_hitbox`（命中盒随状态插值）；
3. 距离是否超过门的 `reach`（默认 3 格）；
4. 客户端是否安装了本 Mod 并完成协议握手（请求由客户端发送）；
5. 服务端日志是否出现 `event=actuator.reject ... reason=...`；
6. 包是否因 `ACTUATORS_INVALID` / `DOOR_INVALID` 被隔离。

如果门能开关但旋转中心不对，检查活动件是否为**独立骨骼**、pivot 是否在铰链处。mesh/cube 叶
节点不会按名称回退动画器；把骨骼 animator 套到门 mesh 上会让门绕自身原点再转一次，看起来像
被甩到机头。

### 4.23 为什么 `L` / `G` 按键不生效？

- 该包没有启用 `actuators.lights.enabled` / `actuators.landing_gear.enabled`；
- 你当前没有骑乘这辆载具（快捷键只在驾驶位生效）；
- 按键被其他 Mod 或原版功能占用：到「选项 → 控制」或机库设置页重新绑定；
- 服务端与客户端协议不匹配，客户端没有进入可操作会话；
- 服务端拒绝了请求，查看 `event=actuator.reject` 的 `reason`。

**地面载具例外**：`G` 在地面载具上是喇叭（原版山羊号角，8 tick 冷却），不受
`actuators.landing_gear` 影响；`L` 仍是大灯总开关，需要包内启用 `actuators.lights.enabled`。
喇叭请求还会校验 owner 与驾驶位，非车主或不在驾驶位时会被拒绝。

### 4.24 材料可以超过 10 种吗？

不能。`craft.materials` 与 `repair.materials` 各自最多 **10** 种；超过会让整包被隔离并报
`MATERIALS_TOO_MANY`。解锁与维护弹窗每行只能完整展示 10 个材料槽，第 11 种无法排版。

### 4.25 载具飞到约 7 区块就消失？

旧版本确实会在约 7 区块处被原版小碰撞箱剔除；当前版本已把代理实体的**服务端追踪范围**与
**客户端渲染距离**都放宽到 **12 区块（192 格）**，其他原版实体保持原版距离。

如果仍然消失：

- 客户端渲染距离或服务器 `view-distance` 小于 12 区块；
- 载具包模型被隔离，客户端没有可渲染的模型；
- 你看到的不是代理实体，而是其他原版实体（它们不受 12 区块规则影响）。

### 4.26 被长矛命中会被强制打下载具吗？

不会。平台只拦截 26.2 `stabAttack` 的强制下马分支，伤害与击退仍然正常结算。正常 `R` 脱离、
原版 Shift 下车、服务端收纳、死亡与断线路径不受影响；非 owner 或未骑乘时也不会触发该保护。

### 4.27 动态 OGG 不播放或没有声音？

检查：

1. 客户端是否安装本 Mod（纯原版完全静音）；
2. `sound.assets[].key` 是否与 `loop_profile` 中引用的 key 完全一致且不重复；
3. `sound.assets[].file` 是否位于 `sounds/` 下、以 `.ogg` 结尾；
4. 文件是否以 `OggS` 开头，且单文件 ≤ 1 MiB、单包合计 ≤ 8 MiB；
5. 如果内置预设与自定义 OGG 同时启用，两者会叠加播放；想只播自定义音，请把 `engine` /
   `engine_start` 设为 `""`；
6. 客户端日志是否出现 `event=audio.dynamic_play_failed`。

### 4.28 地面滑行速度不对或一直漂移？

旧包不写 `physics.ground_taxi_speed` 时使用 IA 的 `pushSpeed` 公式，稳态会受
`groundFriction` / `horizontalDecay` 影响。写入 `ground_taxi_speed`（`0`–`20` m/s）后，
地面零油门的前进/后退会平滑收敛到该值，稳态不再漂移；`0.0` 表示地面前后输入不产生水平位移。

### 4.29 直升机上机不自动升油门，或下机不停转？

- 自动油门只在 `properties.helicopterAutoThrottle = 1` 时启用；
- 有驾驶员时目标油门才会从 0 升到 100%，升速由 `helicopterSpinUpSeconds` 控制；
- 下机后目标油门归零，旋翼与循环音效会**逐步**停转，不是瞬间停止；
- 若 `helicopterAutoThrottle = 0`，油门完全由 `Space` / `Left Shift` 手动控制，不会自动升降。

### 4.30 执行管理命令时出现 `Syntax exception for client-sided command`？

旧版客户端会在本地拦截同名管理命令。将客户端更新到 `26.35.68+26.2` 或更高版本，重新进服后用 `/flymetothemcoo list` 验证。若没有补全，先确认服务端已安装本 Mod 且自己拥有 OP 等级 2。若只有带 `:` 的定义 ID 解析失败，请同时检查服务端版本。

### 4.31 安装了飞控附属，为什么没看到「模拟飞行」开关？

从 `26.37.68+26.2` 起，普通飞控和自主飞控都无需逐架开启。驾驶允许 `flight_simulator.supported` 的 `AIR` 载具后，在附属内启用或关闭控制。若使用旧客户端，普通飞控仍受原有实例开关限制。详见[飞行附属开发指南](Flight-Control-API)。

### 4.32 为什么还有警报和准星，却看不到五行数值？

仪表附属可能临时隐藏了数值面板。先在附属内关闭替代仪表，再检查机库 HUD 设置，或执行 `/fmtm hud bottomright` 选回右下角。附属释放面板后仍尊重你自己的显示设置。

### 4.33 如何配置 `server.json`（摧毁全服播报、漂移失控与载具间碰撞）？

编辑服务端文件：

```text
config/flymetothemcoo/server.json
```

```json
{
  "broadcastVehicleDestroyed": true,
  "driftSpin": true,
  "vehicleCollision": true
}
```

- `broadcastVehicleDestroyed`（默认 `true`）：载具耐久从 `> 1%` 跌至 `≤ 1%`（含高速撞毁、地面入水归零与载具间互撞摧毁他人/无人停放载具）时，向全服在线玩家（含纯原版客户端）播报一次 `<玩家名> 的载具 [<载具名>] 被摧毁了`；设为 `false` 关闭。旧拼写 `broadcast_vehicle_destroyed` 仍兼容，与驼峰键同时存在时驼峰键优先。
- `driftSpin`（默认 `true`）：是否允许地面动态特技驾驶触发漂移失控与惯性滑停（不影响普通驾驶与单独轮式转向）；设为 `false` 关闭。
- `vehicleCollision`（默认 `true`）：是否开启服务端权威载具间 OBB 碰撞与双方耐久结算；设为 `false` 关闭。
- 修改后执行 `/flymetothemcoo reload` 即可热重载，无需重启服务器。老服升级后缺少新字段的合法 `server.json` 会在加载或 reload 时自动保留既有设置并补写缺失字段；JSON 写坏时保持原文件不覆写，回退默认值并在控制台输出 `[server-config]` 警告。

### 4.34 为什么改装工坊看不到「驱动与差速器」？

该模块是**包按需开启**的，只有载具包在 `ground.drivetrain` 中声明了 `layout` 才会出现：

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

- `FWD` / `RWD` 的前轴扭矩固定为 `1` / `0`，不能写 `front_torque_ratio`；
- 只有 `AWD` 可设 `front_torque_ratio`（`0.05`–`0.95`，缺省 `0.5`），`lsd_accel` / `lsd_coast` 均为 `0`–`1`；
- 即使声明了 `drivetrain`，若 `ground.tuning_bounds` 把某个轴锁成 `[0, 0]`，对应滑块仍会禁用；
- 未声明时工坊仍可调节其余 25 轴，四轮驱动分配图显示「默认均衡」。

修改后请删除旧版本号 ZIP、放入新版本包并 `/flymetothemcoo reload`，再收纳并重新召唤载具以应用新的传动配置。

### 4.35 如何正确升级带版本号的载具包？

1. 修改包内容，并同步递增 `manifest.json` 的 `"version"`；
2. 将 ZIP 重命名为 `<包名>_v<version>.zip`，文件名版本必须与 `manifest.version` 严格一致；
3. 删除 `packs/` 中同一载具的**旧版本号 ZIP**；
4. 放入新版本 ZIP，执行 `/flymetothemcoo reload`；
5. 对已在世界中的载具，收纳后重新召唤以应用模型/物理等召唤期缓存。

不要同时保留两个版本号文件：它们声明同一 `pack_id` 定义，会触发重复 ID 隔离，旧版本可能继续生效。服务端仍兼容 `水滴.zip` 这类无版本号旧文件名，但新制与公开发布的包不再使用该形式。
