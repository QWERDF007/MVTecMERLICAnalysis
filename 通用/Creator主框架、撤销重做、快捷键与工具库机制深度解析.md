# MERLIC Creator 主框架、撤销重做、快捷键与工具库机制深度解析

> **覆盖范围**：对应总控清单 **`G1.1`（Undo/Redo 命令系统）**、**`G1.2`（主窗口外壳、菜单栏、工具栏、Dock 与快捷键）**、**`G1.3`（左侧工具库模型、检索与导航）**。  
> **协同说明**：Tool Workspace 内部结构见 [工具工作区参数、显示与交互机制深度解析.md](./工具工作区参数、显示与交互机制深度解析.md)，左侧 Tool Flow 见 [左侧流程图方案、交互与连线机制深度解析.md](./左侧流程图方案、交互与连线机制深度解析.md)，启动对话框与 `.mvapp` 格式见 [启动对话框、MVApp工程格式与原子保存机制深度解析.md](./启动对话框、MVApp工程格式与原子保存机制深度解析.md)。

---

## 0. 分析基线与可信度分级

| 证据类别 | 来源与工具 | 关键标识 / 核验事实 |
| :--- | :--- | :--- |
| **静态 PE 与加固分析** | `rea-agents` v6.10.1 (`inspect_pe_imports`, `inspect_native_exports`, `inspect_pe_resources`, `inspect_byte_entropy`, `inspect_pe_load_config`, `inspect_binary_hardening`) | `merlic_creator.exe`: `ev_edecf7c2...` (57 DLL / 4,582 导入), `ev_2856092a...` (950 导出), `ev_964ac044...` (49 资源), `ev_32d7b3e5...` (熵 `7.9197`), `ev_48ed0c5f...` (4 条 TLS 回调位于 `__wibu05`, `IMAGE_GUARD_CF_INSTRUMENTED`), `ev_ba5660dc...` (`dynamic_base`/`high_entropy_va`/`nx_compat`/`authenticode_present` 启用，PE 头 `guard_cf` 位未置位) |
| **官方文档** | `help\manual\zh-cn\Content\Creator\User_interface_creator\menu_bar_creator.html`、`tool_library.html`、`merlic_preferences.html`、`Getting_started\keyboard_shortcuts.html` | 菜单条目、快捷键全表、Dock 停靠说明、工具库检索与键盘导航规范 |
| **目录与翻译资产** | `D:\wt\MVTec\MERLIC-26.10\tools\*.mvtool` + `tools_zh_CN.qm` | `102` 个 `.mvtool` + `3` 个内置非 `.mvtool` 工具共 `105` 个工具（字符串扫描证实 `Acquire_Image_From_File` 命中 `6` 次，而 `Image_Source`/`Evaluate_Expression`/`Branch_On_Condition` 在 `tools_zh_CN.qm` 中均命中 **`0` 次**） |

> **边界声明 `[观测事实]`**：`merlic_creator.exe` 经 Wibu CodeMeter AxProtector 加壳保护（全文件熵值 `7.9197`，`ev_32d7b3e5...`，4 条 TLS 回调位于 `__wibu05`，`ev_48ed0c5f...`），且当前主机未配置 Ghidra / IDA / Kuna / Hopper / rizin / objdump 等原生反编译引擎（`binary_session` 实测全部 unavailable）。因此无法静态反编译私有命令子类名、Undo 栈深度默认常量与代理过滤权重公式。下文对此均标为 `[机制级推断]` 或 `[未知项]`。

---

## 1. 主窗口外壳、菜单栏、工具栏与 Dock 停靠体系（`G1.2`）

### 1.1 Qt6 Widgets 外壳骨架 `[观测事实]`

从 `merlic_creator.exe` 对 `Qt6WidgetsMVTec.dll` 与 `Qt6GuiMVTec.dll` 的导入符号（`ev_edecf7c2...`）可直接观测到经典桌面 IDE 主框架：

```mermaid
flowchart TB
    SPLASH["QSplashScreen<br/>(启动闪屏 showMessage)"]
    MW["QMainWindow (View::MerlicMainWnd)"]
    MB["QMenuBar (22 符号) + QActionGroup (8) + QShortcut (7)"]
    TB["QToolBar × 4（与菜单栏同行）<br/>ProgramBar(新建/打开/保存) · ExecuteBar(F6/F5)<br/>ViewBar(Frontend Designer/RTE Setup) · RightmostToolBar(反馈)"]
    SB["QStatusBar (View::ProfilingStatusBar + MVTecLogo)<br/>(状态提示 / 采集时间 / 处理耗时)"]

    DOCK_TF["Gui::DockWidget: ToolFlowDock<br/>(OverviewToolFlowTab -> View::ToolFlowView)"]
    DOCK_TL["Gui::DockWidget: ToolDock<br/>(SearchLineEdit + View::ToolLibraryView)"]
    DOCK_MP["Gui::DockWidget: InterfaceParametersDock<br/>(QTreeView: MVAppParameterTable / MVAppResultTable)"]
    DOCK_IS["Gui::DockWidget: ImageSourceConfigurationDock<br/>(View::ImageSourceConfigurationTableView)"]
    CENT["Central Widget: View::WorkspaceArea<br/>(QStackedWidget -> ToolWorkspace / ToolBoard)"]

    SPLASH -. "初始化完成后切换" .-> MW
    MW --> MB
    MW --> TB
    MW --> SB
    MW --> DOCK_TF
    MW --> DOCK_TL
    MW --> DOCK_MP
    MW --> DOCK_IS
    MW --> CENT
```

关键导入证据（`ev_edecf7c2...`）：
- **`QMainWindow` + `QDockWidget` (14 符号)**：导入 `addDockWidget`、`resizeDocks`、`tabifiedDockWidgets`、`setTitleBarWidget`、`setAllowedAreas`、`setFeatures`、`visibilityChanged`——直接支撑官方手册所述“所有面板可拖拽重新停靠并可像选项卡一样叠放（Tabify）”。
- **`QSplashScreen` (3 符号)**：导入构造函数与 `showMessage`，用于在加载 HDevEngine、扫描工具库与激活图像源配置期间展示启动进度文本。
- **`QMenuBar` (22) + `QToolBar` (12) + `QAction` (23) + `QActionGroup` (8)**：菜单栏与快捷按钮栏共用同一批 `QAction`；`QActionGroup::setExclusive` 用于互斥状态组（如工具条 ROI 绘制模式按钮组、执行模式切换等 `[机制级推断]`）。
- **`QStatusBar` (10)**：承接编辑操作反馈（如保护/移除 MVApp 密码提示）、`Acquisition_Time` 与当前工具 `Processing_Time`。

### 1.2 菜单栏完整结构（5 大下拉菜单） `[观测事实]`

| 顶级菜单 | 菜单项（快捷键） | 核心职责 / 跨进程联动 |
| :--- | :--- | :--- |
| **文件** | `新建` (`Ctrl+N`)、`打开...` (`Ctrl+O`)、`打开示例...`、`最近打开的`、`保存` (`Ctrl+S`)、`另存为...` (`Ctrl+Shift+S`)、`恢复到已保存状态`、`退出` (`Alt+F4`) | 管理 `.mvapp` 生命周期与未保存脏状态提示 |
| **编辑** | `设定`、`保护 MVApp` / `更改密码` / `移除保护`（按保护态互斥显隐）、`预览设置` | 配置 `MERLIC5.ini`、归档加密与启动对话框预览图/说明 |
| **运行** | `运行一次` (`F6`)、`运行` (`F5`)、`启动 Frontend` (`F10`) | 触发 HDevEngine 执行周期或拉起外部 `merlic_frontend.exe` |
| **窗口** | `打开 Frontend Designer...` (`F9`)、`图像源配置` (`F7`)、`打开 Runtime Environment Setup...` (`F8`) | `F9` 切入**进程内** Designer；`F7`/`F8` 分别打开 `merlic_rte_setup.exe` 的“图像源”和“配方”选项卡 |
| **帮助** | `上下文帮助` (`Shift+F1`)、`文档` (`F1`)、`打开启动对话框...`、`检查更新...`、`打开日志文件目录`、`提交反馈`、`关于`、`许可协议`、`第三方许可` | 调起文档、`QNetworkAccessManager::get` 检查更新与反馈外链 |

> **面板布局持久化 `[观测事实]`**：重组/停靠后的窗口几何与面板位置保存在 `MERLIC5.ini` 中（详见阶段 2 `G1.6`）。

### 1.3 实机 UIA / 截图动态核验（Windows UIA + `PrintWindow`） `[观测事实]`

在 `merlic_creator.exe`（26.10.0 Build `30cb1df89f`，试用许可，PID `20664` / `15748` / `4796`）实机窗口树与截图中直接观测到以下修正与补充（注：REA 原生 `observe_native_ui` 仅支持 macOS，故本轮采用 Windows `UIAutomationClient` + `PrintWindow` 采集）：
- **定制 Qt 版本实证**：所有顶层窗口类名均为 **`Qt6112QtForMVTecQWindowIcon`**（证实内置 **Qt 6.11.2** 定制构建）。
- **工具栏实况（勘误）**：`QMenuBar` 与 **4 条独立 `QToolBar` 同处一行**（`ProgramBar`：`ToolBar_New`/`Open`/`Save`；`ExecuteBar`：`ToolBar_RunOnce`/`ToolBar_Run`；`ViewBar`：`ToolBar_OpenDesigner`[checkable]/`ToolBar_RTE_Setup`；`RightmostToolBar`：`ToolBar_SubmitFeedback`），**顶栏不含 `启动 Frontend`（`F10`）按钮**。
- **停靠面板实况（勘误）**：4 个 `Gui::DockWidget` 分别为 `ImageSourceConfigurationDock`、`InterfaceParametersDock`（内部为两张 **`QTreeView`**：`MVAppParameterTable` 与 `MVAppResultTable`，而非 `QTableView`，另含 `SaveRecipeButton`）、`ToolFlowDock`、`ToolDock`；右侧 `View::ToolBoardMainAreaQuickInfo` 实测内嵌 **`QWebEngineView`**。
- **`编辑 (E)` 菜单实测（`G1.1` 动态印证）**：弹出菜单 `MenuEdit` 仅含 **`ActionPreferences`（`设定 (F)`）**、**`ActionProtectMvApp`（`保护 MVApp`）**、**`ActionOpenPreviewSettingsDialog`（`预览设置`）** **3 项**，**无流程图级撤销/重做菜单项**。
- **`View::PreferencesDlg` 实测**：同样基于 **`QQuickWidget`**（`PreferencesDlg_QMLTYPE_728`），含 `一般`/`颜色`/`自定义工具`/`流程集成` **4 个标签页**，**无快捷键自定义页面或 `QKeySequenceEdit` 控件**（`突出显示未执行的工具` 默认未勾选，`禁用模型优化` 默认勾选，日志默认 `信息` / `10` 份 / `10 MiB`）。

---

## 2. 撤销 / 重做命令架构（`G1.1`）

### 2.1 导入符号实证：完整的 `QUndoGroup` + `QUndoStack` + `QUndoCommand` 三件套 `[观测事实]`

在 `ev_edecf7c2...` 中，`merlic_creator.exe` 从 `Qt6GuiMVTec.dll` 完整导入了 Qt Undo Framework 的全部核心类（共 `31` 条符号）：

| Qt 类 | 关键导入方法 | 在 Creator 中的架构含义 |
| :--- | :--- | :--- |
| **`QUndoGroup`** (6) | `QUndoGroup()`, `addStack`/`stacks()`, `activeStack()`, `setActiveStack()` | **多上下文栈路由**：用于在不同编辑域（例如 Creator 工作区 vs 内嵌 Designer 工作区 `[机制级推断]`）之间切换当前激活的撤销栈，避免 `Ctrl+Z` 误撤销另一视图的操作。 |
| **`QUndoStack`** (20) | `push()`, `undo()`, `redo()`, `canUndo()`, `index()`, `command(int)`, `isClean()`, `setClean()`, `setUndoLimit()`, `cleanChanged(bool)`, `indexChanged(int)`, `canUndoChanged`/`canRedoChanged`, `undoTextChanged`/`redoTextChanged` | **脏状态驱动保存提示**：`cleanChanged(bool)` 直接关联文件“已修改/未保存”标志；`setUndoLimit(int)` 限制历史命令上限以防内存膨胀；`command(int)` 支持历史检查/命令合并判断。 |
| **`QUndoCommand`** (5) | `QUndoCommand(parent)`, `undo()`, `redo()`, `id()`, `mergeWith(const QUndoCommand*)`, `setText()` | **高频操作合并**：重写的 `id()` + `mergeWith()` 用于将连续高频修改（如拖动滑块、方向键微调小组件/ROI）合并为单条撤销记录 `[机制级推断]`。 |

### 2.2 官方文档与快捷键层面的作用域差异 `[观测事实]`

交叉核对 [keyboard_shortcuts.html](file:///D:/wt/MVTec/MERLIC-26.10/help/manual/zh-cn/Content/Getting_started/keyboard_shortcuts.html) 可观察到一个**极重要的工程事实**：
- 在**通用快捷键**中，`Ctrl+Z` / `Ctrl+Y` 被明确限定描述为：**“在输入字段中，撤消/重做上一次输入内容”**；
- 在 **`MERLIC Designer`** 专属快捷键中，`Ctrl+Z` / `Ctrl+Y` 明确绑定为：**“撤销/重做 Designer 中的上一操作”**；
- 而在 **`MERLIC Creator`** 专属快捷键表（工具增删、移动、连线、群组）及 **`菜单栏 -> 编辑`** 中，**并未列出全局流程图级 `Ctrl+Z` / `Ctrl+Y` 菜单项**！
- **结论区分**：
  - `[观测事实]`：`merlic_creator.exe` **确实编译并链接了完整 `QUndoGroup`/`QUndoStack`/`QUndoCommand`（含 `mergeWith` 与 `setUndoLimit`）**，且 `MERLIC Designer` 是内置于 `merlic_creator.exe` 进程中的。
  - `[机制级推断]`：该 `QUndoGroup`/`QUndoStack` 架构主要服务于 **内嵌的 MERLIC Designer 画布操作**（小组件移动、对齐、增删、剪切粘贴、属性变更）以及可能的局部文本/参数命令；Creator 流程图端若要撤销大范围误操作，目前官方推荐依赖 `文件 -> 恢复到已保存状态`。
  - `[未知项]`：Creator 流程图或 ToolBoard 是否存在未写入手册的局部 `QUndoStack` 实例及 `setUndoLimit` 的具体数值上限（受 Wibu 壳保护，需在后续阶段 7 的 Designer 实机测试中继续核验）。

---

## 3. 快捷键系统与 `QKeySequenceEdit` 发现（`G1.2`）

### 3.1 `QShortcut` + `QKeySequenceEdit` 导入证据 `[观测事实]`

- **`QShortcut` (7 符号)**：同时导入了 `QKeySequence` 和 `StandardKey` 两种构造函数及 `setContext(Qt::ShortcutContext)`，表明不同面板（`ToolFlow`、`ToolLibrary`、`ToolBoard`、表达式框）采用**上下文作用域快捷键**，避免方向键/`Del`/`Esc` 在不同 Dock 间相互抢键。
- **`QKeySequenceEdit` (14 符号)**：完整导入 `keySequence()`、`setKeySequence()`、`clear()`、`editingFinished()`、`keySequenceChanged()` 及 `keyPressEvent`/`keyReleaseEvent`/`focusOutEvent`——**[未知项]** 该控件未出现在 Creator `编辑 -> 设定` 菜单的用户可自定义快捷键页面中，推测用于内部对话框、Designer 某小组件属性配置或隐藏调试/测试面板，留待阶段 7 分析 Designer 时进一步 UIA 核实。

### 3.2 `MERLIC Creator` / `Designer` 快捷键上下文冲突仲裁矩阵 `[观测事实]`

| 按键 | `ToolFlow`（工具流程） | `ToolLibrary`（工具库） | `ToolBoard`（工具面板/画布） | `MERLIC Designer`（进程内 `F9`） |
| :--- | :--- | :--- | :--- | :--- |
| **`↑` / `↓`** | 跨格跳转工具节点（手册“快捷键”页笔误写成“移动”，实际实测为导航选择） | 上下浏览工具/类别（可上移到搜索框） | 微移画布内选中 ROI | 微移选中小组件 |
| **`←` / `→`** | 左/右跨格切换节点 | 折叠 / 展开工具分类 | 左/右微移选中 ROI | 左/右微移选中小组件 |
| **`Enter` / `Space`** | 确认重命名/注释（`Shift+Enter` 换行） | 展开/折叠类别 或 插入选中工具 | 确认编辑 | — |
| **`Esc`** | 取消重命名/关闭菜单/取消删连线 | 焦点跳回搜索输入框 | 取消当前操作 | — |
| **`Del`** | 删除选中工具 | — | 删除选中 ROI | 删除选中小组件 |
| **`Ctrl+C` / `V` / `X`** | 复制 / 粘贴子图（支持跨实例） | — | 输入框内文本编辑 | 复制 / 粘贴 / 剪切小组件及属性 |
| **`Ctrl+G` / `U` / `F2`** | 组合 / 取消组合 / 重命名 | — | — | — |
| **`F3`** | — | — | 将当前处理图像加入训练列表 | — |
| **`Ctrl+±` / `Ctrl+0`** | `Ctrl+滚轮` 缩放流程图 | — | 缩放图像 / 重置原始大小 | — |
| **`Alt` / `AltGr` + 移动** | — | — | 实时悬浮显示图像像素坐标与灰度值 | — |
| **`Ctrl+Alt+{L,R,T,B,H,V}`** | — | — | — | 对齐到最后选中小组件的左/右/顶/底/水平中/垂直中 |
| **`F1` / `Shift+F1`** | 打开文档 / 上下文帮助 | 同左 | 同左 | 同左 |
| **`F5` / `F6` / `F7` / `F8` / `F9` / `F10`** | 连续运行 / 单次运行 / 图像源 / RTE 配方 / Designer / Frontend | 同左 | 同左 | `F10` 启动 Frontend |

> [!WARNING]
> **官方手册内部表述差异记录 `[观测事实]`**：[keyboard_shortcuts.html](file:///D:/wt/MVTec/MERLIC-26.10/help/manual/zh-cn/Content/Getting_started/keyboard_shortcuts.html) 在 Creator 方向键表格中将 `ToolFlow` 方向键写为“向上/下/左/右**移动**选定工具”；而既有 [左侧流程图方案、交互与连线机制深度解析.md](./左侧流程图方案、交互与连线机制深度解析.md) 实机验证及 `tool_flow` 说明证实其实际行为为按二维网格**导航切换选中节点**（移动需鼠标拖拽）。

---

## 4. 左侧工具库（Tool Library）模型、检索与加载机制（`G1.3`）

### 4.1 控件栈与代理过滤模型 `[观测事实]`

从 `ev_edecf7c2...` 导入符号与 [tool_library.html](file:///D:/wt/MVTec/MERLIC-26.10/help/manual/zh-cn/Content/Creator/User_interface_creator/tool_library.html) 交叉印证：
- **视图层**：基于 `Qt6WidgetsMVTec.dll` 的 **`QTreeView` (55 符号)**（或配合 `QTreeWidget` + `QStyledItemDelegate` 自绘工具类别图标与行样式）。
- **模型过滤层**：导入 **`QSortFilterProxyModel` (47 符号)** 全部关键虚函数：`filterAcceptsRow`、`filterAcceptsColumn`、`lessThan`、`mapToSource`/`mapFromSource`、`setFilterRegularExpression`、`setFilterCaseSensitivity`、`setFilterRole`/`setSortRole`、`mimeData`/`dropMimeData`/`supportedDropActions`/`mimeTypes`。
- **拖放桥接 (`QMimeData` + `QDrag`)**：`QSortFilterProxyModel` 直接重写了 `mimeData` 与 `supportedDropActions`，意味着用户从工具库把工具拖拽到左侧 `QQuickWidget` 流程图或右侧 `ConnectionDropArea` 时，本质是通过标准 Qt Drag & Drop (`QMimeData`) 跨 Widgets ↔ Quick 边界传递工具标识 `[机制级推断]`。

### 4.2 检索、分类树与自定义工具挂载 `[观测事实]`

1. **分类结构（源码模型 11 大类 / 105 工具；默认浏览态仅显示 10 大类） `[观测事实]`**：
   - 默认浏览态 `View::ToolLibraryView` 可见 **10 个顶层分类**：采集、标定、对齐、预处理、处理、后处理、评估、文件访问权限、系统、概念工具——**`旧版` 分类默认被过滤隐藏**！
   - 数据源组成：`102` 个磁盘 `.mvtool` 文件（`<docu><chapters lang="en_US"><item>...</item></chapters></docu>` 决定归类）+ **`3` 个由 Creator 宿主内置注册的非 `.mvtool` 工具**（`Image_Source`、`Evaluate_Expression`、`Branch_On_Condition`）+ `tools\tools_*.qm`（de_DE / en_US / ja_JP / zh_CN 四国语言名称翻译）。
2. **检索匹配规则（实机 UIA 验证 `filterAcceptsRow` 行为） `[观测事实]`**：
   - 经向 `View::SearchLineEdit` 注入关键字实测：
     - 搜索 **`评估`**：同时跨类命中 `处理 -> 缺陷检测 -> 评估缺陷群集` **并自动展开 `评估` 分类**（显示 `条件分支`、`评估区域`、`评估表达式`、`评估轮廓`）；
     - 搜索 **`串口`**：**动态取消隐藏 `旧版` 分类**，露出 `旧版 -> 通讯 -> 从串口读取 / 写入串口`（直接证明 `旧版` 仍在源模型中，由代理模型按搜索态放行！）；
     - 搜索 **`采集`**：仅显示命中的顶层分类项 `采集`（未自动展开其子项）。
3. **自定义工具扩展入口（将在阶段 8 `G4.3` 详析）**：
   - 当许可允许 `Custom Tools Add-On` 或 `MERLIC Professional` 时，`编辑 -> 设定 -> 自定义工具` 中配置的 `Tool Paths` 会在 `merlic_creator.exe`（及 `merlic_rte.exe`）启动时被扫描（支持 `*.mvtool`、`*.hdpl`、`*.hdvp`），动态挂载入工具库分类树。
4. **纯键盘插入流水线**：`Esc`（聚焦搜索）→ 输入关键词 → `↓`/`↑` → `→`/`←` 展开折叠 → `Enter` / `Space` 直接把工具插入当前 `ToolFlow` 焦点节点正下方。

---

## 5. 证据边界汇总

- **直接观测事实**：`QUndoGroup`/`QUndoStack`/`QUndoCommand` (31 符号)、`QKeySequenceEdit` (14)、`QShortcut` (7)、`QMainWindow`/`QDockWidget`/`QMenuBar`/`QToolBar`/`QStatusBar`/`QSplashScreen`、`QSortFilterProxyModel` (47 含 `filterAcceptsRow` & `mimeData`) 导入事实；官方菜单结构、快捷键全表与手册表述勘误；105 工具构成（102 `.mvtool` + 3 内置）。
- **机制级推断**：`QUndoGroup` 用于切换 Designer 等多视图撤销栈、`QUndoCommand::mergeWith` 用于合并连续微调、`QMimeData` 承载工具库到 `QQuickWidget` 的拖拽投递、`QActionGroup` 控制互斥绘制工具按钮。
- **未知项**：`QKeySequenceEdit` 具体宿主页面（已排除 Creator `PreferencesDlg`）、Creator 流程图自身是否挂载了未文档化的 `QUndoStack` 实例、`setUndoLimit` 精确值及工具库搜索的底层多角色匹配权重（受 Wibu AxProtector 加壳保护）；以及 `ToolBar_OpenDesigner` 通过 UIA `Toggle()` 未直接切换窗口的原因（留待阶段 7 `G3.1` 实机交互核验）。
