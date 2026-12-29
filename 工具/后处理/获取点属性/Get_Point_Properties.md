# `Get_Point_Properties`（获取点属性）逆向分析与技术说明

> **工具源文件**：`Get_Point_Properties.mvtool`（`5,654` B，SHA-256 `0a6865666d9808bc45c9b9245cb5b94e4131b7131a02b99863870b700319d4dd`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：后处理｜**总览索引**：[后处理属性排序与数据历史专题解析](../后处理属性排序与数据历史专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约与 `2` 个过程签名（`Point`, `X`, `Y` 全标 `mv=true`）。
  - 复用 `check_saw_angles.mvapp`（`ev_cc133a13...`）与 `MERLICHelper.hdpl`（`audit_internal_procs.json`）；阶段 A8a 实机补拍（`a8a_gpp_default.png`，`178` 节点，`Tool_State=[0; 确定]`，**`0.20 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`6` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `MERLICHelper.hdpl` 内部过程列表，推断内部调用 `Me_get_point` 解码 12 元组点 ROI 输出坐标数组。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实测输入非点类型 ROI（如 `circle`）的错误码与已标定 ROI 下的输出单位。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 仅解锁点 ROI 绘制按钮，展示 `X`/`Y` 多值数组 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Get_Point_Properties.mvtool` | 解码点 ROI 输出 `X`/`Y` |
| **辅助库** | `MERLICHelper.hdpl` | 候选 `Me_get_point` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Get_Point_Properties.mvtool (2p)"]
    Tool --> Helper["MERLICHelper.hdpl (Me_get_point)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

从一个或多个点 ROI 提取 **`X`** 与 **`Y`** 坐标数组（`real[mv]`），供表达式计算、排序或通信上报。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`check_saw_angles.mvapp` 中临时插入默认态（`0/37` 补拍）

![Get_Point_Properties 实机界面](./images/a8a_gpp_default.png)

实测状态：空输入 `Point` 时 `Tool_State=[0; 确定]`，仅启用左侧点 ROI 按钮，耗时 **`0.20 毫秒`**。

### 2.3 点 ROI 解码原理

#### 图 ②：点 ROI 12 元组提取坐标原理图

```mermaid
flowchart LR
    ROI["Point (12-tuple point roi, mv=true)"] --> Get["Me_get_point 逐元素解码"]
    Get --> Out["X (real, mv=true) / Y (real, mv=true)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Get_Point_Properties(Image, Point)"] --> D["解码 Point 元组并提取 X, Y"]
    D --> O["输出 X / Y 数组 + Tool_State"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Get_Point_Properties` | `public` | `Image` | — | `ToolHandle, Point` | `X, Y` |
| `Get_Point_Properties_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `<docu>` `type_list` / `sem_type` / 默认 | `mixed_type` / `multivalue` |
| :--- | :--- | :---: | :--- | :---: |
| `Image` | 图像 | `io` | `byte` / `image` / `mc=false` | `—` / `mv=false` |
| `ToolHandle` | `ToolHandle` | `ic` | `integer` / `tool_handle` / `default=integer` | `—` / `—` |
| `Point` | 点 | `ic` | `integer\|real\|string` / `roi` / `default=real` | `optional` / `mv=true` |
| `X` | `X` | `oc` | `real` / `coordinates.x` / `default=real` | `false` / `mv=true` |
| `Y` | `Y` | `oc` | `real` / `coordinates.y` / `default=real` | `false` / `mv=true` |

#### `Get_Point_Properties_Info` 契约与文件签名 `[观测事实]`

| 字段 / 输出项 | 实测定义 |
| :--- | :--- |
| `Version` / `Configuration` / `Training` | 均为 `default_type="string"`, `type_list=[string]`, `mixed_type="false"`, `multivalue="optional"` |
| `<chapters lang="en_US">` | `Postprocessing`（与官方顶层分类一致） |
| `<signature version="1.0" app="MERLIC">` | 64 字节（`128` 十六进制字符），前 `16` 位 `93979C5C213BF7CA` |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Get_Point_Properties.mvtool

    Host->>HDev: Get_Point_Properties_Info()
    MV-->>Host: 解锁点 ROI 按钮并注册 X / Y
    loop 每帧运行
        Host->>HDev: Get_Point_Properties(Image, ToolHandle, Point)
        HDev->>MV: 调用 Me_get_point 解码
        MV-->>Host: X + Y + Tool_State
    end
```

## 4. 与 `Create_Point` 互逆桥接及同族对比

- **互逆桥接**：[`Create_Point`](../../预处理/ROI/创建点/Create_Point.md) 将数值 `(X, Y)` 封装为点 ROI；本工具执行逆操作，将点 ROI 拆回数值数组 `X`/`Y`。
- **后处理几何属性提取族横向指针**：
  - 点 → `Get_Point_Properties`（`2` 数值输出：`X`, `Y`）；
  - 圆 → [`Get_Circle_Properties`](../获取圆属性/Get_Circle_Properties.md)（`4` 输出：`X`, `Y`, `Radius`, `Area`）；
  - 线段 → [`Get_Segment_Properties`](../获取段属性/Get_Segment_Properties.md)；
  - 平行矩形 → [`Get_Paraxial_Rectangle_Properties`](../获取与坐标轴平行的矩形属性/Get_Paraxial_Rectangle_Properties.md)；
  - 旋转矩形 → [`Get_Rectangle_Properties`](../获取矩形属性/Get_Rectangle_Properties.md)。
- **常见上游来源**：[`Measure_Point_To_Point`](../../处理/综合测量/测量点到点/Measure_Point_To_Point.md) / [`Measure_Segment_To_Segment`](../../处理/综合测量/测量段到段/Measure_Segment_To_Segment.md)（`Intersection_Point`）/ [`Measure_Circle`](../../处理/测量/测量圆/Measure_Circle.md)（圆心点）。

## 5. 临时内存态实测案例

- 基于 `check_saw_angles.mvapp`（`ev_cc133a13...`）插入默认空输入态，耗时 **`0.20 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选内部过程（经 `audit_internal_procs.json` 核验）

| 符号 | 所属库 | 推断角色 |
| :--- | :--- | :--- |
| `Me_get_point` | `MERLICHelper.hdpl` | 解析点 ROI 12 元组 |

### 6.2 官方手册 + `.qm` 对账表

| 核对项 | 官方手册 / `.qm` | 实测真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

| 排查场景 | 现象 / 风险 | 建议动作 |
| :--- | :--- | :--- |
| **空 `Point` 输入** | `Tool_State=[0; 确定]`，输出为空元组 | 在下游 `Evaluate_Expression` 使用前先判断 `|X| > 0`，防止索引越界 |
| **多点输出无序** | 顺序依赖上游检测遍历序 | 直连 [`Sort_Coordinates`](../坐标排序/Sort_Coordinates.md) 按 `X` 或 `Y` 统一排序 |
| **传入非点 ROI** | 错误码未在本轮实测（`[未知项]`） | 仅接入点 ROI（`Measure_*` / `Create_Point` / 手绘点按钮） |
| **与标定域配合** | 已标定输入下输出单位尚未实测 | 量产接入标定流程时用已知基准点比对像素/物理值 |
