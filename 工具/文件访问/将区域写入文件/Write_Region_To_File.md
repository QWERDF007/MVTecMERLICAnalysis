# `Write_Region_To_File`（将区域写入文件）逆向分析、底层原理与技术说明

> **类别**：文件访问（File_access / 实机工具库 `文件访问权限`）｜**源文件**：`Write_Region_To_File.mvtool`（`8,495` B，SHA-256 `3a62246d0995d66efecc5d301dcdc76672ba6960904e30e6bcc5a42de0318acd`，`halcon_version="26.05.0.1"`，`3` 过程 / `3` `<xb>`）  
> **目录对齐**：已从过渡目录 `工具/系统/` 独立迁至 `工具/文件访问/`（对齐官方 `Tool_reference\File_access\`）。  
> **示例命中**：`0 / 37`（无随附 `.mvapp` 示例，本批在只读 Creator 会话补拍默认未连线面板，**严禁向安装目录写入 `Me_region.hobj`**）  
> **官方资料**：`help\manual\{en-us,zh-cn}\Content\Tool_reference\File_access\write_region_to_file.html` 与 `quick_info`。  
> **配对工具**：[Read_Region_From_File.md](../从文件读取区域/Read_Region_From_File.md)｜[系统与文件访问工具专题解析.md](../../系统/系统与文件访问工具专题解析.md)

---

## 0. 实证边界声明

| 证据类别 | 实证范围 |
| :--- | :--- |
| **`[观测事实]`** | `Write_Region_To_File.mvtool` 全部 `3` 个公开过程（无 `_Init`）与 `<docu>`；`tools_zh_CN.qm` 全量 `7` 词条；双语手册与 `quick_info`（均警示“插入工具后立即写入文件”）；`halconcpp.dll`（`ev_e6de4b7c...`）导出核验；`26.10.0` `release_notes.html` `0` 点名；Creator 只读面板 `a8b_wrf_default.png`；**阶段 `R4` 隔离沙箱双格式实测**：`Create_Directories=1` 自动建目录，空区域写出 `r4_test.hobj`（`19` B，REA `ev_e9e07460...`，熵 `2.0785`）与 `r4_test.reg`（`0` B，`[0; 确定]`）；非空 `#80` 写出 `r4_ne2.hobj`（`2,293` B，`ev_cd4a5599...`）与 `r4_ne2.reg`（`2,232` B，`ev_41117e43...`）；**阶段 `EXT.AI2` 缺目录报错实证**：`Create_Directories=0` 且父目录 `missing_dir_xyz` 缺失时返回 **`Tool_State=100`**（`Could not write region file "%1".`、`Current_File_Name=""`），日志精确抛出 **`Error #5215 (21000)`**（行 `19`: `Error while opening the file`）；另于重新加载 `.mvapp`（未执行 `F6`）时记录 `INFO: The MVApp must be executed to write the file.`（详见 [运行期边界_AI2后端实测与多语言流水线深度解析.md](../../../通用/运行期边界_AI2后端实测与多语言流水线深度解析.md)）。 |
| **`[机制级推断]`** | `<xb>` 过程体内部在 `Create_Directories=1` 时调用 `MakeDir` 递归建目录，随后按 `.hobj`/`.reg` 扩展名调用 `WriteObject` 或 `WriteRegion` 持久化输入 `Region`（`r4_ne2.hobj` 比 `r4_ne2.reg` 多 `61` B 且末尾 20 B 载荷完全相同，证实两者共享底层游程编码数据而 `.hobj` 外包 `HOBJ\x00\x03` 容器头尾）。 |
| **`[未知项]`** | 全部 `3` 段过程体均为 `<xb>` 加密；未实测无写权限目录（只读 ACL）报错文案。 |

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 提供保存文件对话框（`sem=filename.write`）并驱动即插即写默认评估；经 `hdevenginecpp.dll`（`ev_3fc52438...`）执行。 |
| **工具契约层** | `Write_Region_To_File.mvtool`（`3` 过程） | 要求 `Image`（7 像素类型）与可选 `Region[mv]`、`File_Name`、`Create_Directories`，回传 `Current_File_Name`。 |
| **底层视觉库** | `halconcpp.dll`（`ev_e6de4b7c...`） | 执行目录创建与 `.hobj` / `.reg` 序列化写入。 |

```mermaid
flowchart LR
    H["merlic_creator.exe / merlic_rte.exe"] --> E["hdevenginecpp.dll (ev_3fc52438...)"]
    E --> T["Write_Region_To_File.mvtool (3p / 无 _Init)"]
    I["Image(7 types) + Region[mv] + File_Name"] --> T
    T --> K["halconcpp.dll (MakeDir / WriteRegion / WriteObject)"]
    K --> FS["磁盘 Me_region.hobj / *.reg"]
```

---

## 2. 功能定位、实景界面与核心算法原理

**一句话定位**：将上游工具产生的 `Region`（可多值）持久化保存为 `.hobj` 或 `.reg` 文件，便于制作静态检测掩膜、跨工程复用与离线缺陷回归归档。

### 2.1 实机默认面板（`0/37` 只读未连线补拍）

![Write_Region_To_File 默认面板](./images/a8b_wrf_default.png)

实机观测（`a8b_wrf_default.png`，`216` UIA 节点，**`0.28 ms`**，`工具状态=[0; 确定]`）：
- 顶部默认 `文件名称=Me_region.hobj`、**`创建目录=0`**（`<docu>` 未声明 `<default_value>`，但实机 UI 明确初始化为 `0`），`区域` 未连线，`当前文件名称=`（空）；
- 补拍前后已核查 `D:\wt\MVTec\MERLIC-26.10\` 根目录、`bin\x64-win64\`、`examples\mvapps\` 与隔离目录 `a8b_sandbox_cwd\`，均**零新增 `Me_*` 文件**。

#### 图 1b：`R4` 隔离目录 `.hobj` 写→读→面积评估闭环实测（`已选取=3`、`所有=1`）

![Write_Region_To_File R4 隔离沙箱 .hobj 闭环评估](./images/r4_wrf_hobj_loopback.png)

### 2.2 区域持久化与自动建目录原理图

```mermaid
flowchart LR
    R["输入 Region[mv]"] --> FMT{"扩展名判定"}
    D["Create_Directories == 1"] --> MD["MakeDir 补全父目录链"]
    MD --> FMT
    FMT -- ".reg" --> WR["WriteRegion 写入经典游程文件"]
    FMT -- ".hobj" --> WO["WriteObject 写入 HALCON 通用容器"]
    WR --> OUT["返回 Current_File_Name"]
    WO --> OUT
```

### 2.3 核心执行流程图

```mermaid
flowchart TD
    S["接收 Image, Region, File_Name, Create_Directories"] --> CD{"Create_Directories == 1 ?"}
    CD -- "是" --> MK["创建缺失父目录"]
    CD -- "否" --> EXT{"检测目标扩展名"}
    MK --> EXT
    EXT -- ".hobj" --> WO["WriteObject 落盘"]
    EXT -- ".reg" --> WR["WriteRegion 落盘"]
    WO --> OK["返回 Current_File_Name, Tool_State"]
    WR --> OK
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `3` 个公开过程签名

| # | 过程名 | `access` | 签名 | 说明 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Write_Region_To_File` | `public` | `io:(Image,Region) ic:(ToolHandle,File_Name,Create_Directories)` → `oc:(Current_File_Name)` | 主写入过程 |
| 2 | `Write_Region_To_File_Info` | `public` | `∅` → `oc:(Version,Configuration,Training)` | 元数据宣告 |
| 3 | `Write_Region_To_File_UpdateParams` | `public` | `ic:(ToolHandle,File_Name,UpdatedParameterName)` → `oc:(File_Name_Out)` | 路径回写（**无 `_Init`**） |

### 3.2 主过程全端口矩阵（`6` 个参数）

| 方向 | 参数名 | `.qm` 中文名 | `type` / `sem_type` | 默认值 | `mv` / `mc` |
| :---: | :--- | :--- | :--- | :--- | :---: |
| `io` | `Image` | `图像` | `[byte\|int1\|int2\|uint2\|int4\|int8\|real]` / `image` | 必填（`7` 类型） | `mv=false`, `mc=false` |
| `io` | `Region` | `区域` | `region` | 可选 | `mv=optional` |
| `ic` | `ToolHandle` | `ToolHandle` | `[integer]` / `tool_handle` | — | — |
| `ic` | `File_Name` | `文件名称` | `[string]` / `filename.write` | `'Me_region.hobj'` | `mv=false` |
| `ic` | `Create_Directories` | `创建目录` | `[integer]` / `condition` | 未标 `<default_value>` | `mv=false` |
| `oc` | `Current_File_Name` | `当前文件名称` | `[string]` / `filename` | 实际写入路径 | `mv=false` |

### 3.3 全生命周期时序图

```mermaid
sequenceDiagram
    autonumber
    participant Host as merlic_creator.exe
    participant Tool as Write_Region_To_File.mvtool
    participant HAL as halconcpp.dll

    Host->>Tool: _Info()
    Note over Host,Tool: 无 _Init 钩子; 连入 Region 后即触发评估写入
    opt 修改 File_Name
        Host->>Tool: _UpdateParams(ToolHandle, File_Name, "File_Name")
        Tool-->>Host: File_Name_Out
    end
    Host->>Tool: Write_Region_To_File(Image, Region, ToolHandle, File_Name, Create_Directories)
    Tool->>HAL: MakeDir(可选) + WriteRegion / WriteObject
    HAL-->>Tool: 写入状态
    Tool-->>Host: Current_File_Name, Tool_State
```

---

## 4. 即插即写副作用与 `File_Name` 安全注意

- 官方 `QI_ZH` 显式提醒：**“插入工具后，区域会立即写入文件中。默认情况下它将保存在 MERLIC 目录中。”**
- 相比旧版 `Write_To_File` / `Write_Image_To_File` 仅在 `F5`/`F6` 执行，本工具更容易在编辑态意外覆盖 `Me_region.hobj`；建议插入后第一时间将 `File_Name` 改为专属输出目录。

---

## 5. 内存态测试与 `R4` 隔离沙箱写→读双格式闭环实测

- **内存态默认面板**（`0/37` 官方示例未命中）：在只读会话、隔离工作目录 `a8b_sandbox_cwd` 且不连接 `Region` 下插入，实测 **`0.28 ms`**、`Tool_State=[0; 确定]`、`创建目录=0`，零新增 `Me_*` 文件。
- **`R4` 隔离沙箱双格式落盘与 REA 熵核验**（全程位于 `scratch\r4_sandbox\`，运行前后安装目录快照 `INSTALL_DIFF=0`）：

| 场景 / 产出文件 | 字节数 / SHA-256 前缀 | REA `inspect_byte_entropy` / 熵 | 头尾魔数特征与回读结果 |
| :--- | :---: | :--- | :--- |
| **空区域** `sub\r4_test.hobj` | `19` B / `9f683482...` | `ev_e9e07460...` / **`2.0785`** | `48-4F-42-4A-00-03-00..00-48-4F-42-4A`（空 `HOBJ` 容器） |
| **空区域** `sub\r4_test.reg` | **`0` B** | —（空文件） | 零字节，`Tool_State=[0; 确定]`，无报错 |
| **非空 `#80`** `sub_ne2\r4_ne2.hobj` | **`2,293` B** / `83a66fb5...` | `ev_cd4a5599...` / **`5.5202`** | `48-4F-42-4A-00-03-...-03-...-48-4F-42-4A`；`#94` 回读 `已选取=3`、`所有=1`、`[26496.0...`（`0.77 ms`） |
| **非空 `#80`** `sub_ne2\r4_ne2.reg` | **`2,232` B** / `da2181b3...` | `ev_41117e43...` / **`5.4038`** | `FF-FF-FF-FF-00-00-01-2F...`（较 `.hobj` 少 `61` B，尾 20 B 一致）；`#95` 回读 `已选取=3`、`所有=1`、`[26496.0...`（`0.87 ms`） |

> 注：非空测试须保持有向无环图前向连线（`#80` `PosRow=5` → `#90/#92` `PosRow=6`），若 `PosRow` 反向会被 Creator 忽略连线并按空区域落盘；上游 `#81` 按 `[1368.21, 50182.14]` 过滤后接受 `1` 大簇，而 `#94/#95` 放宽至 `[1, 1000000]` 故完整验证 `3` 个落盘区域全部保真回读。

---

## 6. 底层算子映射与官方手册 / `.qm` 一致性核对

- **候选 HALCON C++ 符号（`halconcpp.dll` `ev_e6de4b7c...` 已命中）**：`MakeDir`、`WriteRegion`、`WriteObject`。
- **手册与 `.qm` 核对**：双语手册与 `quick_info` 描述一致；`.qm` `7` 词条准确无错译；`Create_Directories` 在 `<docu>` 未显式声明 `<default_value>`；`26.10.0` `release_notes.html` `0` 命中。

---

## 7. 排错指南（`Tool_State`）与工程建议

- 若路径父目录不存在且未开启 `Create_Directories=1`，写入会失败；需确保目标目录对 `merlic_creator.exe` / `merlic_rte.exe` 进程具备写权限。

---

## 8. 阶段 A8b 审核校验汇总 `[观测事实]`

| 维度 | 结论 |
| :--- | :--- |
| D1 契约 / D2 符号 | `3/3` 过程（无 `_Init`）、`6` 主端口；`3/3` 候选 C++ 符号命中 `halconcpp.dll` |
| D3 手册 / D4 `.qm` | 记录即插即写警示与 `Create_Directories` 无默认声明；`7` `.qm` 词条无错译；`26.10.0` RN `0` 命中 |
| D5–D7 图表与卫生 | `./images/a8b_wrf_default.png` 与 `./images/r4_wrf_hobj_loopback.png` 正文独立铺图；`4` 类 Mermaid 图齐全（`0` HTML 标签、`0` 表格内嵌图） |
