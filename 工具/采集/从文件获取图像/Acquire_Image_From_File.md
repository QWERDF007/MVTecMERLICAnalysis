# `Acquire_Image_From_File`（从文件获取图像）逆向分析与技术说明

> **工具源文件**：`Acquire_Image_From_File.mvtool`（`24,266` B，SHA-256 `8c1a1e64e7a102e1e2c47ca6cd1474e0bb0df665f3d02702da2a68ecc220d293`，`halcon_version="26.05.0.1"`，`8` 个过程，全部 `<xb>` 加密体未解密）  
> **官方示例命中**：**`36 / 37`**（仅 `observability_measure_distance_segment_circle_calibrated.mvapp` 改用 `Image_Source`）｜**所属分类**：采集（Acquisition）  
> **对照工具**：[Image_Source.md](../图像源/Image_Source.md)（生产部署推荐）

---

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 XML 含 `8` 个过程（`5` public + `3` local）与 `4` 个主过程端口（`io=0, oo=1, ic=2, oc=1`，`<docu>` 参数 `4/4` 完整）；`tools_zh_CN.qm` 上下文含 `5` 条词条（全文检索命中 `6` 次）。
  - 底层文件采集库 `hAcqFile.dll`（`227,856` B，SHA-256 `e9c5ff162bdb717b...`）已完成 REA 静态取证（[REA与实机取证台账.md](../../../附录/REA与实机取证台账.md)）：导出 `FGFlags`/`FGInit`（`ev_5f215ca3...`），导入 `AVIFIL32.dll` (13) + `KERNEL32.dll` (81)（`ev_4ef92d4a...`），熵 `6.5053` 未加壳（`ev_ec16297f...`）。
  - 复用阶段 1 REA 归档：`demonstrate_evaluate_expression.mvapp`（`ev_fe507c42...`）、`adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）。
  - 官方手册 `acquire_image_from_file.html`（EN/ZH）与 `quick_info/zh-cn` 均已逐项核对；抓出 **手册例表漏列 `3` 份示例且存在 `2` 处文件名拼写错误**。
- **`[机制级推断]`**：主执行体通过 `read_image`（经 REA `halconcpp.dll` `ev_e6de4b7c...` 核验 `ReadImage` 存在）按 `ToolHandle` 内维护的文件列表循环递增游标；`_UpdateParams` 在路径变更时重建序列并复位索引。
- **`[未知项]`**：`8` 段 `<xb>` 过程体未解密；`ToolHandle` 内部游标键名、遇到损坏图像文件时是跳过还是报错中断、`hAcqFile.dll` 末尾 `31,248` B 高熵块性质均保持未知。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染文件选择对话框与历史目录组合框、展开 `$MERLICEXAMPLEROOT` 宏、注入 `Tool_State` 与 `Processing_Time` |
| **引擎桥接层** | `hdevenginecpp.dll` | 调度 `.mvtool` 内 `8` 个过程（含 UI 按钮调用的 `_ResetToExamplesDir`） |
| **工具层** | `Acquire_Image_From_File.mvtool` | 区分目录/文件列表、递归枚举图像文件、维护循环帧游标、输出当前帧与路径 |
| **底层算子/IO** | `halconcpp.dll` / `halcon.dll` / `hAcqFile.dll` | 执行图像解码（`18` 种静态格式与多页 TIFF 首页提取） |

#### 图 ①：架构图（离线取图三层协作）

```mermaid
flowchart LR
    UI["Creator 文件选择器 / 路径宏 ($MERLICEXAMPLEROOT)"] --> HOST["merlic_creator.exe / merlic_rte.exe"]
    HOST --> HDEV["hdevenginecpp.dll"]
    HDEV --> MVT["Acquire_Image_From_File.mvtool (8 过程)"]
    MVT --> LOCAL["_IsDirectory / _AddToList / _list_image_files"]
    MVT --> HAL["halconcpp.dll (ReadImage) / hAcqFile.dll (FGFlags+FGInit)"]
    HAL --> OUT["Image + Current_File_Name"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

**在开发调试与示例工程中，按单文件、多文件列表或目录循环读取图像帧并输出完整路径 `Current_File_Name`；配置直接内嵌于 `.mvapp`，不依赖外部 ISM。**

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`adapt_brightness_for_measuring.mvapp` 目录灰度图模式

![Acquire_Image_From_File 目录模式读取灰度发动机图像](./images/01_dir_gray_engine.png)

#### 图 2：`demonstrate_evaluate_expression.mvapp` 目录彩图模式（证明支持 RGB）

![Acquire_Image_From_File 读取彩色 RGB 保险丝图像](./images/02_dir_rgb_fuses.png)

#### 图 3：`calibrate_for_ruler_simple.mvapp` 单文件模式与左侧「图像源配置」Dock 对照

![Acquire_Image_From_File 单文件模式与未激活 ISM 面板对照](./images/03_single_file_ruler.png)

观察要点：
- 图 1 实测 `engine_part_1` 目录展开（`26.23 ms`，`Tool_State=[0; 确定]`），输出 `Current_File_Name` 供下游使用；
- 图 2 实证本工具正常输出 **3 通道 RGB 彩图**（`car_fuse`，`20.77 ms`），与 `.mvtool` `<docu>` 保守标注 `multichannel="false"` 形成明确对照；
- 图 3 实证右侧 QuickInfo 标题为 **`从文件加载图像`**，与左侧工具标题 `从文件获取图像` 存在细微用词差异；左侧 ISM Dock 显示 `活动配置：<无>` 也不影响本工具正常执行。

### 2.3 核心约束、路径解析与关键参数机理

#### 图 ②：原理图（输入路径分派与循环游标模型）

```mermaid
flowchart LR
    IN["File_Name (string, multivalue=true)"] --> MACRO["环境变量 / 宏展开 ($MERLICEXAMPLEROOT)"]
    MACRO --> KIND{"单文件 / 文件列表 / 目录?"}
    KIND -- "目录" --> LIST["_list_image_files (recursive / follow_links / max_depth=5)"]
    KIND -- "单/多文件" --> ADD["_AddToList 校验追加"]
    LIST --> RING["循环帧队列 [0..N-1] (游标存 ToolHandle)"]
    ADD --> RING
    RING --> CUR["读取 idx 帧 -> 输出 Image + Current_File_Name; idx=(idx+1)%N"]
```

- **训练图像独立性**：在 `Acquire_Image_From_File` 中增删图像列表**不影响**下游工具已固化的 `Training_Image_*.hobj` 样本（已拷入 `.mvapp` 子目录）。
- **多页文件限制**：多页 TIFF 等含子图文件**仅读取第 1 页**。
- **`Extensions` 差异**：`_list_image_files` 旧 `<docu>` `<values>` 仅列 `14` 种格式（缺 `hobj`/`jp2`/`jxr`/`ras`），但摘要注明传 `'default'` 或 `''` 时使用 HALCON 全部支持后缀（手册列 **`18` 种**）。

### 2.4 算法流程推演

#### 图 ③：流程图（参数刷新与主执行分支）

```mermaid
flowchart TD
    S["触发执行"] --> EMPTY{"File_Name 为空?"}
    EMPTY -- "是" --> E1["Tool_State 报错: 未指定图像文件或目录"]
    EMPTY -- "否" --> EXIST{"目标文件 / 目录存在?"}
    EXIST -- "否" --> E2["Tool_State 报错: 文件不存在"]
    EXIST -- "是" --> READ["按游标读取当前帧 (推断 ReadImage)"]
    READ --> MULTI{"是否多页文件?"}
    MULTI -- "是" --> WARN["提示仅加载第一幅 + 输出首页"]
    MULTI -- "否" --> OK["输出 Image / Current_File_Name + Tool_State=[0; 确定]"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `8` 个过程签名全集 `[观测事实]`

| # | 过程名 | 访问级别 | `io` / `oo` | `ic` | `oc` | 职责定位 |
| :-: | :--- | :---: | :--- | :--- | :--- | :--- |
| 1 | `Acquire_Image_From_File` | `public` | `oo:Image` | `ToolHandle, File_Name` | `Current_File_Name` | 主执行：读当前游标帧 |
| 2 | `Acquire_Image_From_File_Info` | `public` | — | — | `Version, Configuration, Training` | 返回元信息（无 ROI/训练） |
| 3 | `Acquire_Image_From_File_Init` | `public` | — | `ToolHandle` | `File_Name_Out` | 初始化句柄与默认示例目录 |
| 4 | `Acquire_Image_From_File_UpdateParams` | `public` | — | `ToolHandle, File_Name, UpdatedParameterName` | `File_Name_Out` | 路径变更时刷新序列与游标 |
| 5 | `Acquire_Image_From_File_ResetToExamplesDir` | `public` | — | `ToolHandle, File_Name` | `File_Name_Out` | UI 复位至示例图目录 |
| 6 | `Acquire_Image_From_File_AddToList` | `local` | — | `ToolHandle, File_Name, OldList` | `NewList` | 追加文件列表项 |
| 7 | `Acquire_Image_From_File_IsDirectory` | `local` | — | `ToolHandle, File_Name` | `IsDir` | 判断目录 vs 文件 |
| 8 | `Acquire_Image_From_File_list_image_files` | `local` | — | `ToolHandle, ImageDirectory, Extensions, Options` | `ImageFiles` | 枚举目录内图像文件 |

### 3.2 主过程输入输出端口全矩阵（`<docu>` `4/4` 全对齐） `[观测事实]`

| 方向 | 端口名（QM 中文名） | `base_type` / `sem_type` | `multivalue` | 默认值 / `type_list` | 说明 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| `ic` | `ToolHandle`（`ToolHandle`） | `ctrl` / `tool_handle` | — | `integer` | 实例句柄 |
| `ic` | `File_Name`（`文件名称`） | `ctrl` / `filename` | **`true`** | `default` / `string` | 单文件、多文件元组或目录路径 |
| `oo` | `Image`（`图像`） | `iconic` / `image` | `false` | `byte..real`（`multichannel="false"` 保守注解） | 输出图像帧 |
| `oc` | `Current_File_Name`（`当前文件名称`） | `ctrl` / `filename` | `false` | `string`（默认隐藏） | 当前帧完整路径 |
| 宿主 | `Tool_State` / `Processing_Time` | `mixed` / `double` | `true` / `false` | — | 宿主注入 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（装载、选路径、单步循环执行）

```mermaid
sequenceDiagram
    participant C as merlic_creator.exe
    participant T as Acquire_Image_From_File.mvtool
    participant L as _IsDirectory / _list_image_files
    participant H as halconcpp.dll (ReadImage)

    C->>T: _Info()
    T-->>C: Version / Configuration / Training=0
    C->>T: _Init(ToolHandle)
    T-->>C: File_Name_Out (默认示例目录)
    opt 用户更改 File_Name 或点击复位
        C->>T: _UpdateParams / _ResetToExamplesDir
        T->>L: 判别目录并重建图像序列
        L-->>T: ImageFiles
        T-->>C: File_Name_Out
    end
    loop 每次 F6 / F5 迭代
        C->>T: Acquire_Image_From_File(ToolHandle, File_Name)
        T->>H: 读取当前索引图像 (推断)
        H-->>T: Image
        T-->>C: Image / Current_File_Name / Tool_State
    end
```

---

## 4. 特殊机制与模式对比

- **无 `_Train`、无 `_Finalize`、无 `_Load`/`_Save`、无 EasyTouch**：纯路径驱动工具，不向 `.mvapp` 写入图像缓存。
- **典型下游胶水模式**：把 `Current_File_Name` 连入 [Evaluate_Expression.md](../../评估/评估表达式/Evaluate_Expression.md) 提取文件名（如 `regexp_match(Current_File_Name, '[^/\\\\]*.png')`）用于分类统计与报表命名。

---

## 5. 官方示例工程拆解 `[观测事实]`

在 `demonstrate_evaluate_expression.mvapp`（Tool `#1`，REA `ev_fe507c42...`）中，`File_Name` 存 `$MERLICEXAMPLEROOT/images/Processing/Checking/car_fuse`，`Current_File_Name` 存档值为 `.../car_fuse_01.png`，XML 存档耗时 `38.568 ms`（实机 `20.77 ms`），底部并行扇出至 `Check_Presence_With_Gray_Features`、`Recognize_Color` 与 `Evaluate_Expression`（`Get image name`）。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子校验（REA `halconcpp.dll` `ev_e6de4b7c...`） `[观测事实]`

| 候选算子 | `operators_en_US.key` | `halconcpp.dll` 导出 | 说明 |
| :--- | :---: | :---: | :--- |
| `read_image` | `True` | `ReadImage` (`True`) | 核心图像读取 `[机制级推断]` |

### 6.2 `manual/en-us`、`manual/zh-cn`、`quick_info/zh-cn` 与 `.mvtool <docu>` 对账

| 核对维度 | 发现的差异 / 瑕疵 | 实证来源 |
| :--- | :--- | :--- |
| **标题用词** | 工具名与手册为 `从文件获取图像`，`quick_info` 副标题为 **`从文件加载图像`** | 图 3 右侧实机核验 |
| **格式数注解** | 手册声明 `18` 种；内部 `_list_image_files` `<docu>` 仅列 `14` 种（缺 `hobj`/`jp2`/`jxr`/`ras`） | `.mvtool` XML |
| **彩图注解** | `.mvtool` `<docu>` `multichannel="false"`，实际示例正常读取 3 通道 RGB 彩图 | 图 2 实机核验 |
| **手册示例列表错漏** | `zh-cn` 手册仅列 `33` 份示例（漏列 `2` 份 `recipes\` + `1` 份 `containers\rte\`，实为 **`36/37`**）；且 `check_correct_filling_on_3d_height_images.mvapp`（实为 `in`）与 `read_text_in_3d_height_image.mvapp`（实为 `images`）拼写有误 | 扫描 `examples\` 全量核实 |
| **26.10 `release_notes.html`** | `0` 处直接变更 | `audit_manual_map.json` |

---

## 7. 排错指南（`Tool_State`）、边界与最佳实践

以下错误文案直接核验自 `tools\tools_zh_CN.qm`（上下文 `Tool_State`） `[观测事实]`：

| 英文源串 | 中文 `Tool_State` 文案 | 触发场景与建议 |
| :--- | :--- | :--- |
| `No image file or directory specified` | `未指定图像文件或目录` | `File_Name` 为空；检查宏与路径 |
| `File does not exist: '%1'` | `文件不存在：“%1”` | 路径移动/拼错/宏未展开 |
| `Could not open file: '%1'` | `无法打开文件： '%1'` | 权限不足、格式损坏或被独占占用 |
| `The file '%1'contains multiple images - only the first one is loaded` | `文件“%1”包含多幅图像 - 仅加载第一幅` | 多页 TIFF 警告（注英文源串 `'%1'contains` 缺空格） |

- **最佳实践**：仅在离线调试与演示中使用；切入产线或需接入 `MERLIC RTE` / 硬件触发 / 监控采集耗时时，迁移至 [Image_Source.md](../图像源/Image_Source.md)。
