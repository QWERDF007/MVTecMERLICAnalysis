# `Detect_Scratches`（检测划痕）逆向分析与技术说明

> **工具源文件**：`Detect_Scratches.mvtool`（`30,636` B，SHA-256 `ce7fcc8062e2d5227555cd32aa4acb7352380ffb0d17daf65a6050bbbc01fc4d`，`halcon_version="26.05.0.1"`，`7` 个过程：`4` `public` + `3` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`2 / 37`**（`detect_scratches_on_metal.mvapp`、`detect_only_scratches_with_photometric_stereo.mvapp`）｜**所属分类**：处理 → 缺陷检测｜**同族工具**：[Detect_Stain.md](../检测色斑/Detect_Stain.md) ｜ [Evaluate_Defect_Clusters.md](../评估缺陷群集/Evaluate_Defect_Clusters.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`7` 过程 / `7` `<xb>`（无 `_Init`、无 `_UpdateParams`、支持单选 `easyTouch`）；实锤 **`_MouseClicked` 中 `Scratch_Width_Out` 默认 `'2'`**，与主过程 `Scratch_Width` 默认 **`'5'`** 不一致。
  - REA 归档复用：`detect_scratches_on_metal.mvapp`（`ev_7b4440190f55705fa0141f7856c7c7676818b7204399117ff2526b4735d5f237`，`5→5`）与 `detect_only_scratches_with_photometric_stereo.mvapp`（`ev_2bf836c0f3e443e0196e6bd609a2d689ec5814a12ff2b9359e19a6ffe2715718`，`5→5`），均无专属子目录或 `serialized_item_*`。
  - 实机 UIA / `PrintWindow`：`detect_scratches_on_metal.mvapp` Tool `#90`（`p4_2_scr_s2.png`，`213` 节点，`数量=1`、`长度=1159.2183`、`直线度=0.3206712`、`17.20 ms`）。
  - 双语手册（`detect_scratches.html`）、`quick_info`、`tools_zh_CN.qm`（`17` 条精确词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
- **`[机制级推断]`**：基于 `Scratch_Width` / `Scratch_Contrast` / `Scratch_Property` 输入与 `Scratches` (`xld`) → `XLD2Region` 管线，高度符合 Steger `LinesGauss` 细线检测 + 长度筛选 + `FitLineContourXld` 直线度评估模型。
- **`[未知项]`**：`7` 段 `<xb>` 加密体未解密；`Straightness` 的精确误差归一化公式（RMS vs 最大垂直偏差）以及 `_MouseClicked` `Scratch_Width_Out='2'` 是否仅影响未命中兜底输出尚未动态 Hook 验证。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染绿色 XLD 划痕轮廓、处理 `easyTouch` 鼠标悬停/点击事件 |
| **桥接层** | `hdevenginecpp.dll` | 调度 `4` 个 `public` 过程 |
| **工具契约层** | `Detect_Scratches.mvtool`（`7` 过程） | 封装划痕宽/对比度/极性/最小长度约束、点击学习与 XLD→Region 转换 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `LinesGauss`、`FitLineContourXld`、`AffineTransContourXld` |

#### 图 ①：架构图（宿主交互与 Steger 细线提取分层）

```mermaid
flowchart LR
    HOST["merlic_creator / merlic_rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Detect_Scratches.mvtool (7 过程 / 7 xb)"]
    MVT --> LN["halconcpp.dll::LinesGauss (推断)"]
    LN --> FIT["halconcpp.dll::FitLineContourXld (推断)"]
    FIT --> X2R["local _XLD2Region"]
    X2R --> OUT["Scratches (XLD) + Scratches_Regions + Number / Length / Straightness"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在单通道字节图（彩色图仅取红通道）或光度立体曲率图中提取满足指定宽度、对比度、明暗极性与最小长度的细长划痕亚像素 XLD 轮廓，并同步输出栅格区域、数量、长度与直线度。

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`detect_scratches_on_metal.mvapp` 中 Tool `#90` 实测视图（`p4_2_scr_s2.png`）

![Detect_Scratches 在 detect_scratches_on_metal 中的实机界面](./images/p4_2_scr_s2.png)

- **实测要点**：参数为 `划痕宽度=8.0`、`划痕对比度=70`、`划痕属性=亮`、`最小划痕长度=50.0`；画布绿色轮廓完整覆盖金属表面斜向长划痕；底栏输出 `数量=1`、`长度=1159.2183`、`直线度=0.3206712`，耗时 **`17.20 ms`**（XML 存档 `8.837 ms`）。

### 2.3 核心参数机理与直线度含义

- **`Scratch_Width`（`1.0..15.0`，默认 `5`）**：控制高斯线检测核尺度（宽划痕易漏检时增大）。
- **`Scratch_Contrast`（`0.0..255.0`，默认 `10`）**：控制滞后阈值门限。
- **`Scratch_Property`**：`'dark'`（默认）或 `'light'`（金属反光划痕多用 `'light'`）。
- **`Straightness`**：划痕相对拟合直线的偏离程度，**值越小越接近直线**。
- **`Scratches_Regions` 合并行为**：相邻 XLD 轮廓栅格化为区域后可能相连，因此区域数可能少于 `Number`。

#### 图 ②：原理图（宽度尺度 / 极性剖面与 XLD 直线度偏离）

```mermaid
flowchart LR
    PROF["灰度横截面剖面 (宽度 w / 对比度 c / light or dark)"] --> HESS["高斯二阶导极值定位 (亚像素中心线)"]
    HESS --> FILT["最小长度过滤 (>= Minimum_Scratch_Length)"]
    FILT --> LINE["拟合基准直线 -> 计算偏差 Straightness"]
    FILT --> RAST["local _XLD2Region -> Scratches_Regions (相邻可合并)"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（`easyTouch` 悬停/点击学习与帧检测分支）

```mermaid
flowchart TD
    M{"调用路径"} -->|"悬停预览"| MM["_MouseMoved -> TempScratches_Out"]
    M -->|"点击学习"| MC["_MouseClicked -> _Learn -> 输出 *_Out"]
    M -->|"帧运行"| DOM["裁剪 ROI 并集 Processing_Region (叠加 Alignment_Data)"]
    DOM --> FS["local _FindScratches (Width/Contrast/Property/MinLen)"]
    FS --> XR["local _XLD2Region -> Scratches_Regions"]
    XR --> OUT["输出 Scratches / Number / Length / Straightness"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `7` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`oo`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Detect_Scratches` | `public` | `io:(Image, Processing_Region)` `oo:(Scratches, Scratches_Regions)` `ic:(ToolHandle, ROI, Alignment_Data, Scratch_Width, Scratch_Contrast, Scratch_Property, Minimum_Scratch_Length)` `oc:(Number, Length, Straightness)` | 主执行入口 |
| 2 | `Detect_Scratches_FindScratches` | `local` | `io:(Image)` `oo:(Scratches)` `ic:(ToolHandle, Scratch_Width, Scratch_Contrast, Scratch_Property, Minimum_Scratch_Length)` `oc:(IsOkay, Number_Scratches)` | 细线提取内核 |
| 3 | `Detect_Scratches_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |
| 4 | `Detect_Scratches_Learn` | `local` | `io:(TestImage)` `ic:(ToolHandle, Row, Column)` `oc:(Scratch_Property, Scratch_Contrast, Scratch_Width, Length, IsOkay)` | 点击学习参数 |
| 5 | `Detect_Scratches_MouseClicked` | `public` | `io:(Image, Processing_Region)` `ic:(ToolHandle, MouseCoordinateX/Y, MouseButton, Scratch_Width/Contrast/Property/MinLen, ROI, Alignment_Data)` `oc:(Scratch_Width_Out='2'!, Contrast_Out='10', Property_Out='dark', MinLen_Out='10')` | 单选 `easyTouch` 学习（**默认漂移**） |
| 6 | `Detect_Scratches_MouseMoved` | `public` | `io:(Image, Processing_Region)` `oo:(TempScratches_Out)` `ic:(ToolHandle, MouseCoordinateX/Y, MouseButton, ROI, Alignment_Data)` | 悬停预览 |
| 7 | `Detect_Scratches_XLD2Region` | `local` | `io:(Image, ScratchesXLD)` `oo:(Scratches)` `ic:(ToolHandle)` | XLD 栅格化为区域 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 默认值 / 范围或枚举 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） | `image` / `byte` / `mv=false` | `multichannel=false` |
| `io` | `Processing_Region`（处理区域） | `region` / `mv=optional` | 空 |
| `ic` | `ROI`（ROI） / `Alignment_Data`（对齐数据） | `roi` / `hom_mat2d` / `mv=true` | 空 / 单位阵 |
| `ic` | `Scratch_Width`（划痕宽度） | `extent` / `integerreal` | **`5`**，`[1.0, 15.0]`（`_MouseClicked` `_Out` 写 **`2`**） |
| `ic` | `Scratch_Contrast`（划痕对比度） | `grayval` / `integerreal` | `10`，`[0.0, 255.0]` |
| `ic` | `Scratch_Property`（划痕属性） | `string` | `'dark'`（`'light'` / `'dark'`） |
| `ic` | `Minimum_Scratch_Length`（最小划痕长度） | `extent` / `integerreal` | `10`，`[3.0, 200.0]` |
| `oo` | `Scratches`（划痕） / `Scratches_Regions`（划痕区域） | `xld` (`mv=true`) / `region` (`mv=optional`) | 轮廓与区域 |
| `oc` | `Number`（数量）/ `Length`（长度）/ `Straightness`（直线度） | `integer` / `extent` / `number` | 计数与几何度量 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无 `_Init`/`_UpdateParams` 单选 `easyTouch` 交互）

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者
    participant Host as merlic_creator / rte
    participant Tool as Detect_Scratches.mvtool

    Host->>Tool: Detect_Scratches_Info()
    Tool-->>Host: Version, Configuration, Training
    User->>Host: 悬停划痕处
    Host->>Tool: _MouseMoved(Image, MouseX, MouseY, ROI, Alignment_Data)
    Tool-->>Host: TempScratches_Out
    User->>Host: 单击目标划痕 (easyTouch)
    Host->>Tool: _MouseClicked(...) -> local _Learn(Row, Column)
    Tool-->>Host: Scratch_Width_Out (docu 默认 2), Contrast_Out, Property_Out, MinLen_Out
    loop 每帧执行
        Host->>Tool: Detect_Scratches(Image, Processing_Region, ROI, Alignment_Data, Params)
        Tool-->>Host: Scratches (XLD), Scratches_Regions, Number, Length, Straightness
    end
```

---

## 4. 特殊机制：`easyTouch` 与光度立体串联

本工具**不支持 `easyTouch+`**（仅单选学习一条代表性划痕）且**无 `_Save`/`_Load`**。在反光金属面或压痕场景中，常与概念工具 `Reconstruct_Surface_With_Photometric_Stereo` 串联，先用多光源法线分离纹理与划痕后再执行本工具。

---

## 5. 官方示例工程拆解（`2 / 37`）

| 示例工程（Tool ID） | 上游预处理 | 关键参数（`Width / Contrast / Prop / MinLen`） | 输出结果 | 耗时（XML / 实机） |
| :--- | :--- | :--- | :--- | :---: |
| `detect_scratches_on_metal.mvapp`（`#90`） | `Adapt_Brightness` (`#89`) | `8 / 70 / light / 50` | `Number=1`, `Length=1159.22 px`, `Straightness=0.3207` | `8.837 ms` / `17.20 ms` |
| `detect_only_scratches_with_photometric_stereo.mvapp`（`#6`） | 3 图光度立体 (`#4`) + `Convert_Pixel_Type` (`#5`) | `9 / 26.4 / light / 90` | `Number=0`, `Length=[]`, `Straightness=[]`（演示帧无达标划痕） | `3.337 ms` / — |

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `LinesGauss` | C=`6` / C++=`5` | Steger 细线亚像素轮廓提取（推断） |
| `FitLineContourXld` | C=`0` / C++=`5` | 基准直线拟合与直线度计算（推断） |
| `AffineTransContourXld` | C=`0` / C++=`3` | `Alignment_Data` 轮廓坐标变换（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` 真值 | 官方手册 / `.qm` | 判定 |
| :--- | :--- | :--- | :--- |
| **`_MouseClicked` 默认值漂移** | 主过程 `Scratch_Width='5'`；`_MouseClicked` **`Scratch_Width_Out='2'`** | 手册仅列主过程默认值 `5` | **原厂 `.mvtool` 契约默认不一致** |
| **`ROI` / `Processing_Region` 空值规则** | 单空取非空侧 | `zh-cn` 手册 `2` 处写 **`“其中一个为空，将处理两者交集的图像部分”`** | **共性模板错译** |
| **示例计数 / 26.10 RN** | `2 / 37` / `0` 处点名 | 手册列 `2` 份 | 一致 |

---

## 7. 排错指南与最佳实践

- **漏检宽或低对比划痕**：优先检查 `Scratch_Property`（亮/暗反了必然全漏），再逐步放大 `Scratch_Width`（上限 `15.0`）并降低 `Scratch_Contrast`；对于彩色表面划痕，注意工具仅使用**红通道**。
- **误报反光纹理**：可搭配 `Reconstruct_Surface_With_Photometric_Stereo` 先消除平面色彩印刷纹理，或提高 `Minimum_Scratch_Length`（最高 `200.0`）并结合 `Straightness` 在下游用 `Evaluate_Expression` 过滤弯曲伪边缘。
