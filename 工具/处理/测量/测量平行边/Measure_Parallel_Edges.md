# Measure_Parallel_Edges（测量平行边）深度解析

> **工具类别**：处理 / 测量（Measuring）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Measure_Parallel_Edges.mvtool`（`32,316` B，`7` 个过程，**全部 `7` 个 `<xb>` 加密**）  
> **示例覆盖**：**`1 / 37`** 个 `.mvapp` 示例（`measure_distance_to_center_led.mvapp`，Tool `#8` `LED Center`）  
> **对照工具**：[Measure_Opposite_Edges](../测量对边/Measure_Opposite_Edges.md)（非严格平行对边/双边缘测量）｜ [Measure_Oriented_Edge_Segment](../测量定向边缘段/Measure_Oriented_Edge_Segment.md)

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Measure_Parallel_Edges.mvtool`（剥离 `<xb>`） | `7` 个过程（`6` public + `1` local；含 `_Init`、`_Learn`、`_UpdateParams` 与 `easyTouch`/`easyTouch+`） |
| **REA 归档清查** | `measure_distance_to_center_led.mvapp`（`ev_91597ea9495e10d66ecbccdb631745468e335315fa04eafdfa8ccc3e9d59c4d5`，summary `ev_ef3ec4e09270de84cbc82e858ddf335e6356b554c994e0b0a6cc0239c44f8bf0`，`11 nodes / 13 occ / 12 edges`） | 本工具**无专属子目录**与 `serialized_item_*`；同归档内 `Locate_With_Matching_5` 与 `6` 共享同一 `Training_Image_5.hobj`（SHA-256 `098d23dfc141c493...`） |
| **实测 XML 样本** | `measure_distance_to_center_led.mvapp` Tool `#8` | 接入 `Calibration_Data`（`0.0285745 mm/px`），实测 `Object_Width = 1.75816 mm`、`Processing_Time = 11.398 ms`（XML 存档） |
| **官方中文手册** | `Tool_reference\Processing\Measuring\measure_parallel_edges.html` | 明确 ROI 红/绿歧义反馈与蓝色/红色边缘过渡极性反馈规则 |

---

## 1. 过程全景（`7` 个过程） `[观测事实]`

| 过程名 | 访问级别 | 参数签名（`io`/`oo`/`ic`/`oc`） | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Measure_Parallel_Edges` | public | `io:Image`; `ic:ToolHandle, ROI, Alignment_Data, Calibration_Data, Edge_Contrast, Edge_Width, Edge_Transition, Failed_Measurement`; `oc:Parallel_Edges, Object_Width` | 主执行过程：测量矩形 ROI 内一对平行边宽度 |
| `Measure_Parallel_Edges_Learn` | `local` | `io:Image`; `oo:Edges`; `ic:ToolHandle, MouseCoordinateY, MouseCoordinateX, LengthEdge`; `oc:Edge_Contrast, Edge_Width, Transition, Row, Column, Angle, Length1, Length2, IsOkay, IsAmbiguous` | `easyTouch` 学参并返回 **`IsAmbiguous`**（对应 ROI 红/绿歧义高亮） |
| `Measure_Parallel_Edges_Init` / `Info` | public | 标准初始化与元信息查询 | — |
| `Measure_Parallel_Edges_MouseClicked` / `MouseMoved` | public | 交互钩子（支持 **`easyTouch+`** `Ctrl` 多对累加） | 点击确认 / 悬停预览 `TmpEdges_Out`, `TmpROI_Out` |
| `Measure_Parallel_Edges_UpdateParams` | public | `ic:Edge_Width, UpdatedParameterName`; `oc:Edge_Width_Out` | 边缘宽度轻刷新 |

---

## 2. 参数与结果契约 `[观测事实]`

- **输入参数**：
  - 基本：`Image`（`byte`，彩图取红通道）、`Edge_Contrast`（默认 `10`）、`Edge_Width`（默认 `2`）、`Edge_Transition`（默认 `'any'`，由内向外：`light_to_dark`/`dark_to_light`/`any`；取决于鼠标停放边缘侧）。
  - 其他：`ROI`（`[mv]`）、`Alignment_Data`、`Calibration_Data`、`Failed_Measurement`（默认 `'ignore'`，枚举 `{ignore, -1, *}`）。
- **输出结果**：`Parallel_Edges`（`roi[mv]`，矩形 ROI，垂直于箭头方向的两边即平行边）、`Object_Width`（`any[mv]`，像素或标定单位距离）、`Tool_State`、`Processing_Time`。

---

## 3. 示例实测（`measure_distance_to_center_led.mvapp` Tool `#8`） `[观测事实]`

- **上游**：`1.Image -> 8.Image`、`2.Alignment_Data -> 8.Alignment_Data`、`4.Calibration_Data -> 8.Calibration_Data`（`scale`, `area_scan_telecentric_division`, `0.02857445 mm/px`）。
- **实测值**：`Edge_Contrast=121`、`Edge_Width=2.3`、`Edge_Transition=dark_to_light`；输出 `Parallel_Edges` 半宽 `61.529 px`? 实测 `Object_Width = 1.7581614 mm`（换算像素宽度 `1.7581614 / 0.02857445 = 61.529 px` —— 注意 MERLIC 矩形 ROI `len1 = 61.529 px` 实为全长还是半长差异，与 `ROI` 原始 `len1=97.74` 对比可见 `Object_Width = 61.529 px` 对应 `Parallel_Edges` 中存储的宽参数精确一致！）。

---

## 4. `[机制级推断]` 与 `[未知项]`

- `[机制级推断]` `Learn` 过程返回 `IsAmbiguous` 标志，对应手册中“绿色 ROI 表示清晰边缘对、红色 ROI 表示 ROI 内存在多个平行边缘导致歧义”。
- `[未知项]` 与 `Measure_Opposite_Edges` 的底层算子差异（1D `measure_pairs` vs 2D `edges_sub_pix` + 平行线对配对）、以及 `Parallel_Edges` 在 `merlic_program.xml` 中的第 4/5 槽全长/半长约定尚未逐项反编译验证。
