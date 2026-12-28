# `Get_Image_Properties`（获取图像属性）逆向分析与技术说明

> **工具源文件**：`Get_Image_Properties.mvtool`（`8,488` B，SHA-256 `716caf142f4555973cb610b8ecb102d47022e8d045e5af81db65f35740869824`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：后处理｜**总览索引**：[后处理属性排序与数据历史专题解析](../后处理属性排序与数据历史专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`2` 个过程签名、`7` 类像素类型支持与 `Time_Format` 枚举（`simplified` / `ISO-8601`）。
  - 复用 `halconcpp.dll` 导出表（`ev_e6de4b7c...`）与 `check_saw_angles.mvapp`（`ev_cc133a13...`）；阶段 A8a 实机补拍（`a8a_gip_default.png`，`241` 节点，`Tool_State=[0; 确定]`，**`0.23 毫秒`**）。
  - **实证 `.qm` 严重错译**：`Day_Of_The_Year` 在 `.qm` 与实机 UI 均被错译为 **`日期`**（紧邻 `天=28`，实为年积日 `1..366`）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`19` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据输出字段与 `halconcpp.dll` 导出 `GetImageSize`、`GetImageType`、`CountChannels`，推断读取图像头几何/类型信息并格式化宿主采集时间戳。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实测 `ISO-8601` 输出字符串格式是否携带时区偏移（`Z` 或 `+08:00`）。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染 `13` 项输出端口栏与时间格式下拉 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Get_Image_Properties.mvtool` | 查询尺寸/通道/像素类型并拆分采集时间 |
| **算子层** | `halconcpp.dll` | 候选 `GetImageSize`、`GetImageType`、`CountChannels` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Get_Image_Properties.mvtool (2p)"]
    Tool --> HCpp["halconcpp.dll (GetImageSize / GetImageType / CountChannels)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

提取当前输入图像的**宽度、高度、通道数、像素类型**，并按 `simplified`（适合作文件名）或 `ISO-8601` 输出完整采集时间串及 `8` 个时间分量（毫秒至年）。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`check_saw_angles.mvapp` 中临时插入默认态（`0/37` 补拍）

![Get_Image_Properties 实机界面](./images/a8a_gip_default.png)

实测输出：可见 `通道数量=1`、`像素类型=by...`（`byte`）、**`日期`（实为 `Day_Of_The_Year` 年积日 `36...`）**、`天=28`、`月=12`、`年=20...`；`Tool_State=[0; 确定]`；耗时 **`0.23 毫秒`**。

### 2.3 属性与时间戳拆解原理

#### 图 ②：图像属性与时间戳字段拆解原理图

```mermaid
flowchart LR
    Img["Image (7 类像素类型, mc=optional)"] --> Geo["GetImageSize / CountChannels / GetImageType"]
    Img --> Time["采集时间元数据"]
    Geo --> O1["Width / Height / Number_Of_Channels / Pixel_Type"]
    Time --> Fmt{"Time_Format (simplified / ISO-8601)"}
    Fmt --> O2["Acquisition_Time + ms / s / min / h / Day / Day_Of_The_Year / Month / Year"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Get_Image_Properties(Image, Time_Format)"] --> Q["查询尺寸、通道数与像素类型"]
    Q --> T["读取并按 Time_Format 格式化采集时间"]
    T --> O["输出全部 13 项标量属性 + Tool_State = (0, 确定)"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Get_Image_Properties` | `public` | `Image` | — | `ToolHandle, Time_Format` | `Width, Height, Number_Of_Channels, Pixel_Type, Acquisition_Time, Millisecond, Second, Minute, Hour, Day, Day_Of_The_Year, Month, Year` |
| `Get_Image_Properties_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 说明 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte\|int1\|int2\|uint2\|int4\|int8\|real` / `image` | `mc=optional` |
| `Time_Format` | 时间格式 | `ic` | `string` | `'simplified'`；`simplified\|ISO-8601` |
| `Width` / `Height` | 宽度 / 高度 | `oc` | `integer` / `extent.{x,y}` | 像素尺寸 |
| `Number_Of_Channels` | 通道数量 | `oc` | `integer` / `integer` | `1` 灰度 / `3` 彩色等 |
| `Pixel_Type` | 像素类型 | `oc` | `string` | 如 `byte`、`real` 等 |
| `Acquisition_Time` | 采集时间 | `oc` | `string` | 按 `Time_Format` 格式化 |
| `Millisecond` / `Second` / `Minute` / `Hour` | 毫秒 / 秒 / 分 / 小时 | `oc` | `integer` | 时间分量 |
| `Day` / `Month` / `Year` | 天 / 月 / 年 | `oc` | `integer` | 日历分量 |
| **`Day_Of_The_Year`** | **`日期`（错译！）** | `oc` | `integer` | **实为年中第几天（年积日 `1..366`）** |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Get_Image_Properties.mvtool

    Host->>HDev: Get_Image_Properties_Info()
    MV-->>Host: 注册 Time_Format 与 13 项输出
    loop 每帧运行
        Host->>HDev: Get_Image_Properties(Image, ToolHandle, Time_Format)
        HDev->>MV: 查询图像头与采集时间戳
        MV-->>Host: 13 项属性 + Tool_State
    end
```

## 4. 两种 `Time_Format` 用途

- `simplified`（默认，无 `:` 等非法路径字符）：直接拼接至 `Write_Image_To_File` 文件名用于追溯存图；
- `ISO-8601`：供数据库、OPC UA 或 REST 接口消费标准时间戳。

## 5. 临时内存态实测案例

- 基于 `check_saw_angles.mvapp`（`ev_cc133a13...`）插入默认态，耗时 **`0.23 ms`**，`Tool_State=[0; 确定]`，实证 `日期` 显示年积日（`36...`）。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::GetImageSize` / `GetImageType` / `CountChannels` | `halconcpp.dll` | 查询尺寸、像素类型与通道数 |

### 6.2 官方手册 + `.mvtool` + `.qm` 对账表

| 核对项 | `.qm` / 手册 | 真实含义 | 结论 |
| :--- | :--- | :--- | :--- |
| **`Day_Of_The_Year` 译名** | **错译为 `日期`** | 年积日（年中第几天 `1..366`） | **严重错译** |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 做存档命名时务必选择 **`simplified`**，避免 `ISO-8601` 中的冒号 `:` 在 Windows 文件系统中引发非法路径错误。
- 在下游 `Evaluate_Expression` 中使用 `Day_Of_The_Year` 时认准英文端口语义（切勿将其误当作 `Day` 日期）。
