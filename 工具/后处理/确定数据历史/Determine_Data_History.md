# `Determine_Data_History`（确定数据历史）逆向分析与技术说明

> **工具源文件**：`Determine_Data_History.mvtool`（`15,650` B，SHA-256 `f99345bb14d9c76ede2bb87a3e9513a44bfe2421b0e721438a9059af689cff24`，`halcon_version="26.05.0.1"`，`4` 个过程，`4` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`1 / 37`｜**所属分类**：后处理｜**总览索引**：[后处理属性排序与数据历史专题解析](../后处理属性排序与数据历史专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`4` 个过程签名（含 `_Init` 与 `_UpdateParams`）；`Lower_Bound`/`Upper_Bound` 默认 `'1'`（预设 `[0, 1]`），`Buffer_Size`/`Sample_Limit` 默认 `'1000'`（`1..100000`），`Smoothing` 默认 `'2'`（`min='0.00'`, `max='10.000000'`）。
  - 复用阶段 4 REA 归档 `check_saw_angles.mvapp`（`ev_cc133a13ecdf67de93eff434feda13298b1f1dd110162ca31deafe0d137943c6`）与 `halconcpp.dll`（`ev_e6de4b7c...`）。
  - **阶段 A8a 实机补拍**（`a8a_ddh_live.png`，`200` 节点，**`0.26 毫秒`**）：加载后未按 `F5`/`F6` 前，`数据值` 已显示上游 `[88.756311; 88.84463; 88.593546]`，但**全部统计输出与 `缓冲数据` 仍为空/`0.0`**——直接实证仅在显式执行期间写入缓冲区。
  - **阶段 `R4` 隔离连续 `F6` + `Reset=1` 实测**（`t3_ddh.mvapp`，显式解隐 `Lower_Bound=88.6`、`Upper_Bound=88.8`）：`F6 #1` 写入 `3` 样本（`良百分比=66.6...`、`差百分比=33.3...`），`F6 #3` 累积至 **`当前缓冲长度=9`**（`良百分比=55.5...`、`差百分比=44.4...`）；点击 `Reset` `+` 置 `1` 后立即清空全部统计与缓冲为 `0`/空并**自动将 `重置` 复位为 `0`**；随后 `F6 #4` 重新写入 `3` 样本（`1` 良 `2` 差 → `良百分比=33.3...`、`差百分比=66.6...`）。
  - **阶段 `EXT.AI2` 满载 FIFO 滑窗、平滑降采样与全精度 XML 实证**（`e1_ddh_fifo.mvapp` / `e1_ddh_smooth.mvapp`，设 `Buffer_Size=5, Lower_Bound=88.6, Upper_Bound=88.8` 连续 `3× F6` 注入 `9` 样本并保存读 XML）：**`Current_Buffer_Length=[int:5]`**（精确 FIFO 淘汰最旧 `4` 样本）；**`Percent_Good=[real:40]` / `Percent_Bad=[real:60]`**（**实证 XML 存储类型为 `real` 而非 `<docu>` 标注的 `integer`**！）；`Smoothing=0, Sample_Limit=5` 时 `Processed_Buffer_Data == Buffer_Data`（`5` 元素），切换 **`Smoothing=3, Sample_Limit=3`** 后 `Processed_Buffer_Data` 平滑降采样为 **`3` 元素** `[88.73030853271484, 88.68510437011719, 88.56713104248047]` 且不改变原始 `Buffer_Data` 与统计量（详见 [运行期边界_AI2后端实测与多语言流水线深度解析.md](../../../通用/运行期边界_AI2后端实测与多语言流水线深度解析.md)）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`19` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据输出指标与 `halconcpp.dll` 导出 `TupleMean`、`TupleMedian`、`TupleMin`、`TupleMax`、`TupleDeviation`，推断环形缓冲满后按 FIFO 淘汰最旧样本，再计算统计量、浮点良品率并可选执行高斯平滑与等距降采样。
- **`[未知项]`**：`4` 段 `<xb>` 加密体未解密（`Processed_Buffer_Data` 疑似经 IEEE-754 `float32` 计算再升双精度存储 `[机制级推断]`）。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染纯数值统计面板、默认折叠高级缓冲/平滑参数于 `+` |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Init`、`_UpdateParams`、`<Main>`，维护工具句柄内状态 |
| **工具层** | `Determine_Data_History.mvtool` | 环形历史缓冲、统计量、良率、高斯平滑与降采样 |
| **算子层** | `halconcpp.dll` | 候选 `TupleMean`、`TupleMedian`、`TupleMin`、`TupleMax`、`TupleDeviation` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll (会话句柄状态)"]
    HDev --> Tool["Determine_Data_History.mvtool (4p)"]
    Tool --> HCpp["halconcpp.dll (TupleMean / Median / Min / Max / Deviation)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

在 `F5` 连续运行或 `F6` 单步执行期间，将上游标量/数组 `Data_Value` 写入容量为 **`Buffer_Size`** 的环形缓冲区，实时计算均值、中值、极值、标准差与上下界良率百分比。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`check_saw_angles.mvapp` 中 `#58` 实景（加载态尚未 `F5`/`F6` 写入缓冲）

![Determine_Data_History 实机界面](./images/a8a_ddh_live.png)

实测现象：上游 `测量段到段 -> 角度` 已传入 `[88.756311; 88.84463; 88.593546]`、`缓冲区大小=100`，但未触发 `F5`/`F6` 故 `平均值/中值/最小值/最大值/标准偏差` 均为 `0.0`、`缓冲数据` 为空；`Tool_State=[0; 确定]`；耗时 **`0.26 毫秒`**（XML 存档 `3.314 ms`）；下游连接 3 个 `Format Numb... (评估表达式)` 节点。

#### 图 2b：`R4` 隔离连续执行 `F6 #3` 缓冲累积实景（`当前缓冲长度=9`）

![Determine_Data_History R4 F6 第3步缓冲累积](./images/r4_ddh_f6_step3.png)

#### 图 2c：`R4` 隔离点击 `Reset` 清空后再执行 `F6 #4` 实景

![Determine_Data_History R4 重置后 F6 重新累积](./images/r4_ddh_reset_after.png)

`R4` 连续单步演进观测（`Lower_Bound=88.6`、`Upper_Bound=88.8`、`Buffer_Size=100`，全过程 `Tool_State=[0; 确定]`）：

| 步骤 | 输入 `数据值`（3 路角度） | `当前缓冲长度` | `平均值` / `中值` | `最小` / `最大` / `标准差` | `良百分比` / `差百分比` | `重置` / 耗时 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **`F6 #1`** | `[88.677779; 88.65965; 88.406069]`（2 良 1 差） | **`3`** | `88.5...` / `88.6...` | `88.4...` / `88.6...` / `0.15...` | **`66.6...`** / **`33.3...`** | `0` / `0.32 ms` |
| **`F6 #3`** | `[89.037643; 88.3347; 88.582936]`（累计 9 样本） | **`9`** | `88.6...` / `88.6...` | `88.3...` / `89.0...` / `0.20...` | **`55.5...`** / **`44.4...`** | `0` / `0.29 ms` |
| **`Reset=1`（执行前）** | 点击 `ParameterQuickIncrease.Reset` 触发 `_UpdateParams` | **`0`** | `0` / `0` | `0` / `0` / `0` | `0` / `0` | **自动回 `0`** / `0.84 ms` |
| **`Reset` 后 `F6 #4`** | `[88.714048; 88.900477; 88.868628]`（1 良 2 差） | **`3`** | `88.8...` / `88.8...` | `88.7...` / `88.9...` / `0.09...` | **`33.3...`** / **`66.6...`** | `0` / `0.30 ms` |

### 2.3 环形缓冲状态机原理

#### 图 ②：环形历史缓冲与平滑/降采样状态机原理图

```mermaid
stateDiagram-v2
    [*] --> Empty: _Init / Reset=1
    Empty --> Appending: F5 或 F6 显式执行
    Appending --> Appending: len <= Buffer_Size 追加 Data_Value
    Appending --> Sliding: len > Buffer_Size 淘汰最旧值
    Sliding --> Stats: 计算 Mean/Median/Min/Max/StdDev/良率
    Appending --> Stats: 计算统计量
    Stats --> Smooth: Smoothing > 0 高斯平滑 -> Processed_Buffer_Data
    Smooth --> Down: Sample_Limit < Buffer_Size 等距降采样
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Determine_Data_History"] --> R{"Reset == 1?"}
    R -- "是" --> Clr["清空历史缓冲并由 _UpdateParams 复位 Reset_Out"]
    R -- "否" --> Run{"是否为 F5 / F6 显式执行?"}
    Run -- "否" --> Skip["不追加新样本, 维持当前统计"]
    Run -- "是" --> Push["追加 Data_Value 并按 Buffer_Size 滑窗截断"]
    Push --> St["输出统计值 + 良率百分比 + Buffer_Data + Processed_Buffer_Data"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `4` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Determine_Data_History` | `public` | — | — | `ToolHandle, Data_Value, Buffer_Size, Lower_Bound, Upper_Bound, Reset, Smoothing, Sample_Limit` | `Average, Median, Minimum, Maximum, Standard_Deviation, Percent_Good, Percent_Bad, Buffer_Data, Processed_Buffer_Data, Current_Buffer_Length` |
| `Determine_Data_History_Info` | `public` | — | — | — | `Version, Configuration, Training` |
| `Determine_Data_History_Init` | `public` | — | — | `ToolHandle` | — |
| `Determine_Data_History_UpdateParams` | `public` | — | — | `ToolHandle, UpdatedParameterName, Lower_Bound, Upper_Bound, Reset` | `Lower_Bound_Out, Upper_Bound_Out, Reset_Out` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 范围 / 预设 |
| :--- | :--- | :---: | :--- | :--- |
| `Data_Value` | 数据值 | `ic` | `integer\|real` / `number` | `mv=optional` |
| `Buffer_Size` | 缓冲区大小 | `ic` | `integer` / `integer` | `'1000'`（`1..100000`） |
| `Lower_Bound` / `Upper_Bound` | 下边界 / 上边界 | `ic` | `integer\|real` / `number` | 均 `'1'`（预设 `0\|1`） |
| `Reset` | 重置 | `ic` | `integer` / `condition` | `'0'` |
| `Smoothing` | 平滑 | `ic` | `integer\|real` / `number` | `'2'`（`0.00..10.000000`） |
| `Sample_Limit` | 样本限制 | `ic` | `integer` / `integer` | `'1000'`（`1..100000`） |
| `Average` / `Median` / `Minimum` / `Maximum` / `Standard_Deviation` | 平均值 / 中值 / 最小值 / 最大值 / 标准偏差 | `oc` | `real` | 统计标量 |
| `Percent_Good` / `Percent_Bad` | 良百分比 / 差百分比 | `oc` | `<docu>` 标 **`integer`** | **实测输出浮点小数**（`66.6...`/`33.3...`/`55.5...`/`44.4...`） |
| `Buffer_Data` / `Processed_Buffer_Data` | 缓冲数据 / 已处理的缓冲数据 | `oc` | `integer\|real` / `number` | `mv=true` |
| `Current_Buffer_Length` | 当前缓冲长度 | `oc` | `integer` | 当前样本数 |

### 3.3 全生命周期交互时序图

#### 图 ④：初始化、重置联动与显式运行写入时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Determine_Data_History.mvtool

    Host->>HDev: _Info() + _Init(ToolHandle)
    opt 修改上下界或触发重置
        Host->>HDev: _UpdateParams(ToolHandle, UpdatedParameterName, Lower, Upper, Reset)
        MV-->>Host: Lower_Bound_Out / Upper_Bound_Out / Reset_Out
    end
    loop 仅 F5 / F6 执行期追加
        Host->>HDev: Determine_Data_History(ToolHandle, Data_Value, ...)
        MV-->>Host: 统计指标 + Buffer_Data + Processed_Buffer_Data
    end
```

## 4. 特殊机制：Smoothing 与 Sample_Limit 协作

- `Smoothing` 设为 `0` 时禁用高斯平滑；仅当 `Sample_Limit < Buffer_Size` 且当前缓冲超过 `Sample_Limit` 时触发等距降采样，默认两者皆为 `1000` 故默认不降采样。

## 5. 官方示例工程拆解

- **`check_saw_angles.mvapp`**（`ev_cc133a13...`，`#58`）：接 `#57 Measure_Segment_To_Segment` 3 组锯齿角度（`[88.756, 88.845, 88.594]`），`Buffer_Size=100`、`Smoothing=2`、`Sample_Limit=1000`，下游连接 `3` 个 `Evaluate_Expression` 格式化展示统计值；实机未运行态 **`0.26 ms`**。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::TupleMean` / `TupleMedian` / `TupleMin` / `TupleMax` / `TupleDeviation` | `halconcpp.dll` | 统计量计算 |

### 6.2 官方手册 + `.mvtool` + `.qm` 对账表

| 核对项 | 官方来源 | 实测真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **写入触发条件** | 手册称仅 `F5`/`F6` 写入 | `a8a_ddh_live.png` 加载态全 `0.0` / 空缓冲；`F6 #1/#3` 依次累积至 `3/9` | **实机印证** |
| **`Reset` 与良率类型** | `<docu>` 标 `Percent_Good/Bad` 为 `integer` | `Reset` 瞬时清空缓冲为 `0` 并自复位；百分比实测输出小数 `66.6...` | **`<docu>` 类型偏差** |
| **示例命中** | `check_saw_angles.mvapp` | `1 / 37` | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 调试阶段改完参数后发现统计仍为 `0.0` 属正常行为，需按 `F6` 单步或 `F5` 连续运行才能向缓冲写入数据；
- 若在 `Frontend` 图表中绘图，建议把 `Sample_Limit` 调至 `100..500` 以减轻界面刷新与通信带宽压力。
