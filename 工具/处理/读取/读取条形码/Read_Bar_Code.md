# `Read_Bar_Code`（读取条形码）逆向分析与技术说明

> **工具源文件**：`Read_Bar_Code.mvtool`（`85,017` B，SHA-256 `d916e067b6f6580e23bdb40993e828d5166730305d44864cb462987449a00462`，`halcon_version="26.05.0.1"`，`14` 个 `public` 过程，全部 `<xb>` 加密未解密）  
> **官方示例命中**：`2 / 37`（含 `3` 个实例）｜**所属分类**：处理 → 读取｜**总览索引**：[读取族一维码与二维码总览专题解析.md](../读取族一维码与二维码总览专题解析.md) ｜ [OCR双工具对比与模型格式专题解析.md](../OCR双工具对比与模型格式专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约（`14` 过程 / `14` `<xb>`、`24` 主过程端口 `<docu>` 完整）与 `tools_zh_CN.qm`（`75` 词条）。
  - REA 归档证据：`read_barcode.mvapp`（`ev_197eee9484efe016d2830cf00d1a2f672bdabbc66290e088e8682ccee656f3d8`）、`create_image_with_overlays.mvapp`（parent `ev_dda0bda0ad4ed0b613760c2d00a4be7524f7089361f483fdf8101499275f9dc0`，summary `ev_5806f7a591879a5074483356e2475658ba2960f01d51a9784ac590dbd0a0976a`）；复用 `halconcpp.dll`（`ev_e6de4b7c...`）与 `hdevenginecpp.dll`（`ev_3fc52438...`）（详见 [REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)）。
  - 官方双语手册（`read_bar_code.html`）、`quick_info`（`en-us` / `zh-cn`）与 26.10.0 `release_notes.html`（`0` 处点名）。
  - 实机 Creator UIA / `PrintWindow` 截图（`p5_1_rbc_s1.png`，`211` 节点，`3.27 毫秒`）。
- **`[机制级推断]`**：`Read_Bar_Code_Save`/`_Load` 持久化由 `_ProcessParams` 规范化的 `15` 项 HALCON `set_bar_code_param` 键名/键值 `HTUP` 元组，打开工程时通过 `HBarCode` 接口内存重建句柄；`Code_Type` 不在这 `15` 键内而独立存放在工程 XML `CtrlParameter` 中。
- **`[未知项]`**：`14` 段 `<xb>` 加密过程体未解密；`Read_Bar_Code_Process_Scanline` 的扫描线筛选策略及 `serialized_item_1`（`219` B）全部 `15` 个二进制浮点槽位数值未逐项反演。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染训练区（`处理`/`训练`）、`easyTouch` 鼠标交互、参数回写与 `_Save`/`_Load` 调度 |
| **桥接层** | `hdevenginecpp.dll` | 调用 `.mvtool` 全部 `14` 个 `public` 过程 |
| **工具契约层** | `Read_Bar_Code.mvtool`（`14` 过程） | 读取族唯一含 `_Save`/`_Load`/`_Process_Scanline`/`_ProcessParams` 的工具 |
| **底层算子层** | `halconcpp.dll`（`HBarCode`，`86` 导出） | 一维条码建模（`CreateBarCodeModel`）与解码（`FindBarCode`） |

#### 图 ①：架构图（双 `HTUP` 序列化与 `HBarCode` 解码分层）

```mermaid
flowchart LR
    DISK[".mvapp: serialized_item_0 (352 B 键名)\n+ serialized_item_1 (219 B 键值)"] <-->|"Load / Save"| MVT["Read_Bar_Code.mvtool (14 过程 / 14 xb)"]
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"] --> MVT
    MVT --> SL["Read_Bar_Code_Process_Scanline\n+ _ProcessParams (15 键映射)"]
    MVT --> HBC["halconcpp.dll (HBarCode: 86 符号)"]
    HBC --> OUT["Decoded_Data + Extracted_Contour"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
在单通道字节图（彩图取红通道）中搜索并解码 `29` 种一维条码（默认 `automatic` 自动识别），支持 `easyTouch` / `easyTouch+` 单图选参及多图训练模式。

### 2.2 MERLIC Creator 实景界面

#### 图 1：`read_barcode.mvapp` 中 `Read_Bar_Code` 多条码解码实景

![Read_Bar_Code 在 read_barcode.mvapp 中同时解码 4 个条形码实景](./images/p5_1_rbc_s1.png)

- **实测要点**：上游 `Iterate over B... (从文件获取图像)` → `读取条形码` → `Read Line (评估表达式)`。顶部显示 `码型=自动`、`最小控件宽度=2.0`；包裹标签上 `4` 组条码均以绿色矩形框提取；底栏 `已解码的数据=[KX-NT551NE...`、`工具状态=[0; 确定]`；状态栏实测耗时 **`3.27 毫秒`**（XML 存档 `10.597 ms`）。

### 2.3 核心机制：扫描线解码、`29` 码制与双模式更新差异

- **`29` 种 `Code_Type` 枚举**：`automatic`（默认）、`2/5 Industrial`、`2/5 Interleaved`、`Codabar`、`Code 39`、`Code 93`、`Code 128`、`EAN-13`（及 `Add-On 2/5`）、`EAN-8`（及 `Add-On 2/5`）、`UPC-A`（及 `Add-On 2/5`）、`UPC-E`（及 `Add-On 2/5`）、`MSI`、`PharmaCode`、`GS1 DataBar Omnidir/Truncated/Stacked/Stacked Omnidir/Limited/Expanded/Expanded Stacked`、`GS1-128`。
- **训练 vs `easyTouch` 差异**：训练模式（`_Train`）**不会自动更新 `Code_Type`**（仅用到当前 `Code_Type` 影响其余 `7` 项几何/边缘参数）；处理态 `easyTouch`（`_MouseClicked`）会同时更新 `Code_Type_Out`、`Quiet_Zone_Out` 等 `10` 项参数。
- **PharmaCode 双向歧义**：未训练仅用 `easyTouch` 时同时返回左→右与右→左两种读数；训练模式会锁定为单向结果。
- **特定码制专属参数**：`Element_Width_Tolerant` 仅作用于 `Code 128` / `GS1-128` / `GS1 DataBar Limited/Expanded/Expanded Stacked`；`Start_Stop_Tolerant` 仅作用于 `Code 128` / `GS1-128`；`Check_Character` 针对 `Code 39` / `Codabar` / `2/5`；`Composite_Code` 仅 `GS1 DataBar`。

#### 图 ②：原理图（`29` 码制、扫描线投影与 `15` 键参数表）

```mermaid
flowchart LR
    IMG["Image (byte)\n+ Processing_Region / ROI"] --> SCAN["多条扫描线采样\n(MinIdenticalScanlines=2)"]
    SCAN --> EDGE["边缘幅值检测\nRel>=0.05 / Abs>=5.0"]
    EDGE --> WIDTH["条空模块宽度\nMin=2.0..Max=8.0 px"]
    WIDTH --> DEC["29 码制译码 + Quiet_Zone\n+ Orientation (-90..90 +/- 90)"]
    DEC --> OUT["Decoded_Data + Extracted_Contour"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（主执行、训练与 `easyTouch` 分支）

```mermaid
flowchart TD
    M{"交互阶段"} -->|"处理态 easyTouch"| MC["_MouseClicked / _MouseMoved\n自动反推 Code_Type 与 9 项参数"]
    M -->|"训练态 (_Train)"| TR["多图 _Train_UpdateData -> _Train\n(不改 Code_Type, 更新 7 项几何/幅值)"]
    TR --> PP["_ProcessParams -> _Save 写 15 键 HTUP"]
    M -->|"帧运行 (主过程)"| LD["按需 _Load 恢复 15 键参数"]
    LD --> AL["应用 Alignment_Data 变换 ROI"]
    AL --> FD["HBarCode 解码 (受 Timeout 限制)"]
    FD --> RES{"达到 Expected_Number_Of_Codes?"}
    RES -- "是" --> OK["输出 Decoded_Data 与轮廓"]
    RES -- "否/超时" --> ERR["置 Tool_State 错误/超时码"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `14` 个过程签名全集（均为 `public`，过程体 `<xb>` 加密）

| 过程名 | `io` | `oo` | `ic` | `oc` |
| :--- | :--- | :--- | :--- | :--- |
| `Read_Bar_Code` | `Image`, `Processing_Region` | `Extracted_Contour` | `ToolHandle`, `ROI`, `Alignment_Data`, `Code_Type`, `Expected_Number_Of_Codes`, `Timeout`, `Minimum_Bar_Code_Height`, `Minimum_Bar_Code_Width`, `Check_Character`, `Composite_Code`, `Minimum_Element_Width`, `Maximum_Element_Width`, `Element_Width_Tolerant`, `Minimum_Relative_Edge_Amplitude`, `Minimum_Absolute_Edge_Amplitude`, `Minimum_Identical_Scanlines`, `Orientation`, `Orientation_Tolerance`, `Quiet_Zone`, `Start_Stop_Tolerant`, `UPC_E_Encodation` | `Decoded_Data` |
| `Read_Bar_Code_Init` / `Read_Bar_Code_Finalize` / `Read_Bar_Code_Info` | — | — | `ToolHandle`（`_Info` 无） | `_Info`: `Version`, `Configuration`, `Training` |
| `Read_Bar_Code_Load` / `_Save` | — | — | `ToolHandle`（`_Load` 另含 `SerializedItems`） | `_Save`: `SerializedItems` |
| `Read_Bar_Code_MouseClicked` | `Image` | — | `ToolHandle`, `Code_Type`, `MouseCoordinateX/Y`, `MouseButton`, `Minimum_Identical_Scanlines`, `Alignment_Data` | `Code_Type_Out` + `9` 项 `*_Out` |
| `Read_Bar_Code_MouseMoved` | `Image` | `Output`, `OutputAdditional` | `ToolHandle`, `MouseCoordinateX/Y`, `MouseButton`, `Alignment_Data` | — |
| `Read_Bar_Code_Process_Scanline` | `PlainScanlines`, `Rectangle`, `Scanlines` | `Scanlines_Out` | `ToolHandle`, `Number` | `Number_Out` |
| `Read_Bar_Code_ProcessParams` | — | — | `ToolHandle`, `BarCodeHandle`, `CodeType`, `ParamNames`, `ParamValuesIn` | `ParamValuesOut` + `14` 项 `*_Out` |
| `Read_Bar_Code_Train` | — | — | `ToolHandle` | `Code_Type_Out` + `7` 项 `*_Out` |
| `Read_Bar_Code_Train_UpdateData` / `Read_Bar_Code_Train_RemoveData` | `Training_Image`（仅 Update） | — | `ToolHandle`, `DataIndex`（Update 另含 `Training_ROI`） | — |
| `Read_Bar_Code_UpdateParams` | `Image` | — | `ToolHandle`, `UpdatedParameterName`, `Expected_Number_Of_Codes`, `Code_Type` + `15` 项参数 | `15` 项 `*_Out` |

### 3.2 主过程关键参数全矩阵（精确对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 端口名 | Creator 中文名 | 类型 / 语义 | 默认值 / 范围 / 枚举 | 备注 |
| :--- | :--- | :--- | :--- | :--- |
| `ROI` | `ROI` | `roi`（**无 `[mv]`**） | 可选 | 单 ROI 约束 |
| `Code_Type` | `码型` | `string` | `automatic`（`29` 项枚举） | 训练不自动修改 |
| `Expected_Number_Of_Codes` | `预期代码数量` | `integer` | `0`，`[0, 100]` | `0` 读全部 |
| `Timeout` | `超时` | `integer` | `0`，`[0, 1000]` ms | `0` 不限时 |
| `Minimum_Bar_Code_Height` | `最小条形码高度` | `integer` | `0`，`[0, 64]` px | `<16` px 需手设 |
| `Minimum_Bar_Code_Width` | `最小条形码宽度` | `integer` | `0`，`[0, 100]` | — |
| `Minimum_Element_Width` | **`最小控件宽度`** | `real` | `2.0`，`[1.2, 10.0]` | `.qm` 将 `Element` 译为 `控件` |
| `Maximum_Element_Width` | **`最大控件宽度`** | `real` | `8.0`，`[4.0, 60.0]` | 同上 |
| `Element_Width_Tolerant` | **`控件宽度容差`** | `string` | `'0'`，`{0, 1}` | 仅 Code 128/GS1 |
| `Check_Character` | `校验字符` | `string` | `absent`，`{absent, preserved, present}` | Code 39/Codabar/2/5 |
| `Composite_Code` | `复合代码` | `string` | `ignore`，`{ignore, CC-A/B}` | 仅 GS1 DataBar |
| `Minimum_Relative_Edge_Amplitude` | `最小相对边缘幅度` | `real` | `0.05`，`[0.01, 0.20]` | 相对边缘阈值 |
| `Minimum_Absolute_Edge_Amplitude` | `最小绝对边缘幅度` | `real` | `5.0`，`[0.0, 30.0]` | 绝对边缘阈值 |
| `Minimum_Identical_Scanlines` | `最小相同扫描线` | `integer` | `2`，`[1, 8]` | 一致性投票数 |
| `Orientation` / `Orientation_Tolerance` | `方向` / `方向容差` | `real` | `0` `[-90, 90]` / `90.0` `[0, 90]` | 度 |
| `Quiet_Zone` | `静止区` | `string` | `noisy`，`{not available, noisy, undisturbed}` | — |
| `Start_Stop_Tolerant` | `开始停止容差` | `string` | `'1'`，`{1, 0}` | 仅 Code 128/GS1-128 |
| `UPC_E_Encodation` | `UPC-E 编码` | `string` | `UCC-12`，`{UCC-12, ISO/IEC_15420}` | — |
| `Decoded_Data` | `已解码的数据` | `string` | `multivalue=optional` | 解码字符串元组 |
| `Extracted_Contour` | `已提取的轮廓` | `xld` | `multivalue=optional` | 轮廓 |

<details>
<summary>展开 <code>Code_Type</code> 全部 <code>29</code> 项枚举值（对齐 <code>.mvtool &lt;docu&gt;</code>）</summary>

`automatic` | `2/5 Industrial` | `2/5 Interleaved` | `Codabar` | `Code 39` | `Code 93` | `Code 128` | `EAN-13` | `EAN-13 Add-On 2` | `EAN-13 Add-On 5` | `EAN-8` | `EAN-8 Add-On 2` | `EAN-8 Add-On 5` | `UPC-A` | `UPC-A Add-On 2` | `UPC-A Add-On 5` | `UPC-E` | `UPC-E Add-On 2` | `UPC-E Add-On 5` | `MSI` | `PharmaCode` | `GS1 DataBar Omnidir` | `GS1 DataBar Truncated` | `GS1 DataBar Stacked` | `GS1 DataBar Stacked Omnidir` | `GS1 DataBar Limited` | `GS1 DataBar Expanded` | `GS1 DataBar Expanded Stacked` | `GS1-128`

</details>

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（读取族最全 14 过程生命周期）

```mermaid
sequenceDiagram
    participant Host as "merlic_creator / rte"
    participant MVT as "Read_Bar_Code.mvtool"
    participant HBC as "halconcpp (HBarCode)"
    Host->>MVT: "_Info() / _Init(ToolHandle)"
    opt "打开既有工程"
        Host->>MVT: "_Load(ToolHandle, serialized_item_0..1)"
        MVT->>HBC: "CreateBarCodeModel + 写入 15 键参数"
    end
    opt "交互 / 训练"
        Host->>MVT: "_MouseMoved / _MouseClicked (easyTouch)"
        Host->>MVT: "_Train_UpdateData -> _Train"
        MVT->>MVT: "_Process_Scanline / _ProcessParams"
        Host->>MVT: "_Save(ToolHandle)"
        MVT-->>Host: "serialized_item_0 (352 B) + 1 (219 B)"
    end
    Host->>MVT: "_UpdateParams(Image, ...)"
    loop "每帧解码"
        Host->>MVT: "Read_Bar_Code(Image, ...)"
        MVT->>HBC: "FindBarCode"
        MVT-->>Host: "Decoded_Data + Extracted_Contour"
    end
    Host->>MVT: "_Finalize(ToolHandle)"
```

---

## 4. 特殊机制：`serialized_item_0/1` 明文 `HTUP` 解码

- `serialized_item_0`（`352` B，SHA-256 `8a7c0a40...`）：`15` 个 `set_bar_code_param` 键名（`barcode_height_min`、`barcode_width_min`、`check_char`、`composite_code`、`element_size_max`、`element_size_min`、`element_size_variable`、`meas_thresh`、`meas_thresh_abs`、`min_identical_scanlines`、`orientation`、`orientation_tol`、`quiet_zone`、`start_stop_tolerance`、`upce_encodation`）。
- `serialized_item_1`（`219` B）：上述 `15` 键配对取值。

---

## 5. 官方示例工程拆解（`2 / 37` 共 `3` 实例）

| 示例工程（Tool ID） | `Code_Type` | 关键参数 / 输出 | `serialized_item_0 / 1` | 耗时（XML / 实机） |
| :--- | :---: | :--- | :---: | :---: |
| `read_barcode.mvapp`（`#6`） | `automatic` | 全默认；解出 `4` 条（`KX-NT551NE-B` 等） | `8a7c0a40` / `d89e99dd` | `10.597 ms` / **`3.27 ms`** |
| `create_image_with_overlays.mvapp`（`#3`） | `EAN-13` | `5025232758623` | `8a7c0a40` / `d89e99dd` | `33.287 ms` / — |
| `create_image_with_overlays.mvapp`（`#4`） | `Code 39` | `Min_Width=100`、`Max_Elem=8`（`_Out=24`）、`Min_Rel_Amp=0.2`；`3` 条 | `8a7c0a40` / `1afcd9c8` | `29.813 ms` / — |

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子（经 `audit_halcon_exports.json` 核验）
- `halconcpp.dll`（`ev_e6de4b7c...`）：`HBarCode`（`86` 导出），含 `CreateBarCodeModel`、`FindBarCode`、`ReadBarCodeModel`。

### 6.2 双语手册 / `quick_info` / `.qm` / 26.10 RN 对账表 `[观测事实]`

| 核对维度 | 实测结论 |
| :--- | :--- |
| **双语手册漏列示例** | `en-us` 与 `zh-cn` 均仅列 `create_image_with_overlays.mvapp`，**漏列 `examples\recipes\read_barcode.mvapp`**（实为 `2/37`） |
| **`tools_zh_CN.qm`（`75` 词条）** | `Minimum_Element_Width` / `Maximum_Element_Width` / `Element_Width_Tolerant` 译为 **`最小/最大控件宽度`** / **`控件宽度容差`**（`Element` 指条/空单元而非 UI 控件）；`Tool_State` 命中 `A timeout occurred. => 发生超时。` |
| **`Minimum_Absolute_Edge_Amplitude` 范围** | `<docu>` 明确 `value_max=30.0`（修正旧笔记误写的 `0–10`） |
| **26.10 `release_notes.html`** | `0` 处直接提及 |

---

## 7. 排错指南（`Tool_State`）与工程最佳实践

1. **多码场景漏读或超时**：`Timeout` 默认 `0`（不限），产线建议设合理上限并显式指定 `Code_Type`（避免 `automatic` 遍历全部 29 码制）。
2. **矮条码读不出**：`Minimum_Bar_Code_Height` 低于 `16 px` 时须手动调小（可低至 `8`）。
3. **PharmaCode 双向读数**：务必要走训练模式锁定单一方向，避免仅用 `easyTouch` 产生正反双结果。
4. **排查 `#4` 类输入输出不一致**：训练后若人工修改了参数值，输入端口值与 `*_Out` 快照可能并存不同值。
