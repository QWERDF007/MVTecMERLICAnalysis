# Communicator SDK、通信插件源码示例、REST 多语言客户端与配套运行资源深度解析

> **覆盖范围**：`include\mvtec\`（**`67`** 头文件）、`lib\x64-win64\communicator.lib`、`cmake\CommunicatorConfig*.cmake`（`v2.2.3`）、`examples\communication_plugins\`（**`25`** 份 C++ 官方源码）、`examples\rest_plugin_clients\`（**`16`** 份 C#/Go/Python/Rust/Web 客户端）、全量 **`11 × pMV*.dll` + `4 × mpi*.dll` + `6 × hio*.dll` + `libzmq-mt-4_3_5.dll` PE 导入矩阵**、以及 `genicam\`（`57` DLL + `11` 许可）、`calib\`（`10`）、`www\`（`5`）、`drivers\windows\GevStreamingFilter.exe`、`hAcqUSB3VisionElevate.exe`、`som.d\`。  
> **关联文档**：[图像源配置与26.10通信架构深度解析.md](./图像源配置与26.10通信架构深度解析.md)（`G2.4` 总架构）｜[自定义工具加载与开发规范深度解析.md](./自定义工具加载与开发规范深度解析.md)（`G4.3`）｜[运行态协议实测_REST_ZMQ_UDS_双SQLite与OTLP观测全解析.md](./运行态协议实测_REST_ZMQ_UDS_双SQLite与OTLP观测全解析.md)（`pMVREST` 实测闭环）｜[REA与实机取证台账.md](../附录/REA与实机取证台账.md)（`R2.1–R2.6` 全量 Evidence ID）  
> **合规与边界声明**：本专题全程仅执行静态源码阅读与 REA 便携 PE 结构分析（零启动运行 `merlic_rte.exe`、`merlic_communication_plugin_host.exe`、`somctl.exe` 或任何监听端口）；对 `som.d\`、`CodeMeterRuntime64.exe`、`*.wibu.exe` 仅记录文件身份与架构角色，**不涉及** DRM/AxProtector/许可/证书校验逆向。

---

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

| 证据类别 | 本专题实证范围 |
| :--- | :--- |
| **`[观测事实]`** | ① `include\mvtec\` 全量 `67` 头文件与 `cmake\`/`lib\` 导入配置；② `examples\communication_plugins\` `25` 份源码与 `examples\rest_plugin_clients\` `16` 份客户端源码；③ **新增 `23` 份 `inspect_pe_imports`**（`11 pMV*`、`4 mpi*`、`6 hio*`、`libzmq-mt-4_3_5.dll`、`GenApi_MD_VC142_v3_5.dll`）、`GenApi` `573` 导出摘要、`2` 份 `inspect_pe_resources`（`hAcqUSB3VisionElevate.exe`、`pMVREST.dll`）、`pMVREST.dll` `inspect_rust_binary` + SPDX SBOM（`242` 包）；④ `calib\`、`www\`、`genicam\License_ReadMe.txt`、`som.d\installationConfig.yml` 全量静态核验。 |
| **`[机制级推断]`** | ① `8` 个标准 `pMV*.dll` 均不直接导入 `communicator.dll`，推断其静态链接了 Communicator 侧库或通过 `MVPlugin_t` / `MV_GetCommunicatorSymbols` 间接解析符号；② `hioAdvantech.dll` / `hioContec.dll` / `hioInterface.dll` 仅导入 `KERNEL32.dll`，推断其运行期经 `LoadLibrary`/`GetProcAddress` 动态加载厂商驱动 SDK；③ `hAcqUSB3VisionElevate.exe` 清单为 `asInvoker`，推断需由父进程 `hAcqUSB3Vision.dll` 通过 `ShellExecuteExA` 以 `runas` 动词提权拉起。 |
| **`[未知项]`** | ① 本机无 Ghidra/IDA/Kuna，未执行原生指令反编译；② `pMVREST.dll` 偏移 `4,739,072` 起 `425,984` B 高熵段**已于运行态实测阶段闭环**为内嵌 Inter WOFF/WOFF2 字体、SVG 状态机图与 Swagger UI 资源包（详见 [运行态协议实测文档](./运行态协议实测_REST_ZMQ_UDS_双SQLite与OTLP观测全解析.md) `§1.1`）；③ `pMVREST.dll` 未嵌入 `.dep-v0`（cargo-auditable），`rustc` 版本仅从 `/rustc/<40-hex>/` 路径推断。 |

---

## 1. Communicator SDK `v2.2.3` 分层架构与头文件契约

### 1.1 SDK 目录、CMake 导出与导入库 `[观测事实]`

| 路径 | 数量 / 大小 | 关键契约 |
| :--- | :--- | :--- |
| `include\mvtec\plugin\` | **`33`** 个 C 头文件 | `mv_plugin_api_v2.h` 聚合入口；`mv_version.h` 定义 `MV_API_MAJOR=2`, `MV_API_MINOR=2`, `MV_API_PATCH=3`（`MV_API_VERSION = "2.2.3"`） |
| `include\mvtec\plugin-support\v1\` | **`34`** 个 C++ Header-Only 封装头 | `PluginCInterfaceHelper.h`、`EventMonitor.h`（CRTP）、`ActionController.h`、`SynchronousQueryController.h`、`Config\Builder.h` 等（合计 **`67`** 头文件） |
| `lib\x64-win64\communicator.lib` | `45,706` B | `communicator.dll`（`167` 导出 = `156 MV_*` + `4` 宿主入口 + `7 cereal::detail`）对应的 Release 导入库 |
| `cmake\CommunicatorConfig.cmake` | `1,138` B | 按 `WIN32` / `UNIX`（`x64-linux` / `aarch64-linux`）自动路由至 `lib\<arch>\cmake\Communicator\Communicator-Targets.cmake` |
| `cmake\CommunicatorConfigVersion.cmake` | `2,827` B | `PACKAGE_VERSION = "2.2.3"`，限定 64 位（`CMAKE_SIZEOF_VOID_P == 8`） |
| `lib\x64-win64\cmake\Communicator\Communicator-Targets*.cmake` | `4,411` + `1,030` B | 导出 `SHARED IMPORTED` 目标 **`Communicator::Communicator`**，`INTERFACE_INCLUDE_DIRECTORIES = <prefix>/include`，`INTERFACE_LINK_LIBRARIES = shell32.lib;user32.lib;Advapi32.lib` |

#### 图 ①：SDK 头文件、源码示例、二进制插件与运行资源全景架构图

```mermaid
flowchart TB
    subgraph SDK["Communicator SDK v2.2.3"]
        CH["include/mvtec/plugin (33 C 头文件)\n+ mv_plugin_api_v2.h / mv_version.h"]
        CPPH["include/mvtec/plugin-support/v1\n(34 C++ Header-Only 封装)"]
        CM["cmake/CommunicatorConfig.cmake\n+ Communicator-Targets.cmake"]
        LIB["lib/x64-win64/communicator.lib\n-> bin/x64-win64/communicator.dll (167 exports)"]
        CH --> CPPH
        CM --> LIB
    end

    subgraph SRC["examples/communication_plugins (25 源码)"]
        AS["action-sender v2.0.1\n(TCP :65432 / 0x42 6B)"]
        EL["event-logger v2.2.0\n(EventMonitor 全事件日志)"]
        SI["save-images v1.1.1\n(FetchDataContainer 落盘)"]
    end

    subgraph BIN["bin/x64-win64 二进制生态"]
        PMV_EX["3 示例 pMV*.dll\n(导入 communicator.dll)"]
        PMV_STD["8 标准 pMV*.dll\n(含 Rust pMVREST.dll)"]
        MPI["4 mpi*.dll + 6 hio*.dll\n(I/O 流程集成与硬件层)"]
    end

    subgraph RES["配套资源与运行边界"]
        RESTC["examples/rest_plugin_clients (16)\nC# / Go / Py / Rust / 4 Web"]
        GEN["genicam/ (57 DLL + 11 许可)"]
        CAL["calib/ (9 .cpd + PDF)"]
        WWW["www/ (5 Web Components 文件)"]
    end

    SDK --> SRC
    SRC -. "源码 vs 二进制 REA 核对" .-> PMV_EX
    PMV_STD --> RESTC
    GEN -.-> BIN
    CAL -.-> BIN
```

### 1.2 核心 C 引导契约与位域编码 `[观测事实]`

1. **三导出入口 + 六函数指针表**（`mv_class_v2.h`）：
   - 动态库仅导出 `MVDetails(MVPluginDetails_t)`、`MVInfo(MVPluginInfo_t*)`、`MVInit_V2(MVClass_V2_t*)`；
   - `MVInit_V2` 填充 `MVClass_V2_t` 的 `4` 个必填回调（`MVOpen`、`MVStart`、`MVStop`、`MVClose`）与 `2` 个可选配置回调（`MVExpose`、`MVValidate`，无配置插件可保持 `NULL`）。
2. **`MVVisionState_t` 32 位状态机位域**（`mv_state_machine_def.h`）：
   - `[3..0]` `VisionState`：`Null=0x0`、`Preoperational=0x1`、`Halted=0x2`、`Error=0x4`、`Operational=0x8`；
   - `[7..4]` `AutomaticMode`：`Initialized=0x10`、`Ready=0x20`、`SingleExecution=0x40`、`ContinuousExecution=0x80`；
   - `[11..8]` `FrontendAccessMode`：`FrontendAccess=0x0100`；`[31..12]` 保留。
3. **`MVError_t` 16 位错误码编码**（`mv_error_def.h`）：
   - 低字节 `[7..0]` 为 `MVCode_t` 返回码（如 `MV_CODE_UNKNOWN=0x00`、`MV_CODE_OK=0x01`、`MV_CODE_FAILED=0x02`、`MV_CODE_INTERNAL_ERROR=0x10`）；
   - 高字节拆分为 `[11..8]` 受影响组件（`Component`）与 `[15..12]` 严重度（`Severity`）。

#### 图 ②：C ABI 到 C++ `plugin-support/v1` 包装类关系图

```mermaid
classDiagram
    class MVClass_V2_t {
        +MVOpen(handle)
        +MVStart(handle)
        +MVStop(handle)
        +MVClose(handle)
        +MVExpose(handle, config, desc)
        +MVValidate(handle, config, result)
    }
    class EventMonitor_CRTP {
        +StartEventLoop()
        +StopEventLoop()
        +StateChanged(...)
        +ResultReady(result)
        +VisionSystemAvailable(...)
    }
    class IActionController {
        +SelectModeAutomatic()
        +PrepareRecipe(id)
        +UnprepareRecipe(id)
        +StartSingleJob(id, params)
        +StartContinuous(id, params)
        +Halt() / Reset() / Stop() / Abort()
    }
    class ISynchronousQueryController {
        +GetRecipeList()
        +GetResultById(resultId)
        +GetResultList()
        +GetResultListFilteredByJobId(jobId)
        +GetSystemStatus()
        +FetchDataContainer(desc)
    }
    class ActionSenderPlugin {
        +Flags = eMVCapabilities_Control
        -tcp::acceptor port=65432
    }
    class EventLoggerPlugin {
        +Flags = eMVCapabilities_Monitor
    }
    class SaveImagesPlugin {
        +Flags = eMVCapabilities_Monitor
        -IFilesystemWriter fs_writer
    }
    MVClass_V2_t ..> ActionSenderPlugin : PluginCInterfaceHelper 绑定
    MVClass_V2_t ..> EventLoggerPlugin : PluginCInterfaceHelper 绑定
    MVClass_V2_t ..> SaveImagesPlugin : PluginCInterfaceHelper 绑定
    ActionSenderPlugin --> IActionController
    ActionSenderPlugin --> ISynchronousQueryController
    EventLoggerPlugin --|> EventMonitor_CRTP
    SaveImagesPlugin --|> EventMonitor_CRTP
    SaveImagesPlugin --> ISynchronousQueryController
```

---

## 2. 官方 C++ 通信插件源码剖析（`examples\communication_plugins\` 全量 `25` 文件）

三个示例均设 `CMAKE_SHARED_MODULE_PREFIX "pMV"`、C++17、`-fvisibility=hidden`、`FetchContent` 引入 `fmt 12.2.0`（宏 `MV_USE_FMT`），并在 `CMakeLists.txt` 中声明 `CMAKE_MSVC_RUNTIME_LIBRARY = "MultiThreaded..."`（但实盘二进制与此不同，详见 `§3.2`）。

| 示例工程 | 版本 / 文件数 | 能力标志 (`Flags`) | `supportsRapidValidation` | 核心依赖与角色 |
| :--- | :---: | :---: | :---: | :--- |
| **`action-sender`** | `2.0.1` / `10` | `eMVCapabilities_Control` | `false` | `Boost::headers`（ASIO TCP）；监听 `parameterport`（默认 `65432`，范围 `[49152, 65535]`）；附 Python 客户端 `comm-send.py` |
| **`event-logger`** | `2.2.0` / `5` | `eMVCapabilities_Monitor` | `false` | 使用 `MVPlugin::EmptyConfig`（无配置项），订阅全部事件并格式化输出（拒绝 `ControlOnly`/`None` 访问级） |
| **`save-images`** | `1.1.1` / `10` | `eMVCapabilities_Monitor` | **`true`** | 抽象 `IFilesystemWriter`；经 `FetchDataContainer` 拉取 PNG/JPEG/`.hse` 图像落盘，**官方建议替代旧版 `Write_Image_To_File.mvtool`** |

### 2.1 `action-sender`：6 字节 `\x42` 二进制 TCP 协议 `[观测事实]`

依据 `CommandProtocol.{h,cpp}` 与 `comm-send.py`，每条请求固定 **`6` 字节**（魔数 `0x42` + `1` 字节命令 ID + `4` 字节**小端序**载荷）：

| 命令 ID | 命令名 | 4B 载荷类型 | 调用接口 |
| :---: | :--- | :--- | :--- |
| `0x01` | `SelectMode` | `uint32`（仅接受 `eMVMode_Automatic = 1`） | `IActionController::SelectModeAutomatic` |
| `0x02` | `PrepareRecipe` | `int32`（`recipeId >= 0`） | `PrepareRecipe` |
| `0x03` | `UnprepareRecipe` | `int32`（默认 `-1` = 空可选值） | `UnprepareRecipe` |
| `0x04` | `StartSingleJob` | `int32`（默认 `-1`） | `StartSingleJob` |
| `0x05` | `StartContinuous` | `int32`（默认 `-1`） | `StartContinuous` |
| `0x06–0x09` | `Halt` / `Reset` / `Stop` / `Abort` | 全 `0` | 对应状态机动作 |
| `0x10` | `GetRecipeList` | 全 `0` | `ISynchronousQueryController::GetRecipeList` |
| `0x11` | `GetResultById` | `uint32` `resultId` | `GetResultById` |
| `0x12` | `GetResultListFiltered` | `uint32` `jobId`（`0` = 不过滤） | `GetResultListFilteredByJobId` / `GetResultList` |
| `0x13` | `GetSystemStatus` | 全 `0` | `GetSystemStatus` |

### 2.2 `save-images`：异步图像拉取与落盘流水线 `[观测事实]`

`Config.{h,cpp}` 暴露三大配置分组：**`Image Settings`**（`imageformat`：`PNG`/`JPEG`/`HALCON Serialized Item` 写 `.hse`；`pngcompression` `0–9`；`jpegprogressive`；`jpegquality` `0–100%`；`imagezoommode`/`width`/`height`/`imagezoomfactor`）、**`Output`**（`basedirectory`、`subdirformat`、`filenameformat`、`imageresultfiltermode=None|RegEx`、`imageresultfilterregex`）与 **`Conditional Output`**（`triggermode=Always|OnResultTrue|OnResultFalse`、`triggerresultname="OK"`）。`ResolveFormatString` 通过 `fmt::dynamic_format_arg_store` 注入 `recipeId`、`resultId`、`measId`、`partId`、`resultName`、`dataIndex`、`year..millisecond` 与全部标量输出字段。

#### 图 ③：`save-images` 图像结果获取与落盘流程图

```mermaid
flowchart TD
    VSA["VisionSystemAvailable"] --> IDX["构建 m_MatchingDataIndices\n(按 RegEx 预过滤 outputData)"]
    RR["ResultReady(result_event)"] --> CHK{"resultState == Completed\n且匹配 outputData 数量?"}
    CHK -- "否" --> DROP["忽略或记录错误日志"]
    CHK -- "是" --> TRG{"IsTriggered(Always / True / False)"}
    TRG -- "否" --> SKIP["跳过本帧保存"]
    TRG -- "是" --> OPT["设 ImageTypeOptions (PNG/JPEG/HSE)\n与 ImageDimensions (None/Fixed/Zoom)"]
    OPT --> FETCH["SynchronousQuery->FetchDataContainer"]
    FETCH --> FMT["ResolveFormatString\n(子目录 + 文件名 + 扩展名)"]
    FMT --> WRITE["IFilesystemWriter::CreateDirectories\n+ WriteToFile"]
```

---

## 3. 全量 `11 pMV*` + `4 mpi*` + `6 hio*` + `libzmq` 二进制 PE 导入矩阵（REA 新证）

> 本节全部数据来自本轮新建的 `23` 份 `inspect_pe_imports` 证据（完整 Evidence ID 与 SHA-256 见 [REA与实机取证台账.md §R2.6](../附录/REA与实机取证台账.md)）；**全部 `23` 个 DLL 均为 `delay_imports = 0`**。

### 3.1 全量导入依赖矩阵 `[观测事实]`

| 二进制 DLL | 大小 (B) | 导入 DLL / 函数 | `communicator.dll` | 协议 / 驱动核心外部依赖 | 网络 / 加密 / CRT 特征 |
| :--- | ---: | :---: | :---: | :--- | :--- |
| **`pMVaction-sender.dll`** | `1,098,104` | `15 / 282` | **`133`** | — | `WS2_32(13)`, `MSWSOCK(2)`, **动态 CRT** (`MSVCP140(34)`) |
| **`pMVevent-logger.dll`** | `725,368` | `11 / 265` | **`105`** | — | 无网络，**动态 CRT** (`MSVCP140(85)`) |
| **`pMVsave-images.dll`** | `971,640` | `11 / 363` | **`136`** | — | 无网络，**动态 CRT** (`MSVCP140(107)`) |
| `pMVsave-results.dll` | `1,169,272` | `11 / 248` | `0` | — | 无网络，动态 CRT (`MSVCP140(127)`) |
| `pMVMELSEC_Communication.dll` | `1,693,048` | `15 / 312` | `0` | 纯 Socket 自研 MC 协议 | `WS2_32(24)`, `ATOMIC_WAIT(2)`, `CODECVT_IDS(1)` |
| `pMVMODICON.dll` | `1,368,952` | `15 / 269` | `0` | **`modbus.dll(6)`** | `WS2_32(5)`, `ATOMIC_WAIT(2)`, `CODECVT_IDS(1)` |
| `pMVMQTT.dll` | `1,641,848` | `12 / 209` | `0` | **`mosquitto.dll(20)`** | 无直接 `WS2_32`，动态 CRT |
| `pMVSiemens_IE_Databus.dll` | `1,906,552` | `15 / 296` | `0` | **`mosquitto.dll(20)`** | `WS2_32(5)`, `ATOMIC_WAIT(2)` |
| `pMVSIMATIC_S7.dll` | `1,429,368` | `14 / 292` | `0` | **`snap7.dll(9)`** | `WS2_32(5)`, `ATOMIC_WAIT(2)` |
| **`pMVOPC_UA.dll`** | `13,081,464` | **`27 / 1,248`** | `0` | **`uastack.dll(644)`**, **`libcrypto-3-x64.dll(194)`** | `WS2_32(8)`, `bcrypt(1)`, `RPCRT4(1)`, `ADVAPI32(16)`, `OLEAUT32(8)` |
| **`pMVREST.dll`** (`rest_plugin.dll`) | `6,138,744` | `14 / 123` | `0` | **Rust** (`axum 0.7.9` + `hyper 1.5.1` + `tokio 1.43.1`) | `ws2_32(18)`, `ntdll(5)`, `bcrypt(1)`, `ADVAPI32(1)`, 极薄 `MSVCP140(4)` |
| `mpiDigitalIO.dll` | `901,496` | `9 / 195` | — | **`halconcpp.dll(33)`** | 动态 CRT |
| `mpiGenTLIO.dll` | `933,240` | `9 / 201` | — | **`halconcpp.dll(31)`** | 动态 CRT |
| `mpiHilscher.dll` | `701,816` | `7 / 150` | — | **`halconcpp.dll(37)`** | 动态 CRT |
| `mpiVirtualHilscherDevice.dll` | `719,224` | `7 / 121` | — | **无 `halconcpp.dll`**（纯虚拟仿真） | 动态 CRT |
| `hioHilscher-cifX.dll` | `649,592` | `2 / 110` | — | **`cifX32DLL.dll(30)`** + `KERNEL32(80)` | 无 CRT DLL（静态 CRT） |
| `hioNIDAQmx.dll` | `473,976` | `2 / 115` | — | **`nicaiu.dll(35)`** + `KERNEL32(80)` | 静态 CRT |
| `hioIOGenTL.dll` | `506,744` | `3 / 122` | — | **`halcon.dll(17)`** + **`halconcpp.dll(25)`** + `KERNEL32(80)` | 静态 CRT |
| `hioAdvantech.dll` | `403,320` | `1 / 80` | — | 仅 `KERNEL32(80)`（运行时动态加载推断） | 静态 CRT |
| `hioContec.dll` | `400,248` | `1 / 76` | — | 仅 `KERNEL32(76)`（运行时动态加载推断） | 静态 CRT |
| `hioInterface.dll` | `391,544` | `1 / 76` | — | 仅 `KERNEL32(76)` | 静态 CRT |
| `libzmq-mt-4_3_5.dll` | `460,152` | `14 / 168` | — | ZeroMQ 4.3.5 | `WS2_32(29)`, `IPHLPAPI(2)`, `ADVAPI32(2)`, 动态 CRT |
| `GenApi_MD_VC142_v3_5.dll` | `970,752` | `17 / 376` | — | `GCBase(98)`, `NodeMapData(62)`, `MathParser(12)`, `Log(6)`, `XmlParser(4)` | `WS2_32(3)`, VC142 动态 CRT（导出 **`573`** 项） |

### 3.2 关键反差核验：“随附源码” vs “实盘二进制” `[观测事实]`

1. **CRT 链接方式实锤不一致**：3 份示例 `CMakeLists.txt` 全部声明静态 CRT `MultiThreaded$<$<CONFIG:Debug>:Debug>`（`/MT`），但实盘编译出的 `pMVaction-sender.dll`、`pMVevent-logger.dll`、`pMVsave-images.dll` 全部动态导入 **`MSVCP140.dll` + `VCRUNTIME140.dll` + `VCRUNTIME140_1.dll` + `api-ms-win-crt-*.dll`**（`/MD`）。（**后续实战验证**：已在 [开发链路实战_通信插件SDK实编与HDevelop远程调试协议深度解析.md](./开发链路实战_通信插件SDK实编与HDevelop远程调试协议深度解析.md) 中离线编译最小 `/MT` 与 `/MD` 双版本 `pMVrt_probe_{mt,md}.dll` 并双双实载于 `merlic_communication_plugin_host.exe`，验证 `bin\x64-win64\` 已随附完整 VC142 运行库且 `14` 个 `MV_*_Clear` C ABI 保障跨 CRT 堆隔离。）
2. **`communicator.dll` 绑定分化**：只有 `3` 个示例插件静态导入 `communicator.dll`（`133/105/136` 个符号）；其余 `8` 个官方标准插件（含 C++ 与 Rust 编写）全部 `0` 导入 `communicator.dll`（具体内部绑定方式为 `[机制级推断]`：可能静态链接或由 `MVPlugin_t` 句柄分发）。
3. **唯一 Rust 通信插件**：`pMVREST.dll` 经 `inspect_rust_binary`（`ev_2ef4b5ce...`）捕获 `/rustc/25ef9e3d85d934b27d9dada2f9dd52b1dc63bb04/` 路径推断（偏移 `1,990,048`），配合 `sboms\x64-win64\pMVREST.dll.spdx.json`（**`242`** 包）确认其基于 **`axum 0.7.9` + `hyper 1.5.1` + `tokio 1.43.1` + `tower 0.5.2` + `tower-http 0.6.2` + `serde 1.0.216` + `openapi-path-templating 2.2.1` + `tracing 0.1.41`** 构建。`inspect_pe_resources`（`ev_08986a34...`）确认 PE 资源仅含 `1` 个 `RT_VERSION`（`596` B），故 `425,984` B 高熵段不位于 `.rsrc` 节。

---

## 4. REST 多语言与 Web 客户端（`examples\rest_plugin_clients\` 全量 `16` 文件）

默认 REST 服务监听地址为 **`http://127.0.0.1:8040`**。

| 分类 / 语言 | 文件与依赖清单 | 核心演示场景 |
| :--- | :--- | :--- |
| `README.md` | `1,280` B | 4 个示例说明与内置 Web App 提示 |
| **C#** (`.NET 6.0`, `RollForward=Major`) | `halt_vision_system.csproj` + `Program.cs`（`HttpClient` + `System.Text.Json`） | `POST /api/v1/state_machine/actions` `{action: "Halt"}` |
| **Go**（标准库 `net/http`） | `main.go` | 同上（检查 `http.StatusOK` 解码 `action_id` 或 `ApiError`） |
| **Python**（`requests==2.31.0`） | `main.py` + `requirements.txt`（`urllib3==2.0.7` 等 `5` 依赖） | 同上 |
| **Rust**（`reqwest 0.11` + `serde 1`） | `Cargo.toml` + `Cargo.lock` + `src/main.rs` | 同上（blocking client） |
| **Web HTML**（原生 `fetch`） | `halt_vision_system/index.html` | 最小按钮发 `Halt` |
| **Web HTML** | `execution_control/index.html` | `500 ms` 轮询状态机 + 启停单次/连续 + 显示最新结果 |
| **Web HTML** | `action_status/index.html` | 完整闭环：停机→重置→切自动→制备配方→单次→连续 `5s`→停止→反制备；基于 `x-event-session-id` 捕获重启异常 |
| **Web HTML** | `result_images/index.html` | 缩略图流：`after`/`limit=50` 增量轮询、`quality=50`/`height`/`width`/`fit` 参数与 `loading="lazy"` |

### 4.1 从源码实证提取的 REST API v1 端点表 `[观测事实]`

| HTTP 方法与路由 | 请求 / 查询参数 | 关键响应字段 / 响应头 |
| :--- | :--- | :--- |
| `GET /api/v1/state_machine` | — | `state`（如 `"Ready"`）、`running_job`、`prepared_recipes[]` |
| `POST /api/v1/state_machine/actions` | `{ "action": "Halt" \| "Reset" \| "SelectModeAutomatic" \| "Stop" }` | `action_id`（失败返 `{kind, message}`） |
| `GET /api/v1/state_machine/actions/{action_id}/status` | — | `status`: `"Pending" \| "Succeeded" \| "Failed"`、`errors` |
| `GET /api/v1/recipes` | — | `[{ recipe_id, description }]` |
| `POST /api/v1/recipes/actions` | `{ "action": "PrepareRecipe" \| "UnprepareRecipe" \| "StartSingleJob" \| "StartContinuous", "recipe_id": ... }` | `action_id`（启动作业时含 `job_id`） |
| `GET /api/v1/recipes/actions/{action_id}/status` | — | 同动作状态 |
| `GET /api/v1/jobs/{job_id}/results?limit=1` | `limit` | `[{ result_id, result_state, data_components }]`（作业完成与结果就绪**解耦**） |
| `GET /api/v1/results?after={id}&limit=50` | `after`, `limit` | 最新结果数组（每响应均带 **`x-event-session-id`** UUID v4） |
| `GET /api/v1/results/{result_id}/data/{index}.{png\|jpg}` | `quality`, `height`, `width`, `fit` (`fill`/`cover`/`contain`/`scale-down`) | PNG 无损原图 / JPEG 缩略图 |
| `GET /api/v1/errors?limit=3` | `limit` | 导致作业失败的候选错误列表 |

#### 图 ④：REST 单次作业异步解耦与重启检测时序图

```mermaid
sequenceDiagram
    participant C as REST Client (Web/C#/Go/Py/Rust)
    participant R as pMVREST.dll (axum :8040)
    participant RTE as merlic_rte.exe

    C->>R: POST /api/v1/recipes/actions (StartSingleJob)
    R->>RTE: 下发 Action
    R-->>C: { action_id, job_id } + Header: x-event-session-id
    loop 100ms 轮询动作完成
        C->>R: GET /api/v1/recipes/actions/{action_id}/status
        R-->>C: { status: Pending -> Succeeded }
    end
    loop 100ms 轮询结果就绪 (与作业完成解耦)
        C->>R: GET /api/v1/jobs/{job_id}/results?limit=1
        R-->>C: [{ result_id, result_state, data_components }]
    end
    opt 缩略图加载
        C->>R: GET /api/v1/results/{result_id}/data/{idx}.jpg?quality=50&height=200
        R-->>C: JPEG 流 (若 x-event-session-id 变更则清空本地列表)
    end
```

---

## 5. 配套运行资源与安装边界目录全量盘点

### 5.1 `genicam\`（`57` DLL + `11` 份许可 + `License_ReadMe.txt`） `[观测事实]`

- **`7` 个 GenICam `v3.5`（`MD_VC142`）核心模块**：`GenApi_MD_VC142_v3_5.dll`（`970,752` B，`573` 导出 / `17` DLL `376` 导入）、`GCBase_MD_VC142_v3_5.dll`（`100,864` B）、`NodeMapData_MD_VC142_v3_5.dll`（`104,448` B）、`XmlParser_MD_VC142_v3_5.dll`（`678,400` B）、`FirmwareUpdate_MD_VC142_v3_5.dll`（`606,208` B）、`MathParser_MD_VC142_v3_5.dll`（`44,544` B）、`Log_MD_VC142_v3_5.dll`（`25,088` B）。
- **`50` 个运行库 DLL**：VC++ 2015–2022 Redist（`msvcp140*`, `vcruntime140*`, `concrt140`, `ucrtbase`）与 `api-ms-win-core/crt-*.dll`。
- **`License_ReadMe.txt` 列示的 `11` 个第三方组件**：`CLSerAll 1.1.0`、`Expat 2.8.1`、`GenX cs-1`、`Mathparser 0.3`、`miniz 3.02`、`PCRE2 10.44`、`regexp`、`XSDe`（专有）、`XSLTProc`、`xxhash 0.82`、`zlib 1.3.1`。

### 5.2 `calib\`（`9` 份标准六边形标定板 + `test_calibration_plates.pdf`） `[观测事实]`

全部 `9` 份 `.cpd` 均为 **`Plate Description Version 3`**、**`27 rows × 31 columns`**、由 **`HALCON Version 20.11 -- Wed Dec 16 13:04:44 2020`** 生成：

| 文件名 | 大小 (B) | 物理宽 × 高 (m) | 圆点中心距 (m) |
| :--- | ---: | :--- | :--- |
| `calplate_5mm.cpd` | `53,552` | `0.00532258 × 0.00403495` | `0.00016129` |
| `calplate_10mm.cpd` | `53,092` | `0.0106452 × 0.00806989` | `0.000322581` |
| `calplate_20mm.cpd` | `52,997` | `0.0212903 × 0.0161398` | `0.000645161` |
| `calplate_40mm.cpd` | `51,063` | `0.0425806 × 0.0322796` | `0.00129032` |
| `calplate_80mm.cpd` | `51,634` | `0.0851613 × 0.0645591` | `0.00258065` |
| `calplate_160mm.cpd` | `50,643` | `0.170323 × 0.129118` | `0.00516129` |
| `calplate_320mm.cpd` | `49,990` | `0.340645 × 0.258236` | `0.0103226` |
| `calplate_640mm.cpd` | `49,115` | `0.68129 × 0.516473` | `0.0206452` |
| `calplate_1200mm.cpd` | `48,955` | `1.27742 × 0.968387` | `0.0387097` |

（另附打印测试件 `calib\test_calibration_plates.pdf`，`157,676` B。）

### 5.3 `www\`（`5` 份 Directory Agent HTML 模板） `[观测事实]`

明确辨析：**`www\` 是 `merlic_directory_agent.exe` 的 `MERLIC Instance Directory` 门户模板（而非 REST 插件内置 Web App）**。包含 `index.html`、`components.js`、`styles.css`、`component-styles.css`、`favicon.svg`；采用原生 **Web Components + Shadow DOM**（`<mvtec-instances-list>`、`<mvtec-instance-item>`、`<mvtec-client>`）与 `CSSStyleSheet::replaceSync`，通过服务端模板占位符 `{{instances_list}}`、`{{version}}` 注入，并在 `ClientElement` 中按 `data-scheme` 将当前 `http` 前缀重写为目标协议后拼接 `data-url`。

### 5.4 驱动辅助工具与 `som.d\` 安装边界 `[观测事实]`

- **`hAcqUSB3VisionElevate.exe`**（`391,032` B，未加壳，含 `libwdi.dll` 5 函数）：本轮 `inspect_pe_resources`（`ev_433045b5...`）读取唯一资源 `RT_MANIFEST`（偏移 `360,032`，`381` B）实锤为 **`<requestedExecutionLevel level='asInvoker' uiAccess='false' />`**——本身不声明强制提权，需由父进程 `hAcqUSB3Vision.dll` 经 `ShellExecuteExA` 提权调用。
- **`drivers\windows\GevStreamingFilter.exe`**（`2,501,272` B，`PE32 i386`）：自偏移 `40,960` 起含 `2,460,312` B 高熵压缩载荷（`7.9965`），属 GigE Vision 过滤驱动自解压安装器。
- **`som.d\`**：包含 `somctl.exe`（Go `1.27.3` `amd64`，模块 `stash.mvtec.com/som/som/cmd/somctl`）、`som.feed`、`installationConfig.yml`、`somctl.spdx.json` 及 `basic_fileset` / `frontend` / `runtime_dev` / `runtime_env` 安装钩子脚本。

---

## 6. 交叉核对发现的原厂瑕疵、版本差异与 `[未知项]`

| # | 位置 | 实测发现 |
| :-: | :--- | :--- |
| **1** | `examples\rest_plugin_clients\web\action_status\index.html`（L226–232） | **`Stop` 状态轮询路径 Bug（已实测复现）**：`POST` 目标为 `/api/v1/state_machine/actions`，下一行却轮询 `/api/v1/recipes/actions/${response_stop.action_id}/status`。运行态实测确认两路由共享同一内存动作表（未按类别过滤），故 `Stop`（`action_id=8/293`）与反向 `StartSingleJob`（`55`）跨路由查询均静默返 `200 OK`（详见 [运行态协议实测文档](./运行态协议实测_REST_ZMQ_UDS_双SQLite与OTLP观测全解析.md) `§1.4`） |
| **2** | `examples\communication_plugins\*\CMakeLists.txt` vs 实盘 `pMV*.dll` | 源码声明静态 CRT（`MultiThreaded`），实盘 3 份示例 DLL 均动态导入 `MSVCP140`/`VCRUNTIME140`/`api-ms-win-crt-*`（`/MD`） |
| **3** | `examples\communication_plugins\save-images\Config.h`（L116 vs L264） | `Config::filename_format` 结构体默认为 `ResultIdAndName`，而 `ConfigDescription` 对外默认值设为 `ResultIdAndDataIdx`；枚举名含拼写 **`TimeAndDatatIdx`**（映射字符串仍为 `"Time and data index"`） |
| **4** | `examples\communication_plugins\save-images\Config.cpp`（L6） | 文件头注释误写 `Config.h` |
| **5** | `examples\communication_plugins\action-sender\CommandProtocol.cpp`（L52） | `case Type::GetResultListFiltered:` 缺少显式 `break;`（因后续 `Halt..GetSystemStatus` 仅空 `break`，无运行时副作用） |
| **6** | `include\mvtec\plugin\mv_class_v2.h`（L6） | 文件头注释仍写 `plugin API version 1` |
| **7** | `som.d\installationConfig.yml` vs `somctl.exe` | 配置记录 `somVersion: 1.8.1.2069`，而 `somctl.exe` Go 模块元数据记录 `v1.8.2-0.20261104104911-4424f08fb78e+dirty` |
| **8** | `pMVREST.dll` 偏移 `4,739,072`（`425,984` B 高熵段） | **已闭环（REA `7.2.0` `ev_21929f88...` / `ev_4b4c4bfb...`）**：非加密/非 `.rsrc`，实际为内嵌 **28 个 Inter WOFF/WOFF2 字体 + 3 个 SVG + Swagger UI/SPA 静态资源**（详见 [运行态协议实测文档](./运行态协议实测_REST_ZMQ_UDS_双SQLite与OTLP观测全解析.md) `§1.1`） |
