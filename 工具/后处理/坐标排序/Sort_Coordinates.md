# `Sort_Coordinates`（坐标排序）逆向分析与技术说明

> **工具源文件**：`Sort_Coordinates.mvtool`（`6,574` B，SHA-256 `b0463e85a89a15c8a07ca67cb5001545f10ef33f1be907c2b0ef754c66788559`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：后处理｜**总览索引**：[后处理属性排序与数据历史专题解析](../后处理属性排序与数据历史专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`2` 个过程签名、`Sort_By` (`Y`/`X`) 与 `Sort_Order` (`ascending`/`descending`)；**`Sorted_X` `<docu>` 标 `type=[real|string]` 而 `Sorted_Y` 标 `type=[real]`**。
  - 复用 `halconcpp.dll`（`ev_e6de4b7c...`）与 `check_saw_angles.mvapp`（`ev_cc133a13...`）；阶段 A8a 实机补拍（`a8a_sc_default.png`，`183` 节点，**同屏捕获顶栏 `.qm` `排序依照` 与右侧 `QI_ZH` `排序依据` 用词不一致**，`Tool_State=[0; 确定]`，**`0.40 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`11` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据“需要两个相同长度元组”说明与 `halconcpp.dll` 导出 `TupleSortIndex`、`TupleSelect`，推断先对主键数组计算排列索引再同步重排 `(X, Y)`。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实测 `X` 与 `Y` 长度不等时的 `Tool_State` 错误码以及键值相等时的稳定排序保障。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 渲染纯数值面板（无图像画布）、枚举栏与 `Sorted_X`/`Sorted_Y` |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Sort_Coordinates.mvtool` | 等长坐标元组按键同步排序 |
| **算子层** | `halconcpp.dll` | 候选 `TupleSortIndex`、`TupleSelect` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe (无图纯数值板)"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Sort_Coordinates.mvtool (2p)"]
    Tool --> HCpp["halconcpp.dll (TupleSortIndex / TupleSelect)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

接收两个**等长**数值数组 `X` 与 `Y`，以 **`X` 或 `Y`** 为排序键按**升序或降序**联动重排，输出一一配对的 `Sorted_X` 与 `Sorted_Y`。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`check_saw_angles.mvapp` 中临时插入默认态（`0/37` 补拍，同屏实证 `排序依照` vs `排序依据`）

![Sort_Coordinates 实机界面](./images/a8a_sc_default.png)

实测界面：无图像画布；顶栏参数 **`X=0.0`**、**`Y=0.0`**、**`排序依照=Y`**、**`排序顺序=升序`**（对比右侧帮助框写成 **`排序依据`**）；底部 `已排序X=0.0`、`已排序Y=0.0`、`Tool_State=[0; 确定]`；耗时 **`0.40 毫秒`**。

### 2.3 同步索引重排原理

#### 图 ②：主键索引同步重排原理图

```mermaid
flowchart LR
    XY["输入等长数组 X[], Y[]"] --> Key{"Sort_By (Y / X) + Sort_Order"}
    Key --> Idx["TupleSortIndex 得到排列索引 idx[]"]
    Idx --> Sel["TupleSelect(X, idx) 与 TupleSelect(Y, idx)"]
    Sel --> Out["Sorted_X[], Sorted_Y[] (保持配对)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Sort_Coordinates(X, Y, Sort_By, Sort_Order)"] --> L{"|X| == |Y|?"}
    L -- "否" --> E["返回 Tool_State 错误"]
    L -- "是" --> I["按 Sort_By 与 Sort_Order 计算排列索引"]
    I --> O["同步输出 Sorted_X / Sorted_Y + Tool_State"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Sort_Coordinates` | `public` | — | — | `ToolHandle, X, Y, Sort_By, Sort_Order` | `Sorted_X, Sorted_Y` |
| `Sort_Coordinates_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 枚举 / 特例 |
| :--- | :--- | :---: | :--- | :--- |
| `X` / `Y` | `X` / `Y` | `ic` | `integer\|real` / `number` | `mv=true`（需等长） |
| `Sort_By` | **`排序依照`** | `ic` | `string` | `'Y'`；`Y\|X`（`QI_ZH` 写 `排序依据`） |
| `Sort_Order` | 排序顺序 | `ic` | `string` | `'ascending'`；`ascending\|descending` |
| **`Sorted_X`** | `已排序X` | `oc` | **`real\|string`** / `real` | `mv=optional` |
| `Sorted_Y` | `已排序Y` | `oc` | `real` / `real` | `mv=optional` |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Sort_Coordinates.mvtool

    Host->>HDev: Sort_Coordinates_Info()
    MV-->>Host: 注册无图面板与 Sort_By / Sort_Order
    loop 每帧运行
        Host->>HDev: Sort_Coordinates(ToolHandle, X, Y, Sort_By, Sort_Order)
        HDev->>MV: TupleSortIndex + TupleSelect 同步重排
        MV-->>Host: Sorted_X + Sorted_Y + Tool_State
    end
```

## 4. 契约与译文微瑕

- `Sorted_X` `<docu>` 允许 `string` 而 `Sorted_Y` 仅列 `real`；
- `.qm` 使用 **`排序依照`**，而 `quick_info` 正文写 **`排序依据`**（`a8a_sc_default.png` 同屏实证）。

## 5. 临时内存态实测案例

- 基于 `check_saw_angles.mvapp`（`ev_cc133a13...`）插入默认态，耗时 **`0.40 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::TupleSortIndex` / `HalconCpp::TupleSelect` | `halconcpp.dll` | 计算索引并同步重排 X/Y |

### 6.2 官方手册 + `QI_ZH` + `.mvtool` + `.qm` 对账表

| 核对项 | `.qm` / `<docu>` | `QI_ZH` / 对比 | 结论 |
| :--- | :--- | :--- | :--- |
| **`Sort_By` 中文名** | `.qm` **`排序依照`** | `QI_ZH` `排序依据` | 同屏用词不一致 |
| **`Sorted_X` 类型** | `real\|string` | `Sorted_Y` 为 `real` | 轻微契约不一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 常配合 [`Get_Point_Properties`](../获取点属性/Get_Point_Properties.md) 或定位工具输出的坐标数组使用；如需按“先按行再按列”的二维网格排序，可在 `Evaluate_Expression` 中构造组合键或级联两次本工具（须留意浮点微抖动导致的同行乱序）。
