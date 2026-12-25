# Read_Text_And_Numbers（读取文本和数字）深度解析

> **工具类别**：处理 / 读取（Reading）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Read_Text_And_Numbers.mvtool`（`64,561` B，`15` 个过程，`7` `public` + **`8` `local`**，**全部 `15` 个 `<xb>` 加密**，`halcon_version="26.05.0.1"`）  
> **示例覆盖**：**`3 / 37`** 个 `.mvapp` 示例（`read_lot_number_and_ECC200.mvapp`、`read_text_in_3d_height_images.mvapp`、`examples\recipes\verify_chip_number.mvapp`）  
> **关联文档**：[OCR 双工具对比与模型格式专题解析](../OCR双工具对比与模型格式专题解析.md)｜ [Read_Text_And_Numbers_With_Deep_Learning](../使用深度学习读取文本和数字/Read_Text_And_Numbers_With_Deep_Learning.md)｜ [Read_Data_Matrix_ECC_200](../读取DataMatrixECC200/Read_Data_Matrix_ECC_200.md)

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Read_Text_And_Numbers.mvtool`（剥离 `<xb>`） | **`15` 个过程**（`T5` 中过程数最多）；**无训练模式**（无 `_Train*`），依赖 `easyTouch` / `easyTouch+` 与预训练 `.omc` / `.occ` 字体 |
| **REA 归档清查** | `read_lot_number_and_ECC200.mvapp`（`ev_4a924bece3cb80a90041e541e42eeb867bc09648d3774a91df5bc96da067aba3`，`10→10`）<br>`read_text_in_3d_height_images.mvapp`（summary `ev_faee106aa82f237d07530173d65b0afe02276419861a81bf79aa4c3587f6a585`，`11→11`）<br>`verify_chip_number.mvapp`（阶段 2 `ev_f2b4e4d1a854207b378c55f4e5bd2b9814b1394d1b54078b1185e10b6750dfa4`，`6→6`） | 本工具**无专属子目录**与 `serialized_item_*`；所有参数均在 `merlic_program.xml` 明文内 |
| **实机 UIA / 截图** | `read_lot_number_and_ECC200.mvapp` Tool `#142`（`p5_3_lot_a_s1.png`，`210` 节点）<br>`read_text_in_3d_height_images.mvapp` Tool `#149`（`p5_4_ocr3d_s3.png`，`211` 节点） | `#142`：`DotPrint.omc` + `Dot_Print=1`，输出 `201406/BBGBL`、`置信度=0.69`、**`68.92 ms`**（XML `30.621 ms`）<br>`#149`：`UniversalDeepLearning.occ` + `Dot_Print=0`，输出 `3/4`、`置信度=1.0`、**`4.45 ms`**（XML `20.685 ms`） |
| **本地模型与手册** | `ocr\` 目录（`3` 个 `HMLPOCRF` `.omc` + `1` 个 `OCRCNN` `.occ`）；`read_text_and_numbers.html`（`117,073` B）；`tools_zh_CN.qm`（`83` 条） | 默认字体已切换为 **`UniversalDeepLearning.occ`**（CNN）；`halconcpp.dll` 导出 `HTextModel`/`HOCRMlp`/`HOCRCnn` |

---

## 1. 过程全景（`15` 个过程：`7` public + `8` local） `[观测事实]`

| 过程名 | 访问级别 | 核心签名与关键线索 | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Read_Text_And_Numbers` | public | `io:Image`; `oo:Extracted_Character_Regions[mv]`; `ic:ToolHandle, ROI[mv], Alignment_Data[mv], Font_Name='UniversalDeepLearning.occ', Dot_Print=0, Character_Width=30, Character_Height=55, Size_Tolerance=120, Character_Property='dark', Text_Structure, Text_Separators, Stroke_Width=12, Failed_Processing='ignore', Encoding='default'`; `oc:Text[mv], Confidence[mv]` | 主执行过程（无 `Processing_Region`） |
| **`_GetHandles` / `_SetHandles` / `_ClearHandles`** | `local` | `GetHandles -> oc:(UseCNN, OCRHandle, TextModel)` | 显式区分 **`UseCNN`**（`.occ`）与传统 MLP（`.omc`）句柄缓存与清理 |
| `_ReadText` | `local` | `io:Image`; `oo:Characters, Lines`; `ic:LineWidth, Char_W/H, SizeRange, Dot_Print, Text_Structure, Text_Separators, Row/ColCenter, Phi, Length1/2, Property`; `oc:Text, Confidences, ErrorCode, ErrorText` | 核心 `find_text` 文本行分割与字符识别包装 |
| `_EstimateTextParams` | `local` | `io:Image`; `oo:Line`; `ic:MouseX/Y, Property, Dot_Print`; `oc:Text, Confidence, ErrorCode, SizeToleranceTmp, StrokeWidthTmp, CharWidthTmp, CharHeightTmp, Character_PropertyTmp` | `easyTouch` 点击自动反推字高/字宽/笔画宽度/容差 |
| `_GetROI` / `_Select_One_Line` / `_Surrounding_Box_Lengths` | `local` | 行几何提取、鼠标点击单行筛选与外接框长宽计算 | ROI 交互几何辅助 |
| `_Init` / `_Finalize` / `_Info` / `_UpdateParams` | public | `_UpdateParams` 返回 `Font_Name_Out`, `Dot_Print_Out`, `Char_W/H_Out`, `Size_Tolerance_Out`, `Stroke_Width_Out` | 生命周期与参数刷新 |
| `_MouseClicked` / `_MouseMoved` | public | `MouseMoved` 返回 `TmpTextRegion_Out`, `TmpROI_Out` | `easyTouch` / `easyTouch+` |

---

## 2. 四种内置字体模型与关键参数规则 `[观测事实]`

| `Font_Name`（`ocr\` 目录） | 大小 / 文件头魔数 | 定位与适用场景 |
| :--- | :---: | :--- |
| **`UniversalDeepLearning.occ`（默认）** | `1,870,218` B / **`OCRCNN`**（`UniversalV1.2Rej.trf`） | 深度学习 CNN 字符分类器（`UseCNN=1`），兼顾常规与点阵，鲁棒性最高 |
| `DotPrint.omc` | `273,109` B / **`HMLPOCRF`** | 传统 MLP，专攻点阵喷码（需配合 `Dot_Print=1`） |
| `Industrial.omc` | `202,347` B / **`HMLPOCRF`** | 传统 MLP，常规工业印刷体 |
| `Universal.omc` | `785,104` B / **`HMLPOCRF`** | 传统 MLP，通用折中（精度低于专用 `.omc`） |

- **自定义字体加载**：手册说明将自训练字体放入安装目录 `ocr\` 下，重新插入工具即可在下拉列表出现。
- **关键参数语义**：
  - `Size_Tolerance`（默认 `120%`，范围 `0–300%`）：设 `300%` 时允许 `[1/4, 4]` 倍字宽高；
  - `Stroke_Width`（默认 `12 px`，范围 `1–30 px`；手册译作「行程宽度」）；
  - `Text_Structure`（仅支持比例字体，如 `"4 2 2"`）+ `Text_Separators`（默认示例 `[/]`）：用于结构化日期/批号并剥离分隔符；
  - `Failed_Processing`（默认 `'ignore'`，枚举 `{ignore, -1, *}`）：控制无法读取时 `Text`/`Confidence` 占位符；
  - `Encoding`（`56` 项枚举，默认 `'default'` = UTF-8，与 `Read_QR_Code` 完全同表）。
- **手册勘误 `[观测事实]`**：`read_text_and_numbers.html` 的「应用程序示例」误将 `read_text_in_3d_height_images.mvapp` 写成单数 `read_text_in_3d_height_image.mvapp`，且**漏列了 `examples\recipes\verify_chip_number.mvapp`**。

---

## 3. `3` 份示例实测横向对照 `[观测事实]`

| 示例工程（Tool ID / 名称） | `Font_Name` / `Dot_Print` | `W / H / Tol / Stroke` | `Property` | 实测 `Text` / `Confidence` | 耗时（XML / 实机） |
| :--- | :---: | :---: | :---: | :--- | :---: |
| `read_lot_number_and_ECC200.mvapp`（`#142`） | `DotPrint.omc` / `1` | `25 / 30 / 120 / 6.5` | `dark` | `201406/BBGBL` / `0.69`（原图 `2014.06/BBGBL` 中 `.` 被剥离） | `30.621 ms` / **`68.92 ms`** |
| `read_text_in_3d_height_images.mvapp`（`#149`） | `UniversalDeepLearning.occ` / `0` | `43 / 46 / 119 / 12.8` | `light` | `3/4` / `1.0`（前置 `Remove_Outlier`+`Scale_Gray_Range`+对齐） | `20.685 ms` / **`4.45 ms`** |
| `verify_chip_number.mvapp`（`#3` `Read Part Number`） | `UniversalDeepLearning.occ` / `0` | `28 / 36 / 112 / 8.2` | `light` | `B21TA9322` / `0.96`（下游 `#4` `Evaluate_Expression` 校验） | `7.974 ms` / — |

---

## 4. `[机制级推断]` 与 `[未知项]`

- `[机制级推断]` 从 `_GetHandles` 输出 `UseCNN, OCRHandle, TextModel` 推断：虽然工具默认加载 `UniversalDeepLearning.occ`（`HOCRCnn`），但**前级文本行与单字符分割仍沿用传统 `HTextModel` (`find_text`)**（基于字宽/字高/笔画宽度与 `Dot_Print`），仅最后的单字符分类阶段在 `UseCNN=1` 时走 `do_ocr_multi_class_cnn`、否则走 `do_ocr_multi_class_mlp`——这也解释了为什么它依然要求至少 2 个字符且受 `Size_Tolerance` 约束。
- `[未知项]` `<xb>` 加密体未解密，因此 `Text_Separators` 为空时默认剥离 `.`（如 `2014.06/BBGBL -> 201406/BBGBL`）的内置分隔符白名单与 `OCRCNN` 在 CPU/GPU 上的线程调度策略未直接观测。
