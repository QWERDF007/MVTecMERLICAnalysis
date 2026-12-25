# `Count_With_Deep_Learning`（通过深度学习计数）

> **类别**：处理 → 计数（归属 `T6` 深度学习 AI² 批次）｜**文件**：`tools\Count_With_Deep_Learning.mvtool`（`38,589` B，`11` 过程 / `11` `<xb>`，`halcon=26.05.0.1`）  
> **QM 词条数**：`30`｜**示例命中**：`1 / 37`（`count_bottles_with_deep_learning.mvapp`）  
> **总览与底座**：[深度学习AI族工具总览与HDLMODEL模型体系专题解析.md](../../深度学习AI/深度学习AI族工具总览与HDLMODEL模型体系专题解析.md) ｜ [G4.2 推理底座](../../../../通用/GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md) ｜ [常规计数族专题](../计数族工具关联与阈值分割原理专题解析.md)

---

## 1. 过程接口清单（`.mvtool` 契约） `[观测事实]`

| 过程名 | 访问 | 输入 `io` / `ic` | 输出 `oo` / `oc` |
| :--- | :---: | :--- | :--- |
| `Count_With_Deep_Learning` | public | `io`: `Image:image(byte)`, `Processing_Region:region`<br>`ic`: `ToolHandle:tool_handle(integer)`, `ROI:roi[mv](integer\|real\|string)`, `Alignment_Data:hom_mat2d[mv](integer\|real)`, `Minimum_Score:real='0.5'(real)`, `Maximum_Overlap:real='50.0'(real)`, `Processing_Unit:processing_unit(string){auto}`, `Precision:model_precision='float32'(string){float32,float16}` | `oo`: `Object_Location:xld`, `Orientation_Arrow:xld`<br>`oc`: `Number:integer(integer)`, **`Score:real(real)`**, `X:coordinates.x(integer\|real)`, `Y:coordinates.y(integer\|real)`, `Used_Processing_Unit:processing_unit(string)`, `Precision_Data_Type:string(string)` |
| `Count_With_Deep_Learning_Info` | public | — | `oc`: `Version:string`, `Configuration:string`, `Training:string` |
| `Count_With_Deep_Learning_Init` | public | `ic`: `ToolHandle:tool_handle(integer)` | — |
| `Count_With_Deep_Learning_Load` | public | `ic`: `ToolHandle:tool_handle(integer)`, `SerializedItems` | — |
| `Count_With_Deep_Learning_Save` | public | `ic`: `ToolHandle:tool_handle(integer)` | `oc`: `SerializedItems` |
| **`Count_With_Deep_Learning_OptimizeModel`** | public | `ic`: `ToolHandle`, `Processing_Unit:processing_unit(string)`, `Precision:model_precision='float32'(string)`, **`DeepCountingModelHandle:deep_counting(integer)`** | `oc`: `DeepCountingModelHandleOptimized:deep_counting(integer)` |
| **`Count_With_Deep_Learning_Processing_Unit_Set`** | public | `ic`: `ToolHandle`, `Processing_Unit:processing_unit(string){auto}`, `DLModelHandle` | `oc`: `Processing_Unit_Out:processing_unit(string)`, `DLModelHandle_Out` |
| `Count_With_Deep_Learning_Train` | public | `ic`: `ToolHandle`, `Orientation_Tolerance:angle.deg='0.0'`, `Orientation_Tolerance_Step:angle.deg='5.0'`, `Scale_Tolerance:real='0.0'`, `Scale_Tolerance_Step:real='0.1'` | — |
| `Count_With_Deep_Learning_Train_RemoveData` | public | `ic`: `ToolHandle`, `DataIndex:integer(integer)` | — |
| `Count_With_Deep_Learning_Train_UpdateData` | public | `io`: `Training_Image:image(byte)`<br>`ic`: `ToolHandle`, `Training_ROI:roi[mv]`, `DataIndex:integer`, `Filter:string='include'(string){include,exclude}` | — |
| `Count_With_Deep_Learning_UpdateParams` | public | `ic`: `ToolHandle`, `UpdatedParameterName`, `Processing_Unit{auto}`, `Precision='float32'{float32,float16}` | `oc`: `Processing_Unit_Out`, `Precision_Out` |

> **契约特征与瑕疵 `[观测事实]`**：
> - `T6` 中唯一采用专用 **`deep_counting`** 语义句柄类型并显式暴露 **`_OptimizeModel`** 与 **`_Processing_Unit_Set`** 辅助过程的工具。
> - `T6` 中唯一支持 **`Alignment_Data` (`hom_mat2d`)** 与训练 **`include`/`exclude` 样本过滤**的工具；同时也是仅有的 2 个含 `_Save`/`_Load` 的 `T6` 工具之一（另一个为 `Detect_Anomalies`）。
> - 示例 XML 中输出端口 **`Score`** 标记为 **`semType="invalid"`**（与 `.mvtool` 声明的 `sem_type="real"` 不一致）。
> - `Used_Processing_Unit` 在本工具的 `.mvtool` 声明为 `sem_type="processing_unit"`，而其余 5 个 `T6` 工具均为 `sem_type="string"`。

---

## 2. REA 取证与 `HDLCOUNT` 双模型解析 `[观测事实]`

- **`count_bottles_with_deep_learning.mvapp`**（`13,274,102` B，SHA-256 `c91497940193f137cec3e623b341bc643562bd907e8381255a8d51a0fed97d13`）：REA `inspect_artifact` summary `ev_0e30e6054759f0a016ca969bd8490f66834bd9f3a7b9bf3b25dd6eab45c8f356`（parent `ev_4b6e199838d5ac68dd5fe37336594fb349d8a9a21597d37d0bc6280e604424f5`），`9→9` 唯一节点（`file=7, dir=2`，0 冲突）。
- **流**：`9:Acquire_Image_From_File` → `10:Count_With_Deep_Learning` → `11:Evaluate_Expression`（`10.Number -> 11.__param`）。
- **序列化双载荷（与 `HDLMODEL` 不同！）**：
  - `serialized_item_0`（`6,118,342` B，SHA `bf139c5677b7a5b9`）：外层 `hUXhX}\x13"` 封包后内层魔数为 **`HDLCOUNT`**；偏移 `0x4A` 大端 `float32` = `0x3F333333`（**`0.7`**，与 XML `Minimum_Score=0.7` 一致）。
  - `serialized_item_1`（`6,118,342` B，SHA `e97a839d9f0dfc89`）：同为 **`HDLCOUNT`**，大小逐字节相同但与 `serialized_item_0` 存在约 **`48.44%`** 字节差异；偏移 `0x4A` 大端 `float32` = `0x3ECCCCCD`（**`0.4`**）。
  - `Training_Image_5.hobj`（`1,756,184` B，SHA `e4938882bc484aeb`，`HOBJ` 魔数）。
- **XML 存档结果**：`Minimum_Score=0.7`、`Maximum_Overlap=50.0`、`Orientation_Tolerance=0`、`Scale_Tolerance=0`、`Number=24`、`Score=[0.92, 0.91, 0.9, ...]`、`Used_Processing_Unit=NVIDIA GeForce GTX 1080 Ti`、`77.623 ms`。

---

## 3. 实机 UIA / 截图核验 `[观测事实]`

- **样本**：`count_bottles_with_deep_learning.mvapp`（`p6_5_cdl_s1.png`，`200` UIA 节点）。
- **观察结果**：左侧训练区含 `处理` / `训练`（编号 `00`，`滤镜=包括`）与 `应用训练数据` 按钮；顶部参数 `最低分值=0.7`、右上训练参数 `方向容差=0`、`比例容差=0.0`；整箱 24 支绿盖啤酒瓶全部被绿圈检出；底栏 `数量=24`、`匹配度=[1.0; 0.92; 0.92; 0...`、`工具状态=[0; 确定]`；下游直连 `Check Numbe... (评估表达式)`；状态栏实测耗时 **`40.74 毫秒`**。

---

## 4. 诚实边界

- `[未知项]` 过程体为 `<xb>` 加密；`serialized_item_0` 与 `serialized_item_1` 分别对应的内部字段角色（如原始/优化模型或两套内部副本）因 `_Save`/`_Load` 加密未能静态确认；未实机执行训练模式或修改 `Orientation_Tolerance`/`Scale_Tolerance`。
