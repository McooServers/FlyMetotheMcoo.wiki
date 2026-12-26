# 模组开发者接入指南

## 1. 选用接口

| 你要做的事 | 使用的接口 | 从哪里启用 |
| :--- | :--- | :--- |
| HUD、水平仪、离地高度 | `FlyMeApi.currentVehicleAttitude()`、`currentVehicleFlightParams()` | 收到遥测或参数后直接查询，无需注册飞控 |
| 地面遥测状态与包线参数 | `FlyMeApi.currentGroundStatus()`、`groundStatus(id)`、`currentGroundParams()`、`groundParams(id)` | API 1.3+，支持本机与附近追踪的 `GROUND` 载具，见[地面载具 API 1.5](Ground-Vehicle-API) |
| 地面操控、漂移与独立踏板接管 | `GroundControlProvider`、`GroundInputSink`（`requestDrift` / `setBrakePressure`） | API 1.3 / 1.5，按注册顺序采样，支持喇叭/轰油门、漂移模式与独立地面跟随镜头 |
| 机身固定喷口与加力尾焰渲染接管 | `FlyMeApi.currentEngineStatus()`、`engineNozzles(id)`、`registerExhaustRenderer(...)` | API 1.4，读取 `meta.fly_exhausts` 与加力视觉强度，见[飞行附属 API](Flight-Control-API) |
| 驾驶状态、功率、耐久、燃料与告警 | `FlyMeApi.currentVehicleStatus()`、`vehicleStatus(instanceId)` | API 1.2，仅本地驾驶员，无需注册飞控 |
| 替换五行数值面板 | `FlyMeApi.setVehicleHudPanelVisible(false)` | API 1.2，解除隐藏时传入 `true` |
| 普通飞控 | `FlightSimControlProvider` | API 1.2 默认采样，未接管时返回 `false` |
| 用附属自己的开关接管、让出飞控 | `IndependentFlightSimControlProvider` | API 1.1 的 `isActive(context)` 和 `onControlLost()` |
| 分别控制偏航、俯仰、横滚 | `FlyMeApi.currentControlCapabilities()`、`AdvancedVehicleInputSink.setAxes(...)` | API 1.1 的两类 Provider 都可在采样时检查能力 |
| 直升机机身轴与独立横移 | `AdvancedVehicleInputSink.setRotorAxes(...)` | 双端协商直升机特技输入后可用，按 [飞控指南](Flight-Control-API#轴单位与能力)检查能力 |
| 直升机绝对总距、旋翼遥测与自由观察 | `FlyMeApi.collectiveAvailable()`、`currentRotorStatus()`、`rotorStatus(id)`、`setCollectiveAxes(...)`、`setRotorLook(...)` | API 1.7，双端协商 `v4/control_rotor_collective` 与 `v4/rotor_status` 后可用，见[飞行附属 API 1.2–1.9](Flight-Control-API) |
| 地面 29 轴 / 固定翼 17 轴外部调校编辑器 | `GroundTuningAddon`、`GroundTuningContext`、`GroundAdvancedTuning`、`AirTuningAddon`、`AirTuningContext`、`AirTuning`、`AirAdvancedTuning`、`AirTuningBounds`，注册入口 `FlyMeApi.registerGroundTuningAddon(...)` / `registerAirTuningAddon(...)` | API 1.8 / 1.9 / 1.13，取代原生工坊界面；所有提交仍走服务端权威 `v4/apply_ground_tuning`，见[地面 API](Ground-Vehicle-API#地面性能调教-api-18--19)与[飞行 API](Flight-Control-API#航空性能调教与外部编辑器api-19) |
| 临时跟随机体、释放后恢复玩家设置 | `FlyMeApi.requestCameraOverride(...)`、`CameraOverrideHandle.close()` | API 1.1，在当前实例的 `sample(...)` 中申请 |

刚接入的附属可以先看下方的依赖配置。需要驾驶状态、飞行包线、HUD 替换、独立三轴、镜头跟随或 29 轴地面 / 5 轴航空调校的开发者，可直接查看[飞行附属开发指南](Flight-Control-API)与[地面载具附属开发指南](Ground-Vehicle-API)中的完整 Java 示例和各飞行剖面/调校轴约定。

### 接入边界

附属在客户端读取遥测、生成输入。位置、速度、燃料、耐久和玩家进度由服务端裁决。平台只使用原版代理实体，纯原版 26.2 客户端也能进服。希望保持这一兼容性的附属应避免添加必须同步给所有客户端的注册表条目。

## 2. 引入 `flymetothemcoo-api` 与版本矩阵

### 2.1 构件与许可

`flymetothemcoo-api` 是独立的纯 Java 25 构件，无 Minecraft、Fabric、HiOre 或其他第三方依赖。它与主 Mod 同为 GPL-3.0-only，JAR 中包含 `LICENSE` 和 `NOTICE`。主 Mod 已通过 Jar-in-Jar 提供运行时 API，附属只需 `compileOnly`，不要重复打包。

### 2.2 Gradle 引入示例

把对应版本的 `flymetothemcoo-api-<version>.jar` 放进附属项目的 `libs/` 目录。可查看 [GitHub Releases](https://github.com/McooServers/FlyMetotheMcoo/releases) 的实际附件，或在主模组源码根目录运行 `./gradlew :flymetothemcoo-api:build`，从 `flymetothemcoo-api/build/libs/` 取用。IDE 可以关联同版本的 `-sources.jar` 和 `-javadoc.jar`。

```groovy
dependencies {
    compileOnly files("libs/flymetothemcoo-api-26.80.155+26.2.jar")
}
```

若附属必须使用 API 1.2，在 `fabric.mod.json` 已有的 `depends` 中合并下面的版本约束。

```json
{
  "depends": {
    "flymetothemcoo": ">=26.37.68+26.2"
  }
}
```

若飞控只是可选功能，可将上例的 `depends` 换成 `suggests`。`suggests` 不强制校验版本，加载顺序很重要。

1. 客户端入口先用 `FabricLoader.getInstance().isModLoaded("flymetothemcoo")` 检查主 Mod。在此之前避免在入口类的字段、方法签名和静态初始化中引用 API 类型。
2. 确认已安装后再进入只调用 1.0 接口的适配类，用 `FlyMeApi.apiVersion()` 判断运行时版本。`API_VERSION` 常量可能被编译器内联。
3. 确认支持 1.2 后再加载引用 `VehicleStatus` 等新类型的代码。运行在 1.0 或 1.1 时保留原仪表功能，跳过 1.2 调用。

### 2.3 环境与 API 版本矩阵

| 组件 | 最低要求 | 说明 |
| :--- | :--- | :--- |
| Fly Me to the Mcoo | `26.33.63+26.2` 起有独立 API；`26.36.68+26.2` 引入 1.1，`26.37.68+26.2` 引入 1.2，`26.70.137+26.2` 引入 1.8/1.9 调校 API，`26.74.145+26.2` 引入 1.10 外观/预设/自定义渲染/销毁事件 API，`26.75.145+26.2` 引入 1.11 地面四轮反馈 API，`26.78.152+26.2` 引入 1.12 固定翼气动遥测/包线与航天器滑行 API，`26.79.153+26.2` 起引入 1.13 固定翼 12 轴高级调校 API | 驾驶状态、飞行包线、独立三轴、气动遥测与四轮反馈还要求服务端支持对应通道 |
| `flymetothemcoo-api` | 当前 `1.13` | 保留 1.0–1.12 的全部公开签名与旧构造器；1.13 只做向后兼容新增 |
| Minecraft Java Edition | `26.2` | 单一目标版本 |
| Fabric Loader | `>= 0.19.3` | 客户端与服务端一致 |
| Fabric API | `>= 0.153.0+26.2` | 网络 / 事件 / 命令 / HUD |
| Java | `25` | 编译与运行工具链 |
| HiOre（可选） | `>= 26.56.79+26.2` | **仅机库 GUI 需要**；未装 HiOre 时载具渲染、驾驶、HUD 与全部 API 均可正常工作 |

当前最新平台版本为 **`26.80.155+26.2`**，对外 API 版本为 **`1.13`**，对原有 1.0–1.12 接口保持 100% 源码与二进制向后兼容。1.8/1.9 开放 29 轴地面与 5 轴航空调校；1.10 开放 `VehicleAppearance`/`AmbientLightMode` 外观查询与动态配色、`otherCustomLightsHidden()`、服务端权威热切换（`toggleCurrentAmbientLight`/`toggleCurrentSmokeTrail`）、`AppearanceAddon`/`AppearanceContext` 外观工坊接管、`GroundTuningPreset`/`AirTuningPreset`/`AppearancePreset` 预设目录、`UnderglowSnapshot`/`SmokeTrailSnapshot` 自定义世界视觉渲染接管，以及服务端 `VehicleDestroyedEvent`/`VehicleDestroyedListener` 生命周期事件；1.11 新增地面四轮反馈只读查询 `FlyMeApi.getGroundWheelTelemetry(int entityId, float partialTick)`、`GroundWheelTelemetry` 与 `WheelTelemetry`（FL/FR/RL/RR 接地/驱动/抱死/滑移率、偏航角速度与服务端失控状态）；1.12 新增固定翼实时气动遥测 `AeroStatus`（`aeroAvailable()`/`currentAeroStatus()`/`aeroStatus(id)`）、事件驱动静态气动包线 `AeroParams`（`currentAeroParams()`/`aeroParams(id)`，含调校热刷新）与航天器转向惯性滑行 `shipCoastAvailable()`/`coastSpaceship()`；1.13 新增固定翼 12 轴高级调校 `AirAdvancedTuning` 并扩展 `AirTuningPreset` 与 `AirTuningContext`（`currentAdvanced` 与三参 `submit`，旧版两参提交自动保留高级轴）。详见[地面附属 API](Ground-Vehicle-API)与[飞行附属 API](Flight-Control-API)。

### 2.4 稳定性与 ABI 兼容承诺

- `FlyMeApi.apiVersion()` 当前返回 `"1.13"`。它表示客户端加载的 API 版本；具体调校轴是否开放还要看当前载具的 `bounds`、`drivetrainType` 与 `flightProfile`。
- **从 1.0 或 1.1 升级**时，普通 Provider 无需再开实例开关。请让 `sample(...)` 在附属关闭、自动驾驶断开或当前剖面不适用时返回 `false`。仅靠旧开关限制启用范围的附属应先补上自身启停逻辑。
- **1.8 附属**继续使用 3 参 `submit(baseDraft, differentialOffset, presetName)`：平台会把实例已保存的 21 轴高级调校合并回去，不会因为旧编辑器只改 5 轴就把玩家高级设置清零。
- **1.9 附属**可读取 `GroundTuningContext.currentAdvancedTuning()` 并使用 4 参 `submit(baseDraft, differentialOffset, advancedDraft, presetName)`；航空编辑器通过 `AirTuningContext.submit(tuning, presetName)` 提交。所有提交都先按 `bounds` 本地钳制，再由服务端重新校验。
- 只需基础轴可继续用 `set(...)`。要使用独立横滚，可在 `sample(...)` 内判断 `sink instanceof AdvancedVehicleInputSink`，支持时调用 `setAxes(...)`。需要优先级和失去控制回调时可实现 `IndependentFlightSimControlProvider`。
- 1.x 保留以下既有符号和调用签名。飞控的调度条件见上面的升级说明。
  - `dev.flymetothemcoo.api.FlyMeApi`
  - `dev.flymetothemcoo.api.FlightSimControlProvider#sample`
  - `dev.flymetothemcoo.api.FlightSimContext`（`record` 组件列表冻结，绝不破坏 canonical constructor）
  - `dev.flymetothemcoo.api.VehicleInputSink#set`
  - `dev.flymetothemcoo.api.VehicleAttitude` / `VehicleFlightParams` / `ProviderMetadata`（均为不可变 `final class`，非 `record`，后续 `1.x` 仅做向后兼容的新增 getter，不破坏二进制 ABI）
- 旧版注册入口 `dev.flymetothemcoo.adapter262.client.compat.McooFlightSimCompat#registerProvider` 与 `unregisterProvider` 继续保留并直接委托至 `FlyMeApi`，新接入请优先使用 `FlyMeApi`。
- 任何破坏性变更只会在 Major 升级时发生，且至少提前一个版本通过 `@Deprecated` 预告。

### 2.5 协议 v4 地面通道（向后兼容）

地面载具复用协议 v4，新增通道全部由 `ServerPlayNetworking.canSend` 门禁；未安装本 Mod 的客户端不接收任何载具 payload，旧版装 Mod 客户端也不会解码失败。

| 通道 | 方向 | 用途与兼容策略 |
| :--- | :--- | :--- |
| `v4/control_ground` | 客户端 → 服务端 | 承载地面 `handbrake` 位；旧客户端继续发 `v4/control`，服务端默认 `handbrake=false` |
| `v4/horn` | 客户端 → 服务端 | 喇叭请求；服务端校验 owner、驾驶位与 8 tick 冷却 |
| `v4/proxy_ground_config` | 服务端 → 客户端 | 地面包线参数（含 `ground.tuning_bounds` 与 `drivetrainType`）；旧客户端不识别则忽略 |
| `v4/proxy_ground_telemetry` | 服务端 → 客户端 | ≤10 Hz 地面遥测，帧仍是 11 float + varint；`launchCharge` 位于 `flags` bit 5..12，自动转向/双闪位于 bit 13..15，旧客户端忽略未知高位 |
| `v4/proxy_sound_rev` | 服务端 → 客户端 | 声明包内 `rev` OGG 的 key、音量与冷却；音频本身走既有内容寻址音效资产，不新增 `SoundEvent` |
| `v4/apply_ground_tuning` | 客户端 → 服务端 | 地面 29 轴 / 航空 5 轴调校提交（GROUND 与 AIR 共用，通道名保留向后兼容）；含 5 基础轴、差速器偏移、可选 21 高级轴、预设名与 requestId；服务端复查 owner、停稳/接地、bounds、`drivetrain` 后持久化并回发 `gui_state` |

地面载具不注册飞控能力：`currentControlCapabilities()` 对 `GROUND` 返回无独立三轴，附属应让出控制并保留平台原生油门/刹车/转向/手刹。读取姿态、飞行参数与驾驶状态的既有 API 对地面载具仍可用（与飞行参数相关的字段可能为 `NaN`）。

### 2.6 服务端展示配置 `server.json`

服务端首次启动会在 `config/flymetothemcoo/server.json` 生成：

```json
{
  "broadcastVehicleDestroyed": true
}
```

- `broadcastVehicleDestroyed`（boolean，默认 `true`）：玩家驾驶的载具耐久从 `> 1%` 跌至 `≤ 1%`（含入水归零）时，向全服（含纯原版客户端）播报一次摧毁提示；维修恢复后重置。`.set(false)` 关闭。
- 兼容旧拼写 `broadcast_vehicle_destroyed`，驼峰键优先；JSON 损坏时回退默认值并记录 `[server-config]` 警告。
- 修改后执行 `/flymetothemcoo reload` 热重载，同时刷新载具包与该配置。
- 该文件只影响服务端展示策略，不参与物理、耐久或经济结算；附属不应尝试通过客户端 payload 修改它。

完整字段表与部署说明见[安装与部署指南](Installation-and-Deployment)。

---

## 3. 读取载具姿态与飞行参数（HUD / 仪表盘）

在客户端主线程使用 `dev.flymetothemcoo.api.FlyMeApi`，不需要取得原版实体。

| 数据 | 本地玩家正在驾驶的载具 | 按实例 UUID 字符串查询已追踪载具 |
| :--- | :--- | :--- |
| 姿态 `Optional<VehicleAttitude>` | `currentVehicleAttitude()` | `vehicleAttitude(instanceId)` |
| 飞行参数 `Optional<VehicleFlightParams>` | `currentVehicleFlightParams()` | `vehicleFlightParams(instanceId)` |

这些查询独立于飞控接管。姿态包含普通转弯产生的自动压坡。未收到数据、失去追踪、断线或在专用服务端调用时，查询可返回 `Optional.empty()`。下机后本地驾驶查询为空，按 ID 查询公开姿态和参数仍取决于客户端是否追踪该实例。

API 1.2 的 `currentVehicleStatus()` 与 `vehicleStatus(instanceId)` 只返回本机驾驶实例的状态。新服把状态和遥测绑定到同一实例和服务端 tick，旧服返回空。状态字段、独立面板控制和 `PilotOverlay` 示例见[飞行附属开发指南](Flight-Control-API)。

### 3.1 `VehicleAttitude` 字段与坐标系约定

| 方法 | 类型 | 说明 |
| :--- | :--- | :--- |
| `instanceId()` | `String` | 服务端签发的载具实例 UUID 字符串 |
| `definitionId()` | `String` | 载具包定义 ID（如 `example_biplane:biplane`） |
| `flightProfile()` | `String` | `AIRPLANE` / `ROTORCRAFT` / `AIRSHIP` / `QUADCOPTER` / `HELICOPTER` 等（未同步时为 `""`） |
| `x()` / `y()` / `z()` | `double` | 客户端插值后的世界坐标（格） |
| `velocityX()` / `velocityY()` / `velocityZ()` | `double` | 速度分量（格/tick） |
| `yaw()` | `float` | 偏航角（度），遵循 MC 约定：`0°` 朝南（`+Z`）、`+90°` 朝西（`-X`），规整至 `[-180, 180)` |
| `pitch()` | `float` | 俯仰角（度），遵循 MC `xRot` 约定：**正值机头向下，负值机头向上**（`forwardY = -sin(pitch)`） |
| `roll()` | `float` | 横滚角（度），绕机体局部 Z 轴（机头方向）遵循右手定则：**正值为右滚（左翼抬起、右翼下压），负值为左滚**；普通左转自动 Banking 产生负值，右转产生正值 |
| `onGround()` | `boolean` | 服务端物理求解器的接地标志 |
| `hasPilot()` | `boolean` | 当前代理实体是否有驾驶员 |
| `localPlayerPiloting()` | `boolean` | 本地客户端玩家是否为当前驾驶员 |
| `partialTick()` | `float` | 本次快照采用的渲染插值分数 `partialTick` |

> **统一数据源**：`VehicleAttitude` 与 3D 载具模型、第一人称 `Camera` 共享同一份客户端时钟回放插值（`VehiclePoseBuffer`），第三方 HUD **不要再对返回值做二次平滑或重复插值**。

### 3.2 `VehicleFlightParams` 字段说明

| 方法 | 类型 | 说明 |
| :--- | :--- | :--- |
| `instanceId()` / `definitionId()` / `flightProfile()` | `String` | 载具实例、定义 ID 与飞行剖面 |
| `engineSpeed()` | `float` | 载具包 `VehicleStat.ENGINE_SPEED` |
| `yawSpeed()` / `pitchSpeed()` | `float` | 偏航 / 俯仰角速度（度/tick） |
| `lift()` / `glideFactor()` | `float` | 升力系数与滑翔系数 |
| `rollFactor()` | `float` | 普通飞控满侧向输入的自动压坡角（度）。独立三轴的满杆横滚速率用 `FlightControlCapabilities.rollRate()` 查询 |
| `mass()` | `float` | 质量系数（影响风扰与惯性） |
| `groundY()` | `double` | 客户端在载具正下方最多 **256 格**内探测到的最高固体碰撞顶面 Y 坐标；无地面/未加载时为 `Double.NaN` |
| `agl()` | `double` | 离地高度 `vehicleY - groundY`，未知时为 `Double.NaN` |
| `stallSpeed()`、`maxSpeed()` | `float` | 固定翼包可选的失速告警参考值与平台空速上限，单位 m/s |
| `maxAltitude()` | `double` | 绝对世界 Y 上限，单位为格 |
| `maxPitch()`、`maxRoll()` | `float` | 普通模式最大俯仰与自动压坡幅度，单位为度。独立三轴限制另查 `FlightControlCapabilities` |
| `collisionSafeSpeed()`、`groundTaxiSpeed()` | `float` | 碰撞安全速度与配置的地面滑行速度，单位 m/s |

上述新增包线字段以 `NaN` 表示未知值。速度与姿态快照中的格/tick 比较时，注意单位换算。

> 物理参数通过独立的 `flymetothemcoo:v4/proxy_flight_params` 通道在代理出现时随配置同步一次（`ServerPlayNetworking.canSend` 门控）。若客户端连接的是更早版本的服务端，`currentVehicleFlightParams()` 会安全返回 `Optional.empty()`，不影响其他功能。
> `groundY()` 与 `agl()` 是客户端本地地形探测值，不产生额外服务端网络流量。

### 3.3 Camera 姿态、三轴自由视角与 Flight Assistant

从 `26.33.63+26.2` 起支持第一人称 Camera 真实姿态同步；从 `26.34.63+26.2` 起扩展为**全视角分轴可配（第一/第三人称 + Yaw/Pitch/Roll 独立开关，均在机库「设置 → 摄像机高级设置...」弹窗配置，不修改飞行物理）**：

- **第一人称 Camera Roll 同步（`cameraAttitudeSync`，默认开启）**：本地玩家在第一人称非 `MouseFlight` 下驾驶受管载具时，平台直接将启用轴的真实 Roll/Pitch 写入 Minecraft `Camera` 内部四元数与方向向量（`forwards` / `up` / `left`）并置位 `matrixPropertiesDirty`，使 `Camera.getViewRotationMatrix(Matrix4f)` 原生包含载具真实 Roll，读取该矩阵的 HUD 可以获取横滚角（含普通转弯自动 Banking，不受三轴总开关影响）。
- **第三人称 Camera Roll 同步（`thirdPersonRollSync`，默认关闭防晕）**：默认保持第三人称水平视野避免眩晕；玩家在「摄像机高级设置」开启 `thirdPersonRollSync` 或开启「三轴自由视角」（默认快捷键 `K`）+ 第三人称横滚跟随后，第三人称的 `Camera.getViewRotationMatrix(Matrix4f)` 同样反映真实 Roll，并在三轴跟随时按机体局部坐标计算后置与上下偏移、保留原版 `getMaxZoom` 碰撞检测。
- **跨 ±180° 连续 Roll 插值**：`VehiclePoseBuffer` 与客户端 `roll(partialTick)` 统一采用最短弧插值，避免大角度翻滚回绕跳变。

在普通驾驶中，视角设置和鼠标飞行可能使画面保持水平。若需要始终显示载具的真实滚转角，HUD 应直接读取 `FlyMeApi.currentVehicleAttitude()`。若已通过 `Camera.getViewRotationMatrix(...)` 读取包含横滚的视图矩阵，请避免再次叠加横滚。

API 1.1 允许接管飞控的附属[临时请求镜头跟随](Flight-Control-API)。申请生效时鼠标飞行暂停，释放后恢复玩家最新偏好。`K` 只控制相机跟随，无法开启独立三轴输入。

### 3.4 在 HUD 中读取姿态与离地高度

```java
import dev.flymetothemcoo.api.FlyMeApi;
import dev.flymetothemcoo.api.VehicleAttitude;
import dev.flymetothemcoo.api.VehicleFlightParams;
import java.util.Optional;

public final class ExampleHudBridge {
    public static void onRenderHud() {
        Optional<VehicleAttitude> opt = FlyMeApi.currentVehicleAttitude();
        if (opt.isEmpty()) {
            return; // 当前未驾驶 Fly Me to the Mcoo 载具
        }
        VehicleAttitude attitude = opt.get();
        float rollDeg  = attitude.roll();
        float pitchDeg = attitude.pitch();
        float yawDeg   = attitude.yaw();

        double agl = FlyMeApi.currentVehicleFlightParams()
                .map(VehicleFlightParams::agl)
                .orElse(Double.NaN);

        // 交给你的仪表渲染逻辑；Double.isFinite(agl) 为 false 时隐藏雷达高度
    }
}
```

---

## 4. 注册与接管飞控

### 4.1 普通飞控示例

在 Fabric 客户端入口检查主 Mod，再加载引用 API 的内部类。以下例子沿用 1.0 的签名，默认关闭。附属按键可调用 `setEngaged(true)` 接通俯仰修正，在接地或手动关闭时让出本次输入。请按自己的包名配置客户端入口。

```java
import dev.flymetothemcoo.api.FlightSimContext;
import dev.flymetothemcoo.api.FlightSimControlProvider;
import dev.flymetothemcoo.api.FlyMeApi;
import dev.flymetothemcoo.api.ProviderMetadata;
import dev.flymetothemcoo.api.VehicleInputSink;
import net.fabricmc.api.ClientModInitializer;
import net.fabricmc.loader.api.FabricLoader;

public final class MyFlightAddonClient implements ClientModInitializer {
    @Override
    public void onInitializeClient() {
        if (FabricLoader.getInstance().isModLoaded("flymetothemcoo")) {
            Bridge.register();
        }
    }

    private static boolean engaged;

    public static void setEngaged(boolean value) {
        engaged = value;
    }

    private static final class Bridge {
        private static final FlightSimControlProvider PROVIDER = Bridge::sample;

        static void register() {
            var meta = ProviderMetadata.of("my_flight_addon", "My Flight Addon", "1.0.0");
            FlyMeApi.registerFlightSimProvider(PROVIDER, meta);
        }

        private static boolean sample(FlightSimContext ctx, VehicleInputSink sink) {
            if (!engaged || ctx.onGround()) return false;
            float pitch = Math.clamp(-ctx.pitch() * 0.05f, -1f, 1f);
            sink.set(0f, 0f, pitch, false);
            return true;
        }
    }
}
```

`FlightSimContext` 是本次采样的只读快照，包含 `definitionId()`、`instanceId()`、位置、速度、三轴姿态、`onGround()`、`partialTick()` 和采样前的 `mouseFlightEnabled()`。可通过 `fuelRatio()` 和 `healthRatio()` 读取比例。HUD 首包到达前数值可能为零。要查询同一实例的物理参数，用 `FlyMeApi.vehicleFlightParams(ctx.instanceId())`。

### 4.2 接入自主飞控和独立三轴

[飞行附属开发指南](Flight-Control-API)给出了仅依赖 API JAR 的 `DemoControls` 完整类。确认客户端支持 1.1 后，创建并保存一个 `DemoControls` 实例，用 `FlyMeApi.registerFlightSimProvider(provider)` 注册一次。在附属自己的按键或摇杆逻辑中更新 `enabled` 和各轴值。示例默认关闭，只在可使用独立三轴的固定翼上接管。

**谁来启用飞控**和**能提交哪些轴**是两个独立选择。普通飞控也能用高级输入，自主飞控也能在只支持基础输入时调用 `set`。

| 输入 | 正方向及行为 |
| :--- | :--- |
| `VehicleInputSink.set(throttle, steer, pitch, brake)` | 正 `steer` 向左，保留自动压坡。非有限值归零 |
| `AdvancedVehicleInputSink.setAxes(throttle, yaw, pitch, roll, brake)` | 正 `yaw` 向右，正 `pitch` 低头，正 `roll` 右翼下沉。若最后写入的高级输入含非有限值，本次尝试无效 |

两类输入的浮点轴都限制在 `[-1, 1]`。读取 `FlyMeApi.currentControlCapabilities()` 后，仍需在采样时判断 `sink instanceof AdvancedVehicleInputSink`。没有高级输入时，附属可明确提交基础输入，或返回 `false` 让出本次控制。平台不会把横滚自动转换成转向。

### 4.3 采样顺序与生命周期

1. 通过握手、本地玩家驾驶允许接管的 `AIR` 载具后，平台在客户端主线程采样。每个客户端 tick 至多发送一帧，通常为 20 Hz。请勿保存 Sink、跨线程写入或在回调中执行阻塞操作。
2. 收到有效遥测后先尝试具有真实剖面且 `isActive(context)` 为真的自主 Provider，随后尝试普通 Provider。各组按注册顺序采样。机库不再按实例启用飞控。
3. 首个**返回 `true` 且写入有效输入**的 Provider 获得该 tick 的控制权。多次写入以最后一次为准。返回 `false`、未写入、输入无效或回调抛出异常时，平台丢弃该次输入和新申请的镜头，继续尝试下一位。全部未接管时回到原生键鼠。
4. 已接管的自主 Provider 失去控制时，平台释放镜头，再调用一次 `onControlLost()`。可在这里清空积分器、摇杆状态等。关闭飞控后仍可读取姿态与驾驶状态。

注册与注销可跨线程调用，注册跨断线保留。重复注册同一个对象不会重复采样。需要注销时，向 `FlyMeApi.unregisterFlightSimProvider(provider)` 传入原对象。附属只提交输入，平台负责协商和发送 `v4/control` 或 `v4/control_axes`。两者共享序号和服务端限频，附属无需自行发包。

---

## 5. 本地联调与排错

### 5.1 测试载具

选择一个 `AIR` 载具包，在 `vehicle.jsonc` 检查以下区块。`AIR` 缺省允许飞控，`GROUND` 不支持飞控。

```jsonc
{
  "flight_simulator": {
    "supported": true
  }
}
```

按[载具包快速入门](Vehicle-Pack-Quickstart)把包放入服务端 `config/flymetothemcoo/packs/`。管理员用 `/flymetothemcoo reload` 重载，再用 `/flymetothemcoo list` 查看定义 ID。发放、召唤和收纳的完整用法见[指令速查](Commands-and-FAQ)。客户端安装 HiOre 后可用 `/fmtm garage` 打开机库。

### 5.2 联调顺序

1. **只读查询**。先关闭所有飞控。驾驶时检查 `roll()`、`agl()` 和 `currentVehicleStatus()`，确认新服上的仪表读数与五行 HUD 一致。
2. **普通飞控**。只注册上面的普通 Provider。调用 `setEngaged(true)`，确认离地后有修正输入，关闭或接地时恢复键鼠。
3. **自主飞控**。用支持三轴的 `AIRPLANE` 测试 `DemoControls`，打开附属开关，确认三轴和临时镜头生效。让自主飞控返回 `false`，分别验证普通飞控开、关时的回退结果。
4. **清理与兼容**。下机、换车或断线时检查 `onControlLost()` 次数和镜头恢复。连接只支持基础输入的服务器，确认附属能放弃三轴并保留原生操作。

### 5.3 常见问题

| 现象 | 排查方向 |
| :--- | :--- |
| 看不到「模拟飞行」开关 | API 1.2 已移除逐架开关。检查 `registeredFlightSimProviderCount()`、载具包权限、遥测和附属启停条件 |
| `currentControlCapabilities()` 为空 | 检查握手、本地驾驶状态、`flight_simulator.supported`、飞行参数和遥测。超过 10 个客户端 tick 未收到遥测会停止自主接管 |
| 有能力信息但 `independentAxes()` 为 `false` | 检查两端版本、独立三轴通道、飞行剖面和角速度参数。此时各速率与角度上限为零，参考[剖面与输入约定](Flight-Control-API) |
| `currentVehicleAttitude()` 为空 | 检查本地是否正在驾驶受管载具，以及是否已收到首帧遥测 |
| `currentVehicleFlightParams()` 为空或 `agl()` 为 `NaN` | 前者可能尚未同步参数或服务端不支持该通道。后者表示未探测到有效地面，例如下方 256 格内无固体碰撞面 |
| `event=flight_sim.provider_error` | 检查日志的 `modId`、`name`、`version` 和异常信息。平台隔离失败的回调，这类日志每 5 秒最多输出一次 |
| 第一人称水平仪不随载具倾斜 | 检查「摄像机高级设置」中的姿态同步、鼠标飞行与临时镜头选项。始终需要真实姿态的 HUD 可直接读取 `VehicleAttitude` |
