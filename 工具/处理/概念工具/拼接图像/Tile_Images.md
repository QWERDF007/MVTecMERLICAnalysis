# `Tile_Images`（拼接图像）逆向分析、底层原理与技术说明

> **类别**：处理 / 概念工具（Concept Tools）｜**源文件**：`Tile_Images.mvtool`（`7,921` B，SHA-256 `9b7b552dcdf52b99819d8c9d73a53ee6c0524c1d985fc8cb328977813a9be7be`，`halcon_version="26.05.0.1"`，`3` 过程 / `3` `<xb>`）  
> **示例命中**：`0 / 37`（无随附 `.mvapp` 示例，本批在只读 Creator 会话补拍默认面板）  
> **官方资料**：**无独立 `Tool_reference` HTML**，仅由 `help\manual\{en-us,zh-cn}\Content\Tool_reference\concept_tools.html` 与 `help\quick_info\{en-us,zh-cn}\Content\Tools\Tile_images\tile_images.html` 承载说明。  
> **同族总览**：[概念工具专题解析.md](../概念工具专题解析.md)

---

## 0. 实证边界声明

| 证据类别 | 实证范围 |
| :--- | :--- |
| **`[观测事实]`** | `Tile_Images.mvtool` 全部 `3` 个公开过程签名与 `<docu>`；`tools_zh_CN.qm` 全量 `8` 词条；`quick_info`（en/zh）概念工具提示；`halconcpp.dll`（`ev_e6de4b7c...`）导出核验；`26.10.0` `release_notes.html` `0` 点名；Creator 只读实机面板 `a8b_tile_default.png`。 |
| **`[机制级推断]`** | `<xb>` 过程体内部将两幅输入图像合并为对象数组（`ConcatObj`）后调用 `TileImages` 或 `TileImagesOffset` 按 `vertical` / `horizontal` 方向拼接为单幅 `Tiled_Image`。 |
| **`[未知项]`** | 全部 `3` 段过程体均为 `<xb>` 加密；未实测不同通道数（灰度 + RGB）或不同位深图像混合拼接时的内部强制转换策略与边界裁剪/补零行为。 |

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染双图像输入插槽、`Mode` 下拉框与概念工具提示框；经 `hdevenginecpp.dll`（`ev_3fc52438...`）调度。 |
| **工具契约层** | `Tile_Images.mvtool`（`3` 过程） | 约束 `Image_1`/`Image_2`/`Mode` 与 `Tiled_Image`（无 `_UpdateParams` 钩子）。 |
| **底层视觉库** | `halconcpp.dll`（`ev_e6de4b7c...`） | 提供图像元组拼接与多图平铺算子。 |

```mermaid
flowchart LR
    H["merlic_creator.exe / merlic_rte.exe"] --> E["hdevenginecpp.dll (ev_3fc52438...)"]
    E --> T["Tile_Images.mvtool (3p / 3 xb)"]
    I["Image_1 + Image_2 + Mode (vertical / horizontal)"] --> T
    T --> K["halconcpp.dll (ConcatObj / TileImages)"]
    K --> O["Tiled_Image"]
```

---

## 2. 功能定位、实景界面与核心算法原理

**一句话定位**：将两幅输入图像按垂直（上下）或水平（左右）方向拼接为一张单幅合成图像 `Tiled_Image`，便于多工位并行比对、双相机视野合成展示或统一送入归档/前端显示。

### 2.1 实机默认面板（`0/37` 只读会话补拍）

![Tile_Images 默认面板](./images/a8b_tile_default.png)

实机观测（`a8b_tile_default.png`，`215` UIA 节点，**`0.17 ms`**）：
- 左侧工具库展开 `概念工具 -> 预处理 -> 拼接图像`；
- 上游 `从文件获取图像` 自动连入 `图像 1`，`图像 2` 留空，默认 `模式=垂直`，底部实测 **`工具状态=[99; 该工具需要两个输入图像。]`**，画面保持黑底空图；
- 卡片左侧带概念工具 `i` 信息图标，右侧 `QuickInfo` 显式展示蓝色概念工具提示框。

### 2.2 水平 / 垂直拼接几何原理图

```mermaid
flowchart LR
    subgraph V["Mode = vertical (默认)"]
        V1["Image_1 (W1 x H1)"] --- V2["Image_2 (W2 x H2) 下方拼接"]
        V2 --> VO["输出画布: max(W1,W2) x (H1+H2)"]
    end
    subgraph HZ["Mode = horizontal"]
        H1["Image_1 (W1 x H1)"] --- H2["Image_2 (W2 x H2) 右侧拼接"]
        H2 --> HO["输出画布: (W1+W2) x max(H1,H2)"]
    end
```

### 2.3 核心执行流程图

```mermaid
flowchart TD
    S["输入 Image_1, Image_2 与 Mode"] --> CHK{"Image_1 与 Image_2 均非空 ?"}
    CHK -- "否" --> ERR["返回空图或 Tool_State 提示"]
    CHK -- "是" --> CAT["ConcatObj 组合双图对象数组"]
    CAT --> MD{"Mode 判定"}
    MD -- "vertical" --> TV["按纵向 2 行 x 1 列拼接"]
    MD -- "horizontal" --> TH["按横向 1 行 x 2 列拼接"]
    TV --> OUT["输出 Tiled_Image"]
    TH --> OUT
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `3` 个公开过程签名

| # | 过程名 | `access` | 签名 | 说明 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Tile_Images` | `public` | `io:(Image_1,Image_2) ic:(ToolHandle,Mode)` → `oo:(Tiled_Image)` | 主拼接过程 |
| 2 | `Tile_Images_Info` | `public` | `∅` → `oc:(Version,Configuration,Training)` | 元数据宣告 |
| 3 | `Tile_Images_Init` | `public` | `ic:(ToolHandle)` → `∅` | 句柄初始化（**无 `_UpdateParams`**） |

### 3.2 主过程全端口矩阵（`5` 个参数，对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 参数名 | `.qm` 中文名 | `type` / `sem_type` | 默认值 / 枚举 | `mv` / `mc` |
| :---: | :--- | :--- | :--- | :--- | :---: |
| `io` | `Image_1` | `图像 1` | `image` | 必填 | `mv=false`, `mc=optional` |
| `io` | `Image_2` | `图像 2` | `image` | 必填 | `mv=false`, `mc=optional` |
| `oo` | `Tiled_Image` | `拼接后的图像` | `image` | 合成图 | `mv=false`, `mc=optional` |
| `ic` | `ToolHandle` | `ToolHandle` | `[integer]` / `tool_handle` | — | — |
| `ic` | `Mode` | `模式` | `[string]` / `string` | `'vertical'`（`vertical` \| `horizontal`） | `mv=false` |

### 3.3 全生命周期时序图

```mermaid
sequenceDiagram
    autonumber
    participant Host as merlic_creator.exe
    participant Tool as Tile_Images.mvtool
    participant HAL as halconcpp.dll

    Host->>Tool: Tile_Images_Info()
    Tool-->>Host: Version / Configuration / Training
    Host->>Tool: Tile_Images_Init(ToolHandle)
    Host->>Tool: Tile_Images(Image_1, Image_2, ToolHandle, Mode)
    Tool->>HAL: ConcatObj + TileImages / TileImagesOffset
    HAL-->>Tool: Tiled_Image
    Tool-->>Host: Tiled_Image, Tool_State
```

---

## 4. 概念工具属性与多图级联策略

- 与 [Merge_Images.md](../../../预处理/图像滤镜/合并图像/Merge_Images.md) 的像素级代数融合不同，`Tile_Images` 保持两幅图像空间独立并扩张画布尺寸；
- 如需拼接 `3` 或 `4` 幅图像，可采用二叉树或链式串联多个 `Tile_Images` 节点（先水平拼左右、再垂直拼上下）。

---

## 5. 内存态测试案例（`0/37` 官方示例未命中）

- 在 `adapt_brightness_for_measuring.mvapp` 只读会话中通过工具库搜索插入 `Tile_Images`（上游图自动连入 `图像 1`、`图像 2` 留空），实测 **`0.17 ms`** 并触发 **`Tool_State=[99; 该工具需要两个输入图像。]`**。

---

## 6. 底层算子映射与官方手册 / `.qm` 一致性核对

- **候选 HALCON C++ 符号（`halconcpp.dll` `ev_e6de4b7c...` 已命中）**：`ConcatObj`、`TileImages`、`TileImagesOffset`。
- **手册与 `.qm` 核对**：无独立 `Tool_reference` HTML（仅 `concept_tools.html` + `quick_info`）；`.qm` `8` 词条语义准确无错译（`vertical => 垂直`、`horizontal => 水平`、`Tiled_Image => 拼接后的图像`）；`26.10.0` 发布说明 `0` 命中。

---

## 7. 排错指南（`Tool_State`）与工程建议

- **实测错误码**：`[99; 该工具需要两个输入图像。]`（`a8b_tile_default.png` 实证）；常见排查点：确保 `Image_1` 与 `Image_2` 均已连接且像素类型/通道数兼容；两图尺寸差异较大时建议先用 [Resize_Image.md](../../../预处理/图像几何变换/调整图像大小/Resize_Image.md) 统一高度（水平拼接）或宽度（垂直拼接），避免黑边或画布浪费。

---

## 8. 阶段 A8b 审核校验汇总 `[观测事实]`

| 维度 | 结论 |
| :--- | :--- |
| D1 契约 / D2 符号 | `3/3` 过程、`5` 主端口（无 `_UpdateParams`）；`3/3` 候选 C++ 符号命中 `halconcpp.dll` |
| D3 手册 / D4 `.qm` | 确认概念工具无单页 HTML、`8` 词条无错译；`26.10.0` RN `0` 命中 |
| D5–D7 图表与卫生 | `./images/a8b_tile_default.png` 正文独立铺图；`4` 类 Mermaid 图齐全（`0` HTML 标签、`0` 表格内嵌图） |
