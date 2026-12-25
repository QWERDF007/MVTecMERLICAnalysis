# Rectify_Image（校正图像）深度解析

> **工具类别**：标定（Calibration）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Rectify_Image.mvtool`（`14,200` B，`4` 个过程，**全部 `4` 个 `<xb>` 加密**）  
> **示例覆盖**：**`1 / 37`** 个 `.mvapp` 示例（`calibrate_for_ruler_distorted.mvapp`，Tool `#19`）  
> **关联工具**：[Calibrate_Camera](../标定相机/Calibrate_Camera.md) ｜ [Determine_Pixel_Size](../确定像素大小/Determine_Pixel_Size.md) ｜ [Set_Calibration_Origin](../设置标定起始点/Set_Calibration_Origin.md)

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Rectify_Image.mvtool`（剥离 `<xb>`） | `4` 个过程（**全部 public**，无 `local` 标记；含 `_Init` 与 `Rectify_Image_GetScalingTelecentricCamPar`，无 `_Train`/`_UpdateParams`/`_Load`/`_Save`） |
| **REA 归档清查** | `calibrate_for_ruler_distorted.mvapp`（`ev_26192531...`，摘要 `ev_ac7368e3...`，`15→15`） | 本工具**无专属子目录**与 `serialized_item_*`，运行态完全依赖上游传入的 `Calibration_Data` |
| **实机 UIA / 截图** | `calibrate_for_ruler_distorted.mvapp`（PID `23020`，`11_distorted_2.png` / `11_distorted_uia.json`） | `182` UIA 节点；实测 `像素大小 = 0.047382463`、`工具状态 = [0; 确定]`、`校正图像: 24.15 毫秒`（XML 存档 `33.098 ms`），肉眼可见畸变校正后的黑边梯形补偿 |
| **内部库边界核查** | `tools\.internal\general\hand_eye.hdpl` | 剥离 `<xb>` 后明文 XML **无** `hand_eye` 引用（`False`） |

---

## 1. 过程全景（`4` 个过程） `[观测事实]`

| 过程名 | 访问级别 | 参数签名（`io`/`oo`/`ic`/`oc`） | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Rectify_Image` | public | `io:Image`; `oo:Rectified_Image, X_Axis, Y_Axis`; `ic:ToolHandle, Calibration_Data`; `oc:Adapted_Calibration_Data, Pixel_Size` | 主执行过程：重映射去畸变/去透视，并输出等比例远心标定数据 |
| `Rectify_Image_GetScalingTelecentricCamPar` | public* | `ic:ToolHandle, X, Y, Row1, Column1, Row2, Column2, DistSoll, ImageWidth, ImageHeight`; `oc:CamParam, MeasurementPlanePose` | 辅助生成远心缩放相机参数与测量平面位姿（注：与 `Determine_Pixel_Size` 同名 `local` 过程不同，此工具未标 `local` 且多出 `X, Y` 参数） |
| `Rectify_Image_Info` | public | `oc:Version, Configuration, Training` | 返回工具元信息 |
| `Rectify_Image_Init` | public | `ic:ToolHandle` | 初始化工具状态/句柄 |

---

## 2. 参数与结果契约 `[观测事实]`

### 2.1 输入参数

| 参数 | 分组 | `sem_type` / `type_list` | 行为说明 |
| :--- | :--- | :--- | :--- |
| `Image` | 基本参数 | `image` / `[byte]` | 待校正图像；手册说明彩色图像所有通道均参与处理（注：`<docu>` `type_list` 仅声明 `byte`，非位深限制语义） |
| `Calibration_Data` | 基本参数 | `calib_data` / `[integer]`* | **必需上游输入**（须连自 `Calibrate_Camera`；实测为 `"2D"` 模式 17 项混合 `HTuple`） |

### 2.2 输出结果

| 结果 | 分组 | `sem_type` / `type_list` | 行为说明 |
| :--- | :--- | :--- | :--- |
| `Rectified_Image` | 基本结果 | `image` / `[byte]` | 已去畸变与倾斜/旋转校正的输出图像（分辨率按畸变展开自动调整） |
| `Pixel_Size` | 基本结果 | `extent` / `[real]` | 校正后等比例单像素世界尺寸 |
| `Tool_State` | 基本结果（宿主注入） | `tool_state` | `[0; 确定]` 等状态元组 |
| `Adapted_Calibration_Data` | 其他结果（实测示例已显示） | `calib_data` / `[integer]`* | 适配 `Rectified_Image` 的 **17 项 `"scale"` 模式**远心标定数据 |
| `X_Axis` / `Y_Axis` | 其他结果 | `xld` | 校正后坐标系轴轮廓（X 红 / Y 绿） |
| `Processing_Time` | 其他结果 | `profiling` | 执行耗时（ms，宿主注入） |

---

## 3. 示例实测：`2D` → `scale` 模式转换链路 `[观测事实]`

在 `calibrate_for_ruler_distorted.mvapp` 中，`Calibrate_Camera`（`#18`）→ `Rectify_Image`（`#19`）→ `Measure_Row_Spacing`（`#20`）→ `Evaluate_Expression`（`#21`）：

- **上游输入（`#18.Calibration_Data`）**：`["2D", "area_scan_division", 0.00026066, -3354.06, 6.039e-6, 6e-6, 590.34, 494.00, 1296, 972, ...]`（原图 `1296×972`，强径向畸变 `Kappa=-3354.06`）
- **下游输出（`#19.Adapted_Calibration_Data`）**：`["scale", "area_scan_telecentric_division", 1, 0, 0.0473824625, 0.0473824625, 711.5568, 530.6416, 1423.1136, 1061.2832, 0.443159, 0.535289, 1, 180.0000000000002, 0, 0, 0]`
- **连线实证**：
  - `17.Image -> 19.Image` & `18.Calibration_Data -> 19.Calibration_Data`
  - `19.Rectified_Image -> 20.Image` & `19.Adapted_Calibration_Data -> 20.Calibration_Data`
- **性能权衡 `[观测事实]`**：手册明确指出下游测量/定位工具可直接消费 `Calibrate_Camera` 的 `Calibration_Data` 而无需预先校正整幅图像；在本示例实机中 `Rectify_Image` 耗时 **`24.15 ms`**（XML 存档 `33.098 ms`），约为 `Calibrate_Camera`（`1.10 ms`）的 **`22` 倍**，仅在需要消除畸变/倾斜以改善图像显示或匹配/边缘工具精度时才建议串接本工具。

---

## 4. `[机制级推断]` 与 `[未知项]`

- `[机制级推断]` `Rectify_Image_GetScalingTelecentricCamPar` 与 `Adapted_Calibration_Data` 中的 `"area_scan_telecentric_division"` 表明本工具在完成图像重映射后，将原本的 `"2D"` 针孔畸变标定模型降维封装为统一的 `"scale"` 远心比例尺模型（像素宽高相等 `0.0473824625`、`Kappa=0`、`Magnification=1`），以便下游工具无需区分“标定板直接标定后校正”与“直接确定像素大小”。
- `[未知项]` `<xb>` 加密体内的具体重映射插值方式（如 `gen_image_to_world_plane_map` + `map_image` 的插值核与边界策略）与 `1423.1136×1061.2832` 浮点尺寸在输出图整数像素上的取整规则尚未验证。
