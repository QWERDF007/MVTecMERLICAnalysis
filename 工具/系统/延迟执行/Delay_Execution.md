# `Delay_Execution`（延迟执行）逆向分析、底层原理与技术说明

> **分析目标**：`merlic_creator.exe` 中的「延迟执行」（`Delay_Execution`）工具  
> **工具源文件**：`Delay_Execution.mvtool`（`7,695` B，SHA-256 `5e4e6de72668d0e4ef4b0a77eb5884f7020a8ca42036e43580016c05eed61fb9`，`file_version="1.2"`，`halcon_version="26.05.0.1"`，含 **4** 个 `public` 过程；`<xb>` 过程体加密）  
> **同族工具与底层参考**：同目录 `System`（`系统`）工具 `Get_Execution_Info.mvtool`（`14,307` B，SHA-256 `fc49e2afae6124a3ecfaff5b89125efa6951c502d60e575a983c3fe66088f94e`）  
> **官方手册**：`delay_execution.html`（`System` / `系统`，zh-cn / en-us）与 `QuickInfo`（`Delay_execution`）  
> **官方示例情况**：全量扫描官方 `examples/` 下全部 `.mvapp`，确认**无**现成使用 `Delay_Execution` 的官方示例；本文全部实机实验均基于受控构造的 `.mvapp` 测试工程执行  
> **交互与渲染机制**：[`EasyTouch 交互与渲染机制深度解析`](../../../通用/EasyTouch交互与渲染机制深度解析.md)（非 EasyTouch 型：无 `_MouseMoved`/`_MouseClicked` 与图像/ROI 端口，但具备生命周期钩子 `Delay_Execution_Init` 与 `Delay_Execution_UpdateParams`）

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

1. **直接观测事实**：
   - **REA 原生二进制取证（`rea@6.10.1`）**：
     - 对 `merlic_creator.exe`（`79,586,168` B，PE32+ x86_64，SHA-256 `fa753a1ef77bd31441d1f3133a26f444c58ddcd4ba3d427c6a490da845344b77`）的 PE 导入审查（`ev_6a1f62a0c51505809423e864f011b17485fe098eb303589a6040c2515a2cb150`）证实：宿主在 Win32 层面导入 **`QueryPerformanceCounter`、`QueryPerformanceFrequency`、`Sleep`、`SleepEx`、`SleepConditionVariableCS`、`SleepConditionVariableSRW`**，并在 Qt 层导入 `Qt6CoreMVTec.dll` 的 **`QTimer`**（含 `setInterval`、`setSingleShot`、`start`、`singleShotImpl`）；
     - 对 `halconcpp.dll`（`6,488,952` B，PE32+ amd64，SHA-256 `12b39600f5449b17a95ddddd7a895801b6ed61886ce0e529d1d38a49bb36a4a6`，`ev_167640cdd140dce364b25907bd1199636d63a7f249112ac762f4c6a47c4c473e` `13,824` 导出）证实：明确导出 HALCON 阻塞等待算子 **`HSystem::WaitSeconds`**（`?WaitSeconds@HSystem@HalconCpp@@SAXN@Z` 与 `?WaitSeconds@HalconCpp@@YAXAEBVHTuple@1@@Z`）；
     - 对 `halcon.dll`（`73,696,632` B，PE32+ x86_64，SHA-256 `91678330dc0862ef23352c0ca2bee4b88b2582a0aa323c2f2355056e7eb26c61`，`ev_45ba0db256ace85741f2ca306dde7533beee1bf27ebb644c3aa08c11595b53b6`、`ev_57fdefddbb75b303d2ef181ca79e4a125a43dac5098e77a024c512386e1dd1ba` `7,344` 导出）证实：明确导出可中断线程秒级等待与计时原语 **`HpThreadSigSecWait`**、**`HCancelWait`**、**`HResetCancelWait`**、**`HpThreadSleepEventTimedwait`**、**`HpThreadCtrlCondTimedwait`** 及定时器家族 `HSetTimer` / `HKillTimer` / `HTimerGetTime` / `HTimerGetTimeMS` / `HTimerTimeLeft` / `HCheckTimer` / `HCheckTimerManually`。
   - **`.mvtool` 与 `.qm` 静态明文取证**：
     - `Delay_Execution.mvtool` 全部 4 个 `public` 过程的 `<interface>` 与 `<docu>` 约束完整可见：`Delay_Execution`、`Delay_Execution_Info`、`Delay_Execution_Init`、`Delay_Execution_UpdateParams`，主过程仅含 `ic:[ToolHandle, Milliseconds]`（默认 `10`，类型 `integer | real`，`value_min=0.000000`，`value_max=1000.000000`，`mixed_type="optional"`），无任何 `io`/`oo`/`oc` 业务输出（`Processing_Time`、`Tool_State`、`Trigger_`、`Default_Trigger` 均由宿主注入）；
     - `tools_zh_CN.qm` 证实译名映射：`System => 系统`、`Delay_Execution => 延迟执行`、`Milliseconds => 毫秒`、`ToolHandle => ToolHandle`。
   - **`merlic_creator.exe` 实机 10 组受控实验**：
     - **打开不阻塞、运行才休眠实证**：`Milliseconds = 10.0` 打开即运行仅耗时 `0.31 ms`；`Milliseconds = 500.0` 打开工程初始执行仅耗时 **`0.181 ms`**（状态栏 `0.18 毫秒`），对同一工程点击 `Run Once`（运行一次）后 `Processing_Time` 立即跳变为 **`500.45 ms`**（额外调度开销 `+0.45 ms`）；
     - **高精度与亚毫秒浮点实证**：`0.0 ms -> 0.16 ms`、`10.0 ms -> 10.96 ms`（突破 Windows 默认 `15.6 ms` 时钟切片）、`250.5 ms -> 250.79 ms`（仅 `+0.29 ms` 偏差，证明底层未截断为整数毫秒）、`1000.0 ms -> 1003.83 ms`；
     - **越界行为双实证（超越手册结论）**：输入超出 `<docu>` `value_max=1000` 的 **`1500.0 ms`** 时，工具既不报错也不钳位，实测真实休眠 **`1500.32 ms`**（`[0; 确定]`）；输入低于 `value_min=0` 的 **`-10.0 ms`** 时，工具同样不报错（`[0; 确定]`），并跳过休眠仅耗时 **`0.27 ms`**（`0.268`）。
2. **算法级推断**：
   - 基于 `250.5 ms -> 250.79 ms`（亚毫秒浮点无截断）、`10.0 ms -> 10.96 ms`（高精度低抖动）、`halconcpp.dll!HSystem::WaitSeconds` 与 `halcon.dll!HpThreadSigSecWait` / `HCancelWait` 的导出符组合，推断 `Delay_Execution` 内部将毫秒按浮点换算为秒 $t_{\text{sec}} = \text{Milliseconds} / 1000.0$，并在 $t_{\text{sec}} > 0$ 时调用 HALCON **`wait_seconds(t_sec)`**（内部结合 Windows 高分辨率睡眠/计时事件或高精度等待，支持运行中止信号取消等待 `HCancelWait`）；
   - 基于不存在图像/ROI 的纯系统工具却反常定义了 `Delay_Execution_Init(ToolHandle)` 与 `Delay_Execution_UpdateParams(ToolHandle, UpdatedParameterName)`，结合“打开 `.mvapp` 不阻塞（`0.181 ms`）、手册声明参数修改不触发延迟、仅 `Run Once`/`Run Continuously` 延迟”的实证行为，推断工具利用 `_Init` 与 `_UpdateParams` 在 `ToolHandle` 上下文中标记跳过状态，或协同宿主生命周期标志实现编辑态免卡顿的乾坤门控（Dry-Run Gating）。
3. **未观测 / 未知项**：
   - `.mvtool` `<xb>` 过程体已加密，且本次遵循仅静默取证与实机实验策略，未挂载 Frida `HLICallProcedure` 运行期 Hook：因此内部是否直接调用 HALCON `wait_seconds` 还是通过工具内部句柄状态字段区分 `_Init` / `_UpdateParams` 与 `Run Once`、以及超过 `1000 ms` 之外的更大数值是否存在硬件或看门狗上限，均保留为未直接观测项。

---

## 1. 宿主与工具分工（`merlic_creator.exe` vs `.mvtool` vs HALCON 内核）

与处理测量类工具（如 `Fit_Circle` / `Fit_Segment`）完全不同，「延迟执行」（`Delay_Execution`）没有任何像素或 ROI 处理逻辑，其本质是**宿主执行调度流中的时间节拍器（Execution Pacer / Flow Barrier）**：

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层（UI 布局、触发器图与执行期门控）** | `merlic_creator.exe`（Qt6 + `hdevenginecpp.dll` + `KERNEL32.dll` QPC） | 1. 启动时调用 `Delay_Execution_Info()` 渲染极简卡片：顶部仅暴露 **`毫秒`**（默认 `10.0`，Spinbox 区间 `0..1000`）与隐藏态 `触发器`；底部默认仅展示 **`工具状态`** 与 **`默认触发器`**，将 **`处理时间`**（`Processing_Time`）与 **`触发器`**（`Trigger_`）默认折叠于 `+` 号内；<br>2. 在工具库 `系统`（`System`）分类中注册无图像源依赖节点，无需上游图像输入即可加入 Tool Flow；<br>3. 宿主利用 Win32 `QueryPerformanceCounter` / `QueryPerformanceFrequency` 统计工具实际执行耗费（精确至 `0.01 ms` 级别显示于状态栏及 `Processing_Time`）；在 `.mvapp` 打开及交互调参期间分别调度 `_Init` / `_UpdateParams` 并触发免等待的快检或状态同步。 |
| **工具逻辑层** | `Delay_Execution.mvtool`（`7,695` B，4 过程） | 1. `Delay_Execution_Init` / `Delay_Execution_UpdateParams` 接收 `ToolHandle`（与更新参数名）管理初始化与参数更新期的非阻塞门控上下文；<br>2. 主过程 `Delay_Execution(ToolHandle, Milliseconds)` 校验时间值：对 `<= 0` 安全跳过（不抛出负参数异常），对 `> 0` 按实数毫秒换算秒数阻塞当前工具执行线程。 |
| **算子与系统内核层** | `halconcpp.dll`、`halcon.dll`、Windows 内核调度器 | `HSystem::WaitSeconds` 底层委派至 `halcon.dll` 的线程等待原语 **`HpThreadSigSecWait`**（配合 **`HCancelWait`** / **`HResetCancelWait`** 响应运行中止请求与高精度定时唤醒）。 |

```mermaid
flowchart LR
    U["开发者 / 产线连续节拍"] --> H["merlic_creator.exe / merlic_rte.exe (Qt6 + QPC 计时)"]
    H --> E["hdevenginecpp.dll (ev_3fc52438...)"]
    E --> T["Delay_Execution.mvtool (7,695 B / 4 过程)"]
    T --> C["halconcpp.dll::HSystem::WaitSeconds"]
    C --> K["halcon.dll::HpThreadSigSecWait / HCancelWait"]
    K --> W["Windows 内核线程调度器 (Sleep / 定时器事件)"]
```

---

## 2. 功能定位、实景界面与底层核心原理

### 2.1 一句话概括功能
**在 MERLIC Vision App 的 `Run Once`（运行一次）或 `Run Continuously`（连续运行）期间，将工作流执行阻塞指定毫秒数（支持浮点数亚毫秒精度；UI 默认范围 `0–1000 ms`，实机可突破上限无误执行；`<= 0 ms` 静默跳过）；在打开 `.mvapp` 与编辑参数时自动豁免延迟以免卡死 IDE；既可无连线用于延缓整条连续运行循环的节拍，也可通过 `Default_Trigger -> Trigger_` 显式串联精准推迟特定下游工具的启动时机。**

### 2.2 MERLIC Creator 实景界面与「打开不延迟 vs Run Once 实测延迟」实证对比

#### 图 1：`Delay_Execution` 默认折叠态 vs 500 ms 打开初始态 vs `Run Once` 触发后实景对比

![Delay_Execution 默认界面：毫秒=10.0，触发器与处理时间折叠，打开仅耗时 0.31 毫秒](./images/creator_delay_default.png)

![Delay_Execution 500ms 工程打开初始态：尽管毫秒=500.0，打开时自动豁免休眠，处理时间仅 0.181 毫秒](./images/creator_delay_on_open_500ms.png)

![Delay_Execution 500ms 点击 Run Once 后：真正执行阻塞，处理时间与状态栏同步跳变为 500.45 毫秒](./images/creator_delay_run_once_500ms.png)

由三张实机截图可直接观察到以下关键现象：
1. **默认折叠状态**（图 1 上，`creator_delay_default.png`）：
   - 卡片左侧标牌为蓝色 `延迟执行`（归属 `系统` 工具类）；
   - 顶部仅显示步进框 **`毫秒 = 10.0`**，右上角 `触发器`（`Trigger_`）默认折叠/未连线；
   - 底部默认仅暴露 **`工具状态 = [0; 确定]`** 与右下角 **`默认触发器`**（`Default_Trigger`），**`处理时间`** 默认隐藏（在 `.mvapp` 中属性 `hidden="true"`）；
   - 右侧内嵌 QuickInfo 提示：*“使用此工具延迟执行您的 MERLIC Vision App... 如果只想延迟单个工具的执行，则必须使用触发器连接在触发相应工具的执行之前显式触发延迟。”*
2. **加载豁免实证**（图 1 中，`creator_delay_on_open_500ms.png`）：
   - 将 `Milliseconds` 设为 `500.0`、展开 `Processing_Time` 与 `Trigger_` 并连接前后触发链后保存重新打开 `.mvapp`；
   - 左上角已明确显示参数 **`500.0`**，但底部 `处理时间` 实测仅为 **`0.181`**（右下角状态栏显示 **`延迟执行: 0.18 毫秒`**），**直接证实打开工程时跳过了 500 ms 睡眠**。
3. **`Run Once` 真实阻塞实证**（图 1 下，`creator_delay_run_once_500ms.png`）：
   - 对同一未做任何参数修改的工程，点击工具栏 `Run Once`（运行一次）；
   - 底部 `处理时间` 与状态栏即刻同步刷新为 **`500.45 毫秒`**（调度误差仅 `+0.45 ms`），证实运行态真正执行了阻塞等待。

---

### 2.3 底层核心原理（1）：加载/编辑免阻塞门控机制（`_Init` / `_UpdateParams` 与干跑豁免）

常规纯几何工具（如 `Fit_Circle`、`Fit_Segment`）的 `.mvtool` 文件内均**不含** `_Init` 和 `_UpdateParams` 过程；而几乎无图形交互的 `Delay_Execution.mvtool` 却专门暴露了以下 4 个过程：
1. `Delay_Execution(ToolHandle, Milliseconds)`
2. `Delay_Execution_Info() -> (Version, Configuration, Training)`
3. `Delay_Execution_Init(ToolHandle)`
4. `Delay_Execution_UpdateParams(ToolHandle, UpdatedParameterName)`

结合官方手册规则（打开 MVApp 或更改参数时不执行延迟，仅在 `Run Once` 或 `Run Continuously` 时执行）与同族 `Get_Execution_Info.mvtool`（包含 `_Init`、`_Open`、`_UpdateParams`）的对比，可重构出其生命周期防卡死设计意图：
- **为什么 IDE 中修改 `Milliseconds` 或打开工程不会卡住界面？**
  若用户把延迟设为 1000 ms（甚至通过参数链接输入 10000 ms），MERLIC Creator 的实时响应式求值模型在加载工程、拖拽滑块或修改参数时均会自动刷新工具流图；如果此时盲目 `Sleep`，Creator UI/执行管线会在每次击键时冻结数秒。
- **门控协同架构（观测事实 + 机制推断）**：
  在 Creator 宿主运行周期中，加载工具时调用 `_Init(ToolHandle)`，编辑参数时调用 `_UpdateParams(ToolHandle, UpdatedParameterName)`，而随后跟进的自动评估/初始化刷新，通过 `ToolHandle` 关联的内部门控标志（或宿主传递的执行上下文状态）将本次评估标记为“非正式运行周期”，使主过程直接跳过时间等待，直接返回 `0.18 ms ~ 0.31 ms` 与 `[0; 确定]`；直到用户显式发起 `Run Once` 或启动 `Run Continuously`，才进入真实休眠分支。

---

### 2.4 底层核心原理（2）：高精度等待、亚毫秒浮点传递与 Windows 时钟粒度

在传统 Windows Win32 程序中，若直接调用普通 `Sleep(ms)` 而不改变系统多媒体定时器分辨率（默认约 `15.625 ms` = $1/64$ 秒），传入 `10 ms` 往往会实际休眠 **`15~31 ms`**，且整数截断会吞掉 `.5 ms` 小数尾数。但本次实机 6 组高精度数据呈现完全不同的时间曲线：

| 设定 `Milliseconds` | 实测耗时（状态栏 / `Processing_Time`） | 实际净开销 $\Delta = t_{\text{obs}} - t_{\text{set}}$ | 揭示的底层机制结论 |
| :---: | :---: | :---: | :--- |
| **`0.0`** | `0.16 毫秒` (`0.16`) | `+0.16 ms` | 主过程基础调用 + HDevEngine 上下文切换 + `ToolHandle` 查表总开销。 |
| **`-10.0`** | `0.27 毫秒` (`0.268`) | 无休眠（基准开销） | **显式负值保护**：不抛 HALCON 错误码，安全短路返回 `[0; 确定]`。 |
| **`10.0`** | `10.96 毫秒` (`10.95...`) | **`+0.96 ms`** | **突破 15.6 ms 默认系统切片**：实际延迟远小于 15.6 ms，接近 `1 ms` 精度的阻塞调度。 |
| **`250.5`** | **`250.79 毫秒`** (`250.79`) | **`+0.29 ms`** | **无整数毫秒截断**：不仅保留 `.5 ms` 小数尾数，且总耗时紧贴 `250.5 ms`（偏差 < 0.3 ms），证明底层按**双精度浮点秒数** `Milliseconds / 1000.0` 执行高精度等待（推测经 HALCON `wait_seconds` / `HpThreadSigSecWait` 结合高分辨率定时器或微秒级尾段自旋/可警报等待实现）。 |
| **`500.0`** | `500.45 毫秒` (`500.4...`) | `+0.45 ms` | 稳定保持 `< 0.5 ms` 正偏超调，未出现提前唤醒（Early Wakeup）。 |
| **`1000.0`** | `1003.83 毫秒` | `+3.83 ms` | 长等待下操作系统线程抢占调度引起数毫秒级标准调度尾差。 |
| **`1500.0`** | **`1500.32 毫秒`** | `+0.32 ms` | **`value_max=1000` 非运行期硬限**：`.mvtool` 的 `<max>1000</max>` 仅限 UI 步进框上限，运行内核对更大数值全额照常休眠，无任何截断或告警。 |

> **关键底层推导（可中止安全等待）**：  
> MERLIC 连续运行时若正处于长时间 `Delay_Execution`（如 1000 ms 或更长），用户随时可能点击停止按钮。`halcon.dll` 中导出了一组配对符号 **`HpThreadSigSecWait`**、**`HCancelWait`** 与 **`HResetCancelWait`**。HALCON 的 `wait_seconds` 算子并不是死等到底的不可中断系统 `Sleep`，而是挂载在 HALCON 线程事件取消机制上的信号等待——一旦宿主下发终止信号，等待可被立即唤醒退出而不必僵死等待超时结束（该交互停机细节属算法级/架构级推导）。

---

### 2.5 底层核心原理（3）：「整图节拍延迟」vs「局部触发链精确延迟」

在 MERLIC 工具流（Tool Flow）的**触发依赖图（Trigger Dependency Graph）**中，连线方式直接决定 `Delay_Execution` 在流水线中的作用作用域：

1. **模式 A：无触发连线（独立悬浮节点 —— 延缓全图连续循环节拍）**
   - 当 `Delay_Execution` 既不连接上游工具的 `Default_Trigger` 到自己的 `Trigger_`，也不从自身 `Default_Trigger` 指向下游时（如官方手册所述场景），MERLIC 依然会在每次 Vision App 迭代周期内执行该节点；
   - 由于单次迭代需等待工具流图中的所有活跃工具完成，因此整张 MVApp 在 `Run Continuously` 下的周期时间会被拉长至 $\max(\dots) + \text{Milliseconds}$ 或顺序累加，从而**降低整体执行帧率/节拍（Cycle Rate）**，但**不会控制特定某个工具必须在延时之后才开始**（其他独立分支可能与它并行或在它之前跑完）。
2. **模式 B：触发串联（`Upstream.Default_Trigger -> Delay_Execution.Trigger_` 且 `Delay_Execution.Default_Trigger -> Downstream.Trigger_` —— 单工具前序精准延迟）**
   - 如本次实机测试链路：`[96] 从文件获取图像` $\xrightarrow{\text{Default\_Trigger} \to \text{Trigger\_}}$ `[99] 延迟执行 (500 ms)` $\xrightarrow{\text{Default\_Trigger} \to \text{Trigger\_}}$ `[100] 评估表达式`；
   - 在下游 `[100] 评估表达式` 实测（`exp_trigger_chain_eval.png`）可见：下游工具右上角显式挂载 `延迟执行 / 默认触发器 -> 默认触发器` 控制芯片，上游采图完成后并不立即求值，而是严格等待 `Delay_Execution` 释放出 `500.45 ms` 后的 `Default_Trigger` 脉冲，才执行 `21 * 2 = 42`（自身耗时仍仅 `0.03 ms`）。
   - 该机制是视觉与 PLC/外设通讯、气缸吹气/分拣机构物理动作稳定等待（Settling Time）的标准控制手段。

```mermaid
flowchart LR
    subgraph GATE["编辑态免阻塞门控原理"]
        M1["加载 MVApp / 拖拽修改 Milliseconds"] --> M2["_Init / _UpdateParams 更新门控上下文"]
        M2 --> M3["干跑跳过等待 (~0.18 - 0.31 ms)"]
    end
    subgraph RUN["运行态高精度阻塞原理"]
        R1["Run Once / Continuously + 触发脉冲"] --> R2{"t_ms > 0 ?"}
        R2 -- "否 (0 / -10)" --> R3["零等待短路 (~0.16 - 0.27 ms)"]
        R2 -- "是 (浮点毫秒)" --> R4["t_sec = t_ms / 1000.0 (无整数截断)"]
        R4 --> R5["可取消等待 (响应 HCancelWait 中止)"]
        R5 --> R6["发射 Default_Trigger 解锁下游"]
    end
```

---

### 2.6 端到端内部执行流程图 (`flowchart TD`)

```mermaid
flowchart TD
    INFO["Delay_Execution_Info() 声明元数据\n归属 System 分类, 折叠 Trigger_ 与 Processing_Time, 无 easyTouch"]
    HOOK{"触发阶段判定\n(Init / UpdateParams vs Run Once / Continuously)"}
    SKIP["加载初始化或参数编辑态\n跳过等待直接退出 (~0.18 - 0.31 ms), Tool_State=[0; 确定]"]
    CHK_IN["读取参数 Milliseconds\n(支持 integer / real 混合输入, UI 建议区间 0..1000)"]
    SIGN{"Milliseconds > 0 ?"}
    NOP["Milliseconds <= 0 (如 0 或 -10.0)\n安全短路不调用阻塞睡眠, 直接返回 ~0.16 - 0.27 ms"]
    WAIT["换算浮点秒数 t_sec = Milliseconds / 1000.0\n执行可取消高精度秒级等待 (推断 HALCON wait_seconds / HpThreadSigSecWait)"]
    ABRT{"运行是否被中断?"}
    CANCEL["响应取消信号唤醒退出 (HCancelWait)"]
    TRIG["等待自然完成 (如 250.5ms -> 250.79ms, 1500ms -> 1500.32ms)\n更新 Processing_Time, Tool_State=[0; 确定], 发射 Default_Trigger"]

    INFO --> HOOK
    HOOK -- "打开 MVApp 或编辑参数" --> SKIP
    HOOK -- "Run Once / Run Continuously" --> CHK_IN --> SIGN
    SIGN -- "否 (<= 0)" --> NOP --> TRIG
    SIGN -- "是 (> 0)" --> WAIT --> ABRT
    ABRT -- "是" --> CANCEL
    ABRT -- "否" --> TRIG
```

---

## 3. `.mvtool` 过程签名、全量端口矩阵与生命周期时序图

### 3.1 `Delay_Execution.mvtool` 全部 4 个过程签名（`7,695` B）

| # | 过程名 | `access` | 精确参数签名（`io` / `ic` → `oo` / `oc`） | 核心职责与同族比较 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Delay_Execution` | `public` | `ic:(ToolHandle, Milliseconds)` → `∅` | **主延迟过程**：在正式运行周期内读取毫秒数并执行阻塞休眠；无任何工具级 `io`/`oo`/`oc` 返回参数。 |
| 2 | `Delay_Execution_Info` | `public` | `∅` → `oc:(Version, Configuration, Training)` | **元数据宣告**：宣告工具版本、UI 布局/隐藏端口配置，禁用交互与离线训练（`Training`）。 |
| 3 | `Delay_Execution_Init` | `public` | `ic:(ToolHandle)` → `∅` | **工具句柄初始化**：随工具创建/打开时触发，参与运行期与编辑期门控状态管理（`Get_Execution_Info` 亦含同名 `_Init`）。 |
| 4 | `Delay_Execution_UpdateParams` | `public` | `ic:(ToolHandle, UpdatedParameterName)` → `∅` | **参数变更通知钩子**：当用户在 IDE 修改 `Milliseconds` 时被宿主调用，确保参数编辑本身不阻塞 Creator 界面。 |

### 3.2 输入参数、隐藏触发端口与宿主注入字段契约

| 区域与默认状态 | 端口名（中 / 英） | `sem_type` & XML 属性 | 默认值 / `<docu>` 范围 | 实测语义与注意要点 |
| :--- | :--- | :--- | :--- | :--- |
| **顶部默认可见** | `Milliseconds`（毫秒） | `number` (`integer` / `real`，`mixed_type="optional"`，`multivalue="false"`) | 默认 **`10`**；`<docu>` `value_min="0.000000"`，`value_max="1000.000000"` | 支持浮点数高精度输入（实测 `250.5 ms -> 250.79 ms`）；`1000` 仅限 UI 步进上限，经由 MVApp/连线传入 `1500.0` 仍真实阻塞 `1500.32 ms`；传入负数 `-10.0` 安全跳过而不报错。 |
| **顶部 `+` 默认隐藏** | `Trigger_`（触发器） | `TriggerParameter` (`input`) | 未连接 | 仅在需要等待前序特定工具完成后再开始计时延迟时展开连接上游 `Default_Trigger`。 |
| **底部默认可见** | `Tool_State`（工具状态） | 宿主注入（`tool_state`） | `[0; 确定]` | 在 `0`、`10`、`250.5`、`500`、`1000`、`1500` 及 `-10` 全量测试中均返回 `[0; 确定]`。 |
| **底部默认可见** | `Default_Trigger`（默认触发器） | `TriggerParameter` (`output`) | 输出脉冲 | 当延时等待完毕且 `Tool_State` 为确定后发出，用于串行延迟后续工具启动时机。 |
| **底部 `+` 默认隐藏** | `Processing_Time`（处理时间） | 宿主注入（`profiling`，`real`） | 运行后更新（ms） | 加载打开阶段显示约 `0.18 - 0.31 ms`（豁免睡眠）；`Run Once` 后精确反映包含真实阻塞休眠在内的总耗时（与状态栏 QPC 计时吻合）。 |

### 3.3 生命周期与触发链时序图 (`sequenceDiagram`)

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者 / 外部产线节拍
    participant Creator as merlic_creator.exe (Qt6 + HDevEngine)
    participant DE as Delay_Execution.mvtool
    participant HAL as halcon.dll (wait_seconds / QPC)
    participant Down as 下游工具 (如 Evaluate_Expression)

    Creator->>DE: Delay_Execution_Info()
    DE-->>Creator: 宣告 Milliseconds 默认 10, 隐藏 Processing_Time / Trigger_
    Creator->>DE: Delay_Execution_Init(ToolHandle)

    alt 打开 MVApp 或编辑 Milliseconds 参数
        User->>Creator: 打开工程或修改 Milliseconds = 500.0
        opt 参数变更场景
            Creator->>DE: Delay_Execution_UpdateParams(ToolHandle, "Milliseconds")
        end
        Creator->>DE: 初始化/刷新态评估 Delay_Execution(ToolHandle, 500.0)
        DE-->>Creator: 豁免休眠, 即刻返回 (实测 Processing_Time = 0.181 ms)
    else 点击 Run Once 或 Run Continuously
        User->>Creator: 点击 Run Once (或开启连续运行)
        opt 已连线触发链 96 -> 99 -> 100
            Creator->>DE: Upstream.Default_Trigger 到达 Trigger_
        end
        Creator->>DE: 正式运行 Delay_Execution(ToolHandle, 500.0)
        DE->>HAL: 若 Milliseconds > 0 则阻塞 t_sec = Milliseconds / 1000.0
        HAL-->>DE: 到达目标时刻唤醒 (实际耗时 500.45 ms)
        DE-->>Creator: Tool_State = [0; 确定], 更新 Processing_Time
        DE->>Down: 发射 Default_Trigger -> 下游 Trigger_
        Down-->>Creator: 下游恢复执行 (Evaluate_Expression = 42, 耗时 0.03 ms)
    end
```

---

## 4. 非 `easyTouch`、状态栏计时与动态随机延迟协同

1. **无视觉图元交互与强独立性**：`Delay_Execution.mvtool` 不包含 `Image`、`ROIs` 或任何 `easyTouch` 回调，在没有连接任何相机/图像源的极简工程中亦可独立工作；其内部计算仅依赖控制流与系统时钟。
2. **动态输入延迟与 `Get_Execution_Info` 协同**：`Milliseconds` 的 `<docu>` 元数据标记了 `mixed_type="optional"` 并接受 `integer` 或 `real` 连线。官方文档特别指出，可将同属「系统」工具组的 `Get_Execution_Info` 的输出端口 **`Random_Number`**（经 `Get_Execution_Info.mvtool` 验证其类型为 `real`）直接或经表达式缩放后连接至 `Milliseconds`，从而在压力测试或防谐振模拟中实现动态随机休眠间隔；此外，由于内核并未强锁 `1000 ms` 上限，通过表达式或配方传入大于 1 秒的延迟同样可生效。
3. **Host QPC 计时精度验证**：对比 Creator 窗口底部右侧状态栏显示的实时工具耗时与工具内部隐藏结果 `Processing_Time`，在 `0 ms`（`0.16` vs `0.16`）、`250.5 ms`（`250.79` vs `250.79`）、`500 ms`（`500.45` vs `500.4...`）及 `-10 ms`（`0.27` vs `0.268`）四组可完整读数的对照中两者完全一致，证实宿主与 `Processing_Time` 共享同源 `QueryPerformanceCounter` 高精度计时区间。

---

## 5. 实证结论汇总与官方手册核对清单

| 核对维度 | 官方手册（`delay_execution.html`）描述 | `.mvtool` / 二进制 / 实机核验结论 |
| :--- | :--- | :--- |
| **打开工程与改参数行为** | “打开 MVApp 或更改参数时不执行此工具，仅在单次运行或连续运行时执行” | **实测完全一致**：`Milliseconds=500.0` 打开初始仅 `0.181 ms`；`Run Once` 立即变为 `500.45 ms`。机制上依托 `_Init` / `_UpdateParams` 与宿主执行模式协同。 |
| **`Milliseconds` 上限 `1000 ms`** | 参数文档/UI 标注取值区间 `0 .. 1000`（默认 `10 ms`） | **重要补充实证**：`1000.000000` 仅存在于 `.mvtool` `<docu>` 的 `value_max` 建议框中；实机向 `.mvapp` 注入 **`1500.0`** 时正常执行 **`1500.32 ms`**（`[0; 确定]`），**无运行期硬截断**。 |
| **负值与零值边界** | 手册标注最小值 `0 ms`，未说明负数报错码 | **重要补充实证**：传入 **`0.0`** 耗时 `0.16 ms`；传入 **`-10.0`** **既不报错也无异常码**（`[0; 确定]`），安全短路至 **`0.27 ms`**。 |
| **小数（亚毫秒）分辨率** | 参数说明允许整数或实数，但未提及 Windows 计时切片行为 | **实机高精度证实**：`10.0 ms -> 10.96 ms`（无 15.6 ms Windows 粗粒台阶）；**`250.5 ms -> 250.79 ms`**，证实小数部分被完整保留而非 `floor/round` 为整数毫秒。 |
| **作用范围（整图 vs 单工具）** | 不连触发器仅延迟整条 App 执行；若延迟单个工具必须显式连接前驱/后继触发器 | **实测一致**：在 `96 -> 99 (500ms) -> 100` 链中，`[100] 评估表达式` 精确于 `延迟执行` 发射 `Default_Trigger` 后才得出 `Result = 42`（自身 `0.03 ms`）。 |

---

## 6. 实机实验矩阵、排错指南与工程最佳实践

### 6.1 `merlic_creator.exe` 实机对照实验矩阵

| # | 实验场景 | 构造参数 `Milliseconds` & 拓扑 | 实测 `Processing_Time` / 状态栏 & `Tool_State` | 实证结论 |
| :-: | :--- | :--- | :---: | :--- |
| **1** | **零延迟调度基准** | `0.0`（带触发链，`Run Once`） | **`0.16 毫秒`** (`0.16`)<br>`[0; 确定]` | 测得空白状态进出 HDevEngine + `Delay_Execution` 的纯基础调用开销约 `0.16 ms`。 |
| **2** | **默认 10 ms 高分辨率测试** | `10.0`（默认值，`Run Once`） | **`10.96 毫秒`** (`10.95...`)<br>`[0; 确定]` | 净超调仅 `+0.96 ms`，未掉入 Windows 15.6 ms 默认系统切片。 |
| **3** | **亚毫秒浮点精度测试** | `250.5`（含 `.5` 小数，`Run Once`） | **`250.79 毫秒`** (`250.79`)<br>`[0; 确定]` | **偏差仅 `+0.29 ms`**，直接证明底层未做毫秒取整且保持 `< 1 ms` 定时分辨率。 |
| **4** | **UI 最大建议值 `1000 ms`** | `1000.0`（`<docu>` 上限，`Run Once`） | **`1003.83 毫秒`** (`1003.8...`)<br>`[0; 确定]` | 稳定完成 1 秒级阻塞等待，长休眠下 OS 调度尾差约 `+3.83 ms`。 |
| **5** | **突破 `value_max` 上限测试** | `1500.0`（超过 `1000`，`Run Once`） | **`1500.32 毫秒`** (`1500.3...`)<br>**`[0; 确定]`** | **`value_max=1000` 仅为界面步进限制，运行内核照常阻塞 1.5 秒且不报错**。 |
| **6** | **负值越界保护测试** | `-10.0`（低于 `value_min=0`，`Run Once`） | **`0.27 毫秒`** (`0.268`)<br>**`[0; 确定]`** | **负数输入被工具安全屏蔽短路**，直接跳过等待而不抛出异常。 |
| **7** | **触发链串联下游生效验证** | `96 -> 99(500ms) -> 100(21*2)`，`Run Once` 后切至下游 `[100]` | 下游 `Result = 42`、`[0; 确定]`<br>下游耗时 `0.03 毫秒` | 下游卡片右上角明确接收 `延迟执行 / 默认触发器 -> 默认触发器`，严格按时序在 500 ms 延迟后完成求值。 |

#### 6.1.1 实景截图对照

**#1 零延迟调度基准（`0.0 ms`）**：测得进出 HDevEngine + `Delay_Execution` 纯基础开销约 `0.16 ms`。

![0ms 基准仅 0.16 毫秒](./images/exp_delay_0ms.png)

**#2 默认 `10 ms` 高分辨率测试**：实测 `10.96 ms`，净超调仅 `+0.96 ms`。

![默认 10ms 实测 10.96 毫秒](./images/exp_delay_10ms.png)

**#3 亚毫秒浮点精度测试（`250.5 ms`）**：实测 `250.79 ms`，证实支持小数定时分辨率。

![250.5ms 实测 250.79 毫秒证实浮点精度](./images/exp_delay_250_5ms.png)

**#4 UI 最大建议值 `1000 ms`**：实测 `1003.83 ms`，稳定完成 1 秒级阻塞等待。

![1000ms 上限实测 1003.83 毫秒](./images/exp_delay_1000ms.png)

**#5 突破 `value_max` 上限测试（`1500 ms`）**：超越 UI 上限依然真实延迟 `1500.32 ms` 且无报错。

![1500ms 超越UI上限依然真实延迟 1500.32ms](./images/exp_delay_over_max_1500ms.png)

**#6 负值越界保护测试（`-10 ms`）**：负数输入被安全短路跳过，耗时仅 `0.27 ms` 且无报错。

![负值 -10ms 安全跳过仅 0.27ms 且无报错](./images/exp_delay_negative.png)

**#7 触发链串联下游生效验证**：下游 `Evaluate Expression` 在 500 ms 延迟后正常求值输出 `42`。

![触发链串联下游评估表达式在延迟后输出 42](./images/exp_trigger_chain_eval.png)

---

### 6.2 排错要点与工程最佳实践

1. **为什么我在 Creator 中把 `Milliseconds` 调大到 500 ms，右下角却还是显示 `0.18 ms`？**
   - **原因**：`Delay_Execution` 设计上刻意在“打开 MVApp”与“编辑参数”期间豁免休眠，以防拖慢界面操作。只有真正按下工具栏 **`运行一次`**（`Run Once`）或 **`连续运行`**（`Run Continuously`）时才会触发计时阻塞。排查或验证延时是否生效时，务必先执行一次 `Run Once`。
2. **需要延迟超过 1000 ms（如等待机械臂 2.5 秒到位）怎么办？**
   - 界面步进框虽受 `<docu>` `value_max=1000` 约束，实测底层内核并未硬截断超过 1 秒的值。若工程需更长等待，可串联多个 `Delay_Execution` 工具链（最直观且受 UI 直接支持）或通过外部表达式/配方传入大于 1000 的数值，切勿假设超限会触发报警保护。
3. **只放了一个 `Delay_Execution` 却发现下游某个关键工具仍然抢跑？**
   - **原因**：未连线触发器！在没有触发器依赖的情况下，工具执行调度器允许上游/其他独立工具先于 `Delay_Execution` 运行。要“先延时再运行下游工具 X”，**必须显式连接**：`前序触发源.默认触发器 -> 延迟执行.触发器`，同时连接 `延迟执行.默认触发器 -> 工具 X.触发器`。
4. **连续运行下慎重对待长阻塞与停机响应**：
   - 虽然底层 HALCON `wait_seconds`（`HpThreadSigSecWait` / `HCancelWait`）支持中止信号唤醒，但过度把高频 `Run Continuously` 当作“忙轮询 + 固定死等”会平白拉低吞吐率且掩盖硬件触发波动；能使用相机硬件触发或通讯异步事件触发的场景，优先采用事件驱动而非盲等延时。

---

## 7. 方法论与后续跟进建议

1. **本次分析证据链路闭环**：
   - 静态：`Delay_Execution.mvtool` 4 过程与 `<docu>` 提取 + `Get_Execution_Info.mvtool` 同族对照 + `tools_zh_CN.qm` 与双语手册核验；
   - 原生层：`rea@6.10.1` 对 `merlic_creator.exe`（QPC / Win32 Sleep / `QTimer`）、`halconcpp.dll`（`HSystem::WaitSeconds`）与 `halcon.dll`（`HpThreadSigSecWait` / `HCancelWait`）的导入导出取证；
   - 动态实机：10 组 `merlic_creator.exe` 实机场景实测，实证了打开豁免、`250.5 ms` 亚毫秒浮点精度、`1500 ms` 突破上限与 `-10 ms` 安全短路三大行为规律。
2. **若需进一步追根究底（Optional Deep Dive）**：
   - 若希望精确确认 `_Init` / `_UpdateParams` 与 `Delay_Execution` 之间 `ToolHandle` 字典键名以及 `wait_seconds` 精确参数传递（或是否在宿主层额外调用 `Sleep`/`QTimer`），可在关闭 IDA 与安全允许下挂载 Frida 对 `hdevenginecpp.dll` 与 `halcon.dll!HpThreadSigSecWait` 执行一次单帧调用抓参核验。

---

## 8. 阶段 A8b 审核校验（五层证据链对账） `[观测事实]`

| 审核维度 | 核验来源 | 核验结论 |
| :--- | :--- | :--- |
| **D1 身份与契约** | `Delay_Execution.mvtool`（`7,695` B，SHA-256 `5e4e6de72668d0e4ef4b0a77eb5884f7020a8ca42036e43580016c05eed61fb9`，`halcon=26.05.0.1`） | `4/4` 公开过程（主过程 / `_Info` / `_Init` / `_UpdateParams`）、`4` `<xb>` 加密体；`Milliseconds` `type=[integer\|real] sem=number def='10' mv=false mixed=optional min=0.000000 max=1000.000000` 与正文一致。 |
| **D2 算子与原生符号** | `halconcpp.dll`（`ev_e6de4b7c...`）、`halcon.dll`（`ev_5e4c1251...`）、`merlic_creator.exe`（`ev_edecf7c2...`） | `WaitSeconds`、`HpThreadSigSecWait`、`HCancelWait`、`HResetCancelWait`、`QueryPerformanceCounter`、`QTimer` 均真实存在；内部 `<xb>` 精确调用仍标注为 `[机制级推断]`。 |
| **D3 手册与 `quick_info`** | `Tool_reference\System\delay_execution.html`（en/zh）、`quick_info\...\delay_execution.html`、`release_notes.html` | 双语手册与 `quick_info` 语义一致；`26.10.0` 发布说明 `0` 处点名本工具。 |
| **D4 `.qm` 与 `Tool_State`** | `tools\tools_zh_CN.qm` | `3` 词条全齐：`Delay_Execution => 延迟执行`、`Milliseconds => 毫秒`、`ToolHandle => ToolHandle`；实机 `0`/`10`/`250.5`/`500`/`1000`/`1500`/`-10` 均返回 `[0; 确定]`。 |
| **D5–D7 贴图 / 图表 / 卫生** | `./images/*.png`、`audit_doc_compliance.ps1`、`audit_links_and_assets.ps1` | 完整保留既有 **`10` 张**正文独立铺图（`0` 表格内嵌图）；本批补齐架构图与原理图，达 **`4` 类 Mermaid 图齐全**（`0` HTML 标签）。 |
