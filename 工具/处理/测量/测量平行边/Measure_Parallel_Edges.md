# `Measure_Parallel_Edges`（测量平行边）逆向分析与技术说明

> **工具源文件**：`Measure_Parallel_Edges.mvtool`（`32,316` B，SHA-256 `eaeb2872fca7186aa0b63e4c0ced0aab713d1103c8c4b6de655d7a4e86297f70`，`halcon_version="26.05.0.1"`，`7` 个过程：`6` `public` + `1` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`1 / 37`**（`measure_distance_to_center_led.mvapp`，Tool `#8` `LED Center`）｜**所属分类**：处理 → 测量｜**对照工具**：[Measure_Opposite_Edges.md](../测量对边/Measure_Opposite_Edges.md) ｜ [Measure_Row_Spacing.md](../测量行间距/Measure_Row_Spacing.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`7` 过程 / `7` `<xb>`（含 `_Init`、`_UpdateParams`、`local _Learn` 暴露 `IsAmbiguous`、支持 **`easyTouch+`**）。
  - REA 归档复用：`measure_distance_to_center_led.mvapp`（`ev_91597ea9495e10d66ecbccdb631745468e335315fa04eafdfa8ccc3e9d59c4d5`，`11` 节点 / `13` 条目）。
  - 实机 UIA / `PrintWindow`：Tool `#8` `LED Center (测量平行边)`（`a6_mpe_live.png`，`155,060` B，`249` UIA 节点，`边缘对比度=121`、`边缘宽度=2.3`、`边缘变换=暗到亮`、`对象宽度=1.7581614`、`工具状态=[0; 确定]`、`0.80 毫秒`；XML 存档 `11.398 ms`）。
  - 官方双语手册、`tools_zh_CN.qm`（`16` 条精确词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
- **`[机制级推断]`**：依据 `Measure_Parallel_Edges` 与 `Measure_Row_Spacing` 参数相似度，推断底层基于 1D `GenMeasureRectangle2` + `MeasurePairs`（或 `EdgesSubPix` 配对）计算严格平行边缘宽度。
- **`[未知项]`**：`7` 段 `<xb>` 加密体未解密；与 `Measure_Opposite_Edges` 在底层算子选用上的确切分歧及 `Parallel_Edges` 第 `4/5` 槽半长/全长存储细节未反编译。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染红/绿歧义反馈 ROI、`easyTouch+` 多对累加 |
| **桥接层** | `hdevenginecpp.dll` | 调度 `6` 个 `public` 过程 |
| **工具契约层** | `Measure_Parallel_Edges.mvtool`（`7` 过程） | 封装严格平行边宽度测量、极性控制与 `IsAmbiguous` 歧义提示 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `GenMeasureRectangle2`、`MeasurePairs`、`ImagePointsToWorldPlane` |

#### 图 ①：架构图（严格平行边对测量与歧义检测分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Measure_Parallel_Edges.mvtool (6 public + 1 local / 7 xb)"]
    MVT --> MP["halconcpp.dll::GenMeasureRectangle2 + MeasurePairs (推断)"]
    MP --> CAL["Calibration_Data (可选世界单位)"]
    CAL --> OUT["Parallel_Edges (roi[mv]) + Object_Width"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在矩形 `ROI` 内测量一对严格平行边缘之间的宽度（支持 `easyTouch+` 累加多对与 `Calibration_Data` 世界坐标转换），输出 `Parallel_Edges` 与 `Object_Width`。

### 2.2 MERLIC Creator 实景界面（实机补拍）

#### 图 1：`measure_distance_to_center_led.mvapp` 中 Tool `#8` 实测视图（`a6_mpe_live.png`）

![Measure_Parallel_Edges 在 measure_distance_to_center_led 中的实机界面](./images/a6_mpe_live.png)

- **实测要点**：上游接入 `从文件获取图像`、`通过匹配确定对齐` 与 `确定像素大小`；顶栏露显 `边缘对比度=121`、`边缘宽度=2.3`、`边缘变换=暗到亮`；画布中蓝色矩形 ROI 跨过中间 LED 两侧暗色引脚（箭头向右）；底栏输出 **`对象宽度=1.7581614`** 与 **`工具状态=[0; 确定]`**，状态栏耗时 **`0.80 毫秒`**。

### 2.3 歧义反馈（`IsAmbiguous`）与极性方向

- `local _Learn` 返回 **`IsAmbiguous`**：绿框表示边对唯一清晰，红框表示 ROI 内存在多组候选平行边。
- `Edge_Transition`（默认 `'any'`）由**内向外**判定（与 `Measure_Opposite_Edges` 的“外向内”相反，选型时极易混淆！）。

#### 图 ②：原理图（由内向外极性与 `IsAmbiguous` 红绿反馈）

```mermaid
flowchart LR
    ROI["矩形 ROI (垂直箭头两边 = 目标平行边)"] --> POL["由内向外极性: light_to_dark / dark_to_light / any"]
    POL --> PAIR{"候选平行边对唯一?"}
    PAIR -- "是" --> GRN["绿框清晰 -> 输出 Parallel_Edges + Object_Width"]
    PAIR -- "否 (多对)" --> RED["红框歧义 (IsAmbiguous=1) -> 建议缩小 ROI"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（`easyTouch+` / `_UpdateParams` / 帧测量）

```mermaid
flowchart TD
    M{"调用路径"} -->|"初始化"| IN["_Init(ToolHandle)"]
    M -->|"悬停 / Ctrl 累加"| MC["_MouseMoved / _MouseClicked -> local _Learn(IsAmbiguous)"]
    M -->|"改 Edge_Width"| UP["_UpdateParams(Edge_Width -> Edge_Width_Out)"]
    M -->|"帧运行"| RUN["按 ROI 执行平行边提取 + Calibration_Data 缩放"]
    RUN --> OUT["Parallel_Edges[mv] + Object_Width[mv]"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `7` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`oo`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Measure_Parallel_Edges` | `public` | `io:(Image)` `ic:(ToolHandle, ROI, Alignment_Data, Calibration_Data, Edge_Contrast, Edge_Width, Edge_Transition, Failed_Measurement)` `oc:(Parallel_Edges, Object_Width)` | 主执行入口 |
| 2 | `Measure_Parallel_Edges_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |
| 3 | `Measure_Parallel_Edges_Init` | `public` | `ic:(ToolHandle)` | 初始化句柄 |
| 4 | `Measure_Parallel_Edges_Learn` | `local` | `io:(Image)` `oo:(Edges)` `ic:(ToolHandle, MouseY, MouseX, LengthEdge)` `oc:(Edge_Contrast, Edge_Width, Transition, Row/Col/Angle/Len1/2, IsOkay, IsAmbiguous)` | 学参并检测歧义 |
| 5 | `Measure_Parallel_Edges_MouseClicked` | `public` | `io:(Image)` `ic:(ToolHandle, MouseX/Y, MouseButton, ROI, Edge_Contrast/Width/Transition, Alignment_Data)` `oc:(ROI_Out, 3 项 *_Out)` | `easyTouch+` 确认 |
| 6 | `Measure_Parallel_Edges_MouseMoved` | `public` | `io:(Image)` `oo:(TmpEdges_Out, TmpROI_Out)` `ic:(ToolHandle, MouseX/Y, MouseButton, Edge_Transition, ROI, Alignment_Data)` | 悬停预览 |
| 7 | `Measure_Parallel_Edges_UpdateParams` | `public` | `ic:(Edge_Width, UpdatedParameterName)` `oc:(Edge_Width_Out)` | 边宽轻刷新 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 默认值 / 范围或枚举 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） | `image(byte)` / `mv=false` | 无 `Processing_Region` |
| `ic` | `ROI` / `Alignment_Data` / `Calibration_Data` | `roi` / `hom_mat2d` / `calib_data` | `mv=true` / `mv=true` / 可选 |
| `ic` | `Edge_Contrast`（边缘对比度） | `grayval` / `integer` | `10`，`[1.00, 255.00]` |
| `ic` | `Edge_Width`（边缘宽度） | `extent` / `integerreal` | `2`，`[1.00, 10.00]` |
| `ic` | `Edge_Transition`（边缘变换） | `string` | **`'any'`**（`light_to_dark`/`dark_to_light`/`any`） |
| `ic` | `Failed_Measurement`（测量失败） | `string` | `'ignore'`（`ignore`/`-1`/`*`） |
| `oc` | `Parallel_Edges`（平行边） / `Object_Width`（对象宽度） | `roi` / `any` | 全部 `mv=true` |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（含 `_Init` / `_UpdateParams` / `easyTouch+`）

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者
    participant Host as merlic_creator / rte
    participant Tool as Measure_Parallel_Edges.mvtool

    Host->>Tool: _Info() + _Init(ToolHandle)
    User->>Host: 悬停 / Ctrl 累加单击平行边对
    Host->>Tool: _MouseMoved(...) -> TmpEdges_Out, TmpROI_Out
    Host->>Tool: _MouseClicked(...) -> local _Learn (IsAmbiguous)
    Tool-->>Host: ROI_Out, Edge_Contrast_Out, Edge_Width_Out, Edge_Transition_Out
    User->>Host: 微调 Edge_Width
    Host->>Tool: _UpdateParams(Edge_Width, UpdatedParameterName)
    Tool-->>Host: Edge_Width_Out
    loop 每帧运行
        Host->>Tool: Measure_Parallel_Edges(Image, ROI, Align, Calib, Params)
        Tool-->>Host: Parallel_Edges, Object_Width
    end
```

---

## 4. 特殊机制：与 `Measure_Opposite_Edges` 极性定义相反

`Measure_Parallel_Edges` 缺 `Edge_Completeness` 与 `Angle` 端口，仅面向平行边对宽度（极性**由内向外**），而 [Measure_Opposite_Edges.md](../测量对边/Measure_Opposite_Edges.md) 允许非平行边对并输出最小/最大/平均距离与夹角（极性**由外向内**）。

---

## 5. 官方示例工程拆解（`1 / 37`）

`measure_distance_to_center_led.mvapp` Tool `#8`（`LED Center`）：`Edge_Contrast=121`、`Edge_Width=2.3`、`Edge_Transition=dark_to_light`、`Calibration_Data` `0.02857445 mm/px` → `Object_Width = 1.7581614 mm`（对应 `61.529 px`，XML `11.398 ms`）。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `GenMeasureRectangle2` / `MeasurePairs` | C++=`5` / C++=`14` | 1D 平行边对提取（推断） |
| `ImagePointsToWorldPlane` | C++=`5` | 世界坐标宽度映射（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` 真值 | 官方手册 / `.qm` | 判定 |
| :--- | :--- | :--- | :--- |
| **示例命中 / 26.10 RN** | `1 / 37` / `0` 处点名 | 手册列 `1` 份 | 一致 |
| **过程与 `.qm` 词条** | `7` 过程 / `16` `.qm` 词条 | 完整 | 一致 |

---

## 7. 排错指南与最佳实践

- 若目标边略微倾斜导致宽度失真或需检视 `Used_Edges` 与边缘完整性，请改用 [Measure_Opposite_Edges.md](../测量对边/Measure_Opposite_Edges.md)。
