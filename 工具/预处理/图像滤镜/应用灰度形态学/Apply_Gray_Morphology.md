# `Apply_Gray_Morphology`（应用灰度形态学）逆向分析与技术说明

> **工具源文件**：`Apply_Gray_Morphology.mvtool`（`9,182` B，SHA-256 `42c9065e056987eeae9e878a8a3de7bb0a82724abd24653077e64df094ec5242`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → 图像滤镜｜**总览索引**：[图像滤镜专题解析](../图像滤镜专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`2` 个过程签名、`7` 项 `Method` 枚举与 `3` 项 `Mask_Shape` 枚举。
  - 复用 `halconcpp.dll` 导出表（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）与 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）。
  - 阶段 A7b 实机补拍（`a7b_gm_default.png`，`192` 节点，默认 `开运算` / `掩码半径=3.0` / `Tool_State=[0; 确定]` / **`2.95 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`22` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `Method` × `Mask_Shape` 参数及 `halconcpp.dll` 导出 `GrayErosionShape`、`GrayDilationShape`、`GrayOpeningShape`、`GrayClosingShape`、`GrayTophat`、`GrayBothat`、`GrayRangeRect`，推断按结构元形状调用对应灰度形态学算子。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实测 `uint2` 输入与 `Mask_Aspect_Ratio != 0` 时的各向异性核尺寸映射公式。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 枚举下拉（`7` 方法 × `3` 形状）、掩码半径与纵横比调节 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Apply_Gray_Morphology.mvtool` | 域限定灰度形态学滤波 |
| **算子层** | `halconcpp.dll` | 候选 `Gray*Shape`、`GrayTophat`、`GrayBothat`、`GrayRangeRect` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Apply_Gray_Morphology.mvtool (2p)"]
    Tool --> HCpp["halconcpp.dll (Gray*Shape / Tophat / Bothat / RangeRect)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

使用指定半径、纵横比与几何形状（矩形/菱形/八边形）的结构元，对灰度图执行 `7` 种灰度形态学滤波，消除或突显局部亮/暗斑点与背景起伏。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`adapt_brightness_for_measuring.mvapp` 中临时插入运行实景（`0/37` 补拍）

![Apply_Gray_Morphology 实机界面](./images/a7b_gm_default.png)

实测配置：`方法=开运算`、`掩码半径=3.0`；亮细节微弱平滑，暗孔洞轮廓保持完整；`Tool_State=[0; 确定]`；耗时 **`2.95 毫秒`**。

### 2.3 `7` 种灰度形态学操作原理

#### 图 ②：7 种灰度形态学算子关系原理图

```mermaid
flowchart LR
    Img["输入 Image (byte|uint2)"] --> E["erosion: 局部极小值"]
    Img --> D["dilation: 局部极大值"]
    E --> O["opening: 先腐蚀后膨胀 (去亮斑)"]
    D --> C["closing: 先膨胀后腐蚀 (填暗洞)"]
    O --> TH["top_hat = I - open (提亮细结构)"]
    C --> BH["bottom_hat = close - I (提暗细结构)"]
    E --> R["gray_value_range = max - min"]
    D --> R
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Apply_Gray_Morphology"] --> SE["由 Mask_Shape / Radius / Aspect_Ratio 构造结构元"]
    SE --> OP["按 Method (7 枚举) 在处理域执行形态学滤波"]
    OP --> O["输出 Filtered_Image (byte) + Processed_Region + Tool_State"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Apply_Gray_Morphology` | `public` | `Image, Processing_Region` | `Filtered_Image, Processed_Region` | `ToolHandle, ROI, Alignment_Data, Method, Mask_Radius, Mask_Aspect_Ratio, Mask_Shape` | — |
| `Apply_Gray_Morphology_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 范围 / 枚举 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte\|uint2` / `image` | `mc=false` |
| `Processing_Region` | 处理区域 | `io` | `region` | `mv=optional` |
| `ROI` | `ROI` | `ic` | `integer\|real\|string` / `roi` | `mv=true` |
| `Alignment_Data` | 对齐数据 | `ic` | `integer\|real` / `hom_mat2d` | `mv=true` |
| `Method` | 方法 | `ic` | `string` | `'opening'`；`opening\|closing\|dilation\|erosion\|top_hat\|bottom_hat\|gray_value_range` |
| `Mask_Radius` | 掩码半径 | `ic` | `real` / `number` | `'3'`（`0..100`） |
| `Mask_Aspect_Ratio` | 掩码纵横比 | `ic` | `real` / `number` | `'0'`（`-10.00..10.00`） |
| `Mask_Shape` | 掩码形状 | `ic` | `string` | `'rectangle'`；`rectangle\|rhombus\|octagon` |
| `Filtered_Image` | 经滤波处理的图像 | `oo` | `byte` / `image` | `mc=false` |
| `Processed_Region` | 已处理区域 | `oo` | `region` | `mv=optional` |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Apply_Gray_Morphology.mvtool

    Host->>HDev: Apply_Gray_Morphology_Info()
    MV-->>Host: 注册 7 方法 x 3 形状参数端口
    loop 每帧运行
        Host->>HDev: Apply_Gray_Morphology(Image, Processing_Region, ToolHandle, ...)
        HDev->>MV: 构造结构元并执行灰度形态学
        MV-->>Host: Filtered_Image + Processed_Region + Tool_State
    end
```

## 4. `Mask_Shape` 枚举对照

| 枚举值 | `.qm` 中文名 | 适用场景 |
| :--- | :--- | :--- |
| `rectangle`（默认） | 矩形 | 通用水平/垂直纹理、计算最快 |
| `rhombus` | 菱形 | 弱化斜向角点效应 |
| `octagon` | 八边形 | 近似各向同性圆形结构元 |

## 5. 临时内存态实测案例

- 基于 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）上游 `Acquire_Image_From_File` 直连本工具（未保存退出），默认 `opening` / `Mask_Radius=3.0`，耗时 **`2.95 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::GrayErosionShape` / `HalconCpp::GrayDilationShape` | `halconcpp.dll` | 按结构元形状执行腐蚀/膨胀 |
| `HalconCpp::GrayOpeningShape` / `HalconCpp::GrayClosingShape` | `halconcpp.dll` | 开运算/闭运算 |
| `HalconCpp::GrayTophat` / `HalconCpp::GrayBothat` | `halconcpp.dll` | 顶帽/底帽特征提取 |
| `HalconCpp::GrayRangeRect` | `halconcpp.dll` | 局部灰度范围滤波 |

### 6.2 官方手册 + `quick_info` + `.mvtool` + `.qm` 对账表

| 核对项 | 官方 `zh-cn` 手册 / `QI_ZH` | 真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **`zh-cn` 模板错译** | `其中一个为空，将处理两者交集的图像部分。` | 仅处理非空一侧 | **共性错译** |
| **`QI_ZH` 用词** | `使用不同的灰度形态方法滤镜图像` | 应作“过滤/滤波图像” | 名词动用瑕疵 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 提取不均匀光照背景上的细亮划痕可用 `top_hat`；提取细暗裂纹/针孔可用 `bottom_hat`。
- 注意输入支持 `uint2` 但输出 `Filtered_Image` `<docu>` 声明为 `byte`，在 16 位图像上使用前须验证动态范围是否被截断。
