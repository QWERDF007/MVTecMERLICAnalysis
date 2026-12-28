# `Rotate_Image`（旋转图像）逆向分析与技术说明

> **工具源文件**：`Rotate_Image.mvtool`（`11,929` B，SHA-256 `e330ead4c4c17b0241e3d332c712b200f42257f63f6da6665651445895ddd7ca`，`halcon_version="26.05.0.1"`，`4` 个过程，`4` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`1 / 37`｜**所属分类**：预处理 → 图像几何变换｜**总览索引**：[图像几何变换专题解析](../图像几何变换专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`4` 个过程签名（含 `_Init` 与 `_UpdateParams`）与 `5` 项插值枚举。
  - 复用阶段 1 REA 归档 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb472eacefc8d8306d7907d2a94c3c9747c416e05531bdd8062e2aa945`）与 `halconcpp.dll`（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`15` 条译文）核验；**发现双语手册均漏列 `adapt_brightness_for_measuring.mvapp`**；`26.10.0` `release_notes.html` **`0`** 处点名。
  - 阶段 8 实机 `merlic_creator.exe` UIA / `PrintWindow` 核验（`p8_4_ab_s1.png`，`182` 节点，**`3.04 毫秒`**）。
- **`[机制级推断]`**：依据 `ROI_Rotation_Center`、`Angle`、`Keep_Image_Size`、`Rotated_Alignment_Data` 与 `halconcpp.dll` 导出符号，推断内部使用 `HomMat2dRotate`（绕默认图像中心或点 ROI 旋转）配合 `AffineTransImage` / `RotateImage` 与 `5` 种插值核，并同步输出旋转后的仿射矩阵。
- **`[未知项]`**：`4` 段 `<xb>` 加密体未解密；未实机对比 `Keep_Image_Size=0`（扩展画布）与非零角度裁剪角落及 `ROI_Rotation_Center` 重置逻辑。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 点 ROI 画布交互、角度控制、`Tool_State` 与分支触发器连线 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Init` / `_UpdateParams` / `<Main>` |
| **工具层** | `Rotate_Image.mvtool` | 限制单一旋转中心点 ROI，计算旋转图像与对齐矩阵 |
| **算子层** | `halconcpp.dll` | 候选 `RotateImage`、`AffineTransImage`、`HomMat2dRotate` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Rotate_Image.mvtool (4p)"]
    Tool --> HCpp["halconcpp.dll (RotateImage / HomMat2dRotate / AffineTransImage)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

围绕图像中心或指定点 ROI 按 **`Angle`（`-180°..+180°`）** 旋转单通道 8 位灰度图，可选保持原尺寸或扩画布，并同步输出 **`Rotated_Alignment_Data`** 供下游对齐/测量工具接续坐标。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`adapt_brightness_for_measuring.mvapp` 中 `#3 Constant Image` 实景

![Rotate_Image 实机界面](./images/p8_4_ab_s1.png)

实测配置：`角度=0.0`、`保持图像大小=1`（内部 XML 记录 `Interpolation_Method=bilinear`）；上游接 `从文件获取图像` 与条件分支 `默认触发器`；`Tool_State=[0; 确定]`；耗时 **`3.04 毫秒`**；下游直连 `通过匹配确定对齐` 与双路 `调整亮度`。

### 2.3 核心约束、方向约定与旋转中心机理

- **角度方向约定**（核验自 `QI_ZH`）：`+1°..+180°` 为**逆时针**，`-1°..-180°` 为**顺时针**。
- **旋转中心**：默认绕图像中心；绘制或接入点 ROI（`ROI_Rotation_Center`）后改绕该点旋转；更改前建议按 `quick_info` 提示先将 `Angle` 重置为 `0`。
- **对齐矩阵传播**：当存在上游 `Alignment_Data` 时输出同步旋转后的 `Rotated_Alignment_Data`。

#### 图 ②：绕自定义中心旋转与画布尺寸策略原理图

```mermaid
flowchart LR
    Img["输入 byte 图像 + 可选 Alignment_Data"] --> Center["旋转中心 (默认图像中心 / 点 ROI)"]
    Center --> Mat["构建旋转矩阵 R(Angle) (正值逆时针)"]
    Mat --> Size{"Keep_Image_Size?"}
    Size -- "1 (保持原尺寸)" --> Crop["裁剪至原 W x H (角落可能截断)"]
    Size -- "0 (不保持)" --> Expand["扩画布完整保留四角 (补零)"]
    Crop --> Out["Rotated_Image + Rotated_Alignment_Data"]
    Expand --> Out
```

### 2.4 算法流程推演

#### 图 ③：执行流程图

```mermaid
flowchart TD
    S["触发 Rotate_Image"] --> RC["解析 ROI_Rotation_Center (若空则取图像中心)"]
    RC --> M["叠加 Angle 与 Alignment_Data 生成仿射变换"]
    M --> I["按 Interpolation_Method (5 枚举) 与 Keep_Image_Size 重采样"]
    I --> O["输出 Rotated_Image + Rotated_Alignment_Data + Tool_State"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `4` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Rotate_Image` | `public` | `Image` | `Rotated_Image` | `ToolHandle, Alignment_Data, ROI_Rotation_Center, Angle, Interpolation_Method, Keep_Image_Size` | `Rotated_Alignment_Data` |
| `Rotate_Image_Info` | `public` | — | — | — | `Version, Configuration, Training` |
| `Rotate_Image_Init` | `public` | — | — | `ToolHandle` | — |
| `Rotate_Image_UpdateParams` | `public` | — | — | `ToolHandle, UpdatedParameterName, ROI_Rotation_Center` | `ROI_Rotation_Center_Out` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 | 枚举 / 范围 |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `Image` | 图像 | `io` | `byte` / `image` | — | `mc=false` |
| `Alignment_Data` | 对齐数据 | `ic` | `integer\|real` / `hom_mat2d` | — | `mv=true` |
| `ROI_Rotation_Center` | `ROI 旋转中心` | `ic` | `integer\|real\|string` / `roi` | — | `mv=true`（点 ROI） |
| `Angle` | 角度 | `ic` | `integer\|real` / `angle` | `'0'` | `-180.0..180.0` |
| `Interpolation_Method` | 插值法 | `ic` | `string` | `'constant'` | `bicubic` \| `bilinear` \| `constant` \| `nearest_neighbor` \| `weighted` |
| `Keep_Image_Size` | 保持图像大小 | `ic` | `integer` / `condition` | `'1'` | `0` / `1` |
| `Rotated_Image` | 已旋转的图像 | `oo` | `byte` / `image` | — | 仅声明 `byte` |
| `Rotated_Alignment_Data` | 已旋转的对齐数据 | `oc` | `integer\|real` / `hom_mat2d` | — | `mv=true` |

### 3.3 全生命周期交互时序图

#### 图 ④：初始化、点 ROI 更新与运行期时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Rotate_Image.mvtool

    Host->>HDev: Rotate_Image_Info() + Rotate_Image_Init(ToolHandle)
    opt 修改旋转中心 ROI
        Host->>HDev: Rotate_Image_UpdateParams(ToolHandle, "ROI_Rotation_Center", ROI_Rotation_Center)
        MV-->>Host: ROI_Rotation_Center_Out
    end
    loop 每帧运行
        Host->>HDev: Rotate_Image(Image, ToolHandle, Alignment_Data, ROI_Rotation_Center, Angle, Method, Keep)
        MV-->>Host: Rotated_Image + Rotated_Alignment_Data
    end
```

## 4. `5` 种插值核横向对比（与 `Resize_Image`/`Zoom_Image` 共享枚举）

| 枚举值 | `.qm` 中文译名 | 常见术语与质量/耗时特征 |
| :--- | :--- | :--- |
| `bicubic` | 双三次 | 16 邻域像素；质量最高、耗时最长 |
| `bilinear` | 双线性 | 4 邻域加权；质量与耗时均衡 |
| `constant` | 常数 | **默认值**；4 邻域等权（平滑效果强） |
| `nearest_neighbor` | 邻域 | 译名易歧义，实为**最近邻**；最快但锯齿明显 |
| `weighted` | 加权 | 抗混叠加权插值 |

## 5. 官方示例工程拆解

- **`adapt_brightness_for_measuring.mvapp`**（`ev_c6157ffb...`，`#3 Constant Image`）：受 `#2 Branch_On_Condition` `Default_Trigger` 控制作为无须旋转时的透传直通分支（`Angle=0`, `Interpolation_Method=bilinear`, `Keep_Image_Size=1`），实机耗时 **`3.04 ms`**。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::RotateImage` / `HalconCpp::AffineTransImage` | `halconcpp.dll` | 图像旋转与插值重采样 |
| `HalconCpp::HomMat2dRotate` | `halconcpp.dll` | 构建旋转矩阵并传播 `Rotated_Alignment_Data` |

### 6.2 官方手册 + `quick_info` + `.mvtool` + `.qm` 对账表

| 核对项 | 官方 `en-us` / `zh-cn` 手册 | 实测真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **示例列表** | **均列 `0` 份示例** | 实命中 **`1 / 37`**（`adapt_brightness_for_measuring.mvapp`） | **双语手册漏列示例** |
| **`.qm` 插值译名** | `nearest_neighbor` → `邻域` | 通常称“最近邻” | 术语偏简略 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南（`Tool_State`）、边界与最佳实践

- 若只需在原图上旋转局部检测 ROI 而非旋转整张图像，优先使用 [`Align_Image`](../../../对齐/对齐图像/Align_Image.md) 或 [`Crop_Image`](../../裁剪图像/Crop_Image.md)（避免整图插值带来的边缘模糊与耗时开销）。
- 更换 `ROI_Rotation_Center` 前先归零 `Angle`，避免在已旋转视图上点错原始坐标。
