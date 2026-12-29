# `QWebEngineView` 集成、帮助/更新与 67 份 SBOM 诊断体系深度解析（`G4.1`）

> **专题编号**：`G4.1`（阶段 7）｜**分析基线**：`QtWebEngineProcess.exe`、`plugins\` 全 `14` 插件、`help.zip`（`304.1 MB`）、`www\`（`5` 文件）、`sboms\x64-win64\*.spdx.json`（`67` 份）、`third_party_projects.txt`、`third_party_licenses.txt`  
> **关联文档**：[消息系统、错误处理与日志轮转机制深度解析.md](./消息系统、错误处理与日志轮转机制深度解析.md)（`G2.3`）｜[Creator主框架、撤销重做、快捷键与工具库机制深度解析.md](./Creator主框架、撤销重做、快捷键与工具库机制深度解析.md)（`G1.1–G1.3`）

---

## 1. `QWebEngineView` 宿主集成与 `QtWebEngineProcess.exe` `[观测事实]`

| 组件 / 证据 | 大小 / SHA-256 前缀 | REA 证据 / 关键实证 |
| :--- | :--- | :--- |
| **`merlic_creator.exe` 导入** | `79,586,168` B | 阶段 1 `ev_edecf7c273c4aef4c9e37aaddf737214633bf2ad0103f8f288b0503ed74abe02`：导入 `Qt6WebEngineWidgetsMVTec.dll` (17) 与 `Qt6WebEngineCoreMVTec.dll` (18)，关键类/方法含 **`QWebEngineProfile::setUrlRequestInterceptor`**（`QWebEngineUrlRequestInterceptor`）、**`QWebEngineUrlRequestInfo::{redirect,url,resourceType}`**、`QWebEngineSettings`、`QWebEngineView` 及 **`QNetworkAccessManager::get`** |
| **`QtWebEngineProcess.exe`** | `817,016` B<br>`e16285a8e3e588c9...` | 熵 **`6.3958`**（未加壳，摘要 `ev_3affb915780f0063444ebbe25f363e8658c73a013bfb85d28088f9a66e999311`，parent `ev_8c36de9fd043865f5d61510097c4b417e756bf4aa4dc9cc0a395ce70500f8229`）；导入 `23` DLL / `311` 函数（`imphash`: `809d0e901bc76a836537f1f7024cc022`，`ev_0f72c0d057ba8750e76ce7fbfd83fc44cf98d167674660571f04a95eabc6bd48`），仅调用 `Qt6WebEngineCoreMVTec.dll` `4` 符号（含 `qWebEngineChromiumVersion`、`qWebEngineVersion`） |
| **`merlic_frontend.exe` 对比** | `55,284,600` B | **零 `Qt6WebEngine*` 与零 `QNetworkAccessManager` 依赖**（`ev_2e0a26b2...`），WebEngine 渲染仅存在于 Creator / RTE Setup 侧 |
| **伴生资源 `bin\x64-win64\resources\`** | `6` 文件 | `icudtl.dat`（`10.47 MB`）、`qtwebengine_devtools_resources.pak`（`11.70 MB`）、`qtwebengine_resources.pak`（`2.26 MB`）、`qtwebengine_resources_100p/200p.pak`、`v8_context_snapshot.bin`（`694 KB`）；`translations\qtwebengine_locales\` **仅内置 `en-US.pak`（`550 KB`）** |
| **实机伴生子进程核验** | — | 启动 `merlic_creator.exe` 打开 `demonstrate_evaluate_expression.mvapp` 后，实测常驻 **`1` 个 `QtWebEngineProcess.exe` 子进程**（PID `31328`，内存 `74.1 MB`）；打开进程内 `Frontend Designer` (`F9`) 后数量仍为 `1`（`74.0 MB`），印证仅 Creator 的 `QuickInfo` / 帮助面板托管 WebEngine；关闭 Creator 后归零 |

> `[机制级推断]` `merlic_creator.exe` 同时绑定 `QWebEngineUrlRequestInterceptor` 与 `QWebEngineUrlRequestInfo::redirect` 用于拦截并重定向本地帮助协议/外链请求（例如把相对路径指向本地 `help.zip` 解包/安装目录或交由外部浏览器打开），而 `QNetworkAccessManager::get` 承接更新检查或在线反馈请求（阶段 1 已观测 `OpenUpdateDialog=true` 设定项）。因无反编译引擎且本次未触发联网检查，具体更新检查 URL 保持 `[未知项]`。

---

## 2. `help.zip`、`www\` 与 `plugins\` 生态盘点 `[观测事实]`

### 2.1 `help.zip`（`304,098,008` B，共 **`13,922`** 条目）
按批准方案跳过 REA 全包哈希遍历，轻量读取 ZIP 目录结构：
- **`help/manual/`**：`de-de`（**`4,977`** 条目，显著多于其余三语！）、`en-us`（`2,318`）、`ja-jp`（`2,183`）、`zh-cn`（`2,105`）。
- **`help/quick_info/`**：4 种语言对称均为 **`358`** 条目/语（服务 `View::ToolBoardMainAreaQuickInfo` 的 `QWebEngineView`）。
- **`help/tool_development/`**：`Data` (`197`)、`Content` (`141`)、`Skins` (`87`)、`Resources` (`11`) 等（阶段 8 `G4.3` 输入源）。
- **`help/communication_plugin_development/`**：Doxygen 生成的 `MVPlugin::*` C++ API 文档与 `search` (`162`)。

### 2.2 `www\`（`5` 文件）——**不是** REST 插件内置 Web App
检查 `www\index.html` 原文证实：`<title>MERLIC Instance Directory</title>`，为 **`merlic_directory_agent.exe`** 服务的 Web Components 实例发现目录页（含 `<mvtec-instances-list>`、`<mvtec-instance-item>`、`<mvtec-client>` 自定义模板、`components.js`、`component-styles.css`、`styles.css`、`favicon.svg`）。真正的 REST 插件服务基于 **Rust（`axum 0.7.9` + `hyper 1.5.1` + `tokio 1.43.1`）** 实现于 `pMVREST.dll`（默认监听 `http://127.0.0.1:8040`；`ev_08986a34...` 证实 `.rsrc` 仅含 `RT_VERSION`，偏移 `4,739,072` 的 `425,984` B 高熵段具体载荷为 `[未知项]`，详见 [Communicator_SDK、通信插件源码示例与REST多语言客户端架构深度解析.md](./Communicator_SDK、通信插件源码示例与REST多语言客户端架构深度解析.md)）。

#### 图 ①：WebEngine 帮助渲染、Directory Agent 与 SBOM 诊断全景

```mermaid
flowchart LR
    CRE["merlic_creator.exe\n(QWebEngineView + QNetworkAccessManager)"] --> WEP["QtWebEngineProcess.exe\n(常驻 1 子进程 / ~74 MB)"]
    CRE --> HLP["help.zip (304.1 MB / 13,922 条目)\nquick_info + manual + dev docs"]
    DA["merlic_directory_agent.exe"] --> WWW["www/ (5 文件)\nMERLIC Instance Directory"]
    TLS["qopensslbackendMVTec.dll\n(导入 CRYPT32 + Qt6Network + Qt6Core)"] -. "运行期解析 OpenSSL 推断" .-> OSSL["libssl / libcrypto 3.5.8"]
    SBOM["sboms/x64-win64/*.spdx.json\n(67 份 SPDX-2.3 / 871 包记录)"] -. "资产溯源" .-> CRE
```

### 2.3 `bin\x64-win64\plugins\` 全量 **`14`** 个 Qt 插件

| 目录 | 插件 DLL（体积） | 备注 |
| :--- | :--- | :--- |
| `iconengines\` (1) | `qsvgiconMVTec.dll` (`86.9 KB`) | SVG 图标引擎 |
| `imageformats\` (6) | `qicoMVTec`/`qjpegMVTec`/`qsvgMVTec`/`qtgaMVTec`/`qtiffMVTec`/`qwbmpMVTec.dll` | 图像格式解码 |
| `multimedia\` (1) | `windowsmediapluginMVTec.dll` (`321.9 KB`) | Windows 媒体后端 |
| `platforms\` (3) | `qminimalMVTec`/`qoffscreenMVTec`/`qwindowsMVTec.dll` | QPA 平台后端 |
| `styles\` (1) | `qmodernwindowsstyleMVTec.dll` (`251.8 KB`) | Windows 现代主题 |
| **`tls\` (1)** | **`qopensslbackendMVTec.dll`** (`326,008` B, sha `18426c0545c5bc09...`) | REA 熵 **`6.4868`**（`ev_cd6b1b59...`）、导出 `qt_plugin_instance` + `qt_plugin_query_metadata_v2`（`ev_a383ac51...`）、**导入 `10` DLL / `448` 函数**（`ev_20cf6d02...`：`CRYPT32(8)`、`Qt6NetworkMVTec(194)`、`Qt6CoreMVTec(199)`，**未静态导入 `libssl`/`libcrypto`**，推断运行期动态解析 `[机制级推断]`） |
| **`usermanagement\` (1)** | **`merlic_sqlite.dll`** (`2,558,328` B) | 详见 `G3.3` |

---

## 3. 全量 `67` 份 SPDX-2.3 SBOM 与许可证生态 `[观测事实]`

全目录 `sboms\x64-win64\*.spdx.json` 共 **`67` 份**（均为 **`SPDX-2.3`**），累计声明 **`871`** 个包记录（另有 `third_party_projects.txt` `1,909` 行、`third_party_licenses.txt` `2,595,810` B、`eula.html`/`eula.txt`）：

### 3.1 按域分组摘要
- **核心可执行体（`7` 份）**：`merlic_creator.exe` (`23` 包)、`merlic_rte.exe` (`25` 包，含 `sqlpp11`)、`merlic_rte_setup.exe` (`25` 包)、`merlic_collect_support_information.exe` (`19` 包)、`merlic_communication_plugin_host.exe` (`9` 包)、`merlic_frontend.exe` (`7` 包，含 `thrift@0.25.0`)、`merlic_directory_agent.exe` (`6` 包)。
- **Qt 6.11.2 商业版组件（`10` 份）**：`qtbase` (`63`)、`qtdeclarative` (`66`)、`qtwebengine-chromium-webengine` (`135`)、`qtmultimedia` (`10`)、`qt5compat` (`12`)、`qtimageformats` (`8`)、`qtsvg` (`8`)、`qtwebengine` (`7`)、`qtpositioning` (`6`)、`qtwebchannel` (`5`)。
- **通信与 I/O 生态（`21` 份）**：`pMVREST.dll` 独占 **`242`** 个 Rust/crate 包（体积最大 `372,130` B），其余 `10` 个 `pMV*.dll` 各 `2–12` 包；外加 `communicator`、`4` 个 `mpi*`、`6` 个 `hio*`、`uastack`、`libzmq@4.3.5`、`modbus@3.1.12`、`mosquitto@2.0.21`、`snap7@1.4.2`。
- **HALCON / 采集 / AI²（`22` 份）**：`halcon.dll` (`32`)、`halconc`/`halconcpp`、`hdevenginecpp` (`8`, 含 `llvm@10.0.0`)、`4` 个 `hAcq*` + `GenApi@3.5.1` + `GevStreamingFilter` + `libusb@1.0.29` + `libwdi@1.5.1` + `hAI2ibTensorRT` (`12`) + `hAI2OpenVINO` (`7`) + `cuda`/`cudnn`/`nvinfer`/`openvino`/`libiomp5md` (`iomp-2025.1.0`)。
- **基础库（`7` 份）**：`openssl@3.5.8`、`merlic_sqlite.dll` (`6`) 等。

### 3.2 Top `licenseConcluded` 分布（`871` 包记录）
- `MIT` (**`287`**)、`NOASSERTION` (`121`)、`LicenseRef-Qt-Commercial` (`89`)、`Apache-2.0` (`40`)、`BSD-3-Clause` (`28`)、`BSL-1.0` (`22`)、`LicenseRef-MVTec-MERLIC-EULA` (`16`)、`BSD-2-Clause` (`16`)、`Zlib` (`13`)、`LicenseRef-MVTec-HALCON` (`12`)、`CC0-1.0` (`10`)、`LicenseRef-GenICam-License` (`9`)、`LicenseRef-MVTec-MERLIC` (`8`)、`LicenseRef-QtWebEngine-Chromium-WebEngine-Internal-Components` (`7`)、`LicenseRef-MVTec-HALCON-26.05.0` (`6`)、`LicenseRef-WIBU-EULA` (`5`)、`LicenseRef-BigDigits` (`5`)、`LicenseRef-NVIDIA-CUDA` (`4`)、`LicenseRef-QuaZip-LGPL-2.1-or-later-with-static-linking-exception` (`3`)、`LicenseRef-protobuf` (`3`)。

### 3.3 `third_party_projects.txt` vs SBOM 版本偏差 `[观测事实]`
- `ONNX`：`third_party_projects.txt` 列出 **`1.8.1`**，而阶段 6 核查的 `hAI2ibTensorRT.dll.spdx.json` 与 `hAI2OpenVINO.dll.spdx.json` 均为 **`1.16.2`**（不同子系统/历史条目并存）。
- 另注：`third_party_projects.txt` 含 `Abseil 20260526.0`、`ADS 113.0.33`、`libcurl 8.21.0`、`Libjpeg-turbo 3.1.0`、`libusb 1.0.29 (modified)`、`libwdi 1.5.1`。

---

## 4. 诚实边界

- `[未知项]` 按批准方案未对 `Qt6WebEngineCoreMVTec.dll`（`202.8 MB`）及 `help.zip`（`304.1 MB`）执行全量 REA 扫描；未联网触发更新检查端点，亦未打开“帮助 → 第三方许可”GUI 弹窗（因 Qt popup `QMenu` UIA 子树未露出，仅静态核验源文件与 Creator 菜单项）。
- `[未知项]` `help/manual/de-de` 条目数 (`4,977`) 超过其余三语约 `2.2` 倍的具体重复/历史原因未逐条解包比对。
