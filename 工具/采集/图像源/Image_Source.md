# Image_Source（图像源）深度解析

> **工具类别**：采集（Acquisition）｜ **实现形态**：**Creator 内置工具（无独立 `.mvtool` 文件）**  
> **推荐场景**：生产部署与 `MERLIC RTE` 流程集成（通过 `MERLIC Image Source Manager, ISM` 统一管理相机、文件目录与外围设备）  
> **对照工具**：[Acquire_Image_From_File（从文件获取图像）](../从文件获取图像/Acquire_Image_From_File.md)（测试/示例离线取图）

---

## 0. 分析基线与证据分级

| 证据类别 | 采集来源 | 核验结论 |
| :--- | :--- | :--- |
| **安装目录与翻译包核查** | `D:\wt\MVTec\MERLIC-26.10\tools\`、`tools_zh_CN.qm` | 全量 `102` 个 `.mvtool` 中**不存在** `Image_Source.mvtool`；`tools_zh_CN.qm` 命中 **`0` 次**，进一步证实属 Creator 宿主内置节点 |
| **示例工程全量扫描** | `examples\` 下全部 `37` 个 `.mvapp`（`mvapps\` 33 + `recipes\` 2 + `containers\` 2） | **`1 / 37` 个**示例实际包含 **`<Tool name="Image_Source">`**（`containers\observability\data\observability_measure_distance_segment_circle_calibrated.mvapp`，Tool `#10`）；其余 **`36 / 37`** 均改用 `Acquire_Image_From_File`（注：`RuntimeGUI` 中的 `ImageSource` 命中均属 `backgroundImageSource` 属性） |
| **REA 归档内容寻址清查** | `observability_measure_distance_segment_circle_calibrated.mvapp`（`628,868` B，`sha256:19d5864ffe899127...`） | `inspect_artifact`: `ev_77651663...`（摘要 `ev_f0e29b74...`，节点 `ev_3b74adba...`，条目 `ev_80613a18...`）— `9` 条目（7 文件 / 2 目录）→ `9` 唯一 SHA-256 节点、`0` 冲突；**无 `Image_Source` 专属子目录**（证实不内嵌相机配置或图像缓存） |
| **官方手册** | `Tool_reference\Acquisition\image_source.html`、`Image_acquisition\basic_ism_terms.html`、`Creator\User_interface_creator\image_source_configuration.html` | 参数/结果契约、ISM 配置生命周期、帧 ID 行为、硬件触发与采集序列规则 |
| **REA 4 大采集驱动分析** | `hAcqFile.dll`, `hAcqGenICamTL.dll`, `hAcqGigEVision2.dll`, `hAcqUSB3Vision.dll`（详见第 1.2 节 Evidence 表） | 4 个驱动全部**未加壳**（熵 `6.09–6.51`），严格遵循 HALCON Framegrabber 统一导出 ABI（`FGInit` + `FGFlags` / `GetTLCallHooks`） |

---

## 1. 核心架构定位：与 ISM 解耦的“采集接收端”

`Image_Source` 工具本身**不保存相机参数、IP 地址或目录路径**，它只是 `MERLIC Image Source Manager (ISM)`（在 `MERLIC RTE Setup -> 图像源` 配置）与 `.mvapp` 工具流之间的解耦接口：

```mermaid
flowchart LR
    subgraph RTE_Setup["MERLIC RTE Setup (独立进程 / 图像源选项卡)"]
        CFG["活动图像源配置 (Active Config)<br/>• 共享配置 (Shared) / RTE 启动配置<br/>• MVApp 特定配置 (绑定单个 MVApp)"]
        DEV["图像源设备<br/>• 相机 (GigEVision2 / USB3 Vision / GenICamTL)<br/>• 图像文件目录 (hAcqFile)<br/>• 外围设备 (灯光/镜头控制器 — 不可被本工具选出)"]
        SEQ["采集序列 (Acquisition Sequence)<br/>基本序列 / 托管序列 / 自定义序列"]
        CFG --> DEV
        CFG --> SEQ
    end

    subgraph Creator["MERLIC Creator / RTE 内部执行周期"]
        ACQ["周期第 1 阶段: 并行预采集<br/>从活动配置中<b>所有</b>图像源取图<br/>(无论是否被本工具选中)"]
        TOOL["Image_Source 工具节点<br/>按 Image_Source_Name 挑选对应帧"]
        DOWN["下游视觉工具链"]
        ACQ --> TOOL --> DOWN
    end

    RTE_Setup -. "MeRemoteConfig / ISM 状态" .-> ACQ
```

### 1.1 关键执行行为 `[观测事实]`

1. **全量预采集原则**：每次执行 MVApp 时，MERLIC 会先从**当前活动配置定义的所有图像源**采集图像，即便某个源没有被任何 `Image_Source` 工具选中。因此**无关慢速图像源会直接拖慢整体周期**（可通过附加结果 `Total_Acquisition_Time` 与 `Acquisition_Time` 差值诊断）。
2. **多源与多帧机制**：
   - 同一 MVApp 可放置多个 `Image_Source` 工具分别接收多台相机图像（多相机采集同步启动）。
   - 若同一图像源需在**单次迭代**内输出多张图，须启用**采集序列**；此时下拉菜单 `Image_Source_Name` 列出的不再是设备名，而是序列中每个 `AcquireImage` 操作定义的唯一 `ImageName`。
3. **非图像外围设备屏蔽**：若在 ISM 中将某设备（如灯光控制器）设为“不采集图像”，它将不会出现在 `Image_Source_Name` 下拉列表中。
4. **配置激活规则**：同一 MERLIC 实例同时**仅允许一个**图像源配置处于活动状态；加载绑定了 `MVApp 特定配置` 的应用时会自动激活它，否则沿用上次会话的活动配置。

### 1.2 底层 4 大 `hAcq*.dll` 采集驱动 REA 静态解剖 `[观测事实]`

| 驱动 DLL | 大小 / SHA-256 前缀 | 熵值（Evidence ID） | 导出表（Evidence ID） | 关键非 CRT 导入（Evidence ID） | 技术定位 |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **`hAcqFile.dll`** | 227,856 B / `e9c5ff162bdb...` | `6.5053` (`ev_ec16297f...`) | `FGFlags`, `FGInit` (`ev_5f215ca3...`) | `AVIFIL32.dll` (13: `AVIFileOpenW`, `AVIStreamGetFrame` 等), `KERNEL32.dll` (81) (`ev_4ef92d4a...`) | 文件与 AVI 视频流（VfW）采集 |
| **`hAcqGenICamTL.dll`** | 3,330,936 B / `190be8b8e2cc...` | `6.1541` (`ev_9adb3fbc...`) | `FGInit`, `GetTLCallHooks` (`ev_791d1d77...`) | 仅 `KERNEL32.dll` (103) (`ev_67faf62a...`) | 纯动态 GenTL `.cti` 传输层加载器 |
| **`hAcqGigEVision2.dll`** | 5,507,960 B / `eb949644b66e...` | `6.0873` (`ev_7758fdbd...`) | `FGInit`, `GetTLCallHooks` (`ev_40809ce6...`) | `IPHLPAPI.DLL` (6: `IcmpSendEcho`, `GetAdaptersInfo`, `GetIpNetTable`), `WS2_32.dll` (27: `WSASocketW`, `WSAPoll`, `WSAIoctl`), `ADVAPI32.dll` (3) (`ev_92e25e31...`) | 原生 GigE Vision GVCP/GVSP 网络协议栈 |
| **`hAcqUSB3Vision.dll`** | 4,889,976 B / `5d8799120f2c...` | `6.1066` (`ev_ed5052b9...`) | `FGInit`, `GetTLCallHooks` (`ev_4192fd04...`) | **`libusb-1.0.dll` (60: 异步 bulk/interrupt/control 传输)**, `SHELL32.dll::ShellExecuteExA` (`ev_024f1127...`) | 基于 libusb 的 USB3 Vision 栈（`ShellExecuteExA` 推断用于拉起 `hAcqUSB3VisionElevate.exe` 提权安装驱动 `[机制级推断]`） |

> **关键架构观察 `[观测事实]`**：全部 3 个硬件采集驱动均实现统一 ABI **`FGInit` + `GetTLCallHooks`**（GenTL 回调挂钩），仅文件驱动导出 **`FGInit` + `FGFlags`**，证明 HALCON / MERLIC 采集层对所有相机总线实现了统一的插件契约。

---

## 2. 参数与结果接口全景 `[观测事实]`

> 注：由于 `Image_Source` 为内置工具且无 `.mvtool` `<interface>`，下表依据官方 `image_source.html` 与 Creator 宿主通用注入机制整理。

### 2.1 输入参数

| 参数名（中文） | 分组 | 类型与语义 | 行为说明 |
| :--- | :--- | :--- | :--- |
| **`Image_Source_Name`**（图像源名称） | 基本参数 | 下拉枚举（字符串） | 默认选中活动配置的第一个图像源；仅列出当前活动配置且允许采集图像的源（或活动采集序列的 `ImageName`）。 |

### 2.2 输出结果

| 结果名（中文） | 分组 | 单位 / 语义 | 行为说明 |
| :--- | :--- | :--- | :--- |
| **`Image`**（图像） | 基本结果 | `image`（最大 `32768×32768`） | 当前选定图像源采集的帧；源无效或缺失时输出预设“错误提示图像”（Invalid Source）。 |
| **`Used_Source`**（使用的来源） | 基本结果 | `string` | 文件源返回**完整图像文件名与路径**；相机源返回**唯一相机名称**。 |
| **`Tool_State`**（工具状态） | 基本结果（宿主注入） | `tool_state` | `[0; Ok]` 或采集失败警告/错误码。 |
| **`Frame_ID`**（帧 ID） | 其他结果（默认隐藏） | `integer` / 空 | 仅相机源有效，文件源为空。起点取决于驱动（GigEVision2 / USB3 Vision 为 `0` 或 `1`）；**单步执行时每次迭代重置**；使用多帧采集序列时同周期各帧 ID 不同。 |
| **`Acquisition_Time`**（采集时间） | 其他结果（默认隐藏） | `double`（ms） | **仅当前所选 `Image_Source_Name`** 的采集耗时，同步显示于 Creator 状态栏。 |
| **`Total_Acquisition_Time`**（总采集时间） | 其他结果（默认隐藏） | `double`（ms） | **活动配置下所有图像源**的总采集耗时；仅在显式执行 MVApp 时有值（启动/激活配置时为空）。 |
| **`Processing_Time`**（处理时间） | 其他结果（默认隐藏） | `double`（ms） | 工具节点自身执行耗时（宿主注入）。 |

> [!TIP]
> **实时预览干扰提醒 `[观测事实]`**：若在 `MERLIC RTE Setup` 中同时开启了“实时图像模式（Live）”，`Acquisition_Time` 与 `Total_Acquisition_Time` 数值可能失真，性能剖析时必须先关闭实时图像模式。

### 2.3 `merlic_program.xml` 实测序列化样本 `[观测事实]`

摘自 `examples\containers\observability\data\observability_measure_distance_segment_circle_calibrated.mvapp`（Tool `#10`，`ev_77651663...`）：

```xml
<Tool id="10" name="Image_Source" user_given_name="">
  <CtrlParameter dynamic="false" hidden="false" input_output="input"
                 mixedType="false" multiValue="false" name="Image_Source_Name"
                 parameter_group="execute" semType="camera" tupleType="string" user_given_name="">
    <HTuple id="value"><value type="string">images</value></HTuple>
    <Range rangeType="noRange"/>
  </CtrlParameter>
  <CtrlParameter dynamic="false" hidden="false" input_output="output"
                 mixedType="false" multiValue="false" name="Used_Source"
                 parameter_group="execute" semType="string" tupleType="string" user_given_name="">
    <HTuple id="value"/><Range rangeType="noRange"/>
  </CtrlParameter>
  <!-- Frame_ID: long, setRange [-1000000..1000000], hidden="true" -->
  <!-- Acquisition_Time / Total_Acquisition_Time: double, setRange [-1000000..1000000], hidden="true" -->
  <!-- Processing_Time: profiling/double, hidden="true", 样本值 0.181 -->
  <CtrlParameter dynamic="false" hidden="false" input_output="output"
                 mixedType="true" multiValue="true" name="Tool_State"
                 parameter_group="execute" semType="tool_state" tupleType="mixed" user_given_name="">
    <HTuple id="value">
      <value type="int">1</value>
      <value type="string">Me_tr{"context":"Tool_State","text":"Could not find any active image sources. Please activate a configuration in the \"Image Sources\" tab of MERLIC RTE Setup. Please refer to the MERLIC documentation for more detailed information."}</value>
    </HTuple>
    <Range rangeType="noRange"/>
  </CtrlParameter>
  <IconicParameter dynamic="false" hidden="false" input_output="output"
                   multiValue="false" name="Image" parameter_group="execute" semType="image" user_given_name=""/>
  <TriggerParameter hidden="false" input_output="output"
                    name="Default_Trigger" parameter_group="execute" user_given_name=""/>
</Tool>
```

实测要点：
- `Image_Source_Name` 的语义类型为 **`semType="camera"`**（区分于 `Acquire_Image_From_File` 的 `filename`），示例值 `"images"` 仅引用 ISM 配置项名称。
- **`Frame_ID`、`Acquisition_Time`、`Total_Acquisition_Time`** 三个默认隐藏结果均声明了静态占位范围 **`[-1000000..1000000]`**。
- 当未激活任何 ISM 配置时，`Tool_State` 记录错误码 **`1`** 及 `Me_tr{"context":"Tool_State",...}` 国际化提示串（而非直接崩溃）。

### 2.4 实机 UIA / 截图与运行日志动态核验 `[观测事实]`

启动 `merlic_creator.exe` 打开空白工程（PID `20664`）及 `observability_measure_distance_segment_circle_calibrated.mvapp`（PID `4796`）实测：
- **新建空白 MVApp 默认即插入 `Image_Source` 节点**（`ToolBoard.Image_Source`），左侧竖排标签下紧跟琥珀色 **`ErrorButton`**，状态栏 `ProfilingStatusBar` 耗时分别为 `2.46 毫秒`（空白工程）/ `0.17 毫秒`（示例工程）。
- **专属无 ROI 主视图**：`MainArea` 加载 **`View::ToolBoardMainAreaImageSource`**（仅含缩放、`适应图像`、`OpenImageSourceConfigurationButton` 与 **`View::ImageSourceConfigurationHelpWidget`** `打开图像源配置...` 引导界面，**无 ROI 绘制工具条**）。
- **连接器与实测错误态**：`TopArea` 的 `Image_Source_Name` 实测绑定 **`View::ParameterQuickEdit`**（`ParameterQuickDecrease`/`Increase`，用于快速切换图像源），显示 `"images"`；`BottomArea` 显示 `Used_Source`（空）与 `Tool_State` **`[1; 无法找到任何活动的...]`**，底部连接区实测渲染了全部 **`6` 条**下游 `Image` 连线。
- **运行日志实证（`merlic_creator_2026-12-25_11-14-19_4796_000.log`）**：
  - `ISM` 启动时加载的正是第 1.2 节 REA 取证的 4 个驱动：`File` (`24.11.8`)、`GenICamTL` (`24.11.24`)、`GigEVision2` (`24.11.24`)、`USB3Vision` (`24.11.28`)；
  - `Server` 监听 **`unix:///C:/ProgramData/MERLIC_dihuge/me-<instance-uuid>`**（UDS 本地套接字）；
  - `D3D11` 枚举 `NVIDIA GeForce RTX 4080`；
  - 加载工程时 `ISM` 记录 `ERROR: A configuration "" does not exist`，随后 `Tool.Image_Source` 在两个工作线程（`#0x00004d38` / `#0x00003ad0`）输出同名 `WARNING`。

---

## 3. 硬件触发、目录边界与 `Image_Source` vs `Acquire_Image_From_File`

### 3.1 触发模式与首帧行为 `[观测事实]`
- **软件触发**：Creator 点击 `F6`/`F5`、Frontend、RTE 或通信插件（`StartSingleJob` / `StartContinuous`）下发触发信号。
- **硬件触发**：须在执行启动、MERLIC 发出 `JobStarted` 事件之后、超时时间到达之前输入硬件触发脉冲。加载 MVApp 后尚未收到触发时，窗口显示黑屏（或同一实例上次相同配置的缓存帧）。
- **自由运行**：相机以最大帧率采集，可能出现丢帧或处理旧帧风险，官方推荐生产改用软件触发。

### 3.2 目录与图像文件限制 `[观测事实]`
- **动态增删**：文件目录源在选定后，运行期**新增**的文件会被忽略；运行期**删除**的文件会在轮询到时输出无效图像。
- **多页文件**：多页 TIFF 等含子图文件**仅读取第 1 页**（建议用单页图像）。
- **支持格式（18 种）**：`.bmp`, `.gif`, `.hobj`, `.ima`, `.jp2`, `.jpeg`, `.jpg`, `.jxr`, `.pbm`, `.pcx`, `.pgm`, `.png`, `.pnm`, `.ppm`, `.ras`, `.tif`, `.tiff`, `.xwd`。

### 3.3 与 `Acquire_Image_From_File` 核心对比

| 对比维度 | `Image_Source`（内置） | `Acquire_Image_From_File`（`.mvtool`） |
| :--- | :--- | :--- |
| **配置归属** | 独立于 MVApp（保存在 ISM，跨 MVApp 共享或专属绑定） | **内嵌在 `.mvapp` 内**（不可跨工程复用） |
| **设备支持** | 相机 + 文件目录 + 采集序列 + 外围设备联动 | 仅本地单图 / 多图 / 目录 |
| **耗时/帧号诊断** | 含 `Frame_ID`, `Acquisition_Time`, `Total_Acquisition_Time` | 仅含 `Current_File_Name`, `Processing_Time` |
| **推荐阶段** | 产线部署、`MERLIC RTE` | 开发调试、离线验证、官方示例 |

---

## 4. 证据边界汇总

- **直接观测事实**：无 `.mvtool` 文件且 `tools_zh_CN.qm` 命中 `0` 次；全部 `37` 个官方示例 `.mvapp` 中 **`1` 个**（`observability_measure_distance_segment_circle_calibrated.mvapp`，REA `ev_77651663...`）真实包含 `<Tool id="10" name="Image_Source">` XML（含 `semType="camera"`、隐藏统计槽 `setRange [-1000000..1000000]`、`Tool_State` 错误码 `1` 的 `Me_tr` 串且无工具子目录），其余 `36` 个均使用 `Acquire_Image_From_File`；全部参数/结果语义与 `Frame_ID`/预采集/实时模式注意事项；底层 4 个 `hAcq*.dll` 采集驱动 REA 静态证据。
- **机制级推断**：Creator 通过内部 ISM/HDevEngine 宿主桥接层在工具图执行前完成批量帧抓取，再按 `Image_Source_Name` 分发给对应 `Image_Source` 节点；`hAcqUSB3Vision.dll::ShellExecuteExA` 用于拉起提权辅助进程安装 USB3 驱动。
- **未知项**：`Image_Source` 节点在已连接真实相机（运行态 `Tool_State=[0; Ok]`）时的 `Frame_ID`/`Acquisition_Time`/`Total_Acquisition_Time` 实时填充细节，以及 `merlic_creator.exe` 与 ISM 的进程间协议细节（留待阶段 3 `G2.4`）。
