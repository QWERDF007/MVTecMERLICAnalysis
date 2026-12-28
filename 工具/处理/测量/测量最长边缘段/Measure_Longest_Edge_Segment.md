# `Measure_Longest_Edge_Segment`（测量最长边缘段）逆向分析与技术说明

> **工具源文件**：`Measure_Longest_Edge_Segment.mvtool`（`28,994` B，SHA-256 `2388705e31ac97b56b777a392c9da315a90381b5a8b0e822d6afe95003a5d421`，`halcon_version="26.05.0.1"`，`7` 个过程：`6` `public` + `1` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`2 / 37`**（`measure_distance_segment_circle_calibrated.mvapp`、`examples/containers/observability/data/observability_measure_distance_segment_circle_calibrated.mvapp`）｜**所属分类**：处理 → 测量｜**对照工具**：[Measure_Longest_Line_Segment.md](../测量最长线段/Measure_Longest_Line_Segment.md) ｜ [Measure_Oriented_Edge_Segment.md](../测量定向边缘段/Measure_Oriented_Edge_Segment.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`7` 过程 / `7` `<xb>`（含 `_Init`、`_LearnComplete` 与 `easyTouch`/`easyTouch+`）；**无 `Edge_Transition` 参数**。
  - REA 归档复用：`measure_distance_segment_circle_calibrated.mvapp`（`ev_62fe969f...`，`9→9`）与 `observability_measure_distance_segment_circle_calibrated.mvapp`（`ev_77651663...`，`9→9`）。
  - 实机 UIA / `PrintWindow` 样本：Tool `#116`（`a6_mles_live.png`，`271,752` B，`235` UIA 节点，`边缘对比度=49.0`、`边缘宽度=4.0`、`段长度=55.047561`、`段方向=89.336345`、`工具状态=[0; 确定]`、`1.99 毫秒`；XML 存档 `6.515 ms`）。
  - 官方双语手册、`tools_zh_CN.qm`（`15` 条词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
- **`[机制级推断]`**：依据 `DoSegmentation` 轮廓输出与 `Edge_Contrast`/`Edge_Width`，推断底层使用 `EdgesSubPix` + 轮廓长度排序 + `FitLineContourXld` 提取最长阶跃边缘段。
- **`[未知项]`**：`7` 段 `<xb>` 加密体未解密；多轮廓拼接阈值与精确长度过滤准则未静态解码。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 分发 `easyTouch`/`easyTouch+` 事件、渲染最长边缘段与推荐 ROI |
| **桥接层** | `hdevenginecpp.dll` | 调度 `6` 个 `public` 过程 |
| **工具契约层** | `Measure_Longest_Edge_Segment.mvtool` | 封装无极性约束的最长阶跃边缘段提取与标定变换 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `EdgesSubPix`、`FitLineContourXld`、`SelectContoursXld`、`AngleLx`、`ImagePointsToWorldPlane` |

#### 图 ①：架构图（无极性约束最长阶跃边缘提取分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Measure_Longest_Edge_Segment.mvtool (6 public + 1 local / 7 xb)"]
    MVT --> EDG["halconcpp.dll::EdgesSubPix + FitLineContourXld (推断)"]
    EDG --> CAL["AngleLx + ImagePointsToWorldPlane (推断)"]
    CAL --> OUT["Segment + Segment_Length + Segment_Orientation + Edge_Contour"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在单通道字节图（彩图取红通道）的搜索域（`ROI` 并集 `Processing_Region`）内自动搜索并拟合最长的一段阶跃边缘（**不区分暗到亮/亮到暗极性**），输出线段 ROI、长度、角度与轮廓。

### 2.2 MERLIC Creator 实景界面（实机补拍）

#### 图 1：`measure_distance_segment_circle_calibrated.mvapp` 中 Tool `#116` 实测视图（`a6_mles_live.png`）

![Measure_Longest_Edge_Segment 在 measure_distance_segment_circle_calibrated 中的实机界面](./images/a6_mles_live.png)

- **实测要点**：上游直连 `从文件获取图像`、`确定像素大小`（`0.15860919 mm/px`）与 `确定与直线边缘对齐`；顶栏露显 `边缘对比度=49.0`、`边缘宽度=4.0`；画布上沿蓝色矩形框贴合工件顶部直边并拟合出紫色线段；底栏输出 **`段长度=55.047561`**、**`段方向=89.336345`**、**`工具状态=[0; 确定]`**，状态栏耗时 **`1.99 毫秒`**，下游 `段` 直连 `测量圆到段`。

### 2.3 无极性阶跃边缘与 `_LearnComplete` 自动荐框

- 与 `Measure_Oriented_Edge_Segment` 相比，**无 `Edge_Transition` 与 `Minimum_Edge_Completeness`**，直接选取轮廓最长段；
- 与 `Measure_Longest_Line_Segment` 相比，检测**单侧明暗阶跃边缘**而非带宽度亮/暗细线。

#### 图 ②：原理图（阶跃边缘剖面与最长段筛选）

```mermaid
flowchart LR
    DOM["Image + ROI / Processing_Region + Alignment_Data"] --> SUB["EdgesSubPix (Edge_Contrast / Edge_Width)"]
    SUB --> LONG["选取最长连续边缘段 (无极性过滤)"]
    LONG --> FIT["FitLineContourXld -> Segment + Length + Orientation"]
    FIT --> CAL["Calibration_Data -> 世界坐标转换"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（`easyTouch+` `_LearnComplete` 荐框与帧测量）

```mermaid
flowchart TD
    M{"调用路径"} -->|"初始化"| IN["_Init(ToolHandle)"]
    M -->|"点击学习"| MC["_MouseClicked -> _LearnComplete (输出建议矩形 ROI)"]
    M -->|"帧运行"| DS["local _DoSegmentation(Edge_Contrast, Edge_Width)"]
    DS --> OUT["输出 Segment / Segment_Length / Segment_Orientation / Edge_Contour"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `7` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`oo`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Measure_Longest_Edge_Segment` | `public` | `io:(Image, Processing_Region)` `oo:(Edge_Contour)` `ic:(ToolHandle, ROI, Calibration_Data, Alignment_Data, Edge_Contrast, Edge_Width, Failed_Measurement)` `oc:(Segment, Segment_Length, Segment_Orientation)` | 主执行入口 |
| 2 | `Measure_Longest_Edge_Segment_DoSegmentation` | `local` | `io:(Image)` `oo:(EdgeSegments)` `ic:(ToolHandle, Edge_Contrast, Edge_Width)` | 边缘分割内核 |
| 3 | `Measure_Longest_Edge_Segment_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |
| 4 | `Measure_Longest_Edge_Segment_Init` | `public` | `ic:(ToolHandle)` | 初始化句柄 |
| 5 | `Measure_Longest_Edge_Segment_LearnComplete` | `public` | `io:(Image)` `ic:(ToolHandle, Row, Column)` `oc:(Edge_Contrast, Edge_Width, Row/Col/Angle/Length1/2ROI, IsOkay)` | 学参并生成外接矩形 ROI |
| 6 | `Measure_Longest_Edge_Segment_MouseClicked` | `public` | `io:(Image, Processing_Region)` `ic:(ToolHandle, MouseX/Y[mv], MouseButton[mv], ROI, Alignment_Data, Edge_Contrast, Edge_Width)` `oc:(ROI_Out, Contrast_Out, Width_Out)` | `easyTouch+` 确认 |
| 7 | `Measure_Longest_Edge_Segment_MouseMoved` | `public` | `io:(Image, Processing_Region)` `oo:(TempEdgeSegment_Out, TempROI_Out)` `ic:(ToolHandle, MouseX/Y, MouseButton, ROI, Alignment_Data)` | 悬停预览 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 默认值 / 范围或枚举 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） / `Processing_Region`（处理区域） | `image(byte)` / `region(opt)` | `multichannel=false` |
| `ic` | `ROI`（ROI） / `Alignment_Data`（对齐数据） / `Calibration_Data`（标定数据） | `roi` / `hom_mat2d` / `calib_data` | `mv=true` / `mv=true` / 可选 |
| `ic` | `Edge_Contrast`（边缘对比度） | `grayval` / `integer` | `20`，`[1.00, 255.00]` |
| `ic` | `Edge_Width`（边缘宽度） | `extent` / `integerreal` | `2.0`，`[0.00, 10.00]` |
| `ic` | `Failed_Measurement`（测量失败） | `string` | `'ignore'`（`ignore`/`-1`/`*`） |
| `oo` | `Edge_Contour`（边缘轮廓） | `xld` / `mv=optional` | 默认隐藏 |
| `oc` | `Segment`（段）/ `Segment_Length`（段长度）/ `Segment_Orientation`（段方向） | `roi` / `any` / `any` | 全部 `mv=true` |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（含 `_Init` 与 `public _LearnComplete`）

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者
    participant Host as merlic_creator / rte
    participant Tool as Measure_Longest_Edge_Segment.mvtool

    Host->>Tool: _Info() + _Init(ToolHandle)
    User->>Host: 悬停 / 点击目标边缘
    Host->>Tool: _MouseMoved(...) -> TempEdgeSegment_Out, TempROI_Out
    Host->>Tool: _MouseClicked(...) -> _LearnComplete
    Tool-->>Host: ROI_Out, Edge_Contrast_Out, Edge_Width_Out
    loop 每帧运行
        Host->>Tool: Measure_Longest_Edge_Segment(Image, Processing_Region, ROI, Calib, Align, Params)
        Tool-->>Host: Edge_Contour, Segment, Segment_Length, Segment_Orientation
    end
```

---

## 4. 特殊机制：无极性约束与 `Failed_Measurement`

相比 [Measure_Oriented_Edge_Segment.md](../测量定向边缘段/Measure_Oriented_Edge_Segment.md)，本工具在来料翻转导致亮暗反转时无需切极性，直接返回区域内最长边；配合 `Failed_Measurement` 可维持多 ROI 索引对齐。

---

## 5. 官方示例工程拆解（`2 / 37`）

`measure_distance_segment_circle_calibrated.mvapp`（及容器观测副本 `observability_measure_distance_segment_circle_calibrated.mvapp`）Tool `#116`：`Edge_Contrast=49`, `Edge_Width=4`、`Calibration_Data`（`0.15860919 mm/px`）→ `Segment_Length=55.04756 mm`、`Segment_Orientation=89.3363°`（XML `6.515 ms`），下游接至 `#117` [Measure_Circle_To_Segment.md](../../综合测量/测量圆到段/Measure_Circle_To_Segment.md)。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `EdgesSubPix` / `FitLineContourXld` | C++=`5` / C++=`5` | 亚像素边缘提取与直线拟合（推断） |
| `SelectContoursXld` / `LengthXld` | C++=`4` / C++=`2` | 最长轮廓筛选（推断） |
| `AngleLx` / `ImagePointsToWorldPlane` | C++=`3` / C++=`5` | 角度与世界坐标（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` / 文件系统真值 | 官方 `zh-cn` 手册 | 判定 |
| :--- | :--- | :--- | :--- |
| **不存在的 `边缘变换`** | `<interface>` **无 `Edge_Transition`** | 手册残留 **`“如果‘边缘变换’设置为‘暗到亮’”`** | **原厂拷贝残留** |
| **示例命中计数** | **`2 / 37`**（含 `observability_*.mvapp`） | 手册仅列 `1` 份 | 漏列容器观测变体 |
| **空域规则表述** | 单空取非空侧 | 写 **`“其中一个为空，将处理两者交集的图像部分”`** | **共性模板错译** |
| **26.10.0 发布说明** | `help\release_notes\release_notes.html` | `0` 处点名 | 无变更 |

---

## 7. 排错指南与最佳实践

- 若目标边旁存在更长的干扰边界且极性相反，请切换至 [Measure_Oriented_Edge_Segment.md](../测量定向边缘段/Measure_Oriented_Edge_Segment.md) 锁定方向与极性。
