# `Rectify_Image`（校正图像）逆向分析与技术说明

> **工具源文件**：`Rectify_Image.mvtool`（`14,200` B，SHA-256 `707e0db97c4acf6a3ec6a07f661e8b506f9ad6d498e3fc763b2457f823c7cdee`，`halcon_version="26.05.0.1"`，`4` 个过程，全部 `<xb>` 加密体未解密）  
> **官方示例命中**：**`1 / 37`**（`calibrate_for_ruler_distorted.mvapp`，Tool `#19`）｜**所属分类**：标定（Calibration）  
> **关联工具**：[Calibrate_Camera.md](../标定相机/Calibrate_Camera.md) ｜ [Determine_Pixel_Size.md](../确定像素大小/Determine_Pixel_Size.md) ｜ [Set_Calibration_Origin.md](../设置标定起始点/Set_Calibration_Origin.md)

---

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 XML 含 `4` 个过程（**全部为 `public`**，无 `local` 标记、无 `_Train`/`_UpdateParams`/`_Load`/`_Save`）与 `8` 个主过程端口（`io=1, oo=3, ic=2, oc=2`，`<docu>` 参数 `8/8` 完整）；`tools_zh_CN.qm` 含 `9` 条词条（全文命中 `10` 次）。
  - 复用阶段 3 REA 归档 `calibrate_for_ruler_distorted.mvapp`（`ev_26192531...`，summary `ev_ac7368e3...`，`15→15`）；无专属子目录与 `serialized_item_*`。
  - 实机 UIA / `PrintWindow`（PID `23020`）测得 `像素大小=0.047382463`、`Tool_State=[0; 确定]`、`24.15 ms`（XML 存档 `33.098 ms`）。
  - 官方 `manual/en-us`、`manual/zh-cn` 与 `quick_info/zh-cn`（`rectify_image.html`）已对账；26.10 `release_notes.html` 无直接提及。
- **`[机制级推断]`**：依据 `Calibration_Data` 中的 `"2D"` 针孔畸变参数与平面位姿执行去畸变/去透视反向重映射（候选算子 `gen_image_to_world_plane_map` / `gen_radial_distortion_map` / `map_image`，均经 REA 核验导出存在），并调用 `Rectify_Image_GetScalingTelecentricCamPar` 将结果降维封装为 `"scale"` 远心比例尺模型。
- **`[未知项]`**：`4` 段 `<xb>` 加密体未解密；重映射插值核类型（双线性/双三次）、界外像素填充值及浮点尺寸 `1423.1136×1061.2832` 到整数画布像素的取整规则未直接观测。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 传入上游图像与 `Calibration_Data`、显示去畸变后图像与坐标轴、注入 `Tool_State` / `Processing_Time` |
| **引擎层** | `hdevenginecpp.dll` | 调度 `4` 个 `public` 过程 |
| **工具层** | `Rectify_Image.mvtool` | 重映射图像、`2D`→`scale` 标定数据降维输出 |
| **底层算子层** | `halconcpp.dll` / `halcon.dll` | 畸变图映射与像素重采样 |

#### 图 ①：架构图（2D 畸变标定到远心正射图像的转换层）

```mermaid
flowchart LR
    CC["Calibrate_Camera (2D, area_scan_division)"] -->|"Calibration_Data"| RI["Rectify_Image.mvtool (4 过程)"]
    IMG["原始畸变图像 (1296x972)"] --> RI
    RI --> MAP["反向重映射 (halconcpp.dll)"]
    RI --> CONV["Rectify_Image_GetScalingTelecentricCamPar"]
    MAP --> RIMG["Rectified_Image (正射去畸变)"]
    CONV --> SC["Adapted_Calibration_Data ('scale') + Pixel_Size"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

**消费 `Calibrate_Camera` 输出的 `"2D"` 针孔畸变标定数据，对整幅图像做镜头畸变与相机倾斜/旋转校正，同时输出与正射新图匹配的 `"scale"` 远心 `Adapted_Calibration_Data` 与 `Pixel_Size`。**

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`calibrate_for_ruler_distorted.mvapp` 去畸变校正实景

![Rectify_Image 梯形去畸变校正与远心坐标轴实景](./images/01_distorted_rectified.png)

图中清晰可见大畸变直尺经校正后四周产生的**黑色弧形/梯形补偿边缘**（证明已完成径向畸变展开与透视校正）；图像中央叠加红/绿右手坐标轴；底部显示 `像素大小=0.047382463`、`工具状态=[0; 确定]`，耗时 **`24.15 ms`**。

### 2.3 核心约束、坐标系与 `2D` → `scale` 降维原理

#### 图 ②：原理图（`2D` 针孔畸变模型降维至 `scale` 远心正射模型）

```mermaid
flowchart LR
    SRC["输入: 2D area_scan_division\nKappa = -3354.06, 1296x972"] --> UNDIST["世界平面反向映射\n(消除径向畸变 Kappa 与倾斜 Tilt)"]
    UNDIST --> DST["输出: Rectified_Image\n展开后尺寸 ~1423x1061 (含黑边补偿)"]
    UNDIST --> NEWC["输出: scale area_scan_telecentric_division\nKappa = 0, Sx = Sy = 0.04738246 mm/px"]
```

- **彩色通道**：手册说明彩图**所有通道**均参与重映射处理（`.mvtool` `<docu>` 仍保守标为 `byte`）。
- **性能权衡**：`24.15 ms` 约为 `Calibrate_Camera`（`1.10 ms`）的 **`22` 倍**。若下游仅做测量/定位且不需要视觉正射图，官方明确建议**跳过 `Rectify_Image`** 直接把 `Calibrate_Camera.Calibration_Data` 喂给下游工具。

### 2.4 算法流程推演

#### 图 ③：流程图（前置检验与图像重映射）

```mermaid
flowchart TD
    S["触发 Rectify_Image"] --> CHK{"Image 与 Calibration_Data 均合法?"}
    CHK -- "否" --> ERR["Tool_State 报错 (缺少或无效标定数据)"]
    CHK -- "是" --> MODE{"模型类型校验"}
    MODE -- "2D 标定模型" --> MAP["生成世界平面映射并重采样全部通道"]
    MODE -- "非兼容/异常" --> ERR
    MAP --> TELE["调用 GetScalingTelecentricCamPar 生成新 17 项元组"]
    TELE --> OUT["输出 Rectified_Image / Adapted_Calibration_Data / Pixel_Size / X_Y_Axis"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `4` 个过程签名全集 `[观测事实]`

| # | 过程名 | 访问级别 | `io` / `oo` | `ic` | `oc` |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | `Rectify_Image` | `public` | `io:Image`; `oo:Rectified_Image, X_Axis, Y_Axis` | `ToolHandle, Calibration_Data` | `Adapted_Calibration_Data, Pixel_Size` |
| 2 | `Rectify_Image_GetScalingTelecentricCamPar` | `public` | — | `ToolHandle, X, Y, Row1, Column1, Row2, Column2, DistSoll, ImageWidth, ImageHeight` | `CamParam, MeasurementPlanePose` |
| 3 | `Rectify_Image_Info` | `public` | — | — | `Version, Configuration, Training` |
| 4 | `Rectify_Image_Init` | `public` | — | `ToolHandle` | — |

### 3.2 主过程输入输出端口全矩阵（`<docu>` `8/8` 全对齐） `[观测事实]`

| 方向 | 端口名（QM 中文名） | `sem_type` / `type_list` | 说明 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（`图像`） | `image` / `byte` | 待校正图像（彩图全通道处理） |
| `ic` | `ToolHandle`（`ToolHandle`） | `tool_handle` / `integer` | 实例句柄 |
| `ic` | `Calibration_Data`（`标定数据`） | `calib_data` / `integer`* | 必需输入（实测 `17` 项 `"2D"` 混合 `HTuple`） |
| `oo` | `Rectified_Image`（`已校正的图像`） | `image` / `byte` | 去畸变正射图像 |
| `oc` | `Pixel_Size`（`像素大小`） | `extent` / `real` | 等比例单像素世界尺寸 |
| `oc` | `Adapted_Calibration_Data`（`已调整的标定数据`） | `calib_data` / `integer`* | 实测 `17` 项 `"scale"` 远心元组（默认归入其他结果） |
| `oo` | `X_Axis` / `Y_Axis`（`X 轴`/`Y 轴`） | `xld` | 校正后坐标系轴轮廓 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无 `_UpdateParams` 的简洁批处理周期）

```mermaid
sequenceDiagram
    participant C as merlic_creator.exe
    participant T as Rectify_Image.mvtool
    participant G as _GetScalingTelecentricCamPar
    participant H as halconcpp.dll

    C->>T: _Info()
    T-->>C: Version / Configuration / Training=0
    C->>T: _Init(ToolHandle)
    Note over C,T: 无 _UpdateParams / _Train / _Save
    loop 每次执行
        C->>T: Rectify_Image(Image, ToolHandle, Calibration_Data)
        T->>H: 反向映射重采样 (推断 map_image)
        H-->>T: Rectified_Image
        T->>G: 计算正射远心相机参数
        G-->>T: CamParam / MeasurementPlanePose
        T-->>C: Rectified_Image / Adapted_Calibration_Data / Pixel_Size / X_Y_Axis
    end
```

---

## 4. 与上游/下游标定链衔接对比

- **严禁误传**：`Rectify_Image` 的 `Adapted_Calibration_Data` 已变为 `"scale"` 模型，**不可**再喂回自身二次去畸变；若需平移/旋转原点请接在下游 [Set_Calibration_Origin.md](../设置标定起始点/Set_Calibration_Origin.md)。
- **辅助过程差异**：与 `Determine_Pixel_Size_get_scaling_telecentric_cam_par`（`local`）相比，本工具 `Rectify_Image_GetScalingTelecentricCamPar` 暴露为 `public` 且多出 `X, Y` 原点偏移参数。

---

## 5. 官方示例工程拆解 `[观测事实]`

在 `calibrate_for_ruler_distorted.mvapp` 中：`#18 Calibrate_Camera`（`Kappa=-3354.06`, `1296×972`）→ `#19 Rectify_Image`（实机 `24.15 ms` / XML `33.098 ms`）→ `#20 Measure_Row_Spacing`（直连 `19.Rectified_Image` 与 `19.Adapted_Calibration_Data`：`["scale", "area_scan_telecentric_division", 1, 0, 0.0473824625, 0.0473824625, 711.5568, 530.6416, 1423.1136, 1061.2832, 0.443159, 0.535289, 1, 180.0000000000002, 0, 0, 0]`）→ `#21 Evaluate_Expression`。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子校验（REA `halconcpp.dll` `ev_e6de4b7c...`） `[观测事实]`

| 候选算子 | `operators_en_US.key` | `halconcpp.dll` 导出 | 说明 |
| :--- | :---: | :---: | :--- |
| `gen_image_to_world_plane_map` | `True` | `GenImageToWorldPlaneMap` (`True`) | 世界平面校正映射表 `[机制级推断]` |
| `gen_radial_distortion_map` | `True` | `GenRadialDistortionMap` (`True`) | 径向去畸变映射候选 `[机制级推断]` |
| `change_radial_distortion_cam_par` | `True` | `ChangeRadialDistortionCamPar` (`True`) | 畸变参数转换候选 `[机制级推断]` |
| `map_image` | `True` | `MapImage` (`True`) | 查表重采样 `[机制级推断]` |

### 6.2 `manual/en-us`、`manual/zh-cn`、`quick_info/zh-cn` 与 `.mvtool <docu>` 对账

| 核对项 | 结论 |
| :--- | :--- |
| **功能与耗时提示** | EN/ZH 手册均明确提醒“可直接使用 `Calibration_Data` 而不必校正图像以节省处理时间” |
| **彩图注解差异** | 手册声明全通道处理，`.mvtool` `<docu>` 仅列 `byte`（未列 `multichannel="true"`） |
| **`Calibration_Data` 类型注解** | `.mvtool` 均标 `integer`，实测为 `17` 项混合 `HTuple` |
| **示例命中** | 手册列出 `calibrate_for_ruler_distorted.mvapp`，与全仓扫描 **`1/37`** 精确一致 |

---

## 7. 排错指南（`Tool_State`）与最佳实践

- 若上游未连接 `Calibrate_Camera` 的 `Calibration_Data`（或传入空元组），节点无法完成去畸变映射并报告输入/标定数据错误；`tools_zh_CN.qm` 未为本工具设置独有专属错误句，复用通用 `Tool_State` 体系。
- **最佳实践**：仅在需要视觉正射展示、依赖模板匹配（无畸变缩放不变假设）或人工读图时接入 `Rectify_Image`；纯几何测量/边缘卡尺优先直连 `Calibrate_Camera.Calibration_Data` 省去约 `20–30 ms` 重映射开销。
