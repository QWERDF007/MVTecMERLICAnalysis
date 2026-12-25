# Evaluate_Regions（评估区域）深度解析

> **工具类别**：评估（Evaluation）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Evaluate_Regions.mvtool`（`49,314` B，`11` 个过程，**全部 `11` 个 `<xb>` 加密**）  
> **示例覆盖**：**`5 / 37`** 个 `.mvapp` 示例（`check_correct_filling_in_3d_height_images.mvapp`、`classify_and_inspect_wood.mvapp`［`101.2 MB`，未做 REA 解压］、`count_defect_clusters.mvapp`、`segment_pill_defects.mvapp`、`segment_pills_by_shape.mvapp`）  
> **兄弟工具**：[Evaluate_Contours](../评估轮廓/Evaluate_Contours.md)（13 过程，同源 `CalcFeatures`/`GenMinMax`/`GetFeatureInfo`/`Judge*`/`Select*` 架构）

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Evaluate_Regions.mvtool`（剥离 `<xb>`） | `11` 个过程（`6` public + `5` local；支持 `easyTouch` 与 `easyTouch+`） |
| **REA 归档清查** | `count_defect_clusters.mvapp`（`ev_c23df612...`，`5→5`）<br>`check_correct_filling_in_3d_height_images.mvapp`（`ev_477b9d36aac1de5ce45a724433aeb074d02c6497bd9f8adccc409594c2dd294e`，summary `ev_7d18d5aa3e40968cf62751eb03b05a240c062ebddbce2e9a0d6434b6b8aba041`，`14→14`）<br>`segment_pill_defects.mvapp`（`ev_b4d98d4de897cce51943c7d2493851a3348aeb752de9a516f7c3c04d8241497d`，summary `ev_fc8967403f26b0344cfc176ed815db32a7103d385034de57c578d0a1e400a8db`，`5→5`） | 本工具**无专属子目录**与 `serialized_item_*` |
| **实机 UIA / 截图** | `count_defect_clusters.mvapp` Tool `#81`（`p4_1_evr_s4.png` / `p4_1_evr_s4_uia.json`）<br>`check_correct_filling_in_3d_height_images.mvapp` Tool `#38`（`p4_6_cbl_s2.png` / `p4_6_cbl_s2_uia.json`） | `#81`：`206` 节点，`area`、`[1368.2107..50182.14]`、`[21892.0; 27870.0]`、`所有=1`、`0.62 ms`<br>`#38`：`202` 节点，直连 `34.Leveled_Image`（**`real` 浮点 3D 高度图**），`灰度值中值`、`[0.063..0.074]`、`[0.077342398...`、`所有=0`、`0.47 ms`（中饼绿、左右饼红） |

---

## 1. 过程全景（`11` 个过程） `[观测事实]`

| 过程名 | 访问级别 | 参数签名线索 | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Evaluate_Regions` | public | `io:Image, Regions[mv]`; `oo:Accepted_Regions[mv], Rejected_Regions[mv]`; `ic:ToolHandle, Feature_Name='area', Minimum_Feature_Value=150, Maximum_Feature_Value=100000, Feature_Value_Tolerance=20`; `oc:Feature_Values[mv], All_Regions_Accepted, Number_Of_Accepted_Regions, Number_Of_Rejected_Regions` | 主执行过程：逐区域计算特征并按 `[Min, Max]` 划分接受/拒绝集合 |
| `Evaluate_Regions_CalcFeatures` | `local` | `io:Regions, Image`; `ic:FeatureNameInternal`; `oc:FeatureValue` | 分发至 HALCON 几何/灰度特征算子 |
| `Evaluate_Regions_GenMinMax` | `local` | `ic:Feature_Name, Value, Feature_Value_Tolerance`; `oc:MinimumFeatureValue, MaximumFeatureValue` | 依 `FeatureToleranceMode`（忽略/百分比/绝对值）生成范围 |
| `Evaluate_Regions_GetFeatureInfo` | `local` | `ic:Feature_Name`; `oc:FeatureNameInternal, ValidMinMax, FeatureToleranceMode` | 查询内部特征名、有效值域与容差模式 |
| `Evaluate_Regions_JudgeRegions` | `local` | `io:Regions`; `oo:Accepted_Regions, Rejected_Regions`; `ic:Feature_Values, Feature_Name, Minimum_Feature_Value, Maximum_Feature_Value`; `oc:Number_Of_Accepted_Regions, Number_Of_Rejected_Regions` | 执行判定（含 `orientation` 模 `180°` 等价与 `index` 可用性语义） |
| `Evaluate_Regions_SelectRegion` | `local` | `io:Regions`; `oo:SelectedRegions`; `ic:Row, Column`; `oc:Index` | 鼠标命中点选择区域 |
| `Evaluate_Regions_Init` / `Info` / `UpdateParams` | public | `Init` 输出默认 `150/100000`；`UpdateParams` 校验范围与 `Feature_Name` 切换 | 生命周期与轻刷新 |
| `Evaluate_Regions_MouseClicked` / `MouseMoved` | public | `MouseCoordinateX/Y[mv]`（支持 `Ctrl` 多选累加） | `easyTouch` / `easyTouch+` 预览（蓝/绿/红）与确认 |

---

## 2. `31` 种评估特征与容差模式矩阵 `[观测事实]`

据 `Evaluation\evaluate_regions.html`，全部 `31` 种 `Feature_Name` 按 `FeatureToleranceMode` 精确分为 `3` 类：

| 容差模式 | 包含特征（共 `31` 种） | 取值范围要点 |
| :--- | :--- | :--- |
| **无容差（`2`）** | `quantity`（数量）、`index`（0 基索引） | `0..10,000,000`（`index` 时 `All_Regions_Accepted` 指示请求索引是否全存在） |
| **百分比容差（`17`）** | `area`（面积）、长短轴比值、圆度（`0..1`）、凸度（`0..1`）、紧密度（`≥1`）、矩形度（`0..1`）、`width`/`height`、内接矩形宽高、内切圆/外接圆半径、孔面积、最大直径、长轴/短轴长度 | 手册示：选 `width` 且容差 `10` → 上下浮动 `10%` |
| **绝对值容差（`12`）** | `x_center`/`y_center`、外接矩形起终点（`X/Y` 起点/终点，4 项）、**`orientation`（方向）**、孔数量、5 项灰度特征（最小/最大/平均/中值/偏差） | **`orientation`**：输出 `Feature_Values` 为 `−90°..90°`，但判定按**模 `180°`** 等价处理（如 `[60°,120°]` 同时接受 `−90°..−60°`）；灰度特征值域随图像像素类型自动适配 |

> **关键输入契约**：`Feature_Value_Tolerance` 范围 `0..100`（默认 `20`），**仅在 `easyTouch` 学参时生效**，手动改写 `Min`/`Max` 时不起作用（界面置灰）。彩图输入仅取第 1 通道（红通道）计算灰度类特征。

---

## 3. 4 份实测示例横向对照（不含 `101.2 MB` 木材分类示例） `[观测事实]`

| 示例工程（Tool ID / 自定义名） | `Feature_Name` | `[Min, Max]` | 实测 `Feature_Values` | 接受 / 拒绝 | `All_Accepted` | `Processing_Time` |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| `count_defect_clusters.mvapp`（`#81`） | `area` | `[1368.21, 50182.14]` | `[21892, 27870]` | `2 / 0` | `1` | `3.711 ms`（实机 `0.62 ms`） |
| `check_correct_filling_in_3d_height_images.mvapp`（`#38` `Determine height...`） | `median_gray_value` | `[0.063, 0.074]` | `[0.0773, 0.0654, 0.0897]`（浮点高度图！） | `1 / 2` | `0` | `3.946 ms` |
| `check_correct_filling_in_3d_height_images.mvapp`（`#39` `Get column...`） | `x_center` | `[150, 100000]` | `[108.5, 241.5, 370]` | `2 / 1` | `0` | `3.844 ms` |
| `segment_pill_defects.mvapp`（`#8` `Extract Defect Region`） | `index` | `[1, 2]` | `[0, 1, 2]` | `2 / 1` | **`1`** | `2.169 ms` |
| `segment_pills_by_shape.mvapp`（`#3` `Separate Pills by Circularity`） | `circularity` | `[0.41, 1]` | `[0.6168, 0.9181, ..., 0.3870, ...]` | `7 / 3` | `0` | `1.945 ms` |

> **两大惊人实测印证 `[观测事实]`**：
> 1. `check_correct_filling_in_3d_height_images.mvapp` `#38` 直接把 **`real` 浮点 3D 高度图**（`Leveled_Image`）连入 `Evaluate_Regions.Image` 计算 `median_gray_value`（输出 `[0.0773, 0.0654, 0.0897]`），证实运行时实际支持非 `byte` 图像像素类型（与 `.mvtool` `<docu>` 仅列 `byte` 形成对照！）。
> 2. `segment_pill_defects.mvapp` `#8` 实证 `Feature_Name=index` 时即使有 `1` 个拒绝区域（索引 `0`），**`All_Regions_Accepted` 仍返回 `1`**——精确证实手册“指示请求索引 `[1,2]` 是否全部可用”的特殊语义！

---

## 4. `[未知项]`

1. `<xb>` 加密体内部对 `Feature_Value_Tolerance` 在百分比/绝对值模式下是否截断到物理边界（如圆度 `>1`、灰度 `>255`），以及 `classify_and_inspect_wood.mvapp`（`101.2 MB`）中的 `Evaluate_Regions` 实测特征参数，未在本阶段核验。
