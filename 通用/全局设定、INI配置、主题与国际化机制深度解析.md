# MERLIC 全局设定、`MERLIC5.ini`、主题样式与国际化机制深度解析

> **覆盖范围**：对应总控清单 **`G1.6`**（全局设定对话框、`MERLIC5.ini` 分层覆盖模型、`QProxyStyle` 主题注入、`QTranslator` + `.qm` 资产与 `Qt6Core5CompatMVTec.dll::QTextCodec` 遗留编码桥接）。  
> **协同说明**：主窗口外壳、菜单栏与工具库检索见 [Creator主框架、撤销重做、快捷键与工具库机制深度解析.md](./Creator主框架、撤销重做、快捷键与工具库机制深度解析.md)；日志轮转与 OpenTelemetry 详见 [消息系统、错误处理与日志轮转机制深度解析.md](./消息系统、错误处理与日志轮转机制深度解析.md)；扩展图像存储与配方详见 [MVApp参数结果、配方与扩展图像存储深度解析.md](./MVApp参数结果、配方与扩展图像存储深度解析.md)。

---

## 0. 分析基线与实证来源

| 证据类别 | 采集来源 / REA Evidence ID | 核心实证结论 |
| :--- | :--- | :--- |
| **REA PE 导入对照** | `merlic_creator.exe` (`ev_edecf7c2...`)<br>`merlic_rte.exe` (`ev_c66c0f05...`)<br>`Qt6Core5CompatMVTec.dll` (`ev_377da304...`, 394 导出) | `creator` 完整覆盖 **`QProxyStyle` 29 项虚函数**；`creator` 与 `rte` **均导入** `QTranslator`、`QLocale` 及 `Qt6Core5CompatMVTec.dll::QTextCodec`（4 方法）；`creator` 另导入 `QSettings` |
| **配置实样剖析** | `D:\wt\MVTec\MERLIC-26.10\default.ini` (`29` B)<br>`examples\containers\{observability,rte}\data\MERLIC5.ini`<br>`%APPDATA%\MVTec\MERLIC5.ini`（仅结构/非敏感键） | 观测到 `IniVersion=4`、11 个手册文档化节 + **2 个未写入 `ini_file.html` 的 26.10 实机/容器节**：**`[Privacy]`** 与 **`[OpenTelemetry]`** |
| **`.qm` 翻译资产** | `tools\tools_*.qm` (4) + `widgets\MERLICWidgets\widgets_complete_*.qm` (4) | 全部 8 个文件均为标准 Qt `.qm` 二进制（魔数 `3C B8 64 18 CA EF 9C 95 CD 21 1C BF 60 A1 BD DD`），覆盖 `de_DE`/`en_US`/`ja_JP`/`zh_CN` |
| **实机 UIA + 截图** | `View::PreferencesDlg` 全部 4 个标签页（`04_preferences.png`、`09a_pref_colors.png`、`09b_pref_customtools.png`、`09c_pref_pi.png`） | 底层为 **`QQuickWidget`**（`PreferencesDlg_QMLTYPE_728`）；含 `一般`/`颜色`/`自定义工具`/`流程集成` 4 页，无 `QKeySequenceEdit` 快捷键页 |
| **官方手册** | `Auxiliary_information\ini_file.html`、`Creator\User_interface_creator\merlic_preferences.html` | 配置优先级、版本文件名演化（`MERLIC.ini` → `MERLIC4.ini` → `MERLIC5.ini`）与全节默认值 |

---

## 1. `MERLIC5.ini` 分层覆盖架构与全节矩阵

```mermaid
flowchart LR
    DEF["安装目录 default.ini<br/>(仅 [General] GuiLanguage=en_US)"]
    HOME["默认用户配置<br/>Win: %APPDATA%/MVTec/MERLIC5.ini<br/>Linux: ~/.config/MVTec/MERLIC5.ini"]
    CUSTOM["自定义 --ini &lt;FILE&gt;<br/>(用于多实例隔离)"]
    CLI["命令行覆盖参数<br/>(--url / --fullscreen 等)"]
    APP["merlic_creator / merlic_rte<br/>merlic_frontend / merlic_rte_setup"]

    HOME --> APP
    CUSTOM -. "覆盖默认 INI" .-> APP
    CLI -. "最高优先级覆盖" .-> APP
    DEF -. "安装默认语言基线" .-> HOME
```

- **版本与编码约定 `[观测事实]`**：`≥ 5.0`（含 `26.03`、`26.10`）统一使用 `MERLIC5.ini`（**`IniVersion=4`**），`4.4–4.8` 为 `MERLIC4.ini`，`< 4.4` 为 `MERLIC.ini`；全平台强制 **UTF-8**，`#` 开头为注释行，路径同时接受 `/` 与 `\`。
- **配置优先级 `[观测事实]`**：**命令行选项 > `--ini <FILE>` 指定文件 > 默认 `MERLIC5.ini`**（若目标文件不存在则自动创建）。

### 1.1 全部 13 个观察到的 INI 节全景 `[观测事实]`

| 节名 | 来源 | 核心键与默认值摘要 | 关联模块 |
| :--- | :---: | :--- | :--- |
| **`[General]`** | 手册 + 实机 | `IniVersion=4`、`GuiLanguage`、`HalconDisableCudnnOptimization=true`、`HDevelopDebugServer=false`、`HDevelopDebugPort=57786`、`LineWidth=2`、`OpenUpdateDialog=true`、`ShowStartupDialog=true`、`StartServer=true`、`VisualizeSkippedTools`、`ToolPath`、`ProceduresPath`、`MainWindowGeometry/State/Maximized`、`DockWidgetCollapsed*`（实机）、`ToolFlowViewScaleFactor`（实机）、`StartupDialogState` | Creator / RTE / 阶段 1 `G1.2` / 阶段 2 `G2.1` |
| **`[colors]`** | 手册 + 截图 | `accepted`、`easy_touch`、`fail`、`ok`、`region_input`、`rejected`、`roi_active`、`roi_inactive`、`warning`（**9 键**，支持十六进制或 HTML 色名） | EasyTouch / ROI 渲染 |
| **`[Communicator]`** | 手册 | `CommandTimeout=5000`、`ConfigDir`、`PluginDir` | RTE 通讯插件 |
| **`[Designer]`** | 手册 + 实机 | `GridColor=#ffff00`、`GridSize=20`、`ShowGrid=true`、`SnapToGrid=true`、`WindowGeometry/State`（实机） | 内嵌 Designer（`G3.1`） |
| **`[Frontend]`** | 手册 + 实机 | `CycleTime=50`、`GuiLanguage`、`ReconnectInterval=25`、`Url`（`ws[s]://` 或 `unix:///`；旧版 `tcp://` 与 `Host`/`Port` 弃用中）、`AlwaysShowROIHandles=false`、`ROIHandleSize_mm=4`、`HideWindowTitleBar=false`、`HideMVTecMerlicInFrontendWindow=false`、`IconFile`、`StartInFullscreen=false`、`TmpPath`、`WindowGeometry` | Frontend 进程 |
| **`[Logging]`** | 手册 + 容器 | `LogFilePath=%LOCALAPPDATA%\MVTec\MERLIC\`、`LogFileSizeInBytes=10485760`（最小 `1048576`）、`LogFilesCount=10`、`Threshold=info`（`none`/`critical`/`error`/`warning`/`info`/`trace`） | `G2.3` 日志系统 |
| **`[ProcessIntegration]`** | 手册 + 容器 | `DefaultRecipe`、`InstanceName`、`LocalImageStorePath`、`LocalImageStoreSize=100`、`ResultBufferSize=10`、`RTEStartupISMConfiguration`、`UseLocalImageStore=false`、`Device<n>`、`DeviceSettingsMetadata<n>`、`Recipe<n>` | `G2.2` 配方与存储 |
| **`[RecentlyWorkedOn]`** | 手册 + 实机 | `1\item` … `10\item`（最近 10 个 `.mvapp`） | 阶段 1 `G1.4` 启动对话框 |
| **`[RTESetup]`** | 手册 + 实机 | `Url`、`WindowGeometry`、`WindowMaximized` | RTE Setup |
| **`[Server]`** | 手册 | `AnonymizeFrontendLog=false`、`MaxConnections=10`、`WriteLockTimeout=10000`（旧版 `TcpHost`/`TcpPortMin=9090`/`TcpPortMax=9099`） | `G2.4` Server |
| **`[UserManagement]`** | 手册 | `SplitterPosition=280`、`Window=Rect(100 100 1024 768)` | `G3.3` 用户管理 |
| **`[Privacy]`** ★ | **仅实机 INI** | `AcceptedPrivacyPolicyVersion`（未收录于 `ini_file.html`） | 隐私条款确认 |
| **`[OpenTelemetry]`** ★ | **仅容器样例** | `OtlpHttpEndpoint=127.0.0.1:4318`（未收录于 `ini_file.html`） | `G2.3` 26.10 可观测性 |

> [!WARNING]
> **官方中文手册笔误勘误 `[观测事实]`**：`ini_file.html` 在 `[General] GuiLanguage` 说明表中误将英语语言码写作 **`zh_CN: 英语`**（紧接 `de_DE: 德语` 之后、`ja_JP: 日语` 之前）；经 `default.ini`（`GuiLanguage=en_US`）、`observability\data\MERLIC5.ini` 与 `tools_en_US.qm` 交叉实证，实际英语代码为 **`en_US`**。

---

## 2. `View::PreferencesDlg` 实机 UIA 与 4 标签页核验 `[观测事实]`

通过对实机 `View::PreferencesDlg`（`845×689`，基于 `QQuickWidget` -> `PreferencesDlg_QMLTYPE_728`）全部 4 个标签页抓图确认：

1. **`一般`（`04_preferences.png`）**：用户界面（`语言`、`线宽度` `0..10` 默认 `2`）、通知（`有新更新时显示对话框` 默认勾选）、显示选项（`突出显示未执行的工具` 默认未勾选）、深度学习选项（`禁用模型优化` 默认勾选）、日志选项（`最小日志等级`=`信息`、`日志文件路径`、`最大数量` `1..75` 默认 `10`、`最大大小` 默认 `10 MiB`）。
2. **`颜色`（`09a_pref_colors.png`）**：展示 **9 条**半透明/不透明双色预览条（对应 `[colors]` 全 9 键，右侧带铅笔编辑与重置按钮）。中文标签实测细节：`选取`（`accepted`）、`easyTouch`、`失败`（`fail`）、`确定`（`ok`）、`区域输入`（`region_input`）、`拒绝`（`rejected`）、**`roi_活动`（`roi_active`，未完全汉化）**、**`Roi 非活动`（`roi_inactive`）**、`警告`（`warning`）。
3. **`自定义工具`（`09b_pref_customtools.png`）**：调试选项（`启用 HDevelop 远程调试` 默认未勾选、`HDevelop 调试端口` 默认 `57786`）与路径设置（`工具路径`、`其他过程路径`）。仅 `Custom Tools Add-On` 或 `MERLIC Professional` 许可可见（当前试用许可为 Professional，故可见）。
4. **`流程集成`（`09c_pref_pi.png`）**：内存数据库（`最大结果数量` 默认 `10`）、扩展图像存储（`扩展磁盘上的图像存储` 默认未勾选、`最大图像数量` 默认 `100`、`图像存储路径`）。
5. **交互边界**：`恢复默认状态` 仅重置**当前激活标签页**；全 4 页均**不存在快捷键自定义或 `QKeySequenceEdit` 控件**。

---

## 3. `QProxyStyle` 样式主题定制机制 `[观测事实 + 机制级推断]`

在 `merlic_creator.exe`（`ev_edecf7c2...`）的 `Qt6WidgetsMVTec.dll` 导入表中，观测到对 **`QProxyStyle` 全部 `29` 个虚函数/元对象符号** 的完整继承与重写：
- **绘制管线**：`drawPrimitive`、`drawControl`、`drawComplexControl`、`drawItemText`、`drawItemPixmap`、`generatedIconPixmap`。
- **度量与命中**：`pixelMetric`、`sizeFromContents`、`subControlRect`、`subElementRect`、`hitTestComplexControl`、`itemPixmapRect`、`itemTextRect`、`layoutSpacing`。
- **主题装配与调色板**：`polish(QApplication*)` / `polish(QWidget*)` / `polish(QPalette&)`、`unpolish`、`standardPalette`、`standardIcon`、`standardPixmap`、`styleHint`。
- **机制级推断**：Creator 在启动初期基于系统原生/Fusion 风格挂载自定义 `QProxyStyle` 子类，统一覆写 QWidgets 面板的间距、图标与聚焦轮廓，使其与同窗口内的 `QQuickWidget`（`ToolFlow`、`StartupDialog`、`PreferencesDlg`）视觉一致。`merlic_rte.exe` 无 `Qt6WidgetsMVTec.dll` 依赖，故无 `QProxyStyle`。

---

## 4. 国际化（i18n）与 `Qt6Core5CompatMVTec.dll::QTextCodec` 桥接 `[观测事实]`

1. **双层 `.qm` 目录布局**：
   - `tools\tools_{de_DE,en_US,ja_JP,zh_CN}.qm`（`219–304 KB`）：覆盖 102 个外部 `.mvtool` 的工具名、参数名与 `Tool_State` 等翻译文本。
   - `widgets\MERLICWidgets\widgets_complete_{de_DE,en_US,ja_JP,zh_CN}.qm`（`25.6–38.1 KB`）：覆盖 Frontend / Designer 小组件运行期文案（详见阶段 7 `G3.4`）。
   - 全部 8 个文件均共享标准 Qt `.qm` 二进制头魔数 `3C B8 64 18 CA EF 9C 95 CD 21 1C BF 60 A1 BD DD`。
2. **`QTranslator` 动态切换与 `Me_tr{...}`**：
   - `merlic_creator.exe` 与 `merlic_rte.exe` 均导入 `QTranslator`（`load` / `translate` / `isEmpty` / `QCoreApplication::installTranslator`）及 `QLocale`。
   - 配合阶段 1 发现的 `Me_tr{"context":"Tool_State","text":"Ok"}` JSON 编码，实现跨语言 `.mvapp` 保存/加载时不固化界面语言（中文界面实测译为 `[0; 确定]`）。
3. **为什么 Qt 6.11.2 仍链接 `Qt6Core5CompatMVTec.dll`？**
   - `ev_edecf7c2...` 与 `ev_c66c0f05...` 均**精准且仅导入 `QTextCodec` 的 4 个方法**：`codecForLocale`、`codecForName`、`fromUnicode`、`toUnicode`！
   - `[机制级推断]`：HALCON C/C++ 字符串接口（如 `HTuple` 的本地编码/UTF-8 互转、旧版文件/串口工具字节流、或日志/路径转换）仍依赖 Qt5 风格的任意字符集编解码器 `QTextCodec`，而非仅支持有限编码集的 Qt6 `QStringConverter`。

---

## 5. 证据边界汇总

- **直接观测事实**：13 个 `MERLIC5.ini` 节（含 `[Privacy]` 与 `[OpenTelemetry]`）、`ini_file.html` 中 `zh_CN: 英语` 笔误、`PreferencesDlg` 全部 4 标签页 UIA/截图、`QProxyStyle` 29 项导入、`QTranslator` + `QTextCodec`(4) 同时存在于 `creator`/`rte`、8 个 `.qm` 魔数与体积。
- **机制级推断**：`QProxyStyle` 与 `QQuickWidget` 视觉统一策略、`QTextCodec` 用于 HALCON 本地编码与旧式字节流桥接。
- **未知项**：`QProxyStyle` 派生类名及各 `pixelMetric`/`styleHint` 硬编码常量（受 AxProtector 加壳保护）；`[OpenTelemetry]` 除 `OtlpHttpEndpoint` 外是否还有其他未文档化子键（如采样率、服务名环境变量）；`StartupDialogState` 与 `MainWindowState` 的内部二进制字段布局（标准 Qt `QByteArray`）。
