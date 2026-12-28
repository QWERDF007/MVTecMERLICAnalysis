# `Locate_Bright_Tips`（定位明亮区域）逆向分析与技术说明

> **工具源文件**：`Locate_Bright_Tips.mvtool`（`34,568` B，SHA-256 `7375a4da8ea7024801720fdc8686f82cb31bc5fc176ab0db63280c7a2c05cf79`，`halcon_version="26.05.0.1"`，`8` 个过程：`6` `public` + `2` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`0 / 37`**（在 Creator 只读临时工程补拍默认态）｜**所属分类**：处理 → 定位｜**总览索引**：[定位族工具关联与阈值定位原理专题解析.md](../定位族工具关联与阈值定位原理专题解析.md) ｜ **兄弟工具**：[Locate_In_Back_Light.md](../在背光中定位/Locate_In_Back_Light.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`8` 过程 / `8` `<xb>`（含 `_Init`、`_UpdateParams`、`local _DoSegmentation`（含 `Closing_Radius`）、`local _Learn`、**仅单选 `easyTouch`**、**含 `Calibration_Data`**）；独有 **`Maximum_Gap_Size`**（`[0.50, 20]`，默认 `2`）与输出 **`Fitted_Circles`**；`Area_Tolerance` 默认 `150`（`[0.00, 300.00]`）。
  - 官方双语手册（`locate_bright_tips.html`）、`quick_info`、`tools_zh_CN.qm`（`17` 条精确词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
  - 实机 Creator 只读补拍（基于 `check_correct_filling_in_3d_height_images.mvapp` 丢弃退出，不保存）：`a5_lbt_default.png`（`114,281` B，`211` UIA 节点，`工具状态=[0; 确定]`，`0.59 毫秒`）。
- **`[机制级推断]`**：依据 `Closing_Radius` 与 `Fitted_Circles` 输出，推断流水线为 `Threshold([MinGray, 255])` → `ClosingCircle`（半径随 `Maximum_Gap_Size`）→ `Connection` + `SelectShape('area')` → `AreaCenter` / `SmallestCircle`（或 `InnerCircle`）+ 可选 `ImagePointsToWorldPlane` 标定变换。
- **`[未知项]`**：`8` 段 `<xb>` 加密体未解密；`Closing_Radius` 使用圆形还是矩形结构元、`Fitted_Circles` 采用何种圆拟合算子以及彩图 15 px 红通道预览圆圈渲染细节未静态验证。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染高亮区域、点 ROI 与圆 ROI，调度单选 `easyTouch` |
| **桥接层** | `hdevenginecpp.dll` | 调度 `6` 个 `public` 过程 |
| **工具契约层** | `Locate_Bright_Tips.mvtool`（`8` 过程） | 封装亮斑阈值、闭运算缝隙弥合、面积过滤、拟合圆与标定坐标转换 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `Threshold`、`ClosingCircle`、`Connection`、`SelectShape`、`AreaCenter`、`SmallestCircle`、`ImagePointsToWorldPlane` |

#### 图 ①：架构图（亮斑闭运算与拟合圆标定定位分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Locate_Bright_Tips.mvtool (8 过程 / 8 xb)"]
    MVT --> THR["Threshold [MinGray..255] + ClosingCircle (推断)"]
    THR --> SEL["Connection + SelectShape (area, 推断)"]
    SEL --> FIT["AreaCenter + SmallestCircle + Calibration_Data (推断)"]
    FIT --> OUT["Extracted_Region / Center_Points / Fitted_Circles / X / Y"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
面向亮小目标、反光焊点或线束尖端，在单通道字节图（彩图仅取红通道）中按最小亮度分割、弥合微小断缝并筛选面积，输出提取区域、拟合圆、中心点与可选世界坐标 `(X, Y)`。

### 2.2 MERLIC Creator 实景界面（`0/37` 补拍）

#### 图 1：Creator 只读插入 `Locate_Bright_Tips` 默认态（`a5_lbt_default.png`）

![Locate_Bright_Tips 在 Creator 中的默认界面](./images/a5_lbt_default.png)

- **实测要点**：顶部默认仅露显 `最小灰度值=200`（面积、`Maximum_Gap_Size` 与标定折叠于 `+` 后），底部默认露显 `已提取的区域`、`中心点`、`X`、`Y` 与 `工具状态=[0; 确定]`（`Fitted_Circles` 折叠于 `+` 后）；状态栏耗时 **`0.59 毫秒`**。右侧 `quick_info` 第 `3` 步存在文案瑕疵（写作 `调整参数“最小灰度值”，以更改所选对象的面积范围`）。

### 2.3 核心参数机理与 `Area_Tolerance` 公式

- `Minimum_Gray_Value=200`（`[0.00, 255.00]`），仅下界可调（上界固定 `255`）。
- `Maximum_Gap_Size=2`（`[0.50, 20]` px），映射至 `_DoSegmentation.Closing_Radius` 用于桥接亮尖端内部裂纹/反光断口。
- `Area_Tolerance=150`（**`[0.00, 300.00]`**），是三定位工具中最宽者（`t=300` 时 `[A/4, 4A]`，仍服从 `A/(1+t/100)` 与 `A*(1+t/100)`）。

#### 图 ②：原理图（高亮度阈值 + 形态学闭运算弥合 + 拟合圆）

```mermaid
flowchart LR
    SPOT["分裂反光亮点 (存在 <= Maximum_Gap_Size 窄缝)"] --> THR["Threshold [MinGray, 255]"]
    THR --> CLO["ClosingCircle(Closing_Radius) 弥合窄缝"]
    CLO --> FILT["Connection + SelectShape [MinArea, MaxArea]"]
    FILT --> GEOM["提取 Center_Points / X / Y + Fitted_Circles (+ Calibration_Data)"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（`local _Learn` 点击学习与标定定位）

```mermaid
flowchart TD
    M{"调用路径"} -->|"初始化"| IN["_Init(ToolHandle)"]
    M -->|"悬停"| MM["_MouseMoved -> Window_Out, Output_Out"]
    M -->|"点击学习"| MC["_MouseClicked -> local _Learn(TolerancePercent, ClosingRadius)"]
    M -->|"改面积"| UP["_UpdateParams (仅维护 Min/Max_Area)"]
    M -->|"帧运行"| DS["local _DoSegmentation(MinGray, Min/Max_Area, Closing_Radius)"]
    DS --> CAL["若有 Calibration_Data -> 转换 (X, Y) 至世界坐标"]
    CAL --> OUT["Extracted_Region / Center_Points / Fitted_Circles / X / Y"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `8` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`oo`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Locate_Bright_Tips` | `public` | `io:(Image, Processing_Region)` `oo:(Extracted_Region)` `ic:(ToolHandle, ROI, Calibration_Data, Alignment_Data, Minimum_Gray_Value, Minimum_Area, Maximum_Area, Maximum_Gap_Size, Area_Tolerance)` `oc:(Center_Points, Fitted_Circles, X, Y)` | 主执行入口 |
| 2 | `Locate_Bright_Tips_DoSegmentation` | `local` | `io:(Image)` `oo:(Extracted_Region)` `ic:(ToolHandle, Minimum_Gray_Value, Minimum_Area, Maximum_Area, Closing_Radius)` `oc:(Row, Column)` | 阈值闭运算分割 |
| 3 | `Locate_Bright_Tips_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |
| 4 | `Locate_Bright_Tips_Init` | `public` | `ic:(ToolHandle)` | 初始化句柄 |
| 5 | `Locate_Bright_Tips_Learn` | `local` | `io:(Image)` `oo:(Processing_Region)` `ic:(ToolHandle, Row, Column, TolerancePercent, ClosingRadius)` `oc:(Minimum_Gray_Value, Minimum_Area, Maximum_Area, Success)` | 单点反推阈值/面积 |
| 6 | `Locate_Bright_Tips_MouseClicked` | `public` | `io:(Image, Processing_Region)` `ic:(ToolHandle, ROI, MouseX/Y, MouseButton, Area_Tolerance, Min/Max_Area, MinGray, MaxGapSize, Alignment_Data)` `oc:(3 项 *_Out)` | 单选 `easyTouch` |
| 7 | `Locate_Bright_Tips_MouseMoved` | `public` | 同上；`oo:(Window_Out, Output_Out)` | 悬停双输出预览 |
| 8 | `Locate_Bright_Tips_UpdateParams` | `public` | `io:(Image)` `ic:(ToolHandle, Minimum_Area, Maximum_Area, UpdatedParameterName)` `oc:(Minimum_Area_Out, Maximum_Area_Out)` | 仅面积联动 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 默认值 / 范围 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） / `Processing_Region`（处理区域） | `image(byte)` / `region(opt)` | `multichannel=false` |
| `ic` | `ROI`（ROI） / `Alignment_Data`（对齐数据） | `roi` / `hom_mat2d` / `mv=true` | 空 / 单位阵 |
| `ic` | `Calibration_Data`（标定数据） | `calib_data` / `integer` | 未标定输出像素 |
| `ic` | `Minimum_Gray_Value`（最小灰度值） | `grayval` / `integer` | `200`，`[0.00, 255.00]` |
| `ic` | `Minimum_Area`（最小面积） / `Maximum_Area`（最大面积） | `area` / `integer` | `10`（`[1, 500]`）/ `500`（`[10, 100000]`） |
| `ic` | `Maximum_Gap_Size`（最大间隔大小） | `extent` / `real` | `2`，`[0.50, 20]` |
| `ic` | `Area_Tolerance`（面积容差） | `integer` / `integer` | `150`，`[0.00, 300.00]` |
| `oo` | `Extracted_Region`（已提取的区域） | `region` / `mv=true` | 提取区域 |
| `oc` | `Center_Points`（中心点） / `Fitted_Circles`（拟合圆） | `roi` / `mv=true` | 点 ROI 与圆 ROI |
| `oc` | `X` / `Y` | `coordinates.x` / `y` (`real`, `mv=true`) | 坐标元组 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（含 `_Init` / `local _Learn` / `Window_Out` 悬停）

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者
    participant Host as merlic_creator / rte
    participant Tool as Locate_Bright_Tips.mvtool

    Host->>Tool: _Info() + _Init(ToolHandle)
    User->>Host: 悬停亮尖端区域
    Host->>Tool: _MouseMoved(...)
    Tool-->>Host: Window_Out, Output_Out
    User->>Host: 单击样例亮尖端 (单选 easyTouch)
    Host->>Tool: _MouseClicked(..., Area_Tolerance, MaxGapSize) -> local _Learn
    Tool-->>Host: Min/Max_Area_Out, Minimum_Gray_Value_Out
    loop 每帧运行
        Host->>Tool: Locate_Bright_Tips(Image, Processing_Region, ROI, Calibration_Data, Alignment_Data, Params)
        Tool-->>Host: Extracted_Region, Center_Points, Fitted_Circles, X, Y
    end
```

---

## 4. 特殊机制：唯一输出 `Fitted_Circles` 且含 `Closing_Radius`

在全部 `6` 个阈值计数/定位工具中，唯有本工具通过 `Maximum_Gap_Size` 暴露形态学闭运算半径，并额外输出 `Fitted_Circles`（圆 ROI），适合检测断裂反光的圆针尖端或引脚焊点。

---

## 5. 内存态实测案例（`0 / 37` 官方示例）

官方 `37` 份 `.mvapp` 示例中零命中。基于 `check_correct_filling_in_3d_height_images.mvapp` 只读临时插入观察默认参数面板与运行行为（详见 §2.2 与 [REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)）。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `Threshold` / `ClosingCircle` | C++=`58` / C++=`3` | 亮区提取与窄缝闭合（推断） |
| `Connection` / `SelectShape` | C++=`9` / C++=`39` | 连通域切分与面积筛选（推断） |
| `AreaCenter` / `SmallestCircle` | C++=`14` / C++=`6` | 重心与拟合圆（推断） |
| `ImagePointsToWorldPlane` | C++=`5` | `Calibration_Data` 世界坐标转换（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` 真值 | 官方 `zh-cn` 手册 / `.qm` | 判定 |
| :--- | :--- | :--- | :--- |
| **`ROI` / `Processing_Region` 空值规则** | 单空取非空侧 | `zh-cn` 手册 `2` 处写 **`“其中一个为空，将处理两者交集的图像部分”`** | **共性模板错译** |
| **`quick_info` 步骤 `3` 措辞** | `Minimum_Gray_Value` 实控亮度阈值 | `quick_info` 写 **`“更改所选对象的面积范围”`** | **原厂文案笔误** |
| **示例计数 / 26.10 RN** | `0 / 37` / `0` 处点名 | 手册无示例 | 一致 |

---

## 7. 排错指南与最佳实践

- **相邻两个亮针尖被合并成单个圆**：`Maximum_Gap_Size` 设得过大导致闭运算桥接了相邻目标，应向 `0.5` 回调。
- **需要旋转角度输出**：本族均无姿态角输出，请改用 [Locate_With_Matching.md](../通过匹配定位/Locate_With_Matching.md)。
