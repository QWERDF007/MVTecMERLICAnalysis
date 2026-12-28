# `Check_Presence_With_Gray_Features`（通过灰度特征检查存在状态）逆向分析与技术说明

> **工具源文件**：`Check_Presence_With_Gray_Features.mvtool`（`34,117` B，SHA-256 `42ea27306e2da238a91efcd39b23c3525e1f5cae2eb08c2667828e29c446c24d`，`halcon_version="26.05.0.1"`，`10` 个过程：`8` `public` + `2` `local`，全部 `<xb>` 加密未解密）  
> **官方示例命中**：**`3 / 37`**（`check_presence_of_fuses.mvapp`、`check_single_switches.mvapp`、`demonstrate_evaluate_expression.mvapp`）｜**所属分类**：处理 → 检查｜**对照工具**：[Check_Presence_With_Matching.md](../通过匹配检查存在状态/Check_Presence_With_Matching.md) ｜ [Recognize_Color.md](../识别颜色/Recognize_Color.md) ｜ **取证台账**：[REA与实机取证台账.md](../../../../附录/REA与实机取证台账.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 全量 XML 契约：`10` 过程 / `10` `<xb>`，含 `_Save`/`_Load` 持久化钩子、`_Train`/`_Train_UpdateData`/`_Train_RemoveData` 训练链与 `2` 个 `local` 子过程；**无 `easyTouch`、无 `Calibration_Data`**。
  - REA 归档复用：`check_presence_of_fuses.mvapp`（`ev_c8a4ed9f5ed0ddfccae48312946797873e40fa64d9816a3211bc28f793943933`，`11→11`）、`check_single_switches.mvapp`（`ev_800d8136c911917ae56e0abb8e277587a6a04727d30b6fd1462d1052954c20f9`，`12` 节点/`13` 条目）、`demonstrate_evaluate_expression.mvapp`（`ev_fe507c421914999d04e0e29cc97e26efe6ab262be539fc4cd33350eb6beeb2a5`）；三者均固化 `serialized_item_0..2`（`34/34/62` B）。
  - 实机 UIA / `PrintWindow` 观测：`check_presence_of_fuses.mvapp` Tool `#51`（`p4_4_fus_s1.png`，`217` UIA 节点，`View::ToolBoardMainAreaTraining` + `View::TrainingDataWdg`，`训练质量=0.9342044`，`3.23 ms`）。
  - 双语手册（`check_presence_with_gray_features.html`）、`quick_info`、`tools_zh_CN.qm`（`31` 条精确词条）与 `26.10.0` `release_notes.html`（`0` 条专项变更）。
- **`[机制级推断]`**：基于 `CalculateFeatures` + `Classify(..., IndexFeature1, IndexFeature2, ClusterCenter)` 签名及手册说明，底层基于 `8` 种候选灰度/梯度/GLCM 特征（候选导出 `GrayFeatures`、`Intensity`、`SobelAmp`、`CoocFeatureImage`）构建二维聚类中心距离判别器；`serialized_item_0..2` 分别对应特征索引与中心坐标序列化元组。
- **`[未知项]`**：`10` 段 `<xb>` 加密体未解密；`serialized_item_0..2` 的二进制内部字段布局与 `Confidence` / `Acceptance_Threshold` 的精确距离映射函数未静态解码。

---

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 维护左侧良/差样本训练槽（`View::TrainingDataWdg`）、持久化 `serialized_item_0..2` 与 `Training_Image_*.hobj` |
| **桥接层** | `hdevenginecpp.dll` | 调度 `8` 个 `public` 过程入口 |
| **工具契约层** | `Check_Presence_With_Gray_Features.mvtool` | 封装特征自动优选/手动指定、双类样本训练、序列化存读与 ROI 存在性二态判决 |
| **底层算子层** | `halconcpp.dll` | 候选导出 `GrayFeatures`、`Intensity`、`SobelAmp`、`CoocFeatureImage`、`AffineTransRegion` |

#### 图 ①：架构图（训练固化 `serialized_item_0..2` 与运行期二态分类分层）

```mermaid
flowchart LR
    HOST["merlic_creator / merlic_rte"] --> ENG["hdevenginecpp.dll"]
    ENG --> MVT["Check_Presence_With_Gray_Features.mvtool (10 过程 / 10 xb)"]
    MVT --> SER["serialized_item_0..2 (34/34/62 B) + Training_Image_*.hobj"]
    MVT --> FEAT["halconcpp.dll (Intensity / GrayFeatures / SobelAmp / CoocFeatureImage)"]
    FEAT --> CLS["local _Classify (IndexFeature1/2 + ClusterCenter)"]
    CLS --> OUT["Accepted_ROIs / Rejected_ROIs / Region_Accepted / All_Regions_Accepted / Confidence"]
```

---

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能
通过少量“良（`good`）”与“差（`bad`）”区域样本，在 `8` 种灰度/梯度/GLCM 纹理特征中自动优选（或手动指定）最具区分度的 `2` 个特征并训练双类聚类中心模型，对多个待检 ROI 执行快速存在/缺失二态分类。

### 2.2 MERLIC Creator 实景界面（正文独立铺图）

#### 图 1：`check_presence_of_fuses.mvapp` 中 Tool `#51` 训练与运行视图（`p4_4_fus_s1.png`）

![Check_Presence_With_Gray_Features 在 check_presence_of_fuses 中的实机界面](./images/p4_4_fus_s1.png)

- **实测要点**：左侧 `View::TrainingDataWdg` 显示 `01 良` 与 `00 差` 样本缩略图及 `应用训练数据` 按钮；顶部可见 `选取的阈值=0.0`、`特征 1 训练=对比度`、`特征 2 训练=平均灰度值`（自动更新输出为 **`最大灰度值` / `灰度值偏差`**），**`训练质量=0.9342044`**；结果栏实测 `区域已被选取=[1; 1; 0; ...]`、`置信度=[0.97; 1...]`、状态栏耗时 **`3.23 ms`**（XML 存档 `18.651 ms`，首帧输入图不同）。

### 2.3 核心特征空间、`Acceptance_Threshold` 与区域语义

- **`8` 种候选特征**：`minimum_gray_value`（最小灰度值）、`maximum_gray_value`（最大灰度值）、`gray_value_range`（灰度值范围）、`average_gray_value`（平均灰度值）、`gray_value_deviation`（灰度值偏差）、`average_gradient`（平均梯度）、`gradient_deviation`（梯度偏差）、`contrast`（对比度，手册明文为 `6` 灰度级灰度共生矩阵 GLCM）。
- **阈值方向**：`Acceptance_Threshold` ∈ `[-1.0, 1.0]`（默认 `0`），**值越高分类越宽松**，值越低越严格。
- **域组合约束**：`ROI` 与 `Processing_Region` 均为空时处理整图；两者皆非空时取并集（参见 §6.2 手册错译修正）。

#### 图 ②：原理图（`8` 选 `2` 特征投影与 `ClusterCenter` 分类边界）

```mermaid
flowchart LR
    SAMP["good / bad 训练 ROI 图像块"] --> F8["计算 8 种候选特征 (灰度 / 梯度 / GLCM contrast)"]
    F8 --> SEL{"Update_Features_Train"}
    SEL -- "1 (自动)" --> BEST["选取分离度最优双特征 (Feature_1/2_Out + Training_Quality)"]
    SEL -- "0 (手动)" --> MAN["沿用指定 Feature_1/2_Train"]
    BEST --> CTR["构建双类 ClusterCenter (序列化至 34/34/62 B)"]
    MAN --> CTR
    CTR --> JUDGE["待检 ROI 投影 + Acceptance_Threshold (-1..1) -> Accepted / Rejected"]
```

### 2.4 算法流程推演

#### 图 ③：流程图（加载/训练与运行期逐 ROI 分类分支）

```mermaid
flowchart TD
    ST{"运行阶段"} -->|"打开工程"| LD["_Load(SerializedItems: 34/34/62 B)"]
    ST -->|"编辑样本"| TU["_Train_UpdateData(good / bad) -> _Train"]
    LD --> RUN["主过程: 校验 Image (byte 单通道) 与对齐数据"]
    TU --> RUN
    RUN --> LOOP["遍历每个待检 ROI (叠加 Alignment_Data)"]
    LOOP --> CF["_CalculateFeatures(f1, f2) -> _Classify(ClusterCenter, Threshold)"]
    CF --> SPLIT{"Is_Present == 1 ?"}
    SPLIT -- "是" --> ACC["写入 Accepted_ROIs 与 Region_Accepted=1"]
    SPLIT -- "否" --> REJ["写入 Rejected_ROIs 与 Region_Accepted=0"]
    ACC --> ALL["汇总 All_Regions_Accepted (全 1 则为 1) 与 Confidence"]
    REJ --> ALL
```

---

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `10` 个过程签名全集

| # | 过程名 | 作用域 | 签名（`io`/`oo`/`ic`/`oc`） | 核心职责 |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `Check_Presence_With_Gray_Features` | `public` | `io:(Image, Processing_Region)` `ic:(ToolHandle, ROI, Alignment_Data, Acceptance_Threshold)` `oc:(Accepted_ROIs, Rejected_ROIs, Region_Accepted, All_Regions_Accepted, Confidence)` | 主执行入口 |
| 2 | `Check_Presence_With_Gray_Features_CalculateFeatures` | `local` | `io:(Samples)` `ic:(ToolHandle, FeatureName)` `oc:(FeatureValue)` | 计算单项灰度/梯度/GLCM 特征 |
| 3 | `Check_Presence_With_Gray_Features_Classify` | `local` | `io:(CheckImage)` `ic:(ToolHandle, IndexFeature1, IndexFeature2, ClusterCenter, Acceptance_Threshold)` `oc:(Is_Present, Confidence, Success)` | 双特征聚类中心分类 |
| 4 | `Check_Presence_With_Gray_Features_Info` | `public` | `oc:(Version, Configuration, Training)` | 元数据宣告 |
| 5 | `Check_Presence_With_Gray_Features_Init` | `public` | `ic:(ToolHandle)` | 初始化句柄字典 |
| 6 | `Check_Presence_With_Gray_Features_Load` | `public` | `ic:(ToolHandle, SerializedItems)` | 反序列化 `34/34/62` B |
| 7 | `Check_Presence_With_Gray_Features_Save` | `public` | `ic:(ToolHandle)` `oc:(SerializedItems)` | 持久化模型元组 |
| 8 | `Check_Presence_With_Gray_Features_Train` | `public` | `ic:(ToolHandle, Feature_1_Train, Feature_2_Train, Update_Features_Train)` `oc:(Feature_1_Train_Out, Feature_2_Train_Out, Training_Quality)` | 训练并输出优选双特征 |
| 9 | `Check_Presence_With_Gray_Features_Train_RemoveData` | `public` | `ic:(ToolHandle, DataIndex)` | 删除训练样本槽 |
| 10 | `Check_Presence_With_Gray_Features_Train_UpdateData` | `public` | `io:(Training_Image)` `ic:(ToolHandle, Training_ROI, DataIndex, Sample_Type)` | 更新良/差样本槽 |

### 3.2 主过程与训练参数矩阵（对齐 `<docu>` 与 `tools_zh_CN.qm`）

| 方向 | 英文参数名（`.qm` 中文名） | `sem_type` / 类型 / `multivalue` | 默认值 / 范围或枚举 |
| :---: | :--- | :--- | :--- |
| `io` | `Image`（图像） | `image` / `byte` / `multivalue=false` | `multichannel=false`（单通道） |
| `io` | `Processing_Region`（处理区域） | `region` / `multivalue=optional` | 空 |
| `ic` | `ROI`（ROI） | `roi` / `integerrealstring` / `mv=true` | 空 |
| `ic` | `Alignment_Data`（对齐数据） | `hom_mat2d` / `integerreal` / `mv=true` | 单位阵 |
| `ic` | `Acceptance_Threshold`（选取的阈值） | `real` / `real` / `mv=false` | **`0`**，`[-1.0, 1.0]` |
| `ic` | `Feature_1_Train`（特征 1 训练） | `string` / `mv=false` | `'contrast'`（`8` 项枚举） |
| `ic` | `Feature_2_Train`（特征 2 训练） | `string` / `mv=false` | `'average_gray_value'`（`8` 项枚举） |
| `ic` | `Update_Features_Train`（更新特性训练） | `condition` / `integer` / `mv=false` | `1`（自动优选） |
| `ic` | `Sample_Type`（样本类型） | `string`（`_Train_UpdateData`） | `'good'` / `'bad'` |
| `oc` | `Accepted_ROIs` / `Rejected_ROIs`（已选取/已拒绝的 ROI） | `roi` / `mv=true` | 动态输出元组 |
| `oc` | `Region_Accepted`（区域已被选取） | `condition` / `integer` / `mv=true` | 逐 ROI `0`/`1` |
| `oc` | `All_Regions_Accepted`（所有区域已被选取） | `condition` / `integer` / `mv=false` | 全 `1` 则 `1`，否则 `0` |
| `oc` | `Confidence`（置信度） | `real` / `mv=optional` | 逐 ROI 置信度 |
| `oc` | `Training_Quality`（训练质量） | `real`（`_Train`） | 如示例 `0.9342044` |

### 3.3 全生命周期交互时序图

#### 图 ④：时序图（`_Load`/`_Train`/`_Save` 与主执行交互）

```mermaid
sequenceDiagram
    autonumber
    participant Host as merlic_creator / rte
    participant XML as .mvapp (serialized_item_0..2)
    participant Tool as Check_Presence_With_Gray_Features.mvtool

    Host->>Tool: _Info() + _Init(ToolHandle)
    alt 打开既有工程
        Host->>XML: 读取 serialized_item_0..2 (34/34/62 B)
        Host->>Tool: _Load(ToolHandle, SerializedItems)
    else 新增或重训样本
        Host->>Tool: _Train_UpdateData(Training_Image, Training_ROI, DataIndex, Sample_Type)
        Host->>Tool: _Train(ToolHandle, Feature_1/2_Train, Update_Features_Train)
        Tool-->>Host: Feature_1/2_Train_Out, Training_Quality
        Host->>Tool: _Save(ToolHandle)
        Tool-->>XML: 写回 serialized_item_0..2
    end
    loop 每帧运行
        Host->>Tool: Check_Presence_With_Gray_Features(Image, Processing_Region, ROI, Alignment_Data, Acceptance_Threshold)
        Tool-->>Host: Accepted_ROIs, Rejected_ROIs, Region_Accepted, All_Regions_Accepted, Confidence
    end
```

---

## 4. 特殊机制与 `Check_Presence_With_Matching` 对比

| 维度 | `Check_Presence_With_Gray_Features` | `Check_Presence_With_Matching` |
| :--- | :--- | :--- |
| **持久化机制** | **有 `_Save`/`_Load`**，`serialized_item_0..2`（`34/34/62` B 固定大小） | 无 `_Save`/`_Load`（打开时从训练图重建） |
| **分类核心** | `8` 选 `2` 灰度/梯度/GLCM 特征 + `ClusterCenter` | 形状/ZNCC 模板匹配 |
| **标定与位移** | **无 `Calibration_Data`**；依赖固定 ROI 或 `Alignment_Data` | 含 `Calibration_Data` 与 `Maximum_Distance` |
| **判决输出** | 二态（`Accepted_ROIs`/`Rejected_ROIs`） | 三态（另含 `Ambiguous_Objects`） |

---

## 5. 官方示例工程拆解（`3 / 37`）

| 示例工程（Tool ID） | 优选双特征 | `Training_Quality` | 实测结果摘要 | `Processing_Time`（XML） |
| :--- | :--- | :---: | :--- | :---: |
| `check_presence_of_fuses.mvapp`（`#51`） | `maximum_gray_value` + `gray_value_deviation` | `0.9342` | 11 槽缺 1（`All=0`）；`serialized_item_0..2` 哈希 `7d7bb3...`/`d92105...`/`c957ec...` | `18.651 ms`（实机 `3.23 ms`） |
| `demonstrate_evaluate_expression.mvapp`（`#2`） | 同上（**逐字节复用**保险丝训练文件） | `0.9342` | `Accepted_ROIs` 下游直连 `Recognize_Color.Detection_ROI` | `5.665 ms` |
| `check_single_switches.mvapp`（`#63`） | `gray_value_range` + `gradient_deviation` | `1.0` | `12` 槽；单张 `704,624` B 训练图复用至 `Training_Image_3/4.hobj`（`43df88c8...`） | `15.648 ms` |

---

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层导出符号（经 `audit_halcon_exports.json` 存在性核验）

| 候选导出符号 | `halcon.dll` / `halconcpp.dll` 命中 | 对应阶段 |
| :--- | :---: | :--- |
| `GrayFeatures` | C=`0` / C++=`5` | 灰度统计特征计算（推断） |
| `Intensity` | C=`0` / C++=`6` | 均值/标准差（推断） |
| `SobelAmp` | C=`0` / C++=`5` | 梯度幅值与偏差（推断） |
| `CoocFeatureImage` | C=`0` / C++=`5` | GLCM 对比度（推断） |
| `AffineTransRegion` | C=`0` / C++=`7` | `Alignment_Data` ROI 跟随（推断） |

### 6.2 手册 / `quick_info` / `.mvtool` / `.qm` 一致性对账表

| 核对项 | `.mvtool` / 实测真值 | 官方 `zh-cn` 手册 / `.qm` | 判定 |
| :--- | :--- | :--- | :--- |
| **`All_Regions_Accepted` 语义** | 全部 ROI 均找到对象返回 `1`，至少一个缺失返回 `0` | `zh-cn` 手册首句写：**`“如果在所有定义的搜索区域中未找到对象，则返回布尔值 1”`** | **原厂严重错译（多出 `“未”` 字）** |
| **`ROI` / `Processing_Region` 空值规则** | 单空时仅处理非空侧 | `zh-cn` 手册 `2` 处写：**`“其中一个为空，将处理两者交集的图像部分”`** | **共性模板错译**（`A5` `10` 工具共犯） |
| **示例计数** | `3 / 37` | 双语手册均列 `3` 份 | 一致 |
| **26.10.0 发布说明** | `help\release_notes\release_notes.html` | `0` 条点名变更 | 无变更 |

---

## 7. 排错指南（`Tool_State`）、边界与最佳实践

- **常见误判排查**：`Acceptance_Threshold` 并非“越高越严”，而是**越高越宽松**（接近 `1.0` 时缺失件也可能通过）；若下游 `Recognize_Color` 报缺 ROI，需检查本工具 `Accepted_ROIs` 是否因全拒收为空。
- **最佳实践**：当产品姿态会平移旋转时，先接 `Alignment_Data`（或像 `check_single_switches.mvapp` 一样经 `Align_Image` 旋正），避免灰度特征混入背景区域；如需在同一张图上标定正负样本，直接像官方开关示例一样复用同一训练图即可（`.mvapp` 内会存两份同哈希副本）。
