# `Locate_Objects_with_Similar_Gray_Values`（定位具有相似灰度值的对象）逆向分析与技术说明

> **工具源文件**：`Locate_Objects_with_Similar_Gray_Values.mvtool`（`30,743` B，SHA-256 `00d19b68805187f8315d1844d54bd56c352db1f80f8dabd3d03479a43e03090e`，`halcon_version="26.05.0.1"`，`6` 个过程：`5` `public` + `1` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`0 / 37`**（在 Creator 只读临时工程补拍默认态）｜**所属分类**：处理 → 定位｜**总览索引**：[定位族工具关联与阈值定位原理专题解析.md](../定位族工具关联与阈值定位原理专题解析.md) ｜ **兄弟工具**：[Count_Objects_with_Similar_Gray_Values.md](../../计数/计数灰度值相似的对象/Count_Objects_with_Similar_Gray_Values.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`6` 过程 / `6` `<xb>`（**无 `_Init`**、含 `_UpdateParams`、支持 **`easyTouch+`**、**含 `Calibration_Data`**）；**重要纠偏**：`ROI` `<docu>` 明确为 **`multivalue=optional`**（并非旧专题误写的“单值！无 `[mv]`”）；`Area_Tolerance` `<docu>` **`value_min=1.00`**；`Maximum_Gray_Value` `value_min=200`。
  - 官方双语手册（`locate_objects_with_similar_gray_values.html`）、`quick_info`、`tools_zh_CN.qm`（`16` 条精确词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
  - 实机 Creator 只读补拍（基于 `check_correct_filling_in_3d_height_images.mvapp` 丢弃退出，不保存）：`a5_losgv_default.png`（`119,091` B，`228` UIA 节点，`工具状态=[0; 确定]`，`0.66 毫秒`）。
- **`[机制级推断]`**：默认亮目标 `[200..255]` + 面积 `[100..125000]` 筛选，候选算子为 `Threshold`、`Connection`、`SelectShape`、`AreaCenter`、`ImagePointsToWorldPlane`。
- **`[未知项]`**：`6` 段 `<xb>` 加密体未解密；`ROI` 标记 `multivalue=optional` 与兄弟工具 `multivalue=true` 在多 ROI 上游连线时的运行期行为差异尚未实机压测。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染高亮区域与中心点 ROI，处理 `easyTouch+` |
| **桥接层** | `hdevenginecpp.dll` | 调度 `5` 个 `public` 过程（无 `_Init`） |
| **工具契约层** | `Locate_Objects_with_Similar_Gray_Values.mvtool` | 封装亮目标相似灰度阈值定位与标定坐标映射 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `Threshold`、`Connection`、`SelectShape`、`AreaCenter`、`ImagePointsToWorldPlane` |

#### 图 ①：架构图（无 `_Init` 相似灰度定位与标定映射分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Locate_Objects_with_Similar_Gray_Values.mvtool (6 过程 / 6 xb)"]
    MVT --> THR["Threshold [200..255] + Connection + SelectShape (推断)"]
    THR --> CAL["AreaCenter + ImagePointsToWorldPlane (推断)"]
    CAL --> OUT["Extracted_Region / Center_Points / X / Y"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在灰度值相近（默认亮目标 `[200, 255]`）的单通道字节图（彩图仅取红通道）中按灰度与面积双区间提取目标，输出区域、点 ROI 与中心 `(X, Y)`（支持 `Calibration_Data` 世界坐标）。

### 2.2 MERLIC Creator 实景界面（`0/37` 补拍）

#### 图 1：Creator 只读插入 `Locate_Objects_with_Similar_Gray_Values` 默认态（`a5_losgv_default.png`）

![Locate_Objects_with_Similar_Gray_Values 在 Creator 中的默认界面](./images/a5_losgv_default.png)

- **实测要点**：顶部默认一次性露显 `最小灰度值=200`、`最大灰度值=255`、`最小面积=100` 与 `最大面积=125000` 全部 `4` 项主参数，底部默认输出 `已提取的区域`、`中心点`、`X`、`Y` 与 `工具状态=[0; 确定]`，状态栏耗时 **`0.66 毫秒`**；右侧 `quick_info` 标题简写为 **`定位相似灰度值的对象`**（漏写 `具有`），与工具库名称 `定位具有相似灰度值的对象` 略异。

### 2.3 核心参数机理与 `Area_Tolerance` 公式

- `Minimum_Gray_Value=200`（`[0, 255]`）、`Maximum_Gray_Value=255`（**`[200, 255]`**）。
- `Minimum_Area=100`（`[1, 125000]`，高于计数版默认值 `5`）、`Maximum_Area=125000`（`[100, 250000]`）。
- `Area_Tolerance=30`（**`[1.00, 100.00]`**），仅 `easyTouch+` 学习阶段按 `A/(1+t/100)` 与 `A*(1+t/100)` 缩放。

#### 图 ②：原理图（相似灰度阈值分割与重心坐标变换）

```mermaid
flowchart LR
    HIST["灰度直方图 (默认高亮区间 200..255)"] --> BIN["Threshold [MinGray, MaxGray]"]
    BIN --> CC["Connection + SelectShape [100..125000]"]
    CC --> CTR["AreaCenter (Row, Col)"]
    CTR --> WLD{"Calibration_Data ?"}
    WLD -- "是" --> MM["ImagePointsToWorldPlane -> 世界坐标 X/Y"]
    WLD -- "否" --> PX["像素坐标 X/Y"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（`easyTouch+` 学习与帧定位）

```mermaid
flowchart TD
    M{"调用路径"} -->|"悬停 / Ctrl 累加"| MC["_MouseMoved / _MouseClicked (Area_Tolerance 缩放)"]
    M -->|"改参数"| UP["_UpdateParams (约束灰度与面积上下限)"]
    M -->|"帧运行"| DS["local _DoSegmentation(Min/Max_Gray, Min/Max_Area)"]
    DS --> OUT["输出 Extracted_Region / Center_Points / X / Y"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `6` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`oo`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Locate_Objects_with_Similar_Gray_Values` | `public` | `io:(Image, Processing_Region)` `oo:(Extracted_Region)` `ic:(ToolHandle, ROI, Calibration_Data, Alignment_Data, Minimum_Gray_Value, Maximum_Gray_Value, Minimum_Area, Maximum_Area, Area_Tolerance)` `oc:(Center_Points, X, Y)` | 主执行入口 |
| 2 | `Locate_Objects_with_Similar_Gray_Values_DoSegmentation` | `local` | `io:(Image)` `oo:(Extracted_Region)` `ic:(ToolHandle, Minimum_Gray_Value, Maximum_Gray_Value, Minimum_Area, Maximum_Area)` `oc:(Row, Column)` | 阈值分割并返重心 |
| 3 | `Locate_Objects_with_Similar_Gray_Values_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |
| 4 | `Locate_Objects_with_Similar_Gray_Values_MouseClicked` | `public` | `io:(Image, Processing_Region)` `ic:(ToolHandle, MouseX/Y, MouseButton, ROI, Min/Max_Area, Min/Max_Gray, Area_Tolerance, Alignment_Data)` `oc:(4 项 *_Out)` | `easyTouch+` 学习 |
| 5 | `Locate_Objects_with_Similar_Gray_Values_MouseMoved` | `public` | 同上（无 Min/Max）；`oo:(Output)` | 悬停预览 |
| 6 | `Locate_Objects_with_Similar_Gray_Values_UpdateParams` | `public` | `io:(Image)` `ic:(ToolHandle, Min/Max_Gray, Min/Max_Area, UpdatedParameterName)` `oc:(4 项 *_Out)` | 参数联动校验 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 默认值 / 范围 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） / `Processing_Region`（处理区域） | `image(byte)` / `region(opt)` | `multichannel=false` |
| `ic` | `ROI`（ROI） | `roi` / **`multivalue=optional`** | 修正旧专题表述 |
| `ic` | `Alignment_Data`（对齐数据） / `Calibration_Data`（标定数据） | `hom_mat2d` (`mv=true`) / `calib_data` | 可选 |
| `ic` | `Minimum_Gray_Value`（最小灰度值） / `Maximum_Gray_Value`（最大灰度值） | `grayval` / `integer` | `200`（`[0, 255]`）/ `255`（**`[200, 255]`**） |
| `ic` | `Minimum_Area`（最小面积） / `Maximum_Area`（最大面积） | `area` / `integer` | `100`（`[1, 125000]`）/ `125000`（`[100, 250000]`） |
| `ic` | `Area_Tolerance`（面积容差） | `number` / `integerreal` | `30`，**`[1.00, 100.00]`** |
| `oo`/`oc` | `Extracted_Region`（已提取的区域） / `Center_Points`（中心点） / `X` / `Y` | `region` / `roi` / `coordinates.x,y` | 全部 `mv=true` |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无 `_Init` 直接进入交互与定位）

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者
    participant Host as merlic_creator / rte
    participant Tool as Locate_Objects_with_Similar_Gray_Values.mvtool

    Host->>Tool: _Info()
    Tool-->>Host: Version, Configuration, Training
    User->>Host: 悬停 / Ctrl 累加单击目标
    Host->>Tool: _MouseMoved(...) -> Output
    Host->>Tool: _MouseClicked(..., Area_Tolerance)
    Tool-->>Host: Min/Max_Gray_Out, Min/Max_Area_Out
    User->>Host: 手动调整参数
    Host->>Tool: _UpdateParams(...)
    Tool-->>Host: 约束后的 Min/Max_Gray_Out, Min/Max_Area_Out
    loop 每帧运行
        Host->>Tool: Locate_Objects_with_Similar_Gray_Values(Image, Processing_Region, ROI, Calibration_Data, Alignment_Data, Params)
        Tool-->>Host: Extracted_Region, Center_Points, X, Y
    end
```

---

## 4. 特殊机制：与 `Count_Objects_with_Similar_Gray_Values` 镜像对照

本工具为 [Count_Objects_with_Similar_Gray_Values.md](../../计数/计数灰度值相似的对象/Count_Objects_with_Similar_Gray_Values.md) 的定位镜像版：新增 `Calibration_Data` 与 `Center_Points`/`X`/`Y`，且 `Minimum_Area` 默认由 `5` 升至 `100`、`ROI` 标 `multivalue=optional`。

---

## 5. 内存态实测案例（`0 / 37` 官方示例）

官方 `37` 份 `.mvapp` 示例中零命中。基于 `check_correct_filling_in_3d_height_images.mvapp` 只读临时插入观察默认参数面板与运行行为（详见 §2.2 与 [REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)）。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `Threshold` / `Connection` / `SelectShape` | C++=`58` / `9` / `39` | 相似灰度提取与面积筛选（推断） |
| `AreaCenter` / `ImagePointsToWorldPlane` | C++=`14` / `5` | 重心与世界坐标变换（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` 真值 | 官方 `zh-cn` 手册 / 旧专题 | 判定 |
| :--- | :--- | :--- | :--- |
| **`ROI` 多值标记** | `<docu>` **`multivalue=optional`** | 旧专题误写“单值！无 `[mv]`” | **已修正** |
| **`quick_info` 标题命名** | `.qm` 工具名为 `定位具有相似灰度值的对象` | `quick_info` 标题为 `定位相似灰度值的对象`（省略 `具有`） | 细微文案差异 |
| **`Area_Tolerance` 下限** | `<docu>` **`value_min=1.00`** | 旧专题误写 `[0, 100]` | **已修正** |
| **`ROI` / `Processing_Region` 空值规则** | 单空取非空侧 | `zh-cn` 手册 `2` 处写 **`“其中一个为空，将处理两者交集的图像部分”`** | **共性模板错译** |
| **示例计数 / 26.10 RN** | `0 / 37` / `0` 处点名 | 手册无示例 | 一致 |

---

## 7. 排错指南与最佳实践

- 若待定位对象存在微小亮斑断裂并需要拟合圆 ROI，请改用 [Locate_Bright_Tips.md](../定位明亮区域/Locate_Bright_Tips.md)；若只需计数而无需坐标，可用 [Count_Objects_with_Similar_Gray_Values.md](../../计数/计数灰度值相似的对象/Count_Objects_with_Similar_Gray_Values.md)。
