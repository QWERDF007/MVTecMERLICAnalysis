# `Get_Color_Channels`（获取色彩通道）逆向分析与技术说明

> **工具源文件**：`Get_Color_Channels.mvtool`（`5,673` B，SHA-256 `882dcfc3ab0df7c810be590d7765e3e2046a63899e2ae57344bea60d2b92c719`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`0 / 37`｜**所属分类**：预处理 → 色彩转换｜**总览索引**：[色彩转换专题解析](../色彩转换专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约与 `2` 个最简过程签名。
  - 复用阶段 2 `halconcpp.dll` 导出表（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）与阶段 6 `classify_pills.mvapp`（`ev_5b1492e6a9642e2f51ce7f1a4979d2069662b0ab51a0c17a667bca72252d5e35`）。
  - 阶段 A7a 在 `classify_pills.mvapp`（3 通道 RGB）下实机只读插槽补拍（`a7a_gcc_live.png`，`180` 节点，`Tool_State=[0; 确定]`，**`0.22 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`6` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据三通道拆分语义与 `halconcpp.dll` 导出 `Decompose3`，推断内部直接调用三通道分解算子分离 R/G/B 图像平面。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实机验证输入单通道灰度图或 16 位有符号图像时的 `Tool_State` 错误码与输出像素类型转换逻辑。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 在画布默认显示 `Blue_Channel_Image`，暴露 R/G/B 三个输出端 |
| **引擎层** | `hdevenginecpp.dll` | 加载并调用 `<Main>` 与 `_Info` |
| **工具层** | `Get_Color_Channels.mvtool` | 三通道分离与状态回传 |
| **算子层** | `halconcpp.dll` | 候选 `Decompose3` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Get_Color_Channels.mvtool (2p)"]
    Tool --> HCpp["halconcpp.dll (Decompose3)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

将输入的 RGB 三通道彩色图像拆分为独立的 **`Red_Channel_Image`**、**`Green_Channel_Image`** 与 **`Blue_Channel_Image`** 三幅单通道图像，方便针对单一颜色波段执行灰度检测或对比度增强。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`classify_pills.mvapp` 中临时插入运行实景（`0/37` 补拍）

![Get_Color_Channels 实机界面](./images/a7a_gcc_live.png)

实测输出：画布默认渲染 **`蓝色通道图像`**（`quick_info` 明确写明“蓝色通道图像将立即显示在工具面板中”），底部同时露出 `红色通道图像`、`绿色通道图像`、`蓝色通道图像`；`Tool_State=[0; 确定]`；耗时 **`0.22 毫秒`**。

### 2.3 核心约束与通道分离原理

#### 图 ②：RGB 三通道平面分解原理图

```mermaid
flowchart LR
    RGB["Color_Image (R, G, B 交错/多通道)"] --> Dec["Decompose3 平面分离"]
    Dec --> R["Red_Channel_Image (单通道 R)"]
    Dec --> G["Green_Channel_Image (单通道 G)"]
    Dec --> B["Blue_Channel_Image (单通道 B, 画布默认预览)"]
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Get_Color_Channels(Color_Image)"] --> C{"是否为 3 通道彩色图?"}
    C -- "是" --> D["分解为 R / G / B 三个单通道输出"]
    D --> O["返回三通道图像与 Tool_State = (0, 确定)"]
    C -- "否" --> E["返回 Tool_State 错误状态"]
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Get_Color_Channels` | `public` | `Color_Image` | `Red_Channel_Image, Green_Channel_Image, Blue_Channel_Image` | `ToolHandle` | — |
| `Get_Color_Channels_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `<docu>` `type_list` / `sem_type` | 注解细节 |
| :--- | :--- | :---: | :--- | :--- |
| `Color_Image` | 彩色图像 | `io` | `byte\|int1\|int2\|int4\|int8` / `image` | `mv=optional, mc=optional` |
| `ToolHandle` | `ToolHandle` | `ic` | `integer` / `tool_handle` | 宿主注入 |
| `Red_Channel_Image` | 红色通道图像 | `oo` | `byte` / `image` | `mv=optional, mc=false` |
| `Green_Channel_Image` | 绿色通道图像 | `oo` | `byte` / `image` | `mv=optional, mc=false` |
| `Blue_Channel_Image` | 蓝色通道图像 | `oo` | `byte` / `image` | `mv=optional, mc=false`（默认预览） |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Get_Color_Channels.mvtool

    Host->>HDev: Get_Color_Channels_Info()
    MV-->>Host: 返回无参 1 入 3 出端口定义
    loop 每帧运行
        Host->>HDev: Get_Color_Channels(Color_Image, ToolHandle)
        HDev->>MV: 执行通道拆分
        MV-->>Host: Red / Green / Blue 通道图像 + Tool_State
    end
```

## 4. 特殊机制与 `<docu>` 像素类型提示

- 本工具无 `_Init`、`_UpdateParams`、`_Train*`、`ROI` 或 `Alignment_Data`；`<docu>` 输入允许 `byte|int1|int2|int4|int8` 而输出仅声明 `byte`，非 `byte` 彩色图实际行为未在本轮实测。

## 5. 临时内存态实测案例

- 基于 `classify_pills.mvapp`（`ev_5b1492e6...`）上游 `Acquire_Image_From_File` 直连本工具（未保存退出），耗时 **`0.22 ms`**，成功输出 3 路单通道图。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::Decompose3` | `halconcpp.dll` | 将三通道 RGB 拆为 R/G/B |

### 6.2 官方手册 + `quick_info` + `.mvtool` + `.qm` 对账表

| 核对项 | 官方手册 / `quick_info` | 实测真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **示例命中** | `0` 份示例 | `0 / 37` | 一致 |
| **默认预览通道** | `蓝色通道图像` | 实机显示蓝通道（`a7a_gcc_live.png`） | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 若需按颜色（而非单 RGB 通道）稳健分割目标且抑制光照强度波动，建议改用 [`Transform_Color_Space`](../转换色彩空间/Transform_Color_Space.md) 提取 `Hue_Image` / `Saturation_Image`。
- 本工具不透传 `Alignment_Data`；若下游工具依赖对齐矩阵，直接从对齐工具节点连线即可。
