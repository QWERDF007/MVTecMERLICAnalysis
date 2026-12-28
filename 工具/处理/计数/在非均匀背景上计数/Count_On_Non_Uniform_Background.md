# `Count_On_Non_Uniform_Background`（在非均匀背景上计数）逆向分析与技术说明

> **工具源文件**：`Count_On_Non_Uniform_Background.mvtool`（`30,938` B，SHA-256 `7850a849bd0db7ce39d447890929db16fcfe2e61a8e3d8a1ed0573bbf9babdaf`，`halcon_version="26.05.0.1"`，`7` 个过程：`5` `public` + `2` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`0 / 37`**（在 Creator 只读临时工程补拍默认态）｜**所属分类**：处理 → 计数｜**总览索引**：[计数族工具关联与阈值分割原理专题解析.md](../计数族工具关联与阈值分割原理专题解析.md) ｜ **兄弟工具**：[Count_In_Back_Light.md](../在背光中计数/Count_In_Back_Light.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`7` 过程 / `7` `<xb>`（**无 `_Init`**、含 `local _Learn`、**仅单选 `easyTouch`**、**无 `Calibration_Data`**）；**无最小/最大灰度输入**，改用 `Object_Property`（`'light'`/`'dark'`）+ `Approximate_Width`（`1..50`）；`Area_Tolerance` 默认 `200`（`[0.00, 1000.00]`）；`Number` `<docu>` 标 `sem_type=number` / `type_list=integer`。
  - 官方双语手册（`count_on_non_uniform_background.html`）、`quick_info`、`tools_zh_CN.qm`（`15` 条精确词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
  - 实机 Creator 只读补拍（基于 `check_correct_filling_in_3d_height_images.mvapp` 丢弃退出，不保存）：`a5_conub_default.png`（`119,244` B，`199` UIA 节点，`数量=30`，`工具状态=[0; 确定]`，`3.89 毫秒`）。
- **`[机制级推断]`**：`_DoSegmentation` 以 `Object_Property` 与 `TypicalSize`（对应 `Approximate_Width <= 50`）作为核心参数，高度符合局部均值动态阈值（`MeanImage` + `DynThreshold`）或形态学 `TopHat`/`BottomHat` 背景消除模型。
- **`[未知项]`**：`7` 段 `<xb>` 加密体未解密；局部滤波核与 `TypicalSize` 的精确倍数系数及具体选用 `DynThreshold` 还是顶帽/底帽尚未静态验证。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 提供单选 `easyTouch` 点击学习与极性/宽度面板 |
| **桥接层** | `hdevenginecpp.dll` | 调度 `5` 个 `public` 过程（无 `_Init`） |
| **工具契约层** | `Count_On_Non_Uniform_Background.mvtool` | 封装局部自适应背景消除、极性与宽度估计、面积筛选 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `MeanImage`、`DynThreshold`、`TopHat`、`BottomHat`、`Connection`、`SelectShape` |

#### 图 ①：架构图（局部动态阈值计数分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Count_On_Non_Uniform_Background.mvtool (7 过程 / 7 xb)"]
    MVT --> BG["MeanImage + DynThreshold (或 TopHat/BottomHat, 推断)"]
    BG --> CON["Connection + SelectShape (area, 推断)"]
    CON --> OUT["Extracted_Region (region[mv]) + Number (无 Calibration_Data)"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
面向光照不均或存在背景渐变纹理的单通道字节图（彩图仅取红通道），利用对象相对局部背景的明暗极性与近似宽度自动消除不均匀背景并计数目标。

### 2.2 MERLIC Creator 实景界面（`0/37` 补拍）

#### 图 1：Creator 只读插入 `Count_On_Non_Uniform_Background` 默认态（`a5_conub_default.png`）

![Count_On_Non_Uniform_Background 在 Creator 中的默认界面](./images/a5_conub_default.png)

- **实测要点**：顶部默认露显 `对象属性=亮` 与 `近似宽度=10`；在视差图上直接以绿色高亮检出 **`数量=30`** 处局部亮斑边缘区域，底部 `工具状态=[0; 确定]`，状态栏耗时 **`3.89 毫秒`**；右侧 `quick_info` 仅单选 `easyTouch`（无 `easyTouch+` 蓝框），副标题为 `计数非均匀背景上的对象`。

### 2.3 核心参数机理与宽容差范围

- **`Object_Property`**：`'light'`（默认）或 `'dark'`（相对局部背景）。
- **`Approximate_Width`（`1..50` px，默认 `10`）**：目标特征宽度上限硬限定为 `50 px`（内部对应 `_DoSegmentation` 的 `TypicalSize`）。
- **`Area_Tolerance`（`[0.00, 1000.00]`，默认 `200`）**：比两个兄弟计数工具宽 `10` 倍（手册示例 `t=1000` 时 `[A/11, 11A]`，同样服从 `A/(1+t/100)` 与 `A*(1+t/100)`）。

#### 图 ②：原理图（背景渐变消除与相对明暗极性分割）

```mermaid
flowchart LR
    SIG["不均匀背景灰度信号 (慢变趋势 + 局部目标)"] --> EST["局部背景估计 (核尺度随 Approximate_Width <= 50)"]
    SIG --> SUB["相对背景差分 (I - B)"]
    EST --> SUB
    SUB --> POL{"Object_Property"}
    POL -- "light" --> LT["提取局部亮点"]
    POL -- "dark" --> DK["提取局部暗点"]
    LT --> AREA["Connection + SelectShape (MinArea..MaxArea)"]
    DK --> AREA
```

### 2.4 算法流程推演

#### 图 ③：流程图（`local _Learn` 点击反推与帧分割）

```mermaid
flowchart TD
    M{"调用路径"} -->|"悬停"| MM["_MouseMoved -> Output"]
    M -->|"点击学习"| MC["_MouseClicked -> local _Learn(Row, Col, AreaTolerance)"]
    M -->|"改面积"| UP["_UpdateParams (仅维护 Min/Max_Area)"]
    M -->|"帧运行"| DS["local _DoSegmentation(Object_Property, TypicalSize, MinArea, MaxArea)"]
    DS --> OUT["输出 Extracted_Region[mv] 与 Number"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `7` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`oo`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Count_On_Non_Uniform_Background` | `public` | `io:(Image, Processing_Region)` `oo:(Extracted_Region)` `ic:(ToolHandle, ROI, Alignment_Data, Minimum_Area, Maximum_Area, Object_Property, Approximate_Width, Area_Tolerance)` `oc:(Number)` | 主执行入口 |
| 2 | `Count_On_Non_Uniform_Background_DoSegmentation` | `local` | `io:(Image)` `oo:(Extracted_Region)` `ic:(ToolHandle, Object_Property, TypicalSize, Minimum_Area, Maximum_Area)` `oc:(Number)` | 局部自适应分割 |
| 3 | `Count_On_Non_Uniform_Background_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |
| 4 | `Count_On_Non_Uniform_Background_Learn` | `local` | `io:(Image)` `oo:(Processing_Region)` `ic:(ToolHandle, Row, Column, AreaTolerance)` `oc:(Object_Property, TypicalSize, MinimumArea, MaximumArea, Success)` | 单点反推极性与宽度 |
| 5 | `Count_On_Non_Uniform_Background_MouseClicked` | `public` | `io:(Image, Processing_Region)` `ic:(ToolHandle, MouseX/Y, MouseButton, Min/Max_Area, Object_Property, Approximate_Width, ROI, Area_Tolerance, Alignment_Data)` `oc:(4 项 *_Out)` | 单选 `easyTouch` |
| 6 | `Count_On_Non_Uniform_Background_MouseMoved` | `public` | 同上（无参数）；`oo:(Output)` | 悬停预览 |
| 7 | `Count_On_Non_Uniform_Background_UpdateParams` | `public` | `io:(Image)` `ic:(ToolHandle, Minimum_Area, Maximum_Area, UpdatedParameterName)` `oc:(Minimum_Area_Out, Maximum_Area_Out)` | 仅面积联动 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 默认值 / 范围或枚举 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） / `Processing_Region`（处理区域） | `image(byte)` / `region(opt)` | `multichannel=false` |
| `ic` | `ROI`（ROI） / `Alignment_Data`（对齐数据） | `roi` / `hom_mat2d` / `mv=true` | 空 / 单位阵 |
| `ic` | `Object_Property`（对象属性） | `string` | `'light'`（`'dark'` / `'light'`） |
| `ic` | `Approximate_Width`（近似宽度） | `number` / `integer` | `10`，**`[1, 50]`** |
| `ic` | `Minimum_Area`（最小面积） / `Maximum_Area`（最大面积） | `area` / `integer` | `3`（`[1, 125000]`）/ `125000`（`[3, 250000]`） |
| `ic` | `Area_Tolerance`（面积容差） | `number` / `integerreal` | **`200`**，`[0.00, 1000.00]` |
| `oo`/`oc` | `Extracted_Region`（已提取的区域） / `Number`（数量） | `region[mv]` / `sem_type=number` (`integer`) | 无 `Calibration_Data` |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无 `_Init` 含 `local _Learn` 交互）

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者
    participant Host as merlic_creator / rte
    participant Tool as Count_On_Non_Uniform_Background.mvtool

    Host->>Tool: _Info()
    Tool-->>Host: Version, Configuration, Training
    User->>Host: 单击样例目标 (仅单选 easyTouch)
    Host->>Tool: _MouseClicked(...) -> local _Learn(Row, Col, AreaTolerance)
    Tool-->>Host: Object_Property_Out, Approximate_Width_Out, Min/Max_Area_Out
    User->>Host: 调整最小/最大面积
    Host->>Tool: _UpdateParams(Image, Min_Area, Max_Area, UpdatedParameterName)
    Tool-->>Host: Min_Area_Out, Max_Area_Out
    loop 每帧运行
        Host->>Tool: Count_On_Non_Uniform_Background(Image, Processing_Region, ROI, Alignment_Data, Params)
        Tool-->>Host: Extracted_Region, Number
    end
```

---

## 4. 特殊机制：为何仅单选 `easyTouch` 且缺灰度上下限

因为局部自适应背景消除依赖单点估计目标相对背景的宽度（`Approximate_Width <= 50`）与极性，没有全局 `[MinGray, MaxGray]` 区间供 `Ctrl` 多点拉宽，故不支持 `easyTouch+`。

---

## 5. 内存态实测案例（`0 / 37` 官方示例）

官方 `37` 份 `.mvapp` 示例中零命中。基于 `check_correct_filling_in_3d_height_images.mvapp` 只读临时插入观察默认参数面板与运行行为（详见 §2.2 与 [REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)）。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `MeanImage` / `DynThreshold` | C++=`4` / C++=`5` | 局部背景差分动态阈值（推断） |
| `TopHat` / `BottomHat` | C++=`5` / C++=`2` | 形态学非均匀背景消除备选（推断） |
| `Connection` / `SelectShape` | C++=`9` / C++=`39` | 连通域切分与面积筛选（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` 真值 | 官方 `zh-cn` 手册 / `.qm` | 判定 |
| :--- | :--- | :--- | :--- |
| **`Number` `sem_type`** | `<docu>` `sem_type=number` / `type_list=integer` | 兄弟两工具标 `sem_type=integer` | 细微契约差异 |
| **`ROI` / `Processing_Region` 空值规则** | 单空取非空侧 | `zh-cn` 手册 `2` 处写 **`“其中一个为空，将处理两者交集的图像部分”`** | **共性模板错译** |
| **示例计数 / 26.10 RN** | `0 / 37` / `0` 处点名 | 手册无示例 | 一致 |

---

## 7. 排错指南与最佳实践

- **大目标（宽 > `50 px`）被掏空或漏检**：受 `Approximate_Width <= 50` 硬约束，大尺寸工件建议先做 `Zoom_Image` 缩图或改用 `Correct_Shading` 校正阴影后再接全局阈值工具。
