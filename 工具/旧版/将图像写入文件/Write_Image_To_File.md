# `Write_Image_To_File`（将图像写入文件）逆向分析、底层原理与技术说明

> **类别**：旧版（Legacy，工具库默认隐藏，仅搜索关键词露出）｜**源文件**：`Write_Image_To_File.mvtool`（`18,610` B，SHA-256 `ee0691f6189dc01b1626fdf78bba6ad7d6aa1d7935322f01ad3fbae5672f93d7`，`halcon_version="26.05.0.1"`，`6` 过程 / `6` `<xb>`，含 `3` 个公开 `_Map*` 辅助过程，**无 `_Finalize`**）  
> **官方弃用与替代建议**：已设为旧版，官方推荐改用 **`save-images`** 通讯插件（见 [图像源配置与26.10通信架构深度解析.md](../../../通用/图像源配置与26.10通信架构深度解析.md)）。  
> **示例命中**：`0 / 37`｜**同族总览**：[旧版IO与串口工具专题解析.md](../旧版IO与串口工具专题解析.md)

---

## 0. 实证边界声明

| 证据类别 | 实证范围 |
| :--- | :--- |
| **`[观测事实]`** | `Write_Image_To_File.mvtool` 全部 `6` 个公开过程与 `<docu>`（**实锤 `_UpdateParams` 默认值漂移**）；`tools_zh_CN.qm` 全量 `25` 词条；双语 `write_image_to_file.html` 与 `quick_info`；`halconcpp.dll`（`ev_e6de4b7c...`）导出核验；`26.10.0` `release_notes.html` `0` 点名；Creator 只读实机面板 `a8b_witf_default.png`（`0.25 ms`、**`[1; 没有提供有效图像。]`**）。 |
| **`[机制级推断]`** | `<xb>` 过程体内部借 `3` 个 `_Map*` 过程在文件扩展名与 `File_Format`（`14` 项压缩/质量枚举）之间双向联动，在 `Create_Directories=1` 时调用 `MakeDir`，随后按 `File_Prefix` / `File_Suffix` 拼装时间戳文件名并调用 `WriteImage`（每次写完即关，故无需 `_Finalize`）。 |
| **`[未知项]`** | 全部 `6` 段过程体均为 `<xb>` 加密；出于对 `D:\wt\MVTec\MERLIC-26.10` 的严格只读原则，本轮未接入有效图像触发落盘写文件。 |

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 搜索露出旧版节点；在无有效图像时呈黄色警告 `!` 徽标与 `[1; 没有提供有效图像。]`；仅 `F5`/`F6` 执行写入。 |
| **工具契约层** | `Write_Image_To_File.mvtool`（`6` 公开过程） | 包含 `3` 个公开扩展名/格式映射过程（`_MapExtensionFromFileName`、`_MapFormatFromFileFormat`、`_MapPreferredFileFormatFromExtensionType`）。 |
| **底层视觉库** | `halconcpp.dll`（`ev_e6de4b7c...`） | 提供 `MakeDir`、`WriteImage`、`GetSystemTime`。 |

```mermaid
flowchart LR
    H["merlic_creator.exe (搜索露出旧版)"] --> E["hdevenginecpp.dll (ev_3fc52438...)"]
    E --> T["Write_Image_To_File.mvtool (6p / 3 _Map* / 无 _Finalize)"]
    I["Image(7 types) + File_Name + Prefix/Suffix + Format"] --> T
    T --> K["halconcpp.dll (MakeDir / GetSystemTime / WriteImage)"]
    K --> FS["PNG / TIFF / BMP / JPEG / HOBJ / IMA"]
```

---

## 2. 功能定位、实景界面与核心算法原理

**一句话定位**：将单幅 `Image`（7 种基础像素类型）按可选前后缀时间戳与 `14` 档编码格式（含 `png none/fastest/best`、`jpeg 100..20`、`hobj`、`tiff`、`bmp`、`ima`）直接保存为磁盘文件。

### 2.1 实机默认面板（`0/37` 只读会话空图警告实证）

![Write_Image_To_File 默认面板与 Tool_State 1 警告](./images/a8b_witf_default.png)

实机观测（`a8b_witf_default.png`，`233` UIA 节点，**`0.25 ms`**）：
- 左侧工具卡片出现**黄色感叹号 `!` 警告图标**，底部实测 **`工具状态=[1; 没有提供有效图像。]`**（因上游 `Tile_Images` 缺少 `图像 2` 产出空图），`当前文件名称` 为空，未产生任何磁盘文件；
- 顶部默认 `文件名称=Me_Image.png`、`文件格式=png 无`、`创建目录=0`；
- 右侧 `QuickInfo` 显式展示旧版警告框并建议改用 **`save-images`** 通讯插件。

### 2.2 文件名拼装与扩展名/格式双向映射原理图

```mermaid
flowchart LR
    FN["File_Name (Me_Image.png)"] --> M1["_MapExtensionFromFileName"]
    FF["File_Format (14 项枚举)"] --> M2["_MapFormatFromFileFormat"]
    M1 --> M3["_MapPreferredFileFormatFromExtensionType"]
    M2 --> SYNC["参数同步校验 (仅在 _UpdateParams 触发)"]
    M3 --> SYNC
    PF["File_Prefix (none / date_and_time)"] --> OUT["最终路径 = [前缀_]主名[_后缀].扩展名"]
    SF["File_Suffix (none / date_and_time)"] --> OUT
    SYNC --> OUT
```

### 2.3 核心执行流程图

```mermaid
flowchart TD
    S["接收 Image 与文件命名/格式参数"] --> V{"Image 是否有效 ?"}
    V -- "否" --> E1["返回 Tool_State=[1; 没有提供有效图像。]"]
    V -- "是" --> CD{"Create_Directories == 1 ?"}
    CD -- "是" --> MK["MakeDir 创建缺失父目录"]
    CD -- "否" --> NAME["按 Prefix / Suffix 拼接时间戳文件名"]
    MK --> NAME
    NAME --> WI["WriteImage(Image, File_Format, 0, Path)"]
    WI --> OK["返回 Current_File_Name, 立即关闭文件句柄"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `6` 个公开过程签名

| # | 过程名 | `access` | 签名 |
| :-: | :--- | :---: | :--- |
| 1 | `Write_Image_To_File` | `public` | `io:(Image) ic:(ToolHandle,File_Name,File_Prefix,File_Suffix,File_Format,Create_Directories)` → `oc:(Current_File_Name)` |
| 2 | `Write_Image_To_File_Info` | `public` | `∅` → `oc:(Version,Configuration,Training)` |
| 3 | `Write_Image_To_File_MapExtensionFromFileName` | `public` | `ic:(ToolHandle,CheckString)` → `oc:(ExtensionType,Extension,FoundExtension)` |
| 4 | `Write_Image_To_File_MapFormatFromFileFormat` | `public` | `ic:(ToolHandle,CheckString)` → `oc:(FormatType,FoundFormat)` |
| 5 | `Write_Image_To_File_MapPreferredFileFormatFromExtensionType` | `public` | `ic:(ExtensionType)` → `oc:(PreferredFileFormat,Found)` |
| 6 | `Write_Image_To_File_UpdateParams` | `public` | `ic:(ToolHandle,File_Name,File_Format,UpdatedParameterName)` → `oc:(File_Name_Out,File_Format_Out)` |

### 3.2 主过程全端口矩阵（`8` 个参数）

| 方向 | 参数名 | `.qm` 中文名 | `type` / `sem_type` | 默认值 / 枚举 | `mv` / `mc` |
| :---: | :--- | :--- | :--- | :--- | :---: |
| `io` | `Image` | `图像` | `[byte\|int1\|int2\|uint2\|int4\|int8\|real]` / `image` | 必填（`7` 类型） | `mv=false`, `mc=false` |
| `ic` | `ToolHandle` | `ToolHandle` | `[integer]` / `tool_handle` | — | — |
| `ic` | `File_Name` | `文件名称` | `[string]` / `filename.write` | `'Me_Image.png'` | `mv=false` |
| `ic` | `File_Prefix` | `文件前缀` | `[string]` / `string` | `'none'`（`none` \| `date_and_time`） | `mv=false` |
| `ic` | `File_Suffix` | `文件后缀` | `[string]` / `string` | `'none'`（`none` \| `date_and_time`） | `mv=false` |
| `ic` | `File_Format` | `文件格式` | `[string]` / `string` | `'png none'`（全部 `14` 项见下折叠块） | `mv=false` |
| `ic` | `Create_Directories` | `创建目录` | `[integer]` / `condition` | `'0'` | `mv=false` |
| `oc` | `Current_File_Name` | `当前文件名称` | `[string]` / `filename` | 实际输出路径 | `mv=false` |

<details>
<summary>完整 <code>File_Format</code> 枚举（<code>14</code> 项，对齐 <code>.mvtool &lt;docu&gt;</code>）</summary>

`png none` | `png fastest` | `png best` | `png` | `hobj` | `tiff` | `bmp` | `jpeg` | `jpeg 100` | `jpeg 80` | `jpeg 60` | `jpeg 40` | `jpeg 20` | `ima`

</details>

> **契约漂移 `[观测事实]`**：主过程默认 `File_Name='Me_Image.png'` / `File_Format='png none'`，而 `_UpdateParams` 输出默认 **`File_Name_Out='Me_image'`** / **`File_Format_Out='png'`**。

### 3.3 全生命周期时序图

```mermaid
sequenceDiagram
    autonumber
    participant Host as merlic_creator.exe
    participant Tool as Write_Image_To_File.mvtool
    participant HAL as halconcpp.dll

    Host->>Tool: _Info()
    opt 用户更改 File_Name 或 File_Format
        Host->>Tool: _UpdateParams(ToolHandle, File_Name, File_Format, Name)
        Tool->>Tool: 调用 3 个 _Map* 辅助过程保持扩展名与格式一致
        Tool-->>Host: File_Name_Out, File_Format_Out
    end
    Host->>Tool: Write_Image_To_File(Image, ...)
    alt 无有效图像
        Tool-->>Host: Tool_State=[1; 没有提供有效图像。]
    else 有效图像 (F5 / F6)
        Tool->>HAL: MakeDir(可选) + GetSystemTime + WriteImage
        HAL-->>Tool: 写入完成 (单次即关, 无 _Finalize)
        Tool-->>Host: Current_File_Name
    end
```

---

## 4. `File_Format` 与旧版替代对比

- `png none` 写盘最快但体积最大；`png best` 压缩率高但耗时上升；`hobj` 适合保留 `int2`/`uint2`/`real` 等高精度工业图（如 3D 高度图）；
- 新项目请改用 **`save-images`** 通讯插件，避免图像编码阻塞核心检测管线。

---

## 5. 内存态测试案例（`0/37` 官方示例未命中）

- 在只读会话空图输入下实测触发 `[1; 没有提供有效图像。]`（`0.25 ms`），左侧出现黄色 `!` 警告图标，安装目录零新增 `Me_*` 文件。

---

## 6. 底层算子映射与官方手册 / `.qm` 一致性核对

- **候选 HALCON C++ 符号（`halconcpp.dll` `ev_e6de4b7c...` 已命中）**：`MakeDir`、`WriteImage`、`GetSystemTime`。
- **手册与 `.qm` 核对**：`25` 词条语义一致；实锤 `_UpdateParams` 输出默认值不一致（`'Me_image'`/`'png'` vs `'Me_Image.png'`/`'png none'`）；`26.10.0` `release_notes.html` `0` 命中。

---

## 7. 排错指南（`Tool_State`）

| 观测错误码 | 中文消息 | 触发原因与处置 |
| :---: | :--- | :--- |
| **`1`** | `没有提供有效图像。` | 上游图像端口为空或失效（`a8b_witf_default.png` 实证），需确保连接有效单通道/基础像素图像。 |

---

## 8. 阶段 A8b 审核校验汇总 `[观测事实]`

| 维度 | 结论 |
| :--- | :--- |
| D1 契约 / D2 符号 | `6/6` 过程（`3` `_Map*`、无 `_Finalize`）、`8` 主端口；`3/3` 候选 C++ 符号命中 `halconcpp.dll` |
| D3 手册 / D4 `.qm` | 实锤 `_UpdateParams` 默认漂移与实机 `Tool_State=1` 文案；`25` `.qm` 词条已对账 |
| D5–D7 图表与卫生 | `./images/a8b_witf_default.png` 正文独立铺图（零落盘核验）；`4` 类 Mermaid 图齐全（`0` HTML 标签、`0` 表格内嵌图） |
