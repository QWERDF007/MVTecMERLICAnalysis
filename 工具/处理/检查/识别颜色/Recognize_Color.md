# `Recognize_Color`（识别颜色）逆向分析与修正版技术说明

> **分析目标**：[`merlic_creator.exe`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/merlic_creator.exe) 中的「识别颜色」（`Recognize_Color`）工具  
> **工具源文件**：[`Recognize_Color.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Recognize_Color.mvtool)（`20,623` B，全文 `334` 行，`halcon_version="26.05.0.1"`，导出 **6** 个 `public` 过程；`<xb>` 过程体加密）  
> **官方手册**：[中文手册 `recognize_color.html`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/help/manual/zh-cn/Content/Tool_reference/Processing/Checking/recognize_color.html) | [英文手册 `recognize_color.html`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/help/manual/en-us/Content/Tool_reference/Processing/Checking/recognize_color.html) | [快速提示](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/help/quick_info/zh-cn/Content/Tools/Recognize_color/recognize_color.html)  
> **对照审查基准**：[`Recognize_Color.md`（原参考文档）](file:///D:/Project/MVTec%20MERLIC工具说明/分析/通用/工具/处理/检查/识别颜色/Recognize_Color.md)  
> **官方示例工程**：[`recognize_color_of_cables.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/recognize_color_of_cables.mvapp) | [`demonstrate_evaluate_expression.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/demonstrate_evaluate_expression.mvapp)  
> **关联工具文档**：[`Determine_Alignment_With_Straight_Border.md`](file:///D:/Project/MVTecMERLICAnalysis/工具/对齐/确定与直线边缘对齐/Determine_Alignment_With_Straight_Border.md) | [`Align_Image.md`](file:///D:/Project/MVTecMERLICAnalysis/工具/对齐/对齐图像/Align_Image.md) | [`Determine_Alignment_With_Matching.md`](file:///D:/Project/MVTecMERLICAnalysis/工具/对齐/通过匹配确定对齐/Determine_Alignment_With_Matching.md)

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

1. **直接观测事实**：
   - **`.mvtool` 明文接口**：[`Recognize_Color.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Recognize_Color.mvtool) 仅定义 **6** 个 `public` 过程（`Recognize_Color`、`Recognize_Color_Info`、`Recognize_Color_Init`、`Recognize_Color_Train`、`Recognize_Color_Train_RemoveData`、`Recognize_Color_Train_UpdateData`），**不存在 `_Save`、`_Load`、`_UpdateParams`、`access="local"` 过程或 EasyTouch 鼠标学习过程**。
   - **默认值实测澄清**：[`Recognize_Color.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Recognize_Color.mvtool) `<docu>` 中声明 `Minimum_Score` 的 `<default_value>` 为 **`0.01`**（[`demonstrate_evaluate_expression.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/demonstrate_evaluate_expression.mvapp) 实测亦保存为 `0.01`），而官方中英文手册正文均写成 `0.001`，属于手册文本笔误。
   - **`.mvapp` 与 `.qm` 逆向证据**：提取两个官方 `.mvapp` 内 `merlic_program.xml`（均只保存 `<ToolTrainingData>` 与 `Recognize_Color_*/Training_Image_*.hobj`，**无 `serialized_item_*` 二进制模型文件**）；提取 [`tools_zh_CN.qm`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/tools_zh_CN.qm) 中 `Recognize_Color` 的词条与 `Tool_State` 错误文本（如 3 通道限制、ROI 类型限制与训练约束）。
   - **Creator 实机行为实验**：在 [`merlic_creator.exe`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/merlic_creator.exe) 中通过 `PrintWindow` + `PostMessage` 实测捕获了展开端口处理视图、训练模式视图、上游 `Detection_ROI` 动态接入、1 通道灰度图 [`brake_disk_01.png`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/images/Processing/Measuring/brake_disk/brake_disk_01.png) 报错（`[100; 工具要求 3 通道颜色图像。]`）、`Minimum_Score = 0.55` 选择性拒绝输出字面量 `"unknown"`，以及 `Minimum_Score = 0.0` 时黑色无色度连接器被强行判为 `"purple"`。
2. **算法级推断**：
   - 基于过程签名、官方手册明确给出的“内部转入 YUV 色彩空间并仅在 `U`/`V` 通道训练与识别”、“搜索区内每第 3 个像素评估”、“`Noise_Augmentation_Factor` 噪声样本增强”以及双阈值判决规则，推断底层采用的是“RGB → YUV `(U, V)` 色度特征提取 + 有监督多类像素概率分类器（如 HALCON 像素分类器族中的 GMM/MLP/LUT 路线）+ 噪声样本扰动训练”，并结合 `Alignment_Data` 对搜索 ROI 进行免重采样仿射变换。
3. **未观测 / 未知项**：
   - `.mvtool` 的 6 段 `<xb>` 过程体与加壳的 [`merlic_creator.exe`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/merlic_creator.exe)（Wibu AxProtector）未解密，因此具体的 HALCON 分类器算子型号（GMM vs MLP vs LUT）、`Score` 在聚合各采样像素后验概率时的精确数值聚合公式（均值/中位数/裁剪均值），以及 `Noise_Augmentation_Factor` 的精确噪声分布标准差映射系数均属于不可直接观测的实现细节。

---

## 1. 宿主与工具职责边界

| 层级 | 组件 | 真实职责 |
| :--- | :--- | :--- |
| **宿主层** | [`merlic_creator.exe`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/merlic_creator.exe) | 启动/加载时调用 `_Info()` 读取工具版本、端口组态与 `Training` 模式标记，并调用 `_Init(ToolHandle)` 初始化工具状态字典；在编辑/加载期维护左侧训练槽列表、持久化 `<ToolTrainingData>`（`Training_Image_*.hobj`、`Training_ROI`、`Color_Name`），按需调用 `_Train_UpdateData` / `_Train_RemoveData` / `_Train` 重建分类模型；在运行期注入标准字段（`Tool_State`、`Processing_Time`、`Default_Trigger` / `Trigger_`）并把输出与 `Show_Color_Name` 标签渲染到图形窗口。 |
| **辅助规范层** | [`MERLICHelper.hdpl`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/.internal/MERLICHelper.hdpl) | 提供 `Me_add_roi_support_*`、`Me_get_roi_regions`、`Me_set_toolstate_ok/error` 等标准 ROI 解包与状态反馈契约（参考官方开放模板 [`Check_Wafer.hdpl`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/tool_development/tool_templates/Check_Wafer.hdpl)）。 |
| **工具逻辑层** | [`Recognize_Color.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Recognize_Color.mvtool) | 负责训练数据整理与颜色模型训练（接收 `Noise_Augmentation_Factor` 扩展样本分布），并在执行期把输入 3 通道图像转至 YUV 空间，按 `Alignment_Data` 映射检索区后在 `(U, V)` 平面完成逐像素颜色分类、双阈值置信度统计及搜索区域中心输出；不负责文件序列化，也无交互式 EasyTouch 鼠标学习。 |

---

## 2. 功能定位、实景界面与 YUV 色度识别数学原理

### 2.1 一句话概括功能
**在训练模式中利用单色样本 ROI 捕获每种目标颜色在 YUV 空间 `(U, V)` 色度平面上的分布特征并建立多类别颜色模型；在运行模式中对经过 `Alignment_Data` 跟随对齐的多个检索区域（手绘 ROI、上游 `Detection_ROI` 或 `Detection_Region`）内的采样像素逐一分类，通过“单像素最低分值 `Minimum_Score`”与“有效像素最低占比 `Minimum_Ratio_of_Classified_Pixels`”两级过滤，输出各区域的颜色名称、综合匹配度、分类像素占比与中心坐标 `(X, Y)`。**

### 2.2 MERLIC Creator 真实界面与实验截图对照

#### 图 1：官方手册 UI 结构标注图（`recognize_color.png`）

![Recognize_Color 官方手册界面标注](./images/manual_recognize_color_ui.png)

- **官方标注对照**：
  - **① 右上角训练参数区**：放置 **`噪声增强系数`**（`Noise_Augmentation_Factor`，默认 `0.0`）及可展开额外触发端口的 `+` 按钮；
  - **② 左侧训练区**：顶部蓝底高亮行 **`处理`** 代表当前处于运行/处理视图，下方 `+` 按钮（快捷键 `F3`）用于新增训练槽位；**`训练`** 列表展示各颜色训练样本槽（如 `00 purple`、`01 red`、`02 blue`、`03 yellow`），其中复用已有训练图像的条目会显示 `副本属于 <槽号>`，底部 **`应用训练数据`** 按钮触发重新训练；
  - **③ 图形窗口与输出**：当 `显示颜色名称 = 1` 时，每个紫色/蓝色搜索 ROI 旁叠加白色圆角标签展示对应 `Recognized_Color`（默认仅展示基础端口，更多参数与结果须通过上下两个 `+` 展开）。

#### 图 2：电缆线序识别工程全端口展开实景（`recognize_color_of_cables.mvapp`）

![MERLIC Creator 中 Recognize_Color 全端口展开实景](./images/creator_recognize_color_cables_expanded.png)

- **实景验证要点**：
  - 上游同时接入 `从文件获取图像.图像` 与 `确定与直线边缘对齐.对齐数据`，并将左上角隐藏端口（`检测区域`、`检测 ROI`、`分类像素最低比值`）与底部隐藏结果（`分类像素比值`、`X`、`Y`、`处理时间`）全部展开；
  - 对 5 个圆形检索 ROI 输出长度一致的对应元组：`已识别颜色 = [purple; red; blue; yellow; purple]`、`匹配度 = [0.71366444; 0.56...]`、`分类像素比值 = [0.83190757; 0.92...]`、`X = [929.0; 928.0; 930...]`、`Y = [697.0; 880.0; 108...]`、耗时 **`7.777 ms`**、`工具状态 = [0; 确定]`；
  - 图形窗口左侧 ROI 绘制工具栏仅开放 **`与坐标轴平行的矩形`**、**`矩形`**（可旋转）与 **`圆形`**，点 ROI 与线段 ROI 呈灰阶禁用状态。

#### 图 3：训练模式切换与双 `paraxial_rect` 样本标注实景（点击 `00 purple` 缩略图）

![Recognize_Color 训练模式 00 purple 双 ROI 实景](./images/creator_recognize_color_training_mode.png)

- **训练交互细节实测**：
  - 必须点击训练列表左侧**图像缩略图**（如 `00` 槽缩略图）而非仅点击右侧 `颜色名称` 输入框，才能把蓝色高亮条从顶部 `处理` 切换至训练槽位进入训练模式；
  - 进入槽位 `00`（`purple`）后，画布显示首尾两条紫色导线上的 **2 个 `paraxial_rect` 训练 ROI**（对应 `.mvapp` XML 中的两个样本框），且 `01`（`red`）、`02`（`blue`）、`03`（`yellow`）在底层均标注为 **`副本属于 00`**；
  - 处于训练编辑视图时，底部结果端口暂停正常处理输出，实测 `工具状态` 变为 **`[99; 没有...]`**（`处理时间 = 0.0 ms`），等待用户点击 **`应用训练数据`** 或切回顶部 **`处理`** 行。

#### 图 4：上游 `Detection_ROI` 动态接入多区域保险丝颜色识别（`demonstrate_evaluate_expression.mvapp`）

![上游 Detection_ROI 动态接入 Recognzie_Color 实景](./images/creator_recognize_color_upstream_roi.png)

- **上游 ROI 覆盖机制实测**：
  - 本工程中节点 `#2 通过灰度特征检查存在状态` 的输出 `已选取的 ROI`（`Accepted_ROIs`，共 11 个已检出的保险丝矩形框）直接连入 `Recognize_Color` 的 **`检测 ROI`**（`Detection_ROI`）；
  - 一旦 `检测 ROI` 存在上游连线，工具左侧**手绘 ROI 按钮组全部灰阶锁定**（任何先前手绘的 ROI 均被清空并完全由上游动态传入 ROI 替代）；
  - 展开全部结果可见 `已识别颜色 = [blue; yellow; blue; ...]`、`匹配度 = [0.52342638; 0.52...]`、`分类像素比值 = [0.91414141; 0.97...]`、`X = [693.5; 693.0; 690...]`、`Y = [511.0; 333.5; 82.0...]`、耗时 **`17.591 ms`**、`工具状态 = [0; 确定]`；其中 `最低分值` 保持为工具原生默认值 **`0.01`**。

---

### 2.3 YUV 色度识别、抽样评分与双阈值判决数学原理

#### 1. 为什么在 YUV 空间的 `(U, V)` 平面训练与识别？为什么无法识别灰度/黑白？
- 标准工业彩色相机输出 3 通道 `RGB`（`byte`）图像。按照数字视频与图像处理标准换算关系（BT.601 形式），线性转换到 `YUV` 色彩空间：
  $$Y = 0.299 R + 0.587 G + 0.114 B$$
  $$U = 0.492 (B - Y),\quad V = 0.877 (R - Y)$$
  （HALCON `trans_from_rgb(..., 'yuv')` 内部对整数/字节输出带有标准偏置与缩放，但本质一致：`$Y$` 编码**明度/亮度**，`$(U, V)$` 编码**红差与蓝差色度向量**。）
- **光照鲁棒性来源**：当现场光源强度按比例增减或表面存在均匀漫反射明暗波动时，主要引起 `$Y$` 分量剧烈变化；`Recognize_Color` 在**剥离 `$Y$` 通道**、仅基于二维色度特征 `$(U, V)$` 建立类边界后，同一颜色在不同亮度下的特征聚集度显著高于 `RGB` 三维空间，因此具备抗光照强度变化能力。
- **无法区分黑白灰的根本原因**：对于任意中性灰度、纯黑或纯白像素（`$R = G = B = L$`），恒有 `$B - Y = 0$` 且 `$R - Y = 0$`，即所有无彩色（Achromatic）像素全部坍缩在色度原点 `$(U, V) \approx (0, 0)$` 附近：
  - 黑、灰、白在 `(U, V)` 平面上**彼此不可分**，且受噪声影响会产生微小正负偏移，随机落入某个低饱和度彩色类的概率边缘；
  - 若训练集中包含无彩色区域或输入图像仅含单通道灰度（无 U/V 色度），模型无法区分亮度级差，因此工具严格禁止 1 通道图像并明确声明“**无法使用此工具识别灰度值**”。

#### 2. `Score`、`Minimum_Score` 与 `Minimum_Ratio_of_Classified_Pixels` 的两级判决链
结合官方手册明确描述与实测数据，单 ROI 搜索区域的颜色判定与得分逻辑分为以下两级：

```
搜索区域内部像素集合 Ω（叠加 Alignment_Data 变换并裁剪至图像域）
   │
   ├─► 步长抽样：按“每第 3 个像素”抽样（官方手册明文）提取 (U_i, V_i) 特征点
   │
   ├─► 第 1 级（像素级分类与筛选 —— 受 Minimum_Score 控制）
   │      对每个采样像素 i：计算各已训练颜色类别 c ∈ {1..K} 的归属分值/后验概率 s_i(c) ∈ [0, 1]
   │      选取最优类别 c*_i = argmax_c s_i(c)
   │      若 s_i(c*_i) >= Minimum_Score，则像素 i 计入类别 c*_i 的有效分类像素；否则拒绝
   │
   └─► 第 2 级（区域级占比判决与得分汇总 —— 受 Minimum_Ratio_of_Classified_Pixels 控制）
          统计有效分类像素占搜索区采样/总像素的比例 R = Ratio_of_Classified_Pixels ∈ [0, 1]
          若 Minimum_Score > 0 且 (有效主类缺失 或 R < Minimum_Ratio_of_Classified_Pixels)：
              Recognized_Color = "unknown",  Score = 0.0
          否则（通过双阈值；或 Minimum_Score == 0 时禁用 "unknown" 拒绝）：
              Recognized_Color = 主导颜色类名称 c*,  Score = 区域综合匹配度 ∈ (0, 1.0]
```

> **机制推断备注**：从实测 `cable_01.png` 结果来看，在 `Minimum_Score = 0.55` 时红色线（此前低阈值下 `Score = 0.41547161`）被置为 `unknown`（且 `Ratio_of_Classified_Pixels = 0.0`），而紫色线即使在 `Minimum_Score = 0.55` 下 `Ratio_of_Classified_Pixels` 从原低阈值水平下降至 `0.72988334` 仍 $\ge 0.5$ 而通过；说明 `Score` 与单像素概率阈值在特征空间上存在单调耦合关系（具体聚合权重与归一化公式保存在加密 `<xb>` 中，属推断范围）。

#### 3. 噪声增强系数（`Noise_Augmentation_Factor`）与多 ROI 训练的意义
- **`Noise_Augmentation_Factor`（`[0.0, 100.0]`，默认 `0.0`）**：在调用 `Recognize_Color_Train` 建立分类器时，向训练样本像素人为注入随机扰动噪声，等效于在 `(U, V)` 平面**适度扩宽每个已训练颜色类别的概率包络边界**；适用于工件存在色差波动或轻微偏色但类别彼此在色相上分离度足够的场景（值过大可能导致不同颜色边界重叠混淆，故官方建议仅取较小值）。
- **单色多 ROI / 多图训练**：单个训练槽位可绘制多个 `Training_ROI`（例如 `00 purple` 在电缆上下两根紫色导线上各框 1 个 `paraxial_rect`，`car_fuse` 对同一种颜色绘制 `3~4` 个分布在保险丝盒不同位置的 ROI），使训练样本同时覆盖镜头暗角、局部反光与位置阴影，显著提升泛化稳定性；但切忌在一个 ROI 内混入多种颜色或背景杂色。

#### 4. `X` / `Y` 输出坐标与内部 ROI 存储格式的换算观测
- 对比 `recognize_color_of_cables.mvapp` XML 中的 `Detection_ROI[0]`（`['circle', '694.88', '928.19', '53.90', ...]`，HALCON 内部按 `[Row, Column]` 存储）与 Creator 实测结果（图 2）：
  - `X = [929.0; 928.0; 930.0; ...]`, `Y = [697.0; 880.0; 1080.0; ...]`（含微小对齐偏移）；
  - 证实外部输出 **`X` 对应图像列坐标（水平向右为正）**、**`Y` 对应图像行坐标（垂直向下为正）**，二者分别取各检索 ROI/区域经 `Alignment_Data` 变换后的几何中心，与 `Recognized_Color`、`Score`、`Ratio_of_Classified_Pixels` 按**完全相同的元组下标对齐**。

---

## 3. `.mvtool` 全部 6 个过程签名全集

提取自 [`Recognize_Color.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Recognize_Color.mvtool)（共 `6` 个 `public` 过程，无 `access="local"` 内部过程，无 `_Save`/`_Load`/`_UpdateParams`/EasyTouch 过程）：

| # | 过程名 | 作用域 | 精确参数签名（`io` / `ic` → `oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Recognize_Color` | `public` | `io:(Image, Detection_Region)` `ic:(ToolHandle, Detection_ROI, Alignment_Data, Show_Color_Name, Minimum_Score, Minimum_Ratio_of_Classified_Pixels)` → `oc:(Recognized_Color, Score, Ratio_of_Classified_Pixels, X, Y)` | **主执行入口**：校验 3 通道与训练模型状态，将检索区经 `Alignment_Data` 对齐后在 YUV `(U, V)` 平面分类并统计得分与中心坐标。 |
| 2 | `Recognize_Color_Info` | `public` | `∅` → `oc:(Version, Configuration, Training)` | **元数据宣告**：向宿主返回工具版本、端口默认面板结构（basic vs `+` hidden）及启用 `Training` 模式的描述字。 |
| 3 | `Recognize_Color_Init` | `public` | `ic:(ToolHandle)` → `∅` | **实例初始化**：创建并初始化绑定于 `ToolHandle` 的工具运行期字典（空模型、训练样本缓冲区等）。 |
| 4 | `Recognize_Color_Train` | `public` | `ic:(ToolHandle, Noise_Augmentation_Factor)` → `∅` | **离线模型训练**：汇总已录入的各槽位训练图像与样本 ROI，按 `Noise_Augmentation_Factor` 生成噪声增强样本后重建颜色分类模型。 |
| 5 | `Recognize_Color_Train_RemoveData` | `public` | `ic:(ToolHandle, DataIndex)` → `∅` | **删除训练槽**：按 `DataIndex` 从工具内部训练样本列表中移除对应索引槽位的数据。 |
| 6 | `Recognize_Color_Train_UpdateData` | `public` | `io:(Training_Image)` `ic:(ToolHandle, Training_ROI, Color_Name, DataIndex)` → `∅` | **写入/更新训练槽**：向第 `DataIndex` 个训练槽写入训练图像、单色 ROI 元组及目标颜色标签 `Color_Name`。 |

---

## 4. 全量端口、默认值与隐藏属性矩阵

以下严格区分**默认可见端口**与**需点 `+` 展开端口**，并与 `.mvtool` `<docu>` 及两个官方 `.mvapp` XML 实测逐一核对：

### 4.1 主执行与训练对外端口（Creator ToolBoard & `.mvapp` XML）

| 分区与展开方式 | 英文参数名 / 中文显示 | 方向 & 底层类型 (`sem_type`) | 默认值 & 范围约束 | 行为说明与注意事项 |
| :--- | :--- | :--- | :--- | :--- |
| **左上基础可见** | `Image`（图像） | `io` / `image` (`byte`) | 必须为 **3 通道** | 仅接受 RGB 等 3 通道字节彩色图；传入 1 通道灰度图直接报错 `100`。 |
| **左上基础/`+`** | `Alignment_Data`（对齐数据） | `ic` / `hom_mat2d` | 单位阵 `[1,0,0,0,1,0]` | 6 元刚体变换矩阵，仅平移/旋转搜索 ROI 而**免去整图重采样**。注：`cables` 中默认可见，`car_fuse` 未连线时为 `hidden="true"`。 |
| **左上基础可见** | `Show_Color_Name`（显示颜色名称） | `ic` / `condition` (`int`) | 默认 `1`（`0` 或 `1`） | `1` 在图形窗口紧邻每个 ROI 叠加识别结果名称标签；`0` 隐藏文本标签。 |
| **左上基础/`+`** | `Minimum_Score`（最低分值） | `ic` / `number` (`real`) | **`.mvtool` 默认 `0.01`**（范围 `[0, 1]`） | 单像素归属某颜色的最低概率阈值。设 `0` 时禁用 `"unknown"` 强制归类；**注意中英文手册写成 `0.001` 为笔误**。 |
| **左上 `+` 展开** | `Detection_Region`（检测区域） | `io` / `region` (`optional`) | 空区域（隐藏 `hidden="true"`） | 接收上游分割/提取的区域；**与手绘 ROI / `Detection_ROI` 累加并存**，不会覆盖清除手绘 ROI。 |
| **左上 `+` 展开** | `Detection_ROI`（检测 ROI） | `ic` / `roi` (`multivalue`) | 手绘 ROI 序列化元组（`hidden="true"`） | 仅支持 `circle`、`rectangle`、`paraxial_rect`。**一旦连接上游节点，所有手绘 ROI 会被立即删除且画布按钮灰显锁定。** |
| **左上 `+` 展开** | `Minimum_Ratio_of_Classified_Pixels`（分类像素最低比值） | `ic` / `real` | 默认 `0.5`（范围 `[0, 1]`，`hidden="true"`） | 整个搜索区内通过 `Minimum_Score` 筛选的像素最低占比门槛（`0.5` 即须 $\ge 50\%$ 像素命中主导色，否则判为 `"unknown"`）。 |
| **右上训练可见** | `Noise_Augmentation_Factor`（噪声增强系数） | `ic` / `real` | 默认 `0.0`（范围 `[0, 100]`） | 点击“应用训练数据”或加载工程重训时传给 `_Train`，向训练像素注入扰动以扩展色域鲁棒性；建议取较小正值。 |
| **右上 `+` / 底部** | `Trigger_` / `Default_Trigger` | 宿主 `TriggerParameter` | `hidden="false"` | `Default_Trigger` 触发串行下游；展开右上角 `+` 可引出可选条件输入 `Trigger_`。 |
| **底部基础输出** | `Recognized_Color`（已识别颜色） | `oc` / `string` (`multivalue`) | 字符元组 | 每个检索区对应一个字符串；未通过双阈值且 `Minimum_Score > 0` 时输出英文字面量 **`"unknown"`**（中文界面下亦同）。 |
| **底部基础输出** | `Score`（匹配度） | `oc` / `number` (`real`) | `[0.0, 1.0]` | 由搜索区内每第 3 个像素评估综合得出，上限 `1.0`；判为 `"unknown"` 时恒为 **`0.0`**。 |
| **底部基础输出** | `Tool_State`（工具状态） | 宿主扩展 / `tool_state` | `[0, "Ok"]` | 正常 `[0; 确定]`；无 ROI 返回 `1`；非 3 通道返回 `100`；训练模式停留在样本槽返回 `99`。 |
| **底部 `+` 展开** | `Ratio_of_Classified_Pixels`（分类像素比值） | `oc` / `real` (`hidden="true"`) | `[0.0, 1.0]` | 实际被分类为已识别颜色的像素所占比例，用于与 `Minimum_Ratio_of_Classified_Pixels` 对标调参。 |
| **底部 `+` 展开** | `X`, `Y`（X 轴 / Y 轴） | `oc` / `coordinates.x`, `y` | `[-32767, 32767]` (`hidden="true"`) | 各搜索区域几何中心坐标（与 `Recognized_Color` / `Score` 顺序一一对应）。 |
| **底部 `+` 展开** | `Processing_Time`（处理时间） | 宿主扩展 / `double` | 单位 `ms` (`hidden="true"`) | 单次 `Recognize_Color` 执行耗时。 |

### 4.2 训练与辅助过程内部参数（非 ToolBoard 外接端口）

| 所属过程 | 参数名 | 方向 & 类型 | 含义与持久化载体 |
| :--- | :--- | :--- | :--- |
| `_Info` | `Version`, `Configuration`, `Training` | `oc` / `string` | 向宿主宣告版本、UI 布局配置与训练模式支持。 |
| `_Init` | `ToolHandle` | `ic` / `tool_handle` | Creator 分配并透传的工具状态字典句柄。 |
| `_Train_UpdateData` | `Training_Image` (`io`), `Training_ROI` (`ic`), `Color_Name` (`ic`), `DataIndex` (`ic`) | `byte` / `roi` / `string` / `int` | 与 `.mvapp` 内 `<ToolTrainingData>` 一一映射：每个槽位存一份 `Recognize_Color_<id>/Training_Image_<k>.hobj`、多组 `paraxial_rect`/`rectangle`/`circle` ROI 元组及类别名字符串。 |
| `_Train_RemoveData` | `DataIndex` | `ic` / `integer` | 删除指定训练槽后触发重新训练或刷新训练列表。 |

---

## 5. 全生命周期流程图与时序图

### 5.1 内部执行与双阈值判定流程图 (`flowchart TD`)

```mermaid
%%{init: {'themeVariables': {'fontSize': '15px'}, 'flowchart': {'nodeSpacing': 22, 'rankSpacing': 28}}}%%
flowchart TD
    INIT["1. _Info() + _Init(ToolHandle)<br/>声明支持 Training 模式并初始化工具句柄"]
    TR_LOAD["2. _Train_UpdateData(Training_Image, Training_ROI, Color_Name, DataIndex)<br/>写入各颜色槽位样本"]
    TR_RUN["3. _Train(ToolHandle, Noise_Augmentation_Factor)<br/>转 YUV 取 (U, V) + 噪声增强 -> 构建颜色分类器"]
    CHK_IMG{"4. Recognize_Color 主执行<br/>输入 Image 是否为 3 通道彩色图?"}
    ERR_CH["Tool_State = 100<br/>工具要求 3 通道颜色图像。"]
    CHK_ROI{"5. 是否存在有效模型及检索区?<br/>(Detection_ROI 优先并覆盖手绘 ROI; Detection_Region 累加)"}
    ERR_ROI["Tool_State = 1 / 警告<br/>缺少检索 ROI/区域或训练模型"]
    ALIGN["6. 对齐与色彩转换<br/>Alignment_Data 仿射变换检索区; 图像转 YUV 提取 (U, V)"]
    EVAL["7. 抽样分类与双阈值过滤<br/>每第3像素评估 -> Minimum_Score 与 Minimum_Ratio_of_Classified_Pixels"]
    PASS{"是否通过双阈值?<br/>(或 Minimum_Score == 0)"}
    OUT_OK["输出 Recognized_Color, Score, Ratio, X, Y<br/>Show_Color_Name=1 时叠加标签 -> Tool_State=[0, Ok]"]
    OUT_UNK["Recognized_Color = 'unknown', Score = 0.0<br/>仍输出实际 Ratio, X, Y"]

    INIT -. "编辑/加载训练槽" .-> TR_LOAD --> TR_RUN --> CHK_IMG
    INIT --> CHK_IMG
    CHK_IMG -- "否 (1通道灰度)" --> ERR_CH
    CHK_IMG -- "是 (3通道RGB)" --> CHK_ROI
    CHK_ROI -- "否" --> ERR_ROI
    CHK_ROI -- "是" --> ALIGN --> EVAL --> PASS
    PASS -- "是 / 强制归类" --> OUT_OK
    PASS -- "否" --> OUT_UNK
```

### 5.2 Creator 宿主与 `.mvtool` 全生命周期交互时序图 (`sequenceDiagram`)

```mermaid
%%{init: {'themeVariables': {'fontSize': '15px'}}}%%
sequenceDiagram
    autonumber
    actor User as 开发者 / 产线触发
    participant Creator as merlic_creator.exe (宿主)
    participant XML as .mvapp (XML + .hobj)
    participant Tool as Recognize_Color.mvtool

    Note over Creator,Tool: 阶段 A：加载与自动重建（无 _Save/_Load）
    Creator->>Tool: Recognize_Color_Info()
    Tool-->>Creator: Version, Configuration, Training
    Creator->>Tool: Recognize_Color_Init(ToolHandle)
    Creator->>XML: 读取 ToolTrainingData & Training_Image_*.hobj
    loop 每个训练槽位 DataIndex
        Creator->>Tool: Recognize_Color_Train_UpdateData(Training_Image, Training_ROI, Color_Name, DataIndex)
    end
    Creator->>Tool: Recognize_Color_Train(ToolHandle, Noise_Augmentation_Factor)

    Note over User,Tool: 阶段 B：手动修改训练样本与颜色类别
    User->>Creator: 点击训练槽缩略图 / 按 F3 添加样本 / 绘制单色 ROI / 点击“应用训练数据”
    Creator->>Tool: Recognize_Color_Train_UpdateData(...) / _Train_RemoveData(...)
    Creator->>Tool: Recognize_Color_Train(ToolHandle, Noise_Augmentation_Factor)

    Note over User,Tool: 阶段 C：F6 单步 / F5 连续运行周期
    loop 每帧执行
        User->>Creator: 触发执行 (或上游 Trigger_ 到达)
        Creator->>Tool: Recognize_Color(Image, Detection_Region, Detection_ROI, Alignment_Data, Show_Color_Name, Minimum_Score, Minimum_Ratio)
        Tool-->>Creator: Recognized_Color, Score, Ratio_of_Classified_Pixels, X, Y, Tool_State, Processing_Time
        Creator->>User: 按 Show_Color_Name=1 在 ROI 旁渲染颜色名并将元组送入下游 Evaluate_Expression
    end
```

---

## 6. 官方示例工程配置与对比审查勘误

### 6.1 两个官方 `.mvapp` 实测数据明细

| 示例工程 | 节点与上游拓扑 | 训练数据配置（`<ToolTrainingData>` 实测） | 运行期关键参数与下游连线 | 实测耗时 / 输出 |
| :--- | :--- | :--- | :--- | :--- |
| [`recognize_color_of_cables.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/recognize_color_of_cables.mvapp) | `#3 Recognize_Color`；上游 `#1 Acquire_Image_From_File` (`cables/` 2448×2048 RGB) + `#2 Determine_Alignment_With_Straight_Border` | 共 `4` 槽：`purple`(2个 `paraxial_rect`)、`red`(1个)、`blue`(1个)、`yellow`(1个)；均存储于 `Recognize_Color_2/Training_Image_3..6.hobj`（无 `.ser` 文件） | `Noise_Augmentation_Factor = 0`；`Minimum_Score = 0.05`；`Minimum_Ratio_of_Classified_Pixels = 0.5`；`Show_Color_Name = 1`；5 个手绘圆形 `Detection_ROI` 接入 `Alignment_Data` | 实测 `cable_01.png` 耗时 `7.777 ms`；`Recognized_Color` 连入 `#4 Evaluate_Expression` 校验线序 `['purple', 'red', 'blue', 'yellow', 'purple']` |
| [`demonstrate_evaluate_expression.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/demonstrate_evaluate_expression.mvapp) | `#4 Recognize_Color`；上游 `#1 Acquire_Image_From_File` (`car_fuse/` 1024×684 RGB) + `#2 Check_Presence_With_Gray_Features` | 共 `3` 槽：`red`(4个 ROI：`paraxial_rect`/`rectangle`)、`yellow`(3个)、`blue`(3个)；存储于 `Recognize_Color_3/Training_Image_3..5.hobj` | `Noise_Augmentation_Factor = 0`；`Minimum_Score = 0.01`（默认）；`Minimum_Ratio_of_Classified_Pixels = 0.5`；`Alignment_Data` 未连线（`hidden="true"`）；`#2.Accepted_ROIs -> Detection_ROI` | 实测 `car_fuse_01.png` 耗时 `17.591 ms`；`Recognized_Color` 连入 `#5 Count colors` 统计各色保险丝数量与奇偶性 |

> 注：官方容器示例 [`examples/containers/rte/data/recognize_color_of_cables.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/containers/rte/data/recognize_color_of_cables.mvapp) 与桌面端 `recognize_color_of_cables.mvapp` 在 `Recognize_Color` 算法参数、训练数据和逻辑上完全一致，仅将取图路径指向容器内路径 `/opt/mvtec/data/images`。
>
> **补充底层容器与样本核验（实测 `.mvapp` ZIP 与颜色分布）**：
> - 对 [`recognize_color_of_cables.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/recognize_color_of_cables.mvapp) 执行归档哈希比对证实：虽然 XML 为 4 个颜色槽各挂载一份 `Recognize_Color_2/Training_Image_3..6.hobj`（`15,052,928 B`，`2448×2048` 3 平面 HOBJ），但全部 4 份与上游 `Determine_Alignment_With_Straight_Border_1/Training_Image_3.hobj` 的 **SHA-256 完全一致（`287ae7d0da42f96c...`）**，即复用同一原图时 Creator 为各槽独立保存镜像副本（对应 `01..03` UI 标注“副本属于 00”）；而上游直边对齐写入了 `serialized_item_0`（`552 B`）与 `serialized_item_1`（`541 B`），`Recognize_Color_2` 下则 **无任何 `serialized_item_*` 文件**。
> - XML 快照中 `yellow` 匹配度最低（`0.2612`，其余三色 `0.5764~0.7166`），原因在于其训练框尺寸较宽（包含线缆表面白色反光条带，拉宽了 `(U, V)` 靠近原点 `(0, 0)` 方向的分布方差），但因有效分类像素占比高达 `89.53% >> 50%` 仍能稳定检出。

### 6.2 对照参考文档 [`Recognize_Color.md`](file:///D:/Project/MVTec%20MERLIC工具说明/分析/通用/工具/处理/检查/识别颜色/Recognize_Color.md) 的关键勘误

| 审查维度 | 原参考文档问题 | 本文实证修正结论 |
| :--- | :--- | :--- |
| **1. `Noise_Augmentation_Factor` 归类错位** | 第 2.2 节将其混入“内部辅助过程专属参数（不对外暴露）”，未说明其在界面上的实际交互位置。 | 实机（图 1~4）证明它是位于 ToolBoard **右上角“训练参数”栏**的直接可见/可编辑/可连线实数端口（默认 `0.0`，范围 `[0, 100]`），仅 `ToolHandle` 与 `_Train_*` 索引/图框参数为内部宿主管理字段。 |
| **2. 未区分默认可见端口与 `+` 隐藏端口** | 第 2.1 节把全部 `13` 个端口混为一表，未标注哪些默认折叠在 `+` 后。 | 经 `.mvapp` XML `hidden` 属性及实机界面的对比验证：`Detection_Region`、`Detection_ROI`、`Minimum_Ratio_of_Classified_Pixels`、`Ratio_of_Classified_Pixels`、`X`、`Y` 与 `Processing_Time` 默认折叠于 `+` 后（`Minimum_Score` 在新工具中为默认 `0.01` 且在 `car_fuse` 未展开状态下亦可折叠）。 |
| **3. 算法实现事实与推断混写** | 第 3 节直接将 HALCON `create_class_mlp`/`train_class_mlp`/`classify_image_class_mlp` 当作已验证事实陈述。 | `<xb>` 过程体加密未解，`.mvtool` 未明文出现算子名；仅可严密归类为“基于 YUV `(U, V)` 与噪声增强的有监督颜色像素分类器族（如 GMM/MLP/LUT）”算法推断，不得虚构确凿算子调用事实。 |
| **4. 虚构 `_Save`/`_Load` 模板化套话** | 第 3 节第 4 条写“*若实现 `_Save`/`_Load`，模型句柄以 `serialized_item_*` 二进制形式保存*”。 | [`Recognize_Color.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Recognize_Color.mvtool) **无 `_Save`/`_Load` 过程**；实测两个 `.mvapp` 压缩包内均**零个 `serialized_item_*` 文件**，仅靠 `<ToolTrainingData>` + `.hobj` 样本图固化并在加载时通过 `_Train_UpdateData` + `_Train` 即时重建模型。 |
| **5. 未揭示中英文手册默认值冲突与 `"unknown"` 字面量** | 沿用 `.mvtool` `0.01` 但未比对官方手册 `0.001` 冲突；第 2.1 节把输出写为中文 `"未知"`；第 5 节图片相对路径失效且缺实验截图。 | 实测确认原生默认值为 `0.01`（官方手册 `0.001` 为文档笔误）；实测证明即使在中文版 Creator 中，被拒绝区域 `Recognized_Color` 输出的仍是**英文字面量 `"unknown"`**（若下游用 `Evaluate_Expression` 判断拒识状态必须比对 `'unknown'` 而非 `'未知'`）。 |

---

## 7. 实机实验与异常边界行为矩阵

> 以下全部现象均在 [`merlic_creator.exe`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/merlic_creator.exe) 中修改临时 `.mvapp` 实机运行 `F6` 捕获并逐帧核验。

### 图 5：传入 1 通道灰度图 `brake_disk_01.png` 触发报错 `100`

![Recognize_Color 传入单通道灰度图触发 100 报错实景](./images/creator_recognize_color_gray_image_error.png)

### 图 6：`Minimum_Score = 0.55` 选择性拒识输出 `"unknown"`（含黑色连接器第 6 个 ROI）

![Minimum_Score=0.55 选择性输出 unknown 实景](./images/creator_recognize_color_threshold_unknown.png)

### 图 7：`Minimum_Score = 0.0` 禁用拒识后，无色度黑色连接器被强行判为 `"purple"`

![Minimum_Score=0.0 时黑色连接器被强行归类为 purple 实景](./images/creator_recognize_color_min_score_zero_connector.png)

### 7.1 实测行为与排错汇总表

| 测试场景 | 实测条件与输入改动 | 实机观测现象与返回值 | 底层原因与工程排错对策 |
| :--- | :--- | :--- | :--- |
| **1 通道灰度图输入**（图 5） | `cables` 工程保留 4 槽 RGB 模型，切断 `Alignment_Data` 连线，仅将 `Acquire_Image_From_File` 指向 1 通道灰度图 `brake_disk_01.png`（`1280×1024`, `'L'`） | 工具卡片立即标红 `×`；画布呈现灰度刹车盘与 4 个搜索圆环；结果 `已识别颜色`/`匹配度` 为空，`工具状态 = [100; 工具要求 3 通道颜色图像。]` | 无法提取 YUV 的 `U`/`V` 色度分量；若上游曾做了灰度化/单通道预处理，须把原 RGB 图像（或经 `Align_Image` 保留 3 通道的彩色图像）连入 `Recognize_Color`。 |
| **高 `Minimum_Score` 选择性拒识**（图 6） | 对 `cable_01.png`（`2448×2048`）将 `Minimum_Score` 提至 `0.55`，并在右侧黑色连接器壳体 `(1750, 920)` 新增第 6 个圆形 ROI | 紫线（两处）与蓝线通过判定，`匹配度[1] = 0.80663138`、`分类像素比值[1] = 0.72988334`；而红线（低阈值原分值约 `0.415`）、黄线与黑色连接器均被判为 **`unknown`**（对应 **`Score = 0.0`**） | 验证两级滤波联动与未匹配输出格式：中文界面下 `Recognized_Color` 输出英文 **`"unknown"`**，`Evaluate_Expression` 判断时切勿写成 `'未知'`。 |
| **`Minimum_Score = 0.0` 强行归类与无彩色陷阱**（图 7） | 同一图像与同一组 6 个 ROI，仅把 `Minimum_Score` 改为 `0.0` | 原先的红线、黄线恢复正常识别（`红=0.41547161`, `分类像素比值[0]=0.92034218`），但**第 6 个位于纯黑连接器上的 ROI 被强行判定为 `purple`**！ | ① `Minimum_Score = 0` 会彻底关闭 `"unknown"` 拒绝机制；② 纯黑/灰/白表面在 YUV 平面处于 `U≈0, V≈0` 奇异原点，微弱色度噪声即被归入最近的已训练类别。**工程中切勿用 `Recognize_Color` 检测黑白灰件，且 `Minimum_Score` 严禁设为 `0`。** |
| **训练/参数缺省与类型错误**（`.mvapp` & `.qm` 提取） | 空 `Detection_ROI` 与 `Detection_Region`；或上游传入点/线段 ROI | ① 无任何搜索区时报 `Tool_State = 1`（`工具要求有检测 ROI 或检测区域。`）；② 传入不支持 ROI 类型时报 `给定 ROI 的类型不受支持。该工具仅支持“圆形”、“矩形”或“与坐标轴平行的矩形”类型的 ROI。`；③ 训练槽缺 ROI/缺颜色名同样直接阻断训练。 | 若上游连线到 `Detection_ROI`（如 `Check_Presence_With_Gray_Features.Accepted_ROIs`）时遇到 0 检出，本工具同样会因传入空 ROI 元组进入状态 `1` 或输出空数组，应在下游做好空元组判断。 |

### 7.2 对齐链路对比实验：不接对齐 vs 直传 `Alignment_Data` vs 串联 `Align_Image`（`cable_11.png` 实测）

为验证 `Recognize_Color` 与上游对齐工具（[`Determine_Alignment_With_Straight_Border`](file:///D:/Project/MVTecMERLICAnalysis/工具/对齐/确定与直线边缘对齐/Determine_Alignment_With_Straight_Border.md) / [`Align_Image`](file:///D:/Project/MVTecMERLICAnalysis/工具/对齐/对齐图像/Align_Image.md)）的协作差异，我们在倾斜/偏移测试帧 `cable_11.png` 上对比运行 4 组完整实验：

#### 图 8：不输入 `Alignment_Data`（单位阵 `[1,0,0,0,1,0]`）直接运行倾斜图 `cable_11.png`

![不接对齐数据运行倾斜图导致后4个ROI失效为unknown](./images/creator_rc_no_alignment_tilted.png)

#### 图 9：方案 A — 原图 + `Determine_Alignment_With_Straight_Border.Alignment_Data` 直传 `Recognize_Color`

![方案A：原图配合Alignment_Data直传Recognize_Color实景](./images/creator_rc_scheme_a_direct_align_tilted.png)

#### 图 10：方案 B — 先经 `Align_Image` 旋正，再接 `Aligned_Image` + `Adapted_Alignment_Data`

![方案B：先经Align_Image旋正图像再输入Recognize_Color实景](./images/creator_rc_scheme_b_via_align_image_tilted.png)

#### 图 11：常见错误 — 串联 `Align_Image` 后残留/误接原始 `Alignment_Data` 导致二次错位

![方案B误留历史Alignment_Data导致ROI二次偏转失效实景](./images/creator_rc_scheme_b_double_align_pitfall.png)

| 实验方案（同一帧 `cable_11.png`） | 检索区坐标 `(X, Y)` | `Recognized_Color` | 实测 `Score` / `Ratio`（第 1~2 槽） | 工具耗时与工程差异结论 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 无对齐数据**（单位阵 `[1,0,0,0,1,0]`，图 8） | 停在参考坐标原位 `[928.0; 927.0; ...]`, `[695.0; 878.0; ...]` | **`[purple; unknown; unknown; unknown; unknown]`** | `[0.65296; 0.0]`, `[0.67648; 0.0]` | 耗时 `6.155 ms`；因来料上移偏斜，后 4 个圆形 ROI 掉入白色缝隙或邻近导线导致大面积误拒识。 |
| **2. 方案 A：原图 + 直传 `Alignment_Data`**（图 9，推荐） | **随动变换到当前帧实位** `[973.0; 953.0; ...]`, `[633.0; 815.0; ...]` | **`[purple; red; blue; yellow; purple]`** | `[0.67132; 0.57...]`, `[0.83102; 0.97...]` | **仅 `Recognize_Color` 耗时 `7.786 ms`**；零整图重采样损失，直接给出当前图像真实像素坐标 `(X, Y)`。 |
| **3. 方案 B：先过 `Align_Image` 再入 `Recognize_Color`**（图 10） | 停在参考坐标原位 `[928.0; 927.0; ...]`, `[695.0; 878.0; ...]` | **`[purple; red; blue; yellow; purple]`** | **`[0.73072; 0.53...]`, `[0.87346; 0.99...]`** | `Recognize_Color` 耗时 `8.696 ms` + 上游 `Align_Image` 整图重采样额外耗时；双线性插值平滑叠加 `每第3像素` 抽样相位改变导致 `Score`/`Ratio` 与方案 A 有微小差异，且存在旋正黑边切入 ROI 风险。 |
| **4. 常见错接：过 `Align_Image` 后仍留旧矩阵**（图 11） | 对已摆正图像二次偏转到 `[973.0; 953.0; ...]`, `[633.0; 815.0; ...]` | **`[unknown; unknown; unknown; yellow; purple]`** | `[0.0; 0.0; 0.0; 0.30...]`, `[0.0; 0.0; 0.0; 0.73...]` | 图像已被旋正回参考态，ROI 却再次按倾角偏移滑入黑色连接器壳体，导致前 3 槽失效；接 `Aligned_Image` 时必须同步把 `Adapted_Alignment_Data`（单位阵）连入或清空旧矩阵。 |

### 7.3 【识别颜色】与【对齐】工具协作核心机理问答

1. **为什么需要输入对齐数据（`Alignment_Data`）？**
   - `Recognize_Color` 的手绘检测 ROI 坐标均固化在**参考（训练）姿态坐标系**下；当来料发生平移或旋转时，不带对齐的圆形/矩形检索框会停在原位并漂移到背景缝隙、相邻颜色带或黑色壳体中（见图 8，`cable_11.png` 实测后 4 个 ROI 全部变为 `unknown`）。
   - 接入 6 元刚体变换矩阵 `Alignment_Data`（$\mathbf{p}_{\text{ref}} \to \mathbf{p}_{\text{cur}}$）后，工具仅对轻量级检索 ROI 坐标执行 `affine_trans_*` 跟随变换，在**零整图重采样开销**的前提下保证搜索区域精准贴合当前帧工件（见图 9）。

2. **与【确定与直线边缘对齐】、【通过匹配确定对齐】、【对齐图像】是什么关系？**
   - 三者分工为**“位姿求解 →（直接矩阵传参 或 整图旋正）→ 颜色检测”**：
     - [`Determine_Alignment_With_Straight_Border`](file:///D:/Project/MVTecMERLICAnalysis/工具/对齐/确定与直线边缘对齐/Determine_Alignment_With_Straight_Border.md) 与 [`Determine_Alignment_With_Matching`](file:///D:/Project/MVTecMERLICAnalysis/工具/对齐/通过匹配确定对齐/Determine_Alignment_With_Matching.md) 负责从图像中求解当前工件相对参考姿态的二维刚体变换矩阵 **`Alignment_Data`**；
     - [`Align_Image`](file:///D:/Project/MVTecMERLICAnalysis/工具/对齐/对齐图像/Align_Image.md) 负责将该 `Alignment_Data` **实际重采样作用到整幅像素图像上**，生成旋正后的 `Aligned_Image` 与单位阵 `Adapted_Alignment_Data = [1, 0, 0, 0, 1, 0]`，主要服务于**本身不支持 `Alignment_Data` 端口的下游工具**（如深度学习异常检测、固定网格滤波等）；
     - `Recognize_Color` 原生支持 `Alignment_Data` 端口，因此与 [`Align_Image`](file:///D:/Project/MVTecMERLICAnalysis/工具/对齐/对齐图像/Align_Image.md) 属于**替代关系（二选一消费上游对齐结果）而非必须串联关系**。

3. **不输入 `Alignment_Data` 也能用吗？**
   - **可以，并非必填**。以下三类场景不需要接 `Alignment_Data`：
     1. **来料机械治具定位固定**：工件每帧位置偏差远小于检测 ROI 半径余量；
     2. **检测区域来自上游实时动态输出**：如 [`demonstrate_evaluate_expression.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/demonstrate_evaluate_expression.mvapp) 中 `Detection_ROI` 直接连接上游 [`Check_Presence_With_Gray_Features`](file:///D:/Project/MVTecMERLICAnalysis/工具/处理/检查/识别颜色/images/creator_recognize_color_upstream_roi.png) 检出的 `Accepted_ROIs`，天然随目标动态定位（见图 4）；
     3. **上游已经过 `Align_Image` 或 `Rotate_Image` 把图像拉正回参考坐标**：此时 `Alignment_Data` 必须断开保持单位阵 `[1, 0, 0, 0, 1, 0]`，或直接连接 `Align_Image.Adapted_Alignment_Data`。

4. **先经【对齐图像】旋正后再送给【识别颜色】，和直接传入【对齐数据 + 原图】效果一样吗？**
   - 仅从“多数稳定工况下能否输出正确颜色类名”来看近似，但**分值精度、输出坐标语义、计算耗时、大角度边缘鲁棒性与错接风险均不同**：
     1. **`Score` 与 `Ratio_of_Classified_Pixels` 存在重采样扰动**：`Align_Image` 对 RGB 整图执行双线性插值重采样会轻度平滑边缘色度与像素纹理，同时改变 `Recognize_Color`“每第 3 个像素抽样”的网格相位，导致二者数值指标并不完全一致（图 9 vs 图 10 第 1 槽实测：`0.67132 / 0.83102` vs `0.73072 / 0.87346`）；
     2. **输出 `(X, Y)` 坐标语义不同**：方案 A 输出**当前原始图像中工件的真实像素坐标**（`X=973, Y=633`），方案 B 输出**参考姿态网格下的固定坐标**（`X=928, Y=695`），若需相机坐标定位反馈则方案 B 还需反算逆变换；
     3. **额外耗时与黑边裁切风险**：方案 B 每帧需多付出一次整图仿射重采样开销（`2448×2048` RGB 图另增数毫秒），且大角度旋转后图像边缘填充的纯黑 `(0, 0, 0)` 像素若切入检测 ROI 会导致失真或拒识为 `unknown`；
     4. **双倍变换陷阱（见图 11）**：一旦采用方案 B 却遗留了历史缓存矩阵或误接了原 `Alignment_Data`，相当于“图像摆正、ROI 二次偏转”，会立刻造成大面积识别失败；**除非产线下游同时存在不支持 `Alignment_Data` 的节点需要共用同一张旋正图，否则一律推荐直接向 `Recognize_Color` 传入原图 + `Alignment_Data`（方案 A）**。

---

## 8. 总结：工程最佳实践建议

1. **适用与禁用边界**：适合有明显色相差别的工件（如线缆线序、汽车保险丝、色标、彩色塑料件/标签）在**光照强度不恒定**环境下的快速分类；**严禁用于黑/白/灰中性色分级或单通道灰度图**（需灰度对比请改用 `Evaluate_Regions` 或灰度特征检查工具）。
2. **训练样本规范**：同一颜色在不同光照、角度或阴影区建议采用**同一训练槽多 ROI** 或新增训练槽同名标注，每块 ROI 内部必须仅包含单一目标颜色，切忌框选边缘高光过曝区或背景色。
3. **调参顺序与性能权衡**：先保证 `Noise_Augmentation_Factor = 0.0` 下训练样本可分；观察展开后的 **`Ratio_of_Classified_Pixels`** 与 **`Score`**，优先调优 `Minimum_Score`（推荐 `0.01~0.20` 之间，切勿设 `0`）后再微调 `Minimum_Ratio_of_Classified_Pixels`（默认 `0.5`）。借助 `Alignment_Data` 跟随 ROI 而无需前置 `Align_Image` 整图重采样，`1024×684` 至 `2448×2048` 全彩图像单帧耗时可稳定控制在 **`7~18 ms`** 级别。
