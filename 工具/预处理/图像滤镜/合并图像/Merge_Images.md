# `Merge_Images`（合并图像）逆向分析与技术说明

> **工具源文件**：`Merge_Images.mvtool`（`12,557` B，SHA-256 `593573a25a4e5c71a1808418ac4686916545c9985d7193b56bf407ea501a57df`，`halcon_version="26.05.0.1"`，`5` 个过程，`5` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → 图像滤镜｜**总览索引**：[图像滤镜专题解析](../图像滤镜专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`5` 个 `public` 过程签名（主过程、`_Info` 及 `3` 个辅助公开子过程：`_Create_HDR_Image`、`_Derivate_Image`、`_Max_Abs_Image`）与 `7` 项 `Method` 枚举。
  - 复用 `halconcpp.dll` 导出表（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）与 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）。
  - 阶段 A7b 实机补拍（`a7b_mi_default.png`，`228` 节点，仅连入 `Image_1` 时实测触发黄色警告 **`[1; 需要两个输入图像]`**，耗时 **`0.22 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`17` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `3` 个公开子过程签名与 `halconcpp.dll` 导出 `AddImage`、`SubImage`、`MultImage`、`MaxImage`、`MinImage`、`AbsImage`、`SobelAmp`，推断基础算术/极值模式直接调用双图算子，`high_dynamic_range` 与 `exposure_fusion` 分别由 `_Create_HDR_Image` 与导数/最大绝对值子过程协同完成。
- **`[未知项]`**：`5` 段 `<xb>` 加密体未解密；未实机接入双曝光图像测试 HDR（`uint2`）与曝光融合（`byte`）输出结果。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染双图像入参端口、警告徽标与 `7` 方法枚举 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程及子过程 |
| **工具层** | `Merge_Images.mvtool` | 校验双图输入并分派算术/极值/HDR/曝光融合 |
| **算子层** | `halconcpp.dll` | 候选 `AddImage`、`SubImage`、`MultImage`、`MaxImage`、`MinImage`、`AbsImage` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Merge_Images.mvtool (5p, 全 public)"]
    Tool --> Sub["_Create_HDR_Image / _Derivate_Image / _Max_Abs_Image"]
    Sub --> HCpp["halconcpp.dll (Add / Sub / Mult / Max / Min / Abs)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

将尺寸对应的两幅图像 **`Image_1`** 与 **`Image_2`** 按平均、差分、乘法、极值、**高动态范围（HDR `uint2`）** 或 **曝光融合（`byte`）** 合并为单张 `Merged_Image`。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`adapt_brightness_for_measuring.mvapp` 中临时插入默认态（`0/37` 补拍，捕获真实缺图警告）

![Merge_Images 实机界面](./images/a7b_mi_default.png)

实测状态：默认插入仅自动连入 `图像 1`，`图像 2` 留空 → 左侧立即亮起黄色三角警告徽标，底部 **`工具状态=[1; 需要两个输入图像]`**，画布暂透传 `图像 1`，耗时 **`0.22 毫秒`**。

### 2.3 `7` 种合并方法与 HDR 子过程原理

#### 图 ②：7 种双图合并方法与子过程关系原理图

```mermaid
flowchart LR
    I1["Image_1 (byte)"] --> Op{"Method (7 枚举)"}
    I2["Image_2 (byte)"] --> Op
    Op -- "average / subtract / multiply / max / min" --> Arith["双图算术或极值合并 -> byte"]
    Op -- "high_dynamic_range" --> HDR["_Create_HDR_Image -> uint2 HDR"]
    Op -- "exposure_fusion" --> EF["_Derivate_Image + _Max_Abs_Image -> byte 融合"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Merge_Images"] --> C{"Image_1 与 Image_2 均已连接?"}
    C -- "否" --> W["返回 Tool_State = (1, 需要两个输入图像)"]
    C -- "是" --> R["限定 ROI / Processing_Region"]
    R --> M["按 Method (7 枚举) 合并两张图像"]
    M --> O["输出 Merged_Image + Processed_Region + Tool_State = (0, 确定)"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `5` 个过程签名全集（全部 `public`）

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Merge_Images` | `public` | `Image_1, Image_2, Processing_Region` | `Merged_Image, Processed_Region` | `ToolHandle, ROI, Alignment_Data, Method` | — |
| `Merge_Images_Create_HDR_Image` | `public` | `Image1, Image2` | `HDR` | — | — |
| `Merge_Images_Derivate_Image` | `public` | `Image` | `DerivativeX, DerivativeY` | — | — |
| `Merge_Images_Info` | `public` | — | — | — | `Version, Configuration, Training` |
| `Merge_Images_Max_Abs_Image` | `public` | `Image1, Image2` | `MaxImage` | — | — |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 枚举 |
| :--- | :--- | :---: | :--- | :--- |
| `Image_1` / `Image_2` | `图像 1` / `图像 2` | `io` | `byte` / `image` | `mc=false`（`QI_ZH` 称可接灰度与彩色） |
| `Processing_Region` | 处理区域 | `io` | `region` | `mv=optional` |
| `ROI` | `ROI` | `ic` | `integer\|real\|string` / `roi` | `mv=true` |
| `Alignment_Data` | 对齐数据 | `ic` | `integer\|real` / `hom_mat2d` | `mv=true` |
| `Method` | 方法 | `ic` | `string` | `'average'`；`average\|subtract\|multiply\|maximum\|minimum\|high_dynamic_range\|exposure_fusion` |
| `Merged_Image` | 已合并的图像 | `oo` | `byte\|uint2` / `image` | `high_dynamic_range` 输出 `uint2` |
| `Processed_Region` | 已处理区域 | `oo` | `region` | `mv=optional` |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与双图合并时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Merge_Images.mvtool

    Host->>HDev: Merge_Images_Info()
    MV-->>Host: 注册 Image_1 / Image_2 与 7 方法枚举
    loop 每帧运行
        Host->>HDev: Merge_Images(Image_1, Image_2, Processing_Region, ToolHandle, ROI, Align, Method)
        opt HDR / 曝光融合
            HDev->>MV: 调用 _Create_HDR_Image / _Derivate_Image / _Max_Abs_Image
        end
        MV-->>Host: Merged_Image + Processed_Region + Tool_State
    end
```

## 4. `7` 种合并方法说明（核验自 `QI_ZH` 与 `.qm`）

| 枚举值 | `.qm` 中文名 | 典型用途 |
| :--- | :--- | :--- |
| `average`（默认） | 平均值 | 双帧平均降噪 |
| `subtract` | 减 | 缺陷/运动差分对比 |
| `multiply` | 乘 | 掩膜调制/比例缩放 |
| `maximum` / `minimum` | 最大值 / 最小值 | 高光/阴影极值合成 |
| `high_dynamic_range` | 高动态范围 | 多曝光合成 **`uint2`** HDR 图 |
| `exposure_fusion` | 曝光融合 | 多曝光梯度加权合成 **`byte`** 图 |

## 5. 临时内存态实测案例

- 基于 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）插入默认态，实测捕获 **`Tool_State=[1; 需要两个输入图像]`**，耗时 **`0.22 ms`**。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::AddImage` / `SubImage` / `MultImage` | `halconcpp.dll` | 算术平均、减、乘 |
| `HalconCpp::MaxImage` / `MinImage` / `AbsImage` | `halconcpp.dll` | 最大/最小与最大绝对值 |
| `HalconCpp::SobelAmp` | `halconcpp.dll` | 曝光融合梯度权重 |

### 6.2 官方手册 + `quick_info` + `.mvtool` + `.qm` 对账表

| 核对项 | 官方 `zh-cn` 手册 / `QI_ZH` | 真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **`zh-cn` 模板错译** | `其中一个为空，将处理两者交集的图像部分。` | 仅处理非空一侧 | **共性错译** |
| **缺图状态实证** | — | `[1; 需要两个输入图像]`（`a7b_mi_default.png`） | 已实证 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南（`Tool_State`）与工程最佳实践

| 状态码 / 译文 | 根因与解决 |
| :--- | :--- |
| **`[1; 需要两个输入图像]`** | `Image_2` 未连接；将第二帧或预处理后图像连入 `图像 2` 端口即可解除黄色警告 |
| HDR 后下游工具报错 | `high_dynamic_range` 输出 **`uint2`**，需串联 [`Convert_Pixel_Type`](../转换像素类型/Convert_Pixel_Type.md) 或 [`Scale_Gray_Range_To_8_Bit`](../../三维高度图像/将灰度范围缩放为8位/Scale_Gray_Range_To_8_Bit.md) 再送入仅支持 `byte` 的工具 |
