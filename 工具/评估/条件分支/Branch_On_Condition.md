# `Branch_On_Condition`（条件分支）逆向分析与技术说明

> **工具源文件**：**Creator 内置控制流工具（无 `.mvtool` 文件，`tools_zh_CN.qm` 命中 `0` 次）**｜**所属分类**：评估（Evaluation）  
> **官方示例命中**：**`3 / 37`**（`adapt_brightness_for_measuring.mvapp`、`check_correct_filling_in_3d_height_images.mvapp`、`measure_distance_to_center_led.mvapp`）  
> **共享底座**：[表达式与条件编辑引擎底座深度解析.md](../../../通用/表达式与条件编辑引擎底座深度解析.md) ｜ **兄弟工具**：[Evaluate_Expression.md](../评估表达式/Evaluate_Expression.md)

---

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - 安装目录 `102` `.mvtool` 中无本工具，`tools_zh_CN.qm` 命中 `0` 次；在 `ToolFlow` 中以**八角切角/折角造型**与虚线触发边呈现。
  - 复用阶段 1 REA 归档：`adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`，`7→7` 唯一节点，无工具子目录）与 `hdevenginecpp.dll`（`ev_3fc52438...`，仅 ord `809` `GenerateProcedureFromXml` 被调用）。
  - 实测 `merlic_program.xml` 存在 **3 个输出 `TriggerParameter`**：`Condition`、`Default` 与 `Default_Trigger`（Tool `#2` 中 `Default_Trigger` 实连 `#3 Rotate_Image.Trigger_`）。
  - 官方 `manual/en-us`、`manual/zh-cn` 与 `quick_info/zh-cn`（`branch_on_condition.html`）已对账；26.10 `release_notes.html` 无直接提及。
- **`[机制级推断]`**：`hdevenginecpp.dll` 动态编译条件为 `Expression` 过程，宿主执行后按 **“全部元素均为 `1`（严格真值）”** 判别发射 `Condition` 或兜底 `Default` 触发事件，并标记未激活支路供 `ToolFlow` 灰显。
- **`[未知项]`**：当两条分支的数据线**共同汇聚**至同一下游工具端口（如 `adapt_brightness_for_measuring.mvapp` 中 `#5` 与 `#6` 同时连向 `#7.Image`）时，调度器内部在多源边上的锁/有效值仲裁代码实现（宿主受 AxProtector 加壳保护）。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **编辑与编译层** | `merlic_creator.exe`（`View::ToolBoardMainAreaCondition`） | 提供 `View::ExpressionEditTextEdit` 与 `CTRL+Space` 补全、动态增删 `__param*`、持久化 `Expression`/`HDevelop_XML` |
| **编译引擎层** | `hdevenginecpp.dll` | 经 ord `809` `GenerateProcedureFromXml` 将单条条件表达式编译为内存过程并填充 `HDevParseErrors` |
| **调度器层** | `merlic_creator.exe` / `merlic_rte.exe` | 求值 `__result`、互斥触发 `Condition` 或 `Default` 支路、灰显未执行节点 |

#### 图 ①：架构图（动态表达式编译与触发路由架构）

```mermaid
flowchart LR
    UI["ExpressionEditTextEdit\n(动态 __param* + 条件串)"] --> GEN["hdevenginecpp.dll\nGenerateProcedureFromXml (ord 809)"]
    GEN --> XML["HDevelop_XML / Parse_Message"]
    XML --> EXEC["运行时求值 -> __result"]
    EXEC --> GATE{"布尔真值门控"}
    GATE -- "全部元素 == 1" --> C["Condition 触发支路"]
    GATE -- "其余 / 错误 / 空" --> D["Default 触发支路"]
    EXEC --> DEF["Default_Trigger (常发)"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

**在 `ToolFlow` 中根据动态编译的单条布尔条件表达式互斥触发 `Condition`（条件为真）或 `Default`（其余一切情况，含假值/空/无效/报错）两条分支，驱动条件式视觉流程编排。**

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`adapt_brightness_for_measuring.mvapp` Tool `#2` 实景（`Default` 绿盾激活）

![Branch_On_Condition 实景工作区与三触发连接器](./images/01_increase_brightness.png)

实机像素级核验彻底厘清了触发连接器布局：
- `BottomArea` 从左到右依次为：**`条件` (`Condition`)** → **`默认` (`Default`，实测亮绿盾牌勾号激活)** → **`Result` (`0`)** → **`工具状态` (`[0; 确定]`)** → `+`，而 **`默认触发器` (`Default_Trigger`)** 位于最右侧并实连 `Constant Image`（`Rotate_Image`）；
- 左侧 `ToolFlow` 卡片呈八角切角形，底边渲染 3 个触发圆点及 3 条虚线箭头；状态栏耗时仅 **`0.05 ms`**。

### 2.3 核心约束、真值收敛模型与原理

#### 图 ②：原理图（`__result` 布尔收敛与三触发端口语义）

```mermaid
flowchart LR
    R["__result 求值输出"] --> C1{"标量 == 1\n或元组全为 1?"}
    C1 -- "是" --> T["激活 Condition 盾牌\n(Default 非活动)"]
    C1 -- "否 (0 / 浮点非1 / [1;2] / [] / 语法错)" --> F["激活 Default 盾牌\n(Condition 非活动)"]
    R -. "工具执行完成即发射" .-> DT["Default_Trigger (独立常发)"]
```

- **元组退化陷阱**：若写 `Condition := Parameter` 且运行时 `Parameter` 变为 `[1; 2]`，条件立刻判为无效并静默走 `Default` 分支（无停机报错）！应改为显式标量比较如 `Parameter[0] > 0`。
- **语法错与 `Tool_State` 解耦**：空条件或语法错会让卡片整块变红并在 `Parse_Message` 记录错误，但 `Tool_State` 仍返回 `[0; 确定]` 且 `Default` 照常触发。

### 2.4 流程拓扑推演

#### 图 ③：流程图（`adapt_brightness_for_measuring.mvapp` 实测分支汇聚）

```mermaid
flowchart TD
    T2["Tool #2 Branch_On_Condition\n(expr: Increase_Brightness)"] -. "Default_Trigger" .-> T3["Tool #3 Rotate_Image"]
    T2 -. "Condition" .-> T5["Tool #5 Adapt_Brightness (Increase)"]
    T2 -. "Default" .-> T6["Tool #6 Adapt_Brightness (Keep)"]
    T3 --> T5
    T3 --> T6
    T5 --> T7["Tool #7 Measure_Circle"]
    T6 --> T7
    T7 -- "Radius" --> T8["Tool #8 Branch_On_Condition ('Circle Found')"]
```

---

## 3. 内置参数契约与全生命周期时序

### 3.1 参数 / 结果与 `merlic_program.xml` 槽位 `[观测事实]`

| 名称 | `parameter_group` | `dynamic` | 语义/类型 | 实测值与说明 |
| :--- | :---: | :---: | :--- | :--- |
| `Expression` | `training` | `false` | `expression` / `string` | 单条条件（如 `Increase_Brightness` 或 `Radius = []`） |
| `Parse_Message` | `training` | `false` | `string` | 编译诊断文本 |
| `HDevelop_XML` | `training` | `false` | `string` | 动态生成的 XML 过程（如 `__result:=__param = []`） |
| `__param*` | `execute` | `true` | `any`/`double`/`long`/`string` | 无默认参数；保存后语义类型与范围锁定不可改 |
| `__result`（`Result`） | `execute` | `true` | `any` / `mixed` | 原始求值结果（`0`），可连下游或右键隐藏 |
| `Condition` / `Default` / `Default_Trigger` | `execute` | `false` | `TriggerParameter` | 互斥二选一分支触发 + 固有标准触发 |
| `Tool_State` / `Processing_Time` | `execute` | `false` | `tool_state` / `profiling` | XML 样本 `0.35 ms` / 实机 `0.05 ms` |

### 3.2 全生命周期交互时序图

#### 图 ④：时序图（编译条件、执行分支与灰显标记）

```mermaid
sequenceDiagram
    participant U as 用户 / 工程师
    participant C as merlic_creator.exe
    participant G as hdevenginecpp.dll
    participant D as 调度器与下游支路

    U->>C: 输入条件串并添加 __param*
    C->>G: GenerateProcedureFromXml(Expression)
    G-->>C: HDevelop_XML + Parse_Message
    loop 每个执行周期
        C->>G: 执行编译后的 Expression 过程
        G-->>C: __result
        alt __result == 1 (或元组全为 1)
            C->>D: 发射 Condition + Default_Trigger
            D-->>C: 跳过 Default 支路 (启用灰显选项时标记)
        else 其他情况 / 无效 / 报错
            C->>D: 发射 Default + Default_Trigger
            D-->>C: 跳过 Condition 支路
        end
    end
```

---

## 4. 特殊机制：与 `Evaluate_Expression` 关键差异

| 维度 | `Branch_On_Condition` | `Evaluate_Expression` |
| :--- | :--- | :--- |
| 表达式行数 | 单条条件 | 多行表达式（支持拖拽重排、引用前序结果） |
| 触发器输出 | `Condition` + `Default` + `Default_Trigger`（`3` 个） | 仅 `Default_Trigger`（`1` 个） |
| `ToolFlow` 外观 | 八角切角形 + 虚线分支边 | 标准矩形 |
| 示例命中 | `3 / 37` | `27 / 37` |

---

## 5. 官方示例拆解 `[观测事实]`

在 `adapt_brightness_for_measuring.mvapp`（REA `ev_c6157ffb...`）中同时包含 `#2`（开关 `Increase_Brightness` 控制调亮分支）与 `#8 Circle Found`（`Radius = []` 检测测量圆是否成功），展示“前置配置分支 + 后置检测回退分支”两种典型编排。

---

## 6. 底层引擎映射与官方双语手册一致性核对

- **引擎映射**：无 HALCON 图像处理算子，依赖 `hdevenginecpp.dll` `GenerateProcedureFromXml`（ord `809`）与 `HDevParseErrors`（`ev_3fc52438...`）。
- **手册对账**：
  - `manual/zh-cn` `branch_on_condition.html` 存在拼写笔误：**`此分支触发器会在条件为 ture 时发送触发器`**（`ture` 应为 `true`）；
  - 手册正文仅重点说明 `Condition` 与 `Default` 两个分支触发器，未在简表中强调 XML 中同时存在实连下游的 **`Default_Trigger`**；
  - `quick_info/zh-cn` 语义与实机完全吻合；26.10 `release_notes.html` 无直接变更。

---

## 7. 排错指南（`Tool_State`）与最佳实践

- 空条件/语法错误不修改 `Tool_State`（仍为 `[0; 确定]`），排障必须看 **`ToolFlow` 整块红色高亮**与 **`Parse_Message`**。
- 强烈建议在 `编辑 -> 设定 -> 显示选项` 中勾选 **“突出显示未执行的工具”**，便于调试被跳过的支路。
- 参数命名避开 `__` 前缀、数字开头与 `133` 个 HDevelop 保留字；判断非空元组优先用 `|x| > 0` 或 `x != []`。
