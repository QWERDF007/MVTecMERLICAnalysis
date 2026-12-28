# 旧版 I/O 与串口工具专题总览（`T8-C`：5 工具迁移矩阵与索引）

> **类别**：旧版（Legacy，工具库默认隐藏，仅搜索关键词露出）。全部 `5` 工具在 `37` 份官方示例中命中 **`0 / 37`**。  
> **重构说明（阶段 `A8b`）**：全部 `5` 工具已拆分为独立金标单工具文档，本页保留现代替代建议与审核差异矩阵。架构背景见 [图像源配置与26.10通信架构深度解析.md](../../通用/图像源配置与26.10通信架构深度解析.md)。

| 工具名（`.qm` 官方中文名） | 单工具文档 | 过程 / 释放钩子 | 官方推荐替代 | 关键审核发现 |
| :--- | :--- | :---: | :--- | :--- |
| **`Read_From_File`**（从文件读取） | [Read_From_File.md](./从文件读取/Read_From_File.md) | `6p`（`2` `local` + `_Finalize`） | **`save-results`** 通讯插件 | `.qm` **`line => 线`** 错译；默认 `已到文件末尾=1` |
| **`Write_To_File`**（写入文件） | [Write_To_File.md](./写入文件/Write_To_File.md) | `5p`（`1` `local` + `_Finalize`） | **`save-results`** 通讯插件 | **`ToolHandle='Me_log.txt'`** Bug；**`26.10.0` RN** 修复手册误列示例 |
| **`Write_Image_To_File`**（将图像写入文件） | [Write_Image_To_File.md](./将图像写入文件/Write_Image_To_File.md) | `6p`（`3` `_Map*`、无 `_Finalize`） | **`save-images`** 通讯插件 | `_UpdateParams` 默认漂移；空图实测 **`[1; 没有提供有效图像。]`** |
| **`Read_From_Serial_Interface`**（从串口读取） | [Read_From_Serial_Interface.md](./从串口读取/Read_From_Serial_Interface.md) | `5p`（`_Finalize`） | 现代 RTE 通讯插件 | `0x00` 丢弃；`Stop_Bits max=2` 不对称；无硬件仅拍 `Connect=0` |
| **`Write_To_Serial_Interface`**（写入串口） | [Write_To_Serial_Interface.md](./写入串口/Write_To_Serial_Interface.md) | `5p`（`_Finalize`） | 现代 RTE 通讯插件 | 手册错字 **`面积入`**；`Stop_Bits` 无 `max`；无硬件仅拍 `Connect=0` |
