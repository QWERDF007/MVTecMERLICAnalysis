# `Add_Overlay_To_Image`（添加图像叠加层）逆向分析、底层原理与技术说明

> **类别**：处理 / 概念工具（Concept Tools）｜**源文件**：`Add_Overlay_To_Image.mvtool`（`21,325` B，SHA-256 `4e8013020e7535428c23187aa0a9633b3358215ffc1aeb41de9f50c2c9eaa0ed`，`halcon_version="26.05.0.1"`，`5` 过程 / `5` `<xb>`）  
> **示例命中**：`1 / 37`（`examples\mvapps\create_image_with_overlays.mvapp`，REA `ev_dda0bda0ad4ed0b613760c2d00a4be7524f7089361f483fdf8101499275f9dc0`）  
> **官方资料**：**无独立 `Tool_reference` HTML**，仅由 `help\manual\{en-us,zh-cn}\Content\Tool_reference\concept_tools.html` 与 `help\quick_info\{en-us,zh-cn}\Content\Tools\Add_overlay_to_image\add_overlay_to_image.html` 承载说明。  
> **同族总览**：[概念工具专题解析.md](../概念工具专题解析.md)

---

## 0. 实证边界声明

| 证据类别 | 实证范围 |
| :--- | :--- |
| **`[观测事实]`** | `Add_Overlay_To_Image.mvtool` 全部 `5` 个公开过程签名与 `<docu>` 契约；`tools_zh_CN.qm` 全量 `31` 词条；`create_image_with_overlays.mvapp`（`ev_dda0bda0...`）双节点串联实机截图 `p8_3_ovl2_s2.png`（`#9 Add Code 39 Overlays`，`6.45 ms`）；**阶段 `R4` 隔离实机点击实测 `r4_overlay_click.png`（`Text_Position_Y` 未被钳位至 `100`）**；`halconcpp.dll`（`ev_e6de4b7c...`）导出核验；`26.10.0` `release_notes.html` `0` 点名。 |
| **`[机制级推断]`** | `<xb>` 加密体内部通过离屏图形渲染或像素绘入算子（如 `PaintRegion`、`PaintXld`、`OverpaintRegion`、`DispText` / `DumpWindowImage`）合成带区域、XLD 轮廓与文本标注的 RGB 结果图像，并在输入 `Alignment_Data` 时经 `HomMat2dIdentity` / `AffineTransRegion` / `AffineTransContourXld` 实施坐标变换。 |
| **`[未知项]`** | 全部 `5` 段过程体均为 `<xb>` 加密，未反汇编或挂载 Frida 抓参；`MouseClicked` 实测时沙箱副本未保存回传精确整数像素坐标（仅通过 `HalconWdg` 几何比例与画面位置确认 `Y` 远大于 `100`）；多字体（除 `default` 外）在无窗口离屏环境下的回退机制未实测。 |

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染概念工具反馈提示框与参数控件；在画布点击时转发鼠标坐标至 `Add_Overlay_To_Image_MouseClicked`；通过 `hdevenginecpp.dll`（`ev_3fc52438...`）驱动执行。 |
| **工具契约层** | `Add_Overlay_To_Image.mvtool`（`5` 过程） | 接收原始 `Image`、可选 `Region`/`Contour`/`Alignment_Data`/`Text` 与颜色样式参数，输出烧录叠加层后的 `Result_Image`；通过 `_UpdateParams` 处理色值预览回写。 |
| **底层视觉库** | `halconcpp.dll`（`ev_e6de4b7c...`） / `halcon.dll`（`ev_5e4c1251...`） | 提供区域/轮廓涂覆、仿射变换、文本绘制与图像回读能力。 |

```mermaid
flowchart LR
    H["merlic_creator.exe / merlic_rte.exe"] --> E["hdevenginecpp.dll (ev_3fc52438...)"]
    E --> T["Add_Overlay_To_Image.mvtool (5p / 5 xb)"]
    IN1["Image + Region[mv] + Contour:xld[mv]"] --> T
    IN2["Alignment_Data[mv] + Text[mv] + RGBA 色值"] --> T
    T --> K["halconcpp.dll (Paint* / AffineTrans* / DispText)"]
    K --> OUT["Result_Image (烧录叠加结果图)"]
```

---

## 2. 功能定位、实景界面与核心算法原理

**一句话定位**：将区域（`Region`）、亚像素轮廓（`Contour`）和文本标签（`Text`）按可配置 RGBA 颜色与线宽直接**烧录（Rasterize / Bake）**到输出图像 `Result_Image` 中，常用于导出归档图、报告截图或给前端显示控件传递预渲染标注图。

### 2.1 实机运行界面（`create_image_with_overlays.mvapp`）

![Add_Overlay_To_Image #9 Add Code 39 Overlays 双层叠加实景](./images/p8_3_ovl2_s2.png)

实机观测（`p8_3_ovl2_s2.png`，`210` UIA 节点，**`6.45 ms`**，`工具状态=[0; 确定]`）：
- 上游 `#8 Add EAN-13 Overlay`（`216` 节点，`6.87 ms`）先在原图烧录绿色 EAN-13 边框与 `5025232758623` 文本；
- 本节点 `#9 Add Code 39 Overlays` 串联接收 `#8` 的 `结果图像`、两路 `Read_Bar_Code` 的轮廓与解码文本，以及工具组 `#5 Extract Positions` 的 `X/Y` 坐标数组，再叠加 `3` 条青色 Code 39 框与白底黑字标签（`KX-NT551NE-B`、`%3KBCA003345`、`0080F049A620`）；
- 右侧 `QuickInfo` 面板显式展示**概念工具（Concept Tool）提示框**，提示未来版本可能变更且不保证兼容。

#### 图 2：`R4` 隔离实测 `MouseClicked` 画布点击 `Y ≈ 80%`（证伪 `max=100` 运行期钳位）

![Add_Overlay_To_Image R4 画布点击 Y 大于 100 实测](./images/r4_overlay_click.png)

实测说明（`t1_overlay.mvapp` 沙箱副本，基于 `adapt_brightness_for_measuring.mvapp` 接入 `#90 R4 Overlay Click`，初始 `Text="R4_CLICK_TEST"`、`Text_Position_X=50`、`Text_Position_Y=50`，**`11.36 ms`** 位于左上角）：在 `Gui::HalconWdg`（`685,293,601×403`）约 `(55% W, 80% H)`（屏幕坐标 `(1016, 615)`）触发真实左键点击后，`R4_CLICK_TEST` 红字白框立即移至 `engine_part_1` 右下角（约 `80%` 图像高度处，远大于 `100`，**`7.24 ms`**，`[0; 确定]`）。由此**证实 `Add_Overlay_To_Image_MouseClicked` 的 `Text_Position_Y_Out max=100` 仅属 `<docu>` 契约笔误，运行期并未实施钳位**。

### 2.2 叠加层合成与对齐变换原理图

```mermaid
flowchart LR
    IMG["原始 Image (灰度/RGB)"] --> BASE["底图 RGB 画布准备"]
    ALI["Alignment_Data (HomMat2D, 可选)"] --> XF["区域/轮廓/文本坐标对齐"]
    REG["Region (可选)"] --> XF
    CON["Contour:xld (可选)"] --> XF
    XF --> L1["Layer 1: Region_Color (支持 Alpha 80 半透明)"]
    XF --> L2["Layer 2: Contour_Color + Line_Width (1..10)"]
    TXT["Text[mv] + Position_X/Y[mv]"] --> L3["Layer 3: Text_Box_Color(可选) + Text_Color + Font_Size"]
    BASE --> COMP["合成输出 Result_Image"]
    L1 --> COMP
    L2 --> COMP
    L3 --> COMP
```

### 2.3 核心执行流程图

```mermaid
flowchart TD
    S["输入 Image 与可选 Region / Contour / Text / Alignment_Data"] --> C1{"是否提供 Alignment_Data ?"}
    C1 -- "是" --> A1["对叠加几何与坐标应用 2D 仿射变换"]
    C1 -- "否" --> R1["保持像素坐标系原位"]
    A1 --> R1
    R1 --> D1{"存在 Region ?"}
    D1 -- "是" --> DR["按 Region_Color 填充/混合半透明遮罩"]
    D1 -- "否" --> D2{"存在 Contour ?"}
    DR --> D2
    D2 -- "是" --> DC["按 Contour_Color 与 Line_Width 绘制轮廓"]
    D2 -- "否" --> D3{"存在 Text ?"}
    DC --> D3
    D3 -- "是" --> DT["按 Show_Text_Box/Font_Size/Position 绘制文本"]
    D3 -- "否" --> OUT["输出烧录后 Result_Image, Tool_State=[0; 确定]"]
    DT --> OUT
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `5` 个公开过程签名

| # | 过程名 | `access` | 签名（`io` / `ic` → `oo` / `oc`） | 说明 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Add_Overlay_To_Image` | `public` | `io:(Image,Region,Contour) ic:(ToolHandle,Alignment_Data,Region_Color,Contour_Color,Contour_Line_Width,Text,Text_Position_X,Text_Position_Y,Text_Font_Size,Text_Color,Text_Font,Text_Box_Color,Show_Text_Box)` → `oo:(Result_Image)` | 主合成过程 |
| 2 | `Add_Overlay_To_Image_Info` | `public` | `∅` → `oc:(Version,Configuration,Training)` | 元数据宣告（3 个输出参数无 `<docu>` 细项） |
| 3 | `Add_Overlay_To_Image_Init` | `public` | `ic:(ToolHandle)` → `∅` | 工具句柄初始化 |
| 4 | `Add_Overlay_To_Image_MouseClicked` | `public` | `ic:(ToolHandle,MouseCoordinateX,MouseCoordinateY,MouseButton,Text_Position_X,Text_Position_Y)` → `oc:(Text_Position_X_Out,Text_Position_Y_Out)` | 画布点击设置文本锚点（阶段 8 全 `44` 工具唯一含 `_MouseClicked`） |
| 5 | `Add_Overlay_To_Image_UpdateParams` | `public` | `ic:(ToolHandle,UpdatedParameterName,Region_Color,Contour_Color,Text_Color,Text_Box_Color)` → `∅` | 4 色值参数联动更新 |

### 3.2 主过程全端口矩阵（`17` 个参数，对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 参数名 | `.qm` 中文名 | `type` / `sem_type` | 默认值 / 范围 / 枚举 | `mv` |
| :---: | :--- | :--- | :--- | :--- | :---: |
| `io` | `Image` | `图像` | `image` | — | — |
| `io` | `Region` | `区域` | `region` | 可选 | `optional` |
| `io` | `Contour` | `轮廓` | `xld` | 可选 | `optional` |
| `oo` | `Result_Image` | `结果图像` | `image` | 烧录输出图 | — |
| `ic` | `ToolHandle` | `ToolHandle` | `[integer]` / `tool_handle` | — | — |
| `ic` | `Alignment_Data` | `对齐数据` | `[integer\|real]` / `hom_mat2d` | 可选 | `true` |
| `ic` | `Region_Color` | `区域颜色` | `[string]` / `string` | `'#00ff0080 (green 50%)'`（12 色枚举） | `false` |
| `ic` | `Contour_Color` | `轮廓颜色` | `[string]` / `string` | `'#00ff00 (green)'`（12 色枚举） | `false` |
| `ic` | `Contour_Line_Width` | `轮廓线宽度` | `[integer]` / `integer` | `'1'`，`[1, 10]` | — |
| `ic` | `Text` | `文本` | `[string]` / `string` | 可选，支持多条 | `optional` |
| `ic` | `Text_Position_X` | `文本位置 X` | `[integer]` / `integer` | `'100'`，`[0, 1600]` | `optional` |
| `ic` | `Text_Position_Y` | `文本位置 Y` | `[integer]` / `integer` | `'100'`，`[0, 1600]` | `optional` |
| `ic` | `Text_Font_Size` | `字体大小` | `[integer]` / `integer` | `'50'`，`[1, 196]` | `false` |
| `ic` | `Text_Color` | `文本颜色` | `[string]` / `string` | `'#000000 (black)'`（12 色枚举） | `false` |
| `ic` | `Text_Font` | `字体` | `[string]` / `string` | `'default'`（枚举仅 `default`） | `false` |
| `ic` | `Text_Box_Color` | `文本框颜色` | `[string]` / `string` | `'#ffffff (white)'`（12 色枚举） | `false` |
| `ic` | `Show_Text_Box` | `显示文本框` | `[integer]` / `condition` | `'1'` | `false` |

<details>
<summary>完整色值枚举（<code>Region_Color</code> / <code>Contour_Color</code> / <code>Text_Color</code> / <code>Text_Box_Color</code> 共享 <code>12</code> 项）</summary>

`#000000 (black)` | `#00000080 (black 50%)` | `#ffffff (white)` | `#ffffff80 (white 50%)` | `#ff0000 (red)` | `#ff000080 (red 50%)` | `#00ff00 (green)` | `#00ff0080 (green 50%)` | `#ffff00 (yellow)` | `#ffff0080 (yellow 50%)` | `#0000ff (blue)` | `#0000ff80 (blue 50%)`

</details>

> **契约 Bug `[观测事实]`**：在 `Add_Overlay_To_Image_MouseClicked` 中，`Text_Position_X_Out` 声明 `min=0 max=1600`，而 **`Text_Position_Y_Out` 误写为 `min=0 max=100`**（明显笔误，疑似少打一个 `6` 或 `0`）；且 `MouseCoordinateX` 为 `integer` 而 `MouseCoordinateY` 为 `real`。经阶段 `R4` 实测（`r4_overlay_click.png`）证实该 `max=100` **不会在运行期钳位 Y 坐标**。

### 3.3 全生命周期时序图

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者
    participant Host as merlic_creator.exe
    participant Tool as Add_Overlay_To_Image.mvtool
    participant HAL as halconcpp.dll

    Host->>Tool: Add_Overlay_To_Image_Info()
    Tool-->>Host: Version / Configuration / Training
    Host->>Tool: Add_Overlay_To_Image_Init(ToolHandle)
    opt 用户在画布点击设置文本位置
        User->>Host: 左键点击画布 (MouseCoordinateX, MouseCoordinateY)
        Host->>Tool: Add_Overlay_To_Image_MouseClicked(...)
        Tool-->>Host: Text_Position_X_Out / Text_Position_Y_Out
    end
    opt 修改任一色值参数
        Host->>Tool: Add_Overlay_To_Image_UpdateParams(..., Color*)
    end
    Host->>Tool: Add_Overlay_To_Image(Image, Region, Contour, ...)
    Tool->>HAL: 坐标变换与像素叠加绘制
    HAL-->>Tool: Result_Image
    Tool-->>Host: Result_Image, Tool_State=[0; 确定]
```

---

## 4. 概念工具特性与多节点串联模式

- **12 项预设色值枚举**：黑/白/红/绿/黄/蓝各有不透明（6 位十六进制）与 `50%` 半透明（8 位 RGBA，后缀 `80`）两档；同时允许传入自定义色值（如 `create_image_with_overlays.mvapp` 中实测使用的 `#1bd11f` 绿框与 `#69c0ec` 青框）。
- **多图层串联叠加**：单节点仅支持一组统一的颜色/字号样式；需要不同颜色标注不同对象类别时（如 EAN-13 绿色 + Code 39 青色），采用多节点串联（`#8.Result_Image → #9.Image`）。

---

## 5. 官方示例拆解（`create_image_with_overlays.mvapp`）

| 节点 | 上游来源 | 关键实参 | 实测耗时 |
| :--- | :--- | :--- | :---: |
| `#8 Add EAN-13 Overlay` | 原始图 + `Read_Bar_Code` | 绿框 `#1bd11f`、线宽 `8`、文本 `5025232758623` | `6.87 ms` |
| `#9 Add Code 39 Overlays` | `#8 Result_Image` + `Read_Bar_Code` + 工具组 `#5` 输出的 `X`/`Y` | 青框 `#69c0ec`、`3` 组文本标签 | `6.45 ms` |

---

## 6. 底层算子映射与官方手册 / `.qm` 一致性核对

- **候选 HALCON C++ 符号（`halconcpp.dll` `ev_e6de4b7c...` 已全部命中）**：`PaintRegion`、`PaintXld`、`OverpaintRegion`、`SetColor`、`SetDraw`、`SetLineWidth`、`SetFont`、`DispText`、`WriteString`、`OpenWindow`、`DumpWindowImage`、`HomMat2dIdentity`、`AffineTransRegion`、`AffineTransContourXld`。
- **手册与 `.qm` 偏差核对表**：

| 审核项 | 原厂观测内容 | 差异 / 缺陷说明 |
| :--- | :--- | :--- |
| **独立手册 HTML** | `Tool_reference` 下无单页 HTML | 概念工具仅配 `concept_tools.html` 与 `quick_info` |
| **`QI_EN` / `QI_ZH` 开头** | `Align Image Add Overlay to Image` / `对齐图像 添加图像叠加层` | **复制粘贴残留**：开头误带 `Align Image` / `对齐图像` |
| **`.qm` 半透明黑色** | `#00000080 (black 50%) => #000000 (黑色 50%)` | **漏字 Bug**：中文标签丢失 alpha 后缀 `80` |
| **`_MouseClicked` `<docu>`** | `Text_Position_Y_Out max=100` | **契约笔误**：与输入及 X 轴 `max=1600` 不一致 |

---

## 7. 排错指南（`Tool_State`）、边界与最佳实践

- `Tool_State` 在 `create_image_with_overlays.mvapp` 中实测返回 `[0; 确定]`；无独立专属 `.qm` 错误码词条。
- **工程建议**：仅在确需生成带标注图片文件或传输静态图像给外部系统时使用本工具；若仅需在 MERLIC Frontend 实时交互显示，优先使用 Frontend 图像控件的原生覆盖层能力以节省每帧 `~6–7 ms` 渲染开销并保持原图像素未被篡改。

---

## 8. 阶段 A8b 审核校验汇总 `[观测事实]`

| 维度 | 结论 |
| :--- | :--- |
| D1 契约 / D2 符号 | `5/5` 过程、`17` 主端口已核对；`14/14` 候选 C++ 符号命中 `halconcpp.dll` |
| D3 手册 / D4 `.qm` | 记录 `3` 项原厂缺陷（`QI` 残留、`#00000080` 漏字、`Y_Out max=100`）；`26.10.0` RN `0` 命中 |
| D5–D7 图表与卫生 | `./images/p8_3_ovl2_s2.png` 与 `./images/r4_overlay_click.png` 正文独立铺图；`4` 类 Mermaid 图齐全（`0` HTML 标签、`0` 表格内嵌图） |
