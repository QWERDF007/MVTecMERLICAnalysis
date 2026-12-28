# `Measure_Segment_To_Point`（测量段到点）逆向分析与技术说明

> **工具源文件**：`Measure_Segment_To_Point.mvtool`（`11,517` B，SHA-256 `472714c1986df5bd2d53d1fe92f879f9f18a11de454622dce66084081cad6ac0`，`halcon_version="26.05.0.1"`，`3` 个过程：`2` `public` + `1` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`0 / 37`**（在 Creator 只读临时工程补拍默认态）｜**所属分类**：处理 → 综合测量｜**总览索引**：[几何元素间距离与角度综合测量专题解析.md](../几何元素间距离与角度综合测量专题解析.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`3` 过程 / `3` `<xb>`（无 `_Init`、无 `easyTouch`、无 `Calibration_Data` 输入，标定随输入 ROI 携带）。
  - 官方双语手册、`tools_zh_CN.qm`（`11` 条词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
  - 实机 Creator 只读补拍（基于 `measure_distance_segment_circle_calibrated.mvapp` 丢弃退出，不保存）：`a6_stp_default.png`（`249,674` B，`212` UIA 节点，`工具状态=[0; 确定]`、`0.23 毫秒`）。
- **`[机制级推断]`**：依据 `Projected_Point`、`Perpendicular_Distance` 与 `Minimum/Maximum_Segment_Distance`，推断内部基于 `ProjectionPl`、`DistancePl`、`DistancePp` 与 `AngleLx` 计算点到延长直线垂距/垂足与到两段端点的最值距离。
- **`[未知项]`**：`3` 段 `<xb>` 加密体未解密；`Segment` 退化为零长时垂足与方向角的兜底行为未实测。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染垂线距离段与垂足投影点 |
| **桥接层** | `hdevenginecpp.dll` | 调度 `2` 个 `public` 过程 |
| **工具契约层** | `Measure_Segment_To_Point.mvtool` | 封装 `_LoadLineROI` 解包与垂距/端点距计算 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `ProjectionPl`、`DistancePl`、`DistancePp`、`AngleLx` |

#### 图 ①：架构图（零参数段到点投影测量分层）

```mermaid
flowchart LR
    UP["Segment (矩形取中线) + Point (非点取中心)"] --> MVT["Measure_Segment_To_Point.mvtool (3 过程 / 3 xb)"]
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"] --> MVT
    MVT --> LD["local _LoadLineROI (IsCalibrated)"]
    LD --> HAL["halconcpp.dll::ProjectionPl + DistancePl + DistancePp + AngleLx (推断)"]
    HAL --> OUT["Distance_Segment + Projected_Point + Perp/Min/Max_Distance + Orientation"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
计算线段（或矩形中线）与点（或非点 ROI 中心）之间的垂直距离、垂足（可落在延长线上）、距离段方向以及点到线段两端的最小/最大距离。

### 2.2 MERLIC Creator 实景界面（`0/37` 补拍）

#### 图 1：Creator 只读插入 `Measure_Segment_To_Point` 默认态（`a6_stp_default.png`）

![Measure_Segment_To_Point 在 Creator 中的默认界面](./images/a6_stp_default.png)

- **实测要点**：顶栏露显 `图像`、`段`、`点`（无独立参数与 `+` 展开参数）；底栏露显 `垂直距离`、`距离段的方向`、`最小段距离`、`最大段距离` 与 **`工具状态=[0; 确定]`**（`距离段` 与 `投影点` 折叠于 `+` 后），耗时 **`0.23 毫秒`**。

### 2.3 延长线垂足与端点最值距离

- **`Projected_Point`**：可能位于有限线段外部的延长线上；
- **`Minimum_Segment_Distance` / `Maximum_Segment_Distance`**：相对于有限线段（或端点）的最短与最长距离。

#### 图 ②：原理图（垂足投影与有限线段最值距）

```mermaid
flowchart LR
    SEG["有限线段 Segment (两端点 A, B)"] --> PROJ["点 P 向 AB 所在直线投影 -> Projected_Point"]
    PROJ --> PERP["Perpendicular_Distance + Distance_Segment + Orientation"]
    SEG --> MM["Minimum / Maximum_Segment_Distance (至线段区间)"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（等长校验与 `_LoadLineROI`）

```mermaid
flowchart TD
    IN["接收 Image, Segment[mv], Point[mv]"] --> LEN{"|Segment| == |Point| ?"}
    LEN -- "否" --> ERR["不执行测量 / 报错"]
    LEN -- "是" --> LD["local _LoadLineROI -> 解包像素与标定坐标"]
    LD --> OUT["输出 Projected_Point / Distance_Segment / Perp / Orientation / Min / Max"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `3` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Measure_Segment_To_Point` | `public` | `io:(Image)` `ic:(ToolHandle, Segment, Point)` `oc:(Distance_Segment, Projected_Point, Perpendicular_Distance, Orientation_Of_Distance_Segment, Minimum_Segment_Distance, Maximum_Segment_Distance)` | 主执行入口 |
| 2 | `Measure_Segment_To_Point_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |
| 3 | `Measure_Segment_To_Point_LoadLineROI` | `local` | `ic:(ToolHandle, ROI, Index)` `oc:(Row1/2, Col1/2, IsCalibrated, Row1/2Calib, Col1/2Calib, IsOkay)` | 解包线段 ROI 与标定 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 说明 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） | `image(byte)` / `mv=false` | 画布背景 |
| `ic` | `Segment`（段） / `Point`（点） | `roi` / `mv=true` | 数量须严格相同 |
| `oc` | `Distance_Segment`（距离段） / `Projected_Point`（投影点） | `roi` / `mv=true` | 隐藏附加 ROI |
| `oc` | `Perpendicular_Distance`（垂直距离） / `Orientation_Of_Distance_Segment`（距离段的方向） | `extent` / `angle` (`real`, `mv=true`) | 垂距与方向 |
| `oc` | `Minimum_Segment_Distance`（最小段距离） / `Maximum_Segment_Distance`（最大段距离） | `extent` (`real`, `mv=true`) | 端点最值距 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（极简无交互运行周期）

```mermaid
sequenceDiagram
    autonumber
    participant Host as merlic_creator / rte
    participant Tool as Measure_Segment_To_Point.mvtool

    Host->>Tool: _Info()
    Tool-->>Host: Version, Configuration, Training
    loop 每帧运行
        Host->>Tool: Measure_Segment_To_Point(Image, Segment, Point)
        Tool->>Tool: local _LoadLineROI (解包像素与标定坐标)
        Tool-->>Host: Distance_Segment, Projected_Point, Perp, Orientation, Min, Max
    end
```

---

## 4. 特殊机制：无独立 `Calibration_Data` 与双端同标定

与兄弟工具相同，仅当 `Segment` 与 `Point` 双端同时含有效标定槽时才以世界单位输出。

---

## 5. 内存态实测案例（`0 / 37` 官方示例）

官方 `37` 份 `.mvapp` 示例中零命中。基于 `measure_distance_segment_circle_calibrated.mvapp` 只读临时插入观察默认参数面板（详见 §2.2 与 [REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)）。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `ProjectionPl` / `DistancePl` | C++=`3` / C++=`3` | 垂足与垂距（推断） |
| `DistancePp` / `AngleLx` | C++=`3` / C++=`3` | 端点距与方向角（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | 真值 | 手册 / `.qm` | 判定 |
| :--- | :--- | :--- | :--- |
| **示例命中 / 26.10 RN** | `0 / 37` / `0` 处点名 | 无示例 | 一致 |
| **`.qm` 词条** | `11` 条完整 | — | 一致 |

---

## 7. 排错指南与最佳实践

- 若需计算点到圆心的垂直或切线距离，请使用 [Measure_Circle_To_Point.md](../测量圆到点/Measure_Circle_To_Point.md)；若待测对象为两条直边夹角，请使用 [Measure_Segment_To_Segment.md](../测量段到段/Measure_Segment_To_Segment.md)。
