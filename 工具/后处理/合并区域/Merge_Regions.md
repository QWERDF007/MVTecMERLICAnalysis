# `Merge_Regions`（合并区域）逆向分析、底层算法原理与技术说明

> 本文面向 MERLIC 工程开发者、算法工程师与逆向分析人员，基于 **MVTec MERLIC 26.10** 二进制资产与 `merlic_creator.exe` 实机可控实验，全面解析 **后处理 -> 合并区域 (`Merge_Regions`)** 的宿主/库分工、`.mvtool` 过程接口、底层 RLE 集合代数及非对称多元组归并原理、渲染语义与边界行为。

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

| 实证类别 | 本次实测覆盖范围 | 说明与可信度 |
| --- | --- | --- |
| **观测事实** | 1. PE 静态分析：`merlic_creator.exe`（`79,586,168 B`，SHA-256 `fa753a1e...`，57 个导入模块含 `Qt6*MVTec.dll`）、`halcon.dll`（`7,344` 导出含 `HRLInters`/`HRLUnion`/`HRLDifference`/`HRLSymmDifference`）、`halconcpp.dll`（`13,824` 导出含 `HRegion::Intersection`/`Union1`/`Union2`/`Difference`/`SymmDifference`/`ConcatObj`）、`hdevenginecpp.dll`（`1,045` 导出）。<br>2. 工具资产：`Merge_Regions.mvtool`（`8,442 B`，SHA-256 `022F8AC69DD746384B270557C99115F2214F6B2A403ABD2FE2F340B8E732350F`）全部 **3 个过程签名**（含 `access="local"` 内部过程 `Merge_Regions_local`）与 `<docu>` 元数据。<br>3. 官方资源：`merge_regions.html`（manual 与 quick_info）、`tools_zh_CN.qm` 译文；全量扫描官方 `.mvapp` 示例库确认 **0 个**官方示例引用本工具。<br>4. 实机实验：`merlic_creator.exe` 上对 `1 vs 1` 交/并/差/反差/对称差/拼接、`3 vs 1` 与互换 `1 vs 3`、`3 vs 2` 不等长元组、互斥零交集、断连 `Region_2`、无图像黑底、3 通道 RGB 背景与非法 `Method='xor'` 异常共 **15 张实景截图**，并以下游 `Evaluate_Regions` 实测像素面积与离线 Python 离散掩膜模型 **0 像素误差**互证。 | 直接观测，可复现 |
| **算法推断** | 1. `Merge_Regions_local` 底层针对 **`intersection` / `difference` / `symmetric_difference`** 三种运算先对 `Region_2` 执行 **`union1(Region2, R2U)`** 归并为单区域对象，再对 `Region_1` 的每个元素执行 HALCON 二元集合运算并过滤 `0 px` 空区域（即 `select_shape` 面积过滤或等价逻辑）；`union` 执行全元组合并 `Union1(ConcatObj(R1, R2))`；`concatenation` 执行 `ConcatObj(R1, R2)` 保留所有独立区域。<br>2. 底层基于 HALCON 行程编码（RLE）水平游程链表执行 $O(\lvert \text{Runs}_1 \rvert + \lvert \text{Runs}_2 \rvert)$ 有序区间归并扫描线运算。 | 由 `1v3` / `3v1` / `3v2` / `disjoint` 实测元组基数与逐像素面积反推高度可信 |
| **未知项** | 1. `Merge_Regions.mvtool` 过程 `<xb>` 代码体经 MVTec 加密，未观察内部逐行 HDevelop 语句（如内部过滤空交集所用具体算子名称与阈值条件）。<br>2. `Region_1` 与 `Region_2` 皆断开或皆传入 0 元素元组时内部是否提前短路返回，因未见源码保持黑盒观测边界。 | 明确标注边界，不作无依据猜测 |

---

## 1. 宿主与算法分工（`merlic_creator.exe` vs `.mvtool` vs HALCON RLE 内核）

| 层级组件 | 关键文件路径 | SHA-256 / 规模 | 职责边界 |
| --- | --- | --- | --- |
| **宿主桌面应用** | `D:\wt\MVTec\MERLIC-26.10\bin\x64-win64\merlic_creator.exe` | `fa753a1e...` (`79,586,168 B`) | Qt6 界面调度、下拉参数 `Method` 选择、双色图形渲染（红框描边输入 `Region_1`/`Region_2`，半透明绿色填充输出 `Merged_Regions`）、HDevEngine 宿主托管 |
| **工具定义文件** | `D:\wt\MVTec\MERLIC-26.10\tools\Merge_Regions.mvtool` | `022F8AC6...` (`8,442 B`, 3 个过程) | 元数据 `<docu>`、5 种方法枚举与默认 `intersection` 定义、主入口 `Merge_Regions` 与纯几何归并过程 `Merge_Regions_local` |
| **HDevelop 引擎** | `D:\wt\MVTec\MERLIC-26.10\bin\x64-win64\hdevenginecpp.dll` | `7092d009...` (`26,530,168 B`) | 执行加密 `.mvtool` 过程，并在参数或图标变量异常时抛出 `[100; HDevEngine 异常]` |
| **HALCON C++ / RLE 核心** | `halconcpp.dll` / `halcon.dll` | `12b39600...` (`13,824`) / `91678330...` (`7,344`) | `HRegion::Intersection` / `Union1` / `Union2` / `Difference` / `SymmDifference` / `ConcatObj`，底层对应 `HRLInters` / `HRLUnion` / `HRLDifference` / `HRLSymmDifference` |

### 1.1 与同组（`后处理`）区域工具架构对比

| 对比维度 | `Merge_Regions`（合并区域） | `Apply_Region_Morphology`（应用区域形态学） | `Transform_Regions`（转换区域） |
| --- | --- | --- | --- |
| **图标输入端口** | `Image` + **`Region_1`** + **`Region_2`** | `Image` + `Regions` | `Image` + `Regions` |
| **过程拆分模式** | 主过程 + `_Info` + `_local(Region1, Region2 -> RegionsCombined)` | 主过程 + `_Info` + `_local(Region -> RegionsTransformed)` | 主过程 + `_Info` + `_local(Region, Image -> RegionsTransformed)` |
| **默认 `Method`** | **`intersection`（交集）** | `closing`（闭运算） | 区域特征/几何转换 |
| **跨元组处理语义** | `Region_2` 归并为单目标并与 `Region_1` 逐元素集合运算（`union` 全并，`concatenation` 原样拼接） | 多元素彼此隔离独立滤波 | 多元素逐一空间变换 |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe (Qt6 UI)"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Merge_Regions.mvtool (3p)"]
    Tool --> Loc["local: Merge_Regions_local"]
    Loc --> HCpp["halconcpp.dll (Intersection / Union1 / Difference / SymmDifference)"]
```

---

## 2. 功能定位、实景界面与底层核心算法原理

### 2.1 一句话概括功能

接收前置工具输出的两组区域元组 `Region_1`（数量 $N$）与 `Region_2`（数量 $M$），按选定的 `Method`（`intersection` / `union` / `difference` / `symmetric_difference` / `concatenation`）执行区域集合代数或元组拼接，输出 `Merged_Regions` 供下游形态学、评估或转换工具使用。

### 2.2 MERLIC Creator 实景界面（默认折叠态 vs 无图像背景态）

- **默认态 (`creator_merge_default.png`)**：顶部默认展示 `图像`、`区域 1`、`区域 2`、`方法`（默认 **`交集`**）；底部默认展示 `已合并的区域`、`工具状态`，而 **`处理时间` 默认隐藏**。图像区以**红色边框**高亮输入 `Region_1` / `Region_2` 轮廓，以**半透明绿色**填充 `Merged_Regions` 交集结果。
- **断开 `Image` 背景 (`exp_no_image_union.png`)**：当不连接 `Image` 时，Creator 自动以两路区域所在画布尺寸生成**纯黑背景**并正常执行合并与双色渲染（`[0; 确定]`）。

![Creator 默认折叠界面与交集实景](./images/creator_merge_default.png)

![断开 Image 纯黑背景与展开处理时间实景](./images/exp_no_image_union.png)

### 2.3 底层核心算法原理（1）：5 种 `Method` 离散集合代数与 `1 vs 1` 验证

#### 图 ②：5 种区域集合运算代数关系原理图

```mermaid
flowchart LR
    R1["Region_1 (N 个元素)"] --> Op{"Method (5 枚举)"}
    R2["Region_2 (M 个元素)"] --> Op
    Op -- "concatenation" --> Cat["保留 N+M 个独立元素 (可重叠)"]
    Op -- "union" --> Uni["Union1 归并为 1 个联合区域"]
    Op -- "intersection / difference / symmetric_difference" --> U2["先将 Region_2 Union1 为 R2U, 逐项与 R1 运算并过滤 0 px"]
```

设像素坐标全集为 $\Omega \subset \mathbb{Z}^2$，输入单区域为 $R_1, R_2 \subseteq \Omega$（实测用 `Convert_ROI_to_Region` 生成两个 `201×201` 正方形区域：各自面积 `40,401 px`，重叠 `101×101 = 10,201 px`）：

| `Method` 枚举值 | 中文 UI / 手册名 | 集合代数定义 | 输出元组基数（`1 vs 1`） | 实测面积 (`px`) vs Python 离线验算 | 实景图 |
| --- | --- | --- | --- | --- | --- |
| `intersection`（默认） | `交集` | $R_1 \cap R_2$ | `1`（若互斥则过滤为 `0`） | **`10201.0`** vs `10201` (`0 px` 误差) | [默认交集](./images/creator_merge_default.png) |
| `union` | `并集` | $R_1 \cup R_2$ | 恒为 `1`（若非全空） | **`70601.0`** vs `70601` (`0 px` 误差) | [并集](./images/exp_1v1_union.png) |
| `difference` | `差分` | $R_1 \setminus R_2$ | `1` | **`30200.0`** vs `30200` (`0 px` 误差) | [差分](./images/exp_1v1_difference.png) / [互换](./images/exp_1v1_diff_swap.png) |
| `symmetric_difference` | `对称差` | $(R_1 \cup R_2) \setminus (R_1 \cap R_2) = R_1 \oplus R_2$ | `1` | **`60400.0`** vs `60400` (`0 px` 误差) | [对称差](./images/exp_1v1_symdiff.png) |
| `concatenation` | `拼接` / 手册`连结` | 序偶保留元组 $[R_1, R_2]$ | **`2`**（$N+M$） | **`[40401.0, 40401.0]`**（中心呈双倍高亮叠色） | [拼接](./images/exp_1v1_concatenation.png) |

### 2.4 底层核心算法原理（2）：多元素元组与 `union1(Region_2)` 非对称归并机制（关键实证）

直接调用原生 HALCON 算子 `Intersection(A, B)` / `Difference(A, B)` / `SymmDifference(A, B)` 时，HALCON 仅支持 `N == M` 或其中一方基数为 `1` 的广播，否则会抛出对象数不等异常，且在 `1 vs 3` 下会广播输出 `3` 个元素。但本轮 `merlic_creator.exe` 对 **`3 vs 1`**、**互换 `1 vs 3`** 及 **`3 vs 2` 不等长元组**的实测彻底揭示了 `Merge_Regions_local` 的真实归并语义——**它并非简单的原生二元调用，而是先将 `Region_2` 通过 `union1(Region2, R2U)` 归并为单一区域，再与 `Region_1` 的每个元素逐一运算**：

1. **实证 A（`3 vs 1` vs `1 vs 3` 非交换性）**：
   - 设 `Region_1` 含 3 个独立矩形 $A=\{A_0, A_1, A_2\}$（各 `10,201 px`），`Region_2` 含 1 个横跨 $A_0, A_1$（与 $A_2$ 不交）的矩形 $B_1$（`25,351 px`，与 $A_0, A_1$ 各重叠 `2,626 px`）：
     - **`3 vs 1` `intersection`**：输出 **`2` 元素** `[2626.0, 2626.0]`（$A_2 \cap B_1 = \emptyset$ 被过滤剔除）。
     - **互换 `1 vs 3` `intersection`**：先执行 `union1(A) = A_0 \cup A_1 \cup A_2`，再与 $B_1$ 求交，输出 **`1` 元素** `5252.0`（`= 2626 × 2`）！
     - **`3 vs 1` `symmetric_difference`**：逐元素计算 $A_i \oplus B_1$，输出 **`3` 元素** `[30300.0, 30300.0, 35552.0]`（因为 $B_1$ 的未交部分同时存在于元素 0 与元素 1 中，界面渲染可见明显双层重叠）。
     - **互换 `1 vs 3` `symmetric_difference`**：计算 $B_1 \oplus (A_0 \cup A_1 \cup A_2)$，输出 **`1` 元素** `45450.0`（`= 25351 + 3×10201 - 2×5252`）！
2. **实证 B（`3 vs 2` 不等长元组兼容实证）**：
   - 当 `|Region_1| = 3` 与 `|Region_2| = 2`（均不为 `1` 且不等长）传入时，工具**未报任何对象数不匹配错误**（`Tool_State = [0; 确定]`）：`intersection` 输出 `2` 元素 `[6161.0, 6161.0]`，`difference` 输出 `3` 元素 `[4040.0, 4040.0, 10201.0]`，`union` 输出 `1` 元素 `38683.0`——完全吻合内部先执行 `Union1(Region_2)` 再逐元素映射的数学模型。

![3 vs 1 交集输出 2 元素](./images/exp_3v1_intersection.png)

![互换 1 vs 3 交集坍缩为 1 元素](./images/exp_1v3_intersection.png)

![3 vs 1 对称差输出 3 重叠元素](./images/exp_3v1_symdiff.png)

![互换 1 vs 3 对称差坍缩为 1 元素](./images/exp_1v3_symdiff.png)

![3 vs 2 不等长元组无报错输出 2 元素](./images/exp_3v2_unequal_inter.png)

### 2.5 底层核心算法原理（3）：HALCON RLE 行程编码与扫描线归并复杂度

HALCON 内部 `HRegion` 不以稠密二维位图存储，而是按行保存**有序半闭/闭游程区间三元组** $(r, c_{\text{begin}}, c_{\text{end}})$（`HRL*` 原语族）：
- 对于同一扫描行 $r$ 上的两条有序互不相交行程链表 $I_1(r)$ 与 $I_2(r)$：
  - **`HRLUnion`（并集）**：标准归并排序双指针合并相邻或重叠区间，复杂度 $O(\lvert I_1 \rvert + \lvert I_2 \rvert)$。
  - **`HRLInters`（交集）**：双指针取区间 $[\max(c_{1b}, c_{2b}), \min(c_{1e}, c_{2e})]$，当区间有效时输出。
  - **`HRLDifference`（差分）**：扫描 $I_1$ 区间被 $I_2$ 区间切割后的剩余左/右片段。
  - **`HRLSymmDifference`（对称差）**：等价于按所有端点切换布尔奇偶状态（XOR 扫描线翻转），单遍双指针即可一次输出，无需先做并集再减交集。
- 实测中即使在 3 个 10k 像素级区域执行多组归并，单次工具 `Processing_Time` 仍稳定在 **`0.18 ~ 0.38 ms`** 量级。

### 2.6 端到端内部执行流程图 (`flowchart TD`)

```mermaid
flowchart TD
    A["输入 Image(可选) + Region_1(N元素) + Region_2(M元素) + Method"] --> B{"Method 是否为 5 种合法枚举之一?"}
    B -- "否 (如 'xor')" --> ERR["RegionsCombined 未初始化 - 抛出 Tool_State = (100; HDevEngine 异常)"]
    B -- "是" --> C{"判断 Method 分支"}
    C -- "'concatenation'" --> CAT["ConcatObj(Region_1, Region_2) 保留 N+M 个独立元素并允许重叠"]
    C -- "'union'" --> UNI["ConcatObj + Union1 将全部 N+M 个元素合并为 1 个单一区域"]
    C -- "'intersection' / 'difference' / 'symmetric_difference'" --> U2["先对 Region_2 执行 Union1 归并成单区域 R2U"]
    U2 --> OP["按 Method 对 Region_1 的每个元素 i=1..N 分别与 R2U 执行集合运算"]
    OP --> FLT["过滤面积为 0 px 的空区域对象 (互斥无交集输出空元组 0 元素)"]
    CAT --> OUT["输出 Merged_Regions 并在 Image 或黑底上双色叠加渲染 (Tool_State = 0; Ok)"]
    UNI --> OUT
    FLT --> OUT
```

---

## 3. `.mvtool` 过程签名、全量端口矩阵与生命周期时序图

### 3.1 `Merge_Regions.mvtool` 全部 3 个过程签名（`8,442` B）

| 序号 | 过程名 | 访问级别 | `io` (输入对象) | `oo` (输出对象) | `ic` (输入控制参数) | `oc` (输出控制参数) |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `Merge_Regions` | `public` | `Image`, `Region_1`, `Region_2` | `Merged_Regions` | `ToolHandle`, `Method` | — |
| 2 | `Merge_Regions_Info` | `public` | — | — | — | `Version`, `Configuration`, `Training` |
| 3 | `Merge_Regions_local` | `local` | `Region1`, `Region2` | `RegionsCombined` | `ToolHandle`, `Method` | — |

### 3.2 输入参数、隐藏端口与输出契约表

| 端口名称 | 中文译名 (`tools_zh_CN.qm`) | I/O | 默认可见 | 类型 (`type_list` / `sem_type`) | `multivalue` | 默认值与可选列表 | 实测行为补充 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `Image` | `图像` | 输入 | 是 | `byte` / `image` (`multichannel="false"`) | `false` | 可选（不连则为黑底） | **实测容许 3 通道 RGB 图**（仅作渲染背景） |
| `Region_1` | `区域 1` | 输入 | 是 | `region` | `optional` | 无默认值，须接前级工具区域 | 决定多元组下的输出基准元数（与 `Region_2` 不可交换） |
| `Region_2` | `区域 2` | 输入 | 是 | `region` | `optional` | 无默认值，须接前级工具区域 | 在交/差/对称差运算前被归并为单区域 |
| `Method` | `方法` | 输入 | 是 | `string` / `string` | `false` | 默认 **`intersection`**；`['intersection', 'union', 'difference', 'symmetric_difference', 'concatenation']` | 非枚举串触发 `[100; HDevEngine 异常]` |
| `ToolHandle` | `ToolHandle` | 输入 | 内部 | `integer` / `tool_handle` | — | 宿主自动注入 | 工具上下文句柄 |
| `Merged_Regions` | `已合并的区域` | 输出 | 是 | `region` | `optional` | — | 空交集时过滤为空元组（0 元素） |
| `Processing_Time` | `处理时间` | 输出 | **否** | `real` / `profiling` | `false` | 宿主默认折叠于 `+` | 典型耗时 `0.18 ~ 0.38 ms` |
| `Tool_State` | `工具状态` | 输出 | 是 | `mixed` / `tool_state` | `true` | `[0, 'Ok']` | 合法参数下恒为 `[0; 确定]` |

### 3.3 全生命周期与区域归并调用时序图 (`sequenceDiagram`)

```mermaid
sequenceDiagram
    participant Host as "merlic_creator.exe (Qt6 宿主)"
    participant Engine as "hdevenginecpp.dll"
    participant Tool as "Merge_Regions.mvtool"
    participant HALCON as "halconcpp.dll / halcon.dll (RLE)"

    Host->>Engine: "查询 Merge_Regions_Info()"
    Engine-->>Host: "Version / Configuration / Training 元信息"
    Host->>Tool: "Merge_Regions(Image, Region_1, Region_2, ToolHandle, Method)"
    Tool->>Tool: "Merge_Regions_local(Region_1, Region_2, ToolHandle, Method)"
    alt "Method == 'concatenation'"
        Tool->>HALCON: "ConcatObj(Region_1, Region_2)"
    else "Method == 'union'"
        Tool->>HALCON: "ConcatObj + Union1(HRLUnion)"
    else "Method ∈ {'intersection', 'difference', 'symmetric_difference'}"
        Tool->>HALCON: "Union1(Region_2) -> R2U"
        Tool->>HALCON: "HRLInters / HRLDifference / HRLSymmDifference(Region_1, R2U)"
        Tool->>HALCON: "剔除 0 px 空区域对象"
    end
    HALCON-->>Tool: "RegionsCombined"
    Tool-->>Host: "Merged_Regions + Tool_State"
    Host->>Host: "红框绘制输入区域 + 半透明绿填充 Merged_Regions"
```

---

## 4. 非 `easyTouch`、双色渲染与下游 `concatenation` vs `union` 差异

1. **非交互（无 `easyTouch`）工具**：`Merge_Regions.mvtool` 不含 `_MouseMoved`、`_MouseClicked` 或 `_Init` 过程，无法通过鼠标直接在图像上绘制区域，两路区域均须通过前置工具连接（如阈值分割、`Convert_ROI_to_Region`、`Apply_Region_Morphology` 等）。
2. **双色叠加渲染规则**：当某像素同时被多个 `Merged_Regions` 元素覆盖时（如 `concatenation` 拼接重叠双正方形或 `3 vs 1` `symmetric_difference` 产生的重叠分量），Creator 会逐元素进行半透明绿色叠加渲染，重叠区呈更亮的绿色，是视觉快速辨别“单区域合并 (`union`)”与“多元素重叠元组 (`concatenation`)”的直观依据。
3. **下游传导影响**：若需要后续形态学（`Apply_Region_Morphology`）将两块相邻区域**融合连通**（如先闭运算消除中间缝隙），**必须使用 `union`** 使其成为同一区域对象；若误用 `concatenation`，下游形态学工具会对两个独立元件各自隔离运算，永远不会跨元素桥接。

---

## 5. 官方手册（`merge_regions.html`）与实机一致性核对

（注：经扫描 `D:\wt\MVTec\MERLIC-26.10\examples\mvapps\` 全目录，`Merge_Regions` 在官方示例工程中的引用次数为 **0**，以下核对基于官方帮助手册与实机测试。）

| 手册陈述条款 | 实机 / `.mvtool` 核验结果 | 一致性结论 |
| --- | --- | --- |
| 默认 `Method` 为 `intersection`（交集） | XML `<default_value>intersection</default_value>` 与 Creator 默认 UI 完全一致 | **一致** |
| `Region_1` 与 `Region_2` **不可交换**，互换后结果元素数量可能改变 | `3v1_inter` 得 `2` 元素而 `1v3_inter` 得 `1` 元素；`3v1_sym` 得 `3` 元素而 `1v3_sym` 得 `1` 元素 | **完全一致** |
| `symmetric_difference` 结果元素“部分重叠” | `3v1_sym` 输出 3 元素 `[30300, 30300, 35552]`，元素 0 与 1 在 $B_1$ 非重叠区实测双倍高亮重合 | **完全一致** |
| `concatenation` 结果数量等于输入数量总和 | `1v1_concat` 输出 2 元素、`3v1_cat` 输出 4 元素 | **完全一致** |
| **`concatenation` 中文译名** | 中文手册 378~499 行写作 **“连结”**；而 Creator 实际下拉菜单、QuickInfo 与 `tools_zh_CN.qm` 均写作 **“拼接”** | **存在译文术语差异（以实机 `拼接` 为准）** |
| 手册未提及彩色图限制，而 `.mvtool` `<docu>` 标 `multichannel="false"` | 实机接入 3 通道 RGB 背景图 (`exp_rgb_3ch_background.png`) **未报错**（`[0; 确定]`） | **实机放行多通道作为背景** |

---

## 6. 离线 Python 集合验证与 `merlic_creator.exe` 实机实验矩阵

### 6.1 实机实验矩阵汇总（`verify_mr_math.py` 0-像素全对齐）

| 实验组 | `Region_1` / `Region_2` 与参数 | `Tool_State` | 输出元组数 | 实测面积 (`Area Inspector`) | Python 离线预测 | 实景图 |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | `1v1`: `intersection`（默认，40401 vs 40401） | `[0; 确定]` | `1` | `10201.0` | `10201` | [图](./images/creator_merge_default.png) |
| E2 | `1v1`: `union`（含断开 `Image` 黑底对比） | `[0; 确定]` | `1` | `70601.0` | `70601` | [有图](./images/exp_1v1_union.png) / [黑底](./images/exp_no_image_union.png) |
| E3 | `1v1`: `difference` 与互换 `R2 \ R1` | `[0; 确定]` | `1` | `30200.0` | `30200` | [正](./images/exp_1v1_difference.png) / [反](./images/exp_1v1_diff_swap.png) |
| E4 | `1v1`: `symmetric_difference` | `[0; 确定]` | `1` | `60400.0` | `60400` | [图](./images/exp_1v1_symdiff.png) |
| E5 | `1v1`: `concatenation`（`拼接`） | `[0; 确定]` | `2` | `[40401.0, 40401.0]` | `[40401, 40401]` | [图](./images/exp_1v1_concatenation.png) |
| E6 | `3v1` vs `1v3`: `intersection` | `[0; 确定]` | `2` vs `1` | `[2626.0, 2626.0]` vs `5252.0` | `[2626, 2626]` vs `5252` | [3v1](./images/exp_3v1_intersection.png) / [1v3](./images/exp_1v3_intersection.png) |
| E7 | `3v1` vs `1v3`: `symmetric_difference` | `[0; 确定]` | `3` vs `1` | `[30300.0, 30300.0, 35552.0]` vs `45450.0` | `[30300, 30300, 35552]` vs `45450` | [3v1](./images/exp_3v1_symdiff.png) / [1v3](./images/exp_1v3_symdiff.png) |
| E8 | `3v2` 不等长元组：`intersection` / `diff` / `union` | `[0; 确定]` | `2` / `3` / `1` | `[6161.0, 6161.0]` / `[4040.0, 4040.0, 10201.0]` / `38683.0` | 完全一致 | [图](./images/exp_3v2_unequal_inter.png) |
| E9 | 互斥零重叠 `intersection`（及断连 `Region_2`） | `[0; 确定]` | **`0`** | `[]`（自动滤除空区域） | `[]` | [图](./images/exp_disjoint_empty_inter.png) |
| E10 | 3 通道 RGB 图像接入 `Image` | `[0; 确定]` | `0` | 正常渲染背景不拦截 | — | [图](./images/exp_rgb_3ch_background.png) |
| E11 | 非法枚举值 `Method='xor'` | `[100; HDevEngine 异常]` | — | `Iconic variable is not initialized...` | — | [图](./images/exp_boundary_invalid_method.png) |

---

## 7. 常见 `Tool_State` 排错与工程最佳实践

1. **为什么互换 `Region_1` 与 `Region_2` 后交集/对称差数量突变？**
   - 因为 `Merge_Regions` 在执行 `intersection`、`difference` 与 `symmetric_difference` 时会先对 `Region_2` 做全局 `Union1` 归并，从而保留 `Region_1` 侧的元组结构。若需对多目标列表做掩膜裁剪（如从 10 个候选缺陷区域中保留落入单个检测掩膜框内的对象），务必将**多目标列表接至 `Region_1`**，将**掩膜区域接至 `Region_2`**。
2. **互斥 `intersection` 输出 `0` 元素会导致下游工具报错吗？**
   - 不会出现 `0 px` 幽灵对象，因为空交集被自动剔除，但此时 `Merged_Regions` 为空元组（0 元素）。下游连接 `Evaluate_Regions` 等工具时应注意空元组下 `Feature_Values = []` 与 `All_Regions_Accepted = 1`（空全真语义）的判定分支。
3. **跨目标融合连通 vs 保留对象独立性**：
   - 需要将 `Region_1` 与 `Region_2` 真正融合为单一连通域以便做桥接/外接分析时选用 **`union`**；需要保持各个区域边界独立、仅供下游逐一迭代统计时选用 **`concatenation`**；若修改 `.mvapp` XML 参数，`Method` 仅接受合法 5 枚举小写英文字符串，任何拼写偏差将直接触发 `[100; HDevEngine 异常]`。


---

## 8. 阶段 A8a 审核校验与手册对账表 `[观测事实]`

| 核对维度 | 真值 / 修正结果 | 对账说明 |
| :--- | :--- | :--- |
| **异机旧路径清零** | 全部 `4` 处改为 `D:\wt\MVTec\MERLIC-26.10\...` | 清理全仓最后 `4` 处异机 E 盘旧路径（`STALE: 4 → 0`） |
| **`.mvtool` 契约与 `.qm`** | `8,442` B / SHA-256 `022f8ac69dd746384b270557c99115f2214f6b2a403abd2fe2f340b8e732350f` / `3` 过程 / `12` `.qm` 词条 | `Method` 默认 `'intersection'`，`5` 枚举 |
| **示例命中 / 26.10 RN** | `0 / 37`；`26.10.0` `release_notes.html` **`0`** 处点名 | 保留既有 `15` 张正文铺图 |
| **Mermaid 卫生** | 清理原流程图 `<br/>` 标签并补齐图 ① 架构图与图 ② 原理图 | 达 `4` 类图且 `0` HTML 标签 |
