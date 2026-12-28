# `Determine_Alignment_With_Straight_Border`（确定与直线边缘对齐）逆向分析与修正版技术说明

> **分析目标**：`merlic_creator.exe` 中的「确定与直线边缘对齐」（`Determine_Alignment_With_Straight_Border`）工具  
> **工具源文件**：`Determine_Alignment_With_Straight_Border.mvtool`（`34,604` B，`halcon_version="26.05.0.1"`，含 **12** 个过程；`<xb>` 过程体加密）  
> **共享依赖库**：`ToolShares.hdpl` | `MERLICHelper.hdpl`  
> **官方手册**：`determine_alignment_with_straight_border.html`（中英文手册 / 快速提示）  
> **交互与渲染机制**：[`EasyTouch 交互与渲染机制深度解析`](../../../通用/EasyTouch交互与渲染机制深度解析.md)（路线 A：`MeShares_EdgesLearnComplete` 无框选边学习与 `easyTouch+` 极性校验）

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

1. **直接观测事实**：
   - **PE 二进制分析（REA CLI）**：对 `merlic_creator.exe`（`79,586,168` B，PE32+ x86_64，SHA-256 `fa753a1ef77bd31441d1f3133a26f444c58ddcd4ba3d427c6a490da845344b77`）执行 `inspect-pe-imports`（Evidence ID `ev_f0038c499b6a694dd7d433cc648e5acd4726b4623b7640a3e878f17cee9aa592`）、`inspect-pe-resources`（`ev_be1ff984ac868f4940d269e4ecaed93339ead13e4f8438825a4f6630b397d33d`）和 `inspect-binary-hardening`（`ev_293b1ec4c7365c721f02b92192d284c43dca89363183b5c038a06360ccbea8af`），确认其带 Wibu CodeMeter AxProtector 保护节区（`__wibu00`–`__wibu0d`），导入 `Qt6*MVTec.dll`、`hdevenginecpp.dll`（81 个导出符号）、`halconcpp.dll`（191 个导出符号）、`halconc.dll`（9 个导出符号）与 `halcon.dll`（3 个导出符号）。
   - **`.mvtool` 与 `.hdpl` 明文元数据**：提取了 `Determine_Alignment_With_Straight_Border.mvtool` 全部 12 个过程的 `<interface>` 与 `<docu>`，以及 `ToolShares.hdpl` 中边缘学习与测量共享过程签名。
   - **`.mvapp` 工程与序列化实证**：解析了全部 5 个官方示例 `.mvapp` 中的 `merlic_program.xml` 与 `serialized_item_0` / `serialized_item_1` 二进制 `HTUP` 数据，并进行了矩阵变换与点线残差验算。
   - **本地化与手册核验**：读取了 `tools_zh_CN.qm`、`tools_en_US.qm` 及工具开发文档（`info_procedure.html`、`using_rois.html`）。
   - **Frida 运行态动态插桩实证（`merlic_creator.exe` + `recognize_color_of_cables.mvapp`）**：在实时执行 `HDevProcedureCall::Execute` 期间钩取 `halcon.dll!HLICallProcedure` 与 `HXLDFloatRegressionLineOutlier`，**直接观测并解码全部运行期 HALCON 算子链与实时参数**——证实采用 HALCON 2D 计量模型（`create_metrology_model` $\to$ `access_channel` $\to$ `add_metrology_object_line_measure` $\to$ `set_metrology_object_param` (`min_score`, `measure_select='first'`, `distance_threshold=2`) $\to$ `apply_metrology_model` $\to$ `get_metrology_object_result` $\to$ `gen_contour_polygon_xld`）及 `point_line_to_hom_mat2d('rigid', ...)` 刚体求解；同时直接证实运行期 `IPEdgesSubPix`、`IPEdgesSubPixFast` 与 `HXLDFitLine` 命中次数均为 **`0`**。
2. **算法级推断**：
   - 基于 `MeShares_EdgesLearnComplete` 接口签名与结果特性，推断交互式 EasyTouch 选边阶段的候选边与推荐对比度/宽度反演依赖梯度边缘测算；依据 `HXLDFloatRegressionLineOutlier` 与 `distance_threshold = 2` 行为特征，推断 `apply_metrology_model` 内部采用 RANSAC 类最大内点集鲁棒回归拟合直线。
3. **未观测 / 未知项**：
   - 本次运行态插桩仅触发处理模式执行（`Determine_Alignment_With_Straight_Border` / `MeShares_DoMeasureFullWithCalib`），未在训练态触发 `MeShares_EdgesLearnComplete`（`_Train_MouseMoved` / `_Train_MouseClicked`）与 `_Train` 内部体；`.mvtool` 与 `.hdpl` 的 `<xb>` 加密体亦未脱壳，因此 EasyTouch 选边内部的具体算子与退化分支容错细节仍属未直接观测项。

---

## 1. 宿主与算法分工：`merlic_creator.exe` 到底做了什么？

在 MERLIC 26.10 中，「确定与直线边缘对齐」**不是**硬编码在 `merlic_creator.exe` C++ 代码里的原生算法，而是采用 **“Creator 宿主编排 + HDevEngine 执行 `.mvtool`”** 的双层架构：

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层（UI 与生命周期编排）** | `merlic_creator.exe`（Qt6 + `hdevenginecpp.dll`） | 1. 启动时调用 `_Info` 解析面板配置，决定仅启用旋转矩形绘制按钮（`roi_rect2`）及默认折叠 `+` 项；<br>2. 管理工具实例（`_Init`）、工程读写（`_Load`/`_Save`）、参数联动（`_UpdateParams`）与主执行（`HDevProcedureCall::Execute`）；<br>3. 提供左侧「处理 / 训练」双缩略图切换、将当前处理图设为训练图按钮、图像窗内 ROI 交互绘制、`easyTouch` / `easyTouch+`（按住 `Ctrl`）鼠标事件转发（`_Train_MouseMoved` / `_Train_MouseClicked`，详见 [`EasyTouch 交互与渲染机制深度解析`](../../../通用/EasyTouch交互与渲染机制深度解析.md)）；<br>4. 注入宿主标准字段：`Tool_State`、`Processing_Time`、`Default_Trigger` / `Trigger_`。 |
| **工具逻辑层** | `Determine_Alignment_With_Straight_Border.mvtool` | 定义全部 12 个 HDevelop 过程接口、easyTouch 交互计算、训练数据序列化与运行期对齐解算。 |
| **共享与算子内核层** | `ToolShares.hdpl`、`MERLICHelper.hdpl`、`halcon.dll` | 提供跨工具复用的边缘学习/测量封装（如 `MeShares_EdgesLearnComplete`、`MeShares_DoMeasureFullWithCalib`）、12 元 ROI 元组解析（`Me_get_rect` / `Me_insert_line` 等）及底层 HALCON 视觉算子执行。 |

#### 图 ①：架构图（双层序列化持久化与 `hdevenginecpp.dll` 执行入口）

```mermaid
flowchart LR
    DISK[".mvapp: Training_Image_3.hobj\n+ serialized_item_0 (552 B) & 1 (541 B)"] -->|"_Load / _Save"| MVT["Determine_Alignment_With_Straight_Border.mvtool (12 过程)"]
    HOST["merlic_creator.exe\n(HDevProcedureCall::Execute ord 806)"] --> MVT
    MVT --> SH["ToolShares.hdpl + MERLICHelper.hdpl"]
    SH --> HAL["halconcpp.dll (Metrology / FitLineContourXld / VectorAngleToRigid)"]
    HAL --> OUT["Alignment_Data + Found_Segment + Used_Edges"]
```

---

## 2. 功能定位与两阶段原理

### 2.1 一句话概括功能
在“训练模式”中选定目标物体边界上的若干直边段作为参考模型；在“处理模式”中于固定搜索框（`Search_ROI`）内重新检测这些直边，计算从“训练参考坐标系”到“当前工件坐标系”的二维刚体仿射变换矩阵 `Alignment_Data`（6 元 `hom_mat2d`，纯平移+旋转，无缩放剪切），供下游工具让检测 ROI 随工件同步旋转平移，或供 `Align_Image` 对整图做校正。

### 2.2 界面实景图解与区域对照（结合真实软件截图）

#### 图 1：MERLIC Creator 处理模式实景界面（`recognize_color_of_cables.mvapp`）

![MERLIC Creator 中的确定与直线边缘对齐处理模式实景截图](./images/creator_straight_border_cables.jpg)

对照上图逐区域拆解本工具在 `merlic_creator.exe` 中的真实交互与数据流：

1. **顶部工具流输入与右上角训练参数区**：
   - **左上角 `图像` 连接器**：接收来自上游 `从文件获取图像` 的蓝色图像数据线。注意该区**没有任何 `ROI`、`标定数据` 等输入端口**，直接印证运行期不支持外部 ROI 连线。
   - **右上角训练参数区**：依次展示 3 个默认可见的训练参数——`边缘对比度训练`（`138.73075`，浮点数实测值）、`边缘宽度训练`（`3.7439024`）、`边缘变换训练`（`暗到亮`），右侧 `+` 按钮折叠了第 4 个参数 `最小边缘完整性训练`（默认 `0.4`）。
2. **左侧「处理 / 训练」双模式切换区**：
   - 上方蓝色高亮栏 **「处理」** 表示当前图形窗口展示的是**处理图像**（图中黑色连接器已相对参考姿态倾斜）。
   - 下方灰色栏 **「训练」** 保存唯一一张参考训练图像（图中正姿态的连接器）；中间的 `∨` 按钮用于将当前处理图替换写入训练图。单击下方缩略图即可切入训练模式进行选边。
3. **中间图形窗口与 ROI 工具栏**：
   - **左侧竖排 ROI 工具栏**：适应窗口、放大、缩小可用；下方 5 个几何绘制按钮中，点、线段、正矩形、圆均**置灰禁用**，**仅旋转矩形（`roi_rect2`）按钮处于可用状态**——直接印证 `_Info` 过程只宣告支持 `rectangle` 类型搜索框。
   - **图像上的 2 个紫色 `Search_ROI`**：
     - 右侧竖框（`phi ≈ 270.37°`）箭头水平向右，底边横框（`phi ≈ 359.84°`）箭头竖直向下，箭头均从**黑色连接器内部（暗）指向白色背景（亮）**，故对应 `暗到亮`；
     - 注意这两个紫框仍停留在训练时的水平/竖直位置（**运行期搜索框本身不随物体移动**），但因法向宽度约 `167 px`，足以包住倾斜后的工件边缘并重新拟合出当前直边。
4. **右侧快速帮助与底部结果/连线**：
   - 右侧提示面板给出 `easyTouch` / `Ctrl + easyTouch`（`easyTouch+`）选边引导及“选择至少两个方向不同的边缘段”提示；
   - 左下角默认可见基本结果：`对齐数据` 与 `工具状态`（`[0; 确定]`），`+` 号内隐藏 `已发现段`、`参考段`、`搜索 ROI`、`已使用边缘` 与 `处理时间`；
   - `对齐数据` 通过蓝色连接线直接连往下游 `识别颜色` 工具的 `对齐数据` 输入端（仅变换下游 5 个圆形取色 ROI，不做整图旋转），右下角状态栏显示本次实际执行耗时为 **`4.26 毫秒`**。

#### 图 2：官方手册标注界面（`measure_distance_between_corners.mvapp` 多边约束示例）

![MERLIC 官方手册中的确定与直线边缘对齐标注界面](./images/manual_straight_border_ui.png)

结合官方中文手册标注图（标注 ① 训练参数、② 训练区域、③ 图形窗口）：
- 当图像缩略图右侧显示 **“插入”** 标签（见 ② 上方），说明当前处理图即是从训练图同源插入的那一帧；
- ③ 图形窗口中共选定了 **3 个紫色旋转矩形**（顶边箭头向上、右侧边箭头向右、底边箭头向下，均为黑色工件内部到浅色背景的 `暗到亮` 跳变），以正交多边进一步约束刚体位姿精度；
- ① 处可见 `边缘对比度训练 = 116.22477`、`边缘宽度训练 = 3.6065574` 与 `边缘变换训练 = 暗到亮`，同样印证 easyTouch 会将对比度自动测定为浮点实数值。

#### 图 3：训练模式切换与搜索 ROI 编辑界面（`recognize_color_of_cables.mvapp`）

![MERLIC Creator 训练模式与 ROI 编辑界面实景截图](./images/creator_training_mode.png)

- **界面要点**：单击左侧灰底 **「训练」** 缩略图后，蓝色高亮焦点切换至训练区，图形窗口随即切回**正姿态参考图像**；
- 此时图形窗口左侧 ROI 工具栏的旋转矩形（`roi_rect2`）及编辑控件进入可交互状态，下方水平搜索框高亮为**蓝框（当前编辑选中态）**、右侧竖直搜索框为紫框；用户可按右侧指引使用 `easyTouch` / 按住 `Ctrl` 配合 `easyTouch+` 在参考图上继续追加或调整直边搜索矩形。

### 2.3 工作流程与核心机制

1. **输入通道与图像约束**：
   - 仅支持单通道图像（`byte` 类型）；若输入彩色图像，**只抽取第 1 通道（红色通道）**用于边缘检测。
   - **仅支持 1 张训练图**（`Training_Image`）。实测表明：即使向基于 `2448×2048` 训练的模型传入 `1280×1024` 的 `byte` 图像，本工具也**不会直接以“尺寸不匹配”中止**，而是继续在训练保存的固定像素坐标 `Search_ROI` 内搜索边缘（若搜索框落出图像边界或找不到边，最终报 `[3; 找不到足够的边缘来对齐]`）；实际工程中仍建议保持采集分辨率与成像规格一致。
   - **不支持标定输入**：与 `Measure_Oriented_Edge_Segment` 不同，本工具没有 `Calibration_Data` 输入端口，所有几何 ROI（`Search_ROI`、`Reference_Segment`、`Found_Segment`）均为 `'no_calib'`，输出的 `Alignment_Data` 为纯像素坐标系下的刚体变换。

2. **训练阶段（Training Mode）**：
   - **交互选边（easyTouch / easyTouch+）**：切换到左侧「训练」缩略图后，鼠标悬停会触发 `_Train_MouseMoved` 实时预览候选边轮廓 `TempEdgeSegment` 与建议搜索框 `TempROI`；左键单击（或按住 `Ctrl` 使用 easyTouch+ 连续添加多条边）触发 `_Train_MouseClicked`，自动根据边缘灰度特征计算并更新 `Edge_Contrast_Train`、`Edge_Width_Train` 与 `Edge_Transition_Train`，同时生成旋转矩形搜索 ROI。
   - **手动绘制/微调 ROI**：可点击图形窗左侧工具栏的旋转矩形按钮（`roi_rect2`）手动绘制新的搜索 ROI 或拖动已有 ROI（触发 `_Train_UpdateData`）。**注意**：ROI 矩形的长边范围直接限制拟合直边的起止长度（弯曲轮廓需用更小的 ROI 截取近似直线段），矩形内部箭头方向决定灰度极性（亮到暗 / 暗到亮）的判定方向。
   - **自动训练与序列化**：修改任一训练参数或 ROI 后自动触发 `_Train`，提取满足对比度、宽度、极性和 `Minimum_Edge_Completeness_Train`（轮廓完整度，默认 `0.4`，仅支持手动修改）的直边，生成参考线段。保存 `.mvapp` 时 `_Save` 写出两份 `HTUP` 二进制文件：
     - `serialized_item_0`：训练确定的 `rectangle` 类型 **`Search_ROI`** 元组；
     - `serialized_item_1`：训练拟合得到的 `line` 类型 **`Reference_Segment`** 元组。

3. **为什么建议“至少两条非平行（最好正交）直边”？**
   - 单条无限直线存在**一维孔径歧义（Aperture Problem）**：单条直边只能约束法向平移与转角，无法唯一约束沿直线切向方向的滑动自由度。
   - 当至少选定 2 条不同方向（理想情况为互相垂直，如截图中的底边近水平边 + 右侧近竖直边）的直边时，两条直边的法向约束线性无关，可共同唯一锁定 2D 刚体位姿 `(Tx, Ty, θ)`。

4. **运行阶段（Processing Mode）与 `Alignment_Data` 矩阵方向（已数学验算）**：
   - 运行时在训练保存的**固定位置 `Search_ROI`** 内重新搜索边缘（**`Search_ROI` 本身在运行期不会预对齐移动**，因此创建搜索框时需留足垂直于边界的宽度——如示例工程中通常为 `131–326 px`——以覆盖工件的最大平移/旋转漂移）。
   - 对每条满足条件的轮廓 `Used_Edges` 拟合当前直线段 `Found_Segment`（端点被当前 `Search_ROI` 边界截断）。
   - 联合各组 `Reference_Segment` 与 `Found_Segment` 解算 2D 刚体矩阵 `Alignment_Data = [m00, m01, m02, m10, m11, m12]`，其数学含义（经全部 5 个官方 `.mvapp` 验证）为：
     $$\begin{bmatrix} r_{\text{current}} \\ c_{\text{current}} \end{bmatrix} = \begin{bmatrix} m_{00} & m_{01} \\ m_{10} & m_{11} \end{bmatrix} \begin{bmatrix} r_{\text{reference}} \\ c_{\text{reference}} \end{bmatrix} + \begin{bmatrix} m_{02} \\ m_{12} \end{bmatrix}$$
     即**从参考/训练图像 `(row, col)` 映射到当前图像 `(row, col)`**（满足 $m_{00}=m_{11}=\cos\theta,\; m_{01}=-m_{10},\; \det=1$）。
   - **下游消费模式**：
     - **ROI 随动（主流高效率用法）**：下游测量/识别/计数工具（如 `Recognize_Color`、`Measure_Circle`、`Measure_Oriented_Edge_Segment`、`Count_In_Back_Light`、`Add_Overlay_To_Image`）接收 `Alignment_Data` 后，将各自在参考位姿下绘制的 ROI 变换到当前工件位置，**免除整图重采样耗时**；
     - **整图对齐**：只有下游连接 [`Align_Image`](../对齐图像/Align_Image.md) 时，才会按 `Alignment_Data` 对整张图像执行重采样校正。

### 2.4 直边检测原理与二维刚体变换矩阵计算方法

#### 图 ②：原理图（正交双直边拟合与刚体变换解算）

```mermaid
flowchart LR
    R0["Search_ROI[0] (参考直边 0)"] --> E0["一维卡尺 / 边缘拟合 -> Found_Segment[0]"]
    R1["Search_ROI[1] (建议正交直边 1)"] --> E1["一维卡尺 / 边缘拟合 -> Found_Segment[1]"]
    E0 --> RIG["最小二乘 / VectorAngleToRigid 刚体解算"]
    E1 --> RIG
    RIG --> OUT["Alignment_Data (hom_mat2d: Tx, Ty, Rotation)"]
```

> 说明：本节严格基于 `ToolShares.hdpl` 明文过程签名、5 个官方 `.mvapp` 几何残差反演、`merlic_creator.exe` 实机测试以及 **Frida 运行态对 `halcon.dll!HLICallProcedure` 与内部原生函数的实时跟踪解码**（除尚未在训练态动态触发的 EasyTouch 选边过程仍标注为推断外，运行期核心 HALCON 算子链与入参均为**直接观测事实**）。

#### （1）直边检测与直线拟合原理（实证为 HALCON 2D Metrology 卡尺找线）
- **观测依据**：
  - `ToolShares.hdpl` 暴露了边缘学习与测量的共享接口：
    - 训练预览/选边：`MeShares_EdgesLearnComplete(Image : EdgeSegment : ToolHandle, Row, Column, MaxROIExtension : Contrast, EdgeWidth, EdgePolarity, RowROI, ColumnROI, AngleROI, Length1ROI, Length2ROI, IsOkay)`
    - 逐框边缘测量：`MeShares_DoMeasureFullWithCalib(Image : UsedEdges : ToolHandle, RowROI, ColumnROI, AngleROI, Length1ROI, Length2ROI, EdgeWidth, EdgePolarity, Contrast, MinScore, FirstLast, Calibration_Data, MinScoreSetMax : LengthOut, AngleOut, ScoreOut, LineUncalib, LineCalib, IsOkay)`
  - Frida 运行态跟踪 `recognize_color_of_cables.mvapp`（含 2 个 `Search_ROI`）直接捕获 **`1300` 次 `HLICallProcedure` 中的完整算子骨架**：运行期**未使用** `edges_sub_pix` / `fit_line_contour_xld`（`IPEdgesSubPix`、`IPEdgesSubPixFast`、`HXLDFitLine` 均 `0` 次命中），而是由每个 `Search_ROI` 独立走 **HALCON 二维计量（Metrology）直线卡尺测边框架**：
- **工作机理（按实机算子执行时序拆解）**：
  1. **提取单通道与初始化计量句柄**：若输入多通道彩色图，先通过 `access_channel` 仅抽取第 1 通道；随后调用 `create_metrology_model` $\to$ `get_image_size` $\to$ `set_metrology_model_image_size` 建立当帧计量模型。
  2. **构建直线卡尺阵列（`add_metrology_object_line_measure`）**：将每个固定 `Search_ROI[i]` 换算为待测直线起止端点 `(RowBegin, ColumnBegin, RowEnd, ColumnEnd)` 注册入计量模型，并直接映射面板参数（以下为 `recognize_color_of_cables.mvapp` 实机捕获的实时入参）：
     - **垂直半搜距 `MeasureLength1`**：实测 `83.743902` / `83.341463 px`（由 `Search_ROI` 垂直法向半宽决定）；
     - **切向投影半宽 `MeasureLength2`**：固定 **`2 px`**（每个 1D 卡尺沿直边切向的矩形投影半宽）；
     - **高斯滤波尺度 `MeasureSigma`**：实测 **`3.743902`**（直接透传 `Edge_Width_Train` 数值）；
     - **梯度幅度阈值 `MeasureThreshold`**：实测 **`138.730748`**（直接透传 `Edge_Contrast_Train` 数值）；
     - **极性属性 `measure_transition`**：传 `'positive'`（对应 `Edge_Transition_Train = 'dark_to_light'`；对应方向沿卡尺箭头 `phi`）。
  3. **注入卡尺筛选与拟线外点门限（`set_metrology_object_param` × 3）**：
     - **`min_score` = `0.4`**：直接透传 `Minimum_Edge_Completeness_Train`（要求有效卡尺命中率 $\ge 40\%$）；
     - **`measure_select` = `'first'`**：固定仅选取沿卡尺方向**首个**满足极性与对比度的亚像素边点（保证贴合最外侧目标边界）；
     - **`distance_threshold` = `2`**：固定设点到直线距离阈值为 **`2.0 px`**，作为直线拟合法的离群点剔除门限。
  4. **1D 卡尺测量与鲁棒直线回归拟合（`apply_metrology_model`）**：
     - HALCON 自动沿参考线段均匀布设一排定向一维卡尺，逐卡尺计算高斯一阶导数极值确定亚像素边点；
     - 在拟合直线阶段，实测 `apply_metrology_model` 内部每次精确调用 1 次 **`halcon.dll!HXLDFloatRegressionLineOutlier`**（*算法级推断*：按 `distance_threshold = 2` 执行 RANSAC / 迭代去外点最小二乘回归直线），将局部毛刺、断口及杂边剔除出局。
  5. **读取结果与组装输出（`get_metrology_object_result` × 4）**：
     - 依次查询 `('all', 'result_type', 'all_param')`（拟合直线起止端点）、`('all', 'result_type', 'score')`（实测边缘完整度得分）、`('all', 'used_edges', 'row')` 与 `('all', 'used_edges', 'column')`；
     - 利用返回的 `Used_Edges` 行/列点集通过 `gen_contour_polygon_xld` 构建十字轮廓，并用 `distance_pp` / `angle_lx` 计算长度与有向角度；最终在 `Search_ROI` 区间端点处输出 `Found_Segment = ['line', r1, c1, r2, c2, ...]`。
     - **方向门限说明**：`merlic_creator.exe` 实测中，当工件旋转 `-5.89°`（`cable_11.png`）时可正常检出，但当单框直边偏转约 `12.2°` 时报 `[3; 找不到足够的边缘来对齐]`，说明一维卡尺切向投影配合 `MeasureLength2 = 2` 及 Metrology 内建方向投影余弦要求对单框斜度存在天然方向约束。

#### （2）从参考（训练）位姿到当前工件位姿的 2D 刚体变换矩阵计算
- **核心数学难点：端点不具有严格点对应性**  
  实测 `recognize_color_of_cables.mvapp` 可直接证明：`Reference_Segment[0]` 的中点 `(1632.33, 1305.00)` 经输出矩阵 `Alignment_Data` 变换后落在 `(1604.18, 1251.27)`，而实测 `Found_Segment[0]` 的中点却是 `(1609.59, 1304.91)`——两者**沿边界切向相差约 `53.8 px`**！原因在于 `Search_ROI[0]` 运行期固定不动，`Found_Segment[0]` 是按 `col ≈ 1105..1505` 截断出来的，并非工件物理同一段端点。因此，**算法绝不能直接用线段端点做“点对点刚体配准”**。
- **实测底层算子：`point_line_to_hom_mat2d('rigid', ...)` 点-线约束联合解算**：
  Frida 动态跟踪在直边工具执行末尾第 `1288` 步直接捕获 HALCON **`point_line_to_hom_mat2d`** 调用及完整实参，彻底揭示其数学机制：
  1. **构建参考端点 $\leftrightarrow$ 当前直线的点线对应对**：对第 $i$ 条边，取经过 `0.5 px` 像素中心对齐校正后的参考线段 **2 个端点** $(p_{r,i,\text{start}}, p_{c,i,\text{start}})$ 与 $(p_{r,i,\text{end}}, p_{c,i,\text{end}})$，并将二者共同配对到对应的当前检测直边 $\ell_{\text{cur},i}$ 端点对 $(q_{r1,i}, q_{c1,i})\to(q_{r2,i}, q_{c2,i})$。以 `recognize_color_of_cables.mvapp`（2 条直边）实机捕获参数为例：
     - `TransformationType`: `'rigid'`
     - `Px = [1633.98197, 1631.677973, 1440.500102, 630.500605]`、`Py = [1105.496702, 1505.501251, 2049.50749, 2051.630795]`（2 条参考边的全部 4 个端点）
     - `Qx1 = [1590.139414, 1590.139414, 1450.424455, 1450.424455]`、`Qy1 = [1105.256174, 1105.256174, 2015.891979, 2015.891979]`
     - `Qx2 = [1630.032971, 1630.032971, 630.808428, 630.808428]`、`Qy2 = [1505.562158, 1505.562158, 2102.122018, 2102.122018]`
  2. **方向唯一化（$180^\circ$ 消歧）**：由于每条搜索框自带箭头朝向 `phi` 及灰阶极性约束，`Found_Segment[i]` 的起止顺序始终保持一致朝向（`dir = ROI_phi + 90°`），确保 `point_line_to_hom_mat2d` 内有向点-线法向不发生 $180^\circ$ 反转。
  3. **最小化点到直线垂直距离残差求解 $R(\theta)$ 与 $\mathbf{t}$**：  
     HALCON `point_line_to_hom_mat2d` 对每对点-线构造垂直距离约束（等价于将刚体变换 $\mathbf{p}' = R(\theta)\mathbf{p}_{\text{ref},k} + \mathbf{t}$ 投影至当前直线法向 $\vec{n}_i$）：
     $$d_{\perp,k} = \vec{n}_i^T \Big( R(\theta)\mathbf{p}_{\text{ref},k} + \mathbf{t} - \mathbf{q}_{\text{cur},i} \Big),\quad \min_{R(\theta)\in SO(2),\,\mathbf{t}\in\mathbb{R}^2} \sum_{k=1}^{2N} d_{\perp,k}^2$$
     - 由于优化目标仅惩罚**垂直于直线的距离**而不要求端点沿切向重合，天然免疫固定 `Search_ROI` 边界截断导致的切向滑动误差；
     - 当只有 1 条直线（$N=1$）或 $N=2$ 条平行线时，所有约束法向 $\vec{n}_i$ 线性相关，矩阵秩为 1，切向平移不可观（即孔径歧义）；
     - 当有 $N \ge 2$ 条非平行直线（如正交底边与右边：$\vec{n}_1 \approx [1, 0]^T, \vec{n}_2 \approx [0, 1]^T$）时，法向正规方程满秩，可在亚像素精度（实测 `0.13–0.65 px`）内唯一解出刚体矩阵 `Alignment_Data = [m00, m01, m02, m10, m11, m12]`（满足 $m_{00}=m_{11}=\cos\theta,\; m_{01}=-m_{10},\; m_{00}^2+m_{01}^2=1$）。

#### （3）训练与检测阶段算法是否统一？`ROI` 箭头方向 `phi` 何时算完？

| 阶段 | `.mvtool` 过程入口 | 对应 `ToolShares.hdpl` 共享内核 | 核心职责与算法统一性 |
| :--- | :--- | :--- | :--- |
| **交互选边阶段**（[`easyTouch`](../../../通用/EasyTouch交互与渲染机制深度解析.md)） | `_Train_MouseMoved` / `_Train_MouseClicked` | `MeShares_EdgesLearnComplete`（无搜索框输入，仅传光标 `(Row, Column, MaxROIExtension)`） | **独立无框学习算法**：尚不存在 `Search_ROI`，从光标附近探索边缘段、反算搜索矩形 `ROI_Out`（含 `phi`）及推荐对比度/边宽/极性。 |
| **训练模型拟合**（`_Train`） | `_Train` | **`MeShares_DoMeasureFullWithCalib`**（统一有向搜索框测量内核） | **与运行检测统一**：基于确立后的 `Search_ROI` 与 4 个训练参数提取直边并拟合 `Reference_Segment`（存入 `serialized_item_1`）。 |
| **运行期检测**（Execute） | `Determine_Alignment_With_Straight_Border` | **`MeShares_DoMeasureFullWithCalib`**（统一有向搜索框测量内核） | **与训练拟合统一**：基于同一组固定 `Search_ROI` 与相同 4 个训练参数在当前帧检测 `Found_Segment`。 |

1. **算法统一性结论与直接数值实证**：
   - **“已定搜索框后的直线检测”在训练拟合（`_Train`）与运行期检测（主执行过程）完全统一**：  
     提取 `measure_distance_between_corners.mvapp` 与 `measure_distance_segment_circle_calibrated.mvapp`（运行图像即训练参考图）的 `merlic_program.xml`，可见 `Reference_Segment` 与 `Found_Segment` 的 4 个浮点端点坐标精确到第 **16 位有效数字完全逐位相等**（如 `117.3872912519648, 1046.005832103023` 与 `120.7977435917407, 816.9969309149861`）。
   - **前期“无框交互选边（easyTouch）”才属于另一套探测入口**：在用户尚未生成 `Search_ROI` 时，easyTouch 仅接收鼠标像素坐标 `(MouseCoordinateX, MouseCoordinateY)`，走无框边缘学习与矩形推荐算法。
2. **搜索框箭头方向 `phi` 是在什么时候计算的？**
   - **走 easyTouch 路径：在 easyTouch 交互阶段就已算完**。悬停过程 `_Train_MouseMoved`（`Determine_Alignment_With_Straight_Border.mvtool`）会实时返回包含预览方向的 `TempROI`；单击确认 `_Train_MouseClicked` 调用 `MeShares_EdgesLearnComplete` 直接输出完整的 12 元 `ROI_Out`（即已包含中心 `(RowROI, ColumnROI)`、**旋转矩形箭头方向 `AngleROI` (`phi`)**、`Length1ROI`、`Length2ROI`）以及推荐的 `Edge_Contrast_Train_Out` / `Edge_Width_Train_Out` / `Edge_Transition_Train_Out`。随后 `_Train_UpdateData` / `_Train` 与运行期执行**只读取并沿用**该 `phi`，不会在运行期再自行旋转或重算 `Search_ROI` 的 `phi`。
   - **走手动绘制 `roi_rect2` 路径：由用户在画布绘制/旋转矩形时直接确定 `phi`**，再通过 `_Train_UpdateData` 写入 `ToolTrainingData` 并触发 `_Train` 按用户指定的箭头方向查找参考直线段。
   - **极性方向细节**：在全部 5 个官方 `.mvapp` 中，`Search_ROI.phi` 均指向由深色工件内部跨向浅色背景一侧（对应 `Edge_Transition_Train = dark_to_light`）；若 `easyTouch+` 追加的新边与之前边呈现相反灰度跳变，工具会提示 `此边缘与之前的训练边缘具有相反的变换`，需切换为 `any` 或手动旋转矩形箭头 `180°`。

### 2.5 训练与检测需要多少条直边？（1 个 vs 2 个 vs 3+ 个实测结论与底层数学原理）

基于 `merlic_creator.exe` 实测不同训练 ROI 数量的运行结果：

| 训练 ROI 数量与几何配置 | 能否正常训练并运行 | 实测 `Tool_State` 与耗时 | 实测几何约束与工程适用性 |
| :--- | :---: | :--- | :--- |
| **仅 1 个 ROI（1 条直边）** | **语法上允许**<br>（工程需慎用） | **`[0; 确定]`**<br>`2.175 ms`（`cable_11.png`） | **存在一维切向孔径歧义**：仅能补偿法向平移与小角度旋转。若工件沿直边切向平移（实测将连接器仅沿底边左移 `180 px`），本工具仍报 `[0; 确定]`，但无法感知切向滑移——导致下游 `识别颜色` ROI 原地不动并全部错入黑壳（输出 `unknown`、`0.0`）。**仅适用于机械导轨/治具已锁死切向自由度的场景**。 |
| **2 个近平行 ROI（如顶边 + 底边）** | **语法上允许**<br>（不推荐） | 节点不报红（`[0; 确定]`），但易导致下游整体横向错位 | 两平行边法向线性相关，与单边一样**无法观测沿平行线方向的水平切向滑动**（实测在 `measure_distance_between_corners` 仅留顶/底两横边时，面对横向偏移的 `stamped_part_2`，下游竖直段定位节点 `Prepare Intersection Point Calculation 1` 直接失配报 `[3; 无法为编号为 0 的 ROI...]`）。 |
| **2 个非平行 / 近正交 ROI（官方标准推荐）** | **推荐最低配置** | **`[0; 确定]`**<br>`4.26–4.81 ms` | 两条正交直边唯一锁定 2D 刚体全 3 个自由度 `(Tx, Ty, θ)`；运行期须**两个框都同时检出**才通过，若训练 2 框却有 1 框丢边则报 `[3; 找不到足够的边缘来对齐]`。 |
| **3 个及更多 ROI（`multivalue=true`）** | **完全支持**<br>（官方示例原生支持 3 框） | **`[0; 确定]`**<br>4 框实测 `8.042 ms`（约 `2 ms / ROI`） | 如官方 `measure_distance_between_corners.mvapp` 原生使用 3 框、实测 4 框同样正常工作。多边超定拟合可抑制局部噪声/毛刺提高精度；但**并非容错冗余**——训练了 $N$ 个框时运行时通常要求均有效检出（单框丢边会整节点报错），且耗时会随 ROI 数量近似线性增加。 |

#### 底层原理：为什么呈现上述规律？

由第 2.4(2) 节的二维刚体法向约束方程可知，平面刚体变换 $T(\theta,\mathbf{t})$ 共有 **3 个未知自由度**（转角 $\theta$、平移 $T_r$、平移 $T_c$），而每条检测直边只提供 **1 个角度观测** 与 **1 条法向线性方程** $\vec{n}_i^T \mathbf{t} = b_i$：

1. **为什么 1 个 ROI 也能返回 `[0; 确定]`，却测不出切向滑移？**
   - 有向直边可通过搜索框箭头方向 `phi` 独立解出唯一旋转角 $\theta$（这也是 1 个 ROI 面对倾斜 `cable_11.png` 时仍能准确旋转随动的原因）。
   - 但在求解平移 $\mathbf{t} = [T_r, T_c]^T$ 时，单个法向约束矩阵 $A = [\vec{n}_1^T] \in \mathbb{R}^{1\times 2}$ **秩仅为 1（欠定系统，存在 1 维零空间）**，所有满足 $\mathbf{t} = \mathbf{t}_\perp + \lambda \vec{d}_1$（$\vec{d}_1 \perp \vec{n}_1$ 为直边切向，$\lambda \in \mathbb{R}$）的平移都对应同一条无限直线。更关键的是，**运行期 `Search_ROI` 位置固定不变**——当工件沿直边切向滑动时，落在搜索框内的截取直线片段几何外形与“原地不动”完全无法区分（端点纯粹被框的左右边界切出）。求解器只能给出切向分量为零的最小范数解（或中点垂足投影解），因而**算法上必然对切向滑移“失明”**。
2. **为什么 2 条平行边（如顶边 + 底边）同样解不出横向平移？**
   - 两条平行直边的单位法向量满足 $\vec{n}_2 = \pm \vec{n}_1$，组成的方程矩阵 $A = \begin{bmatrix} \vec{n}_1^T \\ \vec{n}_2^T \end{bmatrix} \in \mathbb{R}^{2\times 2}$ 两行线性相关，**矩阵秩依然只有 1（$\text{rank}(A) = 1 < 2,\; \det(A) = 0$）**。平行线共同的切向 $\vec{d}$ 仍完整落在 $A$ 的零空间中，顶边与底边只是增加了对同一法向轴（和转角）的冗余采样，**依然无法消除沿水平线方向的平移歧义**。
3. **为什么需要“2 条方向不同且最好互相垂直（正交）”的直边？**
   - 当两条边不再平行（$\vec{n}_1 \nparallel \vec{n}_2$，夹角 $\alpha \neq 0^\circ, 180^\circ$）时，正规矩阵 $A^T A = \sum_i \vec{n}_i \vec{n}_i^T \in \mathbb{R}^{2\times 2}$ **满秩（$\text{rank}=2$）**，此时方程才存在唯一解 $\mathbf{t}$。
   - **必须强调“最好垂直”源自线性方程的条件数（精度放大因子）**：正规方程解误差对测量噪声的敏感度反比于夹角正弦 $1 / |\sin\alpha|$。当两直边正交（$\alpha = 90^\circ$）时，$A^T A = I_2$（条件数 $\kappa = 1$ 达理论最优），各方向亚像素拟合误差互不耦合放大；若两直边夹角太小（近平行锐角，如 $< 15^\circ$），极小的直线拟合角度噪声也会沿着浅交角方向被杠杆成倍放大成几十像素的平移漂移，严重时触发 `Failed to determine alignment accurately`（无法精准判断对齐）。
4. **为什么 3 个及更多 ROI 能提高精度，但不是丢边容错、且耗时线性上升？**
   - **高精度原理**：$N \ge 3$ 时法向系统 $A\mathbf{t}=\mathbf{b}$（$A\in\mathbb{R}^{N\times 2}$）成为**超定方程**，求解 $\mathbf{t}^* = (A^T A)^{-1}A^T\mathbf{b}$ 在所有边上联合最小化点线残差平方和，同时多条边联合约束 $\theta$，能有效平摊单边因局部缺口、印刷或边缘截断造成的拟合扰动。
   - **非容错与耗时原理**：`Determine_Alignment_With_Straight_Border.mvtool` 对训练注册的所有 `Search_ROI[i]` **逐个独立调用** `ToolShares.hdpl` 的 `MeShares_DoMeasureFullWithCalib` 完成特征提取与过滤，因此单帧特征抽取时间与 ROI 个数呈 $O(N)$ 线性正比（实测约 `~2 ms / ROI`）；且运行期将这些训练边视为整体刚体模型约束，不会自动忽略某个未检出框（实测训练 2 框丢 1 框即报 `[3; 找不到足够的边缘来对齐]`）。

#### 图 4：仅训练 1 个 ROI 在倾斜工件下的运行实景（`cable_11.png` 实测）

![仅训练 1 个搜索 ROI 在倾斜帧正常运行的实景截图](./images/creator_1roi_tilted_ok.png)

- **实验要点**：将训练数据裁切为仅保留底边 1 个水平 `Search_ROI` 时，工具并未报错，左下角依然返回 **`工具状态 = [0; 确定]`**，耗时缩短至 **`2.175 ms`**；在连接器仅绕底边附近旋转的场景下，单边仍可算出旋转角与法向平移。

#### 图 5：仅训练 1 个 ROI 遇到沿边水平滑移时的“孔径歧义”失配实景（`-180 px` 切向滑移实验）

![单 ROI 在切向平移时因孔径歧义导致下游取色圆脱靶的实景截图](./images/creator_1roi_slip_aperture_ambiguity.png)

- **实验要点**：保持仅 1 个底边 `Search_ROI` 且将完整连接器沿底边水平左移 `180 px`（仍落在 `404 px` 搜索框内）后，`确定与直线边缘对齐` 依然返回 `[0; 确定]`；但由于切向位移处于秩亏方程零空间中，下游 `识别颜色` 的 5 个圆形 ROI 完全留在原地并斜插在黑色壳体边缘，输出全变为 **`[unknown; unknown; unknown; unknown; unknown]`、匹配度全 `0.0`**。

#### 图 6：仅训练 2 条平行边时的横向偏移失效实景（`measure_distance_between_corners.mvapp` 去竖边实测）

![2 条平行水平边无法约束横向平移导致下游段查找报错的实景截图](./images/creator_2parallel_slip_error.png)

- **实验要点**：删去 `measure_distance_between_corners.mvapp` 中的右侧竖直框（`Index 2`），仅保留顶部与底部 2 条近平行横边运行至 `stamped_part_2`。虽然对齐节点自身未报红，但因两平行边法向矩阵仍秩亏 `rank = 1`，横向平移未被观测到，直接导致下游左侧垂直边的 `测量定向边缘段`（`Prepare Intersection Point Calculation 1`）搜索框偏离目标边缘，报 **`[3; 无法为编号为 0 的 ROI...]`** 并沿链路标红。

---

## 3. `.mvtool` 全部 12 个过程签名全集

提取自 `Determine_Alignment_With_Straight_Border.mvtool`（11 个 `public` 宿主导出接口 + 1 个 `access="local"` 内部过程）：

| # | 过程名 | 作用域 | 精确参数签名（`ic` / `io` → `oo` / `oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Determine_Alignment_With_Straight_Border` | `public` | `ic:(ToolHandle) io:(Image)` → `oo:(Used_Edges) oc:(Alignment_Data, Found_Segment, Reference_Segment, Search_ROI)` | **主执行过程**：从 `ToolHandle` 读取已训练的 `Search_ROI` 与 `Reference_Segment`，在当前图像各搜索矩形内检测直线段并联合解算 `Alignment_Data`。 |
| 2 | `Determine_Alignment_With_Straight_Border_GetAngle` | `local` | `ic:(ToolHandle, a1, a2, b1, b2)` → `oc:(Angle)` | **内部辅助过程**：计算两方向向量/线段 `(a1, a2)` 与 `(b1, b2)` 的夹角（推测用于多边夹角/正交性或相对转角计算）。 |
| 3 | `Determine_Alignment_With_Straight_Border_Info` | `public` | `∅` → `oc:(Version, Configuration, Training)` | **元数据宣告**：向 `merlic_creator.exe` 汇报版本、支持的 ROI 类型（仅 `rectangle`）、默认隐藏参数/结果列表（`AdditionalParams`）及训练模式配置。 |
| 4 | `Determine_Alignment_With_Straight_Border_Init` | `public` | `ic:(ToolHandle)` → `∅` | **实例初始化**：创建/初始化 `ToolHandle` 内部状态字典与句柄资源。 |
| 5 | `Determine_Alignment_With_Straight_Border_Load` | `public` | `ic:(ToolHandle, SerializedItems)` → `∅` | **反序列化加载**：打开 `.mvapp` 时从 `serialized_item_0`（`Search_ROI`）与 `serialized_item_1`（`Reference_Segment`）恢复训练态数据。 |
| 6 | `Determine_Alignment_With_Straight_Border_Save` | `public` | `ic:(ToolHandle)` → `oc:(SerializedItems)` | **序列化保存**：将训练得到的 `Search_ROI` 与 `Reference_Segment` 打包输出供 `.mvapp` 归档。 |
| 7 | `Determine_Alignment_With_Straight_Border_Train` | `public` | `ic:(ToolHandle, Edge_Contrast_Train, Edge_Width_Train, Edge_Transition_Train, Minimum_Edge_Completeness_Train)` → `∅` | **训练执行**：根据当前 `Training_Image`、`ROI` 与 4 个训练参数计算参考直线段并更新内部模型。 |
| 8 | `Determine_Alignment_With_Straight_Border_Train_MouseClicked` | `public` | `ic:(ToolHandle, MouseCoordinateX, MouseCoordinateY, MouseButton, ROI) io:(Training_Image)` → `oc:(ROI_Out, Edge_Contrast_Train_Out, Edge_Width_Train_Out, Edge_Transition_Train_Out)` | **easyTouch 点击回调**：确认光标选中边，生成/追加搜索矩形 `ROI_Out`，并自动更新对比度、宽度与变换方向参数。 |
| 9 | `Determine_Alignment_With_Straight_Border_Train_MouseMoved` | `public` | `ic:(ToolHandle, MouseCoordinateX, MouseCoordinateY, MouseButton, ROI) io:(Training_Image)` → `oo:(TempEdgeSegment, TempROI)` | **easyTouch 悬停回调**：光标移动时实时返回候选直边 XLD（`TempEdgeSegment`）与预览搜索框（`TempROI`）。 |
| 10 | `Determine_Alignment_With_Straight_Border_Train_RemoveData` | `public` | `ic:(ToolHandle, DataIndex)` → `∅` | **移除训练数据**：删除指定索引的训练数据并刷新训练状态。 |
| 11 | `Determine_Alignment_With_Straight_Border_Train_UpdateData` | `public` | `ic:(ToolHandle, DataIndex, ROI) io:(Training_Image)` → `∅` | **更新训练数据**：同步更换后的 `Training_Image` 或用户手动绘制/修改后的搜索 `ROI`。 |
| 12 | `Determine_Alignment_With_Straight_Border_UpdateParams` | `public` | `ic:(ToolHandle, UpdatedParameterName)` → `∅` | **参数联动回调**：参数变化时校验约束并同步内部状态。 |

---

## 4. 完整参数、训练数据与结果端口全解

> 下面严格区分**运行期端口（`execute`）**、**面板可见/可连线训练参数（`training`）**、**`ToolTrainingData` 内部训练数据**与**默认隐藏附加项（`+`）**。

### 4.1 运行期基本参数（`parameter_group="execute"`）

| 方向 | 端口名（中/英） | `base_type` / `sem_type` | 默认可见 | 含义与约束 |
| :---: | :--- | :--- | :---: | :--- |
| **输入 (`io`)** | `Image`（图像） | `iconic (byte)` / `image` | 是 | 输入处理图像（单值，不可多图，`byte` 类型）。彩色图输入时**仅使用第 1 通道（红通道）**；按训练坐标固定裁剪 `Search_ROI` 搜索（建议保持分辨率一致）。 |
| **内部 (`ic`)** | `ToolHandle` | `ctrl (integer)` / `tool_handle` | 否（宿主透传） | Creator 在 `_Init` 时分配的工具内部状态句柄，不在 ToolBoard 显示。 |

> **关键纠正**：主执行过程**不存在** `ROI`、`Calibration_Data` 或上游 `Alignment_Data` 输入端口；运行期搜索区固定使用训练期保存的 `Search_ROI`。

### 4.2 训练参数（ToolBoard 右上方，`parameter_group="training"`）

这 4 个参数在 `_Train` 过程接口中定义，直接暴露在 ToolBoard 右上方作为可调整/可连线的训练参数（并非内部私有参数）：

| 参数名（中/英） | `sem_type` / `.mvtool` 声明类型 | 范围与默认值 | 默认可见 | 含义与实测细节 |
| :--- | :--- | :--- | :---: | :--- |
| `Edge_Contrast_Train`<br>（边缘对比度训练） | `grayval` / `integer`（`[1, 255]`） | 默认 `10`（寻找对比度 `> 10`，即至少 11 灰度差的边） | 是 | **实测细节**：虽声明为 `integer`，但通过 easyTouch（`_Train_MouseClicked`）自动标定时实际写入**浮点数**（如截图中显示的 `138.73075`）；使用 easyTouch+ 添加更多边时会自动调整；亦可手动输入或连线修改。 |
| `Edge_Width_Train`<br>（边缘宽度训练） | `extent` / `integer, real`（`[0.0, 30.0]`） | 默认 `2.0` px | 是 | 描述灰度边缘本身的过渡宽度（非搜索矩形宽度）。easyTouch / easyTouch+ 选边时自动测定并随增选边缘动态调整。 |
| `Edge_Transition_Train`<br>（边缘变换训练） | `string` / `string` | 可选：`light_to_dark`（默认）、`dark_to_light`、`any` | 是 | 沿**搜索矩形 ROI 箭头方向**判断灰度跳变极性。使用 easyTouch 选边时自动测定并采用（所有 5 个官方示例最终均采用 `dark_to_light`）。 |
| `Minimum_Edge_Completeness_Train`<br>（最小边缘完整性训练） | `number` / `integer, real`（`[0.1, 1.0]`） | 默认 `0.4`（即 40%） | **否（隐藏在 `+` 中）** | 边缘轮廓在对应 `Search_ROI` 内的未受干扰比例下限。**easyTouch 不会自动确定该值，只能手动调整**；值越高，对边缘断裂/干扰的容忍度越低。 |

### 4.3 `ToolTrainingData`（离线训练数据，存储在 `.mvapp` 中，非运行期连接器）

| 名称 | 类型 / 归属 | 含义与说明 |
| :--- | :--- | :--- |
| `Training_Image` | `iconic (byte)` / `image` | 仅允许 **1 张**训练图像（插入工具时自动取当前处理图，也可点击左侧 `↓` 按钮替换，保存为 `Training_Image_*.hobj`）。 |
| `ROI` | `ctrl` / `roi` | 训练期间通过 easyTouch 或 `roi_rect2` 手绘生成的旋转矩形搜索区（12 元/矩形打包存储）。**不可直接从上游工具的运行期结果连线传入**。 |

### 4.4 输出结果（基本结果 vs 默认隐藏附加结果）

| 类别 | 结果名（中/英） | `base_type` / `sem_type` | 默认可见 | 含义与实测格式 |
| :---: | :--- | :--- | :---: | :--- |
| **基本结果** | `Alignment_Data`（对齐数据） | `ctrl (integer, real)` / `hom_mat2d` | 是 | 6 元 `double` 刚体仿射矩阵 `[m00, m01, m02, m10, m11, m12]`，将**参考/训练坐标 `(row, col)` 映射到当前图像 `(row, col)`**。 |
| **基本结果** | `Tool_State`（工具状态） | `ctrl (mixed)` / `tool_state` | 是 | MERLIC 宿主状态元组，正常为 `[0, Me_tr{"context":"Tool_State","text":"Ok"}]`。 |
| **附加结果** | `Found_Segment`（已发现段） | `ctrl` / `roi` | **否（`+`）** | 当前图像中拟合出的直线段 ROI 元组（12 元/段，类型 `'line'`，坐标为 `no_calib` 像素起止点 `[r1, c1, r2, c2]`）。 |
| **附加结果** | `Reference_Segment`（参考段） | `ctrl` / `roi` | **否（`+`）** | 训练阶段选定并拟合出的参考直线段 ROI 元组（12 元/段，类型 `'line'`，与 `serialized_item_1` 对应）。 |
| **附加结果** | `Search_ROI`（搜索 ROI） | `ctrl` / `roi` | **否（`+`）** | 用于搜索各参考边缘段的旋转矩形 ROI 元组（12 元/矩形，类型 `'rectangle'`，包含中心 `row, col, phi(rad), length1, length2`）。 |
| **附加结果** | `Used_Edges`（已使用边缘） | `iconic` / `xld` | **否（`+`）** | 实际参与当前帧直线拟合与对齐解算的亚像素边缘 XLD 轮廓。 |
| **附加结果** | `Processing_Time`（处理时间） | `ctrl (double)` / `profiling` | **否（`+`）** | 最近一次执行耗时（ms）。 |
| **宿主触发** | `Default_Trigger` | `TriggerParameter` | 是 | 执行完成后向后续串行节点发送触发信号。 |

> 注：在部分官方 `.mvapp` 示例（如 `measure_distance_between_corners` 展开了 `Found_Segment`，`measure_distance_segment_circle_calibrated` 展开了 `Search_ROI`）中，作者手动点开了个别附加结果的 `+` 按钮以便在画布叠加显示，并不改变其出厂默认隐藏属性。

#### 图 7：展开全部隐藏训练参数与附加结果端口实景（`+` 全展开视图）

![展开全部隐藏训练参数与附加结果端口的实景截图](./images/creator_expanded_all_ports.png)

- **界面要点**：
  - 右上角展开 `+` 后可见隐藏训练参数 **`最小边缘完整性训练 = 0.4`**（`Minimum_Edge_Completeness_Train`）；
  - 左下角展开 `+` 后完整呈现全部 5 个附加结果端口与基本结果：**`已使用边缘`、`对齐数据`、`已发现段`、`参考段`、`搜索 ROI`、`处理时间 = 4.812`、`工具状态 = [0; 确定]`**，右下角状态栏显示本次耗时 `4.81 毫秒`。

### 4.5 搜索框（`Search_ROI`）与检测直线（`Found_Segment`）的顺序及对应关系

**明确结论（全部 5 个官方 `.mvapp` 直接实证）：`Search_ROI`、`Reference_Segment`、`Found_Segment` 均有固定且严格一一对应的索引顺序 `i = 0, 1, 2, ...`！**

1. **排序依据**：数组下标顺序完全由**训练阶段用户添加/确认搜索 ROI 的先后次序**决定（依次保存在 `ToolTrainingData/ROI` 与 `serialized_item_0` 中），与框在图像中自上而下或自左向右的物理空间顺序无关（例如 `measure_distance_between_corners.mvapp` 的 3 个 ROI 实测顺序为 `Index 0=顶边`、`Index 1=底边`、`Index 2=右边`）。
2. **三者严格同序映射**（每条记录占 12 个元组元素）：
   $$\text{Search\_ROI}[i] \;\xrightarrow{\text{框内检出直线}}\; \text{Found\_Segment}[i] \;\xleftrightarrow{\text{参与刚体配准}}\; \text{Reference\_Segment}[i]$$
   - 以 `recognize_color_of_cables.mvapp` 为例：`Index 0` 始终对应**底边水平搜索框与底边直边**（中心 `(1632.26, 1304.99)`），`Index 1` 始终对应**右侧竖直搜索框与右边直边**（中心 `(1040.01, 2049.94)`）。
   - **线段端点方向秩序**：从 5 个 `.mvapp` 数据提取显示，`Reference_Segment[i]` 与 `Found_Segment[i]` 的起点 `(r1, c1)` $\to$ 终点 `(r2, c2)` 也具有稳定朝向规律——沿线方向始终位于搜索框箭头法向 `phi` 逆时针 `+90°` 侧，从而确保计算旋转角时不会出现 $180^\circ$ 反向翻转。
   - **注意**：若在训练模式下使用删除/重排操作（`_Train_RemoveData`），对应下标将被移除并由后续 ROI 顺位前移。

---

## 5. 工具流程图与全生命周期时序图

### 5.1 内部执行流程图 (`flowchart TD`)

```mermaid
%%{init: {'themeVariables': {'fontSize': '16px'}, 'flowchart': {'nodeSpacing': 22, 'rankSpacing': 28}}}%%
flowchart TD
    INIT["_Init(ToolHandle) / _Info()<br/>初始化字典句柄并向 Creator 宣告支持 roi_rect2 与训练模式"]
    LOAD["_Load(ToolHandle, SerializedItems)<br/>恢复 Search_ROI 与 Reference_Segment"]
    INIT --> LOAD

    ET["_Train_MouseMoved / _Train_MouseClicked<br/>easyTouch 悬停预览轮廓与 ROI，点击自动标定对比度/边宽/极性"]
    DRAW["手动绘制或编辑 roi_rect2 / 替换 Training_Image<br/>触发 _Train_UpdateData / _Train_RemoveData"]
    TRAIN["_Train(...) -> _Save(...)<br/>抽取红通道拟合 Reference_Segment 并持久化 serialized_item_0/1"]

    LOAD -. "进入训练模式" .-> ET --> TRAIN
    LOAD -. "进入训练模式" .-> DRAW --> TRAIN

    EXEC["主执行 Determine_Alignment_With_Straight_Border(Image)<br/>校验 byte 图像并 access_channel 提取第 1 通道(红通道)"]
    SEARCH["在固定 Search_ROI 内调用 create_metrology_model -> add_metrology_object_line_measure<br/>set_metrology_object_param (min_score, 'first', dist=2) -> apply_metrology_model"]
    SOLVE["get_metrology_object_result 取 Found_Segment 与 Used_Edges<br/>point_line_to_hom_mat2d('rigid') 求解 2D 刚体矩阵 Alignment_Data"]
    OUT["输出 Alignment_Data, Found_Segment, Reference_Segment, Search_ROI, Used_Edges<br/>Tool_State=[0, Ok] -> Default_Trigger"]
    ERR["若边缘缺失/无法准确对齐/输入类型错误<br/>Tool_State 返回非零状态并标红节点"]

    LOAD --> EXEC
    TRAIN --> EXEC
    EXEC --> SEARCH --> SOLVE
    SOLVE -- "成功" --> OUT
    SOLVE -- "失败/退化" --> ERR
```

### 5.2 全生命周期调用时序图 (`sequenceDiagram`)

```mermaid
%%{init: {'themeVariables': {'fontSize': '15px'}}}%%
sequenceDiagram
    autonumber
    actor User as 开发者 / 运行态触发
    participant Creator as merlic_creator.exe (Qt6 + HDevEngine)
    participant Tool as Determine_Alignment_With_Straight_Border.mvtool
    participant Core as ToolShares.hdpl / halcon.dll
    participant Down as 下游节点 (如 Recognize_Color / Align_Image)

    Note over User,Down: 阶段 A：加载与面板初始化
    Creator->>Tool: Determine_Alignment_With_Straight_Border_Info()
    Tool-->>Creator: Version, Configuration(仅启用 roi_rect2, AdditionalParams), Training
    Creator->>Tool: Determine_Alignment_With_Straight_Border_Init(ToolHandle)
    Tool-->>Creator: 初始化 ToolHandle 状态句柄
    opt 打开已有 .mvapp 工程
        Creator->>Tool: _Load(ToolHandle, [serialized_item_0, serialized_item_1])
        Tool-->>Creator: 恢复 Search_ROI 与 Reference_Segment
    end

    Note over User,Down: 阶段 B：训练模式交互与模型持久化
    User->>Creator: 切换到「训练」缩略图，使用 easyTouch / easyTouch+ 悬停直边
    Creator->>Tool: _Train_MouseMoved(ToolHandle, X, Y, Button, ROI, Training_Image)
    Tool->>Core: 局部边缘探测与建议搜索框计算
    Core-->>Tool: TempEdgeSegment, TempROI
    Tool-->>Creator: 画布实时高亮预览直边与矩形框
    User->>Creator: 单击确认选边（或按住 Ctrl 追加多条正交边）
    Creator->>Tool: _Train_MouseClicked(...)
    Tool-->>Creator: ROI_Out, Edge_Contrast_Train_Out, Edge_Width_Train_Out, Edge_Transition_Train_Out
    Creator->>Tool: _Train_UpdateData(...) -> _Train(ToolHandle, 4个训练参数)
    Tool->>Core: 提取红通道、验证完整度并拟合 Reference_Segment
    Creator->>Tool: _Save(ToolHandle)
    Tool-->>Creator: SerializedItems -> 写入 serialized_item_0 / 1

    Note over User,Down: 阶段 C：处理模式运行周期
    loop 每帧运行 (F5 / F6 / Trigger)
        User->>Creator: 触发执行，传入当前 Image
        Creator->>Tool: Determine_Alignment_With_Straight_Border(ToolHandle, Image)
        Tool->>Core: create_metrology_model + add_metrology_object_line_measure + apply_metrology_model (HXLDFloatRegressionLineOutlier)
        Tool->>Core: point_line_to_hom_mat2d('rigid', Reference_Endpoints, Found_LineEndpoints)
        Core-->>Tool: Used_Edges (gen_contour_polygon_xld), Found_Segment, Alignment_Data
        Tool-->>Creator: 返回输出端口与 Tool_State / Processing_Time
        Creator->>Down: 传递 Alignment_Data（下游 ROI 随动或整图对齐）与 Default_Trigger
    end
```

---

## 6. 官方示例工程实测配置与数值验算

以下数据均直接提取自 `examples/mvapps/` 中全部 5 个使用本工具的 `.mvapp` 内 `merlic_program.xml`，并对其几何变换残差进行了离线计算复核：

| 示例工程 | 节点 ID | 选定边数 & 方向 (`ref_ang`) | 训练参数实测值 (`Contrast` / `Width` / `Transition` / `Completeness`) | `Alignment_Data` 转角 & 点线拟合残差 | 耗时 (`ms`) | 下游消费方式 |
| :--- | :---: | :--- | :--- | :--- | ---: | :--- |
| `check_correct_filling_in_3d_height_images.mvapp` | `#36` | 2 条近正交边：<br>`-2.15°`、`+89.65°(-90.35°)` | `102.623668` / `1.035294` / `dark_to_light` / `0.4` | `θ = -1.8263°`<br>点线残差 `0.13–0.56 px` | `6.862` | `#37(Count_In_Back_Light).Alignment_Data`（ROI 随动） |
| `create_image_with_overlays.mvapp` | `#2` | 2 条近正交边：<br>`-0.17°`、`-90.06°` | `74.611246` / `1.545455` / `dark_to_light` / `0.4` | `θ = -0.7069°`<br>点线残差 `0.23–0.29 px` | `7.829` | `#8(Add_Overlay_To_Image).Alignment_Data`（叠加图元随动） |
| `measure_distance_between_corners.mvapp` | `#105` | 3 条边界（两横一纵）：<br>`+179.15°`、`-1.23°`、`-81.96°` | `105` / `3.5` / `dark_to_light` / `0.4` | `θ ≈ 0.0°`（单位矩阵）<br>点线残差 `0.0000 px` | `15.051` | `#106` & `#107(Measure_Oriented_Edge_Segment).Alignment_Data` |
| `measure_distance_segment_circle_calibrated.mvapp` | `#112` | 2 条近正交边：<br>`+0.65°`、`-84.84°` | `70` / `2.5` / `dark_to_light` / `0.4` | `θ ≈ 0.0°`（单位矩阵）<br>点线残差 `0.0000 px` | `8.368` | `#113`、`#115(Measure_Circle)` & `#116(Measure_Longest_Edge_Segment)` |
| `recognize_color_of_cables.mvapp` | `#2` | 2 条近正交边：<br>`-0.33°`（底边）、`-89.85°`（右侧边） | `138.730748` / `3.743902` / `dark_to_light` / `0.4` | `θ = -5.8881°`<br>点线残差 `0.16–0.65 px` | `9.989` | `#3(Recognize_Color).Alignment_Data`（5 个取色圆 ROI 随动） |

> **关键观察**：`Search_ROI` 在 `create_image_with_overlays`、`check_correct_filling_in_3d_height_images` 和 `recognize_color_of_cables` 中虽然输出端 `Found_Segment` 相对于 `Reference_Segment` 已发生倾斜与平移，但残差均控制在 **亚像素级（`< 0.65 px`）**，印证多边刚体最小二乘联合求解机制。

### 6.2 多工程真实界面对照（全部为 MERLIC Creator 实景截图）

#### 图 8：展开 `已发现段` 结果与三边约束多分支拓扑（`measure_distance_between_corners.mvapp`）

![measure_distance_between_corners 中的确定与直线边缘对齐实景图](./images/creator_corners_found_segment.png)

- **界面要点**：左下角结果区通过 `+` 展开了 **`已发现段`（`Found_Segment`）**；左侧「工具流程」显示单个对齐节点的 **`对齐数据` 一分二**同时驱动两个并行 `测量定向边缘段` 工具；右侧参数区为整数型手动微调值（`105` / `3.5` / `暗到亮`），耗时 `4.18 毫秒`。

#### 图 9：展开 `搜索 ROI` 与一分三驱动多个下游测量工具（`measure_distance_segment_circle_calibrated.mvapp`）

![measure_distance_segment_circle_calibrated 中的确定与直线边缘对齐实景图](./images/creator_calibrated_search_roi.png)

- **界面要点**：左下角展开了 **`搜索 ROI`（`Search_ROI`）** 端口；输出 `对齐数据` 一分三同时接入 2 个 `测量圆` 与 1 个 `测量最长边缘段`。即便工程包含相机标定流程，本工具本身仍工作在**像素坐标系**下（无 `标定数据` 输入），耗时 `2.75 毫秒`。

#### 图 10：3D 高度图转 8 位后的倾斜工件对齐（`check_correct_filling_in_3d_height_images.mvapp`）

![check_correct_filling_in_3d_height_images 中的确定与直线边缘对齐实景图](./images/creator_3d_height_tilt.png)

- **界面要点**：因为本工具仅支持 `byte` 单通道图像，3D 高度图必须先经过上游 `将灰度范围缩放为 8 位` 节点再连入本工具。图中工件明显左倾，但固定位置的两个紫色 `Search_ROI`（尤其下方宽达 `162 × 372 px` 的搜索框）仍完整覆盖底边与右侧边界并成功输出给下游 `在背光中计数`，耗时 `2.95 毫秒`。

#### 图 11：规则印刷标签边界对齐与叠加层联动（`create_image_with_overlays.mvapp`）

![create_image_with_overlays 中的确定与直线边缘对齐实景图](./images/creator_overlays_label.png)

- **界面要点**：针对条码标签左上角两条正交边缘建立对齐（`74.611246` / `1.5454545` / `暗到亮`），将 `对齐数据` 传给下游 `添加图像叠加层`，使文字/图形叠加随标签位姿同步偏移，耗时 `5.15 毫秒`。

#### 图 12：下游节点接收 `对齐数据` 后的连接形态（`recognize_color_of_cables.mvapp` 下游 `识别颜色`）

![识别颜色工具接收对齐数据的实景图](./images/creator_downstream_recognize_color.png)

- **界面要点**：切换到下游 `识别颜色` 工具可见，其顶部分别从 `从文件获取图像` 接收原始 `图像`，从 `确定与直线边缘对齐` 接收 `对齐数据`——印证本工具**只传变换矩阵、不改原图**的 ROI 随动机制。

#### 图 13：倾斜工件帧下下游 `识别颜色` ROI 随动效果（`cable_11.png` 实测）

![倾斜工件下下游识别颜色 ROI 随动实景图](./images/creator_downstream_tilted_roi.png)

- **界面要点**：将处理图切换为大幅倾斜的 `cable_11.png` 后，原图本身并未旋转；下游 `识别颜色` 借助 `对齐数据` 将 5 个圆形取色 ROI **整组顺时针旋转并平移跟踪至倾斜后的 5 根彩色线缆上**，准确输出 `已识别颜色 = [purple; red; blue; yellow; purple]`，`工具状态 = [0; 确定]`，耗时 `6.36 毫秒`。

---

## 7. 原参考文档纠偏清单与常见使用排错

### 7.1 对原 `Determine_Alignment_With_Straight_Border.md` 的修正说明

| 原文档位置 | 原文问题 | 修正后事实 |
| :--- | :--- | :--- |
| 第 3 节第 97 行（及官方手册同源段落） | 称*“在图像中绘制 ROI 或将 ROI 参数连接至前一工具的结果……进行测量”* | **错误（手册复制粘贴遗留）**。本工具主执行过程**无 `ROI` 输入端口**，运行期无法连接上游 ROI；只能在训练模式下通过 easyTouch 或 `roi_rect2` 手绘搜索 ROI（存入 `ToolTrainingData`）。 |
| 第 2.2 节第 53–70 行 | 将 4 个训练参数归类为*“内部辅助过程专属参数（过程 `_Train` 内部 ic 参数）”* | **定位不准确**。这 4 个参数正是 ToolBoard 右上方直接暴露给用户的**训练参数**（前 3 项默认可见，第 4 项 `Minimum_Edge_Completeness_Train` 在 `+` 下），可手动修改或连线。 |
| 第 2.1 节第 42–48 行 | 未标注基本结果与隐藏结果；`Image` 说明有缺字病句；未提 `Edge_Contrast_Train` 实测写入浮点数 | 仅 `Alignment_Data` 与 `Tool_State` 默认可见，`Found_Segment`、`Reference_Segment`、`Search_ROI`、`Used_Edges`、`Processing_Time` 默认均隐藏在 `+` 中；easyTouch 自动标定的 `Edge_Contrast_Train` 实测为高精度 `real` 值。 |
| 第 3 节第 101–104 行 | 将 `edges_sub_pix` / `fit_line_contour_xld` / `vector_angle_to_rigid` 写成底层算子实现，且正文中混入某单个工程的 `105` 采样值 | 经对运行中 `merlic_creator.exe` 进行 Frida 动态插桩实证：运行期**实际采用 HALCON 2D Metrology（`create_metrology_model` + `add_metrology_object_line_measure` + `set_metrology_object_param` + `apply_metrology_model` $\to$ `HXLDFloatRegressionLineOutlier`）找线**与 **`point_line_to_hom_mat2d('rigid', ...)`** 刚体解算，`edges_sub_pix` 与 `fit_line_contour_xld` 实测调用次数均为 `0`；且工具通用默认对比度为 `10`、默认极性为 `light_to_dark`。 |
| 全文缺失 | 未说明 `Alignment_Data` 矩阵方向、固定 `Search_ROI` 约束、无标定输入与 `serialized_item_0/1` 对应关系 | 已补充数学验算：`Alignment_Data` 映射方向为 `参考坐标 -> 当前坐标`；搜索区运行期固定；无 `Calibration_Data` 支持（仅像素坐标）；`serialized_item_0` 存 `Search_ROI`，`serialized_item_1` 存 `Reference_Segment`。 |

### 7.2 实战调优与常见状态提示（摘自 `tools_zh_CN.qm`）

1. **搜索框大小权衡**：搜索矩形方向垂直于直边，**长度**决定拟合区间，**宽度**决定运行期允许工件法向偏移的最大余量。工件移动超出 `Search_ROI` 范围会触发边缘查找失败。
2. **与 `Determine_Alignment_With_Matching` 选型对比**：
   - 若工件具有**独特、稳定的闭合/复杂纹理轮廓**且旋转角度大（例如 360° 全向旋转），优先用 `Determine_Alignment_With_Matching`（基于形状/相关性模板匹配）；
   - 若工件外形规则但内部纹理变化大（如不同颜色线束、不同型号接插件），但外框具有**两条清晰近正交的直边**，且偏移在搜索框可覆盖范围内，则本工具速度更快（实测 `6.8–15 ms`）且抗内部图案干扰能力强。
3. **常见 `Tool_State` 异常排查**（核验自 `tools_zh_CN.qm` 中的实际词条）：
   - `Failed to find enough edges for alignment`（找不到足够的边缘来对齐） / `Could not find suitable edge for ROI(s) No.: %1`：检查目标是否移出 `Search_ROI`，或当前图像对比度下降/极性反转，可适当调低 `Edge_Contrast_Train` 或 `Minimum_Edge_Completeness_Train`。
   - `Failed to determine alignment accurately`（无法精准判断对齐）：所选直边共线或近乎平行（孔径歧义），或局部干扰导致拟合偏差过大；建议用 easyTouch+ 重新选择至少两条近正交直边。
   - `Note: This edge has an opposite transition compared to the previously trained one`（此边缘与之前的训练边缘具有相反的变换）：easyTouch+ 选中的新边极性与已选边相反，可手动将 `Edge_Transition_Train` 改为 `any` 或调整 ROI 方向箭头。
   - `The pixel type of the input image is not correct. Only byte images can be processed.`：输入图像非 `byte` 整型图像（如 16 位深度图直接连入未先做 `将灰度范围缩放为 8 位` 预处理）。

#### 图 14：边缘查找失败时的 `Tool_State` 报错与错误传递实景

![确定与直线边缘对齐边缘检测失败标红报错实景图](./images/creator_error_tool_state.png)

- **界面要点**：当当前处理图（图中替换为 `bent_leads_01.png`）在固定 `Search_ROI` 与训练参数下无法匹配足够直边时，左下角 **`工具状态` 明确报 `[3; 找不到足够的边缘来对齐]`**（耗时 `0.92 毫秒`）；同时 ToolBoard 左侧标签与左侧「工具流程」中的本节点均显示**红色错误图标 `×`**，并将错误状态传递至下游依赖该对齐数据的节点（`识别颜色`、`评估表达式`）。

### 7.3 混料与异常工件行为实测矩阵及工程防错建议

在产线实际运行中，如果视野中混入非训练目标工件或异常来料，工具表现严格取决于两个 `Search_ROI` 内部实际检出的直边特征。以下为直接基于 `merlic_creator.exe`（以 `recognize_color_of_cables.mvapp` 两框正交训练模型为基准）实测得到的行为规律：

| 混料 / 异常场景 | 实验构造（实测输入） | `merlic_creator.exe` 实测 `Tool_State` | 对 `Alignment_Data` 与下游的影响 | 根因说明 |
| :--- | :--- | :--- | :--- | :--- |
| **场景 1：两框全空，找不到任何合格特征** | ① 同分辨率 `2448×2048` 纯白无边图；<br>② 异物图像 `bent_leads_01.png` | **`[3; 找不到足够的边缘来对齐]`**<br>节点标红 `×` | 不更新有效对齐矩阵；错误沿工具链传递至下游 `识别颜色`、`评估表达式` | 所有 `Search_ROI` 均未检出满足对比度、宽度、极性与完整度的直边 |
| **场景 2：仅 1 个框找到特征，另 1 框丢边** | 保留 `cable_01` 清晰底边（ROI 0），抹去右侧竖边（ROI 1 置白） | **`[3; 找不到足够的边缘来对齐]`**<br>节点标红 `×` | **直接报错拒算**，不会仅用单条受孔径歧义制约的直边强行输出矩阵 | 已训练 2 条边时，缺失其一即不满足对齐数量/约束要求 |
| **场景 3A：不同工件特征角度偏差过大 / 极性 / 完整度不符** | 底边正常，右侧框内放置高对比度斜边（实测偏转约 `12.2°`） | **`[3; 找不到足够的边缘来对齐]`**<br>节点标红 `×` | 单框直边提取阶段即过滤拒收，不输出 `Alignment_Data` | 搜索框内部围绕预设法向存在角度容差限制，过大倾斜角（以及反转极性、破损长度 `< 40%`）会触发丢边 |
| **场景 3B：两框各自检出直边，但边间夹角与参考模型轻微/中度冲突** | 保留 `cable_01` 水平底边（`0°`），右侧框拼入 `cable_11` 倾斜右边缘（`-5.89°`） | **`[0; 确定]`**（`4.677 ms`，**不报错**） | 内部按最小二乘对互相矛盾的两边做折衷刚体拟合，输出一个偏折约数度的**失真矩阵** | 单框内 `-5.89°` 仍在搜索角度容差内，且工具未因 `~5.89°` 的刚体残差拒绝对齐 |
| **场景 3C：异种/不同尺寸工件在两框内均生成假正交特征（最危险混料工况）** | 保持底边不动，将右侧竖直黑→白边向右平移 `+55 px`（模拟宽度不同的方正错料） | **`[0; 确定]`**（`5.043 ms`，**完全不报错**） | 忠实输出向右侧错移 `+55 px` 的 `Alignment_Data`！实测下游 `识别颜色` 的 5 个取色圆 **整体斜插进黑色连接器壳体中**，将紫线错认成 `red`（首框置信度跌至 `0.489`），而对齐节点自身仍亮绿正常 | 工具**没有任何工件全局外观或几何边距比例校验**——它只检查每个固定 `Search_ROI` 内是否各自存在符合局部参数的黑/白直边 |

> **工程防错建议（避免场景 3B / 3C 导致“对齐亮绿但下游全错”的静默失效）**：
> 1. **收紧 `Search_ROI` 与训练门限**：搜索框宽度只留实际允许公差（避免过大框吞入内部丝印、倒角或异料边界）；在边缘清晰时将 `Minimum_Edge_Completeness_Train` 由默认 `0.4` 适当提高到 `0.7–0.85`。
> 2. **在下游增加几何自检节点**：展开隐藏输出 `Found_Segment` 与 `Reference_Segment`，接出至 `评估表达式`（`Evaluate_Expression`）或对齐残差校验工具，监控两直边夹角变化量 $|\Delta\alpha|$ 是否接近 `0°` 以及变换后点线残差是否超限（超出即判定混料或异常变形）。
> 3. **存在同框相似异形件混料风险时切换匹配路线**：改用或串联 [`Determine_Alignment_With_Matching`](../通过匹配确定对齐/Determine_Alignment_With_Matching.md)，依靠全局轮廓/纹理匹配分数拦截错料。

---

## 8. 阶段 `A2` 审核校验与双语手册 / `quick_info` / QM / 26.10 RN 对账 `[观测事实]`

| 核对维度 | 实测结论 |
| :--- | :--- |
| **`.mvtool` 真值校验** | `34,604` B，SHA-256 `fb79abd345fc22851c530eae89b6fc49ee284cb58b05fe0cdb8617f3ce512bca`，`halcon_version="26.05.0.1"`，`12` 过程 / `7` 主端口（`<docu>` `7/7` 完整） |
| **`HDevProcedureCall::Execute` 导出复核** | **已核验**：`audit_halcon_symbols.ps1` 此前仅查 `halconcpp.dll` 而提示未命中；本批直接在既有 REA `hdevenginecpp.dll`（`ev_3fc52438...`）确认存在 **`ord=806 addr=0x18002b990 ?Execute@HDevProcedureCall@HDevEngineCpp@@QEAAXXZ`** |
| **REA 补采与 `_Load`/`_Save` 机制实证** | 补采 `recognize_color_of_cables.mvapp`（`ev_3064f2c7...`，`10` 唯一节点 / `14` 条目），确认 `Determine_Alignment_With_Straight_Border_1/` 除 `Training_Image_3.hobj`（`15.05 MB`）外，**额外持久化 `serialized_item_0`（`552` B）与 `serialized_item_1`（`541` B）**，正是本工具拥有 `_Load`/`_Save` 而 4 个匹配工具没有的直接证据 |
| **中文手册漏列与拼写瑕疵** | `zh-cn` 手册仅列 `5` 份示例（漏列 `observability_*.mvapp` 与 `containers\rte\data\recognize_color_of_cables.mvapp`，实为 **`7/37`**），且误拼 `check_correct_filling_on_3d_height_images.mvapp`（实为 `in`） |
| **`quick_info` & `tools_zh_CN.qm`（`17` 词条）** | `quick_info` 一致建议“至少两条不同方向边缘段”；`.qm` 文案准确（`Found_Segment`=`已发现段`、`Reference_Segment`=`参考段`） |
| **26.10 `release_notes.html`** | `0` 处直接提及 |
