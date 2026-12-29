# `Read_PDF417`（读取 PDF417）逆向分析与技术说明

> **工具源文件**：`Read_PDF417.mvtool`（`51,208` B，SHA-256 `8c786b9c618f0b0c0bd3776f77252dcb7d558c49ece002b8c665a23b1e3f4f63`，`halcon_version="26.05.0.1"`，`10` 个 `public` 过程，全部 `<xb>` 加密未解密）  
> **官方示例命中**：`0 / 37`（已在 Creator 临时工程只读实拍默认/未检出态）｜**所属分类**：处理 → 读取｜**总览索引**：[读取QR与Aztec与PDF417二维码专题解析.md](../读取QR与Aztec与PDF417二维码专题解析.md) ｜ [读取族一维码与二维码总览专题解析.md](../读取族一维码与二维码总览专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约（`10` 过程 / `10` `<xb>`、`23` 主过程端口 `<docu>` 完整，无 `_Save`/`_Load`）与 `tools_zh_CN.qm`（`50` 词条）。
  - **实锤契约默认值互换 Bug**（`OuterXml` 原文核验）：主过程 `Min=1, Max=4`，但 `_MouseClicked`、`_Train`、`_UpdateParams` 全部写反为 `Maximum_Module_Aspect_Ratio_Out='1'` 与 `Minimum_Module_Aspect_Ratio_Out='4'`。
  - 实机 Creator 只读补拍（基于 `evaluate_ecc_200_print_quality.mvapp` 丢弃退出，不保存）：`a4_pdf417_default.png`（`244` UIA 节点，`Tool_State=[3; 无法找到所需数...`，`8.51 毫秒`）。
  - 官方双语手册（`read_pdf417.html`）、`quick_info`（`en-us`/`zh-cn`）与 26.10.0 `release_notes.html`（`0` 处点名）。
- **`[机制级推断]`**：内部基于 `halconcpp.dll::HDataCode2D`（`CreateDataCode2dModel` / `FindDataCode2d`）实现堆叠行式条码解码。
- **`[未知项]`**：`10` 段 `<xb>` 加密过程体未解密；未实测 `*_Module_Aspect_Ratio_Out` 的互换默认值是否会被加密体内代码显式覆写，也无实码验证 `ISO/IEC 15415` 在 PDF417 下的具体 `Print_Quality_Features` 标签。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 训练列表、`easyTouch` 交互、纵横比/行列参数与 `15415` 质量显示 |
| **桥接层** | `hdevenginecpp.dll` | 调用 `10` 个 `public` 过程 |
| **工具契约层** | `Read_PDF417.mvtool`（`10` 过程） | 封装模块宽度/纵横比、行列数范围与堆叠码解码（**无 DPM `29158`**） |
| **底层算子层** | `halconcpp.dll`（`HDataCode2D`，`69` 导出） | `CreateDataCode2dModel` / `FindDataCode2d` |

#### 图 ①：架构图（无 DPM `29158` 堆叠码 `HDataCode2D` 分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"] --> MVT["Read_PDF417.mvtool\n(10 过程 / 10 xb)"]
    MVT --> HDC["halconcpp.dll (HDataCode2D: 69 符号)"]
    HDC --> OUT["Decoded_Data + Extracted_Contour\n+ ISO/IEC 15415 Print_Quality"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在单通道字节图中读取一个或多个 **PDF417** 堆叠式二维条码，通过模块宽度与**高/宽纵横比**定位多层行式码符号，仅支持 **`ISO/IEC 15415`** 评级（不含 DPM `ISO/IEC 29158`）。

### 2.2 MERLIC Creator 实景界面（`0/37` 补拍）

#### 图 1：Creator 只读插入 `Read_PDF417` 默认与未检出态（`Tool_State=3`）

![Read_PDF417 在 Creator 中的默认面板与 Tool_State 3 未检出态](./images/a4_pdf417_default.png)

- **实测要点**：接在 `evaluate_ecc_200_print_quality.mvapp` 的 `从文件获取图像` 下游（输入为 Data Matrix 码而非 PDF417），顶部默认 `预期代码数量=1`；底栏 `已解码的数据` 为空、**`工具状态=[3; 无法找到所需数...`**（红 `×` 徽标）、`预期代码数量输出=1`；状态栏耗时 **`8.51 毫秒`**。

### 2.3 堆叠行式几何与独有纵横比参数

- **矩形细长模块**：与方格 QR/Aztec/Data Matrix 不同，PDF417 每个符号由多层（`Rows` 默认 `5..45`，范围 `3..90`）与多列码字（`Cols` 默认 `1..20`，范围 `1..30`）堆叠而成，故改用 **`Min/Max_Module_Width`**（`3..15` px）+ **`Min/Max_Module_Aspect_Ratio`**（`1..4`，范围 `0.5..20.0`），且**无 `Gap_Width` 与 `Finder_Pattern_Tolerance`**。

#### 图 ②：原理图（多层堆叠行列与模块高宽纵横比）

```mermaid
flowchart LR
    IMG["Image + ROI / Alignment_Data"] --> CON["Minimum_Contrast (1..255, 默认 30)"]
    CON --> MOD["模块宽度 [3..15] px\n模块纵横比 [1..4] (H/W)"]
    MOD --> GRID["堆叠网格\nCols [1..20] (限 1..30)\nRows [5..45] (限 3..90)"]
    GRID --> DEC["Quiet_Zone + 解码\n(仅支持 ISO/IEC 15415)"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（`easyTouch`/训练/帧解码分支）

```mermaid
flowchart TD
    M{"阶段"} -->|"easyTouch"| MC["_MouseClicked (15 项 *_Out\n含互换的 Aspect_Ratio_Out 默认值)"]
    M -->|"训练"| TR["_Train (14 项 *_Out\n同上默认值互换)"]
    M -->|"帧运行"| AL["应用 Alignment_Data 与 ROI"]
    AL --> FD["FindDataCode2d (受 Timeout 限制)"]
    FD --> OK{"数量 >= Expected?"}
    OK -- "否/超时" --> E3["置 Tool_State=3 或超时"]
    OK -- "是" --> PQ["可选 ISO/IEC 15415 并输出"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `10` 个过程签名全集（均为 `public`，过程体 `<xb>` 加密）

| 过程名 | 核心参数说明 |
| :--- | :--- |
| `Read_PDF417` | `io:Image, Processing_Region`; `oo:Extracted_Contour`; `ic:ToolHandle, ROI, Alignment_Data` + `17` 参数; `oc:Decoded_Data, Print_Quality_Values, Print_Quality_Features` |
| `Read_PDF417_Init` / `Read_PDF417_Finalize` / `Read_PDF417_Info` | 标准生命周期（`ic:ToolHandle`，`_Info` 无入参 → `oc:Version, Configuration, Training`） |
| `Read_PDF417_MouseClicked` / `Read_PDF417_MouseMoved` | `MouseClicked` 输出 `15` 项 `*_Out`（含 `Quiet_Zone_Available_Out`）；`MouseMoved` 输出 `Output` |
| `Read_PDF417_Train` / `Read_PDF417_Train_UpdateData` / `Read_PDF417_Train_RemoveData` | `_Train` 输出 `14` 项 `*_Out`（无 `Quiet_Zone_Available_Out`） |
| `Read_PDF417_UpdateParams` | `17` 输入 → `14` 项 `*_Out`（不含 `Expected_Out` / `Print_Quality_Out`） |

### 3.2 主过程关键参数全矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 端口名 | Creator 中文名 | 类型 / 默认 / 范围 / 枚举 |
| :--- | :--- | :--- |
| `Expected_Number_Of_Codes` / `Timeout` | `预期代码数量` / `超时` | `1` `[1, 100]` / `0` `[0, 1000]` ms |
| `Minimum_Contrast` | `最小对比度` | `integer`，`30` `[1, 255]` |
| `Minimum_Module_Width` / `Maximum_Module_Width` | `最小/最大模块宽度` | `integer`：`3` `[1, 100]` / `15` `[2, 100]` |
| **`Minimum/Maximum_Module_Aspect_Ratio`** | `最小/最大模块纵横比` | 主过程 **`1` / `4`**，`[0.5, 20.0]`（**3 辅助过程 `*_Out` 互换**） |
| `Minimum_Number_Of_Columns` / `Maximum_Number_Of_Columns` | `最小/最大列数` | `integer`：`1` / `20`，`[1, 30]` |
| `Minimum_Number_Of_Rows` / `Maximum_Number_Of_Rows` | `最小/最大行数` | `integer`：`5` / `45`，`[3, 90]` |
| `Mirrored_Code` / `Code_Property` | `镜像码` / `码属性` | `no` `{no, yes, any}` / `dark` `{dark, light, any}` |
| `Quiet_Zone_Available` | `可用静止区` | `'0'`，`{0, 1}` |
| `Robust_Against_Small_Modules` / `Conform_To_Standard` | `适用于小尺寸模块` / `符合标准` | `condition`，`0` / `0` |
| **`Print_Quality`** | `打印质量` | `none`，**`{none, ISO/IEC 15415}`**（无 `29158`） |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无 `_Save`/`_Load` 生命周期）

```mermaid
sequenceDiagram
    participant Host as "merlic_creator / rte"
    participant MVT as "Read_PDF417.mvtool"
    participant HDC as "halconcpp (HDataCode2D)"
    Host->>MVT: "_Info() / _Init(ToolHandle)"
    opt "交互 / 训练"
        Host->>MVT: "_MouseMoved / _MouseClicked / _Train"
    end
    Host->>MVT: "_UpdateParams(不含 Print_Quality)"
    MVT->>HDC: "CreateDataCode2dModel"
    loop "每帧解码"
        Host->>MVT: "Read_PDF417(Image, ..., Aspect_Ratio, Print_Quality)"
        MVT->>HDC: "FindDataCode2d"
        MVT-->>Host: "Decoded_Data / Contour / 15415 指标"
    end
    Host->>MVT: "_Finalize(ToolHandle)"
```

---

## 4. 特殊机制：实锤 `OuterXml` 默认值互换 Bug

| 过程 | `Minimum_Module_Aspect_Ratio` | `Maximum_Module_Aspect_Ratio` | `Minimum_*_Out` | `Maximum_*_Out` |
| :--- | :---: | :---: | :---: | :---: |
| `Read_PDF417`（主） | **`1`** | **`4`** | — | — |
| `_MouseClicked` | — | — | **`4`（写反）** | **`1`（写反）** |
| `_Train` | — | — | **`4`（写反）** | **`1`（写反）** |
| `_UpdateParams` | `1` | `4` | **`4`（写反）** | **`1`（写反）** |

---

## 5. `0/37` 内存态实测案例

- 基于 `evaluate_ecc_200_print_quality.mvapp` 只读插入 `Read_PDF417`（图 1）：因输入为 Data Matrix 码而非 PDF417，默认 `Expected_Number_Of_Codes=1` 下返回 `Tool_State=3`、红 `×` 告警与耗时 `8.51 ms`（退出时丢弃未保存）。

---

## 6. 底层算子映射与官方双语手册一致性核对

- **算子核验**：`halconcpp.dll`（`ev_e6de4b7c...`）确认 `HDataCode2D`（`69` 导出）。
- **对账表 `[观测事实]`**：

| 核对维度 | 实测结论 |
| :--- | :--- |
| **契约 + 手册双重 Bug** | 3 辅助过程 `*_Module_Aspect_Ratio_Out` 默认值互换；`zh-cn` 手册 `最小模块纵横比` 正文与值表亦误写默认 **`4`** |
| **DPM 标准差异** | 仅支持 `ISO/IEC 15415`（唯一不支持 `ISO/IEC 29158` 的二维/堆叠码工具） |
| **示例命中 / `.qm` / 26.10 RN** | 双语手册与 `quick_info` 均正确无示例；`.qm`（`50` 词条）准确；26.10 RN `0` 处点名 |

---

## 7. 排错指南（`Tool_State`）与工程最佳实践

1. **自定义模块纵横比后行为异常**：核实并显式传入主过程 `Minimum_Module_Aspect_Ratio`（`1`）与 `Maximum_Module_Aspect_Ratio`（`4`），切勿依赖训练/更新默认回写值。
2. **DPM 蚀刻 PDF417 质量评估**：本工具不支持 `ISO/IEC 29158`，如需 DPM 评级请确认工艺规范。
