# `Invert_Gray_Values`（反相灰度值）逆向分析与技术说明

> **工具源文件**：`Invert_Gray_Values.mvtool`（`5,180` B，SHA-256 `af7854daa6f0dd48cf84ac5192a29268d5fcc0a0c896024c98272117103daa8b`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → 色彩转换｜**总览索引**：[色彩转换专题解析](../色彩转换专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约与 `2` 个过程签名。
  - 复用 `halconcpp.dll` 导出表（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）与 `classify_pills.mvapp`（`ev_5b1492e6a9642e2f51ce7f1a4979d2069662b0ab51a0c17a667bca72252d5e35`）。
  - **重大实机发现**（`a7a_igv_live.png`，`168` 节点，`Tool_State=[0; 确定]`，**`0.57 毫秒`**）：尽管 `.mvtool` `<docu>` 将 `Image` 和 `Inverted_Image` 均标为 `multichannel="false"`，实机直连 `classify_pills.mvapp` 3 通道 RGB 彩图时**直接逐通道反相并输出彩色负片**（蓝白胶囊变为棕黄胶囊、黑底变白底）。
  - **阶段 `R4` + `EXT.AI2` 全 `7/7` 像素类型隔离实测**：`R4`（`t2_invert_v4.mvapp`）实证保留 `uint2`（`ui...`，`1.31 ms`）与 `real`（`re...`，`0.56 ms`）；后续 `EXT.AI2` 借助明文 `Gen_Typed_Image.hdpl` + `Probe_Tuple_Img.hdpl` 连续 `3` 帧实测 **`int1`/`int2`/`int4`/`int8`** 全部原类型保留（帧 1：`int1` 下界钳位 **`[-127, -13]`**，`int2/4/8` 精确取反 **`[-194, -13]`**，`g(10,10)=-26`；帧 2/3 `int2/4/8` `min=-199`）——叠加 RGB `byte`，**`<docu>` 标注全部 `7/7` 种像素类型均已实证，`Inverted_Image=byte` 与 `mc=false` 双重滞后**（详见 [运行期边界_AI2后端实测与多语言流水线深度解析.md](../../../../通用/运行期边界_AI2后端实测与多语言流水线深度解析.md)）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`4` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `halconcpp.dll` 导出 `InvertImage` 与实机彩图/`uint2`/`real`/`int1..8` 表现，推断底层直接调用 `InvertImage`（逐通道原类型取反）。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；`R4` 属性面板 `像素类型` 窄框截断为前缀 `ui...` 与 `re...`（`int1/2/4/8` 已由 `get_image_type` 精确获取）。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染反相结果图与状态徽标 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Invert_Gray_Values.mvtool` | 像素值反相 |
| **算子层** | `halconcpp.dll` | 候选 `InvertImage` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Invert_Gray_Values.mvtool (2p)"]
    Tool --> HCpp["halconcpp.dll (InvertImage)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

对输入图像的灰度值（实测亦支持 3 通道 RGB 逐通道）执行亮暗反转，生成负片图像 `Inverted_Image`。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`classify_pills.mvapp` 中临时插入运行实景（`0/37` 补拍，实证支持 RGB 逐通道反相）

![Invert_Gray_Values 实机界面](./images/a7a_igv_live.png)

实测现象：胶囊原亮白偏蓝区域反相为棕黄暗部，原深黑背景反相为亮白背景，原表面黑斑缺陷反相为亮白点；`Tool_State=[0; 确定]`；耗时 **`0.57 毫秒`**。

#### 图 2b：`R4` 隔离实测 `real` 高度图反相后 `Get_Image_Properties` 回读

![Invert_Gray_Values R4 real 浮点高度图反相属性](./images/r4_invert_real_props.png)

实测说明：串联 `#34 Level_Surface -> #90 R4 Invert Real (0.56 ms) -> #91 R4 Props After Real Invert (0.26 ms)`，下游 `通道=1`、`像素类型=re...`（`real`，因正高度取反为负值而在显示控件中呈现高亮白底，原负值暗斑保持深色），`Tool_State=[0; 确定]`。

#### 图 2c：`R4` 隔离实测 `uint2` 原始视差图反相后 `Get_Image_Properties` 回读

![Invert_Gray_Values R4 uint2 视差图反相属性](./images/r4_invert_uint2_props.png)

实测说明：串联 `#30 Acquire_Image_From_File -> #93 R4 Invert Raw (1.31 ms) -> #94 R4 Props After Raw Invert (0.24 ms)`，与输入侧 `#92` 对照尺寸均 `640×480`、`通道=1`、`像素类型=ui...`（`uint2`），黑底反相为白底且保留 16 位无符号类型，`Tool_State=[0; 确定]`。

### 2.3 核心数学公式原理

- `byte`（无符号 8 位）：$g'(r, c) = 255 - g(r, c)$（3 通道 RGB 逐通道计算）；
- `uint2`（无符号 16 位）：$g'(r, c) = 65535 - g(r, c)$（`R4` 实测保留 `ui...` 类型）；
- `real` / 有符号整数类型：按类型对称域取反 $g'(r, c) = -g(r, c)$（`R4` 实测 `real` 输入保留 `re...` 类型）。

#### 图 ②：灰度与 RGB 逐通道反相原理图

```mermaid
flowchart LR
    In["输入 Image (byte 单通道 / 实测兼容 RGB 3 通道)"] --> Op["g' = 255 - g (逐通道亮暗反转)"]
    Op --> Out["输出 Inverted_Image (负片)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Invert_Gray_Values(Image)"] --> Inv["调用底层 InvertImage 逐像素逐通道反相"]
    Inv --> O["输出 Inverted_Image 与 Tool_State = (0, 确定)"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Invert_Gray_Values` | `public` | `Image` | `Inverted_Image` | `ToolHandle` | — |
| `Invert_Gray_Values_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `<docu>` `type_list` / `sem_type` | 注解 vs 实测 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte\|int1\|int2\|uint2\|int4\|int8\|real` / `image` | `mc=false`，**实测兼容 RGB 3 通道** |
| `ToolHandle` | `ToolHandle` | `ic` | `integer` / `tool_handle` | 宿主注入 |
| `Inverted_Image` | 已反相的图像 | `oo` | `byte` / `image` | `mc=false`，**实测保留 RGB / `uint2`(`ui...`) / `real`(`re...`) 原类型** |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Invert_Gray_Values.mvtool

    Host->>HDev: Invert_Gray_Values_Info()
    MV-->>Host: 返回 1 入 1 出最简接口
    loop 每帧运行
        Host->>HDev: Invert_Gray_Values(Image, ToolHandle)
        HDev->>MV: 执行 InvertImage
        MV-->>Host: Inverted_Image + Tool_State
    end
```

## 4. 特殊机制与 `<docu>` 偏差记录

- 全无参数最简工具，且实证 **`multichannel="false"` 注解滞后于真实多通道透传能力**。
- `.qm` 中工具名译作 **`反相灰度值`**，而面板 `quick_info` 标题写 **`反转图像`**（同一工具两处用词略有差异：“反相” vs “反转”）。

## 5. 临时内存态实测案例

- 基于 `classify_pills.mvapp`（`ev_5b1492e6...`）上游 `Acquire_Image_From_File` 直连本工具（未保存退出），耗时 **`0.57 ms`**，输出彩色负片，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::InvertImage` | `halconcpp.dll` | 逐像素灰度/通道反相 |

### 6.2 官方手册 + `quick_info` + `.mvtool` + `.qm` 对账表

| 核对项 | 文档 / 注解 | 实测真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **多通道与像素类型** | `<docu>` 标 `mc=false`、`Inverted_Image=byte` | 实测保留 3 通道 RGB、`ui...`(`uint2`)、`re...`(`real`) | **`<docu>` 双重滞后** |
| **术语统一性** | `.qm` `反相灰度值` vs `QI_ZH` `反转图像` | 同一功能 | 用词略有差异 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 常用于将“暗背景亮字”转为“亮背景暗字”以适配传统 OCR 或亮/暗极性固定的下游算子。
- 若输入为多通道彩图但下游仅接收单通道灰度图，请在本工具前后串联 [`Transform_To_Grayscale_Image`](../转换为灰度图像/Transform_To_Grayscale_Image.md)。
