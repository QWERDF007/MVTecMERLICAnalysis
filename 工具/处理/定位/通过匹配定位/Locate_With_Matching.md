# `Locate_With_Matching`（通过匹配定位）逆向分析与修正版技术说明

> **分析目标**：[`merlic_creator.exe`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/merlic_creator.exe) 中的「通过匹配定位」（`Locate_With_Matching`）工具  
> **工具源文件**：[`Locate_With_Matching.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Locate_With_Matching.mvtool)（`34,180` B，`halcon_version="26.05.0.1"`，导出 **9** 个 `public` 过程；`<xb>` 过程体加密）  
> **共享依赖库**：[`ToolShares.hdpl`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/.internal/ToolShares.hdpl)（共用 7 个 `MeShares_Matching*` 过程）  
> **官方手册**：[中文手册 `locate_with_matching.html`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/help/manual/zh-cn/Content/Tool_reference/Processing/Position_determination/locate_with_matching.html) | [快速提示](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/help/quick_info/zh-cn/Content/Tools/Locate_with_matching/locate_with_matching.html)  
> **对照审查基准**：[`Locate_With_Matching.md`（原参考文档）](file:///D:/Project/MVTec%20MERLIC工具说明/分析/通用/工具/处理/定位/通过匹配定位/Locate_With_Matching.md)  
> **官方示例工程**：[`measure_distance_to_center_led.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/measure_distance_to_center_led.mvapp)  
> **家族关联与算法总论**：[`匹配族工具关联与算法原理深度解析.md`](file:///D:/Project/MVTecMERLICAnalysis/工具/匹配族工具关联与算法原理深度解析.md)

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

1. **直接观测事实**：
   - **REA 原生二进制取证（`rea@6.10.1`）**：核实 [`halconcpp.dll`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/halconcpp.dll) 导出 `HShapeModel::FindShapeModel` / `HNCCModel::FindNccModel` 及 `HCalibData` 系列接口，[`halcon.dll`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/halcon.dll) 内嵌 `CIPFindShapeModel`、`CIPFindNCCModel` 与 `max_deformation` 参数符号；与 [`tools_zh_CN.qm`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/tools_zh_CN.qm) 中 `[Locate_With_Matching] 'Matching failed'` / `'No object was found.'` 一致。
   - **`.mvtool` 真实结构**：[`Locate_With_Matching.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Locate_With_Matching.mvtool) 定义 **9** 个 `public` 过程（`0` 个 `local` 过程，无 `_Save`/`_Load`/`_UpdateParams`），是 `MeShares_Matching*` 家族中**唯一原生接收 `Calibration_Data`** 的工具，同时也是唯一将 `Maximum_Number_Of_Objects` 默认值设为 **`1`**（范围 `[0, 100]`）的定位工具。
   - **`.mvapp` 与 Creator 实机实证**：解析 `measure_distance_to_center_led.mvapp`（含 3 个复用同一中部 LED 原型的定位实例 `LED Center` / `LED Left` / `LED Right`，零 `serialized_item_*` 文件），并在 [`merlic_creator.exe`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/merlic_creator.exe) 中实测：**有标定 vs 清空 `Calibration_Data`** 使输出坐标从毫米 `(-0.5929, 0.5897)` 切换为像素 `(619.2518, 491.3641)`（且 `Orientation` 实测为**弧度** `0.04617 rad`）；清空 `Search_ROI` 并设 `Maximum_Number_Of_Objects = 3` 成功同时定位全部 3 颗 LED。
2. **算法级推断**：
   - 推断内部在 `MeShares_MatchingFindModel` 返回的像素级 `(Row, Column, AngleRad)` 基础上，当 `Calibration_Data` 非空时调用 HALCON 相机标定映射（类似 `image_points_to_world_plane`）进行去畸变与世界平面透视变换，并同时将标定后物理坐标写入输出点 ROI `Center_Points`（实测点 ROI 结构第 7–8 字段记录世界 `(Y, X)`）与独立 `X`、`Y` 实数元组。
3. **未观测 / 未知项**：
   - `.mvtool` `<xb>` 加密体未解密，`Calibration_Data` 存在时 `Orientation` 输出相对标定世界坐标轴还是图像坐标轴的细粒度符号约定（未对大俯仰斜拍镜头标定做实测验证）保留为未观测细节。

---

## 1. 宿主、`.mvtool` 与 `ToolShares.hdpl` 架构

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | [`merlic_creator.exe`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/merlic_creator.exe) | 调 `_Info`/`_Init`；加载工程时用 `Training_Image_5.hobj` + `Training_Search_ROI` 自动重构模型；把上游 `Determine_Pixel_Size` / `Calibrate_Camera` 的 `Calibration_Data` 及对齐矩阵 `Alignment_Data` 传入工具，并把 `Center_Points`（点 ROI）直接透传给下游几何测量工具（如 `Measure_Point_To_Point`）。 |
| **工具逻辑层** | [`Locate_With_Matching.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Locate_With_Matching.mvtool) | 负责将 `Search_ROI` 随 `Alignment_Data` 变换，调用 `MeShares_MatchingFindModel` 查找 $1..100$ 个实例，再叠加 `Calibration_Data` 完成物理坐标转换并封装点 ROI `Center_Points`、`X`、`Y`、`Orientation`。 |
| **共享匹配内核层** | [`ToolShares.hdpl`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/.internal/ToolShares.hdpl) | 与 `通过匹配确定对齐`、`通过匹配计数` 完全共享相同的 7 个 `MeShares_Matching*` 过程及 `easyTouch` 交互管线。 |

---

## 2. 功能定位、实景界面与定位坐标映射原理

### 2.1 一句话概括功能
**通过形状或灰度相关性（ZNCC）模型在限制或全局搜索域中亚像素精确定位单个或多个目标实例，并在可选 `Calibration_Data` 支持下输出消除镜头畸变后的实际物理世界坐标 `(X, Y)`、相对训练模型的偏转角 `Orientation`、可直接用于后续测量连线的点 ROI `Center_Points` 以及匹配度 `Score`。**

### 2.2 MERLIC Creator 真实界面实景对照

#### 图 1：官方手册 UI 结构标注图（`locate_with_matching.png`）

![Locate_With_Matching 官方手册界面标注](./images/manual_locate_matching_ui.png)

- **界面要点**：
  - 顶部接入三股上游输入：`图像`、`标定数据`（`Calibration_Data`，默认可见）与 `对齐数据`（`Alignment_Data`）；
  - 默认露显 `最低分值`（`0.5`）、`方向容差`（`30.0°`）、`最大对象数量`（**默认 `1`**）与右上角 `匹配方法训练`（`基于形状`）；
  - 底部基础输出一口气展示 **`中心点`**（点 ROI 图标）、**`匹配度`**、**`X 轴`**、**`Y 轴`**、**`方向`** 与 **`工具状态`**（可见物理毫米坐标 `-0.8286591, -0.7000740`）。

#### 图 2：`measure_distance_to_center_led.mvapp` 全端口展开实景（`LED Center`）

![MERLIC Creator 中通过匹配定位全端口展开实景](./images/creator_locate_led_expanded.png)

- **实景要点**：
  - 上游同时连接 `从文件获取图像.图像`、`确定像素大小.标定数据` 与 `通过匹配确定对齐.对齐数据`；
  - 展开 `+` 后露显 `处理区域`、`搜索 ROI`、`变形容差 = 1`、`最大重叠 = 50` 以及右上全部 6 项训练参数（`36.0 / 3 / 6 / 29 / 基于形状 / 使用极性`）；
  - 图形窗口精准定位出中部 LED 轮廓（绿色边缘）与蓝色 `Search_ROI`、中心紫色十字标线，输出 `匹配度 = 0.99`、`X = -0.5928675`、`Y = 0.58966118`、`方向 = 0.04617022`（弧度）、`处理时间 = 2.744 ms`、`工具状态 = [0; 确定]`，并将 `中心点` 传入下游 `Distance Center To Selected LED`（`Measure_Point_To_Point`）。

#### 图 3：训练模式与“单原型训练 + 分区 `Search_ROI`”工程架构

![通过匹配定位训练模式实景图](./images/creator_locate_led_training_mode.png)

- **训练态与复用规律实证**：点击左侧 `训练` 进入训练模式，蓝色模型框紧密包裹正中第 2 颗 LED。对比工程内全部三个定位节点 `LED Center`（#5）、`LED Left`（#6）、`LED Right`（#7）的 `<ToolTrainingData>`：三者竟然**全部把模型 ROI 画在同一颗正中 LED（`Col ≈ 611–613`）上**，仅在运行期凭各自不同的 **`Search_ROI`**（分别圈住中、左、右三颗 LED 并将左右两侧 `Orientation_Tolerance` 放宽至 `180°`）各自定位对应器件——避免重复选样同时保证了所有目标使用完全一致的坐标原心标准。

---

### 2.3 核心原理：`Alignment_Data` 与 `Calibration_Data` 的分工及坐标格式

1. **为什么 `Locate_With_Matching` 还要接 `Alignment_Data`？（不矛盾吗？）**
   - 不矛盾：上游 `Determine_Alignment_With_Matching` 通常锁定**整块载板/产品大基准框**（粗对齐），而下游 `Locate_With_Matching` 负责在载板随动后的局部 **`Search_ROI`** 内精确定位**会单独轻微歪斜或独立偏移的子元器件**（例如图 2 中的三颗引脚细长易偏摆的 LED，各自相对基板仍可偏转 `±30°` 或 `±180°`），或者直接输出与 `Calibration_Data` 绑定的物理坐标系 `(X, Y)` 供上游/下游测量节点计算点距。
2. **输出 `Orientation` 的单位陷阱（弧度 vs 度）与 `Center_Points` 的内部编码**：
   - **单位区别**：输入 `Orientation_Tolerance`（`0..180`）以**度（°）**为单位；但输出端口 `Orientation`（`sem_type="angle"`）从工程 XML 与 Creator 实测值（如 `LED Left = -0.116384 rad`、`LED Right = 0.102385 rad`、`LED Center = 0.046170 rad`）证实为**弧度（rad）**！下游若用 `Evaluate_Expression` 换算角度需乘以 `180/π`（或用 `deg()`）。
   - **标定双重编码**：连接 `Calibration_Data` 后，输出元组 `X`、`Y` 直接转为**世界物理单位（如 mm，平面坐标系随 `Determine_Pixel_Size` 设定）**；同时 `Center_Points` 这个点 ROI 元组在保留像素参考 `[Row, Col]` 的基础上，其标定字段（12 元 ROI 中的 `[6..10]` 字段）也自动写入对应的世界坐标（如 XML 实测 `['point', '530.03', '989.04', '-1', '-1', '-1', '-0.5153', '9.9737', ...]`），从而让下游 `Measure_Point_To_Point` 能直接计算真实毫米间距（`Distance = 10.675 mm`）。

---

## 3. `.mvtool` 全部 9 个过程签名全集

提取自 [`Locate_With_Matching.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Locate_With_Matching.mvtool)（共 `9` 个 `public` 过程，无 `local` 过程）：

| # | 过程名 | 精确参数签名（`io` / `ic` → `oo` / `oc`） | 核心职责 / `ToolShares` 映射 |
| :-: | :--- | :--- | :--- |
| 1 | `Locate_With_Matching` | `io:(Image, Processing_Region) ic:(ToolHandle, Search_ROI, Calibration_Data, Alignment_Data, Minimum_Score, Orientation_Tolerance, Maximum_Number_Of_Objects, Deformation_Tolerance, Maximum_Overlap)` → `oo:(Model_Edges, Orientation_Arrow) oc:(Center_Points, Score, X, Y, Orientation)` | 调用 `MeShares_MatchingFindModel` 查找 $1..100$ 个目标，并在接有 `Calibration_Data` 时映射物理世界 `(X, Y)` 与封装点 ROI `Center_Points`。 |
| 2 | `Locate_With_Matching_Finalize` | `ic:(ToolHandle)` → `∅` | 对应 `MeShares_MatchingClearModel`：释放模型句柄。 |
| 3 | `Locate_With_Matching_Info` | `∅` → `oc:(Version, Configuration, Training)` | 向宿主汇报版本、`+` 隐藏配置及训练/easyTouch 能力。 |
| 4 | `Locate_With_Matching_Init` | `ic:(ToolHandle)` → `∅` | 初始化绑定的 `ToolHandle` 状态字典。 |
| 5 | `Locate_With_Matching_Train` | `ic:(ToolHandle, Model_Edge_Contrast_Train, Search_Edge_Contrast_Train, Highest_Pyramid_Level_Train, Minimum_Edge_Length_Train, Matching_Method_Train, Polarity_Metric_Train)` → `∅` | 对应 `MeShares_MatchingTrainHelper`：构建 Shape/NCC 内存模型。 |
| 6 | `Locate_With_Matching_Train_MouseClicked` | `io:(Training_Image) ic:(ToolHandle, MouseCoordinateX, MouseCoordinateY, MouseButton, Training_Search_ROI, Highest_Pyramid_Level_Train, Model_Edge_Contrast_Train, Minimum_Edge_Length_Train, Search_Edge_Contrast_Train, Matching_Method_Train, Polarity_Metric_Train)` → `oc:(Training_Search_ROI_Out, Highest_Pyramid_Level_Train_Out, Model_Edge_Contrast_Train_Out, Minimum_Edge_Length_Train_Out, Search_Edge_Contrast_Train_Out)` | 对应 `MeShares_MatchingMClicked`：easyTouch 单击确认选区并反推 4 项训练参数。 |
| 7 | `Locate_With_Matching_Train_MouseMoved` | `io:(Training_Image) ic:(ToolHandle, MouseCoordinateX, MouseCoordinateY, MouseButton, Training_Search_ROI, Highest_Pyramid_Level_Train, Model_Edge_Contrast_Train, Minimum_Edge_Length_Train, Search_Edge_Contrast_Train, Matching_Method_Train)` → `oo:(Cursor)` | 对应 `MeShares_MatchingEstimateROI`：悬停预览三色质量评估候选框（参数规范拼写 `Minimum_Edge_Length_Train`）。 |
| 8 | `Locate_With_Matching_Train_RemoveData` | `ic:(ToolHandle, DataIndex)` → `∅` | 对应 `MeShares_MatchingRemoveTrainData`：删除训练数据。 |
| 9 | `Locate_With_Matching_Train_UpdateData` | `io:(Training_Image) ic:(ToolHandle, DataIndex, Training_Search_ROI)` → `∅` | 对应 `MeShares_MatchingUpdateTrainData`：写入模型 ROI 与训练图像。 |

---

## 4. 全量端口、默认值与隐藏属性矩阵

| 分区与展开方式 | 端口名（中/英） | 方向 & 类型 (`sem_type`) | `.mvtool` 默认值与范围 | 说明与注意事项 |
| :--- | :--- | :--- | :--- | :--- |
| **左上基础可见** | `Image`（图像） | `io` / `image` (`byte`) | 字节图像 | 除 `ignore_color_polarity` 外只处理第 1 通道。 |
| **左上基础可见** | `Minimum_Score`（最低分值） | `ic` / `number` | `0.5`（`[0.1, 1.0]`） | 匹配接受阈值；各金字塔层均需达标。 |
| **左上基础可见** | `Orientation_Tolerance`（方向容差） | `ic` / `angle` (`°`) | `180`（`[0.0, 180.0]`） | 相对训练箭头的 `±Orientation_Tolerance`（度）。 |
| **左上基础可见** | `Maximum_Number_Of_Objects`（最大对象数量） | `ic` / `integer` | **`1`**（`[0, 100]`） | **定位默认仅返回最优 1 个**；设为 `0` 或 $>1$ 可输出多目标坐标元组。 |
| **左上 `+` / 连线** | `Calibration_Data`（标定数据） | `ic` / `calib_data` | 空 | 接入后自动纠正畸变并将 `X`、`Y` 与 `Center_Points` 转为现实物理坐标。 |
| **左上 `+` / 连线** | `Alignment_Data`（对齐数据） | `ic` / `hom_mat2d` | `[1,0,0,0,1,0]` | 对 `Search_ROI` 做刚体跟随映射。 |
| **左上 `+` 展开** | `Search_ROI` / `Processing_Region` | `ic` (`roi`) / `io` (`region`) | 空 | 两者并集（单非空时取该区）限制**重心**检索范围，超出图像边界的对象忽略。 |
| **左上 `+` 展开** | `Deformation_Tolerance` / `Maximum_Overlap` | `int` (`[0,10]`, def `1`) / `int` (`[0,100]`, def `50%`) | 变形容差仅 `shape-based` 有效；多实例定位时按最小外接矩形重叠率抑重。 |
| **右上训练区** | 6 项训练参数（同 `Count_With_Matching`） | `ic` | 默认 `shape-based`, `10`, `5`, `auto`, `5`, `use_polarity` | 仅 `Matching_Method_Train` 默认可见，其余 5 项折叠于 `+`。 |
| **底部基础输出** | `Center_Points`（中心点） | `oc` / `roi` (`point[]`) | — | 标准点 ROI 元组（12 元素结构，接入标定时同步写入 `[6..7]` 物理世界 `(X_w, Y_w)`），可直接喂给测量工具（`Measure_Point_To_Point` 等）。 |
| **底部基础输出** | `Score`, `X`, `Y`, `Orientation`, `Tool_State` | `real[]`, `real[]`, `real[]`, `angle[]`, `tool_state` | — | 按得分降序排列的各目标分值、坐标（像素或物理单位）、方向（弧度）与状态（`[0, Ok]` / `[3; 未找到对象。]` / `匹配失败`）。 |
| **底部 `+` 输出** | `Model_Edges`, `Orientation_Arrow`, `Processing_Time` | `xld`, `xld`, `double` (ms) | 默认隐藏 | 对齐后的轮廓、箭头可视化与耗时。 |
| **宿主触发** | `Default_Trigger` / `Trigger_` | 宿主 `TriggerParameter` | 输出必有 / 输入可选 | 如 `measure_distance_to_center_led.mvapp` 中 `#6`/`#7` 即分别通过 `Trigger_` 挂载到 `Branch_On_Condition` 的 `Condition`/`Default` 触发端。 |

> **`.mvtool` `<docu>` 细微注解**：在 `Locate_With_Matching_Train_MouseMoved` 的 `<docu>` 中，`Highest_Pyramid_Level_Train` 声明为 `sem_type="any"`、`type_list=["integer", "string"]`，而 `Training_Search_ROI` 未声明 `type_list` / `sem_type`（与 `Count_With_Matching_Train_MouseMoved` 显式声明 `roi` 略有差异）；`MouseCoordinateX/Y` 为 `number`（`integer`/`real`），`MouseButton`/`DataIndex` 为 `integer`。

---

## 5. 流程图与生命周期时序图

### 5.1 内部执行流程图 (`flowchart TD`)

```mermaid
%%{init: {'themeVariables': {'fontSize': '15px'}, 'flowchart': {'nodeSpacing': 22, 'rankSpacing': 28}}}%%
flowchart TD
    INIT["1. _Info() / _Init(ToolHandle)<br/>初始化句柄，打开工程时重绘 Training_Search_ROI"]
    TRAIN["2. _Train_UpdateData -> _Train(...)<br/>MeShares_MatchingTrainHelper 构建 Shape/NCC 模型"]
    EXEC["3. Locate_With_Matching 主执行<br/>Alignment_Data 映射 Search_ROI -> MeShares_MatchingFindModel"]
    CHK{"找到 >= 1 个实例?"}
    CAL{"Calibration_Data 非空?"}
    WORLD["像素 (Row, Col) 经相机标定去畸变转世界坐标 (X, Y)<br/>同步写入 Center_Points 标定字段"]
    PIX["直接输出图像像素坐标 X=Col, Y=Row"]
    ERR["输出空元组, Tool_State 返回错误码 (未找到对象 / 匹配失败)"]

    INIT --> TRAIN --> EXEC --> CHK
    CHK -- "否" --> ERR
    CHK -- "是" --> CAL
    CAL -- "是" --> WORLD
    CAL -- "否" --> PIX
```

### 5.2 全生命周期调用时序图 (`sequenceDiagram`)

```mermaid
%%{init: {'themeVariables': {'fontSize': '15px'}}}%%
sequenceDiagram
    autonumber
    actor User as 开发者 / 产线触发
    participant Creator as merlic_creator.exe
    participant Tool as Locate_With_Matching.mvtool
    participant HDPL as ToolShares (MeShares_Matching*)
    participant Down as 下游节点 (如 Measure_Point_To_Point)

    Note over Creator,HDPL: 阶段 A：加载与无序列化内存重建
    Creator->>Tool: _Info() / _Init(ToolHandle)
    Creator->>Tool: _Train_UpdateData(Training_Image_5.hobj, Training_Search_ROI)
    Creator->>Tool: _Train(6 项训练参数)
    Tool->>HDPL: MeShares_MatchingTrainHelper(...) -> 重建内存模型

    Note over User,HDPL: 阶段 B：easyTouch 交互（或外部条件门控触发）
    User->>Creator: 训练态鼠标悬停 / 点击选区
    Creator->>Tool: _Train_MouseMoved / _Train_MouseClicked
    Tool->>HDPL: MeShares_MatchingEstimateROI / MeShares_MatchingMClicked

    Note over User,Down: 阶段 C：F6 / F5 执行与坐标映射
    loop 每帧运行 (或由 Trigger_ 门控唤醒)
        Creator->>Tool: Locate_With_Matching(Image, Search_ROI, Calibration_Data, Alignment_Data, ...)
        Tool->>HDPL: MeShares_MatchingFindModel(...) -> Row, Col, Angle(rad), Score
        alt Calibration_Data 非空
            Tool-->>Creator: 去畸变映射物理坐标 (X, Y) + 写入 Center_Points[6..7]
        else 未标定
            Tool-->>Creator: 返回图像像素坐标 (X=Col, Y=Row)
        end
        Creator->>Down: 传递 Center_Points / X / Y / Orientation(rad) 与 Default_Trigger
    end
    Creator->>Tool: _Finalize(ToolHandle) -> MeShares_MatchingClearModel
```

---

## 6. 示例配置总结与对照原参考文档勘误

- **示例工程全链路实测（[`measure_distance_to_center_led.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/measure_distance_to_center_led.mvapp)）**：由 `#2 Determine_Alignment_With_Matching`（`shape-based`，`44.940 ms`）提供刚体对齐，`#4 Determine_Pixel_Size` 用 `349.963 px` 标定框映射 `10 mm` 计算出 **`0.028574453 mm/px`** 并把物理原点设于图像中心 `(640, 512)`，`#3 Branch_On_Condition`（`left_or_right == 'left'`，`0.708 ms`）按条件触发左/右支路与 `#5 LED Center` 协作，最终 `#11 Measure_Point_To_Point` 测得两灯中心距 **`10.6751 mm`**：
  - **三路共享“中心 LED 单原型 (`Model_Edge_Contrast_Train = 36`, `Highest_Pyramid_Level = 6`, `use_polarity`)”的精细分工**：

| 节点 | `Minimum_Edge_Length_Train` | `Search_ROI` 中心列 (`Col`) | `Orientation_Tolerance` | `Trigger_` 门控 | XML 实测坐标 `(X, Y)` & `Score` | XML 耗时 (`ms`) |
| :--- | :---: | :---: | :---: | :---: | :--- | ---: |
| `#5 LED Center` | `29` | `611.42 px` | `30°` | 无（每帧必运行） | `(-0.8287, -0.7001) mm` (`1.00`) | `6.628` |
| `#6 LED Left` | `17` | `257.35 px` | **`180°`** | `Branch.Condition` | `(-11.5029, -0.5653) mm` (`0.99`) | `9.569` |
| `#7 LED Right` | `17` | `989.27 px` | **`180°`** | `Branch.Default` | `(+9.9737, -0.5153) mm` (`0.97`) | `6.000` |

- **对原参考文档 [`Locate_With_Matching.md`](file:///D:/Project/MVTec%20MERLIC工具说明/分析/通用/工具/处理/定位/通过匹配定位/Locate_With_Matching.md) 的关键勘误**：
  1. 补充了**无 `_Save`/`_Load` 与无 `serialized_item_*`** 实证及与 `ToolShares.hdpl` 的 7 过程映射；
  2. 纠正“仅口头提支持标定”的缺失，用实测对比量化出有无 `Calibration_Data` 的坐标切换（含 `Center_Points` 12 元结构体世界坐标槽位）及 `Orientation` **弧度单位**实证；
  3. 修正原文档第 6 节第 217–218 行整句重复排版错误与失效配图路径，补齐 5 张实机多目标与无标定对照截图及全生命周期时序图。

---

## 7. 实机对照实验与坐标切换验证

#### 图 4：切断并清空 `Calibration_Data` 后 `(X, Y)` 自动切回图像像素坐标

![切断并清空标定数据后 Locate_With_Matching 输出像素坐标 619.25 与 491.36](./images/creator_locate_uncalibrated_pixels.png)

#### 图 5：清空 `Search_ROI` 且 `Maximum_Number_Of_Objects = 3` 同时定位全部 3 颗 LED

![清空搜索框并设最大对象数量为3后同时定位全部三颗LED](./images/creator_locate_multi_object_leds.png)

| 实验对照组（同一工程 `measure_distance_to_center_led`） | 参数/连线变动 | 实测输出结果与耗时 | 机理结论 |
| :--- | :--- | :--- | :--- |
| **有标定 + 局部 `Search_ROI`**（图 2，`leds_02.png`） | 接入 `Determine_Pixel_Size.Calibration_Data`，`MaxObjects = 1` | `Score = 0.99`, **`X = -0.5928675 mm`**, **`Y = 0.58966118 mm`**, `Orientation = 0.04617022 rad`, `2.744 ms` | `Center_Points` 与 `X/Y` 同步处于以标定板原点为基准的物理平面（mm）。 |
| **清空 `Calibration_Data`**（图 4，同帧 `leds_02.png`） | 断开连线并清空缓存矩阵 | `Score = 0.99`, **`X = 619.25183 px`**, **`Y = 491.36406 px`**, `Orientation = 0.04617022 rad`, `5.004 ms` | `X/Y` 自动退化回图像像素坐标 `(Col, Row)`；`Orientation` 在刚体平面下角度数值不变。 |
| **多目标全图同时定位**（图 5） | 清空 `Search_ROI`，`MaxObjects = 3`，`Orientation_Tolerance = 180°` | 一次性在 3 颗 LED 处绘出绿框与中心紫十字，`Score = [0.99; 0.99; ...]`, `X = [-11.39211; ...]`, `Y = [0.64617; ...]`, `Orientation = [0.32676; ...]`, **`3.832 ms`** | 单一中间 LED 原型即可在无搜索框约束下快速检出所有同类元件并返回对齐下标的 `Center_Points`、`Score`、`X`、`Y`、`Orientation` 元组。 |
