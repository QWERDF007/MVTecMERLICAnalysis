# GPU 显示探测、电源提示与深度学习 AI² 推理基础设施深度解析（G4.2）

> **专题编号**：`G4.2`（阶段 6）｜**分析基线**：`D:\wt\MVTec\MERLIC-26.10`（`halcondl.dll` / `hAI2*` 3 件套 / `thirdparty\cuda12_8\` / `thirdparty\openvino\` / `tools\.internal\dl\*.hdpl`）  
> **边界声明**：本文仅做静态 PE 导出/导入/熵值、SBOM、明文契约与 `.hdpl` 结构核查；`thirdparty\cuda12_8\` 与 `thirdparty\openvino\` 商业 DLL 仅盘点清单、SBOM 版本与 AI² 适配边界，不做第三方二进制深度逆向；DRM/许可/AxProtector/签名校验继续排除在范围外；本机无原生反编译引擎，`<xb>` 加密段不作解密。

---

## 0. 取证索引与证据分级

| 证据层 | 目标与 Evidence ID / 来源 | 核心结论 `[观测事实]` |
| :--- | :--- | :--- |
| **宿主 GPU / 电源探测** | `merlic_creator.exe` 导入 `ev_edecf7c273c4aef4c9e37aaddf737214633bf2ad0103f8f288b0503ed74abe02`（阶段 1）<br>`merlic_collect_support_information.exe` 导入 `ev_756386fd18712d1e0b952755c3182133c738ccfeab19d337a376078c54b90f95`（阶段 2） | `creator` 静态导入 `dxgi.dll::CreateDXGIFactory`（1 项）；`collect_support_information` 静态导入 `POWRPROF.dll::PowerReadFriendlyName`（1 项） |
| **DL 算子层底座** | `bin\x64-win64\halcondl.dll`（`61,769,592` B）<br>熵 `ev_62c5318f0539d1220cf7fe7bf248b493b05cb2fd19d80a27a118e550c95ad53a`（summary `ev_ea1194cb8c48bb7341b5f9a8622166cb7d9aea55cc7f88c9e539da09f46f8a14`）<br>导入 `ev_0d40c19a3be2496c1a84721f3115e5bef0acf9336a0dbcdaa1d87814d8b3c020`（阶段 5） | 未加壳（熵 `6.1177`）；仅静态导入 `4` 个 DLL：`halcon.dll`（`570` 项，含 `fp_cudnnCTCLoss`）、`libiomp5md.dll`（`18`）、`WS2_32.dll`（`4`）、`KERNEL32.dll`（`119`） |
| **AI² OpenVINO 桥接** | `bin\x64-win64\hAI2ibOpenVINOLoader.dll`（`258,424` B, sha `b3938a28ed98f45a...`）<br>导出 `ev_4b7cfb723fddc39730f3d8b246f9415f1b7ce0228552b0e938604e61bc4b6042`<br>熵 summary `ev_7cfc6eb77641ebfc538c0b845e1c5bc517d889e47e5740e56783806988b11649`（parent `ev_2035ad9513ef1432848ec3afc024b2a5ea044ecbef9684242e53da5f61fd4e85`）<br>导入 `ev_15ad7863f01c9090fae979017192d013ad2d3cedbf8b64dbc69fc6747b84544a` | 未加壳（熵 `6.2024`，0 高熵段）；导出 C ABI `HAI2GetAPIVersion`、`HAI2Init` 与 `?DelayLoadOpenVINOForTester@@YA?AW4HAI2StatusT@@XZ`；**延迟加载 `hAI2OpenVINO.dll`（2 函数）** |
| **AI² OpenVINO 实现** | `bin\x64-win64\hAI2OpenVINO.dll`（`3,561,336` B, sha `72cf80337dda3e47...`）<br>导出 `ev_c40f38e46c90695588d5ef343131d5e0c3681a6855329a931b91e93d322d278c`<br>熵 summary `ev_2e47c9c350eea4de2b03232b1547628d846224a12bdd1c96da4d5471046fa2af`（parent `ev_5450e99de9f271c02eb54828ecd84a5ecb5024a166e4fcbf0c0dfaa339dbc248`）<br>导入 `ev_d91a87b32f84ac43a43b33029b29fd147235b4ee72f3d01f03a08d2dd359dff7` | 未加壳（熵 `6.454`，末尾 `22,392` B 高熵段）；仅导出 C++ 修饰符号 `?GetAPIVersion@@YA_KXZ`、`?Init@@YA?AW4HAI2StatusT@@PEAUHAI2Plugin@@PEAUHAI2CallbackFuncs@@@Z`；**静态导入 `openvino.dll`（82 函数）** |
| **AI² TensorRT 插件** | `bin\x64-win64\hAI2ibTensorRT.dll`（`3,742,072` B, sha `60b12b6202e6d8d2...`）<br>导出 `ev_f348e50e62ce72131da9ca814d1a38a164f3ec8f6a5eecf1b5cc04a9d80c042f`<br>熵 summary `ev_effc9b82bb8c9d591dcb5535a774f85b23459264a28e0a3d671d41496f405301`（parent `ev_02c69ce3923e06c7244c396abad61b1f5ddc1695d7fca9a6f380df0ddff1cd8b`）<br>导入 `ev_5395e312beb7ad06ffff478296bcd2cd0cf33f80dd7b049f6d2329ff492508c5` | 未加壳（熵 `6.4684`，末尾 `6,520` B 高熵段）；直接导出 C ABI `HAI2GetAPIVersion`、`HAI2Init`；常规导入仅 `KERNEL32.dll`（114）；**延迟加载 `nvinfer_10.dll`（2）、`nvonnxparser_10.dll`（1）、`cudart64_12.dll`（15）** |
| **明文工具库与配置** | `tools\.internal\dl\*.hdpl`（6 文件 / `223` 过程）、`thirdparty\openvino\plugins.xml`、`sboms\x64-win64\*.spdx.json`、`help\manual\zh-cn\Content\Tool_reference\ai2_interface.html` | `dl\*.hdpl` 全明文（`xb=0`）；`plugins.xml` 声明 `CPU`、`GPU`、`NPU`；SBOM 揭示 CUDA `12.8.1`、cuDNN `9.10.2.21`、TensorRT `10.12.0.36-12.9`、OpenVINO `2024.1.0` |

---

## 1. 分层架构总图

```mermaid
flowchart TB
  subgraph Host["宿主层（MERLIC Creator / RTE / 诊断工具）"]
    CRE["merlic_creator.exe\ndxgi.dll::CreateDXGIFactory"]
    CSI["merlic_collect_support_information.exe\nPOWRPROF.dll::PowerReadFriendlyName"]
    INI["MERLIC5.ini [General]\nHalconDisableCudnnOptimization=true"]
  end
  subgraph Tools["深度学习工具层（7 工具: T6 6 + Deep OCR 1）"]
    T6["Classify / Detect_Anomalies / GC / Find_Objects / Segment / Count_DL"]
    DOCR["Read_Text_And_Numbers_With_Deep_Learning"]
  end
  subgraph HDPL["HDevelop 共享库层"]
    TS["ToolShares.hdpl (xb=True)\nMeShares_Processing_Unit_* (5)\nMeShares_HandleOptimizedModel (1)"]
    DLLIB["tools/.internal/dl/*.hdpl (223 全明文过程)"]
  end
  subgraph Engine["HALCON DL 算子与 AI² 插件层"]
    HDL["halcondl.dll (熵 6.1177)\nimports: halcon.dll(570), libiomp5md(18)"]
    OVL["hAI2ibOpenVINOLoader.dll\n(C ABI, delay-load 2)"]
    OV["hAI2OpenVINO.dll\n(C++ ABI, static openvino 82)"]
    TRT["hAI2ibTensorRT.dll\n(C ABI, delay-load TRT/CUDA)"]
  end
  subgraph TP["thirdparty 运行时层"]
    CU["cuda12_8/ (17 DLL, ~4.15 GB)\nCUDA 12.8.1 / cuDNN 9.10.2.21 / TRT 10.12.0.36-12.9"]
    OVTP["openvino/ (7 DLL + plugins.xml, ~79.5 MB)\nOpenVINO 2024.1.0 (CPU/GPU/NPU)"]
  end
  CRE --> INI
  Tools --> TS --> HDL
  Tools --> DLLIB --> HDL
  HDL -.动态加载/插件接口.-> OVL -.delay-load.-> OV --> OVTP
  HDL -.动态加载/插件接口.-> TRT -.delay-load.-> CU
```

---

## 2. 宿主层 GPU 显示探测、电源提示与 cuDNN 开关

1. **DXGI 适配器探测 `[观测事实]`**：`merlic_creator.exe`（导入证据 `ev_edecf7c2...`）静态导入 `dxgi.dll::CreateDXGIFactory`（仅 1 函数，hint `3`）。结合阶段 1 实机日志观察（D3D11 枚举 `RTX 4080`），`[机制级推断]` 该导入服务于 Qt/图形渲染与宿主显示后端（Direct3D/DXGI）适配器枚举，而非 AI² 推理插件直接调度入口。
2. **电源方案可读名称探测 `[观测事实]`**：`merlic_collect_support_information.exe`（导入证据 `ev_756386fd...`）静态导入 `POWRPROF.dll::PowerReadFriendlyName`（仅 1 函数），用于诊断支持包采集当前系统电源计划名称（同时配合 `SETUPAPI.dll`、`IPHLPAPI.DLL`、`PSAPI.DLL`，详见 [消息系统、错误处理与日志轮转机制深度解析.md](./消息系统、错误处理与日志轮转机制深度解析.md)）。
   - `[未知项]` 本次未在 `merlic_creator.exe` 或 `merlic_rte.exe` 标准导入表中看到 `PowerSetActiveScheme` / `PowerGetActiveScheme`，无法从静态表判定 Creator/RTE 运行期是否通过动态 `GetProcAddress` 查询电源提示。
3. **cuDNN 动态优化开关 `[观测事实]`**：据 [全局设定、INI配置、主题与国际化机制深度解析.md](./全局设定、INI配置、主题与国际化机制深度解析.md) 与官方手册，`MERLIC5.ini` 的 `[General]` 段暴露 **`HalconDisableCudnnOptimization=true`**（默认关闭额外 cuDNN 动态优化）。`halcondl.dll` 静态导入 `halcon.dll`（`570` 函数）中可见 `fp_cudnnCTCLoss` 等 cuDNN 相关入口（阶段 5 `ev_0d40c19a...`）。
4. **`Processing_Unit="auto"` 选择策略 `[观测事实]`**：根据 `ai2_interface.html` 与 6 份工具手册，默认 `auto` 会优先选择**至少具有 4 GB 可用显存的 GPU**；无满足条件的 GPU 时自动回退至 CPU。若手动选择 `TensorRT(TM)` 或 `OpenVINO(TM)` 前缀设备：
   - 触发深度学习模型优化后，代表模型参数的相关工具参数会在内部锁定为只读；如需修改须先切回非 AI 加速处理单元。
   - 仅当使用 **Intel Movidius VPU（HDDL / MYRIAD）** 时，手册要求额外安装 Intel Distribution of OpenVINO toolkit 并通过 `setupvars.bat` 启动 MERLIC；而 OpenVINO `CPU`/`GPU`/`NPU` 与 NVIDIA TensorRT GPU（要求计算能力 **>= 7.5**）随安装包开箱即用。

---

## 3. AI²（Artificial Intelligence Acceleration）三插件零开销延迟加载架构

### 3.1 `hAI2*` 三件套对比 `[观测事实]`

| 属性 | `hAI2ibOpenVINOLoader.dll` | `hAI2OpenVINO.dll` | `hAI2ibTensorRT.dll` |
| :--- | :--- | :--- | :--- |
| 文件大小 / SHA-256 前缀 | `258,424` B / `b3938a28ed98f45a...` | `3,561,336` B / `72cf80337dda3e47...` | `3,742,072` B / `60b12b6202e6d8d2...` |
| 文件熵值 / 高熵块 | `6.2024`（无） | `6.454`（末尾 `22,392` B） | `6.4684`（末尾 `6,520` B） |
| imphash | `0156864175c7c0f9528631a37798fefd` | `87899e384f5d9a13fc3a2c318527b59a` | `59f7a1a8443de0f4ff8cc4bab38f5125` |
| 导出 ABI 与符号 | **C ABI**：`HAI2GetAPIVersion`、`HAI2Init`；另含 C++ `?DelayLoadOpenVINOForTester@@YA?AW4HAI2StatusT@@XZ` | **C++ 修饰导出**：`?GetAPIVersion@@YA_KXZ`、`?Init@@YA?AW4HAI2StatusT@@PEAUHAI2Plugin@@PEAUHAI2CallbackFuncs@@@Z` | **C ABI**：`HAI2GetAPIVersion`、`HAI2Init` |
| 常规静态导入 | 常规运行时依赖（不含 `openvino.dll`） | **直接静态导入 `openvino.dll`（82 函数）** | 仅 `KERNEL32.dll`（114 函数） |
| **delay-load 延迟加载** | **`hAI2OpenVINO.dll`（2 函数）** | 无 | **`nvinfer_10.dll`（2）、`nvonnxparser_10.dll`（1）、`cudart64_12.dll`（15）** |

**设计意图解读 `[机制级推断]`**：
- **为何 OpenVINO 需要双 DLL 桥接而 TensorRT 单 DLL 即可？** `hAI2OpenVINO.dll` **静态绑定** `openvino.dll`（82 符号），若 HALCON 在插件枚举阶段直接 `LoadLibrary` 它，就会无条件拉起 `openvino.dll` 及其前端/TBB 依赖；因此 MVTec 引入轻量 `hAI2ibOpenVINOLoader.dll`（258 KB）提供统一 C ABI（`HAI2GetAPIVersion`/`HAI2Init`），把对 `hAI2OpenVINO.dll` 的加载推迟到 delay-load 触发时，并留出 `DelayLoadOpenVINOForTester` 供测试验证。
- 相对地，`hAI2ibTensorRT.dll` 自身常规导入仅 `KERNEL32.dll`，把 `nvinfer_10.dll`、`nvonnxparser_10.dll` 与 `cudart64_12.dll` 全部放入 PE delay-load 表，无需额外 Loader DLL 即可在无 NVIDIA 驱动/GPU 的机器上安全枚举而不触发缺库崩溃。

### 3.2 `ToolShares.hdpl` 中的 AI² 共享钩子 `[观测事实]`

从 `tools\.internal\ToolShares.hdpl` 提取的 `6` 个深度学习处理单元共享过程（`xb=True`，仅签名明文）：

| 过程名 | 输入参数 `ic` | 输出参数 `oc` |
| :--- | :--- | :--- |
| `MeShares_HandleOptimizedModel` | `ToolHandle`, `DLModelHandle`, `Processing_Unit` | `Processing_Unit_Out`, `DLModelHandle_Out` |
| `MeShares_Processing_Unit_GetAvailableProcessingUnits` | （无） | `Available_Processing_Units`, `Processing_Unit_Handles` |
| `MeShares_Processing_Unit_GetCurrent` | `DLModelHandle` | `Current_Processing_Unit`, `Current_Precision_Data_Type` |
| `MeShares_Processing_Unit_GetPrecisions` | `DLModelHandle`, `Selected_Processing_Unit`, `Selected_Precision` | `Current_Precision`, `Available_Precisions` |
| `MeShares_Processing_Unit_OptimizeModel` | `ToolHandle`, `Processing_Unit`, `Precision`, `DLModelHandle` | `DLModelHandle_Out` |
| `MeShares_Processing_Unit_Set` | `ToolHandle`, `Processing_Unit`, `DLModelHandle` | `Processing_Unit_Out`, `DLModelHandle_Out` |

> 详情与其余 58 个共享过程见 [内部HDPL共享库、序列化与远程调试协议深度解析.md](./内部HDPL共享库、序列化与远程调试协议深度解析.md)。

---

## 4. `thirdparty\` 推理运行时与 SBOM 清单 `[观测事实]`

### 4.1 `bin\x64-win64\thirdparty\cuda12_8\`（共 **`17`** 个 DLL，约 `4.15 GB`）

| 文件名 | 大小（Bytes） | 归属角色 |
| :--- | ---: | :--- |
| `nvinfer_builder_resource_10.dll` | `1,791,236,128` | TensorRT 引擎构建资源（体积最大，约 `1.67 GiB`） |
| `cublasLt64_12.dll` | `674,667,520` | CUDA cuBLASLt 矩阵乘内核 |
| `cudnn_engines_precompiled64_9.dll` | `513,926,688` | cuDNN 预编译引擎 |
| `nvinfer_10.dll` | `471,953,952` | TensorRT 10 核心推理运行时（`hAI2ibTensorRT.dll` delay-load） |
| `cudnn_adv64_9.dll` | `282,445,872` | cuDNN 高级算子 |
| `cudnn_ops64_9.dll` | `126,508,576` | cuDNN 基础算子 |
| `cublas64_12.dll` | `113,716,224` | CUDA cuBLAS |
| `nvrtc64_120_0.dll` | `86,728,192` | CUDA NVRTC 运行时编译 |
| `cudnn_heuristic64_9.dll` | `56,823,328` | cuDNN 启发式算法选择 |
| `nvinfer_plugin_10.dll` | `52,735,520` | TensorRT 内置插件 |
| `cudnn_engines_runtime_compiled64_9.dll` | `20,201,008` | cuDNN 运行时编译引擎 |
| `nvrtc-builtins64_128.dll` | `6,356,480` | NVRTC 内建函数库 |
| `cudnn_cnn64_9.dll` | `4,618,272` | cuDNN CNN 算子 |
| `nvonnxparser_10.dll` | `2,960,928` | TensorRT ONNX 解析器（`hAI2ibTensorRT.dll` delay-load） |
| `cudnn_graph64_9.dll` | `2,420,256` | cuDNN 图融合接口 |
| `cudart64_12.dll` | `573,952` | CUDA Runtime（`hAI2ibTensorRT.dll` delay-load） |
| `cudnn64_9.dll` | `266,288` | cuDNN 入口分发库 |

### 4.2 `bin\x64-win64\thirdparty\openvino\`（共 `7` DLL + `plugins.xml`，约 `79.5 MB`）

| 文件名 | 大小（Bytes） | 归属角色 |
| :--- | ---: | :--- |
| `openvino_intel_cpu_plugin.dll` | `37,264,896` | Intel CPU 推理插件 |
| `openvino_intel_gpu_plugin.dll` | `24,689,664` | Intel GPU 推理插件 |
| `openvino.dll` | `12,564,992` | OpenVINO 核心运行时（`hAI2OpenVINO.dll` 静态导入 82 符号） |
| `openvino_onnx_frontend.dll` | `3,677,696` | ONNX 模型前端 |
| `openvino_intel_npu_plugin.dll` | `671,744` | Intel NPU 推理插件 |
| `openvino_ir_frontend.dll` | `424,960` | OpenVINO IR 前端 |
| `tbb12.dll` | `186,888` | Intel oneTBB 线程调度库 |
| `plugins.xml` | `311` | 插件注册清单（显式声明 **`CPU` / `GPU` / `NPU`** 3 插件） |

`plugins.xml` 原文（全量 `311` B）：
```xml
<ie>
    <plugins>
        <plugin name="CPU" location="openvino_intel_cpu_plugin.dll">
        </plugin>
        <plugin name="GPU" location="openvino_intel_gpu_plugin.dll">
        </plugin>
        <plugin name="NPU" location="openvino_intel_npu_plugin.dll">
        </plugin>
    </plugins>
</ie>
```

> **注**：手册 `ai2_interface.html` 仍提及 Intel Movidius VPU（HDDL / MYRIAD 插件），但 `thirdparty\openvino\` 内未随附 HDDL/MYRIAD 插件 DLL，仅声明 `CPU`、`GPU`、`NPU`；VPU 依赖用户另装 OpenVINO toolkit 并经 `setupvars.bat` 注入环境变量。

### 4.3 对应 SPDX SBOM 版本核对（`sboms\x64-win64\*.spdx.json`）

| SBOM 文件 | `name` / 主包版本 | 关键传递组件 |
| :--- | :--- | :--- |
| `hAI2ibTensorRT.dll.spdx.json`（12 包） | `tensorrt` | `CUDA@12.8.1`（`LicenseRef-NVIDIA-CUDA`）、`TensorRT@10.12.0.36-12.9`、`ONNX@1.16.2`（`Apache-2.0`）、`protobuf@3.21.12`、`fmt@12.1.0`（`MIT`） |
| `hAI2OpenVINO.dll.spdx.json`（7 包） | `openvino_plugin` | `OpenVINO@2024.1.0`、`ONNX@1.16.2`（`Apache-2.0`）、`protobuf@3.21.12`、`fmt@12.1.0`（`MIT`）、`tbb12` |
| `nvinfer_10.dll.spdx.json`（1 包） | `tensorrt-10.12.0.36-12.9` | `TensorRT@10.12.0.36-12.9` *(注：构建标签带 `-12.9`，随包部署于 `cuda12_8\` 目录)* |
| `openvino.dll.spdx.json`（1 包） | `openvino-2024.1.0` | `OpenVINO@2024.1.0` |
| `cublas64_12.dll.spdx.json` / `cudart64_12.dll.spdx.json`（各 1 包） | `cudasdk-12.8.1` | `CUDA@12.8.1` |
| `cudnn64_9.dll.spdx.json`（1 包） | `cudnn-9.10.2.21` | `cuDNN@9.10.2.21` |

---

## 5. `tools\.internal\dl\*.hdpl` 全明文 HALCON DL 过程库（`223` 过程） `[观测事实]`

与加密的 `ToolShares.hdpl` 不同，`tools\.internal\dl\` 下的 **6 份 `.hdpl` 全部为明文（`xb=0`）**，总计 `2,034,788` B / **`223` 个过程**（源自 MVTec HALCON 标准 DL 程序库）：

| 文件名 | 体积（B） | 过程数 | 核心职责与代表过程 |
| :--- | ---: | :---: | :--- |
| `dl_anomaly_postprocessing.hdpl` | `10,019` | `5` | 异常检测后处理与区域字符串序列化：`get_dl_anomaly_postprocess_params_from_model`、`postprocess_dl_anomaly_results`、`write_dl_anomaly_postprocess_params_to_model`、`convert_region_to_string` / `convert_string_to_region` |
| `dl_dataset.hdpl` | `312,649` | `40` | 分类/分割/异常/OCR/COCO/OOD/3D 数据集读取、采样与切分：`read_dl_dataset_*`、`create_dl_dataset_*_samples`、`add_dl_out_of_distribution_data`、`split_dl_dataset` |
| `dl_evaluation.hdpl` | `430,247` | `38` | 模型评估、阈值计算、Top-K 与热图：`evaluate_dl_model`、`compute_dl_anomaly_thresholds`、`threshold_dl_anomaly_results`、`compute_top_k_error`、`gen_dl_model_classification_heatmap`、`calculate_ood_detection_measures` |
| `dl_preprocessing.hdpl` | `348,339` | `51` | 预处理参数创建、检查与数据增强：`create_dl_preprocess_param`、`create_dl_preprocess_param_from_model`、`preprocess_dl_samples`、`preprocess_dl_model_anomaly`、`augment_dl_samples` |
| `dl_training.hdpl` | `253,712` | `26` | 统一训练循环、断点续训、异常分位数与 GC 特征归一化：`train_dl_model`、`create_dl_train_param`、`calculate_dl_anomaly_quantiles`、`normalize_dl_gc_anomaly_features`、`normalize_dl_gc_anomaly_scores` |
| `dl_visualization.hdpl` | `679,932` | `63` | 混淆矩阵、直方图、异常/分割/检测可视化与色表：`add_colormap_to_image`、`dev_display_*`、`get_confidence_image`、`gen_tiled_classification_image_result` |

> **与 `T6` 六工具的对应关系 `[机制级推断]`**：`Detect_Anomalies_in_the_Global_Context` 的 `Use_Internal_Data_of_Model` 机制直接对应 `dl_anomaly_postprocessing.hdpl` 的 `get_dl_anomaly_postprocess_params_from_model` / `postprocess_dl_anomaly_results`；`Detect_Anomalies_ComputeThresholds` 对应 `dl_evaluation.hdpl::compute_dl_anomaly_thresholds`；`Classify_Image` 热图与 Top-K 对应 `gen_dl_model_classification_heatmap` / `compute_top_k_error`；`Segment_Image_Pixel_Precisely_CreatePreprocessParam` 对应 `dl_preprocessing.hdpl::create_dl_preprocess_param_from_model` / `create_dl_preprocess_param`。由于 6 个 `.mvtool` 过程体均为 `<xb>` 加密，具体调用行号保持 `[未知项]`。

---

## 6. 诚实边界与运行期实测回填

- **`[观测事实]`（`EXT.AI2` 实机补测）**：已在 **RTX 4080 + Intel UHD 770 + i7-12700K** 主机完成 `5` 设备枚举、`25` 帧稳态基准、显存监控与 REA `7.2.0` `sample_windows_process`（`ev_9b10cef7...`）：仅加载 `classify_pills.mvapp`（`auto`）即触发全部 **`25` 个 AI²/DL DLL 提前映射**（Private 增至 `4.24 GiB`，`nvinfer_builder_resource_10.dll` 占 `1.67 GiB`）；`TensorRT float16` 在 `pill_classifier.hdl` / `segment_pill_defects.hdl` 分别达到 **`0.332 ms`（`8.30×`）** 与 **`1.401 ms`（`58.06×`）**（峰值 VRAM `2,115 MiB`），原生 CUDA GPU 不支持 `float16`（`#1302`）。完整表格与图表见 [运行期边界_AI2后端实测与多语言流水线深度解析.md](./运行期边界_AI2后端实测与多语言流水线深度解析.md)。
- `[未知项]` 本机无原生反编译引擎，且 `halcondl.dll`/`hAI2*` 未做动态插桩，因此 `HAI2Plugin` / `HAI2CallbackFuncs` 结构体精确字段布局、`nvinfer_10.dll` 中 `10.12.0.36-12.9` 与目录名 `cuda12_8` 的构建兼容细节、以及 `merlic_creator.exe` 运行期是否动态查询电源方案均未观测。
- `[未知项]` 仍未在本机实测 Intel NPU / Movidius VPU `setupvars.bat` 路径与 TensorRT `int8` 校准量化。
- `[观测事实]` AI² 覆盖的 **7 个深度学习工具**为 `T6` 全部 6 工具 + `T5` 的 `Read_Text_And_Numbers_With_Deep_Learning`（详见 [深度学习AI族工具总览与HDLMODEL模型体系专题解析.md](../工具/处理/深度学习AI/深度学习AI族工具总览与HDLMODEL模型体系专题解析.md) 与 [OCR双工具对比与模型格式专题解析.md](../工具/处理/读取/OCR双工具对比与模型格式专题解析.md)）。
