# `Transform_To_Grayscale_Image`（转换为灰度图像）逆向分析与技术说明

> **工具源文件**：`Transform_To_Grayscale_Image.mvtool`（`5,255` B，SHA-256 `34aed8ab3e9baffc8dd50856dfff9916c7153e82b28efd1c73e6a1b1868582ae`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → 色彩转换｜**总览索引**：[色彩转换专题解析](../色彩转换专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约与 `2` 个过程签名（含 `Alignment_Data`）。
  - 复用 `halconcpp.dll` 导出表（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）与 `classify_pills.mvapp`（`ev_5b1492e6a9642e2f51ce7f1a4979d2069662b0ab51a0c17a667bca72252d5e35`）。
  - 阶段 A7a 实机补拍（`a7a_ttg_live.png`，`171` 节点，`Tool_State=[0; 确定]`，**`0.55 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`5` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `halconcpp.dll` 导出 `Rgb1ToGray`，推断内部采用 HALCON 标准亮度加权公式 $g = 0.299 R + 0.587 G + 0.114 B$ 将 3 通道彩图转为单通道 `byte` 灰度图。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实测若输入本身已是单通道灰度图时是否透传或报错。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染灰度图与对齐连线 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Transform_To_Grayscale_Image.mvtool` | 彩色转灰度 |
| **算子层** | `halconcpp.dll` | 候选 `Rgb1ToGray` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Transform_To_Grayscale_Image.mvtool (2p)"]
    Tool --> HCpp["halconcpp.dll (Rgb1ToGray)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

将输入的 RGB 彩色图像转换为单通道 `byte` 灰度图像 `Grayscale_Image`，以便喂入仅接受灰度图的测量、对齐、匹配与 OCR 工具。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`classify_pills.mvapp` 中临时插入运行实景（`0/37` 补拍）

![Transform_To_Grayscale_Image 实机界面](./images/a7a_ttg_live.png)

实测输出：蓝白胶囊平滑转为标准单通道灰度图；`Tool_State=[0; 确定]`；耗时 **`0.55 毫秒`**。

### 2.3 核心转换原理

#### 图 ②：亮度加权转换原理图 `[机制级推断]`

```mermaid
flowchart LR
    RGB["Color_Image (byte RGB 3 通道)"] --> W["g = 0.299*R + 0.587*G + 0.114*B"]
    W --> Gray["Grayscale_Image (byte 单通道)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Transform_To_Grayscale_Image(Color_Image)"] --> C["调用亮度加权灰度转换"]
    C --> O["输出 Grayscale_Image 与 Tool_State = (0, 确定)"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Transform_To_Grayscale_Image` | `public` | `Color_Image` | `Grayscale_Image` | `ToolHandle, Alignment_Data` | — |
| `Transform_To_Grayscale_Image_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `<docu>` `type_list` / `sem_type` / 默认 | `multichannel` / `multivalue` |
| :--- | :--- | :---: | :--- | :---: |
| `Color_Image` | 彩色图像 | `io` | `byte` / `image` / 无默认 | **`mc=false`（注解瑕疵）** / `mv=false` |
| `ToolHandle` | `ToolHandle` | `ic` | `integer` / `tool_handle` / `default=integer` | `—` / `—` |
| `Alignment_Data` | 对齐数据 | `ic` | `integer\|real` / `hom_mat2d` / `default=real` | `mixed=optional` / `mv=true` |
| `Grayscale_Image` | 灰度图像 | `oo` | `byte` / `image` / 无默认 | `mc=false` / `mv=false` |

#### `Transform_To_Grayscale_Image_Info` 契约与文件签名 `[观测事实]`

| 字段 / 输出项 | 实测定义 |
| :--- | :--- |
| `Version` / `Configuration` / `Training` | 均为 `default_type="string"`, `type_list=[string]`, `mixed_type="false"`, `multivalue="optional"` |
| `<abstract lang="en_US">` / `<chapters>` | `<abstract>` 为空节点；`<chapters>` = `Preprocessing` → `Color Transformation` |
| `<signature version="1.0" app="MERLIC">` | 64 字节（`128` 十六进制字符），前 `16` 位 `C0B8B6529668C7B6` |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Transform_To_Grayscale_Image.mvtool

    Host->>HDev: Transform_To_Grayscale_Image_Info()
    MV-->>Host: 注册 Color_Image / Alignment_Data / Grayscale_Image
    loop 每帧运行
        Host->>HDev: Transform_To_Grayscale_Image(Color_Image, ToolHandle, Alignment_Data)
        HDev->>MV: 执行 Rgb1ToGray
        MV-->>Host: Grayscale_Image + Tool_State
    end
```

## 4. 特殊机制与色彩预处理选型对照

- 本工具无可调权重系数或转换模式枚举；`Alignment_Data` 存在时可与上游对齐链直接透传保持坐标系语义。

| 选型工具 | 核心作用 | 适用场景 |
| :--- | :--- | :--- |
| **`Transform_To_Grayscale_Image`** | 固定亮度加权 RGB → 单通道灰度 | 常规测量、对齐、OCR 前的通用灰度化 |
| [`Get_Color_Channels`](../获取色彩通道/Get_Color_Channels.md) | 拆分取单一 `R`/`G`/`B` 通道 | 红字白底、蓝墨水等单色高对比特征突出 |
| [`Transform_Color_Space`](../转换色彩空间/Transform_Color_Space.md) | 转 `HSI` / `HSV` / `Lab` 等并取单通道 | 抗光照波动的色相/饱和度分割 |
| [`Convert_Pixel_Type`](../../图像滤镜/转换像素类型/Convert_Pixel_Type.md) | 位深/数值类型转换（`byte`/`real`/`uint2`） | 高度图或 HDR 图像动态范围缩放 |

## 5. 临时内存态实测案例

- 基于 `classify_pills.mvapp`（`ev_5b1492e6...`）直连本工具（未保存退出），耗时 **`0.55 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::Rgb1ToGray` | `halconcpp.dll` | 彩色转灰度 |

### 6.2 官方手册 + `.mvtool` + `.qm` 对账表

| 核对项 | 官方手册 / `.qm` | 实测真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |
| **`Color_Image` `multichannel`** | 应为 3 通道彩图 | `<docu>` 误标 **`multichannel="false"`** | **实锤 XML 注解瑕疵** |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

| 排查场景 | 说明 | 建议动作 |
| :--- | :--- | :--- |
| **偶发单通道图输入** | 输入已是灰度图时的行为未实测（`[未知项]`） | 建议在上游固定图像采集色彩格式（如 `RGB8` vs `Mono8`） |
| **彩图直接送测量/OCR** | 部分工具默认仅取红通道（`R`），可能丢失绿/蓝目标对比度 | 明确接入本工具或 [`Get_Color_Channels`](../获取色彩通道/Get_Color_Channels.md) |
| **需要按色彩分离** | 固定亮度权重会混叠不同色相 | 改用 [`Transform_Color_Space`](../转换色彩空间/Transform_Color_Space.md) 取 `H`/`S` 通道 |
