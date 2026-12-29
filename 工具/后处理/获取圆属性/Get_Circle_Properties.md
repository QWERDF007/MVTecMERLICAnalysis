# `Get_Circle_Properties`（获取圆属性）逆向分析与技术说明

> **工具源文件**：`Get_Circle_Properties.mvtool`（`6,291` B，SHA-256 `d708df188982e4a62e4fb72d212b124e0e11f80a5e3e2106c2e9728cc8f50034`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：后处理｜**总览索引**：[后处理属性排序与数据历史专题解析](../后处理属性排序与数据历史专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约与 `2` 个过程签名（`Circle` 与 `X`/`Y`/`Radius`/`Area` 全标 `mv=true`）。
  - 复用 `check_saw_angles.mvapp`（`ev_cc133a13...`）与 `MERLICHelper.hdpl`（`audit_internal_procs.json`）；阶段 A8a 实机补拍（`a8a_gcp_default.png`，`188` 节点，`Tool_State=[0; 确定]`，**`0.24 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`8` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `MERLICHelper.hdpl` 内部过程列表，推断内部调用 `Me_get_circle` 提取圆心/半径并按 $\text{Area} = \pi r^2$ 计算面积。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实测已标定圆 ROI 输入下是否强制回退像素域。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 仅解锁圆 ROI 按钮，展示 4 项数值输出 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Get_Circle_Properties.mvtool` | 解码圆 ROI 并计算面积 |
| **辅助库** | `MERLICHelper.hdpl` | 候选 `Me_get_circle` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Get_Circle_Properties.mvtool (2p)"]
    Tool --> Helper["MERLICHelper.hdpl (Me_get_circle)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

从一个或多个圆 ROI 提取圆心 **`(X, Y)`**、半径 **`Radius`** 与圆面积 **`Area = π · Radius²`**。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`check_saw_angles.mvapp` 中临时插入默认态（`0/37` 补拍）

![Get_Circle_Properties 实机界面](./images/a8a_gcp_default.png)

实测状态：空输入 `Circle` 时 `Tool_State=[0; 确定]`，仅启用左侧圆 ROI 按钮，耗时 **`0.24 毫秒`**。

### 2.3 几何公式原理

#### 图 ②：圆 ROI 解码与面积计算原理图

```mermaid
flowchart LR
    ROI["Circle (12-tuple circle roi, mv=true)"] --> Get["Me_get_circle -> X, Y, Radius"]
    Get --> Area["Area = pi * Radius^2"]
    Get --> Out["X / Y / Radius / Area (全部 real, mv=true)"]
    Area --> Out
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Get_Circle_Properties(Image, Circle)"] --> D["解码圆 ROI 获取 X, Y, Radius"]
    D --> A["计算面积 pi * Radius^2"]
    A --> O["输出 X / Y / Radius / Area + Tool_State"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Get_Circle_Properties` | `public` | `Image` | — | `ToolHandle, Circle` | `X, Y, Radius, Area` |
| `Get_Circle_Properties_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `<docu>` `type_list` / `sem_type` / 默认 | `mixed_type` / `multivalue` |
| :--- | :--- | :---: | :--- | :---: |
| `Image` | 图像 | `io` | `byte` / `image` / `mc=false` | `—` / `mv=false` |
| `ToolHandle` | `ToolHandle` | `ic` | `integer` / `tool_handle` / `default=integer` | `—` / `—` |
| `Circle` | 圆形 | `ic` | `integer\|real\|string` / `roi` / `default=real` | `optional` / `mv=true` |
| `X` | `X` | `oc` | `real` / `coordinates.x` / `default=real` | `false` / `mv=true` |
| `Y` | `Y` | `oc` | `real` / `coordinates.y` / `default=real` | `false` / `mv=true` |
| `Radius` | 半径 | `oc` | `real` / `extent` / `default=real` | `false` / `mv=true` |
| `Area` | 面积 | `oc` | `real` / `area` / `default=real` | `false` / `mv=true` |

#### `Get_Circle_Properties_Info` 契约与文件签名 `[观测事实]`

| 字段 / 输出项 | 实测定义 |
| :--- | :--- |
| `Version` / `Configuration` / `Training` | 均为 `default_type="string"`, `type_list=[string]`, `mixed_type="false"`, `multivalue="optional"` |
| `<chapters lang="en_US">` | `Postprocessing`（与官方顶层分类一致） |
| `<signature version="1.0" app="MERLIC">` | 64 字节（`128` 十六进制字符），前 `16` 位 `5A5A1C8A57EE1D1E` |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Get_Circle_Properties.mvtool

    Host->>HDev: Get_Circle_Properties_Info()
    MV-->>Host: 解锁圆 ROI 按钮并注册 4 输出
    loop 每帧运行
        Host->>HDev: Get_Circle_Properties(Image, ToolHandle, Circle)
        HDev->>MV: 调用 Me_get_circle 与面积计算
        MV-->>Host: X / Y / Radius / Area + Tool_State
    end
```

## 4. 典型配合链路与互逆/同族对比

- **上游输入**：常接在 [`Measure_Circle`](../../处理/测量/测量圆/Measure_Circle.md) 或 [`Fit_Circle`](../../处理/综合测量/拟合圆/Fit_Circle.md) 之后，把 `Circle` ROI 拆解成便于阈值判定、表达式算术或通信上报的 `X`/`Y`/`Radius`/`Area`。
- **与 `Create_Circle` 互逆**：[`Create_Circle`](../../预处理/ROI/创建圆/Create_Circle.md) 将 `(X, Y, Radius)` 组装为圆 ROI，本工具逆向拆解并附带 `Area = π · Radius²`。
- **同族对比**：点用 [`Get_Point_Properties`](../获取点属性/Get_Point_Properties.md)、线段用 [`Get_Segment_Properties`](../获取段属性/Get_Segment_Properties.md)、平行矩形用 [`Get_Paraxial_Rectangle_Properties`](../获取与坐标轴平行的矩形属性/Get_Paraxial_Rectangle_Properties.md)、旋转矩形用 [`Get_Rectangle_Properties`](../获取矩形属性/Get_Rectangle_Properties.md)。

## 5. 临时内存态实测案例

- 基于 `check_saw_angles.mvapp`（`ev_cc133a13...`）插入默认空输入态，耗时 **`0.24 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选内部过程（经 `audit_internal_procs.json` 核验）

| 符号 | 所属库 | 推断角色 |
| :--- | :--- | :--- |
| `Me_get_circle` | `MERLICHelper.hdpl` | 解析圆 ROI 12 元组 |

### 6.2 官方手册 + `.qm` 对账表

| 核对项 | 官方手册 / `.qm` | 实测真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

| 排查场景 | 说明 | 建议动作 |
| :--- | :--- | :--- |
| **需要圆直径而非半径** | 契约仅直接输出 `Radius` | 在下游 `Evaluate_Expression` 计算 `2 * Radius` |
| **空 `Circle` 输入** | `Tool_State=[0; 确定]`，4 项输出均为空元组 | 下游引用前检查 `|Radius| > 0` |
| **标定物理面积核对** | 已标定圆 ROI 下是否强制回退像素域属 `[未知项]` | 在产线标定工程中以实测 `Radius` 与 `PixelSize` 校验 `Area * (mm/px)^2` |
| **多圆结果排序** | 输出数组序随上游遍历序 | 将 `X`/`Y` 传入 [`Sort_Coordinates`](../坐标排序/Sort_Coordinates.md) 统一编号 |
