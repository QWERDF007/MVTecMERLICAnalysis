# `Measure_Circle`（测量圆）逆向分析与技术说明

> **分析目标**：`merlic_creator.exe` 中的「测量圆」（`Measure_Circle`）工具  
> **工具源文件**：`Measure_Circle.mvtool`（`58,687` B，SHA-256 `a69ca6dd51a957b71b692a866bada83cf857410d489fc0f655fed9ebee5a9e33`，`halcon_version="26.05.0.1"`，含 **14** 个过程：`7` 个未标记 `access="local"` 的公开过程 + `7` 个 `access="local"` 内部过程；`<xb>` 过程体加密）  
> **共享依赖库**：`MERLICHelper.hdpl`（`134,009` B） | `ToolShares.hdpl`（`196,838` B）  
> **官方手册**：`measure_circle.html`（zh-cn / en-us）与 `QuickInfo`（`Measure_circle`）  
> **官方示例工程**：`adapt_brightness_for_measuring.mvapp` | `determine_circle_quality.mvapp` | `measure_distance_segment_circle_calibrated.mvapp`（及容器观测变体 `observability_measure_distance_segment_circle_calibrated.mvapp`）  
> **交互与渲染机制**：[`EasyTouch 交互与渲染机制深度解析`](../../../../通用/EasyTouch交互与渲染机制深度解析.md)（路线一：`easyTouch+` 多选支持型——支持 `Ctrl + 单击` 累加多圆及异极性自动融合为 `any`）

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

1. **直接观测事实**：
   - **REA 原生二进制取证（`rea@6.10.1`）**：
     - 对 `merlic_creator.exe`（`79,586,168` B，PE32+ x86_64，SHA-256 `fa753a1ef77bd31441d1f3133a26f444c58ddcd4ba3d427c6a490da845344b77`）的 `inspect-pe-imports`（`ev_6a1f62a0c51505809423e864f011b17485fe098eb303589a6040c2515a2cb150`）、`inspect-binary-hardening`（`ev_4e3059ec4c66a0ec5418182d16958935a5f775c9f083175366b9973c62b97a16`）、`inspect-pe-resources`（`ev_a2187e99b325a93e80978ee1ef784d83121c3f76bf5b0705c1e3e919a5af90e0`）、`inspect-pe-load-config`（`ev_8b0404a4a1eb6ff944061bcfc7080a811957fc130d84a6469fb119b2fcdc68a0`）与 `audit-release-exposure`（`ev_14161ae10dcb03cf9e8eb03d59bade2795b3d86a164c8eae7ea44fd658fa72b1`）：证实主程序采用 Wibu CodeMeter AxProtector 保护（`__wibu00`–`__wibu0d`），经由 `hdevenginecpp.dll`（`1,045` 导出，`ev_c881549d39e6511aa262450b784dd72b0ceff520910d042f52e62acad360a9e7`）、`halconcpp.dll`（`6,488,952` B，`13,824` 导出，`ev_167640cdd140dce364b25907bd1199636d63a7f249112ac762f4c6a47c4c473e`）与 `halcon.dll`（`73,696,632` B，`7,344` 导出，`ev_57fdefddbb75b303d2ef181ca79e4a125a43dac5098e77a024c512386e1dd1ba`）调度算子；其中 `halconcpp.dll` 明确导出 `HMetrologyModel::AddMetrologyObjectCircleMeasure`、`HMetrologyModel::ApplyMetrologyModel`、`HMetrologyModel::GetMetrologyObjectResult`、`HMetrologyModel::GetMetrologyObjectResultContour`、`HMetrologyModel::GetMetrologyObjectMeasures`、`HMetrologyModel::SetMetrologyModelParam`、`HMetrologyModel::SetMetrologyObjectParam`、`HImage::EdgesSubPix` 与 `HXLDCont::FitCircleContourXld`，`halcon.dll` 明确导出 `IPEdgesSubPix`、`HXLDFitCircle`、`HXLDFitCircleAlgebraic`、`HFitCircleGeometric`、`HDistCircleXLD` 与 `HXLDGenCircle`。
   - **`.mvtool`、`.internal/*.hdpl` 与 `.qm` 静态明文取证**：
     - 完整提取 `Measure_Circle.mvtool` 全部 14 个过程的 `<interface>` 与 `<docu>` 参数定义（含 `_ApplyMetrologyModel`、`_ApplyMetrologyModelIterative`、`_GetCircularContourAndEstimateParamsForEdges`、`_GetPolarity`、`_Learn`、`_SearchContourCandidate` 等过程签名）；
     - 解析 `tools\.internal\MERLICHelper.hdpl` 与 `ToolShares.hdpl` 中 `Me_get_circle`、`Me_insert_circle`、`Me_modify_circle`、`Me_add_roi_support_circle`、`MeShares_check_for_unsupported_roi` 等共享接口；
     - 从 `tools_zh_CN.qm` 提取 `Measure_Circle` 与 `Tool_State` 原文对照词条，包括 **`Note: This circle has an opposite property compared to the previously trained one => 注意：此圆与之前的训练圆具有相反的属性`**、**`The type of the given ROI (ROI No.: %1) is not supported. The tool requires ROIs of type 'circle'.`** 与 **`Could not find suitable circle for ROI No.: %1 => 无法为编号为 %1 的 ROI 找到合适的圆`**。
   - **全部官方 `.mvapp` 解析与离线数学验算**：
     - 解析 3 个标准示例工程（`adapt_brightness_for_measuring.mvapp`、`determine_circle_quality.mvapp`、`measure_distance_segment_circle_calibrated.mvapp`）与 1 个容器变体（`observability_measure_distance_segment_circle_calibrated.mvapp`）；
     - 离线复算证实：`Alignment_Data` 对原始 `ROI` 做仿射变换后偏差仅 `0.17–0.38 px`；`determine_circle_quality` 中 16 组 `Circle[1..3]` 与 `(Y, X, Radius)` 精确一致（误差 `0.000e+00`）；`measure_distance_segment_circle_calibrated` 中参考孔直径 `2 × 15.762012 px × 0.15860919 mm/px = 5.0000000000 mm`，且测量圆的世界坐标满足 $X = (\text{Col} - c_x) \cdot s_x$、$Y = (c_y - \text{Row}) \cdot s_y$、$R = r_{\text{px}} \cdot s_x$（偏差 `< 1.6e-7`）。
   - **`merlic_creator.exe` 实机运行与 19 组实景/边界截图实验**：
     - 直接观测 3 个官方示例默认态与全端口展开态界面、`easyTouch` 单选学习自适应参数重写、`easyTouch+` 同极性多圆累加与异极性圆（`亮到暗` + `暗到亮`）**自动合并为 `任意`（`any`）**；
     - 实测验证去标定像素退化、极性失配 `[3]`、`Failed_Measurement` 三态（`ignore`/`-1`/`*`）及自定义字符串 `'NO_CIRCLE'` 对下游表达式节点的影响、`Minimum_Edge_Completeness`（`0.95 > 0.74`）拒收、16 圆中首圆失效时的按槽填充与部分通过语义，以及纯矩形 `ROI`（错误 `[100]`）与混合 `[矩形, 圆形]` `ROI`（警告 `[1]` 并继续测出有效圆）。
2. **算法级推断**：
   - 基于过程名 `Measure_Circle_ApplyMetrologyModel` / `_ApplyMetrologyModelIterative`、`Edge_Width` / `Edge_Contrast` / `Edge_Transition` / `Radius_Tolerance` / `ScoreMin` / `ScoreMax` 签名，以及 `halconcpp.dll` 导出的 `HMetrologyModel` 算子族，推断主运行期内核采用 **HALCON 2D 圆形计量模型（Metrology Model：`create_metrology_model` $\to$ `add_metrology_object_circle_measure` $\to$ `apply_metrology_model` / 迭代对比度回退）**；
   - 基于 `Measure_Circle_GetCircularContourAndEstimateParamsForEdges`（`oc:(Sigma, Low, High, Succeeded)`）、`_GetAllContours`、`_ChooseOneContour`、`_SearchContourCandidate` 与 `_Learn`，推断 `easyTouch` 选圆先利用亚像素边缘提取（`EdgesSubPix`）与自动阈值估算候选轮廓，拟合初始圆（`RowCan, ColCan, RadiusCan`）并在 `_GetPolarity` 判定由内向外灰度跳变方向后，再通过 `_Learn` 反推建议的 `Radius_Tolerance`、`Edge_Width`、`Edge_Contrast` 与 `Minimum_Edge_Completeness`。
3. **未观测 / 未知项**：
   - `.mvtool` 内 14 段 `<xb>` 加密过程体未解密，且未进行运行期 API Hook（如 Frida 拦截 `HLICallProcedure`），因此 `_ApplyMetrologyModelIterative` 的对比度/参数迭代收敛步长、`Shape_Quality`（例如实机栅格圆亦测出 `0.84–0.88` 而非 `1.00`）的具体残差/圆度归一化公式、`Edge_Width` 与 HALCON `MeasureSigma` 的换算系数、`Radius_Tolerance` 在非交互式直接传入 `ROI` 时如何映射为 `MeasureLength1`（半搜寻带宽度），均保留为未直接观测项。

---

## 1. 宿主与算法分工（`merlic_creator.exe` vs `.mvtool` vs 共享库）

「测量圆」（`Measure_Circle`）采用 MERLIC 标准的 **“Qt6/HDevEngine 宿主调度 + `.mvtool` 过程编排 + 共享库/HALCON 2D Metrology 与 XLD 内核”** 三层架构：

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层（UI 与生命周期编排）** | `merlic_creator.exe`（Qt6 + `hdevenginecpp.dll`） | 1. 加载工具时调用 `Measure_Circle_Info` 获取面板配置：左侧垂直 ROI 工具栏**仅启用圆形绘制按钮（`roi_circle`）**，点、段、正矩形、旋转矩形全部禁用置灰；默认将 `ROI`、`Calibration_Data`、`Alignment_Data`、`Radius_Tolerance`、`Minimum_Edge_Completeness`、`Failed_Measurement` 折叠于顶部 `+` 下（示例工程中作者可单独取消隐藏）；<br>2. 通过 `HDevEngineCpp` 调用 `_Init`、`_UpdateParams` 与主过程 `Measure_Circle`；<br>3. 将画布鼠标移动与点击事件路由至 `_MouseMoved` / `_MouseClicked`，支持 `Ctrl` 键切换 `easyTouch+` 多选模式（无离线 `Training` 模式页）；<br>4. 注入宿主标准输出 `Tool_State`、`Processing_Time` 及触发器端口 `Default_Trigger` / `Trigger_`。 |
| **工具逻辑层** | `Measure_Circle.mvtool`（`58,687` B，14 个过程） | 封装圆形参数校验、与 `Alignment_Data` 刚体跟随、多圆循环 Metrology 拟合、`Failed_Measurement` 失效回退填充、`Calibration_Data` 世界坐标变换，以及 `easyTouch` 选边学参、极性判定与 `easyTouch+` 参数融合。 |
| **共享与算子内核层** | `MERLICHelper.hdpl`、`ToolShares.hdpl`、`halcon.dll`、`halconcpp.dll` | `MERLICHelper.hdpl` 提供 12 元圆形 ROI 读写原语（`Me_get_circle`、`Me_insert_circle`、`Me_modify_circle`、`Me_add_roi_support_circle`、`Me_get_roi_regions`）；`ToolShares.hdpl` 提供 `MeShares_check_for_unsupported_roi` 等；`halconcpp.dll` / `halcon.dll` 提供 `HMetrologyModel`、`EdgesSubPix`、`FitCircleContourXld` 及相机标定平面坐标变换。 |

#### 图 ①：架构图（2D 圆形 Metrology 与 `easyTouch+` 分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Measure_Circle.mvtool (14 过程 / 14 xb)"]
    MVT --> HLP["MERLICHelper.hdpl + ToolShares.hdpl"]
    MVT --> MET["halconcpp.dll::HMetrologyModel (Add/ApplyMetrologyModel)"]
    MVT --> SUB["halconcpp.dll::EdgesSubPix + FitCircleContourXld"]
    MET --> OUT["Circle / Radius / X / Y / Edge_Completeness / Shape_Quality / Used_Edges"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
**在单通道 `byte` 图像（或彩色图像第 1 通道）中，依据一个或多个圆形 `ROI` 及设定的边缘对比度、边缘宽度、由内向外边缘极性（`Edge_Transition`）、半径容差与最小边缘完整性阈值，亚像素级提取并拟合一个或多个圆，输出圆心 `(X, Y)`、半径 `Radius`、圆形 `ROI`（`Circle`）、实际边缘完整性 `Edge_Completeness`、圆度评分 `Shape_Quality` 与实际参与拟合的边缘轮廓 `Used_Edges`；接入 `Calibration_Data` 后自动映射为物理世界单位，失效时支持按 `Failed_Measurement` 返回自定义占位值。**

### 2.2 MERLIC Creator 实景界面与 3 大官方示例对照

#### 图 1：`adapt_brightness_for_measuring.mvapp` 默认视图与全端口展开视图

![adapt_brightness_for_measuring 中 Measure_Circle 默认界面](./images/creator_adapt_brightness.png)

![adapt_brightness_for_measuring 中 Measure_Circle 全端口展开实景](./images/creator_adapt_expanded.png)

对照图 1 可观察到 `Measure_Circle` 在 `merlic_creator.exe` 中的真实工作区布局：
1. **顶部连接器与输入区**：
   - `adapt_brightness_for_measuring.mvapp` 中，`Increase Brightness` / `Keep Brightness`（两条条件分支后的 `Adapt_Brightness`）连入 **`图像`**，`通过匹配确定对齐` 连入 **`对齐数据`**；
   - 默认参数可见栏按示例设定暴露了 `图像`、`ROI`、`标定数据`、`对齐数据`、`边缘对比度 = 10.5`、`边缘宽度 = 3.2`、`边缘变换 = 暗到亮`、`测量失败 = 忽略`；在全展开图（下）中点击 `+`（或置 `hidden="false"`）后额外露出 **`半径容差 = 8.0`** 与 **`最小边缘完整性 = 0.61666667`**。
2. **左侧 ROI 工具栏与图像渲染**：
   - 左侧工具标签仅蓝底 **`测量圆`**（无 `训练/处理` 标签切换）；
   - 竖排 ROI 工具条中，只有最下方的 **圆形 ROI（`roi_circle`）** 可点击启用，其余 4 个几何工具均灰显禁用；
   - 画布中央发动机壳体中心黑孔边缘叠加蓝色圆环（已测得内孔圆，`dark_to_light` 由孔内暗区向外侧金属亮边过渡）。
3. **底部结果与右侧 QuickInfo**：
   - 底部默认显示 **`圆形`**、**`半径 = 54.031419`**、**`形状质量 = 0.77`**、**`工具状态 = [0; 确定]`**；
   - 全展开后额外露出 **`已使用边缘`**（`Used_Edges`，位于最左侧）、**`X = 610.47177`**、**`Y = 529.9551`**、**`边缘完整性 = 0.74`** 与 **`处理时间 = 2.048`**（ms）；
   - 右侧 QuickInfo 蓝框显著提示：**“在按住 Ctrl 键的同时使用 easyTouch，通过 easyTouch+ 添加更多圆形以进行测量。”**

#### 图 2 & 图 3：`determine_circle_quality.mvapp`（16 圆批量质检）与 `measure_distance_segment_circle_calibrated.mvapp`（双圆标定接力）

![determine_circle_quality 中 16 个螺栓孔全展开实景](./images/creator_circle_quality_expanded.png)

![measure_distance_segment_circle_calibrated 参考像素尺寸测量圆](./images/creator_calib_ref_circle.png)

![measure_distance_segment_circle_calibrated 标定世界坐标测量圆全展开](./images/creator_calib_meas_expanded.png)

- **图 2（`determine_circle_quality.mvapp`）**：一次性输入 16 个圆形 `ROI`（全部在刹车盘圆周亮孔，`边缘变换 = 亮到暗`，`最小边缘完整性 = 0.9`），结果端口输出长度为 `16` 的元组（`半径 = [14.255032; 14.280984; ...]`、`边缘完整性 = [1.0; 1.0; ...]`、`形状质量 = [0.85; 0.86; ...]`），16 个圆心坐标通过 `圆形` 端口汇总传入下游 `Fit_Circle` 计算整体分度圆质量。
- **图 3（`measure_distance_segment_circle_calibrated.mvapp`）**：在同一个工作流串联两个 `Measure_Circle`：
  - 上游 `[113] Define Circle as Reference for Pixel Size` 未接标定，返回纯像素半径 `15.762012 px`（且可见该工具默认折叠下的最精简面板：`图像`、`对齐数据`、`边缘对比度`、`边缘宽度`、`边缘变换`）；
  - `Determine_Pixel_Size` 据此生成 `Calibration_Data`（`0.15860919 mm/px`）并传给下游 `[115] Define Circle for Measurement`，后者输出直接变为物理毫米坐标：`半径 = 1.7872347`、`X = -37.440074`、`Y = 18.040582`、`形状质量 = 0.84`、`边缘完整性 = 1.0`。

---

### 2.3 核心约束、坐标系定义与关键参数机理

1. **单通道 `byte` 图像输入**：
   - `.mvtool` `<docu>` 限定 `Image` 为 `type="byte"`、`multichannel="false"`；传入多通道彩色图时，仅提取第 1 通道（红通道）计算灰度梯度；非 `byte` 图像（如 16 位/32 位浮点图）将触发 `Tool_State` 像素类型错误。
2. **仅接受圆形 `ROI`（多圆独立并行测量，非合并）**：
   - 与 `Measure_Row_Spacing` 强制单 `ROI` 不同，`Measure_Circle` 原生支持多圆形 `ROI`（以 `12 × N` 元组传入），逐圆执行测量并按原索引顺序输出 `N` 组结果（若 `ROI` 为空则输出空结果且 `Tool_State = [0; 确定]`）。
   - 若传入非圆形 `ROI`（如旋转矩形），全非法时报错 **`[100; 给定 ROI 的类型不受支持。该工具仅支持“圆形”类型的 ROI。]`**；若与有效圆形混传，仅忽略非法条目并给出警告 **`[1; 给定 ROI 的类型（ROI 编号：%1）不受支持。该工具仅支持“圆形”类型的 ROI。]`**（已在实验 8、9 实机证实）。
3. **`Edge_Transition`（由圆心向圆外判定）**：
   - 本工具的边缘极性始终定义在**从圆内部指向圆外部的径向方向**：
     - `light_to_dark`（默认，“亮到暗”）：圆内亮、圆外暗（如白底刹车盘上的透光圆孔）；
     - `dark_to_light`（“暗到亮”）：圆内暗、圆外亮（如金属零件中心的深孔）；
     - `any`（“任意”）：允许两种极性同时被检出。
4. **`Alignment_Data` 与 `Calibration_Data` 的正交分工**：
   - **`Alignment_Data`**（6 元 `hom_mat2d`）：在测量**前**对输入圆形 `ROI` 做像素仿射变换使测量区随动（`adapt_brightness` 实测变换后圆心与拟合结果仅差 `0.17 px / 0.38 px`）；
   - **`Calibration_Data`**（17 元相机标定/像素尺度数据）：在提取拟合**后**将像素中心与半径转换为世界坐标系（`X`、`Y`、`Radius` 与 `Circle[6..8]`）；`Radius_Tolerance` 与 `Edge_Width` 面板输入始终以**像素 `px`** 为单位。
5. **度量指标与容差语义**：
   - **`Radius_Tolerance`**（默认 `10` px，`[1, 150]`）：沿候选半径向内外搜索边缘带的容差范围；在 `easyTouch` 悬停搜寻阶段还决定允许拟合圆弧段半径与点击边缘处局部曲率半径之间的最大允许偏差（容差越小越倾向严格真圆，容差越大允许形状畸变圆）；
   - **`Minimum_Edge_Completeness`**（默认 `0.5`，`[0, 1]`）与 **`Edge_Completeness`**：沿 ROI 圆周检出有效边缘点占圆周支撑比例的下限门限与实际测得占比（低于阈值则判定未建立有效圆，如 `0.74 < 0.95` 时触发报错 `[3]`）；
   - **`Shape_Quality`**（`[0, 1]`）：圆形状拟合质量评分（越接近 `1` 表示越接近理想正圆；实测清晰工业圆孔及栅格圆通常在 `0.77–0.88` 区间，见下文第 6 节）；
   - **`Failed_Measurement`**（默认 `ignore`，可选 `-1` / `*` / 自定义字符串）：控制当某圆测量失败时，**5 项标量结果（`Radius`、`X`、`Y`、`Edge_Completeness`、`Shape_Quality`）** 返回空、`-1`、`*` 还是自定义占位文本，用于维持多圆阵列索引对齐。

#### 图 ②：原理图（由内向外径向极性与 `Alignment_Data` / `Calibration_Data` 正交分工）

```mermaid
flowchart LR
    ROI["圆形 ROI (12*N)"] --> ALN["测量前: Alignment_Data 刚体随动变换"]
    ALN --> RAD["径向扫描 (圆心 -> 圆外): light_to_dark / dark_to_light / any"]
    RAD --> TOL["搜索带宽 Radius_Tolerance (1..150 px) + 完整性 >= Min_Edge_Completeness"]
    TOL --> CAL["测量后: Calibration_Data 映射世界坐标 X/Y/Radius"]
```

---

### 2.4 算法流程推演与 `easyTouch` / `easyTouch+` 学习机制

结合 `Measure_Circle.mvtool` 中全部 7 个 `access="local"` 内部过程名、参数签名及实机黑盒行为，完整端到端执行与交互链条可整理为下图：

```mermaid
flowchart TD
    START["Measure_Circle_Init(ToolHandle) / _Info()"]
    MODE{"交互或配置入口"}

    subgraph EASYTOUCH["交互式 easyTouch / easyTouch+ 选圆链路"]
        MM["_MouseMoved(Image, X, Y, Edge_Transition, Alignment_Data)\n实时预览候选轮廓 CircleCont_Out"]
        MC["_MouseClicked(Image, X, Y, ROI, Radius_Tol, Edge_Width, Edge_Contrast, Edge_Transition, MinEdgeComp)"]
        CAND["_GetCircularContourAndEstimateParamsForEdges -> _GetAllContours / _ChooseOneContour\n+ _SearchContourCandidate 估算候选圆 (RowCan, ColCan, RadiusCan)"]
        POL["_GetPolarity 沿径向由内向外判定亮暗跳变\n若 Ctrl+点击 异极性圆 -> 自动融合 Edge_Transition='any'"]
        LEARN["_Learn 反推建议 Radius_Tolerance / Edge_Width / Edge_Contrast / MinEdgeCompleteness"]
        ROIOUT["追加(Ctrl)或替换生成 ROI_Out 与自适应参数"]
        MM --> MC --> CAND --> POL --> LEARN --> ROIOUT
    end

    DRAW["手动绘制 roi_circle 或上游连入 ROI\n触发 _UpdateParams(ToolHandle, UpdatedParameterName, ROI)"]

    START --> MODE
    MODE -- "鼠标悬停/点击圆边缘" --> MM
    MODE -- "手绘/连线/修改参数" --> DRAW

    subgraph EXEC["Measure_Circle 主执行链路"]
        PRE["校验单通道 byte 图像与圆形 ROI\n全非圆形->Tool_State=100; 混合->警告Tool_State=1并过滤"]
        ALIGN["应用 Alignment_Data 刚体变换每个圆形 ROI"]
        LOOP["按 ROI 循环调用 _ApplyMetrologyModel\n(推断 HALCON HMetrologyModel: AddMetrologyObjectCircleMeasure + ApplyMetrologyModel)"]
        ITER{"是否触发 _ApplyMetrologyModelIterative ?"}
        CHECK{"IsOkay == true 且 Edge_Completeness >= Minimum_Edge_Completeness ?"}
        CAL{"Calibration_Data 非空?"}
        WORLD["像素圆心与半径映射至世界坐标 (X, Y, Radius, Circle[6..8])"]
        PIXEL["保留像素坐标与 no_calib (Circle[6]='no_calib')"]
        FAIL["按 Failed_Measurement 填充标量槽位(ignore/-1/*/自定义)\nTool_State = [3; 无法为编号为 %1 的 ROI 找到合适的圆]"]

        PRE --> ALIGN --> LOOP --> ITER --> CHECK
        CHECK -- "是" --> CAL
        CHECK -- "否" --> FAIL
        CAL -- "是" --> WORLD
        CAL -- "否" --> PIXEL
    end

    ROIOUT --> PRE
    DRAW --> PRE
```

---

## 3. `.mvtool` 接口逆向、端口契约与时序分析

### 3.1 `Measure_Circle.mvtool` 全部 14 个过程签名全集

提取自 `D:\wt\MVTec\MERLIC-26.10\tools\Measure_Circle.mvtool`（共 **14** 个过程，所有 `<xb>` 均加密）：

| # | 过程名 | `access` | 精确参数签名（`io` / `ic` → `oo` / `oc`） | 核心职责（基于签名与实测推断） |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Measure_Circle` | `public`（无 `local`） | `io:(Image)` `ic:(ToolHandle, ROI, Calibration_Data, Alignment_Data, Radius_Tolerance, Edge_Contrast, Edge_Width, Edge_Transition, Minimum_Edge_Completeness, Failed_Measurement)` → `oo:(Used_Edges)` `oc:(Circle, Radius, X, Y, Edge_Completeness, Shape_Quality)` | **主测量过程**：校验 `byte` 图与圆形 ROI，循环拟合各圆，应用标定变换或失败填充规则并输出全部几何与质量指标。 |
| 2 | `Measure_Circle_Info` | `public` | `∅` → `oc:(Version, Configuration, Training)` | **元数据宣告**：声明版本、工具栏仅开放 `roi_circle`、默认折叠 `+` 项及禁用离线 `Training` 模式。 |
| 3 | `Measure_Circle_Init` | `public` | `ic:(ToolHandle)` → `∅` | **实例初始化**：初始化绑定的 `ToolHandle` 状态句柄。 |
| 4 | `Measure_Circle_MouseClicked` | `public` | `io:(Image)` `ic:(ToolHandle, MouseCoordinateX, MouseCoordinateY, MouseButton, ROI, Radius_Tolerance, Edge_Width, Edge_Contrast, Edge_Transition, Minimum_Edge_Completeness, Alignment_Data)` → `oc:(Radius_Tolerance_Out, Edge_Width_Out, Edge_Contrast_Out, Edge_Transition_Out, Minimum_Edge_Completeness_Out, ROI_Out)` | **`easyTouch`/`easyTouch+` 点击确认回调**：接收已有 `ROI` 与 5 项当前参数；普通点击替换、按 `Ctrl` 累加，并输出更新后的参数与 `ROI_Out`。 |
| 5 | `Measure_Circle_MouseMoved` | `public` | `io:(Image)` `ic:(ToolHandle, MouseCoordinateX, MouseCoordinateY, MouseButton, Edge_Transition, Alignment_Data)` → `oo:(CircleCont_Out)` | **`easyTouch` 悬停预览回调**：接收当前 `Edge_Transition` 与鼠标位置，在图上实时生成候选圆预览 XLD `CircleCont_Out`。 |
| 6 | `Measure_Circle_SearchContourCandidate` | `public`（未标 `local`） | `io:(ImageReduced)` `ic:(ToolHandle, RowPos, ColPos)` → `oo:(RoughCircle)` `oc:(IsOkay, RowCan, ColCan, RadiusCan, StartPhi, EndPhi, PointOrder)` | **候选圆弧提取**：在局部裁剪图 `ImageReduced` 的光标 `(RowPos, ColPos)` 附近搜寻圆弧，输出粗圆 `RoughCircle` 及圆弧极角起止与点序。 |
| 7 | `Measure_Circle_UpdateParams` | `public` | `ic:(ToolHandle, UpdatedParameterName, ROI)` → `oc:(ROI_Out)` | **参数联动更新**：当 `ROI` 或参数被手动修改时由宿主触发规范化更新。 |
| 8 | `Measure_Circle_ApplyMetrologyModel` | `local` | `io:(Image)` `ic:(ToolHandle, RowCan, ColCan, RadiusCan, Radius_Tolerance, Edge_Width, Edge_Contrast, Edge_Transition, ScoreMin, ScoreMax, CamParam, Pose, AngleRange)` → `oo:(Circle, UsedEdges)` `oc:(CircleRow, CircleColumn, CircleRadius, Edge_Completeness, Shape_Quality, CircleCalib, UsedContrast, IsOkay)` | **Metrology 单圆内核**：以候选圆参数、内外相机参数 `(CamParam, Pose)`、角度范围 `AngleRange` 与分数上下界 `(ScoreMin, ScoreMax)` 执行 2D Metrology 测量。 |
| 9 | `Measure_Circle_ApplyMetrologyModelIterative` | `local` | `io:(Image)` `ic:(ToolHandle, MetrologyHandle, Index, Edge_TRansition, ScoreMin, ScoreMax)` → `oo:(UsedEdges)` `oc:(CircleRow, CircleColumn, CircleRadius, Edge_Completeness, Shape_Quality, ActualContrast, Succeeded)` | **迭代参数拟合器**：对指定 `MetrologyHandle` 与对象 `Index` 迭代测试阈值并返回实际对比度 `ActualContrast`（注意原参数拼写 `Edge_TRansition`）。 |
| 10 | `Measure_Circle_ChooseOneContour` | `local` | `io:(AllContours)` `ic:(ToolHandle, RowPos, ColPos)` → `oo:(SelectedContour)` | **轮廓选择**：从多条提取出的 XLD 轮廓中选择距鼠标 `(RowPos, ColPos)` 最近/匹配度最高的一条 `SelectedContour`。 |
| 11 | `Measure_Circle_GetAllContours` | `local` | `io:(ImageReduced)` `ic:(ToolHandle, Sigma, Low, High)` → `oo:(SelectedXLD)` | **全亚像素轮廓提取**：以估算的高斯尺度 `Sigma` 与双阈值 `(Low, High)` 调用亚像素边缘提取（`EdgesSubPix`）。 |
| 12 | `Measure_Circle_GetCircularContourAndEstimateParamsForEdges` | `local` | `io:(ImageReduced)` `ic:(ToolHandle, RowPos, ColPos)` → `oo:(SelectedContour)` `oc:(Sigma, Low, High, Succeeded)` | **自适应边缘参数估算**：在光标周边自适应估算出 `EdgesSubPix` 所需 `(Sigma, Low, High)` 并返回目标圆形轮廓。 |
| 13 | `Measure_Circle_GetPolarity` | `local` | `io:(Image)` `ic:(ToolHandle, RowCan, ColCan, RadiusCan, StartPhiTmp, EndPhiTmp, PointOrder)` → `oc:(Edge_Transition, IsOkay)` | **由内向外极性判别**：沿候选圆内外法向采样灰度差，判定 `light_to_dark` 或 `dark_to_light`。 |
| 14 | `Measure_Circle_Learn` | `local` | `io:(Image)` `ic:(ToolHandle, RowPos, ColPos)` → `oo:(RoughCircle)` `oc:(RowCan, ColCan, RadiusCan, Radius_Tolerance, Edge_Width, Edge_Contrast, Edge_Transition, ActualScore, FoundCircle)` | **单点 `easyTouch` 一键学参封装**：串联候选搜寻、极性与 Metrology 验证，直接产出整组建议参数与 `FoundCircle`。 |

---

### 3.2 输入参数与输出结果全矩阵（`.mvtool` `<docu>` vs Creator 实机布局）

#### （1）输入与控制参数（`parameter_group="execute"`）

| Creator 默认可见位置 | 端口名（中/英） | `sem_type` & 允许类型 | `.mvtool` 默认值与数值区间 | 说明与实测细节 |
| :--- | :--- | :--- | :--- | :--- |
| **左上基本可见** | `Image`（图像） | `image` (`byte`) | `multichannel="false"`、`multivalue="false"` | 单通道字节图；彩色图自动只取第 1 通道（红通道）。 |
| **左上 `+` 隐藏** | `ROI` | `roi` (`integer, real, string[]`) | 空 | 支持 1 个或多个 `circle` 12 元组；手绘只开放 `roi_circle`。 |
| **左上 `+` 隐藏** | `Calibration_Data`（标定数据） | `calib_data` (`integer`) | 空 | 接入 `Calibrate_Camera` / `Determine_Pixel_Size` 输出的标定元组后，结果转为物理单位。 |
| **左上 `+` 隐藏** | `Alignment_Data`（对齐数据） | `hom_mat2d` (`integer, real[]`) | 单位矩阵 `[1,0,0,0,1,0]` | 在测圆前对输入 `ROI` 施加刚体仿射变换随动。 |
| **左上 `+` 隐藏** | `Radius_Tolerance`（半径容差） | `number` (`integer, real`) | 默认 `10` px（`[1.0, 150.0]`） | 容许圆弧半径偏离度（px）；`easyTouch` 自动学参可将其改写为浮点（如 `6.835`、`5.0`）。 |
| **左上基本可见** | `Edge_Contrast`（边缘对比度） | `grayval` (`integer, real`) | 默认 `20`（`[1.0, 255.0]`） | 边缘最小灰度对比度；`easyTouch` 自动标定可写入浮点（如 `10.5`、`31.5`、`65.8`）。 |
| **左上基本可见** | `Edge_Width`（边缘宽度） | `extent` (`real`) | 默认 `1` px（`[0.0, 20.0]`） | 边缘过渡带宽（高斯平滑相关参数）；支持连续浮点（如 `1.5559055`、`3.2`）。 |
| **左上基本可见** | `Edge_Transition`（边缘变换） | `string` | 默认 `light_to_dark`（`light_to_dark` / `dark_to_light` / `any`） | **由内向外**的灰度极性方向；`easyTouch+` 混选相反极性圆时自动切为 `any`。 |
| **左上 `+` 隐藏** | `Minimum_Edge_Completeness`（最小边缘完整性） | `number` (`integer, real`) | 默认 `0.5`（`[0.0, 1.0]`） | 圆周有效支撑边缘比例下限；`easyTouch` 通常标定至 `0.9` 等阈值。 |
| **左上 `+` 隐藏** | `Failed_Measurement`（测量失败） | `string` | 默认 `ignore`（预置 `ignore` / `-1` / `*`，支持自定义） | 控制失败圆在 5 项标量结果中的占位值。 |
| **内部透传** | `ToolHandle` | `tool_handle` (`integer`) | 宿主维护 | 实例句柄，不在画布显示。 |

> **界面分组实证注记**：在默认模板下（如图 3 上 `creator_calib_ref_circle.png`），Creator 顶部基本可见参数仅包含 **`图像`、`边缘对比度`、`边缘宽度`、`边缘变换`**（若在各示例工程中被作者手动点亮，如 `adapt_brightness` 显露了 `测量失败`、`determine_circle_quality` 显露了 `最小边缘完整性`，则 XML 中对应参数标为 `hidden="false"`）；这与官方手册将 `ROI`、`Calibration_Data`、`Alignment_Data`、`Radius_Tolerance`、`Minimum_Edge_Completeness`、`Failed_Measurement` 列为“Additional Parameters”**完全一致**。

#### （2）输出结果与宿主字段

| Creator 默认可见 | 结果名（中/英） | `sem_type` & 类型 | 含义与多圆/失效行为 |
| :---: | :--- | :--- | :--- |
| **否（`+`）** | `Used_Edges`（已使用边缘） | `xld` (`oo`, `multivalue`) | 实际参与拟合的亚像素边缘 XLD 轮廓。 |
| **是** | `Circle`（圆形） | `roi` (`integer, real, string[]`) | 测得的圆形 `ROI`（每个圆 12 元素，共 $12N$）；某圆失败时该圆不生成有效圆形对象。 |
| **是** | `Radius`（半径） | `any` (`integer, real, string[]`) | 圆半径（`px` 或世界单位）；多圆按顺序返回数组；失败圆依 `Failed_Measurement` 占位。 |
| **否（`+`）** | `X` | `any` (`integer, real, string[]`) | 圆心 X 坐标（像素列或世界 X）；失败圆依 `Failed_Measurement` 占位。 |
| **否（`+`）** | `Y` | `any` (`integer, real, string[]`) | 圆心 Y 坐标（像素行或世界 Y）；失败圆依 `Failed_Measurement` 占位。 |
| **否（`+`）** | `Edge_Completeness`（边缘完整性） | `any` (`integer, real, string[]`) | 实际检出圆周边缘占比 `[0, 1]`；失败圆依 `Failed_Measurement` 占位。 |
| **是** | `Shape_Quality`（形状质量） | `any` (`integer, real, string[]`) | 圆形度/形状拟合质量 `[0, 1]`；失败圆依 `Failed_Measurement` 占位。 |
| **否（`+`）** | `Processing_Time`（处理时间） | `profiling` (`double`) | 宿主记录的单次执行耗时（ms）。 |
| **是** | `Tool_State`（工具状态） | `tool_state` | `[0; 确定]` 正常、`[1; ...]` 混合非法 ROI 警告、`[3; 无法为编号为 %1 的 ROI 找到合适的圆]`、`[100; 给定 ROI 的类型不受支持...]`。 |

#### （3）`Circle` 12 元组结构实测解码（对比未标定 vs 已标定）

提取自 `adapt_brightness_for_measuring.mvapp`（未标定）与 `measure_distance_segment_circle_calibrated.mvapp` `[115]`（已标定）：

| 索引 | 未标定实测值（`adapt_brightness`） | 已标定实测值（`calib [115]`） | 字段语义与精度验证结论 |
| :---: | :--- | :--- | :--- |
| `[0]` | `'circle'` | `'circle'` | ROI 类型标识 |
| `[1]` | `529.9551045235041` | `201.2576492108725` | 像素行坐标 **`row_px`**（精确等于未标定 `Y`） |
| `[2]` | `610.4717696384932` | `213.9476386389052` | 像素列坐标 **`col_px`**（精确等于未标定 `X`） |
| `[3]` | `54.03141902739817` | `11.26816503251523` | 像素半径 **`radius_px`**（精确等于未标定 `Radius`） |
| `[4]` | `0` | `0` | 输出方向角字段 `phi`（输入手绘 ROI 中常保留 `row` 副本） |
| `[5]` | `-1` | `-1` | 圆形 ROI 占位字段 |
| `[6]` | `'no_calib'` | `18.04058228441135` | 标定世界坐标 **`Y_world`**（精确等于已标定 `Y`，未标定时为 `'no_calib'`） |
| `[7]` | `-1` | `-37.44007422552405` | 标定世界坐标 **`X_world`**（精确等于已标定 `X`，未标定时为 `-1`） |
| `[8]` | `-1` | `1.787234702217309` | 标定世界半径 **`Radius_world`**（精确等于已标定 `Radius`） |
| `[9]` | `-1` | `0` | 标定后 `phi_world` |
| `[10]` | `-1` | `-1` | 保留占位字段 |
| `[11]` | `'6D21EBA2C3AD...'` | `'EDBB6616123F...'` | 宿主分配的 128 字符/UUID 唯一标识 |

---

### 3.3 宿主与 `Measure_Circle.mvtool` 全生命周期交互时序图 (`sequenceDiagram`)

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者 / 运行态触发
    participant Creator as merlic_creator.exe (Qt6 + HDevEngine)
    participant Tool as Measure_Circle.mvtool
    participant Core as MERLICHelper / ToolShares / HALCON
    participant Down as 下游节点 (如 Fit_Circle / Evaluate_Expression)

    Note over User,Down: 阶段 A：加载工具与面板初始化
    Creator->>Tool: Measure_Circle_Info()
    Tool-->>Creator: Version, Configuration(仅启用 roi_circle, 折叠附加端口), Training=false
    Creator->>Tool: Measure_Circle_Init(ToolHandle)
    Tool-->>Creator: 初始化工具句柄上下文

    Note over User,Down: 阶段 B：easyTouch 与 easyTouch+ (Ctrl) 交互选圆
    User->>Creator: 将鼠标悬停到圆边缘
    Creator->>Tool: _MouseMoved(Image, ToolHandle, X, Y, Button, Edge_Transition, Alignment_Data)
    Tool-->>Creator: CircleCont_Out (实时圆轮廓预览)
    User->>Creator: 左键单击第 1 个圆
    Creator->>Tool: _MouseClicked(Image, X, Y, ROI=[], ...)
    Tool->>Tool: _Learn -> _SearchContourCandidate + _GetPolarity + _ApplyMetrologyModel
    Tool-->>Creator: ROI_Out(1圆) + Radius_Tolerance_Out + Edge_Contrast_Out + Edge_Width_Out + Edge_Transition_Out + MinEdgeComp_Out

    opt 用户按住 Ctrl 键点击更多圆形 (easyTouch+)
        User->>Creator: Ctrl + 悬停并单击第 2 个圆 (如同极性或反极性圆)
        Creator->>Tool: _MouseClicked(Image, X, Y, ROI=[圆1], ...)
        Tool->>Tool: 校验新圆极性与对比度；若极性相反则提示并合并为 "any"
        Tool-->>Creator: ROI_Out([圆1, 圆2]) + 融合后的边缘参数
    end

    Note over User,Down: 阶段 C：运行期批量测圆与下游传输
    loop 每帧运行
        User->>Creator: 触发执行，传入 Image、可选 Alignment_Data / Calibration_Data
        Creator->>Tool: Measure_Circle(Image, ToolHandle, ROI, ...)
        Tool->>Core: 提取第 1 通道 + 校验圆形 ROI + 应用 Alignment_Data
        Tool->>Core: 逐圆执行 Metrology 拟合 (HMetrologyModel)
        opt Calibration_Data 非空
            Tool->>Core: 像素结果 (Row, Col, R) -> 世界平面坐标 (Y, X, Radius)
        end
        Tool-->>Creator: Circle, Used_Edges, Radius, X, Y, Edge_Completeness, Shape_Quality, Tool_State
        Creator->>Down: 传递 Circle / Radius 等元组及 Default_Trigger
    end
```

---

## 4. `easyTouch+` 与多圆形扩展机制分析（实机对比验证）

在 [`EasyTouch 交互与渲染机制深度解析`](../../../../通用/EasyTouch交互与渲染机制深度解析.md) 中，`Measure_Circle` 归属于 **“一、`easyTouch+` 多选支持型（测量 6 工具之一）”**，其底层接口设计解释了它与仅支持单选的 `Measure_Row_Spacing` 的本质区别：

| 对比维度 | `Measure_Circle`（`easyTouch+` 多选支持型） | `Measure_Row_Spacing`（仅单选 `easyTouch` 型） |
| :--- | :--- | :--- |
| **`_MouseClicked` 是否接收现有 `ROI`** | **是**（接收 `ROI`，返回合并追加后的 `ROI_Out`） | **否**（不接收旧 `ROI`，每次点击覆盖生成唯一 `ROI_Out`） |
| **按住 `Ctrl` 点击行为** | 在 `ROI` 中累加追加新圆，并动态**合并放宽** 5 项参数 | 弹出警告：`easyTouch+ 不支持本工具` |
| **`_MouseMoved` 传参差异** | 传入当前 `Edge_Transition` 以辅助判断候选极性一致性 | 传入 `Object_Width_Tolerance` 以推算整排重复矩形框 |
| **主执行支持多 ROI 策略** | 原生循环测量全部有效圆形 `ROI`，按序输出多元素元组 | `Me_allow_only_one_roi` 强行截断仅留最后一个矩形并报 `[1]` |

#### 实机 `easyTouch` 与 `easyTouch+` 实证截图对比：

![easyTouch 单击刹车盘首孔自动标定全组参数](./images/creator_easytouch_selected.png)

![easyTouch+ Ctrl+单击同极性累加 3 个圆孔](./images/creator_easytouch_plus_multi.png)

![easyTouch+ Ctrl+单击加入反极性黑圆后 Edge_Transition 自动切换为“任意”](./images/creator_easytouch_plus_opposite_added.png)

从上面 3 张连续实机实验截图直接观测到以下机制：
1. **单次 `easyTouch` 全参数自适应重写**（左 1 图）：初始默认参数为 `Radius_Tolerance=10.0`、`Edge_Contrast=20.0`、`Edge_Width=1.0`、`Edge_Transition=亮到暗`、`Minimum_Edge_Completeness=0.5`；点击首个刹车盘圆孔边缘后，`Measure_Circle_MouseClicked` 一次性将全部 5 项参数更新为 **`6.835` / `65.8` / `2.73` / `亮到暗` / `0.9`**，并测得 `Radius=14.2...`、`Edge_Completeness=1.0`、`Shape_Quality=0.87`。
2. **`easyTouch+` 同极性多圆累加**（中图）：按住 `Ctrl` 连续点击第 2、第 3 个同类圆孔后，`ROI` 顺利累加至 3 个（两个紫色已确认圆 + 1 个蓝色当前高亮圆），全部结果转为长度 3 的元组数组，同时维持 `亮到暗` 极性与共同的拟合参数包络。
3. **`easyTouch+` 异极性圆自动融合**（右图）：在自建对比图像中（左圆亮内暗外 `light_to_dark`，右圆暗内亮外 `dark_to_light`），先单击左圆习得 `边缘变换 = 亮到暗`（`Radius_Tolerance=5.0, Edge_Contrast=32.2, Edge_Width=1.0, MinEdgeComp=0.9`）；随后按住 `Ctrl` 单击右侧黑圆，**两圆均被保留并测出（`半径=[80..., 80...]`，`边缘完整性=[1.0; 1.0]`），且顶部 `边缘变换` 自动由 `亮到暗` 切换为 `任意`（`any`）**——与手册描述完全吻合；`.qm` 中亦保留了相应的状态提示串：`注意：此圆与之前的训练圆具有相反的属性`。

---

## 5. 官方示例工程深度拆解

以下汇总全部 3 个官方标准 `.mvapp` 与 1 个容器可观测性变体（解析自各自的 `merlic_program.xml`）：

| 示例工程 | 上游/下游拓扑 | `Measure_Circle` 实测配置 (`Contrast` / `Width` / `Transition` / `RadiusTol` / `MinComp`) | 实测输出结果与工程设计要点 |
| :--- | :--- | :--- | :--- |
| **`adapt_brightness_for_measuring.mvapp`** | `Acquire` $\to$ `Rotate_Image` $\to$ `Determine_Alignment_With_Matching` (`Alignment_Data`) + `Branch` (`Adapt_Brightness` $\times 2$) $\to$ **`Measure_Circle [7]`** $\to$ `Branch` / `Evaluate_Expression` | `10.5` / `3.2` / `dark_to_light` / `8` / `0.61666667`（未标定，`Failed_Measurement=ignore`） | `Radius=54.031419` px、`X=610.47177`、`Y=529.9551`、`Edge_Completeness=0.74`、`Shape_Quality=0.77`。<br>**工程技巧**：先依据图像平均亮度选择是否提亮后再测圆，并利用 `Branch_On_Condition` 检测 `Radius` 是否非空、无圆时由 `Evaluate_Expression` 返回友好告警文本。 |
| **`determine_circle_quality.mvapp`** | `Acquire` $\to$ `Determine_Alignment_With_Matching` (`Alignment_Data`) $\to$ **`Measure_Circle [98]`** (`Circle`) $\to$ `Fit_Circle [99]` (`Score`) $\to$ `Evaluate_Expression [100]` | `11.2` / `1.5559055` / `light_to_dark` / `5` / `0.9`（未标定，含 **16** 个圆形 ROI） | 16 孔 `Radius` 均值 `14.2400` px（范围 `[14.1893, 14.2926]`）、`Shape_Quality` 均值 `0.8594`（范围 `[0.83, 0.88]`）、`Edge_Completeness` 全为 `1.0`。<br>**工程技巧**：将 `Measure_Circle.Circle`（16 个子圆圆心）直接喂入 `Fit_Circle.Points` 拟合分度圆并评估孔组位置度。 |
| **`measure_distance_segment_circle_calibrated.mvapp`** | **双实例接力**：`Acquire` $\to$ `Determine_Alignment_With_Straight_Border` $\to$ **`Measure_Circle [113]`** (`Circle`) $\to$ `Determine_Pixel_Size [114]` (`Calibration_Data`) $\to$ **`Measure_Circle [115]`** + `Measure_Longest_Edge_Segment [116]` $\to$ `Measure_Circle_To_Segment [117]` | **`[113]`**：`37.8` / `1.5` / `light_to_dark` / `10` / `0.9`（无标定）<br>**`[115]`**：`31.5` / `2` / `light_to_dark` / `10` / `0.9`（接 `Calibration_Data`） | **`[113]`**：`Radius=15.762012` px $\implies$ `Determine_Pixel_Size` 算得像素尺寸 `0.15860919 mm/px`（对应已知参考孔直径 `5.0000000000 mm`）；<br>**`[115]`**：自动换算为 `Radius=1.7872347 mm`、`X=-37.440074 mm`、`Y=18.040582 mm`（像素 `11.268165 px` 换算误差 `< 1.6e-7`）。 |
| `containers/observability/.../observability_measure_distance_segment_circle_calibrated.mvapp` | 与上方工程同构，仅将 `Acquire_Image_From_File` 替换为 `Image_Source [10]` | **`[12]`、`[14]`** 参数与 `[113]`、`[115]` 完全相同，XML 内无缓存运行态输出（作为容器可观测性遥测示例模板）。 | 验证相同参数组可无缝迁移到基于 `Image_Source` 的生产部署 / Observability 容器流水线。 |

---

## 6. 实证结论汇总：底层算子能力推演与官方手册核对

### 6.1 底层算子能力映射（基于导出表、过程名与实测表现）

| 能力模块 | `.mvtool` 关联过程 / 实测现象 | 已实证存在的 HALCON 导出原语（`halconcpp.dll` / `halcon.dll`） |
| :--- | :--- | :--- |
| **主圆拟合与边缘完整度度量** | `_ApplyMetrologyModel` / `_ApplyMetrologyModelIterative`；支持 `Radius_Tolerance` 搜索带与圆孔/缺口完整性筛选；`Used_Edges` 输出实际参与拟合轮廓 | `HMetrologyModel::AddMetrologyObjectCircleMeasure`、`SetMetrologyModelParam`、`SetMetrologyObjectParam`、`ApplyMetrologyModel`、`GetMetrologyObjectResult`、`GetMetrologyObjectResultContour`、`GetMetrologyObjectMeasures` |
| **`easyTouch` 候选轮廓提取与估算** | `_GetCircularContourAndEstimateParamsForEdges(ImageReduced, RowPos, ColPos -> Sigma, Low, High)`、`_GetAllContours`、`_SearchContourCandidate` | `HImage::EdgesSubPix`（`IPEdgesSubPix`）、`HXLDCont::FitCircleContourXld`（`HXLDFitCircle` / `HFitCircleGeometric` / `HDistCircleXLD` / `HXLDGenCircle`） |
| **多圆 / 异常 ROI 校验与过滤** | 全矩形报 `[100]`、混合 `[矩形, 圆]` 报 `[1]` 并只执行圆；多圆局部失败按索引保留 `-1.0` | `MERLICHelper.hdpl`（`Me_get_roi_regions`、`Me_get_circle`、`Me_insert_circle`） + `ToolShares.hdpl`（`MeShares_check_for_unsupported_roi`） |

### 6.2 官方手册（`measure_circle.html`）与 `.mvtool` / 实机一致性核对

| 核对条目 | 官方手册描述 | 实机 / `.mvtool` / `.mvapp` 实证结论 |
| :--- | :--- | :--- |
| **可见参数与隐藏参数分组** | 基本参数 4 项（`Image`, `Edge_Contrast`, `Edge_Width`, `Edge_Transition`），其他参数 6 项（`ROI`, `Calibration_Data`, `Alignment_Data`, `Radius_Tolerance`, `Minimum_Edge_Completeness`, `Failed_Measurement`） | **完全一致**：默认创建或精简状态下仅显示该 4 项基本参数与 4 项基本结果，其余折叠在 `+` 下（示例工程中作者显式取消了部分项的隐藏属性）。 |
| **`Failed_Measurement` 对下游算术节点的影响** | 说明可填 `ignore` / `-1` / `*` 或任意数字/字符串 | **实测重要工程风险**：当 `Failed_Measurement = '*'` 或自定义字符串（如 `'NO_CIRCLE'`）时，`Radius` 返回文本串，虽本端口支持 `mixed_type`，但会令下游直接引用 `Radius` 做乘法/阈值的 **`Evaluate_Expression` 节点报错标红 `×`**；若下游有数学表达式，应保持 **`ignore`**（配合 `isempty`/`|Radius|` 判断）或数值 **`-1`**。 |
| **`Shape_Quality` 真实数值表现** | 称 `1` 代表完美正圆 | 实测对 `PIL.ImageDraw` 生成的规则栅格圆及清晰工业圆孔，`Shape_Quality` 通常位于 **`0.84–0.88`**，在有边缘噪点或铸件毛刺时约为 `0.77`；工程阈值设定不应盲目设为 `> 0.95`，应依据实拍良品的分布区间标定。 |
| **与标定协同的混合 ROI 校验** | 未详述与下游几何工具标定混用报错 | 实测当断开上游 `[115]` 的 `Calibration_Data` 后，下游仍连有 `Calibration_Data` 的 `Measure_Circle_To_Segment` 立即报红失效（对应 `.qm` 中 `已标定的 ROI 和未标定的 ROI 混合错误`）。 |

---

## 7. 实机实验矩阵、排错指南与工程最佳实践

### 7.1 `merlic_creator.exe` 实机边界与错误对照实验矩阵

| # | 实验场景 | 构造方式 | 实测 `Tool_State` | 实测输出与下游表现 |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **断开标定数据（像素退化）** | 基于 `measure_distance_segment_circle_calibrated`，断开 `[115]` 的 `Calibration_Data` | `[0; 确定]`<br>(`1.34 ms`) | `[115]` 仍正常测出，但 `Radius=11.268165`、`X=213.94764`、`Y=201.25765` 退化为纯像素 `px`；下游已标定 `Measure_Circle_To_Segment` 报红 `×`。 |
| **2** | **极性设置反转（`ignore`）** | 基于 `adapt_brightness`，将 `Edge_Transition` 从 `dark_to_light` 改为 `light_to_dark` | **`[3; 无法为编号为 1 的 ROI 找到合适的圆]`**<br>(`3.90 ms`) | 节点报红 `×`，`Circle` / `Used_Edges` / 5 项标量结果均返回空。 |
| **3** | **通用极性 `any`** | 基于 `adapt_brightness`，将 `Edge_Transition` 改为 `任意`（`any`） | `[0; 确定]`<br>(`5.14 ms`) | 准确测出同一内孔圆（`54.031419, 610.47177, 529.9551, 0.74, 0.77`），说明 `any` 可兼容单向圆并保留等价测量精度。 |
| **4** | **失效占位 `-1` vs `*`** | 将 `adapt_brightness` 的 `Edge_Contrast` 设至 `255`，分别令 `Failed_Measurement = -1` 与 `*` | **`[3; 无法为编号为 1 的 ROI 找到合适的圆]`**<br>(`1.01 / 1.44 ms`) | **`-1`**：5 项标量输出全为 **`-1.0`**，下游 `Diameter` 计算 `-2.0` 不崩塌；<br>**`*`**：5 项标量全为 **`*`**，下游 **`Diameter` 评估表达式直接报红 `×`**。 |
| **5** | **完整性拒收 + 自定义文本** | `adapt_brightness` 实测 `Edge_Completeness=0.74`，令 `Minimum_Edge_Completeness=0.95`、`Failed_Measurement='NO_CIRCLE'` | **`[3; 无法为编号为 1 的 ROI 找到合适的圆]`**<br>(`4.19 ms`) | 因 `0.74 < 0.95` 被拒收，5 项标量全部准确返回自定义字符串 **`NO_CIRCLE`**（证明支持任意文本而非仅限下拉预设 3 项）。 |
| **6** | **16 圆中首圆失效（部分失败对齐）** | 基于 `determine_circle_quality`，将 Hole 0 移至 `(50, 50)` 空白区并设 `Failed_Measurement = -1` | **`[3; 无法为编号为 1 的 ROI 找到合适的圆]`**<br>(`17.01 ms`) | **`Radius=[-1.0; 14.2809...]`、`X=[-1.0; 808.089...]`、`Y=[-1.0; 140.110...]`、`Edge_Completeness=[-1.0; 1.0; ...]`、`Shape_Quality=[-1.0; 0.86; ...]`** —— 仅索引 0 填充 `-1.0`，其余 15 个圆正常测出并按槽位对齐！ |
| **7** | **纯矩形 `ROI`（非法类型）** | 将 `adapt_brightness` 的 `ROI` 替换为 1 个旋转矩形 `rectangle` ROI | **`[100; 给定 ROI 的类型不受支持。该工具仅支持“圆形”类型的 ROI。]`**<br>(`0.39 ms`) | 直接阻断执行并报错误码 **`100`**，所有输出为空。 |
| **8** | **混合 `[矩形, 圆形]` `ROI`** | 在 `ROI` 中同时放入第 1 条 `rectangle` 与第 2 条合法 `circle` | **`[1; 给定 ROI 的类型（ROI 编号：1）不受支持。该工具仅支持“圆形”类型的 ROI。]`**<br>(`1.99 ms`) | 节点挂黄色警告 `⚠`（状态码 `1`），自动忽略第 1 条矩形并**继续测出第 2 条圆形的完整结果（`54.031419`）**。 |

#### 7.1.1 实景截图对照

**#1 断开标定数据（像素退化）**：断开 `Calibration_Data` 后退化为像素输出，并引起下游混标定报错。

![断开 Calibration_Data 后退化为像素输出并引起下游混标定报错](./images/exp_uncalibrated.png)

**#2 极性设置反转（`ignore`）**：极性设为亮到暗与内孔不匹配，报错码 `3`。

![极性设为亮到暗与内孔不匹配报错 3](./images/exp_polarity_mismatch.png)

**#3 通用极性 `any`**：极性改为 `任意` 时仍稳定测出同一内孔圆。

![极性改为任意时仍稳定测出同一圆](./images/exp_polarity_any.png)

**#4a 失效占位 `-1`**：`Failed_Measurement` 设为 `-1` 时 5 项标量全为 `-1.0`，下游表达式计算不报错。

![Failed_Measurement 设为 -1 时下游表达式不报错](./images/exp_failed_minus1.png)

**#4b 失效占位 `*`**：`Failed_Measurement` 设为 `*` 时因返回字符串导致下游表达式标红 `×`。

![Failed_Measurement 设为 * 时下游表达式因字符串标红](./images/exp_failed_star.png)

**#5 完整性拒收 + 自定义文本**：高最小边缘完整性阈值拒收并返回自定义失败文本 `NO_CIRCLE`。

![高最小边缘完整性拒收并返回自定义失败文本 NO_CIRCLE](./images/exp_completeness_reject.png)

**#6 16 圆中首圆失效（部分失败对齐）**：多圆测量时首圆失效按槽填充 `-1.0`，其余 15 圆正常输出并保持对齐。

![多圆测量时首圆失效按槽填充 -1.0 且其余 15 圆正常输出](./images/exp_multi_partial_fail.png)

**#7 纯矩形 `ROI`（非法类型）**：传入不支持的矩形 ROI 时报错码 `100` 并阻断执行。

![传入不支持的矩形 ROI 时报错 100](./images/exp_unsupported_roi.png)

**#8 混合 `[矩形, 圆形]` `ROI`**：混合矩形与圆形 ROI 时发出黄色警告 `1` 并继续测出有效圆。

![混合矩形与圆形 ROI 时发出警告 1 并继续测出有效圆](./images/exp_mixed_roi.png)

---

### 7.2 常见 `Tool_State` 排错表（核验自 `tools_zh_CN.qm` 与实机）与最佳实践

1. **`Tool_State` 核心错误/警告排查**：
   - **`[1]` `给定 ROI 的类型（ROI 编号：%1）不受支持。该工具仅支持“圆形”类型的 ROI。`**：上游混入了多种几何 ROI；可用属性/类型过滤后再连入，或清理手绘非法 ROI。
   - **`[100]` `给定 ROI 的类型不受支持。该工具仅支持“圆形”类型的 ROI。`**：所有输入 ROI 均非圆形（或与当前仅支持圆的约束冲突）。
   - **`[3]` `无法为编号为 %1 的 ROI 找到合适的圆`**：重点按“**极性 $\to$ 完整性 $\to$ 对比度 $\to$ 半径容差**”顺序排查：
     1. 检查圆内到圆外灰度方向是否与 `Edge_Transition`（`light_to_dark` / `dark_to_light`）匹配；
     2. 检查圆弧被遮挡/缺口时 `Edge_Completeness` 是否低于 `Minimum_Edge_Completeness`；
     3. 确认 `Edge_Contrast` 未高于实际梯度，以及偏心/变形圆是否需要适当放大 `Radius_Tolerance`（搜索带宽度）。
   - **下游 `Evaluate_Expression` 或几何工具报错**：检查是否混用了已标定与未标定 `Circle`（`已标定的 ROI 和未标定的 ROI 混合错误`），以及 `Failed_Measurement` 是否用了 `'*'`/字符串导致算术运算崩溃。

2. **工程最佳实践**：
   - **批量多圆检测必须关注 `Failed_Measurement` 槽位对齐**：当用 `Measure_Circle` 同时测 16 个圆孔并与 CAD 模板索引一一比对时，推荐将 `Failed_Measurement` 设为 `-1`（或明确哨兵值），避免默认 `ignore` 造成某孔缺损时后续索引错位或数组长度缩水。
   - **用“已知标准圆 + `Determine_Pixel_Size`”建立无标定板现场尺度**：若工况无空间视角畸变（如远心镜头），可像 `measure_distance_segment_circle_calibrated.mvapp` 一样用一个已知物理直径的标准孔（`Measure_Circle` $\to$ `Determine_Pixel_Size`）动态标定像素当量，直接赋予下游测量圆物理毫米级坐标与半径。
   - **混测异极性同心/相邻圆善用 `easyTouch+` 与 `any`**：当同一视野既要测亮孔（`亮到暗`）又要测暗柱（`暗到亮`）时，无需强行拆分成两个工具节点，直接用 `Ctrl + 单击`（`easyTouch+`）选中即可自动合并为 `any`；但若两者对比度差异悬殊且周边存在干扰杂边，仍建议按极性拆分成两个独立 `Measure_Circle` 节点以获得更高抗干扰性。

---

## 8. 阶段 A6 审核校验与手册对账表 `[观测事实]`

| 核对维度 | 真值 / 核验结果 | 对账说明 |
| :--- | :--- | :--- |
| **示例命中计数** | **`4 / 37`**（含 `observability_measure_distance_segment_circle_calibrated.mvapp`） | 双语手册仅列 `3` 份，漏列容器观测变体 |
| **异机旧路径清理** | `D:\wt\MVTec\MERLIC-26.10\tools\Measure_Circle.mvtool` | 清理 `1` 处异机 E 盘旧路径 |
| **REA 复用与 26.10 RN** | `4/4` `.mvapp` 均已保留（`ev_c6157ffb...` / `ev_9b3386cc...` / `ev_62fe969f...` / `ev_77651663...`） | `26.10.0` `release_notes.html` **`0`** 处专项提及；`.qm` `23` 条 |
| **内部拼写保留** | `_ApplyMetrologyModelIterative` 参数原名 `Edge_TRansition` | 原厂 XML 大小写笔误 |
