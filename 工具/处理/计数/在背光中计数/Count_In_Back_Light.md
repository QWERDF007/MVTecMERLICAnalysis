# `Count_In_Back_Light`（在背光中计数）逆向分析与技术说明

> **工具源文件**：`Count_In_Back_Light.mvtool`（`31,322` B，SHA-256 `232776339662da20b49d42534d69cb972aa8120a199cc2ef408ef47360c09656`，`halcon_version="26.05.0.1"`，`7` 个过程：`6` `public` + `1` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`1 / 37`**（`check_correct_filling_in_3d_height_images.mvapp`，Tool `#37`）｜**所属分类**：处理 → 计数｜**总览索引**：[计数族工具关联与阈值分割原理专题解析.md](../计数族工具关联与阈值分割原理专题解析.md) ｜ **兄弟工具**：[Locate_In_Back_Light.md](../../定位/在背光中定位/Locate_In_Back_Light.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`7` 过程 / `7` `<xb>`（含 `_Init` 与 `_UpdateParams`，支持 **`easyTouch+`**，**无 `Calibration_Data`**）；**`Area_Tolerance` `<docu>` 下限为 `1.00`**（修正旧专题 `0–100`）。
  - REA 归档复用：`check_correct_filling_in_3d_height_images.mvapp`（`ev_477b9d36aac1de5ce45a724433aeb074d02c6497bd9f8adccc409594c2dd294e`，`14→14`），无专属子目录或 `serialized_item_*`。
  - 实机 UIA / `PrintWindow`：Tool `#37`（`p4_6_cbl_s1.png`，`200` UIA 节点，`最小/最大面积=509/3244`、`最小/最大灰度=0/255`、`数量=3`、`0.78 ms`）。
  - 双语手册（`count_in_back_light.html`）、`quick_info`、`tools_zh_CN.qm`（`13` 条精确词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
- **`[机制级推断]`**：依据灰度范围 `[0..128]` 默认暗目标阈值与面积范围过滤，候选底层算子为 `Threshold`、`Connection`、`SelectShape`、`FillUp`。
- **`[未知项]`**：`7` 段 `<xb>` 加密体未解密；内部是否含孔洞填充 `FillUp` 或图像边缘接触剔除未静态验证。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染绿色 `Extracted_Region`、管理 `easyTouch+`（`Ctrl` 累加）与面积优先 UI 布局 |
| **桥接层** | `hdevenginecpp.dll` | 调度 `6` 个 `public` 过程 |
| **工具契约层** | `Count_In_Back_Light.mvtool`（`7` 过程） | 封装暗目标灰度与面积双门限分割及 `Area_Tolerance` 学习缩放 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `Threshold`、`Connection`、`SelectShape`、`AffineTransRegion` |

#### 图 ①：架构图（宿主交互与全局阈值计数分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Count_In_Back_Light.mvtool (7 过程 / 7 xb)"]
    MVT --> THR["halconcpp.dll::Threshold (推断)"]
    THR --> CON["Connection + SelectShape (area, 推断)"]
    CON --> OUT["Extracted_Region (region[mv]) + Number (无 Calibration_Data)"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在背光成像（亮背景、暗前景）的单通道字节图（彩图仅取红通道）中按灰度阈值与面积区间分割相似对象并计数，同时输出 `Extracted_Region` 供下游评估工具复用。

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`check_correct_filling_in_3d_height_images.mvapp` 中 Tool `#37` 实测视图（`p4_6_cbl_s1.png`）

![Count_In_Back_Light 在 check_correct_filling_in_3d_height_images 中的实机界面](./images/p4_6_cbl_s1.png)

- **实测要点**：官方示例巧妙地将本工具用于 **8 位化 3D 高度图**而非传统背光图（`最小/最大灰度=0/255` 全放开，专靠 `最小/最大面积=509/3244` 提取三个圆形区域），左侧圆形 ROI 随上游直边对齐跟随，输出 **`数量=3`**，状态栏耗时 **`0.78 ms`**（XML 存档 `6.497 ms`）。

### 2.3 `Area_Tolerance` 双曲线缩放规律

- 默认值：`Minimum_Gray_Value=0`（`[0, 128]`）、`Maximum_Gray_Value=128`（`[0, 255]`）、`Minimum_Area=2`（`[1, 500]`）、`Maximum_Area=500`（`[2, 250000]`）、`Area_Tolerance=30`（**`[1.00, 100.00]`**）。
- 据手册端点反推（`t=100` 时为 `[A/2, 2A]`）：`MinArea = A / (1 + t/100)`、`MaxArea = A * (1 + t/100)`（仅在 `easyTouch` 点击选参时生效，运行期不直接参与分割）。

#### 图 ②：原理图（暗前景直方图阈值截取与面积缩放包络）

```mermaid
flowchart LR
    HIST["灰度直方图 (暗目标 0..128 / 亮背光 128..255)"] --> BIN["Threshold [MinGray, MaxGray]"]
    BIN --> CC["Connection 切分独立连通域"]
    CC --> AR["SelectShape 面积过滤 [A/(1+t/100), A*(1+t/100)]"]
    AR --> OUT["Extracted_Region + Number"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（`easyTouch+` 学习与帧分割）

```mermaid
flowchart TD
    M{"调用路径"} -->|"初始化"| IN["_Init(ToolHandle)"]
    M -->|"悬停 / Ctrl 累加点击"| MC["_MouseMoved / _MouseClicked (Area_Tolerance 缩放)"]
    M -->|"参数调整"| UP["_UpdateParams (约束灰度与面积上下限)"]
    M -->|"帧运行"| DS["local _DoSegmentation(MinGray, MaxGray, MinArea, MaxArea)"]
    DS --> OUT["输出 Extracted_Region[mv] 与 Number"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `7` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`oo`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Count_In_Back_Light` | `public` | `io:(Image, Processing_Region)` `oo:(Extracted_Region)` `ic:(ToolHandle, ROI, Alignment_Data, Minimum_Area, Maximum_Area, Minimum_Gray_Value, Maximum_Gray_Value, Area_Tolerance)` `oc:(Number)` | 主执行入口 |
| 2 | `Count_In_Back_Light_DoSegmentation` | `local` | `io:(Image)` `oo:(Extracted_Region)` `ic:(ToolHandle, Minimum_Gray_Value, Maximum_Gray_Value, Minimum_Area, Maximum_Area)` `oc:(Number)` | 阈值与面积分割 |
| 3 | `Count_In_Back_Light_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |
| 4 | `Count_In_Back_Light_Init` | `public` | `ic:(ToolHandle)` | 初始化句柄 |
| 5 | `Count_In_Back_Light_MouseClicked` | `public` | `io:(Image, Processing_Region)` `ic:(ToolHandle, ROI, MouseX/Y, MouseButton, Area_Tolerance, Min/Max_Area, Min/Max_Gray, Alignment_Data)` `oc:(4 项 *_Out)` | `easyTouch+` 学习 |
| 6 | `Count_In_Back_Light_MouseMoved` | `public` | 同上；`oo:(Output)` | 悬停预览 |
| 7 | `Count_In_Back_Light_UpdateParams` | `public` | `io:(Image)` `ic:(ToolHandle, Min/Max_Gray, Min/Max_Area, UpdatedParameterName)` `oc:(4 项 *_Out)` | 联动校验 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 默认值 / 范围 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） / `Processing_Region`（处理区域） | `image(byte)` / `region(opt)` | `multichannel=false` |
| `ic` | `ROI`（ROI） / `Alignment_Data`（对齐数据） | `roi` / `hom_mat2d` / `mv=true` | 空 / 单位阵 |
| `ic` | `Minimum_Area`（最小面积） / `Maximum_Area`（最大面积） | `area` / `integer` | `2`（`[1, 500]`）/ `500`（`[2, 250000]`） |
| `ic` | `Minimum_Gray_Value`（最小灰度值） / `Maximum_Gray_Value`（最大灰度值） | `grayval` / `integer` | `0`（`[0, 128]`）/ `128`（`[0, 255]`） |
| `ic` | `Area_Tolerance`（面积容差） | `number` / `integerreal` | `30`，**`[1.00, 100.00]`** |
| `oo`/`oc` | `Extracted_Region`（已提取的区域） / `Number`（数量） | `region[mv]` / `integer` | 无 `Calibration_Data` |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（含 `_Init` / `_UpdateParams` / `easyTouch+`）

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者
    participant Host as merlic_creator / rte
    participant Tool as Count_In_Back_Light.mvtool

    Host->>Tool: _Info() + _Init(ToolHandle)
    User->>Host: 悬停 / Ctrl 累加单击多个暗目标
    Host->>Tool: _MouseMoved(...) -> Output
    Host->>Tool: _MouseClicked(..., Area_Tolerance)
    Tool-->>Host: Min/Max_Area_Out, Min/Max_Gray_Out
    User->>Host: 手动调整面积或灰度上下限
    Host->>Tool: _UpdateParams(Image, ..., UpdatedParameterName)
    Tool-->>Host: 约束后的 Min/Max_Gray_Out, Min/Max_Area_Out
    loop 每帧运行
        Host->>Tool: Count_In_Back_Light(Image, Processing_Region, ROI, Alignment_Data, Params)
        Tool-->>Host: Extracted_Region, Number
    end
```

---

## 4. 特殊机制：与兄弟计数/定位工具的核心区别

- 与 [Count_Objects_with_Similar_Gray_Values.md](../计数灰度值相似的对象/Count_Objects_with_Similar_Gray_Values.md) 签名几乎一致，差异在于本工具含 **`_Init`**、默认值面向暗前景（`0..128`）、**面积参数优先露显在基本栏**。
- 与 [Locate_In_Back_Light.md](../../定位/在背光中定位/Locate_In_Back_Light.md) 相比，**无 `Calibration_Data`**，也不输出 `Center_Points`/`X`/`Y`。

---

## 5. 官方示例工程拆解（`1 / 37`）

`check_correct_filling_in_3d_height_images.mvapp`（Tool `#37`）：`30–35` 完成 3D 视差转高度、裁剪、去离群、拉平与 8 位缩放，`36` 提供直边 `Alignment_Data` → **`37.Count_In_Back_Light`**（`[0, 255]` + `[509, 3244]` px²）输出 **`3`** 个圆域 → 并行喂给 `#38 Evaluate_Regions`（直连 `34.Leveled_Image` 浮点高度中值）与 `#39`（X 坐标）。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `Threshold` | C=`4` / C++=`58` | 暗前景全局阈值二值化（推断） |
| `Connection` | C=`0` / C++=`9` | 连通域切分（推断） |
| `SelectShape` | C=`0` / C++=`39` | 面积筛选（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` / 文件系统真值 | 官方 `zh-cn` 手册 / `.qm` | 判定 |
| :--- | :--- | :--- | :--- |
| **示例文件名拼写** | `check_correct_filling_in_3d_height_images.mvapp`（`in`） | 手册写 **`on`**（`check_correct_filling_on_3d_height_images.mvapp`） | **原厂拼写笔误** |
| **`Area_Tolerance` 下限** | `<docu>` **`value_min=1.00`** | 旧专题文档误写 `[0, 100]` | **已修正** |
| **`ROI` / `Processing_Region` 空值规则** | 单空取非空侧 | `zh-cn` 手册 `2` 处写 **`“其中一个为空，将处理两者交集的图像部分”`** | **共性模板错译** |
| **26.10.0 发布说明** | `help\release_notes\release_notes.html` | `0` 条专项提及 | 无变更 |

---

## 7. 排错指南与最佳实践

- **把背光亮度反选或目标黏连**：若打光不均匀导致 `0..128` 吞并背景区域，请改用 [Count_On_Non_Uniform_Background.md](../在非均匀背景上计数/Count_On_Non_Uniform_Background.md)；若需同时输出世界坐标 `(X, Y)`，请改用 [Locate_In_Back_Light.md](../../定位/在背光中定位/Locate_In_Back_Light.md)。
