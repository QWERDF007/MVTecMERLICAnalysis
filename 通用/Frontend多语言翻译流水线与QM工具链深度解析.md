# Frontend 多语言翻译流水线与 `.qm` 工具链深度解析（`G3.4`）

> **专题编号**：`G3.4`（阶段 7）｜**分析基线**：`bin\x64-win64\lupdate.exe`、`bin\x64-win64\lrelease.exe`、`widgets\MERLICWidgets\widgets_complete_*.qm`（4 份）、`MERLICLanguageComboBox.mvwidget`  
> **关联文档**：[全局设定、INI配置、主题与国际化机制深度解析.md](./全局设定、INI配置、主题与国际化机制深度解析.md)（`G1.6`）｜[Frontend小组件体系与24个MVWidget资源深度解析.md](./Frontend小组件体系与24个MVWidget资源深度解析.md)（`G3.2`）

---

## 1. 翻译工具链 REA 静态画像（`lupdate.exe` / `lrelease.exe`） `[观测事实]`

| 工具 | 体积 / SHA-256 前缀 | 熵值（Evidence ID） | 导入表（Evidence ID） | 核心依赖特征 |
| :--- | :--- | :--- | :--- | :--- |
| **`lupdate.exe`** | `1,019,256` B<br>`e969d2d8505bc673...` | **`6.4549`**（未加壳）<br>摘要 `ev_89e8498ddd4ed1444bfbef1ad0195aba2b7c8c8ce5813f10caa8a380035c2d24`<br>parent `ev_0b786550cccdaaef3e97299681c58784108fdaa409a94d1f1968e2fb4b7596b8` | `14` DLL / `768` 函数<br>`imphash`: `dc3f0b88980decd1ce31a1d583a28e0d`<br>`ev_e99875ea9f2510bbeb594a7813587cb2657e4d9e925dcf13e4ece105d4125624` | **`Qt6QmlMVTec.dll` (239)** + `Qt6CoreMVTec.dll` (434)（用于解析 QML `qsTr()` / C++ `tr()` 并导出 `.ts`） |
| **`lrelease.exe`** | `731,512` B<br>`3d57cd57ea0b6d06...` | **`6.4523`**（未加壳）<br>摘要 `ev_c97d005232138091d9c0f1b4280693b416808be41081fca8d53a1f1327bf4c6e`<br>parent `ev_e146e6f1900d913835709fae9f83b50ef7678947fa4063a074f815a5a8d87c5e` | `13` DLL / `469` 函数<br>`imphash`: `af74b8153d0efba548a8708153a0641c`<br>`ev_1d41568579b4319b343d53e90721db543d68f609018c42474d2b68cf2e5b9aac` | 仅 **`Qt6CoreMVTec.dll` (381)**（零 QML 依赖，纯 `.ts → .qm` 二进制编译器） |

> **运行期加载闭环 `[观测事实]`**：`merlic_frontend.exe`（`ev_2e0a26b2...`）直接导入 `QTranslator::{load,translate,isEmpty}` 与 `QCoreApplication::{installTranslator,removeTranslator}`，实现无需重启的语言热切换。

---

## 2. `widgets_complete_*.qm` 4 语言包结构与词条矩阵 `[观测事实]`

| 文件名 | 大小（B） | 二进制 Chunk 标签（`[tag:len]`） | 词条数 | 上下文数 |
| :--- | ---: | :--- | :---: | :---: |
| `widgets_complete_de_DE.qm` | `38,117` | `0xA7:5, 0x42:3128, 0x69:34946, 0x88:2` | **`391`** | **`34`** |
| `widgets_complete_en_US.qm` | `25,607` | `0xA7:5, 0x42:3128, 0x69:22436, 0x88:2` | **`391`** | **`34`** |
| `widgets_complete_ja_JP.qm` | `30,894` | `0xA7:5, 0x42:3128, 0x69:27730` | **`391`** | **`34`** |
| `widgets_complete_zh_CN.qm` | `29,262` | `0xA7:5, 0x42:3128, 0x69:26098` | **`391`** | **`34`** |

- **Chunk 标签差异**：德语/英语包含 `0x88:2`（复数规则段 `NumerusRules`），日语/简体中文无复数变化故省略 `0x88`；四者哈希索引表 `0x42` 长度完全相同（`3,128` B），印证四份 `.qm` 编译自同一份源 `.ts` 基准。
- **Top 上下文分布**（`34` 个上下文覆盖全部 23 业务控件的 Design-time/Runtime 文本）：`MERLICDragableFunctionPlot` (`36`)、`MERLICDragableTraining` (`28`)、`MERLICDragableImageOutput` (`25`)、`MERLICDragableTable` (`25`)、`MERLICDragableDialogButton` (`22`)、`MERLICDragableTabView` (`22`)、`MERLICDragableSemaphore` (`19`)、`MERLICDragableRadioButtonGroup` (`18`)、`MERLICDragableInput` (`17`)、`MERLICDragableText` (`16`)、`MERLICDragableComboBox` (`16`)、`MERLICDragableStatusDisplay` (`15`)、`MERLICDragableCheckBox` (`14`)、`MERLICDragableSpinBox` (`13`)、`MERLICDragableEasyTouchButton`/`LanguageComboBox` (`11`)、`MERLICDragableRuntimeControl`/`Slider`/`WriteAccessSwitch`/`MERLICWriteAccessSwitch` (`10`)。
- **对比 `tools\tools_*.qm`**：`tools\tools_*.qm`（`219–303 KB`）负责工具参数/结果/状态文案，而 `widgets_complete_*.qm`（`25.6–38.1 KB`）专司 Designer 属性面板与 Frontend 小组件文案。
- **已观察到的汉化瑕疵 `[观测事实]`**：阶段 7 实机 Designer 核验 `demonstrate_evaluate_expression.mvapp` 时，`views` 中 `Me_tr{"context":"CMainWindow","text":"Main"}` 被译作 **`主菜单`**（应为“主视图”）。

---

## 3. Designer 端到端翻译流水线与 `Me_tr{}` 存储 `[观测事实]`

```mermaid
flowchart LR
  D["Designer: 本地化 → 选择语言..."] --> EXP["导出翻译文件 (.ts)\nFrontend@_<lang>.ts"]
  EXP --> EDIT["Qt Linguist / 文本编辑器翻译"]
  EDIT --> IMP["导入翻译文件 (.ts)\n存入 .mvapp <translations>"]
  IMP --> RT["Frontend 启动 / MERLICLanguageComboBox 切换\nQTranslator install/remove 热更新"]
  BASE["内嵌 tools_*.qm + widgets_complete_*.qm"] --> RT
```

1. **导出命名约定**：Designer 菜单 `本地化 → 导出翻译文件 (.ts)` 会生成 **`Frontend@_<locale>.ts`**（如 `Frontend@_de_DE.ts`），并区分两类导出粒度：
   - **4 种标准语言**（`de_DE`/`en_US`/`ja_JP`/`zh_CN`）：仅导出窗口标题与用户在 Designer 自定义的小组件文本（因菜单栏、登录框、错误消息与对话框按钮已由内嵌 `.qm` 覆盖）。
   - **非标准语言**（如瑞典语）：额外导出菜单栏、登录框、错误消息与对话框按钮文本并附翻译注释。
2. **`.mvapp` 内嵌格式**：在 `demonstrate_evaluate_expression.mvapp` 中实测 `<supportedLanguages><language id="en_US"/></supportedLanguages>`、`<translations/>` 与 `Me_tr{"context":"...","text":"..."}` JSON 封装（且属性带 `translate="true"` 标记）。
3. **默认语言作用域差异**：手册明言 Frontend **默认语言存储在 MERLIC 全局设置（`MERLIC5.ini` `[Frontend] GuiLanguage`）而非 `.mvapp` 中**，因此对所有 Frontend 连接生效。
4. **已知限制**：从 MERLIC Creator 传递过来的动态文本（如工具参数值字符串）**不会**被导出到 `.ts` 文件，切换语言时保持 Creator 语言显示。
5. **交互控件**：除 Frontend 菜单栏 `设置 → 语言` 外，可插入 `MERLICLanguageComboBox`（`manifest version=2.1`，绑定 `merlicRuntimeGuiObject?.languageIndex`）。

---

## 4. 实测闭环与诚实边界

- **`[观测事实]`（`EXT.AI2` 闭环原未知项）**：已在沙箱副本 `e3_i18n.mvapp` 中完整跑通 CLI `lupdate.exe → lrelease.exe`（`.qm` Chunk 与 `widgets_complete_*.qm` 完全一致）、Designer 导出/导入 `.ts`（证实**导出派生 `lupdate.exe`** [PID `34720`/`36856`] 扫描 `%LOCALAPPDATA%\Temp\MERLIC_<user>\<pid>_merlic\res\mvappContent\`，标准语种 `6,878 B / 23 msgs` vs 非标准 `af` `31,879 B / 100 msgs`；**导入派生 `lrelease.exe`** [PID `33396`/`32512`]，并在 `.mvapp` 中**同时内嵌 `.ts` 与 `.qm`**），以及隔离 `merlic_frontend.exe`（PID `23180`，`ev_3d997218...`）**无重启热切**（含前后对比图）。另记录 UI 拼写瑕疵 **`"Selected Laguages"`**。详见 [运行期边界_AI2后端实测与多语言流水线深度解析.md](./运行期边界_AI2后端实测与多语言流水线深度解析.md)。
- `[未知项]` 单文件连续自动化导入后，`Frontend@_de_DE.qm`（`846 B`）已存在于临时目录但未注册至 `e3_i18n.mvapp` `<translations>` 节点，待区分异步竞态或 Designer 缺陷。
