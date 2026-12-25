# `Find_Objects`（查找对象）

> **类别**：处理 → 深度学习 — AI｜**文件**：`tools\Find_Objects.mvtool`（`22,545` B，`4` 过程 / `4` `<xb>`，`halcon=26.05.0.1`）  
> **QM 词条数**：`29`｜**示例命中**：`2 / 37`（`find_and_count_screw_types.mvapp`、`segment_pills_by_shape.mvapp`）  
> **总览与底座**：[深度学习AI族工具总览与HDLMODEL模型体系专题解析.md](../深度学习AI族工具总览与HDLMODEL模型体系专题解析.md) ｜ [G4.2 推理底座](../../../../通用/GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md)

---

## 1. 过程接口清单（`.mvtool` 契约） `[观测事实]`

`Find_Objects` 是 `T6` 中过程骨架最精简的工具，仅有 `4` 个公开过程（无 `_Mouse*`、无 `_Train*`、无 `_Finalize`）：

| 过程名 | 访问 | 输入 `io` / `ic` | 输出 `oo` / `oc` |
| :--- | :---: | :--- | :--- |
| `Find_Objects` | public | `io`: `Image:image`<br>`ic`: `ToolHandle:tool_handle(integer)`, `Model_File:filename(string)`, `Orientation:string='axis-aligned'(string){axis-aligned,oriented}`, `Class_Selector:string='all classes'(string){all classes}`, `Maximum_Number_of_Objects:integer='20'(integer)`, `Minimum_Confidence:real='0.5'(real)`, `Overlap_of_Same_Classes:real='0.2'(real)`, `Overlap_of_Different_Classes:real='0.3'(integer\|real)`, `Processing_Unit:processing_unit(string){auto}`, `Precision:model_precision='float32'(string){float32,float16}` | `oo`: `Regions_of_Bounding_Boxes:region`, `Contours_of_Bounding_Boxes:xld`, `Object_Instances:region`<br>`oc`: `Number_of_Objects:integer(integer)`, `Classes:string[mv](string)`, `Confidences:real[mv](real)`, `X:coordinates.x[mv](real)`, `Y:coordinates.y[mv](real)`, `Angles:angle[mv](real)`, `Used_Processing_Unit:string(string)`, `Precision_Data_Type:string(string)` |
| `Find_Objects_Info` | public | — | `oc`: `Version:string`, `Configuration:string`, `Training:string` |
| `Find_Objects_Init` | public | `ic`: `ToolHandle:tool_handle(integer)` | — |
| `Find_Objects_UpdateParams` | public | `ic`: `ToolHandle`, `UpdatedParameterName`, `Model_File`, `Orientation='axis-aligned'`, `Maximum_Number_of_Objects='20'`, `Processing_Unit{auto}`, `Precision='float32'{float32,float16}`, `Minimum_Confidence='0.5'`, `Overlap_of_Same_Classes='0.2'`, `Overlap_of_Different_Classes='0.3'` | `oc`: `Orientation_Out`, `Maximum_Number_of_Objects_Out`, `Processing_Unit_Out`, `Precision_Out`, `Minimum_Confidence_Out`, `Overlap_of_Same_Classes_Out`, `Overlap_of_Different_Classes_Out` |

> **契约差异提醒 `[观测事实]`**：
> - **默认值差异**：`.mvtool` 契约中 `Overlap_of_Same_Classes='0.2'`、`Overlap_of_Different_Classes='0.3'`（且两份官方示例 XML 也为 `0.2` / `0.3`），但中文手册文本写作“默认设置为 `0.5`”与“默认设置为 `1`”。
> - **语义类型差异**：`Model_File` 在本工具为 `filename`（而非其余外部模型工具的 `filename.model`）；`Overlap_of_Different_Classes` 的值类型为 `integer|real`。

---

## 2. 三种支持的深度学习方法 `[观测事实]`

| 方法 | `Orientation` 行为 | `Angles` 输出 | `Object_Instances` 输出 | 代表模型 |
| :--- | :--- | :--- | :--- | :--- |
| **轴平行对象检测** | 置灰锁定 `axis-aligned` | 全 `0.0` | 空 | — |
| **定向对象检测** | 可切换 `oriented` / `axis-aligned` | `-180°` ~ `+180°` | 空 | `screw_finder.hdl`（`153,490,286` B，`00 02 00 01`） |
| **实例分割** | 轴平行（即使 XML 残留 `oriented`） | 全 `0.0` | **每个实例的像素级区域** | `pills_instance_segmentation.hdl`（`53,157,715` B，`00 02 00 01`） |

- `Class_Selector` 动态支持 `all classes`、`only class <name>`、`all without <name>` 三类筛选；`Maximum_Number_of_Objects` 滑块上限 `20`（超出可手动输入覆盖）。

---

## 3. REA 取证与双示例对照 `[观测事实]`

| 示例 `.mvapp` | 大小 / SHA-256 | REA `inspect_artifact` (summary / parent) | 节点 / 关键实证 |
| :--- | :--- | :--- | :--- |
| `find_and_count_screw_types.mvapp` | `473,789` B<br>`49d03089d2533cb026ebc32fb546614da714a0f08586f9a33643d59289fa4ed5` | `ev_a729b70801340fbb37323e67d33df8ccc51ab963c96e8d154f9d344f9b63b73a`<br>`ev_bae7298a5e6de8a774195c3ec7fdc75811f8c237909598d91555213c1482429f` | `5→5` 唯一节点（`file=4, dir=1`）；`screw_finder.hdl` 定向检测 `7` 颗螺丝（`class_0..class_6`，角度 `-164°..+86.9°`）；XML 存档 `181.441 ms` on `i9-10980XE CPU` |
| `segment_pills_by_shape.mvapp` | `655,251` B<br>`afdea5a95803f55eb9f9579fe9b63b5f871105f3b4d1cbedb038154544672139` | `ev_a2b9dcf60ead8c4ce68c9506c0c140fcdfbb469e51bb57f9e245105abc72b678`<br>`ev_88d00818f93df3876df990a30d0ebeafb0cbdbac1968e398acab45397ddf8ac2` | `5→5` 唯一节点（`file=4, dir=1`）；`pills_instance_segmentation.hdl` 实例分割 **`10`** 粒药片（XML 存档 `Orientation=oriented` 但 `Angles` 全为 **`0`**），`2.Object_Instances -> 3:Evaluate_Regions.Regions`；`108.548 ms` on `GTX 1080 Ti` |

---

## 4. 实机 UIA / 截图核验 `[观测事实]`

- **样本**：`find_and_count_screw_types.mvapp`（`p6_3_scr_s1.png`，`194` UIA 节点）。
- **观察结果**：工具板显示 `Find Screws (查找对象)`，加载 `screw_finder.hdl`，`方向=定向`；木板图上叠加 **7 个定向绿色边界框**（`class_0`–`class_6`）；底栏 `对象数量=7`、`类=[class_6; cla...`、`置信度=[0.9999940...`、`工具状态=[0; 确定]`；下游连接 `Class Distribu... (评估表达式)`；状态栏实测耗时 **`77.00 毫秒`**。

---

## 5. 诚实边界

- `[未知项]` `Find_Objects` 过程体为 `<xb>` 加密；未实机抓拍 `segment_pills_by_shape.mvapp`（仅静态核查 XML 与 REA 归档），也未测试 `Class_Selector` 非默认过滤项。
