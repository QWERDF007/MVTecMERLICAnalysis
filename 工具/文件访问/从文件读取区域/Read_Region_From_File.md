# `Read_Region_From_File`（从文件读取区域）逆向分析、底层原理与技术说明

> **类别**：文件访问（File_access / 实机工具库 `文件访问权限`）｜**源文件**：`Read_Region_From_File.mvtool`（`10,029` B，SHA-256 `24ce9432ffd23867da10362a2248ef8b9c1215544db970ea3c93d60133634229`，`halcon_version="26.05.0.1"`，`4` 过程 / `4` `<xb>`）  
> **目录对齐**：已从过渡目录 `工具/系统/` 独立迁至 `工具/文件访问/`（对齐官方 `Tool_reference\File_access\`）。  
> **示例命中**：`0 / 37`（无随附 `.mvapp` 示例，本批在只读 Creator 会话补拍默认面板）  
> **官方资料**：`help\manual\{en-us,zh-cn}\Content\Tool_reference\File_access\read_region_from_file.html` 与 `quick_info`。  
> **配对工具**：[Write_Region_To_File.md](../将区域写入文件/Write_Region_To_File.md)｜[系统与文件访问工具专题解析.md](../../系统/系统与文件访问工具专题解析.md)

---

## 0. 实证边界声明

| 证据类别 | 实证范围 |
| :--- | :--- |
| **`[观测事实]`** | `Read_Region_From_File.mvtool` 全部 `4` 个公开过程与 `<docu>`；`tools_zh_CN.qm` 全量 `5` 词条；双语手册与 `quick_info`（均支持 `.hobj` / `.reg`）；`halconcpp.dll`（`ev_e6de4b7c...`）导出核验；`26.10.0` `release_notes.html` `0` 点名；Creator 只读实机面板 `a8b_rrf_default.png`；**阶段 `R4` 隔离沙箱双格式回读实测**：成功回读 `r4_ne2.hobj`（`2,293` B，`ev_cd4a5599...`）与 `r4_ne2.reg`（`2,232` B，`ev_41117e43...`），`#94`/`#95` 均验收 **`3` 区域**、`[26496.0...`、`[0; 确定]`；**阶段 `EXT.AI2` 非区域 `.hobj` 报错实证**：传入 `byte` 图像文件 `non_region_img.hobj`（`191,504` B）返回 **`Tool_State=100`**（`Error when reading region from file '%1'`，**保留**原失败路径于 `Current_File_Name`），日志精确抛出 **`Error #5279 (21000)`**（行 `41`: `Unexpected object detected`）（详见 [运行期边界_AI2后端实测与多语言流水线深度解析.md](../../../通用/运行期边界_AI2后端实测与多语言流水线深度解析.md)）。 |
| **`[机制级推断]`** | `<xb>` 过程体内部通过 `FileExists` 检查路径存在性，再按扩展名调用 `ReadRegion`（`.reg`）或 `ReadObject`（`.hobj`）反序列化 HALCON 游程编码区域。 |
| **`[未知项]`** | 全部 `4` 段过程体均为 `<xb>` 加密；未保存获取 `r4_ne2` 3 个区域全部精确浮点面积值。 |

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 提供文件选择对话框（`sem=filename.read`）与路径环境变量展开；经 `hdevenginecpp.dll`（`ev_3fc52438...`）驱动。 |
| **工具契约层** | `Read_Region_From_File.mvtool`（`4` 过程） | 约束 `File_Name`（默认 `Me_region.hobj`）与输出 `Region[mv]`、`Current_File_Name`。 |
| **底层视觉库** | `halconcpp.dll`（`ev_e6de4b7c...`） | 提供文件存在检测与 `.hobj`/`.reg` 二进制反序列化。 |

```mermaid
flowchart LR
    H["merlic_creator.exe / merlic_rte.exe"] --> E["hdevenginecpp.dll (ev_3fc52438...)"]
    E --> T["Read_Region_From_File.mvtool (4p)"]
    FS["磁盘文件 (.hobj / .reg)"] --> T
    T --> K["halconcpp.dll (FileExists / ReadRegion / ReadObject)"]
    K --> O["Region[mv] + Current_File_Name"]
```

---

## 2. 功能定位、实景界面与核心算法原理

**一句话定位**：从磁盘 `.hobj` 或 `.reg` 文件中加载先前通过 [Write_Region_To_File.md](../将区域写入文件/Write_Region_To_File.md) 或 HALCON 导出的游程编码区域对象（`Region`），用于固定掩膜复用、跨工程标定区域传递与离线回放。

### 2.1 实机默认面板（`0/37` 只读会话补拍）

![Read_Region_From_File 默认面板](./images/a8b_rrf_default.png)

实机观测（`a8b_rrf_default.png`，`192` UIA 节点，**`0.19 ms`**，`工具状态=[0; 确定]`）：
- 左侧工具库分类名为 **`文件访问权限 -> 从文件读取区域`**；
- 默认 `文件名称=Me_region.hobj`，在磁盘不存在该文件的情况下初始仍显示 `当前文件名称=`（空）与 `[0; 确定]`。

#### 图 1b：`R4` 隔离目录 `.reg` 回读与面积评估闭环实测（`已选取=3`、`所有=1`）

![Read_Region_From_File R4 隔离沙箱 .reg 回读评估](./images/r4_rrf_reg_loopback.png)

### 2.2 游程编码区域文件格式原理图

```mermaid
flowchart LR
    F1["Me_region.hobj (HALCON 通用二进制对象容器)"] --> D1["ReadObject 解析对象类型与元组头"]
    F2["*.reg (HALCON 经典区域文件)"] --> D2["ReadRegion 直接解析游程表 (Row, ColBegin, ColEnd)"]
    D1 --> R["内存 HRegion 游程数据结构"]
    D2 --> R
    R --> O["Region[mv] 输出至下游检测/评估工具"]
```

### 2.3 核心执行流程图

```mermaid
flowchart TD
    S["读取 File_Name (默认 Me_region.hobj)"] --> EX{"FileExists(File_Name) ?"}
    EX -- "否" --> E1["返回空 Region 与 Tool_State 错误/警告"]
    EX -- "是" --> EXT{"后缀类型 (.reg vs .hobj)"}
    EXT -- ".reg" --> RR["ReadRegion 读取区域"]
    EXT -- ".hobj" --> RO["ReadObject 读取 HALCON 对象"]
    RR --> OUT["输出 Region[mv] 与 Current_File_Name"]
    RO --> OUT
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `4` 个公开过程签名

| # | 过程名 | `access` | 签名 | 说明 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Read_Region_From_File` | `public` | `ic:(ToolHandle,File_Name)` → `oo:(Region) oc:(Current_File_Name)` | 主读取过程 |
| 2 | `Read_Region_From_File_Info` | `public` | `∅` → `oc:(Version,Configuration,Training)` | 元数据宣告 |
| 3 | `Read_Region_From_File_Init` | `public` | `ic:(ToolHandle)` → `∅` | 句柄初始化（**对比 `Write_Region_To_File` 无 `_Init`**） |
| 4 | `Read_Region_From_File_UpdateParams` | `public` | `ic:(ToolHandle,File_Name,UpdatedParameterName)` → `oc:(File_Name_Out)` | 路径参数标准化回写 |

### 3.2 主过程全端口矩阵（`4` 个参数）

| 方向 | 参数名 | `.qm` 中文名 | `type` / `sem_type` | 默认值 | `mv` |
| :---: | :--- | :--- | :--- | :--- | :---: |
| `oo` | `Region` | `区域` | `region` | — | `optional` |
| `ic` | `ToolHandle` | `ToolHandle` | `[integer]` / `tool_handle` | — | — |
| `ic` | `File_Name` | `文件名称` | `[string]` / `filename.read` | `'Me_region.hobj'` | `false` |
| `oc` | `Current_File_Name` | `当前文件名称` | `[string]` / `filename` | 实际解析路径 | `false` |

### 3.3 全生命周期时序图

```mermaid
sequenceDiagram
    autonumber
    participant Host as merlic_creator.exe
    participant Tool as Read_Region_From_File.mvtool
    participant HAL as halconcpp.dll

    Host->>Tool: _Info()
    Host->>Tool: _Init(ToolHandle)
    opt 用户更改 File_Name
        Host->>Tool: _UpdateParams(ToolHandle, File_Name, "File_Name")
        Tool-->>Host: File_Name_Out
    end
    Host->>Tool: Read_Region_From_File(ToolHandle, File_Name)
    Tool->>HAL: FileExists + ReadRegion / ReadObject
    HAL-->>Tool: HRegion 或错误
    Tool-->>Host: Region[mv], Current_File_Name, Tool_State
```

---

## 4. 非旧版定位与配对差异

- 本工具与 `Write_Region_To_File` 均属于现行**文件访问权限（`File_access`）**类别，**未被弃用**（不同于旧版 `Read_From_File`）；
- 本工具含 `_Init` 且不依赖 `Image` 输入，而配对写工具无 `_Init` 但强制要求 `Image`（7 像素类型）。

---

## 5. 内存态测试与 `R4` 双格式回读实测（`0/37` 官方示例未命中）

- 在只读会话中通过工具库搜索插入 `Read_Region_From_File`，默认 `Me_region.hobj` 不存在时实测 **`0.19 ms`**、`Tool_State=[0; 确定]`、`当前文件名称` 为空。
- **`R4` 隔离沙箱 `.hobj` / `.reg` 双格式回读对照**（全程位于 `scratch\r4_sandbox\`，与配对 [Write_Region_To_File.md](../将区域写入文件/Write_Region_To_File.md) 联测，安装目录零改动）：
  - **非空 `r4_ne2.hobj`**（`2,293` B，REA `ev_cd4a5599...`，熵 `5.5202`）→ `#94` 评估 **`已选取=3`、`所有区域已被接受=1`、`[26496.0...`**，`0.77 ms`，`[0; 确定]`；
  - **非空 `r4_ne2.reg`**（`2,232` B，REA `ev_41117e43...`，熵 `5.4038`）→ `#95` 评估 **`已选取=3`、`所有区域已被接受=1`、`[26496.0...`**，`0.87 ms`，`[0; 确定]`；
  - **空 `r4_test.hobj`**（`19` B，`ev_e9e07460...`）与 **`0` B `r4_test.reg`** 均正常返回空区域与 `[0; 确定]`。

---

## 6. 底层算子映射与官方手册 / `.qm` 一致性核对

- **候选 HALCON C++ 符号（`halconcpp.dll` `ev_e6de4b7c...` 已命中）**：`FileExists`、`ReadRegion`、`ReadObject`。
- **手册与 `.qm` 核对**：双语手册与 `quick_info` 均明确支持 `.hobj` / `.reg`；`.qm` `5` 词条语义准确无错译；`26.10.0` `release_notes.html` `0` 命中。

---

## 7. 排错指南（`Tool_State`）与工程建议

- 生产部署建议使用绝对路径或 MERLIC 环境变量路径（避免依赖当前工作目录导致找不到 `Me_region.hobj`）；读取的静态掩膜若与当前相机分辨率不一致，需在下游配合裁剪或坐标对齐。

---

## 8. 阶段 A8b 审核校验汇总 `[观测事实]`

| 维度 | 结论 |
| :--- | :--- |
| D1 契约 / D2 符号 | `4/4` 过程、`4` 主端口；`3/3` 候选 C++ 符号命中 `halconcpp.dll` |
| D3 手册 / D4 `.qm` | 双语手册与 `5` `.qm` 词条核对无错译；`26.10.0` RN `0` 命中 |
| D5–D7 图表与卫生 | `./images/a8b_rrf_default.png` 与 `./images/r4_rrf_reg_loopback.png` 正文独立铺图；`4` 类 Mermaid 图齐全（`0` HTML 标签、`0` 表格内嵌图） |
