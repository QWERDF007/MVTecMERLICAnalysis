# `Detect_Anomalies`（检测异常）逆向分析与技术说明

> **工具源文件**：`Detect_Anomalies.mvtool`（`42,184` B，SHA-256 `510543ca327d90cb9d1d8e0379d9e5e32993d75deba3b2bc33d750f022265f20`，`halcon_version="26.05.0.1"`，`11` 个过程，全部 `<xb>` 加密未解密）  
> **官方示例命中**：`2 / 37`｜**所属分类**：处理 → 深度学习 — AI｜**总览与底座**：[深度学习AI族工具总览与HDLMODEL模型体系专题解析.md](../深度学习AI族工具总览与HDLMODEL模型体系专题解析.md) ｜ [G4.2 推理底座](../../../../通用/GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约（`11` 过程 / `11` `<xb>`、`16` 主过程端口 `<docu>` 完整）与 `tools_zh_CN.qm`（本工具上下文 `37` 词条，含 `5` 处 `阙` 错字）。
  - 流式解码两份 ~100 MB 示例（`classify_and_inspect_wood.mvapp` `101,221,193` B、`detect_anomalies_of_bottles.mvapp` `109,460,602` B）的 `serialized_item_0`（`96,875,466` B `HDLMODEL`）与 `serialized_item_1`（`38` B `HTUP` = `Training_Error`）；按既批计划跳过这两份超大包的 REA 全包遍历。
  - 官方双语手册（`detect_anomalies.html`）、`quick_info`（`en-us` / `zh-cn`）与 26.10.0 `release_notes.html`（专项缺陷修复与 AI² 修订）。
  - 实机 Creator UIA / `PrintWindow` 截图（`p6_6_da_s3.png`，`247` 节点，`78.33 毫秒`；`p6_6_da_s1/s2.png` 实为上游对齐工具，已明确排除未拷入）。
- **`[机制级推断]`**：`Detect_Anomalies_ComputeThresholds` 与 `Detect_Anomalies_DrawHeatmap` 对应明文库 `tools\.internal\dl\dl_evaluation.hdpl::compute_dl_anomaly_thresholds`、`threshold_dl_anomaly_results` 及 `dl_visualization.hdpl::apply_colorscheme_on_gray_value_image`；`serialized_item_0` 相比 `initial_dl_anomaly_medium.hdl` 固定多出的 `503,017` B 推断为训练后的统计量/归一化元数据。
- **`[未知项]`**：`11` 段 `<xb>` 加密过程体未解密；未在本机实测重新训练、`large` 底座推理或 `TensorRT(TM)` / `OpenVINO(TM)` 切换；`503,017` B 增量字段的具体二进制布局未知。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 呈现左侧训练区（`良`/`差` 样本列表）与右侧参数区、管理 `_Save`/`_Load` 持久化与 RTE 配方参数注入 |
| **桥接层** | `hdevenginecpp.dll` | 调用 `.mvtool` 全部 `11` 个公开过程（`ev_3fc52438...`） |
| **工具契约层** | `Detect_Anomalies.mvtool`（`11` 过程） | 封装内置训练、阈值计算、热图绘制、序列化与前向推理 |
| **预训练底座与明文库** | `dl\initial_dl_anomaly_{medium,large}.hdl`、`tools\.internal\dl\*.hdpl` | 提供 `medium`（`96.37 MB`）/ `large`（`173.52 MB`）初始权重与评估/训练/可视化明文辅助 |
| **推理与 AI² 层** | `halcon.dll` / `halconcpp.dll` / `halcondl.dll` / `hAI2*` | 句柄、模型训练（`TrainDlModelAnomalyDataset`）、推理与 TensorRT/OpenVINO 加速 |

#### 图 ①：架构图（内置训练、双文件序列化与 AI² 推理分层）

```mermaid
flowchart LR
    BASE["dl/initial_dl_anomaly_medium/large.hdl\n(容器 00 05 / 00 01 00 05)"] --> MVT["Detect_Anomalies.mvtool (11 过程 / 11 xb)"]
    DISK[".mvapp: serialized_item_0 (HDLMODEL 96.88 MB)\n+ serialized_item_1 (HTUP 38 B)"] <-->|"Load / Save"| MVT
    HOST["merlic_creator / merlic_rte"] --> ENG["hdevenginecpp.dll"] --> MVT
    MVT --> HDPL["dl_evaluation.hdpl / dl_training.hdpl"]
    MVT --> HCPP["halconcpp.dll (HDlModel)"]
    HCPP --> HDL["halcondl.dll (HDLModuleGetSymbol)"] --> AI2["hAI2ibTensorRT / hAI2ibOpenVINOLoader"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在 MERLIC 内**直接利用 `good`（必填）与可选 `bad` 样本训练**深度学习异常检测模型，输出像素级异常区域、异常热图、整图异常判据与异常分值（支持持久化随 `.mvapp` 保存）。

### 2.2 MERLIC Creator 实景界面

#### 图 1：`detect_anomalies_of_bottles.mvapp` 中 `Detect_Anomalies` 实机面板

![Detect_Anomalies 在 detect_anomalies_of_bottles.mvapp 中的训练列表与异常热图界面](./images/p6_6_da_s3.png)

- **实测要点**：节点名 `Detect anomalies of bottles (检测异常)`（前置链路：`82:Acquire_Image_From_File` → `83:Determine_Alignment_With_Matching` `67.96 ms` → `84:Align_Image` `1.71 ms` → `85:Detect_Anomalies` **`78.33 毫秒`**）。左侧可见 `24..21` `样本类型 差`；顶部显示 **`异常区域阙值=0.15458057`**、**`异常匹配度阙值=0.15549161`**、**`图像宽度=320`**、**`图像高度=320`**、**`图像分数=0.5`**；底栏实测 `有异常=1`、`异常匹配度=0.313...`、`训练错误=0.000837`、`工具状态=[0; 确...`。

### 2.3 核心约束、容器升级与双阈值机理

- **训练尺寸约束**：`Training_Image_Width` / `Training_Image_Height` 范围 `[32, 1024]`（默认 `480`），须为 **`32` 的倍数**；仅 `good` 样本即可训练，`bad` 样本可进一步标定阈值。
- **双阈值判据**：`Anomaly_Region_Threshold`（`[0.0, 1.0]`，默认 `0.5`）切分像素级 `Anomaly_Region`；`Anomaly_Score_Threshold`（`[0.0, 1.0]`，默认 `0.5`）判定整图 `Anomaly_Detected`（`Anomaly_Score > Threshold` 时置 `1`）。
- **容器升级现象 `[观测事实]`**：磁盘初始底座为 `00 02 00 01 00 02 00 05 / 00 01 00 05`（`96,372,433` B）；经训练并由 `_Save` 写入 `.mvapp` 的 `serialized_item_0` 内层 `HDLMODEL` 载荷固定为 **`96,875,450` B**（恰多出 **`503,017` B**），头部升至 **`00 02 00 01 00 02 00 06 / 00 02 00 05`**。

#### 图 ②：原理图（底座微调、序列化升级与双阈值判定）

```mermaid
flowchart LR
    INIT["initial_dl_anomaly_medium.hdl\n(96,372,433 B, 00 05)"] --> TR["Train (good + 可选 bad)\n32 的倍数分辨率 / 域比例 / 轮次"]
    TR --> S0["serialized_item_0\nHDLMODEL 96,875,450 B (00 06)"]
    TR --> S1["serialized_item_1\nHTUP f64 = Training_Error (38 B)"]
    S0 --> INF["异常图推理 (Anomaly_Image)"]
    INF --> T1["Anomaly_Region_Threshold [0..1]\n-> Anomaly_Region"]
    INF --> T2["Anomaly_Score_Threshold [0..1]\n-> Anomaly_Detected"]
    INF --> HM["DrawHeatmap -> Heatmap"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（训练、序列化与运行期推理双路径）

```mermaid
flowchart TD
    M{"运行模式"} -->|"训练 (_Train)"| ADD["添加样本 (_Train_UpdateData: good/bad)"]
    ADD --> FIT["微调模型并评估误差 (<= Training_Error_Threshold 或 Epoch 满)"]
    FIT --> CT["Detect_Anomalies_ComputeThresholds"]
    CT --> SV["更新默认双阈值并 _Save 写回两份 serialized_item"]
    M -->|"推理 (主过程)"| LD["按需 _Load 模型与阈值"]
    LD --> ROI["合并 ROI 与 Processing_Region"]
    ROI --> INF["执行推理获取异常图与分值"]
    INF --> OUT1["阈值分割 Anomaly_Region 与 Anomaly_Detected"]
    INF --> HM{"Show_Heatmap=1?"}
    HM -- "是" --> DH["Detect_Anomalies_DrawHeatmap"]
    HM -- "否" --> PASS["Displayed_Image 保留原图"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `11` 个过程签名全集（均为 `public`，过程体 `<xb>` 加密）

| 过程名 | `io` | `oo` | `ic` | `oc` |
| :--- | :--- | :--- | :--- | :--- |
| `Detect_Anomalies` | `Image`, `Processing_Region` | `Anomaly_Region`, `Heatmap`, `Displayed_Image` | `ToolHandle`, `ROI`, `Show_Heatmap`, `Anomaly_Region_Threshold`, `Anomaly_Score_Threshold`, `Processing_Unit`, `Precision` | `Anomaly_Detected`, `Anomaly_Score`, `Used_Processing_Unit`, `Precision_Data_Type` |
| `Detect_Anomalies_ComputeThresholds` | — | — | `DLModelHandle`, `DLSamples` | `AnomalyRegionThreshold`, `AnomalyScoreThreshold` |
| `Detect_Anomalies_DrawHeatmap` | `Anomaly_Image` | `Heatmap` | — | — |
| `Detect_Anomalies_Info` | — | — | — | `Version`, `Configuration`, `Training` |
| `Detect_Anomalies_Init` | — | — | `ToolHandle` | — |
| `Detect_Anomalies_Load` | — | — | `ToolHandle`, `SerializedItems` | — |
| `Detect_Anomalies_Save` | — | — | `ToolHandle` | `SerializedItems` |
| `Detect_Anomalies_Train` | — | — | `ToolHandle`, `Training_Image_Width`, `Training_Image_Height`, `Percentage_of_Pixels`, `Model_Size`, `Image_Complexity`, `Maximum_Number_of_Epochs`, `Training_Error_Threshold`, `Regularization_Noise` | `Training_Error`, `Anomaly_Region_Threshold_Out`, `Anomaly_Score_Threshold_Out` |
| `Detect_Anomalies_Train_RemoveData` | — | — | `ToolHandle`, `DataIndex` | — |
| `Detect_Anomalies_Train_UpdateData` | `Training_Image` | — | `ToolHandle`, `DataIndex`, `Sample_Type` | — |
| `Detect_Anomalies_UpdateParams` | `Image`, `Processing_Region` | — | `ToolHandle`, `UpdatedParameterName`, `ROI`, `Show_Heatmap`, `Anomaly_Region_Threshold`, `Anomaly_Score_Threshold`, `Processing_Unit`, `Precision` | `Processing_Unit_Out`, `Precision_Out` |

> 注：`DLModelHandle` 与 `DLSamples` 为 `.mvtool` 公开辅助过程的句柄/字典参数名（非 PE 导出函数）。

### 3.2 主过程与训练过程关键参数全矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 归属 | 端口名 | Creator 中文名（含错译原样记录） | 类型 / 语义 | 默认值 / 范围 / 枚举 |
| :---: | :--- | :--- | :--- | :--- |
| 主 `io` | `Image` | `图像` | `image(byte)` | 单通道声明（`multichannel=false`） |
| 主 `io` | `Processing_Region` | `处理区域` | `region` | 与 `ROI` 联合限定处理域 |
| 主 `ic` | `Show_Heatmap` | `显示热图` | `integer` / `condition` | `1` |
| 主 `ic` | `Anomaly_Region_Threshold` | **`异常区域阙值`** | `real` | `0.5`，`[0.0, 1.0]` |
| 主 `ic` | `Anomaly_Score_Threshold` | **`异常匹配度阙值`** | `real` | `0.5`，`[0.0, 1.0]` |
| 主 `ic` | `Processing_Unit` | **`处理设备`**（他工具多为`处理单位`） | `string` / `processing_unit` | 枚举含 `auto` |
| 主 `ic` | `Precision` | `精度` | `string` / `model_precision` | `float32`，`{float32, float16}` |
| 主 `oc` | `Anomaly_Detected` | `有异常` | `integer` / `condition` | `0` 或 `1` |
| 主 `oc` | `Anomaly_Score` | `异常匹配度` | `real` | — |
| 训 `ic` | `Training_Image_Width` / `Height` | `图像宽度` / `图像高度` | `integer` | `480`，`[32, 1024]`（须 32 倍数） |
| 训 `ic` | `Percentage_of_Pixels` | **`图像分数`**（手册称`像素百分比`） | `real` | `0.25`，`[0.0, 1.0]` |
| 训 `ic` | `Model_Size` | **`初始模型`** | `string` | `medium`，`{medium, large}` |
| 训 `ic` | `Image_Complexity` | `复杂性` | `integer` | `15`，`[5, 30]` |
| 训 `ic` | `Maximum_Number_of_Epochs` | `最大轮次数量` | `integer` | `15`，`[1, 1000]` |
| 训 `ic` | `Training_Error_Threshold` | **`错误阙值`** | `real` | `0.001`，`[0.0, 1.0]` |
| 训 `ic` | `Regularization_Noise` | **`规则噪点`** | `real` | `0.0`，`[0.0, 1.0]` |
| 训 `ic` | `Sample_Type` | `样本类型` | `string` | `good`，`{good(良), bad(差)}` |
| 训 `oc` | `Training_Error` | `训练错误` | `real` | 持久化于 `serialized_item_1` |
| 训 `oc` | `Anomaly_Region_Threshold_Out` | **`异常区域阙值偏差`** | `real` | `[0.0, 1.0]` |
| 训 `oc` | `Anomaly_Score_Threshold_Out` | **`异常匹配度阙值异常`** | `real` | `[0.0, 1.0]` |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（训练、保存、加载与帧推理全生命周期）

```mermaid
sequenceDiagram
    participant Host as "merlic_creator / rte"
    participant MVT as "Detect_Anomalies.mvtool"
    participant DL as "halconcpp / dl_*.hdpl"
    Host->>MVT: "_Info() / _Init(ToolHandle)"
    opt "打开既有工程"
        Host->>MVT: "_Load(ToolHandle, serialized_item_0..1)"
        MVT->>DL: "恢复 HDLMODEL 与 Training_Error"
    end
    opt "训练模式"
        Host->>MVT: "_Train_UpdateData(Image, idx, good/bad)"
        Host->>MVT: "_Train_RemoveData(idx) (可选)"
        Host->>MVT: "_Train(width, height, pct, size, ...)"
        MVT->>DL: "TrainDlModelAnomalyDataset"
        MVT->>MVT: "_ComputeThresholds(DLModelHandle, DLSamples)"
        MVT-->>Host: "Training_Error + 推荐双阈值"
        Host->>MVT: "_Save(ToolHandle)"
        MVT-->>Host: "serialized_item_0..1"
    end
    Host->>MVT: "_UpdateParams(...)"
    loop "每帧推理"
        Host->>MVT: "Detect_Anomalies(Image, Processing_Region, ...)"
        MVT->>DL: "ApplyDlModel + 可选 _DrawHeatmap"
        MVT-->>Host: "Anomaly_Region / Heatmap / Detected / Score"
    end
```

---

## 4. 特殊机制：双文件序列化解码对比

外层均为 `16` B `HSerializedItem` 封包（`hUXhX}\x13"` + `uint64` BE 长度）：

| 示例 `.mvapp`（体积） | 专属训练图 `.hobj` | `serialized_item_0`（`HDLMODEL`） | `serialized_item_1`（`HTUP` BE `f64`） |
| :--- | :---: | :--- | :--- |
| `classify_and_inspect_wood.mvapp`（`101,221,193` B） | `33` 张（`840,935` B/张） | `96,875,466` B（sha `753aa6cda40dcc2a`） | `38` B = **`0.00215440065372869`** == `Training_Error` |
| `detect_anomalies_of_bottles.mvapp`（`109,460,602` B） | `26` 张（`~3.0 MB`/张） | `96,875,466` B（sha `0a78ccc1860b5aaa`） | `38` B = **`0.000837494976109101`** == `Training_Error` |

---

## 5. 官方示例工程拆解（`2 / 37`）

- **`classify_and_inspect_wood.mvapp`**：`#65.Image` → `#66 Detect_Anomalies`（`224×224`, `pct=0.5`, `medium`, `Anomaly_Detected=1`, `Score=0.1893`, `359.64 ms` on `Quadro P400`），与 `#67 Classify_Image` 并联。
- **`detect_anomalies_of_bottles.mvapp`**：`82:Acquire_Image_From_File` → `83:Determine_Alignment_With_Matching` (`67.96 ms`) → `84:Align_Image` (`1.71 ms`) → `85:Detect_Anomalies`（`320×320`, `pct=0.5`, `medium`, `Anomaly_Detected=1`, XML 存档 `Score=0.3089` / `350.14 ms` on `Quadro P400`，本机实测 `Score=0.313...` / **`78.33 ms`**）。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子与明文辅助（经 REA 导出表 / `.hdpl` 核验）

| 符号 / 过程 | 所属模块与证据 | 推断用途 |
| :--- | :--- | :--- |
| `HDlModel::TrainDlModelAnomalyDataset` | `halconcpp.dll`（`ev_e6de4b7c...`） | 异常检测训练入口 |
| `HDlModel::ApplyDlModel` / `HDlModel::OptimizeDlModelForInference` | `halconcpp.dll`（`ev_e6de4b7c...`） | 前向推理与推理优化 |
| `compute_dl_anomaly_thresholds` / `threshold_dl_anomaly_results` | `tools\.internal\dl\dl_evaluation.hdpl`（明文） | 阈值标定与分割 |
| `apply_colorscheme_on_gray_value_image` | `tools\.internal\dl\dl_visualization.hdpl`（明文） | 热图伪彩渲染 |
| `HDLModuleGetSymbol` | `halcondl.dll`（`ev_8007f38b...`） | DL 算子内部模块分发 |

### 6.2 双语手册 / `quick_info` / `.qm` / 26.10 RN 对账表 `[观测事实]`

| 核对维度 | 实测结论 |
| :--- | :--- |
| **26.10 `release_notes.html` 专项修复** | 修复了当 **`Anomaly Region Threshold` 或 `Anomaly Score Threshold` 被定义为 MVApp 参数并由 MERLIC RTE 修改**（如切换配方）时，**本工具不执行推理**的严重缺陷；另含 AI² OpenVINO `21.5.5.4` / TensorRT `25.11.4.0` 与 TensorRT 显存不足崩溃提示 |
| **`tools_zh_CN.qm` 错译/错字（`37` 词条）** | **`5` 处 `阙` 错字**：`异常区域阙值`、`异常区域阙值偏差`、`异常匹配度阙值`、`异常匹配度阙值异常`、`错误阙值`；另 `Percentage_of_Pixels => 图像分数`、`Model_Size => 初始模型`、`Processing_Unit => 处理设备`（其余 5 个 A3 工具均译 `处理单位`）、`Regularization_Noise => 规则噪点`；`float16`/`float32` 留空直通英文 |
| **双语手册与 `quick_info`** | 均列 `2` 份示例（与 `2/37` 一致）；手册 `zh-cn` 正确使用 `阈值` 与 `像素百分比`（与 `.qm` 错字形成对照） |
| **`Tool_State` 专属词条** | `.qm` 命中 `“异常区域阈值”须大于等于 0。`（唯一 DL 专属 `Tool_State` 译文） |

---

## 7. 排错指南（`Tool_State`）与工程最佳实践

1. **RTE 改配方阈值后不推理**：26.10.0 已修复该缺陷；若对接老版本部署包须升级至 >=26.10.0。
2. **输入务必先对齐**：`Detect_Anomalies` 依赖空间位置一致性，产线上应像 `detect_anomalies_of_bottles.mvapp` 一样前置 `Determine_Alignment_With_Matching` + `Align_Image`。
3. **训练分辨率与 `Regularization_Noise`**：宽高必须为 `32` 的倍数；若训练失败可适当提高 `Regularization_Noise`（`0.0..1.0`）；注意区分 `.qm` UI 误译的 `图像分数` 实为像素采样比例 `Percentage_of_Pixels`。
4. **切忌混淆两个“阈值异常”标签**：右侧训练输出 **`异常区域阙值偏差`** / **`异常匹配度阙值异常`** 实为推荐阈值输出 `*_Threshold_Out`，并非报错。
