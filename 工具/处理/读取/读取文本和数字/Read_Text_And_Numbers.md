# `Read_Text_And_Numbers`（读取文本和数字）逆向分析与技术说明

> **工具源文件**：`Read_Text_And_Numbers.mvtool`（`64,561` B，SHA-256 `d52db6443cee28f1f48b04c5298598899cbaf53d31659aad5a29375325b4602a`，`halcon_version="26.05.0.1"`，`15` 个过程 = `7` `public` + `8` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：`3 / 37`｜**所属分类**：处理 → 读取｜**总览索引**：[OCR双工具对比与模型格式专题解析.md](../OCR双工具对比与模型格式专题解析.md) ｜ [Read_Text_And_Numbers_With_Deep_Learning.md](../使用深度学习读取文本和数字/Read_Text_And_Numbers_With_Deep_Learning.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约（`15` 过程 / `15` `<xb>`，`17` 主过程端口 `<docu>` 完整，无训练模式）与 `tools_zh_CN.qm`（`83` 词条）。
  - REA 归档证据：`read_lot_number_and_ECC200.mvapp`（`ev_4a924bece3cb80a90041e541e42eeb867bc09648d3774a91df5bc96da067aba3`）、`read_text_in_3d_height_images.mvapp`（`ev_02b69a4f54d64fe9283ba74cd1b8f08f9c05c7c193959ff987485c21f0874675`）、`verify_chip_number.mvapp`（`ev_f2b4e4d1a854207b378c55f4e5bd2b9814b1394d1b54078b1185e10b6750dfa4`）；均无专属序列化子目录。
  - `ocr\` 下 `4` 份本地模型魔数核验（`3` 份 `HMLPOCRF` `.omc` + `1` 份 `OCRCNN` `.occ`）。
  - 实机 Creator UIA / `PrintWindow` 截图 `2` 张（`p5_3_lot_a_s1.png` `68.92 ms`、`p5_4_ocr3d_s3.png` `4.45 ms`）。
- **`[机制级推断]`**：从 `_GetHandles` 输出 `(UseCNN, OCRHandle, TextModel)` 推断：即便默认使用 `UniversalDeepLearning.occ`（`HOCRCnn`），前级字符分割仍沿用传统 `HTextModel`（`FindText`），仅单字符分类阶段在 `UseCNN=1` 时切入 `DoOcrMultiClassCnn`，否则走 `DoOcrMultiClassMlp`。
- **`[未知项]`**：`15` 段 `<xb>` 加密过程体未解密；`Text_Separators` 为空时默认剥离 `.`（`2014.06/BBGBL -> 201406/BBGBL`）的内置白名单未观测。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | ROI 绘制、`easyTouch` 悬停/点击字参估算、字体下拉枚举（`ocr\`） |
| **桥接层** | `hdevenginecpp.dll` | 调用 `7` 个 `public` 过程（`8` 个 `local` 过程由工具内部调用） |
| **工具契约层** | `Read_Text_And_Numbers.mvtool`（`15` 过程） | 管理 `TextModel` + `OCRHandle` 双句柄、点阵/笔画分割与结构化字符输出 |
| **底层算子层** | `halconcpp.dll`（`HTextModel` / `HOCRMlp` / `HOCRCnn`） | `CreateTextModelReader`/`FindText` 分割 + `DoOcrMultiClass{Cnn,Mlp}` 分类 |

#### 图 ①：架构图（传统 `HTextModel` 分割 + `.occ`/`.omc` 双分类器分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"] --> MVT["Read_Text_And_Numbers.mvtool\n(7 public + 8 local / 15 xb)"]
    OCRDIR["ocr/*.occ & *.omc"] --> MVT
    MVT --> TM["halconcpp.dll (HTextModel: 43 符号)"]
    TM --> SW{"UseCNN?"}
    SW -- "1 (.occ)" --> CNN["HOCRCnn (53 符号 / DoOcrMultiClassCnn)"]
    SW -- "0 (.omc)" --> MLP["HOCRMlp (102 符号 / DoOcrMultiClassMlp)"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在已知 ROI 区域内使用经典 `HTextModel` 分割文本行（要求 ≥2 个字符），再通过预训练 `.occ`（CNN，默认）或 `.omc`（MLP）字体模型读取印刷体/点阵字符与数字。

### 2.2 MERLIC Creator 实景界面

#### 图 1：`read_lot_number_and_ECC200.mvapp`（点阵喷码 `DotPrint.omc`）

![Read_Text_And_Numbers 使用 DotPrint.omc 读取点阵批号 201406/BBGBL 实景](./images/p5_3_lot_a_s1.png)

- **实测要点**：`字体名称=DotPrint.omc`、`点阵打印=1`、`字符宽度=25`、`字符高度=30`、`尺寸容差=120.0`、**`行程宽度=6.5`**；原图 **`2014.06/BBGBL`** 输出 **`文本=201406/BBGBL`**（`.` 被剥离）、`置信度=0.69`、`工具状态=[0; 确定]`；耗时 **`68.92 毫秒`**。

#### 图 2：`read_text_in_3d_height_images.mvapp`（高度图 `UniversalDeepLearning.occ`）

![Read_Text_And_Numbers 使用 UniversalDeepLearning.occ 在 3D 高度图中读取 3/4 实景](./images/p5_4_ocr3d_s3.png)

- **实测要点**：前置 `Scale_Gray_Range_To_8_Bit` 与 `Determine_Alignment_With_Matching`；`点阵打印=0`、`字符宽度=43`、`字符高度=46`、`尺寸容差=119`；输出 `文本=3/4`、`置信度=1.0`、`工具状态=[0; 确定]`；耗时 **`4.45 毫秒`**。

### 2.3 四种内置字体模型与分割约束机理

| `Font_Name`（`ocr\`） | 字节大小 | 魔数 / 标识 | 场景 |
| :--- | ---: | :--- | :--- |
| **`UniversalDeepLearning.occ`（默认）** | `1,870,218` | `OCRCNN`（`UniversalV1.2Rej.trf`） | CNN 通用字体（含拒识类，`UseCNN=1`） |
| `DotPrint.omc` | `273,109` | `HMLPOCRF` | 点阵喷码（配合 `Dot_Print=1`） |
| `Industrial.omc` | `202,347` | `HMLPOCRF` | 工业印刷体 |
| `Universal.omc` | `785,104` | `HMLPOCRF` | 通用传统 MLP |

#### 图 ②：原理图（分割 → 分类 → 分隔符剥离与编码）

```mermaid
flowchart LR
    IMG["Image (byte) + ROI[mv] + Alignment_Data"] --> SEG["FindText 分割\n(Char W/H, Stroke_Width, Dot_Print, Size_Tolerance)"]
    SEG --> CLS{"UseCNN (.occ vs .omc)"}
    CLS --> POST["Text_Structure / Text_Separators\n+ Encoding (56 种字符集)"]
    POST --> OUT["Text[mv] / Confidence[mv]\n/ Extracted_Character_Regions[mv]"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（`easyTouch` 估参、读取与失败占位分支）

```mermaid
flowchart TD
    M{"交互或运行"} -->|"easyTouch"| EST["_EstimateTextParams -> _Select_One_Line\n自动反推字宽/字高/笔画/容差"]
    M -->|"帧运行"| AL["应用 Alignment_Data 变换 ROI[mv]"]
    AL --> RT["_ReadText (HTextModel 分割 + OCR 分类)"]
    RT --> OK{"读取成功?"}
    OK -- "是" --> SEP["应用 Text_Structure / Separators / Encoding"]
    OK -- "否" --> FP["按 Failed_Processing={ignore,-1,*} 填充占位"]
    SEP --> OUT["输出 Text / Confidence / 字符区域"]
    FP --> OUT
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `15` 个过程签名全集（`7` `public` + `8` `local`，全部 `<xb>` 加密）

| 过程名 | 访问 | 核心输入 `io` / `ic` | 核心输出 `oo` / `oc` |
| :--- | :---: | :--- | :--- |
| `Read_Text_And_Numbers` | `public` | `io:Image`; `ic:ToolHandle, ROI, Alignment_Data, Font_Name, Dot_Print, Character_Width, Character_Height, Size_Tolerance, Character_Property, Text_Structure, Text_Separators, Stroke_Width, Failed_Processing, Encoding` | `oo:Extracted_Character_Regions`; `oc:Text, Confidence` |
| `Read_Text_And_Numbers_Init` / `Read_Text_And_Numbers_Finalize` / `Read_Text_And_Numbers_Info` | `public` | `ToolHandle`（`_Info` 无） | `_Info`: `Version`, `Configuration`, `Training` |
| `Read_Text_And_Numbers_UpdateParams` | `public` | `ToolHandle, UpdatedParameterName, Font_Name, Dot_Print, Character_Width/Height, Size_Tolerance, Stroke_Width` | `6` 项 `*_Out` |
| `Read_Text_And_Numbers_MouseClicked` | `public` | `io:Image`; `ic:ToolHandle, MouseX/Y, Button` + `9` 参数 | `8` 项 `*_Out` |
| `Read_Text_And_Numbers_MouseMoved` | `public` | `io:Image`; `ic:ToolHandle, MouseX/Y, Button, Property, Dot_Print, Alignment_Data` | `oo:TmpTextRegion_Out, TmpROI_Out` |
| `Read_Text_And_Numbers_GetHandles` / `Read_Text_And_Numbers_SetHandles` / `Read_Text_And_Numbers_ClearHandles` | `local` | `ToolHandle`（Set 另含 `UseCNN, OCRHandle, TextModel`） | Get: `UseCNN, OCRHandle, TextModel` |
| `Read_Text_And_Numbers_ReadText` | `local` | `io:Image`; `ic` 行几何与字参（`14` 项） | `oo:Characters, Lines`; `oc:Text, Confidences, ErrorCode, ErrorText` |
| `Read_Text_And_Numbers_EstimateTextParams` | `local` | `io:Image`; `ic:ToolHandle, MouseX/Y, Property, Dot_Print` | `oo:Line`; `oc:Text, Confidence, ErrorCode` + `5` 估算参 |
| `Read_Text_And_Numbers_GetROI` / `Read_Text_And_Numbers_Select_One_Line` / `Read_Text_And_Numbers_Surrounding_Box_Lengths` | `local` | ROI/行几何筛选与外接框换算 | 几何参数与 `LineSelected` |

### 3.2 主过程输入参数与输出结果全矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 端口名 | Creator 中文名 | 类型 / 语义 | 默认值 / 范围 / 枚举 |
| :--- | :--- | :--- | :--- |
| `Font_Name` | `字体名称` | `filename.read` (`omc`/`occ`) | `UniversalDeepLearning.occ`（`4` 内置值） |
| `Dot_Print` | `点阵打印` | `condition` | `0`（点阵喷码置 `1`） |
| `Character_Width` / `Height` | `字符宽度` / `字符高度` | `extent.x` / `extent.y` | `30` `[1, 120]` / `55` `[1, 200]` |
| `Size_Tolerance` | `尺寸容差` | `real` | `120`，**`[1.0, 300.0]`**（`<docu>` 下限为 `1.0`） |
| `Stroke_Width` | **`行程宽度`** | `extent` | `12`，`[1.0, 30.0]` |
| `Character_Property` | `字符属性` | `string` | `dark`，`{dark, light}` |
| `Text_Structure` / `Text_Separators` | `文本结构` / `文本分隔符` | `string` | 空 / 默认示例 `/` |
| `Failed_Processing` | `处理失败` | `string` | `ignore`，`{ignore, -1, *}` |
| `Encoding` | `编码` | `string` | `default`（`56` 项枚举，同 `Read_QR_Code`） |
| `Extracted_Character_Regions` | `提取字符区域` | `region[mv]` | 单字符分割区域 |
| `Text` / `Confidence` | `文本` / `置信度` | `any[mv]` | `integer\|real\|string`（容错占位 `-1`/`*`） |

<details>
<summary>展开 <code>Encoding</code> 全部 <code>57</code> 项枚举值（对齐 <code>.mvtool &lt;docu&gt;</code>，含 <code>default</code>）</summary>

`default` | `native` | `Big5` | `Big5-HKSCS` | `CP949` | `EUC-JP` | `EUC-KR` | `GB18030` | `HP-ROMAN8` | `IBM 850` | `IBM 866` | `IBM 874` | `ISO 2022-JP` | `ISO 8859-1` | `ISO 8859-2` | `ISO 8859-3` | `ISO 8859-4` | `ISO 8859-5` | `ISO 8859-6` | `ISO 8859-7` | `ISO 8859-8` | `ISO 8859-9` | `ISO 8859-10` | `ISO 8859-13` | `ISO 8859-14` | `ISO 8859-15` | `Iscii-Bng` | `Iscii-Dev` | `Iscii-Gjr` | `Iscii-Knd` | `Iscii-Mlm` | `Iscii-Ori` | `Iscii-Pnj` | `Iscii-Tlg` | `Iscii-Tml` | `KOI8-R` | `KOI8-U` | `Macintosh` | `Shift-JIS` | `TIS-620` | `TSCII` | `UTF-8` | `UTF-16` | `UTF-16BE` | `UTF-16LE` | `UTF-32` | `UTF-32BE` | `UTF-32LE` | `Windows-1250` | `Windows-1251` | `Windows-1252` | `Windows-1253` | `Windows-1254` | `Windows-1255` | `Windows-1256` | `Windows-1257` | `Windows-1258`

</details>

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无训练模式、双句柄缓存与 `local` 辅助调用）

```mermaid
sequenceDiagram
    participant Host as "merlic_creator / rte"
    participant MVT as "Read_Text_And_Numbers.mvtool"
    participant HC as "halconcpp (HTextModel / OCR)"
    Host->>MVT: "_Info() / _Init(ToolHandle)"
    Host->>MVT: "_UpdateParams(Font_Name, ...)"
    MVT->>HC: "创建 TextModel + 读入 .occ/.omc"
    MVT->>MVT: "_SetHandles(UseCNN, OCRHandle, TextModel)"
    opt "easyTouch 选参"
        Host->>MVT: "_MouseMoved / _MouseClicked"
        MVT->>MVT: "_EstimateTextParams -> _Select_One_Line"
    end
    loop "每帧读取"
        Host->>MVT: "主过程(Image, ROI, Alignment_Data, ...)"
        MVT->>MVT: "_GetHandles -> _ReadText"
        MVT->>HC: "FindText + DoOcrMultiClassCnn/Mlp"
        MVT-->>Host: "Text / Confidence / Extracted_Character_Regions"
    end
    Host->>MVT: "_Finalize -> _ClearHandles"
```

---

## 4. 特殊机制：与 Deep OCR 分工

- 已知位置、固定字体、强调低延迟与分隔符剥离/编码 → 用本工具（3D 高度图实测仅 `4.45 ms`）；
- 位置/方向未知、字体多变或单字符场景 → 用 [Read_Text_And_Numbers_With_Deep_Learning.md](../使用深度学习读取文本和数字/Read_Text_And_Numbers_With_Deep_Learning.md)。

---

## 5. 官方示例工程拆解（`3 / 37`）

| 示例工程（Tool ID） | 字体 / `Dot_Print` | `W/H/Tol/Stroke` / `Prop` | 实测 `Text` / 置信度 | 耗时（XML / 实机） |
| :--- | :---: | :---: | :--- | :---: |
| `read_lot_number_and_ECC200.mvapp`（`#142`） | `DotPrint.omc` / `1` | `25/30/120/6.5` / `dark` | `201406/BBGBL` / `0.69` | `30.621 ms` / **`68.92 ms`** |
| `read_text_in_3d_height_images.mvapp`（`#149`） | `UniversalDeepLearning.occ` / `0` | `43/46/119/12.8` / `light` | `3/4` / `1.0` | `20.685 ms` / **`4.45 ms`** |
| `verify_chip_number.mvapp`（`#3`） | `UniversalDeepLearning.occ` / `0` | `28/36/112/8.2` / `light` | `B21TA9322` / `0.96` | `7.974 ms` / — |

---

## 6. 底层算子映射与官方双语手册一致性核对

- **算子核验**：`halconcpp.dll`（`ev_e6de4b7c...`）确认 `HTextModel`（`43` 符号，`CreateTextModelReader`/`FindText`）、`HOCRMlp`（`102` 符号，`DoOcrMultiClassMlp`）、`HOCRCnn`（`53` 符号，`DoOcrMultiClassCnn`）；`halcon.dll`（`ev_5e4c1251...`）确认 `IPOCRCNNPreProcInputImage`。
- **对账表 `[观测事实]`**：

| 核对维度 | 实测结论 |
| :--- | :--- |
| **双语手册示例错误** | `en-us` 与 `zh-cn` 均误拼 `read_text_in_3d_height_image.mvapp`（单数，与复数并列重复），且**漏列 `examples\recipes\verify_chip_number.mvapp`**（实为 `3/37`） |
| **`tools_zh_CN.qm`（`83` 词条）** | `Stroke_Width` 直译 **`行程宽度`**（行业常称`笔画宽度`） |
| **`Size_Tolerance` 下限** | `<docu>` 明确 `value_min=1.0`（而非 `0`） |
| **26.10 `release_notes.html`** | `0` 处直接提及 |

---

## 7. 排错指南（`Tool_State`）与工程最佳实践

1. **只剩 1 个字符读取失败**：经典 `HTextModel` 分割要求每行 ≥`2` 个字符，单字符场景请改用 Deep OCR。
2. **点阵喷码断开或误分割**：切换 `DotPrint.omc` 并同步将 `Dot_Print=1`，调小 `Stroke_Width`（参考批号示例 `6.5`）。
3. **日期里 `.` 消失**：`read_lot_number_and_ECC200` 中 `2014.06/BBGBL` 输出为 `201406/BBGBL`，下游正则/比较需注意该剥离行为。
