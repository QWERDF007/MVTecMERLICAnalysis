# `Get_Rectangle_Properties`（获取矩形属性）逆向分析与技术说明

> **工具源文件**：`Get_Rectangle_Properties.mvtool`（`8,249` B，SHA-256 `412e8f0e662e4904fd57eb23ddb39a4d6e9da4c703b7ed8e724844713980367e`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：后处理｜**总览索引**：[后处理属性排序与数据历史专题解析](../后处理属性排序与数据历史专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约与 `2` 个过程签名；**`Area` 独标 `mv=optional`，其余 `7` 项输出均标 `mv=true`**。
  - 复用 `check_saw_angles.mvapp`（`ev_cc133a13...`）与 `MERLICHelper.hdpl`（`audit_internal_procs.json`）；阶段 A8a 实机补拍（`a8a_grp_default.png`，`198` 节点，`Tool_State=[0; 确定]`，**`0.23 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`12` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `MERLICHelper.hdpl` 内部过程列表，推断调用 `Me_get_rect` 解码旋转矩形中心/主短轴/方向角，再调用 `Me_insert_line` 构造 `Front_Segment`/`Back_Segment`。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实测已标定旋转矩形输入是否同样强制回退像素域。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 仅解锁旋转矩形按钮，展示 6 项数值并折叠前/后段于 `+` |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Get_Rectangle_Properties.mvtool` | 解码旋转矩形并构造前/后段 |
| **辅助库** | `MERLICHelper.hdpl` | 候选 `Me_get_rect`、`Me_insert_line` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Get_Rectangle_Properties.mvtool (2p)"]
    Tool --> Helper["MERLICHelper.hdpl (Me_get_rect / Me_insert_line)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

从一个或多个可旋转矩形 ROI 提取中心坐标、**`Major_Length`**、**`Minor_Length`**、**`Orientation`**、**`Area = Major · Minor`**，以及沿箭头方向的前/后边段 ROI。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`check_saw_angles.mvapp` 中临时插入默认态（`0/37` 补拍）

![Get_Rectangle_Properties 实机界面](./images/a8a_grp_default.png)

实测状态：底部默认露出 `X 轴中点`、`Y 轴中点`、`长轴长度`、`短轴长度`、`方向`、`面积` 与 `工具状态=[0; 确定]`（`前段`/`后段` 折叠于 `+`），耗时 **`0.23 毫秒`**。

### 2.3 旋转矩形几何拆解原理

#### 图 ②：旋转矩形属性与前/后段推导原理图

```mermaid
flowchart LR
    ROI["Rectangle (12-tuple rect roi, mv=true)"] --> Get["Me_get_rect -> Center, Major, Minor, Orientation"]
    Get --> Area["Area = Major_Length * Minor_Length"]
    Get --> Segs["Me_insert_line 生成 Front_Segment / Back_Segment"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Get_Rectangle_Properties(Image, Rectangle)"] --> D["解码旋转矩形 ROI"]
    D --> C["计算面积并生成前/后边段 ROI"]
    C --> O["输出全部 8 项属性 + Tool_State"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Get_Rectangle_Properties` | `public` | `Image` | — | `ToolHandle, Rectangle` | `Front_Segment, Back_Segment, X_Center, Y_Center, Major_Length, Minor_Length, Orientation, Area` |
| `Get_Rectangle_Properties_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 多值特例 |
| :--- | :--- | :---: | :--- | :---: |
| `Image` | 图像 | `io` | `byte` / `image` | `mv=false` |
| `Rectangle` | 矩形 | `ic` | `integer\|real\|string` / `roi` | `mv=true` |
| `Front_Segment` / `Back_Segment` | 前段 / 后段 | `oc` | `integer\|real\|string` / `roi` | `mv=true` |
| `X_Center` / `Y_Center` | `X 轴中点` / `Y 轴中点` | `oc` | `real` / `coordinates.{x,y}` | `mv=true` |
| `Major_Length` / `Minor_Length` | 长轴长度 / 短轴长度 | `oc` | `real` / `extent` | `mv=true` |
| `Orientation` | 方向 | `oc` | `real` / `angle` | `mv=true` |
| **`Area`** | 面积 | `oc` | `real` / `area` | **`mv=optional`** |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Get_Rectangle_Properties.mvtool

    Host->>HDev: Get_Rectangle_Properties_Info()
    MV-->>Host: 解锁旋转矩形按钮并注册 8 项输出
    loop 每帧运行
        Host->>HDev: Get_Rectangle_Properties(Image, ToolHandle, Rectangle)
        HDev->>MV: 调用 Me_get_rect / Me_insert_line
        MV-->>Host: 8 项属性 + Tool_State
    end
```

## 4. 与 `Get_Paraxial_Rectangle_Properties` 对比

- 轴平行矩形 ROI 请使用 [`Get_Paraxial_Rectangle_Properties`](../获取与坐标轴平行的矩形属性/Get_Paraxial_Rectangle_Properties.md)；旋转矩形 ROI 必须使用本工具（两者互不兼容）。

## 5. 临时内存态实测案例

- 基于 `check_saw_angles.mvapp`（`ev_cc133a13...`）插入默认空输入态，耗时 **`0.23 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选内部过程（经 `audit_internal_procs.json` 核验）

| 符号 | 所属库 | 推断角色 |
| :--- | :--- | :--- |
| `Me_get_rect` / `Me_insert_line` | `MERLICHelper.hdpl` | 解析旋转矩形与构建衍生前/后段 ROI |

### 6.2 官方手册 + `.mvtool` + `.qm` 对账表

| 核对项 | 官方 / `<docu>` | 说明 | 结论 |
| :--- | :--- | :--- | :--- |
| **`Area` 多值声明** | `mv=optional` | 其余 `7` 输出均标 `mv=true` | 轻微契约不一致 |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 可将 `Front_Segment` / `Back_Segment` 接至 [`Get_Segment_Properties`](../获取段属性/Get_Segment_Properties.md) 以可视化检查旋转矩形的方向约定。
