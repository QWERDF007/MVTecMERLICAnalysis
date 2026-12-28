# `Scale_Gray_Range_To_8_Bit`（将灰度范围缩放为 8 位）逆向分析与技术说明

> **工具源文件**：`Scale_Gray_Range_To_8_Bit.mvtool`（`33,043` B，SHA-256 `9f0b42e079795b4fd24ed00d58d27d7997906f81d14a9149f5ce910081203607`，`halcon_version="26.05.0.1"`，`11` 个过程，`11` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`2 / 37`｜**所属分类**：预处理 → 三维高度图像｜**总览索引**：[三维高度图像预处理专题解析](../三维高度图像预处理专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`11` 个过程签名（`9` 公开含 `_DetermineGrayRange`/`_Train*`/`_Finalize`/`_UpdateParams` + `2` `local`）。
  - 复用 REA 归档：`check_correct_filling_in_3d_height_images.mvapp`（`ev_477b9d36aac1de5ce5a724433aeb074d02c6497bd9f8adccc409594c2dd294e`）与 `read_text_in_3d_height_images.mvapp`（`ev_02b69a4f54d64fe9283ba74cd1b8f08f9c05c7c193959ff987485c21f0874675`），以及 `halconcpp.dll`（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）。
  - 阶段 8 实机 `merlic_creator.exe` UIA / `PrintWindow` 核验（`p8_1_3d_s5.png`，`217` 节点，**`0.73 毫秒`**），线性映射系数精准复验。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`20` 条译文）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `Scaling_Factor`/`Scaling_Offset` 输出与 `halconcpp.dll` 导出符号，推断内部使用 `MinMaxGray` 计算区间并经 `ScaleImage` 做线性重映射截断到 `byte`（`0..255`）。
- **`[未知项]`**：`11` 段 `<xb>` 加密体未解密；未实机切换 `Training Image` 与 `Processing Image` 并测量 `Range_Expansion` 边界行为。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 训练+处理双区界面、动态联动 `_UpdateParams` |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Init`、`_Train*`、`_DetermineGrayRange`、`<Main>`、`_Finalize` |
| **工具层** | `Scale_Gray_Range_To_8_Bit.mvtool` | 确定 `[Min, Max]` 映射区间并输出 8 位图像与系数 |
| **算子层** | `halconcpp.dll` | 候选 `MinMaxGray`、`ScaleImage` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Scale_Gray_Range_To_8_Bit.mvtool (11p)"]
    Tool --> Local["local: _DefineSupportedRois / _DetermineRoi"]
    Tool --> HCpp["halconcpp.dll (MinMaxGray / ScaleImage)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

将任意像素类型（如 3D 高度浮点 `real`、16 位 `uint2`/`int2`）的灰度区间线性映射并缩放至 **`8` 位 `byte`（`0..255`）**，供只能接收 8 位图像的对齐、计数、OCR 等下游工具使用。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`check_correct_filling_in_3d_height_images.mvapp` 中 `#35` 运行实景

![Scale_Gray_Range_To_8_Bit 实机界面](./images/p8_1_3d_s5.png)

实测输出：`灰度范围来源=预定义最小/最大灰度值`、`0.04..0.1`；输出 `使用的最小灰度值=0.04`、`使用的最大灰度值=0.1`、**`缩放系数=4250.0`**、**`缩放偏移量=-170.0`**、`Tool_State=[0; 确定]`；耗时 **`0.73 毫秒`**。

### 2.3 核心数学公式与三态灰度源

$$\text{Scaling\_Factor} = \frac{255}{g_{\max} - g_{\min}}, \quad \text{Scaling\_Offset} = -g_{\min} \cdot \text{Scaling\_Factor}, \quad y = \text{clip}\!\left(\text{Factor} \cdot x + \text{Offset},\, 0,\, 255\right)$$

代入实机数值验证：`255 / (0.1 - 0.04) = 4250.0`，`-0.04 * 4250.0 = -170.0`，**与实机面板完全一致**。

#### 图 ②：线性重映射与范围外扩原理图

```mermaid
flowchart LR
    Src["源区间 [g_min, g_max] (训练 / 处理 / 预定义)"] --> Exp["Range_Expansion (0..10) 外扩裕度"]
    Exp --> Calc["Factor = 255 / (max - min), Offset = -min * Factor"]
    Calc --> Map["逐像素 y = clip(Factor * x + Offset, 0, 255)"]
    Map --> Out["Scaled_Image (8-bit byte) + Scaling_Factor + Scaling_Offset"]
```

### 2.4 算法流程推演

#### 图 ③：执行流程图

```mermaid
flowchart TD
    S["触发 Scale_Gray_Range_To_8_Bit"] --> Src{"Gray_Range_Source?"}
    Src -- "Training Image" --> T["复用 _Train / _DetermineGrayRange 所得 [Min, Max]"]
    Src -- "Processing Image" --> D["在当前图 Region/ROI 内统计 [Min, Max]"]
    Src -- "Predefined" --> P["直接采用预定义 [Min, Max]"]
    T --> Ex["按 Range_Expansion (0..10) 扩展"]
    D --> Ex
    P --> Ex
    Ex --> Sc["执行线性缩放与 0..255 裁剪 -> Scaled_Image"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `11` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Scale_Gray_Range_To_8_Bit` | `public` | `Image, Region_for_Gray_Range` | `Scaled_Image` | `ToolHandle, ROI_for_Gray_Range, Alignment_Data, Gray_Range_Source, Predefined_Minimum_Gray_Value, Predefined_Maximum_Gray_Value, Range_Expansion` | `Minimum_Gray_Value_Used, Maximum_Gray_Value_Used, Scaling_Factor, Scaling_Offset` |
| `Scale_Gray_Range_To_8_Bit_DefineSupportedRois` | `local` | — | — | — | `SupportedRois` |
| `Scale_Gray_Range_To_8_Bit_DetermineGrayRange` | `public` | `DatasetModelRoiRegion, DatasetTrainingImage` | — | `ToolHandle` | `MinGrayValue, MaxGrayValue` |
| `Scale_Gray_Range_To_8_Bit_DetermineRoi` | `local` | `Image, RegionInput` | `RoiRegion` | `ToolHandle, RoiTuple` | `Success` |
| `Scale_Gray_Range_To_8_Bit_Finalize` | `public` | — | — | `ToolHandle` | — |
| `Scale_Gray_Range_To_8_Bit_Info` | `public` | — | — | — | `Version, Configuration, Training` |
| `Scale_Gray_Range_To_8_Bit_Init` | `public` | — | — | `ToolHandle` | — |
| `Scale_Gray_Range_To_8_Bit_Train` | `public` | — | — | `ToolHandle` | — |
| `Scale_Gray_Range_To_8_Bit_Train_RemoveData` | `public` | — | — | `ToolHandle, DataIndex` | — |
| `Scale_Gray_Range_To_8_Bit_Train_UpdateData` | `public` | `Training_Image` | — | `ToolHandle, DataIndex, Training_ROI` | — |
| `Scale_Gray_Range_To_8_Bit_UpdateParams` | `public` | `Image` | — | `ToolHandle, UpdatedParameterName, Gray_Range_Source, Predefined_Minimum_Gray_Value, Predefined_Maximum_Gray_Value` | `Gray_Range_Source_Out, Predefined_Minimum_Gray_Value_Out, Predefined_Maximum_Gray_Value_Out` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 范围 / 枚举 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte\|int1\|int2\|uint2\|int4\|int8\|real` / `image` | `mc=optional` |
| `Region_for_Gray_Range` | 灰度范围区域 | `io` | `region` | `mv=optional` |
| `ROI_for_Gray_Range` | 灰度范围 ROI | `ic` | `integer\|real\|string` / `roi` | `mv=true` |
| `Alignment_Data` | 对齐数据 | `ic` | `integer\|real` / `hom_mat2d` | `mv=true` |
| `Gray_Range_Source` | 灰度范围来源 | `ic` | `string` | `'Training Image (Training Region/ROI)'` \| `'Processing Image (Region/ROI for Gray Range)'` \| `'Predefined Minimum/Maximum Gray Values'` |
| `Predefined_Minimum_Gray_Value` | 预定义最小灰度值 | `ic` | `integer\|real\|string` / `real` | `'undefined'` |
| `Predefined_Maximum_Gray_Value` | 预定义最大灰度值 | `ic` | `integer\|real\|string` / `real` | `'undefined'` |
| `Range_Expansion` | 范围扩大 | `ic` | `integer` / `integer` | `'0'`（`0..10`） |
| `Scaled_Image` | 缩放的图像 | `oo` | `byte\|int1\|int2\|uint2\|int4\|int8\|real` / `image` | **`<docu>` 列全类型，功能为输出 8 位** |
| `Minimum_Gray_Value_Used` / `Maximum_Gray_Value_Used` | 使用的最小/最大灰度值 | `oc` | `integer\|real` / `real` | 实际区间 |
| `Scaling_Factor` / `Scaling_Offset` | 缩放系数 / 缩放偏移量 | `oc` | `real` / `real` | 线性变换系数 |

### 3.3 全生命周期交互时序图

#### 图 ④：训练、灰度范围计算与运行销毁时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Scale_Gray_Range_To_8_Bit.mvtool

    Host->>HDev: _Info() + _Init(ToolHandle)
    Host->>HDev: _Train_UpdateData(Training_Image, ToolHandle, DataIndex, Training_ROI)
    Host->>HDev: _DetermineGrayRange(DatasetModelRoiRegion, DatasetTrainingImage, ToolHandle)
    MV-->>Host: MinGrayValue / MaxGrayValue
    Host->>HDev: _Train(ToolHandle)
    Host->>HDev: _UpdateParams(Image, ToolHandle, "Gray_Range_Source", ...)
    loop 每帧运行
        Host->>HDev: Scale_Gray_Range_To_8_Bit(Image, Region_for_Gray_Range, ToolHandle, ...)
        MV-->>Host: Scaled_Image + Min/Max_Used + Scaling_Factor + Scaling_Offset
    end
    Host->>HDev: _Finalize(ToolHandle)
```

## 4. 特殊机制：多阶段串联缩放与 `_DetermineGrayRange`

- `read_text_in_3d_height_images.mvapp` 中串联了**两次**本工具：`#146` 粗缩放供对齐、`#148` 按对齐后的目标 ROI 精缩放以最大化 3D 浮雕文字对比度供 OCR 使用。
- 与 `Convert_Pixel_Type` 相比，本工具提供显式训练态与物理区间外扩（`Range_Expansion`），且直接返回可用于反算物理高度的 `Scaling_Factor` 与 `Scaling_Offset`。

## 5. 官方示例工程拆解

1. **`check_correct_filling_in_3d_height_images.mvapp`**（`ev_477b9d36...`，`#35`）：接 `#34 Level_Surface`，`Predefined [0.04, 0.1]` → `4250.0 / -170.0`，耗时 **`0.73 ms`**，下游驱动 `确定与直线边缘对齐`、`在背光中计数` 与 `评估区域`。
2. **`read_text_in_3d_height_images.mvapp`**（`ev_02b69a4f...`，`#146`、`#148`）：两次调用完成粗定位与字符精增强。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::MinMaxGray` | `halconcpp.dll` | 统计训练或处理 ROI 最小/最大灰度 |
| `HalconCpp::ScaleImage` | `halconcpp.dll` | 按 `Factor` 与 `Offset` 执行线性缩放 |

### 6.2 官方手册 + `.mvtool` + `.qm` 对账表

| 核对项 | 官方 `en-us` / `zh-cn` 手册 | 实测 / `.mvtool` 真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **示例文件名（1）** | `check_correct_filling_on_3d_height_images.mvapp` | `check_correct_filling_in_3d_height_images.mvapp` | **双语手册错拼**（`on`） |
| **示例文件名（2）** | 同时列出 `read_text_in_3d_height_image.mvapp` 与 `...images.mvapp` | 仅存在复数 `read_text_in_3d_height_images.mvapp` | **双语手册冗余单数笔误** |
| **输出类型注解** | 缩放至 `8` 位 `byte` | `Scaled_Image` `<docu>` 宽列 `byte\|int1\|...\|real` | 模板复制宽声明 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南（`Tool_State`）、边界与最佳实践

- 若目标对比度极弱，检查是否因视野内存在极大离群值把 `[Min, Max]` 拉宽，导致有效高度全被压成单一灰阶；应在上游先做 `Remove_Outlier_Pixels` 或改用 `Predefined`。
- 下游如需精确浮点物理量（如 `Evaluate_Regions` 测高度），请直接连 `Level_Surface.Leveled_Image`，不要连本工具缩放后的 `Scaled_Image`（已量化损失浮点精度）。
