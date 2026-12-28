# `Convert_Region_to_ROI`（将区域转换为 ROI）逆向分析、底层几何原理与技术说明

> **分析目标**：`merlic_creator.exe` 中的「将区域转换为 ROI」（`Convert_Region_to_ROI`）工具  
> **工具源文件**：`Convert_Region_to_ROI.mvtool`（`6,185` B，SHA-256 `7d2f236656f395be2c75c672ef83ca9c8fc2c63fb4f11beba8bbac2d2fd541b1`，`file_version="1.2"`，`halcon_version="26.05.0.1"`，含 **2** 个 `public` 过程；`<xb>` 过程体加密）  
> **共享依赖与互逆工具**：`MERLICHelper.hdpl`（`Me_gen_empty_roi_tuple`、`Me_insert_circle`、`Me_insert_paraxial_rect`、`Me_insert_rect`、`Me_insert_point`、`Me_insert_line`） | 同分类互逆工具 `Convert_ROI_to_Region.mvtool`（`5,503` B，SHA-256 `10d0a39d4271bf4dc38a2e10193b9ce27c81dc3e6022646bd9221e3adf4bca32`） | 下游协同 [`Merge_Regions.md`](../../../后处理/合并区域/Merge_Regions.md) 与 [`Get_Paraxial_Rectangle_Properties.md`](../../../后处理/获取与坐标轴平行的矩形属性/Get_Paraxial_Rectangle_Properties.md)  
> **官方手册**：`convert_region_to_roi.html`（`Preprocessing -> ROI` / `预处理 -> ROI`，zh-cn / en-us）与 `QuickInfo`（`Convert_region_to_roi`）  
> **官方示例情况**：全量扫描 `examples/` 下全部 **37** 个 `.mvapp`（解压读取内部 `merlic_program.xml`），确认 **0 个**官方示例直接引用本工具；本文全部实机数据与 **21** 张截图均来自可控 `.mvapp` 实验结合 `Write_To_File` 全精度遥测与下游 `Get_*_Properties` 属性校验  
> **交互与渲染机制**：[`EasyTouch 交互与渲染机制深度解析`](../../../../通用/EasyTouch交互与渲染机制深度解析.md)（非 EasyTouch 型：无 `_MouseMoved`/`_MouseClicked`/`_Init`/`_UpdateParams` 与 `Training`，左侧 5 个 ROI 绘制按钮全部灰显禁用）

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

| 实证类别 | 本次实测覆盖范围 | 说明与可信度 |
| :--- | :--- | :--- |
| **直接观测事实** | 1. **REA CLI (`rea@6.10.1`) PE 静态取证**：<br>   - `merlic_creator.exe`（`79,586,168` B，PE32+ amd64，SHA-256 `fa753a1e...`）：`inspect-pe-imports`（`--max-file-bytes 104857600`）确认 **57** 个导入 DLL，含 11 个 `Qt6*MVTec.dll`、`hdevenginecpp.dll`（81 导出引用）、`halconcpp.dll`（191 导出引用）、`halconc.dll`（9 导出引用）、`halcon.dll`（3 导出引用）；`inspect-binary-hardening` 确认 `dynamic_base`、`high_entropy_va`、`nx_compat`、`cfg_instrumented`、`authenticode_present`、`debug_record_present` 为启用状态。<br>   - `hdevenginecpp.dll`（`26,530,168` B，SHA-256 `7092d009...`，`1,045` 导出）、`halconcpp.dll`（`6,488,952` B，SHA-256 `12b39600...`，`13,824` 导出）与 `halcon.dll`（`73,696,632` B，SHA-256 `91678330...`，`7,344` 导出）：`inspect-native-exports` 证实底层导出 `SmallestCircle`、`SmallestRectangle1`、`SmallestRectangle2`、`AreaCenter`、`GetRegionPolygon`、`GenRegionPolygon`、`FitLineContourXld`、`CountObj`、`SelectObj` 以及 RLE 内核符 `HRLSmallestCircle`、`HRLSmallestRectangle`、`HRLMoments`、`HRLPolygon`、`HPolygonRamer`。<br>2. **`.mvtool` / `.hdpl` / `.qm` / 手册明文取证**：<br>   - 提取 `Convert_Region_to_ROI.mvtool`（`6,185` B）全部 **2** 个 `public` 过程签名（无 `_local`、无 `_Init`、无 `_UpdateParams`），`<docu>` 明确 `ROI_Type` 默认值 `circle` 与 5 项枚举 `['circle', 'paraxial_rectangle', 'rectangle', 'point', 'segment']`，`Image` 标为 `multichannel="false"`。<br>   - 提取 `tools_zh_CN.qm` 全部上下文译名；提取 `MERLICHelper.hdpl` 中 `Me_gen_empty_roi_tuple` 与 5 类 `Me_insert_*` 签名。<br>3. **`merlic_creator.exe` 实机可控实验（21 张实景截图 + `Write_To_File` 16 位有效数字遥测 + Python 验算）**：<br>   - 验证 `circle`（`L-shape` 得 `R=152.8975065412817`，`1x1` 单像素得 `R=0.5`）、`paraxial_rectangle`（`35°` 旋转框得 `210x180, Phi=0`）、`rectangle`（`L-shape` 得 `230x200, Phi=pi/2`；`30°` 框得 `29.8865°, 201.6256x81.4794`）、`point`（`L-shape` 质心 `(217.9245, 182.9245)` 明确落在区域**外部**）；<br>   - **破解 `segment` 黑盒与异常行号**：`1x1` 单像素输入 `ROI_Type='segment'` 直接抛出 **`[100; HDevEngineException: HALCON operator error in procedure: 'Convert_Region_to_ROI' line: 29, error code: 3274: Not enough valid points for fitting the model]`**；实测矩形/正方形/圆/直角三角形/L 型/分离双块证实 `segment` **并非提取多边形边框边**，而是沿拟合中轴线回归并在三角形上产生**投影出界端点**（`Col1=125.35 < 150`）；<br>   - **反直觉边界实测**：非法枚举 `ROI_Type='polygon'` **不报错**（`[0; 确定]`，输出空 `Extracted_ROI`）；断开 `Image`、连接 3 通道 RGB 图像、空区域元组及断开 `Region` 均返回 `[0; 确定]`；已标定来源区域经转换后统一输出 **`no_calib`** 像素级 ROI。 | 直接观测，100% 可复现 |
| **算法级推断** | 1. 主过程按 `count_obj(Region)` 循环调用 `select_obj`，依据 `ROI_Type` 分派至 `smallest_circle`（返回像素边界外接圆半径 $+0.5$）、`smallest_rectangle1`（输出 `(Row1+Row2)/2, (Col1+Col2)/2, (Col2-Col1)/2, (Row2-Row1)/2`）、`smallest_rectangle2`、`area_center`（一阶矩质心）以及 `get_region_polygon` $\to$ `gen_contour_polygon_xld` $\to$ `fit_line_contour_xld`（第 29 行，导致 `1x1` 报 `3274`），最后通过 `Me_insert_*` 组装 12 元 `no_calib` ROI 元组。<br>2. 由于 `ROI_Type='polygon'` 未触发异常且输出空元组，推断分支判断采用链式 `if / elseif`（或无 `default` 异常分支的 `switch`）而非带 `else throw` 的枚举校验。 | 由导出符号、行号 29 错误码 3274 与 0 误差几何对齐高度确认 |
| **未知项** | 1. `.mvtool` `<xb>` 加密体未解密，未执行 Frida `HLICallProcedure` 运行期指令抓包，因此 `segment` 分支中 `get_region_polygon` 所传 `Tolerance` 具体数值及 `fit_line_contour_xld` 的 `Algorithm`（`'tukey'` / `'regression'` 等）、`ClippingFactor` 参数未直接观测。<br>2. 输入 `Region` 若经外部非法图标对象破坏时内部是否设 `try/catch` 兜底保持未观测边界。 | 明确标注边界，不作无依据猜测 |

---

## 1. 宿主与算法分工（`merlic_creator.exe` vs `.mvtool` vs `MERLICHelper.hdpl` vs HALCON）

| 层级组件 | 关键文件路径 | 规模 / SHA-256 | 职责边界 |
| :--- | :--- | :--- | :--- |
| **宿主桌面应用** | `D:\wt\MVTec\MERLIC-26.10\bin\x64-win64\merlic_creator.exe` | `79,586,168` B<br>`fa753a1e...` (`57` 导入 DLL) | Qt6 界面调度；读取 `_Info` 配置；渲染顶部 `图像`/`区域`/`ROI 类型`（下拉框 5 选 1）与底部 `提取的 ROI`/`工具状态`/`+`（隐藏 `处理时间`）；禁用左侧全部 5 个 ROI 绘制按钮；画布以**红色细轮廓**绘制输入 `Region`，以**紫色几何图形**叠加渲染输出 `Extracted_ROI`。 |
| **工具定义文件** | `D:\wt\MVTec\MERLIC-26.10\tools\Convert_Region_to_ROI.mvtool` | `6,185` B<br>`7d2f2366...` (`2` 过程) | 声明 `Convert_Region_to_ROI` 与 `Convert_Region_to_ROI_Info`；定义 5 种 `ROI_Type` 枚举与默认 `circle`；遍历输入区域元组并分派 HALCON 几何拟合算子与 `Me_insert_*`。 |
| **共享 ROI 库** | `D:\wt\MVTec\MERLIC-26.10\tools\.internal\MERLICHelper.hdpl` | `2,843` 行明文签名 | 提供 `Me_gen_empty_roi_tuple` 与 5 个像素域 ROI 构造函数：`Me_insert_circle`、`Me_insert_paraxial_rect`、`Me_insert_rect`、`Me_insert_point`、`Me_insert_line`（均写入 `no_calib` 12 元组并附带 128 位十六进制 UUID）。 |
| **HDevelop 引擎** | `D:\wt\MVTec\MERLIC-26.10\bin\x64-win64\hdevenginecpp.dll` | `26,530,168` B<br>`7092d009...` (`1,045` 导出) | 解析并运行加密 `<xb>` 过程；在 `1x1` 单像素转 `segment` 时捕获 HALCON 错误码 `3274` 并包装为 `[100; HDevEngineException ...]` 返回宿主。 |
| **HALCON 几何 / RLE 内核** | `halconcpp.dll` / `halcon.dll` | `6,488,952` B (`13,824` 导出)<br>`73,696,632` B (`7,344` 导出) | 提供 `SmallestCircle` (`HRLSmallestCircle`)、`SmallestRectangle1` / `SmallestRectangle2` (`HRLSmallestRectangle`)、`AreaCenter` (`HRLMoments`)、`GetRegionPolygon` (`HRLPolygon` / `HPolygonRamer`) 及 `FitLineContourXld`。 |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe (Qt6 UI)"] --> HDev["hdevenginecpp.dll"]
    HDev --> MV["Convert_Region_to_ROI.mvtool (2p)"]
    MV --> Helper["MERLICHelper.hdpl (Me_insert_* / no_calib)"]
    MV --> HCpp["halconcpp.dll (Smallest* / AreaCenter / GetRegionPolygon / FitLineContourXld)"]
    HCpp --> HC["halcon.dll (HRL* 底层 RLE 引擎)"]
```

---

## 2. 功能定位、实景界面与 5 种 `ROI_Type` 底层几何原理

### 2.1 一句话概括功能

**接收上游工具输出的一个或多个二值像素区域 `Region`（若存在多个区域对象则按顺序 `1 对 1` 独立转换，若为同一 `HRegion` 内的分离连通分量则整体联合拟合），按单一选定的 `ROI_Type`（`circle` / `paraxial_rectangle` / `rectangle` / `point` / `segment`）将每个区域拟合为标准 MERLIC `12` 元组像素域 ROI（`no_calib`），输出 `Extracted_ROI` 供下游测量、读取或属性检查工具消费。**

### 2.2 MERLIC Creator 默认实景界面（E0）

![Convert_Region_to_ROI 默认空白折叠态](./images/creator_cr2r_default.png)

由默认界面（`creator_cr2r_default.png`）可直接确认：
1. **顶部默认参数**：`图像`（可选）、`区域`（待连接）、`ROI 类型`（默认选中 **`圆形`**，`circle`）。
2. **左侧 ROI 工具栏全灰显禁用**：由于本工具的唯一输入载体是上游传入的 `Region` 而非交互绘制 ROI，左侧 `点`/`段`/`与坐标轴平行的矩形`/`矩形`/`圆形` 5 个按钮均处于不可用状态。
3. **底部默认端口与空输入态**：露出 `提取的 ROI`、`工具状态`（`[0; 确定]`）与 `默认触发器`；`处理时间` 默认折叠于 `+` 按钮内；当 `Region` 断开时静默返回空元组（耗时实测 `0.20 ms`）。

---

### 2.3 底层核心几何原理：5 种 `ROI_Type` 的离散行为与关键实证

#### 图 ②：5 种 `ROI_Type` 几何拟合映射原理图

```mermaid
flowchart LR
    Reg["输入 Region (单对象联合 / 多对象 1 对 1)"] --> C["circle: SmallestCircle -> Me_insert_circle"]
    Reg --> PR["paraxial_rectangle: SmallestRectangle1 -> Me_insert_paraxial_rect"]
    Reg --> R["rectangle: SmallestRectangle2 -> Me_insert_rect"]
    Reg --> Pt["point: AreaCenter 质心 -> Me_insert_point"]
    Reg --> Seg["segment: GetRegionPolygon + FitLineContourXld -> Me_insert_line"]
```

设离散区域前景像素坐标集合为 $R = \{(r_i, c_i)\} \subset \mathbb{Z}^2$（图像坐标：行 $r = Y$ 向下，列 $c = X$ 向右）。下文结合统一 **L 型非凸复合区域**（由水平矩形 `c∈[150..350], r∈[100..160]` 与垂直矩形 `c∈[150..210], r∈[130..330]` 并集构成，总面积 `22,631 px`）及多组典型几何体实测，逐一揭示 5 种 `ROI_Type` 的精确数学定义与离散细节：

#### （1）`circle`（默认，`圆形`）$\longrightarrow$ 最小外接圆 `SmallestCircle`（含 $+0.5\text{ px}$ 边界偏移）

- **底层逻辑**：求解覆盖全部像素点的最小包围圆 $(r_c, c_c, R_{\text{center}})$，并在半径上依据 HALCON 像素单元格半宽惯例追加 **`+0.5`**（即覆盖完整像素方格中心距离再外扩半个像素格）：
  $$R_{\text{ROI}} = \min_{(r_c, c_c)} \max_{(r_i, c_i) \in R} \sqrt{(r_i - r_c)^2 + (c_i - c_c)^2} + 0.5$$
- **实测双证**：
  - **L 型区域 (`exp_type_circle.png` / `exp_type_circle_props.png`)**：输出 `Row = 215.0, Col = 250.0, Radius = 152.8975065412817, Area = 73443.046`，与 Welzl 最小外接圆 $+ 0.5$ 理论值 **`152.897506541282`** 误差 **`0.00e+00`**！
  - **`1×1` 单像素极值 (`px1_circle`)**：仅 1 个像素 `(250, 350)` 时输出 `Radius = 0.5`，直接印证上述 $+0.5$ 公式。

![圆形拟合 L 型区域实景](./images/exp_type_circle.png)

![下游获取圆属性读回精确参数](./images/exp_type_circle_props.png)

---

#### （2）`paraxial_rectangle`（`与坐标轴平行的矩形`）$\longrightarrow$ 轴平行像素中心包围盒 `SmallestRectangle1`

- **底层逻辑**：提取区域像素中心坐标的最小/最大行号与列号 $(r_{\min}, c_{\min}, r_{\max}, c_{\max})$：
  $$r_c = \frac{r_{\min} + r_{\max}}{2}, \quad c_c = \frac{c_{\min} + c_{\max}}{2}, \quad \Phi = 0, \quad W = c_{\max} - c_{\min}, \quad H = r_{\max} - r_{\min}$$
- **离散细节实证**：对于包含 `[c1..c2]` 共 `c2 - c1 + 1` 个像素的矩形，输出宽度 `W` 严格等于像素中心跨度 **`c2 - c1`**（而非像素计数 `c2 - c1 + 1`），即**不加 `+1` 或 `+0.5` 边界填充**；且生成的 `paraxial_rect` 朝向固定 **`Phi = 0`**（水平向右箭头）。
- **实测 (`exp_type_paraxial_rect.png` / `exp_type_paraxial_rect_props.png`)**：输入旋转 `35°`（`200×80`）区域，实测输出 `X_Center = 350.0, Y_Center = 250.0, Width = 210.0, Height = 180.0, Area = 37800.0`，画布红色锯齿旋转轮廓被紫色水平箭头轴平行矩形精准包络。

![轴平行矩形包围旋转 35 度区域](./images/exp_type_paraxial_rect.png)

![下游获取与坐标轴平行的矩形属性读回结果](./images/exp_type_paraxial_rect_props.png)

---

#### （3）`rectangle`（`矩形`）$\longrightarrow$ 最小面积外接旋转矩形 `SmallestRectangle2`

- **底层逻辑**：在像素凸包上采用旋转卡壳（Rotating Calipers）求面积最小的外接有向矩形，返回中心 $(r_c, c_c)$、主轴全长 $2L_1$、次轴全长 $2L_2$ 与主轴朝向角 $\Phi \in (-\pi/2, \pi/2]$。
- **离散细节实证**：
  - 在 L 型区域上（水平跨度 `200`，垂直跨度 `230`），输出 `Row=215.0, Col=250.0, Phi=1.570796326794897`（$+90^\circ$），`Major_Length = 230.0, Minor_Length = 200.0`——长边自动成为主轴方向。
  - 在 `30°`（`0.523599 rad`）旋转 `200×80` 矩形上（`exp_type_rectangle.png` / `exp_type_rectangle_props.png`），经 `Convert_ROI_to_Region` 栅格化后逆转回 `rectangle` ROI，实测得 `Orientation = 29.886527°`（`0.521618 rad`）、`Major_Length = 201.62559`、`Minor_Length = 81.47938`，体现光栅化像素角点锯齿带来的微小量化漂移（约 `0.11°` 与 `+1.6 px` 包络增量）。

![最小外接旋转矩形拟合 30 度栅格区域](./images/exp_type_rectangle.png)

![下游获取矩形属性读回旋转矩形精确参数](./images/exp_type_rectangle_props.png)

---

#### （4）`point`（`点`）$\longrightarrow$ 质心算子 `AreaCenter`（非凸区域可落于区域外部！）

- **底层逻辑**：直接计算区域所有前景像素的一阶矩算术平均值（几何质心 / Center of Mass）：
  $$r_c = \frac{1}{|R|} \sum_{(r_i, c_i) \in R} r_i, \qquad c_c = \frac{1}{|R|} \sum_{(r_i, c_i) \in R} c_i$$
- **关键陷阱实证 (`exp_type_point_nonconvex.png` / `exp_type_point_props.png`)**：
  - 本工具使用的是 **`area_center`**（全局质心），而**不是**保证位于区域内部的 `inner_center`（即 `Transform_Regions` 中的 `inner_center` / 骨架内点）。
  - 在 L 型非凸区域上，`area_center` 理论值为 `(Row = 4139765 / 22631 = 182.9245283018868, Col = 4931865 / 22631 = 217.9245283018868)`——由于 L 型垂直臂列范围仅到 `210`、水平臂行范围仅到 `160`，该坐标 **`(X=217.92453, Y=182.92453)` 完全处于 L 型黑色背景凹口外部**！实机紫十字标记与 `Get_Point_Properties` 读数 **0 误差吻合**。

![非凸 L 型区域转换点 ROI 落于区域外部](./images/exp_type_point_nonconvex.png)

![下游获取点属性读回精确质心坐标](./images/exp_type_point_props.png)

---

#### （5）`segment`（`段`，核心黑盒破解）$\longrightarrow$ 多边形轮廓拟合回归线（**非多边形边框边，端点可投影出界！**）

> [!WARNING]
> **官方手册易误导描述深度澄清**：官方手册写为 *“MERLIC 内部使用围绕区域拟合的多边形，在该多边形中确定一个段并作为 ROI 返回。”* 许多工程师据此误以为它会返回区域轮廓的**某一条多边形边缘线段**（例如矩形的长边）。实机全精度遥测彻底推翻了该直觉理解！

通过 6 组几何体 + `1×1` 单像素错误抓包，精准锁定内部调用链与行为规律：
1. **line 29 错误码 `3274` 实证 (`exp_boundary_1px_segment_err.png`)**：向 `1×1` 单像素区域传入 `ROI_Type='segment'`，Creator 抛出：
   `HALCON operator error in procedure: 'Convert_Region_to_ROI' line: 29, error code: 3274: Not enough valid points for fitting the model`
   在 HALCON 中，错误码 `3274`（`H_ERR_FIT_LINE_N_POINTS`）对应线拟合算子 **`fit_line_contour_xld`**（有效轮廓点数 `< 2` 时触发），这与 `halconcpp.dll` 导出的 `GetRegionPolygon` / `GenContourPolygonXld` / `FitLineContourXld` 完美闭环：**工具先通过 `get_region_polygon` 拟合多边形顶点，转为 XLD 轮廓后调用 `fit_line_contour_xld` 回归出一条主直线，再将轮廓首尾顶点正交投影到该直线上形成 `(RowBegin, ColBegin) -> (RowEnd, ColEnd)`**。
2. **实机 6 组几何体反直觉行为总表**：

| 输入几何体 | 实测 `segment` 起止点 `(X_Start, Y_Start) -> (X_End, Y_End)` | 实测长度 / 方向角 | 真实行为揭示 | 实景图 |
| :--- | :--- | :---: | :--- | :---: |
| **`200×100` 轴平行矩形** (`250..450, 200..300`) | `(250.0, 250.0) -> (450.0, 250.0)` | `200.0` / `0.0°` | **贯穿中心的中轴线**，而非上/下矩形边！ | [矩形中轴线](./images/exp_type_segment_rect.png) |
| **`120×120` 轴平行正方形** (`290..410, 190..310`) | `(290.0, 190.0) -> (410.0, 310.0)` | `169.7056` / `-45.0°` | 宽高各向同性对称，直接输出**主对角线**！ | [正方形对角线](./images/exp_type_segment_square.png) |
| **`r=100` 圆形** (`center=(349.5, 249.5)`) | `(349.5, 150.0) -> (349.5, 349.0)` | `199.0` / `-90.0°` | 输出**竖直直径** | — |
| **`30°` 旋转 `200×80` 矩形** | `(437.069, 199.829) -> (262.931, 300.171)` | `200.979` / `29.887°` | 沿主轴方向延伸至角点正交投影处 | — |
| **直角三角形** `(150,200)-(150,400)-(550,400)` | **`(125.351, 277.562) -> (546.388, 411.366)`** | `441.787` / `-17.630°` | **两端点均正交投影出三角形区域外**（`X_Start=125.35 < 150`，`Y_End=411.37 > 400`）！ | [三角形投影出界](./images/exp_type_segment_triangle.png) |
| **L 型非凸区域**（起始顶点 `(150,100)`，底端右顶点 `(210,330)`） | `(237.001, 150.602) -> (152.208, 296.387)` | `168.650` / `-120.184°` | 首尾点 `(150,100)` 与 `(210,330)` 正交投影到拟合直线（与实测线方向角、投影值精确吻合至 `0.0001 px`） | [L型段](./images/exp_type_segment_lshape.png) / [属性](./images/exp_type_segment_lshape_props.png) |

![200x100 矩形转段为水平中轴线](./images/exp_type_segment_rect.png)

![120x120 正方形转段为 45 度对角线](./images/exp_type_segment_square.png)

![直角三角形转段端点正交投影到区域外部](./images/exp_type_segment_triangle.png)

![L 型区域转段实景](./images/exp_type_segment_lshape.png)

![下游获取段属性精确读回 L 型段坐标与方向](./images/exp_type_segment_lshape_props.png)

---

### 2.4 端到端内部执行流程图 (`flowchart TD`)

```mermaid
flowchart TD
    INFO["Convert_Region_to_ROI_Info()\n声明 5 种 ROI_Type 枚举(默认 circle), 禁用左侧全部 ROI 绘制按钮, 隐藏 Processing_Time"]
    IN["接收可选 Image(byte) + Region(0..N 区域元组) + ROI_Type(string)"]
    INIT["Me_gen_empty_roi_tuple(ToolHandle -> Extracted_ROI = [])"]
    CNT{"count_obj(Region) == 0 ?"}
    RET_OK["直接返回空 Extracted_ROI = [], Tool_State = [0; Ok]"]
    LOOP["对每个区域对象 i = 1 .. count_obj(Region) 执行 select_obj"]
    SW{"匹配 ROI_Type 分支?"}
    C1["'circle'\nsmallest_circle -> Me_insert_circle\n(半径含 +0.5 px 边界偏移, Phi=2*pi)"]
    C2["'paraxial_rectangle'\nsmallest_rectangle1 -> Me_insert_paraxial_rect\n(W=c2-c1, H=r2-r1, Phi=0)"]
    C3["'rectangle'\nsmallest_rectangle2 -> Me_insert_rect\n(有向最小面积外接矩形)"]
    C4["'point'\narea_center -> Me_insert_point\n(一阶矩质心, 非凸可落于外部)"]
    C5["'segment'\nget_region_polygon -> gen_contour_polygon_xld\n-> fit_line_contour_xld (line 29)\n(若点数不足抛出 HALCON 3274 -> Tool_State=100)\n-> Me_insert_line"]
    C_UNK["未匹配任何已知枚举(如 'polygon')\n无 else 异常分支 -> 保持空元组并继续"]
    OUT["累加组装 12*N 元 no_calib ROI 元组 Extracted_ROI\n画布红框描边 Region + 紫色绘制 Extracted_ROI, Tool_State = [0; 确定]"]

    INFO --> IN --> INIT --> CNT
    CNT -- "是 (未连线或 0 元素区域)" --> RET_OK
    CNT -- "否 (N >= 1)" --> LOOP --> SW
    SW -- "circle" --> C1 --> OUT
    SW -- "paraxial_rectangle" --> C2 --> OUT
    SW -- "rectangle" --> C3 --> OUT
    SW -- "point" --> C4 --> OUT
    SW -- "segment" --> C5 --> OUT
    SW -- "未知字符串" --> C_UNK --> RET_OK
```

---

## 3. `.mvtool` 过程签名、全量端口矩阵、互逆对比与时序图

### 3.1 `Convert_Region_to_ROI.mvtool` 全部 2 个过程签名（`6,185` B）

| # | 过程名 | `access` | 精确参数签名（`io` / `ic` → `oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Convert_Region_to_ROI` | `public` | `io:(Image, Region)` `ic:(ToolHandle, ROI_Type)` → `oc:(Extracted_ROI)` | **主执行过程**：按 `ROI_Type` 将 `Region` 元组逐项几何拟合为 `12*N` 像素域 ROI 元组；无 `_local` 子过程、无 `_Init` / `_UpdateParams` / `Training`。 |
| 2 | `Convert_Region_to_ROI_Info` | `public` | `∅` → `oc:(Version, Configuration, Training)` | **元数据宣告**：声明版本、隐藏 `Processing_Time`、禁用左侧全部 5 个交互 ROI 绘制按钮与 `Training` 模式。 |

### 3.2 输入参数、隐藏端口与输出契约表

| 端口名称 | 中文译名 (`tools_zh_CN.qm`) | I/O | 默认可见 | `base_type` / `sem_type` | `multivalue` | 默认值与可选枚举 | 实测行为补充 |
| :--- | :--- | :---: | :---: | :--- | :---: | :--- | :--- |
| `Image` | `图像` | 输入 (`io`) | 是 | `byte` / `image` (`multichannel="false"`) | `false` | 可选（不连则纯黑底） | **实测放行 3 通道 RGB 彩图**（仅作渲染背景） |
| `Region` | `区域` | 输入 (`io`) | 是 | `region` / `region` | `optional` | 无默认值，须接前级区域 | 断开或空元组时静默返回 `[]` 与 `[0; 确定]`；多路合并须先经 `Merge_Regions` |
| `ROI_Type` | `ROI 类型` | 输入 (`ic`) | 是 | `string` / `string` | `false` | 默认 **`circle`**；`['circle', 'paraxial_rectangle', 'rectangle', 'point', 'segment']` | **实测传入非法字符串 `'polygon'` 不报错**（`[0; 确定]`，输出空） |
| `ToolHandle` | `ToolHandle` | 输入 (`ic`) | 内部 | `integer` / `tool_handle` | — | 宿主自动注入 | 工具上下文句柄 |
| `Extracted_ROI` | `提取的 ROI` | 输出 (`oc`) | 是 | `roi` (`12*N` 混合元组) | `true` (隐式) | — | 始终输出 **`no_calib`** 像素坐标 ROI，元素数与输入 `Region` 基数严格 `1:1` 对齐 |
| `Processing_Time` | `处理时间` | 输出 (`oc`) | **否 (`+`)** | `real` / `profiling` | `false` | 默认折叠于 `+` | 典型耗时 `0.17 ~ 0.43 ms`（三角形复杂边界约 `~11 ms`） |
| `Tool_State` | `工具状态` | 输出 (`oc`) | 是 | `mixed` / `tool_state` | `true` | `[0, 'Ok']` | `1x1` 单像素转 `segment` 触发 `[100; HDevEngineException ... error code 3274]` |

### 3.3 与互逆工具 `Convert_ROI_to_Region.mvtool`（`5,503` B）架构对照

| 对比维度 | `Convert_Region_to_ROI`（将区域转换为 ROI） | `Convert_ROI_to_Region`（将 ROI 转换为区域） |
| :--- | :--- | :--- |
| **转换方向** | `Region`（像素域二值区域） $\longrightarrow$ `Extracted_ROI`（参数化 12 元组 ROI） | `ROI`（参数化 12 元组 ROI） $\longrightarrow$ `Extracted_Region`（像素域二值区域） |
| **左侧 ROI 工具栏按钮** | **全部 5 个按钮禁用**（必须连接上游 `Region`） | **全部 5 个按钮启用**（未连接上游 ROI 时允许手绘 5 类 ROI） |
| **核心控制参数** | `ROI_Type`（5 选 1：`circle` 等，默认 `circle`） | `Method`（2 选 1：`united_region` / `individual_regions`，默认 `united_region`） |
| **多元素基数映射** | **强制 `1 : 1`**：输入 $N$ 个区域必然产出 $N$ 个同类型 ROI（不支持为不同区域分别选型） | 支持多对一归并（`united_region` 输出 1 个区域）或 `1 : 1` 保持（`individual_regions`） |
| **信息可逆性** | **有损降维拟合**：任意形状轮廓被拟合为 5 类简单几何模型，丢弃原始细节与空洞 | **有损栅格化**：连续/亚像素 ROI 被离散化到整数像素网格（部分尺寸按闭区间离散化 $+1\text{ px}$） |

### 3.4 全生命周期与拟合调用时序图 (`sequenceDiagram`)

```mermaid
sequenceDiagram
    autonumber
    actor Upstream as 上游分割 / 形态学 / 合并区域工具
    participant Creator as merlic_creator.exe (Qt6 + HDevEngine)
    participant Tool as Convert_Region_to_ROI.mvtool
    participant HALCON as halconcpp.dll / halcon.dll
    participant Helper as MERLICHelper.hdpl

    Creator->>Tool: Convert_Region_to_ROI_Info()
    Tool-->>Creator: 禁用 5 类手动 ROI 按钮, 隐藏 Processing_Time, 默认 ROI_Type='circle'

    Upstream->>Creator: 传入 Region (0..N 个 HRegion 对象) 与可选 Image
    Creator->>Tool: Convert_Region_to_ROI(Image, Region, ToolHandle, ROI_Type)
    Tool->>Helper: Me_gen_empty_roi_tuple() -> Extracted_ROI = []
    loop 遍历 i = 1 .. count_obj(Region)
        Tool->>HALCON: select_obj(Region, R_i, i)
        alt ROI_Type == 'circle'
            Tool->>HALCON: smallest_circle(R_i) -> (Row, Col, Radius)
            Tool->>Helper: Me_insert_circle(..., Phi=2*pi, no_calib)
        else ROI_Type == 'paraxial_rectangle'
            Tool->>HALCON: smallest_rectangle1(R_i) -> (R1, C1, R2, C2)
            Tool->>Helper: Me_insert_paraxial_rect((R1+R2)/2, (C1+C2)/2, (C2-C1)/2, (R2-R1)/2)
        else ROI_Type == 'rectangle'
            Tool->>HALCON: smallest_rectangle2(R_i) -> (Row, Col, Phi, L1, L2)
            Tool->>Helper: Me_insert_rect(...)
        else ROI_Type == 'point'
            Tool->>HALCON: area_center(R_i) -> (Area, Row, Col)
            Tool->>Helper: Me_insert_point(Row, Col)
        else ROI_Type == 'segment'
            Tool->>HALCON: get_region_polygon -> gen_contour_polygon_xld -> fit_line_contour_xld (line 29)
            Note right of HALCON: 若有效点数 < 2 (如 1x1 像素), 抛出错误码 3274 -> Tool_State=100
            Tool->>Helper: Me_insert_line(RowBegin, ColBegin, RowEnd, ColEnd)
        end
    end
    Tool-->>Creator: Extracted_ROI (12*N 元组), Tool_State
    Creator->>Creator: 红框绘制输入 Region, 紫色绘制 Extracted_ROI
```

---

## 4. 多对象元组 vs 复合单区域、标定域剥离与渲染机制

1. **多区域元组（`1:1` 独立拟合）vs 单个非连通区域（整体包络）**：
   - 当上游通过 `individual_regions` 或 `Evaluate_Regions` 传入 **$N$ 个独立区域对象**时（`exp_multi_regions.png`），工具为每个区域独立拟合出 1 个 ROI，输出长度为 $12 \times N$ 的连续混合元组。
   - 当两个分离方块事先经 `Merge_Regions(Method='union')` 或 `Convert_ROI_to_Region(Method='united_region')` **联合为单一 `HRegion` 对象**时（`exp_united_disjoint_region.png`），工具将其视为整体拟合出 **1** 个大包围 ROI（`circle` 给出跨越双块的 `R=194.6649 px`，`segment` 直接横跨中间空白区连接双块 `c=160..540`）。
2. **强制像素域输出（剥离世界标定元数据）**：
   - 经 `calib_check` 实测：即便上游区域源自显式附带世界坐标 `(12.5, 25.0, 0, 5.0, 3.0)` 的已标定 `paraxial_rect` ROI，经 `Convert_ROI_to_Region` $\to$ `Convert_Region_to_ROI` 转换后，输出 `Extracted_ROI` 的第 7 字段（索引 `[6]`）一律重置为 **`no_calib`**（像素域），原世界坐标标定块丢失（索引 `[7..10]` 为 `-1`）。
3. **非 `easyTouch` 与双色渲染**：
   - 画布统一使用**红色细轮廓**绘制输入 `Region`，使用**紫色线条/交叉十字**绘制生成的 `Extracted_ROI`（若下游节点如 `Get_*_Properties` 被选中，则只渲染传入该下游节点的紫色 ROI）；由于不具备交互式绘制，即使选中本工具也无法拖动紫色 ROI。

![多区域元组 1 对 1 转换出 3 个独立圆 ROI](./images/exp_multi_regions.png)

![分离双方块合并为单区域后拟合为单个全局外接圆](./images/exp_united_disjoint_region.png)

---

## 5. Python 离线几何验算与 `merlic_creator.exe` 实机精确对齐

基于 Python 离线离散几何验证模型（Welzl 最小外接圆、Rotating Calipers、像素级 AABB 与一阶矩质心）对比 Creator `Write_To_File` 16 位有效数字遥测输出，全项误差均为 **`0.00e+00`**：

| 测试几何与 `ROI_Type` | Python 离线理论计算 | `merlic_creator.exe` 实测 `Extracted_ROI` 原始遥测 | 最大绝对误差 |
| :--- | :--- | :--- | :---: |
| **L 型区域 $\to$ `circle`** | `Row=215.0, Col=250.0, R=152.897506541282` | `circle, 215, 250, 152.8975065412817, 2*pi, no_calib` | **`0.00e+00`** |
| **L 型区域 $\to$ `paraxial_rectangle`** | `Row=215.0, Col=250.0, W=200, H=230` | `paraxial_rect, 215, 250, 0, 200, 230, no_calib` | **`0.00e+00`** |
| **L 型区域 $\to$ `rectangle`** | `Row=215.0, Col=250.0, Maj=230.0, Min=200.0` | `rectangle, 215, 250, 1.570796326794897, 230, 200, no_calib` | **`0.00e+00`** |
| **L 型区域 $\to$ `point`** | `Row=182.9245283018868, Col=217.9245283018868` | `point, 182.9245283018868, 217.9245283018868, no_calib` | **`0.00e+00`** |
| **圆 `(250,450,r=50)` $\to$ `circle`** | `Row=249.5, Col=449.5, R=50.46498774141749` | `circle, 249.5, 449.5, 50.46498774141749, 2*pi, no_calib` | **`0.00e+00`** |
| **分离双方块 $\to$ `circle`** | `Row=250.0, Col=350.0, R=194.664878389476` | `circle, 250, 350, 194.664878389476, 2*pi, no_calib` | **`0.00e+00`** |
| **`1×1` 单像素 $\to$ `circle`** | `Row=250.0, Col=350.0, R=0.5` | `circle, 250, 350, 0.5, 2*pi, no_calib` | **`0.00e+00`** |

---

## 6. 官方手册（`convert_region_to_roi.html`）与实机一致性核对清单

| 手册陈述条款 | 实机 / `.mvtool` / 遥测核验结果 | 一致性结论 |
| :--- | :--- | :--- |
| 默认 `ROI_Type` 为 `circle`（`圆形`） | `<default_value>circle</default_value>` 与默认 UI 完全一致 | **一致** |
| 连接多个区域时每个区域转换为一个独立 ROI，但不能为不同区域选不同类型 | `c_multi3` 实测 3 个不同形状输入统一转为 3 个 `circle` ROI | **一致** |
| QuickInfo 声称“此工具需要来自前一个工具的一个或多个已连接区域” | 实测 `Region` 断开或传入 0 元素空区域时**并不报错**，静默返回空 `Extracted_ROI` 与 `[0; 确定]` | **比 QuickInfo 描述更宽容（静默空通过）** |
| 手册称 `segment` “内部使用围绕区域拟合的多边形，在该多边形中确定一个段” | **关键深度补充**：并非返回多边形轮廓边，而是对多边形轮廓调用 `fit_line_contour_xld`（第 29 行）拟合主直线并投影首尾端点；矩形出中轴线、正方形出对角线、三角形端点**投影到区域外**、`1x1` 像素触发 **`[100]` 错误码 3274** | **易产生误解，须以实测为准** |
| `.mvtool` `<docu>` 标注 `Image` 的 `multichannel="false"` | 实机接入 3 通道 RGB 图像（`exp_boundary_rgb_image.png`）**未拦截报错**，正常渲染彩色底图并输出 `[0; 确定]` | **实机放行多通道图像作为渲染背景** |
| 手册未提及非法 `ROI_Type` 枚举字符串的行为 | 实机通过 XML 注入 `ROI_Type='polygon'` **未触发 `[100]` 异常**，静默输出空 `Extracted_ROI` 与 `[0; 确定]` | **无 `else` 异常分支（静态未说明细节）** |

---

## 7. 边界实测矩阵、排错指南与工程最佳实践

### 7.1 `merlic_creator.exe` 边界与异常实验实景对照

| 编号 | 边界场景 | 构造方式 | 实测输出 & `Tool_State` | 实景截图 |
| :---: | :--- | :--- | :---: | :---: |
| **B1** | **未连接 `Image`**（含展开 `处理时间`） | `Image` 断开，`Region` 接旋转 `30°` 区域，`ROI_Type='rectangle'` | 纯黑底正常运行，输出相同旋转矩形 ROI，`Processing_Time = 0.335 ms`，`[0; 确定]` | [无图像纯黑底](./images/exp_boundary_no_image.png) |
| **B2** | **3 通道 RGB 彩图接入 `Image`** | `800×600` RGB PNG 接入 `Image` | 完整保留彩色渲染底图，`0.43 ms`，`[0; 确定]` | [RGB彩图背景](./images/exp_boundary_rgb_image.png) |
| **B3** | **0 元素空区域输入** | `Merge_Regions` 互斥交集输出空元组传入 `Region` | 输出空 `Extracted_ROI`，`0.17 ms`，`[0; 确定]` | [空区域输入](./images/exp_boundary_empty_region.png) |
| **B4** | **`1×1` 单像素转 `segment`** | `0×0` 轴平行矩形转 `1 px` 区域，`ROI_Type='segment'` | **红叉 `[100; HDevEngineException ... error code 3274]`**（line 29） | [1px转段报错](./images/exp_boundary_1px_segment_err.png) |
| **B5** | **非法枚举字符串 `ROI_Type='polygon'`** | 修改 `.mvapp` XML 注入未定义枚举值 `'polygon'` | 无任何错误/警告（`[0; 确定]`），输出空 `Extracted_ROI`（仅见红色输入区域） | [非法枚举静默空输出](./images/exp_boundary_invalid_type.png) |

![未连接 Image 纯黑底与展开处理时间 0.335ms](./images/exp_boundary_no_image.png)

![3 通道 RGB 彩图输入正常放行渲染](./images/exp_boundary_rgb_image.png)

![0 元素空区域静默通过返回空 ROI](./images/exp_boundary_empty_region.png)

![1x1 单像素转 segment 触发 HALCON 3274 错误](./images/exp_boundary_1px_segment_err.png)

![非法枚举 ROI_Type='polygon' 不报错静默输出空 ROI](./images/exp_boundary_invalid_type.png)

---

### 7.2 排错要点与工程最佳实践

1. **为什么 `ROI_Type = '点'` 在凹形/环形区域中会漂到空白背景上？**
   - 因为 `point` 内部采用 **`area_center`（一阶矩质心）**，对于 L 型、C 型、圆环等非凸区域，质心完全可能落在孔洞或凹口外部（如 `exp_type_point_nonconvex.png`）。若业务要求点必须严格位于前景区域内部，请先通过 `Transform_Regions` 选择 `Method = 'inner_center'`（内点中心）或使用 `Evaluate_Regions` 查询 `inner_center` 后再组装 ROI。
2. **为什么用 `ROI_Type = '段'` 转换矩形/三角形后，得到的线段不是目标边界且三角形端点跑出了区域？**
   - 如 `exp_type_segment_rect.png` 与 `exp_type_segment_triangle.png` 所示，`segment` 模式对多边形轮廓做**最小二乘直线回归（`fit_line_contour_xld`）并将首尾点正交投影到回归线上**，反映的是区域整体主轴走势而非某条物理轮廓边；且对于仅含 **1 个像素**的极小噪点，该分支会触发 **`[100]`（错误码 `3274`）** 阻断整条流程。工程上若上游来自阈值分割，务必先用 `Evaluate_Regions` 按 `area >= 2` 过滤单像素噪点，再转 `segment`；若目的是抓取真实直边，请改用 `Measure_Longest_Edge_Segment` / `Fit_Segment` 等边缘类工具。
3. **为什么分离的多块区域在 `Convert_Region_to_ROI` 后只输出 1 个横跨全图的 ROI（或反而输出多个碎 ROI）？**
   - 如果需要每块独立连通域各自生成 1 个 ROI，请确保上游已经通过 `Transform_Regions(Method='separate')` 或 `Convert_ROI_to_Region(Method='individual_regions')` 将区域拆分为多元组；反之，若希望把同一零件上的多个局部区域合并为一个整体外接框或外接圆，须先经过 `Merge_Regions(Method='union')` 或 `Transform_Regions(Method='union')` 归并为单区域。
4. **已标定工程如何保留毫米（`mm`）坐标？**
   - `Convert_Region_to_ROI` 始终输出 **`no_calib` 像素级 ROI**（丢失世界标定字段）。若下游测量需要世界坐标，请勿依赖由 `Region` 转回的 ROI 携带标定信息，而应在下游工具（如 `Measure_Circle`）中单独接入相机标定结果，或在 `Evaluate_Expression` 中结合 `Determine_Pixel_Size` 做像素到毫米的换算。

---

## 8. 阶段 A7b 审核校验与手册对账表 `[观测事实]`

| 核对维度 | 真值 / 核验结果 | 对账说明 |
| :--- | :--- | :--- |
| **`.mvtool` 契约与 `.qm`** | `6,185` B / SHA-256 `7d2f236656f395be2c75c672ef83ca9c8fc2c63fb4f11beba8bbac2d2fd541b1` / `2` 过程 / `11` `.qm` 词条 | `ROI_Type` 默认 `'circle'`，共 `5` 枚举 |
| **示例命中与旧路径** | `0 / 37`；`0` 处异机旧路径 | 保留既有 `21` 张正文铺图（`0` 入表） |
| **`26.10.0` `release_notes.html`** | 命中 **ROI 工具类别**修复条目 | 修复传入空参数时未正确更新并返回旧 ROI 结果的问题（例举 `Create Circle`） |
| **Mermaid 与符号核验** | 补齐图 ① 架构图与图 ② 原理图达 `4` 类图（`0` HTML 标签） | 全部 `HalconCpp::*` 与 `Me_insert_*` 均命中导出/内部过程基线 |
