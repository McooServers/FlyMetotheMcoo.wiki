# Fly Me to the Mcoo Wiki

**Minecraft Java Edition 26.2（Fabric）的通用载具平台。** 服务端权威、载具包驱动：载具的模型、
动画、物理、相机、碰撞箱、经济与燃料全部由包声明；服务器负责结算，客户端只负责显示与输入。

- 当前版本：**26.34.63+26.2**
- Minecraft：**26.2**
- Fabric Loader：**>= 0.19.3**
- Fabric API：**>= 0.161.0+26.2**
- Java：**25**
- 可选客户端 GUI 前置：**HiOre >= 26.53.62+26.2**（独立依赖，从不内置）

> 纯原版 26.2 客户端无需安装任何 Mod 即可进服；未装客户端的玩家会看到发光的原版代理实体
> （空中为幼年快乐恶魂，地面为矿车）。

---

## 从这里开始

### 我是玩家

1. [安装与部署指南](Installation-and-Deployment) — 装好客户端，进服。
2. [游玩与操控指南](Controls-and-Gameplay) — 解锁、制造、召唤、驾驶、加注与维修。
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
5. [物理参数调校与示例模板](Physics-and-Examples) — 33 个物理键（26 IA + 7 平台扩展）、五种飞行剖面、完整可复制模板。

### 我是模组开发者

想为 Fly Me to the Mcoo 制作 HUD、仪表盘、飞行模拟器或自动驾驶附属 Mod：

1. [模组开发者接入指南](Mod-Developer-Guide) — 引入独立纯 Java `flymetothemcoo-api`（`api 1.0`，GPL-3.0-only）、读取载具实时姿态与飞行参数、注册 `FlightSimControlProvider`、Camera 真实 Roll 同步与联调排错。
2. [安装与部署指南](Installation-and-Deployment) — 核对 Fabric API / HiOre 最低版本与纯客户端软兼容环境。
3. [载具包快速入门](Vehicle-Pack-Quickstart) — 准备本地测试用的最小 `flight_simulator.supported = true` 载具包。

---

## 全部页面

| 页面 | 内容 |
| :--- | :--- |
| [安装与部署指南](Installation-and-Deployment) | 三端安装、热加载、多包管理、客户端缓存原理 |
| [游玩与操控指南](Controls-and-Gameplay) | 经济流程、12 个按键、舱门/起落架/灯光、燃料、耐久、维度与 HUD |
| [载具包快速入门](Vehicle-Pack-Quickstart) | 从零制作一个 `.zip` 载具包（含灯光与音频资产） |
| [`manifest.json` 清单规范](Manifest-Reference) | 清单字段、错误码、完整示例 |
| [`vehicle.jsonc` 完整配置字典](Vehicle-Config-Reference) | 全部配置区块，含 `actuators`、`sound`、`render` 与 `physics` |
| [Blockbench 模型、纹理与动画](Model-and-Animation-Guide) | 格式版本、模型规范、29 个动画变量、灯光与螺旋桨模糊盘 |
| [物理参数调校与示例模板](Physics-and-Examples) | 33 个物理键、飞行剖面对比、双翼机/竹跃机/直升机模板 |
| [模组开发者接入指南](Mod-Developer-Guide) | 独立 `flymetothemcoo-api`、实时姿态与飞行参数查询、飞控 Provider 接入与联调 |
| [指令、热加载与常见问题](Commands-and-FAQ) | 玩家/管理员指令、日志、FAQ |

---

## 近期亮点

- **三轴自由视角与全视角 FA 兼容**：新增纯客户端「三轴自由视角」（默认关闭，按 `K` 快捷键切换，
  不改变飞行物理），支持第一/第三人称与偏航（Yaw）/俯仰（Pitch）/横滚（Roll）独立开关；第三人称
  按机体局部坐标计算后置与上下偏移并保留方块碰撞检测。设置页左列新增「摄像机高级设置」弹窗，
  提供第一人称（默认开）与第三人称（默认关防晕）独立的 Camera Roll 同步（Flight Assistant 兼容），
  `VehiclePoseBuffer` 同步升级跨 ±180° 最短弧 Roll 插值。
- **独立纯 Java `flymetothemcoo-api` 与开放飞控/姿态接口**：拆出零 MC/Fabric 依赖的轻量 API 构件
  （`api 1.0`，GPL-3.0-only），常驻提供 `VehicleAttitude` 实时姿态与 `VehicleFlightParams`
  飞行参数（含本地 256 格 `groundY`/`agl`），并解除单一 Mod ID 限制——任意注册了
  `FlightSimControlProvider` 的附属 Mod 均可接管飞行控制与在机库显示开关。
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