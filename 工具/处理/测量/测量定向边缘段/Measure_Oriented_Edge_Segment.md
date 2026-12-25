# Measure_Oriented_Edge_Segment（测量定向边缘段）深度解析

> **工具类别**：处理 / 测量（Measuring）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Measure_Oriented_Edge_Segment.mvtool`（`21,728` B，`5` 个过程，**全部 `5` 个 `<xb>` 加密**）  
> **示例覆盖**：**`2 / 37`** 个 `.mvapp` 示例（`measure_distance_between_corners.mvapp`、`check_saw_angles.mvapp`）  
> **对照工具**：[Measure_Longest_Edge_Segment](../测量最长边缘段/Measure_Longest_Edge_Segment.md)｜ [Measure_Parallel_Edges](../测量平行边/Measure_Parallel_Edges.md)｜ [几何元素间距离与角度综合测量专题解析](../../综合测量/几何元素间距离与角度综合测量专题解析.md)

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Measure_Oriented_Edge_Segment.mvtool`（剥离 `<xb>`，`halcon_version="26.05.0.1"`） | **`5` 个 `public` 过程**（**`0` 个 `local` 过程**，无 `_Learn` / `_UpdateParams`；支持 `easyTouch` 与 `easyTouch+`） |
| **REA 归档清查** | `measure_distance_between_corners.mvapp`（`ev_6987565228b8795e746db78c67b2704a8d8b90477e0d1259fe75dee3b0f8f64b`，summary `ev_ce96d47f2c755150d2b64ffa5dc8b583560049ae8426f550cdec059038396797`，`9→9`）<br>`check_saw_angles.mvapp`（`ev_cc133a13ecdf67de93eff434feda13298b1f1dd110162ca31deafe0d137943c6`，summary `ev_b11b247b4cdd151e71b49be4d518656828f7ee135f25a93127e1289f0faa73b0`，`7→7`） | 本工具**无专属子目录**与 `serialized_item_*`；所有参数均固化在 `merlic_program.xml` 明文内 |
| **实机 UIA / 截图** | `measure_distance_between_corners.mvapp` Tool `#106`（`p4_3_cor_s1.png` / `p4_3_cor_s1_uia.json`） | `214` UIA 节点；实测 `边缘对比度=119.45926`、`边缘宽度=3.7906977`、`边缘变换=暗到亮`、`最小边缘完整性=0.308`；输出 `段长度=[567.1074; 43...]`、`段方向=[81.727623; 1...]`、`边缘完整性=[0.56; 1.0]`、`工具状态=[0; 确定]`、`1.98 毫秒`（XML 存档 `7.2 ms`） |
| **官方中文手册** | `Tool_reference\Processing\Measuring\measure_oriented_edge_segment.html` | 明确 `ROI` 方向与 `Edge_Transition` 耦合语义及 `Minimum_Edge_Completeness` 判定定义 |

---

## 1. 过程全景（`5` 个 `public` 过程） `[观测事实]`

| 过程名 | 访问级别 | 参数签名（`io`/`oo`/`ic`/`oc`） | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Measure_Oriented_Edge_Segment` | public | `io:Image:image(byte)`; `oo:Used_Edges:xld[mv]`; `ic:ToolHandle, ROI[mv], Calibration_Data, Alignment_Data, Edge_Contrast=10, Edge_Width=2.0, Edge_Transition='light_to_dark', Minimum_Edge_Completeness=0.4, Failed_Measurement='ignore'{ignore,-1,*}`; `oc:Segment[mv], Segment_Length[mv], Segment_Orientation[mv], Edge_Completeness[mv]` | 主执行过程：沿 ROI 定向方向搜索满足极性与完整性阈值的直线边缘段（**无 `Processing_Region` 输入**） |
| `Measure_Oriented_Edge_Segment_Init` | public | `ic:ToolHandle` | 运行期句柄初始化 |
| `Measure_Oriented_Edge_Segment_Info` | public | `oc:Version, Configuration, Training` | 元信息与 UI 折叠声明 |
| `Measure_Oriented_Edge_Segment_MouseClicked` | public | `io:Image`; `ic:ToolHandle, MouseCoordinateX, MouseCoordinateY, MouseButton, ROI[mv], Edge_Contrast, Edge_Width, Edge_Transition, Alignment_Data`; `oc:ROI_Out[mv], Edge_Contrast_Out, Edge_Width_Out, Edge_Transition_Out` | `easyTouch` / `easyTouch+` 点击确认并自动对齐 ROI 方向与极性 |
| `Measure_Oriented_Edge_Segment_MouseMoved` | public | `io:Image`; `oo:TempEdgeSegment_Out:xld, TempROI_Out:xld`; `ic:ToolHandle, MouseCoordinateX, MouseCoordinateY, MouseButton, Alignment_Data` | 悬停预览候选定向边缘段与矩形 ROI |

> **与兄弟工具的结构差异 `[观测事实]`**：本工具是测量族中最精简的 `5` 过程实现——没有独立 `_Learn` / `_DoSegmentation` / `_UpdateParams` 拆分，也没有 `Processing_Region` 端口（仅靠矩形 `ROI` 控制搜索域与方向）。

---

## 2. 参数、结果与极性语义契约 `[观测事实]`

- **输入参数**：
  - 基本：`Image`（`byte`，彩图仅取红通道）、`Edge_Contrast`（默认 `10`）、`Edge_Width`（默认 `2.0`）、`Edge_Transition`（默认 `'light_to_dark'`，枚举 `dark_to_light` / `light_to_dark` / `any`）。
    - **`easyTouch` 模式**：选中边缘后自动决定 `Edge_Transition` 并旋转 `ROI` 与之对齐；
    - **手动/连线 `ROI` 模式**：`Edge_Transition` 作为搜索过滤条件沿当前 `ROI` 箭头方向过滤，不再反向调整。
  - 其他：`ROI`（`roi[mv]`，支持多 ROI 批量测量）、`Calibration_Data`、`Alignment_Data`、`Minimum_Edge_Completeness`（默认 `0.4`，范围 `[0, 1]`，指示 ROI 内检测轮廓点支撑该定向边缘段的最低占比；低于阈值则丢弃，轮廓和段均不返回）、`Failed_Measurement`（默认 `'ignore'`，枚举 `{ignore, -1, *}`）。
- **输出结果**：`Segment`（`roi[mv]`，段 ROI）、`Segment_Length`（`any[mv]`，像素或标定单位）、`Segment_Orientation`（`any[mv]`，相对过段中点水平轴角度，逆时针为正、顺时针为负）、`Edge_Completeness`（`any[mv]`，`[0, 1]`）、`Used_Edges`（`xld[mv]`，附加结果，实际参与拟合的棱边轮廓）、`Tool_State`、`Processing_Time`。

---

## 3. 2 份 `.mvapp` 示例与实机核验 `[观测事实]`

| 示例工程（Tool ID / 名称） | `Edge_Contrast` / `Width` | `Edge_Transition` | `Min_Completeness` | 实测 `Segment_Length` | `Segment_Orientation` | `Edge_Completeness` | 耗时（XML / 实机） |
| :--- | :---: | :---: | :---: | :--- | :--- | :---: | :---: |
| `measure_distance_between_corners.mvapp`（`#106` `Prepare Intersection Point Calculation 1`） | `119.459` / `3.791` | `dark_to_light` | `0.308` | `[567.107, 431.115]` | `[81.728°, 1.229°]` | `[0.56, 1]` | `7.2 ms` / **`1.98 ms`** |
| `measure_distance_between_corners.mvapp`（`#107` `Prepare Intersection Point Calculation 2`） | `118.166` / `3.537` | `dark_to_light` | `0.4` | `[229.034, 318.927]` | `[-179.147°, -154.577°]` | `[1, 1]` | `8.526 ms` / — |
| `check_saw_angles.mvapp`（`#55` `Left`） | `67.359` / `2.923` | `dark_to_light` | `0.4` | `[34.659, 33.941, 33.251]` | `[135.335°, 135.135°, 134.183°]` | `[1, 1, 1]` | `5.257 ms` / — |
| `check_saw_angles.mvapp`（`#56` `Right`） | `66.368` / `2.650` | `dark_to_light` | `0.4` | `[30.419, 31.114, 32.530]` | `[-133.421°, -133.710°, -134.410°]` | `[1, 1, 1]` | `7.325 ms` / — |

- **多 ROI 批量对齐典范**：`check_saw_angles.mvapp` 在单工具实例 `#55`/`#56` 中一次测量 `3` 个锯齿左/右刃边（`Segment_Length` 长度均为 `3`），直接串联至 `Measure_Segment_To_Segment` `#57` 一次性输出 `3` 组锯齿夹角（`[88.756°, 88.845°, 88.594°]`）再经统计节点求均值/极值。
- **实机画面核验**：`p4_3_cor_s1.png` 显示 `#106` 内部同时包含两个紫色矩形 `ROI`（右竖边与下横边），一次输出两段结果并直接连至 `#108` 的 `段 1`（`Segment_Orientation` 显示为 `[81.727623; 1...]`）。

---

## 4. `[机制级推断]` 与 `[未知项]`

- `[机制级推断]` 由于手册指出 `"用于确定最小边缘完整性的轮廓可在 ROI 内的任何位置检测到"`，推断内部按 `edges_sub_pix` 提取轮廓后，将其在 ROI 方向投影或按点集覆盖长度与主拟合线段长度之比计算 `Edge_Completeness`。
- `[未知项]` `<xb>` 加密体未解密，因此“ROI 矩形多段同时存在时的排序与唯一性筛选策略”及 `Edge_Transition='any'` 时的内部打分优先级未直接观测。
