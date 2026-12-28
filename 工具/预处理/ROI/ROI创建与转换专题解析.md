# ROI 创建与转换专题解析（`7` 工具总览与选型索引）

> **阶段 A7b 瘦身说明**：全部 `6` 个原合并工具已拆分为独立金标准单工具文档，连同既有基线 [Convert_Region_to_ROI.md](./将区域转换为ROI/Convert_Region_to_ROI.md) 共 `7` 个预处理 ROI 工具（全部 `0 / 37` 示例，`26.10.0` `release_notes.html` 均受 ROI 类别空参数修复覆盖）。

## 1. 单工具文档索引与横向契约对比 `[观测事实]`

| 工具（独立金标准文档） | 体积 / 过程 / `.qm` | 核心参数与多值特征 | 钩子 |
| :--- | :---: | :--- | :--- |
| [Convert_Region_to_ROI.md](./将区域转换为ROI/Convert_Region_to_ROI.md) | `6,185` B / `2p` / `11` | `Region` → `ROI_Type` (`5` 枚举) → `Extracted_ROI` (`no_calib`) | 无 |
| [Convert_ROI_to_Region.md](./将ROI转换为区域/Convert_ROI_to_Region.md) | `5,503` B / `2p` / `8` | `ROI` (无 `mv`) → `Method` (`united_region`/`individual_regions`) → `Extracted_Region` (`mv=true`) | 无 |
| [Create_Point.md](./创建点/Create_Point.md) | `13,316` B / `4p` / `7` | `X`/`Y` (`0..3000`, 默认 `200`) | `_Init`, `_UpdateParams` |
| [Create_Circle.md](./创建圆/Create_Circle.md) | `14,171` B / `4p` / `8` | `X`/`Y`/`Radius` (`0..3000`, 默认 `200/200/100`) — **`26.10.0` RN 点名例** | `_Init`, `_UpdateParams` |
| [Create_Segment.md](./创建段/Create_Segment.md) | `15,945` B / `4p` / `9` | `X_Start`/`Y_Start`/`X_End`/`Y_End` (`0..10000`) | `_Init`, `_UpdateParams` |
| [Create_Paraxial_Rectangle.md](./创建与坐标轴平行的矩形/Create_Paraxial_Rectangle.md) | `15,485` B / `4p` / `9` | 唯一 `mv=true` 四参数（`X_Center`/`Y_Center`/`Width`=`real`，`Height`=`integer\|real`） | `_Init`, `_UpdateParams` |
| [Create_Rectangle.md](./创建矩形/Create_Rectangle.md) | `17,653` B / `4p` / `10` | 中心 + `Major_Length`/`Minor_Length` + `Orientation` (`-180..180`) | `_Init`, `_UpdateParams` |

## 2. 双向转换与选型
- **Region ↔ ROI**：`Convert_Region_to_ROI` 与 `Convert_ROI_to_Region` 构成互逆桥接（注意从 Region 转回 ROI 后丢失世界标定信息，统一写入 `no_calib`）。
- **程序化/交互式生成标准 ROI**：全部 `5` 个 `Create_*` 工具共享 4 过程双向同步骨架（`_Init` + `_UpdateParams`），既可在画布拖拽也可由表达式/公式参数驱动。
