# `Align_Image`（对齐图像）逆向分析与修正版技术说明

> **分析目标**：[`merlic_creator.exe`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/merlic_creator.exe) 中的「对齐图像」（`Align_Image`）工具  
> **工具源文件**：[`Align_Image.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Align_Image.mvtool)（`5,556` B，`halcon_version="26.05.0.1"`，仅含 **2** 个过程；`<xb>` 过程体加密）  
> **官方手册**：[中文手册 `align_image.html`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/help/manual/zh-cn/Content/Tool_reference/Alignment/align_image.html) | [快速提示](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/help/quick_info/zh-cn/Content/Tools/Align_image/align_image.html)  
> **对照审查基准**：[`Align_Image.md`（原参考文档）](file:///D:/Project/MVTec%20MERLIC工具说明/分析/通用/工具/对齐/对齐图像/Align_Image.md)

---

## 0. 实证边界声明（观测事实 vs 算法推断 vs 未知项）

1. **直接观测事实**：
   - **PE 宿主架构（REA CLI）**：已在对 [`merlic_creator.exe`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/merlic_creator.exe) 的分析中证实其通过 `hdevenginecpp.dll` + `halconcpp.dll` 调度 `.mvtool` 过程。
   - **`.mvtool` 真实结构**：[`Align_Image.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Align_Image.mvtool) 全文仅 **116** 行，**仅导出 `Align_Image` 与 `Align_Image_Info` 2 个过程**（**不存在 `_Init`、`_Train*`、`_Save`、`_Load` 或 `_UpdateParams`**）。
   - **`.mvapp` 工程与实机测试**：提取 [`check_single_switches.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/check_single_switches.mvapp) 与 [`detect_anomalies_of_bottles.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/detect_anomalies_of_bottles.mvapp) 的 `merlic_program.xml`，并在 [`merlic_creator.exe`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/merlic_creator.exe) 中实测了空矩阵直通、上游报错传播、畸形矩阵 `[1.0, 2.0]` 报错（`[100; 执行对齐转换时出错。]`）以及 RGB 彩色图像重采样输出。
2. **算法级推断**：
   - 基于过程签名、`Alignment_Data`（`参考坐标 -> 当前坐标` 刚体矩阵）与实测黑色边缘填充/`Adapted_Alignment_Data = [1,0,0,0,1,0]` 结果，推断内部在 `|Alignment_Data| == 0` 时直接原图透传，否则按 `Alignment_Data` 对输入图像执行整图仿射逆向重采样（等价 HALCON `affine_trans_image` 族），并输出单位矩阵作为 `Adapted_Alignment_Data`。
3. **未观测 / 未知项**：
   - `.mvtool` 的 `<xb>` 加密体未解密，因此具体的插值核选项（`bilinear` / `constant` 等）、`invert_matrix` 内部写法及异常码 `100` 处的精确分支条件属于加密实现细节。

---

## 1. 宿主与工具职责边界

| 层级 | 组件 | 真实职责 |
| :--- | :--- | :--- |
| **宿主层** | [`merlic_creator.exe`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/bin/x64-win64/merlic_creator.exe) | 调用 `Align_Image_Info` 获取版本/配置元数据；管理标准字段（`Tool_State`、`Processing_Time`、`Default_Trigger`/`Trigger_`）；运行期把上游（如 `通过匹配确定对齐` / `确定与直线边缘对齐` / `旋转图像`）的 `Alignment_Data` 传入 `Align_Image`。**不调用也不存在 `Align_Image_Init`**。 |
| **工具逻辑层** | [`Align_Image.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Align_Image.mvtool) | 极简纯变换算子封装：无训练状态、无离线序列化、无 ROI 绘制需求（`_Info` 未启用训练模式与额外 ROI 工具）。 |

---

## 2. 功能定位、实景界面与整图变换数学原理

### 2.1 一句话概括功能
**将上游对齐工具（或 `Rotate_Image`）输出的 2D 齐次变换矩阵 `Alignment_Data` 实际作用到整张输入图像 `Image` 的每一个像素上，生成“旋正/摆正回参考姿态”的新图像 `Aligned_Image`（保留原图画布尺寸、越界处填充纯黑 `0`，并保留 RGB 全彩色通道），同时输出单位矩阵 `Adapted_Alignment_Data = [1, 0, 0, 0, 1, 0]`。**

> **核心区别**：MERLIC 中绝大多数工具接入 `Alignment_Data` 后**只旋转/平移自己的轻量化检测 ROI 坐标**而不改变原图；**`Align_Image` 是唯一真正把 `Alignment_Data` 用于重构输出整张新图像的对齐工具**。

### 2.2 MERLIC Creator 真实界面实景对照

#### 图 1：单开关检测工程中的 `Align_Image` 实景界面（`check_single_switches.mvapp`）

![MERLIC Creator 中对齐图像实景界面](./images/creator_align_image_switches.png)

- **界面要点**：
  - 顶部接入两条蓝线：来自 `从文件获取图像` 的 `图像` 与来自 `通过匹配确定对齐` 的 `对齐数据`；
  - 本工具**没有任何右上/左上超参数、没有任何训练区**，图形窗口直接显示已对齐输出图 `Aligned_Image`；
  - 底部端口仅展示 `已对齐的图像`、`调整的对齐数据`、`处理时间`（通过 `+` 展开，实测 **`0.551 ms`**）与 `工具状态 = [0; 确定]`；随后把 `已对齐的图像` 传入下游 `通过灰度特征检查存在状态`。

#### 图 2：大角度旋转瓶口旋正与黑边填充实景（`detect_anomalies_of_bottles.mvapp`）

![旋转瓶口图像经 Align_Image 旋正后的黑边填充实景图](./images/creator_align_image_bottles_tilted.png)

- **界面要点**：
  - 上游 `通过匹配确定对齐` 对略带倾斜的瓶口图像输出位姿对齐矩阵后，经 `Align_Image` 重采样生成 **`Aligned_Image`**（耗时 `1.258 ms`）；
  - 图形窗口清晰可见：**整张图像围绕对应中心旋正，原画布外旋转露出的三角区域统一填充纯黑像素（灰度 `0`）**，输出图像尺寸保持不变，随后送入固定矩形视野的深度学习异常检测节点 **`Detect anomalies of bottles`**。

### 2.3 底层数学原理与工程取舍

1. **为什么“旋转变换矩阵”能把当前歪斜图像摆正回训练参考姿态？**
   - 前序对齐工具输出的 `Alignment_Data` 是 6 元 2D 刚体/仿射矩阵 $A = \begin{bmatrix} m_{00} & m_{01} & m_{02} \\ m_{10} & m_{11} & m_{12} \\ 0 & 0 & 1 \end{bmatrix}$，其映射方向为 **参考坐标系 $\mathbf{p}_{\text{ref}} \to$ 当前图像坐标系 $\mathbf{p}_{\text{cur}}$**：
     $$\mathbf{p}_{\text{cur}} = A \cdot \mathbf{p}_{\text{ref}}$$
   - 在生成 `Aligned_Image` 时，为了把原图拉回**参考姿态网格**上，需采用图像重采样的标准“**目标反查源像素**（Backward Mapping）”计算逻辑：对于输出图 `Aligned_Image` 的每一个像素坐标 $\mathbf{p}_{\text{ref}}$，直接乘以 $A$ 得到它在当前输入图 `Image` 中的浮点位置 $A \cdot \mathbf{p}_{\text{ref}}$，再通过双线性插值回填灰度/色彩值：
     $$I_{\text{Aligned}}(\mathbf{p}_{\text{ref}}) = I_{\text{Image}}\big(A \cdot \mathbf{p}_{\text{ref}}\big)$$
   - 若落点 $A\cdot\mathbf{p}_{\text{ref}}$ 超出 `Image` 定义域边界，对应输出像素被填充为 `0`（图 2 中的纯黑边缘）。

2. **为什么输出 `Adapted_Alignment_Data` 恒为单位阵 `[1, 0, 0, 0, 1, 0]`？**
   - 经 `check_single_switches.mvapp` 与 `detect_anomalies_of_bottles.mvapp` 实测提取，`Adapted_Alignment_Data` 在两个工程中均严格等于 **`[1.0, 0.0, 0.0, 0.0, 1.0, 0.0]`**（$\theta = 0^\circ,\; T_x = T_y = 0$）。
   - 因为 `Aligned_Image` 本身已经被拉回到参考坐标基准下，若下游有工具仍强制要求接入 `Alignment_Data` 端口，接入该单位阵相当于“零偏移/无变换”，保证不会把旋转矩阵重复叠加两次。

3. **实测解决 `.mvtool` 与手册的 RGB 多通道矛盾（图 3 实证）**
   - `.mvtool` 的 `<docu>` 中将 `Image` 标为 `<multichannel>false</multichannel>`，但官方手册声称*“如果将彩色图像作为输入图像，彩色图像的所有通道都将用于处理”*。
   - **实测裁决**：向 `Align_Image` 输入 `2448×2048` 全彩 RGB 图 `cable_11.png` 并赋予 `20°` 旋转矩阵后（见图 3），`Aligned_Image` **完整保留 R/G/B 三通道彩色输出**（耗时 `4.046 ms`，黑边填充 `(0,0,0)`），证实官方手册说明正确、`<docu>` 字段标注过时。

#### 图 3：RGB 彩色大图 `20°` 仿射重采样实测（`cable_11.png` 实测）

![Align_Image 处理 2448x2048 RGB 彩色图像保留全彩色通道的实景图](./images/creator_align_image_rgb_warp.png)

4. **何时必须用 `Align_Image`？何时不要用？**
   - **必须使用**：下游节点**本身不支持 `Alignment_Data` 输入**（如 [`Detect_Anomalies`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/detect_anomalies_of_bottles.mvapp)、部分灰度对比/深度学习检测或固定方向滤波器），必须把工件图像本身摆正后才能喂入网络或对比模板。
   - **尽量避免**：若下游节点（如 `Recognize_Color`、`Measure_Circle`、`Read_Text_And_Numbers`）原生支持 `Alignment_Data` 端口，直接传矩阵让 ROI 随动可避免每帧重采样全图像素的耗时与插值模糊损失（`2448×2048 RGB` 重采样耗时 `~4 ms`，且旋转插值会轻微平滑边缘锐度）。

---

## 3. `.mvtool` 全部 2 个过程签名全集

提取自 [`Align_Image.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Align_Image.mvtool)（仅 2 个 `public` 过程，无 `_Init`、无本地过程）：

| # | 过程名 | 作用域 | 精确参数签名（`ic` / `io` → `oo` / `oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Align_Image` | `public` | `ic:(ToolHandle, Alignment_Data) io:(Image)` → `oo:(Aligned_Image) oc:(Adapted_Alignment_Data)` | **主执行过程**：校验并按 `Alignment_Data` 重采样输入图像（若空输入则直通透传），返回 `Aligned_Image` 与单位对齐阵 `Adapted_Alignment_Data`。 |
| 2 | `Align_Image_Info` | `public` | `∅` → `oc:(Version, Configuration, Training)` | **元数据宣告**：声明工具版本、面板无额外参数、无训练模式、无交互 ROI 绘制按钮。 |

---

## 4. 完整参数与结果端口全解

| 方向 | 端口名（中/英） | `base_type` / `sem_type` | 默认可见 | 含义与实测细节 |
| :---: | :--- | :--- | :---: | :--- |
| **输入 (`io`)** | `Image`（图像） | `iconic (byte)` / `image` | 是 | 待对齐图像，仅支持 `byte` 深度；**实测支持 RGB 多通道彩色图像并完整保留彩色输出**。 |
| **输入 (`ic`)** | `Alignment_Data`（对齐数据） | `ctrl (real, integer, string)` / `hom_mat2d` | 是 | 来自上游对齐工具的 6 元仿射变换矩阵；**未连接（为空 `[]`）时直通输出原图**，不报错。 |
| **内部 (`ic`)** | `ToolHandle` | `ctrl (integer)` / `tool_handle` | 否（宿主透传） | 宿主句柄（工具本身无复杂内部字典状态）。 |
| **输出 (`oo`)** | `Aligned_Image`（已对齐的图像） | `iconic (byte)` / `image` | 是 | 变换后的整张图像（与原图同分辨率，旋转越界区域填 `0` 黑色）。 |
| **输出 (`oc`)** | `Adapted_Alignment_Data`（调整的对齐数据） | `ctrl (real)` / `hom_mat2d` | 是 | 恒为单位矩阵 `[1.0, 0.0, 0.0, 0.0, 1.0, 0.0]`，表征已对齐图像自身的零位姿。 |
| **输出 (`oc`)** | `Tool_State`（工具状态） | `ctrl (mixed)` / `tool_state` | 是 | 正常为 `[0, Me_tr{"context":"Tool_State","text":"Ok"}]`；传入畸形矩阵实测报 `[100; 执行对齐转换时出错。]`。 |
| **附加结果 (`oc`)** | `Processing_Time`（处理时间） | `ctrl (double)` / `profiling` | **否（`+`）** | 单次执行耗时（ms）。 |
| **宿主触发** | `Default_Trigger` | `TriggerParameter` | 是 | 驱动下游串行节点。 |

---

## 5. 工具流程图与全生命周期时序图

### 5.1 内部执行流程图 (`flowchart TD`)

```mermaid
%%{init: {'themeVariables': {'fontSize': '16px'}, 'flowchart': {'nodeSpacing': 22, 'rankSpacing': 28}}}%%
flowchart TD
    INFO["Align_Image_Info()<br/>汇报版本与界面无训练/无ROI配置（注：工具不含 _Init）"]
    EXEC["主执行 Align_Image(ToolHandle, Image, Alignment_Data)"]
    CHK_EMPTY{"|Alignment_Data| == 0 ?<br/>（未连线或上游失败传递空值）"}
    PASS["旁路直通：Aligned_Image = Image<br/>Adapted_Alignment_Data = [1,0,0,0,1,0]"]
    CHK_MAT{"矩阵长度为 6 且合法?"}
    WARP["执行整图仿射重采样（支持多通道RGB）<br/>越界填 0，输出 Aligned_Image 与单位阵"]
    ERR["输出空黑图 / 状态异常<br/>Tool_State=[100, 执行对齐转换时出错。] 并标红节点"]
    DONE["Tool_State=[0, 确定] -> Default_Trigger"]

    INFO --> EXEC --> CHK_EMPTY
    CHK_EMPTY -- "是" --> PASS --> DONE
    CHK_EMPTY -- "否" --> CHK_MAT
    CHK_MAT -- "是" --> WARP --> DONE
    CHK_MAT -- "否" --> ERR
```

### 5.2 全生命周期调用时序图 (`sequenceDiagram`)

```mermaid
%%{init: {'themeVariables': {'fontSize': '15px'}}}%%
sequenceDiagram
    autonumber
    actor User as 开发者 / 运行态触发
    participant Creator as merlic_creator.exe
    participant Upstream as 上游对齐工具 (Matching / Straight_Border)
    participant AlignImg as Align_Image.mvtool
    participant Down as 下游检测工具 (如 Detect_Anomalies)

    Creator->>AlignImg: Align_Image_Info()
    AlignImg-->>Creator: Version, Configuration, Training (均无交互训练状态)

    loop 每帧执行 (F5 / F6 / Trigger)
        User->>Creator: 触发运行
        Creator->>Upstream: 计算当前帧 Alignment_Data
        Upstream-->>Creator: 返回 6 元 hom_mat2d（失败时返回空元组）
        Creator->>AlignImg: Align_Image(ToolHandle, Image, Alignment_Data)
        alt Alignment_Data 合法（6 元仿射阵）
            AlignImg-->>Creator: Aligned_Image(重采样旋正图), Adapted_Alignment_Data=[1,0,0,0,1,0], [0, Ok]
        else Alignment_Data 为空（未连线或上游失败）
            AlignImg-->>Creator: 旁路透传 Image，[0, Ok]（不标红！）
        else Alignment_Data 格式非法（如长度 != 6）
            AlignImg-->>Creator: Tool_State=[100, 执行对齐转换时出错。]，节点标红 ×
        end
        Creator->>Down: 传入 Aligned_Image (及可选 Adapted_Alignment_Data)
    end
```

---

## 6. 官方示例工程实测配置汇总

以下数据均提取自 [`examples/mvapps/`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps) 中全部 **2** 个使用 `Align_Image` 的官方 `.mvapp` 内 `merlic_program.xml`：

| 示例工程 | 节点 ID | 上游 `Alignment_Data` 实测值与转角 | `Adapted_Alignment_Data` | XML 耗时 (`ms`) | 实机实测耗时 (`ms`) | 下游消费者 |
| :--- | :---: | :--- | :--- | ---: | ---: | :--- |
| [`check_single_switches.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/check_single_switches.mvapp) | `#62` | `[0.999992, 0.004015, 11.759327, -0.004015, 0.999992, -2.975956]`<br>转角 `θ = -0.2301°`，`det = 1.000000` | `[1.0, 0.0, 0.0, 0.0, 1.0, 0.0]` | `1.552` | `0.551` | `#63(Check_Presence_With_Gray_Features).Image` |
| [`detect_anomalies_of_bottles.mvapp`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/mvapps/detect_anomalies_of_bottles.mvapp) | `#84` | `[0.944634, -0.328127, 209.419765, 0.328127, 0.944634, -175.143617]`<br>转角 `θ = +19.1551°`，`det = 1.000000` | `[1.0, 0.0, 0.0, 0.0, 1.0, 0.0]` | `3.374` | `1.258` | `#85(Detect_Anomalies).Image` |

---

## 7. 原参考文档纠偏清单与异常处理实测

### 7.1 对原 [`Align_Image.md`](file:///D:/Project/MVTec%20MERLIC工具说明/分析/通用/工具/对齐/对齐图像/Align_Image.md) 的修正说明

| 原文档位置 | 原文问题 | 修正后事实 |
| :--- | :--- | :--- |
| 第 4.2 节第 94 行 & 第 6 节第 131 行 | 时序图中调用 `Align_Image_Init(ToolHandle)` | **虚构过程**：[`Align_Image.mvtool`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/tools/Align_Image.mvtool) 中**并不存在 `Align_Image_Init`**，全文仅 2 个过程（`Align_Image` 与 `Align_Image_Info`）。 |
| 第 3 节第 57 行 & 第 6 节第 135 行 | 称*“刚体对齐免重采样机制 / 自动随动变换搜索区且免整图重采样”* | **核心概念完全相反（模板误复制）**：`Align_Image` **本身就是整图重采样工具**，没有搜索 ROI，反而是专门为了把整张图像物理旋转/平移后输出给不支持 ROI 随动的下游节点。 |
| 第 3 节第 56 行 | 称*“官方工具开发模板 `Check_Wafer.hdpl` 中的分支逻辑直接验证了……整图 `affine_trans_image`”* | **失实引用**：核查 [`Check_Wafer.hdpl`](file:///E:/Softwares/MVTec/merlic/MERLIC-26.10/examples/tool_development/tool_templates/Check_Wafer.hdpl) 全部 204 行源码可知，该模板根本未调用 `affine_trans_image`，其 `AlignmentData` 形参只是接口占位符。 |
| 端口文档 | 未解决 `.mvtool` `<multichannel>false</multichannel>` 与手册 RGB 描述间的矛盾，且未实测空输入与错误码 | 已通过 `cable_11.png` RGB 实测证实 **`Aligned_Image` 保留全彩色通道**；同时实测出空输入直通机制与错矩阵错误码 `[100; 执行对齐转换时出错。]`。 |

### 7.2 边界异常行为实测矩阵（`merlic_creator.exe` 实机验证）

| 实测工况 | 实测 `Tool_State` 与耗时 | 画布输出与工程风险说明 |
| :--- | :--- | :--- |
| **1. `Alignment_Data` 未连接 / 为空 `[]`**（图 4） | **`[0; 确定]`**（`0.291 ms`） | 工具旁路直通原图，不进行黑边填充也不报错。 |
| **2. 上游对齐节点匹配失败（亮红 `×`）但仍沿用同一串联流程**（图 5） | 上游节点亮红 `×`，但 **`Align_Image` 自身依然返回 `[0; 确定]`**（`0.887 ms`） | **重要产线排错坑**：当上游 `通过匹配确定对齐` 失败并输出空 `Alignment_Data` 时，`Align_Image` 不会自身报红，而是直接把**未对齐原图直通送给下游检测节点**！因此必须监控上游对齐节点的 `Tool_State`（或用条件分支拦截），不能只看 `Align_Image` 的绿色状态。 |
| **3. 传入非法格式的 `Alignment_Data`**（如手动写入 2 元数组 `[1.0, 2.0]`）（图 6） | **`[100; 执行对齐转换时出错。]`**（`0.406 ms`），节点及下游全线亮红 `×` | 矩阵维度或数值非合法 `hom_mat2d` 时捕获异常，输出空黑帧并通过 `Tool_State` 错误码 `100` 阻断后续工具。 |

#### 图 4：`Alignment_Data` 未连接时的空矩阵旁路直通实景

![Alignment_Data 为空时 Align_Image 旁路直通输出原图的实景图](./images/creator_align_image_empty_passthrough.png)

#### 图 5：上游匹配工具失败时 `Align_Image` 仍返回 `[0; 确定]` 的隐患对照

![上游匹配失败但 Align_Image 返回确定的流程链路实景图](./images/creator_align_image_error_state.png)

#### 图 6：传入非法 `Alignment_Data` 时报错 `[100; 执行对齐转换时出错。]`

![传入畸形矩阵时 Align_Image 触发错误码 100 标红报错的实景图](./images/creator_align_image_invalid_matrix_error.png)
