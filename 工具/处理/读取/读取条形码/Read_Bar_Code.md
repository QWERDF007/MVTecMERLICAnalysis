# Read_Bar_Code（读取条形码）深度解析

> **工具类别**：处理 / 读取（Reading）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Read_Bar_Code.mvtool`（`85,017` B，`14` 个 `public` 过程，**全部 `14` 个 `<xb>` 加密**，`halcon_version="26.05.0.1"`）  
> **示例覆盖**：**`2 / 37`** 个 `.mvapp` 示例（`examples\recipes\read_barcode.mvapp`、`examples\mvapps\create_image_with_overlays.mvapp`［含 **2 个实例** `#3` EAN-13、`#4` Code 39］）  
> **家族总览**：[读取族一维码与二维码总览专题解析](../读取族一维码与二维码总览专题解析.md)｜ [Read_Data_Matrix_ECC_200](../读取DataMatrixECC200/Read_Data_Matrix_ECC_200.md)｜ [MVApp 参数结果、配方与扩展图像存储](../../../../通用/MVApp参数结果、配方与扩展图像存储深度解析.md)

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Read_Bar_Code.mvtool`（剥离 `<xb>`） | **`14` 个 `public` 过程**（读取族中**唯一含 `_Save`/`_Load`/`_Process_Scanline`/`_ProcessParams`**） |
| **REA 归档清查** | `read_barcode.mvapp`（阶段 2 `ev_197eee9484efe016d2830cf00d1a2f672bdabbc66290e088e8682ccee656f3d8`）<br>`create_image_with_overlays.mvapp`（阶段 4 `ev_dda0bda0ad4ed0b613760c2d00a4be7524f7089361f483fdf8101499275f9dc0`，summary `ev_5806f7a591879a5074483356e2475658ba2960f01d51a9784ac590dbd0a0976a`） | `read_barcode/Read_Bar_Code_1` 与 `create_image_with_overlays/Read_Bar_Code_2` 的 `serialized_item_0`（`352 B`，`8a7c0a40...`）与 `serialized_item_1`（`219 B`，`d89e99dd...`）**逐字节一致**；`Read_Bar_Code_3`（Code 39）共享 `serialized_item_0`，`serialized_item_1` 独立（`1afcd9c8...`） |
| **实机 UIA / 截图** | `read_barcode.mvapp` Tool `#6`（`p5_1_rbc_s1.png` / `p5_1_rbc_s1_uia.json`） | `211` UIA 节点；`码型=自动`、`最小控件宽度=2.0`、`已解码的数据=[KX-NT551NE...`、`工具状态=[0; 确定]`、**`3.27 毫秒`**（XML 存档 `10.597 ms`） |
| **官方中文手册与 QM** | `read_bar_code.html`（`187,732` B）；`tools_zh_CN.qm`（`75` 条） | 完整列出 `29` 个 `Code_Type` 值与各码制左右静止区 X 单位标准表 |

---

## 1. 过程全景（`14` 个 `public` 过程） `[观测事实]`

| 过程名 | 核心参数签名摘要 | 职责定位 |
| :--- | :--- | :--- |
| `Read_Bar_Code` | `io:Image, Processing_Region`; `oo:Extracted_Contour`; `ic:ToolHandle, ROI, Alignment_Data` + `18` 个读码参数; `oc:Decoded_Data` | 主执行过程（注意 **`ROI` 无 `[mv]` 标记**） |
| **`Read_Bar_Code_Process_Scanline`** | `io:PlainScanlines, Rectangle, Scanlines`; `oo:Scanlines_Out`; `ic:ToolHandle, Number`; `oc:Number_Out` | **本工具独有**：扫描线几何处理与预览辅助 |
| **`Read_Bar_Code_ProcessParams`** | `ic:ToolHandle, BarCodeHandle, CodeType, ParamNames, ParamValuesIn`; `oc:ParamValuesOut` + `14` 项 `*_Out` | **本工具独有**：将 HALCON `ParamNames`/`ParamValuesIn` 字典映射回工具参数输出 |
| **`Read_Bar_Code_Save` / `_Load`** | `Save -> oc:SerializedItems`；`Load <- ic:SerializedItems` | 持久化 `serialized_item_0`（15 键名）与 `serialized_item_1`（15 键值） |
| `Read_Bar_Code_Train` | `ic:ToolHandle`; `oc:Code_Type_Out` + `7` 项 `*_Out` | 训练不自动修改 `Code_Type`（仅处理态 `easyTouch` 修改） |
| `Read_Bar_Code_Train_UpdateData` / `_RemoveData` | `Training_Image`, `Training_ROI[mv]`, `DataIndex` | 管理多张训练图与 ROI |
| `Read_Bar_Code_MouseClicked` / `_MouseMoved` | `MouseMoved` 输出 `Output, OutputAdditional` | `easyTouch` / `easyTouch+` 预览与选参 |
| `Read_Bar_Code_UpdateParams` | `io:Image` + `18` 参数 → `15` 项 `*_Out` | 唯一在 `_UpdateParams` 中接收 `Image` 的读取工具 |
| `Read_Bar_Code_Init` / `_Finalize` / `_Info` | 标准生命周期 | 初始化/释放 `BarCodeHandle` 与元信息 |

---

## 2. `29` 种码制与核心参数契约 `[观测事实]`

- **`Code_Type` 枚举（`29` 值）**：`automatic`（默认）、`2/5 Industrial`、`2/5 Interleaved`、`Codabar`、`Code 39`、`Code 93`、`Code 128`、`EAN-13`（及 `Add-On 2/5`）、`EAN-8`（及 `Add-On 2/5`）、`UPC-A`（及 `Add-On 2/5`）、`UPC-E`（及 `Add-On 2/5`）、`MSI`、`PharmaCode`、`GS1 DataBar Omnidir/Truncated/Stacked/Stacked Omnidir/Limited/Expanded/Expanded Stacked`、`GS1-128`。
- **关键参数与默认值**：
  - `Expected_Number_Of_Codes=0`（全部返回）；`Timeout=0`（`1–1000 ms`）；`Minimum_Bar_Code_Height=0`（`0–64` px，`<16 px` 需手设，最低 `8`）；`Minimum_Bar_Code_Width=0`（`0–100`）；
  - `Minimum_Element_Width=2.0`（范围 `1.2–10`，UI 译名「最小控件宽度」）；`Maximum_Element_Width=8.0`（`4–60`）；`Element_Width_Tolerant='0'`（仅作用于 Code 128 / GS1-128 / GS1 DataBar Limited/Expanded/Expanded Stacked）；
  - `Check_Character='absent'`（`absent`/`preserved`/`present`，针对 Code 39 / Codabar / 2/5）；`Composite_Code='ignore'`（`ignore`/`CC-A/B`，仅 GS1 DataBar）；
  - `Minimum_Relative_Edge_Amplitude=0.05`（`0.01–0.2`）、`Minimum_Absolute_Edge_Amplitude=5.0`（`0–10`）、`Minimum_Identical_Scanlines=2`（`1–8`）；
  - `Orientation=0`（`-90..90°`）、`Orientation_Tolerance=90.0`（`0–90°`）；`Quiet_Zone='noisy'`（`not available`/`noisy`/`undisturbed`）；`Start_Stop_Tolerant='1'`（仅 Code 128 / GS1-128）；`UPC_E_Encodation='UCC-12'`（`UCC-12`/`ISO/IEC_15420`）。
- **PharmaCode 双向歧义提示**：未训练仅用 `easyTouch` 时 `Decoded_Data` 同时返回左→右与右→左两种读数；训练模式会锁定方向为单值。
- **训练 vs `easyTouch` 更新集合差异**：训练更新 `Min/Max_Element_Width`、`Min_Rel/Abs_Edge_Amplitude`、`Orientation`/`Orientation_Tolerance`（不改 `Code_Type`）；处理态 `easyTouch` 则更新 `Code_Type`、`Min_Bar_Code_Width`、`Max_Element_Width`、`Min_Abs_Edge_Amplitude`。

---

## 3. `serialized_item_0..1` 实证与 `3` 个实例对比 `[观测事实]`

| 示例工程 / 工具实例 | `Code_Type` | 关键偏离默认参数 | `Decoded_Data` | `serialized_item_0 / 1` SHA-256 前缀 | 耗时（XML / 实机） |
| :--- | :---: | :--- | :--- | :---: | :---: |
| `read_barcode.mvapp` (`#6`) | `automatic` | 全默认 | `KX-NT551NE-B, %3KBCA003345, 5025232758623, 0080F049A620`（4 条） | `8a7c0a40` / `d89e99dd` | `10.597 ms` / **`3.27 ms`** |
| `create_image_with_overlays.mvapp` (`#3`) | `EAN-13` | 仅指定码型 | `5025232758623` | `8a7c0a40` / `d89e99dd` | `33.287 ms` / — |
| `create_image_with_overlays.mvapp` (`#4`) | `Code 39` | `Min_Width=100`, `Max_Elem=24`（仅 `_Out`? 输入 `Max_Elem=8`, **`_Out=24`**!）, `Min_Rel_Amp=0.2` | `KX-NT551NE-B, %3JCCA001719, 0080F0499FC6`（3 条） | `8a7c0a40` / `1afcd9c8` | `29.813 ms` / — |

- **`serialized_item_0`（`352 B`）= 15 个 HALCON `set_bar_code_param` 键名**；**`serialized_item_1`（`219 B`）= 对应值**（`read_barcode` 与 `EAN-13` 实例 `serialized_item_1` 哈希相同，说明 `Code_Type` 本身并不在该 15 键表内，而是保存在 XML `CtrlParameter` 中！）。
- **手册勘误**：`read_bar_code.html` 末尾「应用程序示例」漏列了 `examples\recipes\read_barcode.mvapp`。

---

## 4. `[机制级推断]` 与 `[未知项]`

- `[机制级推断]` 推断 `Read_Bar_Code_Save`/`_Load` 仅用于保存经 `_ProcessParams` 规范化的 15 项 HALCON 参数元组（`HTUP`），工具初始化与工程加载时由 `create_bar_code_model` + `set_bar_code_param` 内存重建句柄；`create_image_with_overlays.mvapp` `#4` 中 `Maximum_Element_Width=8` 与 `Maximum_Element_Width_Out=24` 并存表明运行期输入值可被用户在训练后单独改写而不触发 `_Out` 覆盖。
- `[未知项]` `<xb>` 加密体未解密，因此 `Read_Bar_Code_Process_Scanline` 的扫描线筛选策略及 `Read_Bar_Code_1/serialized_item_1` 中二进制浮点槽位对应的全部 15 个精确数值未逐字段反演。
