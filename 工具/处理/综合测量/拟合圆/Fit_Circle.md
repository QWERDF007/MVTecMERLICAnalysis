# `Fit_Circle`（拟合圆）逆向分析与技术说明

> **分析目标**：`merlic_creator.exe` 中的「拟合圆」（`Fit_Circle`）工具  
> **工具源文件**：`Fit_Circle.mvtool`（`7,815` B，SHA-256 `898abd29e57a78495200b338e0c98154b370dfcf607aa29d4c1938b61a7fde12`，`halcon_version="26.05.0.1"`，仅含 **2** 个公开过程：`Fit_Circle` 与 `Fit_Circle_Info`；`<xb>` 过程体加密）  
> **共享依赖与对照库**：`MERLICHelper.hdpl`（`134,009` B） | `ToolShares.hdpl`（`196,838` B） | 同族对照 `Fit_Segment.mvtool`（`9,929` B）  
> **官方手册**：`fit_circle.html`（`Processing -> Combined_measuring` / 处理 $\to$ 综合测量，zh-cn / en-us）与 `QuickInfo`（`Fit_circle`）  
> **官方示例工程**：`determine_circle_quality.mvapp`（唯一直接调用 `Fit_Circle` 的官方 `.mvapp` 示例）  
> **交互与渲染机制**：[`EasyTouch 交互与渲染机制深度解析`](../../../../通用/EasyTouch交互与渲染机制深度解析.md)（非 EasyTouch 型：无 `_MouseMoved` / `_MouseClicked` 与 `_UpdateParams` 回调，开放全 5 种几何 ROI 绘制按钮以提取其中心点）

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

1. **直接观测事实**：
   - **REA 原生二进制取证（`rea@6.10.1`）**：
     - 对 `merlic_creator.exe`（`79,586,168` B，PE32+ x86_64，SHA-256 `fa753a1ef77bd31441d1f3133a26f444c58ddcd4ba3d427c6a490da845344b77`）的 `inspect-pe-imports`（`ev_6a1f62a0c51505809423e864f011b17485fe098eb303589a6040c2515a2cb150`）、`inspect-binary-hardening`（`ev_4e3059ec4c66a0ec5418182d16958935a5f775c9f083175366b9973c62b97a16`）、`inspect-pe-resources`（`ev_a2187e99b325a93e80978ee1ef784d83121c3f76bf5b0705c1e3e919a5af90e0`）、`inspect-pe-load-config`（`ev_8b0404a4a1eb6ff944061bcfc7080a811957fc130d84a6469fb119b2fcdc68a0`）与 `audit-release-exposure`（`ev_14161ae10dcb03cf9e8eb03d59bade2795b3d86a164c8eae7ea44fd658fa72b1`）与对运行库执行的 `inspect-native-exports`（`halcon.dll` `ev_57fdefddbb75b303d2ef181ca79e4a125a43dac5098e77a024c512386e1dd1ba`、`halconcpp.dll` `ev_167640cdd140dce364b25907bd1199636d63a7f249112ac762f4c6a47c4c473e`、`hdevenginecpp.dll` `ev_c881549d39e6511aa262450b784dd72b0ceff520910d042f52e62acad360a9e7`）共同证实：`halconcpp.dll` 导出 `HXLDCont::FitCircleContourXld`（5 个重载），`halcon.dll` 导出 `HXLDFitCircle`、`HXLDFitCircleAlgebraic` 与 `HFitCircleGeometric`。
   - **`.mvtool`、`.internal/*.hdpl` 与 `.qm` 静态明文取证**：
     - 完整提取 `Fit_Circle.mvtool`（2 个过程）与同组 `Fit_Segment.mvtool`（3 个过程，SHA-256 `fd6507f57c97ec57b66a5a7a4e962bd2a68771bdf0086e912f16bcc404eda789`）的 `<interface>` 与 `<docu>` 约束；
     - 从 `MERLICHelper.hdpl` 与 `ToolShares.hdpl` 核对点/圆 ROI 读取原语（`Me_get_point`、`Me_get_circle`、`MeShares_LoadPointROI`）；
     - 从 `tools_zh_CN.qm` 提取 `Fit_Circle` 全部 6 种算法译名与 **`Too few points for circle fitting => 用于圆拟合的点过少`**、**`Wrong type of primitive for point => 点的错误基元类型`**、**`Inconsistently calibrated geometric primitives => 标定的几何图元不一致`** 等原生提示。
   - **官方 `.mvapp` 与离线几何数学验算**：
     - 解析 `determine_circle_quality.mvapp` 中 `[98] Measure_Circle` $\to$ `[99] Fit_Circle` $\to$ `[100] Evaluate_Expression` 全部参数、ROI 与运行态结果；
     - 离线高精高斯-牛顿几何圆拟合复算结果与 `[99] Fit_Circle.Circle`（`(498.73884126, 602.70004241, R=413.55798155)`）的偏差为 **`ΔRow = 6.56e-6 px`、`ΔCol = 2.64e-7 px`、`ΔR = 1.76e-6 px`**；`Radius_Segment_Start` 与 `Radius_Segment_End` 精确对应第 1 点（`P0`）与末点（`P15`）到拟合圆的径向最近点投影（偏差 `1.42e-6` 与 `1.09e-5 px`）。
   - **`merlic_creator.exe` 实机运行与 13 组实景/对照实验**：
     - 捕获官方默认视图与全展开视图，实证未连线时左侧 **全部 5 种 ROI 绘制工具均开放**；
     - 在 16 孔点集中注入 `+120 px` 径向离群点，实测并从渲染像素级验证全部 6 种 `Fitting_Method` 抗差表现：`geometric`（`ΔRow=+15.2 px`）与 `algebraic`（`ΔRow=+9.8 px`）均被拉偏，而 `geometric_huber`、`geometric_tukey`、`algebraic_huber`、`algebraic_tukey` 均将圆心稳锁在原真圆 `0.2 px` 误差以内；
     - 实机证实 `<3` 点报错 `[100; 用于圆拟合的点过少]`、3 点共线直接触发 `[100; HDevEngine 异常: ...]`、4 种异构 ROI（`point + rectangle + line + circle`）按中心点完美拟合（`Score = 1.0`），以及混合已标定与未标定 ROI 时不报 `.qm` 错误而是按手册静默退化回未标定（`[0; 确定]`）。
2. **算法级推断**：
   - 基于 6 种拟合枚举名（`algebraic` / `algebraic_huber` / `algebraic_tukey` / `geometric` / `geometric_huber` / `geometric_tukey`）与 `halcon.dll`/`halconcpp.dll` 导出符完全一一对应，推断内部先从输入 `Points` 混合图元元组提取中心点坐标 `(Rows, Cols)`（若全部带有效世界标定则取世界坐标、否则统一退回像素坐标），生成 XLD 轮廓（同源 `gen_contour_polygon_xld`）后调用 HALCON `fit_circle_contour_xld` 执行代数（Kåsa/algebraic）或几何（Levenberg-Marquardt/Chernov 迭代最小二乘 + Huber 线性降权 / Tukey 双权截断）拟合，再取中心到 `P0` 与 `P_{N-1}` 射线与圆周交点构造 `Radius_Segment_Start` 与 `Radius_Segment_End`。
3. **未观测 / 未知项**：
   - `<xb>` 过程体未解密且未做运行期 API Hook，因此 `fit_circle_contour_xld` 的内部 `MaxNumPoints`、`MaxClosureDist`、`ClippingEndPoints`、`Iterations`、`ClippingFactor` 默认参数取值，以及 `Score` 的精确归一化公式（例如 `determine_circle_quality` 实测 `rms = 0.2304 px` 时 `Score = 0.81`，而 `+120 px` 离群下 `geometric_tukey` 虽排除离群点拟合但 `Score` 仍按全集降为 `0.03`），均保留为未直接观测项。

---

## 1. 宿主与算法分工（`merlic_creator.exe` vs `.mvtool` vs 共享库）

与包含 14 个过程的 `Measure_Circle` 不同，`Fit_Circle` 是 MERLIC 中结构最精简、纯粹面向几何数据聚合的“综合测量（Combined Measuring）”工具：

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层（UI 与生命周期编排）** | `merlic_creator.exe`（Qt6 + `hdevenginecpp.dll`） | 1. 调用 `Fit_Circle_Info()` 解析工具配置：未连接上游 `Points` 时，在左侧垂直 ROI 工具栏**同时启用点、段、与坐标轴平行的矩形、矩形、圆形全部 5 类绘制按钮**；默认可见参数为 **`图像`、`点`、`拟合方法`**（无 `+` 折叠），仅将 `段起点半径`、`段终点半径`、`处理时间` 折叠于底部结果栏 `+` 内；<br>2. 因 `.mvtool` 不声明 `_MouseMoved`、`_MouseClicked`、`_Init` 与 `_UpdateParams`，宿主不挂载 EasyTouch 悬停/Ctrl+多选状态机，所有画布手绘的 ROI 直接累加写入 `Points`；<br>3. 注入宿主标准字段：`Tool_State`、`Processing_Time`、`Default_Trigger` / `Trigger_`。 |
| **工具逻辑层** | `Fit_Circle.mvtool`（`7,815` B，2 过程） | 仅暴露 `Fit_Circle` 与 `Fit_Circle_Info` 两个公开过程：校验 `Points` 数量（`>= 3`）、提取任意 ROI 类型中心点并检查标定一致性、调度圆拟合与构造起止半径段、评估 `Score`。 |
| **共享与算子内核层** | `MERLICHelper.hdpl`、`ToolShares.hdpl`、`halcon.dll`、`halconcpp.dll` | `MERLICHelper.hdpl` 提供 12 元 ROI 解码（`Me_get_point`、`Me_get_circle`、`Me_get_rect`、`Me_get_line` 等）与结果组装（`Me_insert_circle`、`Me_insert_line`）；`halconcpp.dll` / `halcon.dll` 提供 `FitCircleContourXld`（`HXLDFitCircle` / `HXLDFitCircleAlgebraic` / `HFitCircleGeometric`）拟合内核。 |

#### 图 ①：架构图（无 `easyTouch` 多态 ROI 拟合分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Fit_Circle.mvtool (2 过程 / 2 xb)"]
    MVT --> HLP["MERLICHelper.hdpl (Me_get_point/circle/rect/line + Me_insert_circle/line)"]
    MVT --> FIT["halconcpp.dll::FitCircleContourXld (halcon.dll::HXLDFitCircle*)"]
    FIT --> OUT["Circle + Radius_Segment_Start/End + Score"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
**接收至少 3 个点 ROI 或任意其他几何 ROI（自动取各 ROI 中心点）作为离散样本，按选定的 6 种代数或几何最小二乘/鲁棒估计策略拟合最佳二维圆，输出拟合圆 `Circle`、拟合匹配度 `Score` 及指向首末输入点的两条辅助半径段 `Radius_Segment_Start` / `Radius_Segment_End`；当全部输入几何体都携带标定数据时自动保留/透传物理世界坐标，只要存在未标定输入则整体退化为像素域拟合。**

### 2.2 MERLIC Creator 实景界面与默认/展开结构对比

#### 图 1：`determine_circle_quality.mvapp` 中 `Fit_Circle` 默认态与全结果展开态

![determine_circle_quality 中 Fit_Circle 默认选中视图](./images/creator_fit_circle_default.png)

![determine_circle_quality 中 Fit_Circle 底部结果全展开视图](./images/creator_fit_circle_expanded.png)

对照两张实拍图可见 `Fit_Circle` 在 Creator 中的真实布局规律：
1. **顶部输入栏（无 `+` 折叠，全部 3 项默认露出）**：
   - 左起依次为：**`图像`**（蓝色 `Image`）、**`点`**（`Points`，本例由上游 `测量圆.圆形` 连入 16 个圆形 ROI）、**`拟合方法`**（`Fitting_Method`，默认 `几何` `geometric`）；
   - 注意左侧“ROI 按钮组”：在图 1 中因 `Points` 已连线自上游而锁死置灰；当 `Points` 未连线时（如后文图 2–图 4），**5 个 ROI 几何绘制图标全部可用**，允许用户混合绘制点、直线段、矩形与圆形。
2. **中央图像画布叠加层**：
   - 白色背景与刹车盘图像仅作为空间参照系；画布中可见上游传入的 16 个紫色小圆点中心分布，以及 `Fit_Circle` 输出的 **1 个大紫色拟合圆（`Circle`）** 与 **两条连接拟合圆心至首（右上 P0）/ 末（左上 P15）孔方向的紫色径向线段（`Radius_Segment_Start` / `Radius_Segment_End`）**。
3. **底部结果栏（默认 vs `+` 展开）**：
   - 默认仅展示 **`圆形`**（ROI）、**`匹配度 = 0.81`**（连往 `评估表达式`）、**`工具状态 = [0; 确定]`**；
   - 点击 `+` 展开后额外露出 **`段起点半径`**（ROI）、**`段终点半径`**（ROI）与 **`处理时间 = 1.712`**（ms）。
4. **右侧 QuickInfo**：明确说明“至少需要 3 个点”“若使用其他 ROI 则以其中心点拟合”，**没有任何 `easyTouch` / `easyTouch+` 指引段落**。

---

### 2.3 六种 `Fitting_Method` 算法原理与标定一致性规则

1. **输入中心点提取与混合图元兼容**：
   - 无论 `Points` 传入 `point`、`circle`、`rectangle`、`paraxial_rectangle` 还是 `line`（`segment`），工具均提取每条 12 元 ROI 的几何中心 `[Row, Col]`（若为线段则取起点与终点之中点 `(r1+r2)/2, (c1+c2)/2`；已在第 7 节实验 8 实机证实）。
   - **关键区分**：与 `Measure_Circle` 直接对图像灰度梯度做一维卡尺测边不同，**`Fit_Circle` 运算过程中不从 `Image` 像素提取任何新边缘特征**——输入点完全决定拟合几何，`Image` 端口仅用于向宿主提供可视化坐标系边界与 `byte` 图像环境。
2. **6 种拟合目标函数对照（对齐 `fit_circle.html` 与 HALCON `fit_circle_contour_xld`）**：
   - **代价距离度量**：
     - **`algebraic` 类（代数）**：最小化代数方程误差 $\sum_i \left((x_i - x_c)^2 + (y_i - y_c)^2 - R^2\right)^2$。闭式求解速度最快，但对离群点敏感且在弧段跨度极小时半径易偏小；
     - **`geometric` 类（几何，默认）**：最小化样本点到圆周的真实欧氏几何距离 $\sum_i \left(\sqrt{(x_i - x_c)^2 + (y_i - y_c)^2} - R\right)^2$。经非线性迭代收敛至统计最优解，在圆弧角度较窄或存在噪声时更稳健。
   - **离群点鲁棒权重核（Huber vs Tukey）**：
     - **无鲁棒权重**（`algebraic` / `geometric`）：所有点等权参与最小二乘；只要出现个别误检点，整圆会被明显拉偏；
     - **Huber 加权**（`algebraic_huber` / `geometric_huber`）：对超出尺度门限的残差改为**线性加权**（相当于把平方惩罚降为近似一次惩罚），有效削弱离群点拉力同时保留连续光滑梯度；
     - **Tukey 双权截断**（`algebraic_tukey` / `geometric_tukey`）：对超出门限的极端离群点将权重**直接归零剔除**，理论上可彻底免疫单点或少数孤立大偏差点的干扰。
3. **标定几何图元一致性传播规则**：
   - `Fit_Circle` 本身**没有** `Calibration_Data` 与 `Alignment_Data` 输入端口；它通过检查 `Points` 每组 12 元 ROI 内的世界坐标槽位（`[6]` 是否非 `'no_calib'`）自动决定输出是否带标定；
   - 当**所有输入图元均包含标定数据**时，拟合过程在世界坐标平面执行，返回的 `Circle`、`Radius_Segment_Start`、`Radius_Segment_End` 均携带世界坐标；只要**任意一个输入图元未标定**，工具整体静默退化为仅按像素坐标拟合与输出（不抛出报错；已在实验 10 实机证实）。
4. **`Score` 与 `Radius_Segment_Start`/`End` 定义**：
   - `Radius_Segment_Start`：起点为拟合圆圆心 `(Row_c, Col_c)`、终点为圆周上距输入**第 1 个点 `P_0`** 最近点（即圆心沿 `P_0` 方向半径 `R` 处）的线段 ROI；
   - `Radius_Segment_End`：起点为拟合圆圆心 `(Row_c, Col_c)`、终点为圆周上距输入**最后 1 个点 `P_{N-1}`** 最近点的线段 ROI；
   - `Score ∈ [0, 1]`：评估所有输入点相对于拟合圆的拟合贴合度（所有点严格共圆时实测为 `1.0`；存在 `+120 px` 离群点时即便 Tukey 成功忽略离群点拟合出真圆，全点集 `Score` 仍会显著下降至 `0.03`）。

#### 图 ②：原理图（多态 ROI 中心抽取、标定一致性与 6 种拟合核）

```mermaid
flowchart LR
    PTS["Points (12*N 多态 ROI 元组)"] --> CTR["抽取各图元中心 (Row, Col) + 检查标定槽位"]
    CTR --> CAL{"全员 != 'no_calib' ?"}
    CAL -- "是" --> WLD["世界平面坐标拟合"]
    CAL -- "否" --> PIX["静默退回像素域拟合"]
    WLD --> ALG["algebraic / geometric + none / huber / tukey"]
    PIX --> ALG
    ALG --> RAD["Circle + 首末径向投影 Radius_Segment_Start/End + Score"]
```

---

### 2.4 内部执行流程图 (`flowchart TD`)

```mermaid
flowchart TD
    INIT["Fit_Circle_Info() 向 Creator 声明无 easyTouch/Training\n启用全部 5 类 ROI 按钮，默认显示 Image/Points/Fitting_Method"]
    INPUT["接收 Image(byte) 与 Points(12*N 几何 ROI 元组) + Fitting_Method"]
    COUNT{"输入 ROI 数量 N >= 3 ?"}
    ERR_FEW["Tool_State = [100; 用于圆拟合的点过少]\nCircle / 半径段置空，Score = 0.0"]
    EXTRACT["逐条解析 12 元 ROI 类型，提取各图元中心坐标 (Row, Col)\n并检测是否全员携带有效世界坐标 (!= 'no_calib')"]
    CALIB{"所有输入 ROI 均已标定 ?"}
    USE_W["在世界平面坐标系提取样点并构建轮廓"]
    USE_PX["退回像素平面坐标系提取样点并构建轮廓 (no_calib)"]
    FIT["调用 HALCON 圆拟合内核 (推断 fit_circle_contour_xld)\n按 Fitting_Method (algebraic/geometric + none/huber/tukey) 拟合"]
    COLL{"是否共线或拟合奇异失败 ?"}
    ERR_EX["抛出 HDevEngine 异常 -> Tool_State = [100; HDevEngine 异常: ...]"]
    SEG["计算拟合圆心 -> P0 与 P_{N-1} 径向最近交点\n构建 Radius_Segment_Start / Radius_Segment_End 与匹配度 Score"]

    INIT --> INPUT --> COUNT
    COUNT -- "N < 3" --> ERR_FEW
    COUNT -- "N >= 3" --> EXTRACT --> CALIB
    CALIB -- "是" --> USE_W --> FIT
    CALIB -- "否" --> USE_PX --> FIT
    FIT --> COLL
    COLL -- "异常" --> ERR_EX
    COLL -- "成功" --> SEG
```

---

## 3. `.mvtool` 过程签名、全量端口矩阵与生命周期时序图

### 3.1 `Fit_Circle.mvtool` 全部过程与同族 `Fit_Segment.mvtool` 对比

提取自 `D:\wt\MVTec\MERLIC-26.10\tools\Fit_Circle.mvtool`（共 **2** 个过程）与 `Fit_Segment.mvtool`（共 **3** 个过程）：

| 工具与过程名 | `access` | 精确参数签名（`io` / `ic` → `oo` / `oc`） | 核心职责与同族差异对比 |
| :--- | :---: | :--- | :--- |
| **`Fit_Circle`** | `public` | `io:(Image)` `ic:(ToolHandle, Points, Fitting_Method)` → `oc:(Circle, Radius_Segment_Start, Radius_Segment_End, Score)` | **主拟合过程**：接收多态 ROI 集合 `Points` 与 6 选 1 拟合方法，输出拟合圆、首末半径段及匹配度。 |
| **`Fit_Circle_Info`** | `public` | `∅` → `oc:(Version, Configuration, Training)` | **元数据宣告**：声明面板仅需 3 个主参数、开放 5 类 ROI 按钮、无离线 `Training` 及 `easyTouch`。 |
| *对照：`Fit_Segment`* | `public` | `io:(Image)` `ic:(ToolHandle, Points, Fitting_Method)` → `oc:(Segment, Orientation, Score)` | 同属 `Combined Measuring`，`Points` 最少仅需 **2** 点，但 `Fitting_Method` 默认值为 **`tukey`**（与 `Fit_Circle` 默认 `geometric` 不同！且支持 `regression`/`huber`/`tukey`/`gauss`/`ignore_outliers`）。 |
| *对照：`Fit_Segment_GetEndPoints`* | `local` | `ic:(ToolHandle, Rows, Cols, FittingMethod)` → `oo:(Contour)` `oc:(RowBegin, ColBegin, RowEnd, ColEnd, RowProj1, ColProj1, RowProj2, ColProj2)` | `Fit_Segment` 专用局部投影过程；而 `Fit_Circle` 无 `local` 子过程，表明其逻辑更加紧致地收口于主过程 `Fit_Circle` 内部。 |

### 3.2 输入参数与输出结果全矩阵

#### （1）输入与控制参数（全部默认可见，无顶部 `+` 折叠）

| 端口名（中/英） | 方向 & 类型 (`sem_type`) | `.mvtool` 默认值与枚举/范围 | 说明与实测细节 |
| :--- | :--- | :--- | :--- |
| `Image`（图像） | `io` / `image` (`byte`) | `multichannel="false"` | 画布参照图像与坐标系载体；不用于重新检边。 |
| `Points`（点） | `ic` / `roi` (`integer, real, string[]`) | 空（`multivalue="true"`，`mixed_type="optional"`） | 支持至少 3 个点 ROI 或任意其他 ROI（圆形、矩形、线段等均自动抽取其中心点）；仅允许连接来自**单一**上游工具的 ROI，或手动绘制多个 ROI。 |
| `Fitting_Method`（拟合方法） | `ic` / `string` | 默认 **`geometric`**（几何） | 可选 6 项（核自手册与 `.qm`）：`geometric`（几何）、`geometric_huber`（几何胡贝尔）、`geometric_tukey`（几何图基）、`algebraic`（代数）、`algebraic_huber`（代数（胡贝尔））、`algebraic_tukey`（代数（图基））。 |
| `ToolHandle` | `ic` / `tool_handle` (`integer`) | 宿主分配 | 内部实例句柄，不在 UI 显示。 |

#### （2）输出结果与 12 元几何编码

| Creator 默认可见 | 结果名（中/英） | `sem_type` & 类型 | 含义与实测解码说明 |
| :---: | :--- | :--- | :--- |
| **是** | `Circle`（圆形） | `roi` (`12` 元：`['circle', row, col, R, 0, -1, Y_w/'no_calib', X_w/-1, R_w/-1, 0/-1, -1, uuid]`) | 拟合所得圆 ROI；全标定时 `[6..8]` 携带世界坐标，任一点未标定时 `[6] = 'no_calib'`。 |
| **否（`+`）** | `Radius_Segment_Start`（段起点半径） | `roi` (`12` 元：`['line', row_c, col_c, row_p0_proj, col_p0_proj, -1, ...]`) | 从拟合圆心指向圆周上距输入第 1 点（`P_0`）最近点的线段 ROI。 |
| **否（`+`）** | `Radius_Segment_End`（段终点半径） | `roi` (`12` 元：`['line', row_c, col_c, row_pN_proj, col_pN_proj, -1, ...]`) | 从拟合圆心指向圆周上距输入最后 1 点（`P_{N-1}`）最近点的线段 ROI。 |
| **是** | `Score`（匹配度） | `real` (`[-1e6, 1e6]` XML Range，实际 `[0, 1]`) | 拟合精度评分；完全共圆为 `1.0`，点数不足或拟合异常时实测输出 `0.0`。 |
| **否（`+`）** | `Processing_Time`（处理时间） | `profiling` (`double`) | 单次执行耗时（ms）。 |
| **是** | `Tool_State`（工具状态） | `tool_state` | `[0; 确定]`、`[100; 用于圆拟合的点过少]`、`[100; HDevEngine 异常: ...]`（如三点共线）。 |

### 3.3 生命周期时序图 (`sequenceDiagram`)

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者 / 运行态触发
    participant Creator as merlic_creator.exe (Qt6 + HDevEngine)
    participant Tool as Fit_Circle.mvtool
    participant Core as MERLICHelper / halcon.dll
    participant Down as 下游节点 (如 Evaluate_Expression)

    Note over User,Down: 阶段 A：工具加载 (无 Init / 无 EasyTouch 回调)
    Creator->>Tool: Fit_Circle_Info()
    Tool-->>Creator: Version, Configuration(默认露出 Image/Points/Fitting_Method; 未连线开放全部 5 类 ROI 按钮), Training=false

    Note over User,Down: 阶段 B：交互绘制或上游连接 Points
    alt 手绘 ROI (未连接 Points 时)
        User->>Creator: 使用点/矩形/圆形/线段按钮在画布绘制 >= 3 个 ROI
        Creator-->>User: 自动汇总为 12*N 元组传入 Points，第 3 个点插入后即刻触发拟合显示
    else 上游连线 (如 Measure_Circle.Circle -> Fit_Circle.Points)
        Creator->>Tool: 锁定 Points 手绘图标，透传上游圆形/点 ROI 数组
    end

    Note over User,Down: 阶段 C：运行期拟合执行
    loop 每帧运行
        User->>Creator: 触发执行 (含 Image, Points, Fitting_Method)
        Creator->>Tool: Fit_Circle(Image, ToolHandle, Points, Fitting_Method)
        Tool->>Core: 检查 N >= 3 -> 解码各 ROI 中心坐标 -> 检查标定一致性
        Tool->>Core: FitCircleContourXld (algebraic/geometric + none/huber/tukey)
        Core-->>Tool: 圆心, 半径, 起止投影点, Score
        Tool-->>Creator: Circle, Radius_Segment_Start, Radius_Segment_End, Score, Tool_State
        Creator->>Down: 向下游输出 Circle / Score 及 Default_Trigger
    end
```

---

## 4. 非 `easyTouch` 交互与多 ROI 类型中心提取分析

与 `Measure_Circle`（带 `_MouseMoved`/`_MouseClicked` 实现 `easyTouch+` 图像边缘追踪）完全不同，`Fit_Circle` **没有图像边缘侦测逻辑**：
1. **无 EasyTouch 架构原因**：`Fit_Circle` 的输入 `Points` 是显式几何结构而非像素梯度，因此不调用 `Measure_*` 的边缘对比度/宽度自动学习管线，也不支持悬停自动吸附图像边缘。
2. **全 ROI 类型中心映射优势**：Creator 为 `Fit_Circle` 开放了除自身外极少见的**全 5 种 ROI 绘制器**（`roi_point`、`roi_segment`、`roi_paraxial_rect`、`roi_rect2`、`roi_circle`），在工业串联流程中可直接无缝承接：
   - `Measure_Circle.Circle`（圆形特征组中心，如刹车盘螺栓孔分度圆）；
   - `Locate_With_Matching.Found_ROI` / `Count_*`（匹配框中心，拟合环形阵列零件的分布圆）；
   - `Measure_Opposite_Edges.Opposite_Edges`（边缘对中心，拟合环形沟槽中心圆）；
   - 以及用户手绘的点 `ROI`。

---

## 5. 官方示例与 `Score` / `Radius_Segment` 数学验算

### 5.1 `determine_circle_quality.mvapp` 实测配置与数据流

`determine_circle_quality.mvapp` 是全库唯一官方示例，其完整链路为：
`[96] Acquire_Image_From_File`（`brake_disk_01.png`） $\to$ `[97] Determine_Alignment_With_Matching` $\to$ `[98] Measure_Circle`（测得 16 个螺栓孔圆 `Circle`） $\to$ **`[99] Fit_Circle`**（`Points = [98].Circle`，`Fitting_Method = 'geometric'`） $\to$ `[100] Evaluate_Expression`（判断 `Score` 是否合格）。

### 5.2 离线数学复算校验

使用 `determine_circle_quality/merlic_program.xml` 内实测保存的 16 个圆心坐标作为样本点，对比工具实测输出与独立高斯-牛顿几何圆拟合（最小化 $\sum (d_i - R)^2$）：

| 验算对象 | 官方 `[99] Fit_Circle` 实测值 | 离线数学模型复算值 | 偏差与结论 |
| :--- | :--- | :--- | :--- |
| **拟合圆中心与半径** (`Circle[1..3]`) | `Row = 498.73884126` px<br>`Col = 602.70004241` px<br>`R = 413.55798155` px | **几何拟合**：`(498.73883470, 602.70004267, 413.55797979)`<br>（代数 Kåsa 拟合：`(498.73876049, 602.70010763, 413.55804396)`） | 几何拟合仅差 **`6.56e-6 / 2.64e-7 / 1.76e-6 px`**（比代数拟合更贴近一个数量级），证实默认 `'geometric'` 执行真几何距离最小化！ |
| **径向残差分布 & `Score`** | `Score = 0.81` | 16 点径向残差 $d_i - R \in [-0.3931, +0.3268]$ px<br>平均绝对偏差 `0.2076` px，RMS `0.2304` px | 亚像素级半像素内离散度对应 `Score = 0.81`。 |
| **`Radius_Segment_Start` 终点** | `(88.51798778, 655.13147832)` | 圆心沿 `P0=(88.353785, 655.152464)` 射线在半径 `R` 处交点 `(88.517988, 655.131478)` | 偏差 **`1.422e-6 px`**（精确投影至首点径向交点）。 |
| **`Radius_Segment_End` 终点** | `(99.71677899, 494.01886681)` | 圆心沿 `P15=(99.401462, 493.932973)` 射线在半径 `R` 处交点 `(99.716779, 494.018867)` | 偏差 **`1.094e-5 px`**（精确投影至末点径向交点）。 |

---

## 6. 实证结论汇总：底层算子能力推演与官方手册一致性

1. **HALCON 导出原语映射**：
   - `halconcpp.dll`（`ev_167640cd...`）导出 `HXLDCont::FitCircleContourXld`，`halcon.dll`（`ev_57fdefdd...`）导出 `HXLDFitCircle`、`HXLDFitCircleAlgebraic` 与 `HFitCircleGeometric`；
   - 这组算子家族支持完全一致的 6 种字符串拟合模式（`'algebraic'`, `'ahuber'`, `'atukey'`, `'geometric'`, `'geohuber'`, `'geotukey'`），与 `Fit_Circle` 的 6 种 `Fitting_Method`（`algebraic` / `algebraic_huber` / `algebraic_tukey` / `geometric` / `geometric_huber` / `geometric_tukey`）严格一一对应。
2. **官方手册（`fit_circle.html`）与 `.mvtool` / 实机行为核对**：
   - **界面分组一致**：`Fit_Circle` 顶部面板确实没有隐藏参数（`图像`、`点`、`拟合方法` 均默认露出），底部 `段起点半径`、`段终点半径`、`处理时间` 默认折叠于 `+` 下（注：手册虽把 `Fitting_Method` 放在“其他参数”，但 Creator 实机顶部直接默认可见）。
   - **混用标定表现（实测验证手册准确、澄清 `.qm` 词条归属）**：手册声明“仅当所有处理的参数包含标定信息时才会使用标定信息，否则返回无标定结果”；实机将 1 个已标定圆与 3 个未标定圆混入 `Points` 后，工具确实不报 `.qm` 中出现的 `标定的几何图元不一致` 错误，而是返回 `[0; 确定]` 并退化回像素域。
   - **`Score` 在 Tukey 剔除离群点后的重要实测行为**：在注入 `+120 px` 离群点时，`geometric_tukey` 虽然将拟合圆几何中心与半径精确拉回真圆（误差 `< 0.2 px`），但输出的 **`Score` 依然跌至 `0.03`**（全输入集评估），而非只用内点打出高分——这证明 `Score` 反映“输入点集合整体的圆度/吻合度”，不可用于判断“内点圆本身是否拟合成功”。

---

## 7. 实机实验矩阵、常见状态排错与工程最佳实践

### 7.1 `merlic_creator.exe` 实机对照实验矩阵

#### （1）6 种 `Fitting_Method` 抗离群点实机对比（在 16 孔中将 `P0` 向内平移 `+120 px`）

> 基准真圆（无离群点渲染测量）：`Row = 498.59 px, Col = 602.44 px, R = 412.50 px`（实际输出 `498.74, 602.70, 413.56`）。

| `Fitting_Method` | 实测 `Score` & 耗时 | 实测渲染拟合圆 `(Row, Col, R)` 与基准偏差 | 抗差行为 |
| :--- | :---: | :--- | :--- |
| **`geometric`**（默认） | `0.04`<br>(`1.71 ms`) | `Row=513.80, Col=600.65, R=405.13`<br>（**`ΔRow=+15.21 px, ΔR=-7.37 px`**） | 拟合圆被明显拽向离群点且半径收缩，下缘明显偏离真孔圆心。 |
| **`geometric_huber`** | `0.03`<br>(`1.70 ms`) | `Row=498.78, Col=602.40, R=412.46`<br>（`ΔRow=+0.19 px, ΔR=-0.04 px`） | 通过 Huber 线性降权大幅削弱 `+120 px` 离群影响，拟合圆稳贴 15 个真孔。 |
| **`geometric_tukey`** | `0.03`<br>(`3.17 ms`) | `Row=498.69, Col=602.41, R=412.46`<br>（`ΔRow=+0.10 px, ΔR=-0.04 px`） | 剔除离群点后迭代收敛到真圆（全集 `Score` 仍反映含离群点整体得分 `0.03`）。 |
| **`algebraic`** | `0.04`<br>(`1.65 ms`) | `Row=508.35, Col=600.78, R=405.90`<br>（**`ΔRow=+9.76 px, ΔR=-6.60 px`**） | 代数最小二乘同样受单离群点明显拉偏，半径收缩、下缘偏离孔心。 |
| **`algebraic_huber`** | `0.03`<br>(`1.65 ms`) | `Row=498.78, Col=602.40, R=412.46`<br>（`ΔRow=+0.19 px, ΔR=-0.04 px`） | 代数拟合叠加 Huber 降权后同样稳健贴合 15 个真孔，耗时低于几何法。 |
| **`algebraic_tukey`** | `0.03`<br>(`1.78 ms`) | `Row=498.65, Col=602.35, R=412.49`<br>（`ΔRow=+0.06 px, ΔR=-0.01 px`） | 在保持近像素级最高鲁棒精度的同时耗时接近代数无权法（`1.78 ms` vs `3.17 ms`）。 |

##### 实景截图对照（`Fitting_Method` 抗离群点）

**1. `geometric`（默认）**：拟合圆被离群点明显拉偏且半径收缩。

![geometric 在离群点下发生偏移](./images/exp_method_geometric.png)

**2. `geometric_huber`**：Huber 线性降权大幅削弱离群点影响，稳贴 15 个真孔。

![geometric_huber 抗离群效果](./images/exp_method_geometric_huber.png)

**3. `geometric_tukey`**：完全剔除离群点后收敛到真圆。

![geometric_tukey 剔除离群点](./images/exp_method_geometric_tukey.png)

**4. `algebraic`**：代数最小二乘受单离群点明显拉偏。

![algebraic 在离群点下偏移](./images/exp_method_algebraic.png)

**5. `algebraic_huber`**：代数拟合叠加 Huber 降权，稳健贴合真孔且耗时更低。

![algebraic_huber 抗离群效果](./images/exp_method_algebraic_huber.png)

**6. `algebraic_tukey`**：接近无权代数法的低耗时下获得最高鲁棒精度。

![algebraic_tukey 剔除离群点](./images/exp_method_algebraic_tukey.png)

#### （2）边界与标定一致性对照实验

| 实验场景 | 构造方式 | 实测 `Tool_State` & `Score` | 实测现象与结论 |
| :--- | :--- | :---: | :--- |
| **1. `< 3` 点边界（2 点）** | `Points` 仅传入 2 个 `point` ROI | **`[100; 用于圆拟合的点过少]`**<br>`Score = 0.0` (`0.26 ms`) | 节点标红 `×`，画布仅显示 2 个十字点，不输出拟合圆与起止半径段。 |
| **2. 3 点共线退化** | 传入 `(300, 400), (300, 600), (300, 800)` 共线三点 | **`[100; HDevEngine 异常: ...]`**<br>`Score = 0.0` (`1.41 ms`) | 三点共线导致半径无穷大、拟合奇异失败，`.mvtool` 未转译为友好中文而是直接透传底层 `HDevEngine` 异常至错误码 `100`。 |
| **3. 异构 ROI 中心拟合** | `Points` 同时传入 1 `point` + 1 `rectangle` + 1 `line`（段）+ 1 `circle`（中心同在 `(500,600,R=200)`） | **`[0; 确定]`**<br>`Score = 1.0` (`0.84 ms`) | 自动提取 4 种几何 ROI 的中心（线段取中点），完美拟合出同心圆（`Score=1.0`），首末半径段精确指向第 1 点与第 4 圆中心。 |
| **4. 全标定图元 输入** | 4 个均携带世界坐标 `(20,0)/(0,20)/(-20,0)/(0,-20)` 的圆形 ROI | **`[0; 确定]`**<br>`Score = 1.0` (`0.78 ms`) | 全标定样点正常在标定平面拟合，并将标定信息保留传递至输出几何体。 |
| **5. 混合标定/未标定图元** | 第 1 个圆带世界坐标，第 2–4 个圆为 `no_calib` | **`[0; 确定]`**<br>`Score = 1.0` (`0.84 ms`) | **不报错**，严格按官方手册规则静默放弃标定数据，退化为像素域拟合与输出。 |

##### 实景截图对照（边界与标定一致性）

**1. `< 3` 点边界（2 点）**：仅 2 点时报错 `100`（用于圆拟合的点过少）。

![仅 2 点时报错 100 用于圆拟合的点过少](./images/exp_points_two.png)

**2. 3 点共线退化**：三点共线导致奇异失败，透传 `HDevEngine` 异常 `100`。

![三点共线时触发 HDevEngine 异常 100](./images/exp_points_collinear.png)

**3. 异构 ROI 中心拟合**：混合四种非点及点 ROI 按中心完美拟合圆。

![混合四种非点及点 ROI 按中心完美拟合圆](./images/exp_points_mixed_roi_centers.png)

**4. 全标定图元输入**：全部输入 ROI 已标定时正常在标定平面拟合。

![全部输入 ROI 已标定时正常拟合](./images/exp_calib_all_calibrated.png)

**5. 混合标定/未标定图元**：静默退化回像素域拟合且不触发报错。

![混合标定与未标定 ROI 静默退化且不报错](./images/exp_calib_inconsistent.png)

---

### 7.2 常见 `Tool_State` 排错与工程最佳实践

1. **排错要点**：
   - **`[100]` `用于圆拟合的点过少`**：`Points` 连自上游（如 `Measure_Circle` / `Count_With_Matching` / `Locate_With_Matching`）时，某帧检出目标数 `< 3` 即触发该错误。可在上游增加分支判断 `|Points| >= 12 * 3`（因为每个 ROI 占 12 个元素）后再决定是否触发下游拟合。
   - **`[100]` `HDevEngine 异常: ...`**：常见于输入点恰巧严格共线（如共线三点、或所有传入点重复重合导致只剩 `<= 2` 个独立坐标）。需在产线中保证至少有 3 个不共线的离散中心坐标。
   - **下游混合标定报错**：若上游传入混合已标定/未标定图元，`Fit_Circle` 自身虽保持 `[0; 确定]`，但其输出的 `Circle` 会变为 `'no_calib'`；若下游仍连着带标定的 `Measure_Circle_To_*`，下游就会因标定不一致而标红。

2. **工程最佳实践**：
   - **存在潜在遮挡、反光污点或局部缺孔时首选 `geometric_tukey` 或 `algebraic_tukey`**：如实机实验所示，哪怕仅有一个螺栓孔坐标偏离（如毛刺导致 `Measure_Circle` 误锁内孔），默认的 `geometric` 也会产生十余像素的系统误差，切换至 **`geometric_tukey`**（或追求更低耗时选 **`algebraic_tukey`**，比 `geometric_tukey` 快约 `44%`）即可完整免疫极端离群点。
   - **区分 `Score` 与单圆剔除需求**：在含异常点的分度圆拟合场景下，使用 `tukey` 后若只关心内点所构成“分度圆直径/圆心位置”的精度，不要直接把全集 `Score` 当作唯一拒绝门限，应结合拟合圆半径 `Get_Circle_Properties.Radius` 或各孔到拟合圆心的实际偏差数组做二级检验。
   - **用好 `Radius_Segment_Start` / `Radius_Segment_End` 测量扇区夹角**：当由一条圆弧（按顺序提取的点列）拟合整圆时，`Radius_Segment_Start` 与 `Radius_Segment_End` 直接给出扇区起止两条半径线段，可直接接给 `Measure_Angle` / `Measure_Distance_*` 计算圆弧张角或弧长边界，无需手动再用三角函数反推投影点。

---

## 8. 阶段 A6 审核校验与手册对账表 `[观测事实]`

| 核对维度 | 真值 / 修正结果 | 对账说明 |
| :--- | :--- | :--- |
| **`Me_*` 符号核验修复** | **`Me_get_line` / `Me_insert_line`** | 原基线第 `43` 行误写段读取/插入伪名；经 `audit_internal_procs.json` 证实不存在对应过程，已修复为真实过程名并使全仓 `UNKNOWN_ME` 清零 |
| **异机旧路径清理** | `D:\wt\MVTec\MERLIC-26.10\tools\Fit_Circle.mvtool` | 清理 `1` 处异机 E 盘旧路径 |
| **示例命中 / 手册 / REA** | `1 / 37`（`determine_circle_quality.mvapp`，复用 `ev_9b3386cc...`） | 与双语手册一致；`26.10.0` `release_notes.html` **`0`** 处专项提及 |
| **`.qm` 词条与默认值** | `15` 条；`Fitting_Method` 默认 `'geometric'` | 与 `<docu>` 完全一致 |
