# `Measure_Oriented_Edge_Segment`（测量定向边缘段）逆向分析与技术说明

> **工具源文件**：`Measure_Oriented_Edge_Segment.mvtool`（`21,728` B，SHA-256 `21c454cd743da6893eb059c4836f5885e681f739fdb9b7391712f0a684fcf568`，`halcon_version="26.05.0.1"`，`5` 个 `public` 过程，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`2 / 37`**（`measure_distance_between_corners.mvapp`、`check_saw_angles.mvapp`）｜**所属分类**：处理 → 测量｜**对照工具**：[Measure_Longest_Edge_Segment.md](../测量最长边缘段/Measure_Longest_Edge_Segment.md) ｜ [Measure_Segment_To_Segment.md](../../综合测量/测量段到段/Measure_Segment_To_Segment.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`5` 个 `public` 过程（**`0` 个 `local`**，测量族最精简结构；**无 `Processing_Region`**，含 `_Init` 与 `easyTouch`/`easyTouch+`）。
  - REA 归档复用：`measure_distance_between_corners.mvapp`（`ev_6987565228b8795e746db78c67b2704a8d8b90477e0d1259fe75dee3b0f8f64b`，`9→9`）、`check_saw_angles.mvapp`（`ev_cc133a13ecdf67de93eff434feda13298b1f1dd110162ca31deafe0d137943c6`，`7→7`）。
  - 实机 UIA / `PrintWindow`：Tool `#106`（`p4_3_cor_s1.png`，`214` 节点，`边缘对比度=119.45926`、`边缘宽度=3.7906977`、`边缘变换=暗到亮`、`最小边缘完整性=0.308`、`段长度=[567.1074; 43...]`、`1.98 ms`）。
  - 官方双语手册、`quick_info`、`tools_zh_CN.qm`（`20` 条精确词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
- **`[机制级推断]`**：依据手册说明及 `Used_Edges` 输出，推断通过 `EdgesSubPix` 提取亚像素轮廓后沿 ROI 方向投影筛选符合 `Edge_Transition` 与 `Minimum_Edge_Completeness` 的直线边缘段（候选导出 `EdgesSubPix`、`FitLineContourXld`、`AngleLx`）。
- **`[未知项]`**：`5` 段 `<xb>` 加密体未解密；同一矩形 ROI 内存在多段候选边缘时的排序策略与 `'any'` 极性打分优先级未静态验证。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染紫色定向矩形 ROI 与 `Used_Edges`，分发 `easyTouch`/`easyTouch+` |
| **桥接层** | `hdevenginecpp.dll` | 调度全部 `5` 个 `public` 过程 |
| **工具契约层** | `Measure_Oriented_Edge_Segment.mvtool` | 封装单/多定向矩形 ROI 边缘测量与极性/完整性门限 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `EdgesSubPix`、`FitLineContourXld`、`AngleLx`、`ImagePointsToWorldPlane` |

#### 图 ①：架构图（极简 `5` 过程定向边缘提取分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Measure_Oriented_Edge_Segment.mvtool (5 public / 5 xb)"]
    MVT --> EDG["halconcpp.dll::EdgesSubPix + FitLineContourXld (推断)"]
    EDG --> ANG["AngleLx + Calibration_Data (推断)"]
    ANG --> OUT["Segment + Segment_Length + Segment_Orientation + Edge_Completeness + Used_Edges"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在单通道字节图（彩图取红通道）的矩形 `ROI` 内沿箭头方向提取符合对比度、宽度、极性变换与最小完整性门槛的直线边缘段，常作为 `Measure_Segment_To_Segment` 等综合测量节点的上游几何输入。

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`measure_distance_between_corners.mvapp` 中 Tool `#106` 实测视图（`p4_3_cor_s1.png`）

![Measure_Oriented_Edge_Segment 在 measure_distance_between_corners 中的实机界面](./images/p4_3_cor_s1.png)

- **实测要点**：单个节点内含两个紫色定向矩形 `ROI`（右竖边与下横边），实测输出 `段长度=[567.1074; 43...]`、`段方向=[81.727623; 1...]`、`边缘完整性=[0.56; 1.0]`、`工具状态=[0; 确定]`、`1.98 毫秒`（XML 存档 `7.2 ms`）；其 `段` 元组直接下游连入 `Get Intersection Point 1`（`Measure_Segment_To_Segment`）的**单端口 `段 1`**。

### 2.3 定向极性耦合与完整性门槛

- **`easyTouch` 模式**：自动决定 `Edge_Transition` 并旋转 ROI 箭头与边缘方向对齐。
- **手动/连线 ROI 模式**：`Edge_Transition` 作为搜索过滤条件沿当前 ROI 方向过滤。
- **`Minimum_Edge_Completeness`**（默认 `0.4`，`[0.10, 1.00]`）：低于该比例的候选段被丢弃。

#### 图 ②：原理图（沿 ROI 方向极性筛选与完整性占比）

```mermaid
flowchart LR
    ROI["定向矩形 ROI (箭头方向 = 极性方向)"] --> SUB["EdgesSubPix 提取亚像素轮廓"]
    SUB --> POL{"Edge_Transition"}
    POL -- "dark_to_light / light_to_dark / any" --> FIT["FitLineContourXld 拟合主段"]
    FIT --> COMP["检查 Edge_Completeness >= Min (0.10..1.00)"]
    COMP --> OUT["输出 Segment / Length / Orientation / Used_Edges"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（`easyTouch+` 点击学习与多 ROI 批量测量）

```mermaid
flowchart TD
    M{"调用路径"} -->|"初始化"| IN["_Init(ToolHandle)"]
    M -->|"悬停 / Ctrl 累加"| MC["_MouseMoved / _MouseClicked (返回 ROI_Out 与 3 参数)"]
    M -->|"帧运行"| AL["应用 Alignment_Data 变换各矩形 ROI"]
    AL --> LP["逐 ROI 提取定向边缘段并过滤极性与完整性"]
    LP --> CAL["若含 Calibration_Data -> 转换至世界坐标"]
    CAL --> OUT["Segment / Length / Orientation / Edge_Completeness / Used_Edges"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `5` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`oo`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Measure_Oriented_Edge_Segment` | `public` | `io:(Image)` `oo:(Used_Edges)` `ic:(ToolHandle, ROI, Calibration_Data, Alignment_Data, Edge_Contrast, Edge_Width, Edge_Transition, Minimum_Edge_Completeness, Failed_Measurement)` `oc:(Segment, Segment_Length, Segment_Orientation, Edge_Completeness)` | 主执行入口 |
| 2 | `Measure_Oriented_Edge_Segment_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |
| 3 | `Measure_Oriented_Edge_Segment_Init` | `public` | `ic:(ToolHandle)` | 初始化句柄 |
| 4 | `Measure_Oriented_Edge_Segment_MouseClicked` | `public` | `io:(Image)` `ic:(ToolHandle, MouseX/Y, MouseButton, ROI, Edge_Contrast, Edge_Width, Edge_Transition, Alignment_Data)` `oc:(ROI_Out, 3 项 *_Out)` | `easyTouch+` 确认 |
| 5 | `Measure_Oriented_Edge_Segment_MouseMoved` | `public` | `io:(Image)` `oo:(TempEdgeSegment_Out, TempROI_Out)` `ic:(ToolHandle, MouseX/Y, MouseButton, Alignment_Data)` | 悬停预览 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 默认值 / 范围或枚举 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） | `image(byte)` / `mv=false` | 无 `Processing_Region` |
| `ic` | `ROI`（ROI） / `Alignment_Data`（对齐数据） / `Calibration_Data`（标定数据） | `roi` / `hom_mat2d` / `calib_data` | `mv=true` / `mv=true` / 可选 |
| `ic` | `Edge_Contrast`（边缘对比度） | `grayval` / `integer` | `10`，`[1.00, 255.00]` |
| `ic` | `Edge_Width`（边缘宽度） | `extent` / `integerreal` | `2.0`，`[0.00, 30.00]` |
| `ic` | `Edge_Transition`（边缘变换） | `string` | `'light_to_dark'`（`dark_to_light`/`light_to_dark`/`any`） |
| `ic` | `Minimum_Edge_Completeness`（最小边缘完整性） | `number` / `integerreal` | `0.4`，`[0.10, 1.00]` |
| `ic` | `Failed_Measurement`（测量失败） | `string` | `'ignore'`（`ignore`/`-1`/`*`） |
| `oo` | `Used_Edges`（已使用边缘） | `xld` / `mv=true` | 实际参与拟合的轮廓 |
| `oc` | `Segment`（段）/ `Segment_Length`（段长度）/ `Segment_Orientation`（段方向）/ `Edge_Completeness`（边缘完整性） | `roi` / `any` / `any` / `any` | 全部 `mv=true` |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（含 `_Init` / `easyTouch+`）

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者
    participant Host as merlic_creator / rte
    participant Tool as Measure_Oriented_Edge_Segment.mvtool

    Host->>Tool: _Info() + _Init(ToolHandle)
    User->>Host: 悬停 / Ctrl 累加单击定向边缘
    Host->>Tool: _MouseMoved(...) -> TempEdgeSegment_Out, TempROI_Out
    Host->>Tool: _MouseClicked(...)
    Tool-->>Host: ROI_Out, Edge_Contrast_Out, Edge_Width_Out, Edge_Transition_Out
    loop 每帧运行
        Host->>Tool: Measure_Oriented_Edge_Segment(Image, ROI, Calib, Align, Params)
        Tool-->>Host: Used_Edges, Segment, Segment_Length, Segment_Orientation, Edge_Completeness
    end
```

---

## 4. 特殊机制：单节点双段元组喂入 `Measure_Segment_To_Segment`

如 `p4_3_cor_s1.png` → `p4_3_cor_s2.png` 实证，在同一实例内累加两条 ROI 后输出的 `Segment` 元组（长度 `2`）可直接连入 `Measure_Segment_To_Segment.Segment_1` 而不接 `Segment_2` 完成角点交汇计算；亦可在 `check_saw_angles.mvapp` 中各测 `3` 条左右锯齿边批量输出 `3` 组夹角。

---

## 5. 官方示例工程拆解（`2 / 37`）

| 示例工程（Tool ID） | `Contrast` / `Width` / `MinComp` | 实测 `Segment_Length` | `Segment_Orientation` | `Edge_Completeness` | 耗时（XML / 实机） |
| :--- | :---: | :--- | :--- | :---: | :---: |
| `measure_distance_between_corners.mvapp`（`#106`） | `119.459` / `3.791` / `0.308` | `[567.107, 431.115]` | `[81.728°, 1.229°]` | `[0.56, 1]` | `7.2 ms` / `1.98 ms` |
| `measure_distance_between_corners.mvapp`（`#107`） | `118.166` / `3.537` / `0.4` | `[229.034, 318.927]` | `[-179.147°, -154.577°]` | `[1, 1]` | `8.526 ms` / — |
| `check_saw_angles.mvapp`（`#55` Left） | `67.359` / `2.923` / `0.4` | `[34.659, 33.941, 33.251]` | `[135.335°, 135.135°, 134.183°]` | `[1, 1, 1]` | `5.257 ms` / — |
| `check_saw_angles.mvapp`（`#56` Right） | `66.368` / `2.650` / `0.4` | `[30.419, 31.114, 32.530]` | `[-133.421°, -133.710°, -134.410°]` | `[1, 1, 1]` | `7.325 ms` / — |

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `EdgesSubPix` | C=`6` / C++=`5` | 亚像素边缘轮廓提取（推断） |
| `FitLineContourXld` | C++=`5` | 直线段拟合（推断） |
| `AngleLx` / `ImagePointsToWorldPlane` | C++=`3` / C++=`5` | 角度计算与世界坐标变换（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` 真值 | 官方手册 / `.qm` | 判定 |
| :--- | :--- | :--- | :--- |
| **示例命中 / 26.10 RN** | `2 / 37` / `0` 处点名 | 双语手册均列 `2` 份 | 一致 |
| **过程与端口完整性** | `5` `public`、`0` `local`、无 `Processing_Region` | `.qm` `20` 词条齐备 | 一致 |

---

## 7. 排错指南与最佳实践

- 若需检测无极性约束的整域最长阶跃边，改用 [Measure_Longest_Edge_Segment.md](../测量最长边缘段/Measure_Longest_Edge_Segment.md)；若待测对象是带宽度亮/暗细线，改用 [Measure_Longest_Line_Segment.md](../测量最长线段/Measure_Longest_Line_Segment.md)。
