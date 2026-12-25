# Measure_Longest_Line_Segment（测量最长线段）深度解析

> **工具类别**：处理 / 测量（Measuring）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Measure_Longest_Line_Segment.mvtool`（`35,929` B，`8` 个过程，**全部 `8` 个 `<xb>` 加密**）  
> **示例覆盖**：**`0 / 37`** 个随附 `.mvapp` 示例（无示例实测 XML 与实机截图）  
> **对照工具**：[Measure_Longest_Edge_Segment](../测量最长边缘段/Measure_Longest_Edge_Segment.md)（阶跃边缘）｜ [Measure_Oriented_Edge_Segment](../测量定向边缘段/Measure_Oriented_Edge_Segment.md) ｜ [Measure_Opposite_Edges](../测量对边/Measure_Opposite_Edges.md)

---

## 0. 证据基线与局限

| 证据层 | 来源 | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Measure_Longest_Line_Segment.mvtool`（剥离 `<xb>`） | `8` 个过程（`6` public + `2` local；**明确暴露 `LinesGaussParameters` 过程名**） |
| **示例工程全量扫描** | `examples\` 全部 `37` 份 `.mvapp` | 命中 **`0 / 37`**（仅基于 `.mvtool` 契约与官方中文手册撰写） |
| **底层算子库复用证据** | `halconcpp.dll`（阶段 2 REA `ev_e6de4b7c...`，13,824 导出） | 完整提供 HALCON C++ 算子层（未在本阶段单独反编译或 Hook 验证） |

---

## 1. 过程全景（`8` 个过程） `[观测事实]`

| 过程名 | 访问级别 | 参数签名（`io`/`oo`/`ic`/`oc`） | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Measure_Longest_Line_Segment` | public | `io:Image, Processing_Region`; `oo:Segment_Contour`; `ic:ToolHandle, ROI, Alignment_Data, Calibration_Data, Line_Width, Line_Contrast, Line_Property, Failed_Measurement`; `oc:Segment, Segment_Length, Segment_Orientation` | 主执行过程：提取脊线/谷线并拟合最长线段 ROI |
| **`Measure_Longest_Line_Segment_LinesGaussParameters`** | public | `ic:ToolHandle, MaxLineWidth, ContrastLow, ContrastHigh`; **`oc:Sigma, Low, High`** | **关键实证**：直接揭示核心线提取参数映射为 HALCON `lines_gauss` 的 `(Sigma, Low, High)` |
| `Measure_Longest_Line_Segment_ExtractLineSegment` | `local` | `io:Image`; `oo:LineSegment, LineContour`; `ic:ToolHandle, Line_Width, Line_Contrast, Line_Property, RowRef, ColRef`; `oc:IsOkay, RowBegin, ColBegin, RowEnd, ColEnd` | 单 ROI 线提取与起止点输出 |
| `Measure_Longest_Line_Segment_Learn` | `local` | `io:TestImage`; `oo:LineSegmentLearned`; `ic:ToolHandle, Row, Column`; `oc:Line_Property, Line_Contrast, Line_Width, IsOkay` | `easyTouch` 悬停/点击学参 |
| `Measure_Longest_Line_Segment_Init` | public | `ic:ToolHandle` | 初始化句柄 |
| `Measure_Longest_Line_Segment_Info` | public | `oc:Version, Configuration, Training` | 返回元信息 |
| `Measure_Longest_Line_Segment_MouseClicked` | public | `io:Image, Processing_Region`; `ic:ToolHandle, MouseCoordinateX/Y, MouseButton, ROI, Line_Width, Line_Contrast, Line_Property, Alignment_Data`; `oc:ROI_Out, Line_Width_Out, Line_Contrast_Out, Line_Property_Out` | `easyTouch` / `easyTouch+` 点击确认 |
| `Measure_Longest_Line_Segment_MouseMoved` | public | `io:Image, Processing_Region`; `oo:TempLineSegment_Out, TempROI_Out`; `ic:ToolHandle, MouseCoordinateX/Y, MouseButton, ROI, Alignment_Data` | 悬停预览线段与推荐 ROI |

---

## 2. 参数与结果契约 `[观测事实]`

### 2.1 输入参数

| 参数 | 分组 | `sem_type` / 默认值 / 枚举 | 语义说明 |
| :--- | :--- | :--- | :--- |
| `Image` | 基本参数 | `image` (`byte`) | 彩图仅用红通道 |
| `Line_Width` | 基本参数 | `extent` / `'2'` | 线宽（像素） |
| `Line_Contrast` | 基本参数 | `grayval` / `'20'`（注：中文手册误写单位“像素”） | 线与背景灰度对比度 |
| `Line_Property` | 基本参数 | `string` / `'dark'`（`light` / `dark`） | 暗背景亮线（`light`）或亮背景暗线（`dark`） |
| `ROI` / `Processing_Region` | 其他参数 | `roi[mv]` / `region` | 均为空时搜索整图；若非空限制搜索区域 |
| `Alignment_Data` / `Calibration_Data` | 其他参数 | `hom_mat2d[mv]` / `calib_data` | 对齐与世界坐标标定 |
| `Failed_Measurement` | 其他参数 | `string` / `'ignore'`（`{ignore, -1, *}`） | 失败占位符（支持自定义数字/字符串） |

### 2.2 输出结果

| 结果 | 分组 | `sem_type` | 语义说明 |
| :--- | :--- | :--- | :--- |
| `Segment` | 基本结果 | `roi[mv]` | 最长线段 ROI（可直接接入 `Measure_Circle_To_Segment` / `Measure_Segment_To_Point` / `Measure_Segment_To_Segment`） |
| `Segment_Length` | 基本结果 | `any[mv]` | 像素或标定单位长度（失效时按 `Failed_Measurement`） |
| `Segment_Orientation` | 基本结果 | `any[mv]` | 与水平线夹角（°） |
| `Segment_Contour` | 其他结果 | `xld` | 实际提取的线轮廓 |
| `Tool_State` / `Processing_Time` | 宿主注入 | `tool_state` / `profiling` | 状态与耗时 |

---

## 3. `[机制级推断]` 与 `[未知项]`

- `[机制级推断]` 结合 `LinesGaussParameters` 过程签名，本工具与 [Measure_Longest_Edge_Segment](../测量最长边缘段/Measure_Longest_Edge_Segment.md) 的本质区别在于：**前者检测有宽度的“亮线/暗线”（`lines_gauss` 脊线/谷线检测），后者检测单侧明暗阶跃“边缘”（类似 `edges_sub_pix`）**；两者随后均做轮廓分割/直线拟合取最长段，并输出供综合测量工具消费的 `Segment` ROI。
- `[未知项]` `<xb>` 加密体内的 `LinesGaussParameters` 精确换算公式（如 Steger 经典 `Sigma = w / sqrt(3)` 是否被采用及 `ContrastLow/High` 比例）、以及 `0 / 37` 示例缺失导致的实机 `ToolBoard` 布局与 `Tool_State` 错误码待后续补测。
