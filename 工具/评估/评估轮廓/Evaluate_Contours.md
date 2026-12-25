# Evaluate_Contours（评估轮廓）深度解析

> **工具类别**：评估（Evaluation）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Evaluate_Contours.mvtool`（`55,224` B，`13` 个过程，**全部 `13` 个 `<xb>` 加密**）  
> **示例覆盖**：**`1 / 37`** 个 `.mvapp` 示例（`create_image_with_overlays.mvapp`，置于 **Tool Group `#5`** 内：`5.6` `Extract X Positions` 与 `5.7` `Extract Y Positions`）  
> **兄弟工具**：[Evaluate_Regions](../评估区域/Evaluate_Regions.md)（`11` 过程，同源架构，比本工具少 `_GetGrayFeatures` 与 `_XLD2Region`）

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Evaluate_Contours.mvtool`（剥离 `<xb>`，`halcon_version="26.05.0.1"`） | **`13` 个过程**（`6` public + `7` local；支持 `easyTouch` 与 `easyTouch+`） |
| **REA 归档清查** | `create_image_with_overlays.mvapp`（`ev_dda0bda0ad4ed0b613760c2d00a4be7524f7089361f483fdf8101499275f9dc0`，summary `ev_5806f7a591879a5074483356e2475658ba2960f01d51a9784ac590dbd0a0976a`，`14 nodes / 15 occ`） | 本工具**无专属子目录**与 `serialized_item_*`；该工程同时展示 26.10 **工具组（Tool Group `#5`）** 跨组端口路由（`5.6;Contours` / `5.7;Feature_Values`） |
| **实机 UIA / 截图** | `create_image_with_overlays.mvapp` 工具组 `#5`（`p4_5_ovl_g_s1.png`，`167` UIA 节点）及下游 `#9`（`p4_5_evc_s1.png`，`210` UIA 节点，`7.80 ms`） | 实证 26.10 **组合面板（`Extract Positions (Group)`）** 自动外露 `Extract X/Y Positions.图像`、`轮廓` 与 **`特征值 = [633.00005; 636.5; 646.5]` / `[251.50154; 393.0; 787.0]`**（首帧与 XML 存档略异）；右侧帮助面板说明“使用群组”自动暴露规则；未单独进入组内单个 `Evaluate_Contours` 子面板 |
| **官方中文手册** | `Tool_reference\Evaluation\evaluate_contours.html` | 列出 `26` 种轮廓特征、容差模式表与闭合轮廓假设 |

---

## 1. 过程全景（`13` 个过程：`6` public + `7` local） `[观测事实]`

| 过程名 | 访问级别 | 相对 `Evaluate_Regions` 差异 | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Evaluate_Contours` | public | 输入 `Contours:xld`；默认 `Feature_Name='length'`, `Min=20`, `Max=200`, **`Tol=50`**（`integer`，滑块范围 `0..200`） | 主执行过程：逐轮廓计算特征并按 `[Min, Max]` 分类输出 `Accepted_Contours`/`Rejected_Contours` |
| `Evaluate_Contours_CalcFeatures` | `local` | 针对 XLD 轮廓 | 特征分发计算 |
| **`Evaluate_Contours_GetGrayFeatures`** | `local` | **本工具独有** | 在将 XLD 转为区域后提取 `5` 种灰度统计特征 |
| **`Evaluate_Contours_XLD2Region`** | `local` | **本工具独有**（`ContoursXLD -> ContourRegions`） | 为灰度类特征提供掩膜区域转换 |
| `Evaluate_Contours_GenMinMax` / `_GetFeatureInfo` / `_JudgeContours` / `_SelectContours` | `local` | 同源 4 件套 | 容差区间生成、特征元信息、模 `180°` 判定、鼠标命中选择 |
| `Evaluate_Contours_Init` / `_Info` / `_UpdateParams` / `_MouseClicked` / `_MouseMoved` | public | `UpdateParams` **不接收 `Image`**（区别于 `Evaluate_Regions`） | 初始化、元信息、参数轻刷新与 `easyTouch` / `easyTouch+` |

---

## 2. `26` 种轮廓特征与 `Evaluate_Regions`（`31` 种）差异对比 `[观测事实]`

据 `Evaluation\evaluate_contours.html`，本工具 `26` 种特征按 `FeatureToleranceMode` 分 `3` 类：

| 容差模式 | 包含特征（共 `26` 种） | 对比 `Evaluate_Regions`（`31` 种） |
| :--- | :--- | :--- |
| **无容差（`2`）** | `quantity`（数量）、`index`（0 基索引） | 完全一致 |
| **百分比容差（`12`）** | **点数量**、`length`（长度）、长短轴比值、圆度、凸度、紧密度、`width`/`height`、外接圆半径、最大直径、长轴/短轴长度 | **新增**：`点数量`、`长度`；**移除**区域专属 `7` 项：`面积`、`矩形度`、内接矩形宽高、内切圆半径、孔面积、孔数量 |
| **绝对值容差（`12`）** | `x_center`/`y_center`、外接矩形起终点（4 项）、`orientation`（输出 `−90°..90°`，判定模 `180°`）、5 项灰度特征（手册写 `0..255`） | **移除**区域专属 `孔数量`；灰度特征需先走 `_XLD2Region` |

> **关键输入差异 `[观测事实]`**：`Feature_Value_Tolerance` 范围 **`0..200`**（默认 **`50`**，类型 **`integer`**），是 `Evaluate_Regions`（`0..100`，默认 `20`）的两倍上限。对未闭合轮廓求“圆度/凸度/紧密度”时手册明言会**自动闭合**，且轮廓不得自相交。

---

## 3. 示例实测：`create_image_with_overlays.mvapp`（工具组 `#5`） `[观测事实]`

| 工具节点（Tool Group `#5` 内） | `Feature_Name` | `[Min, Max]` | `Feature_Values` | 接受 / 拒绝 | `All_Accepted` | `Processing_Time` |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: |
| **`5.6`** `Extract X Positions` | `x_center` | `[20, 200]` | `[674.500, 672.000, 668.001]` | `0 / 3` | `0` | `3.052 ms` |
| **`5.7`** `Extract Y Positions` | `y_center` | `[20, 200]` | `[262.500, 399.502, 791.953]` | `0 / 3` | `0` | `3.251 ms` |

- **“借壳取特征”工程技巧**：该示例并不关心 `[20, 200]` 范围判定（全部 `3` 个条码轮廓均被“拒绝”），而是把 `Evaluate_Contours` 当作纯 XLD 重心坐标提取器，将 `5.6;Feature_Values` 与 `5.7;Feature_Values` 分别连入下游叠加工具 `#9` 的 `Text_Position_X` / `Text_Position_Y`！
- **跨组路由语法**：`merlic_program.xml` 中连线显式采用 `1.Image -> 5.6;Image`、`4.Extracted_Contour -> 5.6;Contours`、`5.6;Feature_Values -> 9.Text_Position_X` 的 **`<组ID>.<工具ID>;<端口名>`** 语法。

---

## 4. `[机制级推断]` 与 `[未知项]`

- `[机制级推断]` `Evaluate_Contours_XLD2Region` 的存在表明灰度特征并未直接沿轮廓亚像素点做双线性采样，而是先光栅化/填充为区域再调区域灰度统计算子（与手册注明 `0..255` 相一致，但不排除内部受 `gen_region_contour_xld` 填充模式影响）。
- `[未知项]` 开放轮廓输入在 `_XLD2Region` 中使用 `'filled'` 还是 `'margin'` 模式、以及对 `real` 浮点图计算灰度特征时是否支持动态像素值域（类似 `Evaluate_Regions` `#38`），在 `<xb>` 加密体内未直接观测。
