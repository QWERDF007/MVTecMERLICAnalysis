# MERLIC 26.10 全量工具审核、校验与文档重构分阶段实施计划

> [!NOTE]
> **已归档历史规划快照（`A0` 前基线）**：本文档保留 `2026-12-27` 第二轮审核重构启动前的原始规划与初筛快照（例如文中 `1,267` 端口 / `67 缺失`、`101/102 _Info`、`E:\Softwares` 残留等均属于历史基线记录）。**当前实测真值与最新状态**请查阅 [README.md](./README.md)、[deep_reaudit_gap_plan.md](./deep_reaudit_gap_plan.md) 与 [附录/全量工具审核差异汇总报告.md](./附录/全量工具审核差异汇总报告.md)。

> **目标范围**：`D:\wt\MVTecMERLICAnalysis` 下全部 **`105` 个内建工具**（`102` 个 `.mvtool` + `3` 个内置非 `.mvtool`）及 **`17` 篇子族/跨工具总览文档**（含 `探索进度与缺口总表.md` 与 `Group` 工具组容器备注）。  
> **执行状态**：**已批准（`2026-12-27`）**——4 项待决策项全部采用推荐方案 **A**，并追加两项用户硬性要求：  
> 1. **排版铁律**：禁止把图片堆在 Markdown 表格单元格内，统一以独立段落铺在正文中（`IMAGES_INSIDE_TABLES == 0`）。  
> 2. **技能铁律**：全程遵循 `/reverse-engineer-anything` 技能规程（先查会话已有 Evidence、按需补采、登记 Evidence ID 与 SHA-256、结束时关闭会话）。  
> **核心理念**：对齐现有 **18 篇基线深度文档**（如 `Measure_Circle.md`、`Crop_Image.md`）的标准，全面回归 **「1 工具 = 1 独立 `.md` + `images/` 实机贴图 + 原理解析 + 四类图（架构图 / 流程图 / 原理图 / 时序图）」**，并以 **5 层合法证据链** 逐项审核现有文档、官方双语手册与工具实现原理。

---

## 1. Goal Description（现状体检与问题清单）

在对仓库 `85` 篇 Markdown 与 `D:\wt\MVTec\MERLIC-26.10` 进行只读基准扫描后，已识别出以下 **7 项必须通过本计划彻底解决的具体缺口与误差**：

| # | 实测发现 | 精确量化证据 | 影响 |
| :---: | :--- | :--- | :--- |
| **1** | **文档粒度严重不均** | `工具/` 共 `64` 篇 `.md`：`18` 篇基线单工具（`208–492 L` / `17–66 KB`）、`29` 篇阶段 1–8 短单工具（`45–175 L` / `4–16 KB`）、`13` 篇合并专题塞入 **`58` 个工具**（仅 `27–74 L`/篇，人均 ~5–12 行）、`4` 篇跨工具总览 | 大量工具缺乏完整参数矩阵、原理剖析与排错表 |
| **2** | **贴图与图表严重缺失** | 全仓 `281` 张图片中，`68` 张在 `通用/images/`，**`213` 张全部集中在 `18` 篇基线工具**（每篇 `5–22` 张）；**其余 `87` 个工具在仓库内贴图为 `0`**（`scratch/` 中现有 `115` 张阶段 1–8 PNG 尚未归档嵌入）；`46` 篇非基线工具文档中 **`46 / 46` 无时序图（`sequenceDiagram`）**、`41 / 46` 无任何 Mermaid 图 | 直观性、生命周期时序与算法理解断层 |
| **3** | **官方手册与 `Tool_State` 覆盖盲区** | `46` 篇非基线工具文档中：`11` 篇（~26 工具）**未核对官方手册**、`8` 篇**缺算法/算子原理**、`11` 篇（~40 工具）**缺 `Tool_State` / `tools_zh_CN.qm` 错误表**；且 `help\quick_info\{zh-cn,en-us}\Content\Tools\` 各 **`211` 篇** 此前未系统交叉核对 | 可能遗漏中文错译、隐藏默认值或错误码语义 |
| **4** | **已提前抓到总控表统计错误** | `探索进度与缺口总表.md` `0.1` 节称 `_Info` 为 `101 / 102`；实测 **全部 `102` 个 `.mvtool` 均含 `_Info` 过程**（`101` 个 `_Info` 后缀 + `Get_Execution_Info` 自身主过程与 `Get_Execution_Info_Info`，共 **`103` 个** `*_Info`）；另存在大小写特例 `Convert_Disparity_to_Height_Image_Info` | 统计口径与文档引用需修正 |
| **5** | **基线文档含异机残留路径** | 扫描发现 **`11` 处 `E:\Softwares\MVTec\merlic\MERLIC-26.10\...`** 硬编码旧路径，分布在 `Merge_Regions.md`（4）、`Measure_Opposite_Edges.md`（4）、`Measure_Circle.md`（1）、`Measure_Row_Spacing.md`（1）、`Fit_Circle.md`（1） | 证据溯源路径不一致，需统一并复核 26.10 SHA-256 |
| **6** | **目录层级与命名不统一** | `预处理/图像转换/裁剪图像/Crop_Image.md` 多出 `图像转换/` 第 3 层（官方 `image_transformation` 含旋转/缩放等）；`Convert_Region_to_ROI.md` 与 `Convert_ROI_to_Region` 物理分离；`探索进度与缺口总表.md` 达 `78 KB`（堆叠阶段 1–8 全部 REA Evidence ID 矩阵），根目录缺少导航 `README.md` | 检索与维护成本高 |
| **7** | **`.mvtool` 端口文档与示例覆盖待闭环** | `102` 个 `.mvtool` 主过程经 A0 严格 XML 解析共 **`1,200` 个端口**（`io=141, oo=111, ic=663, oc=285`），`<docu><parameters><parameter>` 共 **`1,200` 项**（**`0` 缺失**；*注：规划初筛曾因 PowerShell 空节点计数误报为 `1,267 / 67 缺失`，已在 `A0` 修正*）；官方 `37` 份 `.mvapp` 覆盖 **`55 / 105`** 工具，剩余 **`50 / 105` 工具为 `0/37` 命中**；XML 另有 `1` 个结构容器节点 `Group` 未入总表备注 | 按方案 A 处理 `0/37` 工具并补齐 `Group` 备注 |

---

## 2. User Review Required

> [!IMPORTANT]
> **工具“实现原理”的合法取证边界（五层证据链）**：  
> 实测 `102` 个 `.mvtool` 共 **`578` 个 `<procedure>` 过程体全部 `<xb>` 加密**（明文过程为 `0`），`merlic_creator.exe` / `merlic_rte.exe` 受 Wibu CodeMeter AxProtector 加壳保护，主机未配置原生反编译引擎，且 DRM/加密体解密严格超出范围。因此，**每篇文档的原理核验必须基于以下 5 层合法证据链，并严格区分 `[观测事实]` / `[机制级推断]` / `[未知项]`**：
> 1. `.mvtool` 明文 XML 接口契约（过程名、参数/结果类型列表、默认值、值域枚举、`sem_type`、`multivalue`、`short_description`/`description`）；
> 2. `tools\.internal\` 共享库（**`257` 个明文过程**：`6` 个 `dl\*.hdpl` `223` + `hand_eye.hdpl` `31` + `3` 个 `.hdvp`；`MERLICHelper`/`ToolShares`/`RemoteDebugWrapper` 共 `131` 个加密过程仅引用公开过程名与已核验行为）；
> 3. **官方参考资料全集**：`help\manual\en-us\Content\Tool_reference\`（`128` HTML，英文权威）vs `zh-cn`（`128` HTML，抓翻译偏差）、`help\quick_info\{en-us,zh-cn}\Content\Tools\`（各 `211` HTML）、`help\operators_en_US.{idx,key,num,ref,sta}`（`8.37 MB` HALCON 算子文档）、`help\release_notes\release_notes.html`（26.10 变更）；
> 4. **未加壳原生库导出符号**：`halconcpp.dll`（`13,824` 导出）、`halcon.dll`（`7,344` 导出）、`halcondl.dll`、`hdevenginecpp.dll`、`hAcq*.dll`、`hAI2*.dll`（硬性校验文档里提到的每个 HALCON 算子名真实存在）；
> 5. **Creator 实机 UIA / `PrintWindow` 核验与 `tools\tools_zh_CN.qm`**（实测 `Tool_State` 错误码、界面控件、参数联动、耗时与截图）。

> [!WARNING]
> **全仓链接与重构影响提示**：  
> 按“1 工具 = 1 文档”拆分 `58` 个工具、并迁移部分基线目录（如 `Crop_Image.md`、`Convert_Region_to_ROI.md`）会改动较多文件路径与相对链接。计划要求 **每次阶段提交前强制运行全仓断链与资产校验脚本（`0` 断链才放行）**；且所有对 `D:\wt\MVTec\MERLIC-26.10` 的操作均为严格只读，**绝不修改安装文件、官方 `.mvapp` 示例或 `MERLIC5.ini`**。

> [!CAUTION]
> **无硬件/无外部设备工具的实机限制**：  
> 如 `Read_From_Serial_Interface` / `Write_To_Serial_Interface` / 无相机环境下的 `Image_Source` 等，若无对应外设，仅记录 Creator 默认配置界面与真实报错/空状态截图，**绝不伪造成功运行结果**。

---

## 3. Open Questions

在启动阶段 A0 之前，请确认以下 **4 个设计决策**（默认采用 `(Recommended)` 选项）：

1. **`50 / 105` 个官方示例未命中工具（`0/37 .mvapp`）如何补贴图与实机核验？**
   - **(Recommended) A — Creator 内存态临时工程实拍**：启动 Creator 新建空白工程（不保存退出），插入目标工具并喂入官方 `examples\images\` 示例图或已有输出，实拍工作区、参数联动、运行结果与错误态（外设类仅拍配置与报错态）。
   - **B — 仅拍空工程默认面板**：只插入工具不连图，仅验证默认 UI 与空输入 `Tool_State`。
   - **C — 不补实机贴图**：仅用四类 Mermaid 图 + 官方手册核验，显式标注无实机图。
2. **原有 `13` 篇合并专题文档的去留？**
   - **(Recommended) A — 升级瘦身为「子族总览与横向对比索引」**：拆出 `58` 篇独立单工具文档后，保留这 `13` 篇（连同原 `4` 篇跨工具专题 = **`17` 篇总览**），仅保留横向选型对比表、家族架构/决策流程图与跳转链接，消除重复内容。
   - **B — 拆分后删除 `13` 篇**：仅保留原有 `4` 篇跨工具总览。
3. **目录层级对齐策略？**
   - **(Recommended) A — 对齐 MERLIC 官方 `Tool_reference` 10 大顶层分类 + `文件访问` 独立层**：将 `Crop_Image.md` 从 `预处理/图像转换/裁剪图像/` 收平为 `预处理/裁剪图像/`，`Convert_Region_to_ROI.md` 统一移入 `预处理/ROI/`，所有 `105` 工具统一 `<分类>/[子族/]<中文名>/<Tool_Name>.md` + 同级 `images/`；同步更新全仓引用链接。
   - **B — 保持现有目录不动**：仅在原位置新增 `58` 篇独立文档。
4. **总控表瘦身与根目录导航？**
   - **(Recommended) A — 新建根目录 `README.md` + 拆分 `附录/REA与实机取证台账.md`**：将 `探索进度与缺口总表.md` 中 `0.2–0.17` 各阶段原始 REA Evidence ID 矩阵下沉到 `附录/`，主表专注进度、工具/通用导航与审核闭环。
   - **B — 保留在 `探索进度与缺口总表.md`**：不拆分，仅原地修正错误与新增审核列。

---

## 4. Proposed Changes

### 4.1 文档结构调整与金标准规范

#### 目标目录结构（按推荐选项 A）

```text
D:\wt\MVTecMERLICAnalysis\
├── README.md                                  [NEW] 全局导航、阅读指引与统计概览
├── 探索进度与缺口总表.md                       [MODIFY] 修正统计误差、新增「审核状态」列，瘦身链接至附录
├── 附录/                                      [NEW]
│   ├── REA与实机取证台账.md                    [NEW] 承接原总表 0.2–0.17 Evidence ID 与新增审核证据
│   ├── 单工具分析文档标准模板.md               [NEW] 固化 8 节模板、贴图与四类图规范
│   └── 全量工具审核差异汇总报告.md             [NEW] A0 自动基线 + A9 收官清零报告
├── 通用/                                      [保留 22 篇 + images/，仅修正反向链接]
└── 工具/
    ├── 匹配族工具关联与算法原理深度解析.md      [保留+复核]
    ├── 采集/            (2 工具 = 2 目录)
    ├── 标定/            (4 工具 = 4 目录)
    ├── 对齐/            (3 工具 = 3 目录)
    ├── 预处理/
    │   ├── 三维高度图像/ (4 工具 + 专题总览)
    │   ├── 色彩转换/     (4 工具 + 专题总览)
    │   ├── 图像滤镜/     (7 工具 + 专题总览)
    │   ├── 图像几何变换/ (4 工具 + 专题总览)
    │   ├── 裁剪图像/     (Crop_Image 迁平，含 images/)
    │   └── ROI/         (7 工具含 Convert_Region_to_ROI 迁入 + 专题总览)
    ├── 处理/
    │   ├── 检查/        (3 工具)
    │   ├── 测量/        (8 工具)
    │   ├── 综合测量/    (7 工具 + 专题总览)
    │   ├── 计数/        (5 工具 + 专题总览)
    │   ├── 定位/        (4 工具 + 专题总览)
    │   ├── 缺陷检测/    (3 工具)
    │   ├── 读取/        (7 工具 + 3 篇总览/对比专题)
    │   ├── 深度学习AI/  (5 工具 + 1 篇总览专题)
    │   └── 概念工具/    (3 工具 + 专题总览)
    ├── 后处理/          (11 工具 + 专题总览)
    ├── 评估/            (4 工具)
    ├── 系统/            (2 工具: Delay_Execution, Get_Execution_Info + 系统总览)
    ├── 文件访问/        (2 工具: Read_Region_From_File, Write_Region_To_File) [从 系统/ 独立对齐官方]
    └── 旧版/            (5 工具 + 专题总览)
```

> **每篇单工具目录标准**：`<Tool_Name>.md` + 同级 `images/`（如 `01_overview.png`、`02_params.png`、`03_result_ok.png`、`04_error_state.png` 等，统一相对路径 `./images/...`）。

#### 统一「单工具 8 节金标准模板」（以 `Measure_Circle.md` 为蓝本并补强）

| 章节 | 必填内容 | 必填图示 / 贴图 |
| :--- | :--- | :--- |
| **0. 实证边界声明** | 工具元信息（大小、`SHA-256`、`halcon_version`、过程总数/公开/local/`<xb>`、示例命中 `k/37`）；严格三栏：`[观测事实]` / `[机制级推断]` / `[未知项]` | — |
| **1. 宿主与算法分工（架构视图）** | `merlic_creator.exe` / `merlic_rte.exe` ↔ `hdevenginecpp.dll` ↔ `.mvtool` ↔ `tools\.internal\` ↔ `halcon*.dll` / `hAI2*` / `hAcq*` 分层职责表 | **① 架构图**（`flowchart TD` / `flowchart LR`） |
| **2. 功能定位、实景界面与核心算法原理** | 一句话定位；Creator 实景面板说明；坐标系/像素类型/ROI 约束与关键参数机理；算法推演（引用 `operators_en_US.ref` 验证过的数学/几何/图像学定义与 `easyTouch`/训练机制） | **② 实机贴图**（`./images/*.png`）+ **③ 原理图**（几何/像素/模型结构 `flowchart`）+ **④ 算法流程图**（`flowchart TD`） |
| **3. `.mvtool` 接口契约与全生命周期时序** | 全部 `<procedure>` 签名全集（含无 `<docu>` 端口说明）；`io`/`oo`/`ic`/`oc` 全端口矩阵（精确对齐 `<docu>` 的类型、默认值、范围、枚举、`sem_type`、`multivalue` 与 Creator 实机中文名）；`serialized_item_*` / `_Load`/`_Save` 结构 | **⑤ 时序图**（`sequenceDiagram`：`_Info`/`_Init`/`_Mouse*`/`_Train*`/`_UpdateParams`/`<Main>`/`_Finalize`） |
| **4. 特殊机制 / 模式对比** | 按工具特征定制：多模式切换（如 `easyTouch+`、`ISO 15415`、双阶段 OCR、DL `CPU/GPU/NPU`、多输入 ROI）；最简工具（如仅 2 过程）则写像素类型/边界/对齐透传对比表 | 可选状态图（`stateDiagram-v2`）或对比贴图 |
| **5. 官方示例拆解或内存态测试案例** | 若 `>=1/37` 命中：完整拆解典型 `.mvapp` 上下游连线、实参、实测耗时与截图；若 `0/37` 命中：记录按 Open Question 1 选定策略构建的测试输入、结果与界面 | 实测链路与结果贴图 |
| **6. 底层算子映射与官方手册一致性核对** | 经 `halconcpp.dll`/`halcon.dll`/`halcondl.dll` 导出表验证的候选算子表；逐项核对 `manual/en-us`、`manual/zh-cn`、`quick_info/zh-cn`、`.mvtool <docu>`、Creator UI（标出翻译偏差、漏译、默认差异、26.10 变更） | 必要时配参数对照表 |
| **7. 排错指南（`Tool_State`）、边界实验与最佳实践** | 核验自 `tools_zh_CN.qm` 与实机的 `Tool_State` 状态码/中文消息表；边界与错误对照实验（空输入、越界 ROI、类型不匹配等）；工程调参建议与上下游典型组合 | 异常态/边界态贴图（可获取时） |

> **Mermaid 语法铁律**：仅使用受支持图型（`flowchart TD` / `flowchart LR`、`sequenceDiagram`、`stateDiagram-v2`、`classDiagram`、`erDiagram`、`xychart-beta`）；含括号/冒号/斜杠的节点标签一律双引号包裹，禁止 HTML 标签，避免中文渲染语法错误。

---

### 4.2 7 大审核校验维度（逐工具 100% 过筛）

| 维度 | 审核内容 | 判定标准（放行门槛） |
| :---: | :--- | :--- |
| **D1. 身份与契约完整性** | 文件大小、SHA-256、`halcon_version`、全部 `<procedure>` 列表与 `access`、`io`/`oo`/`ic`/`oc` 全 `1,267` 端口、`<docu>` 参数/枚举/默认值/值域/`sem_type`、67 个无 `<docu>` 端口归因 | 与 `.mvtool` XML 自动提取 JSON **0 差异** |
| **D2. 实现原理与算子真实性** | 文档中出现的每个 HALCON 算子/C++/C 符号、`tools\.internal\` 过程名（`257` 明文 + `131` 加密名）、`dl\*.hdpl` 算法流程、模型容器魔数（`HDLMODEL`/`HDLCOUNT`/`HMLPOCRF`/`OCRCNN`/`HTUP`） | 所有宣称的算子名必须在 `halcon*.dll` 导出表或 `operators_en_US.idx` **100% 命中**；`<xb>` 内部未直接观测逻辑不得写成确定事实 |
| **D3. 官方双语手册与 `quick_info` 对账** | `manual/en-us`（128）、`manual/zh-cn`（128）、`quick_info/{en-us,zh-cn}`（211）、`release_notes.html`（26.10）逐工具核对功能描述、默认参数、单位、约束、示例与中文翻译 | 明确列出一致性核对表；抓出的中英错译/漏译/漂移（如 `阙值`、`标定误差训练`、`图像分数`）均落盘记录 |
| **D4. `tools_zh_CN.qm` 与 `Tool_State` 校验** | 每个工具在 `.qm` 的词条数、中文界面名、参数中文名、全部 `Tool_State` 错误码/警告码（如 `0`/`1`/`99`） | 无漏检错译；每篇含 `Tool_State` 排错表（无专属错误码的内置/极简工具需明示“仅通用状态码”） |
| **D5. 示例 / 实机与贴图核验** | `55` 个命中工具对照 `.mvapp` 与实机截图；`50` 个 `0/37` 工具按选定方案验证；归档复用 `scratch/` 中 `115` 张现有 PNG，补拍缺失面板 | 图片文件真实存在于 `./images/`，相对路径有效，图文数值与 `.mvapp` / 实测一致 |
| **D6. 四类图齐备与语法校验** | 检查每篇单工具 `.md` 是否具备：① 架构图、② 流程图、③ 原理图、④ 时序图（`sequenceDiagram`），以及语法闭合/引号合规 | 四类图齐备率 `100%`，Mermaid 静态语法错误 `0` |
| **D7. 全仓卫生与链接一致性** | 跨文档相对链接、图片链接、异机路径（`E:\`/`C:\Users\`）、旧版本字符串、敏感信息（序列号/`som.login`/密钥）、证据分级标记 | 断链 `0`、异机路径 `0`、泄密 `0`、代码围栏不闭合 `0` |

---

### 4.3 自动化只读审计工具链（新建于 `scratch/`，不污染仓库）

| 脚本（`PowerShell`，规避沙盒无 `python.exe`） | 作用与输出 |
| :--- | :--- |
| `audit_mvtool_matrix.ps1` | 全量解析 `102` `.mvtool` → 输出 `audit_mvtool_truth.json`（SHA-256、全部过程、全部 `1,267` 端口、`<docu>` 默认/枚举/描述、无 `<docu>` 端口清单、hooks 统计） |
| `audit_manual_and_qi.ps1` | 建立 `105` 工具 ↔ `manual/en-us` ↔ `manual/zh-cn` ↔ `quick_info/{en-us,zh-cn}` ↔ `operators_en_US.idx` ↔ `tools_zh_CN.qm` 映射表 → 输出 `audit_manual_map.json` 与差异初筛清单 |
| `audit_halcon_symbols.ps1` | 读取 `halconcpp.dll`/`halcon.dll`/`halcondl.dll` 导出符号表（或复用 REA JSON）与 `tools\.internal\` 过程名集合，扫描全部 `.md` 文档中反引号包裹的算子/过程名，标出任何拼写错误或不存在符号 |
| `audit_doc_compliance.ps1` | 检查 `105` 篇单工具 `.md` 的 8 节标题完整度、四类 Mermaid 图（架构/流程/原理/时序）、`./images/` 贴图数、是否核对官方手册/QM、是否含三栏证据边界、是否含异机路径/旧路径 |
| `audit_links_and_assets.ps1` | 剥离 fenced code 与行内代码后，校验全仓 Markdown 相对链接、图片存在性、孤儿图片、代码围栏闭合与敏感信息正则 |

---

### 4.4 分阶段实施路线图（共 10 阶段：`A0` + `A1–A8` 全覆盖 `105` 工具 + `A9` 收官）

```mermaid
flowchart LR
    A0["A0: 审计脚本 + 规范模板 + 目录定型 + 总表修正"] --> A1["A1: 采集/标定/评估 (10)"]
    A1 --> A2["A2: 对齐与匹配核心 (6, 基线复核)"]
    A2 --> A3["A3: 深度学习AI与DL计数 (6)"]
    A3 --> A4["A4: 读取族 (7: 4升级+3拆分)"]
    A4 --> A5["A5: 缺陷/检查/阈值计数定位 (11)"]
    A5 --> A6["A6: 测量与综合测量 (15)"]
    A6 --> A7a["A7a: 预处理-裁剪/3D/色彩/几何 (13)"]
    A7a --> A7b["A7b: 预处理-滤镜/ROI (14)"]
    A7b --> A8a["A8a: 后处理全族 (11)"]
    A8a --> A8b["A8b: 概念/系统/文件/旧版 (12)"]
    A8b --> A9["A9: 全仓自动化清零 + Group核对 + 收官提交"]
```

#### 单工具审核与升级标准流水线

```mermaid
flowchart TD
    S1["1. 提取真值: .mvtool JSON + .internal + manual en/zh + quick_info + qm"] --> S2["2. 差异比对: 现有文档 vs 真值 (标记漏项/错误/错译/旧路径)"]
    S2 --> S3["3. 算子校验: halcon*.dll 导出符号 + operators_en_US.ref 核验原理"]
    S3 --> S4["4. 贴图补齐: 迁移 scratch PNG 或 Creator 实拍/内存态验证 -> ./images/"]
    S4 --> S5["5. 重写/补全: 套用 8 节模板 + 四类图 (架构/流程/原理/时序)"]
    S5 --> S6["6. 脚本验收: compliance + symbols + links 全部 0 错误"]
    S6 --> S7["7. 更新总表进度与附录差异记录 (每阶段独立本地提交)"]
```

#### 各阶段精确范围与任务清单（总计 `10+6+6+7+11+15+13+14+11+12 = 105` 工具，`0` 遗漏 `0` 重复）

| 阶段 | 工具数 | 组成（基线 / 短单篇 / 拆自合并专题） | 精确工具清单 | 本阶段核心动作 |
| :---: | :---: | :---: | :--- | :--- |
| **A0** | — | 基础设施 | 全仓脚本、模板、`README.md`、`附录/`、目录对齐、`探索进度与缺口总表.md` 修正 | 编写 5 个 `scratch/` 只读校验脚本并生成 `105` 工具全量基线报告（含 `67` 个无 `<docu>` 端口逐项清单）；修正总表 `_Info`（`101`→`102`/`103`）与基线口径（`18` 基线 vs `4` 阶段 1）；新建模板、`README.md`、`附录/REA与实机取证台账.md`；如获批同步完成 `Crop_Image`/`Convert_Region_to_ROI`/`文件访问/` 迁址与全仓链接修复。 |
| **A1** | **10** | `0` / `10` / `0` | 采集：`Image_Source`、`Acquire_Image_From_File`<br>标定：`Calibrate_Camera`、`Determine_Pixel_Size`、`Set_Calibration_Origin`、`Rectify_Image`<br>评估：`Evaluate_Expression`、`Branch_On_Condition`、`Evaluate_Regions`、`Evaluate_Contours` | 首个升级样板批。重点补齐：`Determine_Pixel_Size`/`Set_Calibration_Origin`/`Rectify_Image`/`Branch_On_Condition` 原理与 `hand_eye.hdpl`/标定数学模型、`Evaluate_Regions`/`Evaluate_Contours` `Tool_State` 与手册对账、`Set_Calibration_Origin`（`0/37`）实拍；迁移阶段 1/3/4 已有 PNG，为全部 10 篇补齐四类图（含 `Acquire`/`Calibrate` `_Load`/`_Save`/`_Train` 完整时序）。 |
| **A2** | **6** | `6` / `0` / `0` | 对齐：`Align_Image`、`Determine_Alignment_With_Matching`、`Determine_Alignment_With_Straight_Border`<br>匹配族：`Locate_With_Matching`、`Count_With_Matching`、`Check_Presence_With_Matching`<br>总览：`匹配族工具关联与算法原理深度解析.md` | **基线深文档复核批**。逐一核对 26.10 `.mvtool`、`en-us`/`zh-cn` 手册、`quick_info`、`tools_zh_CN.qm` 与 67 无 `<docu>` 端口；校验 `images/` 贴图是否齐全且图实相符；确认是否有新参数或错译；复核匹配族跨工具总览。 |
| **A3** | **6** | `0` / `6` / `0` | `Classify_Image`、`Detect_Anomalies`、`Detect_Anomalies_in_the_Global_Context`、`Find_Objects`、`Segment_Image_Pixel_Precisely`、`Count_With_Deep_Learning`<br>总览：`深度学习AI族工具总览与HDLMODEL模型体系专题解析.md` | **DL AI² 原理深挖批**。结合 **`tools\.internal\dl\*.hdpl` `223` 个明文过程** 核验预处理/推理/后处理/异常热图/评估精确链路（极大提升原理实证度！）；补齐 `Count_With_Deep_Learning` 与 `Detect_Anomalies_in_the_Global_Context` 官方手册核对；归档阶段 6 全部 `p6_*.png` 贴图；补齐 `HDLMODEL`/`HDLCOUNT` 原理图与 `hAI2*`（OpenVINO/TensorRT/CPU）架构图及完整时序图。 |
| **A4** | **7** | `0` / `4` / `3` | 单篇升级：`Read_Bar_Code`、`Read_Data_Matrix_ECC_200`、`Read_Text_And_Numbers`、`Read_Text_And_Numbers_With_Deep_Learning`<br>拆自二维码专题：`Read_QR_Code`、`Read_Aztec_Code`、`Read_PDF417`<br>总览：`读取族一维码与二维码总览专题解析.md`、`OCR双工具对比与模型格式专题解析.md` | 将 `QR`/`Aztec`/`PDF417` 拆为 3 篇独立文档（`0/37` 按方案 A 实拍），并将原 3 篇专题瘦身为总览/对比索引；核对 `Read_Bar_Code` 29 码制与 `ECC 200` `ISO 15415` 12 项评级、`HMLPOCRF`/`OCRCNN`/`HDLMODEL` 双阶段 OCR 架构；补全 `OCR双工具对比` 缺失的手册与 `Tool_State`；迁移阶段 5 `p5_*.png` 贴图；每篇配四类图。 |
| **A5** | **11** | `1` / `4` / `6` | 基线复核：`Recognize_Color`<br>单篇升级：`Detect_Scratches`、`Detect_Stain`、`Evaluate_Defect_Clusters`、`Check_Presence_With_Gray_Features`<br>拆自计数专题：`Count_In_Back_Light`、`Count_Objects_with_Similar_Gray_Values`、`Count_On_Non_Uniform_Background`<br>拆自定位专题：`Locate_Bright_Tips`、`Locate_In_Back_Light`、`Locate_Objects_with_Similar_Gray_Values`<br>总览：`计数族...`、`定位族...` 瘦身 | 补齐 `Detect_Scratches`/`Detect_Stain`/`Evaluate_Defect_Clusters` 缺失的算法原理与手册对账；补齐 `Check_Presence_With_Gray_Features` 缺失的 `Tool_State`；拆分 6 个非匹配计数/定位工具（其中 `5` 个为 `0/37` 按方案 A 实拍）；核验阈值分割/动态阈值/亚像素轮廓原理；迁移阶段 4 `p4_*.png` 贴图并补全四类图。 |
| **A6** | **15** | `5` / `5` / `5` | 基线复核（含清理 `E:\` 残留！）：`Measure_Circle`、`Measure_Opposite_Edges`、`Measure_Row_Spacing`、`Fit_Circle`、`Fit_Segment`<br>单篇升级：`Measure_Longest_Edge_Segment`、`Measure_Longest_Line_Segment`、`Measure_Oriented_Edge_Segment`、`Measure_Parallel_Edges`、`Measure_Outliers`<br>拆自综合测量：`Measure_Point_To_Point`、`Measure_Segment_To_Point`、`Measure_Segment_To_Segment`、`Measure_Circle_To_Point`、`Measure_Circle_To_Segment`<br>总览：`几何元素间距离与角度综合测量专题解析.md` 瘦身 | **清理基线 `E:\` 路径**（`Measure_Circle`/`Measure_Opposite_Edges`/`Measure_Row_Spacing`/`Fit_Circle` 共 7 处！），复核 `Fit_Segment`（`0/37`）；将 5 个综合测量工具拆出独立文档并补齐距离/垂足/切点/角度符号定义几何原理图与 `Tool_State`；核验 `Measure_Longest_Edge_Segment` 等的 Metrology/XLD 原理；迁移阶段 4 `p4_3_*.png` 贴图；全部 15 篇齐备四类图。 |
| **A7a** | **13** | `1` / `0` / `12` | 基线复核+迁平：`Crop_Image`<br>拆自三维高度：`Convert_Disparity_To_Height_Image`、`Level_Surface`、`Remove_Outlier_Pixels`、`Scale_Gray_Range_To_8_Bit`<br>拆自色彩转换：`Get_Color_Channels`、`Invert_Gray_Values`、`Transform_Color_Space`、`Transform_To_Grayscale_Image`<br>拆自几何变换：`Mirror_Image`、`Resize_Image`、`Rotate_Image`、`Zoom_Image`<br>总览：3 篇专题瘦身 | 核验 `Crop_Image`（22 图基线）；拆出 12 篇独立工具文档，逐一复核此前偏简略的 `<type_list>` 声明（例如专项复核 `Get_Color_Channels`/`Invert_Gray_Values` 全像素类型与输出 `byte` 契约、`Convert_Disparity_to_Height_Image_Info` 大小写特例、HSI/HSV/HLS/IHS 转换公式、`Tilt`/`Slant`/平面拟合调平原理、仿射几何与插值核）；归档阶段 8 `p8_1_*` / `p8_4_*` 贴图并补拍 `0/37` 工具。 |
| **A7b** | **14** | `1` / `0` / `13` | 基线复核+归位：`Convert_Region_to_ROI`<br>拆自图像滤镜：`Adapt_Brightness`、`Apply_Gray_Morphology`、`Convert_Pixel_Type`、`Correct_Shading`、`Emphasize_Edges`、`Merge_Images`、`Reduce_Image_Noise`<br>拆自 ROI：`Convert_ROI_to_Region`、`Create_Circle`、`Create_Paraxial_Rectangle`、`Create_Point`、`Create_Rectangle`、`Create_Segment`<br>总览：2 篇专题瘦身 | 复核 `Convert_Region_to_ROI`（`0/37`, 21 图基线）与 `Convert_ROI_to_Region` 双向对称契约；拆出 13 篇独立文档并核验全部 7 个滤镜（`FilterSize2Sigma`、直方图/阴影校正/灰度形态学/多图融合数学原理）与 6 个 ROI 构造的 12 元/参数化 tuple 数据结构（配直观 ROI 几何原理图）；补齐 `Tool_State`、官方手册对账、`0/37` 实拍与四类图。 |
| **A8a** | **11** | `3` / `0` / `8` | 基线复核（清理 `Merge_Regions` 4 处 `E:\` 残留！）：`Apply_Region_Morphology`、`Get_Paraxial_Rectangle_Properties`、`Merge_Regions`<br>拆自后处理专题：`Determine_Data_History`、`Get_Circle_Properties`、`Get_Image_Properties`、`Get_Point_Properties`、`Get_Rectangle_Properties`、`Get_Segment_Properties`、`Sort_Coordinates`、`Transform_Regions`<br>总览：后处理专题瘦身 | 清理 `Merge_Regions.md` 旧路径并复核 3 篇基线（注意 `Merge_Regions`/`Get_Paraxial_Rectangle_Properties` 均为 `0/37`）；拆出 8 篇独立文档，补齐几何属性字段公式（周长/面积/主轴/方向角定义）、`Sort_Coordinates` 排序键规则、`Determine_Data_History` 环形历史状态机与 `Tool_State`；补拍 `0/37` 实机图与四类图。 |
| **A8b** | **12** | `1` / `0` / `11` | 基线复核：`Delay_Execution`<br>拆自概念工具：`Add_Overlay_To_Image`、`Reconstruct_Surface_With_Photometric_Stereo`、`Tile_Images`<br>拆自系统/文件访问：`Get_Execution_Info`、`Read_Region_From_File`、`Write_Region_To_File`<br>拆自旧版：`Read_From_File`、`Write_To_File`、`Write_Image_To_File`、`Read_From_Serial_Interface`、`Write_To_Serial_Interface`<br>总览：概念/系统/旧版 3 篇瘦身 | 复核 `Delay_Execution`（`0/37`）；拆分 11 篇独立文档并对齐 `文件访问/` 独立目录；重点核验 `Get_Execution_Info` 双 `*_Info` 过程特例、光度立体三/四光源法向量重建原理图、`Add_Overlay_To_Image` 叠加渲染链路、`Read/Write_Region_From_File` 格式、以及旧版串口/文件工具的 26.10 弃用说明与现代替代方案（对接 `G2.4` 通信架构）；归档 `p8_2_*`/`p8_3_*` 贴图；串口工具仅拍无硬件配置/报错态。 |
| **A9** | — | 全局收官 | 全 `105` 工具 + `17` 总览 + `22` 通用 + `附录/` + `Group` 容器备注 | 运行全部 5 个自动化校验脚本达 **全绿（0 断链/0 缺图/0 缺类图/0 异机路径/0 虚构算子/0 端口差错）**；复核 `Group`（工具组）官方手册与备注；校验后台无残留 `merlic_creator.exe`/`QtWebEngineProcess.exe`；输出 `附录/全量工具审核差异汇总报告.md`（列出本次审核查出的全部错漏/错译/修复项总账），更新 `walkthrough.md` 并等待用户批准提交。 |

> **阶段核验总数**：`A1(10) + A2(6) + A3(6) + A4(7) + A5(11) + A6(15) + A7a(13) + A7b(14) + A8a(11) + A8b(12) = 105`；基线 `6+1+5+1+1+3+1 = 18`；短单篇 `10+6+4+4+5 = 29`；拆自合并专题 `3+6+5+12+13+8+11 = 58`（`18+29+58 = 105`）。

---

## 5. Verification Plan

### Automated Tests（每阶段结束及 A9 收官强制运行）

所有脚本置于 `C:\Users\dihuge\.gemini\antigravity-cli\brain\3c55cb29-46d8-4e81-bf28-772aff063889\scratch\` 下以只读方式执行（涉及读取 `D:\wt\MVTec\MERLIC-26.10` 文件内容时按需放行）：

```powershell
# 1. 全量工具真值提取与总表对账（确认 105/105 唯一匹配、102 .mvtool 端口 1,267 零遗漏）
pwsh -File scratch\audit_mvtool_matrix.ps1

# 2. 官方双语手册 / quick_info / operators_en_US / tools_zh_CN.qm 映射对账
pwsh -File scratch\audit_manual_and_qi.ps1

# 3. 算子与内部过程符号真实性扫描（拦截拼写错误或虚构 HALCON 算子）
pwsh -File scratch\audit_halcon_symbols.ps1

# 4. 文档结构合规校验（105 篇独立 .md、8 节标题、四类 Mermaid 图、./images/ 贴图、三栏边界）
pwsh -File scratch\audit_doc_compliance.ps1

# 5. 全仓卫生与断链扫描（相对链接、图片文件、孤儿图、围栏闭合、E:\ 残留、敏感信息）
pwsh -File scratch\audit_links_and_assets.ps1
```

**硬放行门槛**：
- `TOOLS_COUNT == 105` 且 `UNIQUE == 105` 且 `ONE_TOOL_ONE_MD == 105`；
- `PORT_MISMATCH == 0`（全部 `1,267` 端口与 `67` 个无 `<docu>` 端口均已归因）；
- `UNKNOWN_HALCON_SYMBOLS == 0`；
- `MISSING_4_DIAGRAMS == 0`（架构图 / 流程图 / 原理图 / 时序图 均齐备）且 `MERMAID_SYNTAX_ERR == 0`；
- `BROKEN_LINKS == 0`、`BROKEN_IMAGES == 0`、`STALE_PATHS == 0`、`FENCE_UNCLOSED == 0`、`LEAKS == 0`；
- `REMAINING_CREATOR == 0`、`REMAINING_WEP == 0`（绝不遗留后台进程）。

### Manual Verification（人工抽检与用户审批点）

- **每阶段完成提交前**：向用户汇报本阶段 **查出的具体错漏与翻译偏差清单**、新增/迁移文件列表、贴图数量及自动化测试结果，经用户确认后再进行本地 `git commit`（不主动 `git push`）。
- **视觉与原理抽检**：每阶段至少抽看 `2–3` 张新采集的 `./images/*.png` 截图（确认清晰无遮挡、与正文参数/耗时一致）以及至少 `1` 篇重点工具的四类 Mermaid 图语义准确性（确认无循环/错连/把推断写成观测事实）。
- **特别关注 `A0` 后与 `A1` 完成后**：作为首轮样板阶段，请重点确认新目录、8 节模板密度与贴图/四类图风格是否符合预期，确认无误后再高速批量推进 `A2–A8b`。
