# `Measure_Row_Spacing`（测量行间距）逆向分析与技术说明

> **分析目标**：`merlic_creator.exe` 中的「测量行间距」（`Measure_Row_Spacing`）工具  
> **工具源文件**：`Measure_Row_Spacing.mvtool`（`38,362` B，SHA-256 `f12e1a2dd20a776012e7374a181cd82f3217728998294b8211378290b801120c`，`halcon_version="26.05.0.1"`，含 **8** 个过程：`6` `public` + `2` `access="local"`；`<xb>` 过程体加密）  
> **共享依赖库**：`MERLICHelper.hdpl`（`134,009` B） | `ToolShares.hdpl`（`196,838` B）  
> **官方手册**：`measure_row_spacing.html`（中/英文手册与 QuickInfo）  
> **官方示例工程**：`calibrate_for_ruler_simple.mvapp` | `calibrate_for_ruler_distorted.mvapp` | `calibrate_for_ruler_changed_distance.mvapp`  
> **交互与渲染机制**：[`EasyTouch 交互与渲染机制深度解析`](../../../../通用/EasyTouch交互与渲染机制深度解析.md)（路线二：仅单选 `easyTouch` 型，不支持 `easyTouch+`）

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

1. **直接观测事实**：
   - **REA 原生二进制取证（`rea@6.10.1`）**：
     - 对 `merlic_creator.exe`（`79,586,168` B，PE32+ x86_64，SHA-256 `fa753a1ef77bd31441d1f3133a26f444c58ddcd4ba3d427c6a490da845344b77`）执行 `inspect-pe-imports`（Evidence ID `ev_6a1f62a0c51505809423e864f011b17485fe098eb303589a6040c2515a2cb150`）、`inspect-binary-hardening`（`ev_4e3059ec4c66a0ec5418182d16958935a5f775c9f083175366b9973c62b97a16`）、`inspect-pe-resources`（`ev_a2187e99b325a93e80978ee1ef784d83121c3f76bf5b0705c1e3e919a5af90e0`）、`inspect-pe-load-config`（`ev_8b0404a4a1eb6ff944061bcfc7080a811957fc130d84a6469fb119b2fcdc68a0`）与 `audit-release-exposure`（`ev_14161ae10dcb03cf9e8eb03d59bade2795b3d86a164c8eae7ea44fd658fa72b1`）：证实其采用 Wibu CodeMeter AxProtector 保护（`__wibu00`–`__wibu0d`，含 4 个位于 `__wibu05` 的 TLS 回调与 `__wibu02` Security Cookie），导入 `Qt6CoreMVTec.dll`（`937`）、`Qt6GuiMVTec.dll`（`507`）、`Qt6WidgetsMVTec.dll`（`1754`）、`Qt6QmlMVTec.dll`（`81`）、`Qt6QuickMVTec.dll`（`74`）、`hdevenginecpp.dll`（`81`）、`halconcpp.dll`（`191`）、`halconc.dll`（`9`）与 `halcon.dll`（`3`），且暴露 CodeView PDB 构建路径 `D:\merlic\prod\workspace\merlic_branches_26_10\output\bin\x64-win64\symbols_stripped\merlic_creator.pdb`。
     - 对运行库执行 `inspect-native-exports`：`halcon.dll`（`73,696,632` B，SHA-256 `91678330dc0862ef23352c0ca2bee4b88b2582a0aa323c2f2355056e7eb26c61`，`7,344` 导出，`ev_57fdefddbb75b303d2ef181ca79e4a125a43dac5098e77a024c512386e1dd1ba`）、`halconcpp.dll`（`6,488,952` B，SHA-256 `12b39600f5449b17a95ddddd7a895801b6ed61886ce0e529d1d38a49bb36a4a6`，`13,824` 导出，`ev_167640cdd140dce364b25907bd1199636d63a7f249112ac762f4c6a47c4c473e`，暴露 `HMeasure::GenMeasureRectangle2`、`HMeasure::MeasurePairs`、`HMeasure::SetFuzzyMeasure`、`HMeasure::SetFuzzyMeasureNormPair`、`HMeasure::FuzzyMeasurePairs`、`HMeasure::FuzzyMeasurePairing`）与 `hdevenginecpp.dll`（`26,530,168` B，SHA-256 `7092d0098dd00472b39b6eef12b98f77a3fd4c00609483d374eb5ac3dabd4d83`，`1,045` 导出，`ev_c881549d39e6511aa262450b784dd72b0ceff520910d042f52e62acad360a9e7`）。
     - 通过 `REA_IDA_MCP_CONFIG` 连接 `merlic_creator.exe.i64` 验证（`ev_7abbb728fa181c4d23e9f1f6b6dce0f60c66efea2f55fa706ec5d3fd100c5414`、`ev_ee9a3e1c6f9ff2fe807c2dd6f6ee23a30903263c77455e07cd42962cb36586f4`、`ev_a73dd2b95b6e2a1224062e89087feba2560c00eced44171de6bd3f7f76c95958`）：ILT 段（`0x143d39260..0x143d3a470`）存在 59 条 `HDevEngineCpp` 明文接口符号，而静态 `.i64` 中业务代码段被 `__wibu00` 加密，故对 `0x1408f1940`（`SetInputCtrlParamTuple`）等 IAT 槽的静态交叉引用均为 `0`。
   - **`.mvtool`、`.hdpl` 与 `.qm` 静态明文取证**：提取 `Measure_Row_Spacing.mvtool` 全部 8 个过程的 `<interface>` 与 `<docu>` 约束，对照 `Measure_Parallel_Edges.mvtool`、`Measure_Opposite_Edges.mvtool`、`ToolShares.hdpl` 与 `MERLICHelper.hdpl`；从 `tools_zh_CN.qm` 提取出直接指向底层算子的状态串 **`'Internal error when executing fuzzy_measure_pairs()' => '执行模糊测量对时出现内部错误()'`**、单 ROI 警告与 `easyTouch+` 不支持提示。
   - **全部 3 个官方 `.mvapp` 与几何数学验算**：解析 `calibrate_for_ruler_simple.mvapp`、`calibrate_for_ruler_distorted.mvapp` 与 `calibrate_for_ruler_changed_distance.mvapp` 的 `merlic_program.xml`，证实 `Object_Widths` 与 `Parallel_Edges` **严格呈完全逆序对应**，并离线验证恒等式 $d_i \approx g_i + (w_i + w_{i+1})/2$（最大非线性畸变/投影偏差 `< 1.6e-4 mm`）。
   - **`merlic_creator.exe` 实机运行与边界对照实验**：实机捕获 13 组截图，直接观测全端口展开、去标定像素退化、极性反转（`light_to_dark` vs `dark_to_light` 互换对象与间隔）、双 ROI 末位覆盖警告（`[1; ...]`）、高对比度报错（`[3; ...]`）、单对象退化（`N=1` 时 `[0; 确定]` 且 `Gap_Widths=[]`、`Center_Distances=[]`）、极短 ROI 实测触发 **`[100; 执行模糊测量对时出现内部错误()]`**，以及与官方手册的面板分组/边界差异。
2. **算法级推断**：
   - 基于 `tools_zh_CN.qm` 中显式报错 `fuzzy_measure_pairs()`、`Creator` 实机在窄 ROI（`l1=10..18, Edge_Width=5.744`）上直接复现错误 `[100; 执行模糊测量对时出现内部错误()]`、以及 `halconcpp.dll` 导出的 `HMeasure` 类方法族与本工具全部 5 个边缘参数（`Edge_Contrast`、`Edge_Width`、`Edge_Transition`、`Reference_Object_Width`、`Object_Width_Tolerance`），推断运行期主测量内核采用 HALCON 1D 模糊卡尺边缘对框架（`gen_measure_rectangle2` $\to$ `set_fuzzy_measure` / `set_fuzzy_measure_norm_pair` $\to$ `fuzzy_measure_pairs`），再按 `Calibration_Data` 将像素区间与平行边缘对映射至世界平面。
   - 结合 `Measure_Row_Spacing_UpdateParams(ToolHandle, UpdatedParameterName, ROI -> ROI_Out)` 签名与 `MERLICHelper.hdpl` 的 `Me_allow_only_one_roi`，推断参数更新回调内部强制截断多 ROI 仅保留最后一条。
3. **未观测 / 未知项**：
   - `.mvtool` 8 段 `<xb>` 加密过程体未解密，且本次未进行运行期 Frida `HLICallProcedure` 逐算子挂钩，因此 `fuzzy_measure_pairs` 模糊隶属函数（如 `'size'` / `'position'` / `'gray'`）的确切控制点斜率、`Edge_Width` 到 HALCON `Sigma` 的系数（如直接透传或 `0.5 * Edge_Width`）、`_Learn` 与 `_LearnMulti` 估算参考宽度的内部启发式规则、以及 `Center_Distances` 在非均匀透视标定下使用像素中点投影还是已标定矩形中心欧氏距离，均保留为未直接观测项。

---

## 1. 宿主与算法分工（`merlic_creator.exe` vs `.mvtool` vs 共享库）

在 MERLIC 26.10 中，「测量行间距」（`Measure_Row_Spacing`）同样遵循 **“Qt6/HDevEngine 宿主编排 + `.mvtool` 过程封装 + HALCON 算子内核”** 的三层解耦架构：

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层（UI 与生命周期编排）** | `merlic_creator.exe`（Qt6 + `hdevenginecpp.dll`） | 1. 启动/加载工具时调用 `_Info` 解析面板布局（仅允许左上角 `roi_rect2` 旋转矩形绘制，其余几何工具置灰；默认将 `Reference_Object_Width` 与 `Object_Width_Tolerance` 置于可见基本栏，`ROI` 与 `Alignment_Data` 折叠在 `+` 下）；<br>2. 通过 `HDevProcedureCall::SetInputCtrlParamTuple` / `SetInputIconicParamObject` / `Execute` / `GetOutputCtrlParamTuple` 调度 `_Init`、`_UpdateParams` 与主过程 `Measure_Row_Spacing`；<br>3. 转发图像画布鼠标事件至 `_MouseMoved` / `_MouseClicked` 实现单选 `easyTouch`（无 `Training` 切换面板，按住 `Ctrl` 无效或提示不支持 `easyTouch+`）；<br>4. 注入宿主标准字段：`Tool_State`、`Processing_Time`、`Default_Trigger` / `Trigger_`。 |
| **工具逻辑层** | `Measure_Row_Spacing.mvtool` | 封装全部 8 个过程（6 个 `public` + 2 个 `local`：`_Learn` 与 `_LearnMulti`），完成 `ROI` 单一性校验、与 `Alignment_Data` 刚体联动、`fuzzy_measure_pairs` 边缘对提取、与 `Calibration_Data` 坐标转换及 `Object_Widths` / `Gap_Widths` / `Center_Distances` / `Parallel_Edges` 组装。 |
| **共享与算子内核层** | `MERLICHelper.hdpl`、`ToolShares.hdpl`、`halcon.dll` | `MERLICHelper.hdpl` 提供 12 元 ROI 元组构建与校验原语（`Me_add_roi_support_rectangle`、`Me_allow_only_one_roi`、`Me_get_rect`、`Me_insert_rect` 等）；`halcon.dll` / `halconcpp.dll` 提供 1D 卡尺测量算子（`gen_measure_rectangle2`、`fuzzy_measure_pairs` 等）及相机标定坐标映射。 |

#### 图 ①：架构图（1D 模糊测量对与单选 `easyTouch` 分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Measure_Row_Spacing.mvtool (6 public + 2 local / 8 xb)"]
    MVT --> HLP["MERLICHelper.hdpl (Me_allow_only_one_roi)"]
    MVT --> FUZ["halconcpp.dll::HMeasure (GenMeasureRectangle2 + FuzzyMeasurePairs)"]
    FUZ --> OUT["Parallel_Edges (逆序) + Object_Widths + Gap_Widths + Center_Distances"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
**沿着唯一矩形 `ROI` 的方向箭头，在单通道灰度（或彩色第 1 通道）图像中基于设定的对比度、边缘宽度、极性与参考对象宽度容差，批量检出一排重复排列的平行边缘对，返回每个目标对象对应的矩形 `Parallel_Edges`、逐个对象宽度 `Object_Widths`、相邻对象间净间隔 `Gap_Widths` 与相邻对象中心节距 `Center_Distances`；当接入 `Calibration_Data` 时自动将像素坐标与长度全部映射为物理世界单位（如 `mm`）。**

### 2.2 MERLIC Creator 实景界面与区域对照

#### 图 1：`calibrate_for_ruler_changed_distance.mvapp` 全端口展开实景

![MERLIC Creator 中测量行间距全端口展开实景](./images/creator_changed_expanded.png)

对照上图逐区域拆解本工具在 `merlic_creator.exe` 中的真实交互与数据流：
1. **顶部连接器与输入参数栏（全展开）**：
   - 上游 `从文件获取图像` 连入蓝色 `图像` 端口，`标定相机`（`Calibrate_Camera`）连入 `标定数据` 端口；
   - 展开顶部 `+` 后完整露出隐藏输入 **`ROI`** 与 **`对齐数据`**（`Alignment_Data`），加上默认可见的 5 个数值/枚举参数：**`边缘对比度 = 23`**、**`边缘变换 = 亮到暗`**、**`边缘宽度 = 5.744186`**、**`参考对象宽度 = 7.0`**、**`参考对象容差 = 2.65`**。
   - **重要界面事实**：与官方手册将 `参考对象宽度`、`参考对象容差` 归入“其他参数”不同，Creator 实际默认把这两项直接摆在顶部可见栏（仅 `ROI` 与 `对齐数据` 隐藏在 `+` 内）。
2. **左侧工具栏与中央图形窗口**：
   - 工具标签栏只有蓝底 **`测量行间距`**（无 `处理 / 训练` 切换条）；
   - 竖排 ROI 工具条中，适应窗口/放大/缩小可用，点、线段、正矩形、圆 4 项几何绘制按钮全部**置灰禁用**，**仅旋转矩形（`roi_rect2`）按钮可用**；
   - 图像上方刻度区叠加着 1 个大 `ROI` 蓝框（沿刻线排列方向向右）以及 59 个紧贴黑色刻线的紫色小矩形 **`Parallel_Edges`**。
3. **右侧快速帮助与底部结果区**：
   - 右侧 QuickInfo 明确提示支持 `easyTouch`（悬停预览平行边对、单击确认参数）及手绘 `roi_rect2`（“ROI 的方向必须与间隔相同”），无 `easyTouch+` 指引；
   - 底部全展开结果依次为：**`平行边`**（ROI 图标）、**`对象宽度 = [0.50061463; 0.5170...]`**、**`间隔宽度 = [0.45120251; 0.5241...]`**、**`中心距离 = [0.96019356; 1.0260...]`**、**`处理时间 = 6.484`**（默认折叠于 `+`）、**`工具状态 = [0; 确定]`**，右下角状态栏显示本次耗时 `6.48 毫秒`。

#### 图 2 & 图 3：另外两个官方尺规标定工程实景（`simple` vs `distorted`）

![calibrate_for_ruler_simple 中的测量行间距实景](./images/creator_ruler_simple.png)

![calibrate_for_ruler_distorted 中经 Rectify_Image 校正后的测量行间距实景](./images/creator_ruler_distorted.png)

- **拓扑差异对比**：
  - `calibrate_for_ruler_simple.mvapp`（图 2）与 `changed_distance` 同为 `Acquire -> Calibrate_Camera -> Measure_Row_Spacing -> Evaluate_Expression` 直连模式（本例中 `ROI` 方向 `phi = 3.13513 rad`，箭头**指向左侧**，仍正常运行）；
  - `calibrate_for_ruler_distorted.mvapp`（图 3）在标定与测量之间插入了 `Rectify_Image`（`校正图像`），由其向 `Measure_Row_Spacing` 传入 `已校正的图像` 与 `已调整的标定数据`（可见图像四周因去镜头桶形畸变产生黑色填充边），将 64 条刻线均值收敛至 `1.0084 mm`（标准差 `4.594 µm`）。

---

### 2.3 核心工作流程、坐标机制与输出几何定义

1. **单通道与图像类型约束**：
   - `.mvtool` `<docu>` 严格限定 `Image` 为单通道 `byte` 类型（`multichannel="false"`）；若传入 RGB 彩色图像，仅提取第 1 通道（红通道）进行边缘梯度检测；若传入非 `byte`（如 16 位深度图/浮点图），报 `Tool_State` 错误（`只能处理字节图像`）。
2. **仅支持单一矩形 `ROI`（末位优先原则）**：
   - 仅支持 `rectangle`（旋转矩形），不支持点、线、圆或正矩形（传入不支持类型时会忽略并提示 `忽略了某些类型不受支持的 ROI。仅支持“矩形”类型的 ROI。`）。
   - 与 `Determine_Alignment_With_Straight_Border` 支持多框联合拟合不同，本工具**仅处理 1 个矩形 `ROI`**。若通过工具栏绘制或上游连线传入多个 `ROI`，工具**只取最后创建的那个 `ROI`**，同时在 `Tool_State` 给出警告代码 **`1`**（`此工具仅支持单一 ROI。仅使用最后一个。`）。
3. **`Alignment_Data` 与 `Calibration_Data` 的正交分工**：
   - **`Alignment_Data`**（6 元 `hom_mat2d`，默认单位阵 `[1,0,0,0,1,0]`）：在执行测量**之前**对输入的 `ROI` 施加刚体仿射变换，使测量框跟随上游定位到的工件平移与旋转（不重采样整张图像）。
   - **`Calibration_Data`**（17 元相机标定数据，默认空）：在检测到平行边缘对**之后**，将像素坐标系的测量结果转换至现实世界平面坐标系（单位随 `Calibrate_Camera` 设定，示例工程为 `mm`）；若未连接 `Calibration_Data`，所有宽度与距离均直接输出**像素值（`px`）**，且 `Parallel_Edges` 中的世界坐标字段置为 `'no_calib'` / `-1`。
4. **三个核心距离输出及 `Parallel_Edges` 的精确定义与顺序规律**：
   假设沿搜索箭头方向检出 $N$ 个对象（即 $N$ 组边缘对 $O_0, O_1, \dots, O_{N-1}$），各边缘对按以下定义计算：
   - **`Object_Widths[i]`（$w_i$，$i = 0 \dots N-1$）**：同一个对象两侧平行边缘之间的距离（共 $N$ 个值）。
   - **`Gap_Widths[i]`（$g_i$，$i = 0 \dots N-2$）**：相邻两个不同对象 $O_i$ 与 $O_{i+1}$ 面对面边缘之间的净间隔距离（共 $N-1$ 个值）。
   - **`Center_Distances[i]`（$d_i$，$i = 0 \dots N-2$）**：相邻对象 $O_i$ 与 $O_{i+1}$ 各自平行边缘对中点之间的距离（共 $N-1$ 个值）。对于周期性刻线/引脚而言，**`Center_Distances` 才是真正的节距（Pitch）**，在一维平行近似下严格满足：
     $$d_i \approx g_i + \frac{w_i + w_{i+1}}{2}$$
     当仅检出 **1 个对象（$N=1$）** 时，`Object_Widths` 返回 1 个值，而 `Gap_Widths` 与 `Center_Distances` 均返回**空元组 `[]`**，`Tool_State` 仍为 `[0; 确定]`（已实机验证）。
   - **重要实证发现 — `Object_Widths` 与 `Parallel_Edges` 的排列顺序严格相反**：
     对全部 3 个官方 `.mvapp`（`simple` $N=66$、`distorted` $N=64$、`changed_distance` $N=59$）逐条解码比对证实：
     - **`Object_Widths`（以及 `Gap_Widths`、`Center_Distances`）**：**始终按 `ROI` 方向箭头 `phi` 的前进顺序排列**（例如 `phi ≈ 0` 从左到右递增，`phi ≈ π` 从右到左递增）；
     - **`Parallel_Edges`（12 元素/矩形）**：**始终以完全逆序存放**（即 `Parallel_Edges[k]` 对应 `Object_Widths[N - 1 - k]`，最大偏差 `0.000000`），且 12 元组中的 `[9]` 直接存放该对象已标定/未标定的完整宽度 $w$！若下游按索引对齐每个平行边缘矩形与其宽度，必须注意这一逆序关系。

#### 图 ②：原理图（周期条纹投影与 `Object_Widths` / `Gap_Widths` / `Center_Distances` 关系）

```mermaid
flowchart LR
    ROI["单一旋转矩形 ROI (箭头方向 = 行间距方向 Phi)"] --> PROF["1D 灰度投影平均 -> 模糊边缘对提取"]
    PROF --> OBJ["O_0..O_{N-1}: Object_Widths (w_i)"]
    OBJ --> GAP["相邻间隙: Gap_Widths (g_i)"]
    OBJ --> PIT["节距: Center_Distances (d_i = g_i + (w_i+w_{i+1})/2)"]
    OBJ --> REV["Parallel_Edges 按 N-1..0 逆序存储"]
```

---

### 2.4 底层算法原理与单选 `easyTouch` 学习机制

#### （1）运行期主测量内核：HALCON 1D 模糊边缘对测量（`fuzzy_measure_pairs`）
结合 `tools_zh_CN.qm` 中暴露的底层算子报错原语 **`Internal error when executing fuzzy_measure_pairs()`**、`halconcpp.dll` 导出的 `HMeasure` 方法表、工具面板的全部 5 个参数，以及实机短 `ROI` 复现错误 `100` 的实证，可确认 `Measure_Row_Spacing` 并非使用 2D Metrology，而是走 **HALCON 一维卡尺模糊边缘对（1D Fuzzy Measure Pairs）** 管线：
1. **构建 1D 矩形测量句柄（推断为 `gen_measure_rectangle2`）**：
   - 将（经 `Alignment_Data` 变换后的）单一矩形 `ROI` 的中心 `(Row, Column)`、方向 `Phi`、半长 `Length1`、半宽 `Length2` 及图像尺寸传入，创建沿 `Phi` 轴向一维投影的测量句柄；
   - 因此，**`ROI` 的方向箭头 `Phi` 必须垂直于待测刻线（即与行间距延伸方向一致）**，垂直方向 `Length2` 范围内的灰度会被投影平均以抑制局部噪点。
2. **设置模糊评分函数（推断为 `set_fuzzy_measure` / `set_fuzzy_measure_norm_pair`）**：
   - 将 **`Reference_Object_Width`**（期望参考对象宽度 $W_{\text{ref}}$）与 **`Object_Width_Tolerance`**（容差比值 $\tau \in [0, 5]$，默认 `0.9` 即 `±90%`）绑定到模糊隶属函数上（用于对候选边缘对宽度的合理性打分与筛选，只保留落在容差包络内的成对边缘，避免漏检后误将相邻对象的远端边缘配成假宽对象）。
   - **关键澄清（实测已证实）**：`Reference_Object_Width` 只是搜索先验，**绝不强制输出宽度等于它**。例如在 `changed_distance` 中 `Reference_Object_Width = 7.0 px`，实际测出黑刻线宽约 `10.3–10.7 px`（相对差异约 `47%–53%`，远低于 `Object_Width_Tolerance = 2.65` 即 `265%` 上限），全部 59 条刻线均顺利检出。
3. **执行模糊边缘对提取（实证 `fuzzy_measure_pairs`）**：
   - 传入高斯平滑尺度（由 `Edge_Width ∈ [1, 10]` 控制，对应 HALCON `Sigma`）、梯度幅度门限 `Edge_Contrast ∈ [1, 255]`、以及极性 `Edge_Transition`（`light_to_dark` $\to$ `'negative'` / `dark_to_light` $\to$ `'positive'` / `any` $\to$ `'all'`，按**从对象外侧到内侧**定义首条边极性）；
   - **极性如何决定谁是“对象”、谁是“间隔”**（已实机验证，见图 5）：
     - 若设置 `light_to_dark`（亮到暗）：从左向右扫描时，先遇到“亮→暗”下降沿作为对象左边界，紧接着遇到“暗→亮”上升沿作为对象右边界 $\implies$ **黑色刻线被识别为“对象”（`Object_Widths`）**，两刻线之间的白色空白被识别为“间隔”（`Gap_Widths`）；
     - 若设置 `dark_to_light`（暗到亮）：先遇到“暗→亮”上升沿、再遇到“亮→暗”下降沿 $\implies$ **白色空白区域反过来成为“对象”（`Object_Widths`）**，黑色刻线反而成为“间隔”（`Gap_Widths`）！
4. **物理标定映射与边界失败特征**：
   - 当 `Calibration_Data` 非空时，将每对亚像素边沿端点经相机内参/畸变与世界平面外参（`image_points_to_world_plane` 同源映射）换算为世界坐标，再求取欧氏距离得到 `Object_Widths`、`Gap_Widths`、`Center_Distances` 及 12 元 `Parallel_Edges`；
   - 当 `ROI` 沿测量方向过短（实测如 `l1 = 10..18 px` 且 `Edge_Width = 5.744`）导致测量轮廓长度不足以容纳高斯核/模糊配对窗口时，`fuzzy_measure_pairs()` 直接抛出异常并由工具捕获返回 **`[100; 执行模糊测量对时出现内部错误()]`**。

#### （2）单选 `easyTouch` 交互与双本地学习过程（`_Learn` vs `_LearnMulti`）
从 `Measure_Row_Spacing.mvtool` 的过程签名可见，本工具是测量家族中**唯一同时拥有 `_Learn` 与 `_LearnMulti` 两个内部学习过程**的工具：
- **`Measure_Row_Spacing_Learn`（单对象边对学习）**：传入 `(Image, ToolHandle, MouseCoordinateY, MouseCoordinateX, LengthEdge)`，在光标所在坐标附近探测单个候选对象的一对平行边，估算 `Edge_Contrast`、`Edge_Width`、`Edge_Transition`、矩形几何与 `PairWidth`（供单步或局部边对标定）；
- **`Measure_Row_Spacing_LearnMulti`（多对行间距学习）**：除光标坐标外还接收 **`WidthTolerance`**（即 `Object_Width_Tolerance`），同时输出 `TempEdges` 与 **`RectangleROI`**（覆盖整排重复对象的大矩形框）以及推荐的 `Edge_Contrast`、`Edge_Width`、`Edge_Transition`、`PairWidth`（映射为 `Reference_Object_Width_Out`）！
- **鼠标停放侧如何决定对象 vs 间隔**：
  - 鼠标指针停在边缘某侧时，`easyTouch` 将**指针所在一侧解释为“待测对象内部”**、另一侧解释为“间隔”；
  - 由于 `Edge_Transition` 是**由外到内**判定的：若指针停在**暗色刻线内部**（低灰度侧），从外（亮）到内（暗）即 **`light_to_dark`**；若指针跨过边缘停在**亮色空白内部**（高灰度侧），从外（暗）到内（亮）即 **`dark_to_light`**。
- **单选特性（无 `easyTouch+`）**：`_MouseMoved` 与 `_MouseClicked` 均不接收旧的 `ROI` 参数（与 `Measure_Parallel_Edges_MouseClicked` 接收 `ROI` 不同！），每次左键单击直接**覆盖**生成全新的单一 `ROI_Out` 和 4 项学习参数；按住 `Ctrl` 点击会触发 `easyTouch+ 不支持本工具`。

---

## 3. `.mvtool` 全部 8 个过程签名全集

提取自 `D:\wt\MVTec\MERLIC-26.10\tools\Measure_Row_Spacing.mvtool`（共 **8** 个过程：`6` 个 `public` + `2` 个 `access="local"`）：

| # | 过程名 | 作用域 | 精确参数签名（`io` / `ic` → `oo` / `oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Measure_Row_Spacing` | `public` | `io:(Image)` `ic:(ToolHandle, ROI, Alignment_Data, Calibration_Data, Edge_Contrast, Edge_Transition, Edge_Width, Reference_Object_Width, Object_Width_Tolerance)` → `oc:(Parallel_Edges, Object_Widths, Gap_Widths, Center_Distances)` | **主执行过程**：校验单通道图与唯一矩形 `ROI`，应用 `Alignment_Data` 后执行模糊平行边对测量，若接有 `Calibration_Data` 则映射世界坐标，输出平行边矩形、对象宽、间隔宽与中心距。 |
| 2 | `Measure_Row_Spacing_Info` | `public` | `∅` → `oc:(Version, Configuration, Training)` | **元数据宣告**：向 `merlic_creator.exe` 汇报版本、仅启用 `roi_rect2`、默认折叠 `+` 项（`ROI`、`Alignment_Data`、`Processing_Time`）及关闭离线 `Training` 模式。 |
| 3 | `Measure_Row_Spacing_Init` | `public` | `ic:(ToolHandle)` → `∅` | **实例初始化**：初始化绑定的 `ToolHandle` 内部状态句柄/字典。 |
| 4 | `Measure_Row_Spacing_Learn` | `local` | `io:(Image)` `ic:(ToolHandle, MouseCoordinateY, MouseCoordinateX, LengthEdge)` → `oo:(Edges)` `oc:(Edge_Contrast, Edge_Width, Edge_Transition, Row, Column, Angle, Length1, Length2, PairWidth, IsOkay)` | **局部单对象学习过程**：在光标位置附近估算单对平行边及其对比度、宽度、极性与 `PairWidth`。 |
| 5 | `Measure_Row_Spacing_LearnMulti` | `local` | `io:(Image)` `ic:(ToolHandle, MouseCoordinateY, MouseCoordinateX, WidthTolerance)` → `oo:(TempEdges, RectangleROI)` `oc:(Edge_Contrast, Edge_Width, Edge_Transition, Row, Column, Angle, Length1, Length2, PairWidth, IsOkay)` | **行间距整排扩展学习过程**：结合 `WidthTolerance` 从参考边对向整排扩展搜索同宽重复平行边，生成建议长矩形 `RectangleROI` 与高亮轮廓 `TempEdges`。 |
| 6 | `Measure_Row_Spacing_MouseClicked` | `public` | `io:(Image)` `ic:(ToolHandle, MouseCoordinateX, MouseCoordinateY, MouseButton, Object_Width_Tolerance, Edge_Contrast, Edge_Width, Edge_Transition, Reference_Object_Width, Alignment_Data)` → `oc:(ROI_Out, Edge_Contrast_Out, Edge_Width_Out, Edge_Transition_Out, Reference_Object_Width_Out)` | **easyTouch 点击回调**：确认选区，返回单一新矩形 `ROI_Out` 并自动更新对比度、边宽、极性与参考对象宽度（注意不调整 `Object_Width_Tolerance`）。 |
| 7 | `Measure_Row_Spacing_MouseMoved` | `public` | `io:(Image)` `ic:(ToolHandle, MouseCoordinateX, MouseCoordinateY, MouseButton, Object_Width_Tolerance, Alignment_Data)` → `oo:(TmpEdges_Out, TmpROI_Out)` | **easyTouch 悬停回调**：光标移动时实时返回预览平行边 XLD（`TmpEdges_Out`）与建议搜索矩形 XLD（`TmpROI_Out`）。 |
| 8 | `Measure_Row_Spacing_UpdateParams` | `public` | `ic:(ToolHandle, UpdatedParameterName, ROI)` → `oc:(ROI_Out)` | **参数联动回调**：当参数或绘制的 `ROI` 变更时触发，强制单 `ROI` 规则（仅保留最后创建的矩形）并输出规范化后的 `ROI_Out`。 |

---

## 4. 全量端口、默认值与隐藏属性矩阵

> 下面结合 `Measure_Row_Spacing.mvtool` `<docu>`、3 个官方 `.mvapp` XML 与 Creator 实机全展开截图（图 1），严格区分**默认可见端口**与**`+` 隐藏端口**。

### 4.1 输入与控制端口（`parameter_group="execute"`，无 `training` 组）

| 分区与展开方式 | 端口名（中/英） | 方向 & 类型 (`sem_type`) | `.mvtool` 默认值与范围 | 说明与实测细节 |
| :--- | :--- | :--- | :--- | :--- |
| **左上基础可见** | `Image`（图像） | `io` / `image` (`byte`) | 单通道字节图像（`multichannel="false"`） | 仅支持 `byte` 图像；若输入彩色图像，只抽取第 1 通道（红通道）处理。 |
| **左上基础可见** | `Calibration_Data`（标定数据） | `ic` / `calib_data` (`integer`) | 空 | 来自 `Calibrate_Camera` 或 `Rectify_Image`；接入后所有长度结果与 `Parallel_Edges` 世界字段自动转为物理坐标（如 `mm`），断开时退化为像素 `px`。 |
| **左上基础可见** | `Edge_Contrast`（边缘对比度） | `ic` / `grayval` (`integer`) | 默认 `10`（`[1, 255]`） | 边缘灰度梯度最低阈值。`easyTouch` 点击可自动学习并写入整数或高精实数（如 `distorted` 实测 `63.1431`）。 |
| **左上基础可见** | `Edge_Transition`（边缘变换） | `ic` / `string` | 默认 `any`（可选 `light_to_dark` / `dark_to_light` / `any`） | **由对象外侧到内侧**的灰度跳变极性；决定将暗条纹还是亮间隔作为被测“对象”。 |
| **左上基础可见** | `Edge_Width`（边缘宽度） | `ic` / `extent` (`integer, real`) | 默认 `2` px（`[1.0, 10.0]`） | 边缘过渡带宽度（高斯滤波尺度），**非对象整体宽度**。`easyTouch` 自动标定写入浮点值（如 `5.744186`）。 |
| **左上基础可见** | `Reference_Object_Width`（参考对象宽度） | `ic` / `extent` (`integer, real`) | 默认 `2` px（`[0.0, 500.0]`） | **实测在 Creator 默认可见**（手册误写为“其他参数”）。用于定义搜索同排其他边缘对时的先验期望对象像素宽度，经 `easyTouch` 自动标定更新。 |
| **左上基础可见** | `Object_Width_Tolerance`（参考对象容差） | `ic` / `extent` (`integer, real`) | 默认 `0.9`（`[0.0, 5.0]`） | **实测在 Creator 默认可见**（手册误写为“其他参数”）。允许实际对象宽度相对 `Reference_Object_Width` 偏离的最大**无量纲比值**（`0.9` = `±90%`，`2.65` = `265%`），`easyTouch` 不会修改该值。 |
| **左上 `+` 展开** | `ROI` | `ic` / `roi` (`multivalue`) | 空（默认 `hidden="true"`） | 仅支持 1 个 `rectangle` 类型 ROI；多 ROI 仅取最后创建者并报警告 `[1]`。连线自上游时手绘锁死。 |
| **左上 `+` 展开** | `Alignment_Data`（对齐数据） | `ic` / `hom_mat2d` (`real`) | `[1,0,0,0,1,0]`（默认 `hidden="true"`） | 6 元刚体变换矩阵；在测量前对 `ROI` 做平移旋转随动，不做整图重采样。 |
| **内部透传** | `ToolHandle` | `ic` / `tool_handle` (`integer`) | 宿主分配 | Creator `_Init` 创建的工具状态字典句柄，不在 ToolBoard 显示。 |

### 4.2 输出结果与宿主字段

| 类别 | 结果名（中/英） | 方向 & 类型 (`sem_type`) | 默认可见 | 含义与实测格式 |
| :---: | :--- | :--- | :---: | :--- |
| **基本结果** | `Parallel_Edges`（平行边） | `oc` / `roi` (`rectangle[]`) | 是 | 每个检出对象对应 12 个元组元素的旋转矩形 ROI（共 $12N$ 个元素）。**顺序与 `Object_Widths` 完全相反**；垂直于箭头方向的两条边即为测得的平行边缘。 |
| **基本结果** | `Object_Widths`（对象宽度） | `oc` / `extent` (`real[]`) | 是 | 按 `ROI` 箭头方向顺序排列的各对象宽度数组（长度 $N$；单位为 `px` 或标定世界单位）。 |
| **基本结果** | `Gap_Widths`（间隔宽度） | `oc` / `extent` (`real[]`) | 是 | 相邻不同对象之间的净间隔数组（长度 $N-1$；$N=1$ 时为空 `[]`）。 |
| **基本结果** | `Center_Distances`（中心距离） | `oc` / `extent` (`real[]`) | 是 | 相邻对象中心点之间的距离数组（长度 $N-1$；$N=1$ 时为空 `[]`）。 |
| **基本结果** | `Tool_State`（工具状态） | `oc` / `tool_state` | 是 | MERLIC 宿主状态元组：`[0, Ok]` 正常、`[1, ...]` 单 ROI 警告、`[3, ...]` 查找失败、`[100, ...]` 底层算子内部异常。 |
| **附加结果** | `Processing_Time`（处理时间） | `oc` / `profiling` (`double`) | **否（`+`）** | 最近一次执行耗时（ms）。 |
| **宿主触发** | `Default_Trigger` / `Trigger_` | 宿主 `TriggerParameter` | 是 / `+` | 串行执行触发输出及可选条件输入触发。 |

### 4.3 `Parallel_Edges` 12 元组编码结构解析（来自 `.mvapp` XML 实测）

以 `calibrate_for_ruler_changed_distance.mvapp`（$N=59$，`Parallel_Edges` 共 $59 \times 12 = 708$ 元素）首条记录 `Parallel_Edges[0..11]` 为例：

| 索引 | 实测值（`changed_distance` 首记录） | 含义与验证结论 |
| :---: | :--- | :--- |
| `[0]` | `'rectangle'` | ROI 类型标识（旋转矩形） |
| `[1]` | `79.61123657226562` | 矩形中心像素行坐标 `row_px` |
| `[2]` | `1261.368408203125` | 矩形中心像素列坐标 `col_px`（对应最右端第 59 条刻线！） |
| `[3]` | `-0.0009900632236106318` | 矩形方向角 `phi`（rad，直接继承输入 `ROI` 方向） |
| `[4]` | `9.791748046875` | 对象全宽像素长度 `width_px`（注意：对应 `Object_Widths[58]`，而非半宽） |
| `[5]` | `49.92499462734079` | 搜索框垂直方向的矩形全高 `height_px` |
| `[6]` | `28.82924938201904` | 标定后世界坐标系中心 `X_world`（mm；未标定时为 `'no_calib'`） |
| `[7]` | `19.69771003723145` | 标定后世界坐标系中心 `Y_world`（mm；未标定时为 `-1.0`） |
| `[8]` | `-0.0009900632236106318` | 标定后方向角 `phi_world`（rad） |
| `[9]` | **`0.4684620025332085`** | 标定后对象全宽 `width_world`（**精确等于 `Object_Widths[58]`**；未标定时为 `-1.0`） |
| `[10]` | `2.388538067730197` | 标定后垂直方向高度 `height_world`（mm） |
| `[11]` | `'BC23F1A813CF71F5...'` | 宿主分配的 ROI 唯一指纹哈希 / UUID |

---

## 5. 全生命周期流程图与时序图

### 5.1 内部执行与分支流程图 (`flowchart TD`)

```mermaid
flowchart TD
    INIT["Measure_Row_Spacing_Init(ToolHandle) / _Info()"]
    CHECK_ET{"交互模式选择"}
    HOVER["_MouseMoved -> _Learn / _LearnMulti\n鼠标所在侧视为对象、对侧视为间隔"]
    CLICK["_MouseClicked -> 覆盖生成单一 ROI_Out\n自动回填 Contrast / Edge_Width / Transition / RefWidth"]
    DRAW["手动绘制 roi_rect2 或上游连线传入 ROI\n触发 _UpdateParams 截断仅留最后一个 ROI"]

    INIT --> CHECK_ET
    CHECK_ET -- "easyTouch 悬停/点击" --> HOVER --> CLICK
    CHECK_ET -- "手绘 / 连线 / 参数调整" --> DRAW

    EXEC["主执行 Measure_Row_Spacing(Image, ROI, Alignment_Data, Calibration_Data, ...)"]
    PRE["校验单通道 byte 图像（彩色取第 1 通道）\n若多 ROI 仅取末个并置警告 Tool_State=1；若 ROI 为空输出空元组"]
    ALIGN["应用 Alignment_Data 刚体变换 ROI"]
    FUZZY["1D 模糊边缘对测量（推断 gen_measure_rectangle2 + set_fuzzy_measure + fuzzy_measure_pairs）"]
    CAL{"是否接入 Calibration_Data ?"}
    MAP["世界坐标平面映射（mm/物理单位）\n生成 Parallel_Edges（逆序）与 Object/Gap/Center 宽度元组"]
    PX["保持像素坐标（px）与 no_calib\n生成 Parallel_Edges（逆序）与宽度元组"]
    ERR_NOTFOUND["未找到合格边缘对 -> Tool_State = [3; 无法在 ROI 内找到行间距。]"]
    ERR_INTERNAL["ROI 过短等算子异常 -> Tool_State = [100; 执行模糊测量对时出现内部错误()]"]

    CLICK --> EXEC
    DRAW --> EXEC
    EXEC --> PRE --> ALIGN --> FUZZY
    FUZZY -- "找到 >= 1 个对象" --> CAL
    FUZZY -- "0 个对象" --> ERR_NOTFOUND
    FUZZY -- "HALCON 异常" --> ERR_INTERNAL
    CAL -- "非空" --> MAP
    CAL -- "空" --> PX
```

### 5.2 全生命周期调用时序图 (`sequenceDiagram`)

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者 / 运行态触发
    participant Creator as merlic_creator.exe (Qt6 + HDevEngine)
    participant Tool as Measure_Row_Spacing.mvtool
    participant Core as MERLICHelper.hdpl / halcon.dll
    participant Down as 下游节点 (如 Evaluate_Expression)

    Note over User,Down: 阶段 A：工具加载与面板初始化
    Creator->>Tool: Measure_Row_Spacing_Info()
    Tool-->>Creator: Version, Configuration(仅启用 roi_rect2, 隐藏 ROI/Alignment_Data), Training=false
    Creator->>Tool: Measure_Row_Spacing_Init(ToolHandle)
    Tool-->>Creator: 初始化 ToolHandle 状态字典

    Note over User,Down: 阶段 B：单选 easyTouch 交互或手绘 ROI
    User->>Creator: 将鼠标悬停在待测刻线/间隔边缘
    Creator->>Tool: _MouseMoved(Image, ToolHandle, X, Y, Button, Tolerance, Alignment_Data)
    Tool->>Tool: _Learn / _LearnMulti(扩展搜索整排重复对象)
    Tool-->>Creator: TmpEdges_Out, TmpROI_Out (画布实时预览)
    User->>Creator: 单击确认 (注: Ctrl+单击被拒绝，提示不支持 easyTouch+)
    Creator->>Tool: _MouseClicked(...)
    Tool-->>Creator: 覆盖输出单一 ROI_Out 与 4 项边缘参数 (保留原 Tolerance)
    opt 修改参数或绘制多个 ROI
        Creator->>Tool: _UpdateParams(ToolHandle, UpdatedParameterName, ROI)
        Tool->>Core: Me_allow_only_one_roi (仅保留最后一个矩形)
        Tool-->>Creator: ROI_Out
    end

    Note over User,Down: 阶段 C：运行期测量与下游计算
    loop 每帧运行 (F5 / F6 / Trigger)
        User->>Creator: 触发执行，传入当前 Image 与可选 Alignment_Data / Calibration_Data
        Creator->>Tool: Measure_Row_Spacing(Image, ToolHandle, ROI, ...)
        Tool->>Core: 提取红通道 + 刚体对齐 ROI + fuzzy_measure_pairs()
        opt Calibration_Data 非空
            Tool->>Core: 像素边沿点映射到物理世界平面
        end
        Core-->>Tool: 平行边矩形与宽度/中心距离元组
        Tool-->>Creator: Parallel_Edges(逆序), Object_Widths, Gap_Widths, Center_Distances, Tool_State
        Creator->>Down: 传递 Center_Distances 等数组 (如 mean/deviation) 与 Default_Trigger
    end
```

---

## 6. 官方示例工程实测配置与数值验算

### 6.1 全部 3 个官方 `.mvapp` 实测配置与统计复算

以下数据直接提取自 `examples/mvapps/` 中全部 3 个使用 `Measure_Row_Spacing` 的官方 `.mvapp` 内 `merlic_program.xml`，并完成几何恒等式复算：

| 官方示例工程 | 节点 ID & 上游拓扑 | 核心参数实测值 (`Contrast` / `Transition` / `Edge_Width` / `RefWidth` / `Tol`) | `ROI` (`row, col, phi(rad), l1, l2`) | `Object_Widths` / `Gap_Widths` / `Center_Distances` 统计 | 恒等式最大偏差 $\max \|d_i - (g_i + \frac{w_i+w_{i+1}}{2})\|$ & 下游表达式结果 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `calibrate_for_ruler_simple.mvapp` | `#24`<br>`Acquire` $\to$ `Calibrate` $\to$ `Measure_Row_Spacing` | `95` / `light_to_dark` / `2.353659` / `5.350720` / `0.9` | `98.00, 645.36, +3.13513, 1281.10, 56.03` | $N=66$ 对象：<br>`w`: 均值 `0.314929` mm<br>`g`: 均值 `0.693668` mm（65 项）<br>`d`: 均值 `1.008548` mm（65 项，stdev `0.004468`） | `9.95e-5 mm`<br>下游输出：`1.0085mm`、`4.468µm`（原耗时 `35.909 ms`；实机 `7.46 ms`） |
| `calibrate_for_ruler_distorted.mvapp` | `#20`<br>`Acquire` $\to$ `Calibrate` $\to$ **`Rectify_Image`** $\to$ `Measure_Row_Spacing` | `63.143111` / `light_to_dark` / `2.546392` / `5.615716` / `0.9` | `114.60, 711.42, -0.00440, 1361.88, 49.01` | $N=64$ 对象：<br>`w`: 均值 `0.317036` mm<br>`g`: 均值 `0.691377` mm（63 项）<br>`d`: 均值 `1.008399` mm（63 项，stdev `0.004594`） | `7.37e-6 mm`<br>下游输出：`1.0084mm`、`4.594µm`（原耗时 `19.282 ms`；实机 `7.34 ms`） |
| `calibrate_for_ruler_changed_distance.mvapp` | `#15`<br>`Acquire` $\to$ `Calibrate` $\to$ `Measure_Row_Spacing` | `23` / `light_to_dark` / `5.744186` / `7.0` / `2.65` | `79.01, 643.70, -0.00099, 1255.62, 49.92` | $N=59$ 对象：<br>`w`: 均值 `0.493702` mm<br>`g`: 均值 `0.505492` mm（58 项）<br>`d`: 均值 `0.999369` mm（58 项，stdev `0.007894`） | `1.58e-4 mm`<br>下游输出：`0.99937mm`、`7.894µm`（原耗时 `17.524 ms`；实机 `6.48–7.11 ms`） |

> **关键观察**：`calibrate_for_ruler_distorted.mvapp` 先执行 `Rectify_Image` 消除镜头径向畸变后再测距，因此线性恒等式残差极小（仅 `7.37e-6 mm`）；而 `simple` 与 `changed_distance` 直接在未重采样原图上做像素边缘对检测后再投影到标定平面，因局部畸变略微折弯导致残差相对大一个数量级（`1.0e-4 mm` 量级），但仍处于亚微米级。

### 6.2 官方手册与 `.mvtool` / 实机行为一致性核对清单

| 核对维度 | 官方手册（`measure_row_spacing.html`）描述 | 实机 / `.mvtool` / `.mvapp` 实证结论 |
| :--- | :--- | :--- |
| **`Reference_Object_Width` 与 `Object_Width_Tolerance` 界面位置** | 归类在 `<h3>其他参数</h3>`（Additional Parameters，通常指折叠在 `+` 内） | **存在差异**：在全部 3 个官方 `.mvapp` XML 与 Creator 实机界面中，这两项均为 **`hidden="false"` 默认可见**；顶部 `+` 内仅折叠了 `ROI` 与 `Alignment_Data`。 |
| **`Edge_Contrast` 数据类型** | 声明定义为“灰度值”，默认 `10` | `.mvtool` `<docu>` 声明为 `integer`（`[1, 255]`），但 `easyTouch` 点击标定**实际可写入高精度浮点数**（如 `distorted` 中的 `63.14311141967773`）。 |
| **`Object_Width_Tolerance` 单位与含义** | 中文手册称“容差值**比值**”，英文手册称“percentage”，默认 `0.9` 表示 `90%` | 实证为**无量纲比值**（`[0.0, 5.0]`，即 `0%`–`500%`；如 `changed_distance` 中 `2.65` 代表允许相对 `Reference_Object_Width` 偏离 up to `265%`，而非 `2.65 px` 或 `2.65 mm`）。 |
| **`Parallel_Edges` 与 `Object_Widths` 对应顺序** | 手册未提及数组顺序 | **实证为严格逆序**：`Object_Widths` 沿 `ROI` 箭头 `phi` 前进方向排列，而 `Parallel_Edges` 恰为逆序存储（`Parallel_Edges[k]` 对应 `Object_Widths[N-1-k]`）。 |
| **仅 1 个对象时输出** | 称若仅找到一个对象，`Center_Distances` 返回空元组 | **实测完全一致**：当窄 `ROI` 仅包裹 1 条刻线时，`Object_Widths` 返回 1 个值，`Gap_Widths` 与 `Center_Distances` 均为空 `[]`，且本节点 `Tool_State = [0; 确定]`。 |

---

## 7. 实机实验矩阵、常见状态排错与工程最佳实践

### 7.1 `merlic_creator.exe` 实机对照实验矩阵

| 实验场景 | 构造方式（基于 `changed_distance` 变体） | 实测 `Tool_State` & 耗时 | 实测输出与界面表现 |
| :--- | :--- | :--- | :--- |
| **1. 断开 `Calibration_Data`（无标定退化）** | 断开 `标定相机` 至 `测量行间距` 的 `Calibration_Data` 连线 | `[0; 确定]`<br>`5.48 ms` | 59 个对象全部正常检出，但 `Object_Widths = [10.425179; 10.774052...]`、`Gap_Widths = [9.396183; 10.921257...]`、`Center_Distances = [19.995798; 21.381015...]` 全退化为 **像素 `px`**。 |
| **2. 极性反转（`light_to_dark` $\to$ `dark_to_light`）** | 保持原 `ROI` 不变，仅把 `Edge_Transition` 改为 `dark_to_light`、`RefWidth=10.5`、`Tol=0.9` | `[0; 确定]`<br>`7.00 ms` | **对象与间隔语义完全对调**：`Object_Widths = [0.5534; 0.4511...]` 测出的是原白间隙，而 `Gap_Widths = [0.5008; 0.5172...]` 恰好是原黑刻线宽！ |
| **3. 双矩形 `ROI`（末位优先警告）** | 在 `ROI` 参数内放入第 1 框（顶部刻线）与第 2 框（底部数字区） | **`[1; 此工具仅支持单一 ROI。仅使用最后一个。]`**（黄色警告 `⚠`）<br>`0.91 ms` | 节点右上角及流程树亮黄色警告图标，仅执行第 2 个（最后创建的）矩形 `ROI`，忽略第 1 个框。 |
| **4. 仅包裹 1 条刻线（单对象边界）** | 将 `ROI` 缩窄至 `l1=28.0` 仅圈住中部第 1 条刻线（`col=675.31`） | **`[0; 确定]`**<br>`0.57 ms` | `Object_Widths = 0.57801464`、`Gap_Widths = []`、`Center_Distances = []`；本节点正常，但下游 `Evaluate Distance` 因对空元组求 `mean` 报错标红 `×`。 |
| **5. 包裹 2 条刻线（最小有效节距）** | `ROI` 略加宽至 `l1=48.0`（`col=664.71`）覆盖相邻 2 条刻线 | **`[0; 确定]`**<br>`0.72 ms` | 输出 `Object_Widths = [0.530517; 0.536496]`（2 项）、`Gap_Widths = 0.511029`（1 项）、`Center_Distances = 1.044551`（1 项），下游恢复正常。 |
| **6. 无合格边缘对（对比度过高）** | 保持 `ROI` 不变，将 `Edge_Contrast` 设到上限 `255` | **`[3; 无法在 ROI 内找到行间距。]`**（红色报错 `×`）<br>`0.73 ms` | 所有测量输出置空，节点与下游节点均标红报错。 |
| **7. 极短 `ROI` 触及底层算子极限** | 保持 `Edge_Width=5.744`，将 `ROI` 长度缩至 `l1=10.0` | **`[100; 执行模糊测量对时出现内部错误()]`**<br>`0.84 ms` | 当 `ROI` 沿测量方向长度过小、不足以支撑当前 `Edge_Width` 的模糊测算窗口时，触发 `fuzzy_measure_pairs()` 内部异常。 |
| **8. 底部大刻度 `easyTouch` 单击覆盖** | 分别单击底部长刻线间隙与边缘附近区域 | `[0; 确定]`<br>`1.34–1.67 ms` | 每次单击均**直接覆盖**原 `ROI` 与参数：图 8a 自动标定为 `暗到亮`、`RefWidth ≈ 289 px`（`14.3 mm` 宽间距）；图 8b 切换到 `亮到暗`、`RefWidth ≈ 210 px`（`10.2 mm` 跨度）。 |
| **9. 单击无边缘空白区（清空 ROI）** | 使用 `easyTouch` 单击图像无对比度边缘的纯灰空白区域 | `[0; 确定]`<br>`0.69 ms` | 旧 `ROI` 被清空，输出全部变空，本节点不报错但下游计算空元组时标红。 |

#### 7.1.1 实景截图对照

**1. 断开 `Calibration_Data`（无标定退化）**：断开标定数据后所有宽度与间距退化为像素输出。

![断开标定数据后退化为像素输出](./images/creator_uncalibrated_px.png)

**2. 极性反转（`light_to_dark` $\to$ `dark_to_light`）**：极性改为暗到亮后对象与间隔互换。

![极性改为暗到亮后对象与间隔互换](./images/creator_dark_to_light.png)

**3. 双矩形 `ROI`（末位优先警告）**：传入多个 ROI 时仅处理最后一个并显示黄色警告。

![传入多个 ROI 仅处理最后一个并显示黄色警告](./images/creator_multi_roi_last_wins.png)

**4. 仅包裹 1 条刻线（单对象边界）**：仅检出 1 个对象时间隔与中心距离为空。

![仅检出 1 个对象时间隔与中心距离为空](./images/creator_single_object_empty_center.png)

**5. 包裹 2 条刻线（最小有效节距）**：检出 2 个对象时正常输出 1 个间隔与中心距离。

![检出 2 个对象时正常输出 1 个间隔与中心距离](./images/creator_two_objects_ok.png)

**6. 无合格边缘对（对比度过高）**：对比度过高找不到行间距时的红色报错表现。

![对比度过高找不到行间距时的红色报错](./images/creator_error_tool_state.png)

**7. 极短 `ROI` 触及底层算子极限**：极短 ROI 触发 `fuzzy_measure_pairs` 内部错误 `100`。

![极短 ROI 触发 fuzzy_measure_pairs 内部错误 100](./images/creator_fuzzy_measure_error_100.png)

**8a. 底部大刻度 `easyTouch` 单击覆盖（暗到亮 `289 px`）**：单击底部长刻线间隙自动学习暗到亮 `289 px`。

![底部刻度区单击 easyTouch 自动学习暗到亮 289px](./images/creator_easytouch_bottom_long_ticks_dtl.png)

**8b. 底部大刻度 `easyTouch` 单击覆盖（亮到暗 `210 px`）**：单击边缘附近区域切换为亮到暗 `210 px`。

![底部刻度区单击 easyTouch 切换为亮到暗 210px](./images/creator_easytouch_bottom_long_ticks_ltd.png)

**9. 单击无边缘空白区（清空 ROI）**：单击无边缘空白区域后 ROI 被清空。

![单击无边缘区域后 ROI 被清空](./images/creator_easytouch_tick_click.png)

---

### 7.2 常见 `Tool_State` 异常排查（核验自 `tools_zh_CN.qm`）与工程最佳实践

1. **常见 `Tool_State` 原文词条对照**：
   - `[1]` `The tool only supports a single ROI. Only the last one will be used.` $\to$ **`此工具仅支持单一 ROI。仅使用最后一个。`**：清掉多余的手绘矩形，或在上游过滤节点中只选取 1 个矩形再连入 `ROI`。
   - `[1]` `忽略了某些类型不受支持的 ROI。仅支持“矩形”类型的 ROI。`：检查上游传入 `ROI` 是否混入了点、线段、圆或轴平行矩形（`paraxial_rect` 也不受支持，必须使用可旋转 `rectangle` / `roi_rect2`）。
   - `[3]` `Could not find row spacings within ROI.` $\to$ **`无法在 ROI 内找到行间距。`**：检查 `ROI` 箭头方向是否与刻线垂直（方向搞反会导致投影方向平行于刻线、找不到边缘对！）、`Edge_Contrast` 是否过高、`Edge_Transition` 是否设置正确，或 `Object_Width_Tolerance` 是否过窄把实际宽度滤除。
   - `[100]` `Internal error when executing fuzzy_measure_pairs()` $\to$ **`执行模糊测量对时出现内部错误()`**：通常因手绘/传入的 `ROI` 沿测量方向长度过短（如仅十余像素却配了较大 `Edge_Width`）或退化矩形引起，适当拉长 `ROI` 或减小 `Edge_Width` 即可消除。
   - `[?]` `easyTouch+ is not supported for this tool` $\to$ **`easyTouch+ 不支持本工具`**：本工具仅支持单选 `easyTouch`；若在多排不同位置需要分别测量，需拖入多个 `Measure_Row_Spacing` 实例各自独立配置 `ROI`。
   - `[?]` `The pixel type of the input image is not correct. Only byte images can be processed.` $\to$ **`输入图像的像素类型不正确。只能处理字节图像。`**：3D 高度图或 16 位相机图须先经 `Scale_Gray_Range_To_8_Bit` / `Convert_Pixel_Type` 转为 `byte`。

2. **工程最佳实践建议**：
   - **区分“节距（`Center_Distances`）”与“净间隙（`Gap_Widths`）”**：测芯片引脚节距（Pin Pitch）、尺规刻线周期或齿轮齿距时，应读取受曝光/阈值膨胀收缩影响极小的 **`Center_Distances`**（正反两边界的模糊亚像素偏移在求中心时大部分相互抵消），而非易受对比度和阈值影响的 `Object_Widths` 或 `Gap_Widths`。
   - **合理收紧 `Object_Width_Tolerance`**：默认 `0.9`（`±90%`）非常宽松（甚至把 `0.1×` 到 `1.9×` 的污渍/反光条纹都纳入候选）。在目标宽度稳定的产线场景（如固定线宽的 IC 引脚），建议把 `Object_Width_Tolerance` 收紧到 `0.25–0.4`，防止局部污点插队拆散正确边缘对。
   - **畸变视野必须配合 `Calibrate_Camera` 或 `Rectify_Image`**：若镜头存在明显桶形/枕形畸变或倾斜透视，直接接入 `Calibration_Data`（或像 `calibrate_for_ruler_distorted.mvapp` 先做 `Rectify_Image`）可消除边缘位置越靠近画面四角误差越大的系统偏差；若使用 `Reference_ROI` 重定工作平面高度尺度，注意 `Calibrate_Camera` 此时以 `Distance_In_World` 的实际输入单位为准。
   - **下游防止单对象/零对象空元组崩塌**：在 `Evaluate_Expression` 消费 `Center_Distances` 前，注意当视野意外只剩 `0` 或 `1` 个对象时 `Center_Distances` 为空 `[]`，直接调用 `mean(Center_Distances)` 会导致表达式节点标红 `×`，可结合 `|Center_Distances| > 0` 做保护判断。

---

## 8. 阶段 A6 审核校验与手册对账表 `[观测事实]`

| 核对维度 | 真值 / 核验结果 | 对账说明 |
| :--- | :--- | :--- |
| **异机旧路径清理** | `D:\wt\MVTec\MERLIC-26.10\tools\Measure_Row_Spacing.mvtool` | 清理 `1` 处异机 E 盘旧路径 |
| **`.mvtool` / `.qm` 核验** | `38,362` B / `8` 过程 / `18` `.qm` 词条 | `Object_Width_Tolerance` `.qm` 译作 `参考对象容差` |
| **示例命中 / REA / 26.10 RN** | `3 / 37`（`ev_9a2cc67e...` / `ev_dfff0f67...` / `ev_26192531...`） | 与双语手册一致；`26.10.0` `release_notes.html` **`0`** 处点名 |
