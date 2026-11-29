# `Count_With_Matching`（通过匹配计数）逆向分析与修正版技术说明

> **分析目标**：[`merlic_creator.exe`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/merlic_creator.exe) 中的「通过匹配计数」（`Count_With_Matching`）工具  
> **工具源文件**：[`Count_With_Matching.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Count_With_Matching.mvtool)（`33,328` B，`halcon_version="26.05.0.1"`，导出 **9** 个 `public` 过程；`<xb>` 过程体加密）  
> **共享依赖库**：[`ToolShares.hdpl`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/.internal/ToolShares.hdpl)（共用 7 个 `MeShares_Matching*` 过程）  
> **官方手册**：[中文手册 `count_with_matching.html`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/help/manual/zh-cn/Content/Tool_reference/Processing/Counting/count_with_matching.html) | [快速提示](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/help/quick_info/zh-cn/Content/Tools/Count_with_matching/count_with_matching.html)  
> **对照审查基准**：[`Count_With_Matching.md`（原参考文档）](file:///D:/Project/MVTec%20MERLIC工具说明/分析/通用/工具/处理/计数/通过匹配计数/Count_With_Matching.md)  
> **官方示例工程**：[`count_frozen_dough_with_training.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/count_frozen_dough_with_training.mvapp) | [`check_pen_parts.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/check_pen_parts.mvapp)  
> **家族关联与算法总论**：[`匹配族工具关联与算法原理深度解析.md`](file:///D:/Project/MVTecMERLICAnalysis/工具/匹配族工具关联与算法原理深度解析.md)

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

1. **直接观测事实**：
   - **REA 原生二进制取证（`rea@6.10.1`）**：通过 `inspect-native-exports` 与二进制字符串检索核实 [`halconcpp.dll`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/halconcpp.dll)（SHA-256 `12b39600...`）导出 `HShapeModel::FindShapeModel`、`HNCCModel::FindNccModel`、`HImage::DetermineShapeModelParams`，[`halcon.dll`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/halcon.dll)（SHA-256 `91678330...`）内嵌 `CIPFindShapeModel`、`CIPFindNCCModel`、`max_deformation`、`least_squares_%d` 等算子描述，并与 [`tools_zh_CN.qm`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/tools_zh_CN.qm) 中 `Internal error when executing find_shape_model` / `find_ncc_model` / `[Count_With_Matching] 'No object was found.'` 相互印证。
   - **`.mvtool` 与 `.hdpl` 接口事实**：[`Count_With_Matching.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Count_With_Matching.mvtool) 共定义 **9** 个 `public` 过程（`0` 个 `local` 过程，**无 `_Save` / `_Load` / `_UpdateParams`**）；`_Train_MouseMoved` 第 8 个参数命名为 `Model_Edge_Length`（而 `_Train` 与 `Locate_With_Matching_Train_MouseMoved` 命名为 `Minimum_Edge_Length_Train`）。
   - **`.mvapp` 工程与 Creator 实机实验**：抽取两个官方 `.mvapp` 证实训练仅固化 `<ToolTrainingData>` + `Training_Image_5.hobj`（**零个 `serialized_item_*`**），并在 [`merlic_creator.exe`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/merlic_creator.exe) 中实测了面团正常计数（`Number=4`）、`Minimum_Score=0.86` 阈值裁剪（`Number=1`）、`Maximum_Number_Of_Objects=2` Top-K 截断、`frozen_dough_02.png` 长条面团零检出告警（`[3; 未找到对象。]`）及 `check_pen_parts.mvapp` 上游对齐联动计数。
2. **算法级推断**：
   - 结合 `MeShares_MatchingTrainHelper` / `MeShares_MatchingFindModel` 与 `halcon.dll` 导出体系，推断 `shape-based` 分支基于图像归一化梯度方向特征在多层金字塔上执行亚像素变形约束查找（`max_deformation`），`correlation-based` 分支执行零均值归一化互相关（ZNCC）模板查找，二者统一利用目标最小外接旋转矩形交并比例受 `Maximum_Overlap` 控制进行非极大值抑制（NMS）。
3. **未观测 / 未知项**：
   - `.mvtool` 与 `ToolShares.hdpl` 的 `<xb>` 加密体未解密，因此 `MeShares_MatchingEstimateROI` 的三色质量门槛精确数值及 `find_shape_model` / `find_ncc_model` 内部隐式 `Greediness` / 亚像素参数固定值不作源码断言。

---

## 1. 宿主、`.mvtool` 与 `ToolShares.hdpl` 共享内核架构

| 层级 | 组件 | 真实职责 |
| :--- | :--- | :--- |
| **宿主层** | [`merlic_creator.exe`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/merlic_creator.exe) | 调用 `_Info` 读取配置，启动/打开工程时用 `Training_Image_5.hobj` 与 `Training_Search_ROI` 调用 `_Train_UpdateData` + `_Train` **内存即时重建模型**；管理训练画布交互与运行期 `Tool_State`、`Processing_Time`、`Default_Trigger`。 |
| **工具封装层** | [`Count_With_Matching.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Count_With_Matching.mvtool) | 提供 9 个标准接口：把 `Alignment_Data` 刚体映射作用于 `Search_ROI`，并将多实例搜索上限 `Maximum_Number_Of_Objects`（`0..200`，默认 `50`）与 `Maximum_Overlap` 传入共享内核，输出 `Number`、`Score[]`、`Model_Edges` 与 `Orientation_Arrow`。 |
| **共享匹配内核层** | [`ToolShares.hdpl`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/.internal/ToolShares.hdpl) | 与 `通过匹配确定对齐`、`通过匹配定位` 共用 7 个 `MeShares_Matching*` 过程（`EstimateROI`、`MClicked`、`UpdateTrainData`、`RemoveTrainData`、`TrainHelper`、`FindModel`、`ClearModel`）。 |

---

## 2. 功能定位、实景界面与匹配计数数学原理

### 2.1 一句话概括功能
**在“训练模式”下利用 `easyTouch`（自动标定对比度/金字塔/最小边长）或手绘单/多 `Training_Search_ROI` 建立参考目标的形状轮廓或灰度相关性（ZNCC）模型；在“处理模式”下在整图或随 `Alignment_Data` 刚体跟随的 `(Search_ROI ∪/∩ Processing_Region)` 搜索区内检索所有高于 `Minimum_Score`、旋转角在 `±Orientation_Tolerance` 内且包围盒重叠率不超过 `Maximum_Overlap` 的目标，按分值降序截断前 `Maximum_Number_Of_Objects` 个实例并输出总数 `Number` 与分值元组 `Score`。**

### 2.2 MERLIC Creator 真实界面实景对照

#### 图 1：官方手册 UI 结构标注图（`count_with_matching.png`）

![Count_With_Matching 官方手册界面标注](./images/manual_count_matching_ui.png)

- **界面要点**：
  - 右上方 **① 训练参数区**：默认仅露显 **`模型边缘对比度训练`**（如 `47`）与 **`匹配方法训练`**（`基于形状`），其余 4 项（`搜索边缘对比度训练`、`最高金字塔层数训练`、`最小边缘长度训练`、`极性 Metric 培训`）均折叠在 `+` 内；
  - 左侧 **② 训练区域**：仅支持 **1 张训练图像**（顶部 `处理` 与下方 `训练` 缩略图，可点击箭头按钮用当前处理图替换训练图）；
  - 右侧 **③ 图形窗口与基础输入**：默认仅露显 `图像`、`对齐数据`、`最低分值`、`方向容差` 与 `+` 按钮；底部默认仅展示 `数量`（若连至下游表达为 `Clip_OK` 等别名）、`匹配度` 与 `工具状态`。

#### 图 2：多实例面团计数全端口展开实景（`count_frozen_dough_with_training.mvapp`）

![MERLIC Creator 中通过匹配计数全端口展开实景](./images/creator_count_dough_expanded.png)

- **实景要点**：
  - 上游经 `Zoom_Image`（`Decrease Images to Speed-up Matching`）缩小图像尺寸以大幅压缩 NCC 搜索开销；
  - 选择 **`基于相关性`**（NCC）识别纹理清晰但外缘略带不规则的面团块，对 `frozen_dough _01.png` 成功计数 **`数量 = 4`**，返回降序排列的匹配度元组 **`[1.0; 0.85; 0.84; 0.81]`**，耗时仅 **`5.243 ms`**，`工具状态 = [0; 确定]`；
  - 图形窗口内 4 个被计数的圆形面团均套绘带朝向箭头的绿色旋转外框（`Model_Edges` + `Orientation_Arrow`），右侧两条长条法棍面团被有效排拒。

#### 图 3：训练模式视图与 `easyTouch` 模型 ROI 实景

![通过匹配计数训练模式实景图](./images/creator_count_dough_training_mode.png)

- **训练态实测**：点击左侧 `训练` 缩略图进入训练模式后，画布切换至训练图 `frozen_dough _01.png` 并以蓝色矩形框高亮选中右下角原型面团（`数量 = 1`, `匹配度 = 1.0`, `处理时间 = 0.0 ms`），帮助栏同时提示“按住 `Ctrl` 键使用 `easyTouch+` 可将多个局部区域添加到同一个组合模型中”。

#### 图 4：`check_pen_parts.mvapp` 上游 `Alignment_Data` 分区计数实景（`Check Clip`）

![多工位笔零件分区计数串联上游对齐实景](./images/creator_count_pen_parts_aligned.png)

- **工程典范**：上游 `Determine_Alignment_With_Matching` 追踪整支圆珠笔在 `pen_02.png` 中的平移与偏转并输出 `Alignment_Data`，并行喂给 4 个独立的 `Count_With_Matching` 工具（`Check Spring`、`Check Clip`、`Check Thread`、`Check Pen Point`）；每个工具凭借各自随动的狭窄 `Search_ROI` 分别确认零件是否存在（`Number = 1`），`Check Clip` 实测匹配度 `1.0`，仅耗时 **`1.227 ms`**。

---

### 2.3 底层匹配原理、`Maximum_Overlap` 抑制与参数耦合数学说明

1. **两种训练模式本质**（完整推导见 [`匹配族工具关联与算法原理深度解析.md`](file:///D:/Project/MVTecMERLICAnalysis/工具/匹配族工具关联与算法原理深度解析.md)）：
   - **`shape-based`（基于形状）**：提取高对比度边缘（梯度 $\ge \text{Model\_Edge\_Contrast\_Train}$ 且连通长度 $\ge \text{Minimum\_Edge\_Length\_Train}$）并构建多尺度金字塔模板；支持 `Deformation_Tolerance`（`[0, 10]` px，底层对应 HALCON `find_shape_model` 的 `max_deformation` 亚像素局部形变拟合）与 4 种极性模式（`use_polarity`、`ignore_global_polarity`、`ignore_local_polarity`、`ignore_color_polarity`）。
   - **`correlation-based`（基于相关性 ZNCC）**：模板与待测区域灰度均作零均值方差归一化后再求内积，对整体线性亮度漂移天然免疫、且适合粗糙纹理/无连续边界目标（如冷冻面团 `图 2`）；**此时 `Deformation_Tolerance` 及形状对比度训练参数均灰显失效**。
2. **为什么是“最小外接矩形重叠率” `Maximum_Overlap`（`[0, 100]%`）？**：
   - 多实例计数常遇到零件紧挨或局部交叉的场景。MERLIC/HALCON 并非按实际轮廓交面积，而是计算两个候选实例各自的**最小环绕矩形（Smallest Surrounding Rectangle）**的面积重叠百分比：
     $$\text{Overlap}(B_i, B_j) = \frac{\text{Area}(B_i \cap B_j)}{\min\big(\text{Area}(B_i), \text{Area}(B_j)\big)} \times 100\%$$
   - 按得分降序扫描候选列表：若某次优候选与已保留高分实例的包围盒重叠率 **$> \text{Maximum\_Overlap}$**，即被抑重丢弃。因此官方手册特别提醒：**即使两个对象的实际形状没有接触，只要它们的最小外接矩形重叠超过阈值也会被剔除**；设为 `0` 时完全禁止外接矩形交叠。
3. **`Minimum_Score` 与图像金字塔的双重剪枝效应**：
   - 目标在原始分辨率上的得分固然须 $\ge \text{Minimum\_Score}$，但在由粗到精的金字塔顶层/中间层搜索时，候选得分同样必须通过较严格的层次剪枝阈值。若粗尺度下目标特征已经模糊糊成一团（或 `Highest_Pyramid_Level_Train` 设得过高），即便原图理论上分数很高也会在顶层提前剪枝漏检。
4. **`Search_ROI`、`Processing_Region` 与重心判据**：
   - 二者**均为空** $\implies$ 全图检索；**仅一者非空** $\implies$ 在该非空区内检索；**均非空** $\implies$ 检索**两者并集内的图像区域**（注：`easyTouch` 训练时总是整图处理）。
   - 判据要求目标实例的**重心（Center of Gravity）**落在有效搜索域内，且**任何部分超出整幅图像边界的对象均会被忽略**。

---

## 3. `.mvtool` 全部 9 个过程签名全集

提取自 [`Count_With_Matching.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Count_With_Matching.mvtool)（共 `9` 个 `public` 过程，`0` 个 `local` 过程）：

| # | 过程名 | 精确参数签名（`io` / `ic` → `oo` / `oc`） | 核心职责 / 对应 `ToolShares.hdpl` 内核 |
| :-: | :--- | :--- | :--- |
| 1 | `Count_With_Matching` | `io:(Image, Processing_Region) ic:(ToolHandle, Search_ROI, Alignment_Data, Minimum_Score, Orientation_Tolerance, Maximum_Number_Of_Objects, Deformation_Tolerance, Maximum_Overlap)` → `oo:(Model_Edges, Orientation_Arrow) oc:(Number, Score)` | 对应 `MeShares_MatchingFindModel`：执行多实例匹配并输出计数 `Number` 与分值数组 `Score`。 |
| 2 | `Count_With_Matching_Finalize` | `ic:(ToolHandle)` → `∅` | 对应 `MeShares_MatchingClearModel`：工具删除或工程关闭时释放句柄。 |
| 3 | `Count_With_Matching_Info` | `∅` → `oc:(Version, Configuration, Training)` | 向宿主汇报版本、`+` 隐藏配置及训练/easyTouch 能力。 |
| 4 | `Count_With_Matching_Init` | `ic:(ToolHandle)` → `∅` | 初始化绑定的运行期字典与模型槽位。 |
| 5 | `Count_With_Matching_Train` | `ic:(ToolHandle, Model_Edge_Contrast_Train, Search_Edge_Contrast_Train, Highest_Pyramid_Level_Train, Minimum_Edge_Length_Train, Matching_Method_Train, Polarity_Metric_Train)` → `∅` | 对应 `MeShares_MatchingTrainHelper`：工程加载或训练参数变动时重建模型。 |
| 6 | `Count_With_Matching_Train_MouseClicked` | `io:(Training_Image) ic:(ToolHandle, MouseCoordinateX, MouseCoordinateY, MouseButton, Training_Search_ROI, Highest_Pyramid_Level_Train, Model_Edge_Contrast_Train, Minimum_Edge_Length_Train, Search_Edge_Contrast_Train, Matching_Method_Train, Polarity_Metric_Train)` → `oc:(Training_Search_ROI_Out, Highest_Pyramid_Level_Train_Out, Model_Edge_Contrast_Train_Out, Minimum_Edge_Length_Train_Out, Search_Edge_Contrast_Train_Out)` | 对应 `MeShares_MatchingMClicked`：easyTouch 单击确定模型 ROI 并自动标定 4 项训练参数。 |
| 7 | `Count_With_Matching_Train_MouseMoved` | `io:(Training_Image) ic:(ToolHandle, MouseCoordinateX, MouseCoordinateY, MouseButton, Training_Search_ROI, Highest_Pyramid_Level_Train, Model_Edge_Contrast_Train, Model_Edge_Length, Search_Edge_Contrast_Train, Matching_Method_Train)` → `oo:(Cursor)` | 对应 `MeShares_MatchingEstimateROI`：悬停预览绿/黄/红质量评估候选框（注意此处形参名为 `Model_Edge_Length`）。 |
| 8 | `Count_With_Matching_Train_RemoveData` | `ic:(ToolHandle, DataIndex)` → `∅` | 对应 `MeShares_MatchingRemoveTrainData`：删除模型 ROI 数据。 |
| 9 | `Count_With_Matching_Train_UpdateData` | `io:(Training_Image) ic:(ToolHandle, DataIndex, Training_Search_ROI)` → `∅` | 对应 `MeShares_MatchingUpdateTrainData`：写入手绘 `Training_Search_ROI` 或新 `Training_Image`。 |

---

## 4. 全量端口、默认值与隐藏属性矩阵

| 分区与展开方式 | 参数/结果名 | 方向 & 类型 (`sem_type`) | `.mvtool` 默认值与范围 | 行为与实测注记 |
| :--- | :--- | :--- | :--- | :--- |
| **左上基础可见** | `Image`（图像） | `io` / `image` (`byte`) | 仅单/多通道字节图 | 除 `ignore_color_polarity` 外**只使用第 1（红）通道**。 |
| **左上基础可见** | `Minimum_Score`（最低分值） | `ic` / `number` | `0.5`（`[0.1, 1.0]`） | 决定可见比率/匹配门槛；增高该值可加速金字塔剪枝（图 5）。 |
| **左上基础可见** | `Orientation_Tolerance`（方向容差） | `ic` / `angle` (`°`) | `180`（`[0.0, 180.0]`） | 相对训练箭头的 `±Orientation_Tolerance` 搜索范围；`180°` 即 `360°` 全向计数。 |
| **左上基础/`+`** | `Alignment_Data`（对齐数据） | `ic` / `hom_mat2d` | 单位阵 `[1,0,0,0,1,0]` | 对 `Search_ROI` 执行免重采样跟随对齐；在 `check_pen_parts` 中连线即默认可见。 |
| **左上 `+` 展开** | `Search_ROI`（搜索 ROI） | `ic` / `roi` (`multivalue`) | 空（支持连接上游） | 仅支持 `circle`、`rectangle`、`paraxial_rect`（`.qm` 错误验证）。 |
| **左上 `+` 展开** | `Processing_Region`（处理区域） | `io` / `region` (`optional`) | 空 | 与 `Search_ROI` 并集限定重心搜索域。 |
| **左上 `+` 展开** | `Maximum_Number_Of_Objects`（最大对象数量） | `ic` / `integer` | `50`（`[0, 200]`） | 返回得分最高的前 $N$ 个；**设为 `0` 表示不限制数量上限**。 |
| **左上 `+` 展开** | `Deformation_Tolerance`（变形容差） | `ic` / `integer` (px) | `1`（`[0, 10]`） | 仅 `shape-based` 有效；映射到 HALCON `max_deformation`。 |
| **左上 `+` 展开** | `Maximum_Overlap`（最大重叠） | `ic` / `number` (`%`) | `50`（`[0, 100]`） | 最小外接矩形面积重叠上限，超过即被抑重忽略。 |
| **右上训练可见** | `Matching_Method_Train`（匹配方法训练） | `ic` / `string` | `shape-based` | 可选 `shape-based` / `correlation-based`。 |
| **右上 `+` 训练** | `Model_Edge_Contrast_Train` / `Search_Edge_Contrast_Train` | `grayval` | `10` (`[3,100]`) / `5` (`[2,100]`) | 支持 easyTouch、`0`（ROI 自动对比度）与手输；仅 `shape-based` 有效。 |
| **右上 `+` 训练** | `Highest_Pyramid_Level_Train` / `Minimum_Edge_Length_Train` / `Polarity_Metric_Train` | `string` / `int` / `string` | `auto` / `5` (`[1,100]`) / `use_polarity` | 顶层金字塔层数、最小模型轮廓长度与 4 种极性模式；注意 easyTouch 不改写 `Polarity_Metric_Train`。 |
| **底部基础输出** | `Number` / `Score` / `Tool_State` | `int` / `real[]` / `tool_state` | — / — / `[0, "Ok"]` | 检出总数、降序匹配分值元组、状态码（无匹配时返回 `[3; 未找到对象。]`）。 |
| **底部 `+` 输出** | `Model_Edges` / `Orientation_Arrow` / `Processing_Time` | `xld` / `xld` / `double` | 默认隐藏（`+`） | 匹配对齐后的轮廓集合、参考方向箭头 XLD 及耗时（ms）。 |
| **宿主触发** | `Default_Trigger` / `Trigger_` | 宿主 `TriggerParameter` | 输出必有 / 输入可选 | `Default_Trigger` 触发串行下游；右上角展开 `+` 可添加 `Trigger_` 接收条件分支或同步触发信号。 |

---

## 5. 全生命周期流程图与时序图

```mermaid
%%{init: {'themeVariables': {'fontSize': '15px'}, 'flowchart': {'nodeSpacing': 22, 'rankSpacing': 28}}}%%
flowchart TD
    INIT["1. _Info() + _Init(ToolHandle)<br/>加载工程时读取 Training_Image_5.hobj 与 Training_Search_ROI"]
    ET["_Train_MouseMoved / _MouseClicked<br/>easyTouch 三色候选评估与对比度/金字塔自动标定"]
    TRAIN["2. _Train_UpdateData -> _Train(...)<br/>调用 MeShares_MatchingTrainHelper 在内存构建 Shape/NCC 模型"]
    ALIGN["3. Count_With_Matching 主执行<br/>Alignment_Data 变换 Search_ROI；与 Processing_Region 组合搜索域"]
    FIND["4. MeShares_MatchingFindModel<br/>金字塔搜索 (Minimum_Score, ±Orientation_Tolerance)<br/>-> 包围盒 NMS (Maximum_Overlap) -> Top-K (Maximum_Number_Of_Objects)"]
    CHK{"Number > 0 ?"}
    OK["输出 Number, Score[], Model_Edges, Orientation_Arrow<br/>Tool_State = [0, Ok]"]
    WARN["Number = 0, Score = []<br/>Tool_State = [3; 未找到对象。]"]

    INIT --> TRAIN
    INIT -. "训练模式" .-> ET --> TRAIN
    TRAIN --> ALIGN --> FIND --> CHK
    CHK -- "是" --> OK
    CHK -- "否" --> WARN
```

```mermaid
%%{init: {'themeVariables': {'fontSize': '15px'}}}%%
sequenceDiagram
    autonumber
    actor User as 开发者 / 产线触发
    participant Creator as merlic_creator.exe
    participant Tool as Count_With_Matching
    participant HDPL as ToolShares (MeShares_Matching*)

    Note over Creator,HDPL: 阶段 A：加载与无序列化内存重建
    Creator->>Tool: Count_With_Matching_Info() / _Init(ToolHandle)
    Creator->>Tool: Count_With_Matching_Train_UpdateData(Training_Image_5.hobj, Training_Search_ROI)
    Creator->>Tool: Count_With_Matching_Train(...)
    Tool->>HDPL: MeShares_MatchingTrainHelper(...) -> 内存模型

    Note over User,HDPL: 阶段 B：easyTouch 交互与多实例检索
    User->>Creator: 训练态鼠标移动 / 点击
    Creator->>Tool: _Train_MouseMoved / _MouseClicked
    Tool->>HDPL: MeShares_MatchingEstimateROI / MeShares_MatchingMClicked
    loop 每帧 F6 / F5 执行
        Creator->>Tool: Count_With_Matching(Image, Search_ROI, Alignment_Data, ...)
        Tool->>HDPL: MeShares_MatchingFindModel(MaxObjects, Deformation, OrientationTol, MinScore, MaxOverlap)
        HDPL-->>Tool: Number, Score[], Row/Col/Angle, Model_Edges, Orientation_Arrow
        Tool-->>Creator: 输出 Number, Score[], Tool_State, Processing_Time
    end
```

---

## 6. 官方示例配置与对照原参考文档勘误

### 6.1 两个官方 `.mvapp` 配置对比
- [`count_frozen_dough_with_training.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/count_frozen_dough_with_training.mvapp)：`#1 Acquire_Image_From_File` → `#2 Zoom_Image`（`Zoom_Factor = 0.5`、`Interpolation_Method = 'constant'`，`5.608 ms` 将像素面积压缩至 $1/4$ 并平抑表面面粉高频斑点噪）→ `#3 Count Frozen Dough Pieces`。选用 `correlation-based`（`Highest_Pyramid_Level_Train = 5`、`Model_Edge_Contrast_Train = 38`、`Search_Edge_Contrast_Train = 41`、`Minimum_Score = 0.65`、`Maximum_Number_Of_Objects = 5`、`Alignment_Data` 未接），对 `frozen_dough _01.png` 检出 `Number = 4`（`[1.0, 0.85, 0.84, 0.81]`，`9.324 ms`）；同时其 `<RuntimeGUI>` 挂载了 `MERLICTraining`（`connectedTool = 3`），支持前端运行时直接切换训练模式在线重训新款面团。
- [`check_pen_parts.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/check_pen_parts.mvapp)：`#10 Acquire` → `#11 Determine_Alignment_With_Matching`（`shape-based`, `OriTol = 90°`, `10.157 ms`）→ 4 个并行 `Count_With_Matching` 分别在随动窄 `Search_ROI` 内计数各部件，再汇聚至 `#16 Evaluate_Expression`（`Spring_OK == 1 and Clip_OK == 1 and Thread_OK == 1 and Pen_Point_OK == 1`）：

| 并联分支节点 | `Model_Edge_Contrast_Train` | `Minimum_Score` | `Maximum_Number_Of_Objects` | `Deformation_Tolerance` / `Maximum_Overlap` | XML 耗时 (`ms`) | 分件标定工程意图 |
| :--- | :---: | :---: | :---: | :---: | ---: | :--- |
| `#12 Check Spring` | `10` | **`0.608`** | `1` | `2` px / `50%` | `8.640` | 细丝尾簧反差弱且易微压缩，降对比度、放宽变形容差与低分值门槛。 |
| `#13 Check Clip` | `47` | **`0.990`** | `50` | `1` px / `50%` | `4.818` | 金属笔夹紧邻黑笔杆易高相似误检，设严苛 `0.99` 高分门限。 |
| `#14 Check Thread` | `34` | `0.900` | `1` | `1` px / **`1%`** | `5.815` | 螺纹段高对比且禁止滑牙重叠，重叠上限压至 `1%`。 |
| `#15 Check Pen Point` | `43` | `0.870` | `50` | `1` px / `50%` | `3.872` | 前端圆锥笔尖边缘锐利，用 `paraxial_rect` `Search_ROI` 快速定检。 |

### 6.2 原参考文档 [`Count_With_Matching.md`](file:///D:/Project/MVTec%20MERLIC工具说明/分析/通用/工具/处理/计数/通过匹配计数/Count_With_Matching.md) 审查勘误

| 审查条目 | 原参考文档缺陷 | 本文实证修正 |
| :--- | :--- | :--- |
| **1. 虚构 `_Save`/`_Load` 与 `.ser` 持久化** | 第 3 节与第 6 节第 205 行写入“*若实现 `_Save`/`_Load`，模型句柄以 `serialized_item_*` 保存*”。 | 本工具**无 `_Save`/`_Load` 过程**，且两个 `.mvapp` 压缩包内**无任何 `serialized_item_*`**，均依赖 `Training_Image_5.hobj` 加载重建。 |
| **2. 未区分默认可见与 `+` 隐藏端口** | 第 2.1 节将所有端口混为一表，未标注哪些默认折叠在 `+` 中。 | 已按官方 UI 与 XML `hidden` 严格拆分（如 `Maximum_Number_Of_Objects` 默认 50 且折叠、`Maximum_Overlap` 与 `Deformation_Tolerance` 默认折叠等）。 |
| **3. 缺失 `ToolShares.hdpl` 与 HALCON 原生佐证** | 仅泛泛列“等价 `create_shape_model`”，未指出与 `Alignment`/`Locate` 共享 7 个 `MeShares_Matching*` 内核及 `halcon.dll`/`halconcpp.dll` 导出体系。 | 已补充 REA PE 取证（`FindShapeModel`、`FindNccModel`、`max_deformation`）与 [`ToolShares.hdpl`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/.internal/ToolShares.hdpl) 一一映射。 |
| **4. 配图链路失效、重复段落且缺边界实测** | 第 5 节使用无效路径 `../../../../../assets/...`，第 6 节第 209–210 行整句重复复制；未体现 `check_pen_parts` 4 路分件阈值策略。 | 全量替换为 7 张真实 `PrintWindow` 与手册图，补充 4 路参数差异表及阈值/Top-K 截断/零检出 `Tool_State` 实证。 |

---

## 7. 实机实验矩阵与参数排错行为（`merlic_creator.exe` 实测）

#### 图 5：`Minimum_Score` 从 `0.65` 提高至 `0.86` 滤除次优面团并加速搜索（`Number = 1`）

![Minimum_Score 提高至 0.86 后计数从 4 降至 1 且耗时缩短实景](./images/creator_count_dough_min_score_086.png)

#### 图 6：`Maximum_Number_Of_Objects = 2` 按得分降序严格截断输出前 2 名（`Number = 2`）

![Maximum_Number_Of_Objects 设为 2 后仅返回得分最高的 2 个实例](./images/creator_count_dough_max_objects_2.png)

#### 图 7：异形长条法棍（`frozen_dough_02.png`）触发零检出告警 `[3; 未找到对象。]`

![输入不匹配的长条面团图像后工具标红返回状态码 3 未找到对象](./images/creator_count_error_no_object.png)

| 实验场景 | 输入条件变更 | 实测输出结果与耗时 | 原理解析与排错指引 |
| :--- | :--- | :--- | :--- |
| **基准正常计数**（图 2） | `frozen_dough _01.png`, `MinScore=0.65`, `MaxObj=5` | `Number = 4`, `Score = [1.0; 0.85; 0.84; 0.81]`, `5.243 ms`, `[0; 确定]` | 仅右下角训练原型得分为 `1.0`，其余 3 个圆面团因折痕/烘烤纹理差异得分在 `0.81–0.85`。 |
| **收紧 `Minimum_Score`**（图 5） | `MinScore = 0.86`（其余同图 2） | **`Number = 1`**, `Score = 1.0`, **`3.516 ms`**（提速 ~33%）, `[0; 确定]` | 低于 `0.86` 的 3 个圆面团均被金字塔/精排阶段淘汰；**提高 `Minimum_Score` 可同步削减搜索分支、缩短耗时**。 |
| **限制 `Maximum_Number_Of_Objects`**（图 6） | `MaxObj = 2`, `MinScore = 0.65` | **`Number = 2`**, **`Score = [1.0; 0.85]`**, `5.756 ms`, `[0; 确定]` | 在全部过阈候选上按分值降序截取前 2 个；若设为 `0` 则取消上限限制（注意大场景设为 `0` 可能延长运行时间）。 |
| **异形件/混料零检出**（图 7） | 切换到长条法棍图 `frozen_dough_02.png` | 工具卡片与窗口标红 `×`，`Number = 0`, `Score = []`, **`Tool_State = [3; 未找到对象。]`**, `1.215 ms` | 匹配工具找不到任何达标实例时**不仅返回 `Number = 0`，还会将 `Tool_State` 置为警告/错误码 `3`**；下游如需把“0 个”视为正常判断，须显式处理或允许该状态。 |
