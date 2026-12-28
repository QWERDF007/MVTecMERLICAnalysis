# `Set_Calibration_Origin`（设置标定起始点）逆向分析与技术说明

> **工具源文件**：`Set_Calibration_Origin.mvtool`（`12,266` B，SHA-256 `b884a01b518c01f896497178a6e1e9e1c44719dda60fa551c60a821528821cfd`，`halcon_version="26.05.0.1"`，`4` 个过程，全部 `<xb>` 加密体未解密）  
> **官方示例命中**：**`0 / 37`**（本阶段按批准方案 A 在 Creator 临时打开 `calibrate_for_ruler_simple.mvapp` 后插入实拍，不保存退出）｜**所属分类**：标定（Calibration）  
> **关联工具**：[Calibrate_Camera.md](../标定相机/Calibrate_Camera.md) ｜ [Determine_Pixel_Size.md](../确定像素大小/Determine_Pixel_Size.md) ｜ [Rectify_Image.md](../校正图像/Rectify_Image.md)

---

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 XML 含 `4` 个过程（**全部 `public`**，无 `local`、无 `_Train`/`_Load`/`_Save`）与 `10` 个主过程端口（`io=1, oo=2, ic=6, oc=1`，`<docu>` 参数 `10/10` 完整）；`tools_zh_CN.qm` 上下文含 `13` 条词条（全文命中 `14` 次），实锤 `Handedness` 机翻为 **`用手习惯`**（`left_handed`=`左手习惯`、`right_handed`=`右手习惯`）。
  - 全仓 `37` 份官方示例均未使用本工具（`0 / 37`）；本阶段首次完成 Creator 实机插入抓拍（`a1_sco_default.png`，`204` UIA 节点，耗时 `0.22 ms`）。
  - **宽像素兼容特例**：本工具 `<docu>` 是 `T2` 标定族 `4` 工具中**唯一显式声明支持 `byte|int1|int2|uint2|int4|int8|real` 全 `7` 种像素类型**（且 `multichannel="optional"`）的工具。
  - 官方 `manual/en-us`、`manual/zh-cn` 与 `quick_info/zh-cn` 已对账；26.10 `release_notes.html` 无直接提及；`hand_eye.hdpl` 明文无引用。
- **`[机制级推断]`**：不重新计算镜头内参或像素尺度，而是在上游 17 项 `Calibration_Data`（`2D` 或 `scale`）的平面位姿基础上叠加 `Origin` 点平移、`Orientation` 面内旋转与可选 `Alignment_Data` 跟随矩阵（候选算子 `set_origin_pose`，经 REA `halconcpp.dll` `ev_e6de4b7c...` 核验导出存在）。
- **`[未知项]`**：`4` 段 `<xb>` 加密体未解密；`left_handed` 模式下输出 17 项 `Adapted_Calibration_Data` 的确切位姿编码差异（如旋转角符号/标志位）、以及接入真实 `Calibration_Data` 后多 ROI 与非法类型组合的实测返回值尚待构造专案进一步验证。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 门控仅启用点 ROI 工具条按钮、渲染红/绿新坐标系轴、注入 `Tool_State` / `Processing_Time` |
| **引擎层** | `hdevenginecpp.dll` | 调度 `4` 个 `public` 过程（含 `_UpdateParams` 点 ROI 规范化） |
| **工具层** | `Set_Calibration_Origin.mvtool` | 校验单点 ROI 与 `Calibration_Data`、叠加对齐矩阵/旋转/手性、输出新 `Adapted_Calibration_Data` |
| **底层算子层** | `halconcpp.dll` / `halcon.dll` | 位姿原点平移与平面旋转（候选 `SetOriginPose`） |

#### 图 ①：架构图（无重标定坐标系重定义链路）

```mermaid
flowchart LR
    C1["Calibrate_Camera / Determine_Pixel_Size / Rectify_Image"] -->|"Calibration_Data (17 项)"| SCO["Set_Calibration_Origin.mvtool (4 过程)"]
    AL["Align 工具 (可选)"] -->|"Alignment_Data (hom_mat2d)"| SCO
    PT["点 ROI (手绘或上游)"] -->|"Origin"| SCO
    SCO --> HAL["halconcpp.dll (推断 SetOriginPose)"]
    HAL --> OUT["Adapted_Calibration_Data + X_Axis (红) + Y_Axis (绿)"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

**基于既有 `Calibration_Data`，在不重新执行相机标定或像素比例测算的前提下，通过单点 ROI `Origin`、旋转角 `Orientation`、可选 `Alignment_Data` 与手性 `Handedness` 重定义测量世界坐标系原点与朝向。**

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`calibrate_for_ruler_simple.mvapp` 临时插入态（首次实机捕获）

![Set_Calibration_Origin 默认界面与仅点 ROI 启用实景](./images/01_default_empty_calib.png)

实机观测要点（`204` UIA 节点，耗时 **`0.22 ms`**）：
- 插入后自动连入上游 `Acquire_Image_From_File.Image`；
- 左侧竖排 ROI 工具栏 **仅「点 ROI」按钮启用**，其余 4 个几何绘制按钮全部灰显禁用；
- 顶部可见默认参数：`图像`、`起始点`、`标定数据`、`方向=0.0`、`+`（隐藏 `对齐数据` 与 `用手习惯`）；
- 底部显示 `已调整的标定数据`（空）与 `工具状态=[0; 确定]`（未连 `Calibration_Data` 时默认态不立即报红错误）。

### 2.3 核心约束、坐标系齐次变换与手性原理

#### 图 ②：原理图（平移、旋转、跟随与手性切换）

```mermaid
flowchart LR
    O0["原世界系 (0,0)\n标定板中心 / 图像中心"] --> T["1. 原点平移至 Origin 点\n(可先经 Alignment_Data 动态跟随)"]
    T --> R["2. 绕法轴面内旋转 Orientation\n(1..180 逆时针 / -1..-180 顺时针)"]
    R --> H{"3. Handedness"}
    H -- "right_handed (默认)" --> RH["X -> Y 逆时针 90 deg"]
    H -- "left_handed" --> LH["X -> Y 顺时针 90 deg"]
```

- **单点 ROI 约束**：若 `Origin` 含多个 ROI，仅最后创建者生效。
- **像素宽兼容**：`Image` 端口仅作坐标轴可视化背景，显式支持全部 `7` 种常见像素位深。

### 2.4 算法流程推演

#### 图 ③：流程图（前置检验与新坐标系输出）

```mermaid
flowchart TD
    S["触发 Set_Calibration_Origin"] --> CHK{"Calibration_Data 非空且有效?"}
    CHK -- "否" --> PASS["保持空输出或报错 (依接入场景)"]
    CHK -- "是" --> ORI{"Origin 非空且为单点 ROI?"}
    ORI -- "多 ROI" --> W1["警告: 仅使用最后一个点 ROI"]
    ORI -- "非点 ROI" --> E1["报错: 仅支持“点”类型 ROI"]
    ORI -- "合法" --> ALIGN{"Alignment_Data 有效?"}
    W1 --> ALIGN
    ALIGN -- "是" --> APPLY["先对齐 Origin 与朝向"]
    ALIGN -- "否" --> ROT["应用 Orientation 旋转与 Handedness"]
    APPLY --> ROT
    ROT --> OUT["输出 Adapted_Calibration_Data / X_Axis / Y_Axis"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `4` 个过程签名全集 `[观测事实]`

| # | 过程名 | 访问级别 | `io` / `oo` | `ic` | `oc` |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | `Set_Calibration_Origin` | `public` | `io:Image`; `oo:X_Axis, Y_Axis` | `ToolHandle, Origin, Calibration_Data, Alignment_Data, Orientation, Handedness` | `Adapted_Calibration_Data` |
| 2 | `Set_Calibration_Origin_Info` | `public` | — | — | `Version, Configuration, Training` |
| 3 | `Set_Calibration_Origin_Init` | `public` | — | `ToolHandle` | — |
| 4 | `Set_Calibration_Origin_UpdateParams` | `public` | — | `ToolHandle, UpdatedParameterName, Origin` | `Origin_Out` |

### 3.2 主过程输入输出端口全矩阵（`<docu>` `10/10` 全对齐） `[观测事实]`

| 方向 | 端口名（QM 中文名） | `sem_type` / `type_list` | 默认值 / 范围 / 枚举 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（`图像`） | `image` / **`byte..real` (7 类)** | `multichannel="optional"` |
| `ic` | `ToolHandle`（`ToolHandle`） | `tool_handle` / `integer` | 实例句柄 |
| `ic` | `Origin`（`起始点`） | `roi` / `real\|string` | 空（仅单点 ROI） |
| `ic` | `Calibration_Data`（`标定数据`） | `calib_data` / `integer`* | 实测 `17` 项混合 `HTuple` |
| `ic` | `Alignment_Data`（`对齐数据`） | `hom_mat2d` / `integer\|real` | 空（可选跟随） |
| `ic` | `Orientation`（`方向`） | `angle.deg` / `real` | **`0`** / **`[-180, 180]`** |
| `ic` | `Handedness`（**`用手习惯`**） | `string` / `string` | **`right_handed`**（`right_handed`/`left_handed`） |
| `oc` | `Adapted_Calibration_Data`（`已调整的标定数据`） | `calib_data` / `integer`* | 更新后 `17` 项标定数据 |
| `oo` | `X_Axis` / `Y_Axis`（`X 轴`/`Y 轴`） | `xld` | 红/绿轴轮廓 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（装载、点 ROI 刷新与动态跟随执行）

```mermaid
sequenceDiagram
    participant C as merlic_creator.exe
    participant T as Set_Calibration_Origin.mvtool
    participant H as halconcpp.dll

    C->>T: _Info() + _Init(ToolHandle)
    opt 用户绘制或拖动点 ROI
        C->>T: _UpdateParams(ToolHandle, UpdatedParameterName, Origin)
        T-->>C: Origin_Out
    end
    loop 每个执行周期
        C->>T: Set_Calibration_Origin(Image, Origin, Calibration_Data, Alignment_Data, Orientation, Handedness)
        T->>H: 叠加平移 / 旋转 / 手性变换 (推断 SetOriginPose)
        H-->>T: 新测量平面位姿
        T-->>C: Adapted_Calibration_Data / X_Axis / Y_Axis
    end
```

---

## 4. 与标定族其他 `3` 工具横向定位对比

- `Calibrate_Camera`（`12` 过程）：原点固定标定板中心，支持畸变与倾斜；
- `Determine_Pixel_Size`（`4` 过程，无 `_Init`）：原点固定图像正中心，无畸变；
- `Rectify_Image`（`4` 过程，无 `_UpdateParams`）：重映射图像并转为 `scale`；
- **`Set_Calibration_Origin`**（`4` 过程）：唯一支持 `Alignment_Data` 动态跟随、`Handedness` 左右手系切换及 `7` 种像素位深的坐标重定义工具。

---

## 5. 内存态测试记录（`0/37` 示例） `[观测事实]`

因官方 `37` 份示例均未包含本工具，本阶段在 Creator 临时打开 `calibrate_for_ruler_simple.mvapp` 后通过工具库搜索插入 `设置标定起始点`（不保存退出）：自动接通 `Acquire_Image_From_File.Image`，验证了默认可见参数、点 ROI 单按钮门控与 `0.22 ms` 空载状态。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子校验（REA `halconcpp.dll` `ev_e6de4b7c...`） `[观测事实]`

| 候选算子 | `operators_en_US.key` | `halconcpp.dll` 导出 | 说明 |
| :--- | :---: | :---: | :--- |
| `set_origin_pose` | `True` | `SetOriginPose` (`True`) | 测量平面原点平移候选 `[机制级推断]` |

### 6.2 `manual/en-us`、`manual/zh-cn`、`quick_info/zh-cn` 与 QM 对账

- **QM 机翻偏差实锤**：`Handedness` 在 `tools_zh_CN.qm` 与中文手册均直译为 **`用手习惯`**（`左手习惯` / `右手习惯`），几何语义实为“**坐标系手性**”。
- **注解差异**：`Calibration_Data` 与 `Adapted_Calibration_Data` `<docu>` 标 `integer`，实际为 `17` 项混合 `HTuple`。

---

## 7. 排错指南（`Tool_State`）与最佳实践

核验自 `tools\tools_zh_CN.qm` `[观测事实]`：

| 英文源串 | 中文 `Tool_State` 文案 | 排查建议 |
| :--- | :--- | :--- |
| `The type of the given ROI is not supported. The tool requires ROIs of type 'point'.` | `给定 ROI 的类型不受支持。该工具仅支持“点”类型的 ROI。` | 仅可传入点 ROI（圆/矩形/线段均会被拒） |
| `The tool only supports a single ROI. Only the last one will be used.` | `此工具仅支持单一 ROI。仅使用最后一个。` | 多点输入时先筛选唯一基准点 |

- **最佳实践**：检测目标在视野内平移/旋转时，把对齐工具的 `Alignment_Data` 接入本工具，即可让所有下游世界坐标测量自动建立在工件本地坐标系上。
