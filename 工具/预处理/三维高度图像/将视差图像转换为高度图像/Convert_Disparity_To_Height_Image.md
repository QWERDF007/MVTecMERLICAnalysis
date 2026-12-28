# `Convert_Disparity_To_Height_Image`（将视差图像转换为高度图像）逆向分析与技术说明

> **工具源文件**：`Convert_Disparity_To_Height_Image.mvtool`（`7,633` B，SHA-256 `afe70760d0b8fb67aa1b2b54c542200e7ffce522090de4c25e49ef1e2deddb00`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`1 / 37`｜**所属分类**：预处理 → 三维高度图像｜**总览索引**：[三维高度图像预处理专题解析](../三维高度图像预处理专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约与 `2` 个过程签名（`Convert_Disparity_To_Height_Image` 与小写 `to` 特例 **`Convert_Disparity_to_Height_Image_Info`**）。
  - 复用阶段 4 REA 归档证据 `check_correct_filling_in_3d_height_images.mvapp`（`ev_477b9d36aac1de5ce5a724433aeb074d02c6497bd9f8adccc409594c2dd294e`，台账见 [REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)）及 `halconcpp.dll` 导出表（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）。
  - 官方 `en-us` / `zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`7` 条译文）核验；`26.10.0` `release_notes.html` **`0`** 处专项点名。
  - 阶段 8 实机 `merlic_creator.exe` UIA / `PrintWindow` 核验（`p8_1_3d_s1.png`，`184` 节点，**`3.72 毫秒`**）。
- **`[机制级推断]`**：基于输入参数 `Scan3dCoordinateScale`、`Scan3dFocalLength`、`Scan3dBaseline` 及 `halconcpp.dll` 导出 `DisparityImageToXyz`，推断内部按双目三角测距将像素视差转换为 `Z` 高度图（`Z = f · B / (d · scale)` 或等价相机标定公式）。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；无真实双目 3D 相机在运行时验证无效视差值（`0` / `NaN` / `65535`）映射规则。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 参数栏渲染、图像显示、`Tool_State` 徽标与上下游连线调度 |
| **引擎层** | `hdevenginecpp.dll` | 装载并解密执行 `.mvtool` 过程（`HDevProcedureCall`） |
| **工具层** | `Convert_Disparity_To_Height_Image.mvtool` | 校验视差输入与 3 项标定系数，执行高度图重算 |
| **算子层** | `halconcpp.dll` / `halcon.dll` | 候选 `DisparityImageToXyz` 等 3D 视差重构算子 |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Convert_Disparity_To_Height_Image.mvtool (2p)"]
    Tool --> HCpp["halconcpp.dll (DisparityImageToXyz 等)"]
    HCpp --> HC["halcon.dll (底层图像/矩阵引擎)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

将立体/双目 3D 相机输出的**视差图像（Disparity Image）**依据三个 `Scan3d*` 几何标定参数转换回具有物理尺度的**标定高度图像（`Calibrated_Height_Image`）**。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`check_correct_filling_in_3d_height_images.mvapp` 中 `#31` 运行实景

![Convert_Disparity_To_Height_Image 实机界面](./images/p8_1_3d_s1.png)

实测参数与状态：`Scan3dCoordinateScale=0.0625`、`Scan3dFocalLength=539.11373`、`Scan3dBaseline=0.064918593`；`Tool_State=[0; 确定]`；耗时 **`3.72 毫秒`**；下游直连 `Crop_Image`（`#32`）。

### 2.3 核心约束、几何模型与参数机理

- **参数命名直接沿用 GenICam SFNC 标准**：三个输入 `Scan3dCoordinateScale`、`Scan3dFocalLength`、`Scan3dBaseline` 在 `tools_zh_CN.qm` 中保持英文原名，方便直接与 `Image Source Manager`（`F7`）或相机属性表对照录入。
- **像素类型**：输入 `Disparity_Image` 与输出 `Calibrated_Height_Image` `<docu>` 均声明支持 `byte|int1|int2|uint2|int4|int8|real`（但 `Disparity_Image` 标 `mc=optional`、`Calibrated_Height_Image` 标 `mc=false`）。

#### 图 ②：双目视差转高度几何模型原理图 `[机制级推断]`

```mermaid
flowchart LR
    Disp["视差像素 d_raw"] --> Scale["物理视差 d = d_raw * Scan3dCoordinateScale"]
    Params["焦距 f (Scan3dFocalLength) 与基线 B (Scan3dBaseline)"] --> Tri["三角测距 Z = (f * B) / d"]
    Scale --> Tri
    Tri --> Height["输出 Calibrated_Height_Image (物理高度值)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["接收 Disparity_Image 与 3 个 Scan3d* 参数"] --> C{"像素类型与参数 > 0 是否合法?"}
    C -- "否" --> E["返回 Tool_State 错误码"]
    C -- "是" --> T["按 Scan3dCoordinateScale / FocalLength / Baseline 执行视差到高度换算"]
    T --> O["输出 Calibrated_Height_Image 与 Tool_State = (0, 确定)"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Convert_Disparity_To_Height_Image` | `public` | `Disparity_Image` | `Calibrated_Height_Image` | `ToolHandle, Scan3dCoordinateScale, Scan3dFocalLength, Scan3dBaseline` | — |
| `Convert_Disparity_to_Height_Image_Info` | `public` | — | — | — | `Version, Configuration, Training` |

> **命名特例 `[观测事实]`**：Info 过程名为小写 **`to`**（`Convert_Disparity_to_Height_Image_Info`），自动化扫描或自定义脚本按大小写精确匹配时需注意。

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 | 范围 / 约束 |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `Disparity_Image` | 视差图像 | `io` | `byte\|int1\|int2\|uint2\|int4\|int8\|real` / `image` | — | `mv=false, mc=optional` |
| `ToolHandle` | `ToolHandle` | `ic` | `integer` / `tool_handle` | — | 宿主注入 |
| `Scan3dCoordinateScale` | `Scan3dCoordinateScale` | `ic` | `real` / `real` | `'0.0625'` | `0.000000..1000000.000000`, `mv=false` |
| `Scan3dFocalLength` | `Scan3dFocalLength` | `ic` | `real` / `real` | `'540'` | `0.000000..1000000.000000`, `mv=false` |
| `Scan3dBaseline` | `Scan3dBaseline` | `ic` | `real` / `real` | `'0.065'` | `0.000000..1000000.000000`, `mv=false` |
| `Calibrated_Height_Image` | 标定高度图像 | `oo` | `byte\|int1\|int2\|uint2\|int4\|int8\|real` / `image` | — | `mv=false, mc=false` |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Convert_Disparity_To_Height_Image.mvtool

    Host->>HDev: 加载工具并调用 Convert_Disparity_to_Height_Image_Info()
    HDev->>MV: 读取元数据 (Version / Configuration / Training)
    MV-->>Host: 注册 3 个 Scan3d* 实数端口与默认参数
    loop 每帧运行
        Host->>HDev: Convert_Disparity_To_Height_Image(Disparity_Image, ToolHandle, Scale, Focal, Baseline)
        HDev->>MV: 执行视差到高度换算
        MV-->>Host: 返回 Calibrated_Height_Image 与 Tool_State
    end
```

## 4. 特殊机制与无状态特性

- 本工具为**最简双过程无状态工具**：无 `_Init`、`_UpdateParams`、`_Train*`、`_Mouse*`、`_Finalize`，也不支持交互 ROI；其 `Scan3d*` 参数不自动从图像文件元数据读取，需手动或通过表达式/配方与相机 SFNC 参数同步。

## 5. 官方示例工程拆解

- **`check_correct_filling_in_3d_height_images.mvapp`**（`ev_477b9d36...`，`#31`）：
  - 上游：`Acquire_Image_From_File` 输出 3D 视差图；
  - 本节点配置：`Scan3dCoordinateScale=0.0625`、`Scan3dFocalLength=539.11373`、`Scan3dBaseline=0.064918593`（与默认 `540`/`0.065` 微调匹配具体示例相机）；
  - 下游：`Crop_Image`（`#32`）→ `Remove_Outlier_Pixels`（`#33`）→ `Level_Surface`（`#34`）→ `Scale_Gray_Range_To_8_Bit`（`#35`）；实测耗时 **`3.72 ms`**。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::DisparityImageToXyz` | `halconcpp.dll` | 视差图像按焦距/基线转换为 3D 坐标或高度图 |

### 6.2 官方手册 + `quick_info` + `.mvtool <docu>` + `.qm` 对账表

| 核对项 | 官方 `en-us` / `zh-cn` 手册 | `.mvtool` / 实测真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **示例文件名** | `check_correct_filling_on_3d_height_images.mvapp` | `check_correct_filling_in_3d_height_images.mvapp` | **双语手册错拼**（`in` → `on`） |
| **Info 过程名大小写** | 未展示内部过程名 | `Convert_Disparity_to_Height_Image_Info` | 小写 `to` 特例 |
| **参数翻译** | 保留 `Scan3d*` | `.qm` 同保留英文 | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南（`Tool_State`）、边界与最佳实践

### 7.1 边界说明

| 场景 | 风险与说明 |
| :--- | :--- |
| `Scan3d*` 保留默认 `540` / `0.065` 接入其他相机 | 输出高度整体按比例失真，不会主动报错 |
| 任一 `Scan3d*` 参数设为 `0` | 可能产生除零或全零/异常高度图 |

### 7.2 常见 `Tool_State` 排查与最佳实践

| 现象 / 建议 | 原因与处置 |
| :--- | :--- |
| 物理高度数值与游标卡尺实测不一致 | 按 `quick_info` 提示按 `F7` 打开 `MERLIC RTE Setup` 图像源页，核对相机实时 `Scan3dCoordinateScale`、`Scan3dFocalLength`、`Scan3dBaseline` |
| 后续出现极大离群飞点 | 视差图空洞或边界反射所致，按官方流水线串联 [`Crop_Image`](../../裁剪图像/Crop_Image.md) 与 [`Remove_Outlier_Pixels`](../删除离群像素/Remove_Outlier_Pixels.md) |
