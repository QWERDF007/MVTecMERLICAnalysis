# Detect_Scratches（检测划痕）深度解析

> **工具类别**：处理 / 缺陷检测（Defect Detection）｜ **源文件**：`D:\wt\MVTec\MERLIC-26.10\tools\Detect_Scratches.mvtool`（`30,636` B，`7` 个过程，**全部 `7` 个 `<xb>` 加密**）  
> **示例覆盖**：**`2 / 37`** 个 `.mvapp` 示例（`detect_scratches_on_metal.mvapp`、`detect_only_scratches_with_photometric_stereo.mvapp`）  
> **同族工具**：[Detect_Stain](../检测色斑/Detect_Stain.md) ｜ [Evaluate_Defect_Clusters](../评估缺陷群集/Evaluate_Defect_Clusters.md)

---

## 0. 证据基线与局限

| 证据层 | 来源 / Evidence ID | 关键结论 |
| :--- | :--- | :--- |
| **`.mvtool` 明文契约** | `Detect_Scratches.mvtool`（剥离 `<xb>`） | `7` 个过程（`4` public + `3` local；无 `_Init`、无 `_UpdateParams`；支持单选 `easyTouch`） |
| **REA 归档清查** | `detect_scratches_on_metal.mvapp`：`ev_7b444019...`（摘要 `ev_ab45f0f0...`，`5→5`）<br>`detect_only_scratches_with_photometric_stereo.mvapp`：`ev_2bf836c0...`（摘要 `ev_82ce622c...`，`5→5`） | 两工程均**无专属子目录**与 `serialized_item_*` |
| **实机 UIA / 截图** | `detect_scratches_on_metal.mvapp` Tool `#90`（`p4_2_scr_s2.png` / `p4_2_scr_s2_uia.json`） | `213` UIA 节点；实测 `划痕宽度=8.0`、`划痕对比度=70`、`划痕属性=亮`、`最小划痕长度=50.0`、`数量=1`、`长度=1159.2183`、`直线度=0.3206712`、`检测划痕: 17.20 毫秒`（XML 存档 `8.837 ms`） |

---

## 1. 过程全景（`7` 个过程） `[观测事实]`

| 过程名 | 访问级别 | 参数签名（`io`/`oo`/`ic`/`oc`） | 职责定位 |
| :--- | :---: | :--- | :--- |
| `Detect_Scratches` | public | `io:Image, Processing_Region`; `oo:Scratches, Scratches_Regions`; `ic:ToolHandle, ROI, Alignment_Data, Scratch_Width, Scratch_Contrast, Scratch_Property, Minimum_Scratch_Length`; `oc:Number, Length, Straightness` | 主执行过程：提取细长划痕 XLD 与区域并计算长度、直线度 |
| `Detect_Scratches_FindScratches` | `local` | `io:Image`; `oo:Scratches`; `ic:Scratch_Width, Scratch_Contrast, Scratch_Property, Minimum_Scratch_Length`; `oc:IsOkay, Number_Scratches` | 线状缺陷提取内核 |
| `Detect_Scratches_Learn` | `local` | `io:TestImage`; `ic:Row, Column`; `oc:Scratch_Property, Scratch_Contrast, Scratch_Width, Length, IsOkay` | `easyTouch` 点击学习划痕宽度、对比度与极性 |
| `Detect_Scratches_XLD2Region` | `local` | `io:Image, ScratchesXLD`; `oo:Scratches`; `ic:ToolHandle` | 将 XLD 划痕轮廓栅格化为 `Scratches_Regions` |
| `Detect_Scratches_Info` / `MouseClicked` / `MouseMoved` | public | 交互钩子（仅 `easyTouch`；注意 `MouseClicked` 中 `Scratch_Width_Out` 默认标 `'2'` 而主过程默认 `'5'`） | 元信息与悬停/点击交互 |

---

## 2. 参数与结果契约 `[观测事实]`

- **输入参数**：
  - 基本：`Image`（`byte`，彩图仅红通道）、`Scratch_Width`（默认 `5.0`）、`Scratch_Contrast`（默认 `10`）、`Scratch_Property`（默认 `'dark'`，`light`/`dark`）。
  - 其他：`ROI`（`[mv]`）、`Processing_Region`、`Alignment_Data`、`Minimum_Scratch_Length`（默认 `10`）。
- **输出结果**：`Scratches`（`xld[mv]`，绿高亮轮廓）、`Number`（`integer`）、`Length`（`extent`）、`Straightness`（`number`，与拟合直线偏差，越小越直）、`Scratches_Regions`（`region`，相邻划痕可能合并，故数量可能与 `Number` 不同）、`Tool_State`、`Processing_Time`。

---

## 3. 双示例横向对照 `[观测事实]`

| 示例工程（Tool ID） | 上游预处理 | `Width` / `Contrast` / `Property` / `MinLen` | `Number` / `Length` / `Straightness` | `Processing_Time` |
| :--- | :--- | :--- | :--- | :---: |
| `detect_scratches_on_metal.mvapp`（`#90`） | `Adapt_Brightness` (`#89`) | `8` / `70` / `light` / `50` | **`1`** / `1159.22 px` / `0.3207` | `8.837 ms`（实机 `17.20 ms`） |
| `detect_only_scratches_with_photometric_stereo.mvapp`（`#6`） | 3 图光度立体 (`#4`) + 转换 (`#5`) | `9` / `26.4` / `light` / `90` | **`0`** / `[]` / `[]`（该示例帧无达标划痕） | `3.337 ms` |

---

## 4. `[机制级推断]` 与 `[未知项]`

- `[机制级推断]` 与 `Detect_Stain`（局部斑点）互补，`Detect_Scratches` 接收 `Width`/`Contrast`/`Property` 输出 `xld` 轮廓并通过 `XLD2Region` 转换区域，高度符合 Steger `lines_gauss` 细线检测 + 长度滤波 + `fit_line_contour_xld` 直线度计算流水线。
- `[未知项]` `<xb>` 加密体内部 `Straightness` 的精确归一化公式（RMS vs 最大垂直偏差）与 `MouseClicked` `Scratch_Width_Out='2'` 与主过程默认 `'5'` 的差异影响尚未核验。
