# `Read_From_Serial_Interface`（从串口读取）逆向分析、底层原理与技术说明

> **类别**：旧版 / 通讯（Legacy，工具库默认隐藏，搜索“串口”露出）｜**源文件**：`Read_From_Serial_Interface.mvtool`（`25,471` B，SHA-256 `c6bbc39de25fe61592fc97e4d8dba52285706564d35f8224c2c46306e8c4df06`，`halcon_version="26.05.0.1"`，`5` 过程 / `5` `<xb>`）  
> **官方弃用说明**：已设为旧版，未来版本不再维护或更新。  
> **示例命中**：`0 / 37`｜**无硬件边界**：本机无物理/虚拟串口外设，仅实拍 `Connect=0` 默认未连接面板。｜**同族总览**：[旧版IO与串口工具专题解析.md](../旧版IO与串口工具专题解析.md)

---

## 0. 实证边界声明

| 证据类别 | 实证范围 |
| :--- | :--- |
| **`[观测事实]`** | `Read_From_Serial_Interface.mvtool` 全部 `5` 个公开过程与 `<docu>`（含 `23` 档波特率、`9` 档流控、`Number_Of_Stop_Bits max=2`）；`tools_zh_CN.qm` 全量 `34` 词条；双语手册与 `quick_info`（明确空字节 `0x00` 不转入 `Data_As_String`，值为 `0` 表示自动定义）；`halconcpp.dll`（`ev_e6de4b7c...`）导出核验；`26.10.0` `release_notes.html` `0` 点名；Creator 只读实机面板 `a8b_rfs_default.png`（`0.26 ms`、`[0; 确定]`）。 |
| **`[机制级推断]`** | `<xb>` 过程体内部通过 `OpenSerial`、`SetSerialParam`（或 `GetSerialParam`）、循环 `ReadSerial`（受 `Read_Accesses_Per_Cycle` 与双超时控制）与 `TupleChr` 转换非零字节到 `Data_As_String`，并在节点销毁时经 `_Finalize` 调用 `CloseSerial`。 |
| **`[未知项]`** | 全部 `5` 段过程体均为 `<xb>` 加密；无串口硬件，未实测 `Connect=1` 真实建链、超时报错码与与 `Write_To_Serial_Interface` 共享句柄并发读写的行为。 |

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 搜索展开 `旧版 -> 通讯` 节点；在仅 `F5`/`F6` 时触发读串口；退出时调用 `_Finalize`。 |
| **工具契约层** | `Read_From_Serial_Interface.mvtool`（`5` 过程） | 通过 `_UpdateParams` 对全部 `10` 项串口配置参数进行 `*_Out` 全参回写。 |
| **底层视觉库** | `halconcpp.dll`（`ev_e6de4b7c...`） | 提供 HALCON 原生串行口通信算子簇。 |

```mermaid
flowchart LR
    H["merlic_creator.exe (搜索 串口 露出旧版)"] --> E["hdevenginecpp.dll (ev_3fc52438...)"]
    E --> T["Read_From_Serial_Interface.mvtool (5p / 含 _Finalize)"]
    T --> K["halconcpp.dll (OpenSerial / SetSerialParam / ReadSerial / CloseSerial)"]
    K --> COM["COM1..COM7 串行设备 (本机无硬件)"]
```

---

## 2. 功能定位、实景界面与核心算法原理

**一句话定位**：从 RS-232 / 虚拟串口按字节数组（`Data:integer[mv]`）与过滤空字节后的字符串（`Data_As_String`）周期性读取数据，并输出 `Serial_Handle_Used` 供后续串口工具复用。

### 2.1 实机默认面板（`0/37` 只读会话，无硬件 `Connect=0`）

![Read_From_Serial_Interface 默认面板](./images/a8b_rfs_default.png)

实机观测（`a8b_rfs_default.png`，`232` UIA 节点，**`0.26 ms`**，`工具状态=[0; 确定]`）：
- 左侧工具库展开 `旧版 -> 通讯 -> 从串口读取`；
- 顶部默认 `端口名称=COM3`、`连接=0`、`按周期读取访问=1`、`波特率=9600`、`数据位数=0`、`停止位数=0`、`周期超时=0.1`、`读取访问超时=0.1`；
- 右侧 `QuickInfo` 明确提示：“默认情况下设为 `0` 的值（如波特率、数据位数）实际上不是 `0`，而是会自动定义”。

### 2.2 句柄复用与字节解码原理图

```mermaid
flowchart LR
    SH["传入 Serial_Handle (可选)"] --> CHK{"已有有效句柄 ?"}
    CHK -- "是" --> REUSE["沿用首节点串口参数 (忽略本节点波特率等)"]
    CHK -- "否" --> OP["OpenSerial(Port_Name) + SetSerialParam"]
    REUSE --> RD["循环 ReadSerial (受双超时控制)"]
    OP --> RD
    RD --> B["输出 Data:integer[mv] (原始字节 0..255)"]
    B --> STR["过滤 0x00 空字节 -> TupleChr -> Data_As_String"]
```

### 2.3 核心执行流程图

```mermaid
flowchart TD
    S["检查 Connect 与 Serial_Handle"] --> C{"Connect == 1 或句柄有效 ?"}
    C -- "否" --> NOP["保持断开, 返回空 Data 与 [0; 确定]"]
    C -- "是" --> LOOP["按 Read_Accesses_Per_Cycle 读取 (单次超时 / 周期总超时)"]
    LOOP --> DEC["保留原始字节至 Data[mv], 跳过 0x00 拼装 Data_As_String"]
    DEC --> OUT["输出 Data, Data_As_String, Serial_Handle_Used"]
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `5` 个公开过程签名

| # | 过程名 | `access` | 签名 |
| :-: | :--- | :---: | :--- |
| 1 | `Read_From_Serial_Interface` | `public` | `ic:(ToolHandle,Serial_Handle,Port_Name,Connect,Read_Accesses_Per_Cycle,Baud_Rate,Number_Of_Data_Bits,Flow_Control,Parity,Number_Of_Stop_Bits,Timeout_Per_Cycle,Timeout_Per_Read_Access)` → `oc:(Data,Data_As_String,Serial_Handle_Used)` |
| 2 | `Read_From_Serial_Interface_Finalize` | `public` | `ic:(ToolHandle)` → `∅` |
| 3 | `Read_From_Serial_Interface_Info` | `public` | `∅` → `oc:(Version,Configuration,Training)` |
| 4 | `Read_From_Serial_Interface_Init` | `public` | `ic:(ToolHandle)` → `∅` |
| 5 | `Read_From_Serial_Interface_UpdateParams` | `public` | `ic:(ToolHandle,UpdatedParameterName,10 项配置)` → `oc:(10 项 *_Out)` |

### 3.2 主过程全端口矩阵（`15` 个参数）

| 方向 | 参数名 | `.qm` 中文名 | `type` / `sem_type` | 默认值 / 范围 / 枚举 | `mv` |
| :---: | :--- | :--- | :--- | :--- | :---: |
| `ic` | `ToolHandle` | `ToolHandle` | `[integer]` / `tool_handle` | — | — |
| `ic` | `Serial_Handle` | `串口句柄` | `[integer]` / `serial` | 复用上游句柄 | `false` |
| `ic` | `Port_Name` | `端口名称` | `[string]` / `string` | `'COM3'`（`COM1..COM7`） | `false` |
| `ic` | `Connect` | `连接` | `[integer]` / `condition` | `'0'` | — |
| `ic` | `Read_Accesses_Per_Cycle` | `按周期读取访问` | `[integer]` / `integer` | `'1'`，`[1, 100]` | `false` |
| `ic` | `Baud_Rate` | `波特率` | `[integer]` / `integer` | `'9600'`（`23` 档：`0..460800`） | `false` |
| `ic` | `Number_Of_Data_Bits` | `数据位数` | `[integer]` / `integer` | `'0'`（`0,5,6,7,8`） | `false` |
| `ic` | `Flow_Control` | `流控制` | `[string]` / `string` | `'unchanged'`（`9` 项） | `false` |
| `ic` | `Parity` | `奇偶校验` | `[string]` / `string` | `'unchanged'`（`none\|odd\|even\|unchanged`） | `false` |
| `ic` | `Number_Of_Stop_Bits` | `停止位数` | `[integer]` / `integer` | `'0'`（`0,1,2`，**`max=2`**） | — |
| `ic` | `Timeout_Per_Cycle` | `周期超时` | `[real]` / `real` | `'0.1'`，`[0.0, 1.0]` | `false` |
| `ic` | `Timeout_Per_Read_Access` | `读取访问超时` | `[real]` / `real` | `'0.1'`，`[0.0, 1.0]` | `false` |
| `oc` | `Data` | `数据` | `[integer]` / `integer` | 原始字节数组 | **`true`** |
| `oc` | `Data_As_String` | `字符串数据` | `[string]` / `string` | 剔除 `0x00` 后字符串 | `optional` |
| `oc` | `Serial_Handle_Used` | `使用的串口句柄` | `[integer]` / `serial` | 传给配对节点 | `false` |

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
    participant Tool as Read_From_Serial_Interface.mvtool
    participant HAL as halconcpp.dll

    Host->>Tool: _Info()
    Host->>Tool: _Init(ToolHandle)
    opt 修改任一串口参数
        Host->>Tool: _UpdateParams(..., 10 项参数)
        Tool-->>Host: 10 项 *_Out
    end
    Host->>Tool: Read_From_Serial_Interface(..., Connect=1)
    Tool->>HAL: OpenSerial + SetSerialParam + ReadSerial
    HAL-->>Tool: 字节流 / 超时
    Tool-->>Host: Data[mv], Data_As_String, Serial_Handle_Used
    Host->>Tool: _Finalize(ToolHandle)
    Tool->>HAL: CloseSerial
```

---

## 4. 与 `Write_To_Serial_Interface` 不对称项对比

- 读工具多出 `Read_Accesses_Per_Cycle`、`Timeout_Per_Cycle`、`Timeout_Per_Read_Access` 与 `Data_As_String`，且 `Number_Of_Stop_Bits` 显式标 `max=2`（写工具无 `max`）。

---

## 5. 内存态测试案例（`0/37` 无硬件默认态）

- 在只读会话中通过搜索 `从串口读取` 露出旧版节点，默认 `Connect=0` 耗时 `0.26 ms`、`Tool_State=[0; 确定]`；未尝试连接物理 COM 口。

---

## 6. 底层算子映射与官方手册 / `.qm` 一致性核对

- **候选 HALCON C++ 符号（`halconcpp.dll` `ev_e6de4b7c...` 已命中）**：`OpenSerial`、`CloseSerial`、`ReadSerial`、`SetSerialParam`、`GetSerialParam`、`ClearSerial`、`TupleChr`。
- **手册与 `.qm` 核对**：`34` `.qm` 词条语义一致（`cts_rts` / `dtr_dsr` / `xon_xoff` 保持英文协议名）；`26.10.0` `release_notes.html` `0` 命中。

---

## 7. 排错指南（`Tool_State`）与工程建议

- 若需与 PLC/扫码枪稳定通讯，建议优先使用 MERLIC RTE 的现代通讯插件（如 OPC UA / TCP / PROFINET / EtherNet/IP），而非已弃用的旧版同步串口工具；处理二进制协议帧时请读取 `Data` 而非忽略 `0x00` 的 `Data_As_String`。

---

## 8. 阶段 A8b 审核校验汇总 `[观测事实]`

| 维度 | 结论 |
| :--- | :--- |
| D1 契约 / D2 符号 | `5/5` 过程（含 `_Finalize`）、`15` 主端口；`7/7` 候选 C++ 符号命中 `halconcpp.dll` |
| D3 手册 / D4 `.qm` | 记录 `0x00` 丢弃规则、`0` 自动定义与 `Stop_Bits max=2` 不对称；`34` 词条无错译 |
| D5–D7 图表与卫生 | `./images/a8b_rfs_default.png` 正文独立铺图（无硬件诚实声明）；`4` 类 Mermaid 图齐全（`0` HTML 标签、`0` 表格内嵌图） |
