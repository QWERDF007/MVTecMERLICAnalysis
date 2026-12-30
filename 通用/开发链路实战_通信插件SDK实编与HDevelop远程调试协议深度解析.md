# 开发链路实战：C++ 通信插件 SDK 实编与 HDevelop 远程调试协议深度解析

> **专题编号**：`DEV.DBG`（开发链路实战专题）｜**工具基线**：`rea-agents` **`7.2.0`**（导出包 `merlic_26_10_rea_bundle_v72_dev.json`，本轮 **`19`** 条新采集记录 / `0` unknowns）＋ VS2019 Community（`cl 19.29.30154.0` / MSVC `14.29.30133`、CMake、Ninja、WinSDK `10.0.19041.0`）  
> **隔离边界**：安装目录 `D:\wt\MVTec\MERLIC-26.10` 全程**严格只读**；编译与运行限定于临时沙箱及新建 `me-dev-debug-probe` 隔离实例（`%APPDATA%\MVTec` 零修改，历史 `260` 个 `ProgramData` 目录零改动）。**不解密 `<xb>` 过程体，不调用或导出 `GPROCS`（`GetProcSalt`），不记录任何许可/序列号/凭据数据。**  
> **关联文档**：[Communicator_SDK、通信插件源码示例与REST多语言客户端架构深度解析.md](./Communicator_SDK、通信插件源码示例与REST多语言客户端架构深度解析.md)（`R2.SDK`）｜[自定义工具加载与开发规范深度解析.md](./自定义工具加载与开发规范深度解析.md)（`G4.3`）｜[内部HDPL共享库、序列化与远程调试协议深度解析.md](./内部HDPL共享库、序列化与远程调试协议深度解析.md)（`G2.6`）｜[运行态协议实测_REST_ZMQ_UDS_双SQLite与OTLP观测全解析.md](./运行态协议实测_REST_ZMQ_UDS_双SQLite与OTLP观测全解析.md)（`RT.IPC`）｜[REA与实机取证台账.md](../附录/REA与实机取证台账.md)

---

## 0. 核心实证结论一览 `[观测事实]`

| 验证方向 | 关键实测结果 | 证据锚点 |
| :--- | :--- | :--- |
| **C++ 插件 `/MT` vs `/MD` 双构建** | `pMVrt_probe_mt.dll`（`288,768` B，熵 `6.3105`，`2` DLL）约为 `pMVrt_probe_md.dll`（`41,984` B，熵 `5.7783`，`9` DLL）的 **`6.88×`**；**两者均可正常加载并执行于 `merlic_communication_plugin_host.exe`**（`57` 模块 / `339` 句柄 / `18` 线程，`/MT` 仅多占 `+16 KiB` private / `+152 KiB` WS） | `ev_8054697e...` / `ev_9c864c5b...` / `ev_be0a3679...` / `ev_da218ca8...` |
| **CRT 运行库与跨堆隔离** | `bin\x64-win64\` 已随附 `vcruntime140{,_1,_threads}.dll` 与 `msvcp140{,_1,_2,_atomic_wait,_codecvt_ids}.dll`；`include\mvtec\plugin\*.h` 提供 **`14` 个** `MV_*_Clear` 释放契约，保证纯 C ABI 下 `/MT` 零跨堆风险 | 源码扫描 + `plugin_host` 实载模块 |
| **`28` 个 `Me_*` HDPL 差异** | `MERLICDefinedOperators.hdpl`（`62,430` B）与 `RemoteDebugWrapper.hdpl`（`62,870` B）含完全相同 `28` 过程与 `SameIF=True`、`28/28` `<xb>` 加密；`<xb>` Base64 总长 **`+505` B**（28 段密文全变，`Me_set_toolstate_warning` 巧合 `886==886`），`Me_set_tposition_with_screen_offset` `<docu>` **`-65` B**，精准抵消得文件净增 **`+440` B** | `d0_28ops_diff.json` + `d0_xb_diff.json` |
| **`:57786` 远程调试线协议** | **Apache Thrift** `TServerSocket([::], 57786)` 双栈（`::1` + `127.0.0.1`）＋ `TBufferedTransport` ＋ `TBinaryProtocolT` ＋ `TMultiplexedProcessor`；注册 `3` 服务 **`session`**（`7` RPC）、**`debug`**（`20` RPC）、**`notifications`**（`3` RPC），共 **`30` RPC**；**默认 `IsProtected=false` 且绑定全网卡 `[::]`** | `hdevenginecpp.dll@0x127071f` + `d2_thrift_*.json` |
| **RTE vs Creator 调试面** | `merlic_rte.exe` **同样监听 `:57786`**（`218` 过程 / `107` `Me_*` / `30` 唯一）；`merlic_creator.exe` 挂载 `Check_Wafer` + `Probe_Callbacks` 后达 **`3,690` 过程 / `1,929` `Me_*` / `53` 唯一**，且实证**按工具实例重复注册**；明文自定义工具 `GetProcBody` 经 TCP 返回源码 | `d2_thrift_rte_summary.json` / `d2_thrift_custom_check.json` |
| **26.10 两处实战缺陷发现** | ① `Me_debug_log` 声明在 `MERLICDefinedOperators*.hdpl` 中且 `<docu>` 为空，但调试加载报错 **`unresolved procedure call: 1: _UserOP_Me_debug_log`**（宿主未注入对应 `_UserOP_`）；② `ConvertTool.py` 将废弃 `<l>` 改为 `<c>` 时**未补 `* ` 前缀**，导致 HDevEngine 报 `invalid program line` | `d2_me_debug_log_err.log` + Creator run 4/5 + `ConvertTool.py:70` |

---

## 1. C++ 通信插件 SDK 实编：`/MT` vs `/MD` 与宿主 ABI 验证

### 1.1 官方示例 `/MT` 声明与实盘 `/MD` 产物的差异根因 `[观测事实 + 机制级推断]`

前期在 `R2.SDK` 中观测到：`examples\communication_plugins\{action-sender,event-logger,save-images}\CMakeLists.txt` 均设置：

```cmake
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>" CACHE INTERNAL "")
find_package(Communicator CONFIG REQUIRED)
```

然而实盘发布的 `pMVaction-sender.dll`、`pMVevent-logger.dll`、`pMVsave-images.dll` 却全部动态导入 `MSVCP140.dll`、`VCRUNTIME140.dll`、`VCRUNTIME140_1.dll` 与 `api-ms-win-crt-*.dll`（`/MD`）。本轮核验 `bin\x64-win64\` 目录证实随附了完整的 VC++ 运行库：

- `vcruntime140.dll`（`119,376` B）、`vcruntime140_1.dll`（`49,664` B）、`vcruntime140_threads.dll`（`38,528` B）
- `msvcp140.dll`（`573,088` B）、`msvcp140_1.dll`（`35,840` B）、`msvcp140_2.dll`（`268,184` B）、`msvcp140_atomic_wait.dll`（`50,288` B）、`msvcp140_codecvt_ids.dll`（`31,776` B）

`[机制级推断]` 外部开发者构建单一 `pMV*.dll` 时，`/MT` 可避免目标机缺少对应 VC++ Redistributable 的部署问题；而官方发行包本身已随附 VC142 运行库，统一采用 `/MD` 可显著减小 `11` 个插件 DLL 的总体积并复用宿主进程内已映射的 CRT 堆。

### 1.2 跨 CRT 边界内存隔离契约 `[观测事实]`

扫描 `include\mvtec\plugin\*.h` 确认 `communicator.dll` 对外暴露的 C ABI 通过 **`14` 个**成对的 `MV_*_Clear` 函数回收 SDK 分配的内存（覆盖 `MV_Action_Clear`、`MV_ActionInfo_Clear`、`MV_DataContainer_Clear`、`MV_DataContainerDescriptor_Clear`、`MV_Event_Clear`、`MV_PluginConfig_Clear`、`MV_Recipe_Clear`、`MV_RecipeList_Clear`、`MV_Result_Clear`、`MV_ResultList_Clear`、`MV_ResultQuery_Clear`、`MV_SystemStatus_Clear`、`MV_Tuple_Clear`、`MV_Value_Clear`）。只要插件不跨 DLL 边界 `delete`/`free` 宿主分配的原始指针，纯 C ABI 下混用 `/MT` 插件与 `/MD` 宿主在堆安全上是隔离的。

#### 图 1：C++ 通信插件双 CRT 编译与 `plugin_host` 隔离加载架构

```mermaid
flowchart LR
    SRC["rt_probe_plugin.cpp\n(零外部依赖, MVInit_V2)"] --> MT["CMake / Ninja (/MT)\npMVrt_probe_mt.dll (288,768 B)"]
    SRC --> MD["CMake / Ninja (/MD)\npMVrt_probe_md.dll (41,984 B)"]
    SDK["CommunicatorConfig.cmake\ncommunicator.lib (31 符号)"] --> MT
    SDK --> MD
    MT --> HOST["merlic_communication_plugin_host.exe\n(已映射 communicator.dll + libzmq + CRT)"]
    MD --> HOST
    HOST -->|"unix:///C:/ProgramData/.../me-dev-debug-probe"| RTE["merlic_rte.exe\n(状态机与配方存储)"]
```

### 1.3 双构建 PE 特征与 `plugin_host` 实载对比（REA `7.2.0`） `[观测事实]`

使用 `VS2019` `vcvars64.bat` ＋ `CMake` ＋ `Ninja` 离线零警告编译 `rt_probe_plugin.cpp`（不依赖 `MV_USE_FMT`，实现 `MVDetails` / `MVInfo` / `MVInit_V2` 及 `MVOpen` / `MVExpose` / `MVValidate` / `MVStart` / `MVStop` / `MVClose` + 后台轮询 `MV_GetSystemStatus` / `MV_GetRecipeList` / `MV_TryGetEvent`）。

| 对比维度 | `pMVrt_probe_mt.dll`（`/MT`） | `pMVrt_probe_md.dll`（`/MD`） | 官方 `pMVevent-logger.dll`（参考） |
| :--- | :---: | :---: | :---: |
| 文件体积 / 熵值 | `288,768` B / `6.3105` | `41,984` B / `5.7783` | `725,368` B（动态 CRT） |
| SHA-256 前缀 | `d9caa100b266c4b0...` | `8324cfe2e46018de...` | （见 `R2.SDK`） |
| 导出符号（`inspect_native_exports`） | `MVDetails`, `MVInfo`, `MVInit_V2` | `MVDetails`, `MVInfo`, `MVInit_V2` | 同左 |
| PE 导入 DLL 数（`delay=0`） | **`2`**（`communicator.dll(31)`, `KERNEL32(89)`） | **`9`**（`communicator.dll(31)`, `MSVCP140(41)`, `VCRUNTIME140(9)`, `VCRUNTIME140_1(1)`, `api-ms-win-crt-*{runtime:13,stdio:12,filesystem:2,heap:3}`, `KERNEL32(15)`） | `11 / 265`（含 `communicator.dll(105)`） |
| 编译加固（`inspect_binary_hardening`） | `dynamic_base` / `high_entropy_va` / `nx_compat` / `cfg_instrumented`（未签名） | 同左（未签名） | 已签名 |
| `plugin_host` 实载 PID | `30928`（`ev_da218ca8...`） | `33540`（`ev_be0a3679...`） | — |
| 宿主模块 / 句柄 / 线程 | `57` / `339` / `18` | `57` / `339` / `18` | — |
| 宿主 Private / WS 内存 | `17,932,288` B / `28,848,128` B | `17,915,904` B / `28,692,480` B | — |

> **关键发现**：即便挂入的是静态链接 CRT 的 `pMVrt_probe_mt.dll`，宿主 `merlic_communication_plugin_host.exe` 自身仍从 `bin\x64-win64\` 映射 `communicator.dll`、`libzmq-mt-4_3_5.dll`、`msvcp140.dll` 与 `vcruntime140{,_1}.dll`，因此 `/MT` 并未减少宿主进程加载的动态运行库种类，仅省去了插件自身的 CRT 导入表项。

### 1.4 实测宿主回调生命周期序列 `[观测事实]`

#### 图 2：`merlic_communication_plugin_host.exe` 实测插件回调时序

```mermaid
sequenceDiagram
    participant RTE as merlic_rte.exe
    participant HOST as plugin_host (rt_probe_md/mt)
    participant PLG as pMVrt_probe_*.dll

    RTE->>HOST: 启动宿主进程 (plugin_id=1 MD / id=2 MT)
    HOST->>PLG: MVDetails / MVInfo / MVInit_V2
    HOST->>PLG: MVOpen(plugin_id, poll_ms=200)
    HOST->>PLG: MVExpose -> MVValidate (第 1 轮)
    HOST->>PLG: MVExpose -> MVValidate (第 2 轮)
    HOST->>PLG: MVStart (启动 EventLoop 线程)
    PLG->>HOST: MV_GetSystemStatus (id=1: state=1 / id=2: 18ms后 state=24)
    PLG->>HOST: MV_GetRecipeList (count=1)
    HOST-->>PLG: MV_TryGetEvent #1 (type=2: eMVEvent_StateChanged)
```

- **实测备注（诚实记录）**：`MVExpose` 与 `MVValidate` 在 `MVOpen` 之后、`MVStart` 之前**连续被调用两次**（`d1_rte_plugins_excerpt.log`）。在另一组非法配置测试（`d1_invalid_validate.log`）中，手工写入 `comm_cfg\rt_probe_md.json` 的 `poll_ms=5` 未被探针代码在 `MVOpen` 读取，日志仍打印默认值 `poll_ms=200`，因此**非法配置被 `MVValidate` 拦截的负例路径本轮未实际触发**（列为 `[未知项]`）。

---

## 2. `MERLICDefinedOperators.hdpl` vs `RemoteDebugWrapper.hdpl` 逐项对比 `[观测事实]`

在**不解密 `<xb>`** 前提下，对 `examples\tool_development\procedures\MERLICDefinedOperators.hdpl`（`62,430` B，SHA-256 `498ecf5a...`）与 `tools\.internal\remote_debug\MERLICDefinedOperatorsRemoteDebugWrapper.hdpl`（`62,870` B，SHA-256 `249606f1...`）进行全量 XML 比对：

1. **过程集合与接口完全一致**：两份库均包含完全相同的 **`28`** 个 `Me_*` 过程（`SameIF=True` 达 `28/28`），且全部 `28/28` `<xb>` 加密（`halcon_version="26.05.0.1"`）。
2. **文件净增 `+440` B 的精确算术归因**：
   - 全部 `28` 段 `<xb>` Base64 密文首部均不同（`sameHead=0`），体积差范围 **`-555` B**（`Me_get_tool_member_tuple`: `1,323 → 768`）至 **`+544` B**（`Me_console_dump_obj`: `1,174 → 1,718`）；唯一长度相等者 `Me_set_toolstate_warning`（`886 == 886`）首部密文亦不同；`28` 段 `<xb>` 总差值 **`+505` B**。
   - 全部 `28` 段 `<docu>` 中仅 **`Me_set_tposition_with_screen_offset`** 存在差异（`1,679 → 1,614`，**`-65` B**）。
   - 合计 **`+505 - 65 = +440` B**，恰好等于两文件字节差 `62,870 - 62,430 = 440` B。
3. **运行期动态挂载证据**：当 `[General] HDevelopDebugServer=true` 时，**`merlic_rte.exe` 与 `merlic_creator.exe` 的 `trace` 日志均输出**：
   `Add HALCON procedure path: D:\wt\MVTec\MERLIC-26.10\tools\.internal\remote_debug\MERLICDefinedOperatorsRemoteDebugWrapper.hdpl`。

---

## 3. HDevelop 远程调试协议（TCP `:57786`）逆向与实测

> 本机未安装 `hdevelop.exe`，本轮通过 REA `7.2.0` 静态分析未加壳 `hdevenginecpp.dll`（`26,530,168` B，SHA-256 `7092d009...`）还原完整协议栈，并编写只读 Node.js Apache Thrift 客户端实连隔离 `merlic_rte.exe` 与 `merlic_creator.exe` 的 `:57786` 端口完成端到端交互验证。

### 3.1 协议栈与 `3` 大多路复用服务（`30` RPC） `[观测事实]`

从 `hdevenginecpp.dll` 文件偏移 **`0x127071f`** 及 `HenDebug*` 符号（`59` 个核心符号类/结构体）完整确认协议栈为：

- **传输层**：`TServerSocket([::], 57786)`（IPv6/IPv4 双栈监听 `::1` 与 `127.0.0.1`，实测绑在 **`[::]:57786`** 全网卡接口！）＋ **`TBufferedTransport`**（无 4B 帧长度前缀，非 TFramedTransport）
- **序列化层**：**`TBinaryProtocolT`**（严格模式头 `0x80010001` = CALL、`0x80010002` = REPLY、`0x80010003` = EXCEPTION）
- **多路复用层**：**`TMultiplexedProcessor`**（无默认处理器；发送非复用请求会收到 `Non-multiplexed client request dropped`，发送错误服务名 `HenDebugSession` 会收到 `Unknown service`）

`0x127071f` 处紧邻注册的 **`3` 个精确服务名**及其全部 **`30` 个 RPC**：

| 注册服务名 | Thrift 接口类 | RPC 数量 | 完整 RPC 列表 |
| :--- | :--- | :---: | :--- |
| **`session`** | `HenDebugSession` | **`7`** | `GetEnvironment`、`IsProtected`、`IsDebugging`、`IsJitEnabled`、`GPS`、`StartDebugSession`、`StopDebugSession` |
| **`debug`** | `HenDebugInterface` | **`20`** | `Join`、`GPS`、`GPROCS`\*、`GetProcIds`、`GetProcName`、`GetProcParams`、`GetProcBody`、`GetProcBreakpoints`、`IsProcProtected`、`IsRunning`、`GetApplicationThreads`、`DetermineActiveThread`、`GetCallStack`、`GetLastErrorInfo`、`GetVariables`、`GetVariableValue`、`SetBreakpoints`、`Run`、`Step`、`Stop` |
| **`notifications`** | `HenDebugNotifications` | **`3`** | `Join`、`GPS`、`GetNotification` |

> \* **`GPROCS` 安全边界**：静态特征显示 `GPROCS` 内部关联 `GetProcSalt`（未加密/受保护过程盐值接口）；本轮实测**严禁且从未**在已鉴权会话中调用或转储 `GPROCS` 返回值。早期未调用 `debug:Join` 时发送 `GPROCS` 仅收到 `HenDebugException(eErrorSessionInvalid, "Session invalid or lost to other client.", source="CheckSessionId")`（`d2_thrift_sid_test.json`）。

#### 图 3：`:57786` `HenDebugServer` 多路复用握手与源码查询时序图

```mermaid
sequenceDiagram
    participant C as Node.js Thrift 客户端
    participant S as session (HenDebugSession)
    participant D as debug (HenDebugInterface)
    participant N as notifications (HenDebugNotifications)

    C->>S: session:GetEnvironment()
    S-->>C: {is_64_bit:true, is_xl:false, ver:26.5.0, min_rev:0, exe:""}
    C->>S: session:IsProtected() / IsJitEnabled()
    S-->>C: false / false
    C->>S: session:StartDebugSession(password="", session_id="REAPROBE")
    S-->>C: true (IsDebugging 置位 true)
    C->>D: debug:Join(password="", session_id="REAPROBE")
    D-->>C: {} (绑定会话上下文)
    C->>N: notifications:Join(password="", session_id="REAPROBE")
    N-->>C: {} (订阅异步调试事件)
    C->>D: debug:GetProcIds()
    D-->>C: 过程ID列表 (RTE=218 / Creator=3,668->3,690)
    C->>D: debug:IsProcProtected(id) / GetProcParams(id)
    D-->>C: 自定义工具=false / Me_* 包装=true
    C->>D: debug:GetProcBody("Probe_Callbacks")
    D-->>C: 1,844 B 明文过程源码
    C->>S: session:StopDebugSession(session_id="REAPROBE")
    S-->>C: {} (IsDebugging 复位 false)
```

### 3.2 `merlic_rte.exe` vs `merlic_creator.exe` 实测对照 `[观测事实]`

| 观测指标 | `merlic_rte.exe`（无 GUI） | `merlic_creator.exe`（仅 `Check_Wafer`） | `merlic_creator.exe`（`Check_Wafer` + `Probe_Callbacks`） |
| :--- | :---: | :---: | :---: |
| 监听地址与端口 | `[::]:57786` | `[::]:57786` | `[::]:57786` |
| `HenDebugEnvironment` | `64-bit, 26.5.0, xl=false` | `64-bit, 26.5.0, xl=false` | `64-bit, 26.5.0, xl=false` |
| `IsProtected` / `IsJitEnabled` / `IsRunning` | `false / false / true` | `false / false / true` | `false / false / true` |
| `totalProcIds` 总过程数 | **`218`** | **`3,668`** | **`3,690`**（**`+22`**） |
| `Me_*` 实例总数 / 唯一名数 | **`107`** / **`30`** | **`1,910`** / **`52`** | **`1,929`** / **`53`**（**`+19` / `+1`**） |
| `Me_console_log` 是否已注册 | 否 | 否 | **是**（`protected: true`） |
| `Me_debug_log` 是否已注册 | 否 | 否 | **否**（缺 `_UserOP_Me_debug_log`） |
| 明文自定义过程 `GetProcBody` | `[]`（无自定义工具） | `Check_Wafer`（`1,680` B）、`Check_Wafer_Info`（`935` B） | 另增 `Probe_Callbacks`（`1,844` B）、`Probe_Callbacks_Info`（`205` B） |

- **重要架构发现**：`Me_*` 在 RTE（`107` 实例 / `30` 唯一）与 Creator（`1,929` 实例 / `53` 唯一）中均呈现 **远大于 `28` 的实例数与大于 `28` 的唯一名数**，证实 HDevEngine 为每个工具上下文独立加载/注册了含 `MERLICHelper.hdpl` 等来源在内的 `Me_*` 过程副本。
- **端口硬编码辟谣**：静态扫描发现 `hdevenginecpp.dll` 偏移 `1,094,618` 处出现的 `57786` 小端字节（`b2 e1`）实为 `call rel32` 指令（`e8 b2 e1 f6 ff`）中的巧合位移；默认端口 `57786` 由 MERLIC 宿主配置层（`MERLIC5.ini`）传入。
- **安全提醒 `[观测事实]`**：开启 `HDevelopDebugServer=true` 后，**无 GUI 的 `merlic_rte.exe` 也会绑定 `[::]:57786`（所有 IPv6/IPv4 网卡）且默认 `IsProtected=false`（接受空密码 `""`）**，任何能访问该端口的客户端均可读取未受保护自定义工具的明文源码并接管调试会话；生产环境应保持 `HDevelopDebugServer=false` 或配合防火墙限制回环。

---

## 4. 自定义工具实机挂载、`Me_*` 回调验证与 `ConvertTool.py` 干跑

### 4.1 加载链路与本轮捕获的两处真实缺陷 `[观测事实]`

#### 图 4：自定义工具加载、`_UserOP_Me_*` 绑定与 `ConvertTool.py` 缺陷流程

```mermaid
flowchart TD
    HDPL["自定义工具 .hdpl\nCheck_Wafer / Probe_Callbacks"] --> XML["XML 语法解析\n(注意: value_list / comment 语法)"]
    XML --> ERR1{"含 <c> 无 '* ' 前缀?"}
    ERR1 -- "是 (ConvertTool.py 缺陷!)" --> FAIL1["HDevEngineException:\ninvalid program line"]
    ERR1 -- "否" --> LOAD["解析 Me_* 引用\n至 RemoteDebugWrapper.hdpl"]
    LOAD --> ERR2{"调用了 Me_debug_log?"}
    ERR2 -- "是 (26.10 缺陷!)" --> FAIL2["unresolved procedure call:\n1: _UserOP_Me_debug_log"]
    ERR2 -- "否" --> OK["挂载至 Tool Library\n[Processing -> Checking]"]
    MIG["ConvertTool.py 迁移旧工具"] --> BUG["<l> -> <c> 未补 '* '\n且日志拼写 encryted"]
    BUG -.-> ERR1
```

1. **修正早期误判**：`Probe_Callbacks.hdpl` 首轮报错 `The mandatory procedure "Execute" is missing.` **并非**因工具名 `Me_` 前缀限制，而是手写探针 XML 时 `<value_list>` 误闭合为 `</type_list>` 导致 XML 解析失败（`Probe_Callbacks` 修正 XML 后再无此错）。
2. **`Me_debug_log` 未注入 `_UserOP_Me_debug_log` 缺陷**：即使 `MERLICDefinedOperators.hdpl` 与 `RemoteDebugWrapper.hdpl` 仍声明 `Me_debug_log`（但 `<docu>` 缺乏 `<abstract>`/`<short>`/`<chapters>`），Creator run 3 实测报：
   `HDevEngineException: Error(s) in procedure 'Me_debug_log': there is an unresolved procedure call: 1: _UserOP_Me_debug_log`。
   该错误意外揭示了 `RemoteDebugWrapper.hdpl` 内部调用宿主 C++ 操作符的统一命名约定：**`_UserOP_Me_*`**。对比之下，此前未出现在官方工具集合中的 **`Me_console_log`** 注释掉 `Me_debug_log` 后成功注册并通过加载！
3. **`ConvertTool.py` 干跑与 HDevEngine 解析缺陷**：使用 `C:\ProgramData\anaconda3\python.exe` 对沙箱内合成的 MERLIC 4 `.hdpl` 与加密 `.mvtool` 副本运行 `ConvertTool.py -p`：
   - 正确输出 `INFO: Can not convert encryted file ...\Enc_Sample.mvtool`（原文拼写 `encryted`）并跳过加密过程；
   - 成功生成 `backup_26_12_30T12-00-29\Legacy_Demo_Tool.hdpl`，将 `Legacy_Demo_Tool.hdpl` 由 `1,321` B 缩减至 `1,173` B，剥离了 `_Info` 中的 `ToolHandle` 与 `Me_add_roi_support_circle` 首参；
   - **但**源码第 `70` 行仅执行 `line.tag = "c"` 而**未在文本前补 `* `**（输出 `<c>Me_set_drawing_linestyle (ToolHandle, 'solid')</c>`）。本轮 `Probe_Callbacks.hdpl` 实测证明：`<c>Me_debug_log (...)`（无 `* `）会直接触发 Creator `HDevEngineException: invalid program line: 19`，补齐 `* `（`<c>* Me_debug_log (...)`）后立即通过加载！

### 4.2 Creator 实机挂载与 `Me_*` 回调可视化核验 `[观测事实]`

#### 图 5：`Probe_Callbacks` 实机挂载并执行 `Me_*` 宿主回调（`1464×901`）

![Probe_Callbacks 实机挂载与 Me_* 回调执行](./images/dev_probe_callbacks_live.png)

如图 5 所示（已裁去顶部窗口标题栏与边框，无本地路径泄露；`merlic_creator.exe` PID `36516`，REA `sample_windows_process` `ev_77a52feca38f...`：`215` 模块 / `193` 线程 / `1,969` 句柄）：

- 左侧 `Tool Library → Processing → Checking` 同时挂载自定义工具 `Check_Wafer` 与 `Probe_Callbacks`（均带扳手图标）；
- 顶部连接器 `Mode='DisableGain'` 触发 **`Me_set_parameter_disabled(ToolHandle, 'Gain', 1)`**，`Gain=50` 控件即时灰显禁用；
- 图像叠层呈绿色触发 **`Me_set_drawing(1)`** + **`Me_set_drawing_color('green')`**；
- 左上角文本标签 `PROBE count=3` 与向右偏移 `24 px` 的 `CTX=Running / Choice='Alpha'` 实证 **`Me_set_tposition`** + **`Me_set_tposition_with_screen_offset(row_offset=0, col_offset=24)`** + **`Me_write_string`**（注：该算子在屏幕坐标系中 `col_offset` 横向右移导致两框轻微重叠）；
- 底部 `CallCount` 随点击 `Run Once` 由 **`2 → 3`**（实证 **`Me_get/set_tool_member_tuple`** 跨帧持久化）、`ExecContext` 由 **`Unknown → Running`**（实证 **`Me_get_tool_execution_context`**）、`TrainActive=-1`（**`Me_get_training_active`**）、`Tool State=[0; Ok]`（**`Me_set_toolstate_ok`**），单帧耗时 `0.73 ms`。

#### 图 6：`Check_Wafer` 实机 QuickInfo HTML 渲染与 `rejected` 着色（`1464×901`）

![Check_Wafer 实机挂载与 QuickInfo HTML 渲染](./images/dev_check_wafer_quickinfo.png)

如图 6 所示，`Check_Wafer.hdpl` 及随附 `Check_Wafer_Docu\en-us\Check_Wafer.html` 挂载后即时渲染右侧 QuickInfo（`Check Hazelnut Wafers`），`FinalRegion` 依条件 `AreaHoles=6380 > 300` / `Rectangularity=0.47436265 < 0.92` 被 `Me_set_drawing_color('rejected')` 染为橙红色并输出 `IsOkay=0`（`2.05 ms`）。

---

## 5. 诚实边界与未闭环项

| 分类 | 内容 |
| :--- | :--- |
| **`[观测事实]`** | 双构建 `pMVrt_probe_{mt,md}.dll` 完整 PE 分析与 `plugin_host` 加载、`:57786` Thrift `3` 服务 `30` RPC 实连（RTE + Creator）、`28` 个 `Me_*` HDPL 字节差、`Me_debug_log` 缺少 `_UserOP_Me_debug_log`、`ConvertTool.py` 干跑与无 `* ` 注释缺陷、双自定义工具 Creator UI 与 `Me_*` 回调实测（`2` 张独立正文图）。 |
| **`[机制级推断]`** | 官方 `pMV*.dll` 选择 `/MD` 系因安装包已随附 VC142 运行库以减少总体积；`RemoteDebugWrapper.hdpl` 内部通过 `_UserOP_Me_*` 桥接宿主注册操作符。 |
| **`[未知项]`** | ① 本机无 `hdevelop.exe`，未执行官方 HDevelop IDE GUI 断点单步附着与 `notifications:GetNotification` 完整异步事件流实测；② `Me_console_log` / `Me_console_warn` 在当前 `MERLIC5.ini` 日志文件中未见落盘行（Creator 退出前后日志均停留在 `26,325` B），推测输出至单独控制台通道或需特定日志阈值/订阅器；③ 未验证 `MVValidate` 负例拦截（因探针 `MVOpen` 未读取手工 JSON 的 `poll_ms`）；④ 未解密任何 `<xb>` 过程体，亦未调用 `GPROCS`。 |
