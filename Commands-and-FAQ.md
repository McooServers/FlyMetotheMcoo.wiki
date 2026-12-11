# 指令、热加载与常见问题

本页是速查表：所有真实存在的指令、热加载日志怎么看，以及最常遇到的问题。

---

## 1. 玩家指令

这些是**客户端本地指令**，由客户端 Mod 注册，不需要服务器权限：

| 指令 | 说明 |
| :--- | :--- |
| `/flymetothemcoo garage` | 打开机库；需要客户端安装 HiOre |
| `/flymetothemcoo mouseflight` | 切换鼠标飞行 |
| `/flymetothemcoo mouseflight on` | 开启鼠标飞行 |
| `/flymetothemcoo mouseflight off` | 关闭鼠标飞行 |
| `/flymetothemcoo mouseflight toggle` | 切换 |
| `/flymetothemcoo hud topleft` | HUD 移到左上 |
| `/flymetothemcoo hud topright` | HUD 移到右上 |
| `/flymetothemcoo hud bottomleft` | HUD 移到左下 |
| `/flymetothemcoo hud bottomright` | HUD 移到右下（默认） |
| `/flymetothemcoo hud off` | 隐藏 HUD |

纯原版客户端没有这些指令，因为客户端 Mod 不存在。

---

## 2. 管理员指令

以下指令注册在服务端 `/flymetothemcoo` 下，整棵子命令树要求 **OP Level 2**
（`Commands.LEVEL_MODERATORS`）：

| 指令 | 说明 |
| :--- | :--- |
| `/flymetothemcoo reload` | 重新扫描并热加载载具包 |
| `/flymetothemcoo list` | 列出当前已加载的定义（ID、类型、显示名、研发/制造/维修数量、拥有上限） |
| `/flymetothemcoo list <玩家>` | 查看该玩家的解锁、收藏与所有实例（状态、耐久、燃料、开关、统计） |
| `/flymetothemcoo give <玩家> <定义ID>` | 为玩家解锁并发放一个实例（初始 `STORED`，燃料为满） |
| `/flymetothemcoo remove <玩家> <实例UUID>` | 删除指定实例；若已召唤则同时移除代理实体 |
| `/flymetothemcoo summon <玩家> <实例UUID>` | 为玩家召唤指定实例 |
| `/flymetothemcoo store <玩家>` | 收纳该玩家当前 ACTIVE 实例 |
| `/flymetothemcoo store <玩家> <实例UUID>` | 收纳指定实例 |

### 2.1 `give` 的定义 ID

推荐写完整命名空间：

```text
/flymetothemcoo give Steve example_biplane:biplane
```

如果省略命名空间，平台会补成 `flymetothemcoo:<输入>`：

```text
/flymetothemcoo give Steve biplane
→ flymetothemcoo:biplane
```

第三方包的定义不在 `flymetothemcoo` 命名空间下，所以**必须写完整 ID**。

### 2.2 实例 UUID 从哪里来

先执行：

```text
/flymetothemcoo list Steve
```

输出中的 `instance=<UUID>` 就是可用 ID。

### 2.3 管理员操作也会写审计日志

所有变更类指令都会输出类似：

```text
event=admin.give actor=Steve target=Alex def=example_biplane:biplane instance=<uuid>
event=admin.remove actor=Steve target=Alex instance=<uuid> def=... proxy=true
event=admin.summon actor=Steve target=Alex instance=<uuid> def=... proxy=123
event=admin.store actor=Steve target=Alex instance=<uuid> def=...
```

---

## 3. 热加载日志解读

### 3.1 正常加载

```text
event=pack.loaded pack=biplane.zip id=example_biplane:biplane type=AIR assets=4
Vehicle definitions reloaded: 2 definition(s), 8 pack asset(s), 0 removed, 0 error(s), version 1765...
```

含义：

- `pack`：压缩包文件名；
- `id`：定义 ID；
- `type`：`AIR` / `GROUND`；
- `assets`：模型 + 纹理 + 语言文件总数；
- `definition(s)`：当前生效定义总数；
- `pack asset(s)`：按 SHA-256 去重后的资产总数；
- `removed`：本次被清理的定义数；
- `error(s)`：被隔离的包数；
- `version`：本次快照版本（时间戳）。

### 3.2 单包隔离

```text
event=pack.isolated pack=broken.zip detail=event=pack.reject archive=broken.zip reason=FUEL_SYSTEM_INCOMPLETE
```

含义：`broken.zip` 被跳过，其他包正常加载。如果它之前有有效快照，会继续使用旧快照。

### 3.3 重复定义 ID

```text
event=pack.reject reason=duplicate_definition_id id=example:sky_hopper owner=a.zip conflict=b.zip
```

含义：两个包声明了同一个 ID；字典序靠前的 `a.zip` 胜出，`b.zip` 被隔离。

### 3.4 旧包迁移

```text
event=pack.legacy archive=old.zip pack_format=0
event=pack.migrate source=... from=2 to=3
event=vehicle.deprecated_field source=... field=physics
```

含义：旧格式被兼容解析。建议尽快改成 `pack_format=1` + `schema_version=3`。

### 3.5 管理员 reload 汇总

```text
event=admin.reload actor=Server loaded=2 errors=0 removed=0
```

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
- 模型不是 `free` 格式、格式版本不在 4.0–4.10；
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

- 客户端没有安装 HiOre（>= 26.53.62+26.2）；
- 客户端没有安装本 Mod；
- 服务端与客户端协议版本不匹配；
- 当前不在游戏内（例如在主菜单）。

### 4.17 支持光影吗？

支持 Sodium 与 Iris。载具使用 26.2 标准渲染管线与 LOD，不使用 raw OpenGL。若遇到渲染异常，
先确认 Sodium/Iris 版本支持 26.2，再逐个关闭排查。

### 4.18 HUD 默认在哪？

默认右下角。可用 `/flymetothemcoo hud ...` 或机库「设置 → 显示 → HUD 四角位置」修改，
也可以完全关闭。

即使关闭角落数值 HUD，低燃料/低耐久阈值触发时屏幕顶部仍会显示脉冲告警横幅（低燃料琥珀黄、
低耐久赤红，带剩余百分比）；可在机库仓库页按实例关闭对应告警开关。

### 4.19 一个玩家能拥有几架？

由每个载具包的 `limits.max_owned` 决定，默认 1，最大 100。同时只有 1 架处于 ACTIVE 状态；
召唤新载具会自动收纳旧载具。

### 4.20 载具会记住上次的位置吗？

实例会持久化维度、坐标、姿态、耐久、燃料、开关与统计。重新召唤时由服务端选择当前位置附近的
合法落点；已收纳实例的数据不会丢失。