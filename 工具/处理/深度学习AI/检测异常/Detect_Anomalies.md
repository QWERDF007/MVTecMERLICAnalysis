# `Detect_Anomalies`（检测异常）

> **类别**：处理 → 深度学习 — AI｜**文件**：`tools\Detect_Anomalies.mvtool`（`42,184` B，`11` 过程 / `11` `<xb>`，`halcon=26.05.0.1`）  
> **QM 词条数**：`37`｜**示例命中**：`2 / 37`（`classify_and_inspect_wood.mvapp`、`detect_anomalies_of_bottles.mvapp`）  
> **总览与底座**：[深度学习AI族工具总览与HDLMODEL模型体系专题解析.md](../深度学习AI族工具总览与HDLMODEL模型体系专题解析.md) ｜ [G4.2 推理底座](../../../../通用/GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md)

---

## 1. 过程接口清单（`.mvtool` 契约） `[观测事实]`

| 过程名 | 访问 | 输入 `io` / `ic` | 输出 `oo` / `oc` |
| :--- | :---: | :--- | :--- |
| `Detect_Anomalies` | public | `io`: `Image:image(byte)`, `Processing_Region:region`<br>`ic`: `ToolHandle:tool_handle(integer)`, `ROI:roi[mv](integer\|real\|string)`, `Show_Heatmap:condition='1'(integer)`, `Anomaly_Region_Threshold:real='0.5'(real)`, `Anomaly_Score_Threshold:real='0.5'(real)`, `Processing_Unit:processing_unit(string){auto}`, `Precision:model_precision='float32'(string){float32,float16}` | `oo`: `Anomaly_Region:region`, `Heatmap:image(byte)`, `Displayed_Image:image(byte)`<br>`oc`: `Anomaly_Detected:condition(integer)`, `Anomaly_Score:real(real)`, `Used_Processing_Unit:string(string)`, `Precision_Data_Type:string(string)` |
| `Detect_Anomalies_ComputeThresholds` | public | `ic`: `DLModelHandle:dl_model(integer)`, `DLSamples:dict(integer)` | `oc`: `AnomalyRegionThreshold:real(real)`, `AnomalyScoreThreshold:real(real)` |
| `Detect_Anomalies_DrawHeatmap` | public | `io`: `Anomaly_Image:image(byte)` | `oo`: `Heatmap:image(byte)` |
| `Detect_Anomalies_Info` | public | — | `oc`: `Version:string`, `Configuration:string`, `Training:string` |
| `Detect_Anomalies_Init` | public | `ic`: `ToolHandle:tool_handle(integer)` | — |
| `Detect_Anomalies_Load` | public | `ic`: `ToolHandle:tool_handle(integer)`, `SerializedItems` | — |
| `Detect_Anomalies_Save` | public | `ic`: `ToolHandle:tool_handle(integer)` | `oc`: `SerializedItems` |
| `Detect_Anomalies_Train` | public | `ic`: `ToolHandle`, `Training_Image_Width:integer='480'`, `Training_Image_Height:integer='480'`, `Percentage_of_Pixels:real='0.25'`, `Model_Size:string='medium'{medium,large}`, `Image_Complexity:integer='15'`, `Maximum_Number_of_Epochs:integer='15'`, `Training_Error_Threshold:real='0.001'`, `Regularization_Noise:real='0.0'` | `oc`: `Training_Error:real(real)`, `Anomaly_Region_Threshold_Out:real(real)`, `Anomaly_Score_Threshold_Out:real(real)` |
| `Detect_Anomalies_Train_RemoveData` | public | `ic`: `ToolHandle:tool_handle(integer)`, `DataIndex:integer(integer)` | — |
| `Detect_Anomalies_Train_UpdateData` | public | `io`: `Training_Image:image(byte)`<br>`ic`: `ToolHandle`, `DataIndex:integer`, `Sample_Type:string='good'{good,bad}` | — |
| `Detect_Anomalies_UpdateParams` | public | `io`: `Image:image(byte)`, `Processing_Region:region`<br>`ic`: 同主过程（含 `UpdatedParameterName:string`） | `oc`: `Processing_Unit_Out:processing_unit(string)`, `Precision_Out:model_precision(string)` |

> **关键设计特点 `[观测事实]`**：
> - `T6` 中仅有的 `2` 个**内置训练 + `_Save`/`_Load`** 工具之一（另一个为 `Count_With_Deep_Learning`）；预训练底座来自 `dl\initial_dl_anomaly_medium.hdl`（`96,372,433` B）与 `dl\initial_dl_anomaly_large.hdl`（`173,515,970` B）。
> - `Training_Image_Width`/`Height` 须为 **`32` 的倍数**；支持仅用 `good` 样本完成训练，`bad` 样本可选用于改善阈值与模型表现。
> - `ComputeThresholds` 与 `DrawHeatmap` 单独暴露为公开过程，对应 `tools\.internal\dl\dl_evaluation.hdpl::compute_dl_anomaly_thresholds` 等明文过程（`[机制级推断]`）。

---

## 2. 双 ~100 MB 示例流式取证与序列化载荷解码 `[观测事实]`

按批准计划，对两份 ~100 MB 超大 `.mvapp` **跳过 REA 全包哈希遍历**，改用流式读取 XML 与 `serialized_item_*` 头部/SHA-256：

| 示例 `.mvapp`（体积） | 专属训练图 `.hobj` | `serialized_item_0`（`HDLMODEL`） | `serialized_item_1`（`HTUP` BE `f64`） | 关键 XML 参数与结果 |
| :--- | :---: | :--- | :--- | :--- |
| `classify_and_inspect_wood.mvapp`（`101,221,193` B） | `33` 张 `Training_Image_*.hobj`（`840,935` B/张） | `96,875,466` B（sha `753aa6cda40dcc2a`）；内层 `HDLMODEL` 头 **`00 02 00 01 00 02 00 06 / 00 02 00 05 00 05 00 00`** | `38` B（sha `39e76a59a10c2b59`）<br>**`0.00215440065372869`** == `Training_Error` | `224×224`, `pct=0.5`, `medium`, `Anomaly_Detected=1`, `Score=0.1893`, `359.64 ms` on `Quadro P400` |
| `detect_anomalies_of_bottles.mvapp`（`109,460,602` B） | `26` 张 `.hobj`（`~3.0 MB`/张） | `96,875,466` B（sha `0a78ccc1860b5aaa`，与木纹版**字节数完全相同、SHA 不同**） | `38` B（sha `998b7aaf4682bf46`）<br>**`0.000837494976109101`** == `Training_Error` | `320×320`, `pct=0.5`, `medium`, `Anomaly_Detected=1`, `Score=0.3089`, `350.14 ms` on `Quadro P400` |

> **关键实证**：与磁盘预置 `dl\initial_dl_anomaly_medium.hdl`（`96,372,433` B，容器头 `00 05 / 00 01 00 05`）相比，训练保存的 `serialized_item_0` 内层载荷为 **`96,875,450` B**（升级至 `00 06 / 00 02 00 05`，恰好固定多出 **`503,017` B**）；`serialized_item_1` 实证存储训练误差 `Training_Error`（`HTUP` 单元素大端 `float64`）。

---

## 3. 实机 UIA / 截图核验与中文词条错译 `[观测事实]`

- **样本**：`detect_anomalies_of_bottles.mvapp`（`p6_6_da_s3.png`，`82:Acquire_Image_From_File` → `83:Determine_Alignment_With_Matching` `67.96 ms` → `84:Align_Image` `1.71 ms` → `85:Detect_Anomalies` `247` UIA 节点 / **`78.33 ms`**）。
- **视觉与运行结果**：左侧 `训练` 列表可见编号 `24..21` 的 `样本类型 差` 缩略图与 `应用训练数据` 按钮；顶部 `显示热图=1`、`异常区域阈值=0.15458057`、`异常匹配度阈值=0.15549161`，右上 `图像宽度=320`、`图像高度=320`、`图像分数=0.5`；对齐后的瓶底图像上叠加蓝青色异常热力图；底栏实测 `有异常=1`、`异常匹配度=0.313...`、`工具状态=[0; 确...`；右侧训练结果 `训练错误=0.000837`、`0.154580`、`0.155491`。
- **中文 UI 错译 / 错别字（实机 UIA `QLabel` 实测）**：
  - `异常区域阙值` / `异常匹配度阙值`（将**阈**误写为**阙**）；
  - `Percentage_of_Pixels` 在 UI 译作 `图像分数`（手册写作 `像素百分比`）；
  - `Anomaly_Region_Threshold_Out` 译作 **`异常区域阙值偏差`**；
  - `Anomaly_Score_Threshold_Out` 译作 **`异常匹配度阙值异常`**。

---

## 4. 诚实边界

- `[未知项]` 过程体为 `<xb>` 加密；未在本机实机执行重新训练流程或 `large` 底座模型推理；两份 ~100 MB `.mvapp` 按计划未做 REA 全包哈希清单。
