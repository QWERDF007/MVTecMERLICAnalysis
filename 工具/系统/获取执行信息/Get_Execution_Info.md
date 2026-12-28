# `Get_Execution_Info`（获取执行信息）逆向分析、底层原理与技术说明

> **类别**：系统（System）｜**源文件**：`Get_Execution_Info.mvtool`（`14,307` B，SHA-256 `fc49e2afae6124a3ecfaff5b89125efa6951c502d60e575a983c3fe66088f94e`，`halcon_version="26.05.0.1"`，`5` 过程 / `5` `<xb>`）  
> **示例命中**：`0 / 37`（无随附 `.mvapp` 示例，本批在只读 Creator 会话补拍默认面板）  
> **官方资料**：`help\manual\{en-us,zh-cn}\Content\Tool_reference\System\get_execution_info.html` 与 `help\quick_info\{en-us,zh-cn}\Content\Tools\Get_execution_info\`。  
> **同族工具**：[Delay_Execution.md](../延迟执行/Delay_Execution.md)｜[系统与文件访问工具专题解析.md](../系统与文件访问工具专题解析.md)

---

## 0. 实证边界声明

| 证据类别 | 实证范围 |
| :--- | :--- |
| **`[观测事实]`** | `Get_Execution_Info.mvtool` 全部 `5` 个公开过程（含罕见 **`_Open`** 钩子与双 `*_Info` 命名特例）与 `<docu>`；`tools_zh_CN.qm` 全量 `13` 词条；双语手册与 `quick_info`；`halconcpp.dll`（`ev_e6de4b7c...`）与 `merlic_creator.exe`（`ev_edecf7c2...`）导出/导入核验；`26.10.0` `release_notes.html` `0` 点名；Creator 只读实机面板 `a8b_gei_default.png`。 |
| **`[机制级推断]`** | `<xb>` 过程体内部在 `ToolHandle` 状态字典中维护周期计数器与上一帧时间戳，配合 `CountSeconds`、`GetSystemTime` 与 `TupleRand` 计算耗时差值与随机数，并通过 `_Open` 在打开 MVApp 时清零/重置内部状态；与 `Delay_Execution` 同源采用加载/编辑态跳过语义。 |
| **`[未知项]`** | 全部 `5` 段过程体均为 `<xb>` 加密；`_Open` 钩子的精确调用时机及 `Duration_Since_Start_Time` 解析三种 `Time_Format` 字符串的内部格式容错逻辑未动态实测（本轮未运行 `F5`/`F6`）。 |

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 在打开 MVApp 时调用 `_Open`，仅在 `F5`/`F6` 执行周期触发主过程计步；经 `hdevenginecpp.dll`（`ev_3fc52438...`）驱动。 |
| **工具契约层** | `Get_Execution_Info.mvtool`（`5` 过程） | 暴露 `Time_Format`、`Start_Time`、`Reset` 输入与 `Counter`、`Time`、`Duration_Of_Last_Cycle`、`Random_Number`、`Duration_Since_Start_Time` 输出。 |
| **底层视觉库** | `halconcpp.dll`（`ev_e6de4b7c...`） / OS 时钟 | 提供高分辨率计秒（`CountSeconds`）、系统时间（`GetSystemTime`）与伪随机数（`TupleRand`）。 |

```mermaid
flowchart LR
    H["merlic_creator.exe / merlic_rte.exe (F5/F6 执行调度)"] --> E["hdevenginecpp.dll (ev_3fc52438...)"]
    E --> T["Get_Execution_Info.mvtool (5p / 含 _Open)"]
    T --> K["halconcpp.dll (CountSeconds / GetSystemTime / TupleRand)"]
    K --> O["Counter / Time / Last_Cycle / Random / Since_Start"]
```

---

## 2. 功能定位、实景界面与核心算法原理

**一句话定位**：在 `F5` 单步 / `F6` 连续运行期间统计执行次数、采集格式化时间戳、测算整图周期耗时或夹逼测量局部工具组执行时长，并可输出供动态延迟/压测使用的随机数。

### 2.1 实机默认面板（`0/37` 只读会话补拍）

![Get_Execution_Info 默认面板](./images/a8b_gei_default.png)

实机观测（`a8b_gei_default.png`，`225` UIA 节点，**`0.40 ms`**，`工具状态=[0; 确定]`）：
- 顶部默认 `时间格式=简化`、`开始时间=0`；
- 底部实测 **`计数器=0`**、`上一周期持续时间=0.0`、`自开始时间以来的持续时间=0.0`，但 **`时间` 已实时填入简化格式时间戳（`20261228_15...`）**——说明插入初始化虽不递增计数器与耗时统计，仍会采样显示当前系统时间戳。

### 2.2 双节点分段计时拓扑原理图

```mermaid
flowchart LR
    UP["上游工具"] --> G1["Get_Execution_Info #1 (前置打点)"]
    G1 -- "Default_Trigger -> Trigger_" --> TARGET["待测工具 / 工具组"]
    G1 -- "Time -> Start_Time" --> G2["Get_Execution_Info #2 (后置打点)"]
    TARGET -- "Default_Trigger -> Trigger_" --> G2
    G2 --> DT["Duration_Since_Start_Time = T2 - T1 (毫秒/秒)"]
```

### 2.3 核心执行与 `Reset` 自复位流程图

```mermaid
flowchart TD
    S["触发执行 (仅 F5 / F6 生效; 加载与改参不计步)"] --> RST{"Reset == 1 ?"}
    RST -- "是" --> CLR["清零 Counter / 耗时累计, Reset_Out 回弹 0"]
    RST -- "否" --> INC["Counter = Counter + 1"]
    CLR --> TIME["读取当前高精度时间并按 Time_Format 格式化"]
    INC --> TIME
    TIME --> DIFF["计算 Duration_Of_Last_Cycle 与 Duration_Since_Start_Time"]
    DIFF --> RND["生成 Random_Number (real)"]
    RND --> OUT["输出 5 项执行统计指标"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `5` 个公开过程签名

| # | 过程名 | `access` | 签名 | 特殊性说明 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Get_Execution_Info` | `public` | `ic:(ToolHandle,Time_Format,Start_Time,Reset)` → `oc:(Counter,Time,Duration_Of_Last_Cycle,Random_Number,Duration_Since_Start_Time)` | **主过程本身以 `_Info` 结尾**（全 `102` `.mvtool` 唯一） |
| 2 | `Get_Execution_Info_Info` | `public` | `∅` → `oc:(Version,Configuration,Training)` | **双 `*_Info` 特例**（贡献 `103` 个 `*_Info` 过程中的多余 1 个） |
| 3 | `Get_Execution_Info_Init` | `public` | `ic:(ToolHandle)` → `∅` | 句柄初始化 |
| 4 | `Get_Execution_Info_Open` | `public` | `ic:(ToolHandle)` → `∅` | **罕见 `_Open` 生命周期钩子**（阶段 8 全 `44` 工具唯一） |
| 5 | `Get_Execution_Info_UpdateParams` | `public` | `ic:(ToolHandle,UpdatedParameterName,Reset)` → `oc:(Reset_Out)` | 配合 `Reset` 自复位回弹 `0` |

### 3.2 主过程全端口矩阵（`9` 个参数，对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 参数名 | `.qm` 中文名 | `type` / `sem_type` | 默认值 / 枚举 |
| :---: | :--- | :--- | :--- | :--- |
| `ic` | `ToolHandle` | `ToolHandle` | `[integer]` / `tool_handle` | — |
| `ic` | `Time_Format` | `时间格式` | `[string]` / `string` | `'simplified'`（`simplified` \| `ISO-8601` \| `relative`） |
| `ic` | `Start_Time` | `开始时间` | `[string]` / `string` | `'0'` |
| `ic` | `Reset` | `重置` | `[integer]` / `condition` | `'0'`（置 `1` 触发自复位） |
| `oc` | `Counter` | `计数器` | `[integer]` / `integer` | 累计执行次数 |
| `oc` | `Time` | `时间` | `[string]` / `string` | 按 `Time_Format` 格式化 |
| `oc` | `Duration_Of_Last_Cycle` | `上一周期持续时间` | `[real]` / `real` | 相邻两次执行间隔 |
| `oc` | `Random_Number` | `随机数` | `[real]` / `real` | 可直连 `Delay_Execution.Milliseconds` |
| `oc` | `Duration_Since_Start_Time` | `自开始时间以来的持续时间` | `[real]` / `real` | 相对 `Start_Time` 的耗时差 |

### 3.3 全生命周期时序图

```mermaid
sequenceDiagram
    autonumber
    participant Host as merlic_creator.exe
    participant Tool as Get_Execution_Info.mvtool
    participant HAL as halconcpp.dll

    Host->>Tool: Get_Execution_Info_Info()
    Tool-->>Host: Version / Configuration / Training
    Host->>Tool: Get_Execution_Info_Init(ToolHandle)
    Host->>Tool: Get_Execution_Info_Open(ToolHandle)
    opt 用户点击 Reset = 1
        Host->>Tool: Get_Execution_Info_UpdateParams(ToolHandle, "Reset", 1)
        Tool-->>Host: Reset_Out = 0 (自复位)
    end
    Note over Host,Tool: 仅 F5 连续运行或 F6 单步运行触发计数与计时
    Host->>Tool: Get_Execution_Info(ToolHandle, Time_Format, Start_Time, Reset)
    Tool->>HAL: CountSeconds / GetSystemTime / TupleRand
    HAL-->>Tool: 时间戳与随机数
    Tool-->>Host: Counter, Time, Duration_*, Random_Number
```

---

## 4. 三种 `Time_Format` 对比

| `Time_Format` | `.qm` 中文 | 官方手册示例值 | 适用场景 |
| :--- | :--- | :--- | :--- |
| `simplified`（默认） | `简化` | `20200414_094941_108` | 无冒号/特殊字符，可直接拼入归档文件名 |
| `ISO-8601` | `ISO-8601` | `2020-04-14T09:49:41,108` | 标准化日志、跨系统报文交换 |
| `relative` | `相对` | `1586850581108.0` | Unix 纪元毫秒数，适合数值差值运算 |

---

## 5. 内存态测试案例（`0/37` 官方示例未命中）

- 在只读会话中通过工具库搜索插入 `Get_Execution_Info`，实测 **`0.40 ms`**、`Tool_State=[0; 确定]`，`计数器=0`、两项持续时间为 `0.0`，`时间` 已即时显示简化时间戳 `20261228_15...`。

---

## 6. 底层算子映射与官方手册 / `.qm` 一致性核对

- **候选 HALCON C++ 符号（`halconcpp.dll` `ev_e6de4b7c...` 已命中）**：`CountSeconds`、`GetSystemTime`、`TupleRand`。
- **手册与 `.qm` 核对**：双语 `get_execution_info.html` 与 `quick_info` 描述一致（均强调双节点触发串联测时）；`.qm` `13` 词条语义准确无错译；`26.10.0` `release_notes.html` `0` 命中。

---

## 7. 排错指南（`Tool_State`）与工程建议

- **并行工具串扰警示**：用双节点测算某段子流程耗时时，务必串联 `Default_Trigger -> Trigger_` 严格限定先后次序，避免 MERLIC 自动并行调度污染 `Duration_Since_Start_Time`。
- **编辑态不计步**：更改参数或加载工程不会推进 `Counter`，请使用 `F5` / `F6` 验证计数与耗时。

---

## 8. 阶段 A8b 审核校验汇总 `[观测事实]`

| 维度 | 结论 |
| :--- | :--- |
| D1 契约 / D2 符号 | `5/5` 过程（含 `_Open` 与双 `*_Info` 特例）、`9` 主端口；`3/3` 候选 C++ 符号命中 `halconcpp.dll` |
| D3 手册 / D4 `.qm` | 双语手册与 `13` `.qm` 词条核对无错译；`26.10.0` RN `0` 命中 |
| D5–D7 图表与卫生 | `./images/a8b_gei_default.png` 正文独立铺图；`4` 类 Mermaid 图齐全（`0` HTML 标签、`0` 表格内嵌图） |
