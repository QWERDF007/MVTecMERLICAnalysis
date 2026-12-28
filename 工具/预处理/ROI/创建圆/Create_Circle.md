# `Create_Circle`（创建圆）逆向分析与技术说明

> **工具源文件**：`Create_Circle.mvtool`（`14,171` B，SHA-256 `b3d371f40feeb6c9961f58401d84832f6a600f042fba46c7900ce4d9cfe64059`，`halcon_version="26.05.0.1"`，`4` 个过程，`4` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → ROI｜**总览索引**：[ROI创建与转换专题解析](../ROI创建与转换专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约与 `4` 过程双向同步骨架（含 `_Init` 与 `_UpdateParams`）。
  - **`26.10.0` `release_notes.html` 直接点名修复**：`"When passing an empty input parameter to a tool of the 'ROI' tool category, for example, 'Create Circle', the respective ROI result of the tool was not updated correctly. Instead, an outdated ROI result was returned. This problem has been fixed."`
  - 复用 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）；阶段 A7b 实机补拍（`a7b_cc_default.png`，`200` 节点，`X=200.0`, `Y=200.0`, `半径=100.0`, `Tool_State=[0; 确定]`, **`0.46 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`8` 条）核验。
- **`[机制级推断]`**：依据 `MERLICHelper.hdpl` 内部过程列表，推断 `_Init` / `_UpdateParams` 调用 `Me_insert_circle` / `Me_get_circle` / `Me_modify_circle` 维持画布圆与 `X`/`Y`/`Radius` 双向同步。
- **`[未知项]`**：`4` 段 `<xb>` 加密体未解密；未实测 `Radius=0` 或超过图像边界时的行为。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染蓝色圆 ROI 与 `X`/`Y`/`半径` 数值栏 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Init` / `_UpdateParams` / `<Main>` |
| **工具层** | `Create_Circle.mvtool` | 圆 ROI 双向同步 |
| **辅助库** | `MERLICHelper.hdpl` | 候选 `Me_insert_circle` / `Me_get_circle` / `Me_modify_circle` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Create_Circle.mvtool (4p)"]
    Tool --> Helper["MERLICHelper.hdpl (Me_*_circle)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

在默认位置 `(200, 200)`、默认半径 `100` 生成一个或多个可拖拽且可参数化驱动的**圆 ROI**，输出 `Circle` 供下游测量/裁剪/转区域工具使用。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`adapt_brightness_for_measuring.mvapp` 中临时插入默认态（`0/37` 补拍）

![Create_Circle 实机界面](./images/a7b_cc_default.png)

实测配置：`X=200.0`、`Y=200.0`、`半径=100.0`；`Tool_State=[0; 确定]`；耗时 **`0.46 毫秒`**。

### 2.3 双向同步原理

#### 图 ②：圆 ROI 拖拽与参数双向同步原理图

```mermaid
flowchart LR
    Drag["画布拖拽圆心或圆周"] --> Up["Create_Circle_UpdateParams (UpdatedParameterName)"]
    Num["修改 X / Y / Radius (0..3000)"] --> Up
    Up --> Sync["双向输出 X_Out / Y_Out / Radius_Out / ROI_Out"]
    Sync --> Out["主过程输出 Circle (12-tuple roi, mv=true)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["插入 Create_Circle"] --> Init["Create_Circle_Init 生成默认 (200, 200, r=100)"]
    Init --> E{"参数或 ROI 变更?"}
    E -- "是" --> U["Create_Circle_UpdateParams 同步"]
    E -- "否" --> R["Create_Circle 输出 Circle ROI (26.10 空参可正常刷新)"]
    U --> R
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `4` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Create_Circle` | `public` | `Image` | — | `ToolHandle, ROI, X, Y, Radius` | `Circle` |
| `Create_Circle_Info` | `public` | — | — | — | `Version, Configuration, Training` |
| `Create_Circle_Init` | `public` | — | — | `ToolHandle` | `ROI_Out` |
| `Create_Circle_UpdateParams` | `public` | — | — | `ToolHandle, X, Y, Radius, ROI, UpdatedParameterName` | `X_Out, Y_Out, Radius_Out, ROI_Out` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 范围 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte` / `image` | `mc=false` |
| `ROI` | `ROI` | `ic` | `integer\|real\|string` / `roi` | `mv=true` |
| `X` / `Y` | `X` / `Y` | `ic` | `integer\|real` / `coordinates.{x,y}` | `'200'`（`0..3000`, `mv=optional`） |
| `Radius` | 半径 | `ic` | `integer\|real` / `extent` | `'100'`（`0..3000`, `mv=optional`） |
| `Circle` | 圆形 | `oc` | `integer\|real\|string` / `roi` | `mv=true` |

### 3.3 全生命周期交互时序图

#### 图 ④：初始化、双向同步与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Create_Circle.mvtool

    Host->>HDev: Create_Circle_Info() + Create_Circle_Init(ToolHandle)
    MV-->>Host: 返回默认 ROI_Out (200, 200, r=100)
    opt 修改 X/Y/Radius 或拖拽圆
        Host->>HDev: Create_Circle_UpdateParams(ToolHandle, X, Y, Radius, ROI, UpdatedParameterName)
        MV-->>Host: X_Out / Y_Out / Radius_Out / ROI_Out
    end
    loop 每帧运行
        Host->>HDev: Create_Circle(Image, ToolHandle, ROI, X, Y, Radius)
        MV-->>Host: Circle + Tool_State
    end
```

## 4. `26.10.0` `release_notes.html` 直接点名修复

- 在 26.10.0 之前，向 `Create Circle` 等 ROI 类别工具传入**空输入参数**时，输出的 `Circle` 结果未正确更新而继续残留上一帧旧 ROI；**26.10.0 已修复该缺陷**。

## 5. 临时内存态实测案例

- 基于 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）插入默认态，实测 `X=200.0`、`Y=200.0`、`半径=100.0`，耗时 **`0.46 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选内部过程（经 `audit_internal_procs.json` 核验）

| 符号 | 所属库 | 推断角色 |
| :--- | :--- | :--- |
| `Me_insert_circle` / `Me_get_circle` / `Me_modify_circle` | `MERLICHelper.hdpl` | 构造、解析与更新圆 ROI 12 元组 |

### 6.2 官方手册 + `quick_info` + `.qm` + `release_notes.html` 对账表

| 核对项 | 官方来源 | 真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **`26.10.0` RN** | `release_notes.html` | **直接点名例举 `Create Circle`** 空参不更新修复 | **关键版本修复** |
| **`X` / `Y` 标签** | `QI_ZH` 写 `“X 轴” / “Y 轴”` | `.qm` 与 UI 实显 `X` / `Y` | 轻微用词差异 |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |

## 7. 排错指南与工程最佳实践

- 常配合配方参数、`Evaluate_Expression` 动态计算结果，将目标名义圆输出喂给 [`Measure_Circle`](../../../处理/测量/测量圆/Measure_Circle.md) 或 [`Measure_Circle_To_Point`](../../../处理/综合测量/测量圆到点/Measure_Circle_To_Point.md) / [`Measure_Circle_To_Segment`](../../../处理/综合测量/测量圆到段/Measure_Circle_To_Segment.md)。
