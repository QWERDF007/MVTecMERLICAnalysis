# QR、Aztec 与 PDF417 二维码家族对比与选型索引（已拆分为 3 篇独立单工具）

> **说明**：按照第二轮 `A0–A9` 审核重构方案（`1 工具 = 1 .md`），本专题已瘦身为**横向对比与选型总览**，三个零示例（`0 / 37`）二维码工具的完整 8 节契约、4 类 Mermaid 图（含时序图）与 Creator 实机截图已拆分为独立文档：
> - **[Read_QR_Code（读取 QR 码）](./读取QR码/Read_QR_Code.md)**（`54,640` B，`10` 过程，`tools_zh_CN.qm` `118` 条）
> - **[Read_Aztec_Code（读取 Aztec 码）](./读取Aztec码/Read_Aztec_Code.md)**（`47,680` B，`10` 过程，`tools_zh_CN.qm` `52` 条）
> - **[Read_PDF417（读取 PDF417）](./读取PDF417/Read_PDF417.md)**（`51,208` B，`10` 过程，`tools_zh_CN.qm` `50` 条）
>
> **关联总览**：[读取族一维码与二维码总览专题解析.md](./读取族一维码与二维码总览专题解析.md) ｜ [Read_Data_Matrix_ECC_200.md](./读取DataMatrixECC200/Read_Data_Matrix_ECC_200.md)

---

## 1. 三工具全量接口差异矩阵 `[观测事实]`

三者共享一致的 `10` 个 `public` 过程骨架（均无 `_Save`/`_Load`），核心差异如下：

| 对比维度 | `Read_QR_Code` | `Read_Aztec_Code` | `Read_PDF417` |
| :--- | :--- | :--- | :--- |
| **`ROI` / `Extracted_Contour` `[mv]`** | 无 `[mv]` | **有 `[mv]`**（三者唯一） | 无 `[mv]` |
| **子码制选择 (`Code_Type`)** | `QR Code` / `Micro QR Code` | 无 | 无 |
| **对比度参数** | `Contrast_Tolerance`（`low`/`high`/`any`） | `Minimum_Contrast`（`grayval`，默认 `30`） | `Minimum_Contrast`（`integer`，默认 `30`） |
| **定位图案容差** | `Minimum_Number_Of_Position_Patterns`（`2`/`3`） | `Finder_Pattern_Tolerance`（`low`/`high`/`any`） | 无 |
| **间隔宽度容差** | `Min/Max_Gap_Width`（`no`/`small`） | `Min/Max_Gap_Width`（`no`/`small`） | **无** |
| **模块尺寸几何** | `Min/Max_Module_Size`（`6–20` px） | `Min/Max_Module_Size`（`6–20` px） | `Min/Max_Module_Width`（`3–15`）+ **`Aspect_Ratio`（`1` / `4`）** |
| **尺寸 / 版本范围** | `Min/Max_Code_Version`（QR `1–40` / Micro `1–4`） | `Min/Max_Code_Size`（`11–151`，`<docu>` 最小下限 `1`） | `Cols` `1/20`（`1–30`）+ `Rows` `5/45`（`3–90`） |
| **`Quiet_Zone_Available`** | 有（`'0'`/`'1'`） | **无** | 有（`'0'`/`'1'`） |
| **`Deformation_Tolerance`** | **有**（`low`/`curved`，弯曲禁质量评级） | 无 | 无 |
| **`Encoding`（56 项字符集）** | **有**（仅主过程） | 无 | 无 |
| **`Print_Quality`** | `none` / `15415` / `29158` | `none` / `15415` / `29158` | **仅 `none` / `15415`**（无 DPM `29158`） |

---

## 2. 阶段 `A4` 核验的核心缺陷速查 `[观测事实]`

| 工具 | 关键缺陷 / 异常 |
| :--- | :--- |
| **`Read_PDF417`** | **实锤默认值互换 Bug**：主过程 `Min=1, Max=4`，但 `_MouseClicked` / `_Train` / `_UpdateParams` 全部写反为 **`Max_Out='1'`, `Min_Out='4'`**；中文手册正文亦误写最小纵横比默认 `4` |
| **`Read_QR_Code`** | 中文手册 `最低码版本输出` 误写 `"最高符号版本"`；`Encoding` 未进 `_UpdateParams` / `_Train` / `_MouseClicked` |
| **`Read_Aztec_Code`** | `Minimum_Code_Size` `<docu>` `value_min=1` 而 `Maximum_Code_Size` `value_min=11`；无 `Quiet_Zone_Available` |

---

## 3. 选型建议

- **带中文/多语言编码、曲面瓶身或 Micro QR** → [Read_QR_Code](./读取QR码/Read_QR_Code.md)
- **无静止区空间、中心靶心定位与多 ROI 批量场景** → [Read_Aztec_Code](./读取Aztec码/Read_Aztec_Code.md)
- **堆叠行式长条标签（证件/航空/物流）且仅需 `ISO/IEC 15415`** → [Read_PDF417](./读取PDF417/Read_PDF417.md)
- **工业小件 DPM 蚀刻与 `ISO/IEC 29158`** → [Read_Data_Matrix_ECC_200](./读取DataMatrixECC200/Read_Data_Matrix_ECC_200.md)
