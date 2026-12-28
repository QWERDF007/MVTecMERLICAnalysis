# `Image_Source`（图像源）逆向分析与技术说明

> **工具源文件**：**Creator 内置工具（无 `.mvtool` 文件，`tools_zh_CN.qm` 命中 `0` 次）**｜**所属分类**：采集（Acquisition）  
> **官方示例命中**：**`1 / 37`**（`examples\containers\observability\data\observability_measure_distance_segment_circle_calibrated.mvapp`，Tool `#10`）  
> **对照工具**：[Acquire_Image_From_File.md](../从文件获取图像/Acquire_Image_From_File.md)（离线调试/示例取图）｜**架构专题**：[图像源配置与26.10通信架构深度解析.md](../../../通用/图像源配置与26.10通信架构深度解析.md)

---

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - 安装目录全部 `102` 个 `.mvtool` 中无 `Image_Source.mvtool`，`tools_zh_CN.qm` 命中 `0` 次；`observability_measure_distance_segment_circle_calibrated.mvapp`（`628,868` B，REA `ev_77651663...` / summary `ev_f0e29b74...`）含 `<Tool id="10" name="Image_Source">` 且无工具子目录。
  - `4` 个图像采集驱动与 `4` 个 I/O 驱动均已完成 REA `inspect_native_exports` 静态取证（台账见 [REA与实机取证台账.md](../../../附录/REA与实机取证台账.md)）：`hAcqFile.dll`（`ev_5f215ca3...`）、`hAcqGenICamTL.dll`（`ev_791d1d77...`）、`hAcqGigEVision2.dll`（`ev_40809ce6...`）、`hAcqUSB3Vision.dll`（`ev_4192fd04...`），以及本阶段 `A1` 补采的 `hioIOGenTL.dll`（`ev_23388861...`）、`hioNIDAQmx.dll`（`ev_c7d3ac7e...`）、`hioInterface.dll`（`ev_38a658d8...`）。
  - 26.10.0 `release_notes.html` 明确列出 ISM 采集与 I/O 接口升级及与 `MERLIC RTE Setup 26.10` 的版本强绑定要求。
  - 实机 UIA / `PrintWindow`（PID `4796` / `19440`）与运行日志验证了 `View::ToolBoardMainAreaImageSource`、UDS `unix:///C:/ProgramData/MERLIC_dihuge/me-<uuid>` 与 `D3D11` 枚举。
- **`[机制级推断]`**：Creator / RTE 宿主在每个执行周期开始前经内部 ISM 桥接层并行从活动配置的全部图像源抓帧，再按 `Image_Source_Name` 分发至各个 `Image_Source` 工具节点；`hAcqUSB3Vision.dll::ShellExecuteExA` 用于拉起提权辅助进程安装 USB3 驱动。
- **`[未知项]`**：连接真实工业相机（`Tool_State=[0; 确定]`）时 `Frame_ID`、`Acquisition_Time`、`Total_Acquisition_Time` 的实时填充细节与掉线重连退避参数；Creator 与 ISM 内部二进制消息帧格式（`merlic_creator.exe` / `merlic_rte.exe` 受 AxProtector 加壳保护）。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 关键组件 | 职责 |
| :--- | :--- | :--- |
| **配置与管理层** | `merlic_rte_setup.exe`（图像源选项卡） | 定义活动图像源配置（共享/MVApp 专属）、相机/文件/外围设备及采集序列；26.10 强制匹配 RTE Setup 26.10 |
| **宿主调度与UI层** | `merlic_creator.exe` / `merlic_rte.exe` | 内置节点解析 `Image_Source_Name`（`semType="camera"`）、渲染 `View::ToolBoardMainAreaImageSource`（无 ROI）、注入 `Tool_State`/`Processing_Time`/`Frame_ID` |
| **采集驱动 ABI 层** | `hAcq{File,GenICamTL,GigEVision2,USB3Vision}.dll` | 硬件总线统一导出 `FGInit` + `GetTLCallHooks`；文件驱动导出 `FGInit` + `FGFlags` 并导入 `AVIFIL32.dll` (13) |
| **I/O 驱动 ABI 层** | `hio{Hilscher-cifX,IOGenTL,NIDAQmx,Interface}.dll` | 全部统一导出单入口 `HIOIInit`（ord `1`），支撑外围触发/数字 I/O（不作为图像帧源输出） |

#### 图 ①：架构图（ISM 解耦与双驱动 ABI 分层）

```mermaid
flowchart LR
    subgraph Setup["MERLIC RTE Setup 26.10"]
        CFG["活动图像源配置 (Active Config)"]
        DEV["相机 / 文件目录 / 外围设备"]
        SEQ["采集序列 (基本 / 托管 / 自定义)"]
        CFG --> DEV
        CFG --> SEQ
    end

    subgraph Host["Creator / RTE 内核"]
        ISM["Image Source Manager (并行预采集)"]
        NODE["Image_Source 内置节点 (按名取帧)"]
        DOWN["下游视觉工具链"]
        ISM --> NODE --> DOWN
    end

    subgraph Drivers["未加壳驱动插件层"]
        HACQ["hAcq* (FGInit + GetTLCallHooks / FGFlags)"]
        HIO["hio* (HIOIInit 单入口)"]
    end

    Setup -. "MeRemoteConfig / UDS" .-> ISM
    ISM --> HACQ
    ISM --> HIO
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

**作为 `MERLIC Image Source Manager (ISM)` 与 `.mvapp` 工具流之间的零配置解耦接收端，按 `Image_Source_Name` 在每个周期提取对应图像帧（或采集序列中的指定帧），同时输出 `Used_Source`、`Frame_ID`、`Acquisition_Time` 与 `Total_Acquisition_Time` 诊断指标。**

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`observability_measure_distance_segment_circle_calibrated.mvapp` 中 `Image_Source` 报错态

![Image_Source 未激活 ISM 配置时的错误引导界面](./images/01_obs_error_state.png)

从图 1 可直接核验 4 个实机特征：
1. 左侧工具图标下紧跟琥珀色 **`ErrorButton`**，中央主区为 **`View::ToolBoardMainAreaImageSource`**（`打开图像源配置...` 引导卡片，**无 ROI 绘制按钮**）；
2. 顶部 `图像源名称` 绑定 `View::ParameterQuickEdit` 显示 `"images"`（可点击左右箭头快速切换）；
3. 底部 `工具状态` 显示 **`[1; 无法找到任何活动的...]`**，底部连接区渲染 `6` 条下游 `Image` 连线；
4. 状态栏耗时为 `0.17 毫秒`（空白工程为 `2.46 毫秒`）。

#### 图 2：Creator 左侧「图像源配置」Dock 展开态（无活动配置）

![Creator 图像源配置面板展开状态](./images/02_ism_dock_open.png)

左侧 `图像源配置` Dock 实时显示 **`活动配置：<无>`** 与 `编辑...` 按钮（用于拉起 `MERLIC RTE Setup`），证明 `Image_Source` 本身不内嵌任何相机 IP 或本地图像路径。

### 2.3 核心约束、预采集模型与关键机理

#### 图 ②：原理图（全量预采集与采集序列帧路由）

```mermaid
flowchart LR
    C1["相机 A (慢 80 ms)"] -->|"全量并行预采集"| BUF["周期帧缓冲池"]
    C2["相机 B (快 12 ms)"] -->|"全量并行预采集"| BUF
    IO["灯光控制器 (禁采图)"] -. "被下拉列表过滤" .-> X["不可选中"]
    BUF -->|"Image_Source_Name = CamB"| N1["Image_Source 工具"]
    N1 --> OUT["Image + Acquisition_Time (12 ms) + Total_Acquisition_Time (~80 ms)"]
```

- **全量预采集铁律**：即使工具流只引用相机 B，ISM 仍会在周期第 1 阶段并行抓取活动配置中**所有**图像源。通过比较 `Total_Acquisition_Time` 与 `Acquisition_Time` 差值即可定位被拖慢的无关源。
- **采集序列映射**：启用非基本序列时，`Image_Source_Name` 下拉不再显示设备名，而是显示序列内每个 `AcquireImage` 操作的 `ImageName`。
- **目录与多页文件约束**：运行期目录新增文件会被忽略，删除文件会输出无效帧；多页 TIFF 仅读取第 1 页；支持 `18` 种格式（`.bmp/.gif/.hobj/.ima/.jp2/.jpeg/.jpg/.jxr/.pbm/.pcx/.pgm/.png/.pnm/.ppm/.ras/.tif/.tiff/.xwd`）。
- **国际化和宏备注**：`Me_tr{"context":"Tool_State",...}` 属于 **Creator/Qt C++ 与 XML 的 JSON 化翻译标签格式**（并非 `tools\.internal\*.hdpl` 过程）。

### 2.4 采集执行流程推演

#### 图 ③：流程图（触发与帧分发决策）

```mermaid
flowchart TD
    S["周期启动 (F6 / F5 / RTE / 插件 Start*)"] --> CHK{"活动配置存在且源已连接?"}
    CHK -- "否" --> ERR["输出无效提示图 + Tool_State=1 (Me_tr 错误)"]
    CHK -- "是" --> TRIG{"触发模式"}
    TRIG -- "软件触发" --> GRAB["并行抓取活动配置全部图像源"]
    TRIG -- "硬件触发" --> WAIT["等待触发脉冲 (超时前)"] --> GRAB
    TRIG -- "自由运行" --> GRAB
    GRAB --> PICK["按 Image_Source_Name 挑选帧 (或序列 ImageName)"]
    PICK --> OUT["输出 Image / Used_Source / Frame_ID / Acq Times"]
```

---

## 3. 内置接口契约与全生命周期时序

### 3.1 内置节点属性（无 `.mvtool` 过程表） `[观测事实]`

| 方向 | 参数 / 结果名 | `semType` / `tupleType` | 默认显隐 / XML 实测范围 | 说明 |
| :---: | :--- | :--- | :--- | :--- |
| 输入 | `Image_Source_Name`（图像源名称） | `camera` / `string` | 显示 / `noRange` | 下拉枚举；仅列当前活动配置中允许采图的源 |
| 输出 | `Image`（图像） | `image` | 显示 / 最大 `32768x32768` | 所选源帧或错误提示图像 |
| 输出 | `Used_Source`（使用的来源） | `string` / `string` | 显示 / `noRange` | 文件源为完整路径；相机源为唯一相机名 |
| 输出 | `Tool_State`（工具状态） | `tool_state` / `mixed` | 显示 / `noRange` | `[0; 确定]` 或 `1`（无活动源）等 |
| 输出 | `Frame_ID`（帧 ID） | `long` | **默认隐藏** / `[-1e6, 1e6]` | 仅相机源有效；单步每次重置 |
| 输出 | `Acquisition_Time`（采集时间） | `double`（ms） | **默认隐藏** / `[-1e6, 1e6]` | 仅当前所选源耗时；Live 预览模式可能失真 |
| 输出 | `Total_Acquisition_Time`（总采集时间） | `double`（ms） | **默认隐藏** / `[-1e6, 1e6]` | 活动配置全部源总耗时；启动/激活时为空 |
| 输出 | `Processing_Time`（处理时间） | `profiling` / `double` | **默认隐藏** / 样本 `0.181` ms | 节点自身耗时 |

### 3.2 `merlic_program.xml` 实测结构要点 `[观测事实]`

在 `observability_measure_distance_segment_circle_calibrated.mvapp`（Tool `#10`）中，`<CtrlParameter name="Image_Source_Name" semType="camera">` 仅保存字符串 `"images"`，无子目录缓存；`Tool_State` 错误码 `1` 以 `Me_tr{"context":"Tool_State","text":"Could not find any active image sources..."}` 持久化。

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（ISM 启动、触发与帧分发）

```mermaid
sequenceDiagram
    participant Setup as MERLIC RTE Setup
    participant Host as Creator / RTE
    participant ISM as Image Source Manager
    participant Drv as hAcq*.dll / hio*.dll
    participant Node as Image_Source (#10)

    Host->>ISM: 启动并加载驱动 (File / GenICamTL / GigEVision2 / USB3Vision)
    ISM->>Drv: 调用 FGInit() / GetTLCallHooks() / HIOIInit()
    Setup-->>ISM: 配置与激活 Active Config (经 UDS / MeRemoteConfig)
    loop 每个执行周期
        Host->>ISM: 触发采集 (软件 / 硬件脉冲)
        ISM->>Drv: 并行抓取活动配置内全部图像源
        Drv-->>ISM: 返回图像缓冲 / Frame_ID / 采集耗时
        ISM-->>Host: 汇总帧池与 Total_Acquisition_Time
        Host->>Node: 按 Image_Source_Name 提取目标帧
        Node-->>Host: 输出 Image / Used_Source / Tool_State
    end
```

---

## 4. 与 `Acquire_Image_From_File` 及 26.10 驱动版本矩阵对照

### 4.1 26.10.0 `release_notes.html` 驱动与兼容性核验 `[观测事实]`

| 接口组件 | 26.10.0 官方版本 | REA 取证状态（本仓台账） |
| :--- | :---: | :--- |
| `GenICamTL` | `24.11.24` | `hAcqGenICamTL.dll`（导出 `ev_791d1d77...`，`FGInit` + `GetTLCallHooks`） |
| `GigEVision2` | `24.11.24` | `hAcqGigEVision2.dll`（导出 `ev_40809ce6...`，`WS2_32`/`IPHLPAPI`） |
| `USB3Vision` | `24.11.28` | `hAcqUSB3Vision.dll`（导出 `ev_4192fd04...`，`libusb-1.0.dll` 60 导入） |
| `File` | `24.11.8` | `hAcqFile.dll`（导出 `ev_5f215ca3...`，`FGFlags` + `FGInit`，`AVIFIL32`） |
| `IOGenTL` | `22.11.4` | **`A1` 补采** `hioIOGenTL.dll`（`506,744` B，`ev_23388861...`，仅 `HIOIInit`） |
| `NIDAQmx` | `24.11.5` | **`A1` 补采** `hioNIDAQmx.dll`（`473,976` B，`ev_c7d3ac7e...`，仅 `HIOIInit`） |
| `Interface` 公共层 | — | **`A1` 补采** `hioInterface.dll`（`391,544` B，`ev_38a658d8...`，仅 `HIOIInit`） |

> 26.10 兼容性警告：ISM 与通信插件配置强依赖 **`MERLIC RTE Setup 26.10`**，旧版 RTE Setup 不兼容。

### 4.2 双采集工具选型对照

| 维度 | `Image_Source`（内置） | `Acquire_Image_From_File`（`.mvtool`） |
| :--- | :--- | :--- |
| 配置归属 | ISM 独立管理（共享或 MVApp 专属） | 内嵌 `.mvapp`（不可跨工程复用） |
| 设备覆盖 | 相机 + 文件目录 + 采集序列 + 外围联动 | 仅本地单图 / 多图 / 目录 |
| 诊断输出 | 含 `Frame_ID`、`Acquisition_Time`、`Total_Acquisition_Time` | 仅 `Current_File_Name`、`Processing_Time` |

---

## 5. 官方示例工程拆解 `[观测事实]`

全 `37` 份示例中仅 `observability_measure_distance_segment_circle_calibrated.mvapp`（Tool `#10`）包含本工具，输出 `Image` 同时扇出给 `6` 个下游节点（直线边缘对齐、2 个测量圆、确定像素大小、最长边缘段、圆到段综合测量）；在未导入外部 ISM 配置的纯净机器上启动时，实测 `Tool_State=[1; 无法找到任何活动的...]`，日志记录 `ERROR: A configuration "" does not exist`。

---

## 6. 底层组件映射与官方双语手册一致性核对

### 6.1 原生库映射 `[观测事实]`

`Image_Source` 无 `.mvtool`，依赖 `hAcq*.dll`（`FGInit`/`GetTLCallHooks`/`FGFlags`）与 `hio*.dll`（`HIOIInit`），上层经 `MeRemoteConfig` / UDS 通信。

### 6.2 `manual/en-us`、`manual/zh-cn`、`quick_info/zh-cn` 与 26.10 RN 对账

| 来源 | 关键条目 | 核对结论 |
| :--- | :--- | :--- |
| `manual/en-us` vs `zh-cn`（`image_source.html`） | 参数名 `Image Source Name` ↔ `图像源名称`；全量预采集、硬件触发黑屏/缓存行为 | **语义一致**；中文手册导航中 `File Access` 被机翻为 `文件访问权限`（实为“文件访问”） |
| `quick_info/zh-cn`（`image_source.html`） | 支持的采图接口清单 | 明确写明仅 `GigEVision2`/`GenICamTL`/`USB3Vision` 与 `file` 支持图像采集（与 REA 4 个 `hAcq*.dll` 精确一一对应） |
| `release_notes.html`（26.10.0） | 6 个采集/I/O 驱动升级 + 自定义采集序列参数显示修复 | 已全部核对落盘 |

---

## 7. 排错指南（`Tool_State`）、边界与最佳实践

| 现象 / `Tool_State` | 根因 | 处理建议 |
| :--- | :--- | :--- |
| **`[1; 无法找到任何活动的...]`** | 当前无活动 ISM 配置或未导入配置 | 打开「图像源配置」→「编辑...」在 RTE Setup 26.10 激活配置 |
| 下拉列表中缺少某设备 | 设备属于非活动配置，或设为“不采集图像”外围设备 | 激活对应配置或检查设备采图开关 |
| `Total_Acquisition_Time` 远大于 `Acquisition_Time` | 同配置中存在其他慢速或超时相机被并行预采集 | 拆分无关图像源到独立配置；测量前先关闭 Live 预览 |
| 硬件触发后画面全黑/旧图 | 未收到触发脉冲或触发早于 `JobStarted` | 确认在 `JobStarted` 事件后、超时前发送脉冲 |
| 目录运行期新增图不生效 | 目录文件列表在选定时固化 | 重新激活配置或重启取图会话 |
