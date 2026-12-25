# Set_Calibration_Origin（设置标定起始点）深度解析

> **工具类别**：标定（Calibration）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Set_Calibration_Origin.mvtool`（`12,266` B，`4` 个过程，**全部 `4` 个 `<xb>` 加密**）  
> **示例覆盖**：**`0 / 37`** 个随附 `.mvapp` 示例（全量扫描安装目录 37 份示例均未使用本工具，故本篇无示例实测 XML 与实机工具面板截图）  
> **关联工具**：[Calibrate_Camera](../标定相机/Calibrate_Camera.md) ｜ [Determine_Pixel_Size](../确定像素大小/Determine_Pixel_Size.md) ｜ [Rectify_Image](../校正图像/Rectify_Image.md)

---

## 0. 证据基线与局限

| 证据层 | 来源 | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Set_Calibration_Origin.mvtool`（剥离 `<xb>`） | `4` 个过程（全部 public，无 local、无 `_Train`/`_Load`/`_Save`，含 `_Init` 与 `_UpdateParams`） |
| **示例工程全量扫描** | `examples\` 全部 `37` 份 `.mvapp` | 命中 **`0 / 37`**（无法采集实测 `Adapted_Calibration_Data` 序列化样例） |
| **官方中文手册** | `Tool_reference\Calibration\set_calibration_origin.html` | 坐标系平移、面内旋转、对齐数据联动及左右手系切换规则 |
| **内部库边界核查** | `tools\.internal\general\hand_eye.hdpl` | 剥离 `<xb>` 后明文 XML **无** `hand_eye` 引用（`False`） |

---

## 1. 过程全景（`4` 个过程） `[观测事实]`

| 过程名 | 访问级别 | 参数签名（`io`/`oo`/`ic`/`oc`） | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Set_Calibration_Origin` | public | `io:Image`; `oo:X_Axis, Y_Axis`; `ic:ToolHandle, Origin, Calibration_Data, Alignment_Data, Orientation, Handedness`; `oc:Adapted_Calibration_Data` | 主执行过程：重设世界坐标系原点/方向/左右手系 |
| `Set_Calibration_Origin_Info` | public | `oc:Version, Configuration, Training` | 返回工具元信息 |
| `Set_Calibration_Origin_Init` | public | `ic:ToolHandle` | 初始化工具状态/句柄 |
| `Set_Calibration_Origin_UpdateParams` | public | `ic:ToolHandle, UpdatedParameterName, Origin`; `oc:Origin_Out` | 原点 ROI 参数交互轻刷新 |

---

## 2. 参数与结果契约 `[观测事实]`

### 2.1 输入参数

| 参数 | 分组 | `sem_type` / `type_list` | 默认值 | 行为说明 |
| :--- | :--- | :--- | :--- | :--- |
| `Image` | 基本参数 | `image` / `[byte\|int1\|int2\|uint2\|int4\|int8\|real]` | — | **兼容宽像素类型**（唯一显式支持多种整数/浮点位深的 `T2` 工具；其余 3 个标定工具 `<docu>` 均仅列 `byte`） |
| `Origin` | 基本参数 | `roi` / `[real\|string]` | 空 | **仅支持单个点 ROI**；若上游连接或手动绘制包含多个 ROI，仅最后创建的 ROI 生效 |
| `Calibration_Data` | 基本参数 | `calib_data` / `[integer]`* | — | **必需上游输入**（须连自 `Calibrate_Camera` / `Determine_Pixel_Size` / `Rectify_Image`；实测序列化格式为 17 项混合 `HTuple`） |
| `Orientation` | 基本参数 | `angle.deg` / `[real]` | `'0'` | x-y 平面内旋转角（单位 °）：`0`=水平向右，`1..180`=逆时针，`-1..-180`=顺时针 |
| `Alignment_Data` | 其他参数 | `hom_mat2d` / `[integer\|real]` | 空 | 可选对齐变换矩阵（来自匹配对齐、直线边缘对齐、对齐图像或旋转图像），使新坐标系随目标位姿动态跟随 |
| `Handedness` | 其他参数 | `string` / `[string]` | `'right_handed'` | 坐标系手性：`right_handed`（x→y 逆时针 90°）或 `left_handed`（x→y 顺时针 90°） |

### 2.2 输出结果

| 结果 | 分组 | `sem_type` / `type_list` | 行为说明 |
| :--- | :--- | :--- | :--- |
| `Adapted_Calibration_Data` | 基本结果 | `calib_data` / `[integer]`* | 更新原点/朝向/手性后的标定数据，供下游测量/定位工具消费 |
| `Tool_State` | 基本结果（宿主注入） | `tool_state` | 标准工具状态元组 |
| `X_Axis` / `Y_Axis` | 其他结果 | `xld` | 新坐标系可视化轴轮廓（X 红 / Y 绿） |
| `Processing_Time` | 其他结果 | `profiling` | 执行耗时（ms，宿主注入） |

---

## 3. 机制与链路定位 `[机制级推断]`

```mermaid
flowchart LR
    C1["Calibrate_Camera<br/>(2D, area_scan_division)"] -->|"Calibration_Data"| SO["Set_Calibration_Origin"]
    C2["Determine_Pixel_Size<br/>(scale, telecentric)"] -->|"Calibration_Data"| SO
    C3["Rectify_Image<br/>(scale, telecentric)"] -->|"Adapted_Calibration_Data"| SO
    AL["Align 工具<br/>(Alignment_Data: hom_mat2d)"] -. "可选跟随" .-> SO
    PT["上游点 ROI / 手绘点"] -->|"Origin"| SO
    SO -->|"Adapted_Calibration_Data"| DWN["下游测量 / 定位工具"]
```

- 与 [Calibrate_Camera](../标定相机/Calibrate_Camera.md)（原点固定在标定板中心）和 [Determine_Pixel_Size](../确定像素大小/Determine_Pixel_Size.md)（原点固定在图像中心）不同，`Set_Calibration_Origin` **不重新标定内参或像素大小**，而是在既有 17 项 `Calibration_Data` 基础上变换其测量平面位姿（及可能 Handedness 标志）。
- 当上游同时接入 `Alignment_Data`（`hom_mat2d`）时，原点与朝向可在产线工件平移/旋转时实时对齐到工件坐标系。

---

## 4. `[未知项]`

1. 由于 `0 / 37` 示例使用本工具且 `<xb>` 加密，**`left_handed` 模式下 `Adapted_Calibration_Data` 17 元素 `HTuple` 的具体位姿编码差异**（例如 `PoseType` 或旋转角取反/标志位）尚未实测验证。
2. 未验证本工具在 `MERLIC Creator` 中的真实 `ToolBoard` 面板布局与 `Handedness` 下拉中文文案（待后续授权临时新建工程实机核验）。
