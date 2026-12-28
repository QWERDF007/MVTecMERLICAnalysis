# OCR 双工具对比与模型格式专题解析（`T5` 字符识别子族 & `G4.2` 衔接桥）

> **对比工具**：[Read_Text_And_Numbers（经典分割 + MLP/CNN OCR）](./读取文本和数字/Read_Text_And_Numbers.md) vs [Read_Text_And_Numbers_With_Deep_Learning（端到端 Deep OCR）](./使用深度学习读取文本和数字/Read_Text_And_Numbers_With_Deep_Learning.md)  
> **同批次读码总览**：[读取族一维码与二维码总览专题解析](./读取族一维码与二维码总览专题解析.md)

---

## 1. 架构与能力全方位对比 `[观测事实]`

| 对比维度 | `Read_Text_And_Numbers`（`15` 过程） | `Read_Text_And_Numbers_With_Deep_Learning`（`12` 过程） |
| :--- | :--- | :--- |
| **过程分布** | `7` public + `8` local | `12` public + `0` local（**无 `_Finalize` / `_Train*` / `_MouseClicked`**） |
| **定位/分割阶段** | 传统 `HTextModel`（`find_text`），强依赖 `Character_Width/Height`、`Stroke_Width`、`Size_Tolerance`、`Dot_Print`（要求 ≥2 字符、左→右） | 深度学习检测网络（`pretrained_deep_ocr_detection*.hdl`），任意位置/方向/字数，`Width/Height` 须为 `32` 的倍数，可选 `Detection_Tiling` |
| **识别阶段** | 单字符分类器（默认 `UniversalDeepLearning.occ` `OCRCNN`，或 3 款传统 `.omc` `HMLPOCRF`） | 单词级序列识别网络（`pretrained_deep_ocr_recognition*.hdl`，高缩放至 `32 px` 右侧补 `0`，配 CTC 类损失推理） |
| **交互与热力图** | `easyTouch` / `easyTouch+` 自动估算字宽高与笔画宽度 | 无点击学参；悬停与 `Displayed_Image` 渲染 `character detection` / `word connection` 热力图 |
| **AI² 硬件加速** | 无设备/精度选择端口 | 独立控制 `Processing_Unit_*` 与 `Precision_*`（`float32`/`float16`，`TensorRT(TM)`/`OpenVINO(TM)`） |
| **字符编码 (`Encoding`)** | `56` 项枚举（默认 `UTF-8`） | 无 `Encoding` 参数（由 `.hdl` 识别模型词汇表决定） |
| **结构化过滤** | `Text_Structure` + `Text_Separators` + `Failed_Processing` | 无内置分隔符剥离 |
| **典型耗时样本** | `DotPrint.omc`: `68.92 ms`（`lot_number`）<br>`UniversalDeepLearning.occ`: **`4.45 ms`**（`3d_height_images`） | `detection_compact + recognition`: **`13.66 ms`**（本机实测，XML `34.29 ms` on GTX 1080 Ti） |

---

## 2. `8` 份本地模型资产盘点与文件魔数 `[观测事实]`

| 相对路径（`D:\wt\MVTec\MERLIC-26.10\`） | 字节大小 | SHA-256 前缀 | 头部魔数 / 结构标识 | 使用工具 |
| :--- | :---: | :---: | :--- | :--- |
| `ocr\DotPrint.omc` | `273,109` B | `9f574346b7fcc93a` | **`HMLPOCRF`**（v2） | `Read_Text_And_Numbers` |
| `ocr\Industrial.omc` | `202,347` B | `7901abb48ea30362` | **`HMLPOCRF`**（v2） | `Read_Text_And_Numbers` |
| `ocr\Universal.omc` | `785,104` B | `95ba447252605fef` | **`HMLPOCRF`**（v1） | `Read_Text_And_Numbers` |
| `ocr\UniversalDeepLearning.occ` | `1,870,218` B | `4338a718fb85762c` | **`OCRCNN`**（`UniversalV1.2Rej.trf`） | `Read_Text_And_Numbers`（默认） |
| `dl\pretrained_deep_ocr_detection_compact.hdl` | `9,644,722` B | `97e4c281a79ba424` | **`HDLMODEL`**（`00 02 00 01 00 02 00 06`） | Deep OCR（示例实测） |
| `dl\pretrained_deep_ocr_detection.hdl` | `37,013,874` B | `e91b045f5e37701e` | **`HDLMODEL`**（`00 02 00 01 00 02 00 06`） | Deep OCR（默认） |
| `dl\pretrained_deep_ocr_recognition_compact.hdl` | `9,996,008` B | `7608715124b144b1` | **`HDLMODEL`**（`00 02 00 01 00 02 00 07`） | Deep OCR（轻量可选） |
| `dl\pretrained_deep_ocr_recognition.hdl` | `34,301,869` B | `273f4ac1b55e2ee5` | **`HDLMODEL`**（`00 02 00 01 00 02 00 07`） | Deep OCR（默认 / 示例实测） |

> **关键观察（已随阶段 `A3` 24 字节头核验修正） `[观测事实]`**：`detection` 两组 `.hdl` 的头部 bytes `8..19` 为 **`00 02 00 01 00 02 00 06 / 00 02 00 07`**（容器版本 `0x06`、子任务码 `0x07`），而 `recognition` 两组采用独立容器 **`00 02 00 01 00 02 00 07 / 00 00 00 00`**；`UniversalDeepLearning.occ` 内嵌 `UniversalV1.2Rej.trf` 训练文件标识（含 Reject 拒识类）。另 `A4` 核实 `Read_Text_And_Numbers_With_Deep_Learning` 的中文手册误将 `recognition` 写作 `reading`，且 `.qm` 混用 `- 检测` 与 `– 读取`。

---

## 3. 运行时依赖边界与阶段 6（`G4.2`）衔接 `[观测事实]`

- **REA `halcondl.dll` 静态边界**（`61,769,592` B，SHA-256 `e63c6cf80b99ed9d...`，熵 **`6.1177`** 未加壳，`ev_ea1194cb...` / `ev_0d40c19a...`）：
  - **仅静态导入 `4` 个 DLL**：`halcon.dll`（`570` 项，含 **`fp_cudnnCTCLoss`**、`fp_cudnnSoftmaxBackward`、`fp_cuMemcpy` 等函数指针跳板）、`libiomp5md.dll`（`18` 项 OpenMP）、`WS2_32.dll`（`4` 项序号导入）、`KERNEL32.dll`（`119` 项）。
  - **不直接静态导入** `hAI2ibTensorRT.dll`、`hAI2OpenVINO.dll`、`hAI2ibOpenVINOLoader.dll`、`thirdparty\cuda12_8\*` 或 `thirdparty\openvino\*`。
- **`[机制级推断]` 与后续衔接**：`halcondl.dll` 通过 `halcon.dll` 提供的 `fp_cu*` 函数指针表和按需动态加载（`LoadLibrary`）挂载 AI² 加速后端；完整的 AI² 插件导出协议、OpenVINO/TensorRT 运行库清单及 6 个深度学习 AI 工具（`T6`）将在 **阶段 6（`G4.2` + `T6`）** 集中逆向剖析。
- **`[未知项]`**：`HMLPOCRF`、`OCRCNN` 与 `HDLMODEL` 内部权重编码格式未逆向解码（不在本阶段范围）。
