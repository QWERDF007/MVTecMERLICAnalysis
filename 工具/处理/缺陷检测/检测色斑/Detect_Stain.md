# `Detect_Stain`（检测色斑）逆向分析与技术说明

> **工具源文件**：`Detect_Stain.mvtool`（`31,328` B，SHA-256 `ca90994e847b53e5454e89a49927ee71384e5afb81db1fd428db45f374df0bb4`，`halcon_version="26.05.0.1"`，`7` 个过程：`6` `public` + `1` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`1 / 37`**（`count_defect_clusters.mvapp`，Tool `#76`）｜**所属分类**：处理 → 缺陷检测｜**同族链路**：[Evaluate_Defect_Clusters.md](../评估缺陷群集/Evaluate_Defect_Clusters.md) ｜ [Detect_Scratches.md](../检测划痕/Detect_Scratches.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`7` 过程 / `7` `<xb>`（无 `_Init`、含 `_UpdateParams` 与单选 `easyTouch`）；**异常：`Detect_Stain_DoSegmentation` 为 `public`**（同族其他工具均标为 `local`）；`Minimum_Area` `value_max=1000` 而 `Maximum_Area` `value_max=100000`。
  - REA 归档复用：`count_defect_clusters.mvapp`（`ev_c23df612240dd1bc88490cbf5eb0c6c2f74c6ca54895500b7e999d47a8b0a594`，`5→5`），无专属子目录或 `serialized_item_*`。
  - 实机 UIA / `PrintWindow`：`count_defect_clusters.mvapp` Tool `#76`（`p4_1_cdc_s1.png`，`188` UIA 节点，`色斑直径=18.0`、`色斑对比度=8.2050017`、`色斑属性=暗`、`数量=90`、`14.86 ms`）。
  - 双语手册（`detect_stain.html`）、`quick_info`、`tools_zh_CN.qm`（`15` 条精确词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
- **`[机制级推断]`**：依据 `Stain_Diameter` + `Stain_Contrast` + `Stain_Property` (`light`/`dark`) + 面积筛选，高度符合局部均值背景差分动态阈值（`MeanImage` + `DynThreshold` + `Connection` + `SelectShape`）。
- **`[未知项]`**：`7` 段 `<xb>` 加密体未解密；背景滤波核具体倍数系数与 `EnforceParameters` 参数分支未静态反编译验证。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染绿色色斑区域、`easyTouch` 鼠标悬停预览与点击学习 |
| **桥接层** | `hdevenginecpp.dll` | 调度 `6` 个 `public` 过程（含意外暴露的 `DoSegmentation`） |
| **工具契约层** | `Detect_Stain.mvtool` | 封装斑点直径/对比度/极性/面积筛选及 `_UpdateParams` 联动 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `MeanImage`、`DynThreshold`、`Connection`、`SelectShape` |

#### 图 ①：架构图（局部动态阈值斑点检测分层）

```mermaid
flowchart LR
    HOST["merlic_creator / merlic_rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Detect_Stain.mvtool (6 public + 1 local / 7 xb)"]
    MVT --> BG["halconcpp.dll::MeanImage (推断)"]
    BG --> DT["halconcpp.dll::DynThreshold (推断)"]
    DT --> CON["Connection + SelectShape (area, 推断)"]
    CON --> OUT["Stain (region) + Number -> 下游 Evaluate_Defect_Clusters"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
基于局部背景灰度差异检测单通道字节图（彩图仅取红通道）中的暗色或亮色斑点/污渍缺陷，输出满足面积范围的独立色斑区域与数量，常作为 `Evaluate_Defect_Clusters` 的上游候选生成器。

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`count_defect_clusters.mvapp` 中 Tool `#76` 实测视图（`p4_1_cdc_s1.png`）

![Detect_Stain 在 count_defect_clusters 中的实机界面](./images/p4_1_cdc_s1.png)

- **实测要点**：参数为 `色斑直径=18.0`、`色斑对比度=8.2050017`、`色斑属性=暗`；绿色叠加清晰标出金属表面 **`数量=90`** 处暗色小斑点，状态栏耗时 **`14.86 ms`**（XML 存档 `8.563 ms`），下游直连 `Evaluate_Defect_Clusters`（`Defect_Candidates`）。

### 2.3 核心参数机理与非对称面积上限

- **`Stain_Diameter`（`1.0..100.0`，默认 `10`）**：局部背景平滑窗口尺度；过小会漏掉大斑点内部，过大会受光照梯度干扰。
- **`Stain_Contrast`（`0..255`，默认 `10`）**：相对局部背景的灰度差阈值（`integer`）。
- **`Minimum_Area` vs `Maximum_Area`**：`<docu>` 中 `Minimum_Area` 范围为 `[1, 1000]`（默认 `2`），而 `Maximum_Area` 范围为 `[2, 100000]`（默认 `1000`），通过 `_UpdateParams` 维护上下限不交叉。

#### 图 ②：原理图（局部背景平滑与 `DynThreshold` 暗/亮斑提取）

```mermaid
flowchart LR
    RAW["单通道/红通道灰度剖面 (含光照起伏与局部斑点)"] --> SMOOTH["MeanImage 背景估计 (窗口随 Stain_Diameter)"]
    RAW --> DIFF["DynThreshold 对比差分 (|I - B| >= Stain_Contrast)"]
    SMOOTH --> DIFF
    DIFF --> POL{"Stain_Property"}
    POL -- "dark" --> DK["仅保留暗于背景的斑点"]
    POL -- "light" --> LT["仅保留亮于背景的斑点"]
    DK --> AREA["Connection + SelectShape (Minimum_Area..Maximum_Area)"]
    LT --> AREA
```

### 2.4 算法流程推演

#### 图 ③：流程图（悬停预览 / 单选学习 / 帧分割）

```mermaid
flowchart TD
    M{"调用路径"} -->|"参数改动"| UP["_UpdateParams (约束 Min_Area <= Max_Area)"]
    M -->|"悬停"| MM["_MouseMoved -> TmpStain_Out"]
    M -->|"点击学习"| MC["_MouseClicked -> local _LearnParameters(EnforceParameters)"]
    M -->|"帧运行"| DS["public _DoSegmentation(Diameter, Contrast, Property, Area)"]
    DS --> OUT["输出 Stain (region[mv]) 与 Number"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `7` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`oo`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Detect_Stain` | `public` | `io:(Image, Processing_Region)` `oo:(Stain)` `ic:(ToolHandle, ROI, Alignment_Data, Stain_Diameter, Stain_Contrast, Stain_Property, Minimum_Area, Maximum_Area)` `oc:(Number)` | 主执行入口 |
| 2 | `Detect_Stain_DoSegmentation` | **`public`（特例）** | `io:(Image)` `oo:(Stain)` `ic:(ToolHandle, Stain_Diameter, Stain_Contrast, Stain_Property, Minimum_Area, Maximum_Area)` | 局部对比度色斑分割 |
| 3 | `Detect_Stain_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |
| 4 | `Detect_Stain_LearnParameters` | `local` | `io:(Image)` `ic:(ToolHandle, Row, Column, EnforceParameters)` `oc:(Stain_Diameter, Stain_Contrast, Stain_Property, Minimum_Area, Maximum_Area, IsOkay)` | 点击样本反推参数 |
| 5 | `Detect_Stain_MouseClicked` | `public` | `io:(Image)` `ic:(ToolHandle, MouseX/Y, MouseButton, Params, Alignment_Data)` `oc:(5 项 *_Out)` | 单选 `easyTouch` 学习 |
| 6 | `Detect_Stain_MouseMoved` | `public` | `io:(Image, Processing_Region)` `oo:(TmpStain_Out)` `ic:(ToolHandle, ROI, MouseX/Y, MouseButton, Alignment_Data)` | 悬停预览 |
| 7 | `Detect_Stain_UpdateParams` | `public` | `ic:(ToolHandle, Minimum_Area, Maximum_Area, UpdatedParameterName)` `oc:(Minimum_Area_Out, Maximum_Area_Out)` | 面积上下限联动 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 默认值 / 范围或枚举 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） / `Processing_Region`（处理区域） | `image(byte)` / `region(opt)` | `multichannel=false` |
| `ic` | `ROI`（ROI） / `Alignment_Data`（对齐数据） | `roi` / `hom_mat2d` / `mv=true` | 空 / 单位阵 |
| `ic` | `Stain_Diameter`（色斑直径） | `extent` / `integerreal` | `10`，`[1.0, 100.0]` |
| `ic` | `Stain_Contrast`（色斑对比度） | `grayval` / `integer` | `10`，`[0, 255]` |
| `ic` | `Stain_Property`（色斑属性） | `string` | `'light'`（`'light'` / `'dark'`） |
| `ic` | `Minimum_Area`（最小面积） / `Maximum_Area`（最大面积） | `area` / `integer` | `2`（`[1, 1000]`）/ `1000`（`[2, 100000]`） |
| `oo`/`oc` | `Stain`（色斑） / `Number`（数量） | `region[mv]` / `integer` | 独立色斑区域与计数 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（`_Mouse*` / `_UpdateParams` / `public _DoSegmentation` 交互）

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者
    participant Host as merlic_creator / rte
    participant Tool as Detect_Stain.mvtool

    Host->>Tool: Detect_Stain_Info()
    Tool-->>Host: Version, Configuration, Training
    User->>Host: 单击样例色斑
    Host->>Tool: _MouseClicked(...) -> local _LearnParameters
    Tool-->>Host: Diameter/Contrast/Property/MinArea/MaxArea_Out
    User->>Host: 微调最小或最大面积
    Host->>Tool: _UpdateParams(Min_Area, Max_Area, UpdatedParameterName)
    Tool-->>Host: Min_Area_Out, Max_Area_Out
    loop 每帧运行
        Host->>Tool: Detect_Stain(Image, Processing_Region, ROI, Alignment_Data, Params)
        Tool-->>Host: Stain (region[mv]), Number
    end
```

---

## 4. 特殊机制：暴露作用域与与 `Detect_Scratches` 互补

- **作用域差异**：`Detect_Stain_DoSegmentation` 是 `A5` 同族工具中唯一标记为 `public` 的内部子分割过程（可能属原厂历史遗留）。
- **与 `Detect_Scratches` 分工**：`Detect_Stain` 专抓各向同性斑点/污渍并直接输出 `region`（供 `Evaluate_Defect_Clusters` 聚类）；`Detect_Scratches` 专抓各向异性细长划痕并输出亚像素 `xld`。

---

## 5. 官方示例工程拆解（`1 / 37`）

`count_defect_clusters.mvapp`（Tool `#76`）：`75.Image` → `76.Detect_Stain`（`Diameter=18.0`, `Contrast=8.2050017`, `Property=dark`, `MinArea=28.7`, `MaxArea=861`）→ 检出 **`90`** 处暗斑点（XML `8.563 ms`，实机 `14.86 ms`）→ `76.Stain` 直连 `77.Evaluate_Defect_Clusters.Defect_Candidates`。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `MeanImage` | C=`0` / C++=`4` | 局部背景均值估计（推断） |
| `DynThreshold` | C=`0` / C++=`5` | 局部相对对比度分割（推断） |
| `Connection` | C=`0` / C++=`9` | 连通域切分（推断） |
| `SelectShape` | C=`0` / C++=`39` | 面积上下限过滤（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` 真值 | 官方手册 / `.qm` | 判定 |
| :--- | :--- | :--- | :--- |
| **`DoSegmentation` 访问级别** | **`public`** | 手册不展示内部过程 | **与同族 `local` 惯例不一致** |
| **`ROI` / `Processing_Region` 空值规则** | 单空取非空侧 | `zh-cn` 手册 `2` 处写 **`“其中一个为空，将处理两者交集的图像部分”`** | **共性模板错译** |
| **示例计数 / 26.10 RN** | `1 / 37` / `0` 处点名 | 手册列 `1` 份 | 一致 |

---

## 7. 排错指南与最佳实践

- **噪声过多或检出碎斑**：抬高 `Stain_Contrast`（整数步进）并提高 `Minimum_Area`，避免将表面正常颗粒误当作污渍。
- **单斑太暗但未全包络**：如 `Stain_Diameter` 明显小于真实缺陷直径，局部均值会“随缺陷一起变暗”导致漏检，需调大 `Stain_Diameter`。
