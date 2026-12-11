# Fly Me to the Mcoo Wiki

**Minecraft Java Edition 26.2（Fabric）的通用载具平台。** 服务端权威、载具包驱动：载具的模型、
动画、物理、相机、碰撞箱、经济与燃料全部由包声明；服务器负责结算，客户端只负责显示与输入。

- 当前版本：**26.25.34+26.2**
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
5. [物理参数调校与示例模板](Physics-and-Examples) — 26 个物理键、四种飞行剖面、完整可复制模板。

---

## 全部页面

| 页面 | 内容 |
| :--- | :--- |
| [安装与部署指南](Installation-and-Deployment) | 三端安装、热加载、多包管理、客户端缓存原理 |
| [游玩与操控指南](Controls-and-Gameplay) | 经济流程、全部按键、燃料、耐久、维度与 HUD |
| [载具包快速入门](Vehicle-Pack-Quickstart) | 从零制作一个 `.zip` 载具包 |
| [`manifest.json` 清单规范](Manifest-Reference) | 清单字段、错误码、完整示例 |
| [`vehicle.jsonc` 完整配置字典](Vehicle-Config-Reference) | 全部配置区块、默认值、范围与校验 |
| [Blockbench 模型、纹理与动画](Model-and-Animation-Guide) | 格式版本、模型规范、17 个动画变量 |
| [物理参数调校与示例模板](Physics-and-Examples) | 26 个物理键、飞行剖面对比、双翼机与竹跃机完整模板 |
| [指令、热加载与常见问题](Commands-and-FAQ) | 玩家/管理员指令、日志、FAQ |

---

## 设计边界（一句话版）

- **不污染同步注册表**：平台不注册实体、物品、粒子等客户端必须识别的内容，因此原版客户端可直连。
- **服务端权威**：位置、耐久、燃料、材料、经验、解锁全部由服务端裁决。
- **1 包 1 载具**：一个 `.zip` 只描述一种载具，单包失败只隔离该包。
- **能搬尽搬**：物理、动画、相机与模型渲染复用 ImmersiveAircraft 的成熟实现。
- **删除即清理**：删除载具包并 reload 后，相关实例、代理实体与玩家进度会被清理，**不返还材料**。
- **永不永久销毁**：耐久归零只会停机，载具仍可维修与收纳。