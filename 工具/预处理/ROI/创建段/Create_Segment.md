# `Create_Segment`（创建段）逆向分析与技术说明

> **工具源文件**：`Create_Segment.mvtool`（`15,945` B，SHA-256 `12bbb2f3da55413c779f4631db4fbae2007c2573706a23e209718d02b366acad`，`halcon_version="26.05.0.1"`，`4` 个过程，`4` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → ROI｜**总览索引**：[ROI创建与转换专题解析](../ROI创建与转换专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约与 `4` 过程双向同步骨架。
  - **重大实机发现**（`a7b_csg_default.png`，`207` 节点，**`0.36 毫秒`**）：`<docu>` 声明 **`Y_Start` 默认值 `'100'`**，但实机插入时 **`Y 轴起点` 实际显示为 `200`**（线段从 `(200, 200)` 连至 `(400, 300)`，与 `_Init` 初始构造行为一致，偏离 `<docu>` 注解）。
  - `26.10.0` `release_notes.html` 覆盖 `ROI` 工具类别空参数修复。
  - 复用 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）；官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`9` 条）核验。
- **`[机制级推断]`**：依据 `MERLICHelper.hdpl` 内部过程列表，推断 `_Init` / `_UpdateParams` 经 `Me_insert_line` / `Me_get_line` / `Me_modify_line` 完成线段 ROI 构造与同步。
- **`[未知项]`**：`4` 段 `<xb>` 加密体未解密；未实测起终点完全重合（零长线段）时的行为。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染蓝色有向线段 ROI 与 4 个端点坐标栏 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Init` / `_UpdateParams` / `<Main>` |
| **工具层** | `Create_Segment.mvtool` | 线段起终点双向同步 |
| **辅助库** | `MERLICHelper.hdpl` | 候选 `Me_insert_line` / `Me_get_line` / `Me_modify_line` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Create_Segment.mvtool (4p)"]
    Tool --> Helper["MERLICHelper.hdpl (Me_*_line)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

创建由起点 **`(X_Start, Y_Start)`** 与终点 **`(X_End, Y_End)`** 定义的一个或多个**段 ROI**，支持画布拖动端点与数值输入双向同步。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`adapt_brightness_for_measuring.mvapp` 中临时插入默认态（`0/37` 补拍，实证 `Y 轴起点=200`）

![Create_Segment 实机界面](./images/a7b_csg_default.png)

实测配置：`X 轴起点=200.0`、**`Y 轴起点=200`**（`<docu>` 标 `'100'`！）、`X 轴终点=400.0`、`Y 轴终点=300.0`；`Tool_State=[0; 确定]`；耗时 **`0.36 毫秒`**。

### 2.3 双向同步原理

#### 图 ②：线段起终点与 ROI 双向同步原理图

```mermaid
flowchart LR
    Drag["画布拖拽起点 / 终点 / 线段"] --> Up["Create_Segment_UpdateParams"]
    Num["修改 X_Start / Y_Start / X_End / Y_End (0..10000)"] --> Up
    Up --> Sync["双向输出 4 坐标 *_Out 与 ROI_Out"]
    Sync --> Out["主过程输出 Segment (12-tuple roi, mv=true)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["插入 Create_Segment"] --> Init["Create_Segment_Init (实测起点 200,200 -> 终点 400,300)"]
    Init --> E{"参数或 ROI 变更?"}
    E -- "是" --> U["Create_Segment_UpdateParams 同步"]
    E -- "否" --> R["Create_Segment 输出 Segment ROI"]
    U --> R
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `4` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Create_Segment` | `public` | `Image` | — | `ToolHandle, ROI, X_Start, Y_Start, X_End, Y_End` | `Segment` |
| `Create_Segment_Info` | `public` | — | — | — | `Version, Configuration, Training` |
| `Create_Segment_Init` | `public` | — | — | `ToolHandle` | `ROI_Out` |
| `Create_Segment_UpdateParams` | `public` | — | — | `ToolHandle, ROI, X_Start, Y_Start, X_End, Y_End, UpdatedParameterName` | `ROI_Out, X_Start_Out, Y_Start_Out, X_End_Out, Y_End_Out` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | `<docu>` 默认值 vs 实测 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte` / `image` | `mc=false` |
| `ROI` | `ROI` | `ic` | `integer\|real\|string` / `roi` | `mv=true` |
| `X_Start` | `X 轴起点` | `ic` | `integer\|real` / `coordinates.x` | `'200'`（实测 `200.0`，`0..10000`） |
| `Y_Start` | `Y 轴起点` | `ic` | `integer\|real` / `coordinates.y` | **`'100'`** vs **实测 `200`** |
| `X_End` | `X 轴终点` | `ic` | `integer\|real` / `coordinates.x` | `'400'`（实测 `400.0`，`0..10000`） |
| `Y_End` | `Y 轴终点` | `ic` | `integer\|real` / `coordinates.y` | `'300'`（实测 `300.0`，`0..10000`） |
| `Segment` | 段 | `oc` | `integer\|real\|string` / `roi` | `mv=true` |

### 3.3 全生命周期交互时序图

#### 图 ④：初始化、双向同步与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Create_Segment.mvtool

    Host->>HDev: Create_Segment_Info() + Create_Segment_Init(ToolHandle)
    MV-->>Host: 返回初始 ROI_Out
    opt 修改起终点或拖拽线段
        Host->>HDev: Create_Segment_UpdateParams(ToolHandle, ROI, X1, Y1, X2, Y2, UpdatedParameterName)
        MV-->>Host: ROI_Out + 4 个 *_Out
    end
    loop 每帧运行
        Host->>HDev: Create_Segment(Image, ToolHandle, ROI, X1, Y1, X2, Y2)
        MV-->>Host: Segment + Tool_State
    end
```

## 4. 特殊机制：`_Init` vs `<docu>` 默认值漂移

- `Create_Segment_Init` 实测初始化起点 `Y=200`（见 `a7b_csg_default.png` 顶栏与斜线段起点），而非 `<docu>` 标称的 `'100'`。

## 5. 临时内存态实测案例

- 基于 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）插入默认态，耗时 **`0.36 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选内部过程（经 `audit_internal_procs.json` 核验）

| 符号 | 所属库 | 推断角色 |
| :--- | :--- | :--- |
| `Me_insert_line` / `Me_get_line` / `Me_modify_line` | `MERLICHelper.hdpl` | 构造、解析与更新线段 ROI 12 元组 |

### 6.2 官方手册 + `.mvtool` + `release_notes.html` 对账表

| 核对项 | 官方来源 | 实测真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **`Y_Start` 默认值** | `<docu>` 标 `'100'` | 实机插入 UI 显 **`200`** | **`<docu>` 与 `_Init` 不一致** |
| **`26.10.0` RN** | `release_notes.html` | ROI 类别空参数更新缺陷修复 | 已核验 |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |

## 7. 排错指南与工程最佳实践

- 常用于向 [`Measure_Segment_To_Segment`](../../../处理/综合测量/测量段到段/Measure_Segment_To_Segment.md)、[`Measure_Segment_To_Point`](../../../处理/综合测量/测量段到点/Measure_Segment_To_Point.md) 或 [`Measure_Circle_To_Segment`](../../../处理/综合测量/测量圆到段/Measure_Circle_To_Segment.md) 提供人工/公式定义的基准轴线。
