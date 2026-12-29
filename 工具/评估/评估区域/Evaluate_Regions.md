# `Evaluate_Regions`（评估区域）逆向分析与技术说明

> **工具源文件**：`Evaluate_Regions.mvtool`（`49,314` B，SHA-256 `cc2cd83dbeec88df3f74a6ae135617ec19bf2c9e4dfd95e3dc60342c6656207c`，`halcon_version="26.05.0.1"`，`11` 个过程，全部 `<xb>` 加密体未解密）  
> **官方示例命中**：**`5 / 37`**（`check_correct_filling_in_3d_height_images.mvapp`、`classify_and_inspect_wood.mvapp`、`count_defect_clusters.mvapp`、`segment_pill_defects.mvapp`、`segment_pills_by_shape.mvapp`）｜**所属分类**：评估（Evaluation）  
> **兄弟工具**：[Evaluate_Contours.md](../评估轮廓/Evaluate_Contours.md)（`13` 过程，XLD 轮廓版）

---

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 XML 含 `11` 个过程（`6` public + `5` local；支持 `easyTouch`/`easyTouch+`）与 `13` 个主过程端口（`io=2, oo=2, ic=5, oc=4`，`<docu>` 参数 `13/13` 完整）；`tools_zh_CN.qm` 上下文含 **`45`** 条词条（全文命中 `47` 次）。
  - **关键纠错**：此前旧版文档写作特征键 `quantity`，**经 `.mvtool` `<docu>` `value_list` 与 `tools_zh_CN.qm` 双重核验，真实枚举键名为 `number`**（显示“数量”）！
  - 复用阶段 4 REA 归档：`count_defect_clusters.mvapp`（`ev_c23df612...`）、`check_correct_filling_in_3d_height_images.mvapp`（`ev_477b9d36...`）、`segment_pill_defects.mvapp`（`ev_b4d98d4de...`）；本工具无专属子目录。
  - 实机核验 2 份示例：`count_defect_clusters` `#81`（`area`, `0.62 ms`）与 `check_correct_filling_in_3d_height_images` `#38`（**`real` 浮点 3D 高度图** `median_gray_value`, `0.47 ms`）。
  - 26.10.0 `release_notes.html` 明确说明已改进本工具 `Feature Name` 与 `Feature Values` 取值范围手册说明。
- **`[机制级推断]`**：`_CalcFeatures` 经 `region_features` / `area_center` / `intensity` / `gray_features`（全部经 REA `halconcpp.dll` `ev_e6de4b7c...` 核验导出存在）提取 `31` 种特征；`_JudgeRegions` 执行范围过滤与 `orientation` 模 `180°` 等价判定。
- **`[未知项]`**：`11` 段 `<xb>` 加密体未解密；`_GenMinMax` 对百分比/绝对值容差是否截断至物理边界（如圆度 `>1`、灰度 `>255`），以及 `classify_and_inspect_wood.mvapp`（`101.2 MB`）内具体配置参数未在本批核验。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 区域红/绿/蓝渲染、管理 `easyTouch`/`easyTouch+` 鼠标事件、置灰手动模式下的容差滑块 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `11` 个过程（含悬停预览 `_MouseMoved` 与确认 `_MouseClicked`） |
| **工具层** | `Evaluate_Regions.mvtool` | 特征元信息查询、容差区间反算、区域分类输出与统计 |
| **底层算子层** | `halconcpp.dll` / `halcon.dll` | 区域几何/形态/灰度特征提取与集合筛选 |

#### 图 ①：架构图（特征评估与 EasyTouch 交互分层）

```mermaid
flowchart LR
    UP["上游 Regions + Image (灰度/彩图/real 3D)"] --> HOST["merlic_creator.exe (绿/红/蓝渲染 + EasyTouch)"]
    HOST --> HDEV["hdevenginecpp.dll"]
    HDEV --> MVT["Evaluate_Regions.mvtool (11 过程)"]
    MVT --> SUB["local: _GetFeatureInfo / _CalcFeatures / _GenMinMax / _JudgeRegions / _SelectRegion"]
    SUB --> HAL["halconcpp.dll (RegionFeatures / Intensity / GrayFeatures)"]
    HAL --> OUT["Accepted / Rejected Regions + Feature_Values + 计数"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

**按 `31` 种几何、拓扑、位置、方向或灰度特征的 `[Minimum_Feature_Value, Maximum_Feature_Value]` 区间筛选输入区域集，输出已选取/已拒绝区域与特征值列表，并支持 `easyTouch` / `easyTouch+` 点击学参。**

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`count_defect_clusters.mvapp` Tool `#81` 面积评估实景

![Evaluate_Regions 面积特征筛选与绿色选取区域实景](./images/01_defect_area_ok.png)

#### 图 2：`check_correct_filling_in_3d_height_images.mvapp` Tool `#38`（`real` 浮点 3D 高度图实测）

![Evaluate_Regions 直连浮点高度图计算灰度值中值实景](./images/02_3d_height_median_gray.png)

对比两张实机图可直观核验：
- 图 1：`特征名称=面积`、`[1368.2107..50182.14]`、输出 `特征值=[21892.0; 27870.0]`、`所有区域已被选取=1`、`已选取区域的数量=2`、`0.62 ms`；
- 图 2：直接把 **`real` 浮点 3D 高度图**（`Leveled_Image`）连入 `图像`，选 `灰度值中值`、`[0.063..0.074]`，实测中间饼干绿框合格、左右两块红框拒绝（`[0.077342398...`、`所有=0`、`0.47 ms`），实证**运行时不受 `<docu>` 仅写 `byte` 的限制**！

### 2.3 核心约束、3 大容差模式与 `orientation` 模 `180°` 原理

#### 图 ②：原理图（`31` 种特征容差模式与方向模 `180°` 等价）

```mermaid
flowchart LR
    F["31 种 Feature_Name"] --> M0["无容差 (2 项):\nnumber / index"]
    F --> M1["百分比容差 (17 项):\narea / width / height / circularity 等"]
    F --> M2["绝对值容差 (12 项):\nx_center / orientation / 5 灰度 / 孔数等"]
    M2 --> ORI["orientation 特殊语义:\n输出 [-90..90 deg]\n判定按 mod 180 deg 等价"]
```

- **彩图规则**：灰度特征仅提取第 1 通道（红通道）。
- **`Feature_Value_Tolerance`**：范围 `0..100`（默认 `20`），**仅在 `easyTouch` 学参时生效**，手动改 `Min`/`Max` 时不起作用。
- **`index` 特殊语义**：`All_Regions_Accepted` 指示**所请求索引区间是否全部存在**，而非“是否无拒绝区域”。

### 2.4 算法流程推演

#### 图 ③：流程图（特征提取与判定分流）

```mermaid
flowchart TD
    S["触发 Evaluate_Regions"] --> GINFO["_GetFeatureInfo(Feature_Name)"]
    GINFO --> GRAY{"是否灰度特征且 Image 为空?"}
    GRAY -- "是" --> ERR["Tool_State 报错: 未传递任何(所选灰度特征所需的)图像"]
    GRAY -- "否" --> CALC["_CalcFeatures 计算 Feature_Values"]
    CALC --> JUDGE["_JudgeRegions 按 [Min, Max] (orientation 模 180) 判定"]
    JUDGE --> IDX{"Feature_Name == 'index'?"}
    IDX -- "是" --> ALL1["All_Regions_Accepted = 所请求索引全存在"]
    IDX -- "否" --> ALL2["All_Regions_Accepted = (Rejected == 0)"]
    ALL1 --> OUT["输出 Accepted / Rejected / Feature_Values / 计数"]
    ALL2 --> OUT
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `11` 个过程签名全集 `[观测事实]`

| # | 过程名 | 访问级别 | 核心作用 |
| :-: | :--- | :---: | :--- |
| 1 | `Evaluate_Regions` | `public` | 主执行（`io:Image,Regions` `oo:Accepted_Regions,Rejected_Regions`） |
| 2 | `Evaluate_Regions_Info` | `public` | 元信息查询 |
| 3 | `Evaluate_Regions_Init` | `public` | 输出默认 `Minimum=150` / `Maximum=100000` |
| 4 | `Evaluate_Regions_UpdateParams` | `public` | 切换 `Feature_Name` / 校验范围（**接收 `Image`**，区别于 `Evaluate_Contours`） |
| 5 | `Evaluate_Regions_MouseClicked` | `public` | `easyTouch`/`easyTouch+` 确认选区并反算 `[Min, Max]` |
| 6 | `Evaluate_Regions_MouseMoved` | `public` | 鼠标悬停实时蓝/绿/红预览 |
| 7 | `Evaluate_Regions_CalcFeatures` | `local` | 计算区域几何/灰度特征 |
| 8 | `Evaluate_Regions_GenMinMax` | `local` | 按容差模式生成区间 |
| 9 | `Evaluate_Regions_GetFeatureInfo` | `local` | 查询内部名、有效值域与容差模式 |
| 10 | `Evaluate_Regions_JudgeRegions` | `local` | 按区间与模 `180°` 分割接受/拒绝集 |
| 11 | `Evaluate_Regions_SelectRegion` | `local` | 鼠标坐标命中选区 |

### 3.2 主过程输入输出端口全矩阵（`<docu>` `13/13` 全对齐） `[观测事实]`

| 方向 | 端口名（QM 中文名） | `sem_type` / `type_list` | 默认值 / XML 范围 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（`图像`） | `image` / `byte` | 实际支持 `real` 等非 `byte` 高度图 |
| `io` | `Regions`（`区域`） | `region`（`mv`） | 必需输入 |
| `ic` | `ToolHandle`（`ToolHandle`） | `tool_handle` / `integer` | 实例句柄 |
| `ic` | `Feature_Name`（`特征名称`） | `string` / `string` | **`area`**（`31` 枚举，首项 **`number`**） |
| `ic` | `Minimum_Feature_Value`（`最小特征值`） | `number` / `integer\|real` | **`150`** / **`[-180, 1000000]`** |
| `ic` | `Maximum_Feature_Value`（`最大特征值`） | `number` / `integer\|real` | **`100000`** / **`[-180, 1000000]`** |
| `ic` | `Feature_Value_Tolerance`（`特征值容差`） | `number` / `integer` | **`20`** / **`[0, 100]`** |
| `oo` | `Accepted_Regions` / `Rejected_Regions`（`已选取的区域`/`已拒绝的区域`） | `region`（`mv`） | — |
| `oc` | `Feature_Values`（`特征值`） | `real`（`mv`） | 全输入区域的特征值元组 |
| `oc` | `All_Regions_Accepted`（`所有区域已被选取`） | `condition` / `integer` | `0` 或 `1` |
| `oc` | `Number_Of_Accepted_Regions` / `Number_Of_Rejected_Regions` | `integer` | 数量统计 |

<details>
<summary>展开 <code>Feature_Name</code> 全部 <code>31</code> 项枚举值（对齐 <code>.mvtool &lt;docu&gt;</code>）</summary>

`number` | `index` | `area` | `anisometry` | `circularity` | `convexity` | `compactness` | `rectangularity` | `x_center` | `y_center` | `width` | `height` | `inner_width` | `inner_height` | `inner_radius` | `outer_radius` | `x_start` | `y_start` | `x_end` | `y_end` | `orientation` | `area_of_holes` | `number_of_holes` | `maximum_diameter` | `major_length` | `minor_length` | `minimum_gray_value` | `maximum_gray_value` | `average_gray_value` | `median_gray_value` | `gray_value_deviation`

</details>

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（EasyTouch 悬停学参与常规执行）

```mermaid
sequenceDiagram
    participant C as merlic_creator.exe
    participant T as Evaluate_Regions.mvtool
    participant H as halconcpp.dll

    C->>T: _Info() + _Init(ToolHandle) -> 150 / 100000
    opt EasyTouch 悬停与点击 (Ctrl 可多选)
        C->>T: _MouseMoved(Image, Regions, X, Y, Feature_Name, Tol)
        T-->>C: Accepted/Rejected Prediction (蓝/绿/红预览)
        C->>T: _MouseClicked(...)
        T-->>C: Minimum_Out / Maximum_Out (经 _GenMinMax)
    end
    opt 切换 Feature_Name
        C->>T: _UpdateParams(Image, Min, Max, Feature_Name)
    end
    loop 每个执行周期
        C->>T: Evaluate_Regions(Image, Regions, ...)
        T->>H: 计算特征 (RegionFeatures / Intensity / GrayFeatures)
        H-->>T: Feature_Values
        T-->>C: Accepted / Rejected / All_Accepted / 计数
    end
```

---

## 4. `31` 种特征与兄弟工具 `Evaluate_Contours`（`26` 种）差异

- **区域独有 `7` 项**：`area`（面积）、`rectangularity`（矩形度）、`inner_width`/`inner_height`、`inner_radius`、`area_of_holes`、`number_of_holes`。
- **轮廓独有 `2` 项**：`number_of_points`（点数量）、`length`（长度）。
- **容差默认/上限差异**：本工具 `[0, 100]` 默认 `20`；`Evaluate_Contours` `[0, 200]` 默认 `50`。
- **QM 细微文案差**：`All_Regions_Accepted` = **`所有区域已被选取`** vs `All_Contours_Accepted` = **`所有轮廓均已被选取`**（多一个 `均` 字）。

---

## 5. 官方 4 份已测示例对照 `[观测事实]`

| 示例工程（Tool ID） | `Feature_Name` | `[Min, Max]` | 接受 / 拒绝 | `All_Accepted` | 耗时 |
| :--- | :--- | :--- | :---: | :---: | :---: |
| `count_defect_clusters.mvapp`（`#81`） | `area` | `[1368.21, 50182.14]` | `2 / 0` | `1` | `3.711 ms`（实机 `0.62 ms`） |
| `check_correct_filling_in_3d_height_images.mvapp`（`#38`） | `median_gray_value` | `[0.063, 0.074]` | `1 / 2` | `0` | `3.946 ms`（实机 `0.47 ms`） |
| `check_correct_filling_in_3d_height_images.mvapp`（`#39`） | `x_center` | `[150, 100000]` | `2 / 1` | `0` | `3.844 ms` |
| `segment_pill_defects.mvapp`（`#8`） | `index` | `[1, 2]` | `2 / 1` | **`1`** | `2.169 ms` |
| `segment_pills_by_shape.mvapp`（`#3`） | `circularity` | `[0.41, 1]` | `7 / 3` | `0` | `1.945 ms` |

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子校验（REA `halconcpp.dll` `ev_e6de4b7c...`） `[观测事实]`

| 候选算子 | `operators_en_US.key` | `halconcpp.dll` 导出 | 说明 |
| :--- | :---: | :---: | :--- |
| `region_features` / `select_shape` | `True` | `RegionFeatures` / `SelectShape` (`True`) | 几何/拓扑特征 `[机制级推断]` |
| `area_center` | `True` | `AreaCenter` (`True`) | 面积与重心 `[机制级推断]` |
| `intensity` / `gray_features` | `True` | `Intensity` / `GrayFeatures` (`True`) | 5 项灰度特征 `[机制级推断]` |

### 6.2 `manual/en-us`、`manual/zh-cn`、`quick_info/zh-cn`、QM 与 26.10 RN 对账

- **26.10 `release_notes.html`**：确认已改进 `Feature Name` 与 `Feature Values` 取值范围描述——手册中灰度特征范围现已明确写为 **“自动确定（随像素类型变化）”**（与图 2 `real` 高度图实测完全一致）。
- **旧文档纠错**：真实枚举键为 **`number`**，不是 `quantity`。
- **`Image` `<docu>` 注解保守**：`.mvtool` 标 `byte`，实测正常计算 `real` 浮点图灰度特征。

---

## 7. 排错指南（`Tool_State`）与最佳实践

核验自 `tools\tools_zh_CN.qm`（上下文 `Tool_State`） `[观测事实]`：

| 英文源串 | 中文 `Tool_State` 文案 | 排查建议 |
| :--- | :--- | :--- |
| `No image passed (needed for the selected gray feature)` | `未传递任何（所选灰度特征所需的）图像` | 选择 5 项灰度特征时必须连接 `Image` |
| `Wrong feature name` | `特征名称错误` | 检查动态传入的字符串是否在 `31` 个合法英文键（含 `number`）内 |

- **最佳实践**：需要按索引提取子集且验证索引存在性时优先选 `index`；利用 `orientation` 过滤时牢记模 `180°` 对称特性。
