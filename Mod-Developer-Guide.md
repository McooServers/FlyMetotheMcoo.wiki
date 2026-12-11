# 模组开发者接入指南

本页面向希望为 **Fly Me to the Mcoo** 编写附属 Mod 的开发者，涵盖：

- 引入独立轻量 `flymetothemcoo-api` 构件与版本兼容承诺；
- 读取载具实时姿态与飞行物理参数（适用于 HUD、仪表盘、Flight Assistant 等）；
- 注册自定义飞行控制 Provider（适用于外部飞行模拟器、自动驾驶、摇杆/飞控插件）；
- 本地联调、测试载具包配置与排错指南。

---

## 1. 平台定位与接入边界

接入前请先明确平台的四条架构底线：

1. **服务端权威**：附属 Mod 只能在客户端读取遥测状态或生成控制输入；所有位置、速度、燃料、耐久、材料、经验、解锁与状态切换均由服务端裁决，且平台会对客户端提交的所有控制轴做 `[-1, 1]` 钳制与频率限制。
2. **零同步 Registry 污染**：平台本体不注册自定义 `EntityType`、`Item`、`SoundEvent`、`ParticleType` 等同步条目，因此纯原版 26.2 客户端也能进服；如你的附属 Mod 希望保持纯客户端软兼容，同样不应强迫服务端注册额外同步内容。
3. **可选软兼容**：`flymetothemcoo-api` 仅为轻量编译期接口。建议在附属 Mod 的 `fabric.mod.json` 中使用 `suggests`（而非 `depends`），并在调用前用 `FabricLoader.getInstance().isModLoaded("flymetothemcoo")` 防护，使你的 Mod 在未安装 Fly Me to the Mcoo 时也能独立运行。
4. **开源许可**：`flymetothemcoo-api` 与主 Mod 一致采用 **GPL-3.0-only**，JAR 根目录随附 `LICENSE` 与 `NOTICE`。

---

## 2. 引入 `flymetothemcoo-api` 与版本矩阵

### 2.1 构件特性

从 **26.33.63+26.2** 起，平台将公开接口拆分为独立子模块 `flymetothemcoo-api`：

- **纯 Java 25，零第三方传递依赖**：不包含任何 `net.minecraft.*`、`net.fabricmc.*`、`dev.hiore.*`、`org.slf4j.*` 或 `com.google.*` 依赖；
- **体积极小**：约 25 KiB（强制门禁 `< 200 KiB`），同时随 GitHub Releases 附带 `-sources.jar`；
- **运行时自动内嵌**：主 Mod JAR 已通过 Fabric Jar-in-Jar 嵌套 `flymetothemcoo-api`，下游 Mod **只需编译期依赖（`compileOnly`）**，无需把 API JAR 再次打包进自己的 Mod。

### 2.2 Gradle 引入示例

从 [GitHub Releases](https://github.com/McooServers/Fly-Me-to-the-Mcoo/releases) 下载对应版本的 `flymetothemcoo-api-<version>.jar`（可选同时放入 `-sources.jar`），放入项目的 `libs/` 目录：

```groovy
dependencies {
    // 编译期引用即可；运行时由主 Mod 通过 Jar-in-Jar 提供
    compileOnly files("libs/flymetothemcoo-api-26.35.67+26.2.jar")
}
```

在附属 Mod 的 `fabric.mod.json` 中声明软依赖：

```json
{
  "suggests": {
    "flymetothemcoo": ">=26.35.67+26.2"
  }
}
```

### 2.3 环境与 API 版本矩阵

| 组件 | 最低要求 | 说明 |
| :--- | :--- | :--- |
| Fly Me to the Mcoo | `>= 26.33.63+26.2`（推荐 `26.35.67+26.2`） | 主 Mod（服务端 + 客户端）；`26.34+` 含三轴自由视角，`26.35+` 含 55 m/s 极速上限与直升机/下机手感优化 |
| `flymetothemcoo-api` | `1.0`（`FlyMeApi.API_VERSION`） | 独立纯 Java API 构件 |
| Minecraft Java Edition | `26.2` | 单一目标版本 |
| Fabric Loader | `>= 0.19.3` | 客户端与服务端一致 |
| Fabric API | `>= 0.161.0+26.2` | 网络 / 事件 / 命令 / HUD |
| Java | `25` | 编译与运行工具链 |
| HiOre（可选） | `>= 26.53.62+26.2` | **仅机库 GUI 需要**；未装 HiOre 时载具渲染、驾驶、HUD 与全部 API 均可正常工作 |

### 2.4 稳定性与 ABI 兼容承诺

- `FlyMeApi.apiVersion()` 当前返回 `"1.0"`。
- 以下既有符号在 `1.x` 周期内冻结包名、类名、方法签名与语义：
  - `dev.flymetothemcoo.api.FlyMeApi`
  - `dev.flymetothemcoo.api.FlightSimControlProvider#sample`
  - `dev.flymetothemcoo.api.FlightSimContext`（`record` 组件列表冻结，绝不破坏 canonical constructor）
  - `dev.flymetothemcoo.api.VehicleInputSink#set`
  - `dev.flymetothemcoo.api.VehicleAttitude` / `VehicleFlightParams` / `ProviderMetadata`（均为不可变 `final class`，非 `record`，后续 `1.x` 仅做向后兼容的新增 getter，不破坏二进制 ABI）
- 旧版注册入口 `dev.flymetothemcoo.adapter262.client.compat.McooFlightSimCompat#registerProvider` 与 `unregisterProvider` 继续保留并直接委托至 `FlyMeApi`，新接入请优先使用 `FlyMeApi`。
- 任何破坏性变更只会在 Major 升级时发生，且至少提前一个版本通过 `@Deprecated` 预告。

---

## 3. 接入指南一：读取载具姿态与飞行参数（HUD / 仪表盘）

所有只读查询均通过 `dev.flymetothemcoo.api.FlyMeApi` 完成，**完全不依赖 `net.minecraft.world.entity.Entity`**：

```java
Optional<VehicleAttitude> attitude = FlyMeApi.currentVehicleAttitude();
Optional<VehicleAttitude> byId     = FlyMeApi.vehicleAttitude(instanceId);

Optional<VehicleFlightParams> params     = FlyMeApi.currentVehicleFlightParams();
Optional<VehicleFlightParams> paramsById = FlyMeApi.vehicleFlightParams(instanceId);
```

- **常驻可用、不做功能门控**：无论载具是否开启「模拟飞行」开关，只要客户端正在追踪受管载具且已收到首帧遥测，就会返回真实姿态；普通转弯产生的自动 Banking 倾斜也会直接体现在 `roll()` 中。
- **生命周期安全**：未上机、已收纳、遥测未就绪、断线、换维度清表或在专用服务端调用时，均安全返回 `Optional.empty()`，绝不抛异常。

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
| `rollFactor()` | `float` | 满侧向输入时的自动 Banking 滚转角（度） |
| `mass()` | `float` | 质量系数（影响风扰与惯性） |
| `groundY()` | `double` | 客户端在载具正下方最多 **256 格**内探测到的最高固体碰撞顶面 Y 坐标；无地面/未加载时为 `Double.NaN` |
| `agl()` | `double` | 离地高度 `vehicleY - groundY`；未知时为 `Double.NaN` |

> 物理参数通过独立的 `flymetothemcoo:v4/proxy_flight_params` 通道在代理出现时随配置同步一次（`ServerPlayNetworking.canSend` 门控）。若客户端连接的是更早版本的服务端，`currentVehicleFlightParams()` 会安全返回 `Optional.empty()`，不影响其他功能。
> `groundY()` 与 `agl()` 是客户端本地地形探测值，不产生额外服务端网络流量。

### 3.3 Camera 真实姿态同步、三轴自由视角与 Flight Assistant 免改源码兼容

从 `26.33.63+26.2` 起支持第一人称 Camera 真实姿态同步；从 `26.34.63+26.2` 起扩展为**全视角分轴可配（第一/第三人称 + Yaw/Pitch/Roll 独立开关，均在机库「设置 → 摄像机高级设置...」弹窗配置，不修改飞行物理）**：

- **第一人称 Camera Roll 同步（`cameraAttitudeSync`，默认开启）**：本地玩家在第一人称非 `MouseFlight` 下驾驶受管载具时，平台直接将启用轴的真实 Roll/Pitch 写入 Minecraft `Camera` 内部四元数与方向向量（`forwards` / `up` / `left`）并置位 `matrixPropertiesDirty`，使 `Camera.getViewRotationMatrix(Matrix4f)` 原生包含载具真实 Roll，**未修改源码的 Flight Assistant 可直接读取**（含普通转弯自动 Banking，不受三轴总开关影响）。
- **第三人称 Camera Roll 同步（`thirdPersonRollSync`，默认关闭防晕）**：默认保持第三人称水平视野避免眩晕；玩家在「摄像机高级设置」开启 `thirdPersonRollSync` 或开启「三轴自由视角」（默认快捷键 `K`）+ 第三人称横滚跟随后，第三人称的 `Camera.getViewRotationMatrix(Matrix4f)` 同样反映真实 Roll，并在三轴跟随时按机体局部坐标计算后置与上下偏移、保留原版 `getMaxZoom` 碰撞检测。
- **跨 ±180° 连续 Roll 插值**：`VehiclePoseBuffer` 与客户端 `roll(partialTick)` 统一采用最短弧插值，避免大角度翻滚回绕跳变。

> 若玩家手动关闭了 Camera Roll 同步或开启了 `MouseFlight`，画面会保持水平，此时 `Camera` 矩阵不再反映载具 Roll；需要全工况显示真实姿态的 HUD 模组请优先使用 `FlyMeApi.currentVehicleAttitude()`。

### 3.4 最小示例：在 HUD 中读取姿态与离地高度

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

## 4. 接入指南二：接管飞行控制输入（飞行模拟 / 自动驾驶 Mod）

### 4.1 核心接口

```java
package dev.flymetothemcoo.api;

public interface FlightSimControlProvider {
    /** @return true 表示本 tick 已生成输入；false 表示同 tick 回退平台原生操控。 */
    boolean sample(FlightSimContext context, VehicleInputSink sink);
}

public interface VehicleInputSink {
    /** 全部浮点轴都会被平台钳制到 [-1, 1]（NaN/Infinity 归零）。 */
    void set(float throttle, float steer, float pitch, boolean brake);
}
```

`FlightSimContext` 提供每 tick 的只读快照：`definitionId`、`instanceId`、`x/y/z`、`velocityX/Y/Z`、`yaw/pitch/roll`、`fuel/maxFuel`（含 `fuelRatio()`）、`health/maxHealth`（含 `healthRatio()`）、`onGround`、`partialTick`、`mouseFlightEnabled`。如需物理系数或离地高度，可在 `sample(...)` 内直接调用 `FlyMeApi.vehicleFlightParams(context.instanceId())`。

### 4.2 注册与注销

在客户端初始化阶段注册（**任意 Mod 均可注册，不再硬编码限定单一 Mod ID**）：

```java
import dev.flymetothemcoo.api.FlightSimContext;
import dev.flymetothemcoo.api.FlightSimControlProvider;
import dev.flymetothemcoo.api.FlyMeApi;
import dev.flymetothemcoo.api.ProviderMetadata;
import dev.flymetothemcoo.api.VehicleInputSink;
import net.fabricmc.api.ClientModInitializer;
import net.fabricmc.loader.api.FabricLoader;

public final class MyFlightAddonClient implements ClientModInitializer {
    private static final FlightSimControlProvider PROVIDER = MyFlightAddonClient::sample;

    @Override
    public void onInitializeClient() {
        if (!FabricLoader.getInstance().isModLoaded("flymetothemcoo")) {
            return;
        }
        // 建议隔离在独立适配类中加载，避免缺少主 Mod 时触发 NoClassDefFoundError
        FlyMeCompatBootstrap.register();
    }

    private static boolean sample(FlightSimContext ctx, VehicleInputSink sink) {
        if (ctx.onGround()) {
            return false; // 地面滑行时交回原生键盘操作
        }
        // 示例：温和保平自动驾驶（真实控制律可结合 FlyMeApi.vehicleFlightParams）
        float pitchCmd = Math.max(-1f, Math.min(1f, -ctx.pitch() * 0.05f));
        sink.set(0.6f, 0.0f, pitchCmd, false);
        return true;
    }

    private static final class FlyMeCompatBootstrap {
        static void register() {
            ProviderMetadata meta = ProviderMetadata.of(
                    "my_flight_addon", "My Flight Addon", "1.0.0");
            FlyMeApi.registerFlightSimProvider(PROVIDER, meta);
        }
    }
}
```

> 一旦有任意 Mod 通过 `FlyMeApi.registerFlightSimProvider(...)` 注册了 Provider，机库仓库页就会对 `flight_simulator.supported = true` 的飞行载具自动展示「模拟飞行」实例开关。

### 4.3 生命周期、线程与回退规则

| 规则项 | 平台行为 |
| :--- | :--- |
| **调用线程与频率** | 仅在 Minecraft **客户端主线程**调用，每客户端 tick 至多调用一次（`<= 20 Hz`）。请勿在 `sample(...)` 中做磁盘/网络 I/O 或大量堆分配。 |
| **激活条件** | 必须同时满足：已注册 Provider（或已装 `elytra_flight_simulator`） + 载具为 `AIR` 飞行器 + 载具包声明 `flight_simulator.supported = true` + 当前实例的「模拟飞行」开关为开启 + 未启用 dev `autodrive`。 |
| **注册持久性** | Provider 注册保存在静态线程安全列表中，**跨世界连接与断线保持**；同一实例重复注册为幂等 no-op，可用 `FlyMeApi.unregisterFlightSimProvider(provider)` 主动注销。 |
| **停止调用时机** | 玩家下机、载具收纳、热重载删除载具、切换维度、断开服务器或关闭实例「模拟飞行」开关后，下一 tick 立即停止调用 `sample(...)`。 |
| **多 Provider 优先级** | 按注册先后顺序依次调用，**第一个返回 `true` 的 Provider 接管本 tick**，后续 Provider 不再被调用。 |
| **回退机制** | 若所有 Provider 均返回 `false`（或抛出 `RuntimeException`），同一 tick 自动回退到 Fly Me to the Mcoo 原生键盘 / `MouseFlight` 输入。 |
| **异常隔离与限流日志** | Provider 抛出的 `RuntimeException` 会被平台捕获隔离，不会导致客户端崩溃，并以 **5 秒限流**输出结构化日志：`event=flight_sim.provider_error provider=<类> modId=<...> name=<...> version=<...> error=<...>`。 |
| **输入范围与安全** | `throttle`、`steer`、`pitch` 均由平台钳制到 `[-1, 1]`，非有限值（`NaN`/`Infinity`）强制归 `0f`；最终仍经服务端 `ControlPayload` 限频与物理求解器权威裁决。 |

---

## 5. 本地联调与排错

### 5.1 最小测试载具包配置

任意 `AIR` 类型的载具包只需在 `vehicle.jsonc` 中确认开启（`AIR` 类型缺省即为 `true`）：

```jsonc
{
  "flight_simulator": {
    "supported": true
  }
}
```

可直接使用随 Releases 附带的 `biplane.zip` 或 `sky_hopper.zip` 放入服务端 `config/flymetothemcoo/packs/` 并执行 `/flymetothemcoo reload`。

### 5.2 标准联调验收流程

1. **安装与注册检查**：客户端日志无 `ClassNotFoundException` / `NoClassDefFoundError`；打开机库仓库页选中飞行载具，右侧应显示「模拟飞行」开关。
2. **接管与回退**：开启「模拟飞行」开关并召唤起飞 → 确认 `sample(...)` 按 20 Hz 被调用且控制轴生效 → 让 `sample(...)` 返回 `false` → 确认同 tick 无缝切回 WASD / MouseFlight。
3. **姿态与参数读取**：左转/右转时通过 `FlyMeApi.currentVehicleAttitude()` 读出非零 `roll()`（左转负、右转正），通过 `FlyMeApi.currentVehicleFlightParams()` 读出物理系数与实时 `agl()`。
4. **生命周期清理**：按 `R` 下机、收纳载具、关闭开关、注销 Provider 或断开服务器 → 确认 `sample(...)` 立即停调且 `currentVehicleAttitude()` 返回 `Optional.empty()`。

### 5.3 常见问题排查

| 现象 | 排查方向 |
| :--- | :--- |
| 机库仓库页不显示「模拟飞行」开关 | 检查：① 载具类型为 `AIR` 且包内 `flight_simulator.supported` 未设为 `false`；② 你的 Mod 已在客户端初始化时成功调用 `FlyMeApi.registerFlightSimProvider(...)`（可检查 `FlyMeApi.registeredFlightSimProviderCount()`）。 |
| `currentVehicleAttitude()` 返回 `Optional.empty()` | 仅在本地玩家正驾驶受管载具且客户端收到首帧 `ProxyTelemetryPayload` 后返回非空；未进服、纯原版服、刚断线或未骑乘载具时均正常为空。 |
| `currentVehicleFlightParams()` 返回 `Optional.empty()` 或 `agl` 为 `NaN` | 返回 empty 说明服务端版本低于 `26.33.63+26.2`（未发送 `v4/proxy_flight_params`）或当前载具尚未同步配置；`agl` 为 `NaN` 说明下方 256 格内无固体方块（如高空或虚空上方）。 |
| 控制台出现 `event=flight_sim.provider_error` | Provider 的 `sample(...)` 抛出了未捕获异常；日志中已附带注册时的 `modId`/`name`/`version` 与异常信息（5 秒限流），平台已自动回退原生操控。 |
| 第一人称 Flight Assistant 水平仪不动 | 检查机库「设置 → 体验 → 载具视角姿态同步」是否开启，以及当前是否开启了 `MouseFlight`（`M` 键，开启鼠标飞行时故意保持水平视野）。 |
