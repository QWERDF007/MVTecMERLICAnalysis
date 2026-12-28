# `Count_With_Deep_Learning`（通过深度学习计数）逆向分析与技术说明

> **工具源文件**：`Count_With_Deep_Learning.mvtool`（`38,589` B，SHA-256 `f44740f36c97a24f724ee1bb4cd0c091d83097f340c55877133c973a641fe730`，`halcon_version="26.05.0.1"`，`11` 个过程，全部 `<xb>` 加密未解密）  
> **官方示例命中**：`1 / 37`｜**所属分类**：处理 → 计数（AI² 批次）｜**总览与底座**：[深度学习AI族工具总览与HDLMODEL模型体系专题解析.md](../../深度学习AI/深度学习AI族工具总览与HDLMODEL模型体系专题解析.md) ｜ [G4.2 推理底座](../../../../通用/GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md) ｜ [常规计数族专题](../计数族工具关联与阈值分割原理专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约（`11` 过程 / `11` `<xb>`、`17` 主过程端口 `<docu>` 完整）与 `tools_zh_CN.qm`（`30` 词条）。
  - REA `inspect_artifact` 归档证据：`count_bottles_with_deep_learning.mvapp`（parent `ev_4b6e199838d5ac68dd5fe37336594fb349d8a9a21597d37d0bc6280e604424f5`，summary `ev_0e30e6054759f0a016ca969bd8490f66834bd9f3a7b9bf3b25dd6eab45c8f356`，`9→9` 唯一节点），含双份 **`6,118,342` B `HDLCOUNT`** 序列化载荷。
  - 官方双语手册（`count_with_deep_learning.html`）、`quick_info`（`en-us` / `zh-cn`）与 26.10.0 `release_notes.html`。
  - 实机 Creator UIA / `PrintWindow` 截图（`p6_5_cdl_s1.png`，`200` 节点，`40.74 毫秒`）。
- **`[机制级推断]`**：对应 `halconcpp.dll` 中 `HDlModelCounting::{Create,Prepare,Apply,Get,Set,Read,Write}DeepCountingModel` 类簇及 `halcon.dll::HHandleTypeDLModelCountingRef`。
- **`[未知项]`**：`11` 段 `<xb>` 加密过程体未解密；`serialized_item_0`（偏移 `0x4A` = `0.7`）与 `serialized_item_1`（偏移 `0x4A` = `0.4`，字节差异 ~`48.44%`）各自对应的内部句柄角色未静态确认；未在本机实测重训练、`exclude` 负样本、或非零 `Orientation_Tolerance`/`Scale_Tolerance`。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 呈现左侧训练区（`包括`/`排除` 滤镜）与右侧方向/比例容差参数，调度 `_Save`/`_Load` |
| **桥接层** | `hdevenginecpp.dll` | 调用 `.mvtool` 全部 `11` 个公开过程（`ev_3fc52438...`） |
| **工具契约层** | `Count_With_Deep_Learning.mvtool` | 管理专用 `deep_counting` 句柄、`_OptimizeModel`、`_Processing_Unit_Set`、训练与计数推理 |
| **推理与 AI² 层** | `halcon.dll` / `halconcpp.dll` / `halcondl.dll` / `hAI2*` | `HHandleTypeDLModelCountingRef`、`HDlModelCounting` 算子簇与 TensorRT/OpenVINO 加速 |

#### 图 ①：架构图（专用 `deep_counting` 句柄与双 `HDLCOUNT` 持久化）

```mermaid
flowchart LR
    DISK[".mvapp: serialized_item_0 (HDLCOUNT 0.7)\n+ serialized_item_1 (HDLCOUNT 0.4)\n+ Training_Image_5.hobj"] <-->|"Load / Save"| MVT["Count_With_Deep_Learning.mvtool\n(11 过程 / 11 xb)"]
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"] --> MVT
    MVT --> HCPP["halconcpp.dll (HDlModelCounting)"]
    HCPP --> HC["halcon.dll (HHandleTypeDLModelCountingRef)"]
    HC --> HDL["halcondl.dll (HDLModuleGetSymbol)"] --> AI2["hAI2ibTensorRT / hAI2ibOpenVINOLoader"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
基于少量参考对象 ROI（`include`）与可选负样本（`exclude`）在 MERLIC 内**直接训练** `HDLCOUNT` 深度学习计数模型，并在指定方向/比例容差下快速定位与计数同类对象。

### 2.2 MERLIC Creator 实景界面

#### 图 1：`count_bottles_with_deep_learning.mvapp` 实机计数界面

![Count_With_Deep_Learning 在 count_bottles_with_deep_learning.mvapp 中计数 24 支啤酒瓶实景](./images/p6_5_cdl_s1.png)

- **实测要点**：左侧训练区含 `00` 号样本（`滤镜=包括`）与 `应用训练数据` 按钮；顶部 `最低分值=0.7`，右上 `方向容差=0`、`比例容差=0.0`；整箱 **`24` 支绿盖啤酒瓶**全部以绿圈定位；底栏 `数量=24`、`匹配度=[1.0; 0.92; 0.92; 0`、`工具状态=[0; 确定]`；下游直连 `Check Numbe... (评估表达式)`；状态栏实测耗时 **`40.74 毫秒`**。

### 2.3 参考对象增强、`include`/`exclude` 过滤与 `HDLCOUNT` 机理

- **每张训练图仅限一个参考对象**：若在同一训练图绘制多个 ROI，工具会将其视作**一个复合对象**。
- **旋转/缩放合成增强**：`Orientation_Tolerance`（`[0, 180]`，默认 `0°`）与 `Scale_Tolerance`（`[0.0, 0.5]`，默认 `0.0`）控制训练期自动生成的增强样本数，直接决定训练时长与推理耗时；若目标仅以固定角度（如 `0°` 与 `90°`）出现，官方建议添加多张参考图而非拉大容差。
- **全 `T6` 唯一特性**：唯一接收 **`Alignment_Data` (`hom_mat2d`)**、唯一采用专用 **`deep_counting`** 句柄与 `_OptimizeModel` / `_Processing_Unit_Set` 独立过程、且唯一采用 **`HDLCOUNT`**（而非 `HDLMODEL`）序列化魔数。

#### 图 ②：原理图（单对象增强、双 `HDLCOUNT` 句柄与重叠抑制）

```mermaid
flowchart LR
    TR["训练图 (每图 1 对象)\nFilter = include / exclude"] --> AUG["方向容差 [0..180] / 步长 5\n比例容差 [0..0.5] / 步长 0.1"]
    AUG --> HC["HDLCOUNT 模型\n(s0: 6.12 MB / s1: 6.12 MB)"]
    HC --> OPT["_OptimizeModel + _Processing_Unit_Set\n(float32 / float16)"]
    OPT --> INF["帧推理 (+ 可选 Alignment_Data / ROI)"]
    INF --> NMS["Minimum_Score [0.01..1.0]\n+ Maximum_Overlap [0..100%]"]
    NMS --> OUT["Number / Score / X,Y / Location / Arrow"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（训练增强、模型优化与计数推理）

```mermaid
flowchart TD
    M{"运行模式"} -->|"训练 (_Train)"| UPD["_Train_UpdateData(Image, Training_ROI, include/exclude)"]
    UPD --> GEN["按方向/比例容差生成增强训练视图并制备模型"]
    GEN --> SV["_Save 输出 serialized_item_0..1 (HDLCOUNT)"]
    M -->|"推理 (主过程)"| LD["按需 _Load"]
    LD --> OPT{"设备或精度变更?"}
    OPT -- "是" --> RUNO["_Processing_Unit_Set + _OptimizeModel"]
    OPT -- "否" --> INF["执行计数推理"]
    RUNO --> INF
    INF --> FLT["按 Minimum_Score 与 Maximum_Overlap 过滤"]
    FLT --> OUT["输出 Number / Score / X,Y / Object_Location / Orientation_Arrow"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `11` 个过程签名全集（均为 `public`，过程体 `<xb>` 加密）

| 过程名 | `io` | `oo` | `ic` | `oc` |
| :--- | :--- | :--- | :--- | :--- |
| `Count_With_Deep_Learning` | `Image`, `Processing_Region` | `Object_Location`, `Orientation_Arrow` | `ToolHandle`, `ROI`, `Alignment_Data`, `Minimum_Score`, `Maximum_Overlap`, `Processing_Unit`, `Precision` | `Number`, `Score`, `X`, `Y`, `Used_Processing_Unit`, `Precision_Data_Type` |
| `Count_With_Deep_Learning_Info` | — | — | — | `Version`, `Configuration`, `Training` |
| `Count_With_Deep_Learning_Init` | — | — | `ToolHandle` | — |
| `Count_With_Deep_Learning_Load` | — | — | `ToolHandle`, `SerializedItems` | — |
| `Count_With_Deep_Learning_OptimizeModel` | — | — | `ToolHandle`, `Processing_Unit`, `Precision`, `DeepCountingModelHandle` | `DeepCountingModelHandleOptimized` |
| `Count_With_Deep_Learning_Processing_Unit_Set` | — | — | `ToolHandle`, `Processing_Unit`, `DLModelHandle` | `Processing_Unit_Out`, `DLModelHandle_Out` |
| `Count_With_Deep_Learning_Save` | — | — | `ToolHandle` | `SerializedItems` |
| `Count_With_Deep_Learning_Train` | — | — | `ToolHandle`, `Orientation_Tolerance`, `Orientation_Tolerance_Step`, `Scale_Tolerance`, `Scale_Tolerance_Step` | — |
| `Count_With_Deep_Learning_Train_RemoveData` | — | — | `ToolHandle`, `DataIndex` | — |
| `Count_With_Deep_Learning_Train_UpdateData` | `Training_Image` | — | `ToolHandle`, `Training_ROI`, `DataIndex`, `Filter` | — |
| `Count_With_Deep_Learning_UpdateParams` | — | — | `ToolHandle`, `UpdatedParameterName`, `Processing_Unit`, `Precision` | `Processing_Unit_Out`, `Precision_Out` |

> 注：参数名 `DLModelHandle` 为 `.mvtool` 过程入参名（非 PE 导出函数）。

### 3.2 主过程与训练过程关键参数全矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 归属 | 端口名 | Creator 中文名 | 类型 / 语义 | 默认值 / 范围 / 枚举 | 备注 |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 主 `io` | `Image` / `Processing_Region` | `图像` / `处理区域` | `image(byte)` / `region` | — | — |
| 主 `ic` | `ROI` / `Alignment_Data` | `ROI` / `对齐数据` | `roi[mv]` / `hom_mat2d[mv]` | 可选 | `T6` 唯一支持对齐跟随 |
| 主 `ic` | `Minimum_Score` | `最低分值` | `real` | `0.5`，`[0.01, 1.0]` | 注意下限为 `0.01` |
| 主 `ic` | `Maximum_Overlap` | `最大重叠` | `real` | `50.0`，`[0.0, 100.0]` | 百分比 |
| 主 `ic` | `Processing_Unit` | `处理单元` | `processing_unit` | 枚举含 `auto` | — |
| 主 `ic` | `Precision` | `精度` | `model_precision` | `float32`，`{float32, float16}` | `.qm` 留空直通英文 |
| 主 `oo` | `Object_Location` / `Orientation_Arrow` | `对象位置` / `方向箭头` | `xld` | 可选多值 | — |
| 主 `oc` | `Number` / **`Score`** | `数量` / `匹配度` | `integer` / `real` | — | **示例 XML `Score` 误标 `semType="invalid"`** |
| 主 `oc` | `X` / `Y` | `X` / `Y` | `coordinates.x/y` | `integer\|real` | — |
| 主 `oc` | `Used_Processing_Unit` | `已使用处理单元` | **`processing_unit`** | — | **其余 5 个 `T6` 为 `string`** |
| 训 `ic` | `Orientation_Tolerance` / `Step` | `方向容差` / `方向容差步长` | `angle.deg` | `0.0` / `5.0`，`[0.0, 180.0]` | — |
| 训 `ic` | `Scale_Tolerance` / `Step` | `比例容差` / `比例容差步长` | `real` | `0.0` / `0.1`，`[0.0, 0.5]` | — |
| 训 `ic` | `Filter` | `滤镜` | `string` | `include`，`{include(包括), exclude(排除)}` | 支持负样本排除 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（训练、双优化钩子、双 `HDLCOUNT` 存取与推理）

```mermaid
sequenceDiagram
    participant Host as "merlic_creator / rte"
    participant MVT as "Count_With_Deep_Learning.mvtool"
    participant DL as "halconcpp (HDlModelCounting)"
    Host->>MVT: "_Info() / _Init(ToolHandle)"
    opt "打开既有工程"
        Host->>MVT: "_Load(ToolHandle, serialized_item_0..1)"
        MVT->>DL: "恢复双份 HDLCOUNT"
    end
    opt "训练模式"
        Host->>MVT: "_Train_UpdateData(Image, Training_ROI, idx, include/exclude)"
        Host->>MVT: "_Train(OriTol, OriStep, ScaleTol, ScaleStep)"
        MVT->>DL: "CreateDeepCountingModel / PrepareDeepCountingModel"
        Host->>MVT: "_Save(ToolHandle)"
        MVT-->>Host: "serialized_item_0..1 (HDLCOUNT)"
    end
    Host->>MVT: "_UpdateParams(Processing_Unit, Precision)"
    MVT->>MVT: "_Processing_Unit_Set + _OptimizeModel"
    loop "每帧计数"
        Host->>MVT: "主过程(Image, ROI, Alignment_Data, MinScore, MaxOverlap)"
        MVT->>DL: "ApplyDeepCountingModel"
        MVT-->>Host: "Number / Score / X,Y / Object_Location / Orientation_Arrow"
    end
```

---

## 4. 特殊机制：`HDLCOUNT` 双载荷差异对比

| 序列化条目 | 大小（B） | SHA-256 前缀 | 内层魔数 | 偏移 `0x4A` BE `float32` | 字节差异 |
| :--- | ---: | :---: | :---: | :---: | :---: |
| `serialized_item_0` | `6,118,342` | `bf139c5677b7a5b9` | **`HDLCOUNT`** | `0x3F333333` = **`0.7`**（同 XML `Minimum_Score`） | 基准 |
| `serialized_item_1` | `6,118,342` | `e97a839d9f0dfc89` | **`HDLCOUNT`** | `0x3ECCCCCD` = **`0.4`** | 与 `s0` 差 **`~48.44%`** |

---

## 5. 官方示例工程拆解（`1 / 37`）

- **`count_bottles_with_deep_learning.mvapp`**（`13,274,102` B，`ev_4b6e1998...` / `ev_0e30e605...`，`9→9` 节点）：`9:Acquire_Image_From_File` → `10:Count_With_Deep_Learning` → `11:Evaluate_Expression`（`10.Number -> 11.__param`）；含 `Training_Image_5.hobj`（`1,756,184` B）；XML 存档 `Number=24`、`77.623 ms` (`GTX 1080 Ti`)，本机实测 **`40.74 ms`**。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子与导出符号（经 REA 导出表核验）

| 符号 | 所属模块与证据 | 推断用途 |
| :--- | :--- | :--- |
| `HDlModelCounting::CreateDeepCountingModel` / `HDlModelCounting::PrepareDeepCountingModel` | `halconcpp.dll`（`ev_e6de4b7c...`） | 参考对象建模与增强准备 |
| `HDlModelCounting::ApplyDeepCountingModel` | `halconcpp.dll`（`ev_e6de4b7c...`） | 计数推理 |
| `HDlModelCounting::ReadDeepCountingModel` / `WriteDeepCountingModel` / `GetDeepCountingModelParam` / `SetDeepCountingModelParam` | `halconcpp.dll`（`ev_e6de4b7c...`） | 读写参数与持久化 |
| `HHandleTypeDLModelCountingRef` | `halcon.dll`（`ev_5e4c1251...`） | 专用 DL 计数句柄类型 |
| `HDLModuleGetSymbol` | `halcondl.dll`（`ev_8007f38b...`） | 内部 DL 模块分发 |

### 6.2 双语手册 / `quick_info` / `.qm` / 26.10 RN 对账表 `[观测事实]`

| 核对维度 | 实测结论 |
| :--- | :--- |
| **中文手册复制粘连错句** | `count_with_deep_learning.html` 在 `Minimum_Score` 段落误写 **`“查看是否在所有图像中正确发现了对象的存在状态”`**（与 `Count_With_Matching` 同源拷贝自 `Check_Presence_With_Matching`） |
| **契约语义不一致** | 示例 XML 中输出 `Score` 标为 **`semType="invalid"`**（`.mvtool` 声明 `real`）；`Used_Processing_Unit` 为 `processing_unit`（其余 `5` 个 `T6` 工具为 `string`） |
| **示例命中与 `quick_info`** | 双语手册与 `quick_info` 均正确引用 `1/37` 示例 |
| **`tools_zh_CN.qm`（`30` 词条）** | 译文准确，`float16`/`float32` 留空直通英文；`Processing_Unit` 译 **`处理单元`**（不同于 `Detect_Anomalies` 的 `处理设备` 与他 4 工具的 `处理单位`） |
| **26.10 `release_notes.html`** | 未单独点名；通用 DL 修复覆盖无法设置处理单元时的错误状态与 AI² 版本/TensorRT OOM 风险 |

---

## 7. 排错指南（`Tool_State`）与工程最佳实践

1. **多个目标被当成一个对象**：确认每张 `include` 训练图中仅绘制了**一个**参考对象 ROI；要添加多种外观对象须新增训练图像。
2. **训练与推理变慢**：切勿盲目把 `Orientation_Tolerance` 拉到 `180°` 或 `Scale_Tolerance` 拉到 `0.5`；固定离散角度场景优先靠多张参考图覆盖。
3. **误计相似背景物**：添加 `exclude` 滤镜训练图并框选不应计数的干扰物，重新执行训练。
4. **中文译名差异注意**：`Processing_Unit` 在本工具 UI 中译为 **`处理单元`**（与其他 AI 工具不完全统一）。
