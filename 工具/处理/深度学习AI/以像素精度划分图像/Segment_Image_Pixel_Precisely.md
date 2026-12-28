# `Segment_Image_Pixel_Precisely`（以像素精度划分图像）逆向分析与技术说明

> **工具源文件**：`Segment_Image_Pixel_Precisely.mvtool`（`23,451` B，SHA-256 `7ef7e7d3a58bf7395eb3d4b1bf530cf04d646e37dd6d504cf64e104104684cde`，`halcon_version="26.05.0.1"`，`6` 个过程，全部 `<xb>` 加密未解密）  
> **官方示例命中**：`1 / 37`｜**所属分类**：处理 → 深度学习 — AI｜**总览与底座**：[深度学习AI族工具总览与HDLMODEL模型体系专题解析.md](../深度学习AI族工具总览与HDLMODEL模型体系专题解析.md) ｜ [G4.2 推理底座](../../../../通用/GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约（`6` 过程 / `6` `<xb>`、`15` 主过程端口 `<docu>` 完整）与 `tools_zh_CN.qm`（`20` 词条）。
  - REA `inspect_artifact` 归档证据（复用阶段 4）：`segment_pill_defects.mvapp`（parent `ev_b4d98d4de897cce51943c7d2493851a3348aeb752de9a516f7c3c04d8241497d`，summary `ev_fc8967403f26b0344cfc176ed815db32a7103d385034de57c578d0a1e400a8db`）。
  - 官方双语手册（`segment_image_pixel_precisely.html`）、`quick_info`（`en-us` / `zh-cn`）与 26.10.0 `release_notes.html`。
  - 实机 Creator UIA / `PrintWindow` 截图（`p6_4_seg_s1.png`，`190` 节点，`64.99 毫秒`）。
- **`[机制级推断]`**：`_CreatePreprocessParam` 直接封装 `tools\.internal\dl\dl_preprocessing.hdpl::create_dl_preprocess_param` / `create_dl_preprocess_param_from_model`；`_MouseMoved` 用于在图像画布悬停时查表输出像素级类别与置信度浮标。
- **`[未知项]`**：`6` 段 `<xb>` 加密过程体未解密；自动化 `PrintWindow` 未模拟鼠标悬停事件，`_MouseMoved` 实时浮窗未截图抓拍。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染语义掩膜、处理 `_MouseMoved` 悬停事件与动态 `Class_Selector` 下拉 |
| **桥接层** | `hdevenginecpp.dll` | 调度 `6` 个公开过程（`ev_3fc52438...`） |
| **工具契约层** | `Segment_Image_Pixel_Precisely.mvtool` | 封装语义分割预处理参数构造、推理、按类过滤与悬停查询 |
| **明文辅助层** | `tools\.internal\dl\dl_preprocessing.hdpl` | 提供 `create_dl_preprocess_param` 与 `preprocess_dl_model_segmentations` |
| **推理与 AI² 层** | `halcon.dll` / `halconcpp.dll` / `halcondl.dll` / `hAI2*` | 模型推理（`HDlModel::ApplyDlModel`）、分发与 TensorRT/OpenVINO 加速 |

#### 图 ①：架构图（语义分割与悬停反馈分层）

```mermaid
flowchart LR
    MOD["segment_pill_defects.hdl\n(HDLMODEL 00 02 00 02)"] --> MVT["Segment_Image_Pixel_Precisely.mvtool\n(6 过程 / 6 xb)"]
    HOST["merlic_creator / rte"] -->|"推理 + _MouseMoved"| ENG["hdevenginecpp.dll"] --> MVT
    MVT --> PRE["dl_preprocessing.hdpl (明文)"]
    MVT --> HCPP["halconcpp.dll (HDlModel)"]
    HCPP --> HDL["halcondl.dll (HDLModuleGetSymbol)"] --> AI2["hAI2ibTensorRT / hAI2ibOpenVINOLoader"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
使用预训练语义分割深度学习模型（`HDLMODEL` `00 02 00 02`）为图像中**每个像素**分配类别与置信度，输出按类别槽位组织的像素区域、`Confidence_Image`、类别面积与悬停像素提示。

### 2.2 MERLIC Creator 实景界面

#### 图 1：`segment_pill_defects.mvapp` 语义分割实景

![Segment_Image_Pixel_Precisely 在 segment_pill_defects.mvapp 中的像素级缺陷分割界面](./images/p6_4_seg_s1.png)

- **实测要点**：节点名 `Segment Pill Defects (以像素精度划分图像)`，加载 `examples\models\segment_pill_defects.hdl`，`类选择器=所有类`；药片区域渲染为蓝色 `good` 叠加层，右下角污染精确渲染为**亮绿色像素掩膜**；底栏 `面积=[188472; 112...`、`类名称=[good; contam...`（UI 文本框截断，XML 为 `contamination`）、`工具状态=[0; 确定]`；引出 3 条下游连线（2 条至 `Extract Defect...` 评估区域，1 条至 `评估表达式`）；状态栏实测耗时 **`64.99 毫秒`**。

### 2.3 占位符槽位对齐与预处理约束机理

- **槽位保序机制**：`Class_Regions` 按模型训练类别顺序输出固定数量槽位（如 `[good, contamination, crack]`）；当 `Class_Selector` 仅选中某一类时，未选中的类别保留**空区域**占位，避免下游按索引引用时错位。
- **`ROI` 与 `Processing_Region` 组合规则**：两者均为空时处理整图；仅一方非空时处理交集（非空方）；两者皆非空时手册声明取**并集**外区域不予处理。
- **`_CreatePreprocessParam` 硬约束**：XML `<docu>` 默认 `NormalizationType='none'`、`DomainHandling='full_domain'`（以带单引号字面量写于 `<docu>`，`values='all_channels''first_channel''constant_values''none'` 与 `'full_domain''crop_domain'`）。

#### 图 ②：原理图（像素分类、槽位对齐与悬停查询）

```mermaid
flowchart LR
    IMG["输入 Image"] --> DOM["结合 Processing_Region 与 ROI"]
    MOD["segmentation.hdl (00 02 00 02)"] --> PRE["CreatePreprocessParam\n('none' / 'full_domain')"]
    DOM --> PRE --> INF["逐像素语义推理"]
    INF --> CIMG["Confidence_Image\n(逐像素置信度)"]
    INF --> REG["Class_Regions (按模型类保序\n未选中类保留空区域)"]
    INF --> AREA["Class_Names / Area (像素数)"]
    CIMG --> HOV["_MouseMoved(X, Y)\n悬停显示 类 + 置信度"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（主推理与类筛选分支）

```mermaid
flowchart TD
    S["接收 Image、Processing_Region 与 Model_File"] --> CHK{"模型有效且设备可用?"}
    CHK -- "否" --> ERR["置 Tool_State 错误码"]
    CHK -- "是" --> PREP["按预处理参数规整输入域"]
    PREP --> INF["执行语义分割推理"]
    INF --> CALC["统计全部类别 Area 与 Class_Names"]
    CALC --> FLT["依据 Class_Selector 置位/清空 Class_Regions 槽位"]
    FLT --> DISP["合成 Displayed_Image 并输出 Confidence_Image"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `6` 个过程签名全集（均为 `public`，过程体 `<xb>` 加密）

| 过程名 | `io` | `oo` | `ic` | `oc` |
| :--- | :--- | :--- | :--- | :--- |
| `Segment_Image_Pixel_Precisely` | `Image`, `Processing_Region` | `Confidence_Image`, `Class_Regions`, `Displayed_Image` | `ToolHandle`, `ROI`, `Model_File`, `Class_Selector`, `Processing_Unit`, `Precision` | `Area`, `Class_Names`, `Used_Processing_Unit`, `Precision_Data_Type` |
| `Segment_Image_Pixel_Precisely_CreatePreprocessParam` | — | — | `DLModelHandle`, `NormalizationType`, `DomainHandling`, `SetBackgroundID`, `ClassIDsBackground`, `GenParam` | `DLPreprocessParam` |
| `Segment_Image_Pixel_Precisely_Info` | — | — | — | `Version`, `Configuration`, `Training` |
| `Segment_Image_Pixel_Precisely_Init` | — | — | `ToolHandle` | — |
| `Segment_Image_Pixel_Precisely_MouseMoved` | — | — | `ToolHandle`, `MouseCoordinateX`, `MouseCoordinateY`, `MouseButton` | — |
| `Segment_Image_Pixel_Precisely_UpdateParams` | — | — | `ToolHandle`, `UpdatedParameterName`, `Model_File`, `Processing_Unit`, `Precision` | `Processing_Unit_Out`, `Precision_Out` |

> 注：`DLModelHandle` 与 `DLPreprocessParam` 为 `.mvtool` 公开过程参数名（非 PE 导出函数）。

### 3.2 主过程输入参数与输出结果全矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 端口名 | Creator 中文名 | 类型 / 语义 | 默认值 / 范围 / 枚举 |
| :---: | :--- | :--- | :--- | :--- |
| `io` | `Image` | `图像` | `image` | `multichannel=optional` |
| `io` | `Processing_Region` | `处理区域` | `region` | `multivalue=optional` |
| `ic` | `ROI` | `ROI` | `roi[mv]` | 可选 |
| `ic` | `Model_File` | `模型文件` | `filename.model` (`hdl`) | 必选语义分割模型 |
| `ic` | `Class_Selector` | `类选择器` | `string` | `all classes`（动态扩展） |
| `ic` | `Processing_Unit` | `处理单位` | `processing_unit` | `auto`（含 `default_value=auto`） |
| `ic` | `Precision` | `精度` | `model_precision` | `float32`，`{float32, float16}` |
| `oo` | `Confidence_Image` | `置信度图像` | `image` | 逐像素置信度图 |
| `oo` | `Class_Regions` | `类区域` | `region` | 按训练类保序，`multivalue=optional` |
| `oo` | `Displayed_Image` | `显示的图像` | `image(byte)` | 分割叠加图 |
| `oc` | `Area` | `面积` | `number[mv]` (`integer`) | 与 `Class_Names` 一一对应 |
| `oc` | `Class_Names` | `类名称` | `string` | 模型内全部训练类 |
| `oc` | `Used_Processing_Unit` / `Precision_Data_Type` | `已使用处理单元` / `精度数据类型` | `string` | 实际执行设备与精度 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（含 `_CreatePreprocessParam` 与唯一 `_MouseMoved` 悬停查询）

```mermaid
sequenceDiagram
    participant Host as "merlic_creator / rte"
    participant MVT as "Segment_Image_Pixel_Precisely.mvtool"
    participant DL as "halconcpp / dl_preprocessing"
    Host->>MVT: "_Info() / _Init(ToolHandle)"
    Host->>MVT: "_UpdateParams(Model_File, Processing_Unit, Precision)"
    MVT->>DL: "ReadDlModel + _CreatePreprocessParam"
    MVT-->>Host: "Processing_Unit_Out / Precision_Out"
    loop "每帧执行"
        Host->>MVT: "主过程(Image, Processing_Region, ROI, Class_Selector)"
        MVT->>DL: "ApplyDlModel"
        MVT-->>Host: "Confidence_Image / Class_Regions / Area / Class_Names"
    end
    opt "Creator 画布鼠标悬停"
        Host->>MVT: "_MouseMoved(ToolHandle, X, Y, Button)"
        MVT-->>Host: "返回悬停像素类别与置信度浮标"
    end
```

---

## 4. 特殊机制：唯一保留 `_MouseMoved` 的 `T6` 工具

- `T6` 全部 `6` 工具均无 `_Finalize` 与 `_MouseClicked`；仅本工具保留 `_MouseMoved` 以便用户无需连线下游即可在画布上逐像素检查分类与置信度（在 `quick_info` 与手册中均有明确说明）。

---

## 5. 官方示例工程拆解（`1 / 37`）

- **`segment_pill_defects.mvapp`**（`201,817` B，`ev_b4d98d4d...` / `ev_fc896740...`，`5→5` 节点）：`5:Acquire_Image_From_File` → `6:Segment_Image_Pixel_Precisely` → `7:Evaluate_Expression`（`Area`）+ `8:Evaluate_Regions`（`Class_Regions` + `Displayed_Image`）；模型 `segment_pill_defects.hdl`（`10,702,001` B），`Class_Names=[good, contamination, crack]`、`Area=[188472, 1128, 0]`；XML 存档 `354.947 ms` (`GTX 1080 Ti`)，本机 **`64.99 ms`**。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子与明文库

| 符号 / 过程 | 所属模块与证据 | 推断用途 |
| :--- | :--- | :--- |
| `HDlModel::ApplyDlModel` / `HDlModel::ReadDlModel` / `HDlModel::OptimizeDlModelForInference` | `halconcpp.dll`（`ev_e6de4b7c...`） | 语义分割前向推理 |
| `create_dl_preprocess_param` / `preprocess_dl_model_segmentations` | `tools\.internal\dl\dl_preprocessing.hdpl`（`26.05.0.0`，明文） | 构造与执行预处理 |
| `HDLModuleGetSymbol` | `halcondl.dll`（`ev_8007f38b...`） | DL 模块分发 |

### 6.2 双语手册 / `quick_info` / `.qm` / 26.10 RN 对账表 `[观测事实]`

| 核对维度 | 实测结论 |
| :--- | :--- |
| **`quick_info/en-us` 标题不一致** | 写作 **`Segment Image pixel-precise`**（手册与 `.mvtool` 均为 `Pixel-Precisely`） |
| **`.mvtool` `<docu>` 引号特征** | `_CreatePreprocessParam` 中 `NormalizationType` / `DomainHandling` 默认值及枚举带字面单引号（`'none'` / `'full_domain'`，`values='all_channels''first_channel''constant_values''none'`） |
| **`tools_zh_CN.qm`（`20` 词条）** | 译文准确，`float16`/`float32` 留空直通英文；`Processing_Unit` 译 **`处理单位`** |
| **示例命中** | 双语手册与 `quick_info` 均正确引用 `segment_pill_defects.mvapp`（`1/37`） |
| **26.10 `release_notes.html`** | 未单独点名；通用 DL 修复覆盖无法设置处理单元时的错误状态与 AI² 版本/TensorRT OOM 风险 |

---

## 7. 排错指南（`Tool_State`）与工程最佳实践

1. **下游按类索引读取空区域**：当 `Class_Selector` 排除了背景或某类缺陷时，对应 `Class_Regions` 槽位保留为空区域、`Area` 仍返回全类面积，下游用 `Evaluate_Regions` 时注意区分。
2. **同类多目标无法分开计数**：语义分割不区分同类别个体实例，若需分别获取每粒目标的像素域请切换 [Find_Objects.md](../查找对象/Find_Objects.md) 的实例分割模式。
3. **预处理与显存**：HALCON 自训保持 `NormalizationType="none"` 与 `DomainHandling="full_domain"`；`TensorRT(TM)` 需确保 GPU 显存裕量。
