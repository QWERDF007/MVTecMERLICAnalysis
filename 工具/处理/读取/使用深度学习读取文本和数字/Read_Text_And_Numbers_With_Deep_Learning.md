# `Read_Text_And_Numbers_With_Deep_Learning`（使用深度学习读取文本和数字）逆向分析与技术说明

> **工具源文件**：`Read_Text_And_Numbers_With_Deep_Learning.mvtool`（`64,509` B，SHA-256 `bbbea03da317ec917c6259c010734b3fdd5b982abf715c09db284202de8127e0`，`halcon_version="26.05.0.1"`，`12` 个 `public` 过程，`0` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：`1 / 37`｜**所属分类**：处理 → 读取｜**总览索引**：[OCR双工具对比与模型格式专题解析.md](../OCR双工具对比与模型格式专题解析.md) ｜ [G4.2 推理底座](../../../../通用/GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约（`12` `public` 过程 / `12` `<xb>`、`28` 主过程端口 `<docu>` 完整，无 `_Finalize`/`_Train*`/`_MouseClicked`）与 `tools_zh_CN.qm`（`45` 词条）。
  - REA 归档证据：`read_best_before_date_with_orientation.mvapp`（`ev_e249877a08054ede92a52f6785d7507d66b37dc9f6e115054fe35f01ea6622f7`，summary `ev_0b0f0f72...`，`7→7`）；复用 `halcondl.dll`、`halconcpp.dll`、`halcon.dll` 与 `hAI2*` 导出证据。
  - 实机 Creator UIA / `PrintWindow` 截图（`p5_5_deepocr_s1.png`，`193` 节点，`13.66 毫秒`）。
  - 官方双语手册、`quick_info`（`en-us`/`zh-cn`）与 26.10.0 `release_notes.html`（无单独点名，适用通用 DL/AI² 条目）。
- **`[机制级推断]`**：`_CreateDeepOCRClassifier` 内部封装 `HDlModelOcr::CreateDeepOcr` + `SetDeepOcrParam`，推理主路径调用 `HDlModelOcr::ApplyDeepOcr`，并经 `halcondl.dll` `HDLModuleGetSymbol` 与 `hAI2*` 插件执行加速。
- **`[未知项]`**：`12` 段 `<xb>` 加密过程体未解密；未展开 `+` 核实本机 `auto` 实际命中设备名；未实测 `TensorRT(TM)`/`OpenVINO(TM)` 切换与 `Detection_Tiling=1` 大图切片。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 双阶段参数灰显联动、热力图悬停展示与 AI² 设备枚举 |
| **桥接层** | `hdevenginecpp.dll` | 调用 `12` 个 `public` 过程 |
| **工具契约层** | `Read_Text_And_Numbers_With_Deep_Learning.mvtool` | 拆分 Detection 与 Recognition 双模型/双设备/双精度，支持 `detect and read` 与 `read` |
| **推理与 AI² 层** | `halcon.dll` / `halconcpp.dll` / `halcondl.dll` / `hAI2*` | `HDlModelOcr`、`HHandleTypeDLModelOcrRef`、`HIODLMODELOCR_MAGIC_BYTES`、OpenVINO `21.5.5.4`、TensorRT `25.11.4.0` |

#### 图 ①：架构图（双阶段 Deep OCR 与独立 AI² 加速分层）

```mermaid
flowchart LR
    DETMOD["pretrained_deep_ocr_detection*.hdl\n(HDLMODEL 00 06 / 00 02 00 07)"] --> MVT["Read_Text_And_Numbers_With_Deep_Learning.mvtool\n(12 过程 / 12 xb)"]
    RECMOD["pretrained_deep_ocr_recognition*.hdl\n(HDLMODEL 00 07 / 00 00 00 00)"] --> MVT
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"] --> MVT
    MVT --> HCPP["halconcpp.dll (HDlModelOcr)"]
    HCPP --> HC["halcon.dll (HHandleTypeDLModelOcrRef)"]
    HC --> HDL["halcondl.dll (HDLModuleGetSymbol)"] --> AI2["hAI2ibTensorRT / hAI2ibOpenVINOLoader"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
使用端到端双阶段深度学习 OCR 模型（检测 + 识别）在任意位置、任意方向和未知字体条件下读取文本与数字，支持独立配置检测与识别两阶段的推理设备与精度。

### 2.2 MERLIC Creator 实景界面

#### 图 1：`read_best_before_date_with_orientation.mvapp` 实机 Deep OCR 界面

![Read_Text_And_Numbers_With_Deep_Learning 读取倾斜保质期 09.04.22 实景](./images/p5_5_deepocr_s1.png)

- **实测要点**：`模式=检测和读取`、`匹配度类型可视化=字符检测`、`模型文件 - 检测=pretrained_deep_ocr_detection_compact.hdl`；倾斜保质期区域精确覆盖蓝框与字符检测热图；底栏 `文本=09.04.22`、`工具状态=[0; 确定]`；状态栏实测耗时 **`13.66 毫秒`**（XML 存档 `34.29 ms` on `GTX 1080 Ti`）。

### 2.3 双阶段分辨率约束与 `HDLMODEL` 头部差异

- **Detection 检测阶段**：`Width/Height_of_Detection_Image` 默认 `512×512`（`[32, 2048]`，须为 **`32` 的倍数**）；`Detection_Tiling=1` 时不缩放原图而切重叠切片；`Model_File_Detection` 容器头 bytes `8..19` 为 **`00 06 / 00 02 00 07`**。
- **Recognition 识别阶段**：`Image_Width_Reading` 默认 `120`（`[32, 10000]`，高固定缩放至 `32 px` 右侧补 `0`）；`Model_File_Reading` 采用独立头 **`00 07 / 00 00 00 00`**。
- **无 `Encoding` 端口**：词汇表固化于识别模型内部，无传统 OCR 的 `56` 项编码下拉。

#### 图 ②：原理图（`detect and read` vs `read` 双阶段流水线）

```mermaid
flowchart LR
    IMG["Image + ROI + Alignment_Data"] --> MODE{"Mode"}
    MODE -- "detect and read" --> CROP["裁剪 (_CropImage)"]
    CROP --> DET["Detection 网络\n(512x512 / Tiling / 字符检测+连接)"]
    DET --> RECT["定向字区域 Word_Contours"]
    MODE -- "read" --> MAN["手绘紧贴单词 ROI (_CropROIs)"]
    RECT --> REC["Recognition 网络\n(H=32px, W=120px, 右补 0)"]
    MAN --> REC
    REC --> OUT["Text + Character_Confidences\n+ Overlay 热力图"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（双模型初始化、AI² 锁参与推理）

```mermaid
flowchart TD
    S["加载 Detection & Recognition 模型"] --> C["_CreateDeepOCRClassifier"]
    C --> OPT["_HandleOptimizedModel\n(AI2 设备优化后锁定参数只读)"]
    OPT --> US["_Update_Parameter_States (按 Mode 灰显控件)"]
    US --> MD{"Mode == detect and read?"}
    MD -- "是" --> D1["执行检测 + 方向纠正 + 识别"]
    MD -- "否" --> R1["跳过检测, 按 ROI 直接识别"]
    D1 --> OV["_CalculateOverlay 生成热图叠加"]
    R1 --> OUT["输出 Text / Confidences / Used_PU / Precision"]
    OV --> OUT
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `12` 个过程签名全集（均为 `public`，`0` `local`，全部 `<xb>` 加密）

| 过程名 | 核心 `io` / `oo` / `ic` / `oc` |
| :--- | :--- |
| `Read_Text_And_Numbers_With_Deep_Learning` | `io:Image`; `oo:Displayed_Image, Preprocessed_Image, Word_Contours`; `ic:ToolHandle, ROI, Alignment_Data` + `19` 项双阶段参数; `oc:Text, Character_Confidences, Used_Processing_Unit_Detection/Reading, Precision_Data_Type_Detection/Reading` |
| `Read_Text_And_Numbers_With_Deep_Learning_CreateDeepOCRClassifier` | 装配双模型、`Mode`、参数字典与双设备，返回 `DeepOCRClassifier` 与优化/精度/支持设备态 |
| `Read_Text_And_Numbers_With_Deep_Learning_HandleOptimizedModel` | 检查目标 `Processing_Unit` 是否处于 AI² 优化锁定态 |
| `Read_Text_And_Numbers_With_Deep_Learning_CalculateOverlay` | 从 `DeepOCR_Result` 生成 `Overlay` 与 `Score` |
| `Read_Text_And_Numbers_With_Deep_Learning_CropImage` / `Read_Text_And_Numbers_With_Deep_Learning_CropROIs` | 图像与多 ROI 裁剪（支持 `AlignToAxis`） |
| `Read_Text_And_Numbers_With_Deep_Learning_CreateOCRParamToToolParamNameMapping` | 生成 Deep OCR 参数名到工具端口名映射字典 |
| `Read_Text_And_Numbers_With_Deep_Learning_Update_Parameter_States` | 动态灰显不可用参数 |
| `Read_Text_And_Numbers_With_Deep_Learning_Init` / `Read_Text_And_Numbers_With_Deep_Learning_Info` / `Read_Text_And_Numbers_With_Deep_Learning_UpdateParams` / `Read_Text_And_Numbers_With_Deep_Learning_MouseMoved` | 生命周期、元信息、`15` 项 `*_Out` 参数刷新与悬停查询（无 `_MouseClicked`、无 `_Finalize`） |

### 3.2 主过程关键参数全矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 阶段 | 端口名 | Creator 中文名（原样记录） | 类型 / 默认 / 范围 | 异常/说明 |
| :---: | :--- | :--- | :--- | :--- |
| 全局 | `Mode` | `模式` | `string` / `detect and read` `{detect and read, read}` | **错标 `sem_type="model_precision"`** |
| 全局 | `Score_Type_Visualization` | `匹配度类型可视化` | `string` / `character detection` `{none, character detection, word connection}` | — |
| 检测 | `Model_File_Detection` | `模型文件 - 检测` | `filename.model` / `pretrained_deep_ocr_detection.hdl` | 半角 `-` |
| 检测 | `Width_of_Detection_Image` / `Height_of_Detection_Image` | `检测图像宽度/高度` | `model_dimension` / `512` `[32, 2048]` | 须 32 倍数 |
| 检测 | `Minimum_Character_Detection_Score` | `最小字符检测匹配度` | `real` / `0.5` `[0.0, 1.0]` | — |
| 检测 | `Minimum_Word_Connection_Score` | `最小字连接匹配度` | `real` / `0.3` `[0.0, 1.0]` | — |
| 检测 | `Minimum_Word_Score` | `最小字匹配度` | `real` / `0.7` `[0.0, 1.0]` | — |
| 检测 | `Minimum_Word_Area` | `最小字区域` | `integer` / `10` `[0, 1000000]` | — |
| 检测 | `Automatic_Detection_of_Orientation` | `自动检测方向` | `condition` / `1` | 开时忽略 `Detection_Orientation` |
| 检测 | `Detection_Orientation` | `检测方向` | `integer` / `0` `[-180, 180]` | 度 |
| 检测 | `Detection_Tiling` | `检测平铺` | `condition` / `0` | 大图切片 |
| 检测 | `Processing_Unit_Detection` / `Precision_Detection` | `处理单元 - 检测` / `精度 - 检测` | `auto` / `float32` | 半角 `-` |
| 识别 | `Model_File_Reading` | **`模型文件 – 读取`** | `filename.model` / `pretrained_deep_ocr_recognition.hdl` | **全角/en-dash `–`**（另含 `pretrained_deep_ocr_recognition_compact.hdl`） |
| 识别 | `Image_Width_Reading` | **`图像宽度 – 读取`** | `model_dimension` / `120` `[32, 10000]` | 高固定 32 px |
| 识别 | `Recognition_Alignment` | `文本识别对齐` | `condition` / `0` | — |
| 识别 | `Processing_Unit_Reading` / `Precision_Reading` | **`处理单元 – 读取`** / **`精度 – 读取`** | `auto` / `float32` | `float16/32` 留空 |
| 输出 | `Used_Processing_Unit_Detection` / `Used_Processing_Unit_Reading` | `已使用处理单元 - 检测` / **`已使用的处理单元 – 读取`** | `string` | **多一`的`字且标点不一** |
| 输出 | `Precision_Data_Type_Detection` / `Reading` | `精度数据类型 - 检测` / **`精度数据类型 – 读取`** | `string` | **示例 XML Reading 为 `semType="invalid"`** |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无 `_Finalize` / 无 `_MouseClicked` 双模型生命周期）

```mermaid
sequenceDiagram
    participant Host as "merlic_creator / rte"
    participant MVT as "Read_Text_And_Numbers_With_Deep_Learning.mvtool"
    participant DL as "halconcpp (HDlModelOcr) / AI2"
    Host->>MVT: "_Info() / _Init(ToolHandle)"
    Host->>MVT: "_UpdateParams(Mode, 双模型, 双设备, 双精度)"
    MVT->>DL: "_CreateDeepOCRClassifier -> CreateDeepOcr"
    MVT->>MVT: "_HandleOptimizedModel + _Update_Parameter_States"
    loop "每帧执行"
        Host->>MVT: "主过程(Image, ROI, Alignment_Data, ...)"
        MVT->>DL: "ApplyDeepOcr"
        MVT->>MVT: "_CalculateOverlay"
        MVT-->>Host: "Text / Character_Confidences / Word_Contours / Overlay"
    end
    opt "画布鼠标悬停"
        Host->>MVT: "_MouseMoved(...)"
    end
```

---

## 4. 特殊机制：AI² 双阶段独立部署

- 检测与识别阶段可**各自独立**指定 `Processing_Unit_*` 与 `Precision_*`；在 `auto` 模式下仅自动选择 ≥`4 GB` 显存的标准 GPU（否则 CPU），AI² 设备（`TensorRT(TM)` / `OpenVINO(TM)`）须手选。

---

## 5. 官方示例工程拆解（`1 / 37`）

- **`read_best_before_date_with_orientation.mvapp`**（`2,497,358` B，`ev_e249877a...`，`7→7` 节点）：`1.Image -> 2.Image / 3.Image`、`2.Alignment_Data -> 3.Alignment_Data`；使用 `detection_compact.hdl`（`9.64 MB`）+ `recognition.hdl`（`34.30 MB`）；XML `Text=09.04.22`、`34.29 ms` (`GTX 1080 Ti`)，本机 **`13.66 ms`**。

---

## 6. 底层算子映射与官方双语手册一致性核对

- **算子核验**：`halconcpp.dll`（`ev_e6de4b7c...`）确认 `HDlModelOcr`（`CreateDeepOcr`、`ApplyDeepOcr`、`GetDeepOcrParam`、`SetDeepOcrParam`、`ReadDeepOcr`、`WriteDeepOcr`）；`halcon.dll`（`ev_5e4c1251...`）确认 `HHandleTypeDLModelOcrRef`、`HIODLMODELOCR_MAGIC_BYTES`；`halcondl.dll`（`ev_8007f38b...`）确认 `HDLModuleGetSymbol`。
- **对账表 `[观测事实]`**：

| 核对维度 | 实测结论 |
| :--- | :--- |
| **`zh-cn` 手册文件名错误** | 多处写 **`pretrained_deep_ocr_reading.hdl`** / **`*_reading_compact.hdl`**（实际 `dl\` 与 `<value_list>` 为 **`recognition`**） |
| **`.qm` 标点与用词分裂（`45` 词条）** | 检测侧用短连字符 **`- 检测`**，识别侧用 en-dash **`– 读取`**；且 **`已使用处理单元 - 检测`** vs **`已使用的处理单元 – 读取`**（多一`的`） |
| **`.mvtool` / `.mvapp` 语义类型错误** | `Mode` 错标 `sem_type="model_precision"`；示例 XML 中 `Precision_Data_Type_Reading` 为 `semType="invalid"` |
| **26.10 `release_notes.html`** | 无单独点名；适用通用 DL 修复（无法设置处理单元时报错）、OpenVINO `21.5.5.4` / TensorRT `25.11.4.0` 与 TensorRT 显存不足崩溃提示 |

---

## 7. 排错指南（`Tool_State`）与工程最佳实践

1. **大图漏检小字**：尝试开启 `Detection_Tiling=1` 或增大 `Width/Height_of_Detection_Image`（须 `32` 倍数）。
2. **`read` 模式读错**：`Mode='read'` 会跳过检测网络，要求 ROI 紧贴**单个**单词绘制。
3. **显存防护**：默认标准版双模型合计 ~`71.3 MB`，若启用 `TensorRT(TM)` 需确保 GPU 显存充足避免 26.10 已知 OOM 崩溃；边缘端可切换双 `*_compact.hdl`（合计 ~`19.6 MB`）。
