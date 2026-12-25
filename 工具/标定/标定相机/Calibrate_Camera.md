# Calibrate_Camera（标定相机）深度解析

> **工具类别**：标定（Calibration）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Calibrate_Camera.mvtool`（`37,070` B，`12` 个过程，**全部 `12` 个 `<xb>` 加密**）  
> **示例覆盖**：**`3 / 37`** 个 `.mvapp` 示例（`calibrate_for_ruler_simple.mvapp`、`calibrate_for_ruler_changed_distance.mvapp`、`calibrate_for_ruler_distorted.mvapp`）  
> **关联工具**：[Determine_Pixel_Size](../确定像素大小/Determine_Pixel_Size.md) ｜ [Set_Calibration_Origin](../设置标定起始点/Set_Calibration_Origin.md) ｜ [Rectify_Image](../校正图像/Rectify_Image.md)

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Calibrate_Camera.mvtool`（剥离 `<xb>`） | `12` 个过程（含 `10` public + `2` local；具备 `_Train`/`_Train_UpdateData`/`_Train_RemoveData` 及 `_Load`/`_Save` 持久化钩子，是 6 个含 `_Load`/`_Save` 工具之一） |
| **标定板资源目录** | `MERLIC-26.10\calib\` | 共 **`9`** 份 `.cpd` 描述文件（`5mm`–`1200mm`）+ `test_calibration_plates.pdf`（`157,676` B，仅测试用） |
| **REA 归档清查** | `calibrate_for_ruler_simple.mvapp`：`ev_9a2cc67e...`（摘要 `ev_93de4ac0...`，`15→15`）<br>`calibrate_for_ruler_changed_distance.mvapp`：`ev_dfff0f67...`（摘要 `ev_a33f75f6...`，`15→15`）<br>`calibrate_for_ruler_distorted.mvapp`：`ev_26192531...`（摘要 `ev_ac7368e3...`，`15→15`） | 三份工程均含 `Calibrate_Camera_1/Training_Image_6.hobj`（`1,265,648` B）与 **`8` 份 `serialized_item_0..7`**（大小完全固定：`238/146/110/38/38/38/38/38` B，但 SHA-256 各自独立） |
| **实机 UIA / 截图** | `calibrate_for_ruler_simple.mvapp`（PID `19440`，`10f_simple_calibrate.png` / `10f_simple_calibrate_uia.json`） | `View::ToolBoardMainAreaTraining` + `Gui::HalconWdg` + `Gui::RoiWidget`；实测显示 `标定板描述文件`=`calplate_80mm.cpd`、执行耗时 `1.10 ms` |
| **内部库边界核查** | `tools\.internal\general\hand_eye.hdpl`（`31` 明文过程） | 剥离 `<xb>` 后的明文 XML **未出现** `hand_eye`/`HandEye` 引用（`False`）；是否由 `<xb>` 内部调用属 `[未知项]` |

---

## 1. 过程全景（`12` 个过程） `[观测事实]`

| 过程名 | 访问级别 | 参数签名（`io`/`oo`/`ic`/`oc`） | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Calibrate_Camera` | public | `io:Image`; `oo:Marks, X_Axis, Y_Axis`; `ic:ToolHandle, Reference_ROI, Distance_In_World, Unit, Camera_Setup_Mode`; `oc:Calibration_Origin, Calibration_Data, Calibration_Error, Maximum_Local_Error, Maximum_Global_Error, Camera_Tilt, Camera_Rotation` | 主执行过程（常规运行与实时相机设置模式） |
| `Calibrate_Camera_Init` | public | `ic:ToolHandle` | 初始化工具状态/句柄 |
| `Calibrate_Camera_Info` | public | `oc:Version, Configuration, Training` | 返回工具元信息 |
| `Calibrate_Camera_Train` | public | `oo:Marks_Train`; `ic:ToolHandle, Calibration_Plate_Descriptor`; `oc:Calibration_Error_Train` | 执行标定板检测与单帧标定训练 |
| `Calibrate_Camera_Train_UpdateData` | public | `io:Training_Image`; `ic:ToolHandle, DataIndex` | 更新训练槽位图像 |
| `Calibrate_Camera_Train_RemoveData` | public | `ic:ToolHandle, DataIndex` | 删除训练槽位数据 |
| `Calibrate_Camera_Load` | public | `ic:ToolHandle, SerializedItems` | 从 `.mvapp` 的 `serialized_item_0..7` 恢复训练标定状态 |
| `Calibrate_Camera_Save` | public | `ic:ToolHandle`; `oc:SerializedItems` | 导出 `8` 项序列化标定状态 |
| `Calibrate_Camera_UpdateParams` | public | `ic:ToolHandle, Reference_ROI, UpdatedParameterName`; `oc:Reference_ROI_Out` | 参数交互轻刷新（参考 ROI 规范化） |
| `Calibrate_Camera_CreateGrid` | public | `oo:GridContours`; `ic:ToolHandle, Width, Height, Factor, GridNum` | 生成可视化网格轮廓 |
| `Calibrate_Camera_ProjectGrid` | `local` | `io:GridContours`; `oo:ContourProjected`; `ic:ToolHandle, CameraParamFinal, CameraPoseFinal, Factor` | 将网格投影至最终相机参数与位姿（仅内部调用） |
| `Calibrate_Camera_TiltRotation` | `local` | `ic:ToolHandle, CameraPoseFinal`; `oc:CameraTilt, CameraRotation` | 由 `CameraPoseFinal` 计算倾斜角与旋转角（仅内部调用） |

---

## 2. 参数与结果契约（`.mvtool` `<docu>` + 实测 XML 校验） `[观测事实]`

### 2.1 输入参数（运行态 & 训练态）

| 参数 | 分组 | `sem_type` / `type_list` | 默认值 / 枚举 / 范围（实测） | 语义说明 |
| :--- | :--- | :--- | :--- | :--- |
| `Image` | 基本参数 | `image` / `[byte]` | — | 若输入彩色图像，仅取第 1 通道（红色通道） |
| `Unit` | 基本参数 | `string` / `[string]` | `'mm'`（10 单位：纳米/微米/毫米/厘米/米/点/pica/英寸/英尺/码） | 转换默认 mm 标定板单位；若配置了 `Reference_ROI` + `Distance_In_World`，`Unit` 被忽略 |
| `Reference_ROI` | 其他参数 | `roi` / `[integer\|real\|string]` | 空 | 单个参考 ROI（多 ROI 仅取最后创建者；圆取直径，轴平行矩形取长轴），用于异平面重新定标 |
| `Distance_In_World` | 其他参数 | `extent` / `[integer\|real]` | `10`（XML `setRange [0.001, 1000]`） | `Reference_ROI` 对应的实际距离 |
| `Camera_Setup_Mode` | 其他参数 | `condition` / `[integer]` | `0`（XML `setRange [0, 1]`） | `0`=仅使用已训练标定数据（省耗时）；`1`=每个周期重新标定当前图像（相机调试） |
| `Calibration_Plate_Descriptor` | 训练参数 | `filename` / `[string]` | `'calplate_10mm.cpd'`（**`9` 枚举**：`5, 10, 20, 40, 80, 160, 320, 640, 1200mm`） | MVTec 带定位图案六边形标定板描述文件 |

### 2.2 输出结果

| 结果 | 分组 | `sem_type` / `type_list` | XML 实测范围 | 语义说明 |
| :--- | :--- | :--- | :--- | :--- |
| `Calibration_Data` | 基本结果 | `calib_data` / `[integer]`* | — | **类型声明差异**：`<docu>` 标 `integer`，实测序列化为 **17 元素混合 `HTuple`**（见第 3 节） |
| `Calibration_Error` | 基本结果 | `real` / `[real]` | `[-1e6, 1e6]` | 平均重投影误差（像素）；约 `0.1 px` 为良好 |
| `Camera_Tilt` | 基本结果 | `angle.deg` / `[real]` | `[-360, 360]`（手册语义 `0°–90°`） | 相机与标定板夹角（`0°` 垂直） |
| `Camera_Rotation` | 基本结果 | `angle.deg` / `[real]` | `[-360, 360]`（手册语义 `-180°–180°`） | 标定板面内旋转（顺时针为正） |
| `Tool_State` | 基本结果（宿主注入） | `tool_state` / mixed | `[0, "Ok"]` | 标准工具状态元组 |
| `Calibration_Origin` | 其他结果 | `roi` / `[integer\|real\|string]` | — | 标定板坐标原点（点 ROI） |
| `Maximum_Local_Error` | 其他结果 | `extent` / `[real]` | `[0, 32767]` | 单标记最大重投影偏差（像素） |
| `Maximum_Global_Error` | 其他结果 | `extent` / `[real]` | `[0, 32767]` | 左上至右下对角标记最大距离偏差（像素） |
| `Marks` / `X_Axis` / `Y_Axis` | 其他结果 | `xld` | — | `Marks` 仅 `Camera_Setup_Mode=1` 时非空；X 红 / Y 绿 |
| `Marks_Train` / `Calibration_Error_Train` | 训练结果 | `xld` / `real` | `[-1e6, 1e6]` | 训练态检出标记与误差 |

> **实机翻译差异 `[观测事实]`**：`10f_simple_calibrate.png` 右下角训练误差标签显示为 **`校准错误训练`**（值 `0.077080333`），而官方中文手册写作 `标定误差训练`；此外 Qt `objectName` 存在拼写 `TrainigDataLayout`。

---

## 3. `Calibration_Data` 17 元素格式与 3 份示例实测对比 `[观测事实]`

| 示例工程 | `Reference_ROI` / `Distance_In_World` | `Calibration_Error` | `Maximum_Local` / `Global` | `Tilt` / `Rotation` | `Calibration_Data` 前缀（17 项 `HTuple`） | `Processing_Time` |
| :--- | :--- | :---: | :---: | :---: | :--- | :---: |
| `calibrate_for_ruler_simple.mvapp`（Tool `#23`） | 空 / `10` | `0.07708` | `0.3884` / `0.1582` | `0.0375°` / `-0.1011°` | `["2D", "area_scan_division", 3.27e-4, -210.41, 5.996e-6, 6e-6, 584.30, 494.20, 1296, 972, 3.764, ... , 0]` | `3.256 ms`（实机 `1.10 ms`） |
| `calibrate_for_ruler_changed_distance.mvapp`（Tool `#14`） | **`line` ROI** / **`55`**（异平面参考） | `0.07681` | `0.3891` / `0.1682` | `0.0382°` / `-0.1012°` | `["2D", "area_scan_division", 3.33e-4, -210.08, 5.996e-6, 6e-6, 583.98, 493.92, 1296, 972, 3.456, ... , 0]` | `2.134 ms` |
| `calibrate_for_ruler_distorted.mvapp`（Tool `#18`） | 空 / `10` | `0.07080` | `0.2965` / `0.0782` | `0.0269°` / `-0.1027°` | `["2D", "area_scan_division", 2.61e-4, -3354.06, 6.039e-6, 6e-6, 590.34, 494.00, 1296, 972, 3.733, ... , 0]` | `3.29 ms` |

- **数据模式归纳 `[观测事实]`**：`Calibrate_Camera` 输出的 `Calibration_Data` 第 `0` 项恒为 **`"2D"`**，第 `1` 项为 **`"area_scan_division"`**，后接 `8` 个相机内参（`Focus, Kappa, Sx, Sy, Cx, Cy, Width, Height`）与 `7` 个位姿分量（`Tx, Ty, Tz, Rx, Ry, Rz, PoseType=0`），合计 **`17` 项**；而 `distorted` 样本的 `Kappa = -3354.06` 显著大于常规镜头的 `-210.41`，直观体现大畸变建模。
- **持久化契约 `[观测事实]`**：`merlic_program.xml` 的 `<SerializedDataTuple>` 固定引用 `Calibrate_Camera_1/serialized_item_0..7`（共 `8` 项，`238, 146, 110, 38×5` B），三份工程的 `8` 项 SHA-256 互不相同。`[机制级推断]` 固定字节长度说明这 8 项很可能对应 HALCON 序列化的固定结构定长对象/控制元组（如 `CameraParam`、`CameraPose`、状态标志等），具体逐项内容因 `<xb>` 加密及未反序列化解析仍属 `[未知项]`。

---

## 4. 与 `hand_eye.hdpl`（31 明文过程）的边界对照 `[观测事实]`

阶段 2 清查的 [内部HDPL共享库、序列化与远程调试协议深度解析.md](../../../通用/内部HDPL共享库、序列化与远程调试协议深度解析.md) 中 `general\hand_eye.hdpl`（`156,681` B，`31` 过程，**0 个 `<xb>`**）包含 `calibrate_hand_eye_stationary_cam_approx`、`calibrate_robot_touching_point`、`rectify_image_and_compute_matching_plane_moving_cam` 等面向**三维机器人手眼标定**的 HALCON 示例助手过程；而本工具仅面向单平面 **2D 标定板相机标定**，两者职责清晰分离。由于 `<xb>` 过程体加密，无法在静态下证明 `Calibrate_Camera` 内部是否间接调用 `hand_eye.hdpl` 中的辅助工具函数（如 `read_dict_tuple`），保持 `[未知项]`。

---

## 5. `[未知项]`

1. `Calibrate_Camera` 内部 `<xb>` 加密的精确算子序列（如 `find_calib_object` / `camera_calibration` / `Calibration_Data` 异平面缩放算法）。
2. `serialized_item_0..7` 每个文件内部对应的确切序列化对象映射。
3. `<docu>` 标定板下拉只列出了 `9` 份标准 `.cpd`，自定义 `.cpd` 在 `MERLIC Creator` UI 中如何挂载校验未实测。
