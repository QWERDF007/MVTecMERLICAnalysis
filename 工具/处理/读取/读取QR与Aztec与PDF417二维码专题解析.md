# QR、Aztec 与 PDF417 二维码专题解析（`3` 个零示例 `T5` 读码工具）

> **涵盖工具（全部 `<xb>` 加密，`halcon_version="26.05.0.1"`，均 `0 / 37` 官方示例覆盖）**：
> - `Read_QR_Code`（读取 QR 码，`54,640` B，`10` 过程，`tools_zh_CN.qm` **`118`** 条）
> - `Read_Aztec_Code`（读取 Aztec 码，`47,680` B，`10` 过程，`tools_zh_CN.qm` **`52`** 条）
> - `Read_PDF417`（读取 PDF417，`51,208` B，`10` 过程，`tools_zh_CN.qm` **`50`** 条）
>
> **关联文档**：[读取族一维码与二维码总览专题解析](./读取族一维码与二维码总览专题解析.md)｜ [Read_Data_Matrix_ECC_200](./读取DataMatrixECC200/Read_Data_Matrix_ECC_200.md)  
> **实证边界 `[观测事实]`**：随附 `37` 份 `.mvapp` 示例中三者命中率均为 **`0 / 37`**，故本文依据 `.mvtool` 明文 `<interface>`/`<docu>`、`help\manual\zh-cn\*.html` 与 `tools_zh_CN.qm` 撰写，并交叉参照 `read_lot_number_and_ECC200.mvapp` `serialized_item_3` 证实的 `6` 码制共基表（含 `QR Code`、`Micro QR Code`、`Aztec Code`、`PDF417`），无实机界面截图。

---

## 1. 三工具全量接口差异矩阵 `[观测事实]`

三者共享完全一致的 **`10` 个 `public` 过程骨架**（主过程、`_Init`、`_Finalize`、`_Info`、`_Train`、`_Train_UpdateData`、`_Train_RemoveData`、`_MouseClicked`、`_MouseMoved`、`_UpdateParams`；**均无 `_Save`/`_Load`**），差异集中于参数集合、默认值与 `[mv]` 声明：

| 对比维度 | `Read_QR_Code` | `Read_Aztec_Code` | `Read_PDF417` |
| :--- | :--- | :--- | :--- |
| **`ROI` / `Extracted_Contour` `[mv]`** | 无 `[mv]` | **有 `[mv]`**（三者唯一） | 无 `[mv]` |
| **子码制选择 (`Code_Type`)** | `QR Code`（默认）/ `Micro QR Code` | 无 | 无 |
| **对比度参数** | `Contrast_Tolerance`（`low`/`high`/`any`，默认 `low`） | **`Minimum_Contrast`**（`grayval`，默认 `30`，`1–255`） | **`Minimum_Contrast`**（`integer`，默认 `30`，`1–255`） |
| **定位图案容差** | 无此名，改用 **`Minimum_Number_Of_Position_Patterns`**（`2`/`3`，默认 `2`，Micro QR 置灰） | `Finder_Pattern_Tolerance`（`low`/`high`/`any`，默认 `low`） | 无 |
| **间隔宽度容差** | `Min/Max_Gap_Width`（`no`/`small`） | `Min/Max_Gap_Width`（`no`/`small`） | **无** |
| **模块尺寸几何** | `Min/Max_Module_Size`（`6–20` px，`1..100`） | `Min/Max_Module_Size`（`6–20` px，`1..100`） | **`Min/Max_Module_Width`**（`3–15` px）+ **`Min/Max_Module_Aspect_Ratio`**（默认 `1` / `4`，范围 `0.5–20` / `4–20`） |
| **尺寸 / 版本范围** | `Min/Max_Code_Version`（QR `1–40`，Micro QR `1–4`；仅 `Conform_To_Standard=1` 生效） | `Min/Max_Code_Size`（`11–151` 模块） | `Min/Max_Number_Of_Columns`（默认 `1/20`，范围 `1–30`）+ `Min/Max_Number_Of_Rows`（默认 `5/45`，范围 `3–90`/`5–90`） |
| **`Quiet_Zone_Available`** | 有（`'0'`/`'1'`） | **无** | 有（`'0'`/`'1'`） |
| **`Deformation_Tolerance`** | **有**（`low`/`curved`，默认 `low`；`curved` 不可用于 Micro QR 且**禁用 `Print_Quality`**） | 无 | 无 |
| **`Encoding`（字符编码）** | **有（`56` 项枚举，默认 `'default'` = UTF-8）** | 无 | 无 |
| **`Print_Quality` 支持** | `none` / `ISO/IEC 15415` / `ISO/IEC 29158` | `none` / `ISO/IEC 15415` / `ISO/IEC 29158` | **仅 `none` / `ISO/IEC 15415`**（无 DPM `29158`） |

> **共有参数默认值一致**：`Expected_Number_Of_Codes=1`、`Timeout=0`、`Mirrored_Code='no'`（`no`/`yes`/`any`）、`Code_Property='dark'`（`dark`/`light`/`any`）、`Robust_Against_Small_Modules=0`、`Conform_To_Standard=0`。

---

## 2. `Read_QR_Code` 独有字符集与变形限制 `[观测事实]`

- **`56` 项 `Encoding` 枚举**：与 `Read_Text_And_Numbers` 完全相同（除 `default`/`native` 外覆盖 `UTF-8`/`UTF-16*`/`UTF-32*`、`GB18030`/`Big5`/`Big5-HKSCS`/`Shift-JIS`/`EUC-JP`/`EUC-KR`/`CP949`/`ISO 2022-JP`、`ISO 8859-1..15`、`Windows-1250..1258`、`IBM 850/866/874`、`KOI8-R/U`、`TIS-620`、`TSCII`、`Iscii-*`、`HP-ROMAN8`、`Macintosh`），这也是 `Read_QR_Code` 的 `tools_zh_CN.qm` 词条高达 **`118`** 条的直接原因。
- **版本→模块公式（手册明文）**：
  - 标准 `QR Code`：`4 × 版本号 + 17`（V1 = `21×21`，V40 = `177×177`；早期 Model 1 上限 V14 = `73×73`）；
  - `Micro QR Code`：`2 × 版本号 + 9`（M1 = `11×11`，M4 = `17×17`）。
- **耦合互斥**：选 `Micro QR Code` 时 `Minimum_Number_Of_Position_Patterns` 与 `Deformation_Tolerance='curved'` 不可用；选 `Deformation_Tolerance='curved'` 时 **`Print_Quality` 被禁用**。

---

## 3. 核实的契约与手册缺陷 `[观测事实]`

1. **`Read_PDF417` 默认值互换 Bug**：在 `Read_PDF417.mvtool` 主过程声明 `Minimum_Module_Aspect_Ratio='1'`、`Maximum_Module_Aspect_Ratio='4'`；但在 **`_MouseClicked`、`_Train`、`_UpdateParams` 三个过程的输出声明中全部写反**为：
   - `Maximum_Module_Aspect_Ratio_Out:real='1'`
   - `Minimum_Module_Aspect_Ratio_Out:real='4'`
   *(手册 `read_pdf417.html` 同样把 `最小模块纵横比` 正文与默认值表误写为 `4`！)*
2. **`Read_QR_Code` 手册复制笔误**：`read_qr_code.html` 在 `最低码版本输出` 条目下误写 `"它定义了最高符号版本"`。
3. **`Read_QR_Code` `_UpdateParams` 缺 `Encoding`**：`Encoding` 不参与 `_UpdateParams` / `_Train` / `_MouseClicked` 联动（仅主过程读取）；`Read_Aztec_Code` 与 `Read_PDF417` 的 `_UpdateParams` 则均不含 `Print_Quality`。

---

## 4. `[机制级推断]` 与 `[未知项]`

- `[机制级推断]` 结合 `read_lot_number_and_ECC200.mvapp` 的 `serialized_item_3`（同时列出 `QR Code`、`Micro QR Code`、`Aztec Code`、`PDF417`）与 `halconcpp.dll` `HDataCode2D` 类，推断三者在 `<xb>` 内均调用 HALCON `create_data_code_2d_model` / `find_data_code_2d` / `set_data_code_2d_param` 家族。
- `[未知项]` 因 `0/37` 示例且 `<xb>` 加密，三款工具的 `Print_Quality_Features` 实测标签差异（如 Aztec/PDF417 与 Data Matrix 的 12 项异同）、`Read_PDF417` 互换默认值是否被加密体内代码显式覆写、以及 `Read_Aztec_Code` `ROI[mv]` 是否真正支持多区域并发搜索均未实测验证。
