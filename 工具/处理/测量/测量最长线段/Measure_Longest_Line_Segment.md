# `Measure_Longest_Line_Segment`（测量最长线段）逆向分析与技术说明

> **工具源文件**：`Measure_Longest_Line_Segment.mvtool`（`35,929` B，SHA-256 `b6167f131c355a78fd8a4733ef9821767d85cd95ea17fc00c53db32108d6a176`，`halcon_version="26.05.0.1"`，`8` 个过程：`6` `public` + `2` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`0 / 37`**（在 Creator 只读临时工程补拍默认态）｜**所属分类**：处理 → 测量｜**对照工具**：[Measure_Longest_Edge_Segment.md](../测量最长边缘段/Measure_Longest_Edge_Segment.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`8` 过程 / `8` `<xb>`（含 `_Init` 与 `easyTouch`/`easyTouch+`）；**直接暴露 `public` 过程 `Measure_Longest_Line_Segment_LinesGaussParameters(MaxLineWidth, ContrastLow, ContrastHigh -> Sigma, Low, High)`**，直指 HALCON `LinesGauss`！
  - 官方双语手册、`tools_zh_CN.qm`（`18` 条精确词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
  - 实机 Creator 只读补拍（基于 `measure_distance_segment_circle_calibrated.mvapp` 丢弃退出，不保存）：`a6_mlls_default.png`（`252,069` B，`228` UIA 节点，`线宽度=2.0`、`线对比度=20`、`线属性=暗`、`工具状态=[3; 无法为下面编号...` 红色 `×`、`11.21 毫秒`）。
- **`[机制级推断]`**：内部基于 `LinesGauss` 提取带宽度亮/暗脊谷中心线轮廓，拟合最长直线段并支持 `Calibration_Data` 转换。
- **`[未知项]`**：`8` 段 `<xb>` 加密体未解密；`LinesGaussParameters` 是否采用 Steger 经典 `Sigma = w / sqrt(3)` 换算系数未静态验证。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染脊/谷中心线段、分发 `easyTouch`/`easyTouch+` |
| **桥接层** | `hdevenginecpp.dll` | 调度 `6` 个 `public` 过程（含 `LinesGaussParameters`） |
| **工具契约层** | `Measure_Longest_Line_Segment.mvtool` | 封装线宽/对比度/明暗属性参数映射与最长线段提取 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `LinesGauss`（C=`6`/C++=`5`）、`FitLineContourXld`、`AngleLx`、`ImagePointsToWorldPlane` |

#### 图 ①：架构图（显式暴露 `LinesGaussParameters` 的线提取分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Measure_Longest_Line_Segment.mvtool (8 过程 / 8 xb)"]
    MVT --> LGP["public _LinesGaussParameters -> (Sigma, Low, High)"]
    LGP --> LG["halconcpp.dll::LinesGauss (脊/谷中心线)"]
    LG --> FIT["FitLineContourXld + AngleLx + Calibration_Data"]
    FIT --> OUT["Segment + Segment_Length + Segment_Orientation + Segment_Contour"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在单通道字节图（彩图取红通道）中提取**有宽度的亮线或暗线（脊线/谷线）**并拟合最长直线段，输出线段 ROI、长度、角度与轮廓。

### 2.2 MERLIC Creator 实景界面（`0/37` 补拍）

#### 图 1：Creator 只读插入 `Measure_Longest_Line_Segment` 默认态（`a6_mlls_default.png`）

![Measure_Longest_Line_Segment 在 Creator 中的默认界面](./images/a6_mlls_default.png)

- **实测要点**：顶栏默认露显 `线宽度=2.0`、`线对比度=20`、`线属性=暗`；因输入图像为大面积暗色工件而非细暗线，底栏输出 **`工具状态=[3; 无法为下面编号...`**（左侧红色 `×` 徽标），状态栏耗时 **`11.21 毫秒`**。

### 2.3 脊谷线检测 vs 阶跃边缘检测

- 本工具参数为 `Line_Width`（`1.0..15.0`，默认 `2`）、`Line_Contrast`（`1..255`，默认 `20`）与 `Line_Property`（`'dark'` 默认 / `'light'`）；
- **本质区分**：`Measure_Longest_Edge_Segment` 定位单侧阶跃拐点，本工具通过 `LinesGauss` 定位双侧对称的细线中心脊/谷。

#### 图 ②：原理图（`LinesGaussParameters` 参数映射与双侧脊谷中心）

```mermaid
flowchart LR
    PROF["线横截面剖面 (亮线/暗线, 宽 w, 对比度 c)"] --> MAP["_LinesGaussParameters -> Sigma, Low, High"]
    MAP --> STE["LinesGauss Hessian 二阶导极值中心线"]
    STE --> LONG["筛选最长段 + FitLineContourXld -> Segment"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（`_Learn` 学习与 `_ExtractLineSegment` 主执行）

```mermaid
flowchart TD
    M{"调用路径"} -->|"初始化"| IN["_Init(ToolHandle)"]
    M -->|"悬停 / 点击"| MC["_MouseMoved / _MouseClicked -> local _Learn"]
    M -->|"帧运行"| LGP["_LinesGaussParameters -> (Sigma, Low, High)"]
    LGP --> EX["local _ExtractLineSegment -> Row/Col Begin/End"]
    EX --> OUT["Segment / Length / Orientation / Segment_Contour"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `8` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`oo`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Measure_Longest_Line_Segment` | `public` | `io:(Image, Processing_Region)` `oo:(Segment_Contour)` `ic:(ToolHandle, ROI, Alignment_Data, Calibration_Data, Line_Width, Line_Contrast, Line_Property, Failed_Measurement)` `oc:(Segment, Segment_Length, Segment_Orientation)` | 主执行入口 |
| 2 | **`Measure_Longest_Line_Segment_LinesGaussParameters`** | `public` | `ic:(ToolHandle, MaxLineWidth, ContrastLow, ContrastHigh)` `oc:(Sigma, Low, High)` | **直指 `LinesGauss`** |
| 3 | `Measure_Longest_Line_Segment_ExtractLineSegment` | `local` | `io:(Image)` `oo:(LineSegment, LineContour)` `ic:(ToolHandle, Line_Width, Line_Contrast, Line_Property, RowRef, ColRef)` `oc:(IsOkay, Row/Col Begin/End)` | 线提取内核 |
| 4 | `Measure_Longest_Line_Segment_Learn` | `local` | `io:(TestImage)` `oo:(LineSegmentLearned)` `ic:(ToolHandle, Row, Column)` `oc:(Line_Property, Line_Contrast, Line_Width, IsOkay)` | 点击学参 |
| 5 | `Measure_Longest_Line_Segment_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |
| 6 | `Measure_Longest_Line_Segment_Init` | `public` | `ic:(ToolHandle)` | 初始化句柄 |
| 7 | `Measure_Longest_Line_Segment_MouseClicked` | `public` | `io:(Image, Processing_Region)` `ic:(..., ROI, Line_Width/Contrast/Property, Alignment_Data)` `oc:(ROI_Out, 3 项 *_Out)` | `easyTouch+` 确认 |
| 8 | `Measure_Longest_Line_Segment_MouseMoved` | `public` | `io:(Image, Processing_Region)` `oo:(TempLineSegment_Out, TempROI_Out)` `ic:(..., ROI, Alignment_Data)` | 悬停预览 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 默认值 / 范围或枚举 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） / `Processing_Region`（处理区域） | `image(byte)` / `region(opt)` | `multichannel=false` |
| `ic` | `ROI` / `Alignment_Data` / `Calibration_Data` | `roi` / `hom_mat2d` / `calib_data` | `mv=true` / `mv=true` / 可选 |
| `ic` | `Line_Width`（线宽度） | `extent` / `real` | `2`，`[1.00, 15.00]` |
| `ic` | `Line_Contrast`（线对比度） | `grayval` / `integer` | `20`，`[1.00, 255.00]` |
| `ic` | `Line_Property`（线属性） | `string` | `'dark'`（`'light'` / `'dark'`） |
| `ic` | `Failed_Measurement`（测量失败） | `string` | `'ignore'`（`ignore`/`-1`/`*`） |
| `oo` | `Segment_Contour`（段轮廓） | `xld` / `mv=optional` | 提取线轮廓 |
| `oc` | `Segment`（段）/ `Segment_Length`（段长度）/ `Segment_Orientation`（段方向） | `roi` / `any` / `any` | 全部 `mv=true` |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（含 `_Init` / `_LinesGaussParameters` / `easyTouch+`）

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者
    participant Host as merlic_creator / rte
    participant Tool as Measure_Longest_Line_Segment.mvtool

    Host->>Tool: _Info() + _Init(ToolHandle)
    User->>Host: 悬停 / Ctrl 累加单击细线
    Host->>Tool: _MouseMoved(...) -> TempLineSegment_Out, TempROI_Out
    Host->>Tool: _MouseClicked(...) -> local _Learn
    Tool-->>Host: ROI_Out, Line_Width/Contrast/Property_Out
    loop 每帧运行
        Host->>Tool: Measure_Longest_Line_Segment(Image, Processing_Region, ROI, Calib, Align, Params)
        Tool->>Tool: _LinesGaussParameters -> _ExtractLineSegment
        Tool-->>Host: Segment_Contour, Segment, Segment_Length, Segment_Orientation
    end
```

---

## 4. 特殊机制：`LinesGaussParameters` 与 `Detect_Scratches` 的同源关系

本工具与 `Detect_Scratches` 同样围绕 Steger 细线提取构建（宽度范围均为 `[1.0, 15.0]`），差异在于本工具输出标准 `Segment` 几何 ROI 并支持 `Calibration_Data` 与 `Failed_Measurement` 供综合测量使用。

---

## 5. 内存态实测案例（`0 / 37` 官方示例）

官方 `37` 份 `.mvapp` 示例中零命中。基于 `measure_distance_segment_circle_calibrated.mvapp` 只读临时插入观察默认参数面板与运行行为（详见 §2.2 与 [REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)）。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `LinesGauss` | C=`6` / C++=`5` | Steger 脊谷线提取（过程名强佐证） |
| `FitLineContourXld` / `AngleLx` | C++=`5` / C++=`3` | 最长线段拟合与方向（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` 真值 | 官方 `zh-cn` 手册 | 判定 |
| :--- | :--- | :--- | :--- |
| **`Line_Contrast` 单位** | `<docu>` `sem_type=grayval`（灰度对比度） | 误写 **`默认设为 20 像素`** | **原厂单位错写** |
| **不存在的 `边缘变换`** | `<interface>` 为 `Line_Property`（无 `Edge_Transition`） | 残留 **`“如果‘边缘变换’设置为‘暗到亮’”`** | **原厂拷贝残留** |
| **空域规则表述** | 单空取非空侧 | 写 **`“其中一个为空，将处理两者交集的图像部分”`** | **共性模板错译** |
| **示例计数 / 26.10 RN** | `0 / 37` / `0` 处点名 | 无示例 | 一致 |

---

## 7. 排错指南与最佳实践

- 若待测目标是宽区域与背景交界的单侧阶跃边（非细线/刻槽），切勿使用本工具，请改用 [Measure_Longest_Edge_Segment.md](../测量最长边缘段/Measure_Longest_Edge_Segment.md)。
