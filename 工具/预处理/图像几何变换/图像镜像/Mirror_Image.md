# `Mirror_Image`（图像镜像）逆向分析与技术说明

> **工具源文件**：`Mirror_Image.mvtool`（`4,848` B，SHA-256 `b5989132cfdfa6d32bc16c6e47333b3ea4966cf48b5cd3d6c0e9ad32b418c3e0`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → 图像几何变换｜**总览索引**：[图像几何变换专题解析](../图像几何变换专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`2` 个过程签名与 `3` 项 `Axis_Of_Reflection` 枚举（`horizontal`/`vertical`/`diagonal`）。
  - 复用 `halconcpp.dll` 导出表（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）与 `classify_pills.mvapp`（`ev_5b1492e6a9642e2f51ce7f1a4979d2069662b0ab51a0c17a667bca72252d5e35`）。
  - **重大实机发现**（`a7a_mirror_live.png`，`191` 节点，`Tool_State=[0; 确定]`，**`0.50 毫秒`**）：尽管 `<docu>` 声明 `multichannel="false"`，实机输入 3 通道 RGB 彩图时**完整保留彩色并执行上下翻转**（原位于偏下右侧的黑斑缺陷翻至偏上右侧）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`8` 条）核验；**发现 `QI_ZH` 对 `"垂直"` 表述含糊**；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `Axis_Of_Reflection` 与 `halconcpp.dll` 导出 `MirrorImage`，推断内部直接调用对应模式的镜像算子（`row` / `column` / `diagonal`）。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实测 `diagonal` 在非正方形图上的宽高互换及非 `byte` 像素输入行为。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 枚举下拉（水平/垂直/对角线）与结果渲染 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Mirror_Image.mvtool` | 镜像翻转 |
| **算子层** | `halconcpp.dll` | 候选 `MirrorImage` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Mirror_Image.mvtool (2p)"]
    Tool --> HCpp["halconcpp.dll (MirrorImage)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

沿水平轴（上下翻转）、垂直轴（左右翻转）或主对角线（转置效果：左右反转并逆时针旋转 `90°`）生成镜像图像 `Mirrored_Image`。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`classify_pills.mvapp` 中临时插入运行实景（`0/37` 补拍，实证支持 RGB）

![Mirror_Image 实机界面](./images/a7a_mirror_live.png)

实测配置：`翻转轴=水平`；胶囊保留原 RGB 蓝色光泽，黑色缺陷从胶囊下半侧翻转至上半侧（上下颠倒）；`Tool_State=[0; 确定]`；耗时 **`0.50 毫秒`**。

### 2.3 三种镜像轴定义与映射原理

| `Axis_Of_Reflection` | `.qm` 译名 | 像素坐标变换 `(r, c) -> (r', c')` | 视觉效果 |
| :--- | :--- | :--- | :--- |
| `horizontal`（默认） | 水平 | `(H-1-r, c)` | 沿水平中轴翻转 → **上下颠倒** |
| `vertical` | 垂直 | `(r, W-1-c)` | 沿垂直中轴翻转 → **左右反转** |
| `diagonal` | 对角线 | `(c, r)` | 沿主对角线翻折 → **左右反转并逆时针转 `90°`（宽高互换）** |

#### 图 ②：三种镜像轴坐标映射原理图

```mermaid
flowchart LR
    P["源像素 (r, c)"] --> H["horizontal: (H-1-r, c) 上下颠倒"]
    P --> V["vertical: (r, W-1-c) 左右反转"]
    P --> D["diagonal: (c, r) 转置 (左右反转+逆时针 90 度)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Mirror_Image(Image, Axis_Of_Reflection)"] --> A{"翻转轴枚举?"}
    A -- "horizontal" --> MH["上下颠倒"]
    A -- "vertical" --> MV["左右反转"]
    A -- "diagonal" --> MD["对角转置"]
    MH --> O["输出 Mirrored_Image + Tool_State = (0, 确定)"]
    MV --> O
    MD --> O
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Mirror_Image` | `public` | `Image` | `Mirrored_Image` | `ToolHandle, Axis_Of_Reflection` | — |
| `Mirror_Image_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 枚举 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte` / `image` | `mc=false`（实测透传 RGB） |
| `Axis_Of_Reflection` | 翻转轴 | `ic` | `string` | `'horizontal'`；`horizontal\|vertical\|diagonal` |
| `Mirrored_Image` | 镜像图像 | `oo` | `byte` / `image` | `mc=false`（实测透传 RGB） |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Mirror_Image.mvtool

    Host->>HDev: Mirror_Image_Info()
    MV-->>Host: 注册 Axis_Of_Reflection (3 枚举)
    loop 每帧运行
        Host->>HDev: Mirror_Image(Image, ToolHandle, Axis_Of_Reflection)
        HDev->>MV: 执行 MirrorImage
        MV-->>Host: Mirrored_Image + Tool_State
    end
```

## 4. 特殊机制与无状态特性

- 无对齐矩阵输入/输出、无 ROI、无插值（纯像素重排，**零插值模糊损耗**）。

## 5. 临时内存态实测案例

- 基于 `classify_pills.mvapp`（`ev_5b1492e6...`）直连本工具（未保存退出），默认 `horizontal`，耗时 **`0.50 ms`**，`Tool_State=[0; 确定]`，RGB 彩色正常保持。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::MirrorImage` | `halconcpp.dll` | 按轴镜像翻转图像 |

### 6.2 官方手册 + `quick_info` + `.mvtool` + `.qm` 对账表

| 核对项 | 官方 `QI_ZH` / `<docu>` | 实测 / 几何真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **`vertical` 中文说明** | `QI_ZH`：`"垂直" 生成的图像将颠倒` | 沿垂直中轴镜像 → **左右反转** | **中文说明含糊**（易与 `"水平"` 上下颠倒混淆） |
| **多通道注解** | `<docu>` 标 `mc=false` | 实测正常镜像 3 通道 RGB | **`<docu>` 偏保守** |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 注意 MERLIC 的 `horizontal`/`vertical` 按**镜像轴方向**命名（而非翻转运动方向），接线或切换前先观察特征点移动方向。
- `Mirror_Image` 不输出仿射矩阵，若下游需要与原相机物理坐标系对应，请在镜像前完成标定测量或在下游单独重标定。
