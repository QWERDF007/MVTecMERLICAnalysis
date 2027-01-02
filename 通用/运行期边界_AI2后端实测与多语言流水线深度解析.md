# §15.4 遗留运行期边界、AI² 后端实测与多语言流水线深度解析（`EXT.AI2`）

> **专题编号**：`EXT.AI2`（收口专题）｜**分析基线**：`D:\wt\MVTec\MERLIC-26.10`（严格只读，零污染 `%APPDATA%\MVTec` 与历史 `260` 个 `C:\ProgramData\MERLIC_<user>\*` 目录）  
> **测试硬件**：**NVIDIA GeForce RTX 4080**（`16,376 MiB` VRAM，驱动 `610.88`，CUDA UMD `13.3`）· **Intel(R) UHD Graphics 770**（驱动 `32.0.101.7085`）· **12th Gen Intel(R) Core(TM) i7-12700K**  
> **REA 基线**：`rea-agents` **`7.2.0`**（独立会话导出包 `merlic_26_10_rea_bundle_v72_ext.json`，`5,795,672` B，SHA-256 `e337a66c85832edd77f4bf7ff65e72d05ff81142db840b8cd415166933cfea1c`，共 **`25`** 条记录 = `DEV.DBG` `19` 条 + 本专题增量 **`6`** 条，`unknowns=0`）  
> **关联文档**：[GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md](./GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md)（`G4.2`）｜[Frontend多语言翻译流水线与QM工具链深度解析.md](./Frontend多语言翻译流水线与QM工具链深度解析.md)（`G3.4`）｜[全量工具审核差异汇总报告.md](../附录/全量工具审核差异汇总报告.md)（`§15.4`）｜[REA与实机取证台账.md](../附录/REA与实机取证台账.md)

---

## 0. 实证边界声明与核心结论速览

| 证据类别 | 范围与代表性发现 |
| :--- | :--- |
| **`[观测事实]`** | ① **§15.4 全部 4 项小粒度边界闭环**：`Invert_Gray_Values` 原样保留 `int1/int2/int4/int8`（`7/7` 像素类型全通）；`Determine_Data_History` XML 全精度证实 `Percent_Good/Bad` 为 **`real`**、`Buffer_Size=5` 满载 FIFO 淘汰、`Smoothing=3 + Sample_Limit=3` 仅改写 `Processed_Buffer_Data`（`5→3`）；`Write_Region_To_File(Create_Directories=0)` 缺目录报 `Tool_State=100` / HALCON **`#5215 (21000)`**（行 `19`）；`Read_Region_From_File` 非区域 `.hobj` 报 `Tool_State=100` / HALCON **`#5279 (21000)`**（行 `41`）。<br>② **AI² 预加载实证**：`classify_pills.mvapp`（`Processing_Unit=auto`）仅加载即让 Creator 进程从 `215` 模块 / `1.52 GiB` Priv 膨胀至 **`256` 模块 / `4.24 GiB` Priv**，**全部 `25` 个 AI²/DL DLL 提前映射**（含 `1.67 GiB` `nvinfer_builder_resource_10.dll` 与无 NPU 环境下的 `openvino_intel_npu_plugin.dll`），零 `TimesAI`/`cuda-11` PATH 串扰。<br>③ **AI² 推理基准**：TensorRT `float16` 在 `pill_classifier.hdl` 达 **`0.332 ms`（`8.30×`）**、在 `segment_pill_defects.hdl` 达 **`1.401 ms`（`58.06×`）**（对比原生 CPU），峰值 VRAM 仅 **`2,115 MiB`**（`+1,023 MiB`）；原生 CUDA GPU 拒绝 `float16`（**`#1302`**）；OpenVINO `float16` 使 UHD 770 分割延迟从 `103.452 ms` 降至 **`56.111 ms`**。<br>④ **多语言流水线实证**：CLI `lupdate.exe → lrelease.exe` `.qm` Chunk 结构与官方 `widgets_complete_*.qm` 完全一致；Designer 导出时将合成 QML 落盘 `%LOCALAPPDATA%\Temp\MERLIC_<user>\<pid>_merlic\res\mvappContent\` 并**直接派生 `lupdate.exe`（观察到 PID `34720`/`36856`）**，导入时**直接派生 `lrelease.exe`（观察到 PID `33396`/`32512`）**；`merlic_frontend.exe`（PID `23180`，`152` 模块）实现**无重启热切换**英文 ↔ 自定义 `[ZH-TEST]` 中文（内嵌 `Frontend@_zh_CN.qm` `809 B`）。 |
| **`[机制级推断]`** | ① `Determine_Data_History` 的 `Processed_Buffer_Data` 小数精度符合单精度 IEEE-754 `float32` 升双精度特征；② `merlic_creator.exe`（导入 `QProcess`）通过运行时动态路径拼装调度 `lupdate.exe` / `lrelease.exe`（静态 ASCII/UTF-16 扫描未见硬编码字面量）；③ HALCON AI² `auto` 枚举设备过程主动探测全部随附加速器插件（`plugins.xml` + `hAI2ibTensorRT.dll`），致使 PE delay-load 在打开 DL 工具时即被全部触发。 |
| **`[未知项]`** | ① `102` 个 `.mvtool` 全部 `578` 段 `<xb>` 加密体仍未解密；② `Frontend@_de_DE.qm`（`846 B`）已由 `lrelease.exe` 编译至 Designer 临时目录 `\res\mvappContent\languages\`，但按单文件连续自动化导入后未写入 `e3_i18n.mvapp` 的 `<translations>` 节点（未进一步区分异步竞态或 Designer 状态机缺陷）；③ 未在本机实测 Intel NPU / Movidius VPU 及 TensorRT `int8` 校准。 |

---

## 1. §15.4 小粒度运行期边界补测（隔离 Creator + 明文 `.hdpl` 探针）

为在不修改安装目录与官方示例的前提下取得完整运行期真值，本轮在沙箱 `custom_tools\` 下编写了 `Gen_Typed_Image.hdpl`、`Probe_Tuple_Img.hdpl`、`Gen_Sample_Region.hdpl` 三枚明文自定义工具，通过 `MERLIC5.ini` 的 `ToolPath` 注入隔离 `merlic_creator.exe`（`InstanceName=me-r4ext-probe`）。

#### 图 ①：§15.4 边界探针工具链流程图

```mermaid
flowchart TD
    S["隔离 merlic_creator.exe\n(--ini 沙箱 MERLIC5.ini)"] --> G["Gen_Typed_Image.hdpl\nconvert_image_type -> int1/int2/int4/int8"]
    G --> INV["Invert_Gray_Values\n4 种有符号整型保真反相"]
    INV --> PRB["Probe_Tuple_Img.hdpl\n记录类型/采样像素/min/max"]
    G --> HOBJ["write_object\n产出 non_region_img.hobj (191,504 B)"]
    HOBJ --> RRF["Read_Region_From_File\n捕获 Error #5279 (21000)"]
    REG["Gen_Sample_Region.hdpl\n非空样本 Region"] --> WRF["Write_Region_To_File\nCreate_Directories=0 缺目录\n捕获 Error #5215 (21000)"]
    SAW["check_saw_angles.mvapp 副本\nBuffer_Size=5, 3x F6 = 9 样本"] --> DDH["Determine_Data_History\nFIFO 淘汰 + Smoothing=3 / Sample_Limit=3\n保存 MVApp 读全精度 XML"]
```

### 1.1 `Invert_Gray_Values` 有符号整型全变体（`int1` / `int2` / `int4` / `int8`） `[观测事实]`

串联 `Gen_Typed_Image` → `Invert_Gray_Values` → `Probe_Tuple_Img`，连续 `3` 帧实测结果如下（叠加 `R4` 已测的 RGB `byte`、`uint2`、`real`，**`<docu>` 列出的全部 `7 / 7` 种像素类型均已完成运行期核验**）：

| 输出实例 | 运行期 `get_image_type` | 帧 1 `g(10,10)` / `[min, max]` | 帧 2 `g(10,10)` / `[min, max]` | 帧 3 `g(10,10)` / `[min, max]` | 语义结论 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `int1_inv` | **`int1`** | `-26` / **`[-127, -13]`** | `-24` / **`[-127, -16]`** | `-29` / **`[-127, -16]`** | 原类型保留；算术取反 `-g` 在 `int1` 下界饱和钳位于 **`-127`** |
| `int2_inv` | **`int2`** | `-26` / `[-194, -13]` | `-24` / `[-199, -16]` | `-29` / `[-199, -16]` | 原类型保留；无溢出（`-194` / `-199` 精确保持） |
| `int4_inv` | **`int4`** | `-26` / `[-194, -13]` | `-24` / `[-199, -16]` | `-29` / `[-199, -16]` | 原类型保留；精确保持 `-g` |
| `int8_inv` | **`int8`** | `-26` / `[-194, -13]` | `-24` / `[-199, -16]` | `-29` / `[-199, -16]` | 原类型保留；精确保持 `-g` |

### 1.2 `Determine_Data_History` 满载 FIFO 滑窗、平滑降采样与全精度 XML `[观测事实]`

基于 `check_saw_angles.mvapp` 沙箱副本，保存 `e1_ddh_fifo.mvapp` 与 `e1_ddh_smooth.mvapp` 并直接解包 `merlic_program.xml` 的 `<HTuple>` 字段，彻底绕开 Creator 窄框截断（`66.6...`）：

| 参数 / 输出 | `e1_ddh_fifo.mvapp`（`Smoothing=0, Sample_Limit=5`） | `e1_ddh_smooth.mvapp`（`Smoothing=3, Sample_Limit=3`） | `<docu>` 偏差 / 行为验证 |
| :--- | :--- | :--- | :--- |
| 输入条件 | `Buffer_Size=5`, `Lower_Bound=88.59999999999999`, `Upper_Bound=88.8`, `3× F6` 共注入 `9` 样本 | 同左（最终帧 `Data_Value=[89.03764318603487, 88.33469978412803, 88.58293556638067]`） | — |
| `Current_Buffer_Length` | **`[int:5]`** | **`[int:5]`** | **FIFO 精确淘汰最旧 `4` 个样本** |
| `Buffer_Data`（长度 `5`） | `[88.73087091750813, 88.72198111869308, 89.03764318603487, 88.33469978412803, 88.58293556638067]` | 完全相同（`5` 元素） | 原始缓冲不受平滑与降采样影响 |
| `Processed_Buffer_Data` | **与 `Buffer_Data` 逐元素完全一致（`len=5`）** | **`[88.73030853271484, 88.68510437011719, 88.56713104248047]`（`len=3`）** | **`Smoothing=3` + `Sample_Limit=3` 生效**（`5 → 3`） |
| 统计量 | `Average=88.68162611454895`、`Median=88.72198111869308`、`Min=88.33469978412803`、`Max=89.03764318603487`、`StdDev=0.255391579346755` | 完全相同 | 统计量基于原始 `Buffer_Data` |
| `Percent_Good` / `Percent_Bad` | **`[real:40]` / `[real:60]`** | **`[real:40]` / `[real:60]`** | **实证 XML 存储类型为 `real` 而非 `<docu>` 所标 `integer`** |

#### 图 1：`Determine_Data_History` 满载 FIFO 滑窗运行界面（`Buffer Size = 5`, `Current = 5`）

![Determine_Data_History 满载 FIFO 滑窗运行实景](./images/ext_ddh_fifo_smoothing.png)

### 1.3 `Write_Region_To_File` 与 `Read_Region_From_File` 精确报错码 `[观测事实]`

| 工具与边界场景 | 存盘 XML `Tool_State` | `Current_File_Name` | Creator 底层日志报错原文（`Threshold=trace`） |
| :--- | :--- | :--- | :--- |
| **`Write_Region_To_File`**<br>`Create_Directories=0`，缺父目录 `missing_dir_xyz\out.hobj` | **`[int:100, Me_tr{"context":"Tool_State","text":"Could not write region file \"%1\"."}]`** | **`""`（清空）** | **`Error #5215 (21000) in procedure Write_Region_To_File in line 19: Error while opening the file`** |
| **`Read_Region_From_File`**<br>读取非区域图像对象 `non_region_img.hobj`（`191,504` B） | **`[int:100, Me_tr{"context":"Tool_State","text":"Error when reading region from file '%1'"}]`** | **保留原失败路径** | **`Error #5279 (21000) in procedure Read_Region_From_File in line 41: Unexpected object detected`** |

> **副产物发现 `[观测事实]`**：在隔离 Creator 中首次加载含 `Write_Region_To_File` 的既有 `.mvapp`（尚未按 `F6`）时，日志多次记录 `INFO;Tool.Write_Region_To_File;The MVApp must be executed to write the file.`——这细化了官方 `QI_ZH` “插入工具后立即写入”的描述：对**已保存并重新打开**的 `.mvapp`，须显式执行才写盘。

---

## 2. AI² 后端实测：延迟加载破功、RTX 4080 / UHD 770 基准与显存行为

### 2.1 REA `7.2.0` 静态增量与运行态模块采样 `[观测事实]`

本轮对 `hAI2ibTensorRT.dll`（`3,742,072` B，SHA-256 `60b12b6202e6d8d24fd8dded9ad7837852b0d1520afe8ea68e7c438cd45984ae`）与 `hAI2OpenVINO.dll`（`3,561,336` B）增量调用 `inspect_file_strings(min_length=16)`：
- `hAI2ibTensorRT.dll`（parent `ev_eb5e5425489ec6f07e7fc12bdd71d9a4480ae23dc7d1dc09489992a61efb1e01`，summary `ev_6e124248cea826ddaa1b9259c18440fbe2e4f47309c28e0595780c69cc270a82`，`7,973` 条字符串）：offset `2426624` 含 `"thirdparty/cuda12_8"`；offset `2426656` 列出预加载清单 `cublas64_12.dll;cublasLt64_12.dll;cudart64_12.dll;nvinfer_10.dll;nvinfer_builder_resource_10.dll;nvinfer_plugin_10.dll;nvonnxparser_10.dll`；offset `2426800` 列出延迟清单 `cudart64_12.dll;nvinfer_10.dll;nvonnxparser_10.dll`。
- `hAI2OpenVINO.dll`（parent `ev_510170627dbc1d65ad147f6a20730743e6553cbaafdfb8a2de7be954fe42f843`，summary `ev_fd5aef6091290a62a79b4070536a6bf557576100b2687600096a3723bf3f8da6`）。

随后在**尚未手动切换 TensorRT 或 OpenVINO**（仅加载 `classify_pills.mvapp` 且 `Processing_Unit=auto`）的 `merlic_creator.exe`（PID `15160`）上执行 **`sample_windows_process`**（`ev_9b10cef746d64aeb0432bbf97089383d8053966ebd2319846367654eca1a0d15`）：
- **与 `DEV.DBG` 无 DL 工具态（`ev_77a52feca38f...`）对比**：模块数 `215 →` **`256`（`+41`）**，线程数 `193 → 205`，句柄 `1,969 → 2,067`，Private 内存 **`1,627,353,088` B → `4,551,192,576` B（`+2.72 GiB`）**，Working Set **`1,470,398,464` B → `5,229,625,344` B（`+3.50 GiB`）**。
- **全部 `25` 个 AI²/DL DLL 提前映射**（**`0` 个**来自宿主 PATH 中残留的 `TimesAI` / `cuda-11.8`）：
  - 核心层（`4`）：`halcondl.dll` (`61.9 MB`)、`hAI2ibOpenVINOLoader.dll` (`250 KB`)、`hAI2OpenVINO.dll` (`3.56 MB`)、`hAI2ibTensorRT.dll` (`3.75 MB`)；
  - `thirdparty\cuda12_8\`（`14`）：**`nvinfer_builder_resource_10.dll` (`1,791,246,336` B)**、`cublasLt64_12.dll` (`757.8 MB`)、`cudnn_engines_precompiled64_9.dll` (`515.9 MB`)、`nvinfer_10.dll` (`478.8 MB`)、`cudnn_ops64_9.dll` (`127.0 MB`)、`cublas64_12.dll` (`113.8 MB`)、`cudnn_heuristic64_9.dll` (`56.8 MB`)、`nvinfer_plugin_10.dll` (`52.8 MB`)、`cudnn_engines_runtime_compiled64_9.dll` (`20.2 MB`)、`cudnn_cnn64_9.dll` (`4.65 MB`)、`nvonnxparser_10.dll` (`2.99 MB`)、`cudnn_graph64_9.dll` (`2.45 MB`)、`cudart64_12.dll` (`598 KB`)、`cudnn64_9.dll` (`279 KB`)；
  - `thirdparty\openvino\`（`7`）：`openvino_intel_cpu_plugin.dll` (`37.3 MB`)、`openvino_intel_gpu_plugin.dll` (`24.8 MB`)、`openvino.dll` (`12.6 MB`)、`openvino_onnx_frontend.dll` (`3.71 MB`)、**`openvino_intel_npu_plugin.dll` (`688 KB`，无 NPU 亦加载)**、`openvino_ir_frontend.dll` (`442 KB`)、`tbb12.dll` (`197 KB`)。

#### 图 ②：`hAI2*` 延迟加载在 `Processing_Unit=auto` 下的真实映射架构图

```mermaid
flowchart LR
    M["classify_pills.mvapp\n(Processing_Unit=auto)"] --> HDL["halcondl.dll (61.9 MB)\n触发设备全枚举"]
    HDL --> OVL["hAI2ibOpenVINOLoader.dll\n(250 KB)"]
    OVL --> OV["hAI2OpenVINO.dll (3.56 MB)\n静态绑定 openvino.dll"]
    OV --> OVTP["thirdparty/openvino/ (7 DLL 全映射)\nCPU + GPU + NPU 插件 + tbb12"]
    HDL --> TRT["hAI2ibTensorRT.dll (3.75 MB)\n预加载 + delay-load 触发"]
    TRT --> CUTP["thirdparty/cuda12_8/ (14 DLL 全映射)\nnvinfer_builder_resource_10 (1.67 GiB)\ncublasLt64_12 (758 MB) + cudnn*"]
```

### 2.2 枚举设备与两模型多后端稳态基准（`N=25` 帧，`3` 次预热） `[观测事实]`

通过隔离 Creator 内置 `Bench_AI2.hdpl` 执行 `query_available_dl_devices([], [])` 共发现 **`5` 个运行期设备**：
- `DEV[0]` `type=gpu` `ai=none`：`NVIDIA GeForce RTX 4080`
- `DEV[1]` `type=cpu` `ai=none`：`12th Gen Intel(R) Core(TM) i7-12700K`
- `DEV[2]` `type=CPU` `ai=openvino`：`12th Gen Intel(R) Core(TM) i7-12700K`
- `DEV[3]` `type=GPU` `ai=openvino`：`Intel(R) UHD Graphics 770 (iGPU)`
- `DEV[4]` `type=gpu` `ai=tensorrt`：`NVIDIA GeForce RTX 4080`（默认 `optimize_for_inference_params`：`builder_optimization_level=3`, `hardware_compatibility_level=0`, `max_workspace_size=1073741824`, `parse_verbosity=0`）

> 注：TensorRT 首次调优若传空字典会抛 **`Error #4321`（`Invalid parameter for AI Accelerator Interface`）**，必须透传 `get_dl_device_param(DH, 'optimize_for_inference_params', OptGen)`；原生 CUDA GPU 若请求 `float16` 会抛 **`Error #1302`（`Wrong value of control parameter 2`）**。

**模型 A：`pill_classifier.hdl`**（`3,022,529` B，SHA-256 `41cf40827c9e6eadaf6114541d88c4fb2b7ab6da0cebab5406ea277b4b64f471`，输入 `pill_01.png`，**全部成功档位均输出 `top_id=0, top_conf=1.000000`**）：

| 后端 / 精度 | `opt_ms`（优化/构建） | `cold_ms`（首帧） | `min` (ms) | **`med` (ms)** | `mean` (ms) | `max` (ms) | 相对原生 CPU 加速比 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| Native CPU `fp32` | `28.15` | `7.85` | `2.558` | **`2.755`** | `2.838` | `3.962` | `1.00×` |
| Native GPU `fp32` | `102.43` | `36.34` | `0.893` | **`1.006`** | `1.242` | `1.734` | `2.74×` |
| Native GPU `fp16` | — | — | — | **ERR `#1302`** | — | — | 不支持 |
| OpenVINO CPU `fp32` | `599.80` | `10.17` | `0.789` | **`1.562`** | `1.535` | `2.169` | `1.76×` |
| OpenVINO CPU `fp16` | `371.67` | `2.14` | `0.672` | **`1.485`** | `1.347` | `1.781` | `1.86×` |
| OpenVINO iGPU `fp32` | `4,544.00` | `3.75` | `1.922` | **`2.007`** | `2.038` | `2.565` | `1.37×` |
| OpenVINO iGPU `fp16` | `3,256.76` | `3.21` | `1.484` | **`1.591`** | `1.588` | `1.768` | `1.73×` |
| **TensorRT RTX 4080 `fp32`** | `24,046.42` | `1.84` | `0.375` | **`0.399`** | `0.403` | `0.455` | **`6.90×`** |
| **TensorRT RTX 4080 `fp16`** | **`44,957.82`** | `0.55` | `0.307` | **`0.332`** | `0.337` | `0.392` | **`8.30×`** |

**模型 B：`segment_pill_defects.hdl`**（`10,702,001` B，SHA-256 `a6fbe1ae87211174d657cc446fa2a9f5d16142b492d7713fdf14ad4d1bd07974`，全部成功档位 `seg_ok`）：

| 后端 / 精度 | `opt_ms`（优化/构建） | `cold_ms`（首帧） | `min` (ms) | **`med` (ms)** | `mean` (ms) | `max` (ms) | 相对原生 CPU 加速比 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| Native CPU `fp32` | `117.48` | `137.02` | `78.122` | **`81.347`** | `81.623` | `86.130` | `1.00×` |
| Native GPU `fp32` | `63.86` | `49.67` | `4.938` | **`4.990`** | `5.056` | `5.524` | **`16.30×`** |
| Native GPU `fp16` | — | — | — | **ERR `#1302`** | — | — | 不支持 |
| OpenVINO CPU `fp32` | `418.05` | `95.46` | `68.223` | **`79.096`** | `78.924` | `90.606` | `1.03×` |
| OpenVINO CPU `fp16` | `449.48` | `75.12` | `68.709` | **`82.697`** | `82.122` | `92.694` | `0.98×` |
| OpenVINO iGPU `fp32` | `3,519.57` | `107.33` | `103.116` | **`103.452`** | `103.667` | `107.228` | `0.79×` |
| OpenVINO iGPU `fp16` | `3,044.49` | `56.54` | `55.889` | **`56.111`** | `56.252` | `57.147` | **`1.45×`** |
| **TensorRT RTX 4080 `fp32`** | `11,564.81` | `2.57` | `2.222` | **`2.282`** | `2.288` | `2.444` | **`35.65×`** |
| **TensorRT RTX 4080 `fp16`** | **`18,942.64`** | `2.00` | `1.351` | **`1.401`** | `1.448` | `1.670` | **`58.06×`** |

#### 图 ③：两款模型多后端稳态中位延迟对比（ms，越低越快）

```mermaid
xychart-beta
    title "AI2 Backend Median Latency (ms) — segment_pill_defects.hdl"
    x-axis ["CPU fp32", "OV CPU fp32", "OV CPU fp16", "OV iGPU fp32", "OV iGPU fp16", "GPU fp32", "TRT fp32", "TRT fp16"]
    y-axis "Median Latency (ms)" 0 --> 110
    bar [81.347, 79.096, 82.697, 103.452, 56.111, 4.990, 2.282, 1.401]
```

**VRAM 与引擎缓存观测（`nvidia-smi` `102` 样本）**：桌面基线 `1,086 MiB` → 仅加载 `Classify_Image` 升至 `1,612 MiB`（`+526 MiB`）→ **TensorRT 编译与推理峰值 `2,115 MiB`（`+1,029 MiB`，峰值 GPU 利用率 `86%`，峰值功耗 `194.14 W`）**；测试结束后未在沙箱或 `%LOCALAPPDATA%\MVTec` 发现落盘的 TRT/OV 序列化缓存文件（仅存在 `merlic_directory_agent*.log`）。

#### 图 2：`classify_pills.mvapp` 中 `Classify_Image`（`Processing_Unit=auto`）实机运行界面

![Classify_Image 实机分类结果与耗时](./images/ext_ai2_classify_rtx4080.png)

> 图示为 `classify_pills.mvapp` 默认 `Processing_Unit=auto` 单帧端到端结果（含预处理/可视化开销 **`4.78 ms`**，`Detected Classes = [ginseng-crack...]`，`Confidences = [1.0; 3.465281...]`，`Tool_State=[0; Ok]`）。

---

## 3. 多语言流水线全链路实测（`lupdate.exe → lrelease.exe → Designer → Frontend`）

### 3.1 CLI 工具链与二进制 `.qm` Chunk 逐字节核验 `[观测事实]`

构造最小 `SampleWidget.qml`（`3` 词条，含复数形式 `qsTr("%n defect(s) found", "", 3)`），依次运行随附 `bin\x64-win64\lupdate.exe`（`exit=0`, `3 new`）与 `lrelease.exe`（`exit=0`, `3 finished`），解析标准 Qt `.qm` 魔数 **`3C B8 64 18`** 后的 TLV Chunk 标签并与官方 `widgets_complete_*.qm` 对照：

| `.qm` 文件 | 体积（B） | Chunk 标签序列（`[tag:len]`） | 对照说明 |
| :--- | ---: | :--- | :--- |
| `sample_zh_CN.qm`（CLI 自编） | `272` | `0xA7:5, 0x42:24, 0x69:212` | 无 `0x88`（`3 × 8 = 24` B 哈希表） |
| `sample_de_DE.qm`（CLI 自编） | `358` | `0xA7:5, 0x42:24, 0x69:291, 0x88:2` | 含 `0x88:2` 复数规则段 `NumerusRules` |
| `Frontend@_zh_CN.qm`（Designer 导入生成） | **`809`** | `0xA7:5, 0x42:80, 0x69:693` | **`10 × 8 = 80` B**，精准匹配注入的 `10` 条译文 |
| `Frontend@_de_DE.qm`（Designer 导入生成） | **`846`** | `0xA7:5, 0x42:64, 0x69:739, 0x88:2` | **`8 × 8 = 64` B** + `0x88:2`，匹配注入的 `8` 条译文 |
| `widgets_complete_zh_CN.qm`（官方基线） | `29,262` | `0xA7:5, 0x42:3128, 0x69:26098` | 完全一致 |
| `widgets_complete_de_DE.qm`（官方基线） | `38,117` | `0xA7:5, 0x42:3128, 0x69:34946, 0x88:2` | 完全一致 |

### 3.2 Designer 导出 / 导入内部机制实证（闭环 `G3.4` 未知项） `[观测事实]`

在 `demonstrate_evaluate_expression.mvapp` 沙箱副本 `e3_i18n.mvapp` 中打开内嵌 `MVTec MERLIC Designer`（`Localization → Select Languages...` 对话框中官方 UI 存在拼写瑕疵 **`"Selected Laguages"`**），添加 `zh_CN`、`de_DE` 与非标准语种 **`Afrikaans - South Africa (af)`**：

1. **导出机制实证**：执行 `Localization → Export Translation Files (.ts) → All` 时（若工程未保存会先弹窗提示 `The modified MERLIC Vision App needs to be saved prior to exporting the language files.`）：
   - 短周期轮询直接捕获 Designer **派生外部 `lupdate.exe` 子进程**（观察到 PID **`34720`**、**`36856`**）；
   - `<location>` 路径暴露中间产物机制：Designer 先将合成 QML 落盘至 **`%LOCALAPPDATA%\Temp\MERLIC_<user>\<pid>_merlic\res\mvappContent\`**，再调 `lupdate.exe` 提取 `.ts`；
   - **标准 vs 非标准语种粒度实测差异**：
     - `Frontend@_zh_CN.ts` / `Frontend@_de_DE.ts` / `Frontend@_en_US.ts`：各 **`6,878` B** / **`23` 条消息 / `1` 个上下文（`main`）**；
     - **`Frontend@_af.ts`**（声明 `<TS version="2.1" language="af_ZA">`）：**`31,879` B（`4.63×`） / `100` 条消息 / `4` 个上下文（`CMainWindow`, `MERLICLogin`, `QPlatformTheme`, `main`）**。
2. **导入机制与 `.mvapp` 存储格式实证**：向 `Frontend@_zh_CN.ts` 注入 `10` 条 `[ZH-TEST]` 译文、向 `Frontend@_de_DE.ts` 注入 `8` 条 `[DE-TEST]` 译文后执行 `Localization → Import Translation Files (.ts) ...`：
   - 直接捕获 Designer **派生外部 `lrelease.exe` 子进程**（`zh_CN` PID **`33396`**，`de_DE` PID **`32512`**），将 `.ts` 编译为 `.qm` 写入 `%LOCALAPPDATA%\Temp\MERLIC_<user>\<pid>_merlic\res\mvappContent\languages\`；
   - 保存后解包 `e3_i18n.mvapp` 证实 `.mvapp` ZIP **同时内嵌源 `.ts` 与编译后 `.qm`**（`e3_i18n/Frontend@_zh_CN.qm` `809 B`、`e3_i18n/Frontend@_zh_CN.ts` `6,930 B`），并在 `merlic_program.xml` 写入 `<translations>` 与 `<supportedLanguages>` 节点。
   - **边界观测**：`Frontend@_de_DE.qm`（`846 B`）已编译在 Designer 临时目录，但在自动化逐个导入后未注册进 `e3_i18n.mvapp` `<translations>`（待人工复核多选导入 vs 单文件导入行为）。

#### 图 ④：Designer `.ts` 往返与 `merlic_frontend.exe` 无重启热切时序图

```mermaid
sequenceDiagram
    participant U as Designer 用户
    participant D as MERLIC Designer (merlic_creator.exe)
    participant TMP as Temp/mvappContent
    participant LU as lupdate.exe
    participant LR as lrelease.exe
    participant MV as e3_i18n.mvapp (ZIP)
    participant FE as merlic_frontend.exe (PID 23180)

    U->>D: Export Translation Files (.ts) -> All
    D->>TMP: 生成合成 main.qml (非标准语种另含 CMainWindow/MERLICLogin)
    D->>LU: QProcess 派生 lupdate.exe (PID 34720/36856)
    LU-->>U: 输出 Frontend@_zh_CN.ts (6,878 B) 与 Frontend@_af.ts (31,879 B)
    U->>D: Import Translation Files (.ts) ... (注入 [ZH-TEST] 译文)
    D->>LR: QProcess 派生 lrelease.exe (PID 33396/32512)
    LR-->>TMP: 编译 Frontend@_zh_CN.qm (809 B, 3C B8 64 18)
    D->>MV: 保存 <supportedLanguages> + <translations> (.ts + .qm 双嵌)
    FE->>MV: 连接隔离 merlic_rte.exe (RecipeId=0)
    U->>FE: Settings -> Language -> 简体中文 (zh_CN)
    FE->>FE: QCoreApplication remove/installTranslator (同 PID 无重启热切)
```

### 3.3 `merlic_frontend.exe` 无重启热切换与 REA 运行态画像 `[观测事实]`

启动隔离 `merlic_rte.exe`（`Recipe0=e3_i18n.mrcp`）与 `merlic_frontend.exe --url unix:///C:/ProgramData/MERLIC_<user>/me-me-r4ext-probe`，对 `merlic_frontend.exe`（PID `23180`）采集 **REA `7.2.0` `sample_windows_process`**（`ev_3d997218d9b1bcc274b788a01b28b436dee5704befad0404c5eb23ff46c21d26`）：
- **`152` 个模块**（`0` 第三方）、`52` 线程、`770` 句柄、`20` GDI、`41` USER、Private **`207,740,928` B（`198.1 MiB`）**、Working Set **`202,493,952` B（`193.1 MiB`）**；
- **零 HALCON / AI² / ZMQ DLL 映射**——确认 `merlic_frontend.exe` 为纯 Qt6 + QML/Quick + OpenSSL (`libssl-3-x64`/`libcrypto-3-x64`/`qopensslbackendMVTec`) + D3D11/12 轻量客户端。

在菜单 `Settings → Language → 简体中文 (zh_CN)` 热切换前后，进程 PID **始终为 `23180`（零重启）**，界面变化一目了然：

#### 图 3：热切前 `en_US` 界面（`PID 23180`）

![merlic_frontend 热切前 en_US 界面](./images/ext_i18n_frontend_before.png)

#### 图 4：热切后 `zh_CN` 界面（`PID 23180`，内嵌 `[ZH-TEST]` 译文即时生效）

![merlic_frontend 热切后 zh_CN 界面](./images/ext_i18n_frontend_after.png)

**同屏实证三条规则**：① 菜单栏 `File/Access/Settings/View/Help` → `文件(F)/访问(A)/设置(S)/视图(V)/帮助(H)`（内置 `.qm`）；② 标题、选项卡、表头、底部标签即时切换为 **`[ZH-TEST]`** 译文（内嵌 `Frontend@_zh_CN.qm`）；③ 未翻译的说明文本框优雅回退英文源串，而 Creator 透传的动态结果（`red`、`even`、`odd`、`4.00`、`3.00`、`0.91`、`car_fuse_01.png`）保持原值不变。

---

## 4. 新增截图与证据包哈希索引 `[观测事实]`

| 产物 | 字节数 | SHA-256 |
| :--- | ---: | :--- |
| `通用/images/ext_ddh_fifo_smoothing.png` | `91,541` | `fcf9045b416161a86245a981a6be64c31a461dbbbada9f7a20e3082f00cc10aa` |
| `通用/images/ext_ai2_classify_rtx4080.png` | `489,281` | `f6acd6fb9991039ed553faaa9a9d0cb0aea7224f1bdf4a065aaa904e49ae93ff` |
| `通用/images/ext_i18n_frontend_before.png` | `251,452` | `d58a427d2a1072c00e64b2147c242be99d57624f54fa84ef094d121036bff97c` |
| `通用/images/ext_i18n_frontend_after.png` | `261,294` | `fa8c9a55a1a257ec525cb1b47d97904ccd1d95b4f4456275ae315a7e7e59c317` |
| `merlic_26_10_rea_bundle_v72_ext.json`（离线备份，不入 Git） | `5,795,672` | `e337a66c85832edd77f4bf7ff65e72d05ff81142db840b8cd415166933cfea1c` |
