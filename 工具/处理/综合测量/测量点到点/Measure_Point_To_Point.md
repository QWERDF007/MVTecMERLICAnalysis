# `Measure_Point_To_Point`（测量点到点）逆向分析与技术说明

> **工具源文件**：`Measure_Point_To_Point.mvtool`（`11,161` B，SHA-256 `684d9f0ee57bc95cfee23a9eed999779a78b1db059c1f189d8744006c8859b5c`，`halcon_version="26.05.0.1"`，`3` 个过程：`2` `public` + `1` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`2 / 37`**（`measure_distance_between_corners.mvapp`、`measure_distance_to_center_led.mvapp`）｜**所属分类**：处理 → 综合测量｜**总览索引**：[几何元素间距离与角度综合测量专题解析.md](../几何元素间距离与角度综合测量专题解析.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`3` 过程 / `3` `<xb>`（无 `_Init`、无 `easyTouch`、无 `Calibration_Data` 输入，标定随输入 ROI 携带）。
  - REA 归档复用：`measure_distance_between_corners.mvapp`（`ev_69875652...`）、`measure_distance_to_center_led.mvapp`（`ev_91597ea9...`）。
  - 实机 UIA / `PrintWindow`：`measure_distance_between_corners.mvapp` Tool `#110`（`p4_3_cor_s3.png`，`183` 节点，`距离=604.62545`、`方向=-70.70915`、`工具状态=[0; 确定]`、`0.52 ms`）；目视捕获 `quick_info` 步骤粘贴瑕疵（写为“垂直于距离段的切线”）。
  - 双语手册、`tools_zh_CN.qm`（`9` 条词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
- **`[机制级推断]`**：内部通过 `DistancePp` 与 `AngleLx` 计算两点欧氏距离、中点 `Center_Point` 与以过 `Point_1` 水平轴为基准的有向角（`-180°..180°`）。
- **`[未知项]`**：`3` 段 `<xb>` 加密体未解密；双点完全重合时的 `Orientation` 兜底值未实测。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染连接线、中心点及双输入上游连线（无手绘/学习状态机） |
| **桥接层** | `hdevenginecpp.dll` | 调度 `2` 个 `public` 过程 |
| **工具契约层** | `Measure_Point_To_Point.mvtool`（`3` 过程） | 校验双输入等长、抽取非点 ROI 中心并传播双端标定 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `DistancePp`、`AngleLx` |

#### 图 ①：架构图（零参数纯几何双点测量分层）

```mermaid
flowchart LR
    UP["Point_1 / Point_2 (任意 ROI 自动取中心)"] --> MVT["Measure_Point_To_Point.mvtool (3 过程 / 3 xb)"]
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"] --> MVT
    MVT --> DP["local _DoProcessing (IsCalibrated 双端检查)"]
    DP --> HAL["halconcpp.dll::DistancePp + AngleLx (推断)"]
    HAL --> OUT["Segment + Center_Point + Distance + Orientation"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
接收两组等长点 ROI（或任意非点 ROI 自动取中心点），输出连线 `Segment`、中点 `Center_Point`、距离 `Distance` 与相对过 `Point_1` 水平线的方向角 `Orientation`（双端均标定时输出物理单位）。

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`measure_distance_between_corners.mvapp` 中 Tool `#110` 实测视图（`p4_3_cor_s3.png`）

![Measure_Point_To_Point 在 measure_distance_between_corners 中的实机界面](./images/p4_3_cor_s3.png)

- **实测要点**：`点 1` 与 `点 2` 分别接自两个 `Measure_Segment_To_Segment.交点`；画布紫色连接线与中点十字清晰可见；底栏输出 **`距离=604.62545`**、**`方向=-70.70915`**、**`工具状态=[0; 确定]`**，耗时 **`0.52 ms`**。**目视发现 `quick_info` 瑕疵**：右栏写 `→将立即显示到最近点的距离和垂直于距离段的切线`（本工具无切线概念，疑似粘贴自 `Measure_Circle_To_Point`）。

### 2.3 双端同标定与中心降维原理

- 非点 ROI 接入自动取其几何中心；
- **双端同标定**：仅当 `Point_1` 与 `Point_2` 同时包含有效标定时 `IsCalibrated=1`，否则整体退化为像素域。

#### 图 ②：原理图（中心抽取、双端标定检查与极坐标输出）

```mermaid
flowchart LR
    P1["Point_1 (非点取中心)"] --> CHK{"IsCalibrated_1 == 1 且 IsCalibrated_2 == 1 ?"}
    P2["Point_2 (非点取中心)"] --> CHK
    CHK -- "是" --> WLD["世界坐标 RowA/BCalib, ColA/BCalib"]
    CHK -- "否" --> PIX["像素坐标 RowA/B, ColA/B"]
    WLD --> CALC["Segment + Center_Point + Distance + Orientation (-180..180)"]
    PIX --> CALC
```

### 2.4 算法流程推演

#### 图 ③：流程图（等长校验与逐对 `_DoProcessing`）

```mermaid
flowchart TD
    IN["接收 Image, Point_1[mv], Point_2[mv]"] --> LEN{"|Point_1| == |Point_2| ?"}
    LEN -- "否" --> ERR["不执行测量 / 报错"]
    LEN -- "是" --> LP["逐对调用 local _DoProcessing"]
    LP --> OUT["输出 Segment / Center_Point / Distance / Orientation"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `3` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Measure_Point_To_Point` | `public` | `io:(Image)` `ic:(ToolHandle, Point_1, Point_2)` `oc:(Segment, Center_Point, Distance, Orientation)` | 主执行入口 |
| 2 | `Measure_Point_To_Point_DoProcessing` | `local` | `ic:(ToolHandle, Segment, Index, RowA/B, ColumnA/B, IsCalibrated, RowA/BCalib, ColumnA/BCalib, CenterPoint, Distance, Orientation)` `oc:(LineOut, CenterPointOut, DistanceOut, AngleOut)` | 单对距离与方向计算 |
| 3 | `Measure_Point_To_Point_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 说明 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） | `image(byte)` / `mv=false` | 画布背景 |
| `ic` | `Point_1`（点 1） / `Point_2`（点 2） | `roi` / `mv=true` | 数量须严格相等 |
| `oc` | `Segment`（段） / `Center_Point`（中心点） | `roi` / `mv=true` | 连线与中点 ROI |
| `oc` | `Distance`（距离） / `Orientation`（方向） | `extent` / `angle` (`real`, `mv=true`) | 标定/像素距离与角度 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（极简无交互运行周期）

```mermaid
sequenceDiagram
    autonumber
    participant Host as merlic_creator / rte
    participant Tool as Measure_Point_To_Point.mvtool

    Host->>Tool: Measure_Point_To_Point_Info()
    Tool-->>Host: Version, Configuration, Training
    loop 每帧运行
        Host->>Tool: Measure_Point_To_Point(Image, Point_1, Point_2)
        Tool->>Tool: local _DoProcessing (逐对计算并检查 IsCalibrated)
        Tool-->>Host: Segment, Center_Point, Distance, Orientation
    end
```

---

## 4. 特殊机制：无独立 `Calibration_Data` 端口

与 `Measure_*` 单特征工具不同，本族全部 `5` 个综合测量工具均不接收外部 `Calibration_Data` 或 `Alignment_Data`，完全依赖上游几何 ROI 自带的标定坐标槽。

---

## 5. 官方示例工程拆解（`2 / 37`）

| 示例工程（Tool ID） | 标定态 | 上游输入 | 输出结果 | 耗时（XML / 实机） |
| :--- | :---: | :--- | :--- | :---: |
| `measure_distance_between_corners.mvapp`（`#110`） | `no_calib` | `#109.Intersection_Point` + `#108.Intersection_Point` | `Distance=604.625 px`, `Orientation=-70.709°` | `2.589 ms` / `0.52 ms` |
| `measure_distance_to_center_led.mvapp`（`#11`） | **双端标定** | `#5.Center_Points` + `#6/7.Center_Points` | `Distance=10.675 mm`, `Orientation=-179.276°` | `3.154 ms` / — |

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `DistancePp` / `AngleLx` | C++=`3` / C++=`3` | 两点距离与方向角（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | 真值 | 官方 `quick_info` / 手册 | 判定 |
| :--- | :--- | :--- | :--- |
| **`quick_info` 步骤说明** | 本工具无切线输出 | `p4_3_cor_s3.png` 实测写 **`“垂直于距离段的切线”`** | **原厂拷贝残留** |
| **示例命中 / 26.10 RN** | `2 / 37` / `0` 处点名 | 手册列 `2` 份 | 一致 |

---

## 7. 排错指南与最佳实践

- 若输入两路 ROI 标定态不一致（一路已标定、一路未标定），输出将静默退化回像素单位；批量测量时务必确保 `Point_1` 与 `Point_2` 元组等长。
