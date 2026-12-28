# `Transform_Regions`（转换区域）逆向分析与技术说明

> **工具源文件**：`Transform_Regions.mvtool`（`8,349` B，SHA-256 `f8d5d0938302289daec094ccc0f1777336214f78c4b9f3e55136486cce150f19`，`halcon_version="26.05.0.1"`，`3` 个过程，`3` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`3 / 37`｜**所属分类**：后处理｜**总览索引**：[后处理属性排序与数据历史专题解析](../后处理属性排序与数据历史专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`3` 个过程签名（含 `[local] Transform_Regions_local`）与完整 `14` 项 `Method` 枚举。
  - 复用 REA 归档 `count_defect_clusters.mvapp`（`ev_c23df612...`）、`detect_scratches_on_metal.mvapp`（`ev_7b444019...`）与 `halconcpp.dll`（`ev_e6de4b7c...`）；`classify_and_inspect_wood.mvapp`（`101.2 MB`）延续跳过全包遍历，复用阶段 6 流式解析结果。
  - 阶段 A8a 实机补拍（`a8a_tr_live.png`，`count_defect_clusters.mvapp` `#78 Unite Defect Clusters`，`197` 节点，`方法=并集`，`Tool_State=[0; 确定]`，**`0.31 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`20` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `14` 项枚举及 `halconcpp.dll` 导出 `FillUp`、`ShapeTrans`、`SmallestCircle`、`InnerCircle`、`Skeleton`、`Complement`、`Union1`、`Connection`、`Difference`，推断 `Transform_Regions_local` 按方法分派对应 HALCON 区域变换算子（注意已排除不存在的 `OuterCircle`）。
- **`[未知项]`**：`3` 段 `<xb>` 加密体未解密；未实测 `border` 模式的准确轮廓宽度（`1 px` 膨胀/腐蚀差集）与 `complement` 在未接入 `Image` 时的域大小。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 叠加显示绿色转换区域与 `14` 方法下拉 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Transform_Regions.mvtool` | 经 `[local] Transform_Regions_local` 分派 `14` 种变换 |
| **算子层** | `halconcpp.dll` | 候选 `FillUp`、`ShapeTrans`、`Skeleton`、`Complement`、`Union1`、`Connection` 等 |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Transform_Regions.mvtool (3p)"]
    Tool --> Loc["local: Transform_Regions_local"]
    Loc --> HCpp["halconcpp.dll (FillUp / ShapeTrans / Skeleton / Union1 / Connection)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

对输入区域元组执行 `14` 种几何外包/内接拟合、拓扑填充/求补/骨架化、**合并（`union`）** 或 **拆分（`separate`）**，输出 `Transformed_Regions`。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`count_defect_clusters.mvapp` 中 `#78 Unite Defect Clusters` 实景

![Transform_Regions 实机界面](./images/a8a_tr_live.png)

实测配置：`方法=并集`（`union`）；上游接 `从文件获取图像` 与 `评估缺陷群集 -> 缺陷`；绿色高亮显示已合并为单一对象的缺陷群；`Tool_State=[0; 确定]`；耗时 **`0.31 毫秒`**；下游直连 `Close Defect C... (应用区域形态学)`。

### 2.3 `14` 种转换方法分组原理

#### 图 ②：14 种区域变换算子分组原理图

```mermaid
flowchart LR
    Reg["输入 Regions"] --> G1["外接/内接形状: convex_hull / equivalent_ellipse / outer_circle / inner_circle / paraxial_rectangle / rectangle / inner_paraxial_rectangle / inner_center"]
    Reg --> G2["拓扑与集合: filled / complement / skeleton / border"]
    Reg --> G3["元组基数变换: union (合并) / separate (拆分连通域)"]
    G1 --> Out["Transformed_Regions"]
    G2 --> Out
    G3 --> Out
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Transform_Regions(Image, Regions, Method)"] --> D["local: Transform_Regions_local 分派 14 项枚举"]
    D --> O["输出 Transformed_Regions + Tool_State = (0, 确定)"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `3` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Transform_Regions` | `public` | `Image, Regions` | `Transformed_Regions` | `ToolHandle, Method` | — |
| `Transform_Regions_Info` | `public` | — | — | — | `Version, Configuration, Training` |
| `Transform_Regions_local` | `local` | `Region, Image` | `RegionsTransformed` | `ToolHandle, Method` | — |

### 3.2 `Method` 全部 `14` 项枚举与 `.qm` 译名勘误

| 枚举值 | `.qm` 中文名 | 规范术语 / 语义 | 备注 |
| :--- | :--- | :--- | :--- |
| `filled`（默认） | 已填充 | 填充孔洞 | — |
| `convex_hull` | 凸包 | 最小凸包 | — |
| `equivalent_ellipse` | 等效椭圆 | 二阶矩等效椭圆 | — |
| `outer_circle` | 外圆 | 最小外接圆 | — |
| `inner_circle` | 内圆 | 最大内接圆 | — |
| `paraxial_rectangle` | 与坐标轴平行的矩形 | 外接轴平行矩形 | — |
| `rectangle` | 矩形 | 最小外接旋转矩形 | — |
| **`inner_paraxial_rectangle`** | **`内与坐标轴平行的矩形`** | 最大内接轴平行矩形 | 译文别扭 |
| **`inner_center`** | **`内心`** | 保证落在区域内部的中心点 | 易误解 |
| **`skeleton`** | **`框架`** | 形态学骨架 | 常见称“骨架” |
| **`complement`** | **`补充`** | 补集（图像域减去区域） | 应作“补集” |
| `union` | 并集 | `Union1` 合并为单区域 | — |
| `separate` | 分开 | `Connection` 拆为独立连通域 | — |
| `border` | 边界 | 区域边界线 | — |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Transform_Regions.mvtool

    Host->>HDev: Transform_Regions_Info()
    MV-->>Host: 注册 14 项 Method 枚举
    loop 每帧运行
        Host->>HDev: Transform_Regions(Image, Regions, ToolHandle, Method)
        HDev->>MV: 调用 local Transform_Regions_local
        MV-->>Host: Transformed_Regions + Tool_State
    end
```

## 4. 典型流水线组合模式

- `Transform_Regions(union)` → `Apply_Region_Morphology(closing)` → `Transform_Regions(separate)` 是工业缺陷聚类检测的经典三段式（如 `count_defect_clusters.mvapp` 中 `#78 → #79 → #80`）：只有先 `union` 为单对象，`closing` 才能跨对象桥接。

## 5. 官方示例工程拆解

1. **`count_defect_clusters.mvapp`**（`ev_c23df612...`，`#78` `union` / `#80` `separate`）：`#78` 实测 **`0.31 ms`**。
2. **`detect_scratches_on_metal.mvapp`**（`ev_7b444019...`，`#93` `Union` / `#94` `Border`）。
3. **`classify_and_inspect_wood.mvapp`**（跳过全包遍历，流式解析 `#68` `Seperate Defects` / `#69` `Create borders`）。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::FillUp` / `ShapeTrans` / `Skeleton` / `Complement` | `halconcpp.dll` | 填充、几何外包变换、骨架、补集 |
| `HalconCpp::SmallestCircle` / `InnerCircle` / `Union1` / `Connection` | `halconcpp.dll` | 外接/内接圆、并集与连通域拆分 |

### 6.2 官方手册 + `.qm` 对账表

| 核对项 | `.qm` 原文 | 推荐含义 | 结论 |
| :--- | :--- | :--- | :--- |
| **`4` 处别扭/错译** | `补充`/`框架`/`内心`/`内与坐标轴平行的矩形` | 补集/骨架/内点中心/最大内接轴平行矩形 | **译文待优化** |
| **示例命中** | `3` 份示例 | `3 / 37` | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 当上游 `Convert_Region_to_ROI(point)` 在 C 型或环形区域上把点放进空白孔洞时，应先串联本工具 **`inner_center`**（界面名 `内心`）保证点严格落入前景内部。
- 与 `Merge_Regions` 区分：单路多元素内部聚合用 `Transform_Regions(union)`，双路独立区域集合运算用 [`Merge_Regions`](../合并区域/Merge_Regions.md)。
