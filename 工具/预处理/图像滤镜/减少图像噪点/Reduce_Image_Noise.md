# `Reduce_Image_Noise`（减少图像噪点）逆向分析与技术说明

> **工具源文件**：`Reduce_Image_Noise.mvtool`（`10,728` B，SHA-256 `548ca5da7c4049bc65c29e520a32aaea74b32baeba2ca90338b489823ebdf869`，`halcon_version="26.05.0.1"`，`3` 个过程，`3` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → 图像滤镜｜**总览索引**：[图像滤镜专题解析](../图像滤镜专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`3` 个过程签名（`2` 公开 + `1` `local` **`FilterSize2Sigma`**）及 `5` 项 `Method` 枚举。
  - 复用 `halconcpp.dll` 导出表（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）与 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）。
  - 阶段 A7b 实机补拍（`a7b_rin_default.png`，`190` 节点，默认 `二项式` / `掩码半径=2` / `Tool_State=[0; 确定]` / **`2.08 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`16` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `5` 项方法枚举、`FilterSize2Sigma` 与 `halconcpp.dll` 导出 `MeanImage`、`BinomialFilter`、`SmoothImage`、`GaussFilter`、`MedianImage`，推断分别调用均值、二项式、递归、高斯与中值平滑滤波。
- **`[未知项]`**：`3` 段 `<xb>` 加密体未解密；`FilterSize2Sigma` 精确换算常数与 `Mask_Aspect_Ratio` 各向异性映射未逆向；未实测 `real` 3D 高度图平滑耗时。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 方法枚举、掩码半径/纵横比调节与预览 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Reduce_Image_Noise.mvtool` | 域限定降噪平滑与 `FilterSize2Sigma` 核参数换算 |
| **算子层** | `halconcpp.dll` | 候选 `MeanImage`、`BinomialFilter`、`SmoothImage`、`GaussFilter`、`MedianImage` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Reduce_Image_Noise.mvtool (3p)"]
    Tool --> Local["local: FilterSize2Sigma"]
    Tool --> HCpp["halconcpp.dll (Mean / Binomial / Smooth / Gauss / Median)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

利用均值、二项式（默认）、递归、高斯或中值滤波对 `7` 类像素类型（含多通道 RGB）图像执行域限定平滑降噪，且无损保留输入像素类型与通道数。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`adapt_brightness_for_measuring.mvapp` 中临时插入运行实景（`0/37` 补拍）

![Reduce_Image_Noise 实机界面](./images/a7b_rin_default.png)

实测配置：`方法=二项式`、`掩码半径=2`；铸件表面颗粒噪声明显柔和、主要结构轮廓清晰保留；`Tool_State=[0; 确定]`；耗时 **`2.08 毫秒`**。

### 2.3 `5` 种平滑核与 `FilterSize2Sigma` 机理

#### 图 ②：5 种平滑降噪核选型原理图

```mermaid
flowchart LR
    In["输入 Image (7 类像素, mc=optional)"] --> Lin["线性核: average / binomial / gauss"]
    In --> Rec["递归核: recursive (FilterSize2Sigma 换算平滑度)"]
    In --> Non["非线性核: median (去椒盐脉冲噪声)"]
    Lin --> Out["Smoothed_Image (保持像素类型与通道数)"]
    Rec --> Out
    Non --> Out
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Reduce_Image_Noise"] --> R["限定 ROI / Processing_Region"]
    R --> Sig["若需高斯/递归则调用 local FilterSize2Sigma"]
    Sig --> F["按 Method (5 枚举) 平滑滤波"]
    F --> O["输出 Smoothed_Image + Processed_Region + Tool_State"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `3` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Reduce_Image_Noise` | `public` | `Image, Processing_Region` | `Smoothed_Image, Processed_Region` | `ToolHandle, ROI, Alignment_Data, Method, Mask_Radius, Mask_Aspect_Ratio` | — |
| `FilterSize2Sigma` | `local` | — | — | `ToolHandle, FilterSize` | `Sigma` |
| `Reduce_Image_Noise_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 范围 / 枚举 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte\|int1\|int2\|uint2\|int4\|int8\|real` / `image` | `mc=optional` |
| `Processing_Region` | 处理区域 | `io` | `region` | `mv=optional` |
| `ROI` | `ROI` | `ic` | `integer\|real\|string` / `roi` | `mv=true` |
| `Alignment_Data` | 对齐数据 | `ic` | `integer\|real` / `hom_mat2d` | `mv=true` |
| `Method` | 方法 | `ic` | `string` | `'binomial'`；`average\|binomial\|recursive\|gauss\|median` |
| `Mask_Radius` | 掩码半径 | `ic` | `integer` / `integer` | `'2'`（`0..100`） |
| `Mask_Aspect_Ratio` | 掩码纵横比 | `ic` | `real` / `number` | `'0'`（`-10.00..10.00`） |
| `Smoothed_Image` | 平滑的图像 | `oo` | `byte\|int1\|int2\|uint2\|int4\|int8\|real` / `image` | `mc=optional` |
| `Processed_Region` | 已处理区域 | `oo` | `region` | `mv=optional` |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Reduce_Image_Noise.mvtool

    Host->>HDev: Reduce_Image_Noise_Info()
    MV-->>Host: 注册 5 方法与掩码参数
    loop 每帧运行
        Host->>HDev: Reduce_Image_Noise(Image, Processing_Region, ToolHandle, ...)
        opt gauss / recursive
            HDev->>MV: 调用 local FilterSize2Sigma(ToolHandle, FilterSize)
        end
        MV-->>Host: Smoothed_Image + Processed_Region + Tool_State
    end
```

## 4. `5` 种降噪核横向对比

| 枚举值 | `.qm` 中文名 | 特点 |
| :--- | :--- | :--- |
| `average` | 平均值 | 矩形等权均值，最快 |
| `binomial`（默认） | 二项式 | 近似高斯离散权重，效率与画质均衡 |
| `recursive` | 递归 | 大核尺寸下仍保持近常数耗时 |
| `gauss` | 高斯 | 经典连续高斯平滑 |
| `median` | 中值 | 有效剔除椒盐孤立噪点且保留阶跃边缘 |

## 5. 临时内存态实测案例

- 基于 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）直连本工具（未保存退出），默认 `binomial` / `Mask_Radius=2`，耗时 **`2.08 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::MeanImage` / `BinomialFilter` / `GaussFilter` | `halconcpp.dll` | 线性平滑核 |
| `HalconCpp::SmoothImage` | `halconcpp.dll` | 递归平滑核 |
| `HalconCpp::MedianImage` | `halconcpp.dll` | 非线性中值滤波 |

### 6.2 官方手册 + `.mvtool` + `.qm` 对账表

| 核对项 | 官方 `zh-cn` 手册 | 真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **`zh-cn` 模板错译** | `其中一个为空，将处理两者交集的图像部分。` | 仅处理非空一侧 | **共性错译** |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 针对 3D 高度图上的极值飞点，一般不宜单独用 `average`/`gauss`（会把飞点抹成大凸包），应优先用 [`Remove_Outlier_Pixels`](../../三维高度图像/删除离群像素/Remove_Outlier_Pixels.md) 或本工具的 `median` 模式。
- 若仅需横向或纵向平滑以抑制拉丝反光纹理，可调节 `Mask_Aspect_Ratio` 生成各向异性核。
