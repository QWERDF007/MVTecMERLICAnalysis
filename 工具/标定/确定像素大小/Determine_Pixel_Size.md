# `Determine_Pixel_Size`（确定像素大小）逆向分析与技术说明

> **工具源文件**：`Determine_Pixel_Size.mvtool`（`15,181` B，SHA-256 `64d8a8c080eba83fba350d702fa0a7a4058ff0f8bec15e659c985c03790cc09e`，`halcon_version="26.05.0.1"`，`4` 个过程，全部 `<xb>` 加密体未解密）  
> **官方示例命中**：**`3 / 37`**（`measure_distance_segment_circle_calibrated.mvapp`、`measure_distance_to_center_led.mvapp`、`observability_measure_distance_segment_circle_calibrated.mvapp`）｜**所属分类**：标定（Calibration）  
> **关联工具**：[Calibrate_Camera.md](../标定相机/Calibrate_Camera.md) ｜ [Set_Calibration_Origin.md](../设置标定起始点/Set_Calibration_Origin.md) ｜ [Rectify_Image.md](../校正图像/Rectify_Image.md)

---

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 XML 含 `4` 个过程（`3` public + `1` local；**标定族中唯一没有 `*_Init` 过程**的工具）与 `9` 个主过程端口（`io=1, oo=2, ic=4, oc=2`，`<docu>` 参数 `9/9` 完整）；`tools_zh_CN.qm` 含 `19` 条专属词条（全文命中 `21` 次）。
  - 复用阶段 3 REA 归档 `measure_distance_segment_circle_calibrated.mvapp`（`ev_62fe969f...`，summary `ev_2d51ed51...`，`9→9` 唯一节点）；无专属子目录与 `serialized_item_*`。
  - 实机 UIA / `PrintWindow`（PID `23828`）实测 `实际距离=5.0`、`像素大小=0.15860919`、`Tool_State=[0; 确定]`、`1.00 ms`；`tools\.internal\general\hand_eye.hdpl` 明文无引用。
  - 官方 `manual/en-us`、`manual/zh-cn` 与 `quick_info/zh-cn`（`determine_pixel_size.html`）已完成对账；26.10 `release_notes.html` 无直接提及。
- **`[机制级推断]`**：不执行镜头畸变标定，而是根据参考 ROI 像素长度与 `Distance_In_World` 的线性比例，构造 `"scale"` 远心比例尺模型 `area_scan_telecentric_division`（`Kappa=0`, `Magnification=1`, `Sx=Sy=Pixel_Size`）与中心位于 `(W/2, H/2)` 的平面位姿。
- **`[未知项]`**：`4` 段 `<xb>` 加密体未解密；`Reference_ROI` 在线段/矩形/圆混用时的全部边界异常处理与 `Unit` 内部换算系数未直接观测。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | ROI 绘制/连入调度、显示红/绿坐标轴轮廓、注入 `Tool_State` / `Processing_Time` |
| **引擎层** | `hdevenginecpp.dll` | 调度主执行、`_Info` 与 `_UpdateParams` |
| **工具层** | `Determine_Pixel_Size.mvtool` | 单 ROI 过滤、比例计算、调用内部 `_get_scaling_telecentric_cam_par` 构造 17 项标定元组 |
| **底层算子层** | `halconcpp.dll` / `halcon.dll` | 位姿与图像到世界坐标换算辅助（如 `ImagePointsToWorldPlane`） |

#### 图 ①：架构图（无标定板快速比例尺标定链路）

```mermaid
flowchart LR
    UP["上游 Image + Reference_ROI (或手绘)"] --> HOST["merlic_creator.exe / hdevenginecpp.dll"]
    HOST --> MVT["Determine_Pixel_Size.mvtool (4 过程, 无 _Init)"]
    MVT --> TELE["local: _get_scaling_telecentric_cam_par"]
    TELE --> OUT["17 项 scale Calibration_Data + Pixel_Size + X/Y_Axis"]
    OUT --> DWN["下游测量 / 定位工具"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

**利用图像中已知物理长度的单个参考 ROI（圆直径 / 矩形长轴 / 线段长度）快速计算各向同性单像素物理尺寸 `Pixel_Size`，并输出远心近似 `Calibration_Data`（坐标原点固定在图像中心、右手系）。**

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`measure_distance_segment_circle_calibrated.mvapp` 中动态圆 ROI 标定实景

![Determine_Pixel_Size 动态参考圆 ROI 标定实景](./images/01_circle_ref_calib.png)

图中直观可见：上游 `Define Circle as Reference for Pixel Size`（`Measure_Circle`）将圆形 ROI 喂入 `参考 ROI`；`实际距离=5.0`、`单位=毫米`；画布正中心渲染红色 X 轴（向右）与绿色 Y 轴（向上，右手系）；底部输出 `像素大小=0.15860919`、`工具状态=[0; 确定]`，状态栏耗时 **`1.00 ms`**（XML 存档 `3.984 ms`）。

### 2.3 核心约束、几何公式与关键参数机理

#### 图 ②：原理图（参考 ROI 到 `scale` 远心模型映射）

```mermaid
flowchart LR
    R["Reference_ROI (仅取最后 1 个)\n圆: L=2r | 矩形: L=长轴 | 段: L=欧氏距"] --> F["Pixel_Size = Distance_In_World / L_px"]
    F --> CAM["CamParam = ['area_scan_telecentric_division',\n1, 0, px, px, W/2, H/2, W, H]"]
    F --> POSE["MeasurementPlanePose = [0, 0, 1, 180, 0, 0, 0]"]
    CAM --> CD["17 项 Calibration_Data ('scale' 模式)"]
    POSE --> CD
```

- **单 ROI 取舍规则**：若 `Reference_ROI` 含多个 ROI，仅最后创建者生效（报警告提示）。
- **无畸变补偿**：`Kappa=0`，适合远心镜头或畸变极小且相机垂直于平面的快速测距场景；广角/倾斜镜头必须改用 [Calibrate_Camera.md](../标定相机/Calibrate_Camera.md)。
- **参数下限差异**：`Distance_In_World` 的 `<docu>` 范围为 **`[1, 1000]`**（默认 `10`），下限远高于 `Calibrate_Camera` 的 `0.001`。

### 2.4 算法流程推演

#### 图 ③：流程图（参考 ROI 检验与比例定标）

```mermaid
flowchart TD
    S["触发 Determine_Pixel_Size"] --> CHK{"Reference_ROI 合法且非空?"}
    CHK -- "否" --> E1["Tool_State 报错 (不支持 ROI 类型 / 空)"]
    CHK -- "是" --> MULTI{"ROI 数量 > 1?"}
    MULTI -- "是" --> W1["警告: 仅使用最后一个 ROI"]
    MULTI -- "否" --> CALC["提取像素长度 L_px"]
    W1 --> CALC
    CALC --> ZERO{"L_px > 0?"}
    ZERO -- "否" --> E2["报错 / 无效参考"]
    ZERO -- "是" --> GEN["计算 Pixel_Size 并调用 _get_scaling_telecentric_cam_par"]
    GEN --> OUT["输出 17 项 Calibration_Data / Pixel_Size / X_Axis / Y_Axis"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `4` 个过程签名全集 `[观测事实]`

| # | 过程名 | 访问级别 | `io` / `oo` | `ic` | `oc` |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | `Determine_Pixel_Size` | `public` | `io:Image`; `oo:X_Axis, Y_Axis` | `ToolHandle, Reference_ROI, Distance_In_World, Unit` | `Calibration_Data, Pixel_Size` |
| 2 | `Determine_Pixel_Size_get_scaling_telecentric_cam_par` | `local` | — | `ToolHandle, Row1, Column1, Row2, Column2, DistSoll, ImageWidth, ImageHeight` | `CamParam, MeasurementPlanePose` |
| 3 | `Determine_Pixel_Size_Info` | `public` | — | — | `Version, Configuration, Training` |
| 4 | `Determine_Pixel_Size_UpdateParams` | `public` | — | `ToolHandle, Reference_ROI, UpdatedParameterName, Distance_In_World` | `Reference_ROI_Out, Distance_In_World_Out` |

> 与 [Rectify_Image.md](../校正图像/Rectify_Image.md) 的对比：本工具同类辅助过程为 `local` 且不含 `X, Y` 参数。

### 3.2 主过程输入输出端口全矩阵（`<docu>` `9/9` 全对齐） `[观测事实]`

| 方向 | 端口名（QM 中文名） | `sem_type` / `type_list` | 默认值 / 范围 | 说明 |
| :---: | :--- | :--- | :--- | :--- |
| `io` | `Image`（`图像`） | `image` / `byte` | — | 提供宽高与主点 `(W/2, H/2)` |
| `ic` | `ToolHandle`（`ToolHandle`） | `tool_handle` / `integer` | — | 句柄 |
| `ic` | `Reference_ROI`（`参考 ROI`） | `roi` / `integer\|real\|string` | 空（`multivalue=true`） | 单一参考 ROI |
| `ic` | `Distance_In_World`（`实际距离`） | `extent` / `integer\|real` | **`10`** / **`[1, 1000]`** | 实际长度 |
| `ic` | `Unit`（`单位`） | `string` / `string` | **`mm`**（`10` 单位枚举） | `nm, µm, mm, cm, m, point, pica, inch, foot, yard` |
| `oc` | `Calibration_Data`（`标定数据`） | `calib_data` / `integer`* | `multivalue=true` | 实测为 `17` 项 `"scale"` 混合 `HTuple` |
| `oc` | `Pixel_Size`（`像素大小`） | `extent` / `real` | — | 单像素物理尺寸 |
| `oo` | `X_Axis` / `Y_Axis`（`X 轴`/`Y 轴`） | `xld` | 可选 | 图像中心红/绿坐标轴 |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（无 `_Init` 工具生命周期）

```mermaid
sequenceDiagram
    participant C as merlic_creator.exe
    participant T as Determine_Pixel_Size.mvtool
    participant P as _get_scaling_telecentric_cam_par

    C->>T: _Info()
    T-->>C: Version / Configuration / Training=0
    Note over C,T: 无 _Init 过程 (标定族特例)
    opt 用户修改 Reference_ROI 或 Distance_In_World
        C->>T: _UpdateParams(ToolHandle, Reference_ROI, UpdatedParameterName, Distance_In_World)
        T-->>C: Reference_ROI_Out / Distance_In_World_Out
    end
    loop 每次执行
        C->>T: Determine_Pixel_Size(Image, ToolHandle, Reference_ROI, Distance_In_World, Unit)
        T->>P: 构造远心相机参数与平面位姿
        P-->>T: CamParam / MeasurementPlanePose
        T-->>C: Calibration_Data (17 项) / Pixel_Size / X_Axis / Y_Axis
    end
```

---

## 4. `Calibrate_Camera` 与 `Determine_Pixel_Size` 机制对比

| 维度 | `Calibrate_Camera` | `Determine_Pixel_Size` |
| :--- | :--- | :--- |
| `Calibration_Data[0..1]` | `["2D", "area_scan_division"]` | `["scale", "area_scan_telecentric_division"]` |
| 畸变与倾斜补偿 | 完整 `Kappa` 与 3D 位姿 | 无（`Kappa=0`，仅平面比例尺） |
| `Distance_In_World` 下限 | `0.001` | `1.0` |
| 坐标原点位置 | 标定板中心 | 图像正中心 `(W/2, H/2)` |
| `_Init` / `_Train` / `_Load`/`_Save` | 全部具备 | **全部无** |

---

## 5. 官方示例工程拆解与 14 位精度交叉验算 `[观测事实]`

在 `measure_distance_segment_circle_calibrated.mvapp`（Tool `#114`，`900×630`）中：
- 上游 `113.Circle` 传入半径 `r = 15.76201209577243 px`，`Distance_In_World = 5 mm`；
- 独立计算：`5.0 / (2 * 15.76201209577243) = 0.15860919182206 mm/px`，与 XML 实测 `Pixel_Size` **精确吻合至小数点后第 14 位**；
- 输出 `Calibration_Data`：`["scale", "area_scan_telecentric_division", 1, 0, 0.15860919182206, 0.15860919182206, 450, 315, 900, 630, 0, 0, 1, 180.0000000000002, 0, 0, 0]`；
- 下游连向 `#115 Measure_Circle` 与 `#116 Measure_Longest_Edge_Segment`。

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选算子核验（REA `halconcpp.dll` `ev_e6de4b7c...`） `[观测事实]`

| 候选算子 | `operators_en_US.key` | `halconcpp.dll` 导出 | 说明 |
| :--- | :---: | :---: | :--- |
| `image_points_to_world_plane` | `True` | `ImagePointsToWorldPlane` (`True`) | 平面点坐标换算参照 `[机制级推断]` |

### 6.2 `manual/en-us`、`manual/zh-cn`、`quick_info/zh-cn` 与 `.mvtool <docu>` 对账

| 核对维度 | 结论 |
| :--- | :--- |
| **参数与单位** | EN/ZH 手册 `10` 单位与 `.mvtool` `value_list`、`tools_zh_CN.qm` 一致（`pica` 保留英文） |
| **类型注解差异** | `.mvtool` `<docu>` 将 `Calibration_Data` 标为 `integer`，实际输出 `17` 项混合 `HTuple` |
| **手册漏列示例** | `zh-cn` 手册列 `2` 份示例，遗漏 `containers\observability\data\observability_measure_distance_segment_circle_calibrated.mvapp`（实为 `3/37`） |
| **QuickInfo 副标题** | `quick_info/zh-cn` 标题写作 **`定义比例`**（工具名为 `确定像素大小`） |

---

## 7. 排错指南（`Tool_State`）与最佳实践

核验自 `tools\tools_zh_CN.qm`（上下文 `Tool_State`） `[观测事实]`：

| 英文源串 | 中文 `Tool_State` 文案 | 排查建议 |
| :--- | :--- | :--- |
| `The tool only supports a single ROI. Only the last one will be used.` | `此工具仅支持单一 ROI。仅使用最后一个。` | 上游多 ROI 时需先筛选唯一参考目标 |
| `The type of the given ROI is not supported...` | `给定 ROI 的类型不受支持...` | 确认参考 ROI 为圆、矩形或段（非点 ROI） |
| `The ROI has a height or width of 0.` | `ROI 的高度或宽度为 0。` | 检查上游拟合是否失败或手绘退化 |

- **最佳实践**：若需要更换原点到工件角点或改为左手系，在下游串联 [Set_Calibration_Origin.md](../设置标定起始点/Set_Calibration_Origin.md)；若镜头存在明显桶形/枕形畸变或倾斜，请改用 [Calibrate_Camera.md](../标定相机/Calibrate_Camera.md)。
