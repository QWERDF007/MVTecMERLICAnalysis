# Acquire_Image_From_File（从文件获取图像）深度解析

> **工具类别**：采集（Acquisition）｜ **源文件**：[Acquire_Image_From_File.mvtool](file:///D:/wt/MVTec/MERLIC-26.10/tools/Acquire_Image_From_File.mvtool)（`24,266` B，`halcon_version="26.05.0.1"`，`file_version="1.2"`）  
> **推荐场景**：离线开发调试、算法验证与演示示例（生产部署请优先使用 [Image_Source](../图像源/Image_Source.md) + ISM）

---

## 0. 分析基线与证据分级

| 证据类别 | 来源 | 关键发现 |
| :--- | :--- | :--- |
| **明文 `.mvtool` 契约** | `tools\Acquire_Image_From_File.mvtool`（剥离 `<xb>` 加密体后提取完整 `<interface>` 与 `<docu>`） | 共 **`8` 个过程**（5 个公开 + 3 个 `access="local"`），揭示 4 个非标准 UI 辅助回调过程 |
| **翻译包核查** | `D:\wt\MVTec\MERLIC-26.10\tools\tools_zh_CN.qm` | 字符串扫描命中 **`6` 次**（对照 3 个内置工具 `Image_Source`/`Evaluate_Expression`/`Branch_On_Condition` 均为 **`0` 次**），证实本工具走外部 `.mvtool` 本地化路径 |
| **REA `hAcqFile.dll` 静态分析** | `bin\x64-win64\hAcqFile.dll`（`227,856` B，`sha256:e9c5ff162bdb717b...`） | 导出 `FGFlags` (ord `1`) / `FGInit` (ord `2`)（`ev_5f215ca3...`）；导入 `AVIFIL32.dll` (13) + `KERNEL32.dll` (81)（`ev_4ef92d4a...`）；全文件熵 `6.5053`（**未加壳**，`ev_ec16297f...`，末尾 `offset=196,608` 起含 `31,248` B 高熵尾块，仅凭熵值不区分压缩/资源/加密） |
| **真实工程 XML** | `demonstrate_evaluate_expression.mvapp`（`ev_fe507c42...`）等 **`36 / 37`** 个官方示例（`mvapps\` `33/33` + `recipes\` `2/2` + `containers\rte\` `1/1`；仅 `containers\observability\data\observability_measure_distance_segment_circle_calibrated.mvapp` 使用 `Image_Source`） | 观测到 `$MERLICEXAMPLEROOT/...` 路径宏与完整 `<Tool>` 参数序列化 |
| **官方手册** | `Tool_reference\Acquisition\acquire_image_from_file.html` | 18 种支持格式清单与目录循环取图语义 |

> **边界说明 `[观测事实]`**：`<xb>` 加密过程体内具体 HALCON `read_image` 参数及内部循环游标变量（如 `ToolHandle` 成员名）无法静态明文读取，相关内部状态流标注为 `[机制级推断]` 或 `[未知项]`。

---

## 1. 过程矩阵与特殊 UI 辅助回调 `[观测事实]`

不同于仅含主过程与 `_Info` 的普通轻量工具，`Acquire_Image_From_File.mvtool` 包含 **`8` 个过程**，并专门提供给 Creator 文件选择器调用的列表管理与目录探测接口：

| 过程名 | 可见性 | 输入（`ic`） | 输出（`oc` / `oo`） | 职责定位 |
| :--- | :---: | :--- | :--- | :--- |
| `Acquire_Image_From_File` | public | `ToolHandle`, `File_Name` | `oo:Image`, `oc:Current_File_Name` | 主执行：按当前游标读取下一帧图像并返回完整路径 |
| `Acquire_Image_From_File_Info` | public | — | `Version`, `Configuration`, `Training` | 装载时返回元信息（无训练、无 ROI） |
| `Acquire_Image_From_File_Init` | public | `ToolHandle` | `File_Name_Out` | 初始化工具状态与默认示例目录列表 |
| `Acquire_Image_From_File_UpdateParams` | public | `ToolHandle`, `File_Name`, `UpdatedParameterName` | `File_Name_Out` | 路径变更时重建待读取文件序列并重置游标 `[机制级推断]` |
| `Acquire_Image_From_File_ResetToExamplesDir` | public | `ToolHandle`, `File_Name` | `File_Name_Out` | 一键复位至安装自带示例图目录（供 UI 按钮调用） |
| `Acquire_Image_From_File_AddToList` | `local` | `ToolHandle`, `File_Name`, `OldList` | `NewList` | 向工具文件列表追加图像条目 |
| `Acquire_Image_From_File_IsDirectory` | `local` | `ToolHandle`, `File_Name` | `IsDir` | 区分输入是目录还是单/多文件路径 |
| `Acquire_Image_From_File_list_image_files` | `local` | `ToolHandle`, `ImageDirectory`, `Extensions`, `Options` | `ImageFiles` | 复用自 `MVTec Standard Procedures` 的 `list_image_files`，支持 `%HALCONIMAGES%`/`%HALCONROOT%/images` 回退及 `recursive` / `follow_links` / `max_depth 5` 选项 |

> [!WARNING]
> **手册与 `<docu>` 细节差异发现 `[观测事实]`**：  
> - 中文手册 `acquire_image_from_file.html` 声明支持 **`18` 种格式**：`.bmp`, `.gif`, `.hobj`, `.ima`, `.jp2`, `.jpeg`, `.jpg`, `.jxr`, `.pbm`, `.pcx`, `.pgm`, `.png`, `.pnm`, `.ppm`, `.ras`, `.tif`, `.tiff`, `.xwd`。  
> - 而 `.mvtool` 内部 `Acquire_Image_From_File_list_image_files` 的 `<docu><parameters><parameter id="Extensions"><values>` 仅列出了 **`14` 种格式**（缺失 `hobj`、`jp2`、`jxr`、`ras`）——原因是该局部过程沿用了标准 HALCON `list_image_files` 的旧 `<docu>` 注解（且其 `<abstract>` 写明若传 `'default'` 或 `''` 则启用当前 HALCON 支持的全部后缀）。若用户传 `'default'`，`hobj`/`jp2`/`jxr`/`ras` 仍可由底层 HALCON 枚举或直接单文件读取 `[机制级推断]`。

---

## 2. 精确参数与结果契约 `[观测事实]`

| 方向 | 名称 | `base_type` | `sem_type` | `multivalue` | 默认值 / 约束 | 说明 |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| `ic` | `ToolHandle` | `ctrl` (`integer`) | `tool_handle` | — | 宿主注入 | 实例句柄（维护文件列表与帧索引） |
| `ic` | **`File_Name`**（文件名称） | `ctrl` (`string`) | `filename` | **`true`** | `default` | 可填单个文件、文件元组或单个目录路径；支持 `$MERLICEXAMPLEROOT` 宏；UI 提供文件多选对话框与历史目录组合框 |
| `oo` | **`Image`**（图像） | `iconic` | `image` | `false` | `byte, int1, int2, uint2, int4, int8, real`（`multichannel="false"` 注解但实际支持彩图） | 输出当前帧；多页 TIFF 仅读取第 1 页 |
| `oc` | **`Current_File_Name`**（当前文件名称） | `ctrl` (`string`) | `filename` | `false` | 附加结果（默认隐藏） | 当前帧对应的完整文件路径（常连给 `Evaluate_Expression` 提取文件名或分类标签） |
| 宿主 | `Tool_State` | `ctrl` (`mixed`) | `tool_state` | `true` | 基本结果 | `[0; Ok]`（`Me_tr{"context":"Tool_State","text":"Ok"}`）或读图错误 |
| 宿主 | `Processing_Time` | `ctrl` (`double`) | `profiling` | `false` | 附加结果（`hidden="true"`） | 读图与解包耗时（实测示例 `38.568 ms`） |

### 2.1 `merlic_program.xml` 序列化实样 `[观测事实]`

摘自 `demonstrate_evaluate_expression.mvapp`（Tool `#1`）：

```xml
<Tool id="1" name="Acquire_Image_From_File" user_given_name="">
  <CtrlParameter dynamic="false" hidden="false" input_output="input"
                 mixedType="false" multiValue="true" name="File_Name"
                 parameter_group="execute" semType="filename"
                 tupleType="string" user_given_name="">
    <HTuple id="value">
      <value type="string">$MERLICEXAMPLEROOT/images/Processing/Checking/car_fuse</value>
    </HTuple>
    <Range rangeType="noRange" />
  </CtrlParameter>
  <!-- 宿主注入 Processing_Time / Tool_State -->
  <CtrlParameter dynamic="false" hidden="false" input_output="output"
                 mixedType="false" multiValue="false" name="Current_File_Name"
                 parameter_group="execute" semType="filename"
                 tupleType="string" user_given_name="">
    <HTuple id="value">
      <value type="string">$MERLICEXAMPLEROOT/images/Processing/Checking/car_fuse/car_fuse_01.png</value>
    </HTuple>
    <Range rangeType="noRange" />
  </CtrlParameter>
  <IconicParameter dynamic="false" hidden="false" input_output="output"
                   multiValue="false" name="Image" parameter_group="execute"
                   semType="image" user_given_name="" />
  <TriggerParameter hidden="false" input_output="output"
                    name="Default_Trigger" parameter_group="execute" user_given_name="" />
</Tool>
```

### 2.2 实机 UIA / 截图动态核验 `[观测事实]`

在 `adapt_brightness_for_measuring.mvapp` 与 `demonstrate_evaluate_expression.mvapp` 实机 `ToolBoard.Acquire_Image_From_File` 中观测到：
- **主视图与 ROI 工具条**：`MainArea` 加载 **`View::ToolBoardMainAreaGraphics`** → **`Gui::HalconWdg`**，含 `ZoomInButton`/`ZoomOutButton`/`FitImageButton` 与全部 5 个 ROI 工具按钮（`RoiRectAxisButton`/`RoiPointButton`/`RoiLineButton`/`RoiRectangleButton`/`RoiCircleButton`），右侧 `View::ToolBoardMainAreaQuickInfo` 展示内嵌 `QWebEngineView` 帮助。
- **宏展开与实测耗时**：`$MERLICEXAMPLEROOT/...` 实时展开为 `D:\wt\MVTec\MERLIC-26.10\examples\images\Processing\Measuring\engine_part_1`（实测 `26.23 毫秒`）与 `...\car_fuse`（实测 `20.77 毫秒`）；`Tool_State` 显示 **`[0; 确定]`**。

---

## 3. 工作流特性与典型下游编排

1. **序列循环独立性**：在 `Acquire_Image_From_File` 中增删图像文件**不会影响**后续工具已保存的 `Training_Image_*.hobj` 训练样本（因为训练图已独立拷贝进 `.mvapp` 子目录）。
2. **与 [Evaluate_Expression](../../评估/评估表达式/Evaluate_Expression.md) 联动**：典型用法是将附加结果 `Current_File_Name` 输出给表达式工具提取文件名（如 `regexp_match(Current_File_Name, '[^/\\\\]*.png')`）用于报表记录、OK/NG 归档命名或 Frontend 展示。
3. **无 ROI / 无 EasyTouch / 无 `_Train` / 无 `_Finalize` / 无 `_Save`**：只保存路径字符串，不缓存像素到 `.mvapp`。
4. **注意**：`<docu>` 中 `Image` 标了 `<multichannel>false</multichannel>`，但实际官方彩色示例（如 `car_fuse`、`recognize_color_of_cables`）均通过本工具正常读取 RGB 三通道图像，属于 `.mvtool` `<docu>` 注解保守/历史遗留 `[观测事实]`。

> **提示**：若需查看与 3 个硬件采集驱动（`hAcqGenICamTL.dll`、`hAcqGigEVision2.dll`、`hAcqUSB3Vision.dll`）的 REA 导出/导入/熵值横向对比，详见 [Image_Source.md 第 1.2 节](../图像源/Image_Source.md)。`hAcqFile.dll` 是唯一导出 **`FGFlags` + `FGInit`**（而非 `GetTLCallHooks`）且导入 `AVIFIL32.dll`（`AVIFileOpenW` / `AVIStreamGetFrame` 等 13 项 VfW API）的采集驱动 `[观测事实]`。

---

## 4. 证据边界汇总

- **直接观测事实**：8 个过程完整签名、`Extensions` 14 项 vs 手册 18 项差异、`Image` `<multichannel>false</multichannel>` 注解与实测彩图差异、`$MERLICEXAMPLEROOT` 宏及 `demonstrate_evaluate_expression.mvapp` 序列化 XML、`tools_zh_CN.qm` 命中 `6` 次、`hAcqFile.dll` REA 证据（导出 `ev_5f215ca3...`、导入 `ev_4ef92d4a...`、熵 `6.5053` `ev_ec16297f...` 及末尾 `31,248` B 高熵块）。
- **机制级推断**：`_UpdateParams` 内部重建文件序列并重置帧游标、`default` 扩展名委托 HALCON 原生后缀表覆盖全部 18 种格式、`hAcqFile.dll` 负责支撑文件与 AVI 视频读取后端。
- **未知项**：`<xb>` 加密体内 `ToolHandle` 维护游标的精确成员键名、“遇到损坏图像文件时是跳过还是报错中断”的分支细节、以及 `hAcqFile.dll` 末尾 `31,248` B 高熵尾块的具体数据性质（当前主机未配置反编译/签名解包查看器）。
