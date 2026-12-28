# `Level_Surface`（调平表面）逆向分析与技术说明

> **工具源文件**：`Level_Surface.mvtool`（`30,118` B，SHA-256 `fe292a577581df2b4f4d3d3d6b972336e9bf0f1c0876ae91019dbc00d55dd870`，`halcon_version="26.05.0.1"`，`9` 个过程，`9` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`1 / 37`｜**所属分类**：预处理 → 三维高度图像｜**总览索引**：[三维高度图像预处理专题解析](../三维高度图像预处理专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`9` 个过程签名（`7` 公开含 `_Train*`/`_Finalize` + `2` `local`）。
  - 复用阶段 4 REA 归档 `check_correct_filling_in_3d_height_images.mvapp`（`ev_477b9d36aac1de5ce5a724433aeb074d02c6497bd9f8adccc409594c2dd294e`）与 `halconcpp.dll`（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`20` 条译文）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
  - 阶段 8 实机 `merlic_creator.exe` UIA / `PrintWindow` 核验（`p8_1_3d_s4.png`，`204` 节点，**`0.98 毫秒`**）。
- **`[机制级推断]`**：依据 `Tilt Compensation` / `Curvature Compensation` 与 `halconcpp.dll` 导出符号，推断内部使用 `FitSurfaceFirstOrder` / `FitSurfaceSecondOrder` 拟合背景高度面，并用 `GenImageSurfaceFirstOrder` / `GenImageSurfaceSecondOrder` + `SubImage` 减去背景趋势并加回 `Surface_Level_Offset`。
- **`[未知项]`**：`9` 段 `<xb>` 加密体未解密；未实机切换 `Curvature Compensation`（二阶曲面）及逐帧拟合模式（`Processing Image`）。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 训练/处理双区面板（缩略图与 ROI 绘制）、参数管理与运行调度 |
| **引擎层** | `hdevenginecpp.dll` | 调用 `_Init`、`_Train*`、`<Main>`、`_Finalize` 生命周期 |
| **工具层** | `Level_Surface.mvtool` | 维护背景曲面训练态并执行拟合减除与偏移平移 |
| **算子层** | `halconcpp.dll` | 候选 `FitSurfaceFirstOrder`/`SecondOrder`、`GenImageSurface*`、`SubImage` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe (训练+处理双区)"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Level_Surface.mvtool (9p, 含 _Train* / _Finalize)"]
    Tool --> Local["local: _DefineSupportedRois / _DetermineRoi"]
    Tool --> HCpp["halconcpp.dll (FitSurface* / GenImageSurface* / SubImage)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

利用一阶平面（倾斜）或二阶曲面（弯曲）拟合 3D 高度图或灰度图中的背景趋势，将其拉平至 `Surface_Level_Offset` 基准面，消除工件装夹倾斜或镜面弯曲干扰。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`check_correct_filling_in_3d_height_images.mvapp` 中 `#34` 运行实景

![Level_Surface 实机界面](./images/p8_1_3d_s4.png)

实测配置：`水平面偏移量=0.1`、`拟合数据来源=训练图像（训练 ROI）`、`补偿方法=倾斜补偿`；左侧处理/训练双区显示 1 张训练缩略图；双路接收 `#33 Remove_Outlier_Pixels` 输出；`Tool_State=[0; 确定]`；耗时 **`0.98 毫秒`**。

### 2.3 核心约束、拟合模型与双数据源机理

- **一阶 vs 二阶补偿**：
  - `Tilt Compensation`（倾斜补偿）：$z_{\text{fit}}(r, c) = \alpha r + \beta c + \gamma$；
  - `Curvature Compensation`（曲率补偿）：二阶多项式曲面近似。
- **双拟合数据源**：
  - `Training Image (Training ROI)`：训练阶段拟合一次并复用（运行期最快，要求工件支撑倾斜固定）；
  - `Processing Image (Region/ROI for Fitting)`：每帧按当前 `Region_for_Fitting` / `ROI_for_Fitting` 与 `Alignment_Data`、`Processing_Region` 取交集重拟合。

#### 图 ②：表面拟合调平数学原理图

```mermaid
flowchart LR
    Raw["输入高度图 z(r, c)"] --> Fit["拟合面 z_fit (一阶平面 / 二阶曲面)"]
    Fit --> Sub["减除背景趋势 z - z_fit"]
    Off["Surface_Level_Offset (例: 0.1 m 或 0 自动居中)"] --> Add["平移至目标基准面"]
    Sub --> Add
    Add --> Out["输出 Leveled_Image + Fitting_Parameters"]
```

### 2.4 算法流程推演

#### 图 ③：执行流程图

```mermaid
flowchart TD
    S["触发 Level_Surface"] --> Src{"Source_for_Fitting_Data?"}
    Src -- "Training Image (Training ROI)" --> LoadFit["复用 _Train 已拟合的曲面参数"]
    Src -- "Processing Image" --> Roi["local: _DetermineRoi + 与 Processing_Region 交集"]
    Roi --> DynFit["当帧拟合一阶/二阶背景面"]
    LoadFit --> Sub["生成拟合图像 Fitting_Image 并减去趋势"]
    DynFit --> Sub
    Sub --> Shift["叠加 Surface_Level_Offset (0 则居中至灰度中值)"]
    Shift --> O["输出 Leveled_Image + Fitting_Parameters + Tool_State"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `9` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Level_Surface` | `public` | `Image, Region_for_Fitting, Processing_Region` | `Fitting_Image, Leveled_Image, Region_for_Fitting_Used` | `ToolHandle, ROI_for_Fitting, Alignment_Data, Surface_Level_Offset, Source_for_Fitting_Data` | `Fitting_Parameters` |
| `Level_Surface_DefineSupportedRois` | `local` | — | — | — | `SupportedRois` |
| `Level_Surface_DetermineRoi` | `local` | `Image, Processing_Region` | `RoiRegion, Alignment_Data` | `ToolHandle, RoiTuple` | `Success, NumberOfValidRoiRegion` |
| `Level_Surface_Finalize` | `public` | — | — | `ToolHandle` | — |
| `Level_Surface_Info` | `public` | — | — | — | `Version, Configuration, Training` |
| `Level_Surface_Init` | `public` | — | — | `ToolHandle` | — |
| `Level_Surface_Train` | `public` | — | — | `ToolHandle, Compensation_Method` | — |
| `Level_Surface_Train_RemoveData` | `public` | — | — | `ToolHandle, DataIndex` | — |
| `Level_Surface_Train_UpdateData` | `public` | `Training_Image` | — | `ToolHandle, DataIndex, Training_ROI` | — |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 枚举 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte\|int1\|int2\|uint2\|int4\|int8\|real` / `image` | `mc=false` |
| `Region_for_Fitting` | 拟合区域 | `io` | `region` | `mv=optional` |
| `Processing_Region` | 处理区域 | `io` | `region` | `mv=optional` |
| `ROI_for_Fitting` | 拟合 ROI | `ic` | `integer\|real\|string` / `roi` | `mv=true` |
| `Alignment_Data` | 对齐数据 | `ic` | `integer\|real` / `hom_mat2d` | `mv=true` |
| `Surface_Level_Offset` | 水平面偏移量 | `ic` | `integer\|real\|string` / `real` | `'0'` |
| `Source_for_Fitting_Data` | 拟合数据来源 | `ic` | `string` / `string` | `'Training Image (Training ROI)'` \| `'Processing Image (Region/ROI for Fitting)'` |
| `Compensation_Method` (`_Train`) | 补偿方法 | `ic` | `string` / `string` | `'Tilt Compensation'` \| `'Curvature Compensation'` |
| `Fitting_Image` | 拟合图像 | `oo` | `byte\|int1\|int2\|uint2\|int4\|int8\|real` / `image` | `mc=false` |
| `Leveled_Image` | 调平的图像 | `oo` | `byte\|int1\|int2\|uint2\|int4\|int8\|real` / `image` | — |
| `Region_for_Fitting_Used` | 使用的拟合区域 | `oo` | `region` | `mv=optional` |
| `Fitting_Parameters` | 拟合参数 | `oc` | `integer\|real` / `real` | 多项式系数元组 |

### 3.3 全生命周期交互时序图

#### 图 ④：初始化、训练、运行与销毁时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Level_Surface.mvtool

    Host->>HDev: Level_Surface_Info() + Level_Surface_Init(ToolHandle)
    Host->>HDev: Level_Surface_Train_UpdateData(Training_Image, ToolHandle, DataIndex, Training_ROI)
    Host->>HDev: Level_Surface_Train(ToolHandle, Compensation_Method)
    opt 移除样本
        Host->>HDev: Level_Surface_Train_RemoveData(ToolHandle, DataIndex)
    end
    loop 每帧运行
        Host->>HDev: Level_Surface(Image, Region_for_Fitting, Processing_Region, ToolHandle, ...)
        MV-->>Host: Fitting_Image + Leveled_Image + Fitting_Parameters
    end
    Host->>HDev: Level_Surface_Finalize(ToolHandle)
```

## 4. 特殊机制：训练态与运行态解耦

- 注意 **`Compensation_Method` 位于 `Level_Surface_Train` 签名而非主过程**，即使运行期切到 `Processing Image (Region/ROI for Fitting)` 仍受训练参数配置的影响。

## 5. 官方示例工程拆解

- **`check_correct_filling_in_3d_height_images.mvapp`**（`ev_477b9d36...`，`#34`）：接 `#33 Remove_Outlier_Pixels`，设 `Surface_Level_Offset=0.1`（避免浮点高度变为负数方便下游 `Scale_Gray_Range_To_8_Bit` 设 `[0.04, 0.1]`），耗时 **`0.98 ms`**，下游直连 `#35` 与 `Evaluate_Regions`（直连浮点 `Leveled_Image`）。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::FitSurfaceFirstOrder` / `HalconCpp::FitSurfaceSecondOrder` | `halconcpp.dll` | 一阶平面与二阶曲面拟合 |
| `HalconCpp::GenImageSurfaceFirstOrder` / `HalconCpp::GenImageSurfaceSecondOrder` | `halconcpp.dll` | 生成 `Fitting_Image` 背景面 |
| `HalconCpp::SubImage` | `halconcpp.dll` | 扣除倾斜/弯曲趋势并平移 |

### 6.2 官方手册 + `quick_info` + `.mvtool` + `.qm` 对账表

| 核对项 | 官方 `en-us` / `zh-cn` 手册 | 实测真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **示例文件名** | `check_correct_filling_on_3d_height_images.mvapp` | `check_correct_filling_in_3d_height_images.mvapp` | **双语手册错拼**（`on`） |
| **中文术语** | `调平表面` / `倾斜补偿` / `曲率补偿` | `.qm` 完全一致 | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南（`Tool_State`）、边界与最佳实践

- 若 `Training Image` 模式下物体装夹高度/角度发生变化，调平结果将保留残差倾斜，需改用 `Processing Image (Region/ROI for Fitting)` 并结合基准平面 `Region_for_Fitting`。
- 对 `real` 浮点 3D 高度图，建议显式指定正值 `Surface_Level_Offset`（如示例中的 `0.1`），以便后续工具或可视化保持一致的物理量程范围。
- 若存在离群飞点未先过滤，直接拟合同样会拉偏平面系数；务必将 `Remove_Outlier_Pixels` 置于本工具上游。
