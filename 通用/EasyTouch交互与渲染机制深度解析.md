# MERLIC 26.10 EasyTouch 交互与渲染机制深度解析

> **关联工具深度解析导航**（均支持点击跳转对应机制细节）：
> 1. [`匹配族工具关联与算法原理深度解析`](../工具/匹配族工具关联与算法原理深度解析.md)（`ToolShares.hdpl` 匹配内核与 `MeShares_Matching*`）
> 2. [`Determine_Alignment_With_Matching`](../工具/对齐/通过匹配确定对齐/Determine_Alignment_With_Matching.md)（`_Train_Mouse*` 模板训练实测）
> 3. [`Determine_Alignment_With_Straight_Border`](../工具/对齐/确定与直线边缘对齐/Determine_Alignment_With_Straight_Border.md)（`MeShares_EdgesLearnComplete` 无框选边学习）
> 4. [`Count_With_Matching`](../工具/处理/计数/通过匹配计数/Count_With_Matching.md) / [`Locate_With_Matching`](../工具/处理/定位/通过匹配定位/Locate_With_Matching.md)（悬停红/绿 Cursor 评估）
> 5. [`Check_Presence_With_Matching`](../工具/处理/检查/通过匹配检查存在状态/Check_Presence_With_Matching.md) / [`Recognize_Color`](../工具/处理/检查/识别颜色/Recognize_Color.md)（无鼠标回调训练对比与手册勘误）
> 6. [`Align_Image`](../工具/对齐/对齐图像/Align_Image.md)（上游对齐矩阵整图重采样对照）

---

## 0. 实证边界声明（观测事实 vs 机制推断 vs 未知项）

通过 `rea@6.10.1` 对 `merlic_creator.exe`（`57` 个导入 DLL / `4,582` 条导入符号、`950` 个导出表项）、`merlic_frontend.exe`、`halcon.dll`、`hcanvas.dll`、`.mvwidget` 内嵌 QML 资源、`ToolShares.hdpl`（`64` 个共享过程）、`MERLICDefinedOperators.hdpl`、`tools_zh_CN.qm` 与全部 `102` 个 `.mvtool` 工具以及官方手册和实机 `merlic_creator.exe`（`PrintWindow` + `using_easyTouch.mp4` 实帧）联合取证，严格区分以下事实层级：

| 事实层级 | 验证依据与范围 | 本文涵盖的已实证结论 |
| :--- | :--- | :--- |
| **直接观测事实** | PE IAT/EAT、`MERLICDefinedOperators.hdpl`、`ToolShares.hdpl`、`*.mvtool`、`.mvwidget`、官方手册 HTML / `using_easyTouch.mp4`、`merlic_creator.exe` 实机行为 | • EasyTouch **不是独立工具**，而是宿主 Qt/HALCON 与 `.mvtool` 过程回调的双向协同架构<br>• `32` 个带鼠标钩子的 `.mvtool` 与 `18` 个带 `_Train` 工具的精确三轨分工<br>• `Me_set_drawing` / `Me_set_drawing_color` 为 `3` 参数签名、`hcanvas.dll` 仅由 `halcon.dll` 间接依赖（非 Creator 直接导入）<br>• `MERLICEasyTouchButton` / `MERLICTraining` 的 QML 属性绑定、`22` 个 `easyTouch+` 工具支持矩阵与 `check_presence_with_matching.html` 手册错配 |
| **机制级推断** | 基于接口签名、Qt6 事件流与视觉状态变化规律的合理推演 | • `HalconWdg` 与宿主 C++ ViewModel 如何调度防抖节流、将全局 `LineWidth` 写入新实例化工具参数、以及点击后自动重触发工具执行链路 |
| **未知项（黑盒保留）** | 私有 C++ 内部实现及 `.mvtool` 中 `<xb>` 加密体内部算子指令 | • `merlic_creator.exe` 私有 C++ 方法名及内部状态机源码级细节<br>• `.mvtool` 中 `<xb>` 加密段落里除 `ToolShares.hdpl` 接口外的具体 HALCON 原生算子调用行 |

---

## 1. 核心架构定位：Host 引擎 × HDevelop 算子回调 双栈协同

**结论先行**：**EasyTouch 既非“工具库”中的独立工具，也不是纯前端脚本控件，而是跨“宿主 C++ / QML 交互引擎 + `.mvtool` HDevelop 回调协议”的双层基础能力。**

用户在图像窗口滑动或点击鼠标时，界面层（`merlic_creator.exe` 或运行态 `merlic_frontend.exe`）负责捕获鼠标指针、修饰键（`Ctrl`）与控件焦点，经 `HalconWdg` 将图像像素坐标 `(MouseCoordinateX, MouseCoordinateY)` 与工具实例句柄 `ToolHandle` 下发给当前激活工具的 `.mvtool` 回调过程；工具算法计算候选区域/推荐参数并回传图像覆盖物（`Temp*` / `Cursor`）及建议参数 `*_Out`，再由 HALCON 画布引擎（`halcon.dll` $\to$ `hcanvas.dll`）实时渲染高亮预览与参数蓝色回写脉冲。

```mermaid
%%{init: {'themeVariables': {'fontSize': '15px'}, 'flowchart': {'nodeSpacing': 24, 'rankSpacing': 36}}}%%
flowchart LR
    UI["宿主界面层<br/>Creator ToolWorkspace (QML / HalconWdg)<br/>或 Frontend MERLICEasyTouchButton"]
    DISP["宿主调度层<br/>坐标反投影 -> 图像像素 (X, Y)<br/>检测 Ctrl 修饰键 / ROI 与工具状态"]
    HOOK["工具回调契约 (.mvtool)<br/>Processing: _MouseMoved / _MouseClicked<br/>Training: _Train_MouseMoved / _Train_MouseClicked"]
    HDPL["共享算法库与宿主算子<br/>ToolShares.hdpl (MeShares_GenCursore 等 8 过程)<br/>MERLICDefinedOperators.hdpl (Me_set_drawing*)"]
    RENDER["渲染与参数回写<br/>halcon.dll -> hcanvas.dll 叠绘半透明预览/红绿光标<br/>宿主蓝框高亮回写推荐参数 并刷新下游结果"]

    UI --> DISP --> HOOK --> HDPL --> RENDER
    RENDER -. "反馈预览图形与自动标定参数" .-> UI
```

### 1.1 颜色语义、线宽与工作区结构（Creator 官方设定实景）

#### 图 1：偏好设置中的 EasyTouch 与多态高亮颜色配置

![MERLIC 偏好设置 颜色标签页中的 easyTouch 与 ROI/选取/拒绝颜色映射](./images/creator_preferences_colors.png)

- **颜色映射实证**（`编辑 -> 偏好设置 -> 颜色`）：
  - **`easyTouch`（默认天蓝 / 亮青）**：鼠标悬停在候选对象或可提取特征上但尚未单击确认时的实时预测高亮；
  - **`选取`（绿色）** / **`确定`（绿色）**：单击确认或工具检测通过的结果区域（如 `Count_In_Back_Light` 提取区域、`Evaluate_Regions` 合格区域、`Determine_Alignment_With_Matching` 已建模型轮廓）；
  - **`拒绝`（红色）** / **`失败`（浅红）**：`Evaluate_Regions` / `Evaluate_Contours` 被参数区间过滤掉的区域、或匹配训练悬停时特征过弱导致的红色禁止光标（`Color = 'red'`）；
  - **`roi_活动`（深蓝）** / **`Roi 非活动`（紫色）**：当前选中工具自带的可编辑 ROI 与已固化/次级 ROI。

#### 图 2：偏好设置「一般」页面中的全局线宽度（`LineWidth`）渲染策略

![MERLIC 偏好设置 一般标签页中的线宽度设置](./images/creator_preferences_general.png)

- **`LineWidth` 生效边界核验**：在 `一般 -> 用户界面 -> 线宽度` 中调整滑块（`0..10`，默认 `2`）后，**仅对更改之后新添加到 MVApp 中的工具生效**；工程里已经存在的既有工具节点保留原有渲染线宽，不会在保存后被全局追溯覆盖。

#### 图 3：Tool Workspace 工作区布局与向下自动连线规则

![MERLIC Creator Tool Workspace 结构与工具流工作区布局](./images/manual_groups_in_workspace.png)

- **画布中心 + 四周端口锚点结构**：工作区中央（`①`）为承载图像输出、EasyTouch 交互与 ROI 缩放工具栏的 `HalconWdg` 画布；右侧（`②`）为自适应折叠的 QuickInfo 快速指引（内含 `easyTouch` / `easyTouch+` 操作说明）；顶部与底部（`③` / `④`）为参数输入/输出连接器；在参数变更或 EasyTouch 回写值时，对应连接器外缘会短时闪烁高亮脉冲提示用户。

![工具流中向下拖动或新增工具的自动连线触发区](./images/creator_add_tool_down_autoconnect.png)

- **向下自动连线约束（`auto-connect-below-rule`）**：在 Tool Workspace 底部虚线框或工具流程中紧邻上游节点下方追加兼容工具（例如 `Measure_Circle -> Determine_Pixel_Size` 或 `Evaluate_Regions`）时，宿主会自动绑定兼容的结果到下游参数，从而让 EasyTouch 标定产生的新区域/参数能即时驱动整条下游链路重算。

---

## 2. 完整交互状态机与双向渲染反馈闭环

一次完整的 EasyTouch（及增强版 `easyTouch+`）交互包含 **悬停实时估值预览 $\to$ 单击锁定与参数自动回写 $\to$ `Ctrl` 增量并集扩张（或极性/不支持拦截）** 四个典型运行相位。

### 2.1 四相位实机与官方实录视觉演进

#### 图 4（相位 A）：鼠标纯悬停激发蓝青色实时预测（官方 `using_easyTouch.mp4` 实帧）

![在背光中计数工具悬停鼠标时显示蓝色半透明预测预览](./images/official_easytouch_hover_preview.png)

- **机制说明**：用户在未单击状态下将指针移至刹车盘表面，`merlic_creator.exe` 连续把当前指针图像像素坐标与默认参数（`最小面积 = 2`、`最大面积 = 500`）送入 `_MouseMoved` 回调；工具通过 `MeShares_In_Back_Light_Learn` 判定当前光标落点灰度及连通域，并在 HALCON 画布叠加天蓝色半透明预览，同时下方 `数量 = 0` 尚未发生参数覆盖。

#### 图 5（相位 B）：左键单击确认后输出绿色区域并自动回写参数

![左键单击确认后选区变为绿色 数量更新为 8 且最小/最大面积自动回写](./images/official_easytouch_applied_green.png)

- **机制说明**：移动鼠标落到扇形镂空区并左键单击，触发 `_MouseClicked` 回调，内部执行精确区间测算后直接向工具参数写入 `最小面积 = 17`、`最大面积 = 2900` 并完成重新执行；所有同属性 `8` 个扇形孔立即转为**绿色确认态**（`数量 = 8`）。

#### 图 6 & 图 7（live 实机对比）：`Measure_Circle` 单击跨圆标定前后数值实证

![Measure_Circle 点击前：选中右下较大孔 半径 15.762012 对比度 37.8 宽度 1.5](./images/creator_easytouch_measure_circle_before.png)

![Measure_Circle 点击左上小孔后：蓝色激活圆切换 半径与边缘参数全自动更新](./images/creator_easytouch_measure_circle_click.png)

- **实机 `merlic_creator.exe` 验证数据**（示例 `measure_distance_segment_circle_calibrated.mvapp` 第 3 节点 `#3 Measure_Circle`）：
  - **点击前（右下大孔）**：`边缘对比度 = 37.8`、`边缘宽度 = 1.5`、`边缘变换 = 亮到暗`、`半径 = 15.762012`、`形状质量 = 0.86`、`耗时 = 1.48 ms`；
  - **对左上角小孔执行单次 `PostMessageW` 左键单击后（图 7）**：蓝框立即迁移锁定左上小孔，EasyTouch 自动重算并回写 **`边缘对比度 = 33.6`**、**`边缘宽度 = 2.06`**、结果自动刷新为 **`半径 = 11.269796`**、**`形状质量 = 0.84`**（`工具状态 = [0; 确定]`）。

#### 图 8 & 图 9（相位 C）：按住 `Ctrl` 使用 `easyTouch+` 做并集多选扩张

![按住 Ctrl 键使用 easyTouch+ 悬停内圈椭圆孔时 已有绿色区域与待并入青色预览同屏高亮](./images/official_easytouch_plus_ctrl_union.png)

![Ctrl 单击确认扩展参数区间为 72..2900 后 数量增至 14 并继续预选中心梅花孔](./images/official_easytouch_plus_ctrl_added.png)

- **并集计算机制**：按住 **`Ctrl`** 进入 `easyTouch+` 模式（界面自动将已有选区保持为绿色，仅将当前候选增量渲染为天蓝/青色）。单次 `Ctrl + 左键`（`数量` 从 `8` 升至 `14`，见图 9）并不会把参数重置为新孔洞的孤立面积，而是把**新对象特征与历史选区区间合并扩展**（如 `最小面积 = 72, 最大面积 = 2900`）。

#### 图 10：双色反馈与 QuickInfo 提示差异（`Evaluate_Regions` vs `Detect_Scratches`）

![Evaluate_Regions 绿色保留与红色拒绝区域同屏反馈及右侧 easyTouch+ 蓝框说明](./images/creator_evaluate_regions_ui.png)

- **`Evaluate_Regions` 双向视觉验证**（`check_correct_filling_in_3d_height_images.mvapp` `#9`）：中间满料饼干因落在特征范围（`灰度值中值 = 0.063..0.074`）内渲染为**绿色（`已选取的区域`）**，两侧缺料饼干渲染为**红色（`已拒绝的区域`）**；注意其右侧 QuickInfo 面板明确包含蓝色边框的 `Ctrl / easyTouch+` 提示框。

![Detect_Scratches 自动标定参数 6.5/136/65.25 且右侧无 easyTouch+ 蓝色说明框](./images/creator_easytouch_detect_scratches_calibrated.png)

- **不支持 `easyTouch+` 的工具分化表现**（`detect_scratches_on_metal.mvapp` `#3 Detect_Scratches`）：点击主划痕后 EasyTouch 顺利把参数标定为 `划痕宽度 = 6.5`、`划痕对比度 = 136`、`最小划痕长度 = 65.25`（输出长度 `1179.8081`）；但在其右侧 QuickInfo 指引中**有意省略了 `easyTouch+` 提示框**，与工具底层不支持 `Ctrl` 增量扩选（若强制触发将通过状态栏提示 `easyTouch+ 不支持本工具`）一一对应。

#### 图 11：深度学习纯悬停信息提示分支（无点击标定，仅 `_MouseMoved` HUD）

![Segment_Image_Pixel_Precisely 图像工作区及右侧悬停像素精度检查说明](./images/creator_dl_segment_pill_ui.png)

- **纯悬停类别分化**：`Segment_Image_Pixel_Precisely` 与 `Read_Text_And_Numbers_With_Deep_Learning` 虽然同样实现了 `_MouseMoved` 钩子，但**没有任何 `_MouseClicked` 钩子**；它们不用于修改任何输入参数，而是在悬停时实时查询模型分割掩膜类别与置信度概率并浮窗提示（对应右侧 QuickInfo 中的`“检查图像划分：将鼠标悬停在图像上，以获得不同分段上的像素精度信息。—— 类 / 置信度”`）。

### 2.2 Host $\leftrightarrow$ `.mvtool` 实时交互调用时序

```mermaid
%%{init: {'themeVariables': {'fontSize': '15px'}}}%%
sequenceDiagram
    autonumber
    actor User as 开发者 / 产线操作员
    participant Host as merlic_creator.exe (HalconWdg)
    participant Tool as .mvtool (_Mouse* 过程)
    participant HDPL as ToolShares / MERLICDefinedOperators
    participant Canvas as halcon.dll / hcanvas.dll

    Note over User,Canvas: 相位 A：鼠标悬停探测 (Hover Preview)
    User->>Host: 移动鼠标 (可选按住 Ctrl 修饰键)
    Host->>Tool: _MouseMoved / _Train_MouseMoved (MouseCoordinateX, Y, MouseButton)
    Tool->>HDPL: 调用 MeShares_* 评估特征/对比度/极性/光标适配度
    HDPL-->>Tool: 返回 Temp* / Cursor / Color ('green' | 'red' | 'cyan')
    Tool-->>Host: oo:(Temp* / Cursor) + oc:(提示/是否合法)
    Host->>Canvas: Me_set_drawing* / 叠加天蓝预览或红绿 Cursor

    Note over User,Canvas: 相位 B：左键单击确认与自动标定 (Click Calibration)
    User->>Host: 左键单击图像特征 (MouseButton = Left, +Ctrl 为 easyTouch+)
    alt 当前工具不支持 easyTouch+ 且按住 Ctrl
        Host-->>User: Tool_State 提示 easyTouch+ 不支持本工具（拦截合并）
    else 正常支持或单选确认
        Host->>Tool: _MouseClicked / _Train_MouseClicked
        Tool->>HDPL: MeShares_* 反推参数（若极性/特征冲突则报警/返回 Fail）
        Tool-->>Host: oc:(*_Out 标定后参数 / 新追加 ROI_Out)
        Host->>Host: 蓝色脉冲高亮被更新的连接器并触发工具重执行
        Host->>Canvas: 将确认对象转绘为绿色/更新下游工具链结果
    end
```

---

## 3. 全量 `.mvtool` 接口契约与 `ToolShares.hdpl` 共享内核

对 `D:\wt\MVTec\MERLIC-26.10\tools\*.mvtool`（`102` 个核心 `.mvtool`）全部过程签名与帮助手册进行交叉盘点，**共有 `32` 个工具声明了鼠标交互回调钩子**，精确划分为以下 **4** 个实现类别：

| 类别与数量 | 工具清单（精确 `.mvtool` 名称） | 过程钩子签名模式 | 交互行为语义 |
| :--- | :--- | :--- | :--- |
| **一、`easyTouch+` 多选支持型**（`22` 个） | • **对齐（`2`）**：`Determine_Alignment_With_Matching`, `Determine_Alignment_With_Straight_Border`<br>• **计数（`3`）**：`Count_In_Back_Light`, `Count_Objects_with_Similar_Gray_Values`, `Count_With_Matching`<br>• **定位（`3`）**：`Locate_In_Back_Light`, `Locate_Objects_with_Similar_Gray_Values`, `Locate_With_Matching`<br>• **评估（`2`）**：`Evaluate_Contours`, `Evaluate_Regions`<br>• **测量（`6`）**：`Measure_Circle`, `Measure_Longest_Edge_Segment`, `Measure_Longest_Line_Segment`, `Measure_Opposite_Edges`, `Measure_Oriented_Edge_Segment`, `Measure_Parallel_Edges`<br>• **读取（`6`）**：`Read_Aztec_Code`, `Read_Bar_Code`, `Read_Data_Matrix_ECC_200`, `Read_PDF417`, `Read_QR_Code`, `Read_Text_And_Numbers` | `_MouseMoved` + `_MouseClicked`<br>（其中对齐/计数/定位匹配类为 `_Train_MouseMoved` + `_Train_MouseClicked`） | 支持单击锁定与 `Ctrl + 单击` 增量合并参数区间/追加多个 ROI；若追加特征极性相反（如亮到暗 vs 暗到亮），通过状态信息提示或建议切换 `any`。 |
| **二、仅单选 `easyTouch` 型**（`7` 个） | • `Count_On_Non_Uniform_Background`<br>• `Detect_Scratches`<br>• `Detect_Stain`<br>• `Evaluate_Defect_Clusters`<br>• `Locate_Bright_Tips`<br>• `Measure_Outliers`（额外含私有 `_MouseHelper`）<br>• `Measure_Row_Spacing` | `_MouseMoved` + `_MouseClicked` | 仅支持单次悬停与单选标定，每次单击直接覆盖当前特征模型/参数；不具备多对象特征区间并集扩充能力。 |
| **三、纯悬停 DL 信息查看型**（`2` 个） | • `Read_Text_And_Numbers_With_Deep_Learning`<br>• `Segment_Image_Pixel_Precisely` | 仅 `_MouseMoved`（**无 `_MouseClicked`**） | 悬停实时读取像素级分割标签或文字候选框的置信度并弹出 Tooltip HUD；单击不修改任何工具参数。 |
| **四、拾色取样专用型**（`1` 个） | • `Add_Overlay_To_Image` | 仅 `_MouseClicked`（**无 `_MouseMoved`**） | 单击画布像素读取对应颜色数值供叠加绘图颜色快速取样。 |

### 3.1 `ToolShares.hdpl` 与 `MERLICDefinedOperators.hdpl` 共享渲染及计算原语

底层并不让 `32` 个工具各自重复编写光学测算与光标绘框代码，而是集中收口在 `ToolShares.hdpl`（`64` 个公开复用过程）与 `MERLICDefinedOperators.hdpl` 中：

| 所属文件 | 过程 / 算子名 | 精确接口签名（实测提取） | 在 EasyTouch 中承担的职责 |
| :--- | :--- | :--- | :--- |
| `ToolShares.hdpl` | `MeShares_GenCursore` | `oo:(Cursor)` `ic:(ToolHandle, RowROI, ColumnROI, ROISize, AccuracyRotation, AppertureQuality, ShiftAngle, IsForeground)` `oc:(Color)` | 统一绘制跟随指针的交互辅助光标与 ROI 尺寸轮廓，依据旋转对齐精度（`AccuracyRotation`）与清晰度质量（`AppertureQuality`）决定返回 `'green'` 或 `'red'`。 |
| `ToolShares.hdpl` | `MeShares_MatchingEstimateROI` | `io:(Image)` `oo:(Cursor)` `ic:(ToolHandle, MouseCoordinateY, MouseCoordinateX, AutoadjustROISize)` `oc:(ROISize, Color, IsGood)` | 匹配族（`Alignment` / `Count` / `Locate`）悬停估值入口，输出候选 `ROISize`、是否适宜建模（`IsGood`）及光标色。 |
| `ToolShares.hdpl` | `MeShares_MatchingMClicked` | `io:(Image)` `ic:(Highest_Pyramid_Level, ..., MouseCoordinateY/X, MouseButton, Matching_Method, Polarity_Metric_Train)` `oc:(Model_ROI_Out, *_Out)` | 匹配族点击建框与参数标定核心：锁定模板 ROI 并同时反推对比度、金字塔高层与最小轮廓长度（支持高精 `.5` 小数与金字塔自适应）。 |
| `ToolShares.hdpl` | `MeShares_EdgesLearnComplete` | `io:(Image)` `oo:(EdgeSegment)` `ic:(ToolHandle, Row, Column, MaxROIExtension)` `oc:(Contrast, EdgeWidth, EdgePolarity, Row/Column/Angle/Length1/2ROI, IsOkay)` | `Determine_Alignment_With_Straight_Border` 无搜索框阶段专用探测算法：绕过预设 `Search_ROI`，直接从点击像素反推带箭头方向 `AngleROI (phi)` 的 12 元矩形与边缘对比度/宽度。 |
| `ToolShares.hdpl` | `MeShares_In_Back_Light_Learn` / `MeShares_Similar_Gray_Values_Learn` | `io:(Image)` `oo:(Processing_Region)` `ic:(ToolHandle, Row, Column, TolerancePercent)` `oc:(Minimum/Maximum_Gray_Value, Minimum/Maximum_Area, Success)` | 背光与相似灰度计数/定位工具共享学习引擎：按容差百分比从光标所在像素区域扩张拟合出灰度闭区间与面积上下限。 |
| `ToolShares.hdpl` | `MeShares_LearnContrast` | `io:(TestImage)` `ic:(ToolHandle, Row, Column)` `oc:(Contrast, Width)` | 边缘类测量工具通用的单点局部对比度与梯度宽度估算。 |
| `ToolShares.hdpl` | `MeShares_Data_Code_MouseMoved` / `MeShares_Data_Code_MouseClicked` | （条形码 / 二维码家族共用入口） | `Read_Aztec_Code` / `Bar_Code` / `Data_Matrix` / `PDF417` / `QR_Code` 统一码区探测与解码训练模式切换钩子。 |
| `MERLICDefinedOperators.hdpl` | `Me_set_drawing` / `Me_set_drawing_color` / `Me_set_active_roi_color` | `ic:(ToolHandle, Parameter, Show/Color)`（**3 参数签名**） | 供工具作者控制某个参数图形是否渲染及自定义绘制色彩（需传入 `ToolHandle`、目标参数名 `Parameter` 与开关/颜色字符串）。 |

---

## 4. Processing vs Training 三轨交互分化机制

MERLIC 中共有 **`18`** 个工具拥有独立训练模式（即实现了 `*_Train` 过程并能在 ToolBoard 左侧呈现`“处理 / 训练”`切换条）。结合上面的鼠标回调审计，这 `18` 个工具在 EasyTouch 的调度权限上严格分化为 **3 条互斥或并存的技术路线**：

| 训练路线 | 工具数量 | 具体 `.mvtool` 名单 | 鼠标钩子分布特征 | 真实工程含义 |
| :--- | :---: | :--- | :--- | :--- |
| **路线 A：训练态独占 EasyTouch 标定** | **`4`** 个 | `Determine_Alignment_With_Matching`<br>`Determine_Alignment_With_Straight_Border`<br>`Count_With_Matching`<br>`Locate_With_Matching` | `_Train` + `_Train_MouseMoved` + `_Train_MouseClicked`（无运行态鼠标钩子） | 只有切入蓝色**`训练`模式**卡片时才允许通过 EasyTouch 绘制/标定模板或直边参数；切回`处理`态仅执行推理并拖动运行期搜索 ROI。 |
| **路线 B：训练态与运行态 EasyTouch 并行双轨** | **`5`** 个 | `Read_Aztec_Code`<br>`Read_Bar_Code`<br>`Read_Data_Matrix_ECC_200`<br>`Read_PDF417`<br>`Read_QR_Code` | `_Train` + `_MouseMoved` + `_MouseClicked`（借 `MeShares_Data_Code_*`） | 运行态可用 EasyTouch 单击码符号快速自动锁定码制、极性、大小写等读码参数，亦可切换`训练`态针对复杂背景/低对比度场景构建码模型库。 |
| **路线 C：纯区域 / 样本驱动训练（无交互鼠标钩子）** | **`9`** 个 | `Calibrate_Camera`<br>`Check_Presence_With_Gray_Features`<br>`Check_Presence_With_Matching`<br>`Correct_Shading`<br>`Count_With_Deep_Learning`<br>`Detect_Anomalies`<br>`Level_Surface`<br>`Recognize_Color`<br>`Scale_Gray_Range_To_8_Bit` | 仅 `_Train` + `_Train_UpdateData`（**完全没有 `_MouseMoved` / `_MouseClicked`**） | 用户只能通过左上矩形/圆形等 ROI 按钮手绘训练框（或依赖 `Calibrate_Camera` 等自动采集板网格），再填入槽位名/基准数值由 `_Train` 离线构建模型。 |

> [!WARNING]
> **官方手册与底层实现一致性核验发现（`Check_Presence_With_Matching`）**：
> 核对随软件分发的中文帮助文档 `check_presence_with_matching.html`（位于软件安装目录 `help/manual`），文中曾描述*“使用 easyTouch 在训练图像中选择对象”*；然而实查 [`Check_Presence_With_Matching`](../工具/处理/检查/通过匹配检查存在状态/Check_Presence_With_Matching.md) 的 `11` 个过程签名可知，该工具采用**双训练槽（模型图 + 参考点图）独立架构，完全不包含 `_Train_MouseMoved` 或 `_Train_MouseClicked`**——即该段落属于参考手册从匹配族其它工具复制模板造成的文案偏差，实际开发中必须手绘训练 ROI 并手动绘制参考点。

#### 图 12 & 图 13：Creator 训练模式实景界面与多槽位面板

![Determine_Alignment_With_Matching 在 Creator 中切入训练模式后的蓝框与绿色模板边实景](./images/creator_matching_training_mode.png)

![官方手册展示的训练模式面板结构：上方处理槽位、下方 00/01 训练槽与插入/应用训练数据按钮](./images/official_training_mode_panel.png)

- **UI 交互结构（图 12 vs 图 13）**：
  - 点击 ToolBoard 左侧**`训练`**卡片背景变为天蓝色即激活 `Me_get_training_active` 上下文；
  - 路线 A（图 12，`Determine_Alignment_With_Matching`）可在图上显示旋转蓝色 `Training_ROI` 与绿线匹配特征（支持 EasyTouch 点击追加特征框并自动标定对比度/金字塔层级）；
  - 路线 C（图 13，如 `Recognize_Color` 多颜色槽位）通过左侧列表的 **`+` / `插入`** 管理多个 `.hobj` 训练样本图槽位（`00`, `01`, ...），但画布侧完全依赖左侧 ROI 工具条手绘框选而不触发 EasyTouch。

---

## 5. Frontend 运行态透传、Group 群组约束与调试体系

### 5.1 Frontend Designer 与运行态透传机制

EasyTouch 不仅存在于开发环境 `merlic_creator.exe` 中，也可在生产前端界面 `merlic_frontend.exe` 中开放给现场操作员使用，通过两个内置 `.mvwidget` 实现能力透传：

1. **`MERLICEasyTouchButton.mvwidget`（EasyTouch 开关按钮）**：内部通过 `merlicClientViewModel.setEasyTouch(...)`、只读状态查询 `merlicClientViewModel.getActiveEasyTouchId()` 及 `onEasyTouchStatusChanged` 信号与图像显示控件（`MERLICImageOutput.qml` 的 `MouseArea`）联动；操作员在 Frontend 运行界面打开开关后，即可直接在 `imageDisplay1` 上点选新的测量圆或更换产品规格。
2. **`MERLICTraining.mvwidget`（运行态在线训练小组件）**：与 Creator 工具面板`处理 / 训练`双区同源布局，允许现场不打开 Creator 就切换到训练图并在线重训（例如在 `Count_With_Matching`、`Determine_Alignment_With_Matching` 或 `Determine_Alignment_With_Straight_Border` 上重采新规格模板/直边）。

![Frontend Designer 中配置 easyTouch 按钮属性与 Frontend 运行态实机效果](./images/designer_easytouch_button_example.png)

![Frontend Designer 中配置 Training 小组件属性与运行时在线重训界面](./images/designer_training_widget_example.png)

### 5.2 Tool Group（工具群组）约束

![Tool Flow 切换至组合标签页时显示“群组内的修改受到限制。”横幅提示](./images/manual_group_tab_flow.png)

- 在 Creator 的工具流程中选中多个工具右键打包为**群组（Group）**后，当在`组合`标签页内部点选节点时，界面顶部会自动弹出蓝色警示栏 **`“群组内的修改受到限制。”`**（群组内部禁止随意插入新连线、重排结构，仅允许在暴露出来的外层接口及参数面板层面进行受控调整），规划需要频繁用 EasyTouch+ 扩张或连线改造的核心检测节点时应在打包群组之前先定型或拆解调试。

### 5.3 远程调试机制（`StartDebugServer` 端口 `57786`）

在研发调试自定义 `.mvtool`（包含自己编写 `Me_set_drawing` / `_MouseMoved` / `_MouseClicked` 回调）时，无需反复重启 Creator，可通过 `merlic_creator.exe` 内置调试端口直连 HDevelop IDE：
- 从 Creator 启动 HDevelop 远程调试服务（默认监听端口 **`57786`**，对应内部封装库 `tools\.internal\remote_debug\MERLICDefinedOperatorsRemoteDebugWrapper.hdpl`）；
- HDevelop 附加到运行中的 MERLIC 进程后，可直接单步命中 `_MouseMoved` / `_MouseClicked` / `_Train` 与 `MeShares_*` 过程体，实时观察 `MouseCoordinateX/Y` 传入值与输出给画布的 `Cursor` / `TempROI` 几何特征。

---

## 6. 跨文档整合索引与工程排错速查

| 常见场景 / 排错症状 | 底层机理原因 | 对策与延伸阅读 |
| :--- | :--- | :--- |
| **按住 `Ctrl` 点击某些工具（如 `Detect_Scratches`）提示不支持 `easyTouch+`** | 该工具属于 7 个单选 EasyTouch 工具之一（右侧 QuickInfo 也无 `easyTouch+` 蓝框指引），未实现多对象区间扩张逻辑。 | 改用单选重新锁定主特征后手动放宽对应对比度/宽度下限，或改用支持 `easyTouch+` 的 `Evaluate_Regions` / `Count_In_Back_Light`。 |
| **点击直边或目标后对比度被改写成高精度小数（如 `37.8`、`102.62367`）** | `MeShares_MatchingMClicked` 与 `MeShares_EdgesLearnComplete` 会按局部梯度统计输出浮点最佳阈值并直接写入训练参数。 | 属于正常标定行为；若担心边缘微小抖动，可在点击后再微调留出 10–20% 安全余量，详见 [`Determine_Alignment_With_Straight_Border`](../工具/对齐/确定与直线边缘对齐/Determine_Alignment_With_Straight_Border.md)。 |
| **直边匹配用 `easyTouch+` 追加第 2 条边时提示“相反的变换”** | 新边与先前已选直边沿 `Search_ROI` 箭头方向 `phi` 呈现相反灰度跃迁极性（如一条暗到亮、一条亮到暗）。 | 将 `Edge_Transition_Train` 手动改选为 `any`，或旋转其中一条 `Search_ROI` 的箭头 `180°` 使两框内侧到外侧灰度方向一致。 |
| **在 `Determine_Alignment_With_Matching` 运行态无法用 EasyTouch 重选模板** | 全部 4 个匹配/直边训练工具采用 **路线 A（独占 `_Train_Mouse*`）**，运行态（`处理`）不响应模板点击选框。 | 点击 ToolBoard 左侧切换到蓝底 **`训练`** 面板后再使用 EasyTouch，参考 [`Determine_Alignment_With_Matching`](../工具/对齐/通过匹配确定对齐/Determine_Alignment_With_Matching.md)。 |
| **全局调大 `线宽度` 后已有工具里的绿/蓝线条还是细线** | `偏好设置 -> 一般 -> 线宽度` 仅作为新工具实例化时的默认值读取，不回顾修改已序列化工具状态。 | 仅需调整后续新建工具或手动重设受影响节点的渲染参数；与 `MERLICImageOutput` 运行态显示独立。 |
| **误信手册对 `Check_Presence_With_Matching` 做 EasyTouch 点选无效** | 实证该工具属于 **路线 C**（无 `_Mouse*` 过程），官方帮助 HTML 存在文案错配遗留。 | 改为在左侧 `训练` 面板分别用矩形/圆按钮框选对象模型与参考位置，参考 [`Check_Presence_With_Matching`](../工具/处理/检查/通过匹配检查存在状态/Check_Presence_With_Matching.md)。 |
