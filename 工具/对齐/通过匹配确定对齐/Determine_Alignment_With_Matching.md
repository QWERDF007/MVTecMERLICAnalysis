# `Determine_Alignment_With_Matching`（通过匹配确定对齐）逆向分析与修正版技术说明

> **分析目标**：`merlic_creator.exe` 中的「通过匹配确定对齐」（`Determine_Alignment_With_Matching`）工具  
> **工具源文件**：`Determine_Alignment_With_Matching.mvtool`（`37,650` B，`halcon_version="26.05.0.1"`，含 **9** 个过程；`<xb>` 过程体加密）  
> **共享依赖库**：`ToolShares.hdpl` | `MERLICHelper.hdpl`  
> **官方手册**：`determine_alignment_with_matching.html`（中文手册 / 快速提示）  
> **匹配族关联与算法总论**：[`匹配族工具关联与算法原理深度解析.md`](../../匹配族工具关联与算法原理深度解析.md)（关联工具：[`通过匹配计数`](../../处理/计数/通过匹配计数/Count_With_Matching.md) | [`通过匹配定位`](../../处理/定位/通过匹配定位/Locate_With_Matching.md) | [`通过匹配检查存在状态`](../../处理/检查/通过匹配检查存在状态/Check_Presence_With_Matching.md)）  
> **交互与渲染机制**：[`EasyTouch 交互与渲染机制深度解析`](../../../通用/EasyTouch交互与渲染机制深度解析.md)（路线 A：训练态独占 `_Train_Mouse*` 标定与红/绿 `Cursor`）

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

1. **直接观测事实**：
   - **`.mvtool` 与 `.hdpl` 接口元数据**：提取了 `Determine_Alignment_With_Matching.mvtool` 全部 9 个过程签名与 `<docu>` 范围约束，以及 `ToolShares.hdpl` 中全部 7 个 `MeShares_Matching*` 共享过程签名；`halconc.dll` 导出表包含 153 个匹配相关 C 算子符号（如 `T_create_shape_model`、`T_create_scaled_shape_model`、`T_create_ncc_model`、`T_find_shape_model`、`T_find_scaled_shape_model`、`T_find_ncc_model`、`T_determine_shape_model_params`、`T_determine_ncc_model_params`、`T_vector_angle_to_rigid` 等）。
   - **全部 11 个官方 `.mvapp` 工程持久化特征**：解析了 `examples/mvapps/`（10 个）与 `examples/recipes/verify_chip_number.mvapp`（1 个）中 `merlic_program.xml` 与包内 `Training_Image_5.hobj`——确认**所有 11 个工程均无 `serialized_item_*` 文件**，仅持久化训练图像与 `Training_ROI`。
   - **本地化与实机实验**：核验 `tools_zh_CN.qm` / `tools_en_US.qm` 报错文本，并在 `merlic_creator.exe` 中完成空白遮挡报错、角度容差耗时对比（`180°` vs `5°`）与灰度反转极性匹配实测。
   - **Frida 运行态动态插桩实证（`merlic_creator.exe` + `check_bent_leads.mvapp` 及变体工程）**：在工程加载训练（`_Init` / `_Train`）及 `F6` 运行期间钩取 `HDevEngineCpp::HDevProcedureCall::Execute` 与 `halcon.dll::HLICallProcedure`，**直接观测并解码了全部 3 条匹配路线的 HALCON 原生算子链与实时参数**：
     1. **`shape-based` 训练期**：同步调用 `create_scaled_shape_model`（`[-π, 2π]`、`[0.833333, 1.2]`）与 `create_shape_model` 双模板预创建，并执行 `get_shape_model_params`、`get_shape_model_contours` 与 `affine_trans_contour_xld`；
     2. **`shape-based` + `Size_Tolerance = 0` 执行期**：调用 `find_shape_model(..., 'least_squares_very_high', 'max_deformation 5', 0, 0.8)`（`NumMatches = 1`），**实测未使用 `find_local_deformable_model`**；
     3. **`shape-based` + `Size_Tolerance = 10` 执行期**：切换为 `find_scaled_shape_model(..., 0.909091, 1.1, ...)`，并在随后的 `hom_mat2d_scale` 中带入测得尺度（如 `[0.9996]`）；
     4. **`correlation-based` 训练与执行期**：训练期调用 `create_ncc_model` 与 `gen_contour_region_xld(['border'])`，执行期调用 `find_ncc_model(..., 'true', 0)`；
     5. **对齐矩阵与结果输出**：全分支统一调用 `access_channel([1])`、`vector_angle_to_rigid`、`hom_mat2d_scale` + `affine_trans_contour_xld` 与 `gen_contour_polygon_xld`。
2. **算法级推断**：
   - 未通过界面鼠标操作触发的交互式 EasyTouch 选区阶段（`_Train_MouseMoved` / `_Train_MouseClicked` $\to$ `MeShares_MatchingEstimateROI` / `MeShares_MatchingMClicked`），结合过程签名与 `halconc.dll` 导出符号 `T_determine_shape_model_params` / `T_determine_ncc_model_params` 推断其候选区对比度、层数和质量色计算依赖 HALCON 模板参数估计族能力；`correlation-based` 模式沿用 NCC 无缩放/无形变特性忽略 `Deformation_Tolerance` / `Size_Tolerance`（与手册声明一致）。
3. **未观测 / 未知项**：
   - `.mvtool` 与 `.hdpl` 的 `<xb>` 字节码未作解密；本次 Frida 未捕获鼠标点击交互期的 `_Train_MouseMoved` / `_Train_MouseClicked` 实时调用流，因此 `MeShares_MatchingEstimateROI` 内部三色质量阈值公式及异常/低分失败跳转细节不作源码级断言。

---

## 1. 宿主、`mvtool` 与 `ToolShares.hdpl` 架构及无序列化持久化机制

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` | 1. 调 `_Info` 解析可绘 ROI 类型、`+` 隐藏参数与训练模式布局；<br>2. 在打开工程时恢复 `Training_Image_5.hobj` 与 `ToolTrainingData/Training_ROI`，**自动触发 `_Train_UpdateData` + `_Train` 在内存中重建模型**；<br>3. 转发训练模式画布的 `easyTouch` / `easyTouch+` 事件（参见 [`EasyTouch 交互与渲染机制深度解析`](../../../通用/EasyTouch交互与渲染机制深度解析.md)），并管理标准字段 `Tool_State`、`Processing_Time`、`Default_Trigger`。 |
| **工具逻辑层** | `Determine_Alignment_With_Matching.mvtool` | 定义 9 个过程接口，负责参数校验、调用共享匹配内核与计算输出 6 元 `Alignment_Data`（**注意：不含 `_Save`、`_Load` 与 `_UpdateParams`**）。 |
| **共享匹配内核层** | `ToolShares.hdpl` | 通过 7 个共享过程提供统一模板匹配引擎：`MeShares_MatchingEstimateROI`（三色质量评估）、`MeShares_MatchingMClicked`、`MeShares_MatchingUpdateTrainData`、`MeShares_MatchingRemoveTrainData`、`MeShares_MatchingTrainHelper`、`MeShares_MatchingFindModel`（单/最大 1 实例查找：`Maximum_Number_Of_Objects`）、`MeShares_MatchingClearModel`（`_Finalize` 释放句柄）。 |

> **关键发现（与 `确定与直线边缘对齐` 的重要架构差异）**：  
> 全部 11 个官方 `.mvapp` 压缩包中均**不存在 `serialized_item_0/1` 二进制文件**——本工具不序列化编译后的形状/NCC 模型句柄到磁盘，而是只保存原图 `Training_Image_5.hobj` 与 `Training_ROI` 元组，每次打开工程时利用 `Determine_Alignment_With_Matching_Train` 实时重构模板句柄。

#### 图 ①：架构图（无序列化内存重训练与 `ToolShares` 共享内核）

```mermaid
flowchart LR
    DISK[".mvapp: Training_Image_5.hobj\n+ ToolTrainingData (无 serialized_item)"] -->|"打开工程自动触发 _Train"| MVT["Determine_Alignment_With_Matching.mvtool (9 过程)"]
    HOST["merlic_creator.exe / hdevenginecpp.dll"] --> MVT
    MVT --> TS["ToolShares.hdpl (7 个 MeShares_Matching* 过程)"]
    TS --> HAL["halconcpp.dll (Shape / NCC / Deformable)"]
    HAL --> OUT["6 元 Alignment_Data + Score + Model_Edges"]
```

---

## 2. 功能定位、实景界面与匹配算法核心原理

### 2.1 一句话概括功能
**在“训练模式”下框选目标物体的典型外形轮廓（基于形状）或灰度纹理（基于相关性）构建参考模板；在“处理模式”下在全图或 `ROI ∪ Processing_Region`（有条件交集）限定的搜索区中定位模板实例，计算从“训练参考坐标系”到“当前目标坐标系”的二维变换矩阵 `Alignment_Data` 与匹配分值 `Score`（`[0, 1]`）。**

### 2.2 界面实景对照（官方手册 & MERLIC Creator 全展开视图）

#### 图 1：官方手册标注界面（`check_pen_parts.mvapp` 双局部模型训练）

![MERLIC 官方手册中的通过匹配确定对齐标注界面](./images/manual_matching_ui.png)

- **界面要点**：
  - 右上方 **① 训练参数区**：默认仅可见 **`匹配方法训练`**（`基于形状` / `基于相关性`），其余 5 个训练参数均折叠在 `+` 中；
  - 左侧 **② 训练区域**：上下两栏分别显示 `处理`（插入当前图时带“插入”标签）与唯一参考图 `训练`；
  - 右侧 **③ 图形窗口**：通过 `easyTouch+` 同时选中了圆珠笔笔握与笔尾弹簧 **两个分离的模型 ROI** 以消除细长件的角度估计误差，中央绿色箭头标示参考方向。

#### 图 2：处理模式 `+` 全展开实景（`check_bent_leads.mvapp` 局部坚固区域建模）

![MERLIC Creator 处理模式下展开全部参数的实景图](./images/creator_matching_bent_leads_expanded.png)

- **界面要点**：
  - 上方展开 `+` 后可见全部搜索参数（`处理区域`、`ROI`、`最低分值 0.5`、`方向容差 20.0`、`变形容差 5`、`尺寸容差 0`）与全部 6 个训练参数（`基于形状`、`10`、`5`、`自动`、`5`、`使用极性`）；
  - **“缺陷隔离”选区精髓**：训练框仅框选芯片**下方坚固的金属接插件外壳**，刻意避开上方容易弯折/缺失的 25 根引脚，因此在引脚变形的坏件帧上仍获得高达 `0.97`（XML 记录 `0.95`）的匹配度（`9.675 ms`），把稳定基准面传递给下游 `通过匹配检查存在状态` 去检验引脚。

#### 图 3：训练模式切换与模型 ROI 编辑实景（`check_bent_leads.mvapp`）

![MERLIC Creator 训练模式下模型 ROI 与边缘轮廓预览实景图](./images/creator_matching_training_mode.png)

- **界面要点**：点击左侧 `训练` 缩略图进入训练模式，模型 ROI 高亮蓝色可调框并叠印绿色 `Model_Edges` 与参考箭头（左下角同时显示实时训练结果 `匹配度 = 1.0`），左侧 ROI 绘制栏完整解锁多类型区域绘制与编辑能力。

### 2.3 核心算法原理：`shape-based` vs `correlation-based` 与关键机制

#### 图 ②：原理图（双匹配内核、容差边界与 `Alignment_Data` 刚体矩阵）

```mermaid
flowchart LR
    ROI["Training_ROI (推荐对角双 ROI)"] --> MET{"Matching_Method_Train"}
    MET -- "shape-based" --> SHP["归一化梯度方向金字塔\n(受 Polarity / Contrast 控制)"]
    MET -- "correlation-based" --> NCC["ZNCC 灰度互相关\n(容忍模糊/反光细纹理)"]
    SHP --> LIM["搜索约束: Score>=0.1..1.0\nOrientation_Tolerance [0..180 deg]\nDeformation [0..5] / Size [0..20]"]
    NCC --> LIM
    LIM --> MAT["输出 Alignment_Data (hom_mat2d)\n映射: 参考系 -> 当前图像系"]
```

| 对比维度 | `shape-based`（基于形状，默认） | `correlation-based`（基于相关性 / NCC） |
| :--- | :--- | :--- |
| **底层特征与算子（已实证）** | 调用 **`create_shape_model` / `create_scaled_shape_model`** + **`find_shape_model` / `find_scaled_shape_model`**；基于亚像素梯度边缘与归一化方向向量，仅保留对比度 $\ge$ `Model_Edge_Contrast_Train` 且连通长度 $\ge$ `Minimum_Edge_Length_Train` 的边缘。 | 调用 **`create_ncc_model`** + **`find_ncc_model`**；基于模板 ROI 内像素**灰度值归一化互相关（NCC）**，不抽取边缘特征，同时用 `gen_contour_region_xld('border')` 生成 ROI 边界轮廓用于展示。 |
| **光照与遮挡鲁棒性** | 对全局线性明暗变化天然免疫；允许一定比例遮挡（由 `Minimum_Score` 控制可见比率下限，如 `0.25–0.5`）。 | 对整体线性亮暗漂移具备归一化抗性；适合轮廓破碎、边缘微弱但内部**灰度纹理/字符/图案清晰**的目标（如日期喷码、磨砂表面）。 |
| **极性模式支持** | 支持 `use_polarity`（单通道同极性）、`ignore_global_polarity`（单通道整体反色）、`ignore_local_polarity`（单通道局部反色）与 **`ignore_color_polarity`（多通道彩色边缘对比度变化）**。 | 主要基于单通道灰度关系，在旋转搜索及对比度参数上表现不同（见手册明确说明 `Deformation_Tolerance` 与 `Size_Tolerance` **仅在 `shape-based` 下有效**）。 |
| **形变与尺度支持** | `Deformation_Tolerance`（`0..5 px`）通过 `SubPixel` 选项 **`['least_squares_very_high', 'max_deformation N']`** 实现（未使用局部可变形模型）；`Size_Tolerance`（`0..20` `%`）按百分比触发 **`find_scaled_shape_model`** 匹配缩放，但核心 `Alignment_Data` 仍由 `vector_angle_to_rigid` 构造刚体矩阵，`hom_mat2d_scale` 仅叠加于轮廓展示。 | **不支持**变形容差与尺寸容差（设置将被忽略）。 |
| **金字塔粗精搜索** | 训练时沿金字塔（`Highest_Pyramid_Level_Train` = `auto` / `2..8`）预先构建 `360°`（`[-π, 2π]`）模板，运行时固定 `Greediness = 0.8` 剪枝并在亚像素最高精度 `least_squares_very_high` 精修位姿。 | 同样利用多尺度金字塔（预烘焙 `[-π, 2π]`），运行时以 `SubPixel = 'true'` 在 `±Orientation_Tolerance` 窗口内搜索。 |

### 2.4 HALCON 匹配算法底层调用链与参数映射实证（Frida 运行时解码）

> 说明：本节算子名称与入参均直接捕获自对运行中 `merlic_creator.exe`（以 `check_bent_leads.mvapp` 及其 `Size_Tolerance = 10`、`correlation-based` 变体工程为样本）进行 Frida 动态插桩的真实调用流。

#### （1）工程加载与训练重建（`_Init` / `_Train` $\to$ `MeShares_MatchingTrainHelper`）
1. **`shape-based` 模式双模板预创建机制**（实测 `check_bent_leads.mvapp` 启动序列，`EXEC #113`, `totalOps=145`）：
   - 为避免用户运行期开关 `Size_Tolerance` 触发耗时重训练，工具在训练阶段**同时创建缩放与非缩放两套形状模板句柄**：
     - `create_scaled_shape_model(['auto'], [-3.141593], [6.283185], ['auto'], [0.833333], [1.2], ['auto'], ['auto'], ['use_polarity'], [10, 10, 5], [5])`
     - `create_shape_model(['auto'], [-3.141593], [6.283185], ['auto'], ['auto'], ['use_polarity'], [10, 10, 5], [5])`
   - **参数精确映射关系**：
     - `AngleStart = -π`（`-3.141593`）、`AngleExtent = 2π`（`6.283185`）：训练期固定覆盖 `360°` 全角度，运行期再由 `Orientation_Tolerance` 动态收窄搜索扇区；
     - `ScaleMin = 0.833333`（`1/1.2`）、`ScaleMax = 1.2`：直接对应 `Size_Tolerance` 最大允许范围 `[0, 20]`（`±20%`）；
     - `Contrast = [10, 10, 5]`：严格映射 `[Model_Edge_Contrast_Train, Model_Edge_Contrast_Train, Minimum_Edge_Length_Train]`；
     - `MinContrast = 5`：直接映射 `Search_Edge_Contrast_Train`；`Metric = 'use_polarity'` 映射 `Polarity_Metric_Train`；`NumLevels = 'auto'` 映射 `Highest_Pyramid_Level_Train`。
   - 随后调用 `get_shape_model_params`、`get_shape_model_contours(..., 1)` 及 `affine_trans_contour_xld([1, 0, 576, 0, 1, 596])`，把模型原型轮廓平移至训练 ROI 参考中心 `(576, 596)`。
2. **`correlation-based` 模式模板创建**（实测 `test_align_corr.mvapp` 启动序列，`EXEC #113`, `totalOps=124`）：
   - 调用 `create_ncc_model(['auto'], [-3.141593], [6.283185], ['auto'], ['use_polarity'])`（同样预烘焙 `[-π, 2π]` 全圆）；
   - 前后调用 `gen_contour_region_xld(['border'])` 获取训练 ROI 边框轮廓，用于运行期输出可视轮廓框。

#### （2）运行期三分支单实例查找（`Determine_Alignment_With_Matching` $\to$ `MeShares_MatchingFindModel`）
每帧执行时先运行 `hom_mat2d_identity`、ROI 区域 `area_center` 及 `access_channel([1])`（提取第 1 通道图像），再依据配置分三路检索唯一最高分目标（`NumMatches = 1`）：

1. **`shape-based` + `Size_Tolerance = 0`（标准刚体形状匹配）**：
   ```text
   find_shape_model(ModelID, -0.349066, 0.698132, 0.5, 1, 0.5, ['least_squares_very_high', 'max_deformation 5'], 0, 0.8)
   ```
   - `AngleStart = -rad(Orientation_Tolerance)`（`-20° = -0.349066 rad`），`AngleExtent = 2*rad(Orientation_Tolerance)`（`40° = 0.698132 rad`）；
   - `MinScore = 0.5`，`NumMatches = 1`，`MaxOverlap = 0.5`，`NumLevels = 0`，`Greediness = 0.8`；
   - **`Deformation_Tolerance` 实证**：直接拼接为 `SubPixel = ['least_squares_very_high', 'max_deformation 5']`，利用 HALCON 最小二乘亚像素拟合时的局部形变位移上限实现柔顺匹配，而非 `find_local_deformable_model`。
2. **`shape-based` + `Size_Tolerance = 10`（等比例缩放形状匹配）**：
   ```text
   find_scaled_shape_model(ModelID, -0.349066, 0.698132, 0.909091, 1.1, 0.5, 1, 0.005, ['least_squares_very_high', 'max_deformation 5'], 0, 0.8)
   ```
   - 自动切换为 `find_scaled_shape_model`：将 `Size_Tolerance = 10` 换算为缩放下界 `ScaleMin = 1 / (1 + 0.1) = 0.909091`、上界 `ScaleMax = 1 + 0.1 = 1.1`；实测该调用分支 `MaxOverlap` 传参为 `0.005`（在 `NumMatches = 1` 下不触发多实例重叠剔除），其余 `SubPixel` 与 `Greediness = 0.8` 保持一致。
3. **`correlation-based`（NCC 灰度相关性匹配）**：
   ```text
   find_ncc_model(ModelID, -0.349066, 0.698132, 0.5, 1, 0.5, 'true', 0)
   ```
   - 使用同等角度搜索扇区 `[-0.349066, 0.698132]`、`MinScore = 0.5`、`NumMatches = 1`、`MaxOverlap = 0.5`、`SubPixel = 'true'`、`NumLevels = 0`。

#### （3）对齐矩阵解算与可视化几何生成
匹配成功返回 `(FoundRow, FoundCol, FoundAngle[, FoundScale])` 后，全部三条路径均执行统一后处理序列：
1. **刚体对齐矩阵 `Alignment_Data`**：调用 `vector_angle_to_rigid([576], [596], [0], [FoundRow], [FoundCol], [FoundAngle])`，从训练参考中心 `(576, 596, 0)` 映射到当前匹配位姿，生成 2D 刚体仿射变换矩阵 `Alignment_Data` 输出。
2. **模板轮廓投影 `Model_Edges`**：调用 `hom_mat2d_scale(Alignment_Data, [Scale], [Scale], [FoundRow], [FoundCol])` 再接 `affine_trans_contour_xld`。在 `Size_Tolerance = 0` 或 `correlation-based` 时传入固定 `[1], [1]`；在 `Size_Tolerance = 10` 时实测将匹配尺度（如 `[0.9996], [0.9996]`）围绕当前匹配中心叠加进轮廓矩阵，使渲染与输出的 `Model_Edges` 与实际目标尺度贴合（注意 **`Alignment_Data` 本身先于 `hom_mat2d_scale` 计算，故传给下游的 `Alignment_Data` 为纯刚体旋转+平移矩阵**）。
3. **方向箭头 `Orientation_Arrow`**：调用 `gen_contour_polygon_xld` 基于匹配中心和方向角构造多边形箭头轮廓输出。

#### 补充核心机制解析
1. **`easyTouch` 三色候选评估机制**（`MeShares_MatchingEstimateROI`）：  
   在训练模式下光标移动时（`_Train_MouseMoved`），工具不光返回轮廓，还会输出 **`Color` / `IsGood` 评估颜色**：
   - **绿色（Accepted）**：对比度与边缘结构丰富，适合建立高稳健性模型；
   - **黄色（Warning）**：特征偏少或边缘缺失较多，精度或旋转稳定性可能不足；
   - **红色（Rejected）**：边缘过少或矩形贴近图像边界（运行期工件极易截断半出界）。
2. **`ROI` 与 `Processing_Region` 搜索限定规则（与 `Training_ROI` 彻底独立）**：  
   - **模型区（`ToolTrainingData.Training_ROI`）**：只在训练时指定“要学什么”，存于训练数据中；
   - **搜索区（运行期 `ROI` 与 `Processing_Region`，均在 `+` 下）**：限制运行期“允许去图像哪块区域寻找模板（要求**模板重心**落入搜索区内）”：
     - 两者**均为空** $\implies$ 搜索**全图**（如 `easyTouch` 默认行为）；
     - 两者**仅一个非空** $\implies$ 搜索**非空的那一个区域**（注意公式中另一方视作“空则与全图相交”，实即采用唯一指定区域，如 `check_saw_angles.mvapp` 仅设置 `ROI`）；
     - 两者**均非空** $\implies$ 官方手册说明处理 **`ROI` 与 `Processing_Region` 并集内的图像部分**（外围忽略）。
   - **注意**：`Determine_Alignment_With_Matching` 允许在运行期将上游工具生成的 `ROI` 连接到本工具的搜索 `ROI` 输入端（与 `Determine_Alignment_With_Straight_Border` 无运行期 `ROI` 端口形成鲜明对比）。
3. **与 [`Determine_Alignment_With_Straight_Border`](../确定与直线边缘对齐/Determine_Alignment_With_Straight_Border.md) 选型对比**：
   - **选 `通过匹配确定对齐`**：工件具有复杂外形/独特纹理、支持 **`0°–360°` 全向大旋转**（`Orientation_Tolerance = 180`）、存在微尺度变化（`Size_Tolerance`）、需要搜索框限制（`ROI`）或黑白极性全局反转（`ignore_global_polarity`）、或在 **RGB 彩色边界极性变色下匹配**（`ignore_color_polarity`），以及能直接拦截异形混料（`Score` 跌落或 `无法找到对齐对象`）。
   - **选 `确定与直线边缘对齐`**：工件内部纹理千变万化（如不同颜色线束、多型号元器件）但外廓有两条稳定正交直边，且位移/转角落在固定搜索矩形内（耗时通常更快，`~4–15 ms`）。

---

## 3. `.mvtool` 全部 9 个过程签名全集

提取自 `Determine_Alignment_With_Matching.mvtool`（全部 9 个 `public` 接口；不含 `_Save`、`_Load`、`_UpdateParams`）：

| # | 过程名 | `ic` / `io` → `oo` / `oc` 参数签名 | 对应 `ToolShares.hdpl` 内核 / 核心职责 |
| :-: | :--- | :--- | :--- |
| 1 | `Determine_Alignment_With_Matching` | `ic:(ToolHandle, ROI, Minimum_Score, Orientation_Tolerance, Deformation_Tolerance, Size_Tolerance) io:(Image, Processing_Region)` → `oo:(Model_Edges, Orientation_Arrow) oc:(Alignment_Data, Score)` | 对应 `MeShares_MatchingFindModel`：主执行查找最优单实例（`Maximum_Number_Of_Objects=1`），生成 6 元 `Alignment_Data` 与 `Score`。 |
| 2 | `Determine_Alignment_With_Matching_Finalize` | `ic:(ToolHandle)` → `∅` | 对应 `MeShares_MatchingClearModel`：销毁节点或关闭工程时释放内存中的匹配模型句柄。 |
| 3 | `Determine_Alignment_With_Matching_Info` | `∅` → `oc:(Version, Configuration, Training)` | 向 Creator 汇报版本、`+` 隐藏列表、支持绘制的 ROI 与训练模式配置。 |
| 4 | `Determine_Alignment_With_Matching_Init` | `ic:(ToolHandle)` → `∅` | 创建节点初始句柄及内部状态结构。 |
| 5 | `Determine_Alignment_With_Matching_Train` | `ic:(ToolHandle, Matching_Method_Train, Model_Edge_Contrast_Train, Search_Edge_Contrast_Train, Highest_Pyramid_Level_Train, Minimum_Edge_Length_Train, Polarity_Metric_Train)` → `∅` | 对应 `MeShares_MatchingTrainHelper`：按当前 6 项训练参数 + 已保存训练数据构建形状或相关性模型（工程加载及参数修改时自动触发）。 |
| 6 | `Determine_Alignment_With_Matching_Train_MouseClicked` | `ic:(ToolHandle, MouseCoordinateX, MouseCoordinateY, MouseButton, Training_ROI, 6个训练参数) io:(Training_Image)` → `oc:(Training_ROI_Out, Model_Edge_Contrast_Train_Out, Search_Edge_Contrast_Train_Out, Highest_Pyramid_Level_Train_Out, Minimum_Edge_Length_Train_Out)` | 对应 `MeShares_MatchingMClicked`：easyTouch 单击确认选区，返回更新后的模型 ROI 与自动标定的对比度/金字塔/边长参数（**注意不自动修改 `Matching_Method_Train` 与 `Polarity_Metric_Train`**）。 |
| 7 | `Determine_Alignment_With_Matching_Train_MouseMoved` | `ic:(ToolHandle, MouseCoordinateX, MouseCoordinateY, MouseButton, Training_ROI, 5个训练参数) io:(Training_Image)` → `oo:(Cursor)` | 对应 `MeShares_MatchingEstimateROI`：悬停预览三色质量评估候选 ROI。 |
| 8 | `Determine_Alignment_With_Matching_Train_RemoveData` | `ic:(ToolHandle, DataIndex)` → `∅` | 对应 `MeShares_MatchingRemoveTrainData`：删除指定训练 ROI 索引项并刷新模型。 |
| 9 | `Determine_Alignment_With_Matching_Train_UpdateData` | `ic:(ToolHandle, DataIndex, Training_ROI) io:(Training_Image)` → `∅` | 对应 `MeShares_MatchingUpdateTrainData`：写入手绘/拖拽后的 `Training_ROI` 或更换后的 `Training_Image`。 |

---

## 4. 完整参数、训练数据与结果端口全解

### 4.1 运行期搜索与区域参数（ToolBoard 左上角）

| 端口名（中/英） | 类型 / 范围 / 默认值 | 默认可见 | 含义与工程细节 |
| :--- | :--- | :---: | :--- |
| `Image`（图像） | `iconic (byte)` | 是 | 单值输入图。仅在 `Polarity_Metric_Train = ignore_color_polarity` 时处理多通道；其余极性模式仅使用**第 1 通道（红通道）**。 |
| `Minimum_Score`（最低分值） | `real` `[0.1, 1.0]`，默认 `0.5` | 是 | 匹配得分阈值，越高搜索越快、抗遮挡余量越小。金字塔每一层的初筛得分均须足够高才会向下传。 |
| `Orientation_Tolerance`（方向容差） | `real` `[0.0, 180.0]`°，默认 `20`° | 是 | 允许相对训练姿态旋转 `±Orientation_Tolerance`（`180°` 即 `360°` 全向覆盖）。**收窄该容差可直接加速搜索**（实测从 `180°` 降到 `5°` 耗时从 `43.44 ms` 降至 `29.54 ms`）。 |
| `Deformation_Tolerance`（变形容差） | `integer` `[0, 5]` px，默认 `1` px | **否（`+`）** | 仅 `shape-based` 有效；实测映射为 `find_*shape_model` 的 `SubPixel` 选项 `max_deformation <N>`（`0` 为零变形容忍，未使用局部可变形模型）。 |
| `Size_Tolerance`（尺寸容差） | `integer` `[0, 20]`（`%`），默认 `0` | **否（`+`）** | 仅 `shape-based` 有效；`>0` 时运行期切换为 `find_scaled_shape_model`，按百分比换算缩放区间 `[1/(1+s/100), 1+s/100]`（如 `10` 实测映射 `[0.909091, 1.1]`）。 |
| `ROI`（搜索 ROI） | `ctrl` / `roi`（可多值、可连线） | **否（`+`）** | 限定运行期模板重心的搜索 ROI，支持从上游工具连线传入或手绘追加。 |
| `Processing_Region`（处理区域） | `iconic` / `region`（可连线） | **否（`+`）** | 从上游工具传入区域以限定搜索区，与 `ROI` 共同决定搜索域。 |

### 4.2 训练参数（ToolBoard 右上方）

| 参数名（中/英） | `.mvtool` 声明类型 / 范围 / 默认值 | 默认可见 | 含义与实测细节 |
| :--- | :--- | :---: | :--- |
| `Matching_Method_Train`（匹配方法训练） | `string`（`shape-based` / `correlation-based`），默认 `shape-based` | **是** | 唯一默认展开可见的训练参数；切换形状边缘匹配或 NCC 灰度相关性匹配。 |
| `Model_Edge_Contrast_Train`（模型边缘对比度训练） | `integer` `[5, 100]`（面板可输或 `0` 自动），默认 `10` | **否（`+`）** | **实测细节**：虽 `<docu>` 声明为 `integer`，但官方 11 个 `.mvapp` 中经 easyTouch 标定后多次实测写入 **`17.5`、`41.5`、`43.5`、`35.5` 等 `.5` 精度浮点数**！手设为 `0` 时开启 ROI 自动 contrast 检测。 |
| `Search_Edge_Contrast_Train`（搜索边缘对比度训练） | `integer` `[2, 100]`，默认 `5` | **否（`+`）** | 运行图像中参与搜索匹配的最低边缘对比度阈值（官方工程实测常见 `3`–`6`）。 |
| `Highest_Pyramid_Level_Train`（最高金字塔层数训练） | `string`（`auto` 或 `2..8`），默认 `auto` | **否（`+`）** | 搜索金字塔顶层层数：太小则大图搜索极慢，太大则小特征/虚焦模糊目标易在顶层丢失。 |
| `Minimum_Edge_Length_Train`（最小边缘长度训练） | `integer` `[1, 100]` px，默认 `5` px | **否（`+`）** | 过滤模型中短小碎毛刺轮廓的最小像素长度（`measure_distance_to_center_led` 中设为 `35`）。 |
| `Polarity_Metric_Train`（极性 Metric 培训） | `string`（`use_polarity` / `ignore_color_polarity` / `ignore_global_polarity` / `ignore_local_polarity`），默认 `use_polarity` | **否（`+`）** | 控制明暗反转与彩色通道策略；仅手动切换，easyTouch 不会自动改动它。 |

### 4.3 `ToolTrainingData` 与输出端口

| 分类 | 端口/数据名 | 类型 / 默认可见 | 说明 |
| :---: | :--- | :--- | :--- |
| **`ToolTrainingData`** | `Training_Image` / `Training_ROI` | 离线归档（`Training_Image_5.hobj`） | 仅允许 1 张训练图像；`Training_ROI` 支持多 ROI（支持 `circle`、`paraxial_rect`、`rectangle`），建议选双侧分离 ROI 提升角度稳定性。 |
| **基本输出** | `Alignment_Data` / `Score` / `Tool_State` | **全部默认可见** | 6 元 `hom_mat2d`（参考 $\to$ 当前）；实时匹配度 `[0, 1]`；`Tool_State`（正常 `[0, Ok]`，失败 `[3; 无法找到对齐对象]`）。 |
| **附加输出** | `Model_Edges` / `Orientation_Arrow` / `Processing_Time` | **默认隐藏（`+`）** | 已匹配对齐到当前目标上的模型 XLD 轮廓、方向指示箭头轮廓及执行耗时（ms）。 |
| **宿主触发** | `Default_Trigger` / `Trigger_` | 宿主 `TriggerParameter` | `Default_Trigger` 触发串行下游；展开右上角 `+` 可添加可选条件输入 `Trigger_`（如接入 `Branch_On_Condition`）。 |

> **`.mvtool` `<docu>` 类型细微差异注记**：`_Train_MouseMoved` 中的 `Highest_Pyramid_Level_Train` 在 `<docu>` 中声明为 `sem_type="any"`、`type_list=["integer", "string"]`（而 `_Train` 与 `_Train_MouseClicked` 声明为 `sem_type="string"`）；所有 `MouseCoordinateX/Y` 声明为 `number`（`integer`/`real`），`DataIndex` 与 `MouseButton` 声明为 `integer`。

---

## 5. 工具流程图与全生命周期时序图

### 5.1 内部执行流程图 (`flowchart TD`)

```mermaid
%%{init: {'themeVariables': {'fontSize': '16px'}, 'flowchart': {'nodeSpacing': 22, 'rankSpacing': 28}}}%%
flowchart TD
    INIT["_Init(ToolHandle) / _Info()<br/>初始化字典句柄；打开工程时读取 Training_Image 与 Training_ROI"]
    ET["_Train_MouseMoved / _Train_MouseClicked<br/>easyTouch 三色质量预览与自动标定参数"]
    TRAIN["_Train(...) -> MeShares_MatchingTrainHelper<br/>按 shape-based 或 correlation-based 内存建模（不写 serialized_item）"]

    INIT --> TRAIN
    INIT -. "训练模式选边" .-> ET --> TRAIN

    EXEC["主执行 Determine_Alignment_With_Matching<br/>合并 ROI 与 Processing_Region 确定搜索范围"]
    SEARCH["MeShares_MatchingFindModel<br/>按方法/容差/极性金字塔搜索最优单实例"]
    OK{"Score >= Minimum_Score 且满足容差?"}
    OUT["输出 Alignment_Data (参考->当前), Score, Model_Edges, Orientation_Arrow<br/>Tool_State=[0, Ok] -> Default_Trigger"]
    ERR["匹配不到对象 / 遮挡超限 / 角度越界<br/>Tool_State=[3, 无法找到对齐对象] 并标红节点"]

    TRAIN --> EXEC --> SEARCH --> OK
    OK -- "是" --> OUT
    OK -- "否" --> ERR
```

### 5.2 全生命周期调用时序图 (`sequenceDiagram`)

```mermaid
%%{init: {'themeVariables': {'fontSize': '15px'}}}%%
sequenceDiagram
    autonumber
    actor User as 开发者 / 运行态触发
    participant Creator as merlic_creator.exe
    participant Tool as Determine_Alignment_With_Matching.mvtool
    participant Shares as ToolShares.hdpl / halcon.dll
    participant Down as 下游节点 (Check_Presence / Align_Image 等)

    Note over User,Down: 阶段 A：加载与内存模型重构（无 _Load/_Save）
    Creator->>Tool: _Info() & _Init(ToolHandle)
    opt 打开已有 .mvapp
        Creator->>Tool: _Train_UpdateData(Training_Image_5.hobj, Training_ROI)
        Creator->>Tool: _Train(6 个训练参数)
        Tool->>Shares: create_scaled_shape_model + create_shape_model / create_ncc_model
    end

    Note over User,Down: 阶段 B：训练模式 easyTouch 交互
    User->>Creator: 切换到「训练」并在画布移动光标
    Creator->>Tool: _Train_MouseMoved(...) -> MeShares_MatchingEstimateROI
    Tool-->>Creator: 返回 Cursor 预览与绿/黄/红质量色
    User->>Creator: 单击确认选区（或 Ctrl 追加多 ROI）
    Creator->>Tool: _Train_MouseClicked(...) -> MeShares_MatchingMClicked
    Tool-->>Creator: Training_ROI_Out 及自动标定对比度/金字塔/边长

    Note over User,Down: 阶段 C：处理模式运行与清理
    loop 每帧运行
        Creator->>Tool: Determine_Alignment_With_Matching(Image, ROI, Processing_Region, 容差...)
        Tool->>Shares: MeShares_MatchingFindModel -> find_shape_model / find_scaled_shape_model / find_ncc_model
        Shares->>Shares: vector_angle_to_rigid + hom_mat2d_scale + affine_trans_contour_xld + gen_contour_polygon_xld
        Shares-->>Tool: Alignment_Data, Score, Model_Edges, Orientation_Arrow
        Tool-->>Creator: 返回结果与 Tool_State, Processing_Time
        Creator->>Down: 传递 Alignment_Data 与 Default_Trigger
    end
    Creator->>Tool: _Finalize(ToolHandle) -> MeShares_MatchingClearModel
```

---

## 6. 全部 11 个官方示例工程实测配置与多场景界面

### 6.1 全部 11 个官方 `.mvapp` 解析数据全览

| 示例工程 | 节点 | 匹配方法 | 训练参数 (`ModelC`/`SearchC`/`Pyr`/`MinLen`/`Pol`) | 搜索参数 (`MinScore`/`OriTol`/`DefTol`/`SizeTol`) | `Alignment_Data` 转角 (`det=1`) & `Score` | XML 耗时 | 下游典型消费 |
| :--- | :---: | :--- | :--- | :--- | :--- | ---: | :--- |
| `adapt_brightness_for_measuring.mvapp` | `#4` | `shape-based` | `51` / `3` / `6` / `5` / `use_polarity` | `0.71` / `33°` / `1` / `0` | `θ = -2.1713°`，`Score = 0.93`<br>（双 `rectangle` 模型 ROI） | `9.232 ms` | `#7(Measure_Circle)` |
| `check_bent_leads.mvapp` | `#27` | `shape-based` | `10` / `5` / `auto` / `5` / `use_polarity` | `0.5` / `20°` / `5` / `0` | `θ = +2.4174°`，`Score = 0.95` | `40.252 ms` | `#29(Check_Presence_With_Matching)` |
| `check_pen_parts.mvapp` | `#11` | `shape-based` | `15` / `5` / `auto` / `5` / `use_polarity` | `0.5` / `90°` / `1` / `0` | `θ = -3.9844°`，`Score = 1.0`<br>（双 `rectangle` 局部模型） | `10.157 ms` | 1 分 4 驱动 `#12–#15(Count_With_Matching)` |
| `check_saw_angles.mvapp` | `#54` | `shape-based` | `17.5` / `3` / `7` / `4` / `use_polarity` | `0.5` / `20°` / `1` / `0` | `θ ≈ 0.0°`，`Score = 1.0`<br>（带运行期 `ROI` 限定搜索区） | `6.716 ms` | `#55, #56(Measure_Oriented_Edge_Segment)` |
| `check_single_switches.mvapp` | `#61` | `shape-based` | `50` / `3` / `5` / `25` / `use_polarity` | `0.6` / `20°` / `1` / `0` | `θ = -0.2301°`，`Score = 0.97` | `17.953 ms` | `#62(Align_Image)`（整图对齐） |
| `detect_anomalies_of_bottles.mvapp` | `#83` | `shape-based` | `16` / `3` / `6` / `5` / `use_polarity` | `0.25` / `180°` / `1` / `0` | `θ = +19.1551°`，`Score = 0.78`<br>（`circle` 模型 ROI） | `106.354 ms` | `#84(Align_Image)`（整图对齐） |
| `determine_circle_quality.mvapp` | `#97` | `shape-based` | `10` / `5` / `auto` / `5` / `use_polarity` | `0.5` / `40°` / `1` / `0` | `θ ≈ 0.0°`，`Score = 1.0` | `9.032 ms` | `#98(Measure_Circle)` |
| `measure_distance_to_center_led.mvapp` | `#2` | `shape-based` | `43.5` / `3` / `6` / `35` / `use_polarity` | `0.5` / `20°` / `2` / `0` | `θ ≈ 0.0°`，`Score = 1.0`<br>（双 `paraxial_rect`） | `44.94 ms` | 1 分 6 驱动 3 个 `Locate_With_Matching` + `Measure_Parallel_Edges` 等 |
| `read_best_before_date_with_orientation.mvapp` | `#2` | **`correlation-based`** | `41.5` / `6` / `6` / `8` / `use_polarity` | `0.5` / `180°` / `1` / `0` | `θ = +4.5329°`，`Score = 0.6` | `11.38 ms` | `#3(Read_Text_And_Numbers_With_Deep_Learning)` |
| `read_text_in_3d_height_images.mvapp` | `#147` | `shape-based` | `17.5` / `3` / `5` / `4` / `use_polarity` | `0.4` / `180°` / `0` / `0` | `θ ≈ 0.0°`，`Score = 1.0`<br>（上游先 `Scale_Gray_Range_To_8_Bit`） | `7.136 ms` | `#148`（缩放回接）& `#149(Read_Text_And_Numbers)` |
| `verify_chip_number.mvapp` | `#2` | `shape-based` | `35.5` / `6` / `5` / `15` / `use_polarity` | `0.5` / `20°` / `1` / `0` | `θ ≈ 0.0°`，`Score = 1.0` | `7.256 ms` | `#3` 下游检测 |

### 6.2 多工程与多算法真实界面对照

#### 图 4：双局部模型 ROI + 运行期 `ROI` 区域限制实景（`check_saw_angles.mvapp`）

![check_saw_angles 中双模型匹配与搜索 ROI 限定的实景图](./images/creator_matching_saw_angles_search_roi.png)

- **界面要点**：在重复锯齿背景中不仅定义了左右两个绿色局部特征框（消除单齿重复匹配），还额外在中央区域设定了一个**蓝色矩形搜索 `ROI`** 限定模型中心查找范围（避免匹配到其它重复锯齿），耗时仅 `2.634 ms`、`Score = 1.0`。

#### 图 5：`correlation-based`（基于相关性 NCC）全向匹配驱动深度学习 OCR（`read_best_before_date_with_orientation.mvapp`）

![read_best_before_date_with_orientation 中基于相关性匹配日期区域的实景图](./images/creator_matching_correlation_date.png)

- **界面要点**：右侧切换为 **`基于相关性`**，左上角设 **`方向容差 = 180.0°`** 实现 `360°` 盖面旋转适配。面对微倾斜（`4.53°`）且伴随背景网格印刷干扰的 `09.04.22` 喷码区，以 **`匹配度 = 0.61`** 稳定锁定文字角度并传给下游 `使用深度学习读取文本和数字`，耗时 `6.43 ms`。

#### 图 6：圆形 `Training_ROI` + `180°` 容差匹配瓶口轮廓（`detect_anomalies_of_bottles.mvapp`）

![detect_anomalies_of_bottles 中基于圆形 ROI 全向匹配瓶口的实景图](./images/creator_matching_bottles_rotated.png)

- **界面要点**：采用圆形模板框住整个瓶颈同心环，在最低分值 `0.25`、方向容差 `180.0°` 下准确贴合出多重绿边轮廓（`匹配度 = 0.87`，实测耗时 `43.444 ms`）。

---

## 7. 原参考文档纠偏清单与异常/边界行为实测

### 7.1 对历史参考表述的修正说明

| 原文档位置 | 原文问题 | 修正后事实 |
| :--- | :--- | :--- |
| 第 2.2 节第 55–94 行 | 将全部 6 个训练参数归入*“内部辅助过程专属参数（过程 `_Train` 内部 ic 参数）”* | **定位不准确**：这 6 项是直接可配置/连线的面板**训练参数**（`Matching_Method_Train` 默认可见，其余 5 项默认折叠在 `+` 下），且实际经 easyTouch 后 `Model_Edge_Contrast_Train` 可写入 `.5` 小数。 |
| 第 2.1 节 & 第 3 节 | 未明确基本参数 vs `+` 隐藏项划分；遗漏 `correlation-based`（NCC）原理与 `Size_Tolerance`/`Deformation_Tolerance` 实现机制 | 已补全基本/`+` 分区、`ToolTrainingData` 分区与 Frida 运行时实证：`Size_Tolerance` 为百分比容差并触发 `find_scaled_shape_model`，`Deformation_Tolerance` 通过 `max_deformation` 参数实现（而非可变形模型），`Alignment_Data` 核心仍为 `vector_angle_to_rigid` 刚体矩阵。 |
| 第 3 节 & 持久化 | 未说明本工具不含 `_Save`/`_Load`/`_UpdateParams` 的事实及模型重建机理 | 已由全部 11 个 `.mvapp` 实证补充：**本工具不写 `serialized_item_*` 文件**，仅凭 `Training_Image_5.hobj` + `Training_ROI` 触发 `_Train` 在内存重构模板。 |
| 第 2.1 节第 39 行 & `.mvtool` | 单方面声称 RGB 只取红色通道 | 核验手册第 519 行可知：当 **`Polarity_Metric_Train = ignore_color_polarity` 时可利用全多通道彩色信息**；其余 3 种极性才只用单通道（第一通道）。 |
| 第 6 节第 218–219 行 | 第 218 与 219 行完全复制重复了同一段文字；且第 5 节配图相对路径无法脱离原仓库访问 | 已去除重复段落、补充 11 个完整官方 `.mvapp` 数据表（含原漏掉的 `verify_chip_number.mvapp`）与全套实时截取的真实 Creator 图片。 |

### 7.2 常见 `Tool_State` 错误与多工况实测验证

#### 图 7：遮挡 / 目标缺失触发 `[3; 无法找到对齐对象]`（空白干扰图实测）

![确定对齐失败时返回无法找到对齐对象标红报错实景图](./images/creator_matching_error_tool_state.png)

- **实测说明**：当视野中无符合 `Minimum_Score`（`0.5`）的形状模板时，工具节点与面板标签均亮红色 `×`，左下角 **`工具状态` 精确报 `[3; 无法找到对齐对象]`**（耗时 `1.908 ms`），随后阻断下游 `通过匹配检查存在状态` 与 `评估表达式`；此特性使本工具能有效拦截与训练样本外形完全不符的异型混料（如把线束连接器送入芯片针脚定位工程）。

#### 图 8：`Orientation_Tolerance` 从 `180°` 收窄至 `5.0°` 的实时提速实测（`detect_anomalies_of_bottles.mvapp`）

![收窄方向容差至 5 度时耗时显著降低的实景图](./images/creator_matching_ori_tol_5deg.png)

- **实测说明**：保持完全相同的图像、金字塔与轮廓参数，仅将 `方向容差` 从 `180.0°`（图 6 耗时 **`43.444 ms`**）调整至机械上料已初步定向场景常用的 **`5.0°`**，得分同为 `0.87`，单帧处理耗时降至 **`29.536 ms`**（下降 **`32%`**）。

#### 图 9：灰度极性完全反转下的稳定匹配（`ignore_global_polarity` 实测）

![灰度反色后使用忽略全局极性仍获得 0.95 匹配度的实景图](./images/creator_matching_ignore_global_polarity.png)

- **实测说明**：将原“深色黑底+亮金属罩”的 `bent_leads_03.png` 做全图灰度反转（变成白底浅壳），此时默认的 `use_polarity` 会彻底失效丢标；将 `极性 Metric` 切换为 **`忽略全局极性`（`ignore_global_polarity`）** 后，工具仍在反色图像上准确提取所有模型边缘并给出 **`匹配度 = 0.95`、`[0; 确定]`**（`10.958 ms`）。

---

## 8. 阶段 `A2` 审核校验与双语手册 / `quick_info` / QM / 26.10 RN 对账 `[观测事实]`

| 核对维度 | 实测结论 |
| :--- | :--- |
| **`.mvtool` 真值校验** | `37,650` B，SHA-256 `6fa8bdb8cebfbc2b24d5a9de84302fff1ac9994e68298635904a5f03fa420039`，`halcon_version="26.05.0.1"`，`9` 过程 / `12` 主端口（`<docu>` `12/12` 完整） |
| **26.10 `release_notes.html` 修复核验** | 官方修复了 *“把 `Orientation Tolerance` 设为过大值导致 MERLIC 无响应”* 的缺陷；实测 `<docu>` 将 `Orientation_Tolerance` 明确约束为 `default=20`，**`[0.0, 180.0]`**（`angle`）。另 **`Deformation_Tolerance` 上限为 `5`**（低于 `Locate`/`Count`/`Check_Presence` 的 `10`），`Size_Tolerance` 为 `[0, 20]` |
| **REA 补采与持久化复核** | 本批新增 `check_bent_leads.mvapp`（`ev_4b282ba4...`）、`check_pen_parts.mvapp`（`ev_62eab36d...`，`17→17` 唯一节点）、`determine_circle_quality.mvapp`（`ev_9b3386cc...`，`7→7` 唯一节点）；**全部 `0` 份 `serialized_item_*`** |
| **`tools_zh_CN.qm` 机翻瑕疵** | **`Polarity_Metric_Train => 极性 Metric 培训`**（半英机翻，4 个匹配工具共有）；`Score => 匹配度`、`Minimum_Score => 最低分值` |
| **中文手册瑕疵** | `determine_alignment_with_matching.html` 正文出现空引号 **`对象的搜索区域由“”和 ROI 确定`**（漏译 `处理区域`）；例表存在 `read_text_in_3d_height_image.mvapp` 错拼与重复且漏列 `verify_chip_number.mvapp`（实际 **`11/37`**） |
| **`quick_info`（`en-us` / `zh-cn`）** | 一致提示“对边双 ROI 提高旋转稳健性”与 `Ctrl` `easyTouch+` |
