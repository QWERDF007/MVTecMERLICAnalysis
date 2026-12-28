# `Zoom_Image`（缩放图像）逆向分析与技术说明

> **工具源文件**：`Zoom_Image.mvtool`（`11,027` B，SHA-256 `4149f963b14a591f3832f13cde366c0891da49f71f9b373c2df7ba0c3a6374bf`，`halcon_version="26.05.0.1"`，`3` 个过程，`3` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`1 / 37`｜**所属分类**：预处理 → 图像几何变换｜**总览索引**：[图像几何变换专题解析](../图像几何变换专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`3` 个过程签名（含 `_UpdateParams`，无 `_Init`）、`Zoom_Factor` 预设 `<values>=[0.1, 0.25, 0.5, 2, 4, 8]` 及 `Destination_Height` `min='0.00'` vs `Destination_Width` `min='0'` 格式差异。
  - 复用阶段 8 REA 归档 `count_frozen_dough_with_training.mvapp`（`ev_3481831cee1ed8bbb3e601af340adc6a61b9fd2c684e5a20134b749009cd755b` / summary `ev_d1456465...`）与 `halconcpp.dll`（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）。
  - 阶段 A7a 实机 UIA / `PrintWindow` 核验（`a7a_zoom_live.png`，`215` 节点，**`2.52 毫秒`**），**实证 `<docu>` 虽标 `multichannel="false"`，运行期仍完整透传 3 通道 RGB 彩色图像**。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`15` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `Zoom_Factor`、`Destination_Width`/`Height`、`ROI` 与 `halconcpp.dll` 导出 `ZoomImageFactor`/`ZoomImageSize`/`CropRectangle2`，推断在无 ROI 时按等比或目标尺寸缩放，有 ROI 时先结合 `Alignment_Data` 裁剪再缩放。
- **`[未知项]`**：`3` 段 `<xb>` 加密体未解密；未实测 `Zoom_Factor` 与非零 `Destination_Width/Height` 同时配置时的优先级裁决规则。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 缩放系数下拉/输入框、双矩形 ROI 交互、画布显示 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info`、`_UpdateParams`、`<Main>` |
| **工具层** | `Zoom_Image.mvtool` | 可选 ROI 局部截取 + 比例/目标尺寸重采样 |
| **算子层** | `halconcpp.dll` | 候选 `ZoomImageFactor`、`ZoomImageSize`、`CropRectangle2` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Zoom_Image.mvtool (3p, 含 _UpdateParams)"]
    Tool --> HCpp["halconcpp.dll (ZoomImageFactor / ZoomImageSize / CropRectangle2)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

按缩放系数 **`Zoom_Factor`（`0.01..10.0`）** 或可选目标尺寸对整图或单个矩形 ROI 执行缩放，是加速模板匹配与大分辨率预处理的常用降采样工具。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`count_frozen_dough_with_training.mvapp` 中 `#2 Decrease Images to Speed-up Matching` 实景

![Zoom_Image 实机界面](./images/a7a_zoom_live.png)

实测配置：`缩放系数=0.5`（内部 XML 记录 `Destination_Width/Height=0`, `Interpolation_Method=constant`）；`Tool_State=[0; 确定]`；耗时 **`2.52 毫秒`**（XML 存档记录 `5.608 ms`）；保留完整 RGB 彩色冷冻面团图像，下游直连 `Count Frozen ... (通过匹配计数)`。

### 2.3 局部 ROI + 双缩放模式原理

#### 图 ②：ROI 裁剪与等比/定尺寸缩放原理图

```mermaid
flowchart LR
    Img["输入 Image + 可选 Alignment_Data"] --> R{"是否提供 ROI?"}
    R -- "是" --> Crop["先按对齐后单矩形 ROI 局部裁剪"]
    R -- "否" --> Full["保留全图"]
    Crop --> Mode{"Destination_Width/Height > 0?"}
    Full --> Mode
    Mode -- "否 (0)" --> Fac["按 Zoom_Factor (0.01..10.0) 等比缩放"]
    Mode -- "是" --> Sz["按 Destination_Width x Destination_Height 缩放"]
    Fac --> Out["Zoomed_Image (实测透传 RGB)"]
    Sz --> Out
```

### 2.4 算法流程推演

#### 图 ③：执行流程图

```mermaid
flowchart TD
    S["触发 Zoom_Image"] --> UP["画布/连线变更 ROI 时经 _UpdateParams 约束单一 ROI"]
    UP --> R{"ROI 非空?"}
    R -- "是" --> C["结合 Alignment_Data 截取子图"]
    R -- "否" --> K["使用全图"]
    C --> Z["执行 Zoom_Factor 或 Destination_Width/Height 重采样 (5 插值)"]
    K --> Z
    Z --> O["输出 Zoomed_Image + Tool_State = (0, 确定)"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `3` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Zoom_Image` | `public` | `Image` | `Zoomed_Image` | `ToolHandle, ROI, Alignment_Data, Zoom_Factor, Destination_Width, Destination_Height, Interpolation_Method` | — |
| `Zoom_Image_Info` | `public` | — | — | — | `Version, Configuration, Training` |
| `Zoom_Image_UpdateParams` | `public` | — | — | `ToolHandle, UpdatedParameterName, ROI` | `ROI_Out` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 | 范围 / 枚举 / 预设 |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `Image` | 图像 | `io` | `byte` / `image` | — | `mc=false`（**实测透传 RGB**） |
| `ROI` | `ROI` | `ic` | `integer\|real\|string` / `roi` | — | `mv=true`（双矩形） |
| `Alignment_Data` | 对齐数据 | `ic` | `integer\|real` / `hom_mat2d` | — | `mv=true` |
| `Zoom_Factor` | 缩放系数 | `ic` | `integer\|real` / `number` | `'2'` | `0.01..10.0`；预设 `<values>`=`0.1\|0.25\|0.5\|2\|4\|8` |
| `Destination_Width` | **`目的宽度`** | `ic` | `integer` / `extent.x` | `'0'` | `min=0, max=10000` |
| `Destination_Height` | **`目的高度`** | `ic` | `integer` / `extent.y` | `'0'` | **`min=0.00`**, `max=10000` |
| `Interpolation_Method` | 插值法 | `ic` | `string` | `'constant'` | `bicubic\|bilinear\|constant\|nearest_neighbor\|weighted` |
| `Zoomed_Image` | 已缩放的图像 | `oo` | `byte` / `image` | — | `mc=false`（**实测透传 RGB**） |

### 3.3 全生命周期交互时序图

#### 图 ④：加载、ROI 更新与运行期时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Zoom_Image.mvtool

    Host->>HDev: Zoom_Image_Info() (无 _Init)
    opt 修改 ROI
        Host->>HDev: Zoom_Image_UpdateParams(ToolHandle, "ROI", ROI)
        MV-->>Host: 返回收敛后的 ROI_Out
    end
    loop 每帧运行
        Host->>HDev: Zoom_Image(Image, ToolHandle, ROI, Alignment_Data, Factor, DstW, DstH, Method)
        HDev->>MV: 局部裁剪与缩放重采样
        MV-->>Host: Zoomed_Image + Tool_State
    end
```

## 4. 特殊机制：XML 契约微瑕

- `Destination_Height` 的 `<value_min>` 写为浮点字面量 **`0.00`**，而 `Destination_Width` 写为整数 **`0`**；`Zoom_Factor` 提供 6 个常用缩放预设值（`0.1 / 0.25 / 0.5 / 2 / 4 / 8`），默认放大 `2` 倍。

## 5. 官方示例工程拆解

- **`count_frozen_dough_with_training.mvapp`**（`ev_3481831c...`，`#2 Decrease Images to Speed-up Matching`）：
  - 上游：`#1 Acquire_Image_From_File`；
  - 配置：`Zoom_Factor=0.5`, `Destination_Width/Height=0`, `Interpolation_Method=constant`；
  - 下游：`#3 Count_With_Matching`（`Count Frozen ...`），将输入图宽高各减半（像素总量降至 `1/4`）以显著加快模板匹配速度；实测耗时 **`2.52 ms`**。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::ZoomImageFactor` / `HalconCpp::ZoomImageSize` | `halconcpp.dll` | 比例/定尺寸缩放 |
| `HalconCpp::CropRectangle2` | `halconcpp.dll` | 局部 ROI 裁剪 |

### 6.2 官方手册 + `.mvtool` + `.qm` 对账表

| 核对项 | 文档 / `.qm` | 实测真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **多通道能力** | `<docu>` 标 `mc=false` | 实机透传 RGB 彩图（`a7a_zoom_live.png`） | **`<docu>` 偏保守** |
| **目标宽高译名** | `.qm` `目的宽度` / `目的高度` | 直译 `Destination` | 常见称“目标宽度/高度” |
| **`Destination_Height` 下限** | XML `min=0.00` | `Destination_Width` `min=0` | 轻微字面量不一致 |
| **示例命中** | `count_frozen_dough_with_training.mvapp` | `1 / 37` | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- **与 `Resize_Image` 选型**：需等比降采样加速匹配（或配合 ROI 裁剪缩放）时优先用 `Zoom_Image`；需处理 `int2`/`uint2`/`real` 16 位或浮点高度图时只能改用 [`Resize_Image`](../调整图像大小/Resize_Image.md)。
- **缩小图像后的测量坐标**：`Zoom_Image` 不输出缩放后的 `Alignment_Data`，下游若直接做像素测量，需按 `1 / Zoom_Factor` 自行折算或仅用于粗定位/加速匹配。
