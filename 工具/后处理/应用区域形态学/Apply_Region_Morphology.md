# `Apply_Region_Morphology`（应用区域形态学）逆向分析、底层算法原理与技术说明

> **分析目标**：`merlic_creator.exe` 中的「应用区域形态学」（`Apply_Region_Morphology`）工具  
> **工具源文件**：`Apply_Region_Morphology.mvtool`（`8,455` B，SHA-256 `7f4e94aef73d8ef1469d2078483cf4215925d991be362cf842cb58d29112c506`，`file_version="1.2"`，`halcon_version="26.05.0.1"`，含 **3** 个过程：`2` `public` + `1` `access="local"`；`<xb>` 过程体加密）  
> **同族工具与对比**：灰度域形态学孪生工具 `Apply_Gray_Morphology.mvtool`（`9,182` B，SHA-256 `42c9065e056987eeae9e878a8a3de7bb0a82724abd24653077e64df094ec5242`，归属 `Preprocessing -> Filter`）  
> **官方手册**：`apply_region_morphology.html`（`Postprocessing` / `后处理`，zh-cn / en-us）与 `QuickInfo`（`Apply_region_morphology`）  
> **官方示例情况**：全部 **4** 个官方 `.mvapp` 示例均采用本工具（`classify_and_inspect_wood.mvapp`、`count_defect_clusters.mvapp`、`detect_only_scratches_with_photometric_stereo.mvapp`、`detect_scratches_on_metal.mvapp`）；本文同时结合官方示例与受控几何 `.mvapp` 执行实机像素级验算  
> **交互与渲染机制**：[`EasyTouch 交互与渲染机制深度解析`](../../../通用/EasyTouch交互与渲染机制深度解析.md)（非 EasyTouch 型：无 `_MouseMoved`/`_MouseClicked`/`_Init`/`_UpdateParams` 与离线 `Training`，且全部 5 类左侧 ROI 绘制按钮灰化禁用，强制由上游工具提供 `Regions`）

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

1. **直接观测事实**：
   - **REA 原生二进制取证（`rea@6.10.1`）**：
     - 对 `halconcpp.dll`（`6,488,952` B，PE32+ amd64，SHA-256 `12b39600f5449b17a95ddddd7a895801b6ed61886ce0e529d1d38a49bb36a4a6`，`ev_167640cdd140dce364b25907bd1199636d63a7f249112ac762f4c6a47c4c473e` `13,824` 导出）证实：明确导出 HALCON 二值区域形态学与集合算子族 **`HRegion::DilationCircle`**、**`HRegion::DilationRectangle1`**、**`HRegion::ErosionCircle`**、**`HRegion::ErosionRectangle1`**、**`HRegion::OpeningCircle`**、**`HRegion::OpeningRectangle1`**、**`HRegion::ClosingCircle`**、**`HRegion::ClosingRectangle1`**、**`HRegion::Difference`** 及 **`HRegion::Union1`**；
     - 对 `halcon.dll`（`73,696,632` B，PE32+ x86_64，SHA-256 `91678330dc0862ef23352c0ca2bee4b88b2582a0aa323c2f2355056e7eb26c61`，`ev_45ba0db256ace85741f2ca306dde7533beee1bf27ebb644c3aa08c11595b53b6`、`ev_57fdefddbb75b303d2ef181ca79e4a125a43dac5098e77a024c512386e1dd1ba` `7,344` 导出）证实：底层运行期通过行程编码（Run-Length Encoding, RLE）区域核执行 **`HRLDilation1`**、**`HRLDilation2`**、**`HRLDilationRectClip`**、**`HRLErosion1`**、**`HRLErosion2`**、**`HRLOpening`**、**`HRLOpeningRect`**、**`HRLClosing`**、**`HRLClosingRect`**、**`HRLDifference`** 与 **`HRLUnion`**。
   - **`.mvtool`、`.qm` 与 4 个官方 `.mvapp` 静态明文取证**：
     - 完整提取 `Apply_Region_Morphology.mvtool` 全部 `3` 个过程的 `<interface>` 与 `<docu>` 约束，其中内部过程 **`Apply_Region_Morphology_local`**（`access="local"`）精确暴露单区域核心封装接口 `io:(Region) -> oo:(RegionsTransformed)` + `ic:(ToolHandle, Method, Size, MaskType)`；
     - `tools_zh_CN.qm` 证实全部 `16` 条 `[Apply_Region_Morphology]` 上下文译名，包括 **`closing => 闭运算`**、**`opening => 开运算`**、**`dilation => 膨胀`**、**`erosion => 腐蚀`**、**`top_hat => 顶帽`**、**`bottom_hat => 底帽`**、**`circle => 圆形`**、**`square => 方形`**；
     - 对比 `.mvtool` 发现：`<default_value>` 声明 **`Method = closing`**（与孪生工具 `Apply_Gray_Morphology.mvtool` 默认 `opening` 不同），且 `Mask_Size` `<docu>` 取值区间为 **`0 .. 100`**（而非手册所写的 `1 .. 100`）。
   - **`merlic_creator.exe` 实机控制实验与离线 0-像素精确复算**：
     - **默认值与手册勘误实证**：加载省略参数的 `Apply_Region_Morphology` 时，Creator 界面真实默认选中 **`方法 = 闭运算`**（`closing`）、`掩码尺寸 = 3`、`掩码形状 = 圆形`（默认折叠于 `+`），直接证实官方中/英文手册“默认为开运算”系文本复制错误；
     - **`1x1` 单像素种子反推真实离散核公式（精确至 1 像素）**：
       - `Mask_Shape = square`、`Mask_Size` $= 0, 1, 2, 3$ 输出面积依次为 **`1, 9, 25, 49`** $\equiv (2S + 1)^2$（即向 HALCON `*_rectangle1` 传入奇宽边长 **`2*Mask_Size + 1`**）；
       - `Mask_Shape = circle`、`Mask_Size` $= 0, 1, 2, 3$ 输出面积依次为 **`1, 4, 12, 32`**（偶数序列！直接证实传入 HALCON `*_circle` 的是整数 `Radius = Mask_Size` 而未额外 `+ 0.5`，导致 HALCON 在半像素中心 $(0.5, 0.5)$ 上生成直径为 **`2 * Mask_Size`** 的离散偶宽圆盘）；
     - **6 种方法 `5227 px` 复合区域 0-像素误差全对齐**：在含 11-px 窄缝的双方块与 `5x5` 孤立斑点上，`circle(10)` 实测输出面积 `dilation = 9632`、`erosion = 2048`、`opening = 5034`、`closing = 5752`、`top_hat = 193`（$5227 - 5034 = 193$）、`bottom_hat = 525`（$5752 - 5227 = 525$），与 Python 离线离散集合模型偏差均严格为 **`0` 像素**；
     - **多对象元组行为与手册自相矛盾澄清**：同一 11-px 间隔双矩形若经 `united_region` 合并为单区域输入，`closing(10)` 合并为 **`5727 px`**（`bottom_hat = 525`）；若以 `individual_regions` 双元素元组输入，`closing(10)` 保持 **`[2601.0; 2601.0]`** **互不合并**（`bottom_hat = [0.0; 0.0]`）；
     - **越界行为双实证**：`Mask_Size = 150`（`square`）不钳位也不报错，真实按 $301 \times 301$ 核膨胀出 **`155,638 px`**（与理论计算 `0` 误差）；`Mask_Size = -5` 直接透传至 HALCON 引发 **`[100; HDevEngine 异常: ...]`**。
2. **算法级推断**：
   - 基于 `Apply_Region_Morphology_local` 的单一 `Region` 接口、`halconcpp.dll` 导出符及 `1x1` 核面积精确对齐，推断主过程在判断空区域/多区域元组后逐项调用 `Apply_Region_Morphology_local`，再依据 `MaskType` (`'circle'` vs `'square'`) 与 `Method` 分别派发至 `dilation_circle(R, Size)` / `dilation_rectangle1(R, 2*Size+1, 2*Size+1)` 家族算子；其中 `'top_hat'` 由 `difference(R, opening)` 实现、`'bottom_hat'` 由 `difference(closing, R)` 实现（由于底层对每个区域元组元素独立调用 `_local` 或数组映射，不会跨越元组元素边界执行 `union1`）。
3. **未观测 / 未知项**：
   - `.mvtool` `<xb>` 过程体加密且本次未挂接 Frida 运行期 `HLICallProcedure`：因此 `Mask_Size = 0` 是直接由 `if (Size == 0)` 短路拷贝原区域还是交由 HALCON 1x1 核处理（注意 `dilation_rectangle1(..., 1, 1)` 与短路结果同为 `1 px`）、以及 `Apply_Region_Morphology_local` 内部遍历多层区域元组时的循环组织细节，保留为未直接观测项。

---

## 1. 宿主与算法分工（`merlic_creator.exe` vs `.mvtool` vs HALCON RLE 内核）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层（UI 与区域叠加渲染）** | `merlic_creator.exe`（Qt6 + `hdevenginecpp.dll`） | 1. 启动时调用 `Apply_Region_Morphology_Info()` 解析端口折叠配置：顶部默认显示 **`图像`**（可空）、**`区域`**、**`方法`**（实测默认 **`闭运算`**）、**`掩码尺寸`**（默认 `3`，UI 滑块区间 `0..100`），把 **`掩码形状`**（默认 `圆形`）与 **`触发器`** 折叠于顶部 `+`；底部默认显示 **`已转换区域`**、**`工具状态`**、**`默认触发器`**，把 **`处理时间`** 折叠于底部 `+`；<br>2. 强制禁用左侧 5 类手动 ROI 绘制按钮（工具不从 ROI 创建区域，仅接收上游区域对象）；<br>3. 在画布叠加层用定义好的“区域输入”高亮描边（默认红色细框）标出原始 `Regions` 边界，同时用半透明实心填充（默认绿色）渲染结果 `Transformed_Regions`，直观对照形态变化；若未连接 `Image`，画布自动以纯黑画布承载区域渲染。 |
| **工具逻辑层** | `Apply_Region_Morphology.mvtool`（`8,455` B，3 过程） | 主过程 `Apply_Region_Morphology` 校验工具句柄与参数，针对输入 `Regions` 委派内部过程 **`Apply_Region_Morphology_local`** 完成 6 种形态学方法与两种结构元形状的离散参数映射与差集计算；无 `_Init`/`_UpdateParams`/`_MouseMoved`/`Training` 回调。 |
| **HALCON RLE 算子内核层** | `halconcpp.dll`、`halcon.dll` | 将二值 `HRegion` 表示为按行扫描排序的游程表（Run-Length Encoding, `(row, col_start, col_end)`），经 `HRLDilation*`、`HRLErosion*`、`HRLOpening*`、`HRLClosing*` 及 `HRLDifference` 在整数行程区间上完成高速几何集合运算，典型复杂度仅与边界行程数线性相关而与图像全像素数近似无关（`51x51` 耗时 `~0.26–0.33 ms`，即使 `Mask_Size=150` 的 $301\times 301$ 超大矩形膨胀实测亦仅 **`0.275 ms`**！）。 |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe (Qt6 UI)"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Apply_Region_Morphology.mvtool (3p)"]
    Tool --> Loc["local: Apply_Region_Morphology_local"]
    Loc --> HCpp["halconcpp.dll (Dilation/Erosion/Opening/Closing/Difference)"]
```

---

## 2. 功能定位、实景界面与底层核心算法原理

### 2.1 一句话概括功能
**对上游工具传入的二值像素区域 `Regions`（支持单个区域或多对象区域数组，按对象逐个处理而不跨对象合并）施加 6 种经典数学形态学滤镜（膨胀、腐蚀、开运算、闭运算、顶帽、底帽），结构元素可选离散圆盘（直径 `2*Mask_Size`）或奇宽正方形（边长 `2*Mask_Size + 1`），用于去除孤立毛刺/噪点、桥接断裂裂纹、填充内部孔洞或孤立提取微小缺陷与间隙，输出滤波后的新区域 `Transformed_Regions`。**

#### 图 ②：6 种区域形态学与两种离散核公式原理图

```mermaid
flowchart LR
    Reg["输入 Regions (逐对象独立)"] --> K{"Mask_Shape"}
    K -- "circle (偶宽直径 2*S)" --> Op["dilation / erosion / opening / closing"]
    K -- "square (奇宽边长 2*S+1)" --> Op
    Op --> TH["top_hat = R - opening"]
    Op --> BH["bottom_hat = closing - R"]
```

### 2.2 MERLIC Creator 实景界面（默认态 vs 官方示例实战）

#### 图 1：Creator 默认折叠态（证明默认 `Method = 闭运算`）与官方示例 `count_defect_clusters.mvapp`

![Apply_Region_Morphology 默认态：方法=闭运算、掩码尺寸=3、掩码形状折叠于+、左侧ROI绘图全禁用](./images/creator_arm_default.png)

![官方示例 count_defect_clusters.mvapp 中的 Close Defect Clusters：先 Transform_Regions(union) 合并再闭运算(74)最后 separate](./images/official_count_defect_clusters.png)

由实机截图可直观捕捉两项关键结构事实：
1. **真实默认态（`creator_arm_default.png`）**：
   - 顶部默认露出的参数为 `图像`、`区域`、**`方法 = 闭运算`**、**`掩码尺寸 = 3`**，`掩码形状` 藏于 `+` 内；
   - 左侧 5 个 ROI 绘制工具全部灰显禁用；未连 `Regions` 时静默输出空区域与 `[0; 确定]`（耗时 `0.22 毫秒`）。
2. **官方示例 `count_defect_clusters.mvapp` 的架构启示（`official_count_defect_clusters.png`）**：
   - MVTec 官方工程师在工具流 `[78] -> [79] -> [80]` 中专门编写了三连跳：**`Transform_Regions (Unite Defect Clusters, Method=union)` $\to$ `Apply_Region_Morphology (Close Defect Clusters, Method=closing, Mask_Size=74)` $\to$ `Transform_Regions (Separate Clusters, Method=separate)`**。
   - **为什么要先 `union` 再 `closing`？** 正因为 `Apply_Region_Morphology` 对区域元组**逐元素独立运行**——若上游 `Evaluate_Defect_Clusters` 传来多个独立缺陷区域对象，直接做 `closing` 完全无法把临近缺陷粘连聚团！必须先通过 `union` 将多个区域压合进**同一个 `HRegion`**，再由 `closing(74)` 桥接邻近斑点，最后再用 `separate` 拆分为互不连通的聚团连通域。

---

### 2.3 底层核心算法原理（1）：数学形态学集合代数与 6 种 `Method` 统一机理

设输入离散二维前景区域（单连通域或同一 `HRegion` 内的多连通分量像素坐标集合）为 $R \subset \mathbb{Z}^2$，离散结构元素（Structuring Element, SE）为原点对齐的对称点集 $B \subset \mathbb{Z}^2$，记点集平移 $B_x = \{x + b \mid b \in B\}$、反射 $\check{B} = \{-b \mid b \in B\}$。由于 `circle` 与 `square` 均关于中心对称（实机 `opening/closing` 对偶数直径圆盘亦通过零偏移对齐保持包含关系），6 种方法构成完备的**二值格形态学（Binary Lattice Morphology）**运算族：

| `Method`（中文 / 英文） | 集合代数精确定义 | 格论性质与几何效果 |
| :--- | :--- | :--- |
| **`dilation`**（膨胀） | $R \oplus B = \{x \in \mathbb{Z}^2 \mid (\check{B})_x \cap R \ne \emptyset\} = \bigcup_{r \in R} B_r$ | **广延性**（$R \subseteq R \oplus B$）：只要结构元与原区域至少共享 `1` 个像素，参考点即置入输出；外边界按核半径向外扩张，窄于核直径的裂缝会被桥接融合。 |
| **`erosion`**（腐蚀） | $R \ominus B = \{x \in \mathbb{Z}^2 \mid B_x \subseteq R\} = \bigcap_{b \in B} R_{-b}$ | **反广延性**（$R \ominus B \subseteq R$）：仅当平移后整个结构元**完全落入** $R$ 内部时参考点才保留；细小凸起或小于核直径的孤立斑点被彻底抹除。 |
| **`opening`**（开运算） | $R \circ B = (R \ominus B) \oplus B$ | **平滑外轮廓、去噪除刺**：先腐蚀（清掉小孤岛与毛刺）再膨胀（把主体恢复回近似原尺度），满足反广延（$R \circ B \subseteq R$）与**幂等性**（$(R \circ B) \circ B = R \circ B$）。 |
| **`closing`**（闭运算，**默认**） | $R \bullet B = (R \oplus B) \ominus B$ | **填孔补缝、同区域桥接**：先膨胀（填平小孔与窄沟壑）再腐蚀（将外边缘收缩回近似原尺度），满足广延性（$R \subseteq R \bullet B$）与幂等性；与开运算构成对偶关系 $(R \bullet B)^c = R^c \circ \check{B}$。 |
| **`top_hat`**（顶帽） | $\operatorname{TH}(R) = R \setminus (R \circ B)$ | **白顶帽集合残差**：精确提取“在开运算中被剃除掉的局部小突起、细线与孤立微斑点”，对提取过孔缺陷或划痕毛刺极为有效。 |
| **`bottom_hat`**（底帽） | $\operatorname{BH}(R) = (R \bullet B) \setminus R$ | **黑底帽集合残差**：精确提取“被闭运算新填充进去的内部小孔洞与块间窄桥接带”。 |

---

### 2.4 底层核心算法原理（2）：`Mask_Shape` 离散结构元构造与 `circle` 半像素偶宽奥秘

对照第 7 节 `1x1` 单像素种子实机面积实测，揭示出官方手册**未明写但对像素计数至关重要**的离散化核心差异：

1. **`square`（方形）$\implies$ 严格奇宽矩形核 `*_rectangle1(..., 2*S + 1, 2*S + 1)`**：
   - 虽然手册描述“`Mask_Size` 为正方形边长的 `1/2`”，在像素栅格上为保证存在唯一中心像素，底层构造成关于原点 $(0,0)$ 绝对对称的离散正方形：
     $$B_{\text{square}}(S) = \{(dr, dc) \in \mathbb{Z}^2 \mid |dr| \le S,\; |dc| \le S\}, \qquad |B_{\text{square}}(S)| = (2S + 1)^2$$
   - 实测 `1x1` 种子在 $S=0, 1, 2, 3$ 下输出面积 **`1, 9, 25, 49`**，即使超限 $S=150$（$301 \times 301$ 核）实测 **`155,638 px`** 仍与公式零误差吻合。

2. **`circle`（圆形）$\implies$ 整数半径无 `+0.5` 偏移的偶宽半像素圆盘 `*_circle(..., S)`**：
   - HALCON 原生 `gen_circle` / `dilation_circle(..., Radius)` 的经典惯例是：当传入 `k + 0.5`（如 `1.5, 2.5, 3.5`）时生成奇宽中心像素对称圆盘（面积 `5, 13, 29`）；**而当直接传入精确整数 `Radius = S`（$S \ge 1$）时，HALCON 将圆心落在像素格交叉点 $(0.5, 0.5)$ 上，构造直径为 $2S$（偶宽！）的圆盘**：
     $$B_{\text{circle}}(S) = \{(i + 0.5,\; j + 0.5) \mid i, j \in \{-S, \dots, S-1\},\; (i + 0.5)^2 + (j + 0.5)^2 \le S^2\}$$
   - **实机惊人吻合**：`1x1` 种子在 $S=0, 1, 2, 3$ 下实测面积精确输出 **`1, 4, 12, 32`**（全为偶数序列！），与上式在 $S=1(2\times 2=4)$、$S=2(12)$、$S=3(32)$ 完全相等；且在 `S=10`（直径 $20$）下对 $51\times 51$ 方块腐蚀得到 $32\times 32 = 1024$ 像素（两块 $2048$ 像素），而非奇宽核 $21$ 所对应的 $31\times 31 = 961$ 像素。这直接证实 **`Apply_Region_Morphology_local` 将用户整数 `Mask_Size` 原封不动作为实型半径透传给了 HALCON `*_circle` 算子**（$S=0$ 时退化为恒等 `1x1`）。

---

### 2.5 底层核心算法原理（3）：HALCON RLE 行程编码高速加速机制

从 `halcon.dll`（`ev_57fdefdd...`）导出的核心函数名前缀 **`HRL*`**（`HRLDilation1/2/RectClip`、`HRLErosion1/2`、`HRLOpening/Rect`、`HRLClosing/Rect`、`HRLDifference`）可见，HALCON 不像普通图像滤波那样在二维 `byte` 阵上逐像素做嵌套矩阵卷积，而是基于 **行程编码（Run-Length Encoding, RLE）**：
1. **RLE 压缩表示**：每个 `HRegion` 存储为按行号升序排列的四字节整数行程三元组 `(r, cb, ce)`（即第 `r` 行从列 `cb` 到 `ce` 的连续前景段）。
2. **矩形核 $O(1)$ 可分离扫描**：对于 `square`（`HRLDilationRectClip` / `HRLOpeningRect` / `HRLClosingRect`），水平膨胀只需将每条行程端点扩展为 `[cb - S, ce + S]` 并按有序区间合并；垂直方向滑窗合并仅需 $O(\text{RunCount})$ 次扫描——因此 **即使核宽高达 $301 \times 301$（`Mask_Size = 150`），实机全图运行时间依然仅 `0.275 ms`**！
3. **圆盘按行弦长切片**：对于 `circle`（`HRLDilation1/2` / `HRLOpening` / `HRLClosing`），结构元本身预拆分为有限条水平弦行程 $[\Delta r, -\Delta c(r), +\Delta c(r)]$，原区域每一条行程只需对圆盘的少量行切片做水平延伸与排序归并（`HRLUnion`）。

---

### 2.6 端到端内部执行流程图 (`flowchart TD`)

```mermaid
flowchart TD
    INFO["Apply_Region_Morphology_Info() 向 Creator 宣告\n默认隐藏 Mask_Shape 与 Processing_Time, 禁用全 5 类手动 ROI 绘图, 无 easyTouch"]
    IN["接收 Image(可选), Regions(0..N 个 HRegion), Method(默认 closing), Mask_Size(默认 3), Mask_Shape(默认 circle)"]
    CHK_SZ{"Mask_Size < 0 ?"}
    ERR_SZ["透传至 HALCON 抛出异常\nTool_State = [100; HDevEngine 异常: ...]"]
    CHK_EMPTY{"Regions 为空?"}
    RET_EMPTY["安全返回空 Transformed_Regions, Tool_State = [0; 确定]"]
    LOOP["对 Regions 中的每个独立 HRegion 对象调用 Apply_Region_Morphology_local\n(不跨越元组边界做 union1)"]
    ZERO_SZ{"Mask_Size == 0 ?"}
    ID_OP["直接输出原 Region (1x1 恒等变换)"]
    SHAPE{"Mask_Shape ?"}
    SQ["方形核: 映射为边长 2*Mask_Size + 1\n调用 *_rectangle1 (HRL*Rect 引擎)"]
    CI["圆形核: 直接传入整数半径 Radius = Mask_Size\n调用 *_circle (半像素偶宽圆盘 2*Mask_Size, HRL* 引擎)"]
    DISPATCH["按 Method 派发:\ndilation / erosion / opening / closing / top_hat(R \\ open) / bottom_hat(close \\ R)"]
    OUT["输出 Transformed_Regions 与 Processing_Time\n若 Image 未连接则画布以纯黑背景渲染绿色区域"]

    INFO --> IN --> CHK_SZ
    CHK_SZ -- "是 (如 -5)" --> ERR_SZ
    CHK_SZ -- "否 (>= 0)" --> CHK_EMPTY
    CHK_EMPTY -- "是" --> RET_EMPTY
    CHK_EMPTY -- "否" --> LOOP --> ZERO_SZ
    ZERO_SZ -- "是" --> ID_OP --> OUT
    ZERO_SZ -- "否 (> 0)" --> SHAPE
    SHAPE -- "square" --> SQ --> DISPATCH --> OUT
    SHAPE -- "circle" --> CI --> DISPATCH --> OUT
```

---

## 3. `.mvtool` 过程签名、全量端口矩阵与生命周期时序图

### 3.1 `Apply_Region_Morphology.mvtool` 全部 3 个过程签名（`8,455` B）

| # | 过程名 | `access` | 精确参数签名（`io` / `ic` → `oo` / `oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Apply_Region_Morphology` | `public` | `io:(Image, Regions)` `ic:(ToolHandle, Method, Mask_Size, Mask_Shape)` → `oo:(Transformed_Regions)` | **主流程入口**：管理整体参数、工具状态与多区域遍历分发，调用内部核心变换过程。 |
| 2 | `Apply_Region_Morphology_Info` | `public` | `∅` → `oc:(Version, Configuration, Training)` | **UI/端口元信息**：向 Creator 宣告折叠 `Mask_Shape` / `Processing_Time`、禁用 ROI 工具与 `Training`。 |
| 3 | `Apply_Region_Morphology_local` | **`local`** | `io:(Region)` `ic:(ToolHandle, Method, Size, MaskType)` → `oo:(RegionsTransformed)` | **核心 RLE 形态学引擎封装**：将 `Method`、`Size`、`MaskType` 映射至对应 HALCON 区域形态学/差集算子。 |

> **与灰度形态学工具 `Apply_Gray_Morphology.mvtool`（`9,182` B）核心对照**：
> - `Apply_Gray_Morphology` 仅含 `2` 个过程（无 `_local`），作用在灰度图 `Image`（`byte` / `uint2`）并支持 `ROI` 与 `Alignment_Data`；其 `Method` 默认 **`opening`**（多出 `gray_value_range`），`Mask_Shape` 支持 `rectangle` / `rhombus` / `octagon` 且额外含 `Mask_Aspect_Ratio`（实数半径 `Mask_Radius`）；
> - `Apply_Region_Morphology` 无 `ROI`/`Alignment_Data`（区域自带像素坐标），作用在已提取的二值区域 `Regions` 上，`<default_value>` 为 **`closing`**，`Mask_Size` 为整数，`Mask_Shape` 仅支持 `circle` / `square`。

### 3.2 输入参数、隐藏端口与输出契约表

| 区域与默认状态 | 端口名（中 / 英） | `sem_type` & XML 属性 | 默认值 / `<docu>` 约束 | 实测语义与注意要点 |
| :--- | :--- | :--- | :--- | :--- |
| **顶部默认可见** | `Image`（图像） | `image` (`byte`, `multichannel="false"`) | 可空（Optional） | 仅作视觉叠加背景；断开连接不影响计算（`exp_boundary_no_image.png` 实测正常计算，背景变黑）。 |
| **顶部默认可见** | `Regions`（区域） | `region` (`multivalue="optional"`) | 必须由上游提供 | 仅支持连接单一上游工具；支持单区域或多元组区域数组，各数组元素互不合并。 |
| **顶部默认可见** | `Method`（方法） | `string` (`opening`/`closing`/`dilation`/`erosion`/`top_hat`/`bottom_hat`) | **真实默认 `closing`**（闭运算） | **注意官方手册误写为 `opening`**；实际加载默认就是 `closing`。 |
| **顶部默认可见** | `Mask_Size`（掩码尺寸） | `integer` (`value_min="0"`, `value_max="100"`) | 默认 **`3`** | `0` 为 1x1 恒等；`>100` 经 MVApp/连线注入不被截断（`150` 实测生效）；`<0` 引发 `Tool_State=100` 异常。 |
| **顶部 `+` 默认隐藏** | `Mask_Shape`（掩码形状） | `string` (`circle` / `square`) | 默认 **`circle`**（圆形） | `circle` 构造偶宽 $2S$ 半像素圆盘；`square` 构造奇宽 $(2S+1)\times(2S+1)$ 正方形核。 |
| **顶部 `+` 默认隐藏** | `Trigger_`（触发器） | `TriggerParameter` (`input`) | 未连接 | 用于显式同步前序工具触发时机。 |
| **底部默认可见** | `Transformed_Regions`（已转换区域） | `region` (`multivalue="optional"`) | 区域结果 | 输出与输入同维度/同基数的变换后区域对象。 |
| **底部默认可见** | `Tool_State` / `Default_Trigger` | 宿主字段 / 输出触发 | `[0; 确定]` / 触发脉冲 | 正常及空区域返回 `[0; 确定]`；负 `Mask_Size` 报错 `[100; HDevEngine 异常: ...]`。 |
| **底部 `+` 默认隐藏** | `Processing_Time`（处理时间） | 宿主字段（`profiling`） | 毫秒（实测 `0.19 - 0.33 ms`） | RLE 加速下即使 `Mask_Size = 150` 也仅耗 **`0.275 ms`**。 |

### 3.3 生命周期与区域过滤调用时序图 (`sequenceDiagram`)

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者 / 上游分割工具
    participant Creator as merlic_creator.exe (Qt6 + HDevEngine)
    participant Main as Apply_Region_Morphology.mvtool
    participant Sub as Apply_Region_Morphology_local
    participant HAL as halcon.dll (HRL* RLE 引擎)

    Creator->>Main: Apply_Region_Morphology_Info()
    Main-->>Creator: 声明默认 Method=closing, 折叠 Mask_Shape / Processing_Time, 禁用 ROI 工具

    User->>Creator: 连接上游 Regions (以及可选 Image) 并选择 Method / Mask_Size / Mask_Shape
    loop 实时修改或每帧运行
        Creator->>Main: Apply_Region_Morphology(Image, Regions, ToolHandle, Method, Mask_Size, Mask_Shape)
        Main->>Main: 检查参数与区域对象
        Main->>Sub: 逐区域调用 _local(Region, ToolHandle, Method, Size, MaskType)
        alt MaskType == "square"
            Sub->>HAL: *_rectangle1(..., 2*Size + 1, 2*Size + 1) (HRL*Rect 行程扫描)
        else MaskType == "circle"
            Sub->>HAL: *_circle(..., Size) (偶宽半像素圆盘 2*Size)
        end
        opt top_hat 或 bottom_hat
            Sub->>HAL: HRLDifference(Region, Opening) 或 (Closing, Region)
        end
        HAL-->>Sub: RegionsTransformed
        Sub-->>Main: 返回单对象变换区域
        Main-->>Creator: Transformed_Regions, Tool_State, Processing_Time
        Creator-->>User: 画布绘制红色输入边线 + 绿色转换填充区 (无 Image 则黑底显示)
    end
```

---

## 4. 非 `easyTouch`、双色对比渲染与区域元组隔离语义

1. **无 EasyTouch 与全禁用 ROI 栏**：因形态学滤镜本身不具备可手动框选的参数几何形状，`Apply_Region_Morphology` 在工具栏中完全灰化所有 5 个 ROI 图标（图 1 上 `creator_arm_default.png`），既不响应鼠标点击、也不承载任何 ROI 世界坐标转换——区域在图像像素栅格上的离散坐标由上游分割或 `Convert_ROI_to_Region` 直接保持传递。
2. **输入 vs 输出双色视觉渲染语义**：选中 `Apply_Region_Morphology` 时，Creator 在画布中同时绘制两层叠加图层——以“区域输入”颜色（默认红色 1 px 轮廓）标出未变换前的输入 `Regions` 边界，并以半透明绿色实心区域标出输出 `Transformed_Regions`（见第 7 节 `exp_method_erosion.png`、`exp_method_top_hat.png` 与 `exp_method_bottom_hat.png`，能肉眼即时辨别被腐蚀缩进的内边界或被底帽提取出的红色外框间桥接条带）。
3. **核心易错点——多连通区域打包 vs 多对象区域数组（元组）**：
   - 在 MERLIC 中，许多工具（如 `Evaluate_Regions`、`Convert_ROI_to_Region(..., individual_regions)`、`Transform_Regions(..., separate)`）输出的 `Regions` 是一个包含多个独立 `HRegion` 的**区域对象数组（Tuple / Multi-value Region）**；
   - `Apply_Region_Morphology` 严格**按对象逐个运行**（见第 7 节 Exp 3：`[2601.0; 2601.0]` 保持 `2` 个对象完全不融合），**绝不**在不同元组元素之间跨对象执行膨胀粘连或闭运算合并。

---

## 5. 官方示例参数透视与 Python 离散形态学 0-像素对齐验证

### 5.1 全部 4 个官方 `.mvapp` 示例实参配置提取
| 官方示例 `.mvapp` | 工具命名 / ID | 上游区域来源 | `Method` | `Mask_Size` | `Mask_Shape` | 典型工程意图 |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **`classify_and_inspect_wood.mvapp`** | `Transform borders` (`70`) | `Transform_Regions` (`69`) | `dilation` | `3` | `circle` (隐藏) | 轻度外扩木板缺陷边界区域以完整包络异常区再交由 `Evaluate_Regions` 评估。 |
| **`count_defect_clusters.mvapp`** | `Close Defect Clusters` (`79`) | `Transform_Regions (union)` (`78`) | `closing` | **`74`** | `circle` (隐藏) | **经典聚团范式**：先用 `union` 把分散斑点合并入单个区域，再用大半径 `closing(74)` 把相距近的零散微孔连成缺陷群，最后 `separate` 拆分数群。 |
| **`detect_only_scratches_with_photometric_stereo.mvapp`** | `Emphasize Scratch for Frontend` (`7`) | `Detect_Scratches.Scratches_Regions` (`6`) | `dilation` | `10` | `circle` (**显式**) | 未连接 `Image`，纯粹将细小划痕膨胀变粗 `10 px` 以便前端画面高亮展示。 |
| **`detect_scratches_on_metal.mvapp`** | (`91`) / `Dilation` (`95`) | `Detect_Scratches` / `Transform_Regions` | `dilation` | `25` / `3` | `circle` (隐藏) | 级联用于先大尺度合并邻近划痕带（`25`），再二次细膨胀（`3`）。 |

### 5.2 离线 Python 离散模型与 `merlic_creator.exe` 实测面积 0-像素全对齐（`verify_arm_math.py`）
以 Python `numpy` + `scipy.ndimage` 对本文构造的 `1x1` 种子及 `5227 px` 复合几何体（两块 $51\times 51 = 2601$ 方块间距 `11 px` + 右侧 $5\times 5 = 25$ 孤立斑点）执行离线复算，实测与离线公式对比完全零误差：

| 实验验算组 | 构造结构元公式（Python） | Python 理论像素面积 | Creator 实测 `Evaluate_Regions` 面积 | 像素误差 |
| :--- | :--- | :---: | :---: | :---: |
| **`1x1` 种子 $\oplus$ `square(0,1,2,3)`** | $(2S+1)\times(2S+1)$ 奇宽方阵 | `1 / 9 / 25 / 49` | **`1.0 / 9.0 / 25.0 / 49.0`** | **`0 px`** |
| **`1x1` 种子 $\oplus$ `circle(0,1,2,3)`** | $(i+0.5)^2 + (j+0.5)^2 \le S^2$（$S\ge 1$ 偶宽圆盘） | `1 / 4 / 12 / 32` | **`1.0 / 4.0 / 12.0 / 32.0`** | **`0 px`** |
| **复合 `5227 px` $\oplus$ `circle(10)`** | `dilation`（`20x20` 偶宽圆盘） | `9632` | **`9632.0`** | **`0 px`** |
| **复合 `5227 px` $\ominus$ `circle(10)`** | `erosion`（$32^2 \times 2 = 2048$，$5\times 5$ 消失） | `2048` | **`2048.0`** | **`0 px`** |
| **复合 `5227 px` $\circ$ `circle(10)`** | `opening`（$(R\ominus B)\oplus B$ 零偏移） | `5034` | **`5034.0`** | **`0 px`** |
| **复合 `5227 px` $\bullet$ `circle(10)`** | `closing`（$(R\oplus B)\ominus B$ 桥接 11px 缝） | `5752` | **`5752.0`** | **`0 px`** |
| **复合 `5227 px` `top_hat` (`circle(10)`)** | $R \setminus \text{opening}(R)$（$5227 - 5034$） | `193` | **`193.0`** | **`0 px`** |
| **复合 `5227 px` `bottom_hat` (`circle(10)`)** | $\text{closing}(R) \setminus R$（$5752 - 5227$） | `525` | **`525.0`** | **`0 px`** |
| **超限 `Mask_Size=150` (`square`) 膨胀** | $(2\cdot 150 + 1) = 301\times 301$ 全额膨胀 | `155638` | **`155638.0`** | **`0 px`** |

---

## 6. 实证结论汇总与官方手册核对清单

| 核对维度 | 官方手册（`apply_region_morphology.html`）描述 | `.mvtool` / 二进制 / 实机数学核验结论 |
| :--- | :--- | :--- |
| **`Method` 默认值（文档 Bug）** | 中文第 359 行：**“默认情况下，会选择‘开运算’作为‘方法’”**<br>英文第 359 行：*"As a default, '**opening**' is selected as 'Method'."* | **重大文档错误（与实际相反）**：`.mvtool` 原生 `<default_value>` 与 `merlic_creator.exe` 真实默认选中均为 **`closing`（闭运算）**（手册误自灰度版 `Apply_Gray_Morphology` 复制未改）。 |
| **`Mask_Size` 最小值** | 声称 *"其中 `1` 表示小尺寸滤镜，`100` 表示大尺寸滤镜"* | **补充实证**：`.mvtool` 定义 `value_min="0"`，允许传入 **`0`**（实测 `1x1` 与复合区域均表现为 1x1 **恒等无操作**且 `[0; 确定]`）。 |
| **`Mask_Size` 上限 `100` 与负数** | UI 滑块范围 `1..100`（未说明越界处理） | **补充实证**：通过 MVApp/参数连线传入 **`150` 不会被截断或报错**，真实按 `301x301` 执行（`155638 px`）；但传入 **`-5`** **没有防御钳位**，直接导致 `[100; HDevEngine 异常: ...]`。 |
| **`circle` 与 `square` 像素度量** | 仅称圆形为“半径”、方形为“边长的 1/2” | **关键离散差异实证**：`square(S)` 为奇宽 **`2*S + 1`**；而 `circle(S)` 直接把整数 `S` 传入 HALCON `*_circle`，构造出直径 **`2*S`** 的**偶宽**半像素圆盘（`S=1,2,3` 对应 `4,12,32` 像素，而非奇宽圆盘 `5,13,29`）。 |
| **“闭运算是否合并区域”两句自相矛盾** | 第 458 行（闭运算）：*“所有闭运算变体都有一个共同的属性，即**不合并单独的区域**，但会保留单独的对象”*<br>第 502 行（底帽）：*“与在某些情况下**合并区域**的‘闭运算’不同...”* | **完整合理解析**：两者分别对应不同对象层级——对于同一 `HRegion` 内的**多个不连通像素块**（`united_region`），`closing` 会将其桥接融合（`5727 px`, `bottom_hat = 525 px`）；而对于多元素**区域元组数组**（`individual_regions`），本工具逐项独立处理而不合并对象（`[2601.0; 2601.0]`, `bottom_hat = [0.0; 0.0]`）。 |
| **无 `Image` 连接** | 称若未连接图像则背景为黑色 | **实测完全一致**：正常完成区域运算（`[0; 确定]`），画布以纯黑渲染绿色输出区。 |

---

## 7. 实机实验矩阵、排错指南与工程最佳实践

### 7.1 `merlic_creator.exe` 实机对照实验矩阵

#### （1）6 种 `Method` + `Mask_Shape` 结构元对照（基准输入 `5227 px`，`Mask_Size = 10`）

| 实验方法 / 形状 | 实测输出面积 (`Evaluate_Regions`) | 实测耗时 & 状态 | 核心现象解析 |
| :--- | :---: | :---: | :--- |
| **`dilation` (`circle`)** | **`9632.0`** (`1` 个联合区域) | `0.261 ms`<br>`[0; 确定]` | 两方块跨 `11 px` 缝隙融合成圆角长条，右侧 `5x5` 斑点显著放大。 |
| **`dilation` (`square`)** | 直角方形扩张 | `0.275 ms`<br>`[0; 确定]` | 四周呈现锐利 `90°` 直角轮廓（核为 $21 \times 21$ 方阵）。 |
| **`erosion` (`circle`)** | **`2048.0`** ($32^2 \times 2$) | `0.280 ms`<br>`[0; 确定]` | 双方块各内缩至 `32x32`（偶宽核直径 `20`），`5x5` 小斑点完全消失。 |
| **`opening` (`circle`)** | **`5034.0`** (`5227 - 193`) | `0.292 ms`<br>`[0; 确定]` | `5x5` 斑点彻底清除，大方块主体保持尺度且四角平滑圆润（`Mask_Shape` 展开可见）。 |
| **`closing` (`circle`，默认)** | **`5752.0`** (`5227 + 525`) | `0.276 ms`<br>`[0; 确定]` | 精确填满 `11 px` 间隙将两方块合二为一，同时原封保留 `5x5` 小斑点。 |
| **`top_hat` (`circle`)** | **`193.0`** ($168 + 25$) | `0.311 ms`<br>`[0; 确定]` | 提取出被开运算剃除的 `5x5` 小斑点（`25 px`）及两方块 `8` 个微圆角（共 `168 px`）。 |
| **`bottom_hat` (`circle`)** | **`525.0`** | `0.332 ms`<br>`[0; 确定]` | 仅提取出两方块中间被闭运算填充的 `11 px` 竖直桥接条带。 |

##### 实景截图对照（结构元与运算方法）

**1. `dilation` (`circle`)**：两方块跨 `11 px` 缝隙融合成圆角长条，右侧 `5x5` 斑点显著放大。

![dilation 膨胀桥接并放大斑点](./images/exp_method_dilation.png)

**2. `dilation` (`square`)**：四周呈现锐利 `90°` 直角轮廓（核为 $21 \times 21$ 方阵）。

![square 方形结构元膨胀呈现直角边界](./images/exp_shape_square_10.png)

**3. `erosion` (`circle`)**：双方块各内缩至 `32x32`，`5x5` 小斑点完全消失。

![erosion 腐蚀缩小方块并抹除小斑点](./images/exp_method_erosion.png)

**4. `opening` (`circle`)**：`5x5` 斑点彻底清除，大方块四角平滑圆润。

![opening 开运算消除小斑点并平滑棱角](./images/exp_method_opening.png)

**5. `closing` (`circle`，默认)**：精确填满 `11 px` 间隙将两方块合二为一，保留 `5x5` 小斑点。

![closing 闭运算桥接 11px 窄缝](./images/exp_method_closing.png)

**6. `top_hat` (`circle`)**：提取出被开运算剃除的 `5x5` 小斑点及两方块 `8` 个微圆角。

![top_hat 顶帽精确抽取出小斑点与棱角](./images/exp_method_top_hat.png)

**7. `bottom_hat` (`circle`)**：仅提取出两方块中间被闭运算填充的 `11 px` 竖直桥接条带。

![bottom_hat 底帽精确提取间隙桥接带](./images/exp_method_bottom_hat.png)

#### （2）多对象元组隔离对照（Exp 3）与边界/异常处理矩阵（Exp 4）

| # | 实验场景 | 输入配置 | 实测面积 / 个数 / 状态 | 实证结论 |
| :-: | :--- | :--- | :---: | :--- |
| **1** | **联合单区域闭运算** | `united_region` 双方块（11-px 缝）+ `closing(10)` | **`5727.0`** (`1` 个区域)<br>`[0; 确定]` | 同一 `HRegion` 内的离散分量在闭运算下跨缝融合。 |
| **2** | **独立元组区域闭运算** | `individual_regions` 2 对象元组 + `closing(10)` | **`[2601.0; 2601.0]`** (`2` 个)<br>`[0; 确定]` | 跨数组元素**互不合并**，直接印证 `count_defect_clusters` 必须先 `union`。 |
| **3** | **独立元组区域底帽** | `individual_regions` 2 对象元组 + `bottom_hat(10)` | **`[0.0; 0.0]`** (`2` 个空)<br>`[0; 确定]` | 因各自独立闭运算无新增桥接像素，底帽结果为空。 |
| **4** | **断开 `Image` 背景输入** | `Image` 未连线 + 复合区域 `closing(10)` | 正常桥接渲染<br>`0.286 ms`, `[0; 确定]` | `Image` 纯为可选底图；不连接时黑底正常叠加输出区域。 |
| **5** | **超限 `Mask_Size = 150`** | `square` (`150` > `<docu>` `100`), `dilation` | **`155638.0`** (`0.275 ms`)<br>**`[0; 确定]`** | 仅 UI 滑块限 `100`，运行时内核按 $301\times 301$ 全额执行且 RLE 仅耗 0.27 ms。 |
| **6** | **负值越界 `Mask_Size = -5`** | `circle` (`-5` < `0`), `dilation` | 空输出, **`[100; HDevEngine 异常: ...]`** | 工具无负值保护拦截，透传负数至 HALCON 算子直接报错阻断。 |

##### 实景截图对照（多对象与边界异常）

**#1 联合单区域闭运算**：同一 `HRegion` 内的离散分量在闭运算下跨缝融合为单个区域。

![united_region 闭运算跨缝融合为单个区域](./images/exp_multi_united_closing.png)

**#2 独立元组区域闭运算**：跨数组元素互不合并，保持两个独立对象。

![individual_regions 闭运算保持两个独立对象不融合](./images/exp_multi_individual_closing.png)

**#3 独立元组区域底帽**：各自独立闭运算无新增桥接像素，底帽返回全空。

![individual_regions 底帽返回全空](./images/exp_multi_individual_bottom_hat.png)

**#4 断开 `Image` 背景输入**：未连接图像时黑底正常执行与显示区域。

![未连接图像时黑底正常执行与显示区域](./images/exp_boundary_no_image.png)

**#5 超限 `Mask_Size = 150`**：超越 UI 上限仍按 $301\times 301$ 全额高速执行。

![Mask_Size 150 超越 UI 上限仍按 301x301 全额高速执行](./images/exp_boundary_over_max_150.png)

**#6 负值越界 `Mask_Size = -5`**：负数参数透传 HALCON 抛出错误码 `100` 异常。

![负数 Mask_Size 透传 HALCON 抛出 100 异常](./images/exp_boundary_neg5_error.png)

---

### 7.2 排错要点与工程最佳实践

1. **为什么对多个分离小缺陷做 `闭运算`（`closing`）却完全没有合并成一个聚团？**
   - **常见根因**：上游工具输出的是**多元素区域元组**（例如 `Threshold` + `Connection`/`Separate`、或 `Convert_ROI_to_Region(..., individual_regions)`），而 `Apply_Region_Morphology` 不会跨数组元素合并。
   - **正确做法**：参照官方 `count_defect_clusters.mvapp`——在 `Apply_Region_Morphology` 之前先加一个 **`Transform_Regions（Method = union）`** 将所有离散小块压成一个联合区域，执行完 `closing` 后再视情况连接 `Transform_Regions（Method = separate）`。
2. **为什么小半径下（如 `Mask_Size = 1` 或 `2`）使用 `circle` 滤波后的像素总面积呈偶数且中心轻微偏移 0.5 像素？**
   - **原因**：`Apply_Region_Morphology` 直接把整数 `Mask_Size` 传给 HALCON `*_circle`，后者在整数半径下构造半像素偏置圆盘（`Mask_Size=1` 为 $2\times 2 = 4$ 像素，`2` 为 `12` 像素）。在对 1–2 px 微小核需要严格中心对称（无半像素偏移）的场景下，应优先选择 **`Mask_Shape = square`**（严格对称的 $(2S+1)\times(2S+1)$ 奇宽核）。
3. **动态调节 `Mask_Size` 时注意拦截 $\le 0$ 异常**：
   - 虽然 `Mask_Size = 0` 可以正常透传原区域（恒等无操作），但上游表达式或外部配方一旦误传负数（哪怕 `-1`），就会立刻触发 `[100; HDevEngine 异常: ...]` 阻断流水线；连接动态数值时建议在外层通过表达式限幅 `max(0, round(Size))`。
4. **不要被官方手册“默认方法为开运算”的笔误误导**：
   - 拖入新的 `Apply_Region_Morphology` 工具时默认选中的是 **`闭运算`（`closing`）**；若想滤除小斑点噪点，务必主动切换为 **`开运算`（`opening`）**，否则默认的闭运算会反过来填充并放大空隙。


---

## 8. 阶段 A8a 审核校验与手册对账表 `[观测事实]`

| 核对维度 | 真值 / 核验结果 | 对账说明 |
| :--- | :--- | :--- |
| **`.mvtool` 契约与 `.qm`** | `8,455` B / SHA-256 `7f4e94aef73d8ef1469d2078483cf4215925d991be362cf842cb58d29112c506` / `3` 过程 / `16` `.qm` 词条 | `Method` 默认 `'closing'`（勘误双语手册误写“开运算”） |
| **示例命中 / REA / 26.10 RN** | **`4 / 37`**（复用 `ev_c23df612...` / `ev_2bf836c0...` / `ev_7b444019...`；`classify_and_inspect_wood.mvapp` 跳过全包遍历） | 与手册一致；`26.10.0` `release_notes.html` **`0`** 处点名 |
| **Mermaid 与贴图** | 补齐图 ① 架构图与图 ② 原理图达 `4` 类图（`0` HTML 标签） | 保留既有 `15` 张正文铺图 |
