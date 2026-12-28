# `Locate_In_Back_Light`（在背光中定位）逆向分析与技术说明

> **工具源文件**：`Locate_In_Back_Light.mvtool`（`32,353` B，SHA-256 `5570893f3856ff6385e8fe9d194e6d700ad9ed4069bf62b063ceb1631c0f73a5`，`halcon_version="26.05.0.1"`，`7` 个过程：`6` `public` + `1` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`0 / 37`**（在 Creator 只读临时工程补拍默认态）｜**所属分类**：处理 → 定位｜**总览索引**：[定位族工具关联与阈值定位原理专题解析.md](../定位族工具关联与阈值定位原理专题解析.md) ｜ **兄弟工具**：[Count_In_Back_Light.md](../../计数/在背光中计数/Count_In_Back_Light.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`7` 过程 / `7` `<xb>`（含 `_Init` 与 `_UpdateParams`，支持 **`easyTouch+`**，**含 `Calibration_Data`**）；**`Area_Tolerance` `<docu>` `value_min=1.00`**（修正旧专题表述）；`Minimum_Area` `value_max=500.000000`。
  - 官方双语手册（`locate_in_back_light.html`）、`quick_info`、`tools_zh_CN.qm`（`16` 条精确词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
  - 实机 Creator 只读补拍（基于 `check_correct_filling_in_3d_height_images.mvapp` 丢弃退出，不保存）：`a5_libl_default.png`（`119,975` B，`214` UIA 节点，`X=[139.4; 170.0; ...]`，`Y=[1.0; 0.416666...`，`工具状态=[0; 确定]`，`12.51 毫秒`）。
- **`[机制级推断]`**：依据暗目标灰度 `[0..128]` 与 `Calibration_Data` 输入，候选算子为 `Threshold`、`Connection`、`SelectShape`、`AreaCenter`、`ImagePointsToWorldPlane`。
- **`[未知项]`**：`7` 段 `<xb>` 加密体未解密；是否含孔洞填充 `FillUp` 或边界对象过滤未静态解码。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染高亮区域与中心点 ROI，处理 `easyTouch+`（`Ctrl` 累加） |
| **桥接层** | `hdevenginecpp.dll` | 调度 `6` 个 `public` 过程 |
| **工具契约层** | `Locate_In_Back_Light.mvtool`（`7` 过程） | 封装暗目标阈值定位与标定坐标映射 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `Threshold`、`Connection`、`SelectShape`、`AreaCenter`、`ImagePointsToWorldPlane` |

#### 图 ①：架构图（背光阈值定位与 `Calibration_Data` 映射分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Locate_In_Back_Light.mvtool (7 过程 / 7 xb)"]
    MVT --> THR["Threshold [0..128] + Connection + SelectShape (推断)"]
    THR --> CAL["AreaCenter + ImagePointsToWorldPlane (推断)"]
    CAL --> OUT["Extracted_Region / Center_Points / X / Y"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在背光（亮背景、暗目标）单通道字节图（彩图仅取红通道）中提取相似面积的暗对象，并结合可选 `Calibration_Data` 输出目标区域、点 ROI 与中心 `(X, Y)` 坐标。

### 2.2 MERLIC Creator 实景界面（`0/37` 补拍）

#### 图 1：Creator 只读插入 `Locate_In_Back_Light` 默认态（`a5_libl_default.png`）

![Locate_In_Back_Light 在 Creator 中的默认界面](./images/a5_libl_default.png)

- **实测要点**：顶部默认露显 `最小面积=2` 与 `最大面积=500`（灰度区间与标定折叠于 `+` 后）；在视差图上用紫色十字标出大量暗区域中心，底部输出 `X=[139.4; 170.0; ...]`、`Y=[1.0; 0.416666...`、`工具状态=[0; 确定]`，状态栏耗时 **`12.51 毫秒`**；右侧 `quick_info` 副标题为 `定位黑白图像中类似面积的对象` 并含蓝框 `easyTouch+` 指引。

### 2.3 核心参数机理与 `Area_Tolerance` 公式

- `Minimum_Gray_Value=0`（`[0, 128]`）、`Maximum_Gray_Value=128`（`[0, 255]`）。
- `Minimum_Area=2`（`[1, 500]`）、`Maximum_Area=500`（`[2, 250000]`）。
- `Area_Tolerance=30`（**`[1.00, 100.00]`**），在 `easyTouch+` 点击学习时按 `A/(1+t/100)` 与 `A*(1+t/100)` 缩放。

#### 图 ②：原理图（暗前景阈值提取与重心坐标标定变换）

```mermaid
flowchart LR
    HIST["背光直方图 (暗前景 0..128)"] --> BIN["Threshold [MinGray, MaxGray]"]
    BIN --> CC["Connection + SelectShape [MinArea, MaxArea]"]
    CC --> CTR["AreaCenter (Row, Col)"]
    CTR --> WLD{"是否连接 Calibration_Data?"}
    WLD -- "是" --> MM["ImagePointsToWorldPlane -> 世界坐标 X/Y"]
    WLD -- "否" --> PX["像素坐标 X=Col / Y=Row"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（`easyTouch+` 学习与帧定位）

```mermaid
flowchart TD
    M{"调用路径"} -->|"初始化"| IN["_Init(ToolHandle)"]
    M -->|"悬停 / Ctrl 累加"| MC["_MouseMoved / _MouseClicked (Area_Tolerance 缩放)"]
    M -->|"改参数"| UP["_UpdateParams (约束灰度与面积上下限)"]
    M -->|"帧运行"| DS["local _DoSegmentation(Min/Max_Gray, Min/Max_Area)"]
    DS --> OUT["输出 Extracted_Region / Center_Points / X / Y"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `7` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`oo`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Locate_In_Back_Light` | `public` | `io:(Image, Processing_Region)` `oo:(Extracted_Region)` `ic:(ToolHandle, ROI, Calibration_Data, Alignment_Data, Minimum_Area, Maximum_Area, Minimum_Gray_Value, Maximum_Gray_Value, Area_Tolerance)` `oc:(Center_Points, X, Y)` | 主执行入口 |
| 2 | `Locate_In_Back_Light_DoSegmentation` | `local` | `io:(Image)` `oo:(Extracted_Region)` `ic:(ToolHandle, Minimum_Gray_Value, Maximum_Gray_Value, Minimum_Area, Maximum_Area)` `oc:(Row, Column)` | 阈值分割并返重心 |
| 3 | `Locate_In_Back_Light_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |
| 4 | `Locate_In_Back_Light_Init` | `public` | `ic:(ToolHandle)` | 初始化句柄 |
| 5 | `Locate_In_Back_Light_MouseClicked` | `public` | `io:(Image, Processing_Region)` `ic:(ToolHandle, ROI, MouseX/Y, MouseButton, Area_Tolerance, Min/Max_Area, Min/Max_Gray, Alignment_Data)` `oc:(4 项 *_Out)` | `easyTouch+` 学习 |
| 6 | `Locate_In_Back_Light_MouseMoved` | `public` | 同上；`oo:(Output)` | 悬停预览 |
| 7 | `Locate_In_Back_Light_UpdateParams` | `public` | `io:(Image)` `ic:(ToolHandle, Min/Max_Gray, Min/Max_Area, UpdatedParameterName)` `oc:(4 项 *_Out)` | 联动校验 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 默认值 / 范围 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） / `Processing_Region`（处理区域） | `image(byte)` / `region(opt)` | `multichannel=false` |
| `ic` | `ROI`（ROI） / `Alignment_Data`（对齐数据） | `roi` / `hom_mat2d` / `mv=true` | 空 / 单位阵 |
| `ic` | `Calibration_Data`（标定数据） | `calib_data` / `integer` | 可选 |
| `ic` | `Minimum_Area`（最小面积） / `Maximum_Area`（最大面积） | `area` / `integer` | `2`（`[1, 500]`）/ `500`（`[2, 250000]`） |
| `ic` | `Minimum_Gray_Value`（最小灰度值） / `Maximum_Gray_Value`（最大灰度值） | `grayval` / `integer` | `0`（`[0, 128]`）/ `128`（`[0, 255]`） |
| `ic` | `Area_Tolerance`（面积容差） | `number` / `integerreal` | `30`，**`[1.00, 100.00]`** |
| `oo`/`oc` | `Extracted_Region`（已提取的区域） / `Center_Points`（中心点） / `X` / `Y` | `region` / `roi` / `coordinates.x,y` | 全部 `mv=true` |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（含 `_Init` / `_UpdateParams` / `easyTouch+`）

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者
    participant Host as merlic_creator / rte
    participant Tool as Locate_In_Back_Light.mvtool

    Host->>Tool: _Info() + _Init(ToolHandle)
    User->>Host: 悬停 / Ctrl 累加单击暗目标
    Host->>Tool: _MouseMoved(...) -> Output
    Host->>Tool: _MouseClicked(..., Area_Tolerance)
    Tool-->>Host: Min/Max_Area_Out, Min/Max_Gray_Out
    User->>Host: 手动调整参数
    Host->>Tool: _UpdateParams(...)
    Tool-->>Host: 约束后的 Min/Max_Gray_Out, Min/Max_Area_Out
    loop 每帧运行
        Host->>Tool: Locate_In_Back_Light(Image, Processing_Region, ROI, Calibration_Data, Alignment_Data, Params)
        Tool-->>Host: Extracted_Region, Center_Points, X, Y
    end
```

---

## 4. 特殊机制：与 `Count_In_Back_Light` 镜像对照

本工具为 [Count_In_Back_Light.md](../../计数/在背光中计数/Count_In_Back_Light.md) 的定位镜像版：过程清单、默认值范围与 `_Init` 完全相同，仅将输出 `Number` 替换为 `Center_Points`/`X`/`Y` 并增加 `Calibration_Data` 输入。

---

## 5. 内存态实测案例（`0 / 37` 官方示例）

官方 `37` 份 `.mvapp` 示例中零命中。基于 `check_correct_filling_in_3d_height_images.mvapp` 只读临时插入观察默认参数面板与运行行为（详见 §2.2 与 [REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)）。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `Threshold` / `Connection` / `SelectShape` | C++=`58` / `9` / `39` | 暗目标提取与筛选（推断） |
| `AreaCenter` / `ImagePointsToWorldPlane` | C++=`14` / `5` | 重心与世界坐标变换（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` 真值 | 官方 `zh-cn` 手册 / `.qm` | 判定 |
| :--- | :--- | :--- | :--- |
| **`Area_Tolerance` 下限** | `<docu>` **`value_min=1.00`** | 旧专题表述已对齐 | 一致 |
| **`ROI` / `Processing_Region` 空值规则** | 单空取非空侧 | `zh-cn` 手册 `2` 处写 **`“其中一个为空，将处理两者交集的图像部分”`** | **共性模板错译** |
| **示例计数 / 26.10 RN** | `0 / 37` / `0` 处点名 | 手册无示例 | 一致 |

---

## 7. 排错指南与最佳实践

- 若只需计数而无需坐标，可用 [Count_In_Back_Light.md](../../计数/在背光中计数/Count_In_Back_Light.md)；若需同时输出旋转角度与缩放比例，请改用 [Locate_With_Matching.md](../通过匹配定位/Locate_With_Matching.md)。
