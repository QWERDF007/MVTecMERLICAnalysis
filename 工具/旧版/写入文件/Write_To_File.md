# `Write_To_File`（写入文件）逆向分析、底层原理与技术说明

> **类别**：旧版（Legacy，工具库默认隐藏，仅搜索关键词露出）｜**源文件**：`Write_To_File.mvtool`（`18,208` B，SHA-256 `249d55c00d766c2e2f7d098948b00bec05ded148c83366b3ee6be277ce4dc748`，`halcon_version="26.05.0.1"`，`5` 过程 / `5` `<xb>`，`1` `local` 过程）  
> **官方弃用与替代建议**：已设为旧版，未来版本不再维护；官方推荐改用 **`save-results`** 通讯插件（见 [图像源配置与26.10通信架构深度解析.md](../../../通用/图像源配置与26.10通信架构深度解析.md)）。  
> **`26.10.0` 发布说明命中**：`release_notes.html` 明确记录已修复旧版 `Write to File` 手册 `Application Example` 误列 MVApp 示例的问题（实核 `EN_MVAPPS=0 / ZH_MVAPPS=0`）。  
> **示例命中**：`0 / 37`｜**同族总览**：[旧版IO与串口工具专题解析.md](../旧版IO与串口工具专题解析.md)

---

## 0. 实证边界声明

| 证据类别 | 实证范围 |
| :--- | :--- |
| **`[观测事实]`** | `Write_To_File.mvtool` 全部 `5` 个过程（`4` `public` + `1` `local`）与 `<docu>`（**实锤 `ToolHandle` 默认值 Bug `'Me_log.txt'`**）；`tools_zh_CN.qm` 全量 `21` 词条；双语 `write_to_file.html` 与 `quick_info`；`26.10.0` `release_notes.html` 修复记录；`halconcpp.dll`（`ev_e6de4b7c...`）导出核验；Creator 只读实机面板 `a8b_wtf_default.png`（`0.45 ms`、`[0; 确定]`）。 |
| **`[机制级推断]`** | `<xb>` 过程体内部在 `Connect=1` 时通过 `local` 过程 `_OpenFile`（按 `Mode` 选择 `append` 或 `overwrite` 调用 `OpenFile`），在 `Create_Directories=1` 时调用 `MakeDir`，随后将 `Text[mv]` 按 `Separator` 拼装经 `FwriteString` / `FnewLine` 写出，并在销毁时经 `_Finalize` 调用 `CloseFile`。 |
| **`[未知项]`** | 全部 `5` 段过程体均为 `<xb>` 加密；出于对 `D:\wt\MVTec\MERLIC-26.10` 的严格只读原则，本轮保持 `Connect=0` 未触发磁盘写入实测；`ToolHandle='Me_log.txt'` 默认值错误是否会被运行时忽略或仅影响 `<docu>` 工具提示未动态验证。 |

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 搜索展开旧版节点；按相对 `.mvapp` 目录解析 `Current_File_Name`；退出/删除节点时调用 `_Finalize`。 |
| **工具契约层** | `Write_To_File.mvtool`（`4` `public` + `1` `local`） | 维护 `File_Handle`、`Connect`、`Mode[mv]`、`Separator`、`Add_New_Line` 与 `Create_Directories`。 |
| **底层视觉库** | `halconcpp.dll`（`ev_e6de4b7c...`） | 提供 `MakeDir`、`OpenFile`、`FwriteString`、`FnewLine`、`CloseFile`。 |

```mermaid
flowchart LR
    H["merlic_creator.exe (搜索露出旧版)"] --> E["hdevenginecpp.dll (ev_3fc52438...)"]
    E --> T["Write_To_File.mvtool (5p / 含 _Finalize)"]
    T --> L1["[local] _OpenFile"]
    L1 --> K["halconcpp.dll (MakeDir / OpenFile / FwriteString / FnewLine / CloseFile)"]
    K --> FS["Me_log.txt 文本输出"]
```

---

## 2. 功能定位、实景界面与核心算法原理

**一句话定位**：将任意整数、实数或字符串数组（`Text:any[mv]`）按指定分隔符与换行开关追加或覆盖写入文本文件，支持句柄跨节点复用（仅在 `F5`/`F6` 正式运行期写出）。

### 2.1 实机默认面板（`0/37` 只读会话搜索露出）

![Write_To_File 默认面板](./images/a8b_wtf_default.png)

实机观测（`a8b_wtf_default.png`，`245` UIA 节点，**`0.45 ms`**，`工具状态=[0; 确定]`）：
- 左侧工具库展开 `旧版 -> 文件访问权限 -> 写入文件`；
- 顶部默认 `文件名称=Me_log.txt`、`连接=0`、`文本=`（空）、`创建目录=0`；
- **关键实证**：即便 `连接=0` 且未点击运行，底部 **`当前文件名称` 已即时解析至当前 `.mvapp` 示例所在目录**（`D:/wt/MVTec/MERLIC-26.10/...`），印证默认相对路径基准为工程文件目录而非进程工作目录；经核验 `examples\mvapps\`、`bin\x64-win64\` 与安装根目录均**零新增 `Me_*` 文件**。

### 2.2 文本格式化与句柄写入原理图

```mermaid
flowchart LR
    TXT["Text[mv] (integer / real / string)"] --> JOIN["按 Separator 拼接 (space/comma/semicolon/dot/colon/tabulator/none)"]
    JOIN --> NL{"Add_New_Line == 1 ?"}
    NL -- "是" --> FNL["追加换行 FnewLine"]
    NL -- "否" --> FWR["直接 FwriteString"]
    FNL --> FWR
    MODE["Mode[mv] (overwrite / append)"] --> OP["[local] _OpenFile"]
    OP --> FWR
    FWR --> OUT["File_Handle_Used + Current_File_Name"]
```

### 2.3 核心执行流程图

```mermaid
flowchart TD
    S["检查 Connect 与传入 File_Handle"] --> C{"已连接或持有有效句柄 ?"}
    C -- "否" --> NOP["仅解析 Current_File_Name, 不落盘"]
    C -- "是" --> CD{"Create_Directories == 1 ?"}
    CD -- "是" --> MK["MakeDir 创建父目录"]
    CD -- "否" --> OP["调用 _OpenFile(Mode, File_Name)"]
    MK --> OP
    OP --> WR["按 Separator 格式化 Text[mv] 并写入"]
    WR --> OUT["输出 File_Handle_Used, Current_File_Name"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `5` 个过程签名（`4` `public` + `1` `local`）

| # | 过程名 | `access` | 签名 |
| :-: | :--- | :---: | :--- |
| 1 | `Write_To_File` | `public` | `ic:(ToolHandle,File_Handle,File_Name,Connect,Mode,Text,Separator,Add_New_Line,Create_Directories)` → `oc:(File_Handle_Used,Current_File_Name)` |
| 2 | `Write_To_File_Finalize` | `public` | `ic:(ToolHandle)` → `∅` |
| 3 | `Write_To_File_Info` | `public` | `∅` → `oc:(Version,Configuration,Training)` |
| 4 | `Write_To_File_OpenFile` | **`local`** | `ic:(ToolHandle,Mode,File_Name)` → `oc:(Message,IsOkay)` |
| 5 | `Write_To_File_UpdateParams` | `public` | `ic:(ToolHandle,UpdatedParameterName,File_Handle,Connect,File_Name,Mode)` → `oc:(File_Handle_Out,Connect_Out,File_Name_Out,Mode_Out)` |

### 3.2 主过程全端口矩阵（`11` 个参数）

| 方向 | 参数名 | `.qm` 中文名 | `type` / `sem_type` | 默认值 / 枚举 | `mv` |
| :---: | :--- | :--- | :--- | :--- | :---: |
| `ic` | `ToolHandle` | `ToolHandle` | `[integer]` / `tool_handle` | **`'Me_log.txt'`（全 4 过程 Bug！）** | — |
| `ic` | `File_Handle` | `文件句柄` | `[integer]` / `file_write` | `'-1'` | — |
| `ic` | `File_Name` | `文件名称` | `[string]` / `filename.write` | `'Me_log.txt'` | `false` |
| `ic` | `Connect` | `连接` | `[integer]` / `condition` | `'0'` | `false` |
| `ic` | `Mode` | `模式` | `[string]` / `string` | `'overwrite'`（`append` \| `overwrite`） | **`true`** |
| `ic` | `Text` | `文本` | `[integer\|real\|string]` / `any` | 可选，支持混合类型 | **`true`** |
| `ic` | `Separator` | `分隔符` | `[string]` / `string` | `'space'`（`space` \| `comma` \| `semicolon` \| `dot` \| `colon` \| `tabulator` \| `none`） | `false` |
| `ic` | `Add_New_Line` | `添加新行` | `[integer]` / `condition` | `'1'` | `false` |
| `ic` | `Create_Directories` | `创建目录` | `[integer]` / `condition` | `'0'` | `false` |
| `oc` | `File_Handle_Used` | `使用的文件句柄` | `[integer]` / `file_write` | — | — |
| `oc` | `Current_File_Name` | `当前文件名称` | `[string]` / `filename` | 解析后的完整路径 | `false` |

### 3.3 全生命周期时序图

```mermaid
sequenceDiagram
    autonumber
    participant Host as merlic_creator.exe
    participant Tool as Write_To_File.mvtool
    participant HAL as halconcpp.dll

    Host->>Tool: _Info()
    opt 修改句柄/连接/路径/模式
        Host->>Tool: _UpdateParams(..., File_Handle, Connect, File_Name, Mode)
    end
    Host->>Tool: Write_To_File(..., Connect=1, Text)
    Tool->>Tool: [local] _OpenFile(Mode, File_Name)
    Tool->>HAL: MakeDir(可选) + OpenFile + FwriteString + FnewLine
    HAL-->>Tool: 写入状态
    Tool-->>Host: File_Handle_Used, Current_File_Name
    Host->>Tool: _Finalize(ToolHandle)
    Tool->>HAL: CloseFile
```

---

## 4. `ToolHandle` 默认值 Bug 与 `26.10.0` 修复核验

- **实锤 `<docu>` Bug**：`Write_To_File`、`_Finalize`、`_OpenFile`、`_UpdateParams` 共 `4` 个过程均误将 `integer` 类型的 `ToolHandle` 默认值填写为 `'Me_log.txt'`（疑似拷贝 `File_Name` 节点未清理）；
- **`26.10.0` 发布说明核验**：修复原手册 `Application Example` 误列 `.mvapp` 示例的问题，现双语手册与实测均为 `0/37`。

---

## 5. 内存态测试案例（`0/37` 官方示例未命中）

- 在 `adapt_brightness_for_measuring.mvapp` 只读会话中以 `Connect=0` 插入 `Write_To_File`，确认 `0.45 ms`、`[0; 确定]` 且 `当前文件名称` 按 `.mvapp` 目录解析（未触发任何写入）。

---

## 6. 底层算子映射与官方手册 / `.qm` 一致性核对

- **候选 HALCON C++ 符号（`halconcpp.dll` `ev_e6de4b7c...` 已命中）**：`MakeDir`、`OpenFile`、`CloseFile`、`FwriteString`、`FnewLine`。
- **手册与 `.qm` 核对**：`21` `.qm` 词条语义准确；`append => 附加`（常用译法为“追加”）。

---

## 7. 排错指南（`Tool_State`）与迁移建议

- 新项目请优先使用 **`save-results`** 通讯插件实现结果落盘（支持结构化 JSON/CSV、异步队列与目录轮转），避免在视觉线程内阻塞写盘或泄漏 `File_Handle`。

---

## 8. 阶段 A8b 审核校验汇总 `[观测事实]`

| 维度 | 结论 |
| :--- | :--- |
| D1 契约 / D2 符号 | `5/5` 过程（`1` `local` + `_Finalize`）、`11` 主端口；`5/5` 候选 C++ 符号命中 `halconcpp.dll` |
| D3 手册 / D4 `.qm` | 核验 `26.10.0` RN 修复记录、实锤 `ToolHandle='Me_log.txt'` Bug；`21` 词条已对账 |
| D5–D7 图表与卫生 | `./images/a8b_wtf_default.png` 正文独立铺图（零落盘核验）；`4` 类 Mermaid 图齐全（`0` HTML 标签、`0` 表格内嵌图） |
