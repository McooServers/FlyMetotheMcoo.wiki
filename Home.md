# Fly Me to the Mcoo Wiki

**Minecraft Java Edition 26.2（Fabric）的通用载具平台。** 服务端权威、载具包驱动：载具的模型、
动画、物理、相机、碰撞箱、经济与燃料全部由包声明；服务器负责结算，客户端只负责显示与输入。

- 当前版本 **26.48.95+26.2** · [发行版下载](https://github.com/McooServers/Fly-Me-to-the-Mcoo/releases/tag/v26.48.95%2B26.2) · [飞控 API 1.2](Flight-Control-API) · [地面 API 1.3](Ground-Vehicle-API) · [指令速查](Commands-and-FAQ)
- Minecraft：**26.2**
- Fabric Loader：**>= 0.19.3**
- Fabric API：**>= 0.153.0+26.2**
- Java：**25**
- 可选客户端 GUI 前置：**HiOre >= 26.53.62+26.2**（独立依赖，从不内置）

> 纯原版 26.2 客户端无需安装任何 Mod 即可进服；未装客户端的玩家会看到发光的原版代理实体
> （空中为幼年快乐恶魂，地面为矿车）。

---

## 从这里开始

### 我是玩家

1. [安装与部署指南](Installation-and-Deployment) — 装好客户端，进服。
2. [游玩与操控指南](Controls-and-Gameplay) — 按 `V` 或用 `/fmtm garage` 打开机库，学习制造、驾驶与维护。
3. [指令、热加载与常见问题](Commands-and-FAQ) — 按键不对、机库打不开、载具召唤失败时先看这里。

### 我是服主

1. [安装与部署指南](Installation-and-Deployment) — 服务端只需 Fabric API + 本 Mod，**不需要 HiOre**。
2. [载具包快速入门](Vehicle-Pack-Quickstart) — 如何投放、热加载、打包与排查。
3. [指令、热加载与常见问题](Commands-and-FAQ) — OP 指令、日志解读、删除包后的清理行为。

### 我是载具包作者

建议按顺序阅读：

1. [载具包快速入门](Vehicle-Pack-Quickstart) — 目录结构、5 步制作、打包避坑与安全上限。
2. [`manifest.json` 清单规范](Manifest-Reference) — 包清单的每个字段与错误码。
3. [`vehicle.jsonc` 完整配置字典](Vehicle-Config-Reference) — 最详尽的字段参考。
4. [Blockbench 模型、纹理与动画](Model-and-Animation-Guide) — 导出、朝向、动画变量与表达式。
5. [物理参数调校与示例模板](Physics-and-Examples) — IA 和平台物理键、六种飞行剖面、三种地面剖面及可复制模板。

### 我是模组开发者

1. [模组开发者接入指南](Mod-Developer-Guide) — 引入独立的 `flymetothemcoo-api`，读取姿态与飞行参数，注册普通飞控，迁移已有 1.0 附属。
2. [飞行附属开发指南 · API 1.2](Flight-Control-API) — 读取驾驶状态和包线，替换数值面板，按需接管飞控与镜头。
3. [地面载具附属开发指南 · API 1.3](Ground-Vehicle-API) — 读取本机与附近地面车辆状态/包线，接管地面操控与镜头，协同隐藏地面 HUD 数值面板。
3. [载具配置字典](Vehicle-Config-Reference) — 查看 `flight_simulator.supported` 和飞行剖面，为附属准备测试载具。

---

## 全部页面

| 页面 | 内容 |
| :--- | :--- |
| [安装与部署指南](Installation-and-Deployment) | 三端安装、热加载、多包管理、客户端缓存原理 |
| [游玩与操控指南](Controls-and-Gameplay) | 经济流程、键位、飞控附属、舱门/起落架/灯光、地面载具操控、燃料、耐久、维度与 HUD |
| [载具包快速入门](Vehicle-Pack-Quickstart) | 从零制作一个 `.zip` 载具包（含地面载具、灯光与音频资产） |
| [`manifest.json` 清单规范](Manifest-Reference) | 清单字段、错误码、完整示例 |
| [`vehicle.jsonc` 完整配置字典](Vehicle-Config-Reference) | 全部配置区块，含 `ground`、`actuators`、`sound`、`render` 与 `physics` |
| [Blockbench 模型、纹理与动画](Model-and-Animation-Guide) | 格式版本、模型规范、52 个动画变量、地面建模、灯光与螺旋桨模糊盘 |
| [物理参数调校与示例模板](Physics-and-Examples) | 物理键、飞行剖面与地面三剖面对比、双翼机/竹跃机/直升机/航天器配置 |
| [模组开发者接入指南](Mod-Developer-Guide) | 独立 `flymetothemcoo-api`、实时姿态与飞行参数查询、飞控 Provider 接入与联调 |
| [飞行附属开发指南 · API 1.2](Flight-Control-API) | 驾驶状态、飞行包线、HUD、独立三轴、临时镜头与 Java 示例 |
| [地面载具附属开发指南 · API 1.3](Ground-Vehicle-API) | 地面遥测状态、剖面/包线参数、地面操控接管、临时镜头与 Java 示例 |
| [指令、热加载与常见问题](Commands-and-FAQ) | 玩家 `/fmtm`、管理员 `/flymetothemcoo`、定义 ID 与实例 UUID、热加载排错 |

---

## 近期亮点

- **`26.48.95+26.2` · [地面载具 API 1.3](Ground-Vehicle-API)** 在 `flymetothemcoo-api` 1.3 补齐地面载具客户端公开契约：`GroundVehicleStatus`（本机与附近追踪车辆的车速/漂移/悬挂/转向/双闪/弹射蓄力）、`GroundVehicleParams`（经独立可选 v4 通道 `proxy_ground_config` 下发）、`GroundControlProvider`/`GroundInputSink` 操控接管与独立地面相机租约，并打通地面 HUD 对 `setVehicleHudPanelVisible(false)` 的支持；对 API 1.0–1.2 100% 向后兼容。
- **`26.47.95+26.2`** 完成 `GROUND` 地面载具平台：`STREET`/`RACE`/`OFFROAD` 三剖面物理、四轮地形贴合与台阶跨越，`W/Space + Shift` 服务端弹射起步、长按动态轰油门、`A`/`D` 自动转向灯与耐久严格 `< 20%` 自动双闪（无人停放也保持）。模型侧支持 Blockbench 5.0 顶层 `groups[]` 与骨骼局部灯锚点；机库全部/收藏列表改为平滑滚轮滚动与可拖拽滚动条。平台继续保持零同步注册表污染，Fabric API 最低要求为 `>= 0.153.0+26.2`。 [地面操控](Controls-and-Gameplay#210-地面载具操控) · [地面物理](Physics-and-Examples#27-地面载具三剖面)
- **`26.44.88+26.2`** 将 Fabric API 最低运行版本放宽至 `>= 0.153.0+26.2`，兼容仍在运行旧版 Fabric API 的 26.2 生存服；包含 `26.44.87+26.2` 全部灯光、操纵杆与性能优化。
- **`26.44.87+26.2`** 飞行载具着陆灯与滑行灯现按离地高度自动开关（高于 20 格自动熄灭、低于 15 格自动亮回），航行灯与防撞灯仅受 `L` 键控制并正常频闪；修复直升机与固定翼操纵杆动画轴互换问题；完成服务端 100 实例碰撞/姿态写回性能优化（`< 1 ms/tick`）与单载具 tick/渲染故障隔离加固。 [舱门、起落架与灯光](Controls-and-Gameplay#25-舱门起落架与灯光)
- **`26.44.83+26.2`** 服务端可直接加载 `水滴.zip` 等中文命名的载具包，兼容旧英文包。 [载具包命名规则](Vehicle-Pack-Quickstart#4-命名规则)
- **`26.43.83+26.2`** 新增原生航天器操控和末地水滴示例。普通驾驶支持垂直起降、悬停、倒车和横移。兼容的 Aerobatics 附属可接管三轴特技。 [水滴操控](Controls-and-Gameplay#29-航天器操控) · [航天器物理](Physics-and-Examples#26-spaceship-配置)
- **`26.42.79+26.2`** 固定翼可按载具包设置起飞滑跑和落地刹车距离。客户端翼尖尾迹从细带展开为柔边凝结雾，在高速飞行时向下游卷绕和消散。 [固定翼起降](Controls-and-Gameplay#28-固定翼起降) · [翼尖尾迹配置](Vehicle-Config-Reference#16-trails--翼尖尾迹与车轮粒子)
- **`26.40.78+26.2` · [鼠标回中手感](Controls-and-Gameplay#24-鼠标飞行与自由视角)** 回中力度用 1 秒平滑增至峰值，准星靠回飞行框的速度上限为 24°/秒。
- **`26.40.73+26.2` · [Aerobatics 兼容](Flight-Control-API)** 支持协商后的机身轴旋转、直升机独立横移，以及临时镜头偏移和机身俯仰锁定。
- **`26.38.72+26.2` · [直升机制动与升降](Physics-and-Examples#13-平台扩展键写在-properties)** 普通直升机的侧倾与俯仰在松键和反打时逐步收势。管理员可用 `/fmtm unlockall` 和 `/fmtm restore` 快速试飞。
- **`26.37.69+26.2` · [机库预览](Model-and-Animation-Guide#24-gui-3d-预览)** 主旋翼和尾桨按模型设定的方向与速度连续转动，固定视角下也能看到动画。
- **`26.37.68+26.2` · [飞控 API 1.2](Flight-Control-API)** 普通飞控默认参与采样，玩家在附属内控制启停，机库取消逐架「模拟飞行」开关。仪表可读取目标功率、实际功率、燃料、耐久和飞行包线，隐藏五行数值时保留告警与鼠标准星。
- **`26.36.68+26.2` · [飞控 API 1.1](Flight-Control-API)** 支持附属自主启停、查询当前载具能力和临时接管镜头。固定翼可连续横滚，旋翼机和直升机可分别控制三轴。旧版 HUD 和普通飞控仍能使用原有接口。
- **`26.35.68+26.2` · [玩家和管理指令分开](Commands-and-FAQ)** 客户端改用 `/fmtm garage`、`/fmtm mouseflight` 和 `/fmtm hud topleft` 等本地指令。管理员可直接执行 `/flymetothemcoo give Steve example_biplane:biplane`，支持 `Tab` 补全定义 ID，带命名空间的 ID 无需引号。
- **直升机大倾角/惯性手感与 55 m/s 平台极速保护**：`HELICOPTER` 剖面现支持速度绑定动态俯仰
  （低速 `24°` → 高速 `45°`）与大坡度侧摆（最高 `48°`），松杆滑行保留 `0.968` 水平惯性，
  前冲下压、急刹抬头与高速甩弯手感全面升级；全部空中载具新增 `55.0 m/s` 平台极速硬上限与
  推力渐近收敛，防止加力超速导致服务端区块加载滞后拉回。
- **召唤自动朝向、下机防弹起、动态脱离键与音符盒告警**：召唤载具时自动将机头对齐玩家视线方向；
  下机改为仅从车身左右外侧底部平稳放人并清零向上残留速度（彻底消除高大直升机下机先弹进旋翼的
  问题）；上机/空中/地面脱离提示全部动态显示玩家自定义的脱离键（默认 `R`）；低燃料与低耐久
  告警音效统一采用原版音符盒铃铛（`NOTE_BLOCK_BELL`）与电钢琴（`NOTE_BLOCK_PLING`），停用
  刺耳 `sputter` 杂音。
- **三轴自由视角与全视角 FA 兼容**：新增纯客户端「三轴自由视角」（默认关闭，按 `K` 快捷键切换，
  不改变飞行物理），支持第一/第三人称与偏航（Yaw）/俯仰（Pitch）/横滚（Roll）独立开关；第三人称
  按机体局部坐标计算后置与上下偏移并保留方块碰撞检测。设置页左列新增「摄像机高级设置」弹窗，
  提供第一人称（默认开）与第三人称（默认关防晕）独立的 Camera Roll 同步（Flight Assistant 兼容），
  `VehiclePoseBuffer` 同步升级跨 ±180° 最短弧 Roll 插值。
- **独立纯 Java `flymetothemcoo-api`** 提供 `VehicleAttitude` 实时姿态与 `VehicleFlightParams` 飞行参数，包含本地 256 格内探测的 `groundY` 和 `agl`。仅显示仪表时无需注册飞控。
- **第一人称 Camera 真实姿态同步**：新增设置项「载具视角姿态同步」（默认开启），第一人称非
  MouseFlight 时将载具真实 Roll/Pitch 直接写入 `Camera` 内部旋转与方向向量，免改源码兼容
  Flight Assistant 等读取 `Camera.getViewRotationMatrix` 的 HUD 模组；关闭开关可恢复水平视野。
- **直升机飞行与自动油门**：新增 `HELICOPTER` 飞行剖面，支持悬停、俯仰/滚转、侧移与前飞增益；
  配置自动油门后，上机时油门从 0% 平滑升至 100%，下机自动归零停转，旋翼与音效同步收束。
- **可互动舱门、可收放起落架与加法灯光**：舱门可用准星右键开关并按配置在上机/引擎启动时
  自动关闭；`G` 切换起落架、`L` 切换灯光。灯面、光斑与光锥走平台加色发光管线，全部由
  `lights/*.json` 数据驱动。
- **动态 OGG 多段 RPM 引擎音效**：载具包可声明最多 16 层 RPM 音带、座舱内/外部与远距监听
  混音，以及启动/停止/喘振/启动机单发音效；协议 v4 按 SHA-256 去重分发 `.ogg`，多个包
  共享同一段引擎录音时只传输一次。
- **12 区块（192 格）远距可视**：代理实体的服务端追踪范围与客户端渲染距离都放宽到 12 区块，
  高空飞行时载具不会在约 7 区块处突然消失；非代理原版实体保持原版距离。
- **骑乘防长矛下马**：被长矛命中时保留伤害与击退，但不再强制把驾驶员拉下载具；正常 `R`、
  原版 Shift、服务端收纳、死亡与断线路径不受影响。
- **材料单行 10 格与原版悬停 Tooltip**：解锁/维护弹窗每行最多展示 10 种材料，鼠标悬停材料格
  会显示原版物品 Tooltip；超过 10 种材料的包会在加载时被拒绝。
- **3D 预览自动居中与原地刷新**：机库卡片与主舞台按模型真实包围球自动居中与自适应缩放；
  自动旋转、手动拖拽视角与旋转相位在燃料/状态刷新时保持不动，仅切换载具或页签才重建。
- **服务端时钟回放与低燃料/低耐久告警**：10 Hz 遥测携带单调 `serverTick`，客户端以快照回放
  缓冲平滑飞行与转向；阈值触发时屏幕顶部居中显示脉冲横幅，由实例告警开关控制。

---

## 设计边界（一句话版）

- **不污染同步注册表**：平台不注册实体、物品、粒子等客户端必须识别的内容，因此原版客户端可直连。
- **服务端权威**：位置、耐久、燃料、材料、经验、解锁全部由服务端裁决。
- **1 包 1 载具**：一个 `.zip` 只描述一种载具，单包失败只隔离该包。
- **能搬尽搬**：物理、动画、相机与模型渲染复用 ImmersiveAircraft 的成熟实现。
- **删除即清理**：删除载具包并 reload 后，相关实例、代理实体与玩家进度会被清理，**不返还材料**。
- **永不永久销毁**：耐久归零只会停机，载具仍可维修与收纳。
