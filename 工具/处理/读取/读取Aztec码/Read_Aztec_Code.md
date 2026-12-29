# `Read_Aztec_Code`（读取 Aztec 码）逆向分析与技术说明

> **工具源文件**：`Read_Aztec_Code.mvtool`（`47,680` B，SHA-256 `b791859dd387850304416cea6b22cd6716eb32aba836f4c84dfd680db5367a04`，`halcon_version="26.05.0.1"`，`10` 个 `public` 过程，全部 `<xb>` 加密未解密）  
> **官方示例命中**：`0 / 37`（已在 Creator 临时工程只读实拍默认/未检出态）｜**所属分类**：处理 → 读取｜**总览索引**：[读取QR与Aztec与PDF417二维码专题解析.md](../读取QR与Aztec与PDF417二维码专题解析.md) ｜ [读取族一维码与二维码总览专题解析.md](../读取族一维码与二维码总览专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约（`10` 过程 / `10` `<xb>`、`21` 主过程端口 `<docu>` 完整，无 `_Save`/`_Load`）与 `tools_zh_CN.qm`（`52` 词条）。
  - 交叉参照 `read_lot_number_and_ECC200.mvapp`（`ev_4a924bec...`）`serialized_item_3` 证实 `Aztec Code` 位于 6 码制共基表内。
  - 实机 Creator 只读补拍（基于 `evaluate_ecc_200_print_quality.mvapp` 丢弃退出，不保存）：`a4_aztec_default.png`（`244` UIA 节点，`Tool_State=[3; 无法找到所需数...`，`3.26 毫秒`）。
  - 官方双语手册（`read_aztec_code.html`）、`quick_info`（`en-us`/`zh-cn`）与 26.10.0 `release_notes.html`（`0` 处点名）。
- **`[机制级推断]`**：内部基于 `halconcpp.dll::HDataCode2D`（`CreateDataCode2dModel` / `FindDataCode2d`）实现靶心寻像与 Aztec 解码。
- **`[未知项]`**：`10` 段 `<xb>` 加密过程体未解密；因无随附 Aztec 实码示例，`ROI[mv]` 是否真正支持多区域并发搜索及 `Print_Quality_Features` 实测字段未验证。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 多 ROI 传入、训练列表、`easyTouch` 鼠标交互与质量结果展示 |
| **桥接层** | `hdevenginecpp.dll` | 调用 `10` 个 `public` 过程 |
| **工具契约层** | `Read_Aztec_Code.mvtool`（`10` 过程） | 封装最小对比度、中心靶心定位容差、尺寸范围（`11–151`）与多值轮廓输出 |
| **底层算子层** | `halconcpp.dll`（`HDataCode2D`，`69` 导出） | `CreateDataCode2dModel` / `FindDataCode2d` |

#### 图 ①：架构图（无静止区约束与 `[mv]` 端口 `HDataCode2D` 分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"] --> MVT["Read_Aztec_Code.mvtool\n(10 过程 / 10 xb / ROI[mv])"]
    MVT --> HDC["halconcpp.dll (HDataCode2D: 69 符号)"]
    HDC --> OUT["Decoded_Data + Extracted_Contour[mv]\n+ Print_Quality_Values/Features"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在单通道字节图中读取一个或多个 **Aztec Code**（中心同心方环靶心寻像、**无需外围静止区**），支持 `ISO/IEC 15415` 与 `ISO/IEC 29158` 打印质量评级。

### 2.2 MERLIC Creator 实景界面（`0/37` 补拍）

#### 图 1：Creator 只读插入 `Read_Aztec_Code` 默认与未检出态（`Tool_State=3`）

![Read_Aztec_Code 在 Creator 中的默认面板与 Tool_State 3 未检出态](./images/a4_aztec_default.png)

- **实测要点**：接在 `evaluate_ecc_200_print_quality.mvapp` 的 `从文件获取图像` 下游（输入为 Data Matrix 码而非 Aztec 码），顶部显示默认 `预期代码数量=1`；底栏 `已解码的数据` 为空、**`工具状态=[3; 无法找到所需数...`**（红 `×` 徽标）、`预期代码数量输出=1`；状态栏耗时 **`3.26 毫秒`**。

### 2.3 Aztec 独有特性与 `<docu>` 边界细节

- **唯一无 `Quiet_Zone_Available`**：Aztec 以中心同心方环定位，不需要外周空白静止区。
- **唯一 `[mv]` 二维读码工具**：`ROI`（`multivalue=true`, `integer|real|string`）与 `Extracted_Contour`（`multivalue=true`）在 4 个二维码工具中**独一无二**。
- **`<docu>` 边界不对称**：`Minimum_Code_Size` 默认 `11`、**`value_min=1`**；而 `Maximum_Code_Size` 默认 `151`、**`value_min=11`**（两值上限均为 `151`）。

#### 图 ②：原理图（中心靶心、对比度阈值与尺寸约束）

```mermaid
flowchart LR
    IMG["Image + ROI[mv] + Alignment_Data"] --> CON["Minimum_Contrast (1..255, 默认 30)"]
    CON --> BULL["中心靶心定位\n(Finder_Pattern_Tolerance: low/high/any)"]
    BULL --> SIZE["Code_Size [11..151] 模块\nModule_Size [6..20] px / Gap"]
    SIZE --> DEC["解码 (无 Quiet_Zone 要求)\n+ 可选 15415 / 29158 评级"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（`easyTouch`/训练/帧解码分支）

```mermaid
flowchart TD
    M{"阶段"} -->|"easyTouch"| MC["_MouseClicked (13 项 *_Out)"]
    M -->|"训练"| TR["_Train (13 项 *_Out)"]
    M -->|"帧运行"| AL["应用 Alignment_Data 与 ROI[mv]"]
    AL --> FD["FindDataCode2d (受 Timeout 限制)"]
    FD --> OK{"数量 >= Expected?"}
    OK -- "否/超时" --> E3["置 Tool_State=3 或超时"]
    OK -- "是" --> PQ["可选 15415 / 29158 并输出"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `10` 个过程签名全集（均为 `public`，过程体 `<xb>` 加密）

| 过程名 | 核心参数说明 |
| :--- | :--- |
| `Read_Aztec_Code` | `io:Image, Processing_Region`; `oo:Extracted_Contour[mv]`; `ic:ToolHandle, ROI[mv], Alignment_Data` + `15` 参数; `oc:Decoded_Data, Print_Quality_Values, Print_Quality_Features` |
| `Read_Aztec_Code_Init` / `Read_Aztec_Code_Finalize` / `Read_Aztec_Code_Info` | 标准生命周期（`ic:ToolHandle`，`_Info` 无入参 → `oc:Version, Configuration, Training`） |
| `Read_Aztec_Code_MouseClicked` / `Read_Aztec_Code_MouseMoved` | `MouseClicked` 输出 `13` 项 `*_Out`；`MouseMoved` 输出 `Output` |
| `Read_Aztec_Code_Train` / `Read_Aztec_Code_Train_UpdateData` / `Read_Aztec_Code_Train_RemoveData` | `_Train` 输出同 `MouseClicked` `13` 项 `*_Out` |
| `Read_Aztec_Code_UpdateParams` | `15` 输入 → `12` 项 `*_Out`（不含 `Expected_Out` / `Print_Quality_Out`） |

### 3.2 主过程关键参数全矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 端口名 | Creator 中文名 | 类型 / 默认 / 范围 / 枚举 |
| :--- | :--- | :--- |
| `ROI` / `Extracted_Contour` | `ROI` / `已提取的轮廓` | **`roi[mv]`** / **`xld[mv]`**（4 个 2D 工具唯一 `[mv]`） |
| `Expected_Number_Of_Codes` / `Timeout` | `预期代码数量` / `超时` | `1` `[1, 100]` / `0` `[0, 1000]` ms |
| `Minimum_Contrast` | `最小对比度` | `grayval` (`integer`)，`30` `[1, 255]` |
| `Finder_Pattern_Tolerance` | `定位图案容差` | `low`，`{low, high, any}` |
| `Mirrored_Code` / `Code_Property` | `镜像码` / `码属性` | `no` `{no, yes, any}` / `dark` `{dark, light, any}` |
| `Minimum_Gap_Width` / `Maximum_Gap_Width` | `最小/最大间隔宽度` | `string`：`no` / `small`，`{no, small, big}` |
| `Minimum_Module_Size` / `Maximum_Module_Size` | `最小/最大模块尺寸` | `integer`：`6` `[1, 100]` / `20` `[2, 100]` |
| **`Minimum/Maximum_Code_Size`** | `码最小/最大尺寸` | `11` (**`[1, 151]`**) / `151` (`[11, 151]`) |
| `Robust_Against_Small_Modules` / `Conform_To_Standard` | `适用于小尺寸模块` / `符合标准` | `condition`，`0` / `0` |
| `Print_Quality` | `打印质量` | `none`，`{none, ISO/IEC 15415, ISO/IEC 29158}` |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无 `_Save`/`_Load` 生命周期）

```mermaid
sequenceDiagram
    participant Host as "merlic_creator / rte"
    participant MVT as "Read_Aztec_Code.mvtool"
    participant HDC as "halconcpp (HDataCode2D)"
    Host->>MVT: "_Info() / _Init(ToolHandle)"
    opt "交互 / 训练"
        Host->>MVT: "_MouseMoved / _MouseClicked / _Train"
    end
    Host->>MVT: "_UpdateParams(不含 Print_Quality)"
    MVT->>HDC: "CreateDataCode2dModel"
    loop "每帧解码"
        Host->>MVT: "Read_Aztec_Code(Image, ROI[mv], ..., Print_Quality)"
        MVT->>HDC: "FindDataCode2d"
        MVT-->>Host: "Decoded_Data / Extracted_Contour[mv] / 质量指标"
    end
    Host->>MVT: "_Finalize(ToolHandle)"
```

---

## 4. 特殊机制：对比其他 3 款二维码工具

- 仅本工具省略 `Quiet_Zone_Available`、使用 `Minimum_Contrast` 代替 `Contrast_Tolerance`，并把 `ROI`/`Extracted_Contour` 标为 `[mv]`。

---

## 5. `0/37` 内存态实测案例

- 基于 `evaluate_ecc_200_print_quality.mvapp` 只读插入 `Read_Aztec_Code`（图 1）：因输入为 Data Matrix 码而非 Aztec 码，默认 `Expected_Number_Of_Codes=1` 下返回 `Tool_State=3`、红 `×` 告警与耗时 `3.26 ms`（退出时丢弃未保存）。

---

## 6. 底层算子映射与官方双语手册一致性核对

- **算子核验**：`halconcpp.dll`（`ev_e6de4b7c...`）确认 `HDataCode2D`（`69` 导出）。
- **对账表 `[观测事实]`**：

| 核对维度 | 实测结论 |
| :--- | :--- |
| **`<docu>` 下限不对称** | `Minimum_Code_Size` 设 `value_min=1`，而 `Maximum_Code_Size` 设 `value_min=11` |
| **示例命中 / `.qm` / 26.10 RN** | 双语手册与 `quick_info` 均正确无示例；`.qm`（`52` 词条）准确；26.10 RN `0` 处点名 |

---

## 7. 排错指南（`Tool_State`）与工程最佳实践

1. **低对比度 Aztec 码漏读**：优先下调 `Minimum_Contrast`（默认 `30`），必要时放宽 `Finder_Pattern_Tolerance` 至 `high`/`any`。
2. **紧凑版式无留白**：Aztec 本身无需静止区，可作为空间受限标签的首选替代方案。
