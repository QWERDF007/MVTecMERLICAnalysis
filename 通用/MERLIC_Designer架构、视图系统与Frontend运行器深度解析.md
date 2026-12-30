# MERLIC Designer 架构、视图系统与 Frontend 运行器深度解析（`G3.1`）

> **专题编号**：`G3.1`（阶段 7）｜**分析基线**：`merlic_creator.exe`（进程内 Designer `F9`）、`merlic_frontend.exe`（`55,284,600` B）、`37` 份示例 `<RuntimeGUI>` XML  
> **关联文档**：[Frontend小组件体系与24个MVWidget资源深度解析.md](./Frontend小组件体系与24个MVWidget资源深度解析.md)（`G3.2`）｜[用户管理与SQLite插件架构深度解析.md](./用户管理与SQLite插件架构深度解析.md)（`G3.3`）｜[Frontend多语言翻译流水线与QM工具链深度解析.md](./Frontend多语言翻译流水线与QM工具链深度解析.md)（`G3.4`）

---

## 1. 宿主双形态：`merlic_creator.exe`（进程内 Designer）vs `merlic_frontend.exe`（独立运行器） `[观测事实]`

| 维度 | `merlic_creator.exe`（含 Designer） | `merlic_frontend.exe`（独立运行器） |
| :--- | :--- | :--- |
| 体积 / SHA-256 前缀 | `79,586,168` B / `fa753a1ef77bd314...` | `55,284,600` B / `d5daff7f845d7ebd...` |
| **加壳 / 伴生 `.wibu.exe`** | 熵 `7.9197`（AxProtector，有 `.wibu.exe`） | 熵 **`6.8801`（未加壳，无 `.wibu.exe`！）**（`ev_ca38e929...` / parent `ev_f5120389...`） |
| **导出 QML 注册函数** | **`3` 项**：`qml_register_types_MERLIC_ApplicationDialog`、`qml_register_types_MERLIC_Dialog`、`qml_register_types_MERLIC_Qml`（另含 `947` `cereal` 等） | **仅 `2` 项**：`?qml_register_types_MERLIC_Dialog@@YAXXZ`、`?qml_register_types_MERLIC_Qml@@YAXXZ`（`ev_1ff64c43...`；无 `ApplicationDialog`） |
| **导入表规模与关键差异** | `57` DLL / `4,582` 导入（含 `Qt6WebEngine*`、`halcon*`、`libzmq`） | **`27` DLL / `1,608` 导入**（`imphash`: `50c55234e02b3574782d5338651b298e`，`ev_2e0a26b2...`）：`Qt6Core/Gui/Widgets/Quick/QuickWidgets/Qml/Xml/Multimedia`、`WS2_32` (33)、`libssl-3-x64` (29, 含 `SSL_CTX_set_verify`)、`libcrypto-3-x64` (18)；**零 `WebEngine`、零 `libzmq`、零 `halcon*`！** |
| **TLS 回调与安全加固** | 4 条 TLS 回调位于 `__wibu05` | 1 条 TLS 回调位于 **`.text`** (`0x14025290c`, `ev_419534c0...`)；`dynamic_base`/`high_entropy_va`/`nx_compat`/`authenticode_present`/`debug_record_present` 启用；`DllCharacteristics.guard_cf` 位清零但 `LoadConfig.GuardFlags` 置 `IMAGE_GUARD_CF_INSTRUMENTED`（`ev_8c86010a...`） |
| **SPDX SBOM 依赖栈** | `23` 包（含 `cppzmq`、`opentelemetry-cpp`、`QuaZip`、`WIBU`、`libcurl`） | **`7` 包**：`boost@1.91.0`、`fmt@12.2.0`、`rapidjson`、`cereal@1.3.2`、`nlohmann_json@3.12.0`、**`thrift@0.25.0`**（不含 `WIBU`/`cppzmq`/`sqlpp11`） |

> **关键发现**：`merlic_frontend.exe` 同时链接 `Qt6WidgetsMVTec.dll`（334 符号，含 `QProxyStyle`）与 `Qt6QuickWidgetsMVTec.dll`（31 符号，含 `QQuickWidget`）及 `QQuickPaintedItem`，并通过 `WS2_32` + `OpenSSL` + `thrift` / `cereal` 作为瘦客户端连接 Creator 或 RTE 的 Frontend Server（`ws[s]://<HOST>[:<PORT>]/instances/<NAME>`、`unix:///.../me-<NAME>`，旧版 `tcp://` 仅兼容 `<=26.03`）。本轮补采 `inspect_pe_resources`（`ev_59ee01d3...`）实测其 `.rsrc` 含 `43` 项资源（`38` `RT_ICON`、`3` `RT_GROUP_ICON`、`1` `RT_VERSION` `684` B、`1` `RT_MANIFEST` `1,222` B），**无自定义 QML 资源项**（QML 资源应编入程序二进制数据段 `[机制级推断]`）。

#### 图 ①：Creator 进程内 Designer 与独立 `merlic_frontend.exe` 双宿主架构

```mermaid
flowchart LR
    subgraph CRE["merlic_creator.exe (AxProtector / F9)"]
        DES["CMainWindow (Designer)\nCToolBox + CPropertyWidget + CEditableTabWidget"]
        SRV["Frontend Server\n(MeZMQ / WS / UDS)"]
    end
    MVAPP["app.mvapp\n(<RuntimeGUI> 132 属性键)"]
    W24["24 .mvwidget + SharedComponents.rcc"]
    FE["merlic_frontend.exe (未加壳 / 零 WebEngine)\nQQuickWidget + OpenSSL + Thrift"]

    W24 --> DES
    W24 --> FE
    DES -->|"保存"| MVAPP
    FE <-->|"ws[s]:// 或 unix://"| SRV
    MVAPP -.-> SRV
```

#### 图 ②：Designer 设计期保存与 Frontend 运行期交互时序

```mermaid
sequenceDiagram
    participant D as 开发者 (F9 Designer)
    participant C as merlic_creator.exe / rte
    participant F as merlic_frontend.exe

    D->>C: 拖拽小组件并绑定 Tool / Parameter
    D->>C: 保存至 app.mvapp (<RuntimeGUI>)
    F->>C: 连接 ws[s]://<host>/instances/<name> 或 unix://
    C-->>F: 下发视图定义 + 参数初始值
    loop 运行期 CycleTime=50ms
        C-->>F: 推送状态 / 结果 / 视频帧 (QtMultimedia)
        F->>C: 可选 acquireWriteLock / 触发参数变更
    end
```

---

## 2. 进程内 Designer 工作区、视图系统与实机 UIA 实证 `[观测事实]`

按 `F9` 在 `merlic_creator.exe` 内部拉起 **`MVTec MERLIC Designer`**（同进程独立顶层窗口，类名 `Qt6112QtForMVTecQWindowIcon` → 内部主窗口类 **`CMainWindow`**）：

| UI 区域 | 实测 Qt / QML 类名与结构（UIA 实证） | 与 Creator 主界面的关键差异 |
| :--- | :--- | :--- |
| **菜单栏** | `QMenuBar`：`文件 (F)`、`编辑 (E)`、`本地化 (L)`、`用户管理 (U)`、`帮助 (H)` | 多出 `本地化`、`用户管理`；无 `运行` / `窗口` |
| **工具栏** | `保存 (S)`、`撤销`、`重做`、`显示网格 (S)`、`网格对齐 (N)`、`剪切`、`复制`、`粘贴`、`启动 Frontend` | **具备完整撤销/重做（`Ctrl+Z`/`Ctrl+Y`）**与剪切板/网格对齐快捷键（`Ctrl+Alt+L/R/H/T/B/V`），与 Creator 流程图无撤销栈形成鲜明对照 |
| **小组件库** | `Gui::DockWidget`（`小组件库`）→ **`CToolBox`**（`系统`、`数据可视化`、`交互`、`视图选择`、`样式` 5 组，共 `21` 个可见控件） | 2 个 `RuntimeOnly` 控件（`MERLICLogin`/`MERLICChangePassword`）不出现在库中 |
| **属性面板** | `Gui::DockWidget`（`工作区 属性`）→ **`CPropertyWidget`**（`名称`/`值` 两列表格，含 `样式` 与 `数据` 分组） | 支持工具名/参数名实时搜索（`<无工具>`/`<无参数>`） |
| **多视图画布** | **`CEditableTabWidget`** → `QStackedWidget` → `QTabBar` + `+` 按钮 → `QScrollArea` → **`CQuickView`**（托管 QML 控件如 `MERLICRuntimeButton_QMLTYPE_462`） | 每个视图独立尺寸/背景图/偏移/权限；可被 `MERLICTabView` 嵌入主视图或被 `MERLICDialogButton` 以模态/非模态对话框弹出 |

### 实机双样本对照
1. **`demonstrate_evaluate_expression.mvapp`**（PID `30028`，Designer `hwnd=9374434`，`94` UIA 节点，`p7_1_dee_designer.png` / `p7_1_dee_tab2.png`）：
   - 视图标签：`主菜单`（XML 为 `Me_tr{"context":"CMainWindow","text":"Main"}` 被误译为`主菜单`！）/`Fuses Counts`/`Arithmetic`/`+`；
   - 主视图（`800×650`, `backgroundImageY=50`, `merlic_800x600-b.png`）内嵌 `MERLICTabView`（设计态占位文本 `"tabView1"`）；切至 `Fuses Counts`（`796×406`）可见蓝色 `imageDisplay1`、`MERLICTable`（`Red/Blue/Yellow` × `Number/Parity`）及中文工具名后缀（`评估表达式`）。

#### 图 1：`demonstrate_evaluate_expression.mvapp` Designer 主视图（实证 `Main` 误译为 `主菜单`）

![demonstrate_evaluate_expression Designer 主视图实景](./images/p7_1_dee_designer.png)

2. **`measure_distance_to_center_led.mvapp`**（PID `29748`，Designer `hwnd=4262440`，`92` UIA 节点，`p7_2_led_designer.png`）：
   - 视图标签：`Main`（无 `Me_tr{}` 封装，保持英文）/`Thresholds`/`Info`/`+`；
   - 主视图（`800×600`, `#D3D3D3`）展示 `MERLICDialogButton` ×2（`Info` 与 `Modify Thresholds`）、`MERLICSemaphore`（`Good`）及 `MERLICText`。

#### 图 2：`measure_distance_to_center_led.mvapp` Designer 主视图（英文 `Main` 标签与对话框按钮）

![measure_distance_to_center_led Designer 主视图实景](./images/p7_2_led_designer.png)

---

## 3. `.mvapp` `<RuntimeGUI>` XML Schema 实测 `[观测事实]`

扫描全部 `37` 份官方示例 `<RuntimeGUI>` 段落：
- **顶层子节**：`<userManagement enable="..."/>`、`<frontendProperties>`（`frontendTitle`、`showMenuBar`）、`<views>`（含 `<view id="..." name="..." tab_index="...">` 与 `width`/`height`/`color`/`backgroundImageSource`/`backgroundImageX`/`backgroundImageY`）、`<translations/>`、`<supportedLanguages>`（`<language id="en_US"/>`）、`<items>`（`<item id="..." merlic_designtime_name="MERLICDragable*" merlic_runtime_name="MERLIC*">`）。
- **`132` 个唯一 `<property name="...">` 键全集分类**：
  - 几何/层级：`x`, `y`, `z`, `width`, `height`, `position`, `layoutVertical`
  - 绑定/权限：`connectedTool`, `connectedParameter`, `connectedImageOutput`, `paramInfo1`, `accessRights`, `edit`, `readOnly`, `releaseAction`, `setViewId`, `startView`, `viewIndex`, `modal`
  - 文本/字体：`text`, `title`, `caption`, `processingCaption`, `trainingCaption`, `applyTrainingButtonText`, `runningText`, `stoppedText`, `textGood`, `textBad`, `textOn`, `textOff`, `name`, `fontFamily`, `fontSize`, `fontWeight`, `fontColor*`, `alignment`, `hAlignment`, `vAlignment`, `wrapLines`, `decimalPlaces`, `valuesstring_FromDesigner_{Raw,Translated}`
  - 外观/图表/表格/选项卡：`color*`, `backgroundColor*`, `backgroundImage{Source,X,Y}`, `background{Running,Stopped}`, `border{Color*,Width}`, `foregroundColor`, `gridColor`, `handleColor`, `highlightColorActive`, `imageSource`, `isCircle`, `penWidth`, `radius`, `cell{FrameColor,FrameWidth,Height,Spacing,Width}`, `rowCount`, `columnCount`, `hideTopLeftCell`, `scrollBarsVisible`, `thumbnail{Height,Width}`, `buttonWidth`, `runOnceVisible`, `tab{BorderColor*,Color*,Height,List,MinWidth,Overlap,Radius,TextColor*}`, `axis{Label*,Ticks*}`, `show{TargetRange,VerticalTickLines,YTicks}`, `targetRange{Color,Max,MaxLabel,Min,MinLabel}`, `xAxis{Label,Ticks,TicksStep}`, `yAxisLabel`, `{yMin,yMax}Range`, `parameterWidgets{DisabledFontColor,FontColor,FontFamily,FontSize}`。

---

## 4. `[Frontend]` 与 `[Server]` INI 配置要点 `[观测事实]`

| INI 段 | 键 | 默认值 | 说明 |
| :--- | :--- | :---: | :--- |
| `[General]` | `StartServer` | `true` | 设 `false` 可禁用 Frontend Server（使 `[Server]` 全段失效） |
| `[Frontend]` | `CycleTime` / `ReconnectInterval` | `50 ms` / `25 s` | 数据轮询间隔与断线重连间隔（`0` = 尽快重连） |
| `[Frontend]` | `GuiLanguage` / `Url` | — | 默认语言（独立于 `.mvapp`）与直连实例 URL（`--url` 命令行优先） |
| `[Server]` | `MaxConnections` / `WriteLockTimeout` / `AnonymizeFrontendLog` | `10` / `10000 ms` / `false` | 最大并发 Frontend 数、空闲写锁超时与日志用户名匿名化 |

---

## 5. 运行态实测补充与诚实边界

- **`[观测事实]`（运行态实测，详见 [运行态协议实测文档](./运行态协议实测_REST_ZMQ_UDS_双SQLite与OTLP观测全解析.md) `§4.1`）**：已启动独立 `merlic_frontend.exe`（PID `35932`, `ev_98461dd0...` / `observe_native_ui` `ev_00d076fd...`）经 `merlic_directory_agent.exe` 的 `ws://127.0.0.1:18080/instances/rt-ipc-probe/fe/svr` 代理连接隔离 `merlic_rte.exe`；实证具名线程 **`MerlicClientWorkerThread`**、`Thrift 0.25.0` 协议类（`TBinaryProtocolT` + `TBufferedTransport` + `TMultiplexedProtocol` + `MerlicProvider_{acquireWriteLock,releaseWriteLock,releaseWriteLockAndSave}_pargs`）、`Ready → Preoperational → FrontendAccess` 双跳写锁切换，以及 `Queried runtime data.` / `Queried ROI data.` **`46.5–52.0 ms`** 交替轮询节拍（对应 `CycleTime=50 ms`）。
- `[未知项]` 本轮未执行提权抓包（`PktMon.exe`），故 WebSocket 内 `Thrift` 二进制帧载荷字节流未逐帧解包。
- `[未知项]` Designer 内 `CPropertyWidget` 对未在 37 份示例中出现的 `MERLICRadioButtonGroup` / `MERLICLanguageComboBox` 等属性键可能还包含额外 `<property name="...">` 键名。
