# Evaluate_Defect_Clusters（评估缺陷群集）深度解析

> **工具类别**：处理 / 缺陷检测（Defect Detection）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Evaluate_Defect_Clusters.mvtool`（`23,198` B，`5` 个过程，**全部 `5` 个 `<xb>` 加密**）  
> **示例覆盖**：**`1 / 37`** 个 `.mvapp` 示例（`count_defect_clusters.mvapp`，Tool `#77`）  
> **手册命名勘误 `[观测事实]`**：官方中文手册文件名为**单数** `Processing\Defect_detection\evaluate_defect_cluster.html`（无尾字母 `s`），与 `.mvtool` 名不一致。  
> **链路伙伴**：[Detect_Stain](../检测色斑/Detect_Stain.md) → 本工具 → [Evaluate_Regions](../../../评估/评估区域/Evaluate_Regions.md)

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Evaluate_Defect_Clusters.mvtool`（剥离 `<xb>`） | `5` 个过程（`4` public + `1` local；无 `_Init`、无 `_UpdateParams`；支持单选 `easyTouch`） |
| **REA 归档清查** | `count_defect_clusters.mvapp`（`ev_c23df612...`，摘要 `ev_02329781...`，`5→5`） | 本工具**无专属子目录**与 `serialized_item_*` |
| **实机 UIA / 截图** | `count_defect_clusters.mvapp`（`p4_1_cdc2_s1.png` / `p4_1_cdc2_s1_uia.json`） | `197` UIA 节点；实测 `检查半径=200`、`容许数量=8`、`容许面积=1993`、`缺陷数=24`、`缺陷区域=5235`、`工具状态=[0; 确定]`、`评估缺陷群集: 8.24 毫秒`（XML 存档 `11.79 ms`） |

---

## 1. 过程全景（`5` 个过程） `[观测事实]`

| 过程名 | 访问级别 | 参数签名（`io`/`oo`/`ic`/`oc`） | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Evaluate_Defect_Clusters` | public | `io:Image, Defect_Candidates, Processing_Region`; `oo:Defects`; `ic:ToolHandle, ROI, Alignment_Data, Inspection_Radius, Tolerated_Number, Tolerated_Area`; `oc:Number_Of_Defects, Area_Of_Defects` | 主执行过程：筛选超出密度/面积容限的缺陷群集 |
| `Evaluate_Defect_Clusters_DoProcessing` | `local` | `io:DefectRegions`; `oo:Severe_Defects`; `ic:ToolHandle, Inspection_Radius, Tolerated_Number, Tolerated_Area`; `oc:NumFoundDefectAreas, TotalArea` | 按半径邻域计算严重缺陷簇 |
| `Evaluate_Defect_Clusters_Info` | public | `oc:Version, Configuration, Training` | 返回元信息 |
| `Evaluate_Defect_Clusters_MouseClicked` | public | `io:Image, Defect_Candidates, Processing_Region`; `ic:ROI, MouseCoordinateX/Y, MouseButton, Inspection_Radius, Tolerated_Number, Tolerated_Area, Alignment_Data`; `oc:Tolerated_Number_Out, Tolerated_Area_Out` | 点击目标群集反推容许阈值 |
| `Evaluate_Defect_Clusters_MouseMoved` | public | 同上；`oo:NoDefects_Out` | 悬停预览低于阈值将被排除的区域 |

---

## 2. 参数与结果契约 `[观测事实]`

- **输入参数**：
  - 基本：`Image`、`Defect_Candidates`（必需，连自上游区域工具如 `Detect_Stain`）、`Inspection_Radius`（默认 `200` px）、`Tolerated_Number`（默认 `10`）、`Tolerated_Area`（默认 `100` px²）。
  - 其他：`ROI`（`[mv]`）、`Processing_Region`、`Alignment_Data`。
- **输出结果**：`Defects`（`region[mv]`，超标群集中的缺陷区域，红高亮）、`Number_Of_Defects`（`integer`）、`Area_Of_Defects`（`area`，手册标“实数”，实测 XML 示 `5235`）、`Tool_State`、`Processing_Time`。

---

## 3. 示例实测链路（`count_defect_clusters.mvapp`） `[观测事实]`

`#76 Detect_Stain`（`90` 个暗色斑点）→ `#77 Evaluate_Defect_Clusters`（`Inspection_Radius=200`, `Tolerated_Number=8`, `Tolerated_Area=1993`）→ 筛选出左右两簇密集缺陷 **`24` 个、`5235` px²** → `#78`–`#80` 形态学合并与拆分（`Unite` / `Close` / `Separate`）→ `#81 Evaluate_Regions`（按 `area` 检出最终 **`2` 个群集区域**，`21892` 与 `27870` px²）。

---

## 4. `[机制级推断]` 与 `[未知项]`

- `[机制级推断]` 邻域群集密度判定可能通过圆盘膨胀（`dilation_circle` / `union1` / `connection`）或中心点距离聚类（`select_gray` / 邻域计数），然后保留数量 `> Tolerated_Number` 或总面积 `> Tolerated_Area` 的群集。
- `[未知项]` “超出 `Tolerated_Number` **或** `Tolerated_Area`”是逻辑 `OR` 还是 `AND`、以及点击 `easyTouch` 时 `Tolerated_Number_Out` 减 1 边界处理均在 `<xb>` 加密体内，未静态验证。
