# `Create_Rectangle`（创建矩形）逆向分析与技术说明

> **工具源文件**：`Create_Rectangle.mvtool`（`17,653` B，SHA-256 `7b135059f59930543d77cebd0d40d93bde508386d557b72ad98cd4350e9b9986`，`halcon_version="26.05.0.1"`，`4` 个过程，`4` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → ROI｜**总览索引**：[ROI创建与转换专题解析](../ROI创建与转换专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约与 `4` 过程双向同步骨架（含 `Orientation` `-180°..180°`）。
  - `26.10.0` `release_notes.html` 覆盖 `ROI` 工具类别空参数修复。
  - 复用 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）；阶段 A7b 实机补拍（`a7b_crect_default.png`，`217` 节点，`200.0, 200.0, 100.0×60.0, 方向=0.0`, `Tool_State=[0; 确定]`, **`0.45 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`10` 条）核验。
- **`[机制级推断]`**：依据 `MERLICHelper.hdpl` 内部过程列表，推断 `_Init` / `_UpdateParams` 经 `Me_insert_rect` / `Me_get_rect` / `Me_modify_rect` 构造并同步带方向角旋转矩形 12 元组。
- **`[未知项]`**：`4` 段 `<xb>` 加密体未解密；未实测 `Major_Length < Minor_Length` 时是否自动交换主短轴并偏转 `90°`。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染带方向箭头手柄的蓝色旋转矩形 ROI |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Init` / `_UpdateParams` / `<Main>` |
| **工具层** | `Create_Rectangle.mvtool` | 旋转矩形 5 参数双向同步 |
| **辅助库** | `MERLICHelper.hdpl` | 候选 `Me_insert_rect` / `Me_get_rect` / `Me_modify_rect` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Create_Rectangle.mvtool (4p)"]
    Tool --> Helper["MERLICHelper.hdpl (Me_*_rect)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

创建由中心 `(X_Center, Y_Center)`、**`Major_Length`**（长轴全长）、**`Minor_Length`**（短轴全长）与 **`Orientation`**（方向角 `-180°..180°`）定义的一个或多个**可旋转矩形 ROI**。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`adapt_brightness_for_measuring.mvapp` 中临时插入默认态（`0/37` 补拍）

![Create_Rectangle 实机界面](./images/a7b_crect_default.png)

实测配置：`X 轴中点=200.0`、`Y 轴中点=200.0`、`长轴长度=100.0`、`短轴长度=60.0`、`方向=0.0`（横长蓝框）；`Tool_State=[0; 确定]`；耗时 **`0.45 毫秒`**。

### 2.3 双向同步原理

#### 图 ②：旋转矩形 5 参数与画布手柄双向同步原理图

```mermaid
flowchart LR
    Drag["画布拖拽中心 / 边角 / 箭头方向手柄"] --> Up["Create_Rectangle_UpdateParams"]
    Num["修改 X/Y_Center, Major/Minor_Length, Orientation"] --> Up
    Up --> Sync["双向输出 5 项 *_Out 与 ROI_Out"]
    Sync --> Out["主过程输出 Rectangle (12-tuple roi, mv=true)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["插入 Create_Rectangle"] --> Init["Create_Rectangle_Init (200, 200, 100x60, 0 deg)"]
    Init --> E{"参数或 ROI 变更?"}
    E -- "是" --> U["Create_Rectangle_UpdateParams 同步"]
    E -- "否" --> R["Create_Rectangle 输出 Rectangle ROI"]
    U --> R
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `4` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Create_Rectangle` | `public` | `Image` | — | `ToolHandle, ROI, X_Center, Y_Center, Major_Length, Minor_Length, Orientation` | `Rectangle` |
| `Create_Rectangle_Info` | `public` | — | — | — | `Version, Configuration, Training` |
| `Create_Rectangle_Init` | `public` | — | — | `ToolHandle` | `ROI_Out` |
| `Create_Rectangle_UpdateParams` | `public` | — | — | `ToolHandle, ROI, X_Center, Y_Center, Major_Length, Minor_Length, Orientation, UpdatedParameterName` | `ROI_Out, X_Center_Out, Y_Center_Out, Major_Length_Out, Minor_Length_Out, Orientation_Out` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 范围 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte` / `image` | `mc=false` |
| `ROI` | `ROI` | `ic` | `integer\|real\|string` / `roi` | `mv=true` |
| `X_Center` / `Y_Center` | `X 轴中点` / `Y 轴中点` | `ic` | `integer\|real` / `coordinates.{x,y}` | `'200'`（`0..10000`, `mv=optional`） |
| `Major_Length` | 长轴长度 | `ic` | `integer\|real` / `extent` | `'100'`（`0..10000`, `mv=optional`） |
| `Minor_Length` | 短轴长度 | `ic` | `integer\|real` / `extent` | `'60'`（`0..10000`, `mv=optional`） |
| `Orientation` | 方向 | `ic` | `integer\|real` / `angle` | `'0'`（`-180.0..180.0`, `mv=optional`） |
| `Rectangle` | 矩形 | `oc` | `integer\|real\|string` / `roi` | `mv=true` |

### 3.3 全生命周期交互时序图

#### 图 ④：初始化、双向同步与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Create_Rectangle.mvtool

    Host->>HDev: _Info() + _Init(ToolHandle)
    MV-->>Host: 返回默认 ROI_Out (200, 200, 100x60, 0 deg)
    opt 修改 5 参数或拖动旋转手柄
        Host->>HDev: _UpdateParams(ToolHandle, ROI, X, Y, Major, Minor, Ori, UpdatedParameterName)
        MV-->>Host: ROI_Out + 5 项 *_Out
    end
    loop 每帧运行
        Host->>HDev: Create_Rectangle(Image, ToolHandle, ROI, X, Y, Major, Minor, Ori)
        MV-->>Host: Rectangle + Tool_State
    end
```

## 4. 特殊机制与 `26.10.0` 修复

- 与其余 4 个 `Create_*` 工具共享 4 过程双向同步架构；
- **`26.10.0` 修复**：修复 `ROI` 类别传入空参数时返回旧 ROI 结果的问题。

## 5. 临时内存态实测案例

- 基于 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）插入默认态，耗时 **`0.45 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选内部过程（经 `audit_internal_procs.json` 核验）

| 符号 | 所属库 | 推断角色 |
| :--- | :--- | :--- |
| `Me_insert_rect` / `Me_get_rect` / `Me_modify_rect` | `MERLICHelper.hdpl` | 构造、解析与更新旋转矩形 ROI 12 元组 |

### 6.2 官方手册 + `.mvtool` + `release_notes.html` 对账表

| 核对项 | 官方来源 | 真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **`26.10.0` RN** | `release_notes.html` | ROI 类别空参数更新缺陷修复 | 已核验 |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |

## 7. 排错指南与工程最佳实践

- 常配合 [`Crop_Image`](../../裁剪图像/Crop_Image.md)（自动摆正旋转矩形）或卡尺测量工具（如 [`Measure_Opposite_Edges`](../../../处理/测量/测量对边/Measure_Opposite_Edges.md)）指定定向测量窗。
