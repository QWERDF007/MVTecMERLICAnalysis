# `Calibrate_Camera`（标定相机）逆向分析与技术说明

> **工具源文件**：`Calibrate_Camera.mvtool`（`37,070` B，SHA-256 `c4a1b2397cafd474e98cbbccdf753d5a37588728a17f1376bfa2e2939afc1bfa`，`halcon_version="26.05.0.1"`，`12` 个过程，全部 `<xb>` 加密体未解密）  
> **官方示例命中**：**`3 / 37`**（`calibrate_for_ruler_simple.mvapp`、`calibrate_for_ruler_changed_distance.mvapp`、`calibrate_for_ruler_distorted.mvapp`）｜**所属分类**：标定（Calibration）  
> **关联工具**：[Determine_Pixel_Size.md](../确定像素大小/Determine_Pixel_Size.md) ｜ [Set_Calibration_Origin.md](../设置标定起始点/Set_Calibration_Origin.md) ｜ [Rectify_Image.md](../校正图像/Rectify_Image.md)

---

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 XML 含 `12` 个过程（`10` public + `2` local，具备 `_Train`/`_Train_UpdateData`/`_Train_RemoveData` 及 `_Load`/`_Save`，是全部 `102` `.mvtool` 中 `6` 个持久化工具之一）与 `16` 个主过程端口（`io=1, oo=3, ic=5, oc=7`，`<docu>` 参数 `16/16` 完整）；`tools_zh_CN.qm` 上下文含 **`39`** 条词条（全文命中 `40` 次）。
  - 标定板目录 `MERLIC-26.10\calib\` 含 **`9`** 份 `.cpd` 描述文件（`5mm`–`1200mm`）+ `test_calibration_plates.pdf`。**实证 26.10 `release_notes.html` 修复**：`Calibrate_Camera_Train` `<docu>` `<values>` 已包含 **`calplate_40mm.cpd`**，但同时捕获两处原厂瑕疵：`<file_ext_descr>` 拼写为 **`"Calibration Plate Desription"`**（缺 `c`），且 `tools_zh_CN.qm` 中 **`calplate_40mm.cpd` 译文留空**！
  - 复用阶段 3 REA 归档：`calibrate_for_ruler_simple.mvapp`（`ev_9a2cc67e...`）、`calibrate_for_ruler_changed_distance.mvapp`（`ev_dfff0f67...`）、`calibrate_for_ruler_distorted.mvapp`（`ev_26192531...`），均含 `15→15` 唯一节点及 `Calibrate_Camera_1/serialized_item_0..7`（定长 `238/146/110/38×5` B，各工程 SHA-256 不同）。
  - 实机 UIA / `PrintWindow`（PID `19440`）验证 `View::ToolBoardMainAreaTraining`、`calplate_80mm.cpd`、`1.10 ms` 及 `校准错误训练` 标签（同时获 `tools_zh_CN.qm` 实锤）。
- **`[机制级推断]`**：内部基于 HALCON 相机标定框架（候选算子 `find_calib_object`、`set_calib_data_cam_param`、`set_calib_data_calib_object`、`calibrate_cameras`、`get_calib_data`，均经 REA `halconcpp.dll` `ev_e6de4b7c...` 核验导出存在）求解 `area_scan_division` 内参（含径向畸变 `Kappa`）与平面外参位姿；8 份定长 `serialized_item_0..7` 对应固化后的相机参数、位姿与辅助标定状态元组。
- **`[未知项]`**：`12` 段 `<xb>` 加密体未解密；`serialized_item_0..7` 逐项二进制内部映射、异平面 `Reference_ROI` 比例重算细节、以及是否间接调用 `hand_eye.hdpl` 助手函数均未直接观测。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 切换 `处理`/`训练` 模式、管理 `Training_Image_*.hobj` 槽位、调 `_Save`/`_Load` 存取 `serialized_item_0..7`、注入 `Tool_State` |
| **引擎层** | `hdevenginecpp.dll` | 调度 `12` 个过程（含训练/加载/保存与网格投影） |
| **工具层** | `Calibrate_Camera.mvtool` | 标定板检测、重投影误差与倾角/旋转角计算、异平面参考尺度适配 |
| **标定板资源层** | `calib\calplate_*.cpd`（`9` 份） | 提供六边形标定板圆点阵列物理坐标定义 |
| **底层算子层** | `halconcpp.dll` / `halcon.dll` | `HCalibData` 模型与 2D 针孔畸变标定求解 |

#### 图 ①：架构图（训练、持久化与运行态分工）

```mermaid
flowchart LR
    CPD["calib/calplate_*.cpd (9 份)"] --> TRN["Calibrate_Camera_Train"]
    HOST["merlic_creator.exe / hdevenginecpp.dll"] --> TRN
    TRN -->|"Save (8 份)"| SER["serialized_item_0..7 (238/146/110/38x5 B)"]
    SER -->|"Load"| RUN["Calibrate_Camera 主执行"]
    RUN --> HAL["halconcpp.dll (HCalibData / CalibrateCameras)"]
    HAL --> OUT["17 项 2D Calibration_Data + 误差 + Tilt/Rotation"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

**通过单幅带定位图案的 MVTec 六边形标定板图像完成 2D 相机内参（含径向畸变 `Kappa`）与平面外参位姿标定，支持异平面 `Reference_ROI` 重定标与 `Camera_Setup_Mode` 实时装调，输出 `17` 项 `"2D"` `Calibration_Data` 供下游去畸变或直接测量。**

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`calibrate_for_ruler_simple.mvapp` 训练与运行混合界面

![Calibrate_Camera 标定板训练与结果面板实景](./images/01_simple_train_view.png)

图中清晰展示 4 项实证细节：
1. 左侧为 `处理` / `训练` 双模式切换栏（`View::ToolBoardMainAreaTraining`），右上显示 `标定板描述文件 = calplate_80mm.cpd`；
2. 主画布将标定原点红/绿右手坐标轴投影至待测直尺图像；
3. 底部结果依次显示 `标定数据`、`标定误差=0.077080`、`相机倾斜=0.037511°`、`相机旋转=-0.10114°`、`工具状态=[0; 确定]`；
4. 右下训练结果标签实测为 **`校准错误训练 = 0.077080333`**（与 `.qm` 词条及手册 `标定误差训练` 的偏差已实锤），状态栏耗时 **`1.10 ms`**。

### 2.3 核心约束、`Calibration_Data` 结构与关键参数机理

#### 图 ②：原理图（17 项 `"2D"` `Calibration_Data` 元组与误差几何）

```mermaid
flowchart LR
    CD["17 项 Calibration_Data HTuple"] --> P0["[0..1]: '2D', 'area_scan_division'"]
    CD --> P1["[2..9]: 内参 8 项\n(Focus, Kappa, Sx, Sy, Cx, Cy, W, H)"]
    CD --> P2["[10..16]: 位姿 7 项\n(Tx, Ty, Tz, Rx, Ry, Rz, PoseType=0)"]
    P1 --> ERR["重投影误差:\nCalibration_Error (均值 ~0.1 px)\nMax_Local / Max_Global"]
    P2 --> ANG["local _TiltRotation:\nCamera_Tilt (0..90 deg)\nCamera_Rotation (-180..180 deg)"]
```

- **标定板成像质量规则（官方手册）**：圆点直径 `≥ 20 px`、白色区域灰度 `≥ 100`、明暗对比度 `> 100`、亮度均匀且直方图峰值不得过曝到 `255`。
- **异平面重定标**：若被测件与标定板平行但不在同一平面，填入 `Reference_ROI` + `Distance_In_World`（此时 **`Unit` 参数被忽略**）。
- **实时装调开关**：`Camera_Setup_Mode=1` 每帧重标定并输出 `Marks`（用于调镜头垂直/对焦）；生产运行须切回 **`0`** 以复用训练态数据并节省耗时。

### 2.4 算法流程推演

#### 图 ③：流程图（训练持久化与运行态双模式分支）

```mermaid
flowchart TD
    S["触发 Calibrate_Camera"] --> MODE{"Camera_Setup_Mode == 1?"}
    MODE -- "是 (装调模式)" --> DET["检测当前帧标定板标记 (推断 FindCalibObject)"]
    DET --> FOUND{"检出标定板?"}
    FOUND -- "否" --> E1["Tool_State 报错: 找不到标定板"]
    FOUND -- "是" --> SOLVE["求解相机参数与位姿 + _TiltRotation"]
    MODE -- "否 (运行模式)" --> REUSE["直接复用 _Load 恢复的标定参数/位姿"]
    REUSE --> REF{"是否提供 Reference_ROI?"}
    SOLVE --> REF
    REF -- "是" --> RESCALE["按 Distance_In_World 缩放测量平面 (忽略 Unit)"]
    REF -- "否" --> UNIT["按 Unit 转换 mm"]
    RESCALE --> OUT["输出 17 项 Calibration_Data / 误差 / Tilt / Rotation / Axes"]
    UNIT --> OUT
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `12` 个过程签名全集 `[观测事实]`

| # | 过程名 | 访问级别 | `io` / `oo` | `ic` | `oc` |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | `Calibrate_Camera` | `public` | `io:Image`; `oo:Marks, X_Axis, Y_Axis` | `ToolHandle, Reference_ROI, Distance_In_World, Unit, Camera_Setup_Mode` | `Calibration_Origin, Calibration_Data, Calibration_Error, Maximum_Local_Error, Maximum_Global_Error, Camera_Tilt, Camera_Rotation` |
| 2 | `Calibrate_Camera_Init` | `public` | — | `ToolHandle` | — |
| 3 | `Calibrate_Camera_Info` | `public` | — | — | `Version, Configuration, Training` |
| 4 | `Calibrate_Camera_Train` | `public` | `oo:Marks_Train` | `ToolHandle, Calibration_Plate_Descriptor` | `Calibration_Error_Train` |
| 5 | `Calibrate_Camera_Train_UpdateData` | `public` | `io:Training_Image` | `ToolHandle, DataIndex` | — |
| 6 | `Calibrate_Camera_Train_RemoveData` | `public` | — | `ToolHandle, DataIndex` | — |
| 7 | `Calibrate_Camera_Load` | `public` | — | `ToolHandle, SerializedItems` | — |
| 8 | `Calibrate_Camera_Save` | `public` | — | `ToolHandle` | `SerializedItems` |
| 9 | `Calibrate_Camera_UpdateParams` | `public` | — | `ToolHandle, Reference_ROI, UpdatedParameterName` | `Reference_ROI_Out` |
| 10 | `Calibrate_Camera_CreateGrid` | `public` | `oo:GridContours` | `ToolHandle, Width, Height, Factor, GridNum` | — |
| 11 | `Calibrate_Camera_ProjectGrid` | `local` | `io:GridContours`; `oo:ContourProjected` | `ToolHandle, CameraParamFinal, CameraPoseFinal, Factor` | — |
| 12 | `Calibrate_Camera_TiltRotation` | `local` | — | `ToolHandle, CameraPoseFinal` | `CameraTilt, CameraRotation` |

### 3.2 主过程与训练参数全矩阵（主过程 `<docu>` `16/16` 全对齐） `[观测事实]`

| 方向 | 端口名（QM 中文名） | `sem_type` / `type_list` | 默认值 / 范围 / 枚举 | 说明 |
| :---: | :--- | :--- | :--- | :--- |
| `io` | `Image`（`图像`） | `image` / `byte` | — | 彩图仅取第 1 通道（红） |
| `ic` | `ToolHandle`（`ToolHandle`） | `tool_handle` / `integer` | — | 实例句柄 |
| `ic` | `Unit`（`单位`） | `string` / `string` | `mm`（`10` 单位枚举） | 有 `Reference_ROI` 时忽略 |
| `ic` | `Reference_ROI`（`参考 ROI`） | `roi` / `integer\|real\|string` | 空（`<docu>` 异常含 `value_max=0`） | 仅取最后创建者 |
| `ic` | `Distance_In_World`（`实际距离`） | `extent` / `integer\|real` | `10` / **`[0.001, 1000]`** | 异平面已知距离 |
| `ic` | `Camera_Setup_Mode`（`相机设置模式`） | `condition` / `integer` | `0`（`0`/`1`） | `0`=复用训练，`1`=每周期重标 |
| 训练 | `Calibration_Plate_Descriptor`（`标定板描述文件`） | `filename` / `string` | `calplate_10mm.cpd`（**`9` 枚举**含 `40mm`） | 标定板 `.cpd` |
| `oc` | `Calibration_Data`（`标定数据`） | `calib_data` / `integer`* | `multivalue=true` | 实测 `17` 项 `"2D"` 混合 `HTuple` |
| `oc` | `Calibration_Error`（`标定误差`） | `real` / `real` | `[-1e6, 1e6]` | 均值重投影误差（px） |
| `oc` | `Camera_Tilt` / `Camera_Rotation` | `angle.deg` / `real` | 手册 `0..90°` / `-180..180°` | 倾角与面内旋转 |
| `oc` | `Calibration_Origin`（`标定原点`） | `roi` / `integer\|real\|string` | 可选 | 点 ROI |
| `oc` | `Maximum_Local_Error` / `Maximum_Global_Error` | `extent` / `real` | `[0, 32767]` | 局部/对角线最大误差（px） |
| `oo` | `Marks` / `X_Axis` / `Y_Axis` | `xld` | `Marks` 仅模式 `1` 非空 | 标记与坐标轴轮廓 |

<details>
<summary>展开 <code>Unit</code> 全部 <code>10</code> 项枚举值（对齐 <code>.mvtool &lt;docu&gt;</code>）</summary>

`nm` | `µm` | `mm` | `cm` | `m` | `point` | `pica` | `inch` | `foot` | `yard`

</details>

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（`_Init` / `_Load` / `_Train` / `_Save` / 运行 / 装调）

```mermaid
sequenceDiagram
    participant C as merlic_creator.exe
    participant T as Calibrate_Camera.mvtool
    participant H as halconcpp.dll

    C->>T: _Info() + _Init(ToolHandle)
    opt 打开已有 MVApp
        C->>T: _Load(ToolHandle, serialized_item_0..7)
    end
    opt 训练模式更新标定板
        C->>T: _Train_UpdateData(Training_Image, DataIndex)
        C->>T: _Train(ToolHandle, Calibration_Plate_Descriptor)
        T->>H: 检测标定板与求解标定 (推断)
        H-->>T: CameraParam / Pose / Marks_Train
        T-->>C: Marks_Train / Calibration_Error_Train
        C->>T: _Save(ToolHandle) -> serialized_item_0..7
    end
    opt 运行态修改 Reference_ROI
        C->>T: _UpdateParams(ToolHandle, Reference_ROI, UpdatedParameterName)
    end
    loop 每个执行周期
        C->>T: Calibrate_Camera(Image, ToolHandle, ...)
        T-->>C: Calibration_Data (17 项) / 误差 / Tilt / Rotation / Axes
    end
```

---

## 4. 特殊机制：`hand_eye.hdpl` 边界与 `serialized_item_0..7` 持久化

- **与 `hand_eye.hdpl`（`31` 明文过程）的区别**：`tools\.internal\general\hand_eye.hdpl` 面向三维机器人手眼标定，本工具聚焦单平面 2D 相机标定；剥离 `<xb>` 后明文 XML 无 `hand_eye` 引用。
- **固定字节持久化**：3 份官方示例均严格保存 `8` 份 `serialized_item_0..7`，字节长度恒为 **`238 / 146 / 110 / 38×5` B**（内容 SHA-256 各自独立）。

---

## 5. 官方 3 份标定示例对比 `[观测事实]`

| 示例工程 | `Reference_ROI` / 实际距离 | `Calibration_Error` | `Max Local` / `Global` | `Tilt` / `Rotation` | `Kappa` | 耗时 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `calibrate_for_ruler_simple.mvapp` | 空 / `10` | `0.07708` | `0.3884` / `0.1582` | `0.0375°` / `-0.1011°` | `-210.41` | `3.256 ms`（实机 `1.10 ms`） |
| `calibrate_for_ruler_changed_distance.mvapp` | `line` / `55` | `0.07681` | `0.3891` / `0.1682` | `0.0382°` / `-0.1012°` | `-210.08` | `2.134 ms` |
| `calibrate_for_ruler_distorted.mvapp` | 空 / `10` | `0.07080` | `0.2965` / `0.0782` | `0.0269°` / `-0.1027°` | **`-3354.06`** | `3.29 ms` |

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子校验（REA `halconcpp.dll` `ev_e6de4b7c...`） `[观测事实]`

| 候选算子 | `operators_en_US.key` | `halconcpp.dll` 导出 | 说明 |
| :--- | :---: | :---: | :--- |
| `find_calib_object` | `True` | `FindCalibObject` (`True`) | 标定板圆点定位 `[机制级推断]` |
| `set_calib_data_cam_param` / `set_calib_data_calib_object` | `True` | `SetCalibDataCamParam` / `SetCalibDataCalibObject` (`True`) | 标定模型初始化 `[机制级推断]` |
| `calibrate_cameras` / `get_calib_data` | `True` | `CalibrateCameras` / `GetCalibData` (`True`) | 求解与提取内外参 `[机制级推断]` |
| `camera_calibration` | `False` | `CameraCalibration` (`True`) | 经典标定接口 `[机制级推断]` |

### 6.2 `manual/en-us`、`manual/zh-cn`、`quick_info/zh-cn`、QM 与 26.10 RN 对账

| 核对维度 | 实测结论 / 原厂瑕疵 |
| :--- | :--- |
| **26.10 `release_notes`：`calplate_40mm.cpd`** | **已修复**：`Calibrate_Camera_Train` `<values>` 现含全部 `9` 份 `.cpd`（含 `40mm`）；但 **`tools_zh_CN.qm` 中 `calplate_40mm.cpd => ` 译文留空**（其余 8 份均有映射）！ |
| **XML `<file_ext_descr>` 拼写错误** | `"Calibration Plate Desription"`（缺字母 `c`） |
| **翻译偏差（QM 实锤）** | `Calibration_Error_Train` = **`校准错误训练`**（手册为 `标定误差训练`）；`Maximum_Local_Error` = `本地误差上限`；Qt `objectName` 拼写 `TrainigDataLayout` |
| **注解差异** | `Calibration_Data` `<docu>` 标 `integer`（实际 `17` 项混合 `HTuple`）；`Reference_ROI` `<docu>` 含异常 `value_max=0.000000` |

---

## 7. 排错指南（`Tool_State`）与最佳实践

核验自 `tools\tools_zh_CN.qm`（上下文 `Tool_State`） `[观测事实]`：

| 英文源串 | 中文 `Tool_State` 文案 | 排查建议 |
| :--- | :--- | :--- |
| `Could not find the calibration plate` | `找不到标定板` | 检查圆点直径 `≥20 px`、对比度 `>100`、不过曝、`.cpd` 尺寸是否匹配实物 |
| `Failed to load calibration plate descriptor: '%1'` | `无法加载标定板描述文件：“%1”` | 检查 `calib\` 下 `.cpd` 文件路径及权限 |
| `An error occurred during the deserialization of saved training data...` | `反序列化保存的训练数据时出错...` | 旧版 MVApp 或 `serialized_item_*` 损坏，需重新执行训练并保存 |

- **最佳实践**：仅在装调镜头时临时置 `Camera_Setup_Mode=1`，量产必须改回 `0`；打印版 `test_calibration_plates.pdf` 仅供测试不可用于精密计量。
