# `Classify_Image`（分类图像）逆向分析与技术说明

> **工具源文件**：`Classify_Image.mvtool`（`20,453` B，SHA-256 `6f7dcca594b357227259ede7a072c1e80c3936942af5ce1fa2039315983f85c3`，`halcon_version="26.05.0.1"`，`5` 个过程，全部 `<xb>` 加密未解密）  
> **官方示例命中**：`2 / 37`｜**所属分类**：处理 → 深度学习 — AI｜**总览与底座**：[深度学习AI族工具总览与HDLMODEL模型体系专题解析.md](../深度学习AI族工具总览与HDLMODEL模型体系专题解析.md) ｜ [G4.2 推理底座](../../../../通用/GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约（`5` 过程 / `5` `<xb>`、`18` 主过程端口 `<docu>` 元数据完整）与 `tools_zh_CN.qm`（`25` 词条）。
  - REA `inspect_artifact` 归档证据：`classify_pills.mvapp`（parent `ev_5b1492e6a9642e2f51ce7f1a4979d2069662b0ab51a0c17a667bca72252d5e35`，summary `ev_dcc0fe665b20b538ff774db90055678bf732446b5992f084f2662231708960cd`）；复用 DL/HALCON DLL 导出证据（详见 [REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)）。
  - 官方双语手册（`classify_image.html`）、`quick_info`（`en-us` / `zh-cn`）与 `help\release_notes\release_notes.html`（26.10.0 AI² 修订与已知问题）。
  - 实机 Creator UIA / `PrintWindow` 截图（`p6_1_cls_s1.png`，`198` 节点，`40.94 毫秒`）。
- **`[机制级推断]`**：基于过程签名、`tools\.internal\dl\*.hdpl` 明文过程（如 `gen_dl_model_classification_heatmap`、`add_dl_out_of_distribution_data`）与 REA 核验过的 `halconcpp.dll` 导出符号推断内部调用链。
- **`[未知项]`**：`5` 段 `<xb>` 加密过程体未解密；未在本机实测带 Out-of-Distribution（OOD）扩展的分类器、`Show_Heatmap=1` 渲染态、以及 `OpenVINO(TM)` / `TensorRT(TM)` 加速器切换与 `float16` 优化。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 管理工具卡片、模型文件选择、参数联动、`Processing_Unit` 枚举与结果面板显示 |
| **桥接层** | `hdevenginecpp.dll` | 载入并执行 `.mvtool` 公开过程（`ev_3fc52438...`） |
| **工具契约层** | `Classify_Image.mvtool`（`5` 过程） | 封装模型加载、推理、Top-K 截断（`select_k_top_results`）、热图与 OOD 输出 |
| **明文辅助层** | `tools\.internal\dl\*.hdpl` | 提供分类热图生成、预处理与数据集工具（如 `dl_evaluation.hdpl`） |
| **推理与 AI² 层** | `halcon.dll` / `halconcpp.dll` / `halcondl.dll` / `hAI2*` | 句柄分发（`HDLModuleGetSymbol`）、推理（`HDlModel::ApplyDlModel`）、TensorRT `25.11.4.0` 与 OpenVINO `21.5.5.4` |

#### 图 ①：架构图（宿主、桥接、工具与 AI² 推理分层）

```mermaid
flowchart LR
    HOST["merlic_creator.exe / merlic_rte.exe"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Classify_Image.mvtool (5 过程 / 5 xb)"]
    MVT --> HDPL["tools/.internal/dl/*.hdpl (明文辅助)"]
    MVT --> HCPP["halconcpp.dll (HDlModel)"]
    HCPP --> HC["halcon.dll (HHandleTypeDLModelRef)"]
    HC --> HDL["halcondl.dll (HDLModuleGetSymbol)"]
    HDL --> AI2["hAI2ibTensorRT.dll / hAI2ibOpenVINOLoader.dll"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
使用预训练深度学习分类器（`.hdl`，`HDLMODEL` `00 02 00 03`）将整幅输入图像归入一组预定义类别，输出按置信度降序排列的 Top-K 类名、置信度、类 ID、可选决策热图及（扩展模型下的）OOD 分布外分值。

### 2.2 MERLIC Creator 实景界面

#### 图 1：`classify_pills.mvapp` 中 `Classify_Image` 运行实景

![Classify_Image 运行于 classify_pills.mvapp 的药片缺陷分类界面](./images/p6_1_cls_s1.png)

- **实测要点**：节点名 `Classify Pill (分类图像)`，模型路径为 `examples\models\pill_classifier.hdl`，`显示热图=0`，`检测到的类数量=3`；底栏实测 `检测到的类=[ginseng-cont...`、`置信度=[1.0; 8.69317...`、`工具状态=[0; 确定]`；下游直连 `Extract Pill Na... (评估表达式)`；状态栏实测耗时 **`40.94 毫秒`**。

### 2.3 核心约束、预处理限制与热图/OOD 机理

- **模型预处理硬约束**：在 MVTec HALCON 自训分类器时，须保持 **`NormalizationType = "none"`** 与 **`DomainHandling = "full_domain"`**（建议使用 MVTec Deep Learning Tool 导出）。
- **Top-K 截断机制**：`Number_of_Detected_Classes` 枚举 `{0,1,2,3,4,5}`（默认 `1`）；设为 `0` 时返回**全部**类别（与 `All_Classes` 等长），仅影响输出元组裁剪，不改变前向推理计算量。
- **AI² 热图互斥**：当 `Processing_Unit` 选择 `OpenVINO(TM)` 或 `TensorRT(TM)` 前缀设备时，即使 `Show_Heatmap=1`，热图也被禁用（`Heatmap` 与 `Displayed_Image` 不叠加决策热图）。
- **OOD 检测（HALCON 24.11+ 扩展）**：普通分类器下 `Out_of_Distribution_Threshold` 置灰不可编辑且 `Out_of_Distribution_Score` 为空；扩展 OOD 的分类器可在 `[0.0, 1.0]` 微调阈值，超阈时标记样本为分布外异常。

#### 图 ②：原理图（分类模型容器、Top-K 与 OOD/热图支路）

```mermaid
flowchart LR
    MOD["classifier.hdl\n(HDLMODEL 00 02 00 03)"] --> PRE["预处理约束\nnone / full_domain"]
    IMG["输入 Image"] --> PRE
    PRE --> INF["CNN 前向推理\n(softmax 概率向量)"]
    INF --> TOPK["select_k_top_results\n(K=1..5, K=0 返回全部)"]
    INF --> HM{"Show_Heatmap=1\n且非 AI2 加速器?"}
    HM -- "是" --> HMAP["生成决策热图 Heatmap"]
    HM -- "否" --> NOHM["跳过热图"]
    INF --> OOD{"模型含 OOD 扩展?"}
    OOD -- "是" --> SCORE["输出 OOD 分值 vs 阈值"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（主推理与参数校验分支）

```mermaid
flowchart TD
    S["接收 Image 与 Classifier_File"] --> CHK{"模型文件有效且\n处理单元可用?"}
    CHK -- "否" --> ERR["置 Tool_State 错误码并中止"]
    CHK -- "是" --> INIT{"参数或设备变更?"}
    INIT -- "是" --> OPT["加载或优化模型 (float32/float16)"]
    INIT -- "否" --> RUN["执行前向推理"]
    OPT --> RUN
    RUN --> HMK{"Show_Heatmap=1 且非 AI2?"}
    HMK -- "是" --> GH["生成 Heatmap 与叠加 Displayed_Image"]
    HMK -- "否" --> PASS["Displayed_Image 保留原图"]
    GH --> SEL["按 Number_of_Detected_Classes 截断"]
    PASS --> SEL
    SEL --> OODK["若支持 OOD 则对比阈值"]
    OODK --> OUT["输出类名/置信度/ID/训练尺寸/设备/精度"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `5` 个过程签名全集（均为 `public`，过程体 `<xb>` 加密）

| 过程名 | `io` | `oo` | `ic` | `oc` |
| :--- | :--- | :--- | :--- | :--- |
| `Classify_Image` | `Image` | `Heatmap`, `Displayed_Image` | `ToolHandle`, `Classifier_File`, `Show_Heatmap`, `Out_of_Distribution_Threshold`, `Processing_Unit`, `Precision`, `Number_of_Detected_Classes` | `Detected_Classes`, `Confidences`, `Detected_Class_IDs`, `All_Classes`, `All_Class_IDs`, `Training_Image_Width`, `Training_Image_Heigth`, `Used_Processing_Unit`, `Precision_Data_Type`, `Out_of_Distribution_Score` |
| `Classify_Image_Info` | — | — | — | `Version`, `Configuration`, `Training` |
| `Classify_Image_Init` | — | — | `ToolHandle` | — |
| `Classify_Image_UpdateParams` | — | — | `ToolHandle`, `UpdatedParameterName`, `Classifier_File`, `Out_of_Distribution_Threshold`, `Processing_Unit`, `Precision` | `Processing_Unit_Out`, `Precision_Out`, `Out_of_Distribution_Threshold_Out` |
| `select_k_top_results` | — | — | `DLResult`, `Number_of_Detected_Classes` | `Detected_Classes`, `Confidences` |

> 注：`select_k_top_results` 的入参 `DLResult` 为 `.mvtool` 过程参数名（非 PE 导出算子符号）。

### 3.2 主过程输入参数与输出结果全矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 端口名 | Creator 中文名 | 类型 / 语义类型 | 默认值 / 范围 / 枚举 | 备注 |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `io` | `Image` | `图像` | `image` | — | 输入图像 |
| `ic` | `ToolHandle` | `ToolHandle` | `integer` / `tool_handle` | — | 宿主工具句柄 |
| `ic` | `Classifier_File` | `分类器文件` | `string` / `filename.model` | `file_ext=hdl`, `multivalue=false` | `.hdl` 分类模型 |
| `ic` | `Show_Heatmap` | `显示热图` | `integer` / `condition` | `1`（`0` 关 / `1` 开） | AI² 模式下失效 |
| `ic` | `Out_of_Distribution_Threshold` | `Out-of-Distribution 阈值` | `real` / `real` | `0.0`，`[0.0, 1.0]` | 仅 OOD 扩展模型可编辑 |
| `ic` | `Processing_Unit` | `处理单位` | `string` / `processing_unit` | 枚举含 `auto` | 自动优先 >=4 GB 显存 GPU |
| `ic` | `Precision` | `精度` | `string` / `model_precision` | `float32`，`{float32, float16}` | `.qm` 留空直通英文 |
| `ic` | `Number_of_Detected_Classes` | `检测到的类数量` | `integer` / `number` | `1`，`{0,1,2,3,4,5}` | `0` 返回全部类 |
| `oo` | `Heatmap` | `热图` | `image` | — | 决策关键区域热力图 |
| `oo` | `Displayed_Image` | `显示的图像` | `image` | — | 原图或热图叠加图 |
| `oc` | `Detected_Classes` | `检测到的类` | `string` | — | 按置信度降序 |
| `oc` | `Confidences` | `置信度` | `real` | — | 与 `Detected_Classes` 对齐 |
| `oc` | `Detected_Class_IDs` | `检测到的类 ID` | `integer` | — | 对应类别 ID |
| `oc` | `All_Classes` | `所有类` | `string` | — | 模型内全部类别 |
| `oc` | `All_Class_IDs` | `所有类 ID` | `integer` | — | 全部类别 ID |
| `oc` | `Training_Image_Width` | `训练图像宽度` | `integer` / `number` | — | 模型训练输入宽 |
| `oc` | **`Training_Image_Heigth`** | `训练图像高度` | `integer` / `number` | — | **全链路拼写错误（`Heigth`）** |
| `oc` | `Used_Processing_Unit` | `已使用处理单元` | `string` | — | 实际执行设备名 |
| `oc` | `Precision_Data_Type` | `精度数据类型` | `string` | — | 实际优化数据类型 |
| `oc` | `Out_of_Distribution_Score` | `Out-of-Distribution 分数值` | `real` | `[0.0, 1.0]`，`values=0` | 非 OOD 模型返回空 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无 `_Finalize` / 无 `_Save`/`_Load` / 无 `_Mouse*` 生命周期）

```mermaid
sequenceDiagram
    participant Host as "merlic_creator / rte"
    participant Eng as "hdevenginecpp.dll"
    participant MVT as "Classify_Image.mvtool"
    participant DL as "halconcpp / halcondl / AI2"
    Host->>Eng: "加载工具元信息"
    Eng->>MVT: "Classify_Image_Info()"
    MVT-->>Host: "Version / Configuration / Training"
    Host->>Eng: "实例化工具节点"
    Eng->>MVT: "Classify_Image_Init(ToolHandle)"
    Host->>Eng: "变更模型/设备/精度/OOD 阈值"
    Eng->>MVT: "Classify_Image_UpdateParams(...)"
    MVT->>DL: "加载并验证/优化模型"
    MVT-->>Host: "回写 Processing_Unit_Out / Precision_Out / OOD_Threshold_Out"
    loop "每帧执行 (F5 / F6 / RTE)"
        Host->>Eng: "触发主推理"
        Eng->>MVT: "Classify_Image(Image, ...)"
        MVT->>DL: "前向推理 + 可选热图"
        MVT->>MVT: "select_k_top_results(DLResult, K)"
        MVT-->>Host: "Heatmap / Displayed_Image / 类 / 置信度 / OOD 分值"
    end
```

---

## 4. 特殊机制：外部模型 vs 训练态工具与 `HDLMODEL` 版本

- `Classify_Image` 无内置训练、无 `_Save`/`_Load`、无 `_Finalize`、无 `_Mouse*`，仅引用外部 `.hdl` 文件。
- 磁盘实测 `3` 份分类模型（`dl\pretrained_dl_classifier_resnet50.hdl` `95.25 MB`、`pill_classifier.hdl` `3.02 MB`、`wood_classifier.hdl` `3.01 MB`）的 `HDLMODEL` 头部 bytes `8..19` 均为 **`00 02 00 01 00 02 00 06 / 00 02 00 03`**（容器版本 `0x06`，子任务码 `0x03`）。

---

## 5. 官方示例工程拆解（`2 / 37`）

| 示例 `.mvapp` | 大小 / REA 证据 | 流程连线 | 模型与核心实证 |
| :--- | :--- | :--- | :--- |
| `classify_pills.mvapp` | `217,926` B<br>`ev_5b1492e6...` / `ev_dcc0fe66...`（`5→5` 节点） | `72:Acquire_Image_From_File` → `73:Classify_Image` → `74:Evaluate_Expression` | `pill_classifier.hdl`（`3,022,529` B，9 类，`196×196`）；`Show_Heatmap=0`、`K=3`；XML 存档 `9.645 ms` (`Quadro P400`)，本机实测 `40.94 ms` |
| `classify_and_inspect_wood.mvapp` | `101,221,193` B（按计划跳过全包哈希，流式 XML） | `#65.Image` 并联 `#67 Classify Wood` 与 `#66 Detect_Anomalies` | `wood_classifier.hdl`（`3,005,175` B，3 类 `Maple/Ash/Cherry Tree`，`48×48`）；`Cherry Tree` (`0.9980`)，`288.686 ms` |

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子与导出符号（经 `audit_halcon_exports.json` / REA 核验）

| 符号 / API | 所属二进制与证据 | 推断用途 |
| :--- | :--- | :--- |
| `HDlModel::ApplyDlModel` | `halconcpp.dll`（`ev_e6de4b7c...`） | 分类模型前向推理 |
| `HDlModel::ReadDlModel` / `HDlModel::GetDlModelParam` / `HDlModel::SetDlModelParam` | `halconcpp.dll`（`ev_e6de4b7c...`） | 加载 `.hdl` 并读写元信息与运行参数 |
| `HDlModel::OptimizeDlModelForInference` | `halconcpp.dll`（`ev_e6de4b7c...`） | 按 `Processing_Unit` / `Precision` 优化推理 |
| `HDlDevice::QueryAvailableDlDevices` | `halconcpp.dll`（`ev_e6de4b7c...`） | 枚举可用 CPU / GPU / AI² 设备 |
| `HHandleTypeDLModelRef` / `HIODLMODEL_MAGIC_BYTES` | `halcon.dll`（`ev_5e4c1251...`） | DL 模型句柄与 `HDLMODEL` 魔数注册 |
| `HDLModuleGetSymbol` | `halcondl.dll`（`ev_8007f38b...`） | 内部 DL 模块符号分发 |

### 6.2 双语手册 / `quick_info` / `.qm` / 26.10 RN 对账表 `[观测事实]`

| 核对维度 | 实测结论 |
| :--- | :--- |
| **双语手册（`classify_image.html`）** | `en-us` 与 `zh-cn` 均列 `2` 份示例（与 `2/37` 一致），均清楚说明 `NormalizationType="none"`、`DomainHandling="full_domain"`、OOD 扩展（HALCON 24.11+）与 AI² 下热图禁用 |
| **`quick_info`（`en-us` / `zh-cn`）** | 一致说明 Top-K、`K=0` 返回全部及 AI² 前缀；无错引示例 |
| **`tools_zh_CN.qm`（`25` 词条）** | 源键 **`Training_Image_Heigth`**（拼写错，固化于全链路，中文显示正确为 `训练图像高度`）；`float16` / `float32` 留空直通英文；`Processing_Unit` 译 **`处理单位`** |
| **26.10 `release_notes.html`** | 未单独点名 `Classify_Image`；通用 DL 条目包含：修复处理单元无法设置时未置 `Tool_State` 错误、OpenVINO `21.5.5.4` / TensorRT `25.11.4.0`、以及 TensorRT 显存不足可能崩溃的已知问题 |

---

## 7. 排错指南（`Tool_State`）与工程最佳实践

- **常见排查清单**：
  1. **无法加载 `.hdl` 或推理异常**：核实模型是否用 `NormalizationType="none"` 与 `DomainHandling="full_domain"` 训练；若使用 HALCON 自训 OOD 模型，确认版本 `>= 24.11`。
  2. **开启 `Show_Heatmap=1` 但无热图输出**：检查 `Processing_Unit` 是否选中了 `TensorRT(TM)` 或 `OpenVINO(TM)` 设备；如需热图须切回标准 GPU/CPU。
  3. **`TensorRT(TM)` 闪退风险（26.10 已知问题）**：模型所需显存大于 GPU 可用显存时可能直接崩溃，切换设备前务必确认空闲显存裕量（`自动` 模式仅选取空闲显存 >= 4 GB 的 GPU）。
  4. **下游表达式引用端口名**：注意历史拼写错误 **`Training_Image_Heigth`**（`th` 而非 `ht`），直接连线或脚本引用时必须按真实端口名书写。
