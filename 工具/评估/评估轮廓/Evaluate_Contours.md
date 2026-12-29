# `Evaluate_Contours`（评估轮廓）逆向分析与技术说明

> **工具源文件**：`Evaluate_Contours.mvtool`（`55,224` B，SHA-256 `ff3fffbb759435d23921aaf26665aa5f3b9cdf666a2f443cf259187b5cb605e9`，`halcon_version="26.05.0.1"`，`13` 个过程，全部 `<xb>` 加密体未解密）  
> **官方示例命中**：**`1 / 37`**（`create_image_with_overlays.mvapp`，置于 **26.10 Tool Group `#5`** 内：`5.6` / `5.7`）｜**所属分类**：评估（Evaluation）  
> **兄弟工具**：[Evaluate_Regions.md](../评估区域/Evaluate_Regions.md)（`11` 过程，区域特征版）

---

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 XML 含 **`13` 个过程**（`6` public + `7` local；比 `Evaluate_Regions` 多出 `_GetGrayFeatures` 与 `_XLD2Region`）与 `13` 个主过程端口（`io=2, oo=2, ic=5, oc=4`，`<docu>` 参数 `13/13` 完整）；`tools_zh_CN.qm` 上下文含 **`40`** 条词条（全文命中 `41` 次），确认真实枚举键为 **`number`**（而非旧版误写的 `quantity`）。
  - 复用阶段 4 REA 归档 `create_image_with_overlays.mvapp`（`ev_dda0bda0...`，`14 nodes / 15 occ`）；无专属子目录与 `serialized_item_*`。
  - **本阶段新增实机抓拍**：在 Creator 临时打开 `calibrate_for_ruler_simple.mvapp` 并插入独立 `Evaluate_Contours`（`02_standalone_default.png`，`228` UIA 节点，耗时 `0.69 ms`），并保留工具组 `#5` 外露包装实景（`01_group_wrapper_extract_pos.png`，`167` 节点）。
  - 26.10.0 `release_notes.html` 明确提及改进了本工具 `Feature Name` 与 `Feature Values` 取值范围说明；同时实证 **`evaluate_contours.html` 与 `.mvtool <docu>` 存在多处未同步瑕疵**（见第 6 节）。
- **`[机制级推断]`**：`_CalcFeatures` 经 `length_xld` / `circularity_xld` / `convexity_xld` / `compactness_xld` / `orientation_xld` / `eccentricity_xld` / `smallest_circle_xld` / `diameter_xld`（全部经 REA `halconcpp.dll` `ev_e6de4b7c...` 核验导出存在）提取几何特征；灰度特征先经 `_XLD2Region`（候选 `gen_region_contour_xld`）转为掩膜区域再由 `_GetGrayFeatures` 统计。
- **`[未知项]`**：`13` 段 `<xb>` 加密体未解密；开放轮廓在 `_XLD2Region` 中采用 `'filled'` 还是 `'margin'` 模式、以及对 `real` 浮点高度图求灰度特征时是否自适应值域未直接观测。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染 XLD 轮廓（红/绿/蓝）、转发 `easyTouch` 事件、支持装入 26.10 Tool Group 容器 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `13` 个过程（含 `UpdateParams`，区别于区域版**不传 `Image`**） |
| **工具层** | `Evaluate_Contours.mvtool` | XLD 特征计算、`_XLD2Region` 光栅化、容差生成与模 `180°` 判定 |
| **底层算子层** | `halconcpp.dll` / `halcon.dll` | XLD 几何形状算子与区域灰度统计算子 |

#### 图 ①：架构图（XLD 评估与 `_XLD2Region` 双通路）

```mermaid
flowchart LR
    UP["上游 Contours (XLD) + Image"] --> MVT["Evaluate_Contours.mvtool (13 过程)"]
    MVT --> GEO["_CalcFeatures (21 种几何/计数特征)"]
    MVT --> X2R["_XLD2Region -> _GetGrayFeatures (5 种灰度特征)"]
    GEO --> HAL["halconcpp.dll (*Xld / GenRegionContourXld / GrayFeatures)"]
    X2R --> HAL
    HAL --> JDG["_JudgeContours (orientation mod 180)"]
    JDG --> OUT["Accepted / Rejected Contours + Feature_Values + 计数"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

**按 `26` 种 XLD 亚像素轮廓特征（几何/拓扑/位置/方向/灰度）的 `[Minimum_Feature_Value, Maximum_Feature_Value]` 区间筛选轮廓集合，支持 `easyTouch` / `easyTouch+` 点击学参，也可作为“借壳取重心/长度”的特征提取器。**

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：独立 `Evaluate_Contours` 默认插入面板（首次实机捕获）

![Evaluate_Contours 独立默认面板实景](./images/02_standalone_default.png)

#### 图 2：`create_image_with_overlays.mvapp` 中 26.10 工具组 `#5`（宿主包裹 `5.6` 与 `5.7`）

![Tool Group 5 Extract Positions 包裹双 Evaluate_Contours 实景](./images/01_group_wrapper_extract_pos.png)

观测要点：
- 图 1 实证独立面板参数为 `图像`、`轮廓`、`特征名称=长度`、`最小特征值=20.0`、`最大特征值=200.0`；左侧 `5` 个 ROI 工具按钮全部灰显禁用；无输入轮廓时 **`所有轮廓均已被选取 = 1`**、`工具状态=[0; 确定]`，耗时 **`0.69 ms`**；
- 图 2 实证 26.10 **`Extract Positions (Group)`** 外露 `Extract X/Y Positions.特征值`（`[633.00005; 636.5; 646.5]` / `[251.50154; 393.0; 787.0]`）供下游叠字使用。

### 2.3 核心约束、`_XLD2Region` 原理与 `26` 种特征分类

#### 图 ②：原理图（Region vs XLD 特征与灰度转换差异）

```mermaid
flowchart LR
    C["输入 XLD 轮廓 (亚像素点列)"] --> F0["无容差 (2): number / index"]
    C --> F1["百分比容差 (12): number_of_points / length / circularity 等"]
    C --> F2["绝对值容差 (12): x/y_center / orientation (mod 180) / 5 灰度"]
    C -. "未闭合求圆度/凸度/紧密度" .-> CLOSE["自动闭合 (严禁自相交)"]
    F2 --> G["灰度特征先走 _XLD2Region 光栅化再统计"]
```

- **容差范围翻倍**：`Feature_Value_Tolerance` 范围 **`[0, 200]`**（默认 **`50`**），是 `Evaluate_Regions`（`[0, 100]` 默认 `20`）的两倍上限。
- **闭合前提**：对未闭合轮廓求 `circularity`/`convexity`/`compactness` 会自动闭合，自相交轮廓结果无意义。

### 2.4 算法流程推演

#### 图 ③：流程图（几何 vs 灰度特征分派与判定）

```mermaid
flowchart TD
    S["触发 Evaluate_Contours"] --> GI["_GetFeatureInfo(Feature_Name)"]
    GI --> ISG{"是否为 5 项灰度特征?"}
    ISG -- "是" --> IMG{"Image 是否连接?"}
    IMG -- "否" --> E1["Tool_State 报错: 未传递图像"]
    IMG -- "是" --> X2R["_XLD2Region -> _GetGrayFeatures"]
    ISG -- "否" --> GEO["_CalcFeatures (XLD 算子族)"]
    X2R --> JDG["_JudgeContours (orientation 模 180)"]
    GEO --> JDG
    JDG --> OUT["Accepted / Rejected / Feature_Values / All_Contours_Accepted"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `13` 个过程签名全集 `[观测事实]`

| # | 过程名 | 访问级别 | 相对 `Evaluate_Regions` 差异 |
| :-: | :--- | :---: | :--- |
| 1 | `Evaluate_Contours` | `public` | 默认 `length` / `20..200` / `Tol=50` |
| 2 | `Evaluate_Contours_Info` | `public` | 元信息查询 |
| 3 | `Evaluate_Contours_Init` | `public` | 默认输出 `20` / `200` |
| 4 | `Evaluate_Contours_UpdateParams` | `public` | **不接收 `Image`** |
| 5 | `Evaluate_Contours_MouseClicked` | `public` | `easyTouch`/`easyTouch+` 确认 |
| 6 | `Evaluate_Contours_MouseMoved` | `public` | 鼠标悬停实时预览 |
| 7 | `Evaluate_Contours_CalcFeatures` | `local` | XLD 几何特征计算 |
| 8 | **`Evaluate_Contours_GetGrayFeatures`** | `local` | **独有**：灰度统计 |
| 9 | **`Evaluate_Contours_XLD2Region`** | `local` | **独有**：`ContoursXLD -> ContourRegions` |
| 10 | `Evaluate_Contours_GenMinMax` | `local` | 容差生成 |
| 11 | `Evaluate_Contours_GetFeatureInfo` | `local` | 特征元信息 |
| 12 | `Evaluate_Contours_JudgeContours` | `local` | 集合筛选 |
| 13 | `Evaluate_Contours_SelectContours` | `local` | 鼠标命中轮廓 |

### 3.2 主过程输入输出端口全矩阵（`<docu>` `13/13` 全对齐） `[观测事实]`

| 方向 | 端口名（QM 中文名） | `sem_type` / `type_list` | 默认值 / XML 范围 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（`图像`） | `image` / `byte` | 背景与灰度特征源 |
| `io` | `Contours`（`轮廓`） | `xld`（`mv=optional`） | 待评估轮廓 |
| `ic` | `ToolHandle`（`ToolHandle`） | `tool_handle` / `integer` | 实例句柄 |
| `ic` | `Feature_Name`（`特征名称`） | `string` / `string` | **`length`**（`26` 枚举，首项 **`number`**） |
| `ic` | `Minimum_Feature_Value`（`最小特征值`） | `number` / `integer\|real` | **`20`** / **`[0, 1000000]`** *(与 `orientation` 负角冲突！)* |
| `ic` | `Maximum_Feature_Value`（`最大特征值`） | `number` / `integer\|real` | **`200`** / **`[0, 1000000]`** |
| `ic` | `Feature_Value_Tolerance`（`特征值容差`） | `number` / `integer` | **`50`** / **`[0, 200]`** |
| `oo` | `Accepted_Contours` / `Rejected_Contours` | `xld`（`mv=optional`） | 已选取/已拒绝轮廓 |
| `oc` | `Feature_Values`（`特征值`） | `number` / `integer\|real`（`mv`） | 特征值元组 |
| `oc` | `All_Contours_Accepted`（**`所有轮廓均已被选取`**） | `condition` / `integer` | `0` 或 `1`（空输入为 `1`） |
| `oc` | `Number_Of_Accepted_Contours` / `Number_Of_Rejected_Contours` | `integer` | 数量统计 |

<details>
<summary>展开 <code>Feature_Name</code> 全部 <code>26</code> 项枚举值（对齐 <code>.mvtool &lt;docu&gt;</code>）</summary>

`number` | `index` | `number_of_points` | `length` | `anisometry` | `circularity` | `convexity` | `compactness` | `x_center` | `y_center` | `width` | `height` | `outer_radius` | `x_start` | `y_start` | `x_end` | `y_end` | `orientation` | `maximum_diameter` | `major_length` | `minor_length` | `minimum_gray_value` | `maximum_gray_value` | `average_gray_value` | `median_gray_value` | `gray_value_deviation`

</details>

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无 `Image` 轻刷新与灰度双通路执行）

```mermaid
sequenceDiagram
    participant C as merlic_creator.exe
    participant T as Evaluate_Contours.mvtool
    participant H as halconcpp.dll

    C->>T: _Info() + _Init(ToolHandle) -> 20 / 200
    opt EasyTouch 悬停与点击
        C->>T: _MouseMoved(Image, Contours, X, Y, Feature_Name, Tol)
        C->>T: _MouseClicked(...) -> Minimum_Out / Maximum_Out
    end
    opt 切换 Feature_Name (不含 Image)
        C->>T: _UpdateParams(Min, Max, Feature_Name)
    end
    loop 每个执行周期
        C->>T: Evaluate_Contours(Image, Contours, ...)
        opt 灰度特征
            T->>H: _XLD2Region (推断 GenRegionContourXld)
        end
        T->>H: 计算 XLD 或区域灰度特征
        H-->>T: Feature_Values
        T-->>C: Accepted / Rejected / All_Contours_Accepted / 计数
    end
```

---

## 4. `26` 种特征 vs `Evaluate_Regions`（`31` 种）要点

- 新增 `number_of_points`（点数量）与 `length`（长度）；移除 `area`、`rectangularity`、`inner_width`/`inner_height`、`inner_radius`、`area_of_holes`、`number_of_holes`。
- 跨组路由语法（Tool Group `#5`）：`1.Image -> 5.6;Image`、`4.Extracted_Contour -> 5.6;Contours`、`5.6;Feature_Values -> 9.Text_Position_X`。

---

## 5. 官方示例拆解 `[观测事实]`

在 `create_image_with_overlays.mvapp`（Tool Group `#5`）中，`5.6 Extract X Positions`（`x_center`, `3.052 ms`）与 `5.7 Extract Y Positions`（`y_center`, `3.251 ms`）将全部 `3` 个条码轮廓判为拒绝（`0/3`），仅借用其 `Feature_Values` 喂给 `#9 Add Code 39 Overlays` 作为叠字锚点坐标！

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子校验（REA `halconcpp.dll` `ev_e6de4b7c...`） `[观测事实]`

| 候选算子 | `operators_en_US.key` | `halconcpp.dll` 导出 | 说明 |
| :--- | :---: | :---: | :--- |
| `length_xld` / `circularity_xld` / `convexity_xld` / `compactness_xld` | `True` | `LengthXld` / `CircularityXld` / `ConvexityXld` / `CompactnessXld` (`True`) | XLD 几何形状 `[机制级推断]` |
| `orientation_xld` / `eccentricity_xld` / `smallest_circle_xld` / `diameter_xld` | `True` | `OrientationXld` / `EccentricityXld` / `SmallestCircleXld` / `DiameterXld` (`True`) | 方向/主轴/直径 `[机制级推断]` |
| `gen_region_contour_xld` | `True` | `GenRegionContourXld` (`True`) | `_XLD2Region` 候选 `[机制级推断]` |
| `select_contours_xld` / `gray_features` | `True` | `SelectContoursXld` / `GrayFeatures` (`True`) | 筛选与灰度统计 `[机制级推断]` |

### 6.2 `manual/en-us`、`manual/zh-cn`、`quick_info/zh-cn`、`.mvtool <docu>` 与 26.10 RN 差异清单

| 核对维度 | 实测发现的不一致 / 瑕疵 |
| :--- | :--- |
| **值域冲突（重大）** | `.mvtool` `<docu>` 将 `Min`/`Max` 的 **`value_min` 设为 `0`**，而 `evaluate_contours.html` 明确写 `orientation` 支持 **`-180 至 180`**！ |
| **26.10 手册未同步** | `evaluate_regions.html` 已改灰度特征范围为“自动确定”，但 **`evaluate_contours.html` 仍硬写 `0 ... 255`** |
| **`quick_info/zh-cn` 笔误** | 正文写 **`请使用easyTouch添加缺失的轮廓`**（漏了 **`+`**，对照 `Evaluate_Regions` 写作 `easyTouch+`） |
| **枚举名纠错** | 真实键为 **`number`**，非旧版所写 `quantity` |
| **QM 文案细微差** | `所有轮廓均已被选取`（比区域版多一个 `均`） |

---

## 7. 排错指南（`Tool_State`）与最佳实践

核验自 `tools\tools_zh_CN.qm` `[观测事实]`：

| 英文源串 | 中文 `Tool_State` 文案 | 排查建议 |
| :--- | :--- | :--- |
| `No image passed (needed for the selected gray feature)` | `未传递任何（所选灰度特征所需的）图像` | 选择 5 项灰度特征时必接 `Image` |
| `Wrong feature name` | `特征名称错误` | 检查动态特征名是否在 `26` 个合法英文键内 |

- **最佳实践**：遇到无 ROI 却需“提取多个检测目标 X/Y 坐标”的场景，可参考官方示例把 `Evaluate_Contours` 当作轻量特征提取节点封装进 Tool Group。
