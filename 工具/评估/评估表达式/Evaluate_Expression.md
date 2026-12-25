# Evaluate_Expression（评估表达式）深度解析

> **工具类别**：评估（Evaluation）｜ **实现形态**：**Creator 内置工具（无独立 `.mvtool` 文件）**  
> **共享底座**：底层动态 XML 编译、`__param*`/`__result*` 映射、`QCompleter` 补全与 133 个保留标识符规则详见 [表达式与条件编辑引擎底座深度解析.md](../../../通用/表达式与条件编辑引擎底座深度解析.md)，本文聚焦该工具特有的接口配置、UI 行为、示例模式与工程避坑要点。

---

## 0. 分析基线与实证来源

| 证据类别 | 采集来源 | 核心事实 |
| :--- | :--- | :--- |
| **安装目录与翻译包核查** | `D:\wt\MVTec\MERLIC-26.10\tools\`、`tools_zh_CN.qm` | 无 `Evaluate_Expression.mvtool`；`tools_zh_CN.qm` 命中 **`0` 次**，证属宿主内置工具 |
| **REA 工程归档清查** | `demonstrate_evaluate_expression.mvapp`（`8,329,294` B，`sha256:096b59c180831997...`） | `inspect_artifact`: `ev_fe507c42...`（摘要 `ev_ef5a1e23...`，节点视图 `ev_b3e3c551...`）— `15` 条目（12 文件 / 3 目录）归并 **`13` 个唯一 SHA-256 节点**、`0` 完整性冲突；`Evaluate_Expression` 无专属子目录，编译体直接内嵌于 `merlic_program.xml`（`171,411` B） |
| **REA 引擎 DLL 分析** | `bin\x64-win64\hdevenginecpp.dll`（`26,530,168` B，`sha256:7092d0098dd00472...`） | 导出 `ev_3fc52438...`（1,045 项，`HDevProgramGenerator` 仅含 ord **`809` `GenerateProcedureFromXml`** 与未被引用的 ord **`810` `GenerateProgram`**，`HDevParseErrors` 含 `add`/`at`/`eraseAll`/`size`）；导入 `ev_eeb8db60...`（9 DLL / 687 项，含 `WS2_32.dll` 27）；熵 `ev_53b9c564...`（**`6.4551`**，**未加壳**） |
| **官方示例 XML 实测** | `demonstrate_evaluate_expression.mvapp`（包含 **6 个**实例：`#3`, `#5`–`#9`） | 验证动态 `CtrlParameter`、多行 `Expression` 合并编译进单个 `HDevelop_XML`、隐藏中间结果机制 |
| **官方手册** | `evaluate_expression.html`、`protecting_mvapps.html` | 4 种受支持语义类型、拖拽重排、语法错不触发 `Tool_State` 错误、受保护工程日志脱敏技巧 |

---

## 1. 工具定位与工作区特殊形态 `[观测事实]`

与绝大多数图像处理工具不同，`Evaluate_Expression` 具有 **4 个显著特征**：
1. **无图形画布**：`ToolBoard` 中央区域不再加载 `Gui::HalconWdg` / ROI 工具栏，而是多行**表达式编辑列表**（每条表达式对应底部一个输出连接器）。
2. **零默认参数**：刚插入工具流程时顶部没有任何输入连接器；必须通过以下两种方式按需创建：
   - **上游连线自动派生**：从上游结果拖至 `ConnectionDropArea` 或右键 `连接至 > Evaluate_Expression > < 添加连接 >`，自动生成同名且同类型的输入连接器（若上游类型不在支持范围内，如 `Tool_State`，则自动降级为 `any`）。
   - **左上角 `+` 手动新建**：弹窗选择语义类型与可选最小/最大值；**保存后不可修改该参数的语义类型与范围**（需改只能新建另一个参数）。
3. **支持拖拽重排与中间结果隐藏**：
   - 表达式行支持**拖放改变顺序**（仅允许后续表达式引用**前面**表达式的结果，禁止反向引用）。
   - 底部结果右键选择 `隐藏` 可折叠中间计算结果，通过底部右侧 `+` 再次显示。
4. **语义错 vs 运行错双轨分离**：空表达式或语法错误时在 `ToolBoard`/`ToolFlow` 卡片显示**整块红色高亮**并在 `Parse_Message` 记录错误，但 `Tool_State` 仍返回 `[0; Ok]`。

---

## 2. 完整参数与结果模型（XML 实测对照） `[观测事实]`

### 2.1 固定宿主/训练槽位与动态槽位

| 参数 / 结果名 | `parameter_group` | `dynamic` | `semType` / `tupleType` | 显隐 | 作用说明 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`Expression`** | `training` | `false` | `expression` / `string` | 内部 | 存储所有表达式原文的 HTuple（每行一个 `<value type="string">`） |
| **`Parse_Message`** | `training` | `false` | `string` / `string` | 内部 | `HDevParseErrors` 转译/语法错误消息 |
| **`HDevelop_XML`** | `training` | `false` | `string` / `string` | 内部 | 生成的完整 `<hdevelop file_version="1.0"><procedure name="Expression">` 文本 |
| **`__param`, `__param1`, ...** | `execute` | **`true`** | `any` / `double` / `long` / `string` | 顶部显示 | 用户输入参数；显示名存于 `user_given_name` |
| **`__result`, `__result1`, ...** | `execute` | **`true`** | `any` / `mixed` | 底部显示 | 各条表达式的输出结果；默认允许右键隐藏（`hidden="true"`） |
| **`Tool_State`** | `execute` | `false` | `tool_state` / `mixed` | 底部显示 | 宿主注入（注意：表达式未定义或语法错时仍为 `[0; Ok]`） |
| **`Processing_Time`** | `execute` | `false` | `profiling` / `double` | 默认隐藏 | 宿主注入耗时（实测 Tool `#3` 为 `0.933 ms`） |

> **受支持的手动输入语义类型（4 种）**：`any`（任意）、`double`（双精度浮点数）、`long`（长整数）、`string`（字符串）。

---

## 3. 官方示例 6 大典型用法模式（`demonstrate_evaluate_expression.mvapp`） `[观测事实]`

| Tool ID | `user_given_name` | 输入 (`__param*`) | 输出 (`__result*`) | 代表性表达式与工程技巧 |
| :---: | :--- | :--- | :--- | :--- |
| **#3** | `Get image name` | `Current_File_Name` (`string`) | `Image_Name` | `regexp_match(Current_File_Name, '[^/\\\\]*.png')` — 从路径提取文件名 |
| **#5** | `Count colors` | `Recognized_Color` (`string`) | `Red_Count`, `Blue_Count`, `Yellow_Count` | `\|find(Recognized_Color, 'red')\|` — 统计元组中某类别出现次数（需注意 `find` 找不到返回 `-1` 时的长度陷阱！） |
| **#6** | `Ratio occupied fuses` | 3 颜色计数 + `Confidence` | 4 项（含百分比文本） | `\|Confidence\|` — 结合前序输出计算占比、舍入与格式化标签 |
| **#7** | `Parity of the color counts` | 3 颜色计数 | 5 项 | `['even', 'odd'][Red_Count%2]` — **查表法**实现免 `if` 条件分支映射 |
| **#8** | `Most frequently color(s)` | 3 颜色计数 | 7 项（链式中间变量） | `gen_tuple_const` + `replace` + `sum` + `select_mask([..., '-'], [sum > 0, sum == 0])` — **纯元组函数式拼接逗号分隔串与空保护** |
| **#9** | `Arithmetic` | `Extended_Function_Name` | 8 项（向量计算演示） | `[0.1:0.1:5]` — 等差数列向量生成与批量数学函数映射 |

> [!TIP]
> **官方安全/隐私实践（源自 `protecting_mvapps.html`） `[观测事实]`**：  
> 对设置了密码保护的 `.mvapp`，如果把某核心视觉工具的参数直接绑定到 Frontend 可编辑小组件，该核心工具的名称仍可能出现在运行日志中。官方明确建议**插入一个 `Evaluate_Expression` 作为代理中转层**，由 Frontend 绑定表达式工具参数再转发给核心视觉工具，避免核心工具名暴露于日志。

### 3.1 实机 UIA / 截图动态核验（Tool `#8 Most frequently color(s)`） `[观测事实]`

在 `demonstrate_evaluate_expression.mvapp` 实机窗口中选中 Tool `#8` 验证：
- **工作区控件类**：`ToolBoard.Most frequently color(s) (Evaluate_Expression)` 含 **`View::ToolNoteButton`**、`View::ToolBoardMainAreaExpression` → **`View::ExpressionWidgetsContainer`**（`AllExpressionsWidget`，`List` 形式呈现多行表达式及右侧 `×` 删除按钮）与底部 **`EvaluateExpression.AddExpressionButton`**（`+ 添加表达式`），无 `Gui::HalconWdg` 图像画布。
- **实测运行值**：顶部来自 `Count colors` 的输入为 `Red_Count=4`、`Blue_Count=3`、`Yellow_Count=3`；底部输出 `Color_Counts=[4; 3; 3]`、`Max_Count_Indices=0`、`Max_Count=red`、`Label_Max_Count_Tuple_Tmp=', '`、`Label_Max_Count_Tuple=red`、`Label_Max_Count_Tmp=red`、`Label_Max_Count=red`、`Tool_State=[0; 确定]`，状态栏耗时 **`0.75 毫秒`**。

---

## 4. 工程避坑指南

1. **空元组 `[]` 传染报错**：绝大多数算术/比较运算遇到长度为 `0` 的元组会报错；建议先用 `|x| > 0` 或 `select_mask` 做守卫。
2. **命名冲突**：重命名 `__param*` / `__result*` 时不得使用 `__` 前缀、数字开头、运算符特殊字符及 `133` 个 HDevelop 保留字（如 `min`, `max`, `sum`, `find`, `default`, `type`）。
3. **只读参数类型锁定**：新建参数一旦保存，语义类型与最小/最大范围即不可修改。
4. **跨类型连线自动降级**：若上游连入的是 `Tool_State` 等复杂/受限语义类型，自动创建的参数会强制变为 `any`。
5. **覆盖度统计**：全部 `37` 个示例 `.mvapp` 中有 **`27` 个** 使用了 `Evaluate_Expression`（使用频次仅次于 `Acquire_Image_From_File`），是 MERLIC 的核心胶水工具。

---

## 5. 证据边界汇总

- **直接观测事实**：无 `.mvtool` 且 `tools_zh_CN.qm` 命中 `0` 次、`demonstrate_evaluate_expression.mvapp` REA 内容寻址清查（`ev_fe507c42...`，15 条目 / 13 唯一节点 / 无工具子目录）、`hdevenginecpp.dll` REA 证据（未加壳熵 `6.4551`、`ev_3fc52438...` 确认 ord `809` vs `810`）、6 个实例 XML、全部动态/训练槽位与 4 种支持语义类型、语法错与 `Tool_State` 解耦、受保护 MVApp 日志脱敏建议、`27/37` 示例使用率。
- **机制级推断**：详见 [表达式与条件编辑引擎底座深度解析.md](../../../通用/表达式与条件编辑引擎底座深度解析.md) 中 `GenerateProcedureFromXml` 与词法重写逻辑。
- **未知项**：Tool `#5` 在 `'red'` 缺失时 `find` 实际是否返回 `[-1]`（需实机跑一帧含零红色保险丝图像核验；官方手册 `find` 语义返回 `-1`）。
