# Check_Presence_With_Gray_Features（通过灰度特征检查存在状态）深度解析

> **工具类别**：处理 / 检查（Checking）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Check_Presence_With_Gray_Features.mvtool`（`34,117` B，`10` 个过程，**全部 `10` 个 `<xb>` 加密**）  
> **示例覆盖**：**`3 / 37`** 个 `.mvapp` 示例（`check_presence_of_fuses.mvapp`、`check_single_switches.mvapp`、`demonstrate_evaluate_expression.mvapp`）  
> **对照工具**：[Check_Presence_With_Matching](../通过匹配检查存在状态/Check_Presence_With_Matching.md)（模板匹配路线，双槽位无 `serialized_item_*`）｜ [Recognize_Color](../识别颜色/Recognize_Color.md)（同样依赖多训练图保存模型）

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Check_Presence_With_Gray_Features.mvtool`（剥离 `<xb>`，`halcon_version="26.05.0.1"`） | `10` 个过程（`8` public + `2` local；**含 `_Save` / `_Load` 持久化序列化**，**无 `easyTouch`**、无 `Calibration_Data`） |
| **REA 归档清查** | `check_presence_of_fuses.mvapp`（`ev_c8a4ed9f5ed0ddfccae48312946797873e40fa64d9816a3211bc28f793943933`，summary `ev_92f3811d23c73375230ded35394f6e445ae1a3d8023c580b8f16b77cdaeb8a19`，`11→11`）<br>`check_single_switches.mvapp`（`ev_800d8136c911917ae56e0abb8e277587a6a04727d30b6fd1462d1052954c20f9`，summary `ev_dc338e621ff520569ea66618703418443985beab077e4fb8d306516911b6f552`，`12/13`）<br>`demonstrate_evaluate_expression.mvapp`（复用阶段 1 `inspect_artifact` 记录，见总表） | 三份工程均固化 **`serialized_item_0 (34 B)`、`serialized_item_1 (34 B)`、`serialized_item_2 (62 B)`** + **`Training_Image_3.hobj` / `Training_Image_4.hobj`** |
| **跨示例 SHA-256 去重** | `phase4_mvapps_digest.txt`（ZIP 条目级 SHA-256 核验） | `fuses` 与 `demonstrate_evaluate_expression` 的 `serialized_item_0..2` 与 `Training_Image_3/4.hobj` **逐字节完全一致**；`switches` 两个训练图 `Training_Image_3.hobj` 与 `Training_Image_4.hobj` 共享相同 SHA-256（`43df88c8858855ee`） |
| **实机 UIA / 截图** | `check_presence_of_fuses.mvapp` Tool `#51`（`p4_4_fus_s1.png` / `p4_4_fus_s1_uia.json`） | `217` UIA 节点；实证 **`View::ToolBoardMainAreaTraining`** + **`View::TrainingDataWdg`**（`01 良` / `00 差` + `应用训练数据`）；`选取的阈值=0.0`、`特征 1/2 训练=对比度/平均灰度值` → 输出 **`最大灰度值`/`灰度值偏差`**、**`训练质量=0.9342044`**、`区域已被选取=[1; 1; 0; ...]`、`置信度=[0.97; 1...]`、`3.23 毫秒`（XML 存档 `18.651 ms`，首帧输入图与存档不同） |
| **官方中文手册** | `Tool_reference\Processing\Checking\check_presence_with_gray_features.html` | 列出 `8` 种候选灰度特征；发现 **`所有区域已被选取` 文案翻译反转勘误** |

---

## 1. 过程全景（`10` 个过程：`8` public + `2` local） `[观测事实]`

| 过程名 | 访问级别 | 参数签名（`io`/`ic` → `oo`/`oc`） | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Check_Presence_With_Gray_Features` | public | `io:Image, Processing_Region`; `ic:ToolHandle, ROI[mv], Alignment_Data[mv], Acceptance_Threshold=0`; `oc:Accepted_ROIs[mv], Rejected_ROIs[mv], Region_Accepted[mv], All_Regions_Accepted, Confidence` | 主执行：对每个搜索 ROI 计算选定双特征并分类 |
| `Check_Presence_With_Gray_Features_CalculateFeatures` | `local` | `io:Samples:image(byte)`; `ic:ToolHandle, FeatureName:string`; `oc:FeatureValue:real` | 计算单样本的 `8` 种灰度/梯度/共生矩阵特征之一 |
| `Check_Presence_With_Gray_Features_Classify` | `local` | `io:CheckImage`; `ic:ToolHandle, IndexFeature1, IndexFeature2, ClusterCenter, Acceptance_Threshold=0`; `oc:Is_Present, Confidence:real, Success` | **双特征聚类中心分类器**（显式接收 `IndexFeature1`, `IndexFeature2`, `ClusterCenter`） |
| `Check_Presence_With_Gray_Features_Save` / `_Load` | public | `Save -> oc:SerializedItems`；`Load <- ic:SerializedItems` | 对应 `serialized_item_0, 1, 2`（`34 B / 34 B / 62 B`） |
| `Check_Presence_With_Gray_Features_Train` | public | `ic:ToolHandle, Feature_1_Train='contrast', Feature_2_Train='average_gray_value', Update_Features_Train=1`; `oc:Feature_1_Train_Out, Feature_2_Train_Out, Training_Quality:real` | 自动优选最优双特征或按指定特征训练分类器 |
| `Check_Presence_With_Gray_Features_Train_UpdateData` | public | `io:Training_Image`; `ic:ToolHandle, Training_ROI:roi, DataIndex, Sample_Type='good'` | 写入良/差训练图与样本 ROI |
| `Check_Presence_With_Gray_Features_Train_RemoveData` | public | `ic:ToolHandle, DataIndex` | 移除指定索引训练图 |
| `Check_Presence_With_Gray_Features_Init` / `_Info` | public | 标准初始化与元信息查询 | — |

---

## 2. `8` 种灰度特征与手册勘误 `[观测事实]`

据手册表格，`Feature_1_Train` / `Feature_2_Train` 共享以下 **`8` 种枚举特征**：
1. 最小灰度值（`minimum_gray_value`）
2. 最大灰度值（`maximum_gray_value`）
3. 灰度值范围（`gray_value_range`）
4. 平均灰度值（`average_gray_value`）
5. 灰度值偏差（`gray_value_deviation`，标准差）
6. 平均梯度（`average_gradient`）
7. 梯度偏差（`gradient_deviation`，标准差）
8. 对比度（`contrast`，手册明确为**灰度共生矩阵 GLCM**，区分 `6` 个灰度级）

- **关键参数 `Acceptance_Threshold`**：范围 `[-1, 1]`（默认 `0`）。**值越高分类越宽松**（缺失/不良样本也可能被判为存在），值越低越严格。
- **中文手册翻译勘误 `[观测事实]`**：`check_presence_with_gray_features.html` 在 **`所有区域已被选取`**（`All_Regions_Accepted`）条目写道：`"如果在所有定义的搜索区域中未找到对象，则返回布尔值 1。如果在至少一个搜索区域中未找到该对象，则返回值 0。"`——首句多了一个“未”字（与后句及下表 `demonstrate_evaluate_expression` / `fuses` 实测语义显然矛盾：只要存在 `0` 即返回 `0`，全部为 `1` 才返回 `1`）。

---

## 3. `3` 份示例工程与 `serialized_item_0..2` SHA-256 对照 `[观测事实]`

| 示例工程（Tool ID） | 优选双特征 (`*_Out`) | `Training_Quality` | `Region_Accepted` | `All_Accepted` | `Confidence`（节选） | 耗时（XML） |
| :--- | :--- | :---: | :--- | :---: | :--- | :---: |
| `check_presence_of_fuses.mvapp`（`#51`） | `maximum_gray_value` + `gray_value_deviation` | `0.9342` | `[1,1,1,1,0,1,1,1,1,1,1]`（11 槽缺 1） | `0` | `[0.95, 1, 0.91, 0.92, 1, 1, 0.99, ...]` | `18.651 ms` |
| `demonstrate_evaluate_expression.mvapp`（`#2`） | `maximum_gray_value` + `gray_value_deviation` | `0.9342` | `[0,0,0,0,0,0,0,0,0,0,0]`（全拒收） | `0` | `[0.81, 1, 0.97, 0.78, 1, ...]` | `5.665 ms` |
| `check_single_switches.mvapp`（`#63`） | `gray_value_range` + `gradient_deviation` | `1.0` | `[0,1,0,0,0,1,0,0,0,0,0,0]`（12 槽） | `0` | `[1, 0.65, 1, 1, 1, 0.7, ...]` | `15.648 ms` |

- **持久化文件字节与 SHA-256 实证**：
  - `check_presence_of_fuses` 与 `demonstrate_evaluate_expression`（均名为 `Check_Presence_With_Gray_Features_1`）：
    - `serialized_item_0`（`34 B`）：`7d7bb3d4041a7601...`（**完全相同**）
    - `serialized_item_1`（`34 B`）：`d92105b2ed8c15e9...`（**完全相同**）
    - `serialized_item_2`（`62 B`）：`c957eccb4f19d180...`（**完全相同**）
    - `Training_Image_3.hobj`（`2,105,480 B`）：`35214b0c05378b0e...`、`Training_Image_4.hobj`（`2,105,480 B`）：`bb465d01917b1408...`（**亦完全相同**）——证实 `demonstrate_evaluate_expression.mvapp` 直接复用了保险丝示例的训练资产！
  - `check_single_switches`（`Check_Presence_With_Gray_Features_3`）：
    - 同样为 `34 B / 34 B / 62 B`（SHA 分别为 `6df26cc4122645f5...`、`97ec060e896aa4b2...`、`165f2d4477fa96ff...`）；且其 `Training_Image_3.hobj` 与 `Training_Image_4.hobj` 字节完全相同（均为 `704,624 B`，SHA `43df88c8858855ee...`），证实**单张图像内同时标注 good/bad ROI** 亦可完成训练（REA 归档 `12 nodes / 13 occ` 正源于此重复文件）。

---

## 4. 与 `Check_Presence_With_Matching` 核心架构对比 `[观测事实]`

| 维度 | `Check_Presence_With_Gray_Features`（本工具） | `Check_Presence_With_Matching` |
| :--- | :--- | :--- |
| **过程数 / 作用域** | `10`（`8` public + `2` local） | `11`（`8` public + `3` local） |
| **训练持久化** | **有 `_Save`/`_Load`**，`serialized_item_0..2`（`34/34/62 B` 固定体量） | 无 `_Save`/`_Load`（仅存训练图与 ROI，启动时重建） |
| **特征机制** | `8` 选 `2` 灰度/梯度/GLCM 特征 + `ClusterCenter` 分类 | `shape-based` 或 `correlation-based`（ZNCC）模板匹配 |
| **标定与位移容忍** | **无 `Calibration_Data`**；依赖固定 ROI 或上游 `Alignment_Data`（如 `switches` 先经 `Align_Image`） | 有 `Calibration_Data` 与 `Maximum_Distance` 容差半径 |
| **三态输出** | 二态（`Accepted_ROIs` / `Rejected_ROIs` + `Confidence`） | 三态（含 `Ambiguous_Objects`） |

---

## 5. `[机制级推断]` 与 `[未知项]`

- `[机制级推断]` 从固定大小 `34 B / 34 B / 62 B` 推断 `serialized_item_0` 与 `serialized_item_1` 分别存储 `IndexFeature1`/`IndexFeature2` 或归一化参数，而 `serialized_item_2`（`62 B`）存储二维 `ClusterCenter`（good/bad 两类中心坐标，含 HALCON serialized tuple 头部）。
- `[未知项]` `serialized_item_0..2` 的精确二进制字段格式未解码；`Confidence` 的确切映射函数（如相对 `ClusterCenter` 距离的归一化公式及 `Acceptance_Threshold` 偏移方向）在 `<xb>` 加密体内未直接观测。
