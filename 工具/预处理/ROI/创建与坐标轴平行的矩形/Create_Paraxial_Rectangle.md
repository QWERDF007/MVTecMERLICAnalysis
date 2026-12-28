# `Create_Paraxial_Rectangle`（创建与坐标轴平行的矩形）逆向分析与技术说明

> **工具源文件**：`Create_Paraxial_Rectangle.mvtool`（`15,485` B，SHA-256 `b215d010629bf9c863611618384eeb860351bcf9053b3fbe4aafdebebba808f7`，`halcon_version="26.05.0.1"`，`4` 个过程，`4` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → ROI｜**总览索引**：[ROI创建与转换专题解析](../ROI创建与转换专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约与 `4` 过程双向同步骨架；**本工具是唯一将 `X_Center`/`Y_Center`/`Width`/`Height` 全部标为 `mv=true` 的 `Create_*` 工具**，且前三者声明 `type=[real]` 而 `Height` 声明 `type=[integer|real]`。
  - `26.10.0` `release_notes.html` 覆盖 `ROI` 工具类别空参数修复。
  - 复用 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）；阶段 A7b 实机补拍（`a7b_cpr_default.png`，`207` 节点，`200.0, 200.0, 60.0×100.0`, `Tool_State=[0; 确定]`, **`0.48 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`9` 条）核验。
- **`[机制级推断]`**：依据 `MERLICHelper.hdpl` 内部过程列表，推断 `_Init` / `_UpdateParams` 经 `Me_insert_paraxial_rect` / `Me_get_paraxial_rect` 实现画布与参数双向联动。
- **`[未知项]`**：`4` 段 `<xb>` 加密体未解密；未实测 `X_Center`/`Width` 传入不同长度元组时的裁剪或报错规则。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染蓝色轴平行矩形 ROI 与 4 个几何栏 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Init` / `_UpdateParams` / `<Main>` |
| **工具层** | `Create_Paraxial_Rectangle.mvtool` | 轴平行矩形多值坐标双向同步 |
| **辅助库** | `MERLICHelper.hdpl` | 候选 `Me_insert_paraxial_rect` / `Me_get_paraxial_rect` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Create_Paraxial_Rectangle.mvtool (4p)"]
    Tool --> Helper["MERLICHelper.hdpl (Me_*_paraxial_rect)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

创建中心 `(X_Center, Y_Center)`、宽高 **`Width × Height`** 的一个或多个**与坐标轴平行的矩形 ROI**（无旋转角），是唯一四项坐标参数全部显式支持 `mv=true` 数组批量构造的 `Create_*` 工具。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`adapt_brightness_for_measuring.mvapp` 中临时插入默认态（`0/37` 补拍）

![Create_Paraxial_Rectangle 实机界面](./images/a7b_cpr_default.png)

实测配置：`X 轴中点=200.0`、`Y 轴中点=200.0`、`宽度=60.0`、`高度=100.0`（竖长蓝框）；`Tool_State=[0; 确定]`；耗时 **`0.48 毫秒`**。

### 2.3 双向同步与多值数组原理

#### 图 ②：轴平行矩形参数化双向同步原理图

```mermaid
flowchart LR
    Drag["画布拖拽矩形或边角"] --> Up["Create_Paraxial_Rectangle_UpdateParams"]
    Arr["数组参数 X/Y_Center, Width, Height (mv=true, 0..10000)"] --> Up
    Up --> Sync["双向输出 4 项 *_Out 与 ROI_Out"]
    Sync --> Out["主过程输出 Rectangle (12-tuple roi, mv=true)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["插入 Create_Paraxial_Rectangle"] --> Init["Create_Paraxial_Rectangle_Init (200, 200, 60x100)"]
    Init --> E{"参数或 ROI 变更?"}
    E -- "是" --> U["Create_Paraxial_Rectangle_UpdateParams 同步"]
    E -- "否" --> R["Create_Paraxial_Rectangle 输出 Rectangle ROI"]
    U --> R
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `4` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Create_Paraxial_Rectangle` | `public` | `Image` | — | `ToolHandle, ROI, X_Center, Y_Center, Width, Height` | `Rectangle` |
| `Create_Paraxial_Rectangle_Info` | `public` | — | — | — | `Version, Configuration, Training` |
| `Create_Paraxial_Rectangle_Init` | `public` | — | — | `ToolHandle` | `ROI_Out` |
| `Create_Paraxial_Rectangle_UpdateParams` | `public` | — | — | `ToolHandle, ROI, X_Center, Y_Center, Width, Height, UpdatedParameterName` | `ROI_Out, X_Center_Out, Y_Center_Out, Width_Out, Height_Out` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 范围 / 多值 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte` / `image` | `mc=false` |
| `ROI` | `ROI` | `ic` | `integer\|real\|string` / `roi` | `mv=true` |
| `X_Center` / `Y_Center` | `X 轴中点` / `Y 轴中点` | `ic` | **`real`** / `coordinates.{x,y}` | `'200'`（`0..10000`, **`mv=true`**） |
| `Width` | 宽度 | `ic` | **`real`** / `extent.x` | `'60'`（`0..10000`, **`mv=true`**） |
| `Height` | 高度 | `ic` | **`integer\|real`** / `extent.y` | `'100'`（`0..10000`, **`mv=true`**） |
| `Rectangle` | 矩形 | `oc` | `integer\|real\|string` / `roi` | `mv=true` |

### 3.3 全生命周期交互时序图

#### 图 ④：初始化、双向同步与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Create_Paraxial_Rectangle.mvtool

    Host->>HDev: _Info() + _Init(ToolHandle)
    MV-->>Host: 返回默认 ROI_Out (200, 200, 60x100)
    opt 修改数组参数或拖拽框
        Host->>HDev: _UpdateParams(ToolHandle, ROI, X, Y, W, H, UpdatedParameterName)
        MV-->>Host: ROI_Out + X/Y/W/H_Out
    end
    loop 每帧运行
        Host->>HDev: Create_Paraxial_Rectangle(Image, ToolHandle, ROI, X, Y, W, H)
        MV-->>Host: Rectangle + Tool_State
    end
```

## 4. 与 `Create_Rectangle` 对比

| 维度 | `Create_Paraxial_Rectangle` | `Create_Rectangle` |
| :--- | :--- | :--- |
| **默认姿态** | 竖长框（`W=60, H=100`, 无角度） | 横长框（`Major=100, Minor=60, Orientation=0`） |
| **参数多值** | 4 项均标 **`mv=true`** | 5 项均标 `mv=optional` |
| **类型声明差异** | `X/Y/Width` 为 `real`，`Height` 为 `integer\|real` | 5 项均为 `integer\|real` |

## 5. 临时内存态实测案例

- 基于 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）插入默认态，耗时 **`0.48 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选内部过程（经 `audit_internal_procs.json` 核验）

| 符号 | 所属库 | 推断角色 |
| :--- | :--- | :--- |
| `Me_insert_paraxial_rect` / `Me_get_paraxial_rect` | `MERLICHelper.hdpl` | 构造与解析轴平行矩形 ROI 12 元组 |

### 6.2 官方手册 + `.mvtool` + `release_notes.html` 对账表

| 核对项 | 官方来源 | 真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **类型微瑕** | `<docu>` | `X_Center`/`Y_Center`/`Width` 标 `real` vs `Height` 标 `integer\|real` | 轻微声明不一致 |
| **`26.10.0` RN** | `release_notes.html` | ROI 类别空参数更新缺陷修复 | 已核验 |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |

## 7. 排错指南与工程最佳实践

- 常配合 [`Crop_Image`](../../裁剪图像/Crop_Image.md)（轴平行硬裁剪）或 [`Get_Paraxial_Rectangle_Properties`](../../../后处理/获取与坐标轴平行的矩形属性/Get_Paraxial_Rectangle_Properties.md) 使用。
