# `Measure_Segment_To_Segment`（测量段到段）逆向分析与技术说明

> **工具源文件**：`Measure_Segment_To_Segment.mvtool`（`37,288` B，SHA-256 `91c5bd3269dd728edbff34e4c745443af8a58b5004500f0f8b408b2f8c55eea1`，`halcon_version="26.05.0.1"`，`10` 个过程：`2` `public` + **`8` `local`**，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`2 / 37`**（`measure_distance_between_corners.mvapp`、`check_saw_angles.mvapp`）｜**所属分类**：处理 → 综合测量｜**总览索引**：[几何元素间距离与角度综合测量专题解析.md](../几何元素间距离与角度综合测量专题解析.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`10` 过程 / `10` `<xb>`（综合测量族中过程最多，`8` 个 `local` 显式处理平行、重叠、射线选择、角平分线与投影垂距；无 `easyTouch` / `_Init` / `Calibration_Data`）。
  - REA 归档复用：`measure_distance_between_corners.mvapp`（`ev_69875652...`）、`check_saw_angles.mvapp`（`ev_cc133a13...`）。
  - 实机 UIA / `PrintWindow`：Tool `#108`（`p4_3_cor_s2.png`，`180` 节点，`角度=99.501088`、`垂直距离=6.0954447`、`工具状态=[0; 确定]`、`0.75 ms`）；**揭开旧文档之谜**：实景图证明**单端口 `段 1` 传入 2 元段元组且 `段 2` 留空即可求交点与夹角**！
  - 双语手册、`tools_zh_CN.qm`（`10` 条词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
- **`[机制级推断]`**：内部基于 `IntersectionLines`、`AngleLl`、`DistancePl`、`ProjectionPl` 实现延长交点、最长射线夹角与四端点最小垂距计算。
- **`[未知项]`**：`10` 段 `<xb>` 加密体未解密；两段完全平行时 `Intersection_Point` 与 `Angle` 的精确返回值尚未实测。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染延长线交点、角平分线与距离段 |
| **桥接层** | `hdevenginecpp.dll` | 调度 `2` 个 `public` 过程 |
| **工具契约层** | `Measure_Segment_To_Segment.mvtool` | 封装 `8` 个 `local` 子过程覆盖平行/重叠/锐钝角与投影垂距 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `IntersectionLines`、`AngleLl`、`DistancePl`、`ProjectionPl` |

#### 图 ①：架构图（`8` 个 `local` 子过程解耦几何退化分支）

```mermaid
flowchart LR
    UP["Segment_1 / Segment_2 (或单口 2 元元组)"] --> MVT["Measure_Segment_To_Segment.mvtool (2 public + 8 local / 10 xb)"]
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"] --> MVT
    MVT --> INT["_LoadROI -> _IntersectionPoint (平行/重叠)"]
    INT --> ANG["_Angle / _AnglesBasic -> _Bisection / _BisectionLine"]
    INT --> DIS["_Distance / _ProjectedDistance (4 端点最小垂距)"]
    ANG --> OUT["Intersection_Point + Angle + Angle_Bisector"]
    DIS --> OUT2["Perpendicular_Distance + Distance_Segment"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
计算两组线段（或矩形中线；亦支持单端口 `Segment_1` 传入 2 元元组）的延长交点、最长射线夹角、角平分线与最小端点投影垂距，双端均标定时自动输出物理单位。

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`measure_distance_between_corners.mvapp` 中 Tool `#108` 实测视图（`p4_3_cor_s2.png`）

![Measure_Segment_To_Segment 在 measure_distance_between_corners 中的实机界面](./images/p4_3_cor_s2.png)

- **实测要点**：上游 `Prepare Intersection Point Calculation 1`（`Measure_Oriented_Edge_Segment`）的 `段`（2 元素元组）**直接连入 `段 1`，`段 2` 无连线留空**；画布绘出延长交点十字与紫色角平分线；底栏输出 `角度=99.501088`、`垂直距离=6.0954447`、`工具状态=[0; 确定]`，耗时 **`0.75 ms`**。

### 2.3 最长射线夹角与四端点最小垂距

- **交点与平行/重叠**：`_IntersectionPoint` 输出 `IsOverlapping` 与 `IsParallelOut`（`Segments_Are_Parallel`）。
- **夹角唯一性**：以交点为顶点，分别取两线段上距交点更远的两条射线所夹之角（保证锐/钝角定义唯一）。
- **垂距**：`_Distance` 与 `_ProjectedDistance` 在 `4` 个端点→对方线段的投影垂距中取最小值。

#### 图 ②：原理图（延长线交点、最长射线夹角与角平分线）

```mermaid
flowchart LR
    S12["线段 S1, S2 (矩形取中线)"] --> IP["延长线求交 (_IntersectionPoint)"]
    IP --> PAR{"Segments_Are_Parallel ?"}
    PAR -- "否" --> RAY["各取距交点最长射线 -> Angle + Angle_Bisector"]
    PAR -- "是" --> PD["平行兜底处理"]
    S12 --> MIN4["4 端点对边投影 -> 取最小 Perpendicular_Distance"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（`8` `local` 子过程调度链）

```mermaid
flowchart TD
    IN["接收 Image, Segment_1[mv], Segment_2[mv]"] --> LD["_LoadROI 解包双端坐标与 IsCalibrated"]
    LD --> IP["_IntersectionPoint -> IsParallelOut / IsOverlapping"]
    IP --> ANG["_Angle / _AnglesBasic -> AngleRad, AngleBisect"]
    ANG --> BIS["_Bisection / _BisectionLine -> Angle_Bisector"]
    IP --> DIS["_Distance / _ProjectedDistance -> Perpendicular_Distance"]
    BIS --> OUT["Intersection_Point / Angle / Angle_Bisector / Distance_Segment / Perpendicular_Distance"]
    DIS --> OUT
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `10` 个过程签名全集

| # | 过程名 | 作用域 | 关键职责与标志 |
| :-: | :--- | :---: | :--- |
| 1 | `Measure_Segment_To_Segment` | `public` | 主执行：`ic:(ToolHandle, Segment_1, Segment_2)` → `oc:(Intersection_Point, Angle_Bisector, Distance_Segment, Angle, Perpendicular_Distance)` |
| 2 | `Measure_Segment_To_Segment_Info` | `public` | 元数据宣告 |
| 3 | `Measure_Segment_To_Segment_Angle` | `local` | 标定/像素双态角度与角平分角 |
| 4 | `Measure_Segment_To_Segment_AnglesBasic` | `local` | 基础角度求解 |
| 5 | `Measure_Segment_To_Segment_Bisection` | `local` | 结合 `Segments_Are_Parallel` 生成角平分线 ROI |
| 6 | `Measure_Segment_To_Segment_BisectionLine` | `local` | 构造角平分线坐标 |
| 7 | `Measure_Segment_To_Segment_Distance` | `local` | 汇总 `4` 端点投影最小垂距 |
| 8 | `Measure_Segment_To_Segment_IntersectionPoint` | `local` | 输出 `IsOverlapping`、`IsParallelOut` 与交点坐标 |
| 9 | `Measure_Segment_To_Segment_LoadROI` | `local` | 解包 `Row1/2, Col1/2, IsCalibrated, *Calib` |
| 10 | `Measure_Segment_To_Segment_ProjectedDistance` | `local` | 计算单点至对边直线投影垂距 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 说明 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） | `image(byte)` / `mv=false` | 画布背景 |
| `ic` | `Segment_1`（段 1） / `Segment_2`（段 2） | `roi` / `mv=true` | 双路等长，或 `Segment_1` 单口传 2 元元组 |
| `oc` | `Intersection_Point`（交点） / `Angle_Bisector`（角平分线） / `Distance_Segment`（距离段） | `roi` / `mv=true` | 交点与衍生线段 ROI |
| `oc` | `Angle`（角度） / `Perpendicular_Distance`（垂直距离） | `angle` / `extent` (`real`, `mv=true`) | 夹角与最小垂距 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（`8` `local` 模块协作）

```mermaid
sequenceDiagram
    autonumber
    participant Host as merlic_creator / rte
    participant Tool as Measure_Segment_To_Segment.mvtool

    Host->>Tool: _Info()
    Tool-->>Host: Version, Configuration, Training
    loop 每帧运行
        Host->>Tool: Measure_Segment_To_Segment(Image, Segment_1, Segment_2)
        Tool->>Tool: _LoadROI -> _IntersectionPoint -> _Angle/_AnglesBasic -> _Bisection/_BisectionLine -> _Distance/_ProjectedDistance
        Tool-->>Host: Intersection_Point, Angle_Bisector, Distance_Segment, Angle, Perpendicular_Distance
    end
```

---

## 4. 特殊机制：为何拥有 `8` 个 `local` 过程与单口双段模式

- 相比兄弟工具（仅 `0–2` 个 `local`），两线段存在延长交点、平行、重叠、锐/钝角二义性、4 端点垂距比较等复杂退化情形，因此原厂拆分了 `8` 个 `local` 子过程隔离职责。
- **单口双段模式（实机 `p4_3_cor_s2.png` 验证）**：`quick_info` 明文支持“前一工具的 ROI 的元组可连接至 `段 1` 和 `段 2`”；实景确认仅接 `段 1`（`2` 元元组）且留空 `段 2` 时同样正常工作。

---

## 5. 官方示例工程拆解（`2 / 37`）

| 示例工程（Tool ID） | 标定态 | 输入连接 | 核心输出 | 耗时（XML / 实机） |
| :--- | :---: | :--- | :--- | :---: |
| `measure_distance_between_corners.mvapp`（`#108`） | `no_calib` | `#106.Segment` → `Segment_1`（单口双段） | `Angle=99.501°`, `Perp=6.095 px`, `Intersection=(692.15, 971.36)` | `3.861 ms` / `0.75 ms` |
| `measure_distance_between_corners.mvapp`（`#109`） | `no_calib` | `#107.Segment` → `Segment_1`（单口双段） | `Angle=155.430°`, `Perp=11.855 px`, `Intersection=(121.47, 771.61)` | `3.588 ms` / — |
| `check_saw_angles.mvapp`（`#57`） | `no_calib` | `#56.Segment`（3）+ `#55.Segment`（3） | `Angle=[88.756°, 88.845°, 88.594°]`, `Perp=[6.270, 5.687, 5.698] px` | `6.574 ms` / — |

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `IntersectionLines` | C++=`1` | 延长线交点（推断） |
| `AngleLl` | C++=`3` | 直线夹角（推断） |
| `DistancePl` / `ProjectionPl` | C++=`3` / C++=`3` | 四端点垂距与投影（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | 真值 | 官方手册 / `.qm` | 判定 |
| :--- | :--- | :--- | :--- |
| **示例命中 / 26.10 RN** | `2 / 37` / `0` 处点名 | 手册列 `2` 份 | 一致 |
| **单口双段模式** | 实机 `p4_3_cor_s2.png` 验证 `段 2` 可留空 | 此前专题摘要误疑 `Segment_2 val=[]` | **已澄清** |

---

## 7. 排错指南与最佳实践

- 若 `Segment_1` 与 `Segment_2` 来自两路工具，务必确保两者长度相等；上游采用 `Measure_Oriented_Edge_Segment` 批量多 ROI 时，建议同时开启 `Failed_Measurement` 防错位。
