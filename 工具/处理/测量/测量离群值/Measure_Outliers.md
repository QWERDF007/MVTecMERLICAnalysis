# `Measure_Outliers`（测量离群值）逆向分析与技术说明

> **工具源文件**：`Measure_Outliers.mvtool`（`43,448` B，SHA-256 `56ef23ade6fbdbf36dd988f10926fc159fd3be6c7e9ee31cf4c876d34bbcc94c`，`halcon_version="26.05.0.1"`，`8` 个过程：`6` `public` + `2` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`0 / 37`**（在 Creator 只读临时工程补拍默认态）｜**所属分类**：处理 → 测量｜**特色**：含 `36` 导出局部变量的 `_MouseHelper` 过程｜**取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`8` 过程 / `8` `<xb>`（无 `_Init`、无 `_UpdateParams`、仅单选 `easyTouch`）；`Edge_Transition` **无 `'any'` 枚举**（仅 `dark_to_light` / `light_to_dark`）；`Distance_Reference` 枚举 `fitted_segment` / `ROI`。
  - **`_MouseHelper` 签名暴露 `36` 个输出局部变量**（`EdgesRot1` / `ClippedContours` / `EdgesRot2` / `HomMat2DRotate` / `GrayvalCont` / `GrayvalMouse` / `TransitionTmp` 等）。
  - 官方双语手册、`tools_zh_CN.qm`（`22` 条精确词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
  - 实机 Creator 只读补拍（基于 `measure_distance_segment_circle_calibrated.mvapp` 丢弃退出，不保存）：`a6_outliers_default.png`（`252,413` B，`231` UIA 节点，`边缘对比度=10`、`边缘宽度=2.0`、`边缘变换=亮到暗`、`工具状态=[0; 确定]`、`0.26 毫秒`）。
- **`[机制级推断]`**：依据 `_MouseHelper` 签名与 `_DoSegmentationDirected`，推断交互期将亚像素轮廓旋转水平裁剪后比对鼠标与轮廓灰度确定极性，运行期计算边缘相对 `fitted_segment` 或 `ROI` 基准边的极值离群点与平均距离。
- **`[未知项]`**：`8` 段 `<xb>` 加密体未解密；精确离群距离符号方向与 `Average_Distance` 是否去除了极端点未静态验证。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染 `Lower/Upper_Outlier` 点标记、`Fitted_Segment` 与单选 `easyTouch` |
| **桥接层** | `hdevenginecpp.dll` | 调度 `6` 个 `public` 过程（含 `DoSegmentationDirected` 与 `LearnComplete`） |
| **工具契约层** | `Measure_Outliers.mvtool`（`8` 过程） | 封装定向边缘提取、双参考距离计算与离群极值统计 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `EdgesSubPix`、`FitLineContourXld`、`DistancePl`、`AffineTransContourXld`、`ImagePointsToWorldPlane` |

#### 图 ①：架构图（定向边缘离群极值测量分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Measure_Outliers.mvtool (6 public + 2 local / 8 xb)"]
    MVT --> MH["local _MouseHelper (36 变量: 旋转裁剪+灰度极性)"]
    MVT --> DSD["public _DoSegmentationDirected (EdgesSubPix + FitLine + DistancePl 推断)"]
    DSD --> OUT["Edge + Lower/Upper_Outlier + Distances + Fitted_Segment + Average_Distance"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
测量边缘轮廓相对**拟合直线段（`fitted_segment`）**或**ROI 参考边（`ROI`）**的最大负/正偏离点（毛刺/凹坑离群值）与平均绝对距离，支持标定单位与 `Failed_Measurement` 占位。

### 2.2 MERLIC Creator 实景界面（`0/37` 补拍）

#### 图 1：Creator 只读插入 `Measure_Outliers` 默认态（`a6_outliers_default.png`）

![Measure_Outliers 在 Creator 中的默认界面](./images/a6_outliers_default.png)

- **实测要点**：顶栏默认露显 `边缘对比度=10`、`边缘宽度=2.0`、`边缘变换=亮到暗`（`Distance_Reference` 折叠于 `+` 后）；底栏默认露显 `边缘`、`离群值下限`、`离群值上限`、`离群值距离下限`、`离群值距离上限` 与 **`工具状态=[0; 确定]`**（无 ROI 输入时不报错），耗时 **`0.26 毫秒`**。

### 2.3 双参考模式（`fitted_segment` vs `ROI`）

- **`fitted_segment`（默认）**：垂直于拟合段测量带符号距离（下方负、上方正）。
- **`ROI`**：沿 ROI 方向测距 ROI 参考边的距离（输出最近/最远值）。
- **`Edge_Transition` 无 `'any'`**：仅允许 `light_to_dark`（默认）或 `dark_to_light`。

#### 图 ②：原理图（`fitted_segment` 基准线与上下离群极值点）

```mermaid
flowchart LR
    EDGE["定向亚像素边缘 XLD"] --> REF{"Distance_Reference"}
    REF -- "fitted_segment" --> FIT["相对拟合直线测垂直有符号偏差"]
    REF -- "ROI" --> RREF["相对 ROI 基准边沿箭头测距离"]
    FIT --> EXT["提取 Upper_Outlier (Max) / Lower_Outlier (Min) / Average_Distance"]
    RREF --> EXT
```

### 2.4 算法流程推演

#### 图 ③：流程图（`_MouseHelper` 极性反推与 `_DoSegmentationDirected`）

```mermaid
flowchart TD
    M{"调用路径"} -->|"悬停 / 点击"| MH["local _MouseHelper: 旋转水平 -> 裁剪 -> 比较 GrayvalMouse/Cont"]
    MH --> LC["public _LearnComplete -> 推荐矩形 ROI 与 Contrast/Width"]
    M -->|"帧运行"| DSD["public _DoSegmentationDirected(Row..Length2, DistRef, Transition)"]
    DSD --> OUT["Lower/Upper_Outlier + Distances + Fitted_Segment + Average_Distance + Edge_Completeness"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `8` 个过程签名全集

| # | 过程名 | 作用域 | 关键职责 |
| :-: | :--- | :---: | :--- |
| 1 | `Measure_Outliers` | `public` | 主执行：`oo:(Edge)` `oc:(Lower/Upper_Outlier, Fitted_Segment, Lower/Upper_Outlier_Distance, Average_Distance, Edge_Completeness)` |
| 2 | `Measure_Outliers_DoSegmentation` | `local` | 无定向边缘提取 |
| 3 | `Measure_Outliers_DoSegmentationDirected` | `public` | 定向 ROI 分割与离群统计（内部另返 `Straightness`、`Score`、`FullLength`） |
| 4 | `Measure_Outliers_Info` | `public` | 元数据宣告 |
| 5 | `Measure_Outliers_LearnComplete` | `public` | 学参并输出推荐矩形 ROI |
| 6 | `Measure_Outliers_MouseClicked` | `public` | 单选 `easyTouch` 确认 |
| 7 | `Measure_Outliers_MouseHelper` | `local` | **36 变量旋转裁剪与灰度极性判定** |
| 8 | `Measure_Outliers_MouseMoved` | `public` | 悬停预览 `TempEdgeSegment_Out`, `TempROI_Out` |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 默认值 / 范围或枚举 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） | `image(byte)` / `mv=false` | 单通道字节图 |
| `ic` | `ToolHandle`（工具句柄） | `[integer]` / `tool_handle` | 宿主注入 |
| `ic` | `ROI` / `Alignment_Data` / `Calibration_Data` | `roi` / `hom_mat2d` / `calib_data` | `mv=true` / `mv=true` / 可选 |
| `ic` | `Edge_Contrast`（边缘对比度） / `Edge_Width`（边缘宽度） | `grayval` / `extent` | `10`（`1..255`）/ `2.0`（`0..10`） |
| `ic` | `Edge_Transition`（边缘变换） | `string` | `'light_to_dark'`（**无 `'any'`**） |
| `ic` | `Distance_Reference`（距离参考） | `string` | `'fitted_segment'`（`'fitted_segment'` / `'ROI'`） |
| `ic` | `Failed_Measurement`（测量失败） | `string` | `'ignore'`（`ignore`/`-1`/`*`） |
| `oo` | `Edge`（边缘） | `xld` / `mv=optional` | 检测到的目标边缘 |
| `oc` | `Lower/Upper_Outlier`（离群值下/上限）、`Fitted_Segment`（拟合段） | `roi` / `mv=true` | 点/段 ROI |
| `oc` | `Lower/Upper_Outlier_Distance`、`Average_Distance`、`Edge_Completeness` | `any` | 距离与完整性 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无 `_Init` 单选 `easyTouch` 与 `_MouseHelper`）

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者
    participant Host as merlic_creator / rte
    participant Tool as Measure_Outliers.mvtool

    Host->>Tool: _Info()
    Tool-->>Host: Version, Configuration, Training
    User->>Host: 悬停目标边缘某侧 (仅单选 easyTouch)
    Host->>Tool: _MouseMoved(...) -> _MouseHelper + _LearnComplete
    Tool-->>Host: TempEdgeSegment_Out, TempROI_Out
    User->>Host: 单击确认
    Host->>Tool: _MouseClicked(...)
    Tool-->>Host: ROI_Out, Edge_Contrast_Out, Edge_Width_Out, Edge_Transition_Out
    loop 每帧运行
        Host->>Tool: Measure_Outliers(Image, ROI, Align, Calib, Params)
        Tool->>Tool: _DoSegmentationDirected
        Tool-->>Host: Edge, Lower/Upper_Outlier, Distances, Fitted_Segment, Average_Distance, Edge_Completeness
    end
```

---

## 4. 特殊机制：`_MouseHelper` 暴露的内部算法线索

`36` 个输出局部变量（`HomMat2DRotate`, `EdgesRot1`, `ClippedContours`, `EdgesRot2`, `MinDist`, `IndexBest`, `GrayvalCont`, `GrayvalMouse`, `TransitionTmp`）清晰揭示其先把轮廓转水平裁剪再比对鼠标/轮廓灰度的极性推导机制。

---

## 5. 内存态实测案例（`0 / 37` 官方示例）

官方 `37` 份 `.mvapp` 示例中零命中。基于 `measure_distance_segment_circle_calibrated.mvapp` 只读临时插入观察默认参数面板与运行行为（详见 §2.2 与 [REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)）。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `EdgesSubPix` / `FitLineContourXld` | C++=`5` / C++=`5` | 边缘与拟合基准线（推断） |
| `AffineTransContourXld` / `DistancePl` | C++=`3` / C++=`3` | `_MouseHelper` 旋转与离群距离（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` 真值 | 官方 `zh-cn` 手册 | 判定 |
| :--- | :--- | :--- | :--- |
| **不存在的 `直线度` 输出** | 主过程无 `Straightness`（仅内部子过程返回） | `Failed_Measurement` 条目提及 **`“直线度”`** | **原厂拷贝残留** |
| **叠字错别字** | — | 原文 **`否则确定为为“暗到亮”`** | **原厂拼写瑕疵** |
| **示例计数 / 26.10 RN** | `0 / 37` / `0` 处点名 | 无示例 | 一致 |

---

## 7. 排错指南与最佳实践

- 若只关注边缘毛刺/缺口的最大偏离量，直接用 `Lower_Outlier_Distance` 与 `Upper_Outlier_Distance` 判定公差；若仅需测量直边角度与长度，可改用更轻量的 [Measure_Oriented_Edge_Segment.md](../测量定向边缘段/Measure_Oriented_Edge_Segment.md)。
