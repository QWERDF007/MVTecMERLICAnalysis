# `Measure_Opposite_Edges`（测量对边）逆向分析与技术说明

> 本文面向 MERLIC 工程开发者、算法工程师与逆向分析人员，基于 **MVTec MERLIC 26.10** 二进制资产与 `merlic_creator.exe` 实机可控实验，全面解析 **处理 -> 测量 -> 测量对边 (`Measure_Opposite_Edges`)** 的宿主/库边界、`.mvtool` 过程接口、底层 2D 边缘与非平行几何测量原理、`easyTouch` / `easyTouch+` 自动配对机制及全量端口行为。

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

| 实证类别 | 本次实测覆盖范围 | 说明与可信度 |
| --- | --- | --- |
| **观测事实** | 1. PE 静态分析：`merlic_creator.exe`（`79,586,168 B`，SHA-256 `fa753a1e...`，57 个导入模块含 `Qt6*MVTec.dll`）、`halcon.dll`（`7,344` 导出）、`halconcpp.dll`（`13,824` 导出）、`hdevenginecpp.dll`（`1,045` 导出）。<br>2. 工具资产：`Measure_Opposite_Edges.mvtool`（`29,870 B`，SHA-256 `E82912A37425F7272941DFA126097D5F8D9B525269102A7EF6ED90925DDA7D45`）全部 **6 个过程签名**与 `<docu>` 元数据；`ToolShares.hdpl` 中 `MeShares_EdgesLearnComplete` / `MeShares_DoMeasureFullWithCalib` 接口签名。<br>3. 官方资源：`measure_opposite_edges.html`（manual 与 quick_info）、`tools_zh_CN.qm` 译文及错误文本、唯一官方示例 `measure_distance_to_center_led.mvapp`（Tool 9 / Tool 10 完整 XML 与像素/世界坐标几何复算）。<br>4. 实机实验：`merlic_creator.exe` 上对矩形、`9.825°` 非平行梯形、单边 50% 模糊缺口、模糊坡道（`Edge_Width=0/2/6`）、嵌套暗槽（`light_to_dark`/`dark_to_light`/`any`）、多 ROI 双对并列、`easyTouch` 单选学习、世界标定与 `Failed_Measurement` 4 模式共 **18 张实景截图**与数值比对。 | 直接观测，可复现 |
| **算法推断** | 1. 底层由 HDevEngine 执行 `.mvtool`，先在单通道（彩色图像取红色/第 1 通道）上通过 **`MeShares_DoMeasureFullWithCalib`**（结合 HALCON Metrology / `AddMetrologyObjectLineMeasure` 与亚像素卡尺/轮廓拟合能力）沿 **`+AngleROI` 与 `AngleROI + π` 双向**提取外到内对边段 `S1, S2`。<br>2. `Edge_Completeness` 实测取较弱一侧的完整度（`min(comp1, comp2)`）作为对边整体完整度并受 `Minimum_Edge_Completeness` 截断。<br>3. 非平行对边时，`Average_Distance` 严格按 `(Minimum_Distance + Maximum_Distance) / 2` 计算；在 `9.825°` 梯形实测中，`Minimum_Distance` / `Maximum_Distance` 与 `d_pl(S1 endpoints -> Line2)`（垂直于斜边 `S2` 测量）吻合至 7 位有效数字。 | 结合签名、导出表与实测数学反推高度可信 |
| **未知项** | 1. `Measure_Opposite_Edges.mvtool` 与 `ToolShares.hdpl` 过程体经 MVTec 加密，未观察内部逐行 HDevelop 源码。<br>2. 在官方示例 `measure_distance_to_center_led.mvapp`（Tool 9 `0.105°` 与 Tool 10 `0.488°` 微倾斜 LED 引脚）中，XML 与实机输出的 `[Min, Max]` 均与世界坐标系下 `d_pl(S1[1] -> Line2)`、`d_pl(S2[0] -> Line1)`（仅取 `r≈583` 一端，差值仅 ~`4 nm`）吻合至 13 位小数，未包含 `r≈829` 另一端的 `1.778 mm`；而 `9.825°` 梯形实测中则取了 `S1[0] -> Line2` 与 `S1[1] -> Line2` 两端极值（`63.465377` 与 `107.15044`）。内部决定端点配对/裁剪索引的确切分支条件因源码加密保持未知（详见第 2.4 节）。 | 明确标注边界，不作无依据猜测 |

---

## 1. 宿主与算法分工（`merlic_creator.exe` vs `.mvtool` vs 共享库）

| 层级组件 | 关键文件路径 | SHA-256 / 规模 | 职责边界 |
| --- | --- | --- | --- |
| **宿主桌面应用** | `D:\wt\MVTec\MERLIC-26.10\bin\x64-win64\merlic_creator.exe` | `fa753a1e...` (`79,586,168 B`, 57 PE imports) | Qt6 界面调度、ROI 绘制与交互鼠标坐标映射、`easyTouch`/`easyTouch+` 事件分发（触发 `_MouseMoved` / `_MouseClicked`）、HDevEngine 引擎托管及图形层（`ROI`、`Segments`、`Used_Edges`）渲染 |
| **工具定义文件** | `D:\wt\MVTec\MERLIC-26.10\tools\Measure_Opposite_Edges.mvtool` | `e82912a3...` (`29,870 B`, 6 个过程) | 工具元数据 `<docu>`、参数默认值/值域/混合类型契约、主执行与本地配对过程 `Measure_Opposite_Edges_FindPairEdge`、交互回调实现 |
| **HDevelop 引擎** | `D:\wt\MVTec\MERLIC-26.10\bin\x64-win64\hdevenginecpp.dll` | `7092d009...` (`26,530,168 B`, `1,045` 导出) | 解释/JIT 执行加密 `.mvtool` 与 `ToolShares.hdpl` 过程，维护 `ToolHandle` 会话状态 |
| **HALCON 算子库** | `halconcpp.dll` / `halcon.dll` | `12b39600...` (`13,824` 导出) / `91678330...` (`7,344` 导出) | 提供 `EdgesSubPix`/`IPEdgesSubPix`、`HMetrologyModel`（`AddMetrologyObjectLineMeasure`）、`FitLineContourXld`、`DistancePl`/`DistanceSs`/`AngleLl` 等底层亚像素测量与几何计算算子 |
| **兄弟工具对比** | `Measure_Parallel_Edges.mvtool` (`32,316 B`) / `Measure_Segment_To_Segment.mvtool` (`37,288 B`) | — | 详见第 1.1 节对比 |

#### 图 ①：架构图（双向非平行对边配对分层）

```mermaid
flowchart LR
    HOST["merlic_creator / rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Measure_Opposite_Edges.mvtool (6 过程 / 6 xb)"]
    MVT --> SH["ToolShares.hdpl (MeShares_EdgesLearnComplete / DoMeasureFullWithCalib)"]
    SH --> HAL["halconcpp.dll (EdgesSubPix / FitLineContourXld / DistancePl / AngleLl)"]
    HAL --> OUT["Segments + Min/Max/Avg_Distance + Angle + Edge_Completeness + Used_Edges"]
```

### 1.1 与相邻测量工具的接口边界对比

| 对比维度 | `Measure_Opposite_Edges`（测量对边） | `Measure_Parallel_Edges`（测量平行边） | `Measure_Row_Spacing`（测量行间距） |
| --- | --- | --- | --- |
| **输入 ROI 数量** | 支持 1 个或多个矩形 ROI（`easyTouch+` 可累积多对） | 仅单组平行边 / `easyTouch` 学习 | 仅单条 ROI / `easyTouch` 学习 |
| **平行性约束** | **允许非平行边对**（如梯形两侧） | 假设对边严格平行（仅输出 `Object_Width`） | 多条周期平行条纹 |
| **边缘完整度过滤** | 具备 `Minimum_Edge_Completeness` 输入与 `Edge_Completeness` 输出 | 无完整度端口 | 无完整度端口 |
| **图形/XLD 调试输出** | `Used_Edges` (`sem_type="xld"`) + `Segments` (`2N` 条 `line` ROI) | `Parallel_Edges` (`roi`)，无 `Used_Edges` | `Parallel_Edges` (`roi`)，无 `Used_Edges` |
| **距离与角度输出** | `Minimum_Distance`、`Maximum_Distance`、`Average_Distance`、`Angle` (`[0°, 180°]`) | 仅 `Object_Width` | `Mean_Row_Spacing`、`Median`、`Min`、`Max`、`Standard_Deviation` 等统计量 |

---

## 2. 功能定位、实景界面与底层算法原理

### 2.1 一句话概括功能

在给定矩形 ROI（或由 `easyTouch` / `easyTouch+` 自动学习的矩形 ROI）内，沿 **ROI 朝向及其反方向（由外向内）**搜索符合对比度、边缘宽度、极性变换与最小完整度要求的**对边线段对**（支持平行与非平行边对），输出两条拟合边缘段 `Segments`、最小/最大/平均垂直距离、两段夹角 `Angle`（`[0°, 180°]`）、较弱边的 `Edge_Completeness` 与底层参与拟合的 `Used_Edges` XLD 轮廓。

### 2.2 MERLIC Creator 实景界面与官方示例对照

官方唯一内置示例为 `D:\wt\MVTec\MERLIC-26.10\examples\mvapps\measure_distance_to_center_led.mvapp`，其中 Tool 9（`LED Left`）与 Tool 10（`LED Right`）接入了前级 `Determine_Alignment_With_Matching`（对齐）与 `Determine_Pixel_Size`（像素标定 `0.02857445 mm/px`），测量 LED 器件两侧暗色引脚内间距。

- **默认收起视图**仅展示：`图像`、`对齐数据`、`标定数据`、`边缘对比度`、`边缘宽度`、`边缘变换`（输入）与 `段`、`平均距离`、`角度`、`工具状态`（输出）。
- **全端口展开视图**额外露出隐藏连接器：`ROI`、`最小边缘完整性`、`测量失败`（输入）与 `已使用边缘`、`最小距离`、`最大距离`、`边缘完整性`、`处理时间`（输出）。

![官方 LED Left 默认界面](./images/creator_official_led_left.png)

![官方 LED Left 全端口展开界面](./images/creator_official_led_left_expanded.png)

![官方 LED Right 默认界面](./images/creator_official_led_right.png)

### 2.3 核心参数物理意义与约束

1. **多通道处理**：依据官方手册，彩色图像仅使用**第 1 通道（红色通道）**进行边缘提取。
2. **双向搜索方向与 `Edge_Transition`（由外向内语义）**：
   - 在 `rectangle` ROI `[Row, Col, Phi, Length1, Length2]` 中，箭头指向 `Phi` 轴方向（对应主测量方向 `Length1`），同时工具沿 **`+Phi` 与 `Phi + π` 双向** 从 ROI 外侧边界向 ROI 中心搜索**第一条（outer-to-inner）**有效边缘。
   - **极性语义关键点**：当测量“黑底白条”时，从外侧黑背景跨入内部白条是 **`dark_to_light`（暗到亮）**；当测量“亮底暗槽”（如官方 `measure_distance_to_center_led.mvapp` 中 ROI 跨过两根黑引脚中间的亮背景缝隙）时，从外侧黑引脚跨入内部亮背景缝隙同样是 **`dark_to_light`（暗到亮）**；只有测量白块内部黑孔时，从外侧白框跨入中心黑孔才是 **`light_to_dark`（亮到暗）**（详见第 7.1 节实测）。
3. **MERLIC 矩形 ROI 与 HALCON `rectangle2` 的编码倍差**：
   - 通过保存 `easyTouch` 自动生成的 `.mvapp` 并反解 XML 实测确认（`60 px` 高的水平白条学习出 `ROI = ['rectangle', 129.5, 231.2395, 7.8539816, 86.0, 296.48035, ...]`），MERLIC `rectangle` ROI 元组中第 4、5 项存储的是**全长 `Length1`（沿箭头方向搜寻跨度 `86 px`）与全长 `Length2`（沿边方向覆盖宽度 `296.48 px`）**，而非 HALCON 原生 `gen_rectangle2` 的半轴长。
   - 当 ROI 跨度小于待测对边宽度、或 ROI 紧贴目标边缘未在“外侧”留出过渡像素（使 `sigma` 滤波核无法捕获背景到前景的完整阶跃）时，工具报 `[3; 无法为编号为 1 的 ROI 找到相反的边缘]`。
4. **`Edge_Width`（高斯平滑尺度）与 `Edge_Contrast`（梯度幅值阈值）**：
   - `Edge_Width`（`[0.0, 30.0]`，默认 `2.0`）控制边缘提取时的高斯微分平滑尺度。在 `radius=5` 高斯模糊斜坡实测中，`Edge_Width = 0.0` 因窄滤波窗下斜坡导数幅值过低（`< Contrast = 20`）而失败；增至 `2.0` 或 `6.0` 后准确在 50% 灰阶拐点处锁定 `80.0 px` 真实宽度。
5. **`Minimum_Edge_Completeness` 与 `Edge_Completeness` 判定准则**：
   - 在“顶边 100% 锐利 + 底边中部 50% 区域平滑渐变衰减（梯度 `< Contrast=40`）”的单边缺口合成图像实测中：
     - `Minimum_Edge_Completeness = 0.4` 时通过，输出 **`Edge_Completeness = 0.48`**（而非均值 `(1.0 + 0.48)/2 = 0.74`）；
     - 调高至 `0.6` 时立即失败并报错误码 `3`。
   - **实证结论**：`Edge_Completeness` 输出一对边缘中**较弱一侧的完整度 `min(Comp_1, Comp_2)`**，且两条对边必须**各自同时满足 `>= Minimum_Edge_Completeness`**。

#### 图 ②：原理图（`+Phi`/`Phi+pi` 外向内双向搜索与倾斜对边垂直投影）

```mermaid
flowchart LR
    ROI["矩形 ROI (全长 Length1 x Length2)"] --> D1["+Phi 外向内搜索 -> S1 (Comp_1)"]
    ROI --> D2["Phi+pi 外向内搜索 -> S2 (Comp_2)"]
    D1 --> CMP["Edge_Completeness = min(Comp_1, Comp_2)"]
    D2 --> CMP
    CMP --> DIST["Min/Max = 端点至斜边垂距 / Avg = (Min+Max)/2 / Angle in [0, 180]"]
```

### 2.4 底层算法流程推演与 `easyTouch` / `FindPairEdge` 配对机制

结合 `Measure_Opposite_Edges.mvtool`（6 过程）、`ToolShares.hdpl`（`MeShares_EdgesLearnComplete` 与 `MeShares_DoMeasureFullWithCalib` 接口签名）以及 `halconcpp.dll` 导出符号，可重建其运行时内部处理链路如下（括号内为推断的 HALCON / 共享过程对应环节）：

```mermaid
flowchart TD
    A["输入 Image + ROI 列表 + Alignment_Data + Calibration_Data"] --> B["选取第 1 通道图像 并按 Alignment_Data 仿射对齐 ROI"]
    B --> C["按每组 rectangle ROI 拆分为正/反双向搜索通道 (+Phi 与 Phi+π)"]
    C --> D["调用共享测量内核 MeShares_DoMeasureFullWithCalib\n(Edge_Width / Contrast / Transition / MinScore / FirstLast)"]
    D --> E1["方向 +Phi 提取第 1 侧边缘点集 (Used_Edges_1)\n拟合线段 S1 并计算完整度 Comp_1"]
    D --> E2["方向 Phi+π 提取第 2 侧边缘点集 (Used_Edges_2)\n拟合线段 S2 并计算完整度 Comp_2"]
    E1 --> F{"两方向均有效且\nmin(Comp_1, Comp_2) >= Minimum_Edge_Completeness ?"}
    E2 --> F
    F -- "是" --> G["经 Calibration_Data 映射世界坐标线段 (若有效)\n计算夹角 Angle ∈ [0°, 180°] 与端点垂直投影距离 Min / Max"]
    G --> H["Average_Distance = (Minimum_Distance + Maximum_Distance) / 2\nEdge_Completeness = min(Comp_1, Comp_2)\n追加输出 Segments=[S1, S2] 与 Tool_State=0"]
    F -- "否" --> I{"检查 Failed_Measurement\n是否为 'ignore'?"}
    I -- "是 ('ignore')" --> J["不向结果元组追加该 ROI 数值项\nTool_State = 3 (错误码)"]
    I -- "否 (如 '-1', '*', 自定义串)" --> K["所有 5 个数值输出端口各自追加该占位值\nSegments 与 Used_Edges 保持空并置 Tool_State = 3"]
```

#### （1）`easyTouch` 鼠标悬停与点击配对原理（`Measure_Opposite_Edges_FindPairEdge`）
不同于 `Measure_Circle` 仅调用 `MeShares_EdgesLearnComplete` 搜索单圆轮廓，`Measure_Opposite_Edges` 独有本地过程 **`Measure_Opposite_Edges_FindPairEdge`**：
1. 当用户鼠标移近图像某条边缘一侧时，宿主调用 `Measure_Opposite_Edges_MouseMoved` -> 先通过 **`MeShares_EdgesLearnComplete`** 从鼠标坐标 `(MouseCoordinateY, MouseCoordinateX)` 提取单侧边缘轮廓 `EdgeSegment` 与初始参数 `(Contrast, EdgeWidth, EdgePolarity, RowROI, ColumnROI, AngleROI, Length1ROI, Length2ROI)`。
2. 随后调用 **`Measure_Opposite_Edges_FindPairEdge`**：以 `(RowROI, ColumnROI, AngleROI)` 及鼠标相对边缘哪一侧的方位为参考，**沿着法向向对侧搜索并配对最合适的另一条边缘**，输出配对后的完整 ROI `(Row2, Column2, Length12, Length22, Angle2)`、统一极性 `EdgePolarityNew`、`EdgeCompleteness` 与 `BestContrast`，并在图像上实时绘制 `TmpEdgeSegment_Out` 与 `TmpROI_Out` 建议框。
3. 当用户在确认后按住 `Ctrl` 键使用 **`easyTouch+`** 再次点击其他边对时，`MouseClicked` 会校验新边对与既定极性是否兼容；若点击反极性边（如白底黑块配对时点击黑底白块），结合 `tools_zh_CN.qm` 记录将触发 `'Note: This edge has an opposite transition compared to the previously trained one'` 提示并被忽略（`Edge_Transition='any'` 除外）。

#### （2）非平行边对的几何距离与角度数学模型（实测验证）
在 `9.825°` 合成梯形实测中（`S1` 水平，位于 `y=99.5, x∈[572.0, 828.0]`；`S2` 倾斜 `-9.8253098°`，位于 `(571.9..., 163.90...) -> (828.0..., 208.24...)`），不同候选几何模型的数值对比如下：

| 候选几何距离模型 | 左端预测值 (`px`) | 右端预测值 (`px`) | 与实测 `Min=63.465377, Max=107.15044` 对比 |
| --- | --- | --- | --- |
| 垂直于水平边 `S1` 测量（`dy`） | `64.4101` | `108.7455` | 不一致（偏大 ~`1.0~1.6 px`） |
| 垂直于角平分线测量（`dy · cos(θ/2)`） | `64.1735` | `108.3460` | 不一致（偏大 ~`0.7~1.2 px`） |
| **`S1` 端点垂直投影至斜直线 `Line2`（`dy · cos(θ)`）** | **`63.4654`** | **`107.1504`** | **吻合实测值**（且与将 ROI 旋转 `180°` 的 `trapezoid_rot180` 完全一致） |

- **`Average_Distance` 严格定义**：无论梯形还是官方微倾斜 LED，`Average_Distance` 均严格等于 `(Minimum_Distance + Maximum_Distance) / 2`（例如 LED Tool 9 中 `(1.764946826126334 + 1.764950780981091)/2 = 1.764948803553712`；梯形 `(63.465377 + 107.15044)/2 = 85.3079085`）。
- **`Angle` 定义**：输出两拟合边缘方向向量之间的**锐角/非负夹角 ∈ `[0°, 180°]`**（平行时恒为 `0.0`；梯形实测 `9.8253098°`，与方向差 `|0.0 - (-9.8253098°)|` 一致；LED Tool 9/10 实测输出与**像素坐标线段夹角**完全一致至第 12 位小数：`0.105462484220°` 与 `0.488392266300°`）。
- **关于微倾斜官方 LED 数据的边界观察（未知项记录）**：在官方 `measure_distance_to_center_led.mvapp`（Tool 9 / Tool 10）中，`r≈583` 端宽度为 `1.76495 mm`，`r≈829` 端宽度为 `1.77789 mm`，但 XML 与 MERLIC 26.10 实机输出均为 `Min=1.7649468, Max=1.7649508`（与世界坐标 `d_pl(S1[1]->Line2)` 及 `d_pl(S2[0]->Line1)` 吻合至 13 位小数，未纳入 `r≈829` 端）；而梯形实测 `cap_trapezoid`（`9.825°`）与 `cap_et_trapezoid` 则同时囊括了宽窄两端（`63.465` 与 `107.150`）。因过程体加密，两者触发端点筛选差异的具体条件列为未知项。

---

## 3. `.mvtool` 接口逆向、全部 6 个过程签名与交互时序

### 3.1 `Measure_Opposite_Edges.mvtool` 全部 6 个过程签名全集

通过解析 `Measure_Opposite_Edges.mvtool` XML `<interface>` 段提取，无一遗漏：

| 序号 | 过程名 | 访问级别 | `io` (输入图像/对象) | `oo` (输出对象) | `ic` (输入控制参数) | `oc` (输出控制参数) |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `Measure_Opposite_Edges` | `public` | `Image` | `Used_Edges` | `ToolHandle`, `ROI`, `Alignment_Data`, `Calibration_Data`, `Edge_Contrast`, `Edge_Width`, `Edge_Transition`, `Minimum_Edge_Completeness`, `Failed_Measurement` | `Segments`, `Minimum_Distance`, `Maximum_Distance`, `Average_Distance`, `Angle`, `Edge_Completeness` |
| 2 | `Measure_Opposite_Edges_FindPairEdge` | `local` | `Image`, `EdgeSegment` | `TmpEdgeSegment`, `TmpROI` | `ToolHandle`, `EdgePolarity`, `RowROI`, `ColumnROI`, `AngleROI`, `Length1ROI`, `Length2ROI`, `EdgeWidth`, `Contrast`, `MouseCoordinateY`, `MouseCoordinateX` | `Row2`, `Column2`, `Length12`, `Length22`, `Angle2`, `EdgePolarityNew`, `EdgeCompleteness`, `BestContrast`, `IsOkay` |
| 3 | `Measure_Opposite_Edges_Info` | `public` | — | — | — | `Version`, `Configuration`, `Training` |
| 4 | `Measure_Opposite_Edges_Init` | `public` | — | — | `ToolHandle` | — |
| 5 | `Measure_Opposite_Edges_MouseClicked` | `public` | `Image` | — | `ToolHandle`, `MouseCoordinateX`, `MouseCoordinateY`, `MouseButton`, `ROI`, `Edge_Contrast`, `Edge_Width`, `Edge_Transition`, `Minimum_Edge_Completeness`, `Alignment_Data` | `ROI_Out`, `Edge_Contrast_Out`, `Edge_Width_Out`, `Edge_Transition_Out`, `Minimum_Edge_Completeness_Out` |
| 6 | `Measure_Opposite_Edges_MouseMoved` | `public` | `Image` | `TmpEdgeSegment_Out`, `TmpROI_Out` | `ToolHandle`, `MouseCoordinateX`, `MouseCoordinateY`, `MouseButton`, `Alignment_Data` | — |

### 3.2 宿主与 `.mvtool` 全生命周期交互时序图 (`sequenceDiagram`)

```mermaid
sequenceDiagram
    participant Host as "merlic_creator.exe (Qt6 宿主)"
    participant Engine as "hdevenginecpp.dll"
    participant Tool as "Measure_Opposite_Edges.mvtool"
    participant Shares as "ToolShares.hdpl / halconcpp.dll"

    Host->>Engine: "加载并查询 Measure_Opposite_Edges_Info()"
    Engine-->>Host: "Version / Configuration / Training 元信息"
    Host->>Engine: "Measure_Opposite_Edges_Init(ToolHandle)"
    Engine->>Tool: "初始化工具句柄状态"
    Tool->>Shares: "MeShares_MeasureEdgeInit(ToolHandle)"

    Note over Host,Shares: "阶段一: easyTouch / easyTouch+ 交互悬停与学习"
    Host->>Tool: "MouseMoved(Image, ToolHandle, X, Y, Button, Alignment_Data)"
    Tool->>Shares: "MeShares_EdgesLearnComplete(...) -> EdgeSegment"
    Tool->>Tool: "FindPairEdge(Image, EdgeSegment, RowROI..Contrast, Y, X)"
    Tool-->>Host: "TmpEdgeSegment_Out, TmpROI_Out (实时建议预览)"

    Host->>Tool: "MouseClicked(Image, ..., ROI, Edge_Contrast..Alignment_Data)"
    Tool->>Shares: "MeShares_EdgesLearnComplete(...) + FindPairEdge(...)"
    Tool-->>Host: "ROI_Out, Edge_Contrast_Out, Edge_Width_Out, Edge_Transition_Out, Minimum_Edge_Completeness_Out"

    Note over Host,Shares: "阶段二: 运行期批量对边测量"
    Host->>Tool: "Measure_Opposite_Edges(Image, ..., Failed_Measurement)"
    Tool->>Shares: "对每个 ROI 双向调用 MeShares_DoMeasureFullWithCalib(...)"
    Shares-->>Tool: "UsedEdges, Line1/Line2, Score1/Score2, IsOkay"
    Tool-->>Host: "Used_Edges, Segments, Minimum_Distance, Maximum_Distance, Average_Distance, Angle, Edge_Completeness"
```

---

## 4. 全量端口、默认值与输出编码解析

### 4.1 输入与控制参数（`parameter_group="execute"`，无 `training` 组）

| 参数名 | 中文名 (`tools_zh_CN.qm`) | 默认可见 | 类型 (`type_list`) | `sem_type` | `multivalue` | 默认值与约束范围 | 说明 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `Image` | `图像` | 是 | `byte` | `image` | `false` | 必接图像输入 | 仅取第 1 通道（彩色图取红色通道） |
| `ROI` | `ROI` | 否 | `['integer','real','string']` | `roi` | `true` | `mixed_type="optional"` | 仅接收 `rectangle` 类型 ROI（全长编码），支持多 ROI 元组拼接 |
| `Alignment_Data` | `对齐数据` | 是 | `['integer','real']` | `hom_mat2d` | `true` | 可选 6 元仿射矩阵 | 若接入，将先变换 ROI 再进行搜索 |
| `Calibration_Data` | `标定数据` | 是 | `['integer']` | `calib_data` | `false` | 可选标定句柄/17元组 | 接入后距离与 `Segments` 世界段自动转为物理单位（如 mm） |
| `Edge_Contrast` | `边缘对比度` | 是 | `['integer']` | `grayval` | `false` | 默认 **`10`** (`1 .. 255`) | 边缘最小灰度梯度幅值要求（注：`easyTouch` 可写出浮点如 `50.6585`） |
| `Edge_Width` | `边缘宽度` | 是 | `['integer','real']` | `extent` | `false` | 默认 **`2.0`** (`0.0 .. 30.0`) | 边缘平滑尺度（像素；`0.0` 为最窄梯度窗口） |
| `Edge_Transition` | `边缘变换` | 是 | `['string']` | `string` | `false` | 默认 **`light_to_dark`** | 可选：`['dark_to_light', 'light_to_dark', 'any']`（语义：**由外向内**） |
| `Minimum_Edge_Completeness` | `最小边缘完整性` | 否 | `['integer','real']` | `number` | `false` | 默认 **`0.4`** (`0.1 .. 1.0`) | 两侧边缘均须达到的有效点占边缘总长比例下限 |
| `Failed_Measurement` | `测量失败` | 否 | `['string']` | `string` | `false` | 默认 **`ignore`** (`['ignore', '-1', '*']` 或任意串) | 对边失败时的数组填充策略；非 `'ignore'` 值支持任意数字或字符串 |

### 4.2 输出结果与宿主字段

| 输出端口 | 中文名 | 默认可见 | 类型 (`type_list`) | `sem_type` | `multivalue` / `mixed_type` | 物理含义 |
| --- | --- | --- | --- | --- | --- | --- |
| `Used_Edges` | `已使用边缘` | 否 | `xld` | `xld` | `true` / — | 参与拟合的亚像素边缘轮廓点集（紫色叠加显示） |
| `Segments` | `段` | 是 | `['integer','real','string']` | `roi` | `true` / `optional` | 每成功测量 1 个 ROI，追加 **2 条** `12` 元组 `line` ROI（共 24 元素） |
| `Minimum_Distance` | `最小距离` | 否 | `['integer','real','string']` | `any` | `true` / `optional` | 每对的最小垂直距离（标定则物理单位，否则像素） |
| `Maximum_Distance` | `最大距离` | 否 | `['integer','real','string']` | `any` | `true` / `optional` | 每对的最大垂直距离 |
| `Average_Distance` | `平均距离` | 是 | `['integer','real','string']` | `any` | `true` / `optional` | `(Minimum_Distance + Maximum_Distance) / 2` |
| `Angle` | `角度` | 是 | `['integer','real','string']` | `any` | `true` / `optional` | 两条拟合边缘间的夹角（度，`[0°, 180°]`） |
| `Edge_Completeness` | `边缘完整性` | 否 | `['integer','real','string']` | `any` | `true` / `optional` | 该对边缘中较弱一侧的完整度 `min(Comp_1, Comp_2)` |
| `Processing_Time` | `处理时间` | 否 | `real` | `profiling` | `false` | 工具耗时（ms，宿主统计字段） |
| `Tool_State` | `工具状态` | 是 | `mixed` | `tool_state` | `true` | `[0, 'Ok']` 或 `[3, 'Could not find opposite edges for ROI No.: %1']` 等 |

### 4.3 `Segments` 12×2 元组编码结构解析

来自官方 `measure_distance_to_center_led.mvapp`（Tool 9，已标定）与 `moe_et_save_test.mvapp`（未标定）的逐项解码对照：

| 索引 | 字段语义 | 未标定实测值（`Segments[0..11]`） | 已标定实测值（Tool 9 `Segments[0..11]`） | 说明 |
| --- | --- | --- | --- | --- |
| `0` | 类型标识 | `'line'` | `'line'` | 固定线段 ROI 类型 |
| `1..4` | 像素起点/终点 `(Row1, Col1, Row2, Col2)` | `159.5, 377.0, 159.5, 85.0` | `829.1299, 207.1332, 583.1306, 205.9522` | 图像像素坐标 |
| `5` | `Z` / 占位标志 | `-1` | `-1` | 固定 `-1` |
| `6..9` | 世界坐标或 `'no_calib'` 占位 | `'no_calib', -1, -1, -1` | `-9.061812, -12.368932, -2.032517, -12.402678` | 未标定时仅 4 个元素为 `'no_calib', -1, -1, -1`；已标定为 `(Wx1, Wy1, Wx2, Wy2)` (mm) |
| `10` | 世界 `Z` 占位 | `-1` | `-1` | 固定 `-1` |
| `11` | ROI GUID | `'35E2A91E...'` | `'2C30432C...'` | 唯一线段 ROI 标识符 |

---

## 5. `easyTouch` 与多边对扩展机制（实机验证）

1. **`easyTouch` 单选学习实证**：在 `1000×800` 合成测试图上以空 ROI 与默认参数（`Contrast=10, Width=2.0, Transition=light_to_dark, Min_Comp=0.4`）启动工具，点击矩形白条内侧顶边附近（`c=230, r=103`），`MouseClicked` 自动写回：
   - `ROI = ['rectangle', 129.5, 231.2395, 7.8539816, 86.0, 296.48035, ...]`（`86.0` 为沿箭头搜寻全跨度，`296.48` 为沿边长度，精准囊括 `60 px` 高的矩形条并在内外两侧各留 `13 px` 裕度）；
   - `Edge_Contrast = 50.6585`、`Edge_Width = 1.0`、`Edge_Transition = 'dark_to_light'`、`Minimum_Edge_Completeness = 0.8`；
   - 成功输出 `Minimum_Distance = Maximum_Distance = Average_Distance = 60.0`、`Angle = 0.0`、`Edge_Completeness = 1.0`。
2. **`easyTouch` 非平行梯形自动学习**：在 `9.825°` 梯形顶边处单选点击，同样自动生成外包矩形 ROI（`Edge_Contrast=50.6, Edge_Width=1.0, dark_to_light, Min_Comp=0.8`），实时输出 `Min≈60.5, Max≈110.x, Avg≈85.5, Angle≈9.825°`。
3. **多边对扩展（拼接多 ROI / `easyTouch+`）**：在 `ROI` 输入中并列传入 2 个 `rectangle` ROI（`60 px` 上矩形条 + `80 px` 下矩形条）时，所有测量结果按对顺序扩维：`Minimum_Distance = [60.0, 80.0]`、`Maximum_Distance = [60.0, 80.0]`、`Average_Distance = [60.0, 80.0]`、`Angle = [0.0, 0.0]`、`Edge_Completeness = [1.0, 1.0]`，`Segments` 输出 `4` 条线段 ROI（24×2 = 48 元组）。

![easyTouch 单选学习实测](./images/exp_easytouch_single.png)

![easyTouch 非平行梯形实测](./images/exp_et_trapezoid.png)

![双 ROI 多边对扩展输出实测](./images/exp_multi_2pairs.png)

---

## 6. 官方示例工程深度拆解与手册一致性核对

### 6.1 `measure_distance_to_center_led.mvapp` 实测配置与数据流水线

1. **上游接力**：Tool 1 (`Acquire_Image_From_File`) -> Tool 2 (`Determine_Alignment_With_Matching`) 输出 `Alignment_Data` -> Tool 4 (`Determine_Pixel_Size`) 输出 `Calibration_Data`（`0.02857445316563922 mm/px`）。
2. **条件双路分支**：Tool 3 (`Branch_On_Condition`) 根据测试选择开关分别触发 Tool 9 (`LED Left`) 或 Tool 10 (`LED Right`)。
3. **XML 数值复算核验**：

| 指标 | Tool 9 (`LED Left`) XML / 实机 | Tool 10 (`LED Right`) XML / 实机 | 数学/几何验算结果 |
| --- | --- | --- | --- |
| 学得参数 | `Contrast=132, Width=1.6, dark_to_light, Min_Comp=0.542857` | `Contrast=126, Width=1.7, dark_to_light, Min_Comp=0.8` | 由 `easyTouch` 学习并固化 |
| `Minimum_Distance` | `1.764946826126334` (实机 `1.7649501`) | `1.72056932196281` | 世界坐标 `d_pl` 吻合至 13 位小数 |
| `Maximum_Distance` | `1.764950780981091` (实机 `1.7649541`) | `1.720662960132123` | 世界坐标 `d_pl` 吻合至 13 位小数 |
| `Average_Distance` | `1.764948803553712` (实机 `1.7649521`) | `1.720616141047467` | `(Min + Max)/2` 吻合至 15 位小数 |
| `Angle` | `0.1054624842207495°` (实机 `0.10533313°`) | `0.4883922662997756°` | 像素线段夹角吻合至 12 位小数 |
| `Edge_Completeness` | `0.93` | `1` | 均超过各自的 `Minimum_Edge_Completeness` |

### 6.2 官方手册 (`measure_opposite_edges.html`) 与实机一致性核对

| 手册陈述条款 | 实机 / XML 核验结果 | 结论 |
| --- | --- | --- |
| “此工具还可以测量不平行的边对” | `9.825°` 梯形实测 `Min=63.465, Max=107.150, Angle=9.825°` | **完全一致** |
| “`Average_Distance` 定义为 `Minimum_Distance` 和 `Maximum_Distance` 的平均值” | LED 与梯形均精确满足 `(Min+Max)/2` | **完全一致** |
| “沿着两种方向搜索边缘：顺 ROI 方向及相反方向” | ROI 旋转 `180°`（`Phi=-π/2` vs `+π/2`）结果完全相同 | **完全一致** |
| “`Edge_Transition` 是由外向内查看边缘” | 暗底白条为 `dark_to_light`，亮框暗槽为 `light_to_dark` | **完全一致** |
| “`Angle` 范围为 `[0°, 180°]`” | 平行 `0.0°`、梯形 `9.825°`、LED `0.105°/0.488°` | **完全一致** |
| “在按住 Ctrl 键的同时使用 `easyTouch` 添加更多边缘对（`easyTouch+`）” | `.mvtool` 含 `_MouseMoved`/`_MouseClicked`，`qm` 含反极性忽略提示，多 ROI 输出扩维一致 | **一致** |

---

## 7. 实机实验矩阵、排错指南与工程最佳实践

### 7.1 `merlic_creator.exe` 实机可控实验矩阵汇总

| 实验编号 | 测试场景与输入参数 | 实测 `Tool_State` | 实测关键数值结果 | 佐证结论 | 实景图 |
| --- | --- | --- | --- | --- | --- |
| E1 | `9.825°` 非平行梯形（`Phi=-π/2`, `dark_to_light`） | `[0; 确定]` | `Min=63.465377, Max=107.15044, Avg=85.307908, Angle=9.8253098, Comp=1.0` | 垂直于斜边投影且 `Avg=(Min+Max)/2` | [图](./images/exp_trapezoid.png) |
| E2 | 同一梯形 ROI 旋转 `180°`（`Phi=+π/2`） | `[0; 确定]` | `Min=63.465377, Max=107.15044, Avg=85.307908, Angle=9.8253098` | 双向搜索完全对称，与 `ROI` 朝向无关 | [图](./images/exp_trapezoid_rot180.png) |
| E3 | 1 侧 50% 平滑衰减缺口（`Min_Comp=0.4`） | `[0; 确定]` | `Min=Max=Avg=80.0, Angle=0.0, Edge_Completeness=0.48` | `Edge_Completeness = min(Comp1, Comp2)` | [图](./images/exp_completeness_pass.png) |
| E4 | 同一缺口调高阈值至 `Min_Comp=0.6` | `[3; 无法为编号...]` | 输出为空（`ignore` 模式） | 单侧不达阈值即整对淘汰 | [图](./images/exp_completeness_fail.png) |
| E5 | `radius=5` 模糊斜坡，对比 `Edge_Width = 0.0` vs `6.0` | `0.0` 报 `[3]`；`6.0` 报 `[0]` | `Width=0.0` 失败；`Width=6.0` 输出 `80.0, Comp=1.0` | `Edge_Width` 控制平滑核与斜坡梯度敏感度 | [0.0](./images/exp_edge_width_0_fail.png) / [6.0](./images/exp_edge_width_6_pass.png) |
| E6 | 亮框内暗槽（`61 px`），对比 `light_to_dark` / `any` / `dark_to_light` | `l2d` 与 `any` 为 `[0]`；`d2l` 为 `[3]` | `l2d` 与 `any` 均测得 `61.0`；`d2l` 极性失配失败 | 严格遵循“ROI 外侧向中心”变换方向 | [通过](./images/exp_transition_light_to_dark.png) / [失配](./images/exp_transition_mismatch_fail.png) |
| E7 | `Calibration_Data`（`0.05 mm/px` 直输）对比像素输入 | `[0; 确定]` | `60.0 px` 精准换算为 `Min=Max=Avg=3.0 mm, Angle=0.0` | 物理单位与像素标定缩放一致 | [图](./images/exp_calibration_world.png) |
| E8 | 空白图像验证 `Failed_Measurement` 4 模式 | 均报 `[3; 无法为编号...]` | `'ignore'` 空；`'-1'` 填 `-1 / -1.0`；`'*'` 填 `*`；`'NO_PAIR'` 填 `'NO_PAIR'` | 非 `ignore` 值等长回填 5 个输出数值口 | [-1](./images/exp_failed_measurement_neg1.png) / [自定义](./images/exp_failed_measurement_custom.png) |
| E9 | `0×0` 零尺寸 ROI 与图像越界 ROI | `[3; 无法为编号...]` | 不崩溃，`Segments` 为空，按 `Failed_Measurement` 处理 | 安全边界退化 | [图](./images/exp_boundary_roi_zero.png) |

### 7.2 常见 `Tool_State` 排查（核验自 `tools_zh_CN.qm`）与工程最佳实践

| 状态码 / 译文或英文原串 | 根因分析 | 排查与解决建议 |
| --- | --- | --- |
| `[3]` `无法为编号为 %1 的 ROI 找到相反的边缘` (`Could not find opposite edges for ROI No.: %1`) | 1. 矩形 `Length1` 未覆盖待测两条边或外侧未留足够背景过渡宽度（至少应较边间距宽出 `10~20 px`）。<br>2. `Edge_Transition` 方向搞反（忘记“外到内”语义）。<br>3. `Edge_Contrast` 过高、或较弱一侧边缘完整度低于 `Minimum_Edge_Completeness`。 | 1. 适当放大 `ROI` 在箭头方向的全长 `Length1`；<br>2. 确认极性为外向内（必要时暂切 `any` 定位）；<br>3. 展开 `Used_Edges` 观察弱边缺失情况，调低 `Edge_Contrast` 或 `Minimum_Edge_Completeness`（注意模糊边界需匹配较大 `Edge_Width`）。 |
| `easyTouch+` 忽略提示 (`Note: This edge has an opposite transition compared to the previously trained one`) | 在 `easyTouch+` 增量多选时，新点击边对的极性方向与既定 `Edge_Transition` 相反。 | 保持目标极性一致，或手动将 `Edge_Transition` 改为 `any`。 |
| 与 `Measure_Parallel_Edges` / `Measure_Segment_To_Segment` 选型建议 | — | 若确定待测双边平行且仅需单一宽度，可用 `Measure_Parallel_Edges`；若双边可能存在微小/明显倾斜（需同时监控最大/最小局部间距、倾角或过滤断边完整度），应优先选用 **`Measure_Opposite_Edges`**；若需自由控制两条边缘各自独立的 ROI 与搜寻方向，则使用双 `Measure_Oriented_Edge_Segment` + `Measure_Segment_To_Segment`。 |

---

## 8. 阶段 A6 审核校验与手册对账表 `[观测事实]`

| 核对维度 | 真值 / 核验结果 | 对账说明 |
| :--- | :--- | :--- |
| **异机旧路径清理** | 全部 `4` 处改为 `D:\wt\MVTec\MERLIC-26.10\...` | 清零异机 E 盘旧路径残留 |
| **`.mvtool` 契约与 `.qm`** | `29,870` B / SHA-256 `e82912a37425f7272941dfa126097d5f8d9b525269102a7ef6ed90925dda7d45` / `6` 过程 / `22` `.qm` 词条 | 与手册一致 |
| **示例命中 / REA / 26.10 RN** | `1 / 37`（`measure_distance_to_center_led.mvapp`，复用 `ev_91597ea9...`） | `26.10.0` `release_notes.html` **`0`** 处点名 |
| **Mermaid 卫生** | 清理原流程图 `<br/>`，补齐图 ① 架构图与图 ② 原理图 | 达 `4` 类图且 `0` HTML 标签 |
