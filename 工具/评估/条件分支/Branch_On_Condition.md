# Branch_On_Condition（条件分支）深度解析

> **工具类别**：评估（Evaluation）｜ **实现形态**：**Creator 内置条件控制流工具（无独立 `.mvtool` 文件）**  
> **视觉标识**：在左侧 `ToolFlow` 面板中以**尖括号/菱形折角形态**渲染（区别于常规处理工具的矩形框，见 `tool_types.html`），并引出**虚线箭头**表示触发边。  
> **共享底座**：动态 XML 编译、`QCompleter` 补全与标识符约束见 [表达式与条件编辑引擎底座深度解析.md](../../../通用/表达式与条件编辑引擎底座深度解析.md)；触发连接器 UI 表现见 [工具工作区参数、显示与交互机制深度解析.md](../../../通用/工具工作区参数、显示与交互机制深度解析.md)。

---

## 0. 分析基线与实证来源

| 证据类别 | 来源 | 关键事实 |
| :--- | :--- | :--- |
| **安装目录与翻译包核查** | `D:\wt\MVTec\MERLIC-26.10\tools\`、`tools_zh_CN.qm` | 无 `Branch_On_Condition.mvtool`；`tools_zh_CN.qm` 命中 **`0` 次**，证属宿主内置节点 |
| **REA 工程归档清查** | `adapt_brightness_for_measuring.mvapp`（`1,975,237` B，`sha256:a2ec4ee83c5f38e5...`） | `inspect_artifact`: `ev_c6157ffb...`（摘要 `ev_db10416c...`，节点视图 `ev_5f62dd1a...`）— `7` 条目（5 文件 / 2 目录）对应 **`7` 个唯一 SHA-256 节点**、`0` 完整性冲突；`Branch_On_Condition` 无专属子目录，编译体直接内嵌 `merlic_program.xml`（`68,410` B） |
| **REA 引擎 DLL 分析** | `bin\x64-win64\hdevenginecpp.dll`（`26,530,168` B，`sha256:7092d0098dd00472...`） | 导出 `ev_3fc52438...`（确认仅 `GenerateProcedureFromXml` ord **`809`** 被 `merlic_creator.exe` 引用，而非 `GenerateProgram` ord **`810`**）；导入 `ev_eeb8db60...`（9 DLL / 687 项）；熵 `ev_53b9c564...`（**`6.4551`**，**未加壳**） |
| **真实工程 XML** | `adapt_brightness_for_measuring.mvapp`（含 **2 个**实例：Tool `#2` 与 Tool `#8 Circle Found`） | 发现 **3 个 `TriggerParameter`**：`Condition`、`Default` 及隐藏/默认的 `Default_Trigger`（且 `#2` 实际使用 `Default_Trigger` 触发 Tool `#3`） |
| **官方手册** | `branch_on_condition.html`、`trigger_connectors.html`、`tool_types.html` | 布尔真值收敛规则、错误态兜底 `Default` 分支、与 `突出显示未执行的工具` 选项联动 |
| **示例覆盖** | 官方手册列出 3 个示例 | `adapt_brightness_for_measuring.mvapp`、`check_correct_filling_in_3d_height_images.mvapp`、`measure_distance_to_center_led.mvapp` |

---

## 1. 控制流拓扑与三触发端口实证 `[观测事实]`

```mermaid
flowchart TB
    T2["Tool #2 Branch_On_Condition<br/>expr: Increase_Brightness"]
    T3["Tool #3 Rotate_Image<br/>(Constant Image)"]
    T5["Tool #5 Adapt_Brightness<br/>(Increase)"]
    T6["Tool #6 Adapt_Brightness<br/>(Keep)"]
    T7["Tool #7 Measure_Circle"]
    T8["Tool #8 Branch_On_Condition<br/>('Circle Found', expr: Radius = [])"]

    T2 -. "Default_Trigger -> Trigger_" .-> T3
    T2 -. "Condition -> Trigger_" .-> T5
    T2 -. "Default -> Trigger_" .-> T6
    T3 --> T5
    T3 --> T6
    T5 --> T7
    T6 --> T7
    T7 -- "Radius" --> T8
```

### 1.1 关键实测发现：XML 中存在 3 个输出触发器 `[观测事实]`

在 `adapt_brightness_for_measuring.mvapp` 的 `merlic_program.xml` 中，Tool `#2` 与 Tool `#8` 均序列化出 **3 个输出 `TriggerParameter`**：
- **`Condition`**：当条件表达式求值可映射到 `true`（即等于 `1`，若是元组则**每一个元素都必须为 `1`**）时激活，发送绿色盾牌/勾号活动状态并触发下游。
- **`Default`**：**其余所有情况**均激活（条件为 `false` / `0`、条件未定义、语法无效、运行时类型变化导致无法转为布尔值、乃至工具处于错误态）。
- **`Default_Trigger`**：每个工具固有的标准输出触发器（在 `adapt_brightness_for_measuring.mvapp` 中 Tool `#2` 的 `Default_Trigger` 实际连到了 Tool `#3 Rotate_Image.Trigger_`，确保无论分支走哪条路都先触发旋转图像节点！）。

> [!NOTE]
> **实机像素级勘误与定位核验 `[观测事实]`**：在 `adapt_brightness_for_measuring.mvapp` 实机 `ToolBoard.Branch_On_Condition`（Tool `#2`，耗时 `0.05 毫秒`）截图中直接确认：`BottomArea` 从左到右依次排列 **`条件` (`Condition`)** → **`默认` (`Default`，实测亮绿盾牌勾号激活)** → **`Result` (`__result=0`)** → **`工具状态` (`Tool_State=[0; 确定]`)** → `+` (`AddConnector`)，而 **`默认触发器` (`Default_Trigger`)** 位于最右侧并实连 `Constant Image`（`Rotate_Image`）。`ToolFlow` 节点呈**八角切角形**，底边渲染 **3 个触发圆点**（中间 `Default` 高亮白点）及 3 条虚线箭头；中央编辑区为 **`View::ToolBoardMainAreaCondition`** → **`View::ExpressionEditTextEdit`**（实测值 `Increase_Brightness`）。这彻底消除了 `branch_on_condition.html` 与 `trigger_connectors.html` 间的布局表述差异。

---

## 2. 精确参数、结果与 `merlic_program.xml` 结构 `[观测事实]`

摘自 `adapt_brightness_for_measuring.mvapp` Tool `#8`（`Circle Found`）：

| 参数 / 结果名 | `parameter_group` | `dynamic` | 类型 / 语义 | 实测值示例 | 说明 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **`Expression`** | `training` | `false` | `expression` / `string` | `Radius = []` | 单条条件表达式 |
| **`Parse_Message`** | `training` | `false` | `string` / `string` | 空 | 语法错误诊断文本 |
| **`HDevelop_XML`** | `training` | `false` | `string` / `string` | `__result:=__param = []` | 委托 `GenerateProcedureFromXml` 编译 |
| **`__param`, ...** | `execute` | **`true`** | `any` / `double` / `long` / `string` | Tool `#2`: `Increase_Brightness` (`long`, `[0..100000]`)；Tool `#8`: `Radius` (`any`) | 顶部动态输入参数 |
| **`__result`** (`Result`) | `execute` | **`true`** | `any` / `mixed` | `0` | 表达式原始求值结果（可连下游或右键隐藏） |
| **`Condition`** / **`Default`** / **`Default_Trigger`** | `execute` | `false` | `TriggerParameter` (`output`) | — | 互斥二选一分支触发 + 标准触发 |
| **`Tool_State`** | `execute` | `false` | `tool_state` / `mixed` | `[0; Ok]` | 语法错误/空条件时仍返回 `[0; Ok]` |
| **`Processing_Time`** | `execute` | `false` | `profiling` / `double` | Tool `#2`: `0.35 ms` | 默认隐藏 |

---

## 3. 运行时真值陷阱与工程最佳实践 `[观测事实]`

1. **条件必须可靠收敛为布尔值（严防元组退化）**：
   - 假设定义 `Condition := Parameter`，初始值为 `1`（有效且走 `Condition` 分支）。
   - 若运行时上游结果变为元组 `[1; 2]`，该条件**自动变为无效并被视作 `false`**，流程静默切入 `Default` 分支而不一定抛停机错！
   - **最佳实践**：改写为显式标量比较，如 `Parameter[0] > 0` 或 `|Radius| > 0`。
2. **多输入触发与收敛机制（与并行处理配合）**：
   - 若下游工具同时接收来自 `Condition` 分支上游的数据和自身 `Trigger_` 信号，必须在 `编辑 -> 设定 -> 显示选项` 勾选 **“突出显示未执行的工具”**，以便在 `ToolFlow` 中通过灰暗阴影清晰分辨上一帧被跳过的节点。
3. **空条件与无效表达式**：
   - 与 `Evaluate_Expression` 一致，缺失/无效条件时卡片整块变红警示，但 `Tool_State` 仍为 `[0; Ok]`，且 **`Default` 分支仍照常触发**。
4. **参数增删与命名约束**：
   - 与 `Evaluate_Expression` 完全一致（支持 `any`/`double`/`long`/`string`、保存后不可修改类型与范围、受禁用字符与 `133` 个保留字限制）。

---

## 4. 证据边界汇总

- **直接观测事实**：无 `.mvtool` 且 `tools_zh_CN.qm` 命中 `0` 次、`adapt_brightness_for_measuring.mvapp` REA 内容寻址清查（`ev_c6157ffb...`，7 条目 / 7 唯一节点 / 无工具子目录）、`hdevenginecpp.dll` REA 证据（未加壳熵 `6.4551`、`ev_3fc52438...` 确认 ord `809` vs `810`）、XML 中 3 个 `TriggerParameter`（含 `Default_Trigger` 实连 Tool `#3`）、Tool `#2`/`#8` 的 `HDevelop_XML` 实测内容、`0.35 ms` 耗时、手册真值收敛规则及 `ToolFlow` 尖括号造型 + 虚线触发边。
- **机制级推断**：执行调度器读取 `__result` 后按 `all(elem == 1)` 规则选择发射 `Condition` 或 `Default` 触发事件，并将下游未激活子图标记为 skipped 供 UI 渲染灰显阴影。
- **未知项**：当 `Condition` / `Default` 两分支**共同汇聚**到同一个下游节点（如上图中 Tool `#5` 和 Tool `#6` 的 `Adapted_Image` 均连向 Tool `#7 Measure_Circle.Image`！）时，调度器内部在多源输入边上的“哪条边有效就取哪条”的精准仲裁与锁机制（留待阶段 2 `G2.1` 并行处理专题深入验证）。
