# Frontend 小组件体系与 24 个 `.mvwidget` 资源深度解析（`G3.2`）

> **专题编号**：`G3.2`（阶段 7）｜**分析基线**：`D:\wt\MVTec\MERLIC-26.10\widgets\`（`23` 个 `MERLICWidgets\*.mvwidget` + `1` 个 `MERLICResources\MERLICStyleSheet.mvwidget` + `SharedComponents.rcc`）  
> **姊妹专题**：`MERLICEasyTouchButton` 与 `MERLICTraining` 的交互细节见 [EasyTouch交互与渲染机制深度解析.md](./EasyTouch交互与渲染机制深度解析.md)；Designer 宿主与 `merlic_frontend.exe` 见 [MERLIC_Designer架构、视图系统与Frontend运行器深度解析.md](./MERLIC_Designer架构、视图系统与Frontend运行器深度解析.md)。

---

## 1. Qt `qres` v3 二进制资源封装格式 `[观测事实]`

全部 **`24` 个 `.mvwidget`** 与 **`SharedComponents.rcc`**（`5,003` B）均实测为标准 **Qt RCC 二进制资源容器（`qres` v3）**，无额外自定义加密或加壳（全量解压零错误，提取出 **`526,630` B** 明文 QML / JS / `manifest` / `qmldir`）：

| 字段（Big-Endian） | 偏移 / 长度 | 实测说明 |
| :--- | :---: | :--- |
| 魔数 | `0x00` / `4 B` | ASCII `qres`（`71 72 65 73`） |
| 版本号 | `0x04` / `4 B` | `0x00000003`（RCC v3，含 24 B 文件头与 22 B 树节点） |
| `tree_offset` / `data_offset` / `names_offset` | `0x08` / `12 B` | 目录树、载荷与 UTF-16BE 文件名表偏移 |
| 资源内部布局 | — | 每个业务控件标准包含 `manifest`（INI 格式：`name`/`version`/`category`/`default_name`）、`runtime/<Name>.qml`（部分 zlib 压缩）、`designer/MERLICDragable<Name>.qml`（单 `g` 拼写 `Dragable`）及 `designer/icon.png`（部分附带 `runtime/resources/*.svg|png`） |

### 1.1 共享样式与基础组件

#### 图 ①：`qres` v3 资源容器、单例主题与业务小组件依赖关系

```mermaid
flowchart LR
    STYLE["MERLICStyleSheet.mvwidget\n(pragma Singleton / 27 主题属性)"]
    SHARED["SharedComponents.rcc\n(Validator / Switch / ScrollBar)"]
    W23["23 个业务 .mvwidget\n(manifest + runtime/*.qml + designer/Dragable*.qml)"]
    TRN["MERLICTraining (复合控件)\n复用 7 个子控件 + VideoFrameProvider"]
    VM["merlicClientViewModel.*\n+ merlicRuntimeGuiObject"]

    STYLE --> W23
    SHARED --> W23
    W23 --> TRN
    W23 --> VM
```

1. **`MERLICResources\MERLICStyleSheet.mvwidget`**（`2,697` B，`3` 条目，`category=RuntimeOnly`）：
   - `runtime/MERLICStyleSheet.qml`（原始 `16,830` B，zlib 压缩为 `2,154` B），声明为 **`pragma Singleton import QtQuick QtObject`**，暴露 **`27`** 个全局主题属性（`fontFamily`, `highlightColor`, `highlightFontColor`, `button`, `changePassword`, `checkbox`, `comboBox`, `functionplot`, `image`, `imageoutput`, `languageCombobox`, `loginControl`, `radioButton`, `radioButtonGroup`, `rectangle`, `runtimeControl`, `semaphore`, `slider`, `sliderControl`, `spinbox`, `statusdisplay`, `table`, `tabview`, `textControl`, `textInput`, `touchbutton`, `training`）。
   - 所有 23 个业务控件均通过相对路径 `import "../../../MERLICResources/MERLICStyleSheet/runtime"` 引用该单例。
2. **`MERLICWidgets\SharedComponents.rcc`**（`5,003` B，`3` 条目）：
   - `Validator.qml`（`971` B）：提供 `DoubleValidator`（按 `locale.decimalPoint` 动态切换 `.`/`,` 正则，最多 8 位小数）与 `IntValidator`（正则 `/^-?\d{1,15}$/`，注释明言限制 15 位防止 IEEE-754 `double` 精度丢失）。
   - `Switch.qml`（`8,357` B，zlib `1,782` B）：可复用的切换开关（供 `WriteAccessSwitch`/`EasyTouchButton`/`Training` 等共用）。
   - `ScrollBar.qml`（`1,838` B）：自定义滚动条组件（供 `Table`/`TabView`/`Input` 等共用）。

---

## 2. 全量 23 个业务 `.mvwidget` 矩阵 `[观测事实]`

| 分类（`manifest`） | 控件名（`default_name`） | 体积（B）/ 条目 | 版本 | `merlicClientViewModel.*` / 上下文调用 | 示例命中 / `37` |
| :--- | :--- | :---: | :---: | :--- | :---: |
| **System (2)** | `MERLICRuntimeControl`（`Execution Control`） | `15,872` / `10` | `0.0` | `controllerRunningState`, `runControl`, `runOnceControl`, `stopControl`, `writeIsPermitted` | `34` |
| **System** | `MERLICStatusDisplay`（`Execution State`） | `4,698` / `4` | `0.0` | `showMessageConsole` | `1`（`classify_and_inspect_wood`） |
| **Data Visualization (5)** | `MERLICImageOutput`（`Image Display`） | `27,150` / `20` | `0.0` | `controllerRunningState`, `deleteCurrentRoi`, `getActiveEasyTouchId`, `getRoiData`, `getRoiModel`, `handleMouseMove`, `handleMousePress`, `moveImage`, `requestRoiData`, `setCurrentToolParam`, `setRoiType`, `translate`, `writeIsPermitted`, `zoomIn`, `zoomOut`, `zoomReset` | **`37`** |
| **Data Visualization** | `MERLICText`（`Label`） | `5,581` / `4` | `0.0` | `getConnectedParameterAsLongLongString`, `locale`, `parameterObjects`, `registerParamObserver`, `removeParamObserver`, `translate` | `35` |
| **Data Visualization** | `MERLICSemaphore`（`OK / NOK`） | `6,525` / `4` | `0.0` | `registerParamObserver`, `removeParamObserver`（依赖 `Qt5Compat.GraphicalEffects` & `QtQuick.Shapes`） | `22` |
| **Data Visualization** | `MERLICTable`（`Table`） | `7,840` / `4` | `0.0` | `locale`, `parameterObjects`, `registerParamObserver`, `removeParamObserver`, `translate` | `5` |
| **Data Visualization** | `MERLICFunctionPlot`（`Function Plot`） | `9,110` / `4` | `0.0` | `locale`, `plotData`（`37` 个 QML 属性） | `1`（`demonstrate_evaluate_expression`） |
| **Interaction (9)** | `MERLICCheckBox`（`Check Box`） | `8,718` / `8` | `0.0` | `registerParamObserver`（含 4 张 checkbox 状态图） | `4` |
| **Interaction** | `MERLICComboBox`（`Combo Box`） | `6,539` / `4` | **`2.1`** | `locale`, `registerParamObserver` | `2` |
| **Interaction** | `MERLICInput`（`Text Box`） | `5,965` / `4` | `0.0` | `locale`, `registerParamObserver`, `translate` | `0` |
| **Interaction** | `MERLICRadioButtonGroup`（`Radio Button Group`） | `7,773` / `4` | `0.0` | `registerParamObserver`, `translate`（`44` 属性） | `0` |
| **Interaction** | `MERLICSlider`（`Slider`） | `4,363` / `4` | `0.0` | `registerParamObserver` | `4` |
| **Interaction** | `MERLICSpinBox`（`Spin Box`） | `8,168` / `5` | `0.0` | `locale`, `parameterObjects`, `registerParamObserver`, `removeParamObserver`, `writeIsPermitted` | `3` |
| **Interaction** | `MERLICWriteAccessSwitch`（`Write Access`） | `6,204` / `4` | `0.0` | **`acquireWriteLock`**, **`releaseWriteLock`** | `2`（`measure_distance_to_center_led` 等） |
| **Interaction** | `MERLICEasyTouchButton`（`easyTouch Button`） | `4,761` / `4` | `0.0` | `getActiveEasyTouchId`, `setEasyTouch`, `writeIsPermitted` *(详见 EasyTouch 专题)* | `2` |
| **Interaction** | `MERLICTraining`（`Training`） | `17,253` / `16` | `0.0` | `createTrainingData`, `createVideoFrameProvider`, `getActiveEasyTouchId`, `replaceTrainingData`, `setEasyTouch`, `setToolMode`, `takeTrainingData`, `train`, `translate`, `writeIsPermitted` *(复用其余 7 个子控件)* | `1`（`count_frozen_dough_with_training`） |
| **View Selection (3)** | `MERLICDialogButton`（`Dialog Button`） | `4,237` / `4` | `0.0` | （纯 `setViewId`/`modal`/`is_open` 视图控制，不直调 ViewModel） | `4` |
| **View Selection** | `MERLICTabView`（`Tab View`） | `5,799` / `4` | `0.0` | `translate`（`tabList`/`activeIndex`/`listenToTouchEvents`） | `1`（`demonstrate_evaluate_expression`） |
| **View Selection** | `MERLICLanguageComboBox`（`Language Selection`） | `4,788` / `4` | **`2.1`** | 绑定 **`merlicRuntimeGuiObject?.languageIndex`** | `0` |
| **Styling (2)** | `MERLICImage`（`Picture Box`） | `3,605` / `4` | `0.0` | 无 ViewModel 调用 | `2` |
| **Styling** | `MERLICRectangle`（`Rectangle`） | `2,653` / `4` | `0.0` | 无 ViewModel 调用 | `23` |
| **RuntimeOnly (2)** | `MERLICLogin`（`Login`） | `4,437` / `4` | `0.0` | **`doLogin`**, `translate` | `0`（由用户管理动态弹出） |
| **RuntimeOnly** | `MERLICChangePassword`（`change password`） | `4,685` / `4` | `0.0` | **`currentUser`**, **`doPasswordChange`** | `0`（由用户管理动态弹出） |

> **关键观察 `[观测事实]`**：
> - **唯一 `Qt5Compat.GraphicalEffects` 依赖控件**：`MERLICSemaphore`（同时依赖 `QtQuick.Shapes`）。
> - **唯一使用 `QtMultimedia` 帧通道的控件**：`MERLICImageOutput` 与 `MERLICTraining`（配合 `createVideoFrameProvider`），这解释了 `merlic_frontend.exe` 为何静态链接 `Qt6MultimediaMVTec.dll`（13 符号）。
> - **版本号异常**：仅 `MERLICComboBox` 与 `MERLICLanguageComboBox` 的 `manifest` 版本为 **`2.1`**，其余 22 个均为 `0.0`。
> - **复合控件复用**：`MERLICTraining` 直接 `import` 了 `MERLICCheckBox`、`MERLICComboBox`、`MERLICEasyTouchButton`、`MERLICImageOutput`、`MERLICInput`、`MERLICSlider`、`MERLICText` 及 `SharedComponents`。
> - **手册分组核对**：`help\manual\zh-cn\Content\Designer\Widget_reference\` 下共 21 篇控件参考文档 + `available_widgets.html`，而 `MERLICLogin` 与 `MERLICChangePassword`（均属 `RuntimeOnly`）不出现在控件库面板中，仅在 `User_management\` 与 `user_login_in_frontend.html` 文档中出现（`21 + 2 = 23`）。
> - **Design-time 包装约定**：全部 23 个业务控件的 `designer/` 文件均采用 `MERLICDragable<Name>.qml`（单 `g` 拼写）并导入 `DesignerViewModel.{ParameterInfo,PropertyGroupType,PropertyType[,ControlInfo,ToolType]}`。

---

## 3. 实机 Designer 子视图小组件渲染实景

#### 图 1：`demonstrate_evaluate_expression.mvapp` 的 `Fuses Counts` 选项卡（`MERLICImageOutput` / `MERLICTable` / `MERLICText`）

![Fuses Counts 子视图小组件布局实景](./images/p7_1_dee_tab2.png)

实景可见蓝色 `imageDisplay1`（`MERLICImageOutput`）、`Red/Blue/Yellow × Number/Parity` 二维表格（`MERLICTable`）以及绑定 `评估表达式` 工具输出的参数标签（`MERLICText`）。

---

## 4. 诚实边界

- `[未知项]` `MERLICInput`、`MERLICRadioButtonGroup`、`MERLICLanguageComboBox`、`MERLICLogin`、`MERLICChangePassword` 在 37 份官方示例中命中 `0` 次，未做实机 Frontend 运行态渲染抓拍（本篇结论基于 `qres` 解包 QML 源码与官方手册）。
- `[未知项]` `../../../../res/designer` 与 `../../../../res/runtime` 属于编译进主程序/Frontend 的内嵌 QRC 模块，未从 `.mvwidget` 中独立解出。
