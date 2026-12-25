# Read_Data_Matrix_ECC_200（读取 Data Matrix ECC 200）深度解析

> **工具类别**：处理 / 读取（Reading）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Read_Data_Matrix_ECC_200.mvtool`（`59,432` B，`10` 个 `public` 过程，**全部 `10` 个 `<xb>` 加密**，`halcon_version="26.05.0.1"`）  
> **示例覆盖**：**`2 / 37`** 个 `.mvapp` 示例（`evaluate_ecc_200_print_quality.mvapp`、`read_lot_number_and_ECC200.mvapp`）  
> **关联文档**：[读取族一维码与二维码总览专题解析](../读取族一维码与二维码总览专题解析.md)｜ [QR、Aztec 与 PDF417 二维码专题解析](../读取QR与Aztec与PDF417二维码专题解析.md)｜ [Read_Text_And_Numbers](../读取文本和数字/Read_Text_And_Numbers.md)

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Read_Data_Matrix_ECC_200.mvtool`（剥离 `<xb>`） | `10` 个 `public` 过程（**无 `_Save` / `_Load`**，支持 `easyTouch` / `easyTouch+` 与训练模式） |
| **REA 归档清查** | `evaluate_ecc_200_print_quality.mvapp`（summary `ev_946bbf8db465656904058ebcafd24edb13ed3788fb50f8f31432412a6aa0f4cb`，`5→5`）<br>`read_lot_number_and_ECC200.mvapp`（`ev_4a924bece3cb80a90041e541e42eeb867bc09648d3774a91df5bc96da067aba3`，summary `ev_7324933891fea675ce93deab1ef13a0e1797018f5a268a6295010db5016807a4`，`10→10`） | 前者**无** `serialized_item_*`；后者保留 **`serialized_item_0..3`**（`381/331/229/140 B`）明文 `HTUP` 参数表与 6 码制枚举 |
| **实机 UIA / 截图** | `evaluate_ecc_200_print_quality.mvapp` Tool `#2`（`p5_2_eccpq_s1.png` / `p5_2_eccpq_s1_uia.json`） | `205` UIA 节点；`预期代码数量=1`、`打印质量=ISO/IEC 15415`、首帧 **`打印质量值=[4.0; 4.0; 4.0...`**、`已解码的数据=MVTec Software GmbH - Building Vision For Business`、**`1.91 毫秒`**（XML 存档 `15.874 ms`，评分 `2.8`） |
| **官方中文手册与 QM** | `read_data_matrix_ecc_200.html`（`141,734` B）；`tools_zh_CN.qm`（`66` 条） | 支持 `ISO/IEC 15415:2024` 与 DPM 标准 `ISO/IEC 29158:2025` |

---

## 1. 过程全景（`10` 个 `public` 过程） `[观测事实]`

| 过程名 | 参数与职责要点 |
| :--- | :--- |
| `Read_Data_Matrix_ECC_200` | `io:Image, Processing_Region`; `oo:Extracted_Contour`; `ic:ToolHandle, ROI, Alignment_Data` + `20` 个读码参数; `oc:Decoded_Data, Print_Quality_Values[mv], Print_Quality_Features[mv]` |
| `_Train` / `_Train_UpdateData` / `_Train_RemoveData` | 输出 `18` 项训练后 `*_Out`（含 `Alternating_Pattern_Tolerance_Out`，**不含 `Quiet_Zone_Available_Out` / `Print_Quality_Out`**） |
| `_MouseClicked` / `_MouseMoved` | `MouseClicked` 输出 `19` 项 `*_Out`（含 `Quiet_Zone_Available_Out`） |
| `_UpdateParams` | `20` 输入 → `18` 输出（不含 `Expected_Number_Of_Codes_Out`） |
| `_Init` / `_Finalize` / `_Info` | 标准生命周期 |

---

## 2. 核心参数与 `ISO/IEC 15415` 打印质量 `12` 项指标 `[观测事实]`

- **独有参数**：
  - `Finder_Pattern_Tolerance`（`low`/`high`/`any`，默认 `low`）：**设为 `high` 时忽略 `Alternating_Pattern_Tolerance` 与 `Module_Size_Tolerance`**（置灰，强制等距网格）；
  - `Alternating_Pattern_Tolerance`（`low`/`medium`/`high`，默认 `low`）：控制 L 形对边交替明暗模块宽度容差；
  - `Module_Size_Tolerance`（`fixed`/`variable`/`any`，默认 `fixed`）；
  - `Maximum_Slant`（默认 `0.17` rad，范围 `0–0.52` rad）；
  - `Min/Max_Number_Of_Columns`（`10–144`，默认 `10/144`）、`Min/Max_Number_Of_Rows`（契约默认 **`8/144`**；**手册勘误**：正文写 `8`，下方值表写默认 `10`、范围 `10–144`）。
- **其他通用 2D 参数**：`Expected_Number_Of_Codes=1`、`Timeout=0`、`Contrast_Tolerance='low'`、`Mirrored_Code='no'`、`Minimum_Gap_Width='no'`、`Maximum_Gap_Width='small'`、`Minimum/Maximum_Module_Size=6/20`、`Code_Property='dark'`、`Robust_Against_Small_Modules=0`、`Conform_To_Standard=0`、`Quiet_Zone_Available='0'`、`Print_Quality='none'`（`none`/`ISO/IEC 15415`/`ISO/IEC 29158`）。
- **实测 `ISO/IEC 15415` `12` 项评级指标（`evaluate_ecc_200_print_quality.mvapp` XML）**：

| # | `Print_Quality_Features` | XML 实测值（存档帧） |
| :-: | :--- | :---: |
| 1 | `Overall symbol grade` | `2.8` |
| 2 | `Symbol contrast` | `2.8` |
| 3 | `Modulation` | `4` |
| 4 | `Fixed pattern damage` | `4` |
| 5 | `Decode` | `4` |
| 6 | `Axial nonuniformity` | `4` |
| 7 | `Grid nonuniformity` | `4` |
| 8 | `Unused error correction` | `4` |
| 9 | `Print growth x` | `4` |
| 10 | `Print growth y` | `4` |
| 11 | `Contrast uniformity` | `1` |
| 12 | `Aperture` | `0.8` |

---

## 3. 两份示例对照与 `serialized_item_0..3` 遗留机制 `[观测事实]`

| 示例工程（Tool ID） | 关键配置 | `Decoded_Data` | `Print_Quality` | `serialized_item_*` | 耗时（XML / 实机） |
| :--- | :--- | :--- | :---: | :---: | :---: |
| `evaluate_ecc_200_print_quality.mvapp` (`#2`) | `Min/Max Col=20/32`, `Min/Max Row=20/32`, `Module=5/21`, `Conform=1`, `Max_Slant=0.2403` | `MVTec Software GmbH - Building Vision For Business` | `ISO/IEC 15415`（下游连 `#3` `Evaluate_Expression`） | **无** | `15.874 ms` / **`1.91 ms`** |
| `read_lot_number_and_ECC200.mvapp` (`#143`) | `Mirrored_Code='any'`, `Max_Gap='no'`, `Conform=1`, **缺 `Alternating_Pattern_Tolerance`** | `0310173481310161005` | 未配置（默认 `none`） | **`0..3`（`381/331/229/140 B`）** | `12.469 ms` / — |

- **`serialized_item_0..3` 解码证据**：`0` 存 `17` 个 `set_data_code_2d_param` 键名，`1` 存 `17` 个结果查询键名，`2` 存参数值（如 `dark_on_light` / `fixed` / `any`），`3` 存 `6` 种 2D 码制表（详见 [总览专题第 2 节](../读取族一维码与二维码总览专题解析.md)）。
- **推断 `[机制级推断]`**：`read_lot_number_and_ECC200.mvapp` 中保留的 `serialized_item_0..3` 及缺失的 `Alternating_Pattern_Tolerance` 字段说明其源于较早版本的 MERLIC 工具实现，被 26.03 打开重存时未清除旧 `<SerializedDataTuple>`；新建或现行版本示例（如 `evaluate_ecc_200_print_quality.mvapp`）不再写入 `serialized_item_*`。

---

## 4. `[未知项]`

1. `ISO/IEC 29158`（DPM）模式在无随附示例下的完整 `Print_Quality_Features` 标签列表与评分范围；
2. `<xb>` 加密体未解密，`Conform_To_Standard=1` 触发拒绝时的精确内部异常码与 `Alternating_Pattern_Tolerance='high'` 的实际耗时放大倍率未实测。
