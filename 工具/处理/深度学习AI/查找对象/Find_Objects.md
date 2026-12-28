# `Find_Objects`（查找对象）逆向分析与技术说明

> **工具源文件**：`Find_Objects.mvtool`（`22,545` B，SHA-256 `d72f80558d48fea82944e4018b360890ffde084357c9e43b9b6e8d3f606d7196`，`halcon_version="26.05.0.1"`，`4` 个过程，全部 `<xb>` 加密未解密）  
> **官方示例命中**：`2 / 37`｜**所属分类**：处理 → 深度学习 — AI｜**总览与底座**：[深度学习AI族工具总览与HDLMODEL模型体系专题解析.md](../深度学习AI族工具总览与HDLMODEL模型体系专题解析.md) ｜ [G4.2 推理底座](../../../../通用/GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约（`T6` 最精简的 `4` 过程骨架 / `4` `<xb>`，`19` 主过程端口 `<docu>` 完整）与 `tools_zh_CN.qm`（`29` 词条）。
  - REA `inspect_artifact` 归档证据：`find_and_count_screw_types.mvapp`（parent `ev_bae7298a5e6de8a774195c3ec7fdc75811f8c237909598d91555213c1482429f`，summary `ev_a729b70801340fbb37323e67d33df8ccc51ab963c96e8d154f9d344f9b63b73a`）、`segment_pills_by_shape.mvapp`（parent `ev_88d00818f93df3876df990a30d0ebeafb0cbdbac1968e398acab45397ddf8ac2`，summary `ev_a2b9dcf60ead8c4ce68c9506c0c140fcdfbb469e51bb57f9e245105abc72b678`）。
  - 官方双语手册（`find_objects.html`）、`quick_info`（`en-us` / `zh-cn`）与 26.10.0 `release_notes.html`。
  - 实机 Creator UIA / `PrintWindow` 截图（`p6_3_scr_s1.png`，`194` 节点，`77.00 毫秒`）。
- **`[机制级推断]`**：内部基于 `HDlModel::ApplyDlModel` 执行轴平行/定向检测或实例分割，再按置信度排序与同/异类 NMS 重叠阈值筛选输出。
- **`[未知项]`**：`4` 段 `<xb>` 加密过程体未解密；未在本机实拍 `segment_pills_by_shape.mvapp`（仅静态核查 XML 与 REA 归档），也未测试非默认 `Class_Selector` 与滑块超过 `20` 的手工输入覆盖行为。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 文件选型、动态生成 `Class_Selector` 枚举、`Orientation` 可用性灰显控制与边界框/实例叠加 |
| **桥接层** | `hdevenginecpp.dll` | 调度 `4` 个最简公开过程（`ev_3fc52438...`） |
| **工具契约层** | `Find_Objects.mvtool`（`4` 过程） | 封装模型加载、推理、NMS 重叠过滤、类别过滤与三类几何结果封装 |
| **推理与 AI² 层** | `halcon.dll` / `halconcpp.dll` / `halcondl.dll` / `hAI2*` | 推理（`HDlModel::ApplyDlModel`）、句柄管理与 TensorRT/OpenVINO 加速 |

#### 图 ①：架构图（最精简 4 过程骨架与 AI² 分层）

```mermaid
flowchart LR
    MOD["screw_finder.hdl / pills_instance_segmentation.hdl\n(HDLMODEL 00 02 00 01)"] --> MVT["Find_Objects.mvtool (4 过程 / 4 xb)"]
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"] --> MVT
    MVT --> HCPP["halconcpp.dll (HDlModel)"]
    HCPP --> HC["halcon.dll (HHandleTypeDLModelRef)"]
    HC --> HDL["halcondl.dll (HDLModuleGetSymbol)"] --> AI2["hAI2ibTensorRT / hAI2ibOpenVINOLoader"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
使用预训练深度学习模型（`HDLMODEL` `00 02 00 01`）完成多类别**轴平行对象检测**、**定向对象检测**或**实例分割**，输出排序后的边界框、中心坐标、角度、类别与实例像素掩膜。

### 2.2 MERLIC Creator 实景界面

#### 图 1：`find_and_count_screw_types.mvapp` 定向检测实景

![Find_Objects 在 find_and_count_screw_types.mvapp 中检测 7 颗定向螺丝实景](./images/p6_3_scr_s1.png)

- **实测要点**：节点名 `Find Screws (查找对象)`，加载 `examples\models\screw_finder.hdl`，`方向=定向`；木板背景上绘出 **`7` 个定向绿色边界框**（`class_0`–`class_6`）；底栏 `对象数量=7`、`类=[class_6; cla...`、`置信度=[0.9999940...`、`工具状态=[0; 确定]`；下游直连 `Class Distribu... (评估表达式)`；状态栏实测耗时 **`77.00 毫秒`**。

### 2.3 三种深度学习模式与 NMS 重叠抑制机理

- **模型容器特征**：`screw_finder.hdl`（`153.49 MB`，定向检测）与 `pills_instance_segmentation.hdl`（`53.16 MB`，实例分割）共享相同的 `HDLMODEL` 头 **`00 02 00 01`**（区分靠内部网络结构而非文件头子码）。
- **预处理约束**：HALCON 自训同样要求 **`NormalizationType = "none"`** 与 **`DomainHandling = "full_domain"`**。
- **双重叠阈值（NMS）**：`Overlap_of_Same_Classes`（`.mvtool` 默认 `0.2`）控制同类候选框抑制，`Overlap_of_Different_Classes`（`.mvtool` 默认 `0.3`）控制跨类重叠抑制；超过阈值时剔除置信度较低的框。

#### 图 ②：原理图（三检测模式与输出槽位映射）

```mermaid
flowchart LR
    MOD["model.hdl (00 02 00 01)"] --> TYP{"模型任务类型"}
    TYP -- "轴平行检测" --> AA["Orientation 灰显锁定\nAngles=0, Object_Instances 空"]
    TYP -- "定向检测" --> OR["可切 axis-aligned / oriented\nAngles=-180..+180 deg"]
    TYP -- "实例分割" --> IS["轴平行框 + Object_Instances\n像素级个体区域 (Angles=0)"]
    AA --> NMS["置信度过滤 + 同/异类 NMS + Top-K"]
    OR --> NMS
    IS --> NMS
```

### 2.4 算法流程推演

#### 图 ③：流程图（模型加载、筛选与排序输出）

```mermaid
flowchart TD
    S["接收 Image 与 Model_File"] --> CHK{"模型有效且设备可用?"}
    CHK -- "否" --> ERR["置 Tool_State 错误码"]
    CHK -- "是" --> INF["前向推理提取候选框 (及实例掩膜)"]
    INF --> THR["按 Minimum_Confidence 过滤"]
    THR --> NMS["执行同类 / 异类重叠抑制 (NMS)"]
    NMS --> CLS["按 Class_Selector 筛选类别"]
    CLS --> LIM["按置信度降序截取前 Maximum_Number_of_Objects"]
    LIM --> OUT["封装 Boxes / Contours / Object_Instances / X,Y,Angles"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `4` 个过程签名全集（均为 `public`，过程体 `<xb>` 加密）

| 过程名 | `io` | `oo` | `ic` | `oc` |
| :--- | :--- | :--- | :--- | :--- |
| `Find_Objects` | `Image` | `Regions_of_Bounding_Boxes`, `Contours_of_Bounding_Boxes`, `Object_Instances` | `ToolHandle`, `Model_File`, `Orientation`, `Class_Selector`, `Maximum_Number_of_Objects`, `Minimum_Confidence`, `Overlap_of_Same_Classes`, `Overlap_of_Different_Classes`, `Processing_Unit`, `Precision` | `Number_of_Objects`, `Classes`, `Confidences`, `X`, `Y`, `Angles`, `Used_Processing_Unit`, `Precision_Data_Type` |
| `Find_Objects_Info` | — | — | — | `Version`, `Configuration`, `Training` |
| `Find_Objects_Init` | — | — | `ToolHandle` | — |
| `Find_Objects_UpdateParams` | — | — | `ToolHandle`, `UpdatedParameterName`, `Model_File`, `Orientation`, `Maximum_Number_of_Objects`, `Processing_Unit`, `Precision`, `Minimum_Confidence`, `Overlap_of_Same_Classes`, `Overlap_of_Different_Classes` | `Orientation_Out`, `Maximum_Number_of_Objects_Out`, `Processing_Unit_Out`, `Precision_Out`, `Minimum_Confidence_Out`, `Overlap_of_Same_Classes_Out`, `Overlap_of_Different_Classes_Out` |

### 3.2 主过程输入参数与输出结果全矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 端口名 | Creator 中文名 | 类型 / 语义 | 默认值 / 范围 / 枚举 | 备注 |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `io` | `Image` | `图像` | `image` | `multichannel=false` | 输入图 |
| `ic` | `Model_File` | `模型文件` | `string` / **`filename`** (`hdl`) | — | 他工具多为 `filename.model` |
| `ic` | `Orientation` | `方向` | `string` | `axis-aligned`，`{axis-aligned, oriented}` | 仅定向模型可选 `oriented` |
| `ic` | `Class_Selector` | `类选择器` | `string` | `all classes` | 动态含 `only class` / `all without` |
| `ic` | `Maximum_Number_of_Objects` | `最大对象数量` | `integer` | `20`，`[1, 20]` | 滑块限 20，手输可更大 |
| `ic` | `Minimum_Confidence` | `最小置信度值` | `real` | `0.5`，`[0.0, 1.0]` | 置信度下限 |
| `ic` | `Overlap_of_Same_Classes` | `相同类的重叠` | `real` | **`0.2`**（手册写 `0.5`），`[0.0, 1.0]` | **手册默认值漂移** |
| `ic` | `Overlap_of_Different_Classes` | `不同类的重叠` | `integer\|real` | **`0.3`**（手册写 `1`），`[0.0, 1.0]` | **手册默认值漂移** |
| `ic` | `Processing_Unit` | `处理单位` | `processing_unit` | 枚举含 `auto` | — |
| `ic` | `Precision` | `精度` | `model_precision` | `float32`，`{float32, float16}` | `.qm` 留空直通英文 |
| `oo` | `Regions_of_Bounding_Boxes` | `边界框区域` | `region` | `multivalue=optional` | — |
| `oo` | `Contours_of_Bounding_Boxes` | `边界框轮廓` | `xld` | — | — |
| `oo` | `Object_Instances` | `对象实例` | `region` | — | 仅实例分割模型非空 |
| `oc` | `Number_of_Objects` | `对象数量` | `integer` | — | 检出总数 |
| `oc` | `Classes` / `Confidences` | `类` / `置信度` | `string[mv]` / `real[mv]` | — | 置信度降序 |
| `oc` | `X` / `Y` / `Angles` | `X` / `Y` / `角度` | `coordinates.x/y[mv]` / `angle[mv]` | — | 轴平行/实例分割时 `Angles=0` |
| `oc` | `Used_Processing_Unit` / `Precision_Data_Type` | `已使用处理单元` / `精度数据类型` | `string` | — | 实际后端 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无 `_Finalize` / 无 `_Save`/`_Load` / 无 `_Mouse*` / 无热图）

```mermaid
sequenceDiagram
    participant Host as "merlic_creator / rte"
    participant MVT as "Find_Objects.mvtool"
    participant DL as "halconcpp / halcondl / AI2"
    Host->>MVT: "_Info() / _Init(ToolHandle)"
    Host->>MVT: "_UpdateParams(Model_File, Orientation, NMS, ...)"
    MVT->>DL: "ReadDlModel + OptimizeDlModelForInference"
    MVT-->>Host: "回写 7 项 *_Out 参数"
    loop "每帧执行"
        Host->>MVT: "Find_Objects(Image, Class_Selector, ...)"
        MVT->>DL: "ApplyDlModel"
        MVT-->>Host: "Boxes / Contours / Object_Instances / Classes / X,Y,Angles"
    end
```

---

## 4. 特殊机制：`Find_Objects` vs `Segment_Image_Pixel_Precisely`

- **`Find_Objects`**：区分**个体实例**（可输出 `10` 个独立药片掩膜 `Object_Instances`），返回框、中心与角度，无像素级置信度图和悬停浮窗；
- **`Segment_Image_Pixel_Precisely`**：做**语义分割**（同类所有像素合并为同一个区域槽位），无个体数量/框坐标输出，提供 `Confidence_Image` 与 `_MouseMoved` 悬停读取。

---

## 5. 官方示例工程拆解（`2 / 37`）

| 示例 `.mvapp` | 大小 / REA 证据 | 流程连线 | 模型与核心实证 |
| :--- | :--- | :--- | :--- |
| `find_and_count_screw_types.mvapp` | `473,789` B<br>`ev_bae7298a...` / `ev_a729b708...`（`5→5` 节点） | `Acquire` → `Find Screws` → `Evaluate_Expression` | `screw_finder.hdl`（`153.49 MB`），定向检出 `7` 颗螺丝（`class_0..6`），XML `181.441 ms` (`i9-10980XE`)，本机 **`77.00 ms`** |
| `segment_pills_by_shape.mvapp` | `655,251` B<br>`ev_88d00818...` / `ev_a2b9dcf6...`（`5→5` 节点） | `Acquire` → `Find_Objects` → `Evaluate_Regions` (`Object_Instances`) | `pills_instance_segmentation.hdl`（`53.16 MB`），实例分割 `10` 粒药片（XML 残留 `Orientation=oriented` 但 `Angles` 全 `0`），`108.548 ms` (`GTX 1080 Ti`) |

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子与导出符号（经 REA 导出表核验）

| 符号 | 所属模块与证据 | 推断用途 |
| :--- | :--- | :--- |
| `HDlModel::ApplyDlModel` / `HDlModel::ReadDlModel` / `HDlModel::OptimizeDlModelForInference` | `halconcpp.dll`（`ev_e6de4b7c...`） | 目标检测与实例分割推理 |
| `HDlModel::GetDlModelParam` / `HDlModel::SetDlModelParam` | `halconcpp.dll`（`ev_e6de4b7c...`） | 读写类别列表与默认阈值 |
| `HDLModuleGetSymbol` | `halcondl.dll`（`ev_8007f38b...`） | 内部 DL 算子分发 |

### 6.2 双语手册 / `quick_info` / `.qm` / 26.10 RN 对账表 `[观测事实]`

| 核对维度 | 实测结论 |
| :--- | :--- |
| **双语手册默认值漂移** | `zh-cn` 手册写 `Overlap_of_Same_Classes` 默认 **`0.5`**、`Overlap_of_Different_Classes` 默认 **`1`**（`en-us` 亦写 `Overlap of Different Classes` 默认 **`1`**）；而 `.mvtool` `<docu>` 与两份官方示例 XML 实为 **`0.2` / `0.3`** |
| **语义类型差异** | `Model_File` 为 **`filename`**（其余外部模型工具多为 `filename.model`）；`Overlap_of_Different_Classes` 类型为 `integer\|real` |
| **示例命中** | `en-us` / `zh-cn` 手册与 `quick_info` 均正确列出 `2/37` 示例 |
| **`tools_zh_CN.qm`（`29` 词条）** | 译文准确，`float16`/`float32` 留空直通英文；`Processing_Unit` 译 **`处理单位`** |
| **26.10 `release_notes.html`** | 未单独点名；通用 DL 修复覆盖无法设置处理单元时的错误状态与 AI² 版本/TensorRT OOM 风险 |

---

## 7. 排错指南（`Tool_State`）与工程最佳实践

1. **为什么实例分割把 `Orientation` 改成 `oriented` 角度仍为 `0`**：实例分割模型仅生成轴平行边界框与个体像素区域，不支持输出旋转框角度。
2. **检出数量被卡在 `20`**：UI 滑块上限仅 `20`，若实际场景目标超过 `20` 个，须在输入栏手动键入更大整数。
3. **重叠阈值调优**：以 `.mvtool` 实际默认值 `0.2 / 0.3` 为准（而非手册 `0.5 / 1`）；密集同类堆叠目标可适当提高 `Overlap_of_Same_Classes`。
4. **预处理与显存**：HALCON 自训保持 `NormalizationType="none"` 与 `DomainHandling="full_domain"`；`screw_finder.hdl` 体积达 `153.49 MB`，启用 `TensorRT(TM)` 前确认 GPU 空闲显存充足。
