# `Adapt_Brightness`（调整亮度）逆向分析与技术说明

> **工具源文件**：`Adapt_Brightness.mvtool`（`7,457` B，SHA-256 `1ab6de07f6894c9e67a634e4416d24d15bad831b3c97d51f030e8d24bef83d22`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`2 / 37`｜**所属分类**：预处理 → 图像滤镜｜**总览索引**：[图像滤镜专题解析](../图像滤镜专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`2` 个过程签名、`Gain` (`0.2..5.0`, 默认 `'1.0'`) 与 `Offset` (`-255..255`, 默认 `'0'`)。
  - 复用 REA 归档 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb472eacefc8d8306d7907d2a94c3c9747c416e05531bdd8062e2aa945`）、`detect_scratches_on_metal.mvapp`（`ev_7b4440190f55705fa0141f7856c7c7676818b7204399117ff2526b4735d5f237`）与 `halconcpp.dll`（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）。
  - 阶段 A7b 实机补拍（`a7b_ab_live.png`，`#5 Increase Brightness`，`215` 节点，`增益=1.8` / `偏移=0` / **`1.16 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`10` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据线性增益/偏移语义与 `halconcpp.dll` 导出 `ScaleImage`、`ReduceDomain`，推断先按 `ROI`/`Processing_Region` 裁剪处理域再执行 `g' = clip(Gain * g + Offset, 0, 255)`。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实测 7 类非 `byte` 像素输入在 `Adapt_Brightness` 中的截断/缩放规则。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染增益/偏移滑块、直方图说明与条件分支触发线 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Adapt_Brightness.mvtool` | 域限定亮度线性拉伸与平移 |
| **算子层** | `halconcpp.dll` | 候选 `ScaleImage`、`ReduceDomain` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Adapt_Brightness.mvtool (2p)"]
    Tool --> HCpp["halconcpp.dll (ScaleImage / ReduceDomain)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

对整图或指定 `ROI`/`Processing_Region` 区域执行线性灰度变换 **`g' = clip(Gain · g + Offset)`**，压缩或拉伸对比度并整体平移亮度。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`adapt_brightness_for_measuring.mvapp` 中 `#5 Increase Brightness` 实景

![Adapt_Brightness 实机界面](./images/a7b_ab_live.png)

实测配置：`增益=1.8`、`偏移=0`；上游接 `Constant Image (Rotate_Image)` 与 `条件分支`（`条件` 触发）；`Tool_State=[0; 确定]`；耗时 **`1.16 毫秒`**（XML 存档 `5.023 ms`）；下游直连 `测量圆`。

### 2.3 核心数学公式原理

#### 图 ②：线性增益与偏移变换原理图

```mermaid
flowchart LR
    G["源像素 g (7 类输入)"] --> Mul["乘以 Gain (0.2..5.0; <1 压缩, >1 拉伸)"]
    Mul --> Add["加上 Offset (-255..255)"]
    Add --> Clip["截断至 0..255 -> Adapted_Image (byte)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Adapt_Brightness"] --> R["合并 Processing_Region / ROI (含 Alignment_Data)"]
    R --> L["对处理域应用 ScaleImage(Gain, Offset)"]
    L --> O["输出 Adapted_Image + Processed_Region + Tool_State"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Adapt_Brightness` | `public` | `Image, Processing_Region` | `Adapted_Image, Processed_Region` | `ToolHandle, ROI, Alignment_Data, Gain, Offset` | — |
| `Adapt_Brightness_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 范围 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte\|int1\|int2\|uint2\|int4\|int8\|real` / `image` | `mc=false` |
| `Processing_Region` | 处理区域 | `io` | `region` | `mv=optional` |
| `ROI` | `ROI` | `ic` | `integer\|real\|string` / `roi` | `mv=true` |
| `Alignment_Data` | 对齐数据 | `ic` | `integer\|real` / `hom_mat2d` | `mv=true` |
| `Gain` | 增益 | `ic` | `integer\|real` / `number` | `'1.0'`（`0.2..5.0`） |
| `Offset` | 偏移 | `ic` | `integer` / `grayval` | `'0'`（`-255..255`） |
| `Adapted_Image` | 调整图像 | `oo` | `byte` / `image` | `mc=optional` |
| `Processed_Region` | 已处理区域 | `oo` | `region` | `mv=optional` |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Adapt_Brightness.mvtool

    Host->>HDev: Adapt_Brightness_Info()
    MV-->>Host: 注册 Gain / Offset / ROI / Processing_Region
    loop 每帧运行
        Host->>HDev: Adapt_Brightness(Image, Processing_Region, ToolHandle, ROI, Align, Gain, Offset)
        HDev->>MV: 域筛选 + ScaleImage
        MV-->>Host: Adapted_Image + Processed_Region + Tool_State
    end
```

## 4. 特殊机制：条件双分支自动亮度补偿

- 在 `adapt_brightness_for_measuring.mvapp` 中，`#5 Increase Brightness`（`Gain=1.8`）与 `#6 Keep Brightness`（`Gain=1.0`）分别挂接 `#2 Branch_On_Condition` 的 `Condition` 与 `Default` 触发线，按来料明暗动态选择增亮或直通。

## 5. 官方示例工程拆解

1. **`adapt_brightness_for_measuring.mvapp`**（`ev_c6157ffb...`，`#5`/`#6`）：`#5` 实机耗时 **`1.16 ms`**，增亮暗铸件供下游 `Measure_Circle` 提取边缘。
2. **`detect_scratches_on_metal.mvapp`**（`ev_7b444019...`，`#89`）：金属表面划痕检测前对比度拉伸。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::ScaleImage` | `halconcpp.dll` | 线性缩放与偏移 |
| `HalconCpp::ReduceDomain` | `halconcpp.dll` | 限定 `Processing_Region`/`ROI` 处理域 |

### 6.2 官方手册 + `quick_info` + `.mvtool` + `.qm` 对账表

| 核对项 | 官方 `zh-cn` 手册 / `QI_ZH` | 真值 / 正确含义 | 结论 |
| :--- | :--- | :--- | :--- |
| **`zh-cn` 模板错译** | `其中一个为空，将处理两者交集的图像部分。` | 仅处理非空一侧 | **共性错译** |
| **`QI_ZH` 误译** | `使图像的重要控件在后续工具中...` | `features`（特征） | **误译为“控件”** |
| **示例命中** | `2` 份示例 | `2 / 37` | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 若背景光照本身不均匀（如中心亮四角暗），单纯放大 `Gain` 会同时过曝亮区，应改用 [`Correct_Shading`](../校正阴影/Correct_Shading.md)。
- `Gain > 1` 时注意查看高光边缘是否被截断为 `255` 饱和平台（会损害亚像素边缘测量精度）。
