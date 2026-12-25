# Detect_Stain（检测色斑）深度解析

> **工具类别**：处理 / 缺陷检测（Defect Detection）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Detect_Stain.mvtool`（`31,328` B，`7` 个过程，**全部 `7` 个 `<xb>` 加密**）  
> **示例覆盖**：**`1 / 37`** 个 `.mvapp` 示例（`count_defect_clusters.mvapp`，Tool `#76`）  
> **链路伙伴**：[Evaluate_Defect_Clusters](../评估缺陷群集/Evaluate_Defect_Clusters.md) ｜ [Detect_Scratches](../检测划痕/Detect_Scratches.md) ｜ [Evaluate_Regions](../../../评估/评估区域/Evaluate_Regions.md)

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Detect_Stain.mvtool`（剥离 `<xb>`） | `7` 个过程（`6` public + `1` local；无 `_Init`，含 `_UpdateParams` 与单选 `easyTouch`） |
| **REA 归档清查** | `count_defect_clusters.mvapp`（`ev_c23df612...`，摘要 `ev_02329781...`，`5→5`） | 本工具**无专属子目录**与 `serialized_item_*` |
| **实机 UIA / 截图** | `count_defect_clusters.mvapp`（`p4_1_cdc_s1.png` / `p4_1_cdc_s1_uia.json`） | `188` UIA 节点；实测 `色斑直径=18.0`、`色斑对比度=8.2050017`、`色斑属性=暗`、`数量=90`、`工具状态=[0; 确定]`、`检测色斑: 14.86 毫秒`（XML 存档 `8.563 ms`） |

---

## 1. 过程全景（`7` 个过程） `[观测事实]`

| 过程名 | 访问级别 | 参数签名（`io`/`oo`/`ic`/`oc`） | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Detect_Stain` | public | `io:Image, Processing_Region`; `oo:Stain`; `ic:ToolHandle, ROI, Alignment_Data, Stain_Diameter, Stain_Contrast, Stain_Property, Minimum_Area, Maximum_Area`; `oc:Number` | 主执行过程：输出色斑区域与数量 |
| `Detect_Stain_DoSegmentation` | public | `io:Image`; `oo:Stain`; `ic:ToolHandle, Stain_Diameter, Stain_Contrast, Stain_Property, Minimum_Area, Maximum_Area` | 局部对比度色斑分割（注意未标 `local`） |
| `Detect_Stain_LearnParameters` | `local` | `io:Image`; `ic:ToolHandle, Row, Column, EnforceParameters`; `oc:Stain_Diameter, Stain_Contrast, Stain_Property, Minimum_Area, Maximum_Area, IsOkay` | `easyTouch` 点击学习色斑尺寸、对比度与面积范围 |
| `Detect_Stain_Info` | public | `oc:Version, Configuration, Training` | 返回元信息 |
| `Detect_Stain_MouseClicked` / `MouseMoved` | public | 交互钩子（仅 `easyTouch`，无 `easyTouch+`） | 悬停预览 `TmpStain_Out` 与点击确认参数 |
| `Detect_Stain_UpdateParams` | public | `ic:ToolHandle, Minimum_Area, Maximum_Area, UpdatedParameterName`; `oc:Minimum_Area_Out, Maximum_Area_Out` | 面积上下限轻刷新 |

---

## 2. 参数与结果契约 `[观测事实]`

- **输入参数**：
  - 基本：`Image`（`byte`，彩图仅红通道）、`Stain_Diameter`（默认 `10`）、`Stain_Contrast`（默认 `10`）、`Stain_Property`（默认 `'light'`，`light`/`dark`）。
  - 其他：`ROI`（`[mv]`）、`Processing_Region`、`Alignment_Data`、`Minimum_Area`（默认 `2`）、`Maximum_Area`（默认 `1000`）。
- **输出结果**：`Stain`（`region[mv]`，色斑区域）、`Number`（`integer`）、`Tool_State`、`Processing_Time`。

---

## 3. 示例实测链路（`count_defect_clusters.mvapp` Tool `#76`） `[观测事实]`

- 上游：`75.Image -> 76.Image`。
- 实测：`Stain_Diameter=18.0`、`Stain_Contrast=8.2050017`、`Stain_Property=dark`、`Minimum_Area=28.7`、`Maximum_Area=861` → 检出 **`90`** 处暗色斑点（绿高亮），并直接经 `76.Stain -> 77.Defect_Candidates` 传递至 [Evaluate_Defect_Clusters](../评估缺陷群集/Evaluate_Defect_Clusters.md)。

---

## 4. `[机制级推断]` 与 `[未知项]`

- `[机制级推断]` 结合 `Stain_Diameter`（作为局部滤波窗口尺度）+ `Stain_Contrast`（局部明暗偏移阈值）+ `Stain_Property`（`light`/`dark`）+ `Minimum_Area`/`Maximum_Area`，本工具高度符合动态局部阈值分割（如 `mean_image` + `dyn_threshold` + `connection` + `select_shape('area')`）的经典斑点缺陷检测范式。
- `[未知项]` `<xb>` 加密体内部是否采用高斯/均值背景估计、滤波器尺度系数以及 `EnforceParameters` 参数的具体分支逻辑尚未静态反编译核验。
