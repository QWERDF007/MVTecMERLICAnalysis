# `Write_To_Serial_Interface`（写入串口）逆向分析、底层原理与技术说明

> **类别**：旧版 / 通讯（Legacy，工具库默认隐藏，搜索“串口”露出）｜**源文件**：`Write_To_Serial_Interface.mvtool`（`22,249` B，SHA-256 `c207b7fb34bd00b0a6e56ae233270724236e5f1f948133d64ec97e52db7b043f`，`halcon_version="26.05.0.1"`，`5` 过程 / `5` `<xb>`）  
> **官方弃用说明**：已设为旧版，未来版本不再维护或更新。  
> **示例命中**：`0 / 37`｜**无硬件边界**：本机无物理/虚拟串口外设，仅实拍 `Connect=0` 默认未连接面板。｜**同族总览**：[旧版IO与串口工具专题解析.md](../旧版IO与串口工具专题解析.md)

---

## 0. 实证边界声明

| 证据类别 | 实证范围 |
| :--- | :--- |
| **`[观测事实]`** | `Write_To_Serial_Interface.mvtool` 全部 `5` 个公开过程与 `<docu>`（含 `Data def='65'` 与 `Number_Of_Stop_Bits` 无 `max`）；`tools_zh_CN.qm` 全量 `30` 词条；双语手册（实锤错字 **`面积入数据的设备名称`**）与 `quick_info`（明确句柄复用时参数仅采用首个工具）；`halconcpp.dll`（`ev_e6de4b7c...`）导出核验；`26.10.0` `release_notes.html` `0` 点名；Creator 只读实机面板 `a8b_wts_default.png`（`0.32 ms`、`[0; 确定]`）。 |
| **`[机制级推断]`** | `<xb>` 过程体内部通过 `OpenSerial`、`SetSerialParam`、`TupleOrd`（或字节打包）/ `WriteSerial` 向串行口发送字节或 ASCII 字符串（默认 `65` 即 `'A'`），并在销毁时经 `_Finalize` 调用 `CloseSerial`。 |
| **`[未知项]`** | 全部 `5` 段过程体均为 `<xb>` 加密；无串口硬件，未实测 `Connect=1` 真实发送延迟、异常报错码及与 `Read_From_Serial_Interface` 共享句柄时的参数覆盖细节。 |

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 搜索展开 `旧版 -> 通讯` 节点；仅 `F5`/`F6` 触发发送；销毁时调用 `_Finalize`。 |
| **工具契约层** | `Write_To_Serial_Interface.mvtool`（`5` 过程） | 通过 `_UpdateParams` 对 `8` 项连接与串口配置参数进行 `*_Out` 回写。 |
| **底层视觉库** | `halconcpp.dll`（`ev_e6de4b7c...`） | 提供 HALCON 原生串口打开、配置、写入与关闭算子。 |

```mermaid
flowchart LR
    H["merlic_creator.exe (搜索 串口 露出旧版)"] --> E["hdevenginecpp.dll (ev_3fc52438...)"]
    E --> T["Write_To_Serial_Interface.mvtool (5p / 含 _Finalize)"]
    T --> K["halconcpp.dll (OpenSerial / SetSerialParam / WriteSerial / CloseSerial)"]
    K --> COM["COM1..COM7 串行设备 (本机无硬件)"]
```

---

## 2. 功能定位、实景界面与核心算法原理

**一句话定位**：将整数数组（`0..255` 单字节）或字符串（`Data:any[mv]`，默认 `65` 即 ASCII `'A'`）经 RS-232 / 虚拟串口写出，支持通过 `Serial_Handle_Used` 与读串口节点共享连接句柄。

### 2.1 实机默认面板（`0/37` 只读会话，无硬件 `Connect=0`）

![Write_To_Serial_Interface 默认面板](./images/a8b_wts_default.png)

实机观测（`a8b_wts_default.png`，`218` UIA 节点，**`0.32 ms`**，`工具状态=[0; 确定]`）：
- 左侧工具库展开 `旧版 -> 通讯 -> 写入串口`；
- 顶部默认 `端口名称=COM3`、`连接=0`、`数据=65`、`波特率=9600`、`数据位数=0`、`停止位数=0`；
- 右侧 `QuickInfo` 明确警示：“‘串口句柄’从之前的工具连接时，参数将仅采用自第一个工具”。

### 2.2 数据打包与句柄复用原理图

```mermaid
flowchart LR
    D["Data[mv] (integer 0..255 | string, 默认 65)"] --> ENC["类型归一化 (整数直发 / 字符串转字节序)"]
    SH["传入 Serial_Handle (可选)"] --> CHK{"复用已有句柄 ?"}
    CHK -- "是" --> USE["沿用首节点波特率/校验/流控"]
    CHK -- "否" --> OP["OpenSerial + SetSerialParam"]
    USE --> WR["WriteSerial 写出至 COM 端口"]
    OP --> WR
    ENC --> WR
    WR --> OUT["Serial_Handle_Used"]
```

### 2.3 核心执行流程图

```mermaid
flowchart TD
    S["检查 Connect 与 Serial_Handle"] --> C{"Connect == 1 或句柄有效 ?"}
    C -- "否" --> NOP["保持断开, 返回空句柄与 [0; 确定]"]
    C -- "是" --> SEND["归一化 Data[mv] 并调用 WriteSerial"]
    SEND --> OUT["输出 Serial_Handle_Used, Tool_State"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `5` 个公开过程签名

| # | 过程名 | `access` | 签名 |
| :-: | :--- | :---: | :--- |
| 1 | `Write_To_Serial_Interface` | `public` | `ic:(ToolHandle,Serial_Handle,Port_Name,Connect,Data,Baud_Rate,Number_Of_Data_Bits,Flow_Control,Parity,Number_Of_Stop_Bits)` → `oc:(Serial_Handle_Used)` |
| 2 | `Write_To_Serial_Interface_Finalize` | `public` | `ic:(ToolHandle)` → `∅` |
| 3 | `Write_To_Serial_Interface_Info` | `public` | `∅` → `oc:(Version,Configuration,Training)` |
| 4 | `Write_To_Serial_Interface_Init` | `public` | `ic:(ToolHandle)` → `∅` |
| 5 | `Write_To_Serial_Interface_UpdateParams` | `public` | `ic:(ToolHandle,UpdatedParameterName,8 项配置)` → `oc:(8 项 *_Out)` |

### 3.2 主过程全端口矩阵（`11` 个参数）

| 方向 | 参数名 | `.qm` 中文名 | `type` / `sem_type` | 默认值 / 范围 / 枚举 | `mv` |
| :---: | :--- | :--- | :--- | :--- | :---: |
| `ic` | `ToolHandle` | `ToolHandle` | `[integer]` / `tool_handle` | — | — |
| `ic` | `Serial_Handle` | `串口句柄` | `[integer]` / `serial` | 复用上游句柄 | `false` |
| `ic` | `Port_Name` | `端口名称` | `[string]` / `string` | `'COM3'`（`COM1..COM7`） | `false` |
| `ic` | `Connect` | `连接` | `[integer]` / `condition` | `'0'` | `false` |
| `ic` | `Data` | `数据` | `[integer\|string]` / `any` | `'65'`，`[0, 255]` | **`true`** |
| `ic` | `Baud_Rate` | `波特率` | `[integer]` / `integer` | `'9600'`（`23` 档） | `false` |
| `ic` | `Number_Of_Data_Bits` | `数据位数` | `[integer]` / `integer` | `'0'`（`0,5,6,7,8`） | `false` |
| `ic` | `Flow_Control` | `流控制` | `[string]` / `string` | `'unchanged'`（`9` 项） | `false` |
| `ic` | `Parity` | `奇偶校验` | `[string]` / `string` | `'unchanged'`（`none\|odd\|even\|unchanged`） | `false` |
| `ic` | `Number_Of_Stop_Bits` | `停止位数` | `[integer]` / `integer` | `'0'`（`0,1,2`，**无 `max`**） | `false` |
| `oc` | `Serial_Handle_Used` | `使用的串口句柄` | `[integer]` / `serial` | 输出给下游串口节点 | `false` |

<details>
<summary>展开 <code>Baud_Rate</code>（<code>23</code>）、<code>Flow_Control</code>（<code>9</code>）与 <code>Port_Name</code>（<code>7</code>）全量枚举值（对齐 <code>.mvtool &lt;docu&gt;</code>）</summary>

- **`Baud_Rate`（`23`）**：`0` | `50` | `75` | `110` | `134` | `150` | `200` | `300` | `600` | `1200` | `1800` | `2400` | `4800` | `9600` | `19200` | `38400` | `57600` | `76800` | `115200` | `153600` | `230400` | `307200` | `460800`
- **`Flow_Control`（`9`）**：`none` | `cts_rts` | `dtr_dsr` | `xon_xoff` | `dtr_dsr xon_xoff` | `cts_rts xon_xoff` | `cts_rts dtr_dsr` | `cts_rts dtr_dsr xon_xoff` | `unchanged`
- **`Port_Name`（`7`）**：`COM1` | `COM2` | `COM3` | `COM4` | `COM5` | `COM6` | `COM7`

</details>

### 3.3 全生命周期时序图

```mermaid
sequenceDiagram
    autonumber
    participant Host as merlic_creator.exe
    participant Tool as Write_To_Serial_Interface.mvtool
    participant HAL as halconcpp.dll

    Host->>Tool: _Info()
    Host->>Tool: _Init(ToolHandle)
    opt 修改任一串口参数
        Host->>Tool: _UpdateParams(..., 8 项参数)
        Tool-->>Host: 8 项 *_Out
    end
    Host->>Tool: Write_To_Serial_Interface(..., Connect=1, Data)
    Tool->>HAL: OpenSerial + SetSerialParam + WriteSerial
    HAL-->>Tool: 写入状态
    Tool-->>Host: Serial_Handle_Used, Tool_State
    Host->>Tool: _Finalize(ToolHandle)
    Tool->>HAL: CloseSerial
```

---

## 4. 句柄传递与配置优先级

- 若需同时收发同一 COM 口，必须在第一个节点配置完整波特率/数据位/校验位/流控，并将第一个节点的 `Serial_Handle_Used` 连至第二个节点的 `Serial_Handle`；第二个节点自身修改的串口参数将被忽略。

---

## 5. 内存态测试案例（`0/37` 无硬件默认态）

- 在只读会话中通过搜索 `写入串口` 露出旧版节点，默认 `Connect=0`、`Data=65`，耗时 `0.32 ms`、`Tool_State=[0; 确定]`；未连接物理 COM 口。

---

## 6. 底层算子映射与官方手册 / `.qm` 一致性核对

- **候选 HALCON C++ 符号（`halconcpp.dll` `ev_e6de4b7c...` 已命中）**：`OpenSerial`、`CloseSerial`、`WriteSerial`、`SetSerialParam`、`GetSerialParam`、`TupleOrd`。
- **手册错字 `[观测事实]`**：`zh-cn` `write_to_serial_interface.html` 误写 **`面积入数据的设备名称`**（应为“要写入”）；`Number_Of_Stop_Bits` 与读工具不对称（无 `max`）；`30` `.qm` 词条语义一致；`26.10.0` `release_notes.html` `0` 命中。

---

## 7. 排错指南（`Tool_State`）与工程建议

- 仅用于维护既有旧版串口工程；新项目建议采用 MERLIC RTE 现代工业通讯协议插件以获得异步解耦与完善的重连告警能力。

---

## 8. 阶段 A8b 审核校验汇总 `[观测事实]`

| 维度 | 结论 |
| :--- | :--- |
| D1 契约 / D2 符号 | `5/5` 过程（含 `_Finalize`）、`11` 主端口；`6/6` 候选 C++ 符号命中 `halconcpp.dll` |
| D3 手册 / D4 `.qm` | 实锤 `面积入` 错字与 `Stop_Bits` 不对称；`30` 词条无错译 |
| D5–D7 图表与卫生 | `./images/a8b_wts_default.png` 正文独立铺图（无硬件诚实声明）；`4` 类 Mermaid 图齐全（`0` HTML 标签、`0` 表格内嵌图） |
