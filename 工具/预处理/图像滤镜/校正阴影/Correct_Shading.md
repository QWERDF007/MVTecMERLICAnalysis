# `Correct_Shading`（校正阴影）逆向分析与技术说明

> **工具源文件**：`Correct_Shading.mvtool`（`18,651` B，SHA-256 `87b685cfa38a4c77ec081206e7f341e12a931d2babe73de01ec8631313bb8a16`，`halcon_version="26.05.0.1"`，`8` 个过程，`8` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → 图像滤镜｜**总览索引**：[图像滤镜专题解析](../图像滤镜专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约与 `8` 个过程签名（`7` 公开含 `_Train*`/`_Finalize` + `1` `local` **`Correct_Shading_DoShadingCorrection`**）；注意 `_Train_UpdateData` **无 `Training_ROI` 端口**。
  - 复用 `halconcpp.dll` 导出表（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）与 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）。
  - 阶段 A7b 实机补拍（`a7b_cs_default.png`，`236` 节点，训练/处理双区默认停在训练视图，`增益=1.0` / `偏移=0` / `Tool_State=[0; 确定]` / **`0.00 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`11` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `DoShadingCorrection(Image, Background, ToolHandle, Gain, Offset)` 签名与 `quick_info` 所述“初始与背景相同输出全白 `255`”，推断按比值平场校正模型 $I_{\text{corr}} = \text{clip}\!\left(\frac{I}{\max(B, \epsilon)} \cdot 255 \cdot \text{Gain} + \text{Offset}\right)$（以 `DivImage` / `MultImage` / `ScaleImage` 实现）。
- **`[未知项]`**：`8` 段 `<xb>` 加密体未解密；未实测切至“处理图像”视图后的全白 `255` 效果及 `uint2` 阴影校正结果。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 训练/处理双区 UI、缩略图切换、`Gain`/`Offset` 控件 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Init`、`_Train*`、`<Main>`、`_Finalize` |
| **工具层** | `Correct_Shading.mvtool` | 保存空白背景参考图并逐帧执行平场亮度补偿 |
| **算子层** | `halconcpp.dll` | 候选 `MultImage`、`AddImage`、`ScaleImage` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe (训练+处理双区)"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Correct_Shading.mvtool (8p)"]
    Tool --> Local["local: Correct_Shading_DoShadingCorrection"]
    Local --> HCpp["halconcpp.dll (ScaleImage / MultImage / AddImage)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

使用一张无工件的空白**背景训练图像**估计光照阴影分布，随后对每一帧运行图执行**平场阴影补偿**，消除暗角、光源偏心或亮度不均。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`adapt_brightness_for_measuring.mvapp` 中临时插入运行实景（`0/37` 补拍）

![Correct_Shading 实机界面](./images/a7b_cs_default.png)

实测界面：插入后自动将当前首帧写入训练区（左侧蓝色选中态展示训练缩略图），默认 `增益=1.0`、`偏移=0`、`Tool_State=[0; 确定]`；因停留在训练图预览态且未触发新一轮处理，状态栏显示 **`0.00 毫秒`**。

### 2.3 平场阴影补偿原理

#### 图 ②：背景参考图平场校正原理图 `[机制级推断]`

```mermaid
flowchart LR
    Bg["Training_Image (空白背景 B)"] --> Norm["估计阴影分布 (Gain 0.5..2.0, Offset -128..128)"]
    Img["运行图 Image (I)"] --> Div["比值平场校正 I / B * 255 * Gain + Offset"]
    Norm --> Div
    Div --> Out["Corrected_Image (byte|int1|int2|uint2)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Correct_Shading"] --> Tr{"背景图已训练?"}
    Tr -- "默认首帧" --> Self["背景=首帧 (处理同图时输出全白 255)"]
    Tr -- "已更新背景图" --> R["限定 ROI / Processing_Region"]
    Self --> R
    R --> Do["local: _DoShadingCorrection(Image, Background, Gain, Offset)"]
    Do --> O["输出 Corrected_Image + Processed_Region + Tool_State"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `8` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Correct_Shading` | `public` | `Image, Processing_Region` | `Corrected_Image, Processed_Region` | `ToolHandle, ROI, Alignment_Data, Gain, Offset` | — |
| `Correct_Shading_DoShadingCorrection` | `local` | `Image, Background` | `Corrected` | `ToolHandle, Gain, Offset` | — |
| `Correct_Shading_Finalize` | `public` | — | — | `ToolHandle` | — |
| `Correct_Shading_Info` | `public` | — | — | — | `Version, Configuration, Training` |
| `Correct_Shading_Init` | `public` | — | — | `ToolHandle` | — |
| `Correct_Shading_Train` | `public` | — | — | `ToolHandle` | — |
| `Correct_Shading_Train_RemoveData` | `public` | — | — | `ToolHandle, DataIndex` | — |
| `Correct_Shading_Train_UpdateData` | `public` | `Training_Image` | — | `ToolHandle, DataIndex` | — |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 范围 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte\|int1\|int2\|uint2` / `image` | `mc=false`（不含 `int4`/`int8`/`real`） |
| `Processing_Region` | 处理区域 | `io` | `region` | `mv=optional` |
| `ROI` | `ROI` | `ic` | `integer\|real\|string` / `roi` | `mv=true` |
| `Alignment_Data` | 对齐数据 | `ic` | `integer\|real` / `hom_mat2d` | `mv=true` |
| `Gain` | 增益 | `ic` | `integer\|real` / `number` | `'1'`（滑块 `0.5..2.0`） |
| `Offset` | 偏移 | `ic` | `integer` / `grayval` | `'0'`（`-128..128`） |
| `Corrected_Image` | 已校正的图像 | `oo` | `byte\|int1\|int2\|uint2` / `image` | `mc=false` |
| `Processed_Region` | 已处理区域 | `oo` | `region` | `mv=optional` |

### 3.3 全生命周期交互时序图

#### 图 ④：背景训练、运行校正与销毁时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Correct_Shading.mvtool

    Host->>HDev: Correct_Shading_Info() + Correct_Shading_Init(ToolHandle)
    Host->>HDev: Correct_Shading_Train_UpdateData(Training_Image, ToolHandle, DataIndex)
    Host->>HDev: Correct_Shading_Train(ToolHandle)
    loop 每帧运行
        Host->>HDev: Correct_Shading(Image, Processing_Region, ToolHandle, ROI, Align, Gain, Offset)
        HDev->>MV: 调用 local _DoShadingCorrection
        MV-->>Host: Corrected_Image + Processed_Region + Tool_State
    end
    Host->>HDev: Correct_Shading_Finalize(ToolHandle)
```

## 4. 特殊机制：无 `Training_ROI` 与彩色单通道限制

- 与 `Level_Surface` / `Scale_Gray_Range_To_8_Bit` 不同，`Correct_Shading_Train_UpdateData` **没有 `Training_ROI` 参数**，只保存整幅背景训练图；
- 依据官方手册，若输入彩色图像，**仅对第一通道（红通道）执行阴影校正**。

## 5. 临时内存态实测案例

- 基于 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）直连本工具（未保存退出），默认插入后停在训练缩略图态，`Tool_State=[0; 确定]`，`0.00 ms`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::MultImage` / `HalconCpp::AddImage` / `HalconCpp::ScaleImage` | `halconcpp.dll` | 阴影平场校正与增益/偏移缩放 |

### 6.2 官方手册 + `.mvtool` + `.qm` 对账表

| 核对项 | 官方 `zh-cn` 手册 | 真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **`zh-cn` 模板错译** | `其中一个为空，将处理两者交集的图像部分。` | 仅处理非空一侧 | **共性错译** |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 初次插入后切换至“处理图像”看到**全白 `255` 图像**属于正常现象（默认拿首帧工件图当背景图），须上传无工件的纯背景图像重新训练。
- 注意 `Correct_Shading` 不支持 `real` 浮点 3D 高度图；针对 3D 倾斜/弯曲补偿应改用 [`Level_Surface`](../../三维高度图像/调平表面/Level_Surface.md)。
