# `Emphasize_Edges`（突出边缘）逆向分析与技术说明

> **工具源文件**：`Emphasize_Edges.mvtool`（`8,313` B，SHA-256 `d7c8c5f4ad1cf2b4dda580f6bf9101f9b12302ba78f4daf5d338d6078b021620`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → 图像滤镜｜**总览索引**：[图像滤镜专题解析](../图像滤镜专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`2` 个过程签名、`8` 项 `Method` 枚举与 `Mask_Radius` (`1..100`, 默认 `'1'`)。
  - 复用 `halconcpp.dll` 导出表（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）与 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）。
  - 阶段 A7b 实机补拍（`a7b_ee_default.png`，`193` 节点，默认 `索贝尔` / `掩码半径=1` / `Tool_State=[0; 确定]` / **`1.69 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`18` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `8` 项枚举及 `halconcpp.dll` 导出 `SobelAmp`、`Laplace`、`HighpassImage`、`LinesGauss`、`EdgesImage`，推断按方法分派梯度幅值、高通锐化或线/方向微分核。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实测 `clarity` 与 `lines` 在高噪图和 `uint2` 图上的精确输出缩放系数。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | `8` 方法下拉、掩码半径调节与边缘图渲染 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Emphasize_Edges.mvtool` | 域限定边缘增强与微分滤波 |
| **算子层** | `halconcpp.dll` | 候选 `SobelAmp`、`Laplace`、`HighpassImage`、`LinesGauss`、`EdgesImage` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Emphasize_Edges.mvtool (2p)"]
    Tool --> HCpp["halconcpp.dll (SobelAmp / Laplace / HighpassImage / LinesGauss)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

提供 `8` 种梯度、拉普拉斯、高通与方向微分滤波器，突出图像中的边缘、线条或高频锐度细节以改善对比度。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`adapt_brightness_for_measuring.mvapp` 中临时插入运行实景（`0/37` 补拍）

![Emphasize_Edges 实机界面](./images/a7b_ee_default.png)

实测配置：`方法=索贝尔`、`掩码半径=1`；铸件内外轮廓被清晰提取为高亮细边、平坦背景压暗为黑；`Tool_State=[0; 确定]`；耗时 **`1.69 毫秒`**。

### 2.3 `8` 种边缘突出方法分类原理

#### 图 ②：8 种边缘增强滤波器分组原理图

```mermaid
flowchart LR
    In["输入 Image (byte|uint2)"] --> G1["梯度幅值类: sobel / horizontal / vertical"]
    In --> G2["二阶与锐化类: laplace / highpass / clarity"]
    In --> G3["平滑边缘与线类: gauss / lines"]
    G1 --> Out["Emphasized_Image (byte)"]
    G2 --> Out
    G3 --> Out
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Emphasize_Edges"] --> R["限定 ROI / Processing_Region"]
    R --> M["依据 Method (8 枚举) 与 Mask_Radius (1..100) 计算响应"]
    M --> O["输出 Emphasized_Image (byte) + Processed_Region + Tool_State"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Emphasize_Edges` | `public` | `Image, Processing_Region` | `Emphasized_Image, Processed_Region` | `ToolHandle, ROI, Alignment_Data, Method, Mask_Radius` | — |
| `Emphasize_Edges_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 范围 / 枚举 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte\|uint2` / `image` | `mc=false` |
| `Processing_Region` | 处理区域 | `io` | `region` | `mv=optional` |
| `ROI` | `ROI` | `ic` | `integer\|real\|string` / `roi` | `mv=true` |
| `Alignment_Data` | 对齐数据 | `ic` | `integer\|real` / `hom_mat2d` | `mv=true` |
| `Method` | 方法 | `ic` | `string` | `'sobel'`；`sobel\|gauss\|laplace\|highpass\|clarity\|lines\|horizontal\|vertical` |
| `Mask_Radius` | 掩码半径 | `ic` | `integer` / `integer` | `'1'`（`1..100`） |
| `Emphasized_Image` | 增强的图像 | `oo` | `byte` / `image` | `mc=false` |
| `Processed_Region` | 已处理区域 | `oo` | `region` | `mv=optional` |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Emphasize_Edges.mvtool

    Host->>HDev: Emphasize_Edges_Info()
    MV-->>Host: 注册 8 方法与 Mask_Radius 端口
    loop 每帧运行
        Host->>HDev: Emphasize_Edges(Image, Processing_Region, ToolHandle, ROI, Align, Method, Radius)
        HDev->>MV: 计算边缘增强滤波
        MV-->>Host: Emphasized_Image + Processed_Region + Tool_State
    end
```

## 4. `8` 种 `Method` 枚举对照

| 枚举值 | `.qm` 中文译名 | 主要特征 |
| :--- | :--- | :--- |
| `sobel`（默认） | 索贝尔 | 各向同性梯度幅值 |
| `gauss` | 高斯 | 高斯导数边缘响应（抗噪较好） |
| `laplace` | 拉普拉斯 | 二阶微分过零/全向细节 |
| `highpass` | 高通 | 抑制低频、保留高频跳变 |
| `clarity` | 清晰 | 叠加增强原图锐度 |
| `lines` | 线 | 突出细线结构 |
| `horizontal` | 水平 | 突出水平方向梯度边缘 |
| `vertical` | 垂直 | 突出垂直方向梯度边缘 |

## 5. 临时内存态实测案例

- 基于 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）直连本工具（未保存退出），默认 `sobel` / `Mask_Radius=1`，耗时 **`1.69 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::SobelAmp` / `HalconCpp::Laplace` | `halconcpp.dll` | 梯度幅值与拉普拉斯微分 |
| `HalconCpp::HighpassImage` / `HalconCpp::LinesGauss` / `HalconCpp::EdgesImage` | `halconcpp.dll` | 高通、线条与高斯导数边缘增强 |

### 6.2 官方手册 + `.mvtool` + `.qm` 对账表

| 核对项 | 官方 `zh-cn` 手册 | 真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **`zh-cn` 模板错译** | `其中一个为空，将处理两者交集的图像部分。` | 仅处理非空一侧 | **共性错译** |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 若原图存在明显颗粒噪声，直接调用 `sobel`/`laplace` 会大幅放大噪点，建议先串联 [`Reduce_Image_Noise`](../减少图像噪点/Reduce_Image_Noise.md) 再增强边缘。
- 注意高精度亚像素测量工具（如 `Measure_Circle`）通常直接在原图上提取边缘即可，一般不需要预先做锐化，避免引入边缘位置偏移。
