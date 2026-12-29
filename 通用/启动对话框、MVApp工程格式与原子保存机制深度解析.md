# MERLIC 启动对话框、MVApp 工程格式与原子保存机制深度解析

> **覆盖范围**：对应总控清单 **`G1.4`（启动对话框、预览设置、`.mvapp` ZIP 格式、`merlic_program.xml` 全标签 Schema、`QSaveFile` 原子保存与外部文件监控）**。  
> **协同说明**：`Evaluate_Expression`/`Branch_On_Condition` 的 `HDevelop_XML` 动态编译见 [表达式与条件编辑引擎底座深度解析.md](./表达式与条件编辑引擎底座深度解析.md)；工具工作区连接器与 `Tool_State` 宿主注入见 [工具工作区参数、显示与交互机制深度解析.md](./工具工作区参数、显示与交互机制深度解析.md)。

---

## 0. 分析基线与实证来源

| 证据类别 | 采集来源与样本 | 关键发现 |
| :--- | :--- | :--- |
| **静态 PE 导入表** | `merlic_creator.exe` (`ev_edecf7c273c4aef4c9e37aaddf737214633bf2ad0103f8f288b0503ed74abe02`) | `Qt6CoreMVTec.dll`: `QSaveFile::commit`(2), `QFileSystemWatcher`(2), `QSettings`(1), `QUuid`(3)；`Qt6XmlMVTec.dll`: `QDomDocument` 系列 `68` 符号；`halconcpp.dll`: `HSerializedItem` / `SerializeObject` |
| **REA 归档内容寻址清查** | `inspect_artifact` (`demonstrate_evaluate_expression.mvapp` & `adapt_brightness_for_measuring.mvapp`) | `demonstrate_evaluate_expression.mvapp` (`8,329,294` B, `sha256:096b59c180831997...`, `ev_fe507c42...`, `15` 条目 / `13` 唯一节点 / `0` 完整性冲突)；`adapt_brightness_for_measuring.mvapp` (`1,975,237` B, `sha256:a2ec4ee83c5f38e5...`, `ev_c6157ffb...`, `7` 条目 / `7` 唯一节点 / `0` 完整性冲突) |
| **真实 `.mvapp` XML 解剖** | 上述 2 份及 `calibrate_for_ruler_simple.mvapp`、`check_pen_parts.mvapp` | 提取完整 `merlic_program.xml`（40 种标签频次）并交叉验证 `Training_Image_*.hobj` 与 `serialized_item_*` 哈希 |
| **官方文档** | `Getting_started\start_dialog.html`、`Creator\Building_mvapps\defining_preview.html`、`menu_bar_creator.html` | 启动对话框 5 大分区、预览设置双来源、最近工程上限与 `MERLIC5.ini` 持久化 |

---

## 1. 启动对话框（Start Dialog）架构与持久化 `[观测事实]`

启动 `merlic_creator.exe` 时（除非用户勾选左下角禁用，关闭后可通过 `帮助 -> 打开启动对话框...` 重开），展示由 **5 个功能区** 构成的启动对话框：

1. **开始工作**：新建空白 MVApp / 浏览本地 `.mvapp`（等价于 `文件 -> 新建` / `打开...`）。
2. **获取帮助**：跳转到本地文档、`MVTec Academy`、教学视频等（通过系统默认浏览器打开外链）。
3. **最近的 MVApp**：最多展示 **10 个** 最近打开的应用（同时包含自定义 MVApp 与官方示例；磁盘已删除的文件自动剔除），与 `文件 -> 最近打开的` 共享 `[RecentlyWorkedOn]` 记录（见 `MERLIC5.ini`）。
4. **示例**：枚举安装目录 `examples\mvapps\` 下全部内置示例（支持折叠/展开“最近的 MVApp”与“示例”区域并拖动分隔条，折叠状态与分隔位置会写回 `MERLIC5.ini`）。
5. **详情**：选中某项后读取并展示：
   - **预览图像**（未定义时显示占位图；定义后同时出现在“最近的 MVApp”卡片与“详情”区）
   - **MVApp 名称**、**最新编辑时间**、**文件路径**
   - **MVApp 信息（`notes`）**：同步在卡片右上角以 `i` 图标 Tooltip 呈现

### 1.1 预览设置对话框（`编辑 -> 预览设置`） `[观测事实]`

开发者可为每个 `.mvapp` 手动指定两项元数据（须同时保存对话框与 MVApp 才生效）：
- **预览图像 (`preview_img.png`)**：支持从“当前工程内某个工具的输入/输出图像”抓帧导出，或从本地图片文件导入；保存时写入归档内 `<app>/preview_img.png` 并将 `merlic_program.xml` 根节点置为 `has_preview_image="true"`。
- **MVApp 信息**：纯文本说明，序列化进 `merlic_program.xml` 根节点 `notes="..."` 属性。

### 1.2 实机 UIA / 截图动态核验（Windows UIA + `PrintWindow`） `[观测事实]`

#### 图 ①：`.mvapp` 启动加载与原子保存流程

```mermaid
sequenceDiagram
    participant U as 开发者
    participant SD as StartupDialog (QQuickWidget)
    participant MC as merlic_creator.exe
    participant FS as QSaveFile / ZIP (.mvapp)

    U->>SD: 双击最近工程或示例卡片
    SD->>MC: 关闭启动页并显示加载遮罩
    MC->>FS: 读取 merlic_program.xml + .hobj + serialized_item_*
    MC->>MC: QDomDocument 解析 + 重建工具与 Me_tr 译文
    opt 开发者保存工程
        MC->>FS: 组装新 ZIP 写入临时文件 (含 preview_img.png)
        FS-->>MC: QSaveFile::commit 原子替换目标 .mvapp
    end
```

对实机启动的 `View::StartupDialog`（`欢迎使用 MERLIC 26.10`，`1008×729`）采集 UIA 与点击交互截图确认：
- **底层渲染为 `QQuickWidget`（QML）**：内部控件均为 QML 类型（`Pane_QMLTYPE_*`、`SplitView_QMLTYPE_*`、`IconButton_QMLTYPE_*`、`ToolButton_QMLTYPE_*`、`MerlicScrollBar_QMLTYPE_*`、`CheckBox_QMLTYPE_*`），而非纯 QWidgets 布局；**26.10 额外内置可关闭的用户反馈调查横幅**（`您的用户反馈对我们很重要！` / `立即参与调查` / `稍后询问我`）。
- **左侧“获取帮助”区实测为 4 张卡片**：`MVTec Academy`、`新增功能`、`文档`、`教程视频`；底部复选框为 `启动时不显示此信息`。
- **卡片选中与 `详情` 区联动**：向 `View::StartupDialog` 投递 `WM_MOUSEMOVE`/`WM_LBUTTONDOWN`/`WM_LBUTTONUP` 选中 `adapt_brightness_for_measuring.mvapp` 后，右侧 `详情` 区实时展示 `preview_img.png`、`MVApp 信息`（与 `merlic_program.xml` 的 `notes` 字段逐字一致）、`上次修改时间`、`路径` 与 `打开 MVApp` 按钮。
- **加载过渡与 `Me_tr` 实测翻译**：打开工程期间主窗体叠加半透明 **`正在加载 MERLIC Vision App...`** 状态层；`Me_tr{"context":"Tool_State","text":"Ok"}` 在简体中文界面下实测译为 **`[0; 确定]`**。

---

## 2. `.mvapp` ZIP 归档完整目录解剖 `[观测事实]`

`.mvapp` 本质上是**标准 ZIP 压缩包**（未启用密码保护时可直接解压查验；开启密码保护后的封装细节见阶段 7 `G2.5`）。对 4 个官方示例归档的实测结构如下：

```text
<app_name>.mvapp (ZIP 归档)
└── <app_name>/
    ├── merlic_program.xml                 # 核心工程描述（工具图、参数、连线、Frontend UI）
    ├── preview_img.png                    # 可选：启动对话框预览图（has_preview_image="true"）
    ├── merlic_800x600-b.png               # 可选：Frontend 背景图等自定义静态资源
    ├── good_pen.png / bad_pen.png         # 可选：Frontend PictureBox / 附加图片资产
    └── <ToolName>_<ToolID>/               # 含训练图像或二进制持久化状态的工具专属目录
        ├── Training_Image_<N>.hobj        # 训练图像 HALCON 对象（如 Determine_Alignment/Recognize_Color）
        └── serialized_item_<N>            # 由 _Save 写出的 HSerializedItem 二进制数据
```

#### 图 ②：`.mvapp` 归档内容组织与跨工具训练图冗余结构

```mermaid
flowchart LR
    ZIP["app.mvapp (ZIP 容器)"] --> XML["merlic_program.xml\n(QDomDocument / Me_tr / Connections)"]
    ZIP --> PREV["preview_img.png + 背景静态资源"]
    ZIP --> T1["ToolA_1/\nTraining_Image_*.hobj + serialized_item_*"]
    ZIP --> T2["ToolB_3/\nTraining_Image_*.hobj (按工具目录独立拷贝)"]
    XML -. "Folder/Filename 引用" .-> T1
    XML -. "HDevelop_XML 内嵌" .-> EE["Evaluate_Expression (无独立子目录)"]
```

实测尺寸与目录佐证：
- `calibrate_for_ruler_simple.mvapp`（14 项）：`Calibrate_Camera_1/` 含 `Training_Image_6.hobj`（1.27 MB）与 `serialized_item_0..7`（8 个 38–238 B 序列化文件）——对应 `Calibrate_Camera` 实现 `_Load`/`_Save` 的 6 个工具之一。
- `demonstrate_evaluate_expression.mvapp`（`ev_fe507c42...` -> `nodes` `ev_b3e3c551...`：`15` 条目 / `12` 文件 / `3` 目录，但仅 **`13` 个唯一 SHA-256 节点**）：
  - `Check_Presence_With_Gray_Features_1/` 含 2 张 `Training_Image_*.hobj` 与 3 个 `serialized_item_0..2`（`34 B` `7d7bb3d4...`、`34 B` `d92105b2...`、`62 B` `c957eccb...`，均为独立哈希）；
  - `Recognize_Color_3/` 含 3 张 `Training_Image_*.hobj`（无 `serialized_item_*`）；
  - **关键去重实证**：上述两个工具目录共 **5 个 `2,105,480 B` 的 `Training_Image_*.hobj` 文件，经 REA 内容寻址哈希去重后仅对应 `3` 个唯一内容节点**（`4dbea8de9b4b...`、`35214b0c0537...`、`bb465d01917b...`）——证实 `.mvapp` 保存时**按工具目录各自冗余拷贝训练图像，不做归档级跨工具引用去重**。
  - `merlic_program.xml`（`171,411 B`, `sha256:32cf7eb40c99...`）、`preview_img.png`（`51,991 B`, `sha256:aa2baa57d5a9...`）、`merlic_800x600-b.png`（`14,223 B`, `sha256:602f3b27ab9c...`）；`Evaluate_Expression` **无专属目录**（全部编译结果直接内嵌在 XML `<CtrlParameter name="HDevelop_XML">` 中）。
- `adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...` -> `nodes` `ev_5f62dd1a...`：`7` 条目 / `7` 唯一节点）：`merlic_program.xml`（`68,410 B`, `sha256:b8c4e742da48...`）、`preview_img.png`（`1,121,883 B`, `sha256:8792279af0ea...`）、`Determine_Alignment_With_Matching_3/Training_Image_5.hobj`（`1,316,968 B`, `sha256:38fdf607c4f4...`）。
- `check_pen_parts.mvapp`（16 项）：4 个匹配类工具各存一张 `Training_Image_5.hobj`（1.32 MB），**无任何 `serialized_item_*`**（再次印证匹配族模板在打开工程时内存实时重建）。

---

## 3. `merlic_program.xml` 全量 Schema 解析 `[观测事实]`

基于 `demonstrate_evaluate_expression.mvapp`（171,355 chars，40 种 XML 标签）与 `adapt_brightness_for_measuring.mvapp`（68,410 chars）实测解析，完整结构如下：

```xml
<Program file_version="7"
         file_version_minor="0"
         has_preview_image="true"
         licensee_id="-1"
         licensee_name="Computer from license.dat"
         merlic_version="26.03.0"
         notes="...">
  <Tags />
  <!-- 按工具执行/拓扑分组排列的实例节点（注：同一工具类型会归并到同名父元素或按序列输出） -->
  <Tool id="1" name="Acquire_Image_From_File" user_given_name="" tool_note="...">
    <CtrlParameter dynamic="false" hidden="false" input_output="input"
                   mixedType="false" multiValue="true" name="File_Name"
                   parameter_group="execute" semType="filename"
                   tupleType="string" user_given_name="">
      <HTuple id="value"><value type="string">$MERLICEXAMPLEROOT/...</value></HTuple>
      <Range rangeType="noRange" /> <!-- 或 setRange 含 minimum/maximum HTuple -->
    </CtrlParameter>
    <IconicParameter dynamic="false" hidden="false" input_output="output"
                     multiValue="false" name="Image" parameter_group="execute"
                     semType="image" user_given_name="" />
    <TriggerParameter hidden="false" input_output="output" name="Default_Trigger"
                      parameter_group="execute" user_given_name="" />
    <ToolTrainingData>
      <!-- 训练槽位数据、关联 .hobj 文件路径（<Folder>/<Filename>）与 roi/regions/xlds -->
    </ToolTrainingData>
  </Tool>

  <ToolPositions>
    <Tool PosColumn="1" PosRow="0" id="1" />
  </ToolPositions>

  <Connections>
    <!-- 数据边与 Trigger_ 触发边统一存储 -->
    <Connection sourceTool="2" sourceParameter="Condition"
                sinkTool="5" sinkParameter="Trigger_" />
  </Connections>

  <Interface /> <!-- MVApp 导出参数与结果定义（为空表示未向 RTE/PLC 暴露） -->

  <RuntimeGUI>  <!-- 内嵌 MERLIC Designer / Frontend 全量界面定义 -->
    <userManagement />
    <frontendProperties />
    <views>
      <view>
        <viewTab />
        <properties><property .../></properties>
      </view>
    </views>
    <translations />
    <supportedLanguages />
    <items>
      <item>
        <subControl />
        <subControlProperties />
        <plotParameters />
        <parameter />
        <strings />
      </item>
    </items>
  </RuntimeGUI>
</Program>
```

### 3.1 值得关注的关键 XML 设计特征 `[观测事实]`

1. **宿主自动注入与国际化消息编码**：
   - 每个 `<Tool>` 节点均由宿主写入 `Processing_Time`（`hidden="true"`, `semType="profiling"`, `tupleType="double"`）与 `Tool_State`（`semType="tool_state"`, `tupleType="mixed"`）。
   - `Tool_State` 文本并非硬编码中文/英文，而是 **`Me_tr{"context":"Tool_State","text":"Ok"}`** 这样的 JSON 翻译标记串！打开工程时由运行时按当前界面语言通过 `QTranslator` 动态翻译显示，彻底解决跨语言保存/打开工程后状态文本变乱码或语言固化的问题。
2. **路径宏变量**：
   - 官方示例使用 `$MERLICEXAMPLEROOT/...` 占位符，保证工程迁移安装盘符后仍可解析示例图目录。
3. **二进制数据引用解耦**：
   - `<SerializedDataTuple><SerializedData><Folder><value>...</value></Folder><Filename><value>serialized_item_0</value></Filename></SerializedData></SerializedDataTuple>` 将大二进制对象剥离至 ZIP 内工具子目录，避免 `QDomDocument` 内存膨胀与 Base64 体积放大。
4. **工具元信息内聚**：
   - `user_given_name` 同时存在于 `<Tool>` 和每个参数连接器上；`tool_note` 直接保存多行注释（`&#xa;` 换行）。
   - `file_version="7" file_version_minor="0"` 记录工程 Schema 大/小版本；`merlic_version="26.03.0"` 记录创建/保存该示例时的产品版本（可见 26.10 仍向下兼容 `26.03.0` 示例）。

---

## 4. `QDomDocument` + `QSaveFile` 原子保存与外部文件监控 `[观测事实 + 机制级推断]`

结合 `ev_edecf7c2...` PE 导入证据：
- **`Qt6XmlMVTec.dll`（68 符号）**：完全采用 DOM 模型（`QDomDocument`、`QDomElement`、`createCDATASection`、`toByteArray`、`setContentImpl`）读写 XML——与 `merlic_program.xml`（一般数十 KB 到数百 KB）体量相匹配，且便于整体构建/校对后一次性序列化输出。
- **`QSaveFile::commit`（2 符号）**：`merlic_creator.exe` 显式导入了 Qt 的安全原子写文件类 `QSaveFile`。保存 `.mvapp` 时典型流程为 `[机制级推断]`：
  1. 在内存完成 `QDomDocument` 组装、调用各具 `_Save` 过程的工具收集 `HSerializedItem`、收集 `.hobj` 训练图与 `preview_img.png`；
  2. 将新 ZIP 压缩归档写入 `QSaveFile` 维护的同目录临时文件；
  3. 仅当全部写入成功且未抛异常时调用 `QSaveFile::commit()` 原子替换目标 `.mvapp`，防止断电/磁盘满/崩溃导致原工程文件被截断损坏。
- **`QFileSystemWatcher`（2 符号）**：已导入构造与析构函数；`[机制级推断]` 可能用于监控自定义工具目录变化、外部配置文件或图像文件目录变化（精确监听目标列表属于加壳内部未知项）。
- **`QUuid::createUuid / toRfc4122`**：用于生成工程/会话/插件通讯或临时资源的全局唯一标识符 `[机制级推断]`。

---

## 5. 证据边界汇总

- **直接观测事实**：启动对话框 5 分区与 10 个最近工程上限、`preview_img.png`/`notes` 双向存储、4 个官方 `.mvapp` ZIP 结构、`merlic_program.xml` 全量 40 个标签与 `Me_tr{...}` JSON 翻译标记、`QDomDocument`(68)/`QSaveFile::commit`/`QFileSystemWatcher`/`QUuid` PE 导入。
- **机制级推断**：`QSaveFile` 原子替换 `.mvapp` 的精确阶段时序、`QFileSystemWatcher` 监听目标范围、`QUuid` 具体绑定字段。
- **未知项**：`licensee_id`/`licensee_name` 字段与保护加密的关联算法（属许可保护范围，不深入逆向）；`<Tags />` 在工业多标签分类场景下的完整子标签结构。`RuntimeGUI` `<property>` 键名全集已于阶段 7 提取（`132` 个唯一键），详见 [MERLIC_Designer架构、视图系统与Frontend运行器深度解析.md](./MERLIC_Designer架构、视图系统与Frontend运行器深度解析.md)。
