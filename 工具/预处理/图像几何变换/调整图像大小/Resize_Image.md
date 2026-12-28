# `Resize_Image`（调整图像大小）逆向分析与技术说明

> **工具源文件**：`Resize_Image.mvtool`（`6,443` B，SHA-256 `bd02c2b78200fffdb1dd0f35b94e3edb61f9f46659919d81f80821b278dc8d28`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → 图像几何变换｜**总览索引**：[图像几何变换专题解析](../图像几何变换专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`2` 个过程签名、`Width`/`Height` 范围（`32..4096`，默认 `512`）与 `5` 项插值枚举。
  - 复用 `halconcpp.dll` 导出表（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）与 `classify_pills.mvapp`（`ev_5b1492e6a9642e2f51ce7f1a4979d2069662b0ab51a0c17a667bca72252d5e35`）。
  - 阶段 A7a 实机补拍（`a7a_resize_live.png`，`232` 节点，默认 `512×512` / `常数`，RGB 完整保留，`Tool_State=[0; 确定]`，**`2.38 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`12` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据目标宽高输入与 `halconcpp.dll` 导出 `ZoomImageSize`，推断内部直接调用固定目标尺寸缩放算子并透传多通道与 `int2`/`uint2`/`real`。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实测 `4096×4096` 峰值耗时与非 8 位浮点图插值误差。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 参数栏渲染与自适应画布显示 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Resize_Image.mvtool` | 按固定宽高重采样 |
| **算子层** | `halconcpp.dll` | 候选 `ZoomImageSize` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Resize_Image.mvtool (2p)"]
    Tool --> HCpp["halconcpp.dll (ZoomImageSize)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

强制将图像（支持 `byte`/`int2`/`uint2`/`real` 及多通道 RGB）缩放至**精确指定的 `Width × Height` 像素尺寸**（`32..4096`），不强制锁定纵横比。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`classify_pills.mvapp` 中临时插入运行实景（`0/37` 补拍）

![Resize_Image 实机界面](./images/a7a_resize_live.png)

实测现象：默认 `宽度=512`、`高度=512`、`插值法=常数`；原宽长胶囊图被非等比压缩为正方形 `512×512` 像素并保留 3 通道 RGB 色彩；`Tool_State=[0; 确定]`；耗时 **`2.38 毫秒`**。

### 2.3 非等比缩放与 `5` 项插值原理

#### 图 ②：固定尺寸重采样原理图

```mermaid
flowchart LR
    In["输入 Image (W_in x H_in, byte|int2|uint2|real, mc=optional)"] --> Map["独立缩放比 sx = Width/W_in, sy = Height/H_in"]
    Map --> Kernel["Interpolation_Method (bicubic/bilinear/constant/nearest_neighbor/weighted)"]
    Kernel --> Out["输出 Resized_Image (Width x Height, 32..4096)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Resize_Image(Image, Width, Height, Interpolation_Method)"] --> C{"Width/Height 是否在 32..4096?"}
    C -- "是" --> Z["调用 ZoomImageSize 执行非等比插值"]
    C -- "否" --> E["宿主裁剪或返回 Tool_State 错误"]
    Z --> O["输出 Resized_Image + Tool_State = (0, 确定)"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Resize_Image` | `public` | `Image` | `Resized_Image` | `ToolHandle, Width, Height, Interpolation_Method` | — |
| `Resize_Image_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 | 范围 / 枚举 |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `Image` | 图像 | `io` | `byte\|int2\|uint2\|real` / `image` | — | `mc=optional` |
| `Width` | 宽度 | `ic` | `integer` / `integer` | `'512'` | `32..4096` |
| `Height` | 高度 | `ic` | `integer` / `integer` | `'512'` | `32..4096` |
| `Interpolation_Method` | 插值法 | `ic` | `string` | `'constant'` | `bicubic\|bilinear\|constant\|nearest_neighbor\|weighted` |
| `Resized_Image` | 已调整大小的图像 | `oo` | `byte\|int2\|uint2\|real` / `image` | — | `mc=optional` |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Resize_Image.mvtool

    Host->>HDev: Resize_Image_Info()
    MV-->>Host: 注册 Width/Height (32..4096) 与 5 项插值枚举
    loop 每帧运行
        Host->>HDev: Resize_Image(Image, ToolHandle, Width, Height, Interpolation_Method)
        HDev->>MV: 执行 ZoomImageSize
        MV-->>Host: Resized_Image + Tool_State
    end
```

## 4. 与 `Zoom_Image` 的关键差异

| 维度 | `Resize_Image` | `Zoom_Image` |
| :--- | :--- | :--- |
| **缩放控制** | 固定目标 `Width`/`Height`（`32..4096`） | 比例 `Zoom_Factor`（`0.01..10.0`）+ 可选目标宽高上限（`0..10000`） |
| **非 8 位像素** | **支持 `int2`/`uint2`/`real`** | 仅声明 `byte` |
| **ROI / 对齐联动** | 无 | 支持 `ROI` 与 `Alignment_Data` |
| **多通道 `<docu>`** | 显式 `mc=optional` | 标 `mc=false`（但实机透传 RGB） |

## 5. 临时内存态实测案例

- 基于 `classify_pills.mvapp`（`ev_5b1492e6...`）直连本工具（未保存退出），默认 `512×512`、`constant`，耗时 **`2.38 ms`**，`Tool_State=[0; 确定]`，RGB 正常保留。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::ZoomImageSize` | `halconcpp.dll` | 按目标宽高重采样 |

### 6.2 官方手册 + `quick_info` + `.mvtool` + `.qm` 对账表

| 核对项 | 官方 / `.qm` | 实测真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **插值枚举译名** | `nearest_neighbor` → `邻域`；`constant` → `常数` | 通常称“最近邻”；4 邻域等权平滑 | 术语偏简略 |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 注意在 MERLIC Creator 面板中图像自动适应窗口大小，视觉上可能看不出像素数量增减，需查看属性栏或连接下游 `Get_Image_Properties` 确认实际 `Width`/`Height`。
- 若需等比例缩图加速匹配，优先选择 [`Zoom_Image`](../缩放图像/Zoom_Image.md)；若需为深度学习/固定分辨率模型准备正方形张量且可接受非等比拉伸，选择本工具。
