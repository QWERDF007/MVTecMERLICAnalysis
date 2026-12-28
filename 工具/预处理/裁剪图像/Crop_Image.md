# 裁剪图像（`Crop_Image`）深度逆向分析报告

> **分析对象**：MVTec MERLIC 26.10 预处理工具 `Crop_Image`（界面显示名：**裁剪图像**）  
> **所属目录分类**：`Preprocessing -> Image Transformation`（工具库：**预处理 → 图像转换**）  
> **底层依托**：`D:\wt\MVTec\MERLIC-26.10\tools\Crop_Image.mvtool`（`halcon_version="26.05.0.1"`） + `D:\wt\MVTec\MERLIC-26.10\bin\x64-win64\merlic_creator.exe` + `hdevenginecpp.dll` + `halconcpp.dll` / `halcon.dll`  
> **关联架构文档**：[工具工作区参数、显示与交互机制深度解析](../../../通用/工具工作区参数、显示与交互机制深度解析.md) · [EasyTouch 交互与渲染机制深度解析](../../../通用/EasyTouch交互与渲染机制深度解析.md) · [左侧流程图方案、交互与连线机制深度解析](../../../通用/左侧流程图方案、交互与连线机制深度解析.md) · [对齐图像 (`Align_Image`)](../../对齐/对齐图像/Align_Image.md) · [将区域转换为 ROI (`Convert_Region_to_ROI`)](../ROI/将区域转换为ROI/Convert_Region_to_ROI.md)

---

## 0. 证据来源与实证边界

本报告遵循 **“直接观测事实”与“算法级推断”严格分离** 原则，结合 **REA（`rea@6.10.1`）PE 静态取证**、**工具定义与公共库 XML 解析**、**实机 `merlic_creator.exe` 受控实验（像素回读与 `PrintWindow` 截图）** 以及 **Python 离线像素矩阵核验** 得出结论：

1. **直接观测事实（已实证）**：
   - `merlic_creator.exe` 与 `hdevenginecpp.dll` / `halconcpp.dll` / `halcon.dll` 的 SHA-256、文件大小、PE 安全加固标记、导入表（57 个 DLL）与导出算子符号（经 REA CLI 输出 JSON 核对）。
   - `Crop_Image.mvtool` 明文 `<interface>`、`<docu>` 参数规范与 3 个 `<xb>` 加密过程签名；`MERLICHelper.hdpl` / `ToolShares.hdpl` 中 `Me_allow_only_one_roi` 等公共过程接口与摘要；`tools_zh_CN.qm` / `tools_en_US.qm` 译文表。
   - 官方 3D 高度图示例 `check_correct_filling_in_3d_height_images.mvapp`（工具 ID `32`，`user_given_name="Crop image to ROI"`）的 XML 配置及实机运行状态。
   - 16 组带无损 TIFF 像素输出的受控实验（经 Python/PIL/NumPy/SciPy 逐像素核对）与 `merlic_creator.exe` 实机界面截图（已逐图核验 UI 文字、`Tool_State` 与属性输出）。
2. **算法级推断（由直接黑盒像素核验与 HALCON 导出符号唯一锁定）**：
   - `Crop_Image.mvtool` 内的 `<xb>` HDevelop 脚本源码处于加密状态，且本机未配置 Ghidra/IDA 引擎进行动态指令 Hook；因此 `Crop_Image` 内部具体算子调用链路（先用 `Alignment_Data` 对 ROI 做几何仿射变换，再以 `crop_rectangle2(..., Align='true', Interpolation='bilinear')` 等价形式做单次逆向重采样）属于**由实测像素精度与导出符号推导的算法级确认**——后文第 2 节显示，16 组实测输出的 20 余万像素与该数学模型误差均在 $\le 1$ 灰度级（`uint8` 舍入边界）或 $\le 1.2\times 10^{-4}$（`float32` 浮点精度）以内。

---

## 1. 工具定位、宿主架构与静态取证

### 1.1 工具基本定位

`Crop_Image` 是 MERLIC **预处理 → 图像转换（`Preprocessing -> Image Transformation`）** 类别下的核心几何裁剪算子，用于按单个轴平行矩形 ROI（`paraxial_rect`）或可旋转矩形 ROI（`rectangle`）从输入图像中提取独立的小尺寸子图像 `Cropped_Image`，并将旋转矩形自动摆正（De-rotate）为水平矩形图像，供后续去离群点、平面调平、测量或检测工具处理，从而避免仅裁剪域（保持原图宽高的掩模）带来的无谓内存与算力开销。

### 1.2 宿主程序、核心引擎与库文件静态取证（REA CLI）

通过 `rea@6.10.1` CLI（`--max-file-bytes 104857600`）与 PowerShell/Python 对工具、宿主与 HALCON/HDevEngine 库执行取证，结果如下：

| 目标文件 | 大小 (Bytes) | SHA-256 | 关键静态属性 / 角色 |
| :--- | ---: | :--- | :--- |
| `Crop_Image.mvtool` | 7,622 | `94699C11F3B7EAF06F2F5BC81BE09DB135FE3FA3009FCD42AFEFB44190A35C23` | `file_version="1.2"`，`halcon_version="26.05.0.1"`，含 3 个公开过程 |
| `merlic_creator.exe` | 79,586,168 | `FA753A1EF77BD31441D1F3133A26F444C58DDCD4BA3D427C6A490DA845344B77` | Qt6 + HDevEngine 宿主；57 个导入 DLL；启用 `dynamic_base`、`high_entropy_va`、`nx_compat`、`cfg_instrumented`、`authenticode_present`、`debug_record_present` |
| `hdevenginecpp.dll` | 26,530,168 | `7092D0098DD00472B39B6EEF12B98F77A3FD4C00609483D374EB5AC3DABD4D83` | 1,045 个导出符号；负责解密并执行 `.mvtool` / `.hdpl` 内 `<xb>` 加密过程 |
| `halconcpp.dll` | 6,488,952 | `12B39600F5449B17A95DDDDD7A895801B6ED61886CE0E529D1D38A49BB36A4A6` | 13,824 个导出符号；提供 `HalconCpp::CropRectangle2`、`CropRectangle1`、`CropPart`、`AffineTransImage`、`HHomMat2D` 等 C++ 接口 |
| `halcon.dll` | 73,696,632 | `91678330DC0862EF23352C0CA2BEE4B88B2582A0AA323C2F2355056E7EB26C61` | 7,344 个导出符号；包含底层 C 引擎函数 `HCropImageDomain`、`HBuildCropZoomTrafo`、`HGetQuadCropBox`、`HXLDCropCont` |

### 1.3 `halconcpp.dll` 与 `halcon.dll` 关键裁剪/对齐符号对照

从 REA 导出的 `halcon_exports.json` 与 `halconcpp_exports.json` 中检索到的候选底层算子与 C 函数如下：

| 库文件 | 关键导出符号（代表性签名） | 与 `Crop_Image` 实证关系 |
| :--- | :--- | :--- |
| `halconcpp.dll` | `CropRectangle2` | **核心实测吻合算子**：支持任意旋转角 `Phi`、自动摆正、双线性插值、越界零填充及全通道/浮点像素透传 |
| `halconcpp.dll` | `CropRectangle1` / `CropPart` | 轴平行整数裁剪候选，但**实测被否定**：`paraxial_rect` 半像素中心坐标会触发双线性插值（`240/20` 条纹平滑为 `130`），且局部越界会保持原目标尺寸并补 `0` |
| `halconcpp.dll` | `HomMat2dToAffinePar` / `HHomMat2D` | `Alignment_Data` 6 参数仿射矩阵解析与 ROI 几何变换 |
| `halconcpp.dll` | `AffineTransImage` / `AffineTransImageSize` / `RotateImage` | 未用于整图预对齐后裁剪（实测先变换 ROI 几何中心再减去 `-0.5` 偏移，且仅执行一次重采样） |
| `halcon.dll` | `HBuildCropZoomTrafo` / `HCropImageDomain` / `HGetQuadCropBox` / `HXLDCropCont` | HALCON 内部裁剪与域构建底层例程 |

#### 图 ①：宿主、脚本引擎与裁剪算子分层架构图

```mermaid
flowchart LR
    UI["merlic_creator.exe / merlic_rte.exe (Qt6 + ROI 画布)"] --> HDev["hdevenginecpp.dll (HDevEngine 宿主)"]
    HDev --> MV["Crop_Image.mvtool (3 个加密过程)"]
    MV --> Helper["MERLICHelper.hdpl (Me_allow_only_one_roi)"]
    MV --> HCpp["halconcpp.dll (CropRectangle2 / HHomMat2D)"]
    HCpp --> HC["halcon.dll (HCropImageDomain 底层引擎)"]
```

---

## 2. 核心原理、ROI 交互与像素级数学验证

### 2.1 默认形态与双 ROI 工具栏门控

在 MERLIC 工具库中将 **裁剪图像** 拖入流程图（连接上游图像源、尚未绘制任何 ROI）时，界面状态如图 1 所示：

![Crop_Image 默认未绘制 ROI 状态](images/creator_crop_default.png)

- **左侧画布工具栏门控**：ROI 工具栏中仅启用 2 个图标按钮——**轴平行矩形**（`paraxial_rect`）与**可旋转矩形**（`rectangle`）；其余点、直线段、圆/圆环等按钮呈灰色禁用状态（与 `help/quick_info/zh-cn/Content/Tools/Crop_image/crop_image.html` 一致）。
- **空 ROI 默认透传**：当 `ROI` 参数为空（`[]`）且无上游连接时，工具不会报错，而是以 `Tool_State = [0; 确定]` 透传完整的输入图像（`800×600, 1ch, byte`，见图 2）。

![空 ROI 默认输出属性透传完整图像](images/crop_empty_roi_props.png)

### 2.2 精确几何映射公式与 16 组像素级矩阵验证

#### 图 ②：旋转矩形 + `Alignment_Data` 单次双线性摆正裁剪原理图

```mermaid
flowchart LR
    InROI["输入 ROI (Row, Col, Phi, W, H)"] --> AlignCheck{"Alignment_Data (6 元 HomMat2D)"}
    AlignCheck -- "有效" --> Affine["中心仿射变换 + 角度叠加 (+alpha) + 尺度 (Sx*W, Sy*H)"]
    AlignCheck -- "空 / 非法" --> Keep["保持原 (Row, Col, Phi, W, H)"]
    Affine --> Sample["单次逆向双线性重采样 (对齐至水平轴, 越界填 0)"]
    Keep --> Sample
    Sample --> OutImg["输出 Cropped_Image (round(W') x round(H'), 透传通道与像素类型)"]
```

为彻底拆解 `Crop_Image` 的坐标锚点、尺寸取整规则、旋转方向（`+Phi` 含义）、`Alignment_Data` 作用阶段以及插值内核，我们在合成的 800×600 测试图（含 1 像素角点标定、0.5 像素检测条纹 `240/20`、30° 斜边界与非对称 L 形标记）上执行了受控实验，并提取无损 TIFF 输出用 Python (`scipy.ndimage.map_coordinates`) 逐像素验证。

#### 统一几何变换与逆向重采样数学模型（已通过 16/16 组像素矩阵核验）

设输入 ROI（统一表示为 HALCON 矩形中心与长短轴：对于 `paraxial_rect` 取 $\phi = 0, L_1 = W/2, L_2 = H/2$；对于 `rectangle` 取 $L_1 = \text{Major\_Length}/2, L_2 = \text{Minor\_Length}/2$）中心为 $(r, c)$，全宽/高为 $(W, H)$，角度为 $\phi$：

1. **阶段 A：`Alignment_Data` ROI 几何变换（若传入合法 6 元矩阵）**：
   设 $M = [a_{00}, a_{01}, a_{02}, a_{10}, a_{11}, a_{12}]$ 为 HALCON 行优先二维齐次仿射矩阵：
   $$\begin{bmatrix} r' \\ c' \end{bmatrix} = \begin{bmatrix} a_{00} & a_{01} \\ a_{10} & a_{11} \end{bmatrix} \begin{bmatrix} r \\ c \end{bmatrix} + \begin{bmatrix} a_{02} \\ a_{12} \end{bmatrix}$$
   同时，矩阵的旋转与尺度分量（$S_x, S_y, \alpha$）直接变换 ROI 的主轴角度 $\phi' = \phi + \alpha$ 与全长 $(W', H') = (S_x W, S_y H)$。**注意：若 `Alignment_Data` 长度非 6（例如实测传入 `[1.0, 2.0]`），工具不报错误也不报警告，静默退化为单位矩阵处理。**

2. **阶段 B：输出图像离散尺寸取整与 1:1 采样间距**：
   $$W_{\text{out}} = \operatorname{round}(W'), \qquad H_{\text{out}} = \operatorname{round}(H')$$
   即使在带有缩放因子（如 `S = 1.5`）的 `Alignment_Data` 下，输出宽高也会随 ROI 尺寸缩放（`100×60 -> 150×90`），但**重采样步长仍严格保持源图像 1:1 像素间距**（即裁剪变换后更大尺寸区域的原生像素，而非对图像内容做 1.5 倍上采样放大）。

3. **阶段 C：`crop_rectangle2` 定向双线性逆向映射**：
   输出图第 $(rr, cc)$ 个像素（$0 \le rr < H_{\text{out}},\, 0 \le cc < W_{\text{out}}$）在源图像上的连续采样坐标 $(s_r, s_c)$ 为：
   $$\Delta u_1 = cc - \frac{W' - 1}{2}, \qquad \Delta u_2 = rr - \frac{H' - 1}{2}$$
   $$\vec{u}_1 = (-\sin\phi',\; \cos\phi'), \qquad \vec{u}_2 = (\cos\phi',\; \sin\phi')$$
   $$\begin{bmatrix} s_r \\ s_c \end{bmatrix} = \begin{bmatrix} r' - 0.5 \\ c' - 0.5 \end{bmatrix} + \Delta u_1\,\vec{u}_1 + \Delta u_2\,\vec{u}_2$$
   按 **双线性插值（`bilinear`，`order=1`）** 采样；若 $(s_r, s_c)$ 超出源图边界 $[0, H_{\text{src}}-1] \times [0, W_{\text{src}}-1]$，则以 `0`（黑色）填充。

   > **为什么存在关键的 `-0.5` 偏移？**  
   > 因为 HALCON ROI 元组中的 `(Row, Col)` 采用像素边缘网格坐标（像素 $[0,0]$ 中心在数组坐标 $(0,0)$ 对应的边缘区间中点 $(0.5, 0.5)$ 处）。当 $\phi'=0, W=200, r=200, c=300$ 时，$(r - 0.5) - (200 - 1)/2 = 100$，使得输出索引 $[0..199]$ 恰好零插值精确命中源数组 `src[150:250, 200:400]`（20,000 像素全等，见图 3–4）。但若 `Alignment_Data` 存在，`M` 必须**先**作用于未减 `0.5` 的原始 `(r, c)`，**再**减 `0.5`；若顺序反了，实测最大像素误差将从 `1` 飙升至 `86`（1,424 像素错位）。

![整型轴平行矩形 200x100 画布框选](images/paraxial_int_crop.png)
![整型轴平行矩形 200x100 精确输出](images/paraxial_int_props.png)

#### Python 离线逐像素核验结果总表（16 组带无损 TIFF 实测全量通过）

| 实验编号 | 测试用例描述 | 实测输出 `(H, W)` | 理论预测 `(H, W)` | 最大绝对误差 (`max_diff`) | 平均误差 (`mean_diff`) | 验证结果明细 |
| :--- | :--- | :---: | :---: | ---: | ---: | :--- |
| T01 | `paraxial_int` 整型轴平行 `(200,300, 200×100)` | `(100, 200)` | `(100, 200)` | `0.00000` | `0.00000` | `20000/20000` 全等，`>1: 0` |
| T02 | `paraxial_frac_pos` 半像素中心 `(200.5,300.5)` | `(100, 200)` | `(100, 200)` | `1.00000` | `0.22895` | `>1: 0`（`240/20` 条纹平滑为 `130`） |
| T03 | `paraxial_frac_dim` 小数宽高 `200.6×100.4` | `(100, 201)` | `(100, 201)` | `1.00000` | `0.23254` | `>1: 0`（按 `round` 取整为 `201×100`） |
| T04 | `rot_30deg` 旋转 $+30^\circ$ (`160×80`) | `(80, 160)` | `(80, 160)` | `1.00000` | `0.00453` | `12742/12800` 全等，`>1: 0` |
| T05 | `rot_90deg` 旋转 $+90^\circ$ (`160×80`) | `(80, 160)` | `(80, 160)` | `0.00000` | `0.00000` | `12800/12800` 全等（等价 `np.rot90(..., k=3)`） |
| T06 | `oob_partial` 局部越界 `(40,40, 120×100)` | `(100, 120)` | `(100, 120)` | `0.00000` | `0.00000` | `12000/12000` 全等（顶 10 行/左 20 列补 `0`） |
| T07 | `oob_full` 完全越界 `(-50,-50, 40×40)` | `(40, 40)` | `(40, 40)` | `0.00000` | `0.00000` | `1600/1600` 全等（全黑 `0`，状态 `[0; 确定]`） |
| T08 | `multi_roi` 并联双矩形 ROI（第 1 个 `120×60`，第 2 个 `80×40`） | `(40, 80)` | `(40, 80)` | `0.00000` | `0.00000` | `3200/3200` 全等（命中第 2 个/最新 ROI） |
| T09 | `align_empty` 空 `Alignment_Data = []` | `(60, 120)` | `(60, 120)` | `0.00000` | `0.00000` | `7200/7200` 全等（等同单位阵） |
| T10 | `align_bad_len2` 非法矩阵 `[1.0, 2.0]` | `(60, 120)` | `(60, 120)` | `0.00000` | `0.00000` | `7200/7200` 全等（静默回退单位阵） |
| T11 | `align_translate_p` 纯平移 `[1,0,220,0,1,0]` | `(60, 120)` | `(60, 120)` | `0.00000` | `0.00000` | `7200/7200` 全等（下移 220 行） |
| T12 | `align_rot30_p` 轴平行 ROI + 30° 刚体对齐矩阵 | `(80, 140)` | `(80, 140)` | `1.00000` | `0.03991` | `10753/11200` 全等，`>1: 0` |
| T13 | `align_scale15` 含 1.5 倍缩放对齐矩阵 | `(90, 150)` | `(90, 150)` | `0.00000` | `0.00000` | `13500/13500` 全等（按 `1:1` 源像素间距采样） |
| T14 | `rgb_paraxial` 3 通道 RGB 轴平行裁剪 | `(140, 200, 3)` | `(140, 200, 3)` | `0.00000` | `0.00000` | `84000/84000` 全等 |
| T15 | `rgb_rot30` 3 通道 RGB $+30^\circ$ 旋转裁剪 | `(100, 180, 3)` | `(100, 180, 3)` | `1.00000` | `0.01937` | `52954/54000` 全等，`>1: 0` |
| T16 | `3d_cropped` 官方 3D 高度图 `cookie_1.tif` (`real`) | `(352, 469)` | `(352, 469)` | `0.00012` | `0.00000` | `165050/165088` 误差 $<10^{-5}$，仅 5 像素浮点舍入 $>10^{-4}$ |

### 2.3 执行总流程（Mermaid）

```mermaid
flowchart TD
    Start["触发 Crop_Image 执行 (Image, ROI, Alignment_Data)"] --> CheckEmpty{"ROI 是否为空元组 [] ?"}
    CheckEmpty -- "是" --> PassThrough["直接透传完整输入 Image 至 Cropped_Image"]
    PassThrough --> OkEnd["返回 Tool_State = (0, 确定)"]

    CheckEmpty -- "否" --> FilterROI["遍历 ROI 12-tuple 列表, 过滤非矩形类型"]
    FilterROI --> HasBad{"是否存在 circle/point/segment 等不支持类型?"}
    HasBad -- "是, 且无合法矩形" --> WarnPass["发出警告 (1, 忽略了某些类型不受支持的 ROI...), 透传输入图像"]
    HasBad -- "否, 或过滤后仍有矩形" --> PickLast["选取最后一个有效矩形 ROI (Me_allow_only_one_roi 语义)"]

    PickLast --> CheckZero{"矩形宽或高 <= 0 ?"}
    CheckZero -- "是" --> PassZero["实测返回原尺寸图并保持 Tool_State = (0, 确定)"]

    CheckZero -- "否" --> CheckAlign{"Alignment_Data 是否为 6 元 HomMat2D ?"}
    CheckAlign -- "否 (为空或长度错误)" --> IdentityMat["按单位矩阵处理, 保留原始 (Row, Col, Phi, W, H)"]
    CheckAlign -- "是" --> TransformROI["仿射变换 ROI 中心 (Row, Col), 旋转角 (+alpha) 与尺寸 (Sx*W, Sy*H)"]

    IdentityMat --> CropRect2["执行定向双线性裁剪 (等价 crop_rectangle2 Align=true bilinear)"]
    TransformROI --> CropRect2

    CropRect2 --> Output["输出摆正后的 round(W') x round(H') 图像 (保留全部通道与像素类型, 越界补 0)"]
```

---

## 3. `.mvtool` 接口、三过程协作与全端口矩阵

### 3.1 三个 `<xb>` 公开过程剖析

解包 `D:\wt\MVTec\MERLIC-26.10\tools\Crop_Image.mvtool`，内部包含 3 个加密过程：

| 过程名 | 签名 (`io` / `oo` / `ic` / `oc`) | 职责与调用时机 |
| :--- | :--- | :--- |
| `Crop_Image` | `io:(Image)`, `oo:(Cropped_Image)`, `ic:(ToolHandle, ROI, Alignment_Data)` | 运行时主过程：完成 ROI 类型校验、最新 ROI 筛选、对齐矩阵变换与最终裁剪输出 |
| `Crop_Image_Info` | `oc:(Version, Configuration, Training)` | 工具元数据声明：向 MERLIC 框架注册 `Crop_Image_UpdateParams` 回调及仅支持双矩形 ROI 的画布交互能力 |
| `Crop_Image_UpdateParams` | `ic:(ToolHandle, UpdatedParameterName, ROI)`, `oc:(ROI_Out)` | 参数同步回调：当用户在画布交互绘制或通过数据线修改 `ROI` 时由引擎触发，调用 `Me_allow_only_one_roi` 约束单 ROI 状态 |

```mermaid
sequenceDiagram
    participant User as 用户画布 / 上游连线
    participant Host as merlic_creator.exe (Qt6 UI)
    participant HDev as hdevenginecpp.dll
    participant Proc as Crop_Image.mvtool
    participant Helper as MERLICHelper.hdpl

    Host->>HDev: 加载工具并调用 Crop_Image_Info()
    HDev-->>Host: 注册 paraxial_rect / rectangle 按钮支持与 _UpdateParams 钩子
    User->>Host: 绘制第二个矩形 ROI 或连接多 ROI 元组
    Host->>HDev: 触发 Crop_Image_UpdateParams(ToolHandle, "ROI", ROI)
    HDev->>Helper: 调用 Me_allow_only_one_roi(ToolHandle, ROI)
    Helper-->>HDev: 裁剪/收敛为单一最新 ROI (ROI_Out)
    Host->>HDev: 执行 Crop_Image(Image, Cropped_Image, ToolHandle, ROI, Alignment_Data)
    HDev->>Proc: 执行 ROI 过滤 + Alignment_Data 变换 + 双线性定向裁剪
    Proc-->>Host: 输出 Cropped_Image 与 Tool_State
```

### 3.2 全端口参数矩阵与 `.mvtool` 文档差异预警

| 参数名称 | 中文 UI 名 | 方向 | 数据结构 / 语义类型 | `<docu>` 声明范围 | 实测真实行为（重要修订） |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `Image` | 图像 | 输入 (`io`) | `image` (`multichannel="false"`) | `byte`, `int2`, `uint2`, `real` | **同时原生支持 3 通道 RGB 图像**（`Number_Of_Channels = 3` 实测正常） |
| `Cropped_Image` | 已裁剪的图像 | 输出 (`oo`) | `image` (`multichannel="false"`) | **仅列出了 `byte`** | **`<docu>` 存在漏标**：实测完整保留上游像素类型（如 3D 高度图 `real`/`float32`）及多通道 RGB（3 通道），不会强转为单通道 `byte` |
| `ROI` | ROI | 输入 (`ic`, hidden) | `roi` (12-tuple 序列) | `integer`, `real`, `string` | 仅处理 `paraxial_rect` / `rectangle`；多矩形输入时取**最后一个**而非第一个；非矩形类型触发警告 `[1]` |
| `Alignment_Data` | 对齐数据 | 输入 (`ic`, hidden) | `hom_mat2d` (6 元仿射矩阵) | `real`, `integer` (`[1,0,0,0,1,0]`) | 当传入有效 6 元阵时对 ROI 中心/角度/尺寸做仿射变换；为空或长度非法（如 2 元）时静默按单位阵处理 |
| `Processing_Time` | 处理时间 | 输出 (`oc`, hidden) | `profiling` (`real`, ms) | 框架注入 | 实测 `800×600` 图像局部裁剪约 `0.27 ~ 3.28 ms`（受试平台实测） |
| `Tool_State` | 工具状态 | 输出 (`oc`) | `tool_state` (`[int, string]`) | 框架注入 | `0` = 确定；`1` = 警告（含不支持 ROI 类型） |

### 3.3 `.mvapp` XML 序列化规范示例

从 `check_correct_filling_in_3d_height_images.mvapp`（Tool `id="32"`）提取的真实序列片段：

```xml
<Tool name="Crop_Image" user_given_name="Crop image to ROI" id="32">
  <CtrlParameter tupleType="double" parameter_group="execute" multiValue="true" dynamic="false"
                 input_output="input" hidden="true" semType="hom_mat2d" mixedType="true" name="Alignment_Data">
    <HTuple id="value">
      <value type="real">1</value><value type="real">0</value><value type="real">0</value>
      <value type="real">0</value><value type="real">1</value><value type="real">0</value>
    </HTuple>
  </CtrlParameter>
  <CtrlParameter tupleType="empty" parameter_group="execute" multiValue="false" dynamic="false"
                 input_output="input" hidden="true" semType="roi" mixedType="false" name="ROI">
    <HTuple id="value">
      <value type="string">paraxial_rect</value>
      <value type="real">254.8669950738865</value><value type="real">366.5511089681835</value>
      <value type="real">0</value>
      <value type="real">468.6538090646263</value><value type="real">351.6451301832346</value>
      <value type="string">no_calib</value>
      <value type="real">-1</value><value type="real">-1</value><value type="real">-1</value><value type="real">-1</value>
      <value type="string">{ce27ccb3-4745-4b3d-af6e-4c43a5246138}</value>
    </HTuple>
  </CtrlParameter>
</Tool>
```

---

## 4. 关键交互与设计机制对比分析

### 4.1 旋转矩形 ROI 的定向摆正 vs 轴平行外接框（AABB）

![旋转 +30° ROI 画布显示](images/rot_30deg_crop.png)
![旋转 +30° 摆正输出属性 160x80](images/rot_30deg_props.png)

实测证明（见图 5、图 6）：当绘制或传入 $+30^\circ$ 倾斜、长轴 $160$、短轴 $80$ 的 `rectangle` ROI 时，**`Crop_Image` 不会返回外接大包围盒（AABB），而是沿矩形主轴方向做双线性旋转重采样，输出严格 `160×80` 的水平摆正图像**——测试图中的 $30^\circ$ 斜向黑白边界与直角 L 形标记在输出图中被精准摆正为水平分界线；$+90^\circ$ 旋转时输出与源码 `np.rot90(..., k=3)` 完全一致（12,800 像素 0 误差，见图 7）。

![旋转 +90° 摆正输出属性](images/rot_90deg_props.png)

### 4.2 多 ROI 输入的“最新优先”机制（与手册描述冲突的重大发现）

![多 ROI 画布仅保留最后一个矩形](images/multi_roi_crop.png)
![多 ROI 属性确认输出 80x40（第二个 ROI）](images/multi_roi_props.png)

- **文档冲突点**：中文官方手册称 *“如果连接或绘制了多个 ROI，则仅使用第一个 ROI”*；而 `MERLICHelper.hdpl` 中 `Me_allow_only_one_roi` 注释写明 *“In case the tool receives more than one ROI, it uses the latest ROI.”*
- **实机仲裁结果**：在 `ROI` 元组中依次填入 `ROI_1 = (200, 300, 120×60)` 与 `ROI_2 = (420, 300, 80×40)` 后（图 8、图 9），画布仅渲染第 2 个矩形，`Get_Image_Properties` 实测返回 `Width = 80, Height = 40`，像素与 `src[400:440, 260:340]` 零误差一致！**即实际执行引擎以 `Me_allow_only_one_roi` 的“最后一个/最新 ROI”为准。**

### 4.3 `Alignment_Data` 联动机制及与 `Align_Image` 的本质差异

![30° 刚体对齐矩阵作用下的轴平行 ROI](images/align_rot30_crop.png)
![30° 刚体对齐矩阵裁剪输出 140x80](images/align_rot30_props.png)

如图 10、图 11 所示，即使输入 ROI 类型为轴平行矩形 `paraxial_rect`（$140\times 80$），只要传入包含 $+30^\circ$ 旋转与平移的 `Alignment_Data` 矩阵，`Crop_Image` 会先将矩形跟随对齐矩阵旋转 $+30^\circ$、平移到目标条纹区，然后直接裁出摆正后的 `140×80` 图像。

| 对比维度 | `Crop_Image`（带 `Alignment_Data`） | `Align_Image` + 无对齐 `Crop_Image` |
| :--- | :--- | :--- |
| 变换对象 | 仅对 ROI 几何参数做仿射变换后裁剪 | 先对整幅大图做 `AffineTransImage`（产生整图插值与大内存拷贝）再裁剪 |
| 重采样次数 | **仅 1 次**（直达输出小图区域） | **1 次整图重采样 + 1 次裁剪**（若含旋转则 2 次插值累加模糊） |
| 输出画幅 | 仅输出 ROI 大小（如 `140×80`），节省下游算力 | 若不裁剪则输出全画幅，算子耗时随原图分辨率上升 |
| 适用场景 | 局部单区域高精度追踪提取 | 需要多下游工具共享统一对齐后全幅坐标系时 |

---

## 5. 官方 3D 高度图案例与多数据类型剖析

在官方应用 `D:\wt\MVTec\MERLIC-26.10\examples\mvapps\check_correct_filling_in_3d_height_images.mvapp` 中，`Crop_Image`（ID `32`）紧接在 `Convert_Disparity_To_Height_Image`（ID `31`）之后、`Remove_Outlier_Pixels`（ID `33`）之前，负责将 `480×640` 的 `Calibrated_Height_Image` 裁剪至 `469×352` 的饼干料盘工作区。

![官方 3D 高度图示例中的 Crop_Image 工具](images/official_crop_3d_height.png)
![官方 3D 高度图裁剪后输出属性为 real](images/crop_3d_props.png)

实机运行及 TIFF 像素矩阵核对（见图 12、图 13）证实：
1. `Convert_Disparity_To_Height_Image` 输出的是 **32 位浮点型（`Pixel_Type = real` / `float32`）** 物理高度图，高度范围 `[0.0, 79.9966]`。
2. 经过 `Crop_Image`（ROI `468.6538 × 351.6451`）后，`Cropped_Image` 精确输出 **`Width = 469, Height = 352, Number_Of_Channels = 1, Pixel_Type = real`**，物理高度值直接参与 `0.2 ~ 0.35` 米阈值判断（偏差 $\le 1.2\times 10^{-4}$）。这说明 `Crop_Image.mvtool` 中 `<docu>` 将 `Cropped_Image` 仅标注为 `byte` 属于历史文档遗漏，真实引擎原生支持 `real` 与 `RGB` 多通道输出。

---

## 6. 官方手册表述与实测行为一致性核查表

| 核查项目 | 官方手册 / `.mvtool <docu>` 描述 | 实机 `merlic_creator.exe` + Python 验证结果 | 一致性判定 |
| :--- | :--- | :--- | :---: |
| ROI 类型支持 | 仅支持矩形 ROI（轴平行/可旋转矩形） | 正确；传入 `circle` 触发警告 `[1]` 并透传原图 | ✅ 一致 |
| 旋转矩形输出 | 返回与坐标轴平行的已裁剪摆正图像 | 实测 $+30^\circ$/$+90^\circ$ 均摆正为水平 `W×H` 图像 | ✅ 一致 |
| 多通道彩色图像 | 手册称会处理所有通道；`<docu>` 却标 `multichannel="false"` | 实测 RGB 3 通道完全保留 (`Number_Of_Channels = 3`) | ⚠️ 文档内部矛盾，实测支持多通道 |
| 高度图 `real` 输出 | `<docu>` 仅列 `Cropped_Image` 为 `byte` | 官方 3D 示例与实测均输出 `Pixel_Type = real` (`float32`) | ❌ `<docu>` 遗漏 `real`/`int2`/`uint2` |
| **多 ROI 优先级** | 中文手册称“**仅使用第一个 ROI**” | 实测双矩形 ROI 均取**第二个（最新）ROI** (`Me_allow_only_one_roi`) | ❌ **手册与实际实现相反** |
| ROI 越界行为 | 手册未说明越界是截断、报错还是补零 | 实测局部越界/全越界均**保持原目标尺寸并在图外补 `0`**，状态 `[0; 确定]` | ℹ️ 重要隐含行为补全 |

---

## 7. 受控实验矩阵、实机界面图集与排障指南

### 7.1 关键边界条件与异常实机截图

#### 1. 局部越界与完全越界（零填充保尺寸）
![局部越界输出 120x100 顶部与左侧补零](images/oob_partial_props.png)
![完全越界仍返回 Tool_State=确定](images/oob_full_crop.png)
![完全越界输出 40x40 全黑图像](images/oob_full_props.png)

- **图 14 (`oob_partial_props.png`)**：ROI 中心 `(40, 40)`、尺寸 `120×100`（上越界 10 px、左越界 20 px），输出尺寸仍严格保持 `120×100`，图外区域全部自动填充像素值 `0`。
- **图 15–16 (`oob_full_crop.png`, `oob_full_props.png`)**：ROI 完全落在图像外部 `(-50, -50, 40×40)`，**工具既不报错也不警告**，直接输出 `40×40` 全零图像（`Tool_State = [0; 确定]`）。工程上若需防呆，必须在下游对平均灰度或有效区域面积做二次判别。

#### 2. 多通道 RGB 旋转裁剪 & 小数宽高取整
![RGB 3通道 +30° 旋转裁剪输出](images/rgb_rot30_props.png)
![小数宽高 200.6x100.4 取整输出 201x100](images/paraxial_frac_dim_props.png)

- **图 17 (`rgb_rot30_props.png`)**：输入 `800×600×3` 彩色图，旋转 `+30°` 裁剪后输出 `180×100`、`通道数量 = 3`、`像素类型 = byte`，各通道独立插值无串色。
- **图 18 (`paraxial_frac_dim_props.png`)**：小数尺寸 `Width = 200.6, Height = 100.4` 按最近整数四舍五入输出 `Width = 201, Height = 100`（居中按原始未取整半宽做双线性定位）。

#### 3. 异常输入与错误/警告状态实测
![非矩形 Circle ROI 触发警告](images/err_non_rect_circle.png)
![零尺寸 ROI 透传完整图像且状态为确定](images/err_zero_size.png)
![非法 Alignment_Data 长度 2 静默回退](images/err_bad_align.png)
![断连 Image 输入端口时自动绑定默认黑图](images/err_no_image.png)

| 异常实验场景 | 截图索引 | 实测 `Tool_State` | 实际输出图像行为 | 排障与工程建议 |
| :--- | :---: | :--- | :--- | :--- |
| 上游连入 `circle` 等非矩形 ROI | 图 19 (`err_non_rect_circle.png`) | `[1; 忽略了某些类型不受支持的 ROI。仅支持“矩形”或“与坐标轴平行的矩形”类型的 ROI。]`（黄色警告） | 忽略无效 ROI；若无合法矩形则透传原图 | 确认上游导出的是 `paraxial_rect` 或 `rectangle`，勿传 `circle`/`segment`/`point` |
| 矩形宽高为 `0×0` | 图 20 (`err_zero_size.png`) | `[0; 确定]` | 退化为透传完整输入图（不缩放为 `0×0`） | 动态表达式生成 ROI 时务必用 `max(Width, 1)` 防零尺寸意外透传大图 |
| 非法 `Alignment_Data`（例如 `[1.0, 2.0]`） | 图 21 (`err_bad_align.png`) | `[0; 确定]` | 静默忽略对齐矩阵，按未对齐原坐标裁剪 | 务必确认上游对齐工具成功输出了 6 元素 `HomMat2D`，否则位置漂移不会触发红灯报警 |
| `Image` 端口未连接 | 图 22 (`err_no_image.png`) | `[0; 确定]` | 宿主绑定默认黑色空图并按 ROI 裁剪 | 检查 ToolFlow 数据线是否意外断开 |

### 7.2 现场常见问题排查表

| 现场症状 | 根本原因 | 验证与解决手段 |
| :--- | :--- | :--- |
| 连接了两个检测工具的 ROI，结果却裁成了第 2 个或位置不对 | `Crop_Image` 内部 `Me_allow_only_one_roi` 取最后一个（最新）有效矩形，而非手册所说的第 1 个 | 上游若输出多 ROI 元组，请用 `Evaluate_Expression` 截取目标单 ROI（12 个元素片段 `[0:11]`）再传入 |
| 轴平行整数裁剪后图像突然变模糊（对比度下降） | 输入 `Row` 或 `Col` 来自浮点计算（如 `.5` 坐标），即使 $\phi=0$ 也会触发双线性插值 | 对轴平行像素级硬裁剪需求，将中心坐标对齐至整数，且保持偶数尺寸与整像素起始位置对齐 |
| 裁剪后下游 3D 高度阈值工具报错或全黑，怀疑被转成了 8 位 `byte` | 并非转换问题（实测保留 `real`）；多半是 ROI 局部越界区域被 `Crop_Image` 填为 `0.0`，干扰了最小灰度或背景统计 | 检查是否启用了 ROI 边界约束，或在下游 `Remove_Outlier_Pixels` 设置合理的最小阈值屏蔽越界补零区 |
| 传入倾斜物体与 `Alignment_Data` 后，输出区域边缘出现大片纯黑三角 | 跟随旋转后的 ROI 有一角超出原图画幅边界 | 在采样视场或前序工位留足余量，或检查 `Alignment_Data` 是否异常（需满 6 元且与工具坐标系一致） |

---

## 8. 阶段 A7a 审核校验与手册对账表 `[观测事实]`

| 核对维度 | 真值 / 修正结果 | 对账说明 |
| :--- | :--- | :--- |
| **`hdevenginecpp.dll` SHA-256** | `7092D0098DD00472B39B6EEF12B98F77A3FD4C00609483D374EB5AC3DABD4D83` | 复核完整 `64` 位 SHA-256，与 `REA与实机取证台账.md` 一致 |
| **`.mvtool` 契约与 `.qm`** | `7,622` B / `3` 过程 / `halcon="26.05.0.1"` / `6` `.qm` 词条 | `Cropped_Image` `<docu>` 仅列 `byte`，实测透传 `real` 与 RGB 3 通道 |
| **示例命中与双语手册勘误** | **`1 / 37`**（`check_correct_filling_in_3d_height_images.mvapp`，`#32`） | `en-us` 与 `zh-cn` 手册均错拼为 `check_correct_filling_on_3d_height_images.mvapp`（`in` → `on`） |
| **REA 复用与 26.10 RN** | 复用 `ev_477b9d36aac1de5ce5a724433aeb074d02c6497bd9f8adccc409594c2dd294e` | `26.10.0` `release_notes.html` **`0`** 处点名；补齐图 ① 架构图与图 ② 原理图达 `4` 类 Mermaid 图 |
