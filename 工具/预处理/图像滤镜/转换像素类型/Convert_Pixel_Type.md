# `Convert_Pixel_Type`（转换像素类型）逆向分析与技术说明

> **工具源文件**：`Convert_Pixel_Type.mvtool`（`5,789` B，SHA-256 `a5e0f140891ed7bfcb51f1d181bccd2735ea8b38f1fb286871355559a86ec2a8`，`halcon_version="26.05.0.1"`，`2` 个过程，`2` 个 `<xb>` 加密体未解密）  
> **官方示例命中**：`1 / 37`｜**所属分类**：预处理 → 图像滤镜｜**总览索引**：[图像滤镜专题解析](../图像滤镜专题解析.md)

## 0. 实证边界声明（观测事实 vs 机制级推断 vs 未知项）

- **`[观测事实]`**：
  - `.mvtool` 明文 `<interface>`/`<docu>` 契约、`2` 个过程签名与 `2` 项 `Method` 枚举（`byte_scaled` / `byte_clipped`）。
  - 复用阶段 4 REA 归档 `detect_only_scratches_with_photometric_stereo.mvapp`（`ev_2bf836c0f3e443e0196e6bd609a2d689ec5814a12ff2b9359e19a6ffe2715718`）与 `halconcpp.dll`（`ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）。
  - 阶段 8 实机 `merlic_creator.exe` UIA / `PrintWindow` 核验（`p8_2_ps_s2.png`，`169` 节点，**`2.51 毫秒`**）。
  - 官方 `en-us`/`zh-cn` 手册、`quick_info` 与 `tools_zh_CN.qm`（`7` 条）核验；`26.10.0` `release_notes.html` **`0`** 处点名。
- **`[机制级推断]`**：依据 `byte_scaled` / `byte_clipped` 语义与 `halconcpp.dll` 导出 `ScaleImageMax`、`ConvertImageType`，推断前者按全图 `[min, max]` 线性拉伸至 `0..255`，后者直接截断至 `[0, 255]`。
- **`[未知项]`**：`2` 段 `<xb>` 加密体未解密；未实测 `byte_clipped` 在负值浮点图下的精确截断值与 `int8` 类型兼容性（`<docu>` 未列 `int8`）。

## 1. 宿主与算法分工（架构视图）

| 层级 | 组件 | 职责 |
| :--- | :--- | :--- |
| **宿主层** | `merlic_creator.exe` / `merlic_rte.exe` | 方法枚举切换、8 位结果图展示与状态回显 |
| **引擎层** | `hdevenginecpp.dll` | 调度 `_Info` 与主过程 |
| **工具层** | `Convert_Pixel_Type.mvtool` | 全图转 8 位 `byte` |
| **算子层** | `halconcpp.dll` | 候选 `ScaleImageMax`、`ConvertImageType` |

#### 图 ①：分层架构图

```mermaid
flowchart LR
    Host["merlic_creator.exe / merlic_rte.exe"] --> HDev["hdevenginecpp.dll"]
    HDev --> Tool["Convert_Pixel_Type.mvtool (2p)"]
    Tool --> HCpp["halconcpp.dll (ScaleImageMax / ConvertImageType)"]
```

## 2. 功能定位、实景界面与核心算法原理

### 2.1 一句话概括功能

无须训练或 ROI 配置，直接利用整幅图像的灰度值将 `byte`/`int1`/`int2`/`uint2`/`int4`/`real` 像素类型转换为 `8` 位 `byte` 图像。

### 2.2 MERLIC Creator 实景界面

#### 图 2：`detect_only_scratches_with_photometric_stereo.mvapp` 中 `#5` 实景

![Convert_Pixel_Type 实机界面](./images/p8_2_ps_s2.png)

实测配置：`方法=缩放字节`；上游接 `利用光度立体法重建表面 -> 经滤波处理的图像`（浮点曲率图）；`Tool_State=[0; 确定]`；耗时 **`2.51 毫秒`**；下游直连 `检测划痕`。

### 2.3 两种转换模式原理

#### 图 ②：`byte_scaled` vs `byte_clipped` 映射原理图

```mermaid
flowchart LR
    In["输入 Image (6 类像素类型)"] --> M{"Method?"}
    M -- "byte_scaled (缩放字节)" --> S["全图 [min, max] 线性拉伸至 [0, 255]"]
    M -- "byte_clipped (裁剪字节)" --> C["<0 置 0, >255 置 255 (保留原尺度)"]
    S --> Out["Converted_Image (8-bit byte)"]
    C --> Out
```

### 2.4 算法流程推演

#### 图 ③：主执行流程图

```mermaid
flowchart TD
    S["触发 Convert_Pixel_Type(Image, Method)"] --> SW{"Method?"}
    SW -- "byte_scaled" --> A["统计全图极值并线性映射 0..255"]
    SW -- "byte_clipped" --> B["按 [0, 255] 硬截断并转换至 byte"]
    A --> O["输出 Converted_Image + Tool_State = (0, 确定)"]
    B --> O
```

## 3. `.mvtool` 接口契约与全生命周期时序

### 3.1 全部 `2` 个过程签名全集

| 过程名 | `access` | `io` | `oo` | `ic` | `oc` |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `Convert_Pixel_Type` | `public` | `Image` | `Converted_Image` | `ToolHandle, Method` | — |
| `Convert_Pixel_Type_Info` | `public` | — | — | — | `Version, Configuration, Training` |

### 3.2 输入参数与输出结果全矩阵

| 参数名 | Creator 中文名（`.qm`） | 方向 | `type_list` / `sem_type` | 默认值 / 枚举 |
| :--- | :--- | :---: | :--- | :--- |
| `Image` | 图像 | `io` | `byte\|int1\|int2\|uint2\|int4\|real` / `image` | `mc=false`（不含 `int8`） |
| `Method` | 方法 | `ic` | `string` | `'byte_scaled'`；`byte_scaled\|byte_clipped` |
| `Converted_Image` | 已转换的图像 | `oo` | `byte` / `image` | `mc=optional` |

### 3.3 全生命周期交互时序图

#### 图 ④：加载与执行时序图

```mermaid
sequenceDiagram
    participant Host as merlic_creator.exe / merlic_rte.exe
    participant HDev as hdevenginecpp.dll
    participant MV as Convert_Pixel_Type.mvtool

    Host->>HDev: Convert_Pixel_Type_Info()
    MV-->>Host: 注册 Method (byte_scaled / byte_clipped)
    loop 每帧运行
        Host->>HDev: Convert_Pixel_Type(Image, ToolHandle, Method)
        HDev->>MV: 像素类型转换
        MV-->>Host: Converted_Image + Tool_State
    end
```

## 4. 与 `Scale_Gray_Range_To_8_Bit` 对比

| 维度 | `Convert_Pixel_Type` | `Scale_Gray_Range_To_8_Bit` |
| :--- | :--- | :--- |
| **映射区间** | 自动全图（无 ROI、无训练） | 支持训练 ROI / 处理 ROI / 预定义区间 |
| **跨帧一致性** | `byte_scaled` 随每帧极值波动 | 可锁定固定系数实现跨帧稳定对比 |
| **输出系数** | 无 | 输出 `Scaling_Factor` / `Scaling_Offset` |
| **支持 `int8`** | `<docu>` 未列 `int8` | 支持 `int8` |

## 5. 官方示例工程拆解

- **`detect_only_scratches_with_photometric_stereo.mvapp`**（`ev_2bf836c0...`，`#5`）：在光度立体输出浮点曲率图后执行 `byte_scaled` 转 8 位供 `Detect_Scratches` 检测，实机耗时 **`2.51 ms`**（XML 存档 `1.735 ms`）。

## 6. 底层算子映射与官方双语手册一致性核对

### 6.1 候选底层算子表（经 `audit_halcon_symbols.ps1` 核验）

| 符号 | 导出库 | 推断角色 |
| :--- | :--- | :--- |
| `HalconCpp::ScaleImageMax` | `halconcpp.dll` | `byte_scaled` 全图拉伸至 `0..255` |
| `HalconCpp::ConvertImageType` | `halconcpp.dll` | `byte_clipped` 截断转换至 `byte` |

### 6.2 官方手册 + `.mvtool` + `.qm` 对账表

| 核对项 | 官方手册 / `.qm` | 实测真值 | 结论 |
| :--- | :--- | :--- | :--- |
| **示例命中** | `detect_only_scratches_with_photometric_stereo.mvapp` | `1 / 37` | 一致 |
| **`26.10.0` RN** | `0` 处专项提及 | — | 无版本变更 |

## 7. 排错指南与工程最佳实践

- 若场景存在偶发极大高光/反光噪点，使用 `byte_scaled` 会压暗整帧有效对比度，此时应先过滤离群点或改用 [`Scale_Gray_Range_To_8_Bit`](../../三维高度图像/将灰度范围缩放为8位/Scale_Gray_Range_To_8_Bit.md) 并锁定 `Predefined` 范围。
