# `Read_From_File`（从文件读取）逆向分析、底层原理与技术说明

> **类别**：旧版（Legacy，工具库默认隐藏，仅搜索关键词露出）｜**源文件**：`Read_From_File.mvtool`（`18,507` B，SHA-256 `0416a7b523f99a2e438aef53cabb2eaa8f44ff8b6196bbde32c63235a696d6df`，`halcon_version="26.05.0.1"`，`6` 过程 / `6` `<xb>`，`2` `local` 过程）  
> **官方弃用与替代建议**：`help\manual` 与 `quick_info` 明确标注**已设为旧版，未来版本不再维护或更新**；建议改用 **`save-results`** 等现代通讯插件（见 [图像源配置与26.10通信架构深度解析.md](../../../通用/图像源配置与26.10通信架构深度解析.md)）。  
> **示例命中**：`0 / 37`｜**同族总览**：[旧版IO与串口工具专题解析.md](../旧版IO与串口工具专题解析.md)

---

## 0. 实证边界声明

| 证据类别 | 实证范围 |
| :--- | :--- |
| **`[观测事实]`** | `Read_From_File.mvtool` 全部 `6` 个过程（`4` `public` + `2` `local`）与 `<docu>`；`tools_zh_CN.qm` 全量 `14` 词条（实证 `line => 线` 错译）；双语 `read_from_file.html` 与 `quick_info`；`halconcpp.dll`（`ev_e6de4b7c...`）导出核验；`26.10.0` `release_notes.html` `0` 点名；Creator 只读实机面板 `a8b_rff_default.png`。 |
| **`[机制级推断]`** | `<xb>` 过程体内部在 `Connect=1` 时调用 `local` 过程 `_OpenFile`（`OpenFile` 打开文本流）并缓存在 `ToolHandle` 中，每周期按 `Read_Accesses_Per_Cycle` 循环调用 `_ReadItem`（对应 `FreadChar` / `FreadString` / `FreadLine`），并在销毁时经 `_Finalize` 调用 `CloseFile` 释放 OS 句柄。 |
| **`[未知项]`** | 全部 `6` 段过程体均为 `<xb>` 加密；未实测多工具通过 `File_Handle_Used` 复用同一句柄时的 EOF 竞态与编码（UTF-8/ANSI）行为。 |

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 默认隐藏旧版工具库节点，搜索命中后可插入；退出/删除时调用 `_Finalize`。 |
| **工具契约层** | `Read_From_File.mvtool`（`4` `public` + `2` `local`） | 管理 `File_Handle`、`Connect`、`Reading_Mode` 与 `Read_Accesses_Per_Cycle` 状态流。 |
| **底层视觉库** | `halconcpp.dll`（`ev_e6de4b7c...`） | 提供标准文本流 I/O 算子 `OpenFile` / `Fread*` / `CloseFile`。 |

```mermaid
flowchart LR
    H["merlic_creator.exe (搜索露出旧版)"] --> E["hdevenginecpp.dll (ev_3fc52438...)"]
    E --> T["Read_From_File.mvtool (6p / 含 _Finalize)"]
    T --> L1["[local] _OpenFile / _ReadItem"]
    L1 --> K["halconcpp.dll (OpenFile / FreadChar / FreadString / FreadLine / CloseFile)"]
    K --> FS["Me_log.txt 文本文件流"]
```

---

## 2. 功能定位、实景界面与核心算法原理

**一句话定位**：按字符（`character`）、单词（`word`）或行（`line`）逐项流式读取文本文件内容，并支持跨工具传递 `File_Handle_Used` 复用同一文件句柄。

### 2.1 实机默认面板（`0/37` 只读会话搜索露出）

![Read_From_File 默认面板](./images/a8b_rff_default.png)

实机观测（`a8b_rff_default.png`，`239` UIA 节点，**`0.38 ms`**，`工具状态=[0; 确定]`）：
- 左侧工具库展开 `旧版 -> 文件访问权限 -> 从文件读取`；
- 默认 `文件名称=Me_log.txt`、`连接=0`、`读取模式=单词`、`按周期读取访问=1`，底部 **`已到文件末尾=1`**、`文本=`（空）、`当前文件名称=`（空）；
- 右侧 `QuickInfo` 显式展示旧版警告框并建议改用 `save-results` 通讯插件。

### 2.2 句柄状态机与三种读取粒度原理图

```mermaid
flowchart LR
    C0["Connect=0 (未打开, File_Handle=-1)"] --> OP{"Connect=1 且无复用句柄"}
    OP -- "是" --> F["[local] _OpenFile 打开 Me_log.txt"]
    OP -- "复用 File_Handle" --> RD["按 Read_Accesses_Per_Cycle 循环 _ReadItem"]
    F --> RD
    RD --> M1["character -> FreadChar"]
    RD --> M2["word -> FreadString"]
    RD --> M3["line -> FreadLine"]
    M1 --> EOF["输出 Text[mv] + End_Of_File_Reached + File_Handle_Used"]
    M2 --> EOF
    M3 --> EOF
```

### 2.3 核心执行流程图

```mermaid
flowchart TD
    S["检查 Connect 与传入 File_Handle"] --> OPEN{"已连接或持有有效句柄 ?"}
    OPEN -- "否" --> NOP["保持断开, 输出空 Text"]
    OPEN -- "是" --> LOOP["循环 i = 1 .. Read_Accesses_Per_Cycle"]
    LOOP --> ITEM["调用 _ReadItem(Reading_Mode, Handle)"]
    ITEM --> ECHK{"是否 EOF ?"}
    ECHK -- "否" --> APP["追加至 Text[mv]"] --> LOOP
    ECHK -- "是" --> FIN["置 End_Of_File_Reached=1 并结束"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `6` 个过程签名（`4` `public` + `2` `local`）

| # | 过程名 | `access` | 签名 |
| :-: | :--- | :---: | :--- |
| 1 | `Read_From_File` | `public` | `ic:(ToolHandle,File_Handle,File_Name,Connect,Reading_Mode,Read_Accesses_Per_Cycle)` → `oc:(File_Handle_Used,Text,End_Of_File_Reached,Current_File_Name)` |
| 2 | `Read_From_File_Finalize` | `public` | `ic:(ToolHandle)` → `∅` |
| 3 | `Read_From_File_Info` | `public` | `∅` → `oc:(Version,Configuration,Training)` |
| 4 | `Read_From_File_OpenFile` | **`local`** | `ic:(ToolHandle,File_Name)` → `oc:(Message,IsOkay)` |
| 5 | `Read_From_File_ReadItem` | **`local`** | `ic:(ToolHandle,Reading_Mode,Handle)` → `oc:(Text,IsEOF,IsOkay)` |
| 6 | `Read_From_File_UpdateParams` | `public` | `ic:(ToolHandle,UpdatedParameterName,File_Handle,Connect,File_Name)` → `oc:(File_Handle_Out,Connect_Out,File_Name_Out)` |

### 3.2 主过程全端口矩阵（`10` 个参数）

| 方向 | 参数名 | `.qm` 中文名 | `type` / `sem_type` | 默认值 / 范围 / 枚举 | `mv` |
| :---: | :--- | :--- | :--- | :--- | :---: |
| `ic` | `ToolHandle` | `ToolHandle` | `[integer]` / `tool_handle` | — | — |
| `ic` | `File_Handle` | `文件句柄` | `[integer]` / `file_read` | `'-1'` | — |
| `ic` | `File_Name` | `文件名称` | `[string]` / `filename.read` | `'Me_log.txt'` | `false` |
| `ic` | `Connect` | `连接` | `[integer]` / `condition` | `'0'` | — |
| `ic` | `Reading_Mode` | `读取模式` | `[string]` / `string` | `'word'`（`character` \| `word` \| `line`） | `false` |
| `ic` | `Read_Accesses_Per_Cycle` | `按周期读取访问` | `[integer]` / `integer` | `'1'`，`[1, 1000]` | `false` |
| `oc` | `File_Handle_Used` | `使用的文件句柄` | `[integer]` / `file_read` | — | — |
| `oc` | `Text` | `文本` | `[string]` / `string` | — | **`true`** |
| `oc` | `End_Of_File_Reached` | `已到文件末尾` | `[integer]` / `condition` | — | `false` |
| `oc` | `Current_File_Name` | `当前文件名称` | `[string]` / `filename` | — | `false` |

### 3.3 全生命周期时序图

```mermaid
sequenceDiagram
    autonumber
    participant Host as merlic_creator.exe
    participant Tool as Read_From_File.mvtool
    participant HAL as halconcpp.dll

    Host->>Tool: _Info()
    opt 修改句柄/连接/路径
        Host->>Tool: _UpdateParams(..., File_Handle, Connect, File_Name)
    end
    Host->>Tool: Read_From_File(..., Connect=1)
    Tool->>Tool: [local] _OpenFile(File_Name)
    Tool->>HAL: OpenFile("input")
    loop 1..Read_Accesses_Per_Cycle
        Tool->>Tool: [local] _ReadItem(Reading_Mode, Handle)
        Tool->>HAL: FreadChar / FreadString / FreadLine
    end
    Tool-->>Host: Text[mv], End_Of_File_Reached, File_Handle_Used
    Host->>Tool: _Finalize(ToolHandle)
    Tool->>HAL: CloseFile
```

---

## 4. 旧版隐藏机制与现代替代方案

- 工具库默认隐藏旧版分类，需在搜索框输入 `从文件读取` 或 `旧版` 才能露出；
- 官方手册与 `QI_ZH` 均推荐迁移至 `save-results` 通讯插件（或通过自定义 HALCON 工具 / 外部服务实现结构化配方读取）。

---

## 5. 内存态测试案例（`0/37` 官方示例未命中）

- 在只读会话保持默认 `Connect=0` 插入 `Read_From_File`，实测 **`0.38 ms`**、`Tool_State=[0; 确定]`、`已到文件末尾=1`、`文本` 与 `当前文件名称` 为空。

---

## 6. 底层算子映射与官方手册 / `.qm` 一致性核对

- **候选 HALCON C++ 符号（`halconcpp.dll` `ev_e6de4b7c...` 已命中）**：`OpenFile`、`CloseFile`、`FreadChar`、`FreadString`、`FreadLine`。
- **手册与 `.qm` 偏差**：`.qm` 将 `Reading_Mode` 枚举 **`line` 错译为 `线`**（应为“行”）；`26.10.0` `release_notes.html` `0` 命中。

---

## 7. 排错指南（`Tool_State`）与工程建议

- 务必保持单线程/触发串行访问同一 `File_Handle_Used`；新工程请勿依赖旧版文本流工具。

---

## 8. 阶段 A8b 审核校验汇总 `[观测事实]`

| 维度 | 结论 |
| :--- | :--- |
| D1 契约 / D2 符号 | `6/6` 过程（`2` `local` + `_Finalize`）、`10` 主端口；`5/5` 候选 C++ 符号命中 `halconcpp.dll` |
| D3 手册 / D4 `.qm` | 记录 `line => 线` 错译与旧版弃用声明；`26.10.0` RN `0` 命中 |
| D5–D7 图表与卫生 | `./images/a8b_rff_default.png` 正文独立铺图；`4` 类 Mermaid 图齐全（`0` HTML 标签、`0` 表格内嵌图） |
