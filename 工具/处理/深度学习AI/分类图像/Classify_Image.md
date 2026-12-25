# `Classify_Image`（分类图像）

> **类别**：处理 → 深度学习 — AI｜**文件**：`tools\Classify_Image.mvtool`（`20,453` B，`5` 过程 / `5` `<xb>`，`halcon=26.05.0.1`）  
> **QM 词条数**：`25`｜**示例命中**：`2 / 37`（`classify_pills.mvapp`、`classify_and_inspect_wood.mvapp`）  
> **总览与底座**：[深度学习AI族工具总览与HDLMODEL模型体系专题解析.md](../深度学习AI族工具总览与HDLMODEL模型体系专题解析.md) ｜ [G4.2 推理底座](../../../../通用/GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md)

---

## 1. 过程接口清单（`.mvtool` 契约） `[观测事实]`

| 过程名 | 访问 | 输入 `io` / `ic` | 输出 `oo` / `oc` |
| :--- | :---: | :--- | :--- |
| `Classify_Image` | public | `io`: `Image:image`<br>`ic`: `ToolHandle:tool_handle(integer)`, `Classifier_File:filename.model(string)`, `Show_Heatmap:condition='1'(integer)`, `Out_of_Distribution_Threshold:real='0.0'(real)`, `Processing_Unit:processing_unit(string){auto}`, `Precision:model_precision='float32'(string){float32,float16}`, `Number_of_Detected_Classes:number='1'(integer){0,1,2,3,4,5}` | `oo`: `Heatmap:image`, `Displayed_Image:image`<br>`oc`: `Detected_Classes:string(string)`, `Confidences:real(real)`, `Detected_Class_IDs:integer(integer)`, `All_Classes:string(string)`, `All_Class_IDs:integer(integer)`, `Training_Image_Width:number(integer)`, **`Training_Image_Heigth:number(integer)`**, `Used_Processing_Unit:string(string)`, `Precision_Data_Type:string(string)`, `Out_of_Distribution_Score:real(real)` |
| `Classify_Image_Info` | public | — | `oc`: `Version:string`, `Configuration:string`, `Training:string` |
| `Classify_Image_Init` | public | `ic`: `ToolHandle:tool_handle(integer)` | — |
| `Classify_Image_UpdateParams` | public | `ic`: `ToolHandle`, `UpdatedParameterName`, `Classifier_File`, `Out_of_Distribution_Threshold='0.0'`, `Processing_Unit{auto}`, `Precision='float32'{float32,float16}` | `oc`: `Processing_Unit_Out:processing_unit(string)`, `Precision_Out:model_precision(string)`, `Out_of_Distribution_Threshold_Out:real(real)` |
| `select_k_top_results` | public | `ic`: `DLResult`, `Number_of_Detected_Classes` | `oc`: `Detected_Classes`, `Confidences` |

> **契约缺陷 `[观测事实]`**：输出端口 **`Training_Image_Heigth`** 在 `.mvtool`、`.mvapp` XML 及 `tools_zh_CN.qm` 中均存在拼写错误（`Heigth` 而非 `Height`）。

---

## 2. 语义特性与手册要点 `[观测事实]`

- **模型与预处理限制**：要求 `.hdl` 分类器模型（`HDLMODEL` `00 02 00 03`）；若通过 HALCON 自训须满足 `NormalizationType="none"` 与 `DomainHandling="full_domain"`。
- **Top-K 控制**：`Number_of_Detected_Classes` 枚举 `{0,1,2,3,4,5}`（默认 `1`），仅裁剪输出元组长度，不影响推理耗时；`select_k_top_results` 辅助过程承接排序截断。
- **Out-of-Distribution（OOD）检测**：若加载在 HALCON 24.11+ 中扩展了 OOD 的分类器，`Out_of_Distribution_Threshold` 可在 `0.0–1.0` 间微调，超阈值时触发警告；普通分类器下该参数置灰、`Out_of_Distribution_Score` 为空。
- **热图互斥约束**：当 `Processing_Unit` 选为 AI² 加速器（`TensorRT(TM)` 或 `OpenVINO(TM)` 前缀）时，即使 `Show_Heatmap=1`，热图仍被禁用。

---

## 3. REA 取证与示例 XML 对照 `[观测事实]`

- **`classify_pills.mvapp`**（`217,926` B，SHA-256 `24a623dc8e1774b36d34d719b394856856f1861849e7607ef7471bfaa957a298`）：REA `inspect_artifact` summary `ev_dcc0fe665b20b538ff774db90055678bf732446b5992f084f2662231708960cd`（parent `ev_5b1492e6a9642e2f51ce7f1a4979d2069662b0ab51a0c17a667bca72252d5e35`），`5→5` 唯一节点（`file=4, dir=1`），无专属序列化目录。
  - 流：`72:Acquire_Image_From_File` → `73:Classify_Image` (`Classify Pill`) → `74:Evaluate_Expression`。
  - 模型：`pill_classifier.hdl`（`3,022,529` B，9 类 `ginseng/magnesium/mint × {contamination, crack, good}`，`196×196`）；`Show_Heatmap=0`、`Number_of_Detected_Classes=3`；XML 存档 `Detected_Classes=[ginseng-contamination, magnesium-contamination, ginseng-crack]`、`Used_Processing_Unit=Quadro P400`、`9.645 ms`。
- **`classify_and_inspect_wood.mvapp`**（`101,221,193` B，按计划跳过 REA 全包哈希遍历，仅流式解析 XML）：
  - 工具 `#67 Classify Wood` 与 `#66 Detect_Anomalies` 并联接收 `#65.Image`；模型 `wood_classifier.hdl`（`3,005,175` B，3 类 `Maple/Ash/Cherry Tree`，`48×48`）；`Detected_Classes=[Cherry Tree]`、`Confidences=[0.9980359673500061]`、`288.686 ms`。

---

## 4. 实机 UIA / 截图核验 `[观测事实]`

- **样本**：`classify_pills.mvapp`（`p6_1_cls_s1.png`，`198` UIA 节点）。
- **观察结果**：工具板显示 `Classify Pill (分类图像)`，模型路径展开为 `D:\wt\MVTec\MERLIC-26.10\examples\models\pill_classifier.hdl`，`显示热图=0`，`检测到的类数量=3`；底栏实测 `检测到的类=[ginseng-cont...`、`置信度=[1.0; 8.69317...`、`工具状态=[0; 确定]`；下游直连 `Extract Pill Na...`（评估表达式）；状态栏实测耗时 **`40.94 毫秒`**。

---

## 5. 诚实边界

- `[未知项]` `Classify_Image` 过程体为 `<xb>` 加密；未在本机实机测试带 OOD 扩展的分类器、`Show_Heatmap=1` 热图渲染或 `TensorRT(TM)`/`OpenVINO(TM)` 切换。
