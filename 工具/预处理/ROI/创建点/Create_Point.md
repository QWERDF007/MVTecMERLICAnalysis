# `Create_Point`（创建点）逆向分析与技术说明

> **工具源文件**：`Create_Point.mvtool`（`13,316` B，SHA-256 `34c05455a24a5a340442af7cac25aed2e1f78cc52204f823fc049ae572b92706`，`halcon_version="26.05.0.1"`，`4` 个过程，`4` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → ROI｜**总览索引**：[ROI创建与转换专题解析](../ROI创建与转换专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约与 `4` 过程双向同步骨架（含 `_Init` 与 `_UpdateParams`）。
  - `26.10.0` `release_notes.html` 明确修复 `ROI` 工具类别传入空参数时返回旧 ROI 结果的问题（例举 `Create Circle`）。
  - 复用 `halconcpp.dll`（`ev_e6de4b7c...`）与 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）；阶段 A7b 实机补拍（`a7b_cpt_default.png`，`193` 节点，`X=200.0`, `Y=200.0`, `Tool_State=[0; 确定]`, **`0.38 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`7` 条）核验。
- **`[机制级推断]`**：依据 `MERLICHelper.hdpl` 内部过程列表，推断 `_Init` / `_UpdateParams` 经 `Me_insert_point` / `Me_get_point` / `Me_modify_point` 实现画布点拖拽与数值框 `X`/`Y` 双向联动。
- **`[未知项]`**：`4` 段 `<xb>` 加密体未解密；未实测越出 `0..3000` 坐标或传入多点元组时的 UI 表现。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染蓝色十字点 ROI 与 `X`/`Y` 输入框 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Init` / `_UpdateParams` / `<Main>` |
| **工具层** | `Create_Point.mvtool` | 点 ROI 与数值坐标双向同步 |
| **辅助库** | `MERLICHelper.hdpl` | 候选 `Me_insert_point` / `Me_get_point` / `Me_modify_point` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Create_Point.mvtool (4p)"]
    Tool --> Helper["MERLICHelper.hdpl (Me_*_point)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

在默认坐标 `(200, 200)` 自动生成或由上游/参数驱动创建一个或多个**点 ROI**，支持画布拖拽与 `X`/`Y` 数值参数双向同步。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`adapt_brightness_for_measuring.mvapp` 中临时插入默认态（`0/37` 补拍）

![Create_Point 实机界面](./images/a7b_cpt_default.png)

实测配置：`X=200.0`、`Y=200.0`；蓝色十字点位于图像左上角 `(200, 200)`；`Tool_State=[0; 确定]`；耗时 **`0.38 毫秒`**。

### 2.3 双向同步原理

#### 图 ②：点 ROI 画布与数值参数双向同步原理图

```mermaid
flowchart LR
    Drag["画布拖拽点 ROI"] --> Up["Create_Point_UpdateParams (UpdatedParameterName)"]
    Num["修改 X / Y (0..3000)"] --> Up
    Up --> Sync["双向输出 X_Out / Y_Out / ROI_Out"]
    Sync --> Out["主过程输出 Point (12-tuple roi, mv=true)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["插入 Create_Point"] --> Init["Create_Point_Init 生成默认 (200, 200) ROI_Out"]
    Init --> Edit{"用户拖点或改参数?"}
    Edit -- "是" --> Sync["Create_Point_UpdateParams 双向同步"]
    Edit -- "否" --> Run["Create_Point 输出 Point ROI"]
    Sync --> Run
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `4` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Create_Point` | `public` | `Image` | — | `ToolHandle, ROI, X, Y` | `Point` |
| `Create_Point_Info` | `public` | — | — | — | `Version, Configuration, Training` |
| `Create_Point_Init` | `public` | — | — | `ToolHandle` | `ROI_Out` |
| `Create_Point_UpdateParams` | `public` | — | — | `ToolHandle, X, Y, ROI, UpdatedParameterName` | `X_Out, Y_Out, ROI_Out` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 范围 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte` / `image` | `mc=false` |
| `ROI` | `ROI` | `ic` | `integer\|real\|string` / `roi` | `mv=true` |
| `X` / `Y` | `X` / `Y` | `ic` | `integer\|real` / `coordinates.{x,y}` | `'200'`（`0..3000`, `mv=optional`） |
| `Point` | 点 | `oc` | `integer\|real\|string` / `roi` | `mv=true` |

### 3.3 全生命周期交互时序图

#### 图 ④：初始化、双向同步与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Create_Point.mvtool

    Host->>HDev: Create_Point_Info() + Create_Point_Init(ToolHandle)
    MV-->>Host: 返回默认 ROI_Out (200, 200)
    opt 修改参数或拖拽 ROI
        Host->>HDev: Create_Point_UpdateParams(ToolHandle, X, Y, ROI, UpdatedParameterName)
        MV-->>Host: X_Out / Y_Out / ROI_Out
    end
    loop 每帧运行
        Host->>HDev: Create_Point(Image, ToolHandle, ROI, X, Y)
        MV-->>Host: Point + Tool_State
    end
```

## 4. 特殊机制与 `26.10.0` 修复

- 与其余 4 个 `Create_*` 工具共享 4 过程双向同步架构；
- **`26.10.0` 修复**：修复 `ROI` 类别传入空参数时返回旧 ROI 结果的缺陷。

## 5. 临时内存态实测案例

- 基于 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）插入默认态，实测 `X=200.0`、`Y=200.0`，耗时 **`0.38 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选内部过程（经 `audit_internal_procs.json` 核验）

| 符号 | 所属库 | 推断角色 |
| :--- | :--- | :--- |
| `Me_insert_point` / `Me_get_point` / `Me_modify_point` | `MERLICHelper.hdpl` | 构造、解析与更新点 ROI 12 元组 |

### 6.2 官方手册 + `quick_info` + `.qm` + `release_notes.html` 对账表

| 核对项 | 官方来源 | 真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **`X` / `Y` 标签** | `QI_ZH` 写 `“X 轴” / “Y 轴”` | `.qm` 与 UI 实显 `X` / `Y` | 轻微用词差异 |
| **`26.10.0` RN** | `release_notes.html` | ROI 类别空参数更新缺陷修复 | 已核验 |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |

## 7. 排错指南与工程最佳实践

- 常配合 [`Measure_Point_To_Point`](../../../处理/综合测量/测量点到点/Measure_Point_To_Point.md)、[`Measure_Segment_To_Point`](../../../处理/综合测量/测量段到点/Measure_Segment_To_Point.md) 或 [`Measure_Circle_To_Point`](../../../处理/综合测量/测量圆到点/Measure_Circle_To_Point.md) 充当基准参考点。
- 若需将多边形区域中心转换为点 ROI，也可改用 [`Convert_Region_to_ROI`](../将区域转换为ROI/Convert_Region_to_ROI.md)（`ROI_Type='point'`）。
