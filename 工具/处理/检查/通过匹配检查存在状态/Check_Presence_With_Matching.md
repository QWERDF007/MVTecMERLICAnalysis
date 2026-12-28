# `Check_Presence_With_Matching`（通过匹配检查存在状态）逆向分析与修正版技术说明

> **分析目标**：`merlic_creator.exe` 中的「通过匹配检查存在状态」（`Check_Presence_With_Matching`）工具  
> **工具源文件**：`Check_Presence_With_Matching.mvtool`（`41,555` B，`halcon_version="26.05.0.1"`，含 **11** 个过程：8 `public` + 3 `local`；`<xb>` 过程体加密）  
> **官方手册**：`check_presence_with_matching.html`（中文手册 / 快速提示）  
> **官方示例工程**：`check_bent_leads.mvapp`  
> **家族关联与算法总论**：[`匹配族工具关联与算法原理深度解析.md`](../../../匹配族工具关联与算法原理深度解析.md)  
> **交互与训练机制**：[`EasyTouch 交互与渲染机制深度解析`](../../../../通用/EasyTouch交互与渲染机制深度解析.md)（路线 C：无鼠标钩子，含手册文案偏差澄清）

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

1. **直接观测事实**：
   - **架构异构性**：不同于同家族其余 3 个基于 `ToolShares.hdpl`（`MeShares_Matching*`）的 9 过程工具，`Check_Presence_With_Matching.mvtool` 独立实现了 **11** 个过程（8 个 `public` + 3 个 `access="local"` 内部过程：`_ClearModel`、`_InsertObj`、`_RemoveObj`），**独有 `_UpdateParams`（用于 `Calibration_Data` 联动），且不支持 `easyTouch`（无 `_MouseMoved`/`_MouseClicked`，参见 [`EasyTouch 交互与渲染机制深度解析`](../../../../通用/EasyTouch交互与渲染机制深度解析.md)）**。
   - **REA 二进制与本地化取证（`rea@6.10.1`）**：结合 `halcon.dll`（SHA-256 `91678330...`）内 `find_ncc_model` / `find_shape_model` / `max_deformation` 符号及 `tools_zh_CN.qm` 内独有状态串（`A training image for 'object model' already exists.`、`Could not find the specified number of reference positions.`、`Reference positions have been set outside the training mode but they do not contain data of type 'point'.`），实证其内部包含“双训练图状态机”与 `point` ROI 强校验。
   - **`.mvapp` 与 Creator 实机实证**：提取 `check_bent_leads.mvapp` 可知训练同时保存 **`Training_Image_5.hobj`（`Mode='object_model'`）与 `Training_Image_6.hobj`（`Mode='reference_positions'`）**（零个 `serialized_item_*`），`Reference_Positions` 存有 25 个点 ROI，而 `bent_leads_03.png` 实测 `Object_Accepted` 为 `25` 项（含 `0`）但 **`Absolute_Distance` 与 `Relative_Distance` 在 `Failed_Processing='ignore'` 下仅剩 `24` 项**！同时实测了 `Maximum_Distance = 0.65`（`Relative_Distance = 0.42055 / 0.65 = 0.64700`）与 `Maximum_Distance = 25.0`（`0.42055 / 25.0 = 0.01682` 且 `All_Objects_Accepted` 误翻为 `1`）。
2. **算法级推断**：
   - 推断工具在训练期由 `object_model` ROI 构建单个形状/相关性模型并在 `reference_positions` 图上运行高精度搜索以固化 1..100 个点位中心（或直接接收上游 `Reference_Positions` 点 ROI）；在执行期先以 `Alignment_Data` 仿射变换各预期参考点，再在各点周围搜索满足 `Minimum_Score`、`Deformation_Tolerance`、`Maximum_Overlap` 的候选，并与各点作最近邻距离 $d_i$ 比对以划分三态轮廓（`Accepted` / `Rejected` / `Ambiguous`）。
3. **未观测 / 未知项**：
   - `.mvtool` 11 段 `<xb>` 字节码未解密，`Ambiguous_Objects` 在多参考点竞争同一候选或多候选竞争同一参考点时的确切二分图配对规则与角度步长详情属未直接观测细节。

---

## 1. 宿主与 `.mvtool` 独有 11 过程双阶段架构

| 层级 | 组件 | 真实职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` | 调 `_Info` 解析双槽训练布局（`object_model` / `reference_positions` / `not_used`）；参数或 `Calibration_Data` 连线改变时触发 `_UpdateParams`；打开工程时先后传入 `Training_Image_5/6.hobj` 与 `Mode` 调 `_Train_UpdateData` + `_Train` 重建模型并回填 `Reference_Positions_Out`（**无 `serialized_item_*`**）。 |
| **工具逻辑层** | `Check_Presence_With_Matching.mvtool` | **不依赖 `ToolShares` 外部 `MeShares_Matching*`**（拥有独立 3 个 `local` 辅助过程 `_ClearModel`、`_InsertObj`、`_RemoveObj` 用于管护多个训练图像数组与模型句柄）；区分训练阶段容差（`*_Train`）与运行阶段容差（`Maximum_Distance` 等）。 |

#### 图 ①：架构图（独立 11 过程双槽训练与无序列化架构）

```mermaid
flowchart LR
    DISK[".mvapp: Training_Image_5.hobj (模型)\n+ Training_Image_6.hobj (参考位, 无 serialized_item)"] -->|"_Train 实时重建"| MVT["Check_Presence_With_Matching.mvtool (11 过程)"]
    MVT --> LOC["独有 local: _ClearModel / _InsertObj / _RemoveObj"]
    LOC --> HAL["halconcpp.dll (Shape / ZNCC)"]
    HAL --> OUT["Object_Accepted + All_Accepted + 3 类轮廓 + 绝对/相对距离"]
```

---

## 2. 功能定位、实景界面与距离判定数学原理

### 2.1 一句话概括功能
**先通过“对象模型（`Object_Model`）”与“参考位置（`Reference_Positions`）”两步训练（或直接接收上游点 ROI）确定一批零件/引脚的标准外观与理论阵列坐标；再在运行期把参考坐标随 `Alignment_Data` 刚体映射到当前图像，在 `Maximum_Distance` 容差半径内逐一核查每个点位是否存在匹配实例、偏离了多少绝对/相对距离，最终输出逐点布尔判定 `Object_Accepted`、全检总开关 `All_Objects_Accepted` 与三类可视化轮廓（绿/红/黄）。**

### 2.2 MERLIC Creator 真实界面实景对照

#### 图 1：官方手册 UI 结构标注图（`check_presence_with_matching.png`）

![Check_Presence_With_Matching 官方手册界面标注](./images/manual_check_presence_matching_ui.png)

- **界面要点**：
  - 左侧 **② 训练区域**：明显区别于另外三个匹配工具——出现**多张训练图列表（带 `模式` 下拉框：`对象模型`、`参考位置`、`未使用`）**与 `+` 按钮（可把同一张图复制加入并分别设为 `00 对象模型` 与 `01 参考位置`）；
  - 右上方 **① 训练参数区**：默认可见 **`参考位置数量训练`**（`25`）与 **`匹配方法训练`**，底部输出区除常规结果外，右下方还有 **`最高金字塔层数训练已使用`**（默认可见输出 `1` 或 `3`）及展开 `+` 后的 `参考位置输出`。

#### 图 2：`check_bent_leads.mvapp` 处理模式全展开实景（25 引脚弯折检测）

![MERLIC Creator 中通过匹配检查存在状态全展开实景](./images/creator_check_bent_leads_expanded.png)

- **实景要点**：
  - 上游 `#27 通过匹配确定对齐` 框选 D-Sub 接插件外壳对齐、`#28 Evaluate_Expression` 传入 `Maximum_Distance = 3.0`，全部 `+` 参数/输出展开；
  - 对 `bent_leads_03.png` 检测 25 根引脚：上排及下排绝大多数位置显示**绿色 `已选取的对象`**，下排右侧缺损/严重弯折针脚显示**红色 `已拒绝的对象`**，`对象已被选取 = [1; 1; 1; 1...]`、`已选取全部对象 = 0`、`绝对距离 = [0.42055...]`、`相对距离 = [0.14018...]`、耗时 **`25.39 ms`**、`工具状态 = [0; 确定]`。

#### 图 3：训练模式阶段一 — `00 模式 对象模型`（单引脚圆形模板）

![训练模式 00 对象模型单个圆形模板 ROI 实景](./images/creator_check_leads_training_model.png)

- **训练要点**：点击 `00` 槽位（`模式 = 对象模型`），图像仅在**单个标准针脚**上绘制了 1 个小蓝色圆形 `Training_ROI`（`radius ≈ 18.21 px`），代表所有 25 根针脚共享的局部模板；系统会同时预览图像中匹配到的候选点位（紫色十字）。

#### 图 4：训练模式阶段二 — `01 模式 参考位置`（25 个期望阵点生成）

![训练模式 01 参考位置 25 个绿色预期引脚基准点实景](./images/creator_check_leads_training_refpos.png)

- **训练要点**：点击 `01` 槽位（`模式 = 参考位置`，`副本属于 00`），本工具根据 `参考位置数量训练 = 25` 与 `最低分值训练 = 0.75`、`方向容差训练 = 5.0°` 自动锁定全部 **25** 个绿色圆形基准位置并内部存为 `point` ROI 元组（`已选取全部对象 = 1`、`处理时间 = 0.0 ms`）。注意：若训练图上存在背景干扰物导致某处错抓，可在该槽位内按 `Ctrl` 绘出 ROI 限定候选检索区域，或直接连接外部点 ROI 至顶部 `参考位置`。

---

### 2.3 核心数学原理：为何引脚检验选用 ZNCC（`correlation-based`）+ 距离容差？

#### 图 ②：原理图（参考点位、距离容差圆与三色结果判定）

```mermaid
flowchart LR
    REF["Reference_Positions\n(随 Alignment_Data 刚体映射)"] --> RAD["以参考点为圆心, 半径 = Maximum_Distance\n(默认 5, 范围 0..100; 建议 < 间距/2)"]
    RAD --> HIT{"匹配实例距离 d"}
    HIT -- "d <= Maximum_Distance (无冲突)" --> G["Accepted (绿) | Relative = d / MaxDist"]
    HIT -- "d > Maximum_Distance 或缺失" --> R["Rejected (红) | 缺失按 Failed_Processing 占位"]
    HIT -- "多候选/邻近重叠竞争" --> Y["Ambiguous (黄橙警示)"]
```

1. **为什么 `check_bent_leads.mvapp` 上游用 `shape-based` 对齐、本工具却选 `correlation-based`（ZNCC）？**
   - 接插件金属外壳线条长且几何清晰，适合 `shape-based` 抗局部引脚变形实现粗对齐；
   - 而单根镀金插针直径仅十余像素，反光与阴影交织极易在边缘提取时断裂成短碎线段，此时 **`correlation-based`（零均值归一化互相关 ZNCC）** 直接对模板圆域内全体像素灰度做均值/标准差归一化匹配，可稳健锚定插针亮度中心，避免单点高光漏检。
   - **重要边界**：当选择 `correlation-based` 时，右侧训练区的对比度/边缘参数以及运行期的 **`Deformation_Tolerance` 均被忽略**。
2. **对齐映射、欧氏距离核查与 `Relative_Distance` 公式（已由实测小数验证）**：
   - 将每个参考位置 $(r_i^{\text{ref}}, c_i^{\text{ref}})$（$i=1..N$）乘以 `Alignment_Data` 得预期点 $\mathbf{p}_i^{\text{exp}}$；在邻域内找到对应实例中心 $\mathbf{p}_i^{\text{act}}$ 后，计算二维欧氏偏离：
     $$d_i = \text{Absolute\_Distance}[i] = \|\mathbf{p}_i^{\text{act}} - \mathbf{p}_i^{\text{exp}}\|_2$$
     （接入 `Calibration_Data` 后，两点先投影到世界物理平面再算物理距离。）
   - 相对距离严格定义为**绝对距离与 `Maximum_Distance` 的比值**：
     $$\text{Relative\_Distance}[i] = \frac{\text{Absolute\_Distance}[i]}{\text{Maximum\_Distance}}$$
     **实测数值完全吻合**：对同一帧第 0 号引脚（`Absolute_Distance = 0.42055 px`），当 `Maximum_Distance` 分别设为 `3.0`、`0.65`、`25.0` 时，`Relative_Distance` 依次精确等于 `0.14018`（$0.42055/3$）、`0.64700`（$0.42055/0.65$）、`0.01682`（$0.42055/25$）！
3. **三类几何输出（`Accepted` / `Rejected` / `Ambiguous`）与 `Failed_Processing` 陷阱**：
   - 若参考点周围仅匹配到 1 个候选且 $d_i \le \text{Maximum\_Distance}$：归入 `Accepted_Objects`（绿），`Object_Accepted[i] = 1`；
   - 若找到的候选偏离 $> \text{Maximum\_Distance}$ 或周围找不到达标对象：归入 `Rejected_Objects`（红），`Object_Accepted[i] = 0`；
   - 若参考点 `Maximum_Distance` 邻域内落入**多个合格匹配实例**（例如 `图 6` 邻距过宽吞并相邻引脚）：输出黄/橙色 **`Ambiguous_Objects`**；
   - **`Failed_Processing` 关键陷阱**：当某点**在搜寻范围内找不到任何匹配实例**时：
     - 设为 **`ignore`**（默认）：`Object_Accepted` 仍输出 `25` 项（含 `0`），但 **`Absolute_Distance` 与 `Relative_Distance` 会直接跳过缺失点不写元素**（如 `check_bent_leads.mvapp` XML 实测为 **`len = 24` vs `25` 错位**）！
     - 设为 **`-1`** 或 **`*`**（或自定义数值/字符串）：对应缺失点写入该占位值，确保数组长度与 `Object_Accepted` 严格保持一致（注：若点位是被找到但因距离超限 `d_i > Maximum_Distance` 才被拒收，则仍返回实际算得的数值距离）。

---

## 3. `.mvtool` 全部 11 个过程签名全集

提取自 `Check_Presence_With_Matching.mvtool`（`8` 个 `public` + `3` 个 `local` 过程，无 `easyTouch` 过程，详见 [`EasyTouch 交互与渲染机制深度解析`](../../../../通用/EasyTouch交互与渲染机制深度解析.md)）：

| # | 过程名 | 作用域 | 精确参数签名（`io` / `ic` → `oo` / `oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Check_Presence_With_Matching` | `public` | `io:(Image) ic:(ToolHandle, Reference_Positions, Calibration_Data, Alignment_Data, Maximum_Distance, Minimum_Score, Failed_Processing, Deformation_Tolerance, Maximum_Overlap)` → `oo:(Accepted_Objects, Rejected_Objects, Ambiguous_Objects) oc:(Object_Accepted, All_Objects_Accepted, Absolute_Distance, Relative_Distance)` | 主执行：映射参考点并逐点位匹配检验，按距离与歧义性输出三色 XLD、布尔序列与距离数组。 |
| 2 | `Check_Presence_With_Matching_ClearModel` | `local` | `ic:(ToolHandle)` → `∅` | 内部释放旧模型句柄。 |
| 3 | `Check_Presence_With_Matching_Finalize` | `public` | `ic:(ToolHandle)` → `∅` | 工具销毁/关闭工程时清理资源。 |
| 4 | `Check_Presence_With_Matching_Info` | `public` | `∅` → `oc:(Version, Configuration, Training)` | 向宿主声明双训练图模式与控件隐藏结构。 |
| 5 | `Check_Presence_With_Matching_Init` | `public` | `ic:(ToolHandle)` → `∅` | 初始化运行期状态字典与多槽位存储数组。 |
| 6 | `Check_Presence_With_Matching_InsertObj` | `local` | `io:(ObjArray, ObjInsert) ic:(InsertIdx)` → `oo:(ObjArrayOut)` | 在训练图像/ROI 数组中按索引插入对象。 |
| 7 | `Check_Presence_With_Matching_RemoveObj` | `local` | `io:(ObjArray) ic:(DataIndex)` → `oo:(ObjArrayOut)` | 从内部训练图像/ROI 数组中移除指定槽位对象。 |
| 8 | `Check_Presence_With_Matching_Train` | `public` | `ic:(ToolHandle, Number_Of_Reference_Positions_Train, Matching_Method_Train, Minimum_Score_Train, Orientation_Tolerance_Train, Highest_Pyramid_Level_Train, Maximum_Overlap_Train, Model_Edge_Contrast_Train, Search_Edge_Contrast_Train, Deformation_Tolerance_Train, Polarity_Metric_Train)` → `oc:(Highest_Pyramid_Level_Train_Used, Reference_Positions_Out)` | 双阶段训练核心：建模板并在参考图上提取 `Number_Of_Reference_Positions_Train` 个点 ROI 写入 `Reference_Positions_Out`。 |
| 9 | `Check_Presence_With_Matching_Train_RemoveData` | `public` | `ic:(ToolHandle, DataIndex)` → `∅` | 移除某训练槽图像并调用 `_RemoveObj`。 |
| 10 | `Check_Presence_With_Matching_Train_UpdateData` | `public` | `io:(Training_Image) ic:(ToolHandle, Training_ROI, DataIndex, Mode)` → `∅` | 更新训练槽位图像、`Training_ROI` 与模式（`'object_model'` / `'reference_positions'` / `'not_used'`）。 |
| 11 | `Check_Presence_With_Matching_UpdateParams` | `public` | `ic:(ToolHandle, UpdatedParameterName, Calibration_Data)` → `oc:(Calibration_Data_Out)` | 参数与标定连线变更回调，同步 `Maximum_Distance` 的标定状态。 |

---

## 4. 全量端口、双期独立参数与隐藏属性矩阵

### 4.1 运行期搜索与结果端口

| 分区与可见性 | 端口名（中/英） | 类型 / 默认值与范围 | 行为重点说明 |
| :--- | :--- | :--- | :--- |
| **左上基础可见** | `Image` / `Minimum_Score` / `Maximum_Distance` | `image(byte)` / `real [0.1,1.0]` (`0.5`) / `extent [0,100]` (`5`) | 彩色图只取第 1 通道（除非 `ignore_color_polarity`）；`Maximum_Distance` 在接入 `Calibration_Data` 时使用标定物理单位。 |
| **左上基础/`+`** | `Alignment_Data`（对齐数据） | `hom_mat2d` (`[1,0,0,0,1,0]`) | 刚体映射全部参考点坐标；`check_bent_leads` 中连线即默认可见。 |
| **左上 `+` 展开** | `Reference_Positions`（参考位置） | `roi` (`point[]`) | 外部连入**点 ROI** 时优先级高于训练槽 `01 参考位置`（若非 `point` 类型报错误）。 |
| **左上 `+` 展开** | `Calibration_Data`（标定数据） | `calib_data` | 影响 `Maximum_Distance` 校验与 `Absolute_Distance` 返回单位。 |
| **左上 `+` 展开** | `Failed_Processing`（处理失败） | `string` (`ignore` / `-1` / `*`，默认 `ignore`) | **注意官方文档第 742 行错写为 `Failed_Measurement`，真实端口名为 `Failed_Processing`**。 |
| **左上 `+` 展开** | `Deformation_Tolerance` / `Maximum_Overlap` | `int [0,10]` (`1`) / `number [0,100]` (`30%`) | 默认重叠限制 `30%`（比计数/定位的 `50%` 更严格）；变形容差仅 `shape-based` 有效。 |
| **底部基础输出** | `Object_Accepted` / `All_Objects_Accepted` | `condition[]` / `condition` | 逐点布尔元组（0/1）及全通过总布尔标志（全部为 1 才返回 1）。 |
| **底部基础输出** | `Absolute_Distance` / `Relative_Distance` / `Tool_State` | `any[]` / `any[]` / `tool_state` | 欧氏绝对偏离、归一化比值 `d/MaxDist` 与状态码。 |
| **底部 `+` 输出** | `Accepted_Objects` / `Rejected_Objects` / `Ambiguous_Objects` / `Processing_Time` | `xld` / `xld` / `xld` / `double` | 三态轮廓各自独立导出，可接入前端或颜色叠加，默认隐藏。 |
| **宿主触发** | `Default_Trigger` / `Trigger_` | 宿主 `TriggerParameter` | 输出必有 / 输入可选 | `Default_Trigger` 触发串行下游；展开右上角 `+` 可引出可选条件输入 `Trigger_`。 |

### 4.2 训练期独立参数（带 `_Train` 后缀与运行期严格解耦）

| 分区与可见性 | 训练参数 / 输出名 | `.mvtool` 默认值与范围 | 核心作用 |
| :--- | :--- | :--- | :--- |
| **右上基础可见** | `Number_Of_Reference_Positions_Train` | `integer [1, 100]`（默认 `1`） | 设定“参考位置”模式期望提取的目标个数；不足时报错 `Could not find the specified number of reference positions.`。 |
| **右上基础可见** | `Matching_Method_Train` | `string`（默认 `shape-based`） | `shape-based` 或 `correlation-based`。 |
| **右上 `+` 折叠** | `Minimum_Score_Train` / `Orientation_Tolerance_Train` / `Maximum_Overlap_Train` / `Highest_Pyramid_Level_Train` | `0.5` / `5°` / `30%` / `auto` | 专门控制**训练 Stage 2 搜索基准点**时的阈值（默认方向容差仅 `5°`，互不影响运行期的 `Minimum_Score` 等参数）。 |
| **右上 `+` 折叠** | `Model_Edge_Contrast_Train` / `Search_Edge_Contrast_Train` / `Deformation_Tolerance_Train` / `Polarity_Metric_Train` | `10` / `5` / `1` / `use_polarity` | 仅在 `shape-based` 生效；注意本工具用 `Deformation_Tolerance_Train` 替代了 `Minimum_Edge_Length_Train`。 |
| **右下训练输出** | `Highest_Pyramid_Level_Train_Used` / `Reference_Positions_Out`（`+`） | `integer` / `point roi[]` | 返回训练实际用到的顶层金字塔层数，及生成出的点 ROI 元组。 |

---

## 5. 全生命周期流程图与时序图

### 5.1 内部执行流程图 (`flowchart TD`)

```mermaid
%%{init: {'themeVariables': {'fontSize': '15px'}, 'flowchart': {'nodeSpacing': 22, 'rankSpacing': 28}}}%%
flowchart TD
    INIT["1. _Info() + _Init() + _UpdateParams()<br/>初始化多槽位训练存储与标定参数同步"]
    TR1["2. 槽位 00: Mode='object_model'<br/>绘制单个目标模板 ROI -> 构建 Shape/NCC 模型"]
    TR2["3. 槽位 01: Mode='reference_positions'<br/>用 *_Train 参数检出 N 个预期参考点 (或直接接入外部 Reference_Positions)"]
    EXEC["4. 主执行 Check_Presence_With_Matching<br/>Alignment_Data 变换参考点 -> 邻域内查找候选实例"]
    DIST{"核查候选与距离 d_i"}
    ACC["唯一且 d_i <= MaxDist<br/>-> Accepted_Objects, Object_Accepted=1"]
    REJ["缺失或 d_i > MaxDist<br/>-> Rejected_Objects, Object_Accepted=0<br/>缺失按 Failed_Processing 决定忽略或填 -1/*"]
    AMB["同一邻域出现多候选<br/>-> Ambiguous_Objects"]

    INIT --> TR1 --> TR2 --> EXEC --> DIST
    DIST --> ACC
    DIST --> REJ
    DIST --> AMB
```

### 5.2 全生命周期调用时序图 (`sequenceDiagram`)

```mermaid
%%{init: {'themeVariables': {'fontSize': '15px'}}}%%
sequenceDiagram
    autonumber
    actor User as 开发者 / 产线触发
    participant Creator as merlic_creator.exe
    participant Tool as Check_Presence_With_Matching.mvtool
    participant Down as 下游表达式 / Frontend

    Note over Creator,Tool: 阶段 A：加载与双模式内存重构（无 _Save/_Load）
    Creator->>Tool: _Info() / _Init(ToolHandle)
    Creator->>Tool: _UpdateParams(ToolHandle, 'Calibration_Data', Calibration_Data)
    Creator->>Tool: _Train_UpdateData(Training_Image_5, ROI, DataIndex=0, Mode='object_model')
    Creator->>Tool: _Train_UpdateData(Training_Image_6, ROI, DataIndex=1, Mode='reference_positions')
    Creator->>Tool: _Train(Number_Of_Reference_Positions_Train, *_Train 参数...)
    Tool-->>Creator: Highest_Pyramid_Level_Train_Used, Reference_Positions_Out

    Note over User,Down: 阶段 B：每帧 F6 / F5 逐点位核检
    loop 每个运行周期
        Creator->>Tool: Check_Presence_With_Matching(Image, Reference_Positions, Calibration_Data, Alignment_Data, Maximum_Distance, Minimum_Score, Failed_Processing...)
        Tool-->>Creator: Accepted/Rejected/Ambiguous_Objects, Object_Accepted[], All_Objects_Accepted, Absolute/Relative_Distance[], Tool_State, Processing_Time
        Creator->>Down: 下发布尔序列/三色轮廓并触发 Default_Trigger
    end
    Creator->>Tool: _Finalize(ToolHandle) -> _ClearModel
```

---

## 6. 示例配置总结与对照原参考文档勘误

- **示例工程实测（`check_bent_leads.mvapp`）**：由 `#27 Determine_Alignment_With_Matching`（`shape-based` 对齐外壳，`40.252 ms`）与 `#28 Evaluate_Expression`（`Create Maximum Distance Parameter`，限幅 `[0, 10]` px 为前端滑块桥接 `Maximum_Distance = 3.0`）共同驱动 `#29 Check_Presence_With_Matching`（`correlation-based`，`72.680 ms`）。
  - **XML 实测 `ignore` 下标错位实证（第 16 号引脚 `Pin #16`）**：在 `bent_leads_03.png` 保存快照中，第 16 号参考点 `Reference_Positions[15]` 位于 `(Row=433.70, Col=648.52)`，对应 `Object_Accepted[15] = 0`（拒识）；因 `Failed_Processing = 'ignore'` 直接跳过了该未匹配点，导致 **`Absolute_Distance` 与 `Relative_Distance` 仅返回 24 个元素**，其中 **`Absolute_Distance[15] = 0.47389856 px`** 实际对应的是第 17 号引脚（若需严格一一对应，须改用 `-1` 或 `'*'`）。
- **对历史参考表述与官方手册偏差的关键勘误**：
  1. 澄清原文档第 6 节第 208 行套话虚构的 `_Save`/`_Load` 与 `serialized_item_*`——实际持久化双训练图 `Training_Image_5.hobj` + `Training_Image_6.hobj` 加载重建；
  2. 纠正原文档“默认/折叠端口混淆”与手册 `Failed_Measurement` 拼写错位，精确区分**距离超标被拒（仍有数值距离）**与**目标彻底缺失（受 `Failed_Processing` 控制省略或占位）**；
  3. 修正原文档第 6 节第 212–213 行重复复制文字与失效配图路径，补充实机双槽位训练视图、全生命周期时序图及 `Maximum_Distance` 极限调参实证。

---

## 7. 实机调参边界实验（`merlic_creator.exe` 实测）

#### 图 5：收窄 `Maximum_Distance = 0.65 px` + `Failed_Processing = '*'` 触发大面积距离拒识

![Maximum_Distance 设为 0.65 后大批偏移超过 0.65 像素的引脚变为红圈拒识](./images/creator_check_leads_failed_proc_star.png)

#### 图 6：过度放宽 `Maximum_Distance = 25.0 px` 吞并邻近引脚造成漏检假阳性（`All_Objects_Accepted` 误翻 `1`）

![Maximum_Distance 放宽至 25 像素后邻近引脚被误吸入容差半径导致全通过假阳性且出现模糊黄圈](./images/creator_check_leads_ambiguous_dist_25.png)

| 实验场景（`check_bent_leads` / `bent_leads_03.png`） | 改动参数 | 实测输出结果与状态 | 工程警示结论 |
| :--- | :--- | :--- | :--- |
| **基准正常配置**（图 2） | `Maximum_Distance = 3.0`, `Failed_Processing = 'ignore'` | `Object_Accepted` 仅 1 处为 `0`，`All_Objects_Accepted = 0`，`Absolute_Distance[0] = 0.42055`, **`Relative_Distance[0] = 0.14018`**, `25.39 ms` | 正常检出弯折/缺失引脚；但因 `Failed_Processing = 'ignore'` 导致距离元组只有 24 项，与 `Object_Accepted` 下标错位。 |
| **收窄容差**（图 5） | `Maximum_Distance = 0.65`, `Failed_Processing = '*'` | 大量微小偏移引脚（`> 0.65 px`）翻红入 `Rejected_Objects`，`Object_Accepted = [1; 0; 1; 0...]`, **`Relative_Distance[0] = 0.64700`**（严格等于 `0.42055/0.65`） | 精准验证 `Relative_Distance = Absolute / Maximum_Distance` 公式；只要实例被匹配到但超距，仍输出真实欧氏距离，仅彻底找不到时才输出 `*`。 |
| **过度放宽容差**（图 6） | `Maximum_Distance = 25.0`（接插件引脚间距约 `~20 px`） | **`All_Objects_Accepted` 由 `0` 误翻为 `1`**，`Relative_Distance[0] = 0.01682`，画布同时出现黄橙色 **`Ambiguous_Objects`（模糊对象）** 重叠警示 | **关键避坑**：`Maximum_Distance` 绝对不可超过相邻特征间距的一半（此例应 $< 10$ px），否则空位会把隔壁正常引脚吸纳进来造成假合格。 |

---

## 8. 阶段 `A2` 审核校验与双语手册 / `quick_info` / QM / 26.10 RN 对账 `[观测事实]`

| 核对维度 | 实测结论 |
| :--- | :--- |
| **`.mvtool` 真值校验** | `41,555` B，SHA-256 `ae5ea7c59b169268199fa1a899799199dca6d0666e4a8431329b6aaf107e0923`，`halcon_version="26.05.0.1"`，`11` 过程 / `17` 主端口（`<docu>` `17/17` 完整）；`Maximum_Overlap` 默认 **`30%`**（低于 `Locate`/`Count` 的 `50%`），`Orientation_Tolerance_Train` 默认 `5°`（`[0, 180]`） |
| **REA 补采（唯一官方示例）** | 新增 `check_bent_leads.mvapp`（`ev_4b282ba4...`，`9` 唯一节点 / `10` 条目，`0` 冲突），确认 `Check_Presence_With_Matching_3/` 仅含 `Training_Image_5.hobj` 与 `Training_Image_6.hobj`（各 `1,316,968` B，**无 `serialized_item_*`**） |
| **中文手册单位笔误** | `check_presence_with_matching.html` 误写 *“如果标定数据可用……以介于 0 和 100 **像素**范围内的标定距离”*（应为“**标定单位**”） |
| **`tools_zh_CN.qm`（`44` 词条）** | 存在共性半英机翻 **`Polarity_Metric_Train => 极性 Metric 培训`**；`All_Objects_Accepted => 已选取全部对象`、`Object_Accepted => 对象已被选取` |
| **`quick_info` / 26.10 RN** | `quick_info` 明确提示重设 `Object_Model` + 对齐数据时须删旧 `Reference_Positions` 训练图；26.10 `release_notes.html` 无直接提及 |
