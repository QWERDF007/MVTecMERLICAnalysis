# 旧版 I/O 与串口工具专题解析（`T8-C`：5 工具 / 25 过程）

> **类别**：旧版（Legacy，工具库默认隐藏，仅搜索关键词时露出——见阶段 1 `G1.3` 实证）  
> **覆盖工具**：`Read_From_File`、`Write_To_File`、`Write_Image_To_File`、`Read_From_Serial_Interface`、`Write_To_Serial_Interface`（合计 `25` 过程 / `25` `<xb>`，`halcon=26.05.0.1`）  
> **示例命中**：全部 **`0 / 37`**｜**官方替代建议**：`Read/Write_From/To_File` → **`save-results`** 通讯插件；`Write_Image_To_File` → **`save-images`** 通讯插件（见 [G2.4](../../通用/图像源配置与26.10通信架构深度解析.md)）

---

## 1. 五工具契约与 `_Finalize` 句柄矩阵 `[观测事实]`

| 工具名（`.mvtool` 大小 / 过程 / QM） | 核心参数与默认值 | 输出 `oc` | 生命周期与特殊钩子 |
| :--- | :--- | :--- | :--- |
| **`Read_From_File`**（`18,507` B / `6p` / `14`） | `File_Handle:file_read='-1'`, `File_Name='Me_log.txt'`, `Connect='0'`, `Reading_Mode='word'{character,word,line}`, `Read_Accesses_Per_Cycle='1'` | `File_Handle_Used:file_read`, `Text:string[mv]`, `End_Of_File_Reached:condition`, `Current_File_Name` | **`_Finalize`**、`_UpdateParams`、`[local] _OpenFile`、`[local] _ReadItem` |
| **`Write_To_File`**（`18,208` B / `5p` / `21`） | **`ToolHandle='Me_log.txt'`（契约 Bug）**, `File_Handle:file_write='-1'`, `File_Name='Me_log.txt'`, `Connect='0'`, `Mode[mv]='overwrite'{append,overwrite}`, `Text:any[mv]`, `Separator='space'{space,comma,semicolon,dot,colon,tabulator,none}`, `Add_New_Line='1'`, `Create_Directories='0'` | `File_Handle_Used:file_write`, `Current_File_Name` | **`_Finalize`**、`_UpdateParams`、`[local] _OpenFile` |
| **`Write_Image_To_File`**（`18,610` B / `6p` / `25`） | `io`: `Image(7 types)`；`File_Name='Me_Image.png'`, `File_Prefix='none'`, `File_Suffix='none'`, `File_Format='png none'{png none,png fastest,png best,png,hobj,tiff,bmp,jpeg,jpeg 100..20,ima}`, `Create_Directories='0'` | `Current_File_Name` | `_UpdateParams` + `3` 映射辅助（`_MapExtensionFromFileName` / `_MapFormatFromFileFormat` / `_MapPreferredFileFormatFromExtensionType`）；**无 `_Finalize`** |
| **`Read_From_Serial_Interface`**（`25,471` B / `5p` / `34`） | `Serial_Handle:serial`, `Port_Name='COM3'`, `Connect='0'`, `Read_Accesses_Per_Cycle='1'`, `Baud_Rate='9600'`, `Number_Of_Data_Bits='0'{0,5..8}`, `Flow_Control='unchanged'`, `Parity='unchanged'{none,odd,even,unchanged}`, `Number_Of_Stop_Bits='0'{0,1,2}`, `Timeout_Per_Cycle='0.1'`, `Timeout_Per_Read_Access='0.1'` | `Data:integer[mv]`, `Data_As_String`, `Serial_Handle_Used:serial` | **`_Finalize`**、`_Init`、`_UpdateParams`（全参 `*_Out` 回写） |
| **`Write_To_Serial_Interface`**（`22,249` B / `5p` / `30`） | `Serial_Handle:serial`, `Port_Name='COM3'`, `Connect='0'`, `Data:any[mv]='65'(integer\|string)`, `Baud_Rate='9600'`, `Number_Of_Data_Bits='0'`, `Flow_Control='unchanged'`, `Parity='unchanged'`, `Number_Of_Stop_Bits='0'` | `Serial_Handle_Used:serial` | **`_Finalize`**、`_Init`、`_UpdateParams`（全参 `*_Out` 回写） |

---

## 2. 关键契约缺陷、手册错字与执行语义 `[观测事实]`

1. **`Write_To_File` 的 `ToolHandle` 默认值 Bug**：在 `.mvtool` 中，`Write_To_File`、`Write_To_File_Finalize`、`Write_To_File_OpenFile` 与 `Write_To_File_UpdateParams` 全部把 `ToolHandle:tool_handle`（类型 `integer`）的 `<default_value>` 误写为 **`'Me_log.txt'`**（疑似编辑 `File_Name` 时填错参数节点）。
2. **`Write_Image_To_File_UpdateParams` 默认值不一致**：主过程 `File_Name='Me_Image.png'`、`File_Format='png none'`，而 `_UpdateParams` 输出默认分别为 `'Me_image'` 与 `'png'`。
3. **执行行为覆盖**：`Write_Image_To_File`、`Read_From_Serial_Interface` 与 `Write_To_Serial_Interface` **仅在 `F5` 连续运行 / `F6` 单步运行时执行**（加载 `.mvapp` 或改参时不执行写/读操作；但串口工具在 `Connect=1` 时仍会尝试建链）。
4. **句柄传递与 `_Finalize` 资源释放**：除 `Write_Image_To_File`（每次写完即关闭）外，其余 4 个有状态 I/O 工具均暴露 **`_Finalize`** 以释放打开的文件/串口 OS 句柄，并通过 `File_Handle_Used` / `Serial_Handle_Used` 支持跨工具复用句柄（串口复用时以后续节点参数被忽略、仅沿用首节点为准）。
5. **手册细节**：`read_from_serial_interface.html` 注明读取到的空字节 `0x00` 不会转换进 `Data_As_String`；`write_to_serial_interface.html` 存在错字“此参数定义了**面积入**数据的设备名称”（应为“要写入”）。

---

## 3. 诚实边界

- `[未知项]` 全部 `25` 段过程体均为 `<xb>` 加密；5 工具均 `0/37` 示例命中，无实机 UIA 抓拍与真实串口/文件并发读写实测。
