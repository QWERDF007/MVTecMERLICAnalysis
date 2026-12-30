# MERLIC 内部 `.hdpl`/`.hdvp` 共享库、`HSerializedItem` 与远程调试协议深度解析

> **覆盖范围**：对应总控清单 **`G2.6`**（`tools\.internal\` 全部 **13 个库/过程文件、388 个过程**全景图、新发现的 `ToolShares.hdpl` 与 `MERLICDefinedOperatorsRemoteDebugWrapper.hdpl`、`HSerializedItem` 零拷贝桥接、以及 `hdevenginecpp.dll` `StartDebugServer` 远程调试协作）。  
> **协同说明**：`hdevenginecpp.dll` 导出表与动态 XML 编译见 [表达式与条件编辑引擎底座深度解析.md](./表达式与条件编辑引擎底座深度解析.md)；`[General] HDevelopDebugServer` / `HDevelopDebugPort` 见 [全局设定、INI配置、主题与国际化机制深度解析.md](./全局设定、INI配置、主题与国际化机制深度解析.md)。

---

## 0. 分析基线与重大发现 `[观测事实]`

| 证据类别 | 来源 / REA Evidence ID | 关键发现 |
| :--- | :--- | :--- |
| **`tools\.internal\` 全量扫描** | `10` `.hdpl` + `3` `.hdvp`（共 **`388` 个过程**） | **10 个文件（`257` 过程）完全明文（`xb=0`）**；仅 **3 个 MERLIC 私有 `.hdpl`（`131` 过程）加密了 `<xb>` 过程体**（接口 `<interface>` 全部明文） |
| **REA `hdevenginecpp.dll`（复用）** | `ev_3fc52438...`（1,045 导出）、`ev_eeb8db60...`（`WS2_32.dll` 27）、`ev_53b9c564...`（熵 `6.4551` 未加壳） | 导出 **`StartDebugServer` (ord `927`)**、**`StopDebugServer` (ord `928`)**、**`SetWaitForDebugConnection` (ord `925`)** 及 `HDevOperatorImpl` 17 个虚接口 |
| **REA `halconcpp.dll` + 宿主导入** | `halconcpp.dll` (`6,488,952` B, 熵 `6.3555`, 13,824 导出, `ev_dadce1b9...` / `ev_1528ebab...`)<br>`merlic_creator.exe` (`ev_edecf7c2...`) / `merlic_rte.exe` (`ev_c66c0f05...`) | `creator` 导入 `HSerializedItem` 5 项（含 `SerializeObject`）；`rte` 多导入 **`DeserializeObject`** 与 `(void*, __int64, char*)` 构造（共 7 项） |
| **实机 Preferences 核验** | `09b_pref_customtools.png` | `启用 HDevelop 远程调试`（默认关）、`HDevelop 调试端口`（默认 **`57786`**） |

---

## 1. `tools\.internal\` 全部 13 个共享库全景图 `[观测事实]`

| 相对路径（`tools\.internal\` 下） | 大小 (B) | `halcon_version` | 过程数 | `<xb>` 加密数 | 核心定位与代表过程 |
| :--- | ---: | :---: | :---: | :---: | :--- |
| **`MERLICHelper.hdpl`** | 134,009 | `26.05.0.1` | **39** | **39** | **基础 ROI/异常/环境/键值工具箱**：`Me_add_roi_support_*`、`Me_get/insert/modify_*`、`Me_convert_exception`、`Me_get_example_dir`/`merlicroot`、`Me_set_tuple_for_key`、`_Me_dump_single_obj_*` |
| **`ToolShares.hdpl`** ★ | 196,838 | `26.05.0.1` | **64** | **64** | **全工具跨族复用中枢**（读码/匹配/测量/DL/串口/文件/ROI/EasyTouch 学习），详表见第 1.1 节 |
| **`remote_debug\MERLICDefinedOperatorsRemoteDebugWrapper.hdpl`** ★ | 62,870 | `26.05.0.1` | **28** | **28** | **28 个 `Me_*` 宿主注入算子的 HDevelop 远程调试桩封装**，详表见第 3 节 |
| **`general\hand_eye.hdpl`** | 156,681 | `25.05.0.0` | **31** | **0**（明文） | 手眼标定与 3D 位姿辅助（固定/移动相机 3D 模型生成、触点标定、标定板查找） |
| **`general\parse_filename.hdvp`** | 6,507 | `25.05.0.0` | 1 | **0**（明文） | 正则拆分路径为 `Directory`/`BaseName`/`Extension`（统一 `\` → `/`） |
| **`general\scale_image_range.hdvp`** | 6,807 | `25.05.0.0` | 1 | **0**（明文） | 多通道 `[Min,Max]` → `[0,255]` 或 `[From,To]` 灰度线性缩放与裁剪 |
| **`general\tuple_shuffle.hdvp`** | 1,836 | `25.05.0.0` | 1 | **0**（明文） | `Tuple[sort_index(rand(\|Tuple\|))]` 随机打乱（空元组保护） |
| **`dl\dl_anomaly_postprocessing.hdpl`** | 10,019 | `22.05.0.1` | 5 | **0**（明文） | 异常检测区域序列化串与后处理参数读写（阶段 6 `T6` 展开） |
| **`dl\dl_dataset.hdpl`** | 312,649 | `26.05.0.0` | 40 | **0**（明文） | 数据集读写、COCO RLE 解压、分类/检测/分割/OCR 转换 |
| **`dl\dl_evaluation.hdpl`** | 430,247 | `26.05.0.0` | 38 | **0**（明文） | `area_iou`、异常阈值计算、各类 running/top-k 评价指标 |
| **`dl\dl_preprocessing.hdpl`** | 348,339 | `26.05.0.0` | 51 | **0**（明文） | 图像/bbox/mask/OCR/3D 预处理与亮度/旋转/裁剪等数据增强 |
| **`dl\dl_training.hdpl`** | 253,712 | `26.05.0.0` | 26 | **0**（明文） | DL 训练循环、归一化、断点恢复与序列化策略 |
| **`dl\dl_visualization.hdpl`** | 679,932 | `26.05.0.0` | 63 | **0**（明文） | 混淆矩阵、饼图、热力图、3D 点云抓取姿态可视化 |

### 1.1 `ToolShares.hdpl`（64 过程）业务子域归类 `[观测事实]`

| 子域 | 数量 | 代表过程 |
| :--- | :---: | :--- |
| **Data Code 读码完整生命周期** | 11 | `MeShares_Data_Code_{Init,Train,UpdateParams,ProcessParams,MouseMoved,MouseClicked,DataUpdater,DataRemover,DecodeGS1,Finalizer}` + `MeShares_Data_Code` |
| **Matching 匹配族共用核心** | 7 | `MeShares_Matching{ClearModel,EstimateROI,FindModel,MClicked,RemoveTrainData,TrainHelper,UpdateTrainData}` |
| **DL 处理单元 / AI² 优化（阶段 6 关键入口！）** | 6 | `MeShares_HandleOptimizedModel`、`MeShares_Processing_Unit_{GetAvailableProcessingUnits,GetCurrent,GetPrecisions,OptimizeModel,Set}` |
| **Edge / Measure / 标定 / 几何渲染** | 10 | `MeShares_DoMeasureFullWithCalib`、`MeShares_EdgesLearnComplete`、`MeShares_EstimateEdgeContrast`、`MeShares_Measure_DoSegmentation`、`MeShares_MeasureEdgeInit`、`MeShares_GetCamParamAndPose`、`MeShares_GenArrow`/`GenAxis`/`GenCursore`、`MeShares_DrawHeatmapAndOverlay` |
| **EasyTouch 学习与 ROI 域裁剪** | 10 | `MeShares_In_Back_Light_Learn`、`MeShares_Similar_Gray_Values_Learn`、`MeShares_EstimateForeground`、`MeShares_LearnContrast`、`MeShares_CreateRegionFromROI`、`MeShares_LoadPointROI`、`MeShares_ReduceDomain*`（3）、`MeShares_check_for_unsupported_roi` / `get_num_valid_roi` |
| **旧版 File Access & Serial 接口** | 5 | `MeShares_File_Access_Init`、`MeShares_File_Closer`、`MeShares_Serial_{Closer,Interface_OpenSerial,Interface_SetSerialParams}` |
| **路径 / 数值 / 诊断通用助手** | 15 | `MeShares_AbsoluteFilePath`、`MeShares_AdaptFileNameToStandards`、`MeShares_InspectAndConvertPath`、`MeShares_Calc_Eccentricity`、`MeShares_Clip_To_Decimals`、`MeShares_ConvertRadToDegree`、`MeShares_MaskRadius2Sigma`、`MeShares_LimitToMinMax`、`MeShares_SetMinMaxValue`、`MeShares_Get_ImageTypeRange`、`MeShares_Gen_Random_Hex`、`MeShares_AllStrings_Match_OneOf`、`MeShares_EvaluateTranslationRobustness`、`MeShares_Debug` |

---

## 2. `HSerializedItem` 零拷贝序列化桥接 `[观测事实 + 机制级推断]`

| 导出/导入符号 | `merlic_creator.exe` | `merlic_rte.exe` | 典型用途 |
| :--- | :---: | :---: | :--- |
| `HSerializedItem(HHandle)` / `~HSerializedItem` | ✓ | ✓ | 句柄级包装与生命周期管理 |
| `HSerializedItem(void*, __int64, char*)` | — | ✓ | 从外部内存缓冲直接反序列化构建（RTE 接收配方/图像/结果流） |
| `CreateSerializedItemPtr` / `GetSerializedItemPtr` | ✓ | ✓ | **零拷贝暴露底层字节指针与长度**（写入 `serialized_item_*` 或 ZMQ/WebSocket 发送） |
| `HObject::SerializeObject` | ✓ | ✓ | 将 HALCON `HObject`（图像/区域/XLD）编码为 `HSerializedItem` |
| `HObject::DeserializeObject` | — | ✓ | RTE 端还原序列化的 `HObject` |

> **与阶段 1/2 `.mvapp` 实证呼应**：`Calibrate_Camera_1/serialized_item_0..7`、`Check_Presence_With_Gray_Features_1/serialized_item_0..2`、`Read_Bar_Code_1/serialized_item_0..1`（`352 B`/`219 B`）以及流程集成图像导出格式 `HSerializedItem` 均基于该同一二进制序列化 ABI `[机制级推断]`。

---

## 3. HDevelop 远程调试协议与 28 个 `Me_*` 宿主算子全表 `[观测事实]`

```mermaid
sequenceDiagram
    participant HD as HDevelop IDE (远程调试端)
    participant ENG as hdevenginecpp.dll — (WS2_32 TCP :57786)
    participant HOST as merlic_creator / merlic_rte — (StartDebugServer)
    participant WRAP as RemoteDebugWrapper.hdpl — (28 个 Me_* 桩过程)

    Note over HOST: [General] HDevelopDebugServer=true — HDevelopDebugPort=57786
    HOST->>ENG: StartDebugServer() / SetWaitForDebugConnection(true)
    HD->>ENG: TCP 连接 :57786 附着工具过程
    ENG-->>WRAP: 触发断点 / 单步进入调用 Me_* 自定义算子
    WRAP-->>HOST: 读写 ToolHandle 成员 / 回写 Tool_State / 渲染颜色与禁用态
```

### 3.1 `MERLICDefinedOperatorsRemoteDebugWrapper.hdpl` 全部 28 个 `Me_*` 宿主契约

这份文件意外揭开了 **MERLIC Creator/RTE 向 HDevEngine 注入的完整 UI 与状态控制 API**：

| 功能组 | 过程（算子）名 | 关键参数 |
| :--- | :--- | :--- |
| **控制台与调试日志 (7)** | `Me_console_log`、`Me_console_warn`、`Me_console_error`、`Me_console_exception`、`Me_console_dump_obj`、`Me_debug_log`、`Me_write_string` | `ToolHandle` + `Text`/`Exception`/`Object`/`debugstring` |
| **工具状态回写 (5)** | `Me_set_toolstate`、`Me_set_toolstate_ok`、`Me_set_toolstate_info`、`Me_set_toolstate_warning`、`Me_set_toolstate_error` | `ToolHandle` + `Toolstate`/`Message`/`Text` |
| **实例状态与上下文 (6)** | `Me_get_tool_execution_context`、`Me_get_training_active`、`Me_get_tool_member_tuple`、`Me_set_tool_member_tuple`、`Me_get_tool_member_object`、`Me_set_tool_member_object` | `ToolHandle` + `Name` ↔ `InstanceTuple`/`InstanceObject` |
| **动态 UI 反馈与绘图 (9)** | `Me_set_parameter_disabled` (`GrayOut`)、`Me_set_range` (`Min`/`Max`)、`Me_set_value_list` (`ValueList`)、`Me_set_drawing` (`Show`)、`Me_set_drawing_color`、`Me_set_active_roi_color`、`Me_set_inactive_roi_color`、`Me_set_tposition`、`Me_set_tposition_with_screen_offset` | `ToolHandle` + `Parameter`/`ParamName` + UI 属性 |
| **文件系统助手 (1)** | `Me_create_parent_directories` | `ToolHandle` + `filename` |

> [!TIP]
> 这 28 个 `Me_*` 算子**直接回答了阶段 1 留下的核心疑问**：`.mvtool` 过程内部通过 `Me_get/set_tool_member_{tuple,object}` 在 `ToolHandle` 上持久化私有状态（如游标索引、匹配模型句柄、串口句柄），通过 `Me_set_parameter_disabled`/`Me_set_range`/`Me_set_value_list` 实时驱动 Creator 顶部/底部连接器灰显、范围和下拉选项，并通过 `Me_set_toolstate_*` 更新 `Tool_State` 与琥珀/红叉图标！

---

## 4. 证据边界汇总

- **直接观测事实**：`tools\.internal\` 13 文件 / 388 过程明细（257 明文 + 131 `<xb>` 加密）、3 个明文 `.hdvp` 完整源码、`ToolShares.hdpl` 64 过程全清单、`MERLICDefinedOperatorsRemoteDebugWrapper.hdpl` 全部 28 个 `Me_*` 签名、`HSerializedItem` 宿主导入差异、`hdevenginecpp.dll` `StartDebugServer` (927) / `StopDebugServer` (928) / `SetWaitForDebugConnection` (925) 与默认端口 `57786`。
- **机制级推断**：`HSerializedItem` 的零拷贝指针接口直接支撑 `.mvapp` `serialized_item_*` 落盘与 ZMQ/WebSocket 帧传输；`MERLICDefinedOperatorsRemoteDebugWrapper.hdpl` 在远程调试期间桥接/模拟宿主 `Me_*` 操作符调用。
- **未知项与后续实测闭环**：3 个私有 `.hdpl` 的 `<xb>` 加密过程体实现细节（如 `Me_get_tool_member_tuple` 底层字典结构与 `ToolHandle` 内存布局）仍未解密；**`:57786` 协议层已于 [开发链路实战_通信插件SDK实编与HDevelop远程调试协议深度解析.md](./开发链路实战_通信插件SDK实编与HDevelop远程调试协议深度解析.md) 实证闭环**（确认为 Apache Thrift `TServerSocket([::], 57786)` + `TBufferedTransport` + `TBinaryProtocolT` + `TMultiplexedProcessor`，注册 `session`(7) / `debug`(20) / `notifications`(3) 共 `30` RPC，且 RTE 与 Creator 均默认 `IsProtected=false`；两份 `MERLICDefinedOperators*.hdpl` 全 `28` 段 `<xb>` 差 `+505` B、`Me_set_tposition_with_screen_offset` `<docu>` 差 `-65` B；仅缺官方 `hdevelop.exe` GUI 断点单步附着）。
