# `Get_Paraxial_Rectangle_Properties`（获取与坐标轴平行的矩形属性）逆向分析、底层几何原理与技术说明

> **分析目标**：`merlic_creator.exe` 中的「获取与坐标轴平行的矩形属性」（`Get_Paraxial_Rectangle_Properties`）工具  
> **工具源文件**：`Get_Paraxial_Rectangle_Properties.mvtool`（`7,681` B，SHA-256 `ce9c394127af7e63b2a45ca738c240f9352f84f9afcd9be007f04b231cbd63da`，`file_version="1.2"`，`halcon_version="26.05.0.1"`，含 **2** 个 `public` 过程；`<xb>` 过程体加密）  
> **共享依赖与同族对照**：`MERLICHelper.hdpl`（`Me_get_paraxial_rect`、`Me_get_roi_type`、`Me_insert_line`、`Me_add_roi_support_paraxial_rect`） | 同目录 `Get_Rectangle_Properties.mvtool`（`8,249` B）、`Get_Segment_Properties.mvtool`（`7,410` B）、`Get_Circle_Properties.mvtool`（`6,291` B）、`Create_Paraxial_Rectangle.mvtool`（`15,485` B） | 同分类 [`Apply_Region_Morphology.md`](../应用区域形态学/Apply_Region_Morphology.md)  
> **官方手册**：`get_paraxial_rectangle_properties.html`（`Postprocessing` / `后处理`，zh-cn / en-us）与 `QuickInfo`（`Get_paraxial_rectangle_properties`）  
> **官方示例情况**：全量扫描官方 `examples/` 下全部 `.mvapp`，确认**无**现成使用 `Get_Paraxial_Rectangle_Properties` 的官方示例；本文全部实机实验均基于受控构造的 `.mvapp` 工程结合下游 `Get_Segment_Properties` 串联验算  
> **交互与渲染机制**：[`EasyTouch 交互与渲染机制深度解析`](../../../通用/EasyTouch交互与渲染机制深度解析.md)（非 EasyTouch 型：无 `_MouseMoved`/`_MouseClicked`/`_Init`/`_UpdateParams` 与 `Training`，未连线时左侧仅启用「与坐标轴平行的矩形」单一 ROI 绘制按钮）

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

1. **直接观测事实**：
   - **REA 原生二进制与 `.hdpl` / `.mvtool` 静态明文取证**：
     - 完整提取 `Get_Paraxial_Rectangle_Properties.mvtool`（`7,681` B）全部 `2` 个 `public` 过程签名与 `<docu>` 元数据，确认主过程输入 `io:(Image)` `ic:(ToolHandle, Rectangle)`、输出 `oc:(Front_Segment, Back_Segment, X_Center, Y_Center, Width, Height, Area)`；
     - 从官方明文 `MERLICHelper.hdpl` 提取 **`Me_get_paraxial_rect(ToolHandle, RoiTuple, Index, ReturnCalibrated -> Row, Column, Phi, Length1, Length2)`**，直接证实 MERLIC 的 `paraxial_rect` ROI 元组内部实际携带朝向角 **`Phi`** 与 `ReturnCalibrated` 开关（`0`=像素 / `1`=标定），同时提取 `Me_add_roi_support_paraxial_rect`（禁用其余 `4` 类 ROI 绘制钮）与 `Me_get_roi_type`（6 类枚举 `['none','line','rectangle','circle','point','paraxial_rect']`）；
     - 借助 REA 导出证据（`halconcpp.dll` `ev_167640cd...` `13,824` 导出与 `halcon.dll` `ev_57fdefdd...`）证实底层三角与几何辅助算子 `HTuple::TupleCos`、`HTuple::TupleSin`、`HMisc::AngleLx`、`HMisc::DistancePp` 及 `HRegion::GenRectangle2` 可用。
   - **`merlic_creator.exe` 实机 16 组受控实验（含下游 `Get_Segment_Properties` 串联验证）**：
     - **重大底层实现揭示 — `Width` / `Height` 与图像 X/Y 轴并非强绑定！**：输入固定 `(Row=400, Col=600, L1=200, L2=100)` 的 `paraxial_rect`，当 `Phi` 依次取 `0`、`+90°`（$\pi/2$）、`-90°`（$-\pi/2$）、`180°`（$\pi$）乃至 **`45°`（$\pi/4$）** 时，Creator **在全 5 种角度下均原样输出 `Width = 200.0`、`Height = 100.0`、`Area = 20000.0`**——哪怕在 `Phi = +90°` 下画布中的蓝框明确呈 **宽 100 px × 高 200 px** 的竖直矩形（`exp_phi_pos90.png`），工具仍把箭头轴向全长当成 `Width`、垂直方向全长当成 `Height`，且对 `Phi = 45°` 不报非轴平行错误！
     - **`Front_Segment` / `Back_Segment` 精确几何公式 5/5 零误差验证**：串联两个 `Get_Segment_Properties` 读取全 5 角度下的前/后段起止点，实测与闭合解析公式 $\mathbf{P}_{\text{front/back}} = [r_c \mp h_1\sin\Phi,\; c_c \pm h_1\cos\Phi]^T \pm h_2[\cos\Phi,\; \sin\Phi]^T$ 吻合至小数点后 **5 位**（如 `45°` 下实测前段 `(635.35534, 293.93398) -> (706.06602, 364.64466)`，方向角 `-45.0°`）；
     - **纯像素域强制输出（无视标定字段）**：注入显式携带世界坐标 `(12.5, 25.0, 0.0, 10.0, 5.0)` 的已标定 `paraxial_rect`（`exp_calib_world.png`）与混合标定数组（`exp_calib_mixed.png`），实测 **`X_Center`/`Y_Center`/`Width`/`Height`/`Area` 以及衍生 `Front_Segment`/`Back_Segment` 全部保持像素单位输出**（`600.0, 400.0, 200.0, 100.0, 20000.0`）；
     - **异构 ROI 双重状态分层与零尺寸容错**：纯非 `paraxial_rect` ROI（旋转 `'rectangle'` 或 `'circle'`）报错红叉 **`[100; 给定 RO...]`**；混合输入（`paraxial_rect + circle + line`）触发黄色警告 **`[1; 给定 ROI 的...]`** 并抽取出其中的 `paraxial_rect` 正常计算；`0 x 0` 与 `200 x 0` 零面积退化矩形不报错（`[0; 确定]`，`Area = 0.0`）。
2. **算法级推断**：
   - 基于 `Me_get_paraxial_rect(..., ReturnCalibrated, ...)` 签名及 `exp_calib_world.png` 输出像素、`exp_het_*` 错误与警告分层、`Front_Segment`/`Back_Segment` 解析坐标，推断 `Get_Paraxial_Rectangle_Properties` 内部执行：`Me_get_roi_type` 过滤提取所有 `'paraxial_rect'` 索引（全无则报 `100`、部分异类则记录警告 `1`） $\to$ 以 **`ReturnCalibrated = 0`** 逐个调用 `Me_get_paraxial_rect` 解出像素 `(Row, Col, Phi, h1, h2)` $\to$ 直接赋予 `Width = 2*h1`、`Height = 2*h2`、`Area = 4*h1*h2`（等价于 `Get_Rectangle_Properties` 的 `Major_Length` / `Minor_Length` 未投影换算！） $\to$ 由 $(\cos\Phi, \sin\Phi)$ 构造垂直于箭头方向的两条边缘段经 `Me_insert_line` 写入 `Front_Segment` / `Back_Segment`。
3. **未观测 / 未知项**：
   - `.mvtool` `<xb>` 过程体已加密，且未执行 Frida 运行期 `HLICallProcedure` 挂钩：因此全错 `[100; 给定 RO...]` 与混错警告 `[1; 给定 ROI 的...]` 的完整无截断中文提示尾部文本（以及 `tools_zh_CN.qm` 未被简单解析器覆盖的后段记录）、底层具体是否直接调用 `Me_get_paraxial_rect` 还是按 12 元组步长直接切片解包，保留为未直接观测项。

---

## 1. 宿主与算法分工（`merlic_creator.exe` vs `.mvtool` vs `MERLICHelper.hdpl`）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层（单按钮 ROI 门控与画布渲染）** | `merlic_creator.exe`（Qt6 + `hdevenginecpp.dll`） | 1. 启动调用 `Get_Paraxial_Rectangle_Properties_Info()` 解析布局：顶部展示 `图像`（可空）、`矩形`；底部默认显示 **`X 轴中点`**、**`Y 轴中点`**、**`宽度`**、**`高度`**、**`面积`**、**`工具状态`**、**`默认触发器`**，把 **`前段`**（`Front_Segment`）、**`后段`**（`Back_Segment`）与 **`处理时间`** 默认折叠于底部 `+` 号内；<br>2. 未连接 `Rectangle` 时，左侧 ROI 工具栏**仅解锁「与坐标轴平行的矩形」按钮**，灰化点/段/旋转矩形/圆按钮；<br>3. 画布仅渲染输入的蓝色（选中）与紫色（多选）`paraxial_rect` ROI（内部带箭头指示 `Phi` 方向），**故意不绘制 `Front_Segment` / `Back_Segment`**（需连接下游 `Get_Segment_Properties` 才可见）。 |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Get_Paraxial_Rectangle_Properties.mvtool (2p)"]
    Tool --> Helper["MERLICHelper.hdpl (Me_get_paraxial_rect / Me_insert_line)"]
```
| **工具逻辑层** | `Get_Paraxial_Rectangle_Properties.mvtool`（`7,681` B，2 过程） | 过滤异构 ROI（区别全非轴平行矩形报 `[100]` vs 混杂其他 ROI 报 `[1]`），遍历全部有效 `paraxial_rect` ROI 计算中心、全宽/全高、面积，并推导垂直于主轴箭头的 `Front_Segment` 与 `Back_Segment` 线段 ROI 数组。 |
| **共享 ROI 库层** | `MERLICHelper.hdpl` | 提供 `Me_add_roi_support_paraxial_rect`（工具栏单按钮声明）、`Me_get_roi_type`（类型辨识）、`Me_get_paraxial_rect`（按 `ReturnCalibrated=0` 解析 `(Row, Column, Phi, Length1, Length2)`）与 `Me_insert_line`（组装 `12` 元 `'line'` ROI）。 |

---

## 2. 功能定位、实景界面与底层核心几何原理

### 2.1 一句话概括功能
**接收一个或多个与坐标轴平行的矩形 ROI（`paraxial_rect`，支持手绘或上游连接，混合其他几何类型 ROI 时自动过滤并抛出警告 `[1]`），在像素坐标系下提取每个矩形的中心 `(X_Center, Y_Center)`、主轴向全长 `Width`、法向全长 `Height`、面积 `Area`，以及垂直于矩形主轴方向箭头尖端与尾端的两条边线段 ROI（`Front_Segment`、`Back_Segment`）。**

### 2.2 MERLIC Creator 实景界面（默认折叠态 / 展开态 / 前后段联动解析）

#### 图 1：默认空白态（单按钮锁定） vs 全展开态（`Phi=0`） vs 下游 `Front/Back` 线段实时解析

![默认空白态：左侧仅激活轴平行矩形绘制按钮，前段/后段/处理时间默认隐藏于+内](./images/creator_gprp_default.png)

![全展开态：200x100 轴平行矩形（Phi=0），底部露出前段/后段与处理时间 0.593ms](./images/creator_gprp_expanded.png)

![下游串联获取段属性解析 Front_Segment：(700,350)->(700,450)，长度 100.0，方向 -90.0 度](./images/exp_front_segment_phi0.png)

![下游串联获取段属性解析 Back_Segment：(500,350)->(500,450)，长度 100.0，方向 -90.0 度](./images/exp_back_segment_phi0.png)

由 4 张联动抓拍可直观确认：
1. **单按钮 ROI 门控（`creator_gprp_default.png`）**：顶部 `图像` 与 `矩形` 露出；左侧 5 个 ROI 按钮中仅有第 3 个图标（`与坐标轴平行的矩形`）处于可用状态，点、段、旋转矩形、圆全灰化；空输入时返回空数组与 `[0; 确定]`（`0.22 ms`）。
2. **前/后段在本体画布不渲染，需下游消费（`creator_gprp_expanded.png` & 下游 `Front/Back Inspector`）**：在 `Phi = 0`（水平向右箭头）、中心 `(600, 400)`、全尺寸 `200 x 100` 矩形上，**`Front_Segment`** 精确对应右端垂直边 `(700, 350) -> (700, 450)`（箭尖侧，长度 `100.0`，方向 `-90.0°`），**`Back_Segment`** 精确对应左端垂直边 `(500, 350) -> (500, 450)`（箭尾侧，长度 `100.0`，方向 `-90.0°`）。

---

### 2.3 底层核心几何原理（1）：`paraxial_rect` 12 元组编码与 **`Width`/`Height` 不随 `Phi` 换轴** 的关键陷阱

#### 图 ②：`paraxial_rect` 属性与前/后段推导原理图

```mermaid
flowchart LR
    ROI["12-tuple paraxial_rect (ReturnCalibrated=0 强制像素域)"] --> Props["X_Center / Y_Center / Width / Height / Area = W * H"]
    ROI --> Segs["按 Phi 方向生成 Front_Segment 与 Back_Segment (不直接画在画布上)"]
```

在 MERLIC 内部，一个与坐标轴平行的矩形在参数 `Rectangle` 中并不是按 `[r1, c1, r2, c2]` 存对角顶点，而是复用与旋转矩形同构的 **5 参数中心-朝向-半长模型**（`MERLICHelper.hdpl!Me_get_paraxial_rect`）：
$$\text{ROI}_{12} = \big[\text{'paraxial\_rect'},\; r_c,\; c_c,\; \Phi,\; L_1^{\text{xml}},\; L_2^{\text{xml}},\; \text{calib}_{0..4},\; \text{uuid}\big]$$
注意在 `.mvapp` XML 存储中 $L_1^{\text{xml}} = 2h_1,\; L_2^{\text{xml}} = 2h_2$（全长），而 `Me_get_paraxial_rect` 内部读取出的是半长 $(h_1, h_2)$（例如 XML 存入 `200, 100` $\implies h_1 = 100, h_2 = 50$）：

1. **意外但实证确定的真相：`Width` / `Height` 与屏幕 X/Y 方向无关！**
   - 官方手册将 `Width` 描述为“宽度”、将 `X_Center` 称为“x 方向中点”（并对应 `<docu>` 中的 `sem_type="extent.x"` 与 `"extent.y"`）。
   - 然而第 7 节 **5 组旋转角实测**（`Phi = 0°, +90°, -90°, 180°, 45°`）全部稳定返回：
     $$X_{\text{Center}} = c_c, \qquad Y_{\text{Center}} = r_c, \qquad \text{Width} = 2 h_1, \qquad \text{Height} = 2 h_2, \qquad \text{Area} = 4 h_1 h_2$$
   - **当用户自下向上或自上向下拖拽绘制竖向矩形（`Phi = ±90°`）时**：虽然画布上的蓝色框在屏幕空间里只有 **`100 px` 宽（X 方向）、却有 `200 px` 高（Y 方向）**，工具依然输出 **`宽度 = 200.0`**、**`高度 = 100.0`**！
   - **底层原因剖析**：`Get_Paraxial_Rectangle_Properties` 与 `Get_Rectangle_Properties` 共享同一套中心-半长解包数学，只是把后者的 `Major_Length`（箭头轴总长 $2h_1$）硬重命名为了 `Width`、把 `Minor_Length`（法向边总长 $2h_2$）重命名为了 `Height`，**全程未根据 $|\cos\Phi|, |\sin\Phi|$ 做 X/Y 投影对换，也未校验 `Phi` 是否为 `90°` 整数倍**（因此连人为注入的 `Phi = 45°` 都能顺利渲染和求值，参见图 `exp_phi_45.png`）！

---

### 2.4 底层核心几何原理（2）：`Front_Segment` 与 `Back_Segment` 的向量几何解析式

在 HALCON/MERLIC 图像坐标系（行 $r$ 向下、列 $c$ 向右，角度 $\Phi$ 自 $+c$ 向 $-r$ 逆时针度量）下，内部方向箭头的**单位轴向矢量 $\mathbf{u}$** 与**垂直侧向矢量 $\mathbf{v}$**（箭头右侧/逆箭头向 $+90^\circ$ 正交方向）分别为：
$$\mathbf{u}(\Phi) = \begin{bmatrix} u_r \\ u_c \end{bmatrix} = \begin{bmatrix} -\sin\Phi \\ \cos\Phi \end{bmatrix}, \qquad \mathbf{v}(\Phi) = \begin{bmatrix} v_r \\ v_c \end{bmatrix} = \begin{bmatrix} \cos\Phi \\ \sin\Phi \end{bmatrix}$$

则与矩形两短边（长度恒等于 $2h_2 = \text{Height}$）重合的 **前段（`Front_Segment`）** 与 **后段（`Back_Segment`）** 中点与两端点严格遵循：
$$\mathbf{P}_{\text{front\_mid}} = \begin{bmatrix} r_c \\ c_c \end{bmatrix} + h_1 \mathbf{u}(\Phi) = \begin{bmatrix} r_c - h_1\sin\Phi \\ c_c + h_1\cos\Phi \end{bmatrix}, \qquad \mathbf{P}_{\text{back\_mid}} = \begin{bmatrix} r_c \\ c_c \end{bmatrix} - h_1 \mathbf{u}(\Phi) = \begin{bmatrix} r_c + h_1\sin\Phi \\ c_c - h_1\cos\Phi \end{bmatrix}$$

两条衍生线段均沿 $\mathbf{v}(\Phi)$ 方向从起点延伸至终点，长度精确等于 $2h_2$：
$$\mathbf{P}_{\text{start}} = \mathbf{P}_{\text{mid}} - h_2 \mathbf{v}(\Phi) = \mathbf{P}_{\text{mid}} - h_2 \begin{bmatrix} \cos\Phi \\ \sin\Phi \end{bmatrix}, \qquad \mathbf{P}_{\text{end}} = \mathbf{P}_{\text{mid}} + h_2 \mathbf{v}(\Phi) = \mathbf{P}_{\text{mid}} + h_2 \begin{bmatrix} \cos\Phi \\ \sin\Phi \end{bmatrix}$$

同时线段方向角（`Start -> End`）与矩形主轴 $\Phi$ 恒成 $-90^\circ$ 相位关系：
$$\theta_{\text{seg}} = \operatorname{wrap}_{(-180^\circ, +180^\circ]}\!\big(\Phi - 90^\circ\big)$$
实机 5 个角度下的 `Get_Segment_Properties` 实测值（`0° -> -90.0°`、`+90° -> 0.0°`、`-90° -> -180.0°`、`180° -> +90.0°`、`45° -> -45.0°`）与上述闭合方程**小数点后 5 位全同**。

---

### 2.5 端到端内部执行流程图 (`flowchart TD`)

```mermaid
flowchart TD
    INFO["Get_Paraxial_Rectangle_Properties_Info()\n仅激活 paraxial_rect 绘图按钮, 隐藏 Front_Segment / Back_Segment / Processing_Time"]
    IN["接收可选 Image(byte) 与 Rectangle(0..12*N ROI 元组)"]
    CHK_EMPTY{"Rectangle 为空?"}
    RET_EMPTY["输出全部结果为空数组 [], Tool_State = [0; 确定]"]
    FILTER["按 12 元步长遍历全部 ROI, 调用 Me_get_roi_type 识别类型"]
    ANY_PARAX{"至少存在 1 个 'paraxial_rect' ?"}
    ERR_100["全部 ROI 均为非轴平行类型 (如 circle / rectangle)\nTool_State = [100; 给定 RO...], 结果为空"]
    MIX_WARN{"是否混有其他类型 ROI ?"}
    SET_W1["记录警告 Tool_State = [1; 给定 ROI 的...] (仅过滤处理有效轴平行矩形)"]
    SET_OK["设定 Tool_State = [0; 确定]"]
    UNPACK["按 ReturnCalibrated = 0 调用 Me_get_paraxial_rect\n读取像素级 (Row, Col, Phi, h1, h2) — 强制忽略世界标定字段"]
    CALC["赋值 X_Center=Col, Y_Center=Row, Width=2*h1, Height=2*h2, Area=4*h1*h2\n基于 u=(-sin Phi, cos Phi), v=(cos Phi, sin Phi) 构造 Front_Segment / Back_Segment"]
    OUT["组装对齐多值输出数组及 no_calib 线段 ROI, 若无 Image 则黑底渲染蓝/紫 ROI"]

    INFO --> IN --> CHK_EMPTY
    CHK_EMPTY -- "是" --> RET_EMPTY
    CHK_EMPTY -- "否" --> FILTER --> ANY_PARAX
    ANY_PARAX -- "否 (0 个有效)" --> ERR_100
    ANY_PARAX -- "是 (>= 1 个)" --> MIX_WARN
    MIX_WARN -- "是" --> SET_W1 --> UNPACK
    MIX_WARN -- "否" --> SET_OK --> UNPACK
    UNPACK --> CALC --> OUT
```

---

## 3. `.mvtool` 过程签名、同族对比与生命周期时序图

### 3.1 `Get_Paraxial_Rectangle_Properties.mvtool` 全部 2 个过程签名（`7,681` B）

| # | 过程名 | `access` | 精确参数签名（`io` / `ic` → `oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Get_Paraxial_Rectangle_Properties` | `public` | `io:(Image)` `ic:(ToolHandle, Rectangle)` → `oc:(Front_Segment, Back_Segment, X_Center, Y_Center, Width, Height, Area)` | 校验并过滤 `paraxial_rect` ROI，在像素坐标下计算几何属性及衍生前后段 ROI 数组。 |
| 2 | `Get_Paraxial_Rectangle_Properties_Info` | `public` | `∅` → `oc:(Version, Configuration, Training)` | 宣告顶部默认 `Image`/`Rectangle`、底部隐藏 `Front_Segment`/`Back_Segment`/`Processing_Time`、仅开放单个 ROI 按钮及禁用 `Training`。 |

### 3.2 与同族工具 `Get_Rectangle_Properties.mvtool`（`8,249` B）对比及全量端口矩阵

> **同族差异一眼看穿**：`Get_Rectangle_Properties` 接收旋转 `'rectangle'` ROI，输出比本工具多 `1` 个端口 **`Orientation`**（角度），而尺寸端口命名为 **`Major_Length` / `Minor_Length`**（`sem_type="extent"`）；本工具则移除 `Orientation` 并把该两项改名为 **`Width` / `Height`**（`sem_type="extent.x"` / `"extent.y"`），但底层对 $(2h_1, 2h_2)$ 的提取逻辑却依然完全等价于前者（不按画布绝对水平/竖直重新排序）！

| 区域与默认状态 | 端口名（中 / 英） | `sem_type` & 类型 | 实测语义与注意要点 |
| :--- | :--- | :--- | :--- |
| **顶部默认可见** | `Image`（图像） | `image` (`byte`) | 可选渲染背景；未连接时不报错，黑底正常绘框与计算。 |
| **顶部默认可见** | `Rectangle`（矩形） | `roi` (`12*N`) | 仅接受 `'paraxial_rect'`；全错报 `[100]`，混入 `'circle'`/`'line'` 报 `[1]` 警告并跳过非轴平行项。 |
| **顶部 `+` 默认隐藏** | `Trigger_`（触发器） | `TriggerParameter` | 显式执行时序触发入口。 |
| **底部默认可见** | `X_Center` / `Y_Center` | `coordinates.x` / `y` (`real[]`) | 始终返回像素中心 `Col` / `Row`，忽略 ROI 元组内标定数据。 |
| **底部默认可见** | `Width` / `Height` | `extent.x` / `y` (`real[]`) | **实质为箭头主轴全长 `2*h1` 与法向全长 `2*h2`**；`Phi = ±90°` 时垂直高度反而在 `Width` 输出！ |
| **底部默认可见** | `Area`（面积） | `area` (`real[]`) | `Width * Height` 连续几何乘积（无像素离散化误差，零尺寸退化时输出 `0.0` 不报错）。 |
| **底部默认可见** | `Tool_State` / `Default_Trigger` | `[0; 确定]` / 触发脉冲 | 见 Exp 3 异构错误/警告分层。 |
| **底部 `+` 默认隐藏** | `Front_Segment` / `Back_Segment` | `roi` (`12*N` `'line'`) | 箭尖侧与箭尾侧两条短边线段 ROI（`no_calib` 像素坐标，不在本体画布绘制）。 |
| **底部 `+` 默认隐藏** | `Processing_Time` | `profiling` (`real`) | 毫秒耗时（实测 `1` 矩形约 `0.47–0.59 ms`，`3` 矩形 `0.984 ms`）。 |

### 3.3 生命周期与衍生段联动时序图 (`sequenceDiagram`)

```mermaid
sequenceDiagram
    autonumber
    actor User as 开发者 / 上游对齐工具
    participant Creator as merlic_creator.exe (Qt6 + HDevEngine)
    participant Tool as Get_Paraxial_Rectangle_Properties
    participant Helper as MERLICHelper.hdpl
    participant Seg as Get_Segment_Properties (下游消费)

    Creator->>Tool: Get_Paraxial_Rectangle_Properties_Info()
    Tool-->>Creator: 隐藏 Front_Segment / Back_Segment / Processing_Time, 仅启用 paraxial_rect 绘图钮

    User->>Creator: 绘制轴平行矩形或连接上游 Rectangle ROI (以及可选 Image)
    Creator->>Tool: Get_Paraxial_Rectangle_Properties(Image, ToolHandle, Rectangle)
    Tool->>Helper: Me_get_roi_type 检查类型 (全错置 [100], 混合置 [1])
    loop 对每个 'paraxial_rect' 元素
        Tool->>Helper: Me_get_paraxial_rect(ReturnCalibrated=0) -> (Row, Col, Phi, h1, h2)
        Tool->>Tool: Width=2*h1, Height=2*h2, Area=4*h1*h2
        Tool->>Helper: Me_insert_line 组装 Front_Segment & Back_Segment (no_calib)
    end
    Tool-->>Creator: X_Center, Y_Center, Width, Height, Area, Front_Segment, Back_Segment, Tool_State
    opt 展开并串联下游 Get_Segment_Properties
        Creator->>Seg: 传入 Front_Segment / Back_Segment
        Seg-->>Creator: 高亮紫色边线并读出 X_Start..Y_End, Length, Orientation
    end
```

---

## 4. 非 `easyTouch`、ROI 类型过滤与强制像素域语义

1. **严格单类型按钮约束**：与同时开放全部 5 类绘制器的 `Fit_Circle` / `Fit_Segment` 不同，本工具仅响应 `'paraxial_rect'`。如果上游强行连接输出 `'circle'` 或通用旋转 `'rectangle'`（即便是 `Phi = 0` 的 `'rectangle'` 也不被识别为 `'paraxial_rect'`！），工具通过 `Me_get_roi_type` 字符串辨识精准拦截并报告 `[100; 给定 RO...]`。
2. **强制 `ReturnCalibrated = 0` 像素域语义**：`Fit_Circle` / `Fit_Segment` 会在全员已标定时输出世界坐标（`mm`），而 **`Get_Paraxial_Rectangle_Properties` 严格遵循“像素属性查询工具”定位**——实测 `exp_calib_world.png`（传入附带 `(12.5, 25.0, 0, 10.0, 5.0)` 标定参数的 ROI）输出全套像素数字 `(600, 400, 200, 100, 20000)`，且连同衍生的 `Front_Segment`/`Back_Segment` 也一并清除标定直接转为 `no_calib` 像素坐标，亦因此彻底不存在混合标定退化警告（`exp_calib_mixed.png` 直接 `[0; 确定]`）。

---

## 5. Python 解析几何离线验算与实机精确对齐

针对固定中心 `(Col=600, Row=400)`、全边长 `(200, 100)` 的 `paraxial_rect`，Python 按第 2.4 节闭合公式计算出的 5 角度 `Front_Segment` / `Back_Segment` 起止点与 `merlic_creator.exe` 下游 `Get_Segment_Properties` 实测数据对比如下：

| 注入 `Phi` | `GPRP` 实测 `Width / Height / Area` | Python 预测 `Front_Segment` (`Start -> End`, `Ori`) | Creator 实测 `Front Inspector` 输出 | 最大误差 |
| :---: | :---: | :--- | :--- | :---: |
| **`0.0°`** (`0`) | `200.0 / 100.0 / 20000.0` | `(700, 350) -> (700, 450)`, `Ori = -90.0°` | `700.0, 350.0 -> 700.0, 450.0`, `Ori = -90.0°` | **`0.00000`** |
| **`+90.0°`** ($\pi/2$) | **`200.0 / 100.0`**（画布宽100高200！） | `(550, 300) -> (650, 300)`, `Ori = 0.0°` | `550.0, 300.0 -> 650.0, 300.0`, `Ori = 0.0°` | **`0.00000`** |
| **`-90.0°`** ($-\pi/2$) | **`200.0 / 100.0`**（画布宽100高200！） | `(650, 500) -> (550, 500)`, `Ori = ±180.0°` | `650.0, 500.0 -> 550.0, 500.0`, `Ori = -180.0°` | **`0.00000`** |
| **`180.0°`** ($\pi$) | `200.0 / 100.0 / 20000.0` | `(500, 450) -> (500, 350)`, `Ori = +90.0°` | `500.0, 450.0 -> 500.0, 350.0`, `Ori = 90.0°` | **`0.00000`** |
| **`45.0°`** ($\pi/4$) | `200.0 / 100.0 / 20000.0` | `(635.35534, 293.93398) -> (706.06602, 364.64466)`, `-45.0°` | `635.35534, 293.93398 -> 706.06602, 364.64466`, `-45.0°` | **`0.00000`** |

---

## 6. 实证结论汇总与官方手册核对清单

| 核对维度 | 官方手册（`get_paraxial_rectangle_properties.html`）描述 | `.mvtool` / `.hdpl` / 实机数学核验结论 |
| :--- | :--- | :--- |
| **`Width` / `Height` 与坐标轴关系（关键行为差）** | 称 `X_Center`/`Y_Center` 分别为 x/y 方向中心，`Width`/`Height` 为矩形的“宽度”和“高度”（对应 `extent.x` / `extent.y`） | **重要实证补充**：底层直接输出 `2*Length1` 为 `Width`、`2*Length2` 为 `Height`，**完全不依赖 `Phi` 做图像 X/Y 投影对换**！当手绘矩形箭头垂直（`Phi = ±90°`）时，`Width` 实际返回屏幕垂直高度、`Height` 返回屏幕水平宽度！ |
| **`Phi` 非零倾斜容许度** | 默认认定输入必为与坐标轴平行的矩形 | **实证**：工具未限制 `Phi` 必须为 $k\pi/2$，从外部注入 **`Phi = 45°`** 的 `'paraxial_rect'` 仍可正常渲染倾斜框并正确产出斜边 `Front_Segment` / `Back_Segment`（`[0; 确定]`）。 |
| **世界标定支持与“像素返回”说明** | 中/英文手册第 358/360 行均声称 *"结果以像素返回。。"*（存在重复句号排版笔误） | **实测完全一致**：即便是携带完整世界标定参数的 ROI（`exp_calib_world.png`），输出以及衍生线段均强制按像素返回（底层 `ReturnCalibrated = 0`）。 |
| **异构 ROI 混合过滤** | 未说明传入非 `paraxial_rect`（如 `'circle'` / `'rectangle'`）的容错分级 | **实证**：全非轴平行 ROI 触发 **`[100; 给定 RO...]`** 阻断；混合输入触发 **`[1; 给定 ROI 的...]`** 警告并剔除异类项保留有效 `paraxial_rect` 输出。 |
| **零面积退化与无图像输入** | 未说明 `0` 宽/高矩形状态码；称无 `Image` 则背景为黑 | **实证**：`0 x 0` 与 `200 x 0` 退化均正常输出 **`[0; 确定]`** 与 `Area = 0.0`；无 `Image` 时黑底正常运行。 |

---

## 7. 实机实验矩阵、排错指南与工程最佳实践

### 7.1 `merlic_creator.exe` 实机对照实验矩阵

#### （1）主轴方向 `Phi` 旋转与衍生前后段对照（统一输入 `Center=(600,400), L1=200, L2=100`）

| 实验场景 (`Phi`) | 实测 `Width / Height / Area` | 实测 `Front_Segment` / `Back_Segment`（`Get_Segment_Properties` 读出） | 实证结论 |
| :---: | :---: | :--- | :--- |
| **`Phi = +90°`** ($\pi/2$) | **`200.0 / 100.0`** / `20000` | Front: 顶边 `(550,300)->(650,300)` (`0°`)<br>Back: 底边 `(550,500)->(650,500)` (`0°`) | 箭头朝上：**视觉高 200 宽 100，但 `Width` 仍输出 `200`**！ |
| **`Phi = -90°`** ($-\pi/2$) | **`200.0 / 100.0`** / `20000` | Front: 底边 `(650,500)->(550,500)` (`-180°`)<br>Back: 顶边 `(650,300)->(550,300)` (`-180°`) | 箭头朝下：前/后段彻底对调且线段反向 `180°`。 |
| **`Phi = 180°`** ($\pi$) | `200.0 / 100.0` / `20000` | Front: 左边 `(500,450)->(500,350)` (`+90°`)<br>Back: 右边 `(700,450)->(700,350)` (`+90°`) | 箭头朝左：前段位于左侧边且朝上。 |
| **`Phi = 45°`** ($\pi/4$) | `200.0 / 100.0` / `20000` | Front: `(635.35534,293.93398)->(706.06602,364.64466)` (`-45°`) | **不报非轴平行错**，按精确 $\cos/\sin$ 衍生斜边段！ |

##### 实景截图对照（`Phi` 旋转与前后段）

**1. `Phi = +90°`** ($\pi/2$)：箭头朝上，视觉高 200 宽 100，但 `Width` 仍输出 `200`。

![Phi=+90度垂直矩形宽度仍输出200](./images/exp_phi_pos90.png)

**2. `Phi = -90°`** ($-\pi/2$)：箭头朝下，前段移至底边。

![Phi=-90度前段移至底边](./images/exp_phi_neg90.png)

**3. `Phi = 180°`** ($\pi$)：箭头朝左，前段位于左侧边且朝上。

![Phi=180度前段位于左侧](./images/exp_phi_180.png)

**4. `Phi = 45°`** ($\pi/4$)：正常斜向绘制与衍生前后段，不报非轴平行错误。

![Phi=45度正常斜向绘制与求段](./images/exp_phi_45.png)

#### （2）多 ROI、异构 ROI、标定域与退化边界测试矩阵

| # | 实验场景 | 输入构造 | 实测输出 & `Tool_State` | 实证结论 |
| :-: | :--- | :--- | :---: | :--- |
| **1** | **多矩形元组数组** | `3` 个 `paraxial_rect`（朝向 `0, 90°, 180°`） | `X=[400.0; 750.0; ...`, `W=[120.0; 160.0; ...`<br>`0.984 ms`, `[0; 确定]` | 所有 `7` 个输出端口同步返回等长数组。 |
| **2** | **全旋转矩形 ROI** | 1 个 `'rectangle'`（`Phi=0.5`） | 空输出<br>**`[100; 给定 RO...]`** (`0.317 ms`) | 严格拒绝旋转矩形（应换用 `Get_Rectangle_Properties`）。 |
| **3** | **全圆形 ROI** | 1 个 `'circle'`（`r=100`） | 空输出<br>**`[100; 给定 RO...]`** (`0.314 ms`) | 严格拒绝非矩形 ROI。 |
| **4** | **混合 ROI 过滤** | `1 paraxial_rect + 1 circle + 1 line` | `160.0 / 80.0 / 12800.0`<br>**`[1; 给定 ROI 的...]`** (`0.563 ms`) | **仅报黄色警告 `[1]`**，自动过滤异类只算 `paraxial_rect`。 |
| **5** | **已标定 ROI 输入** | 带世界坐标 `(12.5, 25.0, 0, 10, 5)` 的 `paraxial_rect` | **`600 / 400 / 200 / 100 / 20000`**<br>`[0; 确定]` (`0.517 ms`) | **`ReturnCalibrated=0` 强制像素域输出**（连衍生段亦无标定）。 |
| **6** | **混合标定 + 未标定** | `1` 标定 + `1` `no_calib` | `[500; 700]`, `[200; 120]`, `[0; 确定]` | 全部统一按像素域输出，无冲突报错。 |
| **7** | **零宽/零高退化矩形** | `(0 x 0)` + `(200 x 0)` | `W=[0.0; 200.0], H=[0.0; 0.0], Area=[0.0; 0.0]`<br>**`[0; 确定]`** (`0.699 ms`) | 不做 `Width/Height > 0` 校验，静默返回零面积。 |
| **8** | **未连接 `Image`** | `Image` 断开，1 `paraxial_rect` | 完整计算 `200x100`, `[0; 确定]` (`0.525 ms`) | `Image` 仅作可选视觉底图，断开呈纯黑画布。 |

##### 实景截图对照（多 ROI、异构、标定与退化边界）

**#1 多矩形元组数组**：`3` 个矩形输入同步输出对齐的元组数组。

![3矩形输入输出对齐元组数组](./images/exp_multi_3rects.png)

**#2 全旋转矩形 ROI**：传入旋转矩形触发 `100` 错误。

![传入旋转矩形报100错误](./images/exp_het_rot_rect.png)

**#3 全圆形 ROI**：传入圆形 ROI 触发 `100` 错误。

![传入圆形ROI报100错误](./images/exp_het_circle.png)

**#4 混合 ROI 过滤**：触发警告 `1` 并自动过滤抽取轴平行矩形。

![混合ROI触发警告1并过滤抽取轴平行矩形](./images/exp_het_mixed.png)

**#5 已标定 ROI 输入**：`ReturnCalibrated=0` 强制输出像素坐标。

![已标定ROI仍强制输出像素坐标](./images/exp_calib_world.png)

**#6 混合标定 + 未标定**：统一按像素域输出，无冲突报错。

![混合标定正常按像素输出](./images/exp_calib_mixed.png)

**#7 零宽/零高退化矩形**：不报错，静默返回 `0` 面积。

![零尺寸退化矩形不报错返回0面积](./images/exp_boundary_zero_size.png)

**#8 未连接 `Image`**：未连接图像时黑底正常计算与渲染。

![未连接图像时黑底正常计算](./images/exp_boundary_no_image.png)

---

### 7.2 排错要点与工程最佳实践

1. **为什么竖向绘制的矩形，`宽度 (Width)` 却比 `高度 (Height)` 还大？**
   - **关键陷阱**：如实测 `exp_phi_pos90.png` 所示，本工具把**内部方向箭头主轴长度 `2*Length1` 直接输出为 `Width`**、把垂直长度 `2*Length2` 输出为 `Height`！如果操作员习惯**由上向下**或**由下向上**拖出矩形（导致箭头指向垂直方向 `Phi = ±90°`），`Width` 和 `Height` 的直观视觉含义就会完全颠倒！
   - **解决对策**：统一规范手绘从左向右水平拖拽（`Phi = 0`），或在下游表达式里读取 **`Front_Segment` / `Back_Segment` 坐标差**或校验 `X_Start/X_End` 自行获取严格水平 X-跨度与垂直 Y-跨度；若上游矩形本身可能旋转，直接改用 **`Get_Rectangle_Properties`** 读取 `Major_Length` / `Minor_Length` / `Orientation` 再按 $|\cos\theta|, |\sin\theta|$ 投影换算更安全。
2. **如何直观查看和校准 `Front_Segment` 与 `Back_Segment`？**
   - 由于这两条衍生段不会显示在工具自身的画布上，调试阶段务必临时拖出一个 **`Get_Segment_Properties`（获取段属性）** 连接至 `前段` 或 `后段`，即可在画布直观看到紫线及精确首末坐标（注意区分箭头指向 `Phi = 0` vs `180°` 时前/后段处于左/右边还是上/下边）。
3. **需要将矩形尺寸转为物理毫米（`mm`）时怎么办？**
   - 本工具即使喂入已标定 ROI 仍固定以像素返回全部指标；若工程已完成标定且需要物理尺寸，请接入 **`Calibrate_Image` / `Determine_Pixel_Size` 的像素尺寸** 在 `Evaluate_Expression` 中手工乘以 `mm/px` 比例，或通过 `Measure_Opposite_Edges` 等支持世界域的工具直接测量世界间距。


---

## 8. 阶段 A8a 审核校验与手册对账表 `[观测事实]`

| 核对维度 | 真值 / 核验结果 | 对账说明 |
| :--- | :--- | :--- |
| **`.mvtool` 契约与 `.qm`** | `7,681` B / SHA-256 `ce9c394127af7e63b2a45ca738c240f9352f84f9afcd9be007f04b231cbd63da` / `2` 过程 / `11` `.qm` 词条 | 全部 `7` 个输出均标 `mv=true`，`ReturnCalibrated=0` 强制像素域 |
| **示例命中 / 26.10 RN** | `0 / 37`；`26.10.0` `release_notes.html` **`0`** 处点名 | 保留既有 `16` 张正文铺图 |
| **Mermaid 与旧路径** | 补齐图 ① 架构图与图 ② 原理图达 `4` 类图（`0` HTML 标签） | `0` 处异机旧路径 |
