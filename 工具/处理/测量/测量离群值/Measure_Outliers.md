# Measure_Outliers（测量离群值）深度解析

> **工具类别**：处理 / 测量（Measuring）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Measure_Outliers.mvtool`（`43,448` B，`8` 个过程，**全部 `8` 个 `<xb>` 加密**）  
> **示例覆盖**：**`0 / 37`** 个随附 `.mvapp` 示例（无示例实测 XML 与实机截图）  
> **特色机制**：在阶段 4 全部 22 工具中**唯一含 `_MouseHelper` 过程**，其 `<interface>` 输出表直接暴露了内部旋转投影与极性判定的关键中间变量。

---

## 0. 证据基线与局限

| 证据层 | 来源 | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Measure_Outliers.mvtool`（剥离 `<xb>`） | `8` 个过程（`6` public + `2` local；无 `_Init`、无 `_UpdateParams`；支持单选 `easyTouch`） |
| **示例工程全量扫描** | `examples\` 全部 `37` 份 `.mvapp` | 命中 **`0 / 37`**（仅基于 `.mvtool` 契约与官方中文手册撰写） |
| **官方中文手册** | `Tool_reference\Processing\Measuring\measure_outliers.html` | 明确 `拟合段` vs `ROI` 两种距离参考与正负符号约定 |

---

## 1. 过程全景（`8` 个过程） `[观测事实]`

| 过程名 | 访问级别 | 核心参数签名线索 | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Measure_Outliers` | public | `io:Image`; `oo:Edge`; `ic:ToolHandle, ROI, Alignment_Data, Calibration_Data, Edge_Contrast, Edge_Width, Edge_Transition, Distance_Reference, Failed_Measurement`; `oc:Lower_Outlier, Upper_Outlier, Fitted_Segment, Lower_Outlier_Distance, Upper_Outlier_Distance, Average_Distance, Edge_Completeness` | 主执行过程：测量边缘相对拟合段或 ROI 基准边的正/负最大离群点 |
| `Measure_Outliers_DoSegmentation` | `local` | `io:Image`; `oo:EdgeSegments`; `ic:ToolHandle, Edge_Contrast, Edge_Width` | 无定向亚像素边缘提取 |
| **`Measure_Outliers_DoSegmentationDirected`** | public | `ic:Row, Column, Phi, Length1, Length2, Edge_Contrast, Edge_Width, Distance_Reference, Transition`; `oc:Min, Max, Mean, RowMinDist, ColMinDist, RowMaxDist, ColMaxDist, Straightness, RowBegin, ColBegin, RowEnd, ColEnd, Score, FullLength, IsOkay` | 定向 ROI 内边缘分割与离群极值统计 |
| `Measure_Outliers_LearnComplete` | public | `io:Image`; `oo:Edges`; `ic:Row, Column`; `oc:Edge_Contrast, Edge_Width, RowROI, ColumnROI, AngleROI, Length1ROI, Length2ROI, IsOkay` | 完整学参并生成推荐矩形 ROI |
| **`Measure_Outliers_MouseHelper`** | `local` | `io:Edges, Image`; `oo:EdgesRot1, ClippedContours, EdgesRot2, ObjectSelected, Contour`; `oc` 暴露 `HomMat2DRotate, DistanceMin, DistanceMax, GrayvalCont, GrayvalMouse, TransitionTmp, Angle, IsOkay` 等 36 个局部变量 | 旋转对齐、裁剪轮廓、采样鼠标侧与轮廓灰度以推断边缘方向及 `Transition` |
| `Measure_Outliers_Info` / `MouseClicked` / `MouseMoved` | public | 标准信息查询与交互钩子（仅 `easyTouch`，无 `easyTouch+`） | 元信息与悬停/点击交互 |

---

## 2. 参数与结果契约 `[观测事实]`

### 2.1 输入参数

| 参数 | 分组 | `sem_type` / 默认值 / 枚举 | 语义说明 |
| :--- | :--- | :--- | :--- |
| `Image` | 基本参数 | `image` (`byte`) | 彩图仅取红通道 |
| `Edge_Contrast` / `Edge_Width` | 基本参数 | `grayval` `'10'` / `extent` `'2.0'` | 边缘对比度与宽度 |
| `Edge_Transition` | 基本参数 | `string` / `'light_to_dark'`（`light_to_dark` / `dark_to_light`） | 由外到内极性（依鼠标悬停侧灰度自动确定，无 `any`） |
| `ROI` / `Alignment_Data` / `Calibration_Data` | 其他参数 | `roi[mv]` / `hom_mat2d[mv]` / `calib_data` | 搜索区域、对齐与标定 |
| **`Distance_Reference`** | 其他参数 | `string` / `'fitted_segment'`（`fitted_segment` / `roi`） | **`fitted_segment`**：垂直于拟合段测带符号距离（下方负、上方正）；**`roi`**：沿 ROI 方向测距 ROI 参考边距离 |
| `Failed_Measurement` | 其他参数 | `string` / `'ignore'`（`{ignore, -1, *}`） | 测量失败时的输出占位符 |

### 2.2 输出结果

| 结果 | 分组 | `sem_type` | 语义说明 |
| :--- | :--- | :--- | :--- |
| `Edge` | 基本结果 | `xld` | 参与离群值统计的目标边缘轮廓 |
| `Lower_Outlier` / `Upper_Outlier` | 基本结果 | `roi[mv]`（点 ROI） | 最小/最大离群点十字标记 |
| `Lower_Outlier_Distance` / `Upper_Outlier_Distance` | 基本结果 | `any[mv]` | 带符号距离（像素或世界坐标；`ROI` 参考模式下为最近/最远） |
| `Fitted_Segment` | 其他结果 | `roi[mv]` | 拟合直线段 ROI |
| `Average_Distance` | 其他结果 | `any` | 边缘到参考线的平均绝对距离（恒正） |
| `Edge_Completeness` | 其他结果 | `any[mv]` | `0–1` 边缘完整性分数 |
| `Tool_State` / `Processing_Time` | 宿主注入 | `tool_state` / `profiling` | 状态与耗时 |

---

## 3. `[机制级推断]` 与 `[未知项]`

- `[机制级推断]` `Measure_Outliers_MouseHelper` 的 36 个导出变量直接勾勒出其交互流水线：先通过 `HomMat2DRotate` 将轮廓转至水平（`EdgesRot1`），裁剪至鼠标附近窗口（`ClippedContours`）并转回（`EdgesRot2`），计算鼠标到轮廓最小距离（`MinDist` / `IndexBest`），再对比 `GrayvalMouse` 与 `GrayvalCont` 判定 `TransitionTmp`。
- `[未知项]` 手册提及 `测量失败` 会影响 `直线度`，但本工具 `<interface>` 并无 `Straightness` 输出（仅在内部 `DoSegmentationDirected` 返回 `Straightness`，属手册残留描述）；因 `0 / 37` 示例覆盖，精确离群滤波算法与实机面板布局均待后续核验。
