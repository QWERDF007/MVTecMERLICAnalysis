# `Convert_ROI_to_Region`（将 ROI 转换为区域）逆向分析与技术说明

> **工具源文件**：`Convert_ROI_to_Region.mvtool`（`5,503` B，SHA-256 `10d0a39d4271bf4dc38a2e10193b9ce27c81dc3e6022646bd9221e3adf4bca32`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → ROI｜**总览索引**：[ROI创建与转换专题解析](../ROI创建与转换专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`2` 个过程签名与 `2` 项 `Method` 枚举（`united_region` / `individual_regions`）；注意 **`ROI` 输入无 `mv=true`，而输出 `Extracted_Region` 标 `mv=true`**。
  - `26.10.0` `release_notes.html` 明确修复 `ROI` 工具类别传入空参数时未正确更新并返回旧 ROI 结果的缺陷（例举 `Create Circle`）。
  - 复用 `halconcpp.dll` 导出表（`ev_e6de4b7c...`）与 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）；阶段 A7b 实机补拍（`a7b_cr2r_default.png`，`208` 节点，空 ROI 默认 `联合的区域` / `Tool_State=[0; 确定]` / **`0.24 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`8` 条）核验。
- **`[机制级推断]`**：依据 `united_region` / `individual_regions` 与 `halconcpp.dll` 导出 `GenCircle`、`GenRectangle1`、`GenRectangle2`、`GenRegionPoints`、`GenRegionLine`、`Union1`，推断将 ROI 12 元组转换为几何区域并在 `united_region` 模式下执行并集合并。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实测“同时连入上游 ROI 并手动绘制 ROI”时的冲突报错文本。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 左侧 5 种 ROI 绘制按钮、方法下拉与区域叠加显示 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Convert_ROI_to_Region.mvtool` | 解析 ROI 12 元组并生成单一联合或多元组区域 |
| **算子层** | `halconcpp.dll` | 候选 `GenCircle`/`GenRectangle1`/`GenRectangle2`/`GenRegionPoints`/`GenRegionLine`/`Union1` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Convert_ROI_to_Region.mvtool (2p)"]
    Tool --> Helper["MERLICHelper.hdpl (Me_get_*)"]
    Tool --> HCpp["halconcpp.dll (Gen* / Union1)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

与 [Convert_Region_to_ROI](../将区域转换为ROI/Convert_Region_to_ROI.md) 互逆：将用户绘制或上游连入的几何 ROI 转换为二值像素区域 **`Extracted_Region`**，可选合并为单一联合区域或拆分为独立区域元组。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`adapt_brightness_for_measuring.mvapp` 中临时插入默认态（`0/37` 补拍）

![Convert_ROI_to_Region 实机界面](./images/a7b_cr2r_default.png)

实测配置：`方法=联合的区域`，左侧 5 个 ROI 绘制按钮全部启用；空 ROI 时 **`Tool_State=[0; 确定]`**，耗时 **`0.24 毫秒`**；`quick_info` 明确提示“需要已连接 ROI **或**绘制 ROI，但**不能同时使用两者**”。

### 2.3 `united_region` vs `individual_regions` 转换原理

#### 图 ②：ROI 到二值像素区域映射原理图

```mermaid
flowchart LR
    ROI["输入 ROI (circle/rect/paraxial/point/segment)"] --> Gen["按类型生成像素域 (GenCircle / GenRectangle1/2 / GenRegion*)"]
    Gen --> M{"Method?"}
    M -- "united_region (默认)" --> U["Union1 合并为 1 个联合区域"]
    M -- "individual_regions" --> Ind["保留为多个独立区域元组"]
    U --> Out["Extracted_Region (region, mv=true)"]
    Ind --> Out
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Convert_ROI_to_Region(Image, ROI, Method)"] --> C{"ROI 为空?"}
    C -- "是" --> Empty["输出空区域与 Tool_State = (0, 确定)"]
    C -- "否" --> G["逐项解码 ROI 并光栅化为 Region"]
    G --> M{"united_region?"}
    M -- "是" --> U["Union1 归并输出"]
    M -- "否" --> I["原序输出区域元组"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Convert_ROI_to_Region` | `public` | `Image` | `Extracted_Region` | `ToolHandle, ROI, Method` | — |
| `Convert_ROI_to_Region_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 契约特例 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte` / `image` | `mc=false` |
| `ROI` | `ROI` | `ic` | `integer\|real\|string` / `roi` | **未标 `mv=true`** |
| `Method` | 方法 | `ic` | `string` | `'united_region'`；`united_region\|individual_regions` |
| `Extracted_Region` | 已提取的区域 | `oo` | `region` | **`mv=true`** |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Convert_ROI_to_Region.mvtool

    Host->>HDev: Convert_ROI_to_Region_Info()
    MV-->>Host: 声明 5 类 ROI 按钮与 united/individual 枚举
    loop 每帧运行
        Host->>HDev: Convert_ROI_to_Region(Image, ToolHandle, ROI, Method)
        HDev->>MV: 光栅化并可选 Union1
        MV-->>Host: Extracted_Region + Tool_State
    end
```

## 4. 与互逆工具 `Convert_Region_to_ROI` 对照

| 维度 | `Convert_ROI_to_Region` | `Convert_Region_to_ROI` |
| :--- | :--- | :--- |
| **方向** | 几何 ROI → 像素 `Region` | 像素 `Region` → `no_calib` 几何 ROI |
| **多对象控制** | `united_region` / `individual_regions` | `1` 区域对象 → `1` ROI |
| **工具栏 ROI 按钮** | 5 类全启用 | 全禁用 |

## 5. 临时内存态实测案例

- 基于 `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）插入默认空 ROI 态，耗时 **`0.24 ms`**，`Tool_State=[0; 确定]`。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::GenCircle` / `GenRectangle1` / `GenRectangle2` | `halconcpp.dll` | 圆、轴平行矩形、旋转矩形光栅化 |
| `HalconCpp::GenRegionPoints` / `GenRegionLine` / `Union1` | `halconcpp.dll` | 点/线段光栅化与合并 |

### 6.2 官方手册 + `.mvtool` + `release_notes.html` 对账表

| 核对项 | 官方来源 | 真值 / 说明 | 结论 |
| :--- | :--- | :--- | :--- |
| **`26.10.0` RN** | `release_notes.html` | 修复 `ROI` 类别工具传入空参数返回旧 ROI 结果的问题 | 已核验 |
| **`mv` 不对称** | `<docu>` | `ROI` 无 `mv=true`，`Extracted_Region` 有 `mv=true` | 契约特例 |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |

## 7. 排错指南与工程最佳实践

- 遵循 `quick_info` 提示：**已连接的 `ROI` 与手动绘制的 ROI 不要混用**；若需把多个来源合并为单一 `Processing_Region`，可在下游使用 [`Merge_Regions`](../../../后处理/合并区域/Merge_Regions.md)。
