# Determine_Pixel_Size（确定像素大小）深度解析

> **工具类别**：标定（Calibration）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Determine_Pixel_Size.mvtool`（`15,181` B，`4` 个过程，**全部 `4` 个 `<xb>` 加密**）  
> **示例覆盖**：**`3 / 37`** 个 `.mvapp` 示例（`measure_distance_segment_circle_calibrated.mvapp`、`measure_distance_to_center_led.mvapp`、`examples\containers\observability\data\observability_measure_distance_segment_circle_calibrated.mvapp`）  
> **关联工具**：[Calibrate_Camera](../标定相机/Calibrate_Camera.md) ｜ [Set_Calibration_Origin](../设置标定起始点/Set_Calibration_Origin.md) ｜ [Rectify_Image](../校正图像/Rectify_Image.md)

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Determine_Pixel_Size.mvtool`（剥离 `<xb>`） | `4` 个过程（`3` public + `1` local；**无 `_Init`**、无 `_Train`/`_Load`/`_Save`；含 `_UpdateParams` 与远心参数辅助过程） |
| **REA 归档清查** | `measure_distance_segment_circle_calibrated.mvapp`（`ev_62fe969f...`，摘要 `ev_2d51ed51...`，`9→9`） | 本工具**无专属子目录**与 `serialized_item_*`（包内 `Training_Image_3.hobj` 与 `serialized_item_0,1` 归属 `Determine_Alignment_With_Straight_Border_1`） |
| **实机 UIA / 截图** | `measure_distance_segment_circle_calibrated.mvapp`（PID `23828`，`12_dps_1.png` / `12_dps_uia.json`） | `191` UIA 节点；实测 `实际距离 = 5.0`、`单位 = 毫米`、`像素大小 = 0.15860919`、`工具状态 = [0; 确定]`、`确定像素大小: 1.00 毫秒`（XML 存档 `3.984 ms`） |
| **内部库边界核查** | `tools\.internal\general\hand_eye.hdpl` | 剥离 `<xb>` 后明文 XML **无** `hand_eye` 引用（`False`） |

---

## 1. 过程全景（`4` 个过程） `[观测事实]`

| 过程名 | 访问级别 | 参数签名（`io`/`oo`/`ic`/`oc`） | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Determine_Pixel_Size` | public | `io:Image`; `oo:X_Axis, Y_Axis`; `ic:ToolHandle, Reference_ROI, Distance_In_World, Unit`; `oc:Calibration_Data, Pixel_Size` | 主执行过程：由参考 ROI 像素尺度与实际长度计算像素大小及远心标定数据 |
| `Determine_Pixel_Size_get_scaling_telecentric_cam_par` | `local` | `ic:ToolHandle, Row1, Column1, Row2, Column2, DistSoll, ImageWidth, ImageHeight`; `oc:CamParam, MeasurementPlanePose` | 生成远心相机参数与测量平面位姿（对比 `Rectify_Image_GetScalingTelecentricCamPar` 少了 `X, Y` 参数） |
| `Determine_Pixel_Size_Info` | public | `oc:Version, Configuration, Training` | 返回工具元信息 |
| `Determine_Pixel_Size_UpdateParams` | public | `ic:ToolHandle, Reference_ROI, UpdatedParameterName, Distance_In_World`; `oc:Reference_ROI_Out, Distance_In_World_Out` | 参数交互轻刷新（同步参考 ROI 与 `Distance_In_World`） |

> **与同族差异 `[观测事实]`**：本工具是 `T2` 标定族中**唯一没有 `*_Init` 过程**的工具；且在 `measure_distance_segment_circle_calibrated.mvapp` 中直接默认显示 `Reference_ROI`（`hidden="false"`）。

---

## 2. 参数与结果契约 `[观测事实]`

### 2.1 输入参数

| 参数 | 分组 | `sem_type` / `type_list` | 默认值 / XML 实测范围 | 语义说明 |
| :--- | :--- | :--- | :--- | :--- |
| `Image` | 基本参数 | `image` / `[byte]` | — | 提供图像宽高与坐标系中心显示参考 |
| `Distance_In_World` | 基本参数 | `extent` / `[integer\|real]` | `10`（XML `setRange [1, 1000]`） | 参考 ROI 对应的真实世界长度（注意下限 `1` 高于 `Calibrate_Camera` 的 `0.001`） |
| `Unit` | 基本参数 | `string` / `[string]` | `'mm'`（10 单位枚举） | 标定单位（纳米/微米/毫米/厘米/米/点/pica/英寸/英尺/码） |
| `Reference_ROI` | 其他参数（示例可见） | `roi` / `[integer\|real\|string]` | 空 | 单个参考 ROI（多 ROI 取最后创建者；圆取直径，轴平行矩形取长轴） |

### 2.2 输出结果

| 结果 | 分组 | `sem_type` / `type_list` | XML 实测范围 | 语义说明 |
| :--- | :--- | :--- | :--- | :--- |
| `Calibration_Data` | 基本结果 | `calib_data` / `[integer]`* | — | **17 项 `"scale"` 模式混合 `HTuple`**（见第 3 节） |
| `Pixel_Size` | 基本结果 | `extent` / `[real]` | `[0, 32767]` | 单像素对应的实际长度（单位由 `Unit` 决定） |
| `Tool_State` | 基本结果（宿主注入） | `tool_state` | `[0, "Ok"]` | 标准工具状态元组 |
| `X_Axis` / `Y_Axis` | 其他结果 | `xld` | — | 原点固定在**图像中心**的右手系坐标轴（X 红 / Y 绿） |
| `Processing_Time` | 其他结果 | `profiling` | — | 执行耗时（ms，宿主注入） |

---

## 3. 示例实测：动态圆 ROI 标定与精确数值核验 `[观测事实]`

在 `measure_distance_segment_circle_calibrated.mvapp`（Tool `#114`）中：
- **上游动态喂入**：`113.Circle -> 114.Reference_ROI`（圆心 `(412.0823, 654.0285)`，半径 `r = 15.76201209577243 px`）；`Distance_In_World = 5 mm`。
- **数值交叉核验**：`5.0 / (2 × 15.76201209577243) = 0.15860919182206 mm/px` —— 与 XML 实测 `Pixel_Size = 0.15860919182206` 及实机界面 `0.15860919` **精确吻合至小数点后第 14 位**。
- **输出的 `Calibration_Data`（17 项 `HTuple`）**：  
  `["scale", "area_scan_telecentric_division", 1, 0, 0.15860919182206, 0.15860919182206, 450, 315, 900, 630, 0, 0, 1, 180.0000000000002, 0, 0, 0]`  
  - 主点 `(450, 315)` 恰好位于 `900×630` 图像正中心，与实机 `12_dps_1.png` 中红/绿坐标轴原点完全一致。
- **下游消费连线**：`114.Calibration_Data -> 115.Calibration_Data`（`Measure_Circle`）与 `114.Calibration_Data -> 116.Calibration_Data`（`Measure_Longest_Edge_Segment`）。

---

## 4. `[机制级推断]` 与 `[未知项]`

- `[机制级推断]` 由于未进行标定板透视/畸变标定，本工具仅使用 `area_scan_telecentric_division` 模型（`Kappa=0`、`Magnification=1`、各向同性像素尺寸 `Sx=Sy=Pixel_Size`）近似平面比例尺，因此**无法**消除镜头径向畸变或相机倾斜带来的透视误差。
- `[未知项]` `<xb>` 加密体内部对 `Unit` 字符串的换算方式及 `Reference_ROI` 为线段/矩形/圆时的全部边界异常处理逻辑尚未静态反编译核实。
