# Read_Text_And_Numbers_With_Deep_Learning（使用深度学习读取文本和数字）深度解析

> **工具类别**：处理 / 读取（Reading）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Read_Text_And_Numbers_With_Deep_Learning.mvtool`（`64,509` B，`12` 个 **`public` 过程**，**`0` 个 `local`**，**全部 `12` 个 `<xb>` 加密**，`halcon_version="26.05.0.1"`）  
> **示例覆盖**：**`1 / 37`** 个 `.mvapp` 示例（`read_best_before_date_with_orientation.mvapp`，Tool `#3` `Read best before date`）  
> **关联文档**：[OCR 双工具对比与模型格式专题解析](../OCR双工具对比与模型格式专题解析.md)｜ [Read_Text_And_Numbers](../读取文本和数字/Read_Text_And_Numbers.md)

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Read_Text_And_Numbers_With_Deep_Learning.mvtool`（剥离 `<xb>`） | `12` 个 `public` 过程；**无 `_Train*`、无 `_Finalize`、无 `_MouseClicked`**；显式拆出检测/识别双阶段参数与 AI² 优化接口 |
| **REA 归档与底层库** | `read_best_before_date_with_orientation.mvapp`（`ev_e249877a08054ede92a52f6785d7507d66b37dc9f6e115054fe35f01ea6622f7`，summary `ev_0b0f0f7250f9a7f708193132e1a9f593f8553e5b40c05a88c36ec147c93a096e`，`7→7`）<br>`halcondl.dll`（熵 `ev_ea1194cb8c48bb7341b5f9a8622166cb7d9aea55cc7f88c9e539da09f46f8a14`，`6.1177` 未加壳；导入 `ev_0d40c19a3be2496c1a84721f3115e5bef0acf9336a0dbcdaa1d87814d8b3c020`） | `halcondl.dll` 仅静态导入 `4` 个 DLL（`halcon.dll` `570`、`libiomp5md.dll` `18`、`WS2_32.dll` `4`、`KERNEL32.dll` `119`），经 **`fp_cudnn*` / `fp_cuMemcpy` / `fp_cudnnCTCLoss`** 函数指针表桥接 GPU/AI² |
| **实机 UIA / 截图** | `read_best_before_date_with_orientation.mvapp` Tool `#3`（`p5_5_deepocr_s1.png` / `p5_5_deepocr_s1_uia.json`） | `193` UIA 节点；`模式=检测和读取`、`匹配度类型可视化=字符检测`、`模型文件 - 检测=pretrained_deep_ocr_detection_compact.hdl`；热力图准确覆盖倾斜 `09.04.22`，输出 **`文本=09.04.22`**、`工具状态=[0; 确定]`、**`13.66 毫秒`**（XML 存档 `34.29 ms` on GTX 1080 Ti） |
| **官方中文手册与 QM** | `read_text_and_numbers_with_deep_learning.html`（`137,070` B）；`tools_zh_CN.qm`（`45` 条） | 发现手册将 `recognition` 误写为 **`reading`** 及 `.mvtool` 2 处 `sem_type` 标注缺陷 |

---

## 1. 过程全景（`12` 个 `public` 过程） `[观测事实]`

| 过程名 | 核心参数签名线索 | 职责定位 |
| :--- | :--- | :--- |
| `Read_Text_And_Numbers_With_Deep_Learning` | `io:Image`; `oo:Displayed_Image, Preprocessed_Image, Word_Contours`; `ic:ToolHandle, ROI, Alignment_Data` + `19` 个双阶段参数; `oc:Text, Character_Confidences, Used_Processing_Unit_Detection/Reading, Precision_Data_Type_Detection/Reading` | 主执行过程（无 `Processing_Region`，无 `_Finalize`） |
| **`_CreateDeepOCRClassifier`** | `ic:Recognition_Model_Filename, Detection_Model_Filename, Mode, DetectionParameters:dict, RecognitionParameters:dict, Processing_Unit_Detection/Reading`; `oc:DeepOCRClassifier:handle, HasError, IsRecognition/DetectionModelOptimized, Recognition/DetectionModelPrecision, SupportedProcessingUnits*` | 双阶段 `create_deep_ocr` 装配与 AI² 优化态查询 |
| **`_HandleOptimizedModel`** | `ic:ToolHandle, ModelHandle, DesiredProcessingUnit`; `oc:ModelPrecision, SupportedProcessingUnits, Success` | 针对 TensorRT / OpenVINO 优化模型锁参检查 |
| **`_CalculateOverlay`** | `io:Cropped_Image`; `oo:Overlay, Score`; `ic:DeepOCR_Result:dict, Score_Type_Visualization` | 从 `DeepOCR_Result` 字典渲染热力图叠加层 |
| `_CropImage` / `_CropROIs` | 按 `(Row, Col, Phi, Length1, Length2, AlignToAxis)` 裁剪 | 检测/识别前 ROI 裁剪（支持轴对齐） |
| `_CreateOCRParamToToolParamNameMapping` | `oc:OCRParamToParamName` | HALCON Deep OCR 键名 → 工具参数名映射表 |
| `_Update_Parameter_States` | `ic:ToolHandle` | 根据 `Mode` 与 AI² 优化锁定动态灰显控件 |
| `_Init` / `_Info` / `_UpdateParams` / `_MouseMoved` | 无 `_MouseClicked`（悬停提示字符检测/字连接分值与识别文本） | 生命周期、元信息、参数校验与热力图悬停 |

---

## 2. 双阶段模型、参数矩阵与 AI² 约束 `[观测事实]`

| 组件阶段 | 核心参数（默认值） | 仅 `detect and read` 生效 | 备注 |
| :--- | :--- | :---: | :--- |
| **全局 / 交互** | `Mode`（`'detect and read'` / `'read'`）、`Score_Type_Visualization`（`'character detection'` / `'word connection'` / `'none'`） | 可视化仅检测态 | `Mode='read'` 需人工紧贴每个单词绘制 ROI |
| **Detection（检测）** | `Model_File_Detection`（`pretrained_deep_ocr_detection.hdl` / `*_compact.hdl`）、`Width/Height_of_Detection_Image`（`512`/`512`，须为 **`32` 的倍数**）、`Minimum_Character_Detection_Score`（`0.5`）、`Minimum_Word_Connection_Score`（`0.3`）、`Minimum_Word_Score`（`0.7`）、`Minimum_Word_Area`（`10`）、`Automatic_Detection_of_Orientation`（`1`）、`Detection_Orientation`（`0°`，`-180..180°`）、`Detection_Tiling`（`0`）、`Processing_Unit_Detection`（`'auto'`）、`Precision_Detection`（`'float32'`/`'float16'`） | ✅（全属检测） | `Detection_Tiling=1` 不缩放原图而是切重叠切片 |
| **Recognition（识别）** | `Model_File_Reading`（`pretrained_deep_ocr_recognition.hdl` / `*_compact.hdl`）、`Image_Width_Reading`（`120`，`32–10000`，高固定缩放至 `32 px` 右侧补 `0`）、`Recognition_Alignment`（`0`）、`Processing_Unit_Reading`（`'auto'`）、`Precision_Reading`（`'float32'`/`'float16'`） | 两模式皆生效 | `auto` 模式仅选 ≥`4 GB` 显存非 AI² GPU 或退回 CPU；AI² 设备（`TensorRT(TM)`/`OpenVINO(TM)`）须手选且优化后模型参数只读 |

---

## 3. 示例实测与 `3` 处已核实缺陷/勘误 `[观测事实]`

- **`read_best_before_date_with_orientation.mvapp`（Tool `#3`）**：
  - 上游：`1.Image -> 2.Image`、`1.Image -> 3.Image`、`2.Alignment_Data -> 3.Alignment_Data`。
  - 配置：`Model_File_Detection = pretrained_deep_ocr_detection_compact.hdl`（`9.64 MB`）、`Model_File_Reading = pretrained_deep_ocr_recognition.hdl`（`34.30 MB`）、`Detection_Orientation = -180`（因 `Automatic_Detection_of_Orientation = 1` 实际忽略）。
  - XML 存档输出：`Text = 09.04.22`、`Character_Confidences = [0.99976, 0.99923, 0.99996, 0.99992, 0.99996, 0.99998, 0.99680, ...]`、`Used_Processing_Unit_* = NVIDIA GeForce GTX 1080 Ti`、`Precision_Data_Type_* = float32`、`Processing_Time = 34.29 ms`。
  - 本机实测（`p5_5_deepocr_s1.png`）：`文本 = 09.04.22`、`工具状态 = [0; 确定]`、**`13.66 ms`**（因 `Used_Processing_Unit_*` 隐藏在 `+` 内，未展开核实本机实际命中设备）。
- **已核实的 `3` 处契约/手册瑕疵**：
  1. **手册文件名错误**：`read_text_and_numbers_with_deep_learning.html` 多次写 `pretrained_deep_ocr_reading.hdl` / `*_reading_compact.hdl`，但实际 `dl\` 文件与 `.mvtool` `<value_list>` 均为 **`pretrained_deep_ocr_recognition.hdl`** / **`*_recognition_compact.hdl`**。
  2. **`.mvtool` `sem_type` 错标**：`Mode` 被标为 `sem_type="model_precision"`（应为 `string`）。
  3. **XML `semType` 异常**：`read_best_before_date_with_orientation.mvapp` 中输出端口 `Precision_Data_Type_Reading` 被序列化为 **`semType="invalid"`**（而 `Detection` 端为 `semType="string"`）。

---

## 4. `[未知项]`

1. `p5_5_deepocr_s1.png` 运行时 `auto` 模式下本机实际选中设备名（RTX 4080 vs CPU）未展开 `+` 端口观测；
2. AI² 后端插件（`hAI2ibTensorRT.dll`、`hAI2OpenVINO.dll`、`hAI2ibOpenVINOLoader.dll`、`thirdparty\cuda12_8\*`、`thirdparty\openvino\*`）的动态加载链与优化缓存机制留归 **阶段 6（`G4.2`）** 深度解析。
