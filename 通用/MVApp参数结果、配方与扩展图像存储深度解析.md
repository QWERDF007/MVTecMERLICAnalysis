# MERLIC MVApp 参数/结果、配方（`.mrcp`）与扩展图像存储深度解析

> **覆盖范围**：对应总控清单 **`G2.2`**（`InterfaceParametersDock` 双 `QTreeView`、`<Interface>` XML Schema、19 种 IEC 61131 数据类型、`.mrcp` 配方 JSON 规范与默认配方、以及 MERLIC RTE 扩展图像存储机制）。  
> **协同说明**：`.mvapp` ZIP 容器结构与 `QSaveFile` 原子保存见 [启动对话框、MVApp工程格式与原子保存机制深度解析.md](./启动对话框、MVApp工程格式与原子保存机制深度解析.md)；`[ProcessIntegration]` INI 键见 [全局设定、INI配置、主题与国际化机制深度解析.md](./全局设定、INI配置、主题与国际化机制深度解析.md)。

---

## 0. 分析基线与实证来源

| 证据类别 | 采集来源 / REA Evidence ID | 核心实证结论 |
| :--- | :--- | :--- |
| **REA `.mvapp` 内容寻址清查** | `examples\recipes\read_barcode.mvapp` (`1,055,921` B, `sha256:9396ec66...`, `ev_197eee94...`)<br>`examples\recipes\verify_chip_number.mvapp` (`1,950,333` B, `sha256:9db600b5...`, `ev_f2b4e4d1...`) | `read_barcode`: `7` 条目 → `7` 唯一节点（0 冲突），含 `Read_Bar_Code_1/serialized_item_0,1` (`352 B`/`219 B`)<br>`verify_chip_number`: `6` 条目 → `6` 唯一节点（0 冲突），含 `Determine_Alignment_With_Matching_1/Training_Image_5.hobj` (`1.32 MB`) |
| **全量 `.mrcp` 配方样本** | `examples\` 下全部 **`9` 个 `.mrcp` 文件**（`recipes\` 7 + `containers\` 2） | 全为明文 UTF-8 JSON，核心字段 `MVAppFileName`、`Description`、`InputValues`（支持可选 `IsValid`） |
| **实机 UIA + 截图** | `read_barcode.mvapp`（PID `28092`：`08_read_barcode_main.png`、`08b_interface_dock_expanded.png`）+ `09c_pref_pi.png` | `InterfaceParametersDock` 实为两张按 `DT_*` 类型分组的 **`QTreeView`**（`MVAppParameterTable` / `MVAppResultTable`）+ `SaveRecipeButton` |
| **官方手册** | `supported_data_types.html`、`merlic_recipes.html`、`merlic_preferences.html`、`ini_file.html` | 19 种 IEC 61131 标量类型 + `Image`（3 种导出格式）、扩展图像存储“按图计数 vs 内存按迭代计数”关键语义 |

---

## 1. `InterfaceParametersDock` 与 `<Interface>` XML 契约 `[观测事实]`

```mermaid
flowchart LR
    TOOL["工具参数 / 结果连接器\n(View::InterfaceIndicator 勾选暴露)"]
    DOCK["InterfaceParametersDock\nQTreeView × 2（按 DT_* 分组）\n• MVAppParameterTable\n• MVAppResultTable + SaveRecipeButton"]
    XML["merlic_program.xml\n&lt;Interface&gt;&lt;InterfaceParameter .../&gt;&lt;/Interface&gt;"]
    MRCP["配方文件 .mrcp (JSON)\n仅覆盖 InputValues + 可选采集序列"]
    RTE["MERLIC RTE / PLC / OPC UA\n/ REST / 数字 I/O"]

    TOOL --> DOCK --> XML
    XML --> MRCP --> RTE
    XML -. "无多套参数时可直接导入 .mvapp" .-> RTE
```

### 1.1 实机 `QTreeView` 分组与排序模型（`08b_interface_dock_expanded.png`） `[观测事实]`

打开 `read_barcode.mvapp` 展开 `MVApp 参数和结果` 面板后实测：
- **`MVAppParameterTable`（`QTreeView`）**：3 列 **`位置` / `名称` / `引用的工具参数`**；一级父节点为去除 `DT_` 前缀的**数据类型**（`LINT`），二级子节点为该类型内的 **0 基索引**（`0 | Read_Line | Read Line (评估表达式) - Read_Line (参数)`）。右侧提供**上/下调整顺序**两个 `QToolButton` 与 **`保存配方...`（`SaveRecipeButton`）** 按钮。
- **`MVAppResultTable`（`QTreeView`）**：3 列 **`位置` / `名称` / `引用的工具结果`**；实测 `STRING_80` → `0 | Extracted_Barcode | Read Line (评估表达式) - Extracted_Barcode (结果)`。

### 1.2 `<Interface>` XML 序列化实样 `[观测事实]`

摘自 `verify_chip_number.mvapp`（含输入 + 标量输出 + **图像输出** 5 项导出）：

```xml
<Interface>
  <InterfaceParameter data_type="DT_STRING_80" description="Expected_Part_Number"
                      input_output="input" parameter="__param" tool_id="4"/>
  <InterfaceParameter data_type="DT_BOOL" description="Match_Result"
                      input_output="output" parameter="__result" tool_id="4"/>
  <InterfaceParameter data_type="DT_LREAL" description="Match_Confidence"
                      input_output="output" parameter="Confidence" tool_id="3"/>
  <InterfaceParameter data_type="DT_STRING_80" description="Detected_Part_Number"
                      input_output="output" parameter="Text" tool_id="3"/>
  <InterfaceParameter data_type="Image" description="Chip_Image"
                      input_output="output" parameter="Image" tool_id="1"/>
</Interface>
```

> **设计亮点**：`parameter` 属性始终绑定底层**内部槽位名**（如 `__param` / `__result` / `Confidence`），而暴露给 PLC/OPC UA 的语义名称存于 `description`；因此即使在 Creator 里重命名连接器或引用表达式工具的动态参数，也不会轻易失配。

---

## 2. 受支持的 IEC 61131 数据类型全景（19 种标量 + `Image`） `[观测事实]`

依据 `supported_data_types.html`，MERLIC 流程集成采用国际标准 **IEC 61131** 类型体系：

| 类别 | `data_type` | 位宽 | 取值范围 / 备注 |
| :--- | :--- | :---: | :--- |
| **布尔** | `DT_BOOL` | 8 位 | `True (1)` / `False (0)`（**数字 I/O 与 GenICam I/O 相机唯一支持的导出类型**） |
| **位串（无符号）** | `DT_BYTE` / `DT_WORD` / `DT_DWORD` / `DT_LWORD` | 8/16/32/64 位 | `0..255` / `0..65535` / `0..2³²-1` / `0..2⁶⁴-1` |
| **有符号整数** | `DT_SINT` / `DT_INT` / `DT_DINT` / `DT_LINT` | 8/16/32/64 位 | `-128..127` … `-2⁶³..2⁶³-1` |
| **无符号整数** | `DT_USINT` / `DT_UINT` / `DT_UDINT` / `DT_ULINT` | 8/16/32/64 位 | `0..255` … `0..2⁶⁴-1` |
| **浮点数** | `DT_REAL` / `DT_LREAL` | 32 / 64 位 | IEEE 754 单/双精度 |
| **字符串** | `DT_STRING_80` | 80 字节 | `0..80` 字符 |
| **时间与日期** | `DT_TIME` / `DT_LTIME` / `DT_TIME_OF_DAY` / `DT_DATE` / `DT_DATE_AND_TIME` | 32/64/32/32/32 位 | 持续时间、时钟时间、日历日期（1970–2106） |
| **图像** | **`Image`** | — | 源支持 `byte/int1/uint2/int2/int4/int8/real`；**MERLIC RTE 仅通过 3 种编码传输**：`HSerializedItem`、`JPEG`、`PNG` |

> [!WARNING]
> **元组截断规则 `[观测事实]`**：若被暴露的工具参数/结果在运行时是一个长度 > 1 的元组，流程集成模式下**仅传输该元组的第 1 个元素（索引 `0`）**！

---

## 3. `.mrcp` 配方 JSON 格式与实测变体 `[观测事实]`

全量解析全部 `9` 个官方 `.mrcp` 样本后，归纳出统一 Schema：

```json
{
  "MVAppFileName": "../mvapps/measure_distance_to_center_led.mvapp",
  "Description": "Checks the distance between the left and center LED ...",
  "InputValues": {
    "DT_STRING_80": [
      {
        "Type": "DT_STRING_80",
        "Value": "left",
        "IsValid": true
      }
    ]
  }
}
```

关键实证观察：
1. **按类型分桶的数组顺序即绑定顺序**：`InputValues` 以 `DT_*` 为键、对象数组为值，其数组下标与 `MVAppParameterTable` 中对应类型分组下的**`位置`（0, 1, ...）一一对应**（因此删除/重排 MVApp 参数可能导致配方报错——`merlic_states.html` 明确指出**“配方输入值数量与 MVApp 参数数量不匹配”会触发 `Error` 状态**！）。
2. **`MVAppFileName` 支持相对路径**（如 `../mvapps/measure_distance_to_center_led.mvapp`）与同目录文件名（如 `read_barcode.mvapp`）。
3. **空参数配方合法**：`containers\observability\data\*.mrcp` 与 `containers\rte\data\*.mrcp` 中 `"InputValues": {}`（仅用于包装/注册无参 `.mvapp` 与采集序列）。
4. **可选字段 `"IsValid"`**：`measure_distance_left_to_center.mrcp` / `right_to_center.mrcp` 含 `"IsValid": true`，而 `read_barcode_recipe1..4.mrcp` 与 `verify_chip_number_recipe.mrcp` 不含该字段（兼容性解析时应视作可选）。
5. **在 `MERLIC5.ini` 中注册**：`[ProcessIntegration]` 使用 `Recipe0=...`、`Recipe1=...`、`DefaultRecipe=<index>` 管理（无须多套参数时可直接写 `.mvapp` 路径替代 `.mrcp`）。

---

## 4. 内存结果数据库与磁盘扩展图像存储 `[观测事实]`

在 `编辑 -> 设定 -> 流程集成`（实测 `09c_pref_pi.png`）与 `[ProcessIntegration]` 中配置两级结果缓存：

| 机制层级 | INI 键（默认值） | **计数单位（极易混淆！）** | 淘汰策略 |
| :--- | :--- | :--- | :--- |
| **内存结果数据库** | `ResultBufferSize`（`10`） | **执行迭代次数（Iterations）** | 超限丢弃最旧整次迭代结果（及其关联图像，除非开启下方扩展存储） |
| **磁盘扩展图像存储** | `UseLocalImageStore`（`false`）<br>`LocalImageStoreSize`（`100`）<br>`LocalImageStorePath`（默认本地临时目录） | **图像总张数（Images，与迭代解耦！）** | 当某次迭代被内存库挤出时，仅将其中**结果图像**迁入磁盘库保存（其他标量数据仍丢弃）；磁盘库满时按 FIFO 删除最旧图像 |

> **典型算例（源自手册）**：若某配方单次产出 **`2` 张图像**、`ResultBufferSize=10`，前 10 次迭代在内存中存 `20` 张图；第 11 次执行时最旧迭代的 2 张图迁入磁盘扩展库，随后即使原标量结果已淘汰，这两张图像仍可被下游按句柄/ID 拉取。

---

## 5. 证据边界汇总

- **直接观测事实**：`read_barcode.mvapp`（`ev_197eee94...`）与 `verify_chip_number.mvapp`（`ev_f2b4e4d1...`）REA 内容寻址清单及 `<Interface>` XML、全部 9 个 `.mrcp` JSON、`InterfaceParametersDock` 实机双 `QTreeView` 截图、`19` 种 IEC 61131 标量 + `Image`（3 格式）与数字 I/O 仅 `BOOL` 限制、扩展图像存储按图计数规则。
- **机制级推断**：扩展图像存储内部在 `merlic_rte.exe` 中由自身静态链接的 `sqlpp11@0.66` / SQLite 承担（独立于 `.mudb` 用户管理库）。
- **运行态实测补充（REA `7.2.0` `inspect_sqlite_database` `ev_25cb4c77...`）`[观测事实]`**：隔离启动 `merlic_rte.exe` 后实证 `LocalImageStorePath` 应为**完整 `.db` 文件路径**（并非目录）；新建的 `ext_images.db`（`8,192` B，UTF-8，SQLite `3.54.1`）仅包含 **`1` 张表**：`CREATE TABLE image_pool ("id" INTEGER PRIMARY KEY, "unique_id" INTEGER NOT NULL, image BLOB NOT NULL)`（无索引/视图/触发器），详见 [运行态协议实测文档](./运行态协议实测_REST_ZMQ_UDS_双SQLite与OTLP观测全解析.md) `§3.1`。
- **未知项**：`.mrcp` 中引用**采集序列**时的精确 JSON 键名（9 个官方 `.mrcp` 样本均未包含采集序列字段）；因 `observability_*.mvapp` 无图像导出组件，`image_pool.image` BLOB 内部字节编码与满载 FIFO 淘汰 SQL 仍未触发观测。
