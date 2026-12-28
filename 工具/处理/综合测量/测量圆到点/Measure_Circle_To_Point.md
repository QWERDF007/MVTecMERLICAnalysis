# `Measure_Circle_To_Point`（测量圆到点）逆向分析与技术说明

> **工具源文件**：`Measure_Circle_To_Point.mvtool`（`14,917` B，SHA-256 `63e51e34170e842f91ad4fb4752cbbc5d7a6c55df539771980521c68b4fb89e1`，`halcon_version="26.05.0.1"`，`4` 个过程：`2` `public` + `2` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`0 / 37`**（在 Creator 只读临时工程补拍默认态）｜**所属分类**：处理 → 综合测量｜**总览索引**：[几何元素间距离与角度综合测量专题解析.md](../几何元素间距离与角度综合测量专题解析.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`4` 过程 / `4` `<xb>`（无 `_Init`、无 `easyTouch`、无 `Calibration_Data` 输入，标定随输入 ROI 携带）；含 `local _GenCalibLine` 与 `local _GenMaxLine`（生成 `Secant`）。
  - **原厂错译实锤**：英文端口 **`Secant`（割线）** 在 `.qm` 与 `zh-cn` 手册中均被误译为 **`正切`**！
  - 官方双语手册、`tools_zh_CN.qm`（`15` 条词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
  - 实机 Creator 只读补拍（基于 `measure_distance_segment_circle_calibrated.mvapp` 丢弃退出，不保存）：`a6_ctp_default.png`（`249,599` B，`215` UIA 节点，`工具状态=[0; 确定]`、`0.25 毫秒`）；**实机证实 `Measure_Point_To_Point` 的 `quick_info` 错句（`→将立即显示到最近点的距离和垂直于距离段的切线`）正是拷贝自本工具**！
- **`[机制级推断]`**：内部基于 `DistancePp` 与 `AngleLx` 计算点到圆心、最近点与最远点的距离及两条垂直于连心线的切线辅助段（长等于直径）。
- **`[未知项]`**：`4` 段 `<xb>` 加密体未解密；`Point` 位于圆内部时 `Distance_To_Closest_Point` 是否带负号未实测验证。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染割线/最近与最远切线/距离段 |
| **桥接层** | `hdevenginecpp.dll` | 调度 `2` 个 `public` 过程 |
| **工具契约层** | `Measure_Circle_To_Point.mvtool` | 封装圆-点径向极值、割线与双切线生成 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `DistancePp`、`AngleLx` |

#### 图 ①：架构图（圆-点径向几何与双辅助切线分层）

```mermaid
flowchart LR
    UP["Circle + Point (非点取中心)"] --> MVT["Measure_Circle_To_Point.mvtool (2 public + 2 local / 4 xb)"]
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"] --> MVT
    MVT --> GC["local _GenCalibLine / _GenMaxLine (Secant)"]
    GC --> HAL["halconcpp.dll::DistancePp + AngleLx (推断)"]
    HAL --> OUT["Orientation + Distance_To_Center/Closest/Farthest + Secant + Tangents"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
计算圆（`Circle`）与点（`Point`）之间的圆心距、到圆周最近点/最远点的距离及方位角，并输出割线 `Secant`、最近/最远切线（长等于直径）等 `6` 项辅助几何 ROI。

### 2.2 MERLIC Creator 实景界面（`0/37` 补拍）

#### 图 1：Creator 只读插入 `Measure_Circle_To_Point` 默认态（`a6_ctp_default.png`）

![Measure_Circle_To_Point 在 Creator 中的默认界面](./images/a6_ctp_default.png)

- **实测要点**：顶栏露显 `图像`、`圆形`、`点`；底栏默认露显 `方向`、`到中心的距离`、`到最近点的距离`、`到最远点的距离` 与 **`工具状态=[0; 确定]`**（`6` 项辅助 ROI 折叠于 `+` 后），耗时 **`0.25 毫秒`**；右侧 `quick_info` 含原句 `→将立即显示到最近点的距离和垂直于距离段的切线`（实证为 `Measure_Point_To_Point` 拷贝残留之源）。

### 2.3 `Secant` 错译澄清与几何构造

- `Closest_Point` 与 `Farthest_Point` 位于圆心与 `Point` 连线穿过圆周的两端交点；
- `Secant`（中文误译为 **`正切`**）：实际是连接 `Point` 与 `Closest_Point` 的线段 ROI（由 `_GenMaxLine` 构造）；
- `Closest_Tangent` / `Farthest_Tangent`：过最近/最远点垂直于连心线的真切线（长度等于圆直径）。

#### 图 ②：原理图（连心线极值点、`Secant` 与双切线）

```mermaid
flowchart LR
    CP["圆心 C + 点 P"] --> ANG["Orientation (-180..180) + Distance_To_Center (d)"]
    ANG --> CL["Closest_Point (|d - R|) + Closest_Tangent"]
    ANG --> FA["Farthest_Point (d + R) + Farthest_Tangent"]
    CL --> SEC["Secant (点 P 至最近点连线, 中文误译 '正切')"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（等长校验与双辅助生成子过程）

```mermaid
flowchart TD
    IN["接收 Image, Circle[mv], Point[mv]"] --> LEN{"|Circle| == |Point| ?"}
    LEN -- "否" --> ERR["不执行测量 / 报错"]
    LEN -- "是" --> CALC["计算连心距 / 极值点 / Orientation"]
    CALC --> SUB["调用 _GenCalibLine + _GenMaxLine (Secant)"]
    SUB --> OUT["输出 4 标量 + 6 辅助 ROI"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `4` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Measure_Circle_To_Point` | `public` | `io:(Image)` `ic:(ToolHandle, Circle, Point)` `oc:(Secant, Closest_Point, Farthest_Point, Closest_Tangent, Farthest_Tangent, Distance_Segment, Orientation, Distance_To_Center, Distance_To_Closest_Point, Distance_To_Farthest_Point)` | 主执行入口 |
| 2 | `Measure_Circle_To_Point_GenCalibLine` | `local` | `ic:(ToolHandle, Row, Column, AngleRad)` `oc:(RowExt1, ColExt1, RowExt2, ColExt2)` | 生成标定切线/延长端点 |
| 3 | `Measure_Circle_To_Point_GenMaxLine` | `local` | `io:(Image)` `ic:(ToolHandle, Row, Column, AngleRad, Radius)` `oc:(Secant)` | 生成 `Secant` 线段 |
| 4 | `Measure_Circle_To_Point_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 说明 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） | `image(byte)` / `mv=false` | 画布背景 |
| `ic` | `Circle`（圆形） / `Point`（点） | `roi` / `mv=true` | 等长双输入 |
| `oc` | `Secant`（**`正切`，误译**）/ `Closest_Point` / `Farthest_Point` / `Closest_Tangent` / `Farthest_Tangent` / `Distance_Segment` | `roi` / `mv=true` | `6` 项辅助几何 ROI |
| `oc` | `Orientation`（方向）/ `Distance_To_Center` / `Closest_Point` / `Farthest_Point` | `angle` / `extent` (`real`, `mv=true`) | `4` 项标量输出 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无交互运行周期）

```mermaid
sequenceDiagram
    autonumber
    participant Host as merlic_creator / rte
    participant Tool as Measure_Circle_To_Point.mvtool

    Host->>Tool: _Info()
    Tool-->>Host: Version, Configuration, Training
    loop 每帧运行
        Host->>Tool: Measure_Circle_To_Point(Image, Circle, Point)
        Tool->>Tool: local _GenCalibLine + _GenMaxLine (Secant)
        Tool-->>Host: 6 项辅助 ROI + 4 项标量距离与方向
    end
```

---

## 4. 特殊机制：`10` 项输出居综合测量族之首

本工具是 `5` 个综合测量距离/角度工具中输出端口最丰富的一个（`6` 个几何 ROI + `4` 个标量），可同时替代圆心距、最大/最小壁厚余量与切线边界构造。

---

## 5. 内存态实测案例（`0 / 37` 官方示例）

官方 `37` 份 `.mvapp` 示例中零命中。基于 `measure_distance_segment_circle_calibrated.mvapp` 只读临时插入观察默认参数面板（详见 §2.2 与 [REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)）。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `DistancePp` / `AngleLx` | C++=`3` / C++=`3` | 圆心距与连心线方位角（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` / 英文真值 | 官方 `zh-cn` 手册 / `.qm` | 判定 |
| :--- | :--- | :--- | :--- |
| **`Secant` 译名** | `Secant`（割线 / 点至最近点线段） | 译作 **`正切`** | **原厂明显错译** |
| **示例命中 / 26.10 RN** | `0 / 37` / `0` 处点名 | 无示例 | 一致 |

---

## 7. 排错指南与最佳实践

- 若需计算圆到直边的垂直距离与弦长/交点，请使用 [Measure_Circle_To_Segment.md](../测量圆到段/Measure_Circle_To_Segment.md)；连线时勿将中文名为 `正切` 的 `Secant` 端口误认为真切线（真切线为 `最近切线` / `最远切线`）。
