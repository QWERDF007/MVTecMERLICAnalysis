# `Fit_Segment`（拟合段）逆向分析、底层算法原理与技术说明

> **分析目标**：`merlic_creator.exe` 中的「拟合段」（`Fit_Segment`）工具  
> **工具源文件**：`Fit_Segment.mvtool`（`9,929` B，SHA-256 `fd6507f57c97ec57b66a5a7a4e962bd2a68771bdf0086e912f16bcc404eda789`，`halcon_version="26.05.0.1"`，含 **3** 个过程：`2` `public` + `1` `access="local"`；`<xb>` 过程体加密）  
> **共享依赖与同族对照**：`MERLICHelper.hdpl`（`134,009` B） | `ToolShares.hdpl`（`196,838` B） | 同族 [`Fit_Circle.md`](../拟合圆/Fit_Circle.md)  
> **官方手册**：`fit_segment.html`（`Processing -> Combined_measuring` / 处理 $\to$ 综合测量，zh-cn / en-us）与 `QuickInfo`（`Fit_segment`）  
> **官方示例情况**：全量扫描官方 `examples/` 下全部 `.mvapp`，确认**无**现成使用 `Fit_Segment` 的官方示例；本文全部实机实验均基于受控构造的 `.mvapp` 测试工程执行与数学验算  
> **交互与渲染机制**：[`EasyTouch 交互与渲染机制深度解析`](../../../../通用/EasyTouch交互与渲染机制深度解析.md)（非 EasyTouch 型：无 `_MouseMoved`/`_MouseClicked`/`_Init`/`_UpdateParams`，开放全 5 类 ROI 绘制工具并自动抽取各图元中心）

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

1. **直接观测事实**：
   - **REA 原生二进制取证（`rea@6.10.1`）**：
     - 对 `merlic_creator.exe`（`79,586,168` B，PE32+ x86_64，SHA-256 `fa753a1ef77bd31441d1f3133a26f444c58ddcd4ba3d427c6a490da845344b77`）的 PE/导入/加固/加载配置/暴露审查（`ev_6a1f62a0...`、`ev_4e3059ec...`、`ev_a2187e99...`、`ev_8b0404a4...`、`ev_14161ae1...`）及 `halcon.dll`（`73,696,632` B，SHA-256 `91678330dc0862ef23352c0ca2bee4b88b2582a0aa323c2f2355056e7eb26c61`，`inspect-binary-hardening` Evidence ID `ev_45ba0db256ace85741f2ca306dde7533beee1bf27ebb644c3aa08c11595b53b6`、`inspect-native-exports` `ev_57fdefdd...` `7,344` 导出）、`halconcpp.dll`（`ev_167640cd...` `13,824` 导出）、`hdevenginecpp.dll`（`ev_c881549d...` `1,045` 导出）共同证实：运行期经 `hdevenginecpp.dll` 调用 HALCON 直线拟合与几何算子家族，明确导出 **`HXLDFitLine`**、`HXLDCont::FitLineContourXld`（5 个重载）、`HXLDCont::GenContourPolygonXld`、`HMisc::ProjectionPl`、`HMisc::DistancePl`、`HMisc::DistancePp`、`HMisc::AngleLx` 与 `HTuple::TupleSort`。
   - **`.mvtool`、`.internal/*.hdpl` 与 `.qm` 静态明文取证**：
     - 完整提取 `Fit_Segment.mvtool` 全部 3 个过程的 `<interface>` 与 `<docu>` 约束，其中内部过程 **`Fit_Segment_GetEndPoints`** 精确暴露参数签名 `ic:(ToolHandle, Rows, Cols, FittingMethod) -> oo:(Contour) oc:(RowBegin, ColBegin, RowEnd, ColEnd, RowProj1, ColProj1, RowProj2, ColProj2)`；
     - 从 `MERLICHelper.hdpl`、`ToolShares.hdpl` 与 `tools_zh_CN.qm` 提取点/线 ROI 读写原语（`Me_get_point`、`Me_get_line`、`Me_insert_line`）及报错原语 **`Too few points for fitting => 用于拟合的点过少`**。
   - **`merlic_creator.exe` 实机 15 组实验与离线数学精准复算**：
     - 在含 `-200 px` 离群点的 7 点数据上，实测 `regression` 输出 `Orientation = 145.32782°`，与离线 Python 正交总最小二乘（SVD TLS）算出的 **`145.32782°`** 偏差仅 **`0.000003°`**（而普通 $y=kx+b$ 回归为 `147.26477°`，偏差达 `1.94°`），**数值层面证实底层采用正交距离最小二乘**；
     - 实测 5 种 `Fitting_Method` 抗差层次：`regression (145.32782°)` $\to$ `huber (152.22624°)` $\to$ `gauss (152.4754°)` $\to$ `tukey (153.43495°)` = `ignore_outliers (153.43495°)`；
     - 实机揭示 3 项未载于手册的底层行为：(a) 乱序点集输入时拟合线段依然覆盖全点云正交投影的极值跨度；(b) `Orientation` 取值区间为 **`(-180°, +180°]`**，且方向严格对应 **`P_last -> P_first`**（与点插入方向相反 `180°`）；(c) 两点坐标完全重合时仅校验 `N >= 2` 而不判零长退化，静默返回 `[0; 确定]` 与 `Score = 1.0`。
2. **算法级推断**：
   - 基于 `_GetEndPoints` 签名中的 `Contour`、`FittingMethod`、`RowBegin/ColBegin/RowEnd/ColEnd` 与 `RowProj1/ColProj1/RowProj2/ColProj2`，加上 `halconcpp.dll` 导出符与实测结果，推断 `Fit_Segment` 内部管线为：提取多态 ROI 中心 `(Rows, Cols)` $\to$ 判定标定一致性 $\to$ 调用 `Fit_Segment_GetEndPoints` 构建 XLD 多边形轮廓（`gen_contour_polygon_xld`） $\to$ 调用 HALCON `fit_line_contour_xld` 执行 `'regression'` / `'huber'` / `'tukey'` / `'gauss'` / `'drop'`（映射 `ignore_outliers`）迭代重加权正交拟合（IRLS TLS） $\to$ 计算全部输入点沿直线的正交投影极值端点 `(RowProj1, ColProj1, RowProj2, ColProj2)` 并由 `angle_lx` 计算 `Orientation`。
3. **未观测 / 未知项**：
   - `.mvtool` `<xb>` 过程体未解密且本次未运行 Frida 运行期 `HLICallProcedure` 逐算子挂钩，因此传给 `fit_line_contour_xld` 的 `MaxNumPoints`、`ClippingEndPoints`、`Iterations`、`ClippingFactor` 确切常量、`ignore_outliers` 是否直接映射 HALCON `'drop'`、以及 `Score` 的精确归一化函数（在 `-200 px` 离群时 `regression/huber/gauss` 输出 `0.02`、`tukey/ignore_outliers` 输出 `0.01`），均保留为未直接观测项。

---

## 1. 宿主与算法分工（`merlic_creator.exe` vs `.mvtool` vs 共享库）

「拟合段」（`Fit_Segment`）与同族的「拟合圆」（`Fit_Circle`）共享同一套无 EasyTouch、纯几何中心点聚合框架，但在端点边界计算与角度输出上有独特实现：

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层（UI 与生命周期编排）** | `merlic_creator.exe`（Qt6 + `hdevenginecpp.dll`） | 1. 启动时调用 `Fit_Segment_Info()` 解析界面元数据：默认顶部仅显露 **`图像`** 与 **`点`**，把 **`拟合方法`**（默认 `图基` `tukey`）折叠于顶部 `+`；底部结果栏默认显露 **`段`**、**`方向`**、**`匹配度`**、**`工具状态`**，把 **`处理时间`** 折叠于底部 `+`；<br>2. 当 `Points` 未连线时，左侧 ROI 工具栏**同时启用点、段、与坐标轴平行的矩形、矩形、圆形全部 5 类绘制按钮**；无 `_MouseMoved`/`_MouseClicked`/`_Init`/`_UpdateParams` 与离线 `Training` 模式；<br>3. 注入宿主字段 `Tool_State`、`Processing_Time` 与 `Default_Trigger`/`Trigger_`。 |
| **工具逻辑层** | `Fit_Segment.mvtool`（`9,929` B，3 过程） | 主过程 `Fit_Segment` 完成输入个数 `>= 2` 校验、多态 ROI 中心抽取与标定一致性判定；调用内部过程 **`Fit_Segment_GetEndPoints`** 执行拟合与两端点投影，最终换算 `Orientation` 与 `Score`。 |
| **共享与算子内核层** | `MERLICHelper.hdpl`、`ToolShares.hdpl`、`halcon.dll`、`halconcpp.dll` | `MERLICHelper.hdpl` 提供点/线/圆/矩形 12 元组解析及 `Me_insert_line` 段组装；`halconcpp.dll` / `halcon.dll` 提供 `FitLineContourXld`（`HXLDFitLine`）、`ProjectionPl`、`DistancePl`、`AngleLx` 与 `GenContourPolygonXld`。 |

#### 图 ①：架构图（无 `easyTouch` 正交最小二乘直线拟合分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Fit_Segment.mvtool (2 public + 1 local / 3 xb)"]
    MVT --> HLP["MERLICHelper.hdpl (Me_get_point/line + Me_insert_line)"]
    MVT --> FIT["halconcpp.dll::FitLineContourXld (HXLDFitLine)"]
    FIT --> PROJ["local _GetEndPoints (ProjectionPl + AngleLx)"]
    PROJ --> OUT["Segment + Orientation + Score"]
```

---

## 2. 功能定位、实景界面与底层核心算法原理

### 2.1 一句话概括功能
**接收至少 2 个点 ROI 或任意其他几何 ROI（自动读取各 ROI 中心点）作为离散样本，通过正交总最小二乘（Total Least Squares）及可选的 4 种鲁棒 M-估计重加权（IRLS）算法拟合最佳二维无限直线，并将输入点集投影至该直线生成跨度线段 `Segment`、计算线段与水平轴夹角 `Orientation`（度）及整体贴合度 `Score`；仅当全部输入图元均包含标定数据时保留世界坐标，否则静默退化回像素域。**

### 2.2 MERLIC Creator 实景界面与默认/展开结构对比

#### 图 1：`Fit_Segment` 默认折叠态 vs 全端口展开态（6 点斜线基准）

![Fit_Segment 默认界面：顶部仅图像与点，拟合方法折叠于+内](./images/creator_fit_segment_default.png)

![Fit_Segment 全端口展开视图：露出拟合方法=图基与处理时间](./images/creator_fit_segment_expanded.png)

由实机抓拍图可见界面核心特征（样本点为 $(250,300) \to (650,900)$ 均布 6 点）：
1. **顶部输入区**：默认态仅展示 **`图像`** 与 **`点`**（图 1 上）；展开顶部 `+` 后露出 **`拟合方法 = 图基`**（`tukey`，图 1 下）。左侧 5 个 ROI 几何绘制图标全部激活可用。
2. **画布叠加层**：图像上绘制 6 个蓝/紫色十字样本点，拟合生成贯穿 6 点的紫色线段 **`Segment`**。
3. **底部结果区**：默认显示 **`段`**（ROI）、**`方向 = 146.30993`**（单位：度）、**`匹配度 = 1.0`**、**`工具状态 = [0; 确定]`**；展开底部 `+` 后露出 **`处理时间 = 0.814`**（ms）。
4. **右侧 QuickInfo**：明确提示至少需要 `2` 个点，无 `easyTouch` / `easyTouch+` 指引。

---

### 2.3 底层核心算法原理（1）：正交总最小二乘（Total Least Squares / SVD 特征分解）

与常见教科书中只最小化纵坐标残差的普通线性回归（OLS：$y = kx + b \implies \min \sum (y_i - kx_i - b)^2$）不同，工业机器视觉的二维直线拟合面对的是任意方向（包含**垂直线 $x = c$，斜率趋于 $\infty$**）。基于对 `-200 px` 离群点数据集的离线验算（OLS 给出 `147.26477°`，TLS 给出 **`145.32782°`**，Creator `regression` 实测输出 **`145.32782°`**，偏差仅 `0.000003°`），证实 `Fit_Segment` 底层严格采用**正交总最小二乘（Orthogonal Least Squares / TLS）**：

1. **直线隐式参数化（法向 Hesse 范式）**：
   设拟合直线为 $\mathbf{n}^T \mathbf{p} + d = 0$，其中 $\mathbf{p}_i = [r_i, c_i]^T$ 为第 $i$ 个点（或 ROI 中心），单位法向量 $\mathbf{n} = [n_r, n_c]^T$ 满足 $\|\mathbf{n}\|_2 = \sqrt{n_r^2 + n_c^2} = 1$。则点 $\mathbf{p}_i$ 到直线的**真实正交欧氏距离**为：
   $$d_{\perp,i} = |\mathbf{n}^T \mathbf{p}_i + d|$$

2. **加权协方差最小化与 SVD 闭式解**：
   给定各点非负权重 $w_i$（标准 `regression` 模式下 $w_i \equiv 1$），目标是最小化加权垂直距离平方和：
   $$\min_{\|\mathbf{n}\|_2 = 1,\, d} \sum_{i=1}^{N} w_i \big(\mathbf{n}^T \mathbf{p}_i + d\big)^2$$
   对 $d$ 求偏导令为零，得最优质心约束 $d = -\mathbf{n}^T \bar{\mathbf{p}}$，其中加权质心 $\bar{\mathbf{p}} = \frac{\sum w_i \mathbf{p}_i}{\sum w_i}$。代回目标函数后，问题化简为求解对称正半定加权协方差矩阵 $\mathbf{C}$ 的最小瑞利商：
   $$\mathbf{C} = \sum_{i=1}^{N} w_i (\mathbf{p}_i - \bar{\mathbf{p}})(\mathbf{p}_i - \bar{\mathbf{p}})^T, \qquad \min_{\|\mathbf{n}\|_2 = 1} \mathbf{n}^T \mathbf{C} \mathbf{n}$$
   由特征分解或对中心化矩阵 $\mathbf{M}_w$ 做 SVD 可知：
   - **最大特征值 $\lambda_{\max}$ 对应的单位特征向量 $\mathbf{t}$** 即为直线的**最优切向方向（主成分轴）**；
   - **最小特征值 $\lambda_{\min}$ 对应的单位特征向量 $\mathbf{n}$** 即为直线的**单位法向量**，且全局残差平方和恰好等于 $\lambda_{\min}$。
   - 该矩阵表示天然对所有平面角度完全旋转不变，彻底消除垂直线（`90°`，见第 7 节实验）斜率无穷大奇异。

#### 图 ②：原理图（正交距离 SVD TLS + 二次投影极值定界）

```mermaid
flowchart LR
    PTS["Points (12*N 任意 ROI 中心点)"] --> TLS["法向 Hesse 范式 + SVD TLS (IRLS 权重)"]
    TLS --> M5["regression / huber / gauss / tukey / ignore_outliers"]
    M5 --> P2["全集正交投影 -> 取极值端点 (RowProj1..ColProj2)"]
    P2 --> ORI["方向 P_last -> P_first -> Orientation in (-180, 180]"]
```

---

### 2.4 底层核心算法原理（2）：五种 `Fitting_Method` 与 IRLS 迭代重加权核函数

对照 `Fit_Segment.mvtool` `<value_list>`、官方手册及 `halcon.dll!HXLDFitLine`（`fit_line_contour_xld`），当选择鲁棒方法时，算法在外层执行 **IRLS（迭代重加权最小二乘）**：用上一轮拟合线计算全部正交残差 $r_i = d_{\perp,i}$，按稳健尺度（通常基于残差中位数/MAD $\hat{\sigma}$ 与 `ClippingFactor`）映射出当前各点权重 $w_i^{(k)}$，再重构 $\mathbf{C}^{(k)}$ 重算 SVD 直至收敛。5 种方法（含与 HALCON 参数名的对应）机理如下：

| `Fit_Segment` 值（中文名） | 推断 HALCON `Algorithm` | 权重函数 $w(r_i)$ 与核心数学特征 | 实测对 `-200 px` 离群点的抗差表现 |
| :--- | :---: | :--- | :--- |
| **`regression`**（回归） | `'regression'` | 恒等权重 $w(r_i) \equiv 1$（单次解析 SVD 求解，无迭代剔除） | 无抗离群能力：实测方向被拉偏至 `145.32782°`（误差 `-8.11°`）。 |
| **`huber`**（胡贝尔） | `'huber'` | 分段 Huber 权函数（设阈值 $c$）：<br>$w(r_i) = \begin{cases} 1, & \|r_i\| \le c \\ c / \|r_i\|, & \|r_i\| > c \end{cases}$<br>将远端离群点二次惩罚降为有界**线性拉力**。 | **显著减弱但非零偏移**：实测输出 `152.22624°`（仍保留 `-1.21°` 轻微偏斜）。 |
| **`gauss`**（高斯） | `'gauss'` | 基于当前所有距离的均值/标准差 $\sigma$ 或中位分布执行高斯指数衰减加权：$w(r_i) \propto \exp\big(-r_i^2 / (2\sigma^2)\big)$。 | **平滑衰减抑制**：大残差权重迅速趋近零但不硬截断，实测输出 `152.4754°`（误差 `-0.96°`）。 |
| **`tukey`**（图基，**默认**） | `'tukey'` | Tukey 双权（Bisquare）硬截断（设截断阈值 $c$）：<br>$w(r_i) = \begin{cases} \big(1 - (r_i / c)^2\big)^2, & \|r_i\| \le c \\ 0, & \|r_i\| > c \end{cases}$<br>超过截断半径的点权重**严格归零**。 | **完全免疫离群点**：实测精确回归真线 `153.43495°`（误差 **`0.00000°`**）。 |
| **`ignore_outliers`**（忽略离群值） | 推断 `'drop'` | 按中位数/均值距离阈值直接硬剔除超限点（$w_i \in \{0, 1\}$），随后对剩余内点集执行标准无权 TLS。 | **完全免疫离群点**：与 `tukey` 一致，精确输出 `153.43495°`（误差 **`0.00000°`**）。 |

---

### 2.5 底层核心算法原理（3）：`Fit_Segment_GetEndPoints` 两阶段投影与 `Orientation` 实测规则

结合 `Fit_Segment_GetEndPoints(ToolHandle, Rows, Cols, FittingMethod -> Contour, RowBegin, ColBegin, RowEnd, ColEnd, RowProj1, ColProj1, RowProj2, ColProj2)` 的双组端点签名与实机乱序/反序/垂直实验，揭示出两点关键底层机制：

1. **为什么 `_GetEndPoints` 同时有 `(RowBegin..ColEnd)` 与 `(RowProj1..ColProj2)`？**
   - HALCON `fit_line_contour_xld` 原生输出的 `(RowBegin, ColBegin, RowEnd, ColEnd)` 仅仅是将轮廓的**首点 `P_0`** 和 **末点 `P_{N-1}`** 投影到拟合线上——如果点输入顺序被打乱（如先画中心点、最后再画中间点），`(RowBegin..ColEnd)` 只会覆盖中间一小段；
   - 因此 **`Fit_Segment_GetEndPoints` 执行了二次投影重定界**：沿拟合直线单位切向 $\mathbf{t}$ 计算所有输入点（或有效点）到直线的投影坐标（同源 `projection_pl`），取投影标量坐标的**最小值与最大值（即包络跨度极值点）**作为 `(RowProj1, ColProj1)` 与 `(RowProj2, ColProj2)`！这已由实验 `exp_endpoints_shuffled.png`（将首末输入点放在中间位置时，紫线仍完整贯穿最左与最右外端点）直接证实。
2. **重要实证纠偏 — `Orientation` 是随点序 `180°` 敏感的 `(-180°, +180°]` 有向角！**
   实测 4 组角度实验揭示了官方手册完全未提及的方向规律（图像坐标中 `row` 向下、`col` 向右）：
   - 输入 `(250, 300) -> (650, 900)`（$P_{\text{first}} \to P_{\text{last}}$ 为右下 $-33.69^\circ$） $\implies$ `Orientation = +146.30993°`；
   - 输入 `(650, 300) -> (250, 700)`（$P_{\text{first}} \to P_{\text{last}}$ 为右上 $+45^\circ$） $\implies$ `Orientation = -135.0°`；
   - 输入 `(250, 700) -> (650, 300)`（反序：左下 $-135^\circ$） $\implies$ `Orientation = +45.0°`；
   - 输入 `(200, 600) -> (800, 600)`（向下 $-90^\circ$） $\implies$ `Orientation = +90.0°`。
   - **精确公式总结**：在 `Fit_Segment` 内部，输出段端点以**末点方向指向首点方向**（即向量 $\mathbf{v} = \mathbf{P}_{\text{first\_proj}} - \mathbf{P}_{\text{last\_proj}}$）对齐，随后经 `angle_lx` 计算得到：
     $$\text{Orientation} = \operatorname{atan2}\big(-(r_{\text{first\_proj}} - r_{\text{last\_proj}}),\; c_{\text{first\_proj}} - c_{\text{last\_proj}}\big) \times \frac{180^\circ}{\pi} \in (-180^\circ, +180^\circ]$$
     因此**颠倒输入 `Points` 的首末顺序会令 `Orientation` 精确跳变 $\pm 180^\circ$**！

---

### 2.6 端到端内部执行流程图 (`flowchart TD`)

```mermaid
flowchart TD
    INFO["Fit_Segment_Info() 向 Creator 宣告\n开放 5 类 ROI 绘制器, 顶部折叠 Fitting_Method(默认tukey), 无 easyTouch"]
    IN["接收 Image(byte), Points(12*N ROI 元组), Fitting_Method"]
    CHK{"N >= 2 ?"}
    ERR["Tool_State = [100; 用于拟合的点过少]\nSegment 空, Orientation = 0.0, Score = 0.0"]
    EXT["提取各 ROI 中心坐标 (Rows, Cols)\n检查是否全部携带世界标定 (!= 'no_calib')"]
    CAL{"全员已标定 ?"}
    W_CO["采用世界平面坐标 (X_w, Y_w)"]
    P_CO["整体退回像素坐标 (Row, Col) 与 no_calib"]
    SUB["Fit_Segment_GetEndPoints(Rows, Cols, FittingMethod):\n1) gen_contour_polygon_xld 生成 XLD 轮廓\n2) fit_line_contour_xld 执行 SVD TLS + IRLS 迭代\n3) 计算全集正交投影极值端点 (RowProj1..ColProj2)"]
    DEGEN{"有效投影跨度或重合退化?"}
    ZERO["注：两点完全重合仍返回 Tool_State=[0; 确定]\nSegment 零长, Orientation=0.0, Score=1.0"]
    OUT["组装 12 元 Segment ROI (方向 P_last -> P_first)\nangle_lx 计算 Orientation in (-180, 180] 与贴合度 Score"]

    INFO --> IN --> CHK
    CHK -- "否 (N < 2)" --> ERR
    CHK -- "是 (N >= 2)" --> EXT --> CAL
    CAL -- "是" --> W_CO --> SUB
    CAL -- "否" --> P_CO --> SUB
    SUB --> DEGEN
    DEGEN -- "两点重合" --> ZERO
    DEGEN -- "正常" --> OUT
```

---

## 3. `.mvtool` 过程签名、全量端口矩阵与生命周期时序图

### 3.1 `Fit_Segment.mvtool` 全部 3 个过程签名（`9,929` B）

| # | 过程名 | `access` | 精确参数签名（`io` / `ic` → `oo` / `oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Fit_Segment` | `public` | `io:(Image)` `ic:(ToolHandle, Points, Fitting_Method)` → `oc:(Segment, Orientation, Score)` | **主拟合过程**：校验至少 2 个点、抽取多态 ROI 中心并处理标定一致性，调用 `_GetEndPoints` 返回段、方向角与匹配度。 |
| 2 | `Fit_Segment_GetEndPoints` | **`local`** | `ic:(ToolHandle, Rows, Cols, FittingMethod)` → `oo:(Contour)` `oc:(RowBegin, ColBegin, RowEnd, ColEnd, RowProj1, ColProj1, RowProj2, ColProj2)` | **核心直线拟合与重投影过程**：将 `(Rows, Cols)` 构建为 `Contour` 执行 `fit_line_contour_xld`，并在拟合线上重算投影起止端点。 |
| 3 | `Fit_Segment_Info` | `public` | `∅` → `oc:(Version, Configuration, Training)` | **元数据宣告**：声明默认隐藏 `Fitting_Method` 与 `Processing_Time`、开启全部 5 个 ROI 工具、禁用 `easyTouch` 与 `Training`。 |

### 3.2 输入参数、输出端口与 `Segment` 12 元组契约

| 区域与默认状态 | 端口名（中/英） | `sem_type` & 类型 | 默认值 / 可选值 | 实测语义与注意要点 |
| :--- | :--- | :--- | :--- | :--- |
| **顶部默认可见** | `Image`（图像） | `image` (`byte`) | `multichannel="false"` | 画布坐标系承载图；运算不检边。 |
| **顶部默认可见** | `Points`（点） | `roi` (`integer, real, string[]`) | 空（`>= 2` 个 ROI） | 支持点、段、正矩形、旋转矩形、圆形，自动取中心；仅支持连接单一上游工具。 |
| **顶部 `+` 隐藏** | `Fitting_Method`（拟合方法） | `string` | 默认 **`tukey`** | `regression` / `huber` / `tukey` / `gauss` / `ignore_outliers`。 |
| **底部默认可见** | `Segment`（段） | `roi` (`12` 元 `'line'` ROI) | `['line', r1, c1, r2, c2, -1, ...]` | 未标定时 `[6]='no_calib'`；跨度覆盖所有点正交投影极值区间。 |
| **底部默认可见** | `Orientation`（方向） | `angle` (`real`) | `(-180°, +180°]`（度） | **有向角**（自 $P_{\text{last}}$ 投影端指向 $P_{\text{first}}$ 投影端，逆时针测量）；点数不足时输出 `0.0`。 |
| **底部默认可见** | `Score`（匹配度） | `real` | `[0, 1]` | 整体点集相对于拟合线的拟合度；完全共线为 `1.0`；点数 `< 2` 输出 `0.0`；有极端离群点时即使用 `tukey` 仍输出低分（如 `0.01`）。 |
| **底部 `+` 隐藏** | `Processing_Time` / `Tool_State` | 宿主字段 | `[0; 确定]` / `[100; 用于拟合的点过少]` | 注意两点重合时状态仍为 `[0; 确定]`。 |

### 3.3 生命周期时序图 (`sequenceDiagram`)

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者 / 运行态触发
    participant Creator as merlic_creator.exe (Qt6 + HDevEngine)
    participant Main as Fit_Segment.mvtool (Fit_Segment)
    participant Sub as Fit_Segment_GetEndPoints (local)
    participant HAL as MERLICHelper / halcon.dll

    Creator->>Main: Fit_Segment_Info()
    Main-->>Creator: 隐藏 Fitting_Method / Processing_Time, 开放 5 类 ROI 绘制器

    alt 未连接 Points 时手绘交互
        User->>Creator: 绘制第 2 个及以上 ROI（任意类型）
        Creator-->>User: 实时追加至 Points 并即刻触发拟合显示段
    else 连接上游 ROI 输出
        Creator->>Main: 锁定手动 ROI 按钮，透传上游 ROI 数组
    end

    loop 每帧执行
        Creator->>Main: Fit_Segment(Image, ToolHandle, Points, Fitting_Method)
        Main->>HAL: 检查 N >= 2, Me_get_* 解码全部 ROI 中心及标定状态
        Main->>Sub: _GetEndPoints(Rows, Cols, FittingMethod)
        Sub->>HAL: GenContourPolygonXld -> FitLineContourXld (HXLDFitLine)
        Sub->>HAL: ProjectionPl 计算投影极值 (RowProj1..ColProj2)
        Sub-->>Main: 拟合直线两端点与投影端点
        Main->>HAL: Me_insert_line + AngleLx (P_last -> P_first) + Score
        Main-->>Creator: Segment, Orientation, Score, Tool_State
    end
```

---

## 4. 非 `easyTouch` 交互、多 ROI 中心提取与标定传递规则

1. **无 EasyTouch 与全 5 类 ROI 按钮**：`Fit_Segment_Info` 不配置鼠标钩子（`Fit_Segment.mvtool` 中无 `_MouseMoved`/`_MouseClicked`），所有绘制的 `point`、`segment`、`paraxial_rectangle`、`rectangle`、`circle` 均直接按中心坐标喂入直线拟合（实机实验 `exp_mixed_roi_centers.png` 验证 4 种异构图元 `Score = 1.0`, `Orientation = 146.30993°`）。
2. **标定图元一致性静默回退**：尽管 `tools_zh_CN.qm` 存在通用条目 `标定的几何图元不一致`，但实测 `Fit_Segment` 与 `Fit_Circle` 均严格遵守官方手册机制：混入哪怕 1 个未标定 ROI 时**不报错**（`Tool_State = [0; 确定]`），而是静默放弃全部标定数据并退回像素域计算（`exp_calib_inconsistent.png`）。

---

## 5. 离线 Python TLS/SVD 数学复算与实机对齐验证

使用独立的 Python 线性代数代码对第 7 节含 `-200 px` 离群点的 7 点点集执行复算（代码留存于 `verify_fit_segment_math.py`）：

| 验证项 | 计算模型 / 算法 | 输出 `Orientation`（度） | 与 Creator `exp_method_*` 对比 |
| :--- | :--- | :---: | :--- |
| **普通线性回归（OLS）** | $\min \sum (r_i - k c_i - b)^2$ | `147.26477°` | 偏差 `+1.93695°`（证明底层**不是**垂直纵坐标 OLS） |
| **正交总最小二乘（SVD TLS）** | $\min_{\|\mathbf{n}\|=1} \mathbf{n}^T \mathbf{C} \mathbf{n}$ | **`145.32782°`** | 与 Creator `regression`（`145.32782°`）差 **`0.000003°`** |
| **Huber IRLS（线性降权）** | $\|r_i\| > c \implies w_i = c/\|r_i\|$ | `~152°–153°`（随尺度估计系数） | Creator `huber = 152.22624°`（保留轻微线性残余拉力） |
| **Tukey / 剔除离群内点 TLS** | $w_{\text{outlier}} = 0$，内点 SVD | **`153.43495°`** | 与 Creator `tukey` & `ignore_outliers` 差 **`0.00000°`** |

---

## 6. 实证结论汇总与官方手册核对清单

| 核对维度 | 官方手册（`fit_segment.html`）描述 | `.mvtool` / 实机 / 数学核验结论 |
| :--- | :--- | :--- |
| **最小点数原文笔误（文档 Bug）** | 中文版第 367 行：**“至少需要两个点才能拟合圆形”**<br>英文版第 367 行：*"At least two points are necessary to fit a **circle**."* | **官方手册复制错误**：该句由 `fit_circle.html` 误拷贝未改，实际本工具拟合**段（Segment）**而非圆形。 |
| **`Fitting_Method` 面板分组** | 归类在 `<h3>其他参数</h3>`（Additional Parameters） | **实测一致**：默认隐藏于顶部 `+` 折叠内（区别于 `Fit_Circle` 示例的默认露出）。 |
| **`Orientation` 有向性与值域** | 仅称“拟合段和通过段中心点的虚拟水平线之间的角度，逆时针以度测量” | **关键补充实证**：实测取值范围 **`(-180°, +180°]`**，方向从**末点指向首点**（$P_{\text{last}} \to P_{\text{first}}$），颠倒点顺序会翻转 $180^\circ$；乱序中间点输入不影响线段全跨度但首末点的顺序仍决定 `Orientation` 的 $180^\circ$ 朝向！ |
| **`regression` 抗离群说明** | 手册中文版第 392 行误译：*“如果要使用会**忽略离群值**的拟合方法，则可使用此方法”*（英文版误写 *"ignores outliers"*） | **重大手册误导（与事实相反）**：`regression` 是**完全不忽略离群点**的标准最小二乘（实测被拉偏 `-8.11°`）！真正忽略离群值的是 **`ignore_outliers`**（`153.43495°`）与 **`tukey`**（`153.43495°`）。 |
| **混用标定回退语义** | 仅当全部参数带标定才用标定信息，否则返回无标定结果 | **实测完全一致**：`[0; 确定]` 静默退回像素域。 |

---

## 7. 实机实验矩阵、排错指南与工程最佳实践

### 7.1 `merlic_creator.exe` 实机对照实验矩阵

#### （1）5 种 `Fitting_Method` 含 `-200 px` 离群点量化对比（真线方向 `153.43495°`）

| `Fitting_Method` | 实测 `Orientation` | 偏离真线角度 | 实测 `Score` & 耗时 |
| :--- | :---: | :---: | :---: |
| **`regression`**（回归） | `145.32782°` | **`-8.10713°`** | `0.02` / `0.965 ms` |
| **`huber`**（胡贝尔） | `152.22624°` | `-1.20871°` | `0.02` / `0.909 ms` |
| **`gauss`**（高斯） | `152.4754°` | `-0.95955°` | `0.02` / `0.988 ms` |
| **`tukey`**（图基，默认） | **`153.43495°`** | **`0.00000°`** | `0.01` / `0.972 ms` |
| **`ignore_outliers`**（忽略离群值） | **`153.43495°`** | **`0.00000°`** | `0.01` / `0.972 ms` |

##### 实景截图对照（`Fitting_Method` 离群点对比）

**1. `regression`（回归）**：受 `-200 px` 离群点严重拉偏（偏离 `-8.10713°`）。

![regression 受离群点严重拉偏](./images/exp_method_regression.png)

**2. `huber`（胡贝尔）**：线性降权后仍微偏（`-1.20871°`）。

![huber 线性降权仍微偏](./images/exp_method_huber.png)

**3. `gauss`（高斯）**：分布加权后仍有轻微偏斜（`-0.95955°`）。

![gauss 分布加权微偏](./images/exp_method_gauss.png)

**4. `tukey`（图基，默认）**：完全剔除离群点，角度精准贴合真线（`0.00000°` 偏差）。

![tukey 完全剔除离群点](./images/exp_method_tukey.png)

**5. `ignore_outliers`（忽略离群值）**：完全剔除离群点，与 `tukey` 取得零偏差结果。

![ignore_outliers 完全剔除离群点](./images/exp_method_ignore_outliers.png)

#### （2）端点投影、方向极角、退化边界与标定一致性对照

| # | 实验场景 | 输入构造 | 实测 `Orientation` / `Score` / `Tool_State` | 实证结论 |
| :-: | :--- | :--- | :---: | :--- |
| **1** | **乱序点端点包络** | 首末点置于中间，`[(410,540),(250,300),(650,900),...,(490,660)]` | `146.30993°` / `1.0`<br>`[0; 确定]` (`0.88 ms`) | 紫线完整覆盖最外侧投影端点 `(250,300)..(650,900)`，证明 `_GetEndPoints` 取全点集投影极值而非仅 `P0..P_{N-1}`。 |
| **2** | **正/反向 `45°` 方向角测试** | 正序 `(650,300)->(250,700)` vs 反序 `(250,700)->(650,300)` | 正序 **`-135.0°`**<br>反序 **`+45.0°`** (`1.0`, `[0]`) | **直接证实 `Orientation` 为 `P_last -> P_first` 有向极角（值域 `(-180°, +180°]`）**。 |
| **3** | **垂直线（无斜率奇异）** | `(200,600) -> (800,600)` | **`90.0°`** / `1.0`<br>`[0; 确定]` (`0.66 ms`) | SVD TLS 完美处理 $x=c$ 垂直点列；方向由下向上（`90.0°`）。 |
| **4** | **`< 2` 点边界（1 点）** | 仅传入 1 个 `point` `(400, 600)` | `0.0` / `0.0`<br>**`[100; 用于拟合的点过少]`** | `Segment` 为空，`Tool_State = 100` 阻断报错。 |
| **5** | **两点完全重合退化** | 2 个同坐标点 `(400, 600), (400, 600)` | `0.0°` / `1.0`<br>**`[0; 确定]`** (`0.58 ms`) | **不报错**！生成零长退化段，`Score=1.0`，易埋藏下游隐性除零/零向量风险。 |
| **6** | **异构 ROI 中心拟合** | `point + rectangle + line + circle`（4 种共线中心） | `146.30993°` / `1.0`<br>`[0; 确定]` (`0.85 ms`) | 无缝抽取全部 ROI 类型中心拟合直线段。 |
| **7** | **混用标定与未标定 ROI** | 1 个带世界坐标点 + 2 个 `no_calib` 点 | `146.30993°` / `1.0`<br>`[0; 确定]` (`0.64 ms`) | 静默放弃标定并退回像素域执行，不触发异常。 |

##### 实景截图对照（端点投影、方向与边界退化）

**#1 乱序点端点包络**：首末点置于中间时仍拟合出全跨度最外侧端点线段。

![乱序点输入仍拟合全跨度线段](./images/exp_endpoints_shuffled.png)

**#2a 正向点序方向角（`-135.0°`）**：正序点列输出 `-135°`。

![正向点序输出 -135 度](./images/exp_orient_45_forward.png)

**#2b 反向点序方向角（`+45.0°`）**：反向点列输出 `+45°`，验证有向极角定义。

![反向点序输出 +45 度](./images/exp_orient_45_reversed.png)

**#3 垂直线（无斜率奇异）**：垂直点列稳定拟合输出 `90.0°`。

![垂直线拟合 90.0 度无奇异](./images/exp_orient_vertical.png)

**#4 `< 2` 点边界（1 点）**：仅 `1` 点时报错 `100`（用于拟合的点过少）。

![仅 1 点时报错 100 用于拟合的点过少](./images/exp_points_one.png)

**#5 两点完全重合退化**：静默返回 `确定` 与 `Score = 1.0`。

![两点重合静默返回确定与匹配度 1.0](./images/exp_points_coincident.png)

**#6 异构 ROI 中心拟合**：混合四种 ROI 类型按中心完美拟合成段。

![混合四种 ROI 中心完美拟合成段](./images/exp_mixed_roi_centers.png)

**#7 混用标定与未标定 ROI**：静默放弃标定并退化回像素域执行。

![混用标定与未标定 ROI 静默退化回像素域](./images/exp_calib_inconsistent.png)

---

### 7.2 排错要点与工程最佳实践

1. **防踩坑清单（超越手册的重要经验）**：
   - **千万不要因为手册误写而选用 `regression` 去“忽略离群值”**：`regression` 没有任何抗离群能力；在有噪声/误检的场景应保持默认的 **`tukey`** 或切换为 **`ignore_outliers`**（实测两者在极端离群下均可 `0.000°` 免疫）。
   - **关注 `Orientation` 的 $180^\circ$ 点序依赖**：当上游传入顺序不固定的点集（如某帧先检出左端还是右端随机变化）时，若只需要直线的无向倾角（例如与水平夹角差），应在下游 `Evaluate_Expression` 中规整至 `[0, 180)` 或取 `min(|ang|, 180-|ang|)`，否则会遭遇 $\pm 180^\circ$ 跳变导致角度报警误触发。
   - **两点重合隐性零长漏洞防护**：若上游（如多次匹配重叠区域）可能输出两个坐标几乎相同的点，虽然满足 `|Points| == 24`（2 个 ROI），`Fit_Segment` 仍会返回 `[0; 确定]` 与 `Score = 1.0`。建议在下游检查 `Segment` 长度 `Get_Segment_Properties.Length > eps` 以拦截零长退化段。
   - **`tukey` 下不要误用 `Score` 作为拟合精度判据**：当输入存在个别离群点时，`tukey` 已经准确排除了离群点并拟合出正确线段方向，但 `Score` 依然按全集跌至 `0.01`。需区分“拟合线段本身是否正确”与“输入点云整体是否共线”。

---

## 8. 阶段 A6 审核校验与手册对账表 `[观测事实]`

| 核对维度 | `.mvtool` / 实测真值 | 官方手册 / `.qm` | 判定 |
| :--- | :--- | :--- | :--- |
| **`Fitting_Method` 默认值** | **`'tukey'`**（`regression`/`huber`/`tukey`/`gauss`/`ignore_outliers`） | `.qm` `13` 条完整 | 一致（手册误述 `regression` 抗离群已勘误） |
| **示例命中 / 26.10 RN** | **`0 / 37`**（本篇已含 `15` 张构造实验图）/ **`0`** 处点名 | 手册无示例 | 一致 |
| **导出符号核验** | `FitLineContourXld`（`5`）、`HXLDFitLine`、`ProjectionPl`（`3`）、`AngleLx`（`3`） | `<xb>` 未解密 | 全部命中 `audit_halcon_exports.json` |
