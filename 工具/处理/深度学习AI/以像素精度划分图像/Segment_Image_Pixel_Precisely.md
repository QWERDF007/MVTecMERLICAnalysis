# `Segment_Image_Pixel_Precisely`（以像素精度划分图像）

> **类别**：处理 → 深度学习 — AI｜**文件**：`tools\Segment_Image_Pixel_Precisely.mvtool`（`23,451` B，`6` 过程 / `6` `<xb>`，`halcon=26.05.0.1`）  
> **QM 词条数**：`20`｜**示例命中**：`1 / 37`（`segment_pill_defects.mvapp`）  
> **总览与底座**：[深度学习AI族工具总览与HDLMODEL模型体系专题解析.md](../深度学习AI族工具总览与HDLMODEL模型体系专题解析.md) ｜ [G4.2 推理底座](../../../../通用/GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md)

---

## 1. 过程接口清单（`.mvtool` 契约） `[观测事实]`

| 过程名 | 访问 | 输入 `io` / `ic` | 输出 `oo` / `oc` |
| :--- | :---: | :--- | :--- |
| `Segment_Image_Pixel_Precisely` | public | `io`: `Image:image`, `Processing_Region:region`<br>`ic`: `ToolHandle:tool_handle(integer)`, `ROI:roi[mv](integer\|real\|string)`, `Model_File:filename.model(string)`, `Class_Selector:string='all classes'(string){all classes}`, `Processing_Unit:processing_unit='auto'(string){auto}`, `Precision:model_precision='float32'(string){float32,float16}` | `oo`: `Confidence_Image:image`, `Class_Regions:region`, `Displayed_Image:image(byte)`<br>`oc`: `Area:number[mv](integer)`, `Class_Names:string(string)`, `Used_Processing_Unit:string(string)`, `Precision_Data_Type:string(string)` |
| `Segment_Image_Pixel_Precisely_CreatePreprocessParam` | public | `ic`: `DLModelHandle:dl_model(integer)`, `NormalizationType:string=''none''(string)`, `DomainHandling:string=''full_domain''(string)`, `SetBackgroundID:integer='[]'(integer)`, `ClassIDsBackground:integer='[]'(integer)`, `GenParam:any='[]'` | `oc`: `DLPreprocessParam:dict(integer)` |
| `Segment_Image_Pixel_Precisely_Info` | public | — | `oc`: `Version`, `Configuration`, `Training` |
| `Segment_Image_Pixel_Precisely_Init` | public | `ic`: `ToolHandle:tool_handle(integer)` | — |
| `Segment_Image_Pixel_Precisely_MouseMoved` | public | `ic`: `ToolHandle:tool_handle(integer)`, `MouseCoordinateX:real(real)`, `MouseCoordinateY:real(real)`, `MouseButton:integer(integer)` | — |
| `Segment_Image_Pixel_Precisely_UpdateParams` | public | `ic`: `ToolHandle`, `UpdatedParameterName`, `Model_File`, `Processing_Unit='auto'{auto}`, `Precision='float32'{float32,float16}` | `oc`: `Processing_Unit_Out`, `Precision_Out` |

> **契约特征 `[观测事实]`**：
> - `T6` 中唯一保留 **`_MouseMoved`**（无 `_MouseClicked`）的工具：用于鼠标在图像上悬停时实时显示当前像素的类名与置信度浮标（手册明确描述）。
> - `_CreatePreprocessParam` 的字符串默认值在 `.mvtool` XML 中写为双重单引号字面量 `''none''` 与 `''full_domain''`（与手册 `NormalizationType = "none"` / `DomainHandling = "full_domain"` 对应）。
> - `Class_Regions` 内部返回按模型类别排列的占位符元组；当 `Class_Selector` 仅选中某一类时，其余类的槽位为空区域。

---

## 2. REA 取证与示例对照 `[观测事实]`

- **`segment_pill_defects.mvapp`**（`201,817` B，SHA-256 `a95a4252673c71a0...`，**复用阶段 4 REA 归档证据**）：`inspect_artifact` parent `ev_b4d98d4de897cce51943c7d2493851a3348aeb752de9a516f7c3c04d8241497d` / summary `ev_fc8967403f26b0344cfc176ed815db32a7103d385034de57c578d0a1e400a8db`（`5→5` 唯一节点，无专属序列化子目录）。
- **流**：`5:Acquire_Image_From_File` → `6:Segment_Image_Pixel_Precisely` (`Segment Pill Defects`) → `7:Evaluate_Expression`（`6.Area -> 7.__param`）+ `8:Evaluate_Regions`（`6.Class_Regions -> 8.Regions`、`6.Displayed_Image -> 8.Image`）。
- **模型与 XML 存档**：`segment_pill_defects.hdl`（`10,702,001` B，`HDLMODEL` `00 02 00 02`）；`Class_Names=[good, contamination, crack]`，`Area=[188472, 1128, 0]`；XML 存档 `354.947 ms` on `GeForce GTX 1080 Ti`。

---

## 3. 实机 UIA / 截图核验 `[观测事实]`

- **样本**：`segment_pill_defects.mvapp`（`p6_4_seg_s1.png`，`190` UIA 节点）。
- **观察结果**：工具板显示 `Segment Pill Defects (以像素精度划分图像)`，模型路径为 `segment_pill_defects.hdl`，`类选择器=所有类`；药片区域渲染为蓝色 `good` 叠加层，右下角污染缺陷精确渲染为**亮绿色像素掩膜**；底栏 `面积=[188472; 112...`、`类名称=[good; contan...`（XML 为 `contamination`）、`工具状态=[0; 确定]`；下游引出 3 个连接胶囊（2 条至 `Extract Defect...` 评估区域，1 条至 `评估表达式`）；状态栏实测耗时 **`64.99 毫秒`**。

---

## 4. 诚实边界

- `[未知项]` 过程体为 `<xb>` 加密；本轮自动化 `PrintWindow` 未模拟鼠标悬停事件，`_MouseMoved` 实时类标签浮窗仅见于中文手册说明与 `.mvtool` 接口定义。
