# 深度学习 AI 族工具总览与 HDLMODEL 模型体系专题解析（`T6`）

> **涵盖工具**：`T6` 全部 **`6`** 工具 / **`43`** 过程（`xb=43`，`halcon=26.05.0.1`）｜另关联 `T5` 的 `Read_Text_And_Numbers_With_Deep_Learning`（合计 `7` 个 AI² 兼容工具）  
> **基础设施底座**：[GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md](../../../通用/GPU显示探测、电源提示与深度学习AI2推理基础设施深度解析.md)（`G4.2`）

---

## 1. `T6` 六工具全景对比矩阵 `[观测事实]`

| 工具名（中文） | `.mvtool` 大小 | 过程 / `<xb>` | 训练模式 / `_Save`/`_Load` | 特殊钩子 | 示例命中 / `37` | 典型模型格式 | 独立文档 |
| :--- | :---: | :---: | :---: | :--- | :---: | :--- | :--- |
| `Classify_Image`（分类图像） | `20,453` B | `5 / 5` | 否（外部 `.hdl`） | `select_k_top_results` | `2/37` | `HDLMODEL` (`00 02 00 03`) | [Classify_Image.md](./分类图像/Classify_Image.md) |
| `Detect_Anomalies`（检测异常） | `42,184` B | `11 / 11` | **是**（含 `_Save`/`_Load`） | `_ComputeThresholds`、`_DrawHeatmap`、`_Train*` | `2/37` | `HDLMODEL` (`00 01/02 00 05`) + `HTUP` | [Detect_Anomalies.md](./检测异常/Detect_Anomalies.md) |
| `Detect_Anomalies_in_the_Global_Context`（在全局上下文中检测异常） | `29,680` B | `6 / 6` | 否（外部 `.hdl`） | `_Read_MetaData_From_Model`、**冗余 `select_k_top_results`** | `1/37` | `HDLMODEL` (`00 02 00 08`) | [Detect_Anomalies_in_the_Global_Context.md](./在全局上下文中检测异常/Detect_Anomalies_in_the_Global_Context.md) |
| `Find_Objects`（查找对象） | `22,545` B | `4 / 4` | 否（外部 `.hdl`） | 无（最精简 4 过程骨架） | `2/37` | `HDLMODEL` (`00 02 00 01`) | [Find_Objects.md](./查找对象/Find_Objects.md) |
| `Segment_Image_Pixel_Precisely`（以像素精度划分图像） | `23,451` B | `6 / 6` | 否（外部 `.hdl`） | `_CreatePreprocessParam`、`_MouseMoved`（无 `_MouseClicked`） | `1/37` | `HDLMODEL` (`00 02 00 02`) | [Segment_Image_Pixel_Precisely.md](./以像素精度划分图像/Segment_Image_Pixel_Precisely.md) |
| `Count_With_Deep_Learning`（通过深度学习计数） | `38,589` B | `11 / 11` | **是**（含 `_Save`/`_Load`） | **`_OptimizeModel`**、**`_Processing_Unit_Set`**、`_Train*` | `1/37` | **`HDLCOUNT`**（双份序列化） | [Count_With_Deep_Learning.md](../计数/通过深度学习计数/Count_With_Deep_Learning.md) |

> **关键设计共性 `[观测事实]`**：
> - 全部 `6` 工具共享统一 AI² 控制端口：`Processing_Unit`（`{auto}`）、`Precision`（`{float32,float16}`）、`Used_Processing_Unit`、`Precision_Data_Type`。
> - 全部 `6` 工具均无 `_Finalize` 与 `_MouseClicked`；仅 `Segment_Image_Pixel_Precisely` 保留 `_MouseMoved`（用于图像悬停实时显示像素类别与置信度）。
> - `Classify_Image`、`Detect_Anomalies_in_the_Global_Context`、`Find_Objects`、`Segment_Image_Pixel_Precisely` 四个外部模型工具均在手册中声明 HALCON 训练预处理限制：`NormalizationType = "none"`、`DomainHandling = "full_domain"`。

---

## 2. `HDLMODEL` 与 `HDLCOUNT` 模型文件头体系（合并阶段 5 + 6 共 `13` 份 `.hdl` + 序列化载荷） `[观测事实]`

### 2.1 13 份磁盘 `.hdl` 与 `wood` 序列化内嵌 `HDLMODEL` 完整头部矩阵

前 8 字节恒为 ASCII 魔数 `HDLMODEL`（`48 44 4C 4D 4F 44 45 4C`），后接 bytes `8..15`（容器/架构主段）与 bytes `16..23`（子类型/版本段）：

| 相对路径 / 来源 | 字节大小 | SHA-256 前缀 | Bytes `8..15` | Bytes `16..23` | 对应任务类型 |
| :--- | ---: | :---: | :--- | :--- | :--- |
| `dl\initial_dl_anomaly_large.hdl` | `173,515,970` | `abdb8ff7e1a0e47e` | `00 02 00 01 00 02 00 05` | `00 01 00 05 00 04 00 00` | 异常检测初始底座（大） |
| `dl\initial_dl_anomaly_medium.hdl` | `96,372,433` | `7658c8eecbdb2087` | `00 02 00 01 00 02 00 05` | `00 01 00 05 00 04 00 00` | 异常检测初始底座（中） |
| `classify_and_inspect_wood.mvapp` → `serialized_item_0[16..]` | `96,875,450` | *(外包 `753aa6cd...`)* | **`00 02 00 01 00 02 00 06`** | **`00 02 00 05 00 05 00 00`** | 训练后异常检测（格式升级至 `00 06 / 00 02 00 05`） |
| `examples\models\screw_finder.hdl` | `153,490,286` | `764c5a2a09e42af2` | `00 02 00 01 00 02 00 06` | **`00 02 00 01`** `00 05 00 00` | 定向对象检测 |
| `examples\models\pills_instance_segmentation.hdl` | `53,157,715` | `65e257bd86a2c55b` | `00 02 00 01 00 02 00 06` | **`00 02 00 01`** `00 05 00 00` | 实例分割（与目标检测共享 `0x01`） |
| `examples\models\segment_pill_defects.hdl` | `10,702,001` | `a6fbe1ae87211174` | `00 02 00 01 00 02 00 06` | **`00 02 00 02`** `00 05 00 00` | 语义分割 |
| `dl\pretrained_dl_classifier_resnet50.hdl` | `95,249,860` | `740514a8704d4c8b` | `00 02 00 01 00 02 00 06` | **`00 02 00 03`** `00 05 00 00` | 图像分类（ResNet-50 预训练） |
| `examples\models\pill_classifier.hdl` | `3,022,529` | `41cf40827c9e6ead` | `00 02 00 01 00 02 00 06` | **`00 02 00 03`** `00 05 00 00` | 图像分类（药片） |
| `examples\models\wood_classifier.hdl` | `3,005,175` | `b87fcba06defb3f6` | `00 02 00 01 00 02 00 06` | **`00 02 00 03`** `00 05 00 00` | 图像分类（木纹） |
| `examples\models\bottles_gc_anomaly_detector.hdl` | `25,233,574` | `52daf21bbcb72542` | `00 02 00 01 00 02 00 06` | **`00 02 00 08`** `00 05 00 00` | 全局上下文异常检测 |
| `dl\pretrained_deep_ocr_detection_compact.hdl` | `9,644,722` | `97e4c281a79ba424` | `00 02 00 01 00 02 00 06` | **`00 02 00 07`** `00 05 00 00` | Deep OCR 文本检测（轻量） |
| `dl\pretrained_deep_ocr_detection.hdl` | `37,013,874` | `e91b045f5e37701e` | `00 02 00 01 00 02 00 06` | **`00 02 00 07`** `00 05 00 00` | Deep OCR 文本检测（标准） |
| `dl\pretrained_deep_ocr_recognition_compact.hdl` | `9,996,008` | `7608715124b144b1` | **`00 02 00 01 00 02 00 07`** | `00 00 00 00 00 00 01 C8` | Deep OCR 文本识别（轻量，独立头） |
| `dl\pretrained_deep_ocr_recognition.hdl` | `34,301,869` | `273f4ac1b55e2ee5` | **`00 02 00 01 00 02 00 07`** | `00 00 00 00 00 00 01 C8` | Deep OCR 文本识别（标准，独立头） |

> **纠正补充**：相较阶段 5 仅读 16 字节时将 `detection` 与 `recognition` 分别记作 `00 06` / `00 07`，阶段 6 补齐 24 字节后实证：bytes `8..15` 的末字节实为 **序列化容器版本**（`0x05` / `0x06` / `0x07`），而 `0x06` 容器内 bytes `16..19`（`00 02 00 XX`）才是子任务类型码：`0x01`=检测/实例分割、`0x02`=语义分割、`0x03`=分类、`0x05`=异常检测 v1、`0x07`=Deep OCR 检测、`0x08`=全局上下文异常检测；Deep OCR 识别模型独立采用 `0x07` 容器格式且无 `00 02 00 XX` 字段。

### 2.2 `HSerializedItem` 封装与 `serialized_item_0/1` 实测解码 `[观测事实]`

所有 `.mvapp` 内 `serialized_item_*` 均以 **`16` 字节外层封包**开头：`hUXhX}\x13"`（8 B 魔数 `68 55 58 68 58 7D 13 22`）+ **`uint64` 大端载荷长度**。

| 示例 `.mvapp` / 工具 | 条目 | 总大小（B） | SHA-256 前缀 | 内层魔数与解码实证 |
| :--- | :--- | ---: | :---: | :--- |
| `classify_and_inspect_wood.mvapp` (`Detect_Anomalies`) | `serialized_item_0` | `96,875,466` | `753aa6cda40dcc2a` | `HDLMODEL`（`96,875,450` B，比 `initial_dl_anomaly_medium.hdl` 大 `503,017` B） |
| `classify_and_inspect_wood.mvapp` (`Detect_Anomalies`) | `serialized_item_1` | `38` | `39e76a59a10c2b59` | `HTUP` float64 BE = **`0.00215440065372869`**（精确等于 XML `Training_Error`） |
| `detect_anomalies_of_bottles.mvapp` (`Detect_Anomalies`) | `serialized_item_0` | `96,875,466` | `0a78ccc1860b5aaa` | `HDLMODEL`（与木纹版**字节数完全相同、SHA 不同**） |
| `detect_anomalies_of_bottles.mvapp` (`Detect_Anomalies`) | `serialized_item_1` | `38` | `998b7aaf4682bf46` | `HTUP` float64 BE = **`0.000837494976109101`**（精确等于 XML `Training_Error`） |
| `count_bottles_with_deep_learning.mvapp` (`Count_With_Deep_Learning`) | `serialized_item_0` | `6,118,342` | `bf139c5677b7a5b9` | **`HDLCOUNT`**（偏移 `0x4A` float32 BE = `0.7`） |
| `count_bottles_with_deep_learning.mvapp` (`Count_With_Deep_Learning`) | `serialized_item_1` | `6,118,342` | `e97a839d9f0dfc89` | **`HDLCOUNT`**（偏移 `0x4A` float32 BE = `0.4`；与 `s0` 存在约 `48.4%` 字节差异） |

> `[机制级推断]` `Detect_Anomalies` 两份训练产物 `serialized_item_0` 体积完全锁定在 `96,875,466` B（差异在权重与特征分布哈希），而多出的 `503,017` B 极可能对应训练后的均值/标准差、分位数或归一化缓存元数据；`Count_With_Deep_Learning` 的两份 `HDLCOUNT`（`s0` 含 `0.7`、`s1` 含 `0.4`）对应主模型与优化/默认参数双副本（或不同阶段序列化句柄），具体字段语义因过程体 `<xb>` 加密保留 `[未知项]`。

---

## 3. 跨工具契约缺陷与历史遗留清单 `[观测事实]`

| 工具 | 异常/瑕疵位置 | 具体表现 |
| :--- | :--- | :--- |
| `Classify_Image` | `.mvtool` / `.mvapp` XML / `tools_zh_CN.qm` | 输出端口名拼写错误：**`Training_Image_Heigth`**（应为 `Height`），已在全链路固化 |
| `Detect_Anomalies_in_the_Global_Context` | `.mvtool` 过程列表 | 暴露未使用的冗余公开过程 **`select_k_top_results`**（签名与 `Classify_Image` 完全相同，疑似复制模板遗留） |
| `Detect_Anomalies_in_the_Global_Context` | 示例 XML & 实机 | `Tool_State=99` 警告：使用模型内部区域时手动绘制的 MERLIC ROI 会被忽略 |
| `Segment_Image_Pixel_Precisely` | `_CreatePreprocessParam` 签名 | 字符串默认值出现双重单引号字面量：`''none''`、`''full_domain''` |
| `Count_With_Deep_Learning` | 示例 XML `<CtrlParameter>` | 输出端口 **`Score`** 标记为 **`semType="invalid"`**（而 `.mvtool` 声明 `sem_type="real"`） |

---

## 4. 选型速查与 AI² 通用边界

- **整图分类** → `Classify_Image`（支持 HALCON 24.11+ OOD 检测扩展）
- **仅靠良样本发现局部结构缺陷（内置训练）** → `Detect_Anomalies`
- **大数据集下检测结构+逻辑异常（外部训练）** → `Detect_Anomalies_in_the_Global_Context`
- **多类目标检测 / 定向框 / 实例分割** → `Find_Objects`
- **像素级语义分割（不区分同类个体）** → `Segment_Image_Pixel_Precisely`
- **小样本参考对象旋转/缩放计数（内置训练）** → `Count_With_Deep_Learning`
- **场景文字识别** → 见阶段 5 [Read_Text_And_Numbers_With_Deep_Learning.md](../读取/使用深度学习读取文本和数字/Read_Text_And_Numbers_With_Deep_Learning.md)
