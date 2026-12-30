# MERLIC 26.10 第三轮深度复审与查缺补漏分阶段计划（`R0–R5`）

> [!NOTE]
> **已执行收官（`R0–R5` 全部完成）**：本文件保留 `R0` 执行前的初始审查快照原文（故第 `41` 行引用旧盘符字符串会在 `audit_links_and_assets.ps1` 中保留唯一 `STALE=1` 标记；全部工具/通用/附录文档均为 `STALE=0`）。  
> **终态总账与实证**：请参见 [全量工具审核差异汇总报告.md](./附录/全量工具审核差异汇总报告.md) **`§15`** 与 [REA与实机取证台账.md](./附录/REA与实机取证台账.md)（`cadb60e` `R0–R1` → `732741d` `R2` → `3727ca8` `R3` → `fe3477b` `R4` → `R5`）。

> **审查范围**：全仓 **`149` 篇 `.md`**（`355` 图 / `445` Mermaid 块） × 安装目录 **`D:\wt\MVTec\MERLIC-26.10`**（`19` `.exe`、`170` `.dll`、`102` `.mvtool`、`13` `.internal`、`37` `.mvapp`、`128` `Tool_reference`、`211` `quick_info`、全部 SDK/源码示例目录）。  
> **执行原则**：按用户要求**分阶段推进**，每阶段独立验证、独立汇报、经确认后再进入下一阶段；全程遵循 `/reverse-engineer-anything` 技能规程（先查已有 `334` 条会话证据、零重复调用、仅补采真正缺失对象、严守只读与非 DRM 边界、禁止表格内嵌图）。

---

## 1. Goal Description（对抗式实测发现：哪些无误 vs 哪些真实漏项）

### 1.1 已实证无误的坚实底座 `[观测事实]`
- **文件身份零误差**：`102/102` `.mvtool` **SHA-256（`SHA_BAD=0`）**、**字节大小（`SIZE_BAD=0`）**、**`.mvapp` 命中计数（`MVAPP_HIT_BAD=0`）** 与实盘完全一致；全部 **`37/37` `.mvapp`** 均已登记在台账（`UNLISTED_MVAPPS=0/37`）。
- **工具与手册零漏项**：`Tool_reference`（`zh-cn`）共 `128` 页 = `102` 单工具（含单数笔误 `evaluate_defect_cluster.html`）+ `26` 分类总览（`0` 遗漏工具）；`quick_info`（`zh-cn`）共 `211` 页 = `105` 工具页 + `105` `tooltip.html` + `1` `Groups\groups.html`（`0` 遗漏工具）。
- **小写 HALCON 算子零拼写错误**：按 `operators_en_US.key/.idx`（`2,346` 词条）过滤复核后，剩余 `10` 条未命中均为参数/特征名、HDevelop 内建元组函数或 `.mvapp` 文件名，**无真实拼错算子**。

### 1.2 本轮实测新捕获的 **7 类真实遗漏与盲区** `[观测事实]`

| # | 遗漏 / 盲区类别 | 实测精确数据 | 根因 |
| :---: | :--- | :--- | :--- |
| **G1** | **`.mvtool` 过程全名遗漏** | **`PROC_MISS = 72 / 578`**（跨 `8` 工具） | `Read_Text_And_Numbers`（`14p`）、`Read_Text_And_Numbers_With_Deep_Learning`（`11p`）、`Measure_Segment_To_Segment`（`8p` 内部几何过程）、`Read_Bar_Code`（`3p`）及 4 个码制工具（各 `9p`）使用简写或漏列内部子过程 |
| **G2** | **主过程精确端口名遗漏** | **`PORT_MISS = 17 / 1200`**（跨 `7` 工具） | `Read_Data_Matrix_ECC_200`（`4`）、`Read_PDF417`（`3`）、`Read_QR_Code`（`3`）、`Read_Aztec_Code`（`2`）、`Read_Text_And_Numbers_With_Deep_Learning`（`2`）、`Reconstruct_Surface_With_Photometric_Stereo`（`2`：`Tilt_4`/`Slant_4` 简写 `2..4`）、`Measure_Outliers`（`1`：`ToolHandle`） |
| **G3** | **主过程枚举值未全列** | **`ENUM_MISS = 237 / 698`**（跨 `11` 工具） | 含重要漏项：`Deep OCR` **`pretrained_deep_ocr_recognition_compact.hdl`**、`Evaluate_Contours`（`14`）、`Evaluate_Regions`（`16`）、`Read_Bar_Code`（`13` Add-On）、`Calibrate_Camera`（`8` 单位）、`Write_Image_To_File`（`5`）、`Add_Overlay_To_Image`（`28`）、`Read_QR_Code`（`38` 字符集）、`Read_Text_And_Numbers`（`56` 字符集）、串口双工具（`27+31` 波特率/流控） |
| **G4** | **`通用/` 计数口径、图示与陈旧文案** | 实为 **`20` 篇 `.md`**（非“22 篇”）；**`5` 篇 `0` Mermaid**；**`4` 张既有 `p7_*`/`p4_5_*` 截图未归档入 `通用/images/`** | `G1.1–G1.3` 合篇导致 `22` 专题对应 `20` 篇 `.md`；`探索进度与缺口总表.md` 仍残余 `G3.2` 旧称 `23 个 .mvwidget（待补 21 个）` 与 `§2.2` 旧称 `用光度立体重建表面`；`Invert_Gray_Values.md` 仍留 `待核验` |
| **G5** | **未补采 REA 的安装包二进制** | **`6` 个核心可执行/DLL** + `5` 个 `*.wibu.exe` + `CodeMeterRuntime64.exe` 未入台账；`pMV*`/`mpi*` 缺逐文件 Evidence ID 明细表 | `halconc.dll`（`1.26 MB`）、`hioAdvantech.dll`（`403 KB`）、`hioContec.dll`（`400 KB`）、`hAcqUSB3VisionElevate.exe`（`391 KB`）、`drivers\windows\GevStreamingFilter.exe`（`2.5 MB`）、`som.d\somctl.exe`（`14.2 MB`）尚无 REA 取证 |
| **G6** | **未专题化的 SDK / 源码示例 / 运行资源** | `include\mvtec\`（`67` 头文件）、`lib\communicator.lib` + `cmake\`、`examples\communication_plugins\`（**`25` 份 C++ 官方插件源码**）、`examples\rest_plugin_clients\`（**`16` 份 C#/Go/Python/Rust/Web 客户端**）、`genicam\`（`57` DLL + 文档）、`calib\`（`10`）、`www\`（`5`） | 此前仅零散提及文件名，未建统一 SDK 与示例源码分析专题（尤其 `save-images` / `action-sender` / `event-logger` 是官方替代旧版工具的完整 C++ 实现！） |
| **G7** | **既有 `5` 套审计脚本本身存在盲区** | `audit_doc_compliance.ps1` 未验 SHA-256 / bytes / `mvapp_hits` / 过程 / 端口 / 枚举；`audit_halcon_symbols.ps1` 计算了 `$opSet` 却未使用；缺少全安装目录对账脚本 | 导致上述 G1–G6 在 `A9` 期间显示“全绿”但实际存在细粒度省略 |

---

## 2. User Review Required

> [!IMPORTANT]
> **合规与边界说明**  
> 本轮 `R2` 补采 `som.d\somctl.exe`、`CodeMeterRuntime64.exe`、`*.wibu.exe` 仅记录**文件身份（大小、SHA-256、PE 导入/导出与未加壳/加壳状态）及架构角色边界**；**严禁涉及** DRM/许可校验绕过、AxProtector 脱壳或任何私钥/序列号读取。

> [!WARNING]
> **是否保留 `audit_verification_plan.md` 历史原貌？**  
> 该文档中残留的 `1,267`、`67 缺失`、`101 / 102 _Info`、`图像转换/裁剪图像`、`E:\Softwares` 属于 `A0` 前规划快照。计划在其顶部加注**「已归档历史基线」横幅**并指向终态总账，不篡改历史记录原文。

---

## 3. Open Questions（建议均采用推荐方案 A）

1. **`R1` 超长枚举表（`Read_QR_Code` `38`、`Read_Text_And_Numbers` `56` 字符集、串口 `23` 档波特率）如何呈现？**
   - **(Recommended) A**：在各单工具文档正文以**折叠 `<details>` 或紧凑完整代码块/表格**逐字列出 **100% 精确枚举值**，确保可搜索且 `ENUM_MISS == 0` 机器可验，同时不拖垮阅读体验。
   - **B**：仅补齐关键业务枚举（如 `Deep OCR` `.hdl`、`Evaluate_*` 特征、`Read_Bar_Code` 码制、`Calibrate_Camera` 单位、`Write_Image_To_File` 格式），字符集/波特率保留区间说明。
2. **`R4`（高价值运行时边界定向实测）是否纳入本轮？**
   - **(Recommended) A**：在完成 `R0–R3` 后，按需执行 **`1` 轮极简隔离实测（`4` 项真缺口）**——① `Add_Overlay_To_Image_MouseClicked` `Y_Out max=100` 是否运行期钳位；② `Invert_Gray_Values` 浮点/有符号图实测输出类型；③ `Determine_Data_History` `F5` 多帧滑窗；④ `Write_Region_To_File` ↔ `Read_Region_From_File` 在 `scratch/` 隔离目录回环实测（**绝不写入安装目录**）。
   - **B**：跳过 `R4`，仅完成静态、源码与 REA 补漏（`R0–R3` + `R5`）。

---

## 4. Proposed Changes（分 `6` 阶段推进：`R0 → R1 → R2 → R3 → R4 → R5`）

```mermaid
flowchart LR
    R0["R0: 升级严格审计脚本\n(6脚本消除盲区)"] --> R1["R1: 工具契约补全\n(PROC/PORT/ENUM 归零)"]
    R1 --> R2["R2: REA 补采 + SDK/源码\n新专题 + 台账展开"]
    R2 --> R3["R3: 通用/口径统一 + 补图\n+ 5篇Mermaid + 短篇扩写"]
    R3 --> R4["R4(可选): 4项高价值\n隔离运行时实测"]
    R4 --> R5["R5: 6脚本全绿终检\n+ §15总账 + 提交"]
```

---

### 阶段 `R0`：升级自动化审计工具链（`scratch/`，零修改仓库文档）
- **[MODIFY]** `scratch/audit_doc_compliance.ps1`：新增 `SHA-256`、`bytes`、`mvapp_hits`、`PROC_MISS`、`PORT_MISS`、`ENUM_MISS` 与 Mermaid HTML/图型检查，输出基线 `r0_baseline_report.json`。
- **[MODIFY]** `scratch/audit_halcon_symbols.ps1`：启用 `operators_en_US.key/.idx`（`2,346` 词条）校验小写 snake_case 算子，输出精准未命中列表。
- **[NEW]** `scratch/audit_install_coverage.ps1`：自动化比对 `D:\wt\MVTec\MERLIC-26.10` 全部 `19` `.exe`、`170` `.dll`、`13` `.internal`、`37` `.mvapp`、`128` `Tool_reference`、`211` `quick_info`、SDK/示例目录与仓库覆盖度。

---

### 阶段 `R1`：工具文档契约零遗漏补全（`16` 篇目标文档）
- **补全 `PROC_MISS`（`72 → 0`、`8` 篇）**：
  - [Measure_Segment_To_Segment.md](file:///D:/wt/MVTecMERLICAnalysis/工具/处理/综合测量/测量段到段/Measure_Segment_To_Segment.md)（`8` 个内部几何子过程）
  - [Read_Text_And_Numbers.md](file:///D:/wt/MVTecMERLICAnalysis/工具/处理/读取/读取文本和数字/Read_Text_And_Numbers.md)（`14` 过程，含 `_ClearHandles`/`_EstimateTextParams`/`_ReadText`/`_Select_One_Line` 等）
  - [Read_Text_And_Numbers_With_Deep_Learning.md](file:///D:/wt/MVTecMERLICAnalysis/工具/处理/读取/使用深度学习读取文本和数字/Read_Text_And_Numbers_With_Deep_Learning.md)（`11` 过程，含 `_CalculateOverlay`/`_CreateDeepOCRClassifier`/`_CropROIs`/`_HandleOptimizedModel` 等）
  - [Read_Bar_Code.md](file:///D:/wt/MVTecMERLICAnalysis/工具/处理/读取/读取条形码/Read_Bar_Code.md)（`3`）、[Read_Data_Matrix_ECC_200.md](file:///D:/wt/MVTecMERLICAnalysis/工具/处理/读取/读取DataMatrixECC200/Read_Data_Matrix_ECC_200.md)（`9`）、[Read_QR_Code.md](file:///D:/wt/MVTecMERLICAnalysis/工具/处理/读取/读取QR码/Read_QR_Code.md)（`9`）、[Read_Aztec_Code.md](file:///D:/wt/MVTecMERLICAnalysis/工具/处理/读取/读取Aztec码/Read_Aztec_Code.md)（`9`）、[Read_PDF417.md](file:///D:/wt/MVTecMERLICAnalysis/工具/处理/读取/读取PDF417/Read_PDF417.md)（`9`）
- **补全 `PORT_MISS`（`17 → 0`、`7` 篇）**：补齐 `Measure_Outliers::ToolHandle`、`Reconstruct_Surface_With_Photometric_Stereo` 显式 `Tilt_4`/`Slant_4`、4 个码制工具与 `Deep OCR` 精确端口名。
- **补全 `ENUM_MISS`（`237 → 0`、`11` 篇）**：补齐 `Model_File_Reading:'pretrained_deep_ocr_recognition_compact.hdl'`、`Evaluate_Contours`/`Evaluate_Regions` 完整特征列表、`Read_Bar_Code` 完整码制、`Calibrate_Camera` 完整单位、`Write_Image_To_File` `14` 格式、`Add_Overlay_To_Image` 4×12 色值、`Read_QR_Code`/`Read_Text_And_Numbers` 完整字符集与串口双工具 `23+9` 枚举。
- **清理占位词**：修复 [Invert_Gray_Values.md](file:///D:/wt/MVTecMERLICAnalysis/工具/预处理/色彩转换/反相灰度值/Invert_Gray_Values.md) 中的 `仍待核验`（明确标为 `[未知项]` 或随 `R4` 实测闭环）。

---

### 阶段 `R2`：REA 二进制补采 + 台账全量展开 + 新增 SDK / 示例源码专题
- **REA 补采（`/reverse-engineer-anything`，逐一登记 Evidence ID 与 SHA-256，无重复调用）**：
  - `halconc.dll`（`1,262,968` B）— 导出表确认 C 接口层；
  - `hioAdvantech.dll`（`403,320` B）、`hioContec.dll`（`400,248` B）— 导出表确认与 `hioIOGenTL`/`hioNIDAQmx` 同构（`HIOIInit`）；
  - `hAcqUSB3VisionElevate.exe`（`391,032` B）、`drivers\windows\GevStreamingFilter.exe`（`2,501,272` B）— 熵 / 导入 / 权限与驱动安装边界；
  - `som.d\somctl.exe`（`14,235,200` B）— 熵 / 导入 / 导出概览（仅安装管理边界，不涉许可内部）；
  - `5` × `*.wibu.exe` 与 `CodeMeterRuntime64.exe` — 仅登记 SHA-256 / 字节数（不分析 DRM）。
- **[MODIFY]** [附录/REA与实机取证台账.md](file:///D:/wt/MVTecMERLICAnalysis/附录/REA与实机取证台账.md)：从会话 `get_evidence_bundle` 提取并补全 **`11` 个 `pMV*.dll` 与 `4` 个 `mpi*.dll` 逐文件 Evidence ID 明细表** + 上述 `R2` 新增取证。
- **[NEW]** `通用/Communicator_SDK、通信插件源码示例与REST多语言客户端架构深度解析.md`（含架构图 / 流程图 / 时序图 / 类关系图）：
  - 覆盖 `include\mvtec\`（`67` 头文件）、`lib\x64-win64\communicator.lib` + `cmake\`；
  - 剖析 `examples\communication_plugins\` `25` 份 C++ 官方插件源码（`action-sender`、`event-logger`、`save-images`）；
  - 剖析 `examples\rest_plugin_clients\` `16` 份 C# / Go / Python / Rust / Web 示例；
  - 补录 `genicam\`（`57` DLL + 文档）、`calib\`（`9` `.cpd` + PDF）、`www\`（`5` Web UI 文件）。

---

### 阶段 `R3`：`通用/` 口径统一、补图、补齐 Mermaid 与短篇充实
- **[MODIFY]** [README.md](file:///D:/wt/MVTecMERLICAnalysis/README.md) & [探索进度与缺口总表.md](file:///D:/wt/MVTecMERLICAnalysis/探索进度与缺口总表.md)：
  - 将“通用 `22` 篇”精准澄清为 **`22` 个专题（落盘 `21` 篇 `.md`，其中 `G1.1–G1.3` 合篇，含 `R2` 新增 SDK 专题）**；
  - 修正 `G3.2` 旧文本 `23 个 .mvwidget（待补 21 个）` → `24 个 .mvwidget（已完成）`；
  - 修正 `§2.2` `Reconstruct_Surface_With_Photometric_Stereo` 旧译名 `用光度立体重建表面` → `利用光度立体法重建表面`。
- **[MODIFY]** [audit_verification_plan.md](file:///D:/wt/MVTecMERLICAnalysis/audit_verification_plan.md)：顶部加注「历史规划快照（`A0` 前基线）」横幅，指引至终态总账。
- **[MODIFY]** `5` 篇 **`0` Mermaid** 的 `通用/` 文档补齐架构/流程/时序图（`启动对话框`、`Frontend小组件`、`MERLIC_Designer`、`MVApp密码保护`、`WebEngine集成`），并从 `scratch/` 归档嵌入 `p7_1_dee_designer.png`、`p7_1_dee_tab2.png`、`p7_2_led_designer.png`、`p4_5_ovl_g_s1.png` 至 `通用/images/`（正文独立铺图，禁入表格）。
- **[MODIFY]** 扩写全仓 `<135L` 的 `3` 篇偏短工具文档（`Get_Point_Properties.md`、`Transform_To_Grayscale_Image.md`、`Get_Circle_Properties.md`），补强边界行为与几何/公式示例，确保全 `105` 篇均衡饱满。

---

### 阶段 `R4`（推荐，可选）：`4` 项高价值运行时边界定向实测
在隔离目录 `scratch/r4_sandbox/` 下执行只读不保存实机核验（前后验证 `D:\wt\MVTec\MERLIC-26.10` 零改动、`REMAINING_GUI=0`）：
1. `Add_Overlay_To_Image_MouseClicked`（验证画布 `Y > 100` 点击是否被钳位）；
2. `Invert_Gray_Values`（验证 `real` / `int2` 输入下实际输出像素类型）；
3. `Determine_Data_History`（验证 `F5` 多帧缓冲与统计值更新）；
4. `Write_Region_To_File` ↔ `Read_Region_From_File`（写入 `scratch/r4_sandbox/test.hobj` 后读回校验，清理残留）。

---

### 阶段 `R5`：全量严格终检与总账收官
- 复跑升级后的全部 **`6` 套只读审计脚本** + 全仓 Mermaid 检查 + `REMAINING_GUI=0`；
- 在 [附录/全量工具审核差异汇总报告.md](file:///D:/wt/MVTecMERLICAnalysis/附录/全量工具审核差异汇总报告.md) 追加 **`## 15. 第三轮深度复审（R0–R5）查缺补漏终态总账`**；
- 更新 `walkthrough.md`，等待用户指示本地提交（与按需推送）。

---

## 5. Verification Plan

### Automated Tests（`R5` 放行硬门槛）
```powershell
pwsh -NoProfile -File scratch\audit_mvtool_matrix.ps1
pwsh -NoProfile -File scratch\audit_manual_and_qi.ps1
pwsh -NoProfile -File scratch\audit_halcon_symbols.ps1
pwsh -NoProfile -File scratch\audit_doc_compliance.ps1
pwsh -NoProfile -File scratch\audit_links_and_assets.ps1
pwsh -NoProfile -File scratch\audit_install_coverage.ps1
```
**硬指标**：
- `SHA_BAD=0`、`SIZE_BAD=0`、`MVAPP_HIT_BAD=0`、`UNLISTED_MVAPPS=0/37`；
- **`PROC_MISS=0/578`**、**`PORT_MISS=0/1200`**、**`ENUM_MISS=0/698`**；
- `SNAKE_REAL_MISS=0`、`UNKNOWN_ME=0`（`UNKNOWN_HALCON=11` 如实保留归因）；
- `TOOLS=105 | 1to1=105 | MERGED=0 | 4DIAG=105 | IMGS>0=105 | TABLE_IMGS=0`；
- `BROKEN=0 | ORPHAN=0 | FENCE=0 | STALE=0 | LEAKS=0 | BAD_TYPES=0 | HTML_ERRS=0 | REMAINING_GUI=0`；
- `通用/` 全部 **`21 / 21` 篇均含 `>=1` 张合规 Mermaid 图**（`0` 篇缺图）。

### Manual Verification
- 抽检 `R1` `<details>` 折叠枚举表在 Markdown 渲染下的可读性；
- 目视核验 `R2`/`R3` 新归档截图与 `R4` 定向实测截图（经 `read_file`）；
- 每阶段结束后向用户汇报发现清单与校验输出，经确认后再推进下一阶段或提交。
