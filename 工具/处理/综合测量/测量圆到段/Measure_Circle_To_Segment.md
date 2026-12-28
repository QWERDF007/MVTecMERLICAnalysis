# `Measure_Circle_To_Segment`（测量圆到段）逆向分析与技术说明

> **工具源文件**：`Measure_Circle_To_Segment.mvtool`（`9,501` B，SHA-256 `7a84f1c853bf82b1c64bea5fd122695085b1066470e3b60c2a293933e1186e99`，`halcon_version="26.05.0.1"`，`2` 个 `public` 过程，**`0` 个 `local`**，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`2 / 37`**（`measure_distance_segment_circle_calibrated.mvapp`、`examples/containers/observability/data/observability_measure_distance_segment_circle_calibrated.mvapp`）｜**所属分类**：处理 → 综合测量｜**总览索引**：[几何元素间距离与角度综合测量专题解析.md](../几何元素间距离与角度综合测量专题解析.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：仅 `2` 个 `public` 过程（`Measure_Circle_To_Segment` 与 `_Info`，综合测量族中最简结构；无 `local`、无 `_Init`、无 `easyTouch`、无 `Calibration_Data` 输入）。
  - REA 归档复用：`measure_distance_segment_circle_calibrated.mvapp`（`ev_62fe969f...`）、`observability_measure_distance_segment_circle_calibrated.mvapp`（`ev_77651663...`）。
  - 实机 UIA / `PrintWindow` 样本：Tool `#117`（`a6_cts_live.png`，`263,913` B，`215` UIA 节点，`到中心的垂直距离=16.091019`、`到边界的垂直距离=14.303785`、`工具状态=[0; 确定]`、`0.68 毫秒`；XML 存档 `3.381 ms`，差值 `1.787234 mm` = 圆半径；`Chord` / `Intersection_Point_1/2` 为空 `[]`）。
  - 双语手册、`tools_zh_CN.qm`（`12` 条词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
- **`[机制级推断]`**：内部无任何子过程封装，推断直接调用 HALCON `DistancePl`、`ProjectionPl` 与 `IntersectionLineCircle` 求解垂距、垂足及圆-线交点弦长。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；相切临界态时 `Intersection_Point_1` 与 `Intersection_Point_2` 是否输出同一重复点尚未实测。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染垂线距离段、弦与交点 |
| **桥接层** | `hdevenginecpp.dll` | 调度 `2` 个 `public` 过程 |
| **工具契约层** | `Measure_Circle_To_Segment.mvtool` | 最小 `2` 过程解析几何计算与双端标定传播 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `DistancePl`、`ProjectionPl`、`IntersectionLineCircle` |

#### 图 ①：架构图（极简 `2` 过程圆-线解析几何分层）

```mermaid
flowchart LR
    UP["Circle + Segment (矩形取中线)"] --> MVT["Measure_Circle_To_Segment.mvtool (2 public / 0 local / 2 xb)"]
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"] --> MVT
    MVT --> HAL["halconcpp.dll::DistancePl + ProjectionPl + IntersectionLineCircle (推断)"]
    HAL --> OUT["Perp_To_Center/Boundary + Distance_Segment + Projected_Point + Chord + Intersections"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
计算圆与直线段（或延长线）之间的圆心垂距、边界垂距、垂足，并在相交时额外输出弦 `Chord` 与两交点 `Intersection_Point_1/2`。

### 2.2 MERLIC Creator 实景界面（实机补拍）

#### 图 1：`measure_distance_segment_circle_calibrated.mvapp` 中 Tool `#117` 实测视图（`a6_cts_live.png`）

![Measure_Circle_To_Segment 在 measure_distance_segment_circle_calibrated 中的实机界面](./images/a6_cts_live.png)

- **实测要点**：`圆形` 接自 `Define Circle f... (测量圆)`，`段` 接自 `测量最长边缘段`；画布中紫色垂线从孔圆心直达上边缘；底栏输出 **`到中心的垂直距离=16.091019`**、**`到边界的垂直距离=14.303785`**、**`工具状态=[0; 确定]`**（`弦` 空），状态栏耗时 **`0.68 毫秒`**，下游 `到中心的垂直距离` 连入 `Check Thresh... (评估表达式)`。

### 2.3 相离 vs 相交几何语义

- **相离（`d > R`）**：`Perpendicular_Distance_To_Boundary = d - R`，`Chord` 与 `Intersection_Point_1/2` 均为空 `[]`。
- **相交（`d <= R`）**：`Perpendicular_Distance_To_Boundary = 0`，输出弦与交点。

#### 图 ②：原理图（圆心至直边垂距、边界净距与弦交点）

```mermaid
flowchart LR
    CS["圆 (C, R) + 线段 S"] --> DIST["圆心 C 到直线 S 垂距 d + 垂足 Projected_Point"]
    DIST --> CHK{"d <= R (相交)? "}
    CHK -- "是" --> INT["To_Boundary = 0 / 输出 Chord + Intersection_Point_1/2"]
    CHK -- "否 (相离)" --> SEP["To_Boundary = d - R / 弦与交点为空 []"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（等长校验与双端标定计算）

```mermaid
flowchart TD
    IN["接收 Image, Circle[mv], Segment[mv]"] --> LEN{"|Circle| == |Segment| ?"}
    LEN -- "否" --> ERR["不执行测量 / 报错"]
    LEN -- "是" --> CAL["检查双端 IsCalibrated -> 计算垂距与交点"]
    CAL --> OUT["Perp_To_Center / Boundary / Distance_Segment / Projected_Point / Chord / Intersection_1/2"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Measure_Circle_To_Segment` | `public` | `io:(Image)` `ic:(ToolHandle, Circle, Segment)` `oc:(Chord, Intersection_Point_1, Intersection_Point_2, Distance_Segment, Projected_Point, Perpendicular_Distance_To_Center, Perpendicular_Distance_To_Boundary)` | 主执行入口 |
| 2 | `Measure_Circle_To_Segment_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 说明 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） | `image(byte)` / `mv=false` | 画布背景 |
| `ic` | `Circle`（圆形） / `Segment`（段） | `roi` / `mv=true` | 等长双输入 |
| `oc` | `Chord`（弦）/ `Intersection_Point_1/2`（交点 1/2）/ `Distance_Segment`（距离段）/ `Projected_Point`（投影点） | `roi` / `mv=true` | 附加 ROI（相离时前三者空） |
| `oc` | `Perpendicular_Distance_To_Center`（到中心的垂直距离） / `Perpendicular_Distance_To_Boundary`（到边界的垂直距离） | `extent` (`real`, `mv=true`) | 标定/像素距离 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（最简 `2` 过程无交互运行周期）

```mermaid
sequenceDiagram
    autonumber
    participant Host as merlic_creator / rte
    participant Tool as Measure_Circle_To_Segment.mvtool

    Host->>Tool: _Info()
    Tool-->>Host: Version, Configuration, Training
    loop 每帧运行
        Host->>Tool: Measure_Circle_To_Segment(Image, Circle, Segment)
        Tool-->>Host: Perp_To_Center, Perp_To_Boundary, Distance_Segment, Projected_Point, Chord, Intersections
    end
```

---

## 4. 特殊机制：`9,501` B 零子过程极简结构

全部代码收口于主过程（无任何 `local` 辅助过程），依赖输入 ROI 自带双端标定坐标传播物理单位。

---

## 5. 官方示例工程拆解（`2 / 37`）

`measure_distance_segment_circle_calibrated.mvapp`（及容器观测变体 `observability_*.mvapp`）Tool `#117`：双端标定输入 `#115.Circle`（`R=1.787 mm`）+ `#116.Segment`（相离态）→ `To_Center=16.091 mm`、`To_Boundary=14.304 mm`（`16.091 - 14.304 = 1.787 mm` 精确吻合圆半径），XML 耗时 `3.381 ms`。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `DistancePl` / `ProjectionPl` | C++=`3` / C++=`3` | 圆心垂距与垂足（推断） |
| `IntersectionLineCircle` | C++=`1` | 圆-线交点与弦（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | 真值 | 官方手册 | 判定 |
| :--- | :--- | :--- | :--- |
| **示例命中计数** | **`2 / 37`**（含 `observability_*.mvapp`） | 仅列 `1` 份 | 漏列容器观测变体 |
| **26.10.0 发布说明** | `help\release_notes\release_notes.html` | `0` 处点名 | 无变更 |

---

## 7. 排错指南与最佳实践

- 若下游需直接消费 `Chord` 或 `Intersection_Point_1/2`，务必先判断其长度非空（相离时为空 `[]`）；若只需测量圆与一点的距离，请用 [Measure_Circle_To_Point.md](../测量圆到点/Measure_Circle_To_Point.md)。
