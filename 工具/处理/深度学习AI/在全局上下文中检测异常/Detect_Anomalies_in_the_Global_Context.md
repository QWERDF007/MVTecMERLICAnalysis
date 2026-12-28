# `Detect_Anomalies_in_the_Global_Context`（在全局上下文中检测异常）逆向分析与技术说明

> **工具源文件**：`Detect_Anomalies_in_the_Global_Context.mvtool`（`29,680` B，SHA-256 `1fa8589b2caeaf7a2d4135588b09a13f9b4997306ed12e5d38fea8c383bc39f6`，`halcon_version="26.05.0.1"`，`6` 个过程，全部 `<xb>` 加密未解密）  
> **官方示例命中**：`1 / 37`｜**所属分类**：处理 → 深度学习 — AI｜**总览与底座**：[深度学习AI族工具总览与HDLMODEL模型体系专题解析.md](../深度学习AI族工具总览与HDLMODEL模型体系专题解析.md) ｜ [G4.2 推理底座](../../../../通用/GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约（`6` 过程 / `6` `<xb>`、`17` 主过程端口 `<docu>` 完整，含冗余公开过程 `select_k_top_results`）与 `tools_zh_CN.qm`（`32` 词条）。
  - REA `inspect_artifact` 归档证据：`detect_anomalies_of_bottles_in_the_global_context.mvapp`（parent `ev_f8f0219728c230507362c48e343a7eb8e15dc5cc19ee44156bd5e0fa99c773ea`，summary `ev_9d5114d1bd37d1afaad772abb7d4211eccb4841d8fe3da98aa35a13ad5b3795e`）；复用 DL/HALCON DLL 导出证据（详见 [REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)）。
  - 官方双语手册（`detect_anomalies_in_the_global_context.html`）、`quick_info`（`en-us` / `zh-cn`，实锤两者均错引 `detect_anomalies_of_bottles.mvapp`）与 26.10.0 `release_notes.html`。
  - 实机 Creator UIA / `PrintWindow` 截图（`p6_2_gc_s1.png`，`201` 节点，现场复现 `Tool_State=99`，`63.47 毫秒`）。
- **`[机制级推断]`**：`Read_MetaData_From_Model` 及后处理参数与明文库 `tools\.internal\dl\dl_anomaly_postprocessing.hdpl`（`HALCON 22.05.0.1`）及 `dl_training.hdpl` 中 `*_dl_gc_anomaly_*` 过程高度对应。
- **`[未知项]`**：`6` 段 `<xb>` 加密过程体未解密；未实机切换 `Subnetwork=local/global` 或 `Use_Internal_Data_of_Model=thresholds/regions/none` 比较耗时与检出差异。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 呈现手动 ROI、模型内嵌区域遮罩、四态数据覆盖开关与 `Tool_State=99` 告警提示 |
| **桥接层** | `hdevenginecpp.dll` | 调度 `.mvtool` `6` 个公开过程（`ev_3fc52438...`） |
| **工具契约层** | `Detect_Anomalies_in_the_Global_Context.mvtool` | 读取模型元数据、按四态开关仲裁阈值/区域、执行双子网络推理与面积/容差后处理 |
| **明文辅助层** | `dl_anomaly_postprocessing.hdpl` / `dl_training.hdpl` | 提供后处理参数读取（`get_dl_anomaly_postprocess_params_from_model`）与全局上下文分数归一化 |
| **推理与 AI² 层** | `halcon.dll` / `halconcpp.dll` / `halcondl.dll` / `hAI2*` | 模型推理（`HDlModel::ApplyDlModel`）、模块分发与 TensorRT/OpenVINO 加速 |

#### 图 ①：架构图（外部 GC 模型、元数据覆盖与 AI² 分层）

```mermaid
flowchart LR
    MOD["bottles_gc_anomaly_detector.hdl\n(HDLMODEL 00 02 00 08)"] --> MVT["Detect_Anomalies_in_the_Global_Context.mvtool\n(6 过程 / 6 xb)"]
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"] --> MVT
    MVT --> AP["dl_anomaly_postprocessing.hdpl\n(HALCON 22.05.0.1)"]
    MVT --> HCPP["halconcpp.dll (HDlModel)"]
    HCPP --> HDL["halcondl.dll (HDLModuleGetSymbol)"] --> AI2["hAI2ibTensorRT / hAI2ibOpenVINOLoader"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
使用大数据集预训练的外部全局上下文异常检测模型（`HDLMODEL` `00 02 00 08`），协同 **Local 子网络（结构异常）** 与 **Global 子网络（逻辑异常）** 检测划痕污染及数量/位置/贴标错误。

### 2.2 MERLIC Creator 实景界面

#### 图 1：`detect_anomalies_of_bottles_in_the_global_context.mvapp` 实机界面与 `Tool_State=99`

![Detect_Anomalies_in_the_Global_Context 现场复现 Tool_State 99 与双区域叠加实景](./images/p6_2_gc_s1.png)

- **实测要点**：`使用模型的内部数据=全部`、`显示热图=1`；画面叠加用户绘制的**蓝色圆 ROI**、模型内嵌**蓝色矩形遮罩**及瓶身缺损处的**橙红热力图**；底栏实测 `有异常=1`、`异常匹配度=1.2434115`、**`工具状态=[99; 目前，通过...`**；状态栏实测耗时 **`63.47 毫秒`**。

### 2.3 双子网络与四态内部数据覆盖机理

- **`Subnetwork`（`{all, local, global}`）**：`local` 聚焦小斑块结构异常（划痕、裂纹、污点）；`global` 捕获整图逻辑约束违背（少件、错放、贴错标签）；仅选单个子网络可缩短推理耗时与显存需求。
- **`Use_Internal_Data_of_Model`（四态仲裁）**：

| 取值 | 模型阈值（`4` 项） | 模型区域 | 手动 ROI | UI 行为 |
| :--- | :---: | :---: | :---: | :--- |
| **`all`**（默认） | 采用（锁定） | 采用 | **忽略（触发 `Tool_State=99`）** | 4 个阈值置灰 |
| **`thresholds`** | 采用（锁定） | 忽略 | **生效** | 4 个阈值置灰 |
| **`regions`** | 忽略 | 采用 | **忽略** | 阈值可编辑 |
| **`none`** | 忽略 | 忽略 | **生效** | 阈值可编辑 |

#### 图 ②：原理图（Local/Global 双子网络与四态数据覆盖）

```mermaid
flowchart LR
    MOD["GC 模型 (00 02 00 08)\n内嵌阈值 + 内嵌区域"] --> ARB{"Use_Internal_Data_of_Model"}
    ROI["MERLIC 手动 ROI"] --> ARB
    ARB --> L["Local 子网络\n(局部结构异常)"]
    ARB --> G["Global 子网络\n(全局逻辑异常)"]
    L --> POST["后处理: Score_Tolerance\n+ Minimum_Defect_Area"]
    G --> POST
    POST --> OUT["Anomaly_Region / Used_Region\n/ Anomaly_Score [0..5+] / Detected"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（元数据读取、ROI 冲突告警与后处理分支）

```mermaid
flowchart TD
    S["加载 Model_File 与 Image"] --> META["_Read_MetaData_From_Model"]
    META --> MODE{"Use_Internal_Data_of_Model"}
    MODE -- "all / regions 且存在手动 ROI" --> W99["置 Tool_State=99 告警 (忽略手动 ROI)"]
    MODE -- "thresholds / none" --> USEM["使用 MERLIC 手动 ROI"]
    W99 --> SUB["按 Subnetwork={all,local,global} 推理"]
    USEM --> SUB
    SUB --> POST["应用 Region/Score 阈值、容差与最小缺陷面积"]
    POST --> HM{"Show_Heatmap=1 且非 AI2?"}
    HM -- "是" --> DH["输出叠加 Heatmap"]
    HM -- "否" --> NH["Displayed_Image 保留原图"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `6` 个过程签名全集（均为 `public`，过程体 `<xb>` 加密）

| 过程名 | `io` | `oo` | `ic` | `oc` |
| :--- | :--- | :--- | :--- | :--- |
| `Detect_Anomalies_in_the_Global_Context` | `Image` | `Anomaly_Region`, `Used_Region`, `Heatmap`, `Displayed_Image` | `ToolHandle`, `ROI`, `Model_File`, `Use_Internal_Data_of_Model`, `Anomaly_Region_Threshold`, `Anomaly_Score_Threshold`, `Anomaly_Score_Tolerance`, `Minimum_Defect_Area`, `Show_Heatmap`, `Subnetwork`, `Processing_Unit`, `Precision` | `Anomaly_Detected`, `Anomaly_Score`, `Used_Processing_Unit`, `Precision_Data_Type` |
| `Detect_Anomalies_in_the_Global_Context_Info` | — | — | — | `Version`, `Configuration`, `Training` |
| `Detect_Anomalies_in_the_Global_Context_Init` | — | — | `ToolHandle` | — |
| `Detect_Anomalies_in_the_Global_Context_Read_MetaData_From_Model` | — | — | `DLModelHandle` | `Anomaly_Score_Threshold_Out`, `Anomaly_Region_Threshold_Out`, `Anomaly_Score_Tolerance_Out`, `Minimum_Defect_Area_Out` |
| `Detect_Anomalies_in_the_Global_Context_UpdateParams` | `Image` | — | `ToolHandle`, `UpdatedParameterName`, `ROI`, `Model_File`, `Use_Internal_Data_of_Model`, `Anomaly_Region_Threshold`, `Anomaly_Score_Threshold`, `Anomaly_Score_Tolerance`, `Minimum_Defect_Area`, `Show_Heatmap`, `Subnetwork`, `Processing_Unit`, `Precision` | `Anomaly_Region_Threshold_Out`, `Anomaly_Score_Threshold_Out`, `Minimum_Defect_Area_Out`, `Anomaly_Score_Tolerance_Out`, `Processing_Unit_Out`, `Precision_Out` |
| **`select_k_top_results`** *(冗余遗留)* | — | — | `DLResult`, `Number_of_Detected_Classes` | `Detected_Classes`, `Confidences` |

> 注：参数名 `DLModelHandle`、`DLResult` 为 `.mvtool` 接口定义名（非 PE 导出符号）；`select_k_top_results` 与 `Classify_Image` 完全同名，疑似模板复制未清理。

### 3.2 主过程输入参数与输出结果全矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 端口名 | Creator 中文名 | 类型 / 语义 | 默认值 / 范围 / 枚举 |
| :---: | :--- | :--- | :--- | :--- |
| `io` | `Image` | `图像` | `image` | — |
| `ic` | `ROI` | `ROI` | `roi[mv]` | 在 `all`/`regions` 模式下被忽略 |
| `ic` | `Model_File` | `模型文件` | `filename.model` (`hdl`) | 必选外部模型 |
| `ic` | `Use_Internal_Data_of_Model` | `使用模型的内部数据` | `string` | `all`，`{all, thresholds, regions, none}` |
| `ic` | `Anomaly_Region_Threshold` | **`异常区域阙值`** | `real` | `0.5`，**`[0.0, 5.0]`**（高于 `Detect_Anomalies` 的 `1.0`） |
| `ic` | `Anomaly_Score_Threshold` | **`异常匹配度阙值`** | `real` | `0.5`，**`[0.0, 5.0]`** |
| `ic` | `Anomaly_Score_Tolerance` | `异常匹配度容差` | `real` | `0`，`[0.0, 1.0]` |
| `ic` | `Minimum_Defect_Area` | `最小缺陷面积` | `real` | `0`，`[0.0, 1000.0]`（`_Read_MetaData` 输出未设 `value_max`） |
| `ic` | `Show_Heatmap` | `显示热图` | `condition` | `1` |
| `ic` | `Subnetwork` | `子网络` | `string` | `all`，`{all, local, global}` |
| `ic` | `Processing_Unit` | `处理单位` | `processing_unit` | 枚举含 `auto` |
| `ic` | `Precision` | `精度` | `model_precision` | `float32`，`{float32, float16}` |
| `oo` | `Anomaly_Region` | `异常区域` | `region` | 检测出的异常像素域 |
| `oo` | `Used_Region` | `使用的区域` | `region` | 实际参与评估的搜索区域 |
| `oo` | `Heatmap` / `Displayed_Image` | `热图` / `显示的图像` | `image` | 热图及叠加图 |
| `oc` | `Anomaly_Detected` / `Anomaly_Score` | `有异常` / `异常匹配度` | `condition` / `real` | 整图判据与得分 |
| `oc` | `Used_Processing_Unit` / `Precision_Data_Type` | `已使用处理单元` / `精度数据类型` | `string` | 实际运行后端 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无内置训练、元数据加载与帧推理时序）

```mermaid
sequenceDiagram
    participant Host as "merlic_creator / rte"
    participant MVT as "Detect_Anomalies_in_the_Global_Context.mvtool"
    participant DL as "halconcpp / dl_anomaly_postprocessing"
    Host->>MVT: "_Info() / _Init(ToolHandle)"
    Host->>MVT: "_UpdateParams(Model_File, Use_Internal_Data, ...)"
    MVT->>DL: "加载 GC 模型并优化"
    MVT->>MVT: "_Read_MetaData_From_Model(DLModelHandle)"
    MVT-->>Host: "回写 4 项阈值/面积元数据与设备/精度"
    loop "每帧推理"
        Host->>MVT: "主过程(Image, ROI, Subnetwork, ...)"
        MVT->>DL: "ApplyDlModel + postprocess_dl_anomaly_results"
        MVT-->>Host: "Anomaly_Region / Used_Region / Score / Tool_State (含 99)"
    end
```

---

## 4. 特殊机制：与 `Detect_Anomalies` 核心差异

| 对比项 | `Detect_Anomalies` | `Detect_Anomalies_in_the_Global_Context` |
| :--- | :--- | :--- |
| 模型来源与训练 | 内置训练 + `_Save`/`_Load`（`HDLMODEL` `00 05`→`00 06`） | 外部大数据集预训练 `.hdl`（`00 02 00 08`） |
| 异常类型 | 局部结构异常 | 局部结构 + 全局逻辑异常（`Subnetwork`） |
| 阈值范围 | `[0.0, 1.0]` | **`[0.0, 5.0]`** |
| 额外后处理 | 无 | `Anomaly_Score_Tolerance`、`Minimum_Defect_Area` |
| 手动 ROI 冲突 | 与 `Processing_Region` 取并/交 | `all`/`regions` 下忽略手动 ROI 并置 **`Tool_State=99`** |

---

## 5. 官方示例工程拆解（`1 / 37`）

- **`detect_anomalies_of_bottles_in_the_global_context.mvapp`**（`171,005` B，`ev_f8f02197...` / `ev_9d5114d1...`，`5→5` 节点）：加载 `bottles_gc_anomaly_detector.hdl`（`25,233,574` B），`Use_Internal_Data_of_Model=all`、`Anomaly_Region_Threshold=0.23439227`、`Anomaly_Score_Threshold=0.51197684`、`Subnetwork=all`；XML 存档 `Anomaly_Detected=1`、`Score=1.24341`（`402.565 ms` on `Quadro P400`），本机实测 `63.47 ms`，且因同时存在手动圆 ROI 触发 `Tool_State=99`。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子与明文库

| 符号 / 过程 | 所属模块与证据 | 推断用途 |
| :--- | :--- | :--- |
| `HDlModel::ApplyDlModel` / `HDlModel::GetDlModelParam` | `halconcpp.dll`（`ev_e6de4b7c...`） | 双子网络前向推理与参数读取 |
| `get_dl_anomaly_postprocess_params_from_model` / `postprocess_dl_anomaly_results` | `tools\.internal\dl\dl_anomaly_postprocessing.hdpl`（`22.05.0.1`，明文） | 元数据与面积/容差后处理 |
| `check_dl_gc_anomaly_scores_normalization` / `normalize_dl_gc_anomaly_scores` | `tools\.internal\dl\dl_training.hdpl`（`26.05.0.0`，明文） | 全局上下文归一化配套过程 |
| `HDLModuleGetSymbol` | `halcondl.dll`（`ev_8007f38b...`） | DL 算子分发 |

### 6.2 双语手册 / `quick_info` / `.qm` / 26.10 RN 对账表 `[观测事实]`

| 核对维度 | 实测结论 |
| :--- | :--- |
| **`quick_info` 错引示例（双语均错）** | `en-us` 与 `zh-cn` 均误写参考示例为 **`detect_anomalies_of_bottles.mvapp`**（应为 `detect_anomalies_of_bottles_in_the_global_context.mvapp`） |
| **`tools_zh_CN.qm` 瑕疵（`32` 词条）** | 残留复制粘连词条 **`Classification of images => 图像分类`**；`异常区域阙值` / `异常匹配度阙值`（`阙` 错字）；`float16`/`float32` 留空直通英文；`local => 本地` |
| **冗余 `.mvtool` 过程** | 暴露未使用的 `select_k_top_results`（与 `Classify_Image` 完全一致） |
| **双语手册** | 均正确引用 `1/37` 示例，完整列出四态枚举与 `NormalizationType="none"` / `DomainHandling="full_domain"` 约束 |
| **26.10 `release_notes.html`** | 未直接点名本工具；通用 DL 修复覆盖无法设置处理单元时的错误状态与 AI² 版本/OOM 提示 |

---

## 7. 排错指南（`Tool_State`）与工程最佳实践

1. **`Tool_State=99`（ROI 被忽略）**：原文提示在 `Use_Internal_Data_of_Model` 设为 `all`（默认）或 `regions` 时手动绘制的 ROI 会失效；若需局部掩蔽，须改选 **`thresholds`** 或 **`none`**。
2. **模型内部缺省回退**：若 `.hdl` 未写入 4 项后处理值之一，选 `all`/`thresholds` 时 MERLIC 自动填回默认值。
3. **仅关注结构或逻辑异常**：尝试切换 `Subnetwork=local` 或 `global` 以缩短单帧推理耗时。
4. **预处理与显存边界**：HALCON 自训须保持 `NormalizationType="none"`、`DomainHandling="full_domain"`；使用 `TensorRT(TM)` 时须预留充足 GPU 显存防范 26.10 已知 OOM 崩溃。
