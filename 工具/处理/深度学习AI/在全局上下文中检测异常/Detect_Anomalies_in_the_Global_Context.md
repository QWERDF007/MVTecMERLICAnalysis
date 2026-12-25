# `Detect_Anomalies_in_the_Global_Context`（在全局上下文中检测异常）

> **类别**：处理 → 深度学习 — AI｜**文件**：`tools\Detect_Anomalies_in_the_Global_Context.mvtool`（`29,680` B，`6` 过程 / `6` `<xb>`，`halcon=26.05.0.1`）  
> **QM 词条数**：`32`｜**示例命中**：`1 / 37`（`detect_anomalies_of_bottles_in_the_global_context.mvapp`）  
> **总览与底座**：[深度学习AI族工具总览与HDLMODEL模型体系专题解析.md](../深度学习AI族工具总览与HDLMODEL模型体系专题解析.md) ｜ [G4.2 推理底座](../../../../通用/GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md)

---

## 1. 过程接口清单（`.mvtool` 契约） `[观测事实]`

| 过程名 | 访问 | 输入 `io` / `ic` | 输出 `oo` / `oc` |
| :--- | :---: | :--- | :--- |
| `Detect_Anomalies_in_the_Global_Context` | public | `io`: `Image:image`<br>`ic`: `ToolHandle:tool_handle(integer)`, `ROI:roi[mv](integer\|real\|string)`, `Model_File:filename.model(string)`, `Use_Internal_Data_of_Model:string='all'(string){all,thresholds,regions,none}`, `Anomaly_Region_Threshold:real='0.5'(real)`, `Anomaly_Score_Threshold:real='0.5'(real)`, `Anomaly_Score_Tolerance:real='0'(real)`, `Minimum_Defect_Area:real='0'(real)`, `Show_Heatmap:condition='1'(integer)`, `Subnetwork:string='all'(string){all,local,global}`, `Processing_Unit:processing_unit(string){auto}`, `Precision:model_precision='float32'(string){float32,float16}` | `oo`: `Anomaly_Region:region`, `Used_Region:region`, `Heatmap:image`, `Displayed_Image:image`<br>`oc`: `Anomaly_Detected:condition(integer)`, `Anomaly_Score:real(real)`, `Used_Processing_Unit:string(string)`, `Precision_Data_Type:string(string)` |
| `Detect_Anomalies_in_the_Global_Context_Info` | public | — | `oc`: `Version:string`, `Configuration:string`, `Training:string` |
| `Detect_Anomalies_in_the_Global_Context_Init` | public | `ic`: `ToolHandle:tool_handle(integer)` | — |
| `Detect_Anomalies_in_the_Global_Context_Read_MetaData_From_Model` | public | `ic`: `DLModelHandle:handle(integer)` | `oc`: `Anomaly_Score_Threshold_Out:real(real)`, `Anomaly_Region_Threshold_Out:real(real)`, `Anomaly_Score_Tolerance_Out:real(real)`, `Minimum_Defect_Area_Out:real(real)` |
| `Detect_Anomalies_in_the_Global_Context_UpdateParams` | public | 同主过程（含 `UpdatedParameterName`） | `oc`: `Anomaly_Region_Threshold_Out`, `Anomaly_Score_Threshold_Out`, `Minimum_Defect_Area_Out`, `Anomaly_Score_Tolerance_Out`, `Processing_Unit_Out`, `Precision_Out` |
| **`select_k_top_results`** *(冗余)* | public | `ic`: `DLResult`, `Number_of_Detected_Classes` | `oc`: `Detected_Classes`, `Confidences` |

> **遗留过程观察 `[观测事实]`**：本工具 `.mvtool` 暴露了与 `Classify_Image` 完全同名的 `select_k_top_results` 公开过程（输入为分类语义的 `Number_of_Detected_Classes`），疑似由分类工具模板拷贝时未清理。

---

## 2. 双子网络与模型内部数据覆盖机制 `[观测事实]`

- **Local vs Global 子网络**：`Subnetwork` 枚举 `{all, local, global}`。`local` 子网络聚焦局部斑块（划痕、裂纹、污染等结构异常）；`global` 子网络捕获全局语境（数量错误、位置错放、贴错标签等逻辑异常）。仅启用单个子网络可降低耗时与显存占用，但可能改变检出内容。
- **`Use_Internal_Data_of_Model` 四态语义**：
  - `all`（默认）：同时采用模型内嵌阈值与区域（锁定 4 个阈值参数并忽略 MERLIC 手动绘制的 ROI）；
  - `thresholds`：仅采用模型阈值，允许 MERLIC ROI 生效；
  - `regions`：仅采用模型区域，允许手动覆盖阈值；
  - `none`：完全使用 MERLIC 端阈值与 ROI。
- **对应明文 `.hdpl` `[机制级推断]`**：`tools\.internal\dl\dl_anomaly_postprocessing.hdpl` 的 `get_dl_anomaly_postprocess_params_from_model` 与 `postprocess_dl_anomaly_results` 与 `Read_MetaData_From_Model`、`Anomaly_Score_Tolerance` / `Minimum_Defect_Area` 高度匹配。

---

## 3. REA 取证与 `Tool_State=99` 告警实证 `[观测事实]`

- **`detect_anomalies_of_bottles_in_the_global_context.mvapp`**（`171,005` B，SHA-256 `a2d6677644f7ae659a208eef22404705c0a79f81dd93029548ac551a7baf1dd1`）：REA `inspect_artifact` summary `ev_9d5114d1bd37d1afaad772abb7d4211eccb4841d8fe3da98aa35a13ad5b3795e`（parent `ev_f8f0219728c230507362c48e343a7eb8e15dc5cc19ee44156bd5e0fa99c773ea`），`5→5` 唯一节点（`file=4, dir=1`）。
- **模型**：`bottles_gc_anomaly_detector.hdl`（`25,233,574` B，`HDLMODEL` `00 02 00 08`）。
- **XML 内嵌参数**：`Use_Internal_Data_of_Model=all`、`Anomaly_Region_Threshold=0.23439227`、`Anomaly_Score_Threshold=0.51197684`、`Anomaly_Score_Tolerance=0`、`Minimum_Defect_Area=0`、`Subnetwork=all`、`Anomaly_Detected=1`、`Anomaly_Score=1.243409991264343`（`402.565 ms` on `Quadro P400`），同时存在手动圆 ROI（`circle, 275.23, 130.70, 89.49`）。
- **原文 `Tool_State=99` 警告**：
  > `Currently, the ROI inserted via MERLIC will be ignored because regions provided by the deep learning model are used. If you want to use the ROI inserted via MERLIC instead, change the parameter "Use Internal Data of Model" to "thresholds" or "none".`

---

## 4. 实机 UIA / 截图核验 `[观测事实]`

- **样本**：`detect_anomalies_of_bottles_in_the_global_context.mvapp`（`p6_2_gc_s1.png`，`201` UIA 节点）。
- **观察结果**：画面同时渲染了用户绘制的**蓝色圆 ROI**、模型内部区域形成的**矩形蓝色半透明遮罩**以及**果汁瓶缺失/缺陷处的橙红热力图**；参数栏 `使用模型的内部数据=全部`、`显示热图=1`；底栏实测 `有异常=1`、`异常匹配度=1.2434115`、**`工具状态=[99; 目前，通过...`**（现场复现了 `Tool_State=99` ROI 被忽略提示）；状态栏实测耗时 **`63.47 毫秒`**。

---

## 5. 诚实边界

- `[未知项]` 过程体为 `<xb>` 加密；未实机切换 `Subnetwork=local/global` 或 `Use_Internal_Data_of_Model=none/thresholds` 观察耗时与结果变化。
