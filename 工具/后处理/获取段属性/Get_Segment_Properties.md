# `Get_Segment_Properties`（获取段属性）逆向分析与技术说明

> **工具源文件**：`Get_Segment_Properties.mvtool`（`7,410` B，SHA-256 `2a6a071035128cd2edb8783b69dbe8b517f70d974d2089eeb50bd604756f74eb`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：后处理｜**总览索引**：[后处理属性排序与数据历史专题解析](../后处理属性排序与数据历史专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约与 `2` 个过程签名（`Segment` 与全部 `8` 项输出均标 `mv=true`）。
  - 复用 `check_saw_angles.mvapp`（`ev_cc133a13...`）、`halconcpp.dll`（`ev_e6de4b7c...`）与 `MERLICHelper.hdpl`（`audit_internal_procs.json`）；阶段 A8a 实机补拍（`a8a_gsp_default.png`，`208` 节点，`Tool_State=[0; 确定]`，**`0.19 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`12` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `MERLICHelper.hdpl` 与 `halconcpp.dll` 导出 `DistancePp`、`AngleLx`，推断调用 `Me_get_line` 解码端点并计算欧氏长度、水平倾角与中点。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实测已标定段 ROI 输入下的输出单位与 `Orientation` 精确值域（`-180..180` vs `-90..90`）。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 仅解锁段 ROI 按钮，展示 `8` 项属性输出 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Get_Segment_Properties.mvtool` | 解码段 ROI 并计算几何指标 |
| **算子/辅助层** | `MERLICHelper.hdpl` / `halconcpp.dll` | 候选 `Me_get_line`、`DistancePp`、`AngleLx` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Get_Segment_Properties.mvtool (2p)"]
    Tool --> Helper["MERLICHelper.hdpl (Me_get_line)"]
    Tool --> HCpp["halconcpp.dll (DistancePp / AngleLx)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

从一个或多个有向段 ROI 提取起终点坐标、**长度（`Length`）**、**方向角（`Orientation`）** 与**中点坐标（`X_Center`, `Y_Center`）** 共 `8` 项数值数组。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`check_saw_angles.mvapp` 中临时插入默认态（`0/37` 补拍）

![Get_Segment_Properties 实机界面](./images/a8a_gsp_default.png)

实测状态：空输入 `Segment` 时底部完整展示 `8` 项输出与 `工具状态=[0; 确定]`，耗时 **`0.19 毫秒`**。

### 2.3 几何公式原理

#### 图 ②：段 ROI 几何属性推导原理图

```mermaid
flowchart LR
    ROI["Segment (12-tuple line roi, mv=true)"] --> End["Me_get_line -> (X_Start,Y_Start) 到 (X_End,Y_End)"]
    End --> Len["Length = sqrt((dX)^2 + (dY)^2)"]
    End --> Ang["Orientation = AngleLx (deg)"]
    End --> Mid["Center = ((X1+X2)/2, (Y1+Y2)/2)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Get_Segment_Properties(Image, Segment)"] --> D["解码段起终点"]
    D --> C["计算 Length / Orientation / Center"]
    C --> O["输出全部 8 项 real 数组 + Tool_State"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Get_Segment_Properties` | `public` | `Image` | — | `ToolHandle, Segment` | `X_Start, Y_Start, X_End, Y_End, Length, Orientation, X_Center, Y_Center` |
| `Get_Segment_Properties_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 多值 |
| :--- | :--- | :---: | :--- | :---: |
| `Image` | 图像 | `io` | `byte` / `image` | `mv=false` |
| `Segment` | 段 | `ic` | `integer\|real\|string` / `roi` | `mv=true` |
| `X_Start` / `Y_Start` | `X 轴起点` / `Y 轴起点` | `oc` | `real` / `coordinates.{x,y}` | `mv=true` |
| `X_End` / `Y_End` | `X 轴终点` / `Y 轴终点` | `oc` | `real` / `coordinates.{x,y}` | `mv=true` |
| `Length` | 长度 | `oc` | `real` / `extent` | `mv=true` |
| `Orientation` | 方向 | `oc` | `real` / `angle` | `mv=true` |
| `X_Center` / `Y_Center` | `X 轴中点` / `Y 轴中点` | `oc` | `real` / `coordinates.{x,y}` | `mv=true` |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Get_Segment_Properties.mvtool

    Host->>HDev: Get_Segment_Properties_Info()
    MV-->>Host: 解锁段 ROI 按钮并注册 8 项输出
    loop 每帧运行
        Host->>HDev: Get_Segment_Properties(Image, ToolHandle, Segment)
        HDev->>MV: 调用 Me_get_line / DistancePp / AngleLx
        MV-->>Host: 8 项几何属性 + Tool_State
    end
```

## 4. 调试妙用：可视化隐藏衍生段

- `Get_Paraxial_Rectangle_Properties` 与 `Get_Rectangle_Properties` 输出的 `Front_Segment`/`Back_Segment` **不会在自身画布绘制**；临时串联本工具即可在画布直观看到前/后段方向与精确端点。

## 5. 临时内存态实测案例

- 基于 `check_saw_angles.mvapp`（`ev_cc133a13...`）插入默认空输入态，耗时 **`0.19 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子 / 过程表

| 符号 | 所属库 | 推断角色 |
| :--- | :--- | :--- |
| `Me_get_line` | `MERLICHelper.hdpl` | 解析段 ROI 12 元组 |
| `HalconCpp::DistancePp` / `HalconCpp::AngleLx` | `halconcpp.dll` | 计算线段长度与水平方向角 |

### 6.2 官方手册 + `.qm` 对账表

| 核对项 | 官方手册 / `.qm` | 实测真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 常接在 [`Fit_Segment`](../../处理/综合测量/拟合段/Fit_Segment.md)、[`Measure_Oriented_Edge_Segment`](../../处理/测量/测量定向边缘段/Measure_Oriented_Edge_Segment.md) 或 [`Measure_Longest_Edge_Segment`](../../处理/测量/测量最长边缘段/Measure_Longest_Edge_Segment.md) 后读取线段几何量。
