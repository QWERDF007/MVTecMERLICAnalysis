# ROI 创建与转换专题解析（`T7-E`：6 工具 / 22 过程）

> **类别**：预处理 → ROI｜**覆盖工具**：`Convert_ROI_to_Region`、`Create_Circle`、`Create_Paraxial_Rectangle`、`Create_Point`、`Create_Rectangle`、`Create_Segment`（合计 `22` 过程 / `22` `<xb>`，`halcon=26.05.0.1`）  
> **示例命中**：全部 **`0 / 37`**（无随附 `.mvapp` 示例与实机截图）｜**互补工具**：[Convert_Region_to_ROI.md](../将区域转换为ROI/Convert_Region_to_ROI.md)（基线已完成）

---

## 1. 六工具契约矩阵 `[观测事实]`

| 工具名（`.mvtool` 大小 / 过程 / QM） | 关键输入 `ic`（含默认值） | 核心输出 `oo` / `oc` | `_Init` / `_UpdateParams` |
| :--- | :--- | :--- | :---: |
| **`Convert_ROI_to_Region`**（`5,503` B / `2p` / `8`） | `io`: `Image(byte)`；`ROI:roi(integer\|real\|string)`、`Method:string='united_region'{united_region,individual_regions}` | `oo`: `Extracted_Region:region[mv]` | 无 |
| **`Create_Point`**（`13,316` B / `4p` / `7`） | `io`: `Image(byte)`；`ROI:roi[mv]`、`X:coordinates.x='200'`、`Y:coordinates.y='200'` | `oc`: `Point:roi[mv]` | 有（`ROI_Out`/`X_Out`/`Y_Out` 双向回写） |
| **`Create_Circle`**（`14,171` B / `4p` / `8`） | `io`: `Image(byte)`；`ROI:roi[mv]`、`X='200'`、`Y='200'`、`Radius:extent='100'` | `oc`: `Circle:roi[mv]` | 有（全参 `*_Out` 双向回写） |
| **`Create_Segment`**（`15,945` B / `4p` / `9`） | `io`: `Image(byte)`；`ROI:roi[mv]`、`X_Start='200'`、`Y_Start='100'`、`X_End='400'`、`Y_End='300'` | `oc`: `Segment:roi[mv]` | 有（全参 `*_Out` 双向回写） |
| **`Create_Paraxial_Rectangle`**（`15,485` B / `4p` / `9`） | `io`: `Image(byte)`；`ROI:roi[mv]`、`X_Center:coordinates.x[mv]='200'`、`Y_Center:coordinates.y[mv]='200'`、`Width:extent.x[mv]='60'`、`Height:extent.y[mv]='100'` | `oc`: `Rectangle:roi[mv]` | 有（全参 `*_Out` 双向回写） |
| **`Create_Rectangle`**（`17,653` B / `4p` / `10`） | `io`: `Image(byte)`；`ROI:roi[mv]`、`X_Center='200'`、`Y_Center='200'`、`Major_Length:extent='100'`、`Minor_Length:extent='60'`、`Orientation:angle='0'` | `oc`: `Rectangle:roi[mv]` | 有（全参 `*_Out` 双向回写） |

---

## 2. 双向同步与契约细节 `[观测事实]`

- **5 个 `Create_*` 工具统一 4 过程骨架**：`<Tool>` / `<Tool>_Info` / `<Tool>_Init`（返回 `ROI_Out`）/ `<Tool>_UpdateParams`（按 `UpdatedParameterName` 双向同步拖拽式 `ROI` 与数值坐标参数，实现图上拖框与右侧数字输入联动）。
- **`Create_Paraxial_Rectangle` 多值特征**：仅该工具把 `X_Center`/`Y_Center`/`Width`/`Height` 标记为 `[mv]` 多值（支持一次生成多个轴平行矩形 ROI），且 `X_Center`/`Y_Center`/`Width` 类型声明为 `(real)`，其余 4 个 `Create_*` 几何坐标均声明为 `(integer|real)`。
- **`Convert_ROI_to_Region`**：支持将单个/复合 ROI 合并为 `united_region` 或拆分为 `individual_regions`；注意其 `ROI` 输入未标记 `[mv]`，而输出 `Extracted_Region` 标记为 `region[mv]`。

---

## 3. 诚实边界

- `[未知项]` 全部 `22` 段过程体均为 `<xb>` 加密；`6` 工具在 `37` 份官方示例中均命中 `0` 次，无实机 UIA 截图。
