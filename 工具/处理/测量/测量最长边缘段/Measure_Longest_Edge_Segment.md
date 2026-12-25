# Measure_Longest_Edge_Segment（测量最长边缘段）深度解析

> **工具类别**：处理 / 测量（Measuring）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Measure_Longest_Edge_Segment.mvtool`（`28,994` B，`7` 个过程，**全部 `7` 个 `<xb>` 加密**）  
> **示例覆盖**：**`2 / 37`** 个 `.mvapp` 示例（`measure_distance_segment_circle_calibrated.mvapp` 与容器观测变体 `observability_measure_distance_segment_circle_calibrated.mvapp`）  
> **对照工具**：[Measure_Longest_Line_Segment](../测量最长线段/Measure_Longest_Line_Segment.md)（线/脊谷检测）｜ [Measure_Oriented_Edge_Segment](../测量定向边缘段/Measure_Oriented_Edge_Segment.md)（定向边缘）｜ [Measure_Opposite_Edges](../测量对边/Measure_Opposite_Edges.md)

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Measure_Longest_Edge_Segment.mvtool`（剥离 `<xb>`） | `7` 个过程（`6` public + `1` local；含 `_Init`、`_LearnComplete` 与 `easyTouch`/`easyTouch+`） |
| **REA 归档清查** | `measure_distance_segment_circle_calibrated.mvapp`（阶段 3 `ev_62fe969f...`，摘要 `ev_2d51ed51...`，`9→9`）<br>`observability_measure_distance_segment_circle_calibrated.mvapp`（阶段 1 `ev_77651663...`，`9→9`） | 本工具**无专属子目录**与 `serialized_item_*` |
| **实测 XML 样本** | `measure_distance_segment_circle_calibrated.mvapp` Tool `#116` | `Edge_Contrast=49`、`Edge_Width=4`、`Segment_Length=55.0476`（世界单位 mm）、`Segment_Orientation=89.3363°`、`Processing_Time=6.515 ms` |

---

## 1. 过程全景（`7` 个过程） `[观测事实]`

| 过程名 | 访问级别 | 参数签名（`io`/`oo`/`ic`/`oc`） | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Measure_Longest_Edge_Segment` | public | `io:Image, Processing_Region`; `oo:Edge_Contour`; `ic:ToolHandle, ROI, Calibration_Data, Alignment_Data, Edge_Contrast, Edge_Width, Failed_Measurement`; `oc:Segment, Segment_Length, Segment_Orientation` | 主执行过程：提取最长阶跃边缘段并返回线段 ROI |
| `Measure_Longest_Edge_Segment_DoSegmentation` | `local` | `io:Image`; `oo:EdgeSegments`; `ic:ToolHandle, Edge_Contrast, Edge_Width` | 边缘分割与候选轮廓生成 |
| `Measure_Longest_Edge_Segment_LearnComplete` | public | `io:Image`; `ic:ToolHandle, Row, Column`; `oc:Edge_Contrast, Edge_Width, RowROI, ColumnROI, AngleROI, Length1ROI, Length2ROI, IsOkay` | `easyTouch` 完整学参并推荐外接旋转矩形 ROI |
| `Measure_Longest_Edge_Segment_Init` | public | `ic:ToolHandle` | 初始化句柄 |
| `Measure_Longest_Edge_Segment_Info` | public | `oc:Version, Configuration, Training` | 返回元信息 |
| `Measure_Longest_Edge_Segment_MouseClicked` | public | `io:Image, Processing_Region`; `ic:MouseCoordinateX/Y[mv], MouseButton[mv], ROI, Alignment_Data, Edge_Contrast, Edge_Width`; `oc:ROI_Out, Edge_Contrast_Out, Edge_Width_Out` | `easyTouch` / `easyTouch+` 点击确认 |
| `Measure_Longest_Edge_Segment_MouseMoved` | public | `io:Image, Processing_Region`; `oo:TempEdgeSegment_Out, TempROI_Out`; `ic:MouseCoordinateX/Y, MouseButton, ROI, Alignment_Data` | 悬停预览候选最长边缘段与推荐 ROI |

---

## 2. 参数与结果契约 `[观测事实]`

- **输入参数**：
  - 基本：`Image`（`byte`，彩图取红通道）、`Edge_Contrast`（默认 `20`）、`Edge_Width`（默认 `2.0`）。
  - 其他：`ROI`（`[mv]`）、`Processing_Region`、`Calibration_Data`、`Alignment_Data`、`Failed_Measurement`（默认 `'ignore'`，枚举 `{ignore, -1, *}`）。
  - **无 `Edge_Transition` 参数**：与 `Measure_Oriented_Edge_Segment` 不同，本工具不区分暗到亮/亮到暗极性方向（注：官方中文手册在 `ROI` 段落中混入了“如果‘边缘变换’设置为‘暗到亮’”的拷贝残留，实际 `.mvtool` 接口并无该参数 `[观测事实]`）。
- **输出结果**：`Segment`（段 ROI，可直接喂入 `Measure_Circle_To_Segment` / `Measure_Segment_To_Point` / `Measure_Segment_To_Segment`）、`Segment_Length`、`Segment_Orientation`（°）、`Edge_Contour`（`xld`，默认隐藏）、`Tool_State`、`Processing_Time`。

---

## 3. 示例实测链路（`measure_distance_segment_circle_calibrated.mvapp` Tool `#116`） `[观测事实]`

- **上游**：`111.Image -> 116.Image`、`112.Alignment_Data -> 116.Alignment_Data`、`114.Calibration_Data -> 116.Calibration_Data`（`0.15860919 mm/px`）。
- **实测参数与结果**：矩形 `ROI` 覆盖工件左侧竖直边（`angle=1.5499 rad ≈ 88.8°`, `len1=49.08`, `len2=452.66`），`Edge_Contrast=49`、`Edge_Width=4`，测得 **`Segment_Length = 55.04756 mm`**（约 `347.06 px`）、**`Segment_Orientation = 89.3363°`**，输出 `Segment` 接至 Tool `#117` (`Measure_Circle_To_Segment`) 计算圆到边垂直距离（`16.0910 mm` / `14.3038 mm`）。

---

## 4. `[未知项]`

1. `<xb>` 加密体内部亚像素边缘提取、线段拟合（`fit_line_contour_xld` 等）与多轮廓拼接阈值未静态反编译验证。
2. 未在本阶段单独截取 `measure_distance_segment_circle_calibrated.mvapp` 中 Tool `#116` 的 `ToolBoard` 截图（仅通过 XML 与阶段 3 同工程 `#114` 核验）。
