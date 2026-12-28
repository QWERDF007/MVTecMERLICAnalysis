# `Evaluate_Defect_Clusters`（评估缺陷群集）逆向分析与技术说明

> **工具源文件**：`Evaluate_Defect_Clusters.mvtool`（`23,198` B，SHA-256 `3c4cdd0f5fbadf4595a454eca0d5a26a62eca5cb5fc7c2ef8782f6ba365b1ff1`，`halcon_version="26.05.0.1"`，`5` 个过程：`4` `public` + `1` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`1 / 37`**（`count_defect_clusters.mvapp`，Tool `#77`）｜**所属分类**：处理 → 缺陷检测｜**上下游伙伴**：[Detect_Stain.md](../检测色斑/Detect_Stain.md) → 本工具 → [Evaluate_Regions.md](../../../评估/评估区域/Evaluate_Regions.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`5` 过程 / `5` `<xb>`（无 `_Init`、无 `_UpdateParams`、支持单选 `easyTouch`）；`Area_Of_Defects` `<docu>` 明确为 `type_list=integer`。
  - **原厂手册文件名不一致**：双语手册为单数 **`evaluate_defect_cluster.html`**（缺尾字母 `s`），而 `quick_info` 目录/文件均为复数 `evaluate_defect_clusters.html`。
  - REA 归档复用：`count_defect_clusters.mvapp`（`ev_c23df612240dd1bc88490cbf5eb0c6c2f74c6ca54895500b7e999d47a8b0a594`，`5→5`），无专属子目录或 `serialized_item_*`。
  - 实机 UIA / `PrintWindow`：`count_defect_clusters.mvapp` Tool `#77`（`p4_1_cdc2_s1.png`，`197` UIA 节点，`检查半径=200`、`容许数量=8`、`容许面积=1993`、`缺陷数=24`、`缺陷区域=5235`、`8.24 ms`）。
  - `tools_zh_CN.qm`（`13` 条精确词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
- **`[机制级推断]`**：依据 `Inspection_Radius`、`Tolerated_Number`、`Tolerated_Area` 对输入 `Defect_Candidates` 做邻域聚集判定，候选导出算子为 `DilationCircle`、`ClosingCircle`、`Union1`、`Connection`、`AreaCenter`。
- **`[未知项]`**：`5` 段 `<xb>` 加密体未解密；超标判据是 `Count > Tolerated_Number OR Area > Tolerated_Area` 还是 `AND` 组合、以及点击 `easyTouch` 时边界减 1 逻辑尚未动态 Hook 确认。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染红色严重缺陷群集区域、响应 `easyTouch` 鼠标悬停排除预览 |
| **桥接层** | `hdevenginecpp.dll` | 调度 `4` 个 `public` 过程 |
| **工具契约层** | `Evaluate_Defect_Clusters.mvtool`（`5` 过程） | 接收上游缺陷候选区，按半径容限筛选严重群集 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `DilationCircle`、`Union1`、`Connection`、`AreaCenter` |

#### 图 ①：架构图（候选缺陷输入与邻域聚类过滤分层）

```mermaid
flowchart LR
    UP["Detect_Stain / 阈值分割"] --> IN["Defect_Candidates (region[mv])"]
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    IN --> MVT["Evaluate_Defect_Clusters.mvtool (5 过程 / 5 xb)"]
    ENG --> MVT
    MVT --> ALG["halconcpp.dll (DilationCircle / Union1 / Connection / AreaCenter 推断)"]
    ALG --> OUT["Defects (region) + Number_Of_Defects + Area_Of_Defects"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
接收上游工具输出的候选缺陷区域集合，以 `Inspection_Radius` 为邻域检查尺度统计局部缺陷数量与总面积，仅保留超出 `Tolerated_Number` / `Tolerated_Area` 容限的严重缺陷群集。

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`count_defect_clusters.mvapp` 中 Tool `#77` 实测视图（`p4_1_cdc2_s1.png`）

![Evaluate_Defect_Clusters 在 count_defect_clusters 中的实机界面](./images/p4_1_cdc2_s1.png)

- **实测要点**：参数为 `检查半径=200`、`容许数量=8`、`容许面积=1993`；在 `90` 个上游候选暗斑点中仅左右两处高密度簇被红色高亮保留，输出 **`缺陷数=24`**、**`缺陷区域=5235`**（面积整数），状态栏耗时 **`8.24 ms`**（XML 存档 `11.79 ms`）。

### 2.3 邻域容限模型与参数语义

- **`Inspection_Radius`（`5..1000`，默认 `200` px）**：定义两处缺陷被归入同一“群集”的空间尺度。
- **`Tolerated_Number`（`1..100`，默认 `10`）**：单群集可容忍的最大缺陷个数。
- **`Tolerated_Area`（`1..10000`，默认 `100` px²）**：单群集可容忍的最大总面积。
- **`Area_Of_Defects` 命名提醒**：`.qm` 译为 **`缺陷区域`**（实义为总面积整数，而非区域对象——区域对象端口为 `Defects` / `缺陷`）。

#### 图 ②：原理图（`Inspection_Radius` 邻域聚集与容限裁决）

```mermaid
flowchart LR
    CAND["90 个孤立缺陷候选区"] --> RAD["以 Inspection_Radius (200 px) 度量邻域聚集"]
    RAD --> CLU1["稀疏噪声点 (局部数 <= Tolerated_Number 且面积 <= Tolerated_Area)"]
    RAD --> CLU2["密集缺陷簇 (超出容限)"]
    CLU1 --> DROP["剔除 (MouseMoved 以 NoDefects_Out 预览)"]
    CLU2 --> KEEP["输出 Defects (红高亮) + Number_Of_Defects + Area_Of_Defects"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（悬停预览 / 点击反推容限 / 帧筛选）

```mermaid
flowchart TD
    M{"调用路径"} -->|"悬停"| MM["_MouseMoved -> NoDefects_Out (将被剔除的轻微缺陷)"]
    M -->|"点击"| MC["_MouseClicked -> Tolerated_Number_Out / Tolerated_Area_Out"]
    M -->|"帧运行"| DP["local _DoProcessing(DefectRegions, Radius, TolNum, TolArea)"]
    DP --> OUT["输出 Severe_Defects (Defects) + NumFoundDefectAreas + TotalArea"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `5` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`oo`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Evaluate_Defect_Clusters` | `public` | `io:(Image, Defect_Candidates, Processing_Region)` `oo:(Defects)` `ic:(ToolHandle, ROI, Alignment_Data, Inspection_Radius, Tolerated_Number, Tolerated_Area)` `oc:(Number_Of_Defects, Area_Of_Defects)` | 主执行入口 |
| 2 | `Evaluate_Defect_Clusters_DoProcessing` | `local` | `io:(DefectRegions)` `oo:(Severe_Defects)` `ic:(ToolHandle, Inspection_Radius, Tolerated_Number, Tolerated_Area)` `oc:(NumFoundDefectAreas, TotalArea)` | 邻域聚类筛选内核 |
| 3 | `Evaluate_Defect_Clusters_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |
| 4 | `Evaluate_Defect_Clusters_MouseClicked` | `public` | `io:(Image, Defect_Candidates, Processing_Region)` `ic:(ToolHandle, ROI, MouseX/Y, MouseButton, Inspection_Radius, Tolerated_Number, Tolerated_Area, Alignment_Data)` `oc:(Tolerated_Number_Out, Tolerated_Area_Out)` | 点击反推容许阈值 |
| 5 | `Evaluate_Defect_Clusters_MouseMoved` | `public` | 同上；`oo:(NoDefects_Out)` | 悬停预览忽略区域 |

### 3.2 主过程参数与结果矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `mv` | 默认值 / 范围 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） / `Processing_Region`（处理区域） | `image(byte)` / `region(opt)` | `multichannel=false` |
| `io` | `Defect_Candidates`（缺陷候选） | `region` / `mv=true` | 必需（接上游） |
| `ic` | `ROI`（ROI） / `Alignment_Data`（对齐数据） | `roi` / `hom_mat2d` / `mv=true` | 空 / 单位阵 |
| `ic` | `Inspection_Radius`（检查半径） | `extent` / `integer` | `200`，`[5, 1000]` |
| `ic` | `Tolerated_Number`（容许数量） | `integer` / `integer` | `10`，`[1, 100]` |
| `ic` | `Tolerated_Area`（容许面积） | `area` / `integer` | `100`，`[1, 10000]` |
| `oo` | `Defects`（缺陷） | `region` / `mv=true` | 严重缺陷区域 |
| `oc` | `Number_Of_Defects`（缺陷数） | `integer` / `integer` | 计数 |
| `oc` | `Area_Of_Defects`（缺陷区域） | `area` / **`integer`** | 总面积整数（手册写“实数”） |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（最简 `5` 过程 `easyTouch` 交互）

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者
    participant Host as merlic_creator / rte
    participant Tool as Evaluate_Defect_Clusters.mvtool

    Host->>Tool: Evaluate_Defect_Clusters_Info()
    Tool-->>Host: Version, Configuration, Training
    User->>Host: 悬停在可容忍的小群集上
    Host->>Tool: _MouseMoved(Image, Defect_Candidates, ...)
    Tool-->>Host: NoDefects_Out (灰显可忽略区)
    User->>Host: 单击群集设定容限
    Host->>Tool: _MouseClicked(...)
    Tool-->>Host: Tolerated_Number_Out, Tolerated_Area_Out
    loop 每帧运行
        Host->>Tool: Evaluate_Defect_Clusters(Image, Defect_Candidates, ..., Radius, TolNum, TolArea)
        Tool-->>Host: Defects, Number_Of_Defects, Area_Of_Defects
    end
```

---

## 4. 特殊机制：为何将“检测”与“群集评估”拆为两工具

工业质检常允许少量分散针孔/微斑（单点合格），但不允许局部密集扎堆。将上游 `Detect_Stain`（像素级斑点检测）与本工具（空间密度过滤）解耦，使同一群集评估节点也能直接消费 `Detect_Scratches.Scratches_Regions`、`Count_*` 或深度学习分割掩膜。

---

## 5. 官方示例工程拆解（`1 / 37`）

`count_defect_clusters.mvapp` 完整链路：`#76 Detect_Stain`（`90` 个暗斑）→ **`#77 Evaluate_Defect_Clusters`**（`Radius=200, TolNum=8, TolArea=1993` → **`24` 个、`5235` px²**）→ `#78–#80` 形态学合并与拆分 → `#81 Evaluate_Regions`（输出最终 **`2` 个群集区域**：`21892` / `27870` px²）。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `DilationCircle` / `ClosingCircle` | C++=`3` / C++=`3` | 邻域聚类扩展（推断） |
| `Union1` / `Connection` | C++=`3` / C++=`9` | 合并与群集切分（推断） |
| `AreaCenter` | C=`24` / C++=`14` | 群集面积与重心汇总（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` / 文件系统真值 | 官方手册 / `quick_info` / `.qm` | 判定 |
| :--- | :--- | :--- | :--- |
| **手册文件名** | `Evaluate_Defect_Clusters.mvtool`（复数）；`quick_info` 亦为复数 | 双语手册为 **`evaluate_defect_cluster.html`**（单数缺 `s`） | **原厂命名不一致** |
| **`Area_Of_Defects` 类型** | `<docu>` `type_list=integer`（实测 `5235`） | 中文手册写“实数”且 `.qm` 译作 `缺陷区域` | 类型/译名易混淆 |
| **`ROI` / `Processing_Region` 空值规则** | 单空取非空侧 | `zh-cn` 手册 `2` 处写 **`“其中一个为空，将处理两者交集的图像部分”`** | **共性模板错译** |
| **示例计数 / 26.10 RN** | `1 / 37` / `0` 处点名 | 手册列 `1` 份 | 一致 |

---

## 7. 排错指南与最佳实践

- **把整幅图的离散点全算作一组**：检查 `Inspection_Radius` 是否过大（接近工件宽度），建议设为缺陷最大允许间距的一半左右再调 `Tolerated_Number` / `Tolerated_Area`。
- **误将 `缺陷区域` 当作图形掩膜连给下游**：输出区域请连 `Defects`（`缺陷`），`Area_Of_Defects`（`缺陷区域`）是标量总面积整数。
