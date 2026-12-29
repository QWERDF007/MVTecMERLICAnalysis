# `Reconstruct_Surface_With_Photometric_Stereo`（利用光度立体法重建表面）逆向分析、底层原理与技术说明

> **类别**：处理 / 概念工具（Concept Tools）｜**源文件**：`Reconstruct_Surface_With_Photometric_Stereo.mvtool`（`17,293` B，SHA-256 `7bec8b6c4e345602453f4cf5bd59f5866649fbeb9e7dc8aefce775fdd5414b44`，`halcon_version="26.05.0.1"`，`4` 过程 / `4` `<xb>`）  
> **官方译名对齐**：`tools_zh_CN.qm` 与实机 UI 均为 **`利用光度立体法重建表面`**（替换旧索引简写“用光度立体重建表面”）。  
> **示例命中**：`1 / 37`（`examples\mvapps\detect_only_scratches_with_photometric_stereo.mvapp`，REA `ev_2bf836c0f3e443e0196e6bd609a2d689ec5814a12ff2b9359e19a6ffe2715718`）  
> **官方资料**：**无独立 `Tool_reference` HTML**，仅由 `help\manual\{en-us,zh-cn}\Content\Tool_reference\concept_tools.html` 与 `help\quick_info\{en-us,zh-cn}\Content\Tools\Reconstruct_surface_with_photometric_stereo\` 承载说明。  
> **同族总览**：[概念工具专题解析.md](../概念工具专题解析.md)

---

## 0. 实证边界声明

| 证据类别 | 实证范围 |
| :--- | :--- |
| **`[观测事实]`** | `Reconstruct_Surface_With_Photometric_Stereo.mvtool` 全部 `4` 个过程签名与 `<docu>`；`tools_zh_CN.qm` 全量 `29` 词条；`detect_only_scratches_with_photometric_stereo.mvapp`（`ev_2bf836c0...`）实机截图 `p8_2_ps_s1.png`（`20.06 ms`）；`halconcpp.dll`（`ev_e6de4b7c...`）导出核验；`26.10.0` `release_notes.html` `0` 点名。 |
| **`[机制级推断]`** | `<xb>` 过程体内部基于 HALCON `PhotometricStereo`（未标定或按 `Tilt`/`Slant` 标定光源方向向量）求解反照率 `Albedo` 与表面梯度向量场，再通过 `DerivateVectorField`（平均/高斯曲率）与梯度积分 `ReconstructHeightFieldFromGradient` 计算 `Filtered_Image` 与 `Height_Field`。 |
| **`[未知项]`** | 全部 `4` 段过程体均为 `<xb>` 加密；未实测 `4` 光源输入、`uncalibrated` 自动光源估计与 `Select_Output=all` 下 `Height_Field` 积分耗时变化；`PhotometricStereoCalibrated` 未在 `halconcpp.dll` 导出，已排除。 |

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 呈现 3/4 路图像插槽、光源角度参数、`Select_Output` 下拉菜单与概念工具提示框；经 `hdevenginecpp.dll`（`ev_3fc52438...`）驱动。 |
| **工具契约层** | `Reconstruct_Surface_With_Photometric_Stereo.mvtool`（`4` 过程） | 约束 `Image_1..4` 与角度参数、`Select_Output` 按需跳过非必要输出计算；`_Info` 仅返回 `Configuration`。 |
| **底层视觉库** | `halconcpp.dll`（`ev_e6de4b7c...`） / `halcon.dll`（`ev_5e4c1251...`） | 执行光度立体法线性/非线性最小二乘求解、矢量场曲率微分与高度场重建。 |

```mermaid
flowchart LR
    H["merlic_creator.exe / merlic_rte.exe"] --> E["hdevenginecpp.dll (ev_3fc52438...)"]
    E --> T["Reconstruct_Surface_With_Photometric_Stereo.mvtool (4p)"]
    L["Image_1..4 (3或4路不同打光图) + Tilt/Slant"] --> T
    T --> K["halconcpp.dll (PhotometricStereo / DerivateVectorField)"]
    K --> O["Albedo / Filtered_Image / Height_Field"]
```

---

## 2. 功能定位、实景界面与核心算法原理

**一句话定位**：利用同一视角下从 `3` 或 `4` 个不同方向依次打光拍摄的图像，分离物体表面的固有反射率（`Albedo`）与三维微观法向量/曲率变化（`Filtered_Image`、`Height_Field`），让低对比度压痕、划痕与浮雕在复杂纹理背景下清晰显现。

### 2.1 实机运行界面（`detect_only_scratches_with_photometric_stereo.mvapp`）

![Reconstruct_Surface_With_Photometric_Stereo 3光源重建实景](./images/p8_2_ps_s1.png)

实机观测（`p8_2_ps_s1.png`，`241` UIA 节点，**`20.06 ms`**，`工具状态=[0; 确定]`）：
- 3 路 `Acquire_Image_From_File`（`Images with L...`）分别接入 `图像 1..3`；
- 中央视图呈现高对比度金属划痕曲率重建结果，下游直连 [Convert_Pixel_Type.md](../../../预处理/图像滤镜/转换像素类型/Convert_Pixel_Type.md)（`p8_2_ps_s2.png`，`2.51 ms`）将 `real` 输出缩放为 8 位字节图；
- 右侧 `QuickInfo` 顶部展示概念工具反馈声明。

### 2.2 光度立体表面法向量与曲率重建原理图

```mermaid
flowchart LR
    subgraph IN["多方位光源采集"]
        I1["Image_1 (Tilt_1, Slant_1)"]
        I2["Image_2 (Tilt_2, Slant_2)"]
        I3["Image_3 (Tilt_3, Slant_3)"]
        I4["Image_4 (可选第4路)"]
    end
    subgraph MODEL["朗伯反射模型求解"]
        EQ["I = rho * (n dot s)"]
        VEC["表面梯度 / 法向量场 n(x,y)"]
    end
    subgraph OUT["三类物理分离输出"]
        ALB["Albedo 反照率 (纯纹理/污渍)"]
        CURV["Filtered_Image (mean/gauss 曲率)"]
        HF["Height_Field (相对高度场积分)"]
    end
    I1 --> EQ
    I2 --> EQ
    I3 --> EQ
    I4 --> EQ
    EQ --> ALB
    EQ --> VEC
    VEC --> CURV
    VEC --> HF
```

### 2.3 核心执行流程图

```mermaid
flowchart TD
    S["输入至少 3 路图像 (Image_1..4)"] --> M{"Mode ?"}
    M -- "calibrated" --> CAL["使用 Tilt_1..4 与 Slant_1..4 构建光源矩阵"]
    M -- "uncalibrated" --> UNC["无标定近似估计光源方向与表面法向量"]
    CAL --> PS["PhotometricStereo 求解 Albedo 与梯度向量场"]
    UNC --> PS
    PS --> SO{"Select_Output 选择"}
    SO -- "albedo" --> OA["仅输出 Albedo"]
    SO -- "含 filtered image" --> CF["按 Filter (mean/gauss_curvature) 与 Mask_Radius 微分"]
    SO -- "含 height field" --> HF["对梯度向量场积分重建 Height_Field"]
    OA --> DONE["输出选定通道, Tool_State=[0; 确定]"]
    CF --> DONE
    HF --> DONE
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `4` 个公开过程签名

| # | 过程名 | `access` | 签名（`io` / `ic` → `oo` / `oc`） | 说明 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Reconstruct_Surface_With_Photometric_Stereo` | `public` | `io:(Image_1..4) ic:(ToolHandle,Mode,Tilt_1..4,Slant_1..4,Filter,Mask_Radius,Select_Output)` → `oo:(Albedo,Filtered_Image,Height_Field)` | 主重建过程 |
| 2 | `Reconstruct_Surface_With_Photometric_Stereo_Info` | `public` | `∅` → `oc:(Configuration)` | **契约孤例**：`101` 个 `_Info` 工具中唯一缺失 `Version` / `Training` |
| 3 | `Reconstruct_Surface_With_Photometric_Stereo_Init` | `public` | `ic:(ToolHandle)` → `∅` | 句柄初始化 |
| 4 | `Reconstruct_Surface_With_Photometric_Stereo_UpdateParams` | `public` | `ic:(ToolHandle,UpdatedParameterName,Mode,Select_Output)` → `∅` | 模式与输出选择联动 |

### 3.2 主过程全端口矩阵（`20` 个参数）

| 方向 | 参数名 | `.qm` 中文名 | `type` / `sem_type` | 默认值 / 范围 / 枚举 | `mc` |
| :---: | :--- | :--- | :--- | :--- | :---: |
| `io` | `Image_1` | `图像 1` | **`7` 类型**（`byte..real`）/ `image` | 必填（`mv=false`） | `optional` |
| `io` | `Image_2..4` | `图像 2..4` | **`11` 类型**（含 `cyclic\|direction\|complex\|vector_field`）/ `image` | `Image_4` 可选（`mv=false`） | `optional` |
| `oo` | `Albedo` | **`albedo`**（未译） | **`11` 类型** / `image` | 反射率图 | — |
| `oo` | `Filtered_Image` | `经滤波处理的图像` | **`11` 类型** / `image` | 曲率滤波图 | — |
| `oo` | `Height_Field` | `高度场` | **`11` 类型** / `image` | 相对高度图 | **`optional`** |
| `ic` | `ToolHandle` | `ToolHandle` | `[integer]` / `tool_handle` | — | — |
| `ic` | `Mode` | `模式` | `[string]` / `string` | `'uncalibrated'`（`calibrated` \| `uncalibrated`） | — |
| `ic` | `Tilt_1` | `倾斜度 1` | `[integer\|real]` / `real` | **`'0.0'`**，`[0, 360]` | — |
| `ic` | `Tilt_2` / `Tilt_3` / `Tilt_4` | `倾斜度 2..4` | `[integer\|real]` / `real` | **`'0'`**，`[0, 360]` | — |
| `ic` | `Slant_1` / `Slant_2` / `Slant_3` / `Slant_4` | `偏斜度 1..4` | `[integer\|real]` / `real` | `'45.0'`，`[0, 180]` | — |
| `ic` | `Filter` | `滤镜` | `[string]` / `string` | `'mean_curvature'`（`mean_curvature` \| `gauss_curvature`） | — |
| `ic` | `Mask_Radius` | `掩码半径` | `[integer]` / `integer` | `'2'`，`[1, 18]` | — |
| `ic` | `Select_Output` | `选择输出` | `[string]` / `string` | `'all'`（5 项：`all` \| `albedo` \| `filtered image` \| `albedo and filtered image` \| `filtered image and height field`） | — |

### 3.3 全生命周期时序图

```mermaid
sequenceDiagram
    autonumber
    participant Host as merlic_creator.exe
    participant Tool as Reconstruct_Surface_With_Photometric_Stereo.mvtool
    participant HAL as halconcpp.dll

    Host->>Tool: _Info()
    Tool-->>Host: 仅返回 Configuration (无 Version/Training)
    Host->>Tool: _Init(ToolHandle)
    opt 切换 Mode 或 Select_Output
        Host->>Tool: _UpdateParams(ToolHandle, Name, Mode, Select_Output)
    end
    Host->>Tool: 主过程(Image_1..4, Tilt/Slant, Filter, Mask_Radius, Select_Output)
    Tool->>HAL: PhotometricStereo + DerivateVectorField / HeightField 积分
    HAL-->>Tool: Albedo / Filtered_Image / Height_Field
    Tool-->>Host: 返回选定图像, Tool_State=[0; 确定]
```

---

## 4. `calibrated` vs `uncalibrated` 与 `Select_Output` 优化

- **标定模式（`calibrated`）**：要求准确量测各路光源方位角（`Tilt` `0..360°`）与天顶倾角（`Slant` `0..180°`），可恢复物理一致的法向量与曲率；
- **未标定模式（`uncalibrated`）**：无需事先标定灯光角度，适合快速验证划痕增强，但存在广义浅浮雕歧义（Bas-Relief Ambiguity）；
- **性能按需开关**：示例特意选择 `albedo and filtered image` 跳过耗时的 `Height_Field` 积分计算，单帧维持在 `~20 ms`。

---

## 5. 官方示例拆解（`detect_only_scratches_with_photometric_stereo.mvapp`）

- 3 路光源图，`Mode=calibrated`，`Tilt=-4.7 / -87.8 / 175.8`，`Slant=17.9 / 33 / 32.5`，`Mask_Radius=10`，`Select_Output=albedo and filtered image`，实测 **`20.06 ms`**；
- **注意**：示例 XML 中 `Tilt` 存有负值（`-4.7` / `-87.8`），说明底层接受超出 `<docu>` `min=0.000000` 的角度并在圆周上等效处理。

---

## 6. 底层算子映射与官方手册 / `.qm` 一致性核对

- **候选 HALCON C++ 符号（`halconcpp.dll` `ev_e6de4b7c...` 已命中）**：`PhotometricStereo`、`DerivateVectorField`、`MeanCurvatureFlow`、`VectorFieldToReal`、`ReconstructHeightFieldFromGradient`（`PhotometricStereoCalibrated` **未导出**，已剔除）。
- **契约与 `.qm` 偏差表**：

| 审核项 | 实测值 | 说明 |
| :--- | :--- | :--- |
| `_Info` 输出槽位 | 仅 `Configuration` | 101 个 `_Info` 工具中的**唯一孤例** |
| `Image_1` vs `Image_2..4` | `7` 类型 vs `11` 类型 | 输入像素类型声明不对称；输出仅 `Height_Field` 标 `mc=optional` |
| `Tilt_1` vs `Tilt_2..4` 默认 | `'0.0'` vs `'0'` | 浮点格式书写不统一 |
| `.qm` 留白 | `Albedo => albedo`、`albedo and filtered image => albedo 和经滤波处理的图像` | 未汉化为“反照率” |
| 独立手册 HTML | 无单页 HTML | 仅 `concept_tools.html` + `quick_info` |

---

## 7. 排错指南（`Tool_State`）与工程建议

- 实机正常态返回 `[0; 确定]`；无专属 `.qm` 错误码词条。
- 工程建议：至少提供 `3` 路方位均匀分布（如 `120°` 间隔）且无过曝/强阴影遮挡的图像；若仅做划痕检测，推荐 `Select_Output=albedo and filtered image` 并在下游接 `Convert_Pixel_Type`（`byte_scaled`）。

---

## 8. 阶段 A8b 审核校验汇总 `[观测事实]`

| 维度 | 结论 |
| :--- | :--- |
| D1 契约 / D2 符号 | `4/4` 过程、`20` 主端口；`5/5` 候选 C++ 符号命中 `halconcpp.dll` |
| D3 手册 / D4 `.qm` | 记录 `_Info` 孤例、像素类型不对称、`Tilt` 负值实证、`Albedo` 未汉化；`26.10.0` RN `0` 命中 |
| D5–D7 图表与卫生 | `./images/p8_2_ps_s1.png` 正文独立铺图；`4` 类 Mermaid 图齐全（`0` HTML 标签、`0` 表格内嵌图） |
