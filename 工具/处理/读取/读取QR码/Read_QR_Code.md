# `Read_QR_Code`（读取 QR 码）逆向分析与技术说明

> **工具源文件**：`Read_QR_Code.mvtool`（`54,640` B，SHA-256 `4a518d59b16e0efefb9a943ab8c73dd165c86cd22efabee27945972bdb078f5d`，`halcon_version="26.05.0.1"`，`10` 个 `public` 过程，全部 `<xb>` 加密未解密）  
> **官方示例命中**：`0 / 37`（已在 Creator 临时工程只读实拍默认/未检出态）｜**所属分类**：处理 → 读取｜**总览索引**：[读取QR与Aztec与PDF417二维码专题解析.md](../读取QR与Aztec与PDF417二维码专题解析.md) ｜ [读取族一维码与二维码总览专题解析.md](../读取族一维码与二维码总览专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约（`10` 过程 / `10` `<xb>`、`25` 主过程端口 `<docu>` 完整，无 `_Save`/`_Load`）与 `tools_zh_CN.qm`（`118` 词条，含 `56` 项 `Encoding`）。
  - 交叉参照 `read_lot_number_and_ECC200.mvapp`（`ev_4a924bec...`）`serialized_item_3`（`140` B `HTUP`）证实 `QR Code` / `Micro QR Code` 与 `Data Matrix ECC 200` / `Aztec Code` / `PDF417` 共享底层码制表。
  - 实机 Creator 只读补拍（基于 `evaluate_ecc_200_print_quality.mvapp` 丢弃退出，不保存）：`a4_qr_default.png`（`251` UIA 节点，`Tool_State=[3; 无法找到所需数...`，`8.23 毫秒`）。
  - 官方双语手册（`read_qr_code.html`）、`quick_info`（`en-us`/`zh-cn`）与 26.10.0 `release_notes.html`（`0` 处点名）。
- **`[机制级推断]`**：内部基于 `halconcpp.dll::HDataCode2D`（`CreateDataCode2dModel` / `FindDataCode2d`）实现标准 QR / Micro QR 解码及质量评级。
- **`[未知项]`**：`10` 段 `<xb>` 加密过程体未解密；无随附 QR/Micro QR 实码示例，故未实测解码成功态、`curved` 变形容差或 `Print_Quality_Features` 标签差异。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 训练列表、`easyTouch` 交互、`Micro QR`/`curved` 联动灰显与 `56` 项编码下拉 |
| **桥接层** | `hdevenginecpp.dll` | 调用 `10` 个 `public` 过程 |
| **工具契约层** | `Read_QR_Code.mvtool`（`10` 过程） | 封装 `QR Code`/`Micro QR Code` 双模式、位置图案数、版本号、弯曲容差、编码转码与质量评级 |
| **底层算子层** | `halconcpp.dll`（`HDataCode2D`，`69` 导出） | `CreateDataCode2dModel` / `FindDataCode2d` |

#### 图 ①：架构图（无 `_Save`/`_Load` 现行 `HDataCode2D` 分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"] --> MVT["Read_QR_Code.mvtool\n(10 过程 / 10 xb)"]
    MVT --> HDC["halconcpp.dll (HDataCode2D: 69 符号)"]
    HDC --> ENC["56 项 Encoding 字符集解码"]
    ENC --> OUT["Decoded_Data + Extracted_Contour\n+ Print_Quality_Values/Features"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在单通道字节图中读取 **QR Code**（V1–V40）或 **Micro QR Code**（M1–M4），支持 `56` 种字符编码、`curved` 弯曲变形容差与 `ISO/IEC 15415` / `29158` 打印质量评级。

### 2.2 MERLIC Creator 实景界面（`0/37` 补拍）

#### 图 1：Creator 只读插入 `Read_QR_Code` 默认与未检出态（`Tool_State=3`）

![Read_QR_Code 在 Creator 中的默认面板与 Tool_State 3 未检出态](./images/a4_qr_default.png)

- **实测要点**：直接接在 `evaluate_ecc_200_print_quality.mvapp` 的 `从文件获取图像` 下游（输入为 Data Matrix 码图而非 QR 码），顶部显示默认 `码型=QR 码`、`预期代码数量=1`；底栏 `已解码的数据` 为空、**`工具状态=[3; 无法找到所需数...`**（红色 `×` 错误徽标）、`预期代码数量输出=1`；状态栏耗时 **`8.23 毫秒`**。

### 2.3 版本→模块公式与参数耦合互斥

- **模块尺寸公式（手册明文）**：标准 `QR Code` 为 `4 × 版本 + 17`（V1=`21×21`、V40=`177×177`，Model 1 上限 V14=`73×73`）；`Micro QR Code` 为 `2 × 版本 + 9`（M1=`11×11`、M4=`17×17`）。
- **耦合互斥**：选 `Micro QR Code` 时 `Minimum_Number_Of_Position_Patterns` 与 `Deformation_Tolerance='curved'` 不可用；选 **`curved`** 时 **`Print_Quality` 被禁用**。
- **`Min/Max_Code_Version` 生效条件**：仅当 `Conform_To_Standard=1` 时生效。

#### 图 ②：原理图（QR / Micro QR 寻像角、版本与变形约束）

```mermaid
flowchart LR
    IMG["Image + ROI / Alignment_Data"] --> TYP{"Code_Type"}
    TYP -- "QR Code" --> FP3["位置探测图形 (>=2 或 3)\nVersion 1..40 (21..177 模块)"]
    TYP -- "Micro QR Code" --> FP1["单角探测图形\nVersion 1..4 (11..17 模块)"]
    FP3 --> DEF{"Deformation_Tolerance"}
    DEF -- "low" --> PQ["支持 15415 / 29158 评级"]
    DEF -- "curved" --> NOPQ["曲面展开, 禁用 Print_Quality"]
    FP1 --> ENC["Encoding (56 项, 默认 UTF-8)"]
    PQ --> ENC
    NOPQ --> ENC
```

### 2.4 算法流程推演

#### 图 ③：流程图（`easyTouch`/训练/帧解码分支）

```mermaid
flowchart TD
    M{"阶段"} -->|"easyTouch"| MC["_MouseClicked (15 项 *_Out\n不含 Encoding_Out / Print_Quality_Out)"]
    M -->|"训练"| TR["_Train (15 项 *_Out)"]
    M -->|"帧运行"| AL["应用 Alignment_Data 与 ROI"]
    AL --> FD["FindDataCode2d (受 Timeout 限制)"]
    FD --> OK{"数量 >= Expected?"}
    OK -- "否/超时" --> E3["置 Tool_State=3 或超时"]
    OK -- "是" --> DEC["按 Encoding 转码并可选质量评级"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `10` 个过程签名全集（均为 `public`，过程体 `<xb>` 加密）

| 过程名 | 核心参数说明 |
| :--- | :--- |
| `Read_QR_Code` | `io:Image, Processing_Region`; `oo:Extracted_Contour`; `ic:ToolHandle, ROI, Alignment_Data` + `19` 参数; `oc:Decoded_Data, Print_Quality_Values, Print_Quality_Features` |
| `Read_QR_Code_Init` / `Read_QR_Code_Finalize` / `Read_QR_Code_Info` | 标准生命周期（`ic:ToolHandle`，`_Info` 无入参 → `oc:Version, Configuration, Training`） |
| `Read_QR_Code_MouseClicked` / `Read_QR_Code_MouseMoved` | `MouseClicked` 输出 `15` 项 `*_Out`（无 `Encoding_Out` / `Print_Quality_Out`）；`MouseMoved` 输出 `Output` |
| `Read_QR_Code_Train` / `Read_QR_Code_Train_UpdateData` / `Read_QR_Code_Train_RemoveData` | `_Train` 输出同 `MouseClicked` `15` 项 `*_Out` |
| `Read_QR_Code_UpdateParams` | `19` 输入（含 `Code_Type` / `Print_Quality`）→ `15` 项 `*_Out`（不含 `Encoding` / `Code_Type_Out` / `Expected_Out`） |

### 3.2 主过程关键参数全矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 端口名 | Creator 中文名 | 类型 / 默认 / 范围 / 枚举 |
| :--- | :--- | :--- |
| `Code_Type` | `码型` | `QR Code`（默认）/ `Micro QR Code` |
| `Expected_Number_Of_Codes` / `Timeout` | `预期代码数量` / `超时` | `1` `[1, 100]` / `0` `[0, 1000]` ms |
| `Contrast_Tolerance` | `对比度容差` | `low`，`{low, high, any}` |
| `Mirrored_Code` / `Code_Property` | `镜像码` / `码属性` | `no` `{no, yes, any}` / `dark` `{dark, light, any}` |
| `Minimum_Gap_Width` / `Maximum_Gap_Width` | `最小/最大间隔宽度` | `string`：`no` / `small`，`{no, small, big}` |
| `Minimum_Module_Size` / `Maximum_Module_Size` | `最小/最大模块尺寸` | `integer`：`6` `[1, 100]` / `20` `[2, 100]` |
| `Minimum_Number_Of_Position_Patterns` | `最小位置图案数量` | `2`，`{2, 3}` |
| `Minimum_Code_Version` / `Maximum_Code_Version` | `最低/最高码版本` | `integer`：`1` / `40`，`[1, 40]`（Micro QR `1..4`） |
| `Deformation_Tolerance` | `变形容差` | `low`，`{low, curved}` |
| `Quiet_Zone_Available` | `可用静止区` | `'0'`，`{0, 1}` |
| `Encoding` | `编码` | `default`（`56` 项字符集，仅主过程读取） |
| `Robust_Against_Small_Modules` / `Conform_To_Standard` | `适用于小尺寸模块` / `符合标准` | `condition`，`0` / `0` |
| `Print_Quality` | `打印质量` | `none`，`{none, ISO/IEC 15415, ISO/IEC 29158}` |

<details>
<summary>展开 <code>Encoding</code> 全部 <code>57</code> 项枚举值（对齐 <code>.mvtool &lt;docu&gt;</code>，含 <code>default</code>）</summary>

`default` | `native` | `Big5` | `Big5-HKSCS` | `CP949` | `EUC-JP` | `EUC-KR` | `GB18030` | `HP-ROMAN8` | `IBM 850` | `IBM 866` | `IBM 874` | `ISO 2022-JP` | `ISO 8859-1` | `ISO 8859-2` | `ISO 8859-3` | `ISO 8859-4` | `ISO 8859-5` | `ISO 8859-6` | `ISO 8859-7` | `ISO 8859-8` | `ISO 8859-9` | `ISO 8859-10` | `ISO 8859-13` | `ISO 8859-14` | `ISO 8859-15` | `Iscii-Bng` | `Iscii-Dev` | `Iscii-Gjr` | `Iscii-Knd` | `Iscii-Mlm` | `Iscii-Ori` | `Iscii-Pnj` | `Iscii-Tlg` | `Iscii-Tml` | `KOI8-R` | `KOI8-U` | `Macintosh` | `Shift-JIS` | `TIS-620` | `TSCII` | `UTF-8` | `UTF-16` | `UTF-16BE` | `UTF-16LE` | `UTF-32` | `UTF-32BE` | `UTF-32LE` | `Windows-1250` | `Windows-1251` | `Windows-1252` | `Windows-1253` | `Windows-1254` | `Windows-1255` | `Windows-1256` | `Windows-1257` | `Windows-1258`

</details>

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无 `_Save`/`_Load` 生命周期）

```mermaid
sequenceDiagram
    participant Host as "merlic_creator / rte"
    participant MVT as "Read_QR_Code.mvtool"
    participant HDC as "halconcpp (HDataCode2D)"
    Host->>MVT: "_Info() / _Init(ToolHandle)"
    opt "交互 / 训练"
        Host->>MVT: "_MouseMoved / _MouseClicked / _Train"
    end
    Host->>MVT: "_UpdateParams(不含 Encoding)"
    MVT->>HDC: "CreateDataCode2dModel"
    loop "每帧解码"
        Host->>MVT: "Read_QR_Code(Image, ..., Encoding, Print_Quality)"
        MVT->>HDC: "FindDataCode2d"
        MVT-->>Host: "Decoded_Data / Contour / 质量指标"
    end
    Host->>MVT: "_Finalize(ToolHandle)"
```

---

## 4. 特殊机制：`56` 项 `Encoding` 与 `tools_zh_CN.qm` `118` 词条

- `Encoding` 枚举覆盖 `default`/`native`、`UTF-8/16/32`、`GB18030`、`Big5`/`Big5-HKSCS`、`Shift-JIS`/`EUC-JP`/`ISO 2022-JP`、`EUC-KR`/`CP949`、`ISO 8859-1..15`、`Windows-1250..1258`、`IBM 850/866/874`、`KOI8-R/U`、`TIS-620`、`TSCII`、`Iscii-*`、`HP-ROMAN8`、`Macintosh`（与 `Read_Text_And_Numbers` 完全同表）。

---

## 5. `0/37` 内存态实测案例

- 基于 `evaluate_ecc_200_print_quality.mvapp` 只读插入 `Read_QR_Code`（图 1）：因输入为 Data Matrix 码而非 QR 码，默认 `Expected_Number_Of_Codes=1` 下返回 `Tool_State=3`、红 `×` 告警与耗时 `8.23 ms`（退出时丢弃未保存）。

---

## 6. 底层算子映射与官方双语手册一致性核对

- **算子核验**：`halconcpp.dll`（`ev_e6de4b7c...`）确认 `HDataCode2D`（`69` 导出）。
- **对账表 `[观测事实]`**：

| 核对维度 | 实测结论 |
| :--- | :--- |
| **`zh-cn` 手册复制笔误** | `read_qr_code.html` 在 `最低码版本输出` 条目下误写 **`"它定义了最高符号版本"`** |
| **`Encoding` 联动范围** | 仅主过程接收 `Encoding`，未进入 `_UpdateParams` / `_Train` / `_MouseClicked` |
| **示例命中 / 26.10 RN** | 双语手册与 `quick_info` 均正确标注无示例；26.10 RN `0` 处点名 |

---

## 7. 排错指南（`Tool_State`）与工程最佳实践

1. **出现 `Tool_State=3`**：检查 `Code_Type`（常规 QR vs Micro QR）、`Quiet_Zone_Available` 或将 `Expected_Number_Of_Codes` 核实匹配实际数量。
2. **中文二维码乱码**：将 `Encoding` 切换为实际编码（如 `GB18030` 或 `UTF-8`）；注意 `curved` 曲面模式下无法同时输出 `Print_Quality`。
