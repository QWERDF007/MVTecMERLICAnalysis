# `Count_Objects_with_Similar_Gray_Values`（计数灰度值相似的对象）逆向分析与技术说明

> **工具源文件**：`Count_Objects_with_Similar_Gray_Values.mvtool`（`29,034` B，SHA-256 `33e22d5f0e1157fec4915ee51deb13adc883a729d904881b40687f0e08697b0c`，`halcon_version="26.05.0.1"`，`6` 个过程：`5` `public` + `1` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`0 / 37`**（在 Creator 只读临时工程补拍默认态）｜**所属分类**：处理 → 计数｜**总览索引**：[计数族工具关联与阈值分割原理专题解析.md](../计数族工具关联与阈值分割原理专题解析.md) ｜ **兄弟工具**：[Count_In_Back_Light.md](../在背光中计数/Count_In_Back_Light.md) ｜ [Locate_Objects_with_Similar_Gray_Values.md](../../定位/定位具有相似灰度值的对象/Locate_Objects_with_Similar_Gray_Values.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`6` 过程 / `6` `<xb>`（**无 `_Init`**、含 `_UpdateParams`、支持 **`easyTouch+`**、**无 `Calibration_Data`**）；`Maximum_Gray_Value` `value_min=200`（默认 `255`），`Area_Tolerance` `<docu>` **`value_min=1.00`**。
  - 官方双语手册（`count_objects_with_similar_gray_values.html`）、`quick_info`、`tools_zh_CN.qm`（`13` 条精确词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
  - 实机 Creator 只读补拍（基于 `check_correct_filling_in_3d_height_images.mvapp` 丢弃退出，不保存）：`a5_cosgv_default.png`（`117,278` B，`203` UIA 节点，`数量=0`，`工具状态=[0; 确定]`，`0.71 毫秒`）。
- **`[机制级推断]`**：依据灰度范围默认 `[200..255]` 亮目标阈值与面积范围过滤，候选底层算子为 `Threshold`、`Connection`、`SelectShape`。
- **`[未知项]`**：`6` 段 `<xb>` 加密体未解密；除默认值、`_Init` 缺失与 UI 优先暴露顺序外，与 `Count_In_Back_Light` 在孔洞填充/边界剔除上的细微差异未静态解码。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 管理 `easyTouch+`（`Ctrl` 累加）与灰度优先基本参数面板 |
| **桥接层** | `hdevenginecpp.dll` | 调度 `5` 个 `public` 过程（无 `_Init`） |
| **工具契约层** | `Count_Objects_with_Similar_Gray_Values.mvtool` | 封装亮目标相似灰度阈值、面积筛选及 `_UpdateParams` |
| **底层算子层** | `halconcpp.dll` | 候选导出 `Threshold`、`Connection`、`SelectShape` |

#### 图 ①：架构图（无 `_Init` 全局相似灰度阈值计数分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Count_Objects_with_Similar_Gray_Values.mvtool (6 过程 / 6 xb)"]
    MVT --> THR["halconcpp.dll::Threshold (200..255 默认, 推断)"]
    THR --> CON["Connection + SelectShape (area, 推断)"]
    CON --> OUT["Extracted_Region (region[mv]) + Number (无 Calibration_Data)"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在背景均匀、目标灰度相近的单通道字节图（彩图仅取红通道）中提取灰度与面积落入双区间的对象，输出连通区域与总数（默认面向亮目标 `[200, 255]`）。

### 2.2 MERLIC Creator 实景界面（`0/37` 补拍）

#### 图 1：Creator 只读插入 `Count_Objects_with_Similar_Gray_Values` 默认态（`a5_cosgv_default.png`）

![Count_Objects_with_Similar_Gray_Values 在 Creator 中的默认界面](./images/a5_cosgv_default.png)

- **实测要点**：直连 `check_correct_filling_in_3d_height_images.mvapp` 的原始 3D 视差图（`从文件获取图像.图像`）；顶部默认露显 `最小灰度值=200` 与 `最大灰度值=255`（面积与容差折叠于 `+` 后），底部输出 `已提取的区域`、`数量=0`、`工具状态=[0; 确定]`，状态栏耗时 **`0.71 毫秒`**；右侧 `quick_info` 明确显示蓝框 `easyTouch+`（按住 `Ctrl` 累加）指引。

### 2.3 核心参数机理与 `Area_Tolerance` 公式

- `Minimum_Gray_Value=200`（`[0, 255]`），`Maximum_Gray_Value=255`（**`[200, 255]`**）。
- `Minimum_Area=5`（`[1, 125000]`），`Maximum_Area=125000`（`[5, 250000]`）。
- `Area_Tolerance=30`（**`[1.00, 100.00]`**），仅在 `easyTouch` 学习阶段按 `MinArea = A / (1 + t/100)`、`MaxArea = A * (1 + t/100)` 缩放面积范围。

#### 图 ②：原理图（亮目标灰度窗截取与面积双门限）

```mermaid
flowchart LR
    HIST["灰度直方图 (默认截取高亮区间 200..255)"] --> BIN["Threshold [MinGray, MaxGray]"]
    BIN --> CC["Connection 切分独立连通域"]
    CC --> AR["SelectShape 面积过滤 [MinArea, MaxArea]"]
    AR --> OUT["Extracted_Region + Number"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（`easyTouch+` 累加学习与帧分割）

```mermaid
flowchart TD
    M{"调用路径"} -->|"悬停 / 点击"| MC["_MouseMoved / _MouseClicked (Area_Tolerance 缩放)"]
    M -->|"改参数"| UP["_UpdateParams (约束灰度与面积不交叉)"]
    M -->|"帧运行"| DS["local _DoSegmentation(MinGray, MaxGray, MinArea, MaxArea)"]
    DS --> OUT["输出 Extracted_Region[mv] 与 Number"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `6` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`oo`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Count_Objects_with_Similar_Gray_Values` | `public` | `io:(Image, Processing_Region)` `oo:(Extracted_Region)` `ic:(ToolHandle, ROI, Alignment_Data, Minimum_Gray_Value, Maximum_Gray_Value, Minimum_Area, Maximum_Area, Area_Tolerance)` `oc:(Number)` | 主执行入口 |
| 2 | `Count_Objects_with_Similar_Gray_Values_DoSegmentation` | `local` | `io:(Image)` `oo:(Extracted_Region)` `ic:(ToolHandle, Minimum_Gray_Value, Maximum_Gray_Value, Minimum_Area, Maximum_Area)` `oc:(Number)` | 灰度阈值与面积分割 |
| 3 | `Count_Objects_with_Similar_Gray_Values_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |
| 4 | `Count_Objects_with_Similar_Gray_Values_MouseClicked` | `public` | `io:(Image, Processing_Region)` `ic:(ToolHandle, MouseX/Y, MouseButton, ROI, Min/Max_Area, Min/Max_Gray, Area_Tolerance, Alignment_Data)` `oc:(4 项 *_Out)` | `easyTouch+` 学习 |
| 5 | `Count_Objects_with_Similar_Gray_Values_MouseMoved` | `public` | 同上（无 Min/Max 参数）；`oo:(Output)` | 悬停预览 |
| 6 | `Count_Objects_with_Similar_Gray_Values_UpdateParams` | `public` | `io:(Image)` `ic:(ToolHandle, Min/Max_Gray, Min/Max_Area, UpdatedParameterName)` `oc:(4 项 *_Out)` | 参数联动校验 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 默认值 / 范围 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） / `Processing_Region`（处理区域） | `image(byte)` / `region(opt)` | `multichannel=false` |
| `ic` | `ROI`（ROI） / `Alignment_Data`（对齐数据） | `roi` / `hom_mat2d` / `mv=true` | 空 / 单位阵 |
| `ic` | `Minimum_Gray_Value`（最小灰度值） / `Maximum_Gray_Value`（最大灰度值） | `grayval` / `integer` | `200`（`[0, 255]`）/ `255`（**`[200, 255]`**） |
| `ic` | `Minimum_Area`（最小面积） / `Maximum_Area`（最大面积） | `area` / `integer` | `5`（`[1, 125000]`）/ `125000`（`[5, 250000]`） |
| `ic` | `Area_Tolerance`（面积容差） | `number` / `integerreal` | `30`，**`[1.00, 100.00]`** |
| `oo`/`oc` | `Extracted_Region`（已提取的区域） / `Number`（数量） | `region[mv]` / `integer` | 无 `Calibration_Data` |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无 `_Init` 直接进入交互与执行）

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者
    participant Host as merlic_creator / rte
    participant Tool as Count_Objects_with_Similar_Gray_Values.mvtool

    Host->>Tool: _Info()
    Tool-->>Host: Version, Configuration, Training
    User->>Host: 悬停 / Ctrl 累加单击多个灰度相近对象
    Host->>Tool: _MouseMoved(...) -> Output
    Host->>Tool: _MouseClicked(..., Area_Tolerance)
    Tool-->>Host: Min/Max_Gray_Out, Min/Max_Area_Out
    User->>Host: 调整灰度或面积门限
    Host->>Tool: _UpdateParams(...)
    Tool-->>Host: Min/Max_Gray_Out, Min/Max_Area_Out
    loop 每帧运行
        Host->>Tool: Count_Objects_with_Similar_Gray_Values(Image, Processing_Region, ROI, Alignment_Data, Params)
        Tool-->>Host: Extracted_Region, Number
    end
```

---

## 4. 特殊机制：与 `Count_In_Back_Light` 及 `Locate_*` 对比

与 [Count_In_Back_Light.md](../在背光中计数/Count_In_Back_Light.md) 相比，本工具少 `_Init` 过程、默认瞄准亮目标（`200..255`）且基本参数面板优先暴露灰度值范围；与 [Locate_Objects_with_Similar_Gray_Values.md](../../定位/定位具有相似灰度值的对象/Locate_Objects_with_Similar_Gray_Values.md) 相比无 `Calibration_Data` 与中心坐标输出。

---

## 5. 内存态实测案例（`0 / 37` 官方示例）

官方 `37` 份 `.mvapp` 示例中零命中。基于 `check_correct_filling_in_3d_height_images.mvapp` 只读临时插入观察默认参数面板与运行行为（详见 §2.2 与 [REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)）。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `Threshold` | C=`4` / C++=`58` | 相似灰度全局阈值分割（推断） |
| `Connection` | C=`0` / C++=`9` | 连通域切分（推断） |
| `SelectShape` | C=`0` / C++=`39` | 面积筛选（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` 真值 | 官方 `zh-cn` 手册 / `.qm` | 判定 |
| :--- | :--- | :--- | :--- |
| **`Area_Tolerance` 下限** | `<docu>` **`value_min=1.00`** | 旧专题文档误写 `[0, 100]` | **已修正** |
| **`ROI` / `Processing_Region` 空值规则** | 单空取非空侧 | `zh-cn` 手册 `2` 处写 **`“其中一个为空，将处理两者交集的图像部分”`** | **共性模板错译** |
| **示例计数 / 26.10 RN** | `0 / 37` / `0` 处点名 | 手册无示例 | 一致 |

---

## 7. 排错指南与最佳实践

- **背景明暗渐变导致大面积连成一片**：说明全局阈值已失效，请切换至 [Count_On_Non_Uniform_Background.md](../在非均匀背景上计数/Count_On_Non_Uniform_Background.md)。
- **需要目标重心世界坐标**：请直接改用 [Locate_Objects_with_Similar_Gray_Values.md](../../定位/定位具有相似灰度值的对象/Locate_Objects_with_Similar_Gray_Values.md)。
