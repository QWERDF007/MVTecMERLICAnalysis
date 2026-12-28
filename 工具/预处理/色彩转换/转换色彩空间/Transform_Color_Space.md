# `Transform_Color_Space`（转换色彩空间）逆向分析与技术说明

> **工具源文件**：`Transform_Color_Space.mvtool`（`7,106` B，SHA-256 `43b7e664444bbda521f0771db1be4416121063ccdd090e636335a4cd8cadce33`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → 色彩转换｜**总览索引**：[色彩转换专题解析](../色彩转换专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`2` 个过程签名与 `4` 项色彩空间枚举（`hsi`/`hsv`/`hls`/`ihs`）。
  - 复用 `halconcpp.dll` 导出表（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）与 `classify_pills.mvapp`（`ev_5b1492e6a9642e2f51ce7f1a4979d2069662b0ab51a0c17a667bca72252d5e35`）。
  - 阶段 A7a 实机补拍（`a7a_tcs_live.png`，`211` 节点，默认 `色彩空间=hsi`，默认画布展示 **`图像色调`**，`Tool_State=[0; 确定]`，**`0.67 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`13` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据参数枚举与 `halconcpp.dll` 导出 `Decompose3` + `TransFromRgb`，推断先拆分 R/G/B 平面再转换至 `hsi`/`hsv`/`hls`/`ihs`，当 `Shift_Hue_Image != 0` 时对色调平面执行模 `256` 环移。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实测 `Shift_Hue_Image` 为正/负时的环移方向约定及非 3 通道输入的错误码。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 枚举下拉、色调默认预览、`Tool_State` 与对齐连线透传 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Transform_Color_Space.mvtool` | 三通道色彩空间转换与色调环移 |
| **算子层** | `halconcpp.dll` | 候选 `Decompose3`、`TransFromRgb` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Transform_Color_Space.mvtool (2p)"]
    Tool --> HCpp["halconcpp.dll (Decompose3 / TransFromRgb)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

将 8 位 RGB 彩色图像转换为 **`hsi` / `hsv` / `hls` / `ihs`** 三通道表示，输出强度/亮度、饱和度与可选环移后的色调图像，以解耦颜色与光照变化。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`classify_pills.mvapp` 中临时插入运行实景（`0/37` 补拍）

![Transform_Color_Space 实机界面](./images/a7a_tcs_live.png)

实测现象：默认 `色彩空间=hsi`，画布默认展示 **`图像色调`**（`Hue_Image`，胶囊整体低饱和均匀灰底，右下方浅色缺陷斑点显现轮廓），底部露出 `图像强度`、`图像饱和度`、`图像色调`；`Tool_State=[0; 确定]`；耗时 **`0.67 毫秒`**。

### 2.3 核心空间与色调环移机理

| `Color_Space` | 含义 | 输出端口语义映射 |
| :--- | :--- | :--- |
| `hsi`（默认） | 色调 / 饱和度 / 强度 | `Hue_Image` / `Saturation_Image` / `Intensity_Image` |
| `hsv` | 色调 / 饱和度 / 明度值 | `Hue_Image` / `Saturation_Image` / `Intensity_Image` (Value) |
| `hls` | 色调 / 亮度 / 饱和度 | `Hue_Image` / `Saturation_Image` / `Intensity_Image` (Luminance) |
| `ihs` | 强度 / 色调 / 饱和度 | 同上三张独立单通道图 |

#### 图 ②：RGB 到 HSI/HSV/HLS/IHS 转换与色调环移原理图

```mermaid
flowchart LR
    RGB["Color_Image (8-bit RGB)"] --> Dec["Decompose3 (R, G, B)"]
    Dec --> Trans["TransFromRgb (hsi / hsv / hls / ihs)"]
    Trans --> I["Intensity_Image (亮度/强度/值)"]
    Trans --> S["Saturation_Image (饱和度)"]
    Trans --> H["Hue (0..255)"]
    H --> Shift["Shift_Hue_Image (-128..128 模 256 环移)"]
    Shift --> HO["Hue_Image"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Transform_Color_Space"] --> CS["读取 Color_Space (默认 hsi) 与 Shift_Hue_Image"]
    CS --> T["分解 RGB 并调用色彩空间变换"]
    T --> SH{"Shift_Hue_Image != 0?"}
    SH -- "是" --> M["对 Hue_Image 执行模 256 环移"]
    SH -- "否" --> K["保持原始 Hue"]
    M --> O["输出 Intensity / Saturation / Hue + Tool_State"]
    K --> O
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Transform_Color_Space` | `public` | `Color_Image` | `Intensity_Image, Saturation_Image, Hue_Image` | `ToolHandle, Alignment_Data, Color_Space, Shift_Hue_Image` | — |
| `Transform_Color_Space_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 范围 / 枚举 |
| :--- | :--- | :---: | :--- | :--- |
| `Color_Image` | 彩色图像 | `io` | `byte` / `image` | `mc=false`（实际要求 RGB） |
| `Alignment_Data` | 对齐数据 | `ic` | `integer\|real` / `hom_mat2d` | `mv=true` |
| `Color_Space` | 色彩空间 | `ic` | `string` | `'hsi'`；`hsi\|hsv\|hls\|ihs` |
| `Shift_Hue_Image` | **`转换图像色调`** | `ic` | `integer` / `integer` | `'0'`（`-128..128`） |
| `Intensity_Image` | 图像强度 | `oo` | `byte` / `image` | 强度/亮度/值通道 |
| `Saturation_Image` | 图像饱和度 | `oo` | `byte` / `image` | 饱和度通道 |
| `Hue_Image` | 图像色调 | `oo` | `byte` / `image` | 色调通道（默认预览） |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Transform_Color_Space.mvtool

    Host->>HDev: Transform_Color_Space_Info()
    MV-->>Host: 注册 hsi/hsv/hls/ihs 与 Shift_Hue_Image 端口
    loop 每帧运行
        Host->>HDev: Transform_Color_Space(Color_Image, ToolHandle, Alignment_Data, Color_Space, Shift)
        HDev->>MV: RGB 分解与色彩空间变换
        MV-->>Host: Intensity / Saturation / Hue + Tool_State
    end
```

## 4. 特殊机制：`Shift_Hue_Image` 处理跨零红色

- 在 8 位 `Hue` 通道中红色同时跨越 `0` 与 `255` 两端；设定 `Shift_Hue_Image`（如 `+128` 或 `-64`）可将红色环移至图像直方图中央连续区间，便于后续单区间阈值分割。

## 5. 临时内存态实测案例

- 基于 `classify_pills.mvapp`（`ev_5b1492e6...`）直连本工具（未保存退出），默认 `hsi`、`Shift=0`，耗时 **`0.67 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::Decompose3` | `halconcpp.dll` | 拆解 RGB 三通道 |
| `HalconCpp::TransFromRgb` | `halconcpp.dll` | 转换至 `hsi`/`hsv`/`hls`/`ihs` |

### 6.2 官方手册 + `.mvtool` + `.qm` 对账表

| 核对项 | 官方 / `.qm` 文本 | 真实语义 | 结论 |
| :--- | :--- | :--- | :--- |
| **`Shift_Hue_Image` 译名** | `.qm` 译作 **`转换图像色调`** | 数值偏移/环移（`-128..128`） | **译名偏歧义** |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 当目标颜色偏灰/黑/白（低饱和度）时，`Hue_Image` 噪声极大（如本例白色胶囊边缘与背景均呈均匀中灰噪点），此时应配合 `Saturation_Image` 或 `Intensity_Image` 掩膜联合筛选。
- 与 [`Recognize_Color`](../../../处理/检查/识别颜色/Recognize_Color.md) 对比：多色分类优选 `Recognize_Color`，简单色相阈值提取优选本工具。
