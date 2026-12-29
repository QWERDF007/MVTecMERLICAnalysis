# `Read_Data_Matrix_ECC_200`（读取 Data Matrix ECC 200）逆向分析与技术说明

> **工具源文件**：`Read_Data_Matrix_ECC_200.mvtool`（`59,432` B，SHA-256 `c40aec673b4eca63ed36091075a45c8900fc8bceb74d84e126a327fe28245dea`，`halcon_version="26.05.0.1"`，`10` 个 `public` 过程，全部 `<xb>` 加密未解密）  
> **官方示例命中**：`2 / 37`｜**所属分类**：处理 → 读取｜**总览索引**：[读取族一维码与二维码总览专题解析.md](../读取族一维码与二维码总览专题解析.md) ｜ [QR/Aztec/PDF417 专题](../读取QR与Aztec与PDF417二维码专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约（`10` 过程 / `10` `<xb>`、`27` 主过程端口 `<docu>` 完整，无 `_Save`/`_Load`）与 `tools_zh_CN.qm`（`66` 词条）。
  - REA 归档证据：`evaluate_ecc_200_print_quality.mvapp`（`ev_41ca528feaab237bbb5a901161c76d761e489b166252bb1a150b37eb6852468c`，summary `ev_946bbf8d...`，`5→5`，无 `serialized_item_*`）、`read_lot_number_and_ECC200.mvapp`（`ev_4a924bece3cb80a90041e541e42eeb867bc09648d3774a91df5bc96da067aba3`，summary `ev_73249338...`，`10→10`，含遗留 `serialized_item_0..3`）（详见 [REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)）。
  - 官方双语手册（`read_data_matrix_ecc_200.html`）、`quick_info`（`en-us` / `zh-cn`）与 26.10.0 `release_notes.html`（`0` 处点名）。
  - 实机 Creator UIA / `PrintWindow` 截图（`p5_2_eccpq_s1.png`，`205` 节点，`1.91 毫秒`）。
- **`[机制级推断]`**：`read_lot_number_and_ECC200.mvapp` 中保留的 `serialized_item_0..3` 与缺失的 `Alternating_Pattern_Tolerance` 字段说明其源自较早支持 `_Save`/`_Load` 的 MERLIC 版本迁移而来；现行工具通过 `HDataCode2D` 内存重建句柄。
- **`[未知项]`**：`10` 段 `<xb>` 加密过程体未解密；无随附示例演示 `ISO/IEC 29158`（DPM）模式的全部 `Print_Quality_Features` 标签。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 训练列表、参数联动灰显（`Finder_Pattern_Tolerance='high'` 锁死两项）、质量输出展示 |
| **桥接层** | `hdevenginecpp.dll` | 调用 `10` 个 `public` 过程 |
| **工具契约层** | `Read_Data_Matrix_ECC_200.mvtool` | 封装 L 形寻像边/交替边容差、行列尺寸约束、解码与打印质量评级 |
| **底层算子层** | `halconcpp.dll`（`HDataCode2D`，`69` 导出） | `CreateDataCode2dModel` / `FindDataCode2d` 引擎 |

#### 图 ①：架构图（无 `_Save`/`_Load` 现行架构 vs 遗留归档对照）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"] --> MVT["Read_Data_Matrix_ECC_200.mvtool\n(10 过程 / 10 xb / 无 Save,Load)"]
    MVT --> HDC["halconcpp.dll (HDataCode2D: 69 符号)"]
    HDC --> OUT["Decoded_Data + Extracted_Contour\n+ Print_Quality_Values/Features"]
    LEG["遗留工程: read_lot_number_and_ECC200\n(保留旧 serialized_item_0..3 HTUP)"] -.-> MVT
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在单通道字节图中读取一个或多个 **Data Matrix ECC 200** 二维数据码，并可选输出 **`ISO/IEC 15415`** 或 DPM **`ISO/IEC 29158`** 打印质量评级指标。

### 2.2 MERLIC Creator 实景界面

#### 图 1：`evaluate_ecc_200_print_quality.mvapp` 打印质量评级实景

![Read_Data_Matrix_ECC_200 在 evaluate_ecc_200_print_quality.mvapp 中的 ISO/IEC 15415 评级界面](./images/p5_2_eccpq_s1.png)

- **实测要点**：`预期代码数量=1`、`打印质量=ISO/IEC 15415`；底栏 `已解码的数据=MVTec Soft...`、`打印质量值=[4.0; 4.0; 4.0...`、`打印质量特性=[Overall sym...`、`工具状态=[0; 确定]`；下游双线连至 `Evaluate Over... (评估表达式)`；状态栏实测耗时 **`1.91 毫秒`**（XML 存档 `15.874 ms`）。

### 2.3 L 形寻像边、参数耦合与 `12` 项打印质量指标

- **耦合规则**：当 `Finder_Pattern_Tolerance='high'` 时，`Alternating_Pattern_Tolerance` 与 `Module_Size_Tolerance` 被忽略并置灰。
- **倾斜与矩形 ECC 200**：`Maximum_Slant` 默认 `0.17` rad（上限 `0.5235` rad ≈ `30°`）；`Min/Max_Number_Of_Rows` `<docu>` 下限为 **`8`**（支持 `8×18`/`8×32` 等矩形 ECC 200）。
- **实测 `ISO/IEC 15415` `12` 项指标**（`evaluate_ecc_200_print_quality.mvapp` XML）：`Overall symbol grade` (`2.8`), `Symbol contrast` (`2.8`), `Modulation` (`4`), `Fixed pattern damage` (`4`), `Decode` (`4`), `Axial nonuniformity` (`4`), `Grid nonuniformity` (`4`), `Unused error correction` (`4`), `Print growth x` (`4`), `Print growth y` (`4`), `Contrast uniformity` (`1`), `Aperture` (`0.8`)。

#### 图 ②：原理图（ECC 200 寻像边、模块网格与质量评级）

```mermaid
flowchart LR
    IMG["Image (byte) + ROI / Alignment_Data"] --> FP["L 形寻像边与交替时序边定位\n(Finder / Alternating Tolerance)"]
    FP --> GRID["模块网格拟合\nCols [10..144], Rows [8..144]\nSlant<=0.5235 rad, Gap"]
    GRID --> DEC["Reed-Solomon 纠错解码"]
    DEC --> PQ{"Print_Quality"}
    PQ -- "15415 / 29158" --> SCORE["输出 12 项 Values & Features"]
    PQ -- "none" --> OUT["仅输出 Decoded_Data & Contour"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（解码与交互/训练分支）

```mermaid
flowchart TD
    M{"阶段"} -->|"easyTouch"| MC["_MouseClicked (输出 19 项 *_Out\n含 Quiet_Zone_Available_Out)"]
    M -->|"训练"| TR["_Train (输出 18 项 *_Out\n不含 Quiet_Zone_Available_Out)"]
    M -->|"帧运行"| AL["应用 Alignment_Data 与 ROI"]
    AL --> FD["FindDataCode2d (受 Timeout 限制)"]
    FD --> CNT{"数量 >= Expected_Number_Of_Codes?"}
    CNT -- "否/超时" --> ERR["置 Tool_State 错误/超时码"]
    CNT -- "是" --> PQ["按需计算 ISO/IEC 15415 / 29158"]
    PQ --> OK["输出 Decoded_Data / 轮廓 / 质量元组"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `10` 个过程签名全集（均为 `public`，过程体 `<xb>` 加密）

| 过程名 | `io` | `oo` | `ic` | `oc` |
| :--- | :--- | :--- | :--- | :--- |
| `Read_Data_Matrix_ECC_200` | `Image`, `Processing_Region` | `Extracted_Contour` | `ToolHandle`, `ROI`, `Alignment_Data` + `21` 项参数 | `Decoded_Data`, `Print_Quality_Values`, `Print_Quality_Features` |
| `Read_Data_Matrix_ECC_200_Init` / `Read_Data_Matrix_ECC_200_Finalize` / `Read_Data_Matrix_ECC_200_Info` | — | — | `ToolHandle`（`_Info` 无） | `_Info`: `Version`, `Configuration`, `Training` |
| `Read_Data_Matrix_ECC_200_MouseClicked` | `Image` | — | `ToolHandle`, `MouseCoordinateX/Y`, `MouseButton`, `Expected_Number_Of_Codes` | `19` 项 `*_Out`（含 `Quiet_Zone_Available_Out`） |
| `Read_Data_Matrix_ECC_200_MouseMoved` | `Image` | `Output` | `ToolHandle`, `MouseCoordinateX/Y`, `MouseButton` | — |
| `Read_Data_Matrix_ECC_200_Train` | — | — | `ToolHandle` | `18` 项 `*_Out`（不含 `Quiet_Zone_Available_Out`、`Print_Quality_Out`） |
| `Read_Data_Matrix_ECC_200_Train_UpdateData` / `Read_Data_Matrix_ECC_200_Train_RemoveData` | `Training_Image`（仅 Update） | — | `ToolHandle`, `DataIndex`（Update 另含 `Training_ROI`） | — |
| `Read_Data_Matrix_ECC_200_UpdateParams` | — | — | `ToolHandle`, `UpdatedParameterName` + `19` 参数 | `18` 项 `*_Out`（不含 `Expected_Number_Of_Codes_Out`、`Print_Quality_Out`） |

### 3.2 主过程关键参数全矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 端口名 | Creator 中文名 | 类型 / 语义 | 默认值 / 范围 / 枚举 |
| :--- | :--- | :--- | :--- |
| `ROI` / `Extracted_Contour` | `ROI` / `已提取的轮廓` | `roi` / `xld` | `ROI` 无 `[mv]` |
| `Expected_Number_Of_Codes` / `Timeout` | `预期代码数量` / `超时` | `integer` | `1` `[1, 100]` / `0` `[0, 1000]` ms |
| `Contrast_Tolerance` | `对比度容差` | `string` | `low`，`{low, high, any}` |
| `Finder_Pattern_Tolerance` | `定位图案容差` | `string` | `low`，`{low, high, any}` |
| `Alternating_Pattern_Tolerance` | `交替图案容差` | `string` | `low`，`{low, medium, high}` |
| `Module_Size_Tolerance` | `模块尺寸容差` | `string` | `fixed`，`{fixed, variable, any}` |
| `Minimum_Module_Size` / `Maximum_Module_Size` | `最小/最大模块尺寸` | `integer` | `6` `[1, 100]` / `20` `[2, 100]` |
| `Minimum/Maximum_Gap_Width` | `最小/最大间隔宽度` | `string` | `no` / `small`，`{no, small, big}` |
| `Mirrored_Code` / `Code_Property` | `镜像码` / `码属性` | `string` | `no` `{no, yes, any}` / `dark` `{dark, light, any}` |
| `Maximum_Slant` | `最大倾斜度` | `real` | `0.17`，`[0.0, 0.5235]` rad |
| `Minimum_Number_Of_Columns` / `Maximum_Number_Of_Columns` | `最小/最大列数` | `integer` | `10` / `144`，`[10, 144]` |
| **`Minimum_Number_Of_Rows` / `Maximum_Number_Of_Rows`** | `最小/最大行数` | `integer` | **`8`** / `144`，**`[8, 144]`**（手册值表误写 `10`） |
| `Robust_Against_Small_Modules` / `Conform_To_Standard` | `适用于小尺寸模块` / `符合标准` | `condition` | `0` / `0` |
| `Quiet_Zone_Available` | `可用静止区` | `string` | `'0'`，`{0, 1}` |
| `Print_Quality` | `打印质量` | `string` | `none`，`{none, ISO/IEC 15415, ISO/IEC 29158}` |
| `Print_Quality_Values` / `Features` | `打印质量值` / `打印质量特性` | `real[mv]` / `string[mv]` | `12` 项评级 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无 `_Save`/`_Load` 标准二维读码生命周期）

```mermaid
sequenceDiagram
    participant Host as "merlic_creator / rte"
    participant MVT as "Read_Data_Matrix_ECC_200.mvtool"
    participant HDC as "halconcpp (HDataCode2D)"
    Host->>MVT: "_Info() / _Init(ToolHandle)"
    opt "交互 / 训练"
        Host->>MVT: "_MouseMoved / _MouseClicked (easyTouch)"
        Host->>MVT: "_Train_UpdateData -> _Train"
    end
    Host->>MVT: "_UpdateParams(...)"
    MVT->>HDC: "CreateDataCode2dModel + 写入参数"
    loop "每帧执行"
        Host->>MVT: "主过程(Image, ROI, Alignment_Data, Print_Quality)"
        MVT->>HDC: "FindDataCode2d"
        MVT-->>Host: "Decoded_Data + Contour + 质量指标"
    end
    Host->>MVT: "_Finalize(ToolHandle)"
```

---

## 4. 特殊机制：`serialized_item_0..3` 遗留解码

- `read_lot_number_and_ECC200.mvapp`（`Read_Data_Matrix_ECC_200_2/`）保留的 `4` 份 `HTUP` 为：`0`（`381` B，`17` 个 `set_data_code_2d_param` 键名）、`1`（`331` B，`17` 个结果查询键名）、`2`（`229` B，`17` 个参数值）、`3`（`140` B，`6` 种 2D 码制枚举表，印证与 QR/Aztec/PDF417 共基）。

---

## 5. 官方示例工程拆解（`2 / 37`）

- **`evaluate_ecc_200_print_quality.mvapp`**（`#2`）：`Min/Max Col=20/32`, `Row=20/32`, `Module=5/21`, `Conform=1`, `Print_Quality=ISO/IEC 15415`；无 `serialized_item_*`；XML `15.874 ms`，本机 **`1.91 ms`**。
- **`read_lot_number_and_ECC200.mvapp`**（`#143`）：`Mirrored_Code='any'`, `Max_Gap='no'`, `Conform=1`（缺 `Alternating_Pattern_Tolerance`）；解出 `0310173481310161005`；`12.469 ms`。

---

## 6. 底层算子映射与官方双语手册一致性核对

- **算子核验**：`halconcpp.dll`（`ev_e6de4b7c...`）确认 `HDataCode2D`（`69` 导出），含 `CreateDataCode2dModel`、`FindDataCode2d`。
- **对账表 `[观测事实]`**：

| 核对维度 | 实测结论 |
| :--- | :--- |
| **`zh-cn` 手册自相矛盾** | `最小行数` 正文写默认 **`8`**（与 `.mvtool` `<docu>` 一致），下方值表却误写默认 **`10`（`10 - 144`）** |
| **示例命中 / `tools_zh_CN.qm`** | 手册与 `quick_info` 均正确覆盖 `2/37` 示例；`.qm`（`66` 词条）准确无错字 |
| **26.10 `release_notes.html`** | `0` 处直接提及 |

---

## 7. 排错指南（`Tool_State`）与工程最佳实践

1. **矩形 `8×18`/`8×32` 漏读**：确保 `Minimum_Number_Of_Rows` 保持 `8`（切勿被手册值表误导为 `10`）。
2. **DPM 激光打标点阵码**：建议设 `Minimum_Gap_Width`/`Maximum_Gap_Width` 与 `Print_Quality='ISO/IEC 29158'`。
3. **打开老工程看到 `serialized_item_0..3`**：属历史迁移残留，不影响现行版本无序列化重建。
