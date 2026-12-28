# `Remove_Outlier_Pixels`（删除离群像素）逆向分析与技术说明

> **工具源文件**：`Remove_Outlier_Pixels.mvtool`（`24,711` B，SHA-256 `d90daf90411d646a95361b46a2585c527576a521a3998dd3c030962b0e8e0ba5`，`halcon_version="26.05.0.1"`，`6` 个过程，`6` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`2 / 37`｜**所属分类**：预处理 → 三维高度图像｜**总览索引**：[三维高度图像预处理专题解析](../三维高度图像预处理专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`6` 个过程签名（`4` 公开 + `2` `local`）及全部枚举值（`Method` `3` 项、`Precision` `5` 项、`Fill_Holes` `2` 项）。
  - 复用 REA 归档证据：`check_correct_filling_in_3d_height_images.mvapp`（`ev_477b9d36aac1de5ce5a724433aeb074d02c6497bd9f8adccc409594c2dd294e`）与 `read_text_in_3d_height_images.mvapp`（`ev_02b69a4f54d64fe9283ba74cd1b8f08f9c05c7c193959ff987485c21f0874675`），以及 `halconcpp.dll`（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`25` 条译文）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
  - 阶段 8 实机 `merlic_creator.exe` UIA / `PrintWindow` 核验（`p8_1_3d_s3.png`，`220` 节点，**`49.38 毫秒`**）。
- **`[机制级推断]`**：基于 `Method`、`Precision`、`Mask_Size`、`Fill_Holes` 参数及 `halconcpp.dll` 导出符号，推断自动抑制模式依赖灰度直方图统计（`GrayHisto`/`HistoToThresh`/`MinMaxGray`）剔除无效灰度尖峰，孔洞填充采用域差集与局部平滑/中值滤波。
- **`[未知项]`**：`6` 段 `<xb>` 加密体未解密；未实机对比 `Automatic Suppression of Outliers`（非 Fast）与 `Fast` 的精确耗时及阈值差异。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染有效像素掩膜叠加图、参数动态联动（触发 `_UpdateParams`） |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Init` / `_UpdateParams` / `<Main>` |
| **工具层** | `Remove_Outlier_Pixels.mvtool` | ROI 过滤、灰度阈值判定（预定义或直方图自动）、离群区剔除与可选孔洞填充 |
| **算子层** | `halconcpp.dll` | 候选 `GrayHisto`、`Threshold`、`FillUp`、`Difference`、`MinMaxGray` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Remove_Outlier_Pixels.mvtool (6p)"]
    Tool --> Local["local: _DefineSupportedRois / _DetermineRoi"]
    Tool --> HCpp["halconcpp.dll (GrayHisto / Threshold / FillUp)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

识别并移除 3D 高度图（或任意灰度图）中的**无效灰度离群像素**，输出仅保留有效像素的 **`Removed_Outlier_Region`** 与可选孔洞修复后的 **`Filled_Image`**。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`check_correct_filling_in_3d_height_images.mvapp` 中 `#33` 运行实景

![Remove_Outlier_Pixels 实机界面](./images/p8_1_3d_s3.png)

实测参数与输出：`方法=预定义最小/最大灰度值`、`0.2..0.35`、`孔洞填充=真`、`掩码尺寸=6`、`精度=标准`；输出 `使用的最小灰度值=0.2`、`使用的最大灰度值=0.35`、`Tool_State=[0; 确定]`；耗时 **`49.38 毫秒`**（为该 5 跳 3D 流水线最耗时节点，占总耗时约 `90%`）。绿点标示被移除的飞点/反光离群区域。

### 2.3 核心约束、区域与填充机理

- **有效区语义**：请注意 `Removed_Outlier_Region` 的中文译名“删除的离群值区域”容易造成误解——依据 `quick_info` 原文，**该区域内实际包含的是“有效像素数据”**（即剔除离群点之后剩余的可用域），后续工具（如 `Level_Surface` 的 `Processing_Region`）直接将其作为掩膜输入。
- **动态参数联动**：切换 `Method` 时触发 `Remove_Outlier_Pixels_UpdateParams`（传入 `Image`），自动回填或锁定 `Predefined_Minimum/Maximum_Gray_Value_Out`。

#### 图 ②：离群像素识别与孔洞填充原理图

```mermaid
flowchart LR
    Img["输入 Image + ROI / Alignment_Data"] --> Mode{"Method 判定"}
    Mode -- "Predefined" --> Fix["使用人工 [Min, Max]"]
    Mode -- "Auto / Auto (Fast)" --> Hist["灰度直方图统计 (受 Precision 控制)"]
    Fix --> Mask["提取有效域 Removed_Outlier_Region"]
    Hist --> Mask
    Mask --> Fill{"Fill_Holes == true?"}
    Fill -- "是" --> Smooth["Mask_Size 邻域插值填充无效空洞 -> Filled_Image"]
    Fill -- "否" --> Keep["保留原灰度域 -> Filled_Image"]
```

### 2.4 算法流程推演

#### 图 ③：执行流程图

```mermaid
flowchart TD
    S["触发 Remove_Outlier_Pixels"] --> R["local: _DetermineRoi(Image, ROI)"]
    R --> M{"Method?"}
    M -- "预定义最小/最大灰度值" --> P["采用 Predefined_Minimum/Maximum_Gray_Value"]
    M -- "自动抑制离群值 / (快速)" --> A["按 Precision 枚举计算灰度有效上下界"]
    P --> E["输出 Removed_Outlier_Region (有效像素域) 与 Min/Max_Used"]
    A --> E
    E --> F{"Fill_Holes = true?"}
    F -- "是" --> FH["用 Mask_Size (1..200) 修复无效像素 -> Filled_Image"]
    F -- "否" --> NF["跳过修复直接输出 Filled_Image"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `6` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Remove_Outlier_Pixels` | `public` | `Image` | `Filled_Image, Removed_Outlier_Region` | `ToolHandle, ROI, Alignment_Data, Method, Predefined_Minimum_Gray_Value, Predefined_Maximum_Gray_Value, Fill_Holes, Mask_Size, Precision` | `Minimum_Gray_Value_Used, Maximum_Gray_Value_Used` |
| `Remove_Outlier_Pixels_DefineSupportedRois` | `local` | — | — | — | `SupportedRois` |
| `Remove_Outlier_Pixels_DetermineRoi` | `local` | `Image` | `RoiRegion` | `ToolHandle, RoiTuple` | `Success` |
| `Remove_Outlier_Pixels_Info` | `public` | — | — | — | `Version, Configuration, Training` |
| `Remove_Outlier_Pixels_Init` | `public` | — | — | `ToolHandle` | — |
| `Remove_Outlier_Pixels_UpdateParams` | `public` | `Image` | — | `ToolHandle, UpdatedParameterName, Method, Predefined_Minimum_Gray_Value, Predefined_Maximum_Gray_Value` | `Method_Out, Predefined_Minimum_Gray_Value_Out, Predefined_Maximum_Gray_Value_Out` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 | 枚举 / 范围 |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `Image` | 图像 | `io` | `byte\|int1\|int2\|uint2\|int4\|int8\|real` / `image` | — | `mc=false` |
| `ROI` | `ROI` | `ic` | `integer\|real\|string` / `roi` | — | `mv=true` |
| `Alignment_Data` | 对齐数据 | `ic` | `integer\|real` / `hom_mat2d` | — | `mv=true` |
| `Method` | 方法 | `ic` | `string` / `string` | `'Automatic Suppression of Outliers (Fast)'` | `Predefined Minimum/Maximum Gray Values` \| `Automatic Suppression of Outliers` \| `Automatic Suppression of Outliers (Fast)` |
| `Predefined_Minimum_Gray_Value` | 预定义最小灰度值 | `ic` | `integer\|real` / `real` | `'undefined'` | 实数 |
| `Predefined_Maximum_Gray_Value` | 预定义最大灰度值 | `ic` | `integer\|real` / `real` | `'undefined'` | 实数 |
| `Fill_Holes` | 孔洞填充 | `ic` | `string` / `string` | `'true'` | `false` \| `true` |
| `Mask_Size` | 掩码尺寸 | `ic` | `integer` / `integer` | `'6'` | `1..200` |
| `Precision` | 精度 | `ic` | `string` / `string` | `'standard'` | `very coarse` \| `coarse` \| `standard` \| `accurate` \| `very accurate` |
| `Filled_Image` | 填充的图像 | `oo` | `byte\|int1\|int2\|uint2\|int4\|int8\|real` / `image` | — | 修复后图像 |
| `Removed_Outlier_Region` | 删除的离群值区域 | `oo` | `region` | — | `mv=optional`（实为**有效像素域**） |
| `Minimum_Gray_Value_Used` | 使用的最小灰度值 | `oc` | `integer\|real` / `real` | — | 实际下界 |
| `Maximum_Gray_Value_Used` | 使用的最大灰度值 | `oc` | `integer\|real` / `real` | — | 实际上界 |

### 3.3 全生命周期交互时序图

#### 图 ④：初始化、参数联动与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Remove_Outlier_Pixels.mvtool

    Host->>HDev: Remove_Outlier_Pixels_Info()
    Host->>HDev: Remove_Outlier_Pixels_Init(ToolHandle)
    Host->>HDev: Remove_Outlier_Pixels_UpdateParams(Image, ToolHandle, "Method", ...)
    MV-->>Host: 返回 Method_Out 与预定义上下界建议值
    loop 每帧运行
        Host->>HDev: Remove_Outlier_Pixels(Image, ToolHandle, ...)
        HDev->>MV: 调用 _DetermineRoi + 离群检测 + 可选孔洞填充
        MV-->>Host: Filled_Image + Removed_Outlier_Region + Min/Max_Used
    end
```

## 4. 三种离群抑制模式对比

| 模式（英文 / 中文） | 计算依据 | 速度与精度取舍 |
| :--- | :--- | :--- |
| `Predefined Minimum/Maximum Gray Values` / 预定义最小/最大灰度值 | 用户显式输入 `[Min, Max]` | 最确定，适合高度范围固定的工位 |
| `Automatic Suppression of Outliers` / 自动抑制离群值 | 完整直方图统计（受 `Precision` 控制） | 精度更高、耗时更长 |
| `Automatic Suppression of Outliers (Fast)` / 自动抑制离群值（快速） | 快速近似统计（默认值） | 速度优先 |

## 5. 官方示例工程拆解

1. **`check_correct_filling_in_3d_height_images.mvapp`**（`ev_477b9d36...`，`#33`）：接 `#32 Crop_Image`，`Predefined [0.2, 0.35]`、`Fill_Holes=true`、`Mask_Size=6`、`Precision=standard`，实测 **`49.38 ms`**；双路输出连 `#34 Level_Surface`。
2. **`read_text_in_3d_height_images.mvapp`**（`ev_02b69a4f...`，`#145`）：用于 3D 文字识别前去飞点预处理。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::GrayHisto` / `HalconCpp::HistoToThresh` | `halconcpp.dll` | 自动离群灰度边界估计 |
| `HalconCpp::Threshold` / `HalconCpp::Difference` / `HalconCpp::FillUp` | `halconcpp.dll` | 有效像素域提取与孔洞处理 |
| `HalconCpp::MinMaxGray` | `halconcpp.dll` | 统计实测最小/最大灰度 |

### 6.2 官方手册 + `quick_info` + `.mvtool` + `.qm` 对账表

| 核对项 | 官方 `en-us` / `zh-cn` 手册 | 实测 / `.mvtool` 真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **示例文件名（1）** | `check_correct_filling_on_3d_height_images.mvapp` | `check_correct_filling_in_3d_height_images.mvapp` | **双语手册错拼**（`on`） |
| **示例文件名（2）** | 同时列出 `read_text_in_3d_height_image.mvapp` 与 `...images.mvapp` | 仅存在复数 `read_text_in_3d_height_images.mvapp` | **双语手册冗余单数笔误** |
| **输出语义** | `Removed_Outlier_Region` 译作“删除的离群值区域” | `quick_info` 明确“其中仅包含**有效像素数据**” | 中文命名易反向误解 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南（`Tool_State`）、边界与最佳实践

### 7.1 性能与边界说明

| 场景 | 表现与建议 |
| :--- | :--- |
| 开启 `Fill_Holes=true` 且 `Mask_Size` 较大 | 耗时明显上升（示例中 `Mask_Size=6` 即占 `49.38 ms`）；仅需有效域掩膜时可关闭 `Fill_Holes` 提速 |
| 切换至非 `Predefined` 时 `Predefined_*` 仍保持 `'undefined'` | 正常状态，由 `_UpdateParams` 管理 |

### 7.2 常见排查与最佳实践

- 若下游 `Level_Surface` 平面拟合偏移异常，检查是否错把未剔除离群点的原图传入，应双路把 `Filled_Image` 与 `Removed_Outlier_Region` 同时连入。
- 对高速产线，若 `Predefined` 范围稳定且无需动态统计，优先选用预定义上下界并酌情降低 `Mask_Size`。
