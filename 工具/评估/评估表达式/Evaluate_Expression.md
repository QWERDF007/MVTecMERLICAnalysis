# `Evaluate_Expression`（评估表达式）逆向分析与技术说明

> **工具源文件**：**Creator 内置工具（无 `.mvtool` 文件，`tools_zh_CN.qm` 命中 `0` 次）**｜**所属分类**：评估（Evaluation）  
> **官方示例命中**：**`27 / 37`**（使用频次仅次于 `Acquire_Image_From_File`）｜**共享底座**：[表达式与条件编辑引擎底座深度解析.md](../../../通用/表达式与条件编辑引擎底座深度解析.md)

---

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - 安装目录 `102` `.mvtool` 无本工具，`tools_zh_CN.qm` 命中 `0` 次。
  - 复用阶段 1 REA 归档：`demonstrate_evaluate_expression.mvapp`（`ev_fe507c42...`，`15` 条目 / `13` 唯一 SHA-256 节点，内嵌 `6` 个实例 `#3`、`#5–#9`）与 `hdevenginecpp.dll`（`ev_3fc52438...`，`GenerateProcedureFromXml` ord `809` 与 `HDevParseErrors`）。
  - 实机核验双态：运行态 `Most frequently color(s)`（`0.75 ms`）与 **26.10 空表达式错误态**（`a1_eval_expr_empty_rn.png`，占位符 `请输入一个表达式`、红色 `×` 错误徽标、`ToolFlow` 卡片变红、但 **`Tool_State=[0; 确定]`**、`0.01 ms`）。
  - 26.10.0 `release_notes.html` 明确记载修复了“未定义表达式时错误信息不明确”的问题。
- **`[机制级推断]`**：`merlic_creator.exe` 将多行 `Expression` 拼装为 `<hdevelop file_version="1.0"><procedure name="Expression">`，经 ord `809` `GenerateProcedureFromXml` 转为可调用内存过程并写回 `HDevelop_XML`；语法/空错仅写入 `Parse_Message` 而不升级为 `Tool_State` 运行错误。
- **`[未知项]`**：本阶段未悬停展开红色 `×` 图标的 26.10 新悬浮提示全文；`find(Recognized_Color, 'red')` 在 `'red'` 缺失时返回 `-1` 导致的 `#5` `|[-1]|==1` 实机帧尚未复测。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **编辑与UI层** | `merlic_creator.exe`（`View::ToolBoardMainAreaExpression`） | 管理 `View::ExpressionWidgetsContainer`、`+ 添加表达式`、拖拽重排、`CTRL+Space` 补全、动态增删 `__param*`/`__result*` |
| **编译引擎层** | `hdevenginecpp.dll` | 经 `GenerateProcedureFromXml`（ord `809`）编译多行表达式并收集 `HDevParseErrors` |
| **执行层** | `merlic_creator.exe` / `merlic_rte.exe` | 按序求值元组/字符串/数学表达式，输出全部可见 `__result*` |

#### 图 ①：架构图（零画布动态编译与代理执行）

```mermaid
flowchart LR
    UI["ExpressionWidgetsContainer\n(多行拖拽 + 动态 __param*)"] --> GEN["hdevenginecpp.dll\nGenerateProcedureFromXml (ord 809)"]
    GEN --> ERR["HDevParseErrors -> Parse_Message (红 × 徽标)"]
    GEN --> XML["HDevelop_XML (内嵌 merlic_program.xml)"]
    XML --> RUN["HDevEngine 运行求值"]
    RUN --> OUT["__result* (可隐藏) + Tool_State (常为 [0; 确定])"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

**在无图像画布的多行表达式工作区中动态编译并执行 HALCON 表达式，完成数值/元组/字符串/正则转换、统计判定与受保护 `.mvapp` 日志代理中转。**

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`demonstrate_evaluate_expression.mvapp` Tool `#8` 多行运行态

![Evaluate_Expression 多行链式表达式运行实景](./images/01_most_frequent_color.png)

#### 图 2：临时插入空白态（26.10 空表达式红 `×` 警示与 `Tool_State` 解耦）

![Evaluate_Expression 空表达式错误警示与工具状态解耦实景](./images/02_empty_expression_error.png)

实机对比清晰证实：
- 图 1（`#8 Most frequently color(s)`）：顶部输入 `Red/Blue/Yellow=4/3/3`，多行链式表达式依次引用前序结果，底部输出 `Color_Counts=[4; 3; 3]`、`Max_Count_Indices=0`、`Max_Count=red`，耗时 **`0.75 ms`**；
- 图 2（空表达式态）：编辑框显示占位符 **`请输入一个表达式`**，左侧蓝色工具标签下方弹出红色 **`×`** 徽标且 `ToolFlow` 卡片同步变红警示，但底部 `工具状态` 仍为 **`[0; 确定]`**（`0.01 ms`）。

### 2.3 核心约束、语义类型与元组运算机理

#### 图 ②：原理图（动态槽位映射与单向依赖 DAG）

```mermaid
flowchart LR
    P["顶部输入 __param*\n(支持 any/double/long/string; 保存锁定)"] --> E1["表达式 1 -> __result"]
    E1 --> E2["表达式 2 -> __result1 (可引前序)"]
    E2 --> E3["表达式 3 -> __result2 (禁反向引用)"]
    P -. "非支持上游类型 (如 Tool_State)" .-> D["自动降级为 any"]
```

- **元组广播规则**：一长一短（长度为 `1`）自动广播；两长度均 `>1` 须相等；**任一长度为 `0`（`[]`）直接报错**（须用 `|x|>0` 或 `select_mask` 守卫）。
- **受保护 `.mvapp` 代理技巧**：官方文档 `protecting_mvapps.html` 推荐用本工具中转 Frontend 绑定参数，避免核心视觉工具名泄露至运行日志。

### 2.4 编译与执行流程推演

#### 图 ③：流程图（添加/编译/运行双轨分离）

```mermaid
flowchart TD
    S["编辑表达式 / 拖拽重排"] --> COMP["调用 GenerateProcedureFromXml"]
    COMP --> OK{"表达式非空且语法合法?"}
    OK -- "否" --> RED["卡片变红 + 写 Parse_Message\n(不修改 Tool_State)"]
    OK -- "是" --> SAVE["更新 HDevelop_XML"]
    RED --> EXEC["运行态 Tool_State 仍为 [0; 确定]"]
    SAVE --> RUN["按序执行表达式 1..N"]
    RUN --> HIDE["输出可见 __result* (隐藏项仅内部传递)"]
```

---

## 3. 内置参数契约与全生命周期时序

### 3.1 固定槽位与动态槽位 `[观测事实]`

| 名称 | `parameter_group` | `dynamic` | `semType` / `tupleType` | 说明 |
| :--- | :---: | :---: | :--- | :--- |
| `Expression` | `training` | `false` | `expression` / `string` | 所有表达式原文 `HTuple` |
| `Parse_Message` | `training` | `false` | `string` | `HDevParseErrors` 文本 |
| `HDevelop_XML` | `training` | `false` | `string` | 完整 `<procedure name="Expression">` |
| `__param*` | `execute` | **`true`** | `any`/`double`/`long`/`string` | 无默认输入；保存后不可改类型/范围 |
| `__result*` | `execute` | **`true`** | `any` / `mixed` | 支持右键隐藏、底部 `+` 恢复 |
| `Tool_State` / `Processing_Time` | `execute` | `false` | `tool_state` / `profiling` | 样本 `0.933 ms`（`#3`）、`0.75 ms`（`#8`） |

### 3.2 全生命周期交互时序图

#### 图 ④：时序图（编辑编译与单步求值）

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as merlic_creator.exe
    participant G as hdevenginecpp.dll

    U->>C: 连接上游结果 / 点击 + 新建 __param*
    U->>C: 输入表达式 (CTRL+Space 补全) 或拖拽重排
    C->>G: GenerateProcedureFromXml(Expression)
    G-->>C: HDevelop_XML + Parse_Message (空或错时标红 ×)
    loop 每个执行周期
        C->>G: 调用内存 Expression 过程
        G-->>C: __result*
        C-->>C: 更新结果连接器 + Tool_State=[0; 确定]
    end
```

---

## 4. `6` 大官方示例经典表达式模式（`demonstrate_evaluate_expression.mvapp`） `[观测事实]`

| Tool ID | 自定义名 | 代表性表达式 | 工程技巧 |
| :---: | :--- | :--- | :--- |
| `#3` | `Get image name` | `regexp_match(Current_File_Name, '[^/\\\\]*.png')` | 路径提取文件名 |
| `#5` | `Count colors` | `\|find(Recognized_Color, 'red')\|` | 注意 `find` 无命中返回 `-1` 的长度陷阱 |
| `#6` | `Ratio occupied fuses` | `\|Confidence\|` | 占比与格式化标签 |
| `#7` | `Parity of the color counts` | `['even', 'odd'][Red_Count%2]` | 查表法替代分支 |
| `#8` | `Most frequently color(s)` | `gen_tuple_const` + `replace` + `select_mask` | 函数式字符串拼接与空保护 |
| `#9` | `Arithmetic` | `[0.1:0.1:5]` | 等差向量批计算 |

---

## 5. 官方示例覆盖 `[观测事实]`

全 `37` 份示例中有 **`27` 份**包含本工具（涵盖 `mvapps\`、`recipes\`、`containers\`），是 MERLIC 生态使用率最高的胶水节点。

---

## 6. 底层引擎映射与官方双语手册一致性核对

- **引擎映射**：无 HALCON 图像算子，依赖 `hdevenginecpp.dll` `GenerateProcedureFromXml`（ord `809`）与 `HDevParseErrors`（`ev_3fc52438...`）。
- **手册、`quick_info` 与 26.10 RN 对账**：
  - `manual/en-us`、`manual/zh-cn` 与 `quick_info/zh-cn` 均精确记录 4 种语义类型、不支持反向引用、语法错不改 `Tool_State` 与 `[]` 报错规则；
  - 26.10 `release_notes.html` 记载修复了空表达式错误信息不明确问题；图 2 已证实红色 `×` 与 `Tool_State=[0; 确定]` 解耦表现（具体悬浮提示文案待后续交互展开补采）。

---

## 7. 排错指南（`Tool_State`）与最佳实践

- 命名禁用 `__` 前缀、数字开头、运算符特殊字符及 `133` 个 HDevelop 保留字（如 `min`, `max`, `sum`, `find`, `default`, `type`）。
- 严防空元组 `[]` 参与算术/比较运算；判断元素存在性请用 `sum(x [==] 'red')` 而非裸 `|find(x, 'red')|`。
- 参数类型与范围一旦保存即不可修改；如需变更只能删除重建。
