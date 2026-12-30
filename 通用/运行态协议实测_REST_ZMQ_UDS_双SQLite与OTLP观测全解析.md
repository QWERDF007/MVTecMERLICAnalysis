# MERLIC 26.10 运行态协议与 IPC 实测全解析（REST v1 / ZMQ-UDS / Directory Agent / 双 SQLite / Frontend Thrift & OTLP）

> **分析范围**：隔离沙箱实测 **`pMVREST.dll`（REST API v1 与内置 Web App）**、**`merlic_rte.exe` ↔ `merlic_communication_plugin_host.exe`（ZMQ/UDS 总线与插件宿主）**、**`merlic_directory_agent.exe`（服务发现、租约续约与 WebSocket 反向代理）**、**双套 `sqlpp11@0.66` SQLite 数据库（扩展图像库 `ext_images.db` 与 `.mudb` v2.1 用户管理模板库）**、以及 **`merlic_frontend.exe`（Thrift `0.25.0` 与 OpenTelemetry OTLP/HTTP `127.0.0.1:4318` 实测抓包）**。  
> **取证基线**：`D:\wt\MVTec\MERLIC-26.10`（严格只读，零修改安装文件与 `%APPDATA%\MVTec`）｜**REA 版本**：`rea-agents` **`7.2.0`**（累计 **`422`** 条 Evidence 记录，本轮新增 **`31`** 条，`unknowns=0`）｜**关联文档**：[Communicator_SDK、通信插件源码示例与REST多语言客户端架构深度解析.md](./Communicator_SDK、通信插件源码示例与REST多语言客户端架构深度解析.md) · [图像源配置与26.10通信架构深度解析.md](./图像源配置与26.10通信架构深度解析.md) · [MVApp参数结果、配方与扩展图像存储深度解析.md](./MVApp参数结果、配方与扩展图像存储深度解析.md) · [用户管理与SQLite插件架构深度解析.md](./用户管理与SQLite插件架构深度解析.md) · [MERLIC_Designer架构、视图系统与Frontend运行器深度解析.md](./MERLIC_Designer架构、视图系统与Frontend运行器深度解析.md) · [消息系统、错误处理与日志轮转机制深度解析.md](./消息系统、错误处理与日志轮转机制深度解析.md)  
> **合规与安全声明**：全程使用独立 `--ini` 与 `MERLIC_DIRECTORY_AGENT_CONFIG_DIR` 隔离实例（`rt-ipc-probe`），**未**读取或转储任何 `.mudb` `password` 字段、盐值字节或代码许可序列号；**未**执行 AxProtector/DRM 脱壳或提权抓包（未运行 `PktMon.exe`）。

---

## 0. 隔离实测环境、全景架构与证据边界

### 0.1 隔离拓扑与关键配置 `[观测事实]`

| 隔离组件 | 配置 / 命令行要点 | 实证效果 |
| :--- | :--- | :--- |
| **`MERLIC5.ini`（独立副本）** | `InstanceName=rt-ipc-probe`、`ConfigDir=<sb>\comm_cfg`、`PluginDir=D:\wt\MVTec\MERLIC-26.10\bin\x64-win64`、`Recipe0=observability_measure_distance_segment_circle_calibrated.mrcp`、`RTEStartupISMConfiguration=Obs_Configuration`、`UseLocalImageStore=true`、`LocalImageStorePath=<sb>\imgstore\ext_images.db`、`LocalImageStoreSize=6`、`ResultBufferSize=2`、`OtlpHttpEndpoint=127.0.0.1:4318`、`Threshold=trace` | `--ini` 参数自动以 INI 所在目录解析 `Configurations\`，实现零污染 `%APPDATA%\MVTec` 隔离 |
| **`directory_agent_config.jsonc`** | `TCP: { IP: "127.0.0.1", Port: 18080, TLS: null }`，`Logging.Directory=<sb>\logs` | 仅在回环地址暴露目录与 WebSocket 代理，未对外网卡监听 |
| **Plugin Host（由 RTE 拉起）** | `merlic_communication_plugin_host.exe --subprocess --rte_instance rt-ipc-probe --id 1 --plugin REST --plugin_dir D:\wt\MVTec\MERLIC-26.10\bin\x64-win64 --log-level debug --command_timeout 5000` | 由 `merlic_rte_setup.exe --ini <sb>\MERLIC5.ini` 添加并启动 `REST` 插件后生成 `comm_cfg\REST.json`（`1,182` B，含 `"Running": true`） |
| **Mock OTLP Collector** | 本地 Node.js HTTP 监听 `127.0.0.1:4318`，落盘原始 `POST /v1/traces` Protobuf 二进制包（`otlp_001..004.bin`） | Run #1 暴露系统 `HTTP_PROXY` 触发 `502` 时的 **fail-closed `Error` 保护**；Run #2 清空代理并设 `NO_PROXY=127.0.0.1,localhost` 后完整捕获 4 条 Span |

#### 图 ①：MERLIC 26.10 运行态多进程、AF_UNIX / ZMQ / HTTP / WS / OTLP 分层架构图

```mermaid
flowchart LR
    subgraph Clients["外部客户端与浏览器"]
        RESTC["REST Client / 内置 Web App\n(http://127.0.0.1:8040)"]
        FE["merlic_frontend.exe (未加壳)\nThrift 0.25.0 / CycleTime=50ms"]
        SETUP["merlic_rte_setup.exe\n(UI 配置与插件启停)"]
    end

    subgraph DA["服务发现与反向代理 (Boost.Beast 1.91.0)"]
        AGENT["merlic_directory_agent.exe\nTCP 127.0.0.1:18080\nUDS directory_agent/http"]
    end

    subgraph RTE_BUS["核心运行时与本地 AF_UNIX / ZMQ 总线 (零 TCP 监听)"]
        RTE["merlic_rte.exe\n(me-rt-ipc-probe: cmd/evt/lock/log\ncpm/fe/ism + sqlpp11@0.66)"]
        HOST["merlic_communication_plugin_host.exe\n(cph-PID/cfg, communicator.dll\nMeZMQ + cereal)"]
        PMVREST["pMVREST.dll (Rust axum 0.7.9\n5 tokio-runtime-worker 线程)"]
    end

    subgraph Storage_Obs["持久化与可观测性"]
        EXTDB["ext_images.db (SQLite 3.54.1)\nimage_pool 表"]
        MUDB[".mudb v2.1 (merlic_sqlite.dll)\n6 业务表模板"]
        OTLP["OTLP/HTTP Collector\n127.0.0.1:4318 /v1/traces"]
    end

    RESTC -->|"HTTP/1.1 明文 (无鉴权, CORS *)"| PMVREST
    PMVREST -. "嵌入同进程" .- HOST
    HOST <-->|"libzmq-mt-4_3_5.dll\nunix:///.../me-rt-ipc-probe/cpm/*"| RTE
    FE <-->|"ws://127.0.0.1:18080/instances/rt-ipc-probe/fe/svr"| AGENT
    AGENT <-->|"AF_UNIX 代理\nme-rt-ipc-probe/fe/svr"| RTE
    SETUP <-->|"cpm / ism AF_UNIX 或 WS"| AGENT
    RTE -->|"注册/每 ~10s 续约 (TTL=20s)"| AGENT
    RTE --> EXTDB
    RTE -. "运行期已加载 DLL" .-> MUDB
    RTE -->|"OTel-OTLP-Exporter-Cpp/1.28.0\nProtobuf (无压缩, 单 Span 同步)"| OTLP
```

### 0.2 四进程 REA `sample_windows_process` 运行态画像对比 `[观测事实]`

| 进程（采样 PID） | Evidence ID | 采样次数 / 加载模块 | 线程数（峰值→终值 / 具名线程） | 句柄数 | Private / Working Set（终值） | 关键运行期模块（实测） |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **`merlic_directory_agent.exe`** (`36612`) | `ev_b79224c7ae9f0251b8696801da2ed2c0dad9967813791c963e6590ada585b2c0` | `7` / **`26`** | `5 → 4`（0 具名） | `95` | `1,998,848` B / `10,559,488` B | `ws2_32.dll`, `libssl-3-x64.dll`, `libcrypto-3-x64.dll`（零 Qt） |
| **`merlic_communication_plugin_host.exe`** (`33796`) | `ev_f87b7681e0ed13ea8299b2e52d28235cd69ad0506d6cb62af670b06baf243a0c` | `7` / **`60`** | `24 → 24`（**`5` 个 `tokio-runtime-worker`**：`12264/30516/32720/33064/34428`） | `364` | `18,735,104` B / `31,731,712` B | `communicator.dll`, `libzmq-mt-4_3_5.dll`, **`pMVREST.dll`**, `ws2_32.dll`（零 Qt） |
| **`merlic_rte.exe`** (`35332`) | `ev_c308711886636da4af1bfa354038e50ddee82e66bd2861007ec935b6ec9d0ca4` | `7` / **`100`** | `71 → 71`（0 具名） | `614` | `297,177,088` B / `301,981,696` B | `libzmq-mt-4_3_5.dll`, `halcon{,c,cpp,dl}.dll`, **`plugins\usermanagement\merlic_sqlite.dll`**, `libssl`/`libcrypto`, `Qt6Core/Gui/Xml/Core5Compat`, `d3d11/12` |
| **`merlic_frontend.exe`** (`35932`) | `ev_98461dd02dead06240de6465a94b439a774e2e811223b4d9cc2bec38061e8767` | `9` / **`154`** | `57 → 50`（**`32964:MerlicClientWorkerThread`**, `19140:QThread`, `31036:QQmlThread`, `20404:QQuickPixmapReader`, `7` 个 `Thread (pooled)`） | `771 → 736` | `194,977,792` B / `201,867,264` B | `qopensslbackendMVTec.dll`, `libssl`/`libcrypto`, `ws2_32.dll`, `d3d9/11/12`, `D3DCompiler_47.dll`, `Qt6Quick*/Multimedia*` |

> **关键核验点**：虽然 `G3.3` 已证实 `merlic_rte.exe` 自身链接了 `sqlpp11@0.66` 用于 `ext_images.db`，但运行态模块快照（`ev_c3087118...`）同时证明 `merlic_rte.exe` **在运行期也加载了 `plugins\usermanagement\merlic_sqlite.dll`**（供加载含用户管理能力的 `.mvapp`/`.mudb` 使用，`[机制级推断]`）。

### 0.3 `inspect_file_strings` 离线字符串预扫（REA `7.2.0`） `[观测事实]`

| 二进制文件 | 大小 / SHA-256 | 参数 / 命中 | `inspect_file_strings` Parent EV | `inspect_analysis_view` Summary EV |
| :--- | :--- | :--- | :--- | :--- |
| `pMVREST.dll` | `6,138,744` B / `5ba86bcf40c5aae8...` | 窗口 `offset=4739072, length=425984`（`1,288` 条） | `ev_21929f88314e3bbd362dc87cdae2cdd15e55c222d4b50721a2104a377fe86960` | `ev_4b4c4bfbdefef3c1cce1a1054774f0128b2218f7067fa84457c821883ffef372` |
| `merlic_sqlite.dll` | `2,558,328` B / `78cb2f7cc9a98649...` | `min_length=6`（`7,010` 条） | `ev_041e88699ff260b7d3b95065a9f865cf3d6c94d7b27102f07135be802c05369c` | `ev_d1f43e1d04606ecb7c08c379e75662bb550ea6b54268f4a61ebdcdf35cef56bf` |
| `merlic_directory_agent.exe` | `4,486,008` B / `9c576346b0dd5c98...` | `min_length=6`（`7,727` 条） | `ev_146bad25a8b028c3675dc5454b12af6bf4b4056489d8350c96d87fb15a82f5a2` | `ev_474121c92627674c59d781238ba9bfbea42b140f8755bb5d899173e910924ee5` |
| `communicator.dll` | `1,124,216` B / `54410a7a8b027c41...` | `min_length=6`（`2,665` 条） | `ev_bd8d75efb7badd9a0cc11d800c6ee6bdc3459cd2ac679202995ba752c54160c5` | `ev_efd650c952dbeeab185938264f262d659eefc468218996501db11e4759abb948` |
| `merlic_communication_plugin_host.exe` | `15,225,720` B / `b175e3a19f8ce030...` | `min_length=10`（`24,203` 条） | `ev_09ae176a96ffd676022de1b7da043c3d28186f32d99c28cefa16a9ae38c6744c` | `ev_db15a14f5bdfe9d4e60d420f188b10dcfb9955057c3d36760b7501d2396f06f6` |
| `merlic_rte.exe` | `30,688,120` B / `0d756c2bcc6d44ab...` | `min_length=12`（`22,457` 条） | `ev_3c2e79b4a7684c4325e6cf40000bc9d7c216a40f4fd658c7ba40ad3ca4ae29a0` | `ev_b97b8d5a08718f07926f7f7998b148473c0c3c4a6b12c2c85bb2de93fbf8a895` |
| `merlic_frontend.exe` | `55,284,600` B / `d5daff7f845d7ebd...` | `min_length=14`（`29,242` 条） | `ev_e6ca91b650eeb8f6236e4ebf1c6d4731833f704481f49244a352cf4f2de2fdf6` | `ev_7a161caab7688a2a5d5c16a90387c904ef39005f92dd1e65a780a182fbec4023` |

---

## 1. `pMVREST.dll` REST API v1、高熵段闭环与 Built-in Web App 实测

### 1.1 高熵段（`offset 4,739,072`, `425,984` B）彻底闭环 `[观测事实]`

此前在 `R2` 中列为 `[未知项]` 的 `pMVREST.dll` 非 `.rsrc` 高熵块，本轮通过 `inspect_file_strings`（`ev_21929f88...` / `ev_4b4c4bfb...`）已完全证伪“加壳/密文”猜想：该区域实际是内嵌的 **Web 前端静态资源包**，包含：
- **`inter-{cyrillic,cyrillic-ext,greek,greek-ext,latin,latin-ext,vietnamese}-{400,700}-normal-*.woff/.woff2`**（`28` 个 WOFF/WOFF2 压缩字体资源，自 `0x48548c` 至 `0x4ebb95`）；
- **内置 SVG 图标与交互状态机图**：`/assets/merlic_icon-BXJ6mCR4.svg`（`0x4ed686`）、`/assets/merlic_mvtec_slogan_logo_grey-EFOiIuq9.svg`（`0x4ee543`）、`/assets/state-machine-B1QEl9rl.svg`（`0x4efcdb`，含 `.overlay_state_machine`）；
- **Swagger UI 与 SPA 前端**：`/apps/assets/index-Bv2kqb6Z.js`、`/apps/assets/index-Cg--c1IH.css`、以及 `@swagger-api/apidom-ast@1.11.6` / `swagger-client@3.38.2` / `openapi-path-templating` 许可声明。
- **Rust 源码与依赖栈证实**：字符串及运行日志捕获 **`rest-plugin\src\endpoints\{state_machine,events,jobs,recipes,results,errors}.rs`**、`tower_http::trace::on_request` / `on_response`、Crate 运行日志前缀 `[rest_plugin]`、以及 **`5` 个具名 `tokio-runtime-worker` 线程**（`ev_f87b7681...`）。

### 1.2 默认生成配置 `comm_cfg\REST.json`（`1,182` B） `[观测事实]`

经 `merlic_rte_setup.exe`（`observe_native_ui` `ev_f2396131...` / `ev_c5d2a216...` / `ev_7d345d1e...` / `ev_8ff7b7e9...`）添加并启动 `REST` 插件后落盘的原生 JSON 模板如下（注意重启 RTE 时若 `"Running": true` 会自动拉起宿主进程）：

```json
{
  "config": [{
    "AccessLevel": "monitor_and_control",
    "LogLevel": "debug",
    "Running": true,
    "UserParameter": {
      "ip": { "type": "String", "value": "127.0.0.1" },
      "port": { "type": "UInt16", "value": 8040 },
      "mount_web_app": { "type": "Bool", "value": true },
      "event_store_max_size_mb": { "type": "UInt64", "value": 64 },
      "result_store_max_size_mb": { "type": "UInt64", "value": 128 },
      "error_store_max_size_mb": { "type": "UInt64", "value": 16 },
      "gc_keep_percent": { "type": "Float", "value": 70.0 }
    }
  }],
  "info": { "name": "REST" }
}
```

### 1.3 OpenAPI `1.2.0`（OAS `3.1.0`）与全部 `19` 端点实测矩阵 `[观测事实]`

- **关键路由纠正**：`GET /openapi.yaml` 实际回退至 **SPA `index.html`（`512` B）**；真正的 OpenAPI 文档位于 **`GET /api/v1/openapi.yaml`（`200 OK`, `79,841` B, `1.07 ms`）**。Web App 路由为 `/apps/states`、`/apps/results`、`/apps/errors`、**`/apps/api`**（非 `/apps/api-docs`）、`/apps/about`。
- **安全与响应头特征**：
  - **无内建鉴权**：携带伪造 `Authorization: Bearer ...` 仍返回 **`200 OK`**；
  - **明文 HTTP/1.1 + 通配符 CORS**：`OPTIONS /api/v1/state_machine/actions` 返回 `200 OK`；全响应均附 **`access-control-allow-origin: *`** 与 **`access-control-expose-headers: *`**；
  - **会话重启检测头**：业务响应均附 **`x-event-session-id: 2c4f865c-4271-48fe-8967-2efcb80f8490`**（400 参数校验失败响应不带此头，如 `quality` 校验错误）。

| OpenAPI 路由 | 方法 | 实测 HTTP / 行为摘要（`p1_rest_transcript.jsonl` & `p1_rest_v2.jsonl`） |
| :--- | :---: | :--- |
| `/state_machine` | `GET` | `200` `{"state":"Ready","prepared_recipes":[0],"running_job":null}`（`0.65 ms`）；连续态返 `ContinuousExecution`；OTLP 失联后返 `Error` |
| `/state_machine/actions` | `POST` | `Stop` 在 `Ready` 态先返 **`200 {"action_id":7}`**，异步落定为 `Failed`（`code: 49`/`0x4131` `MV_CODE_ACTION_REJECTED` `Warning`）；`StartContinuous`/`ExecuteSingleJob` 误投此端点返 **`400 BadRequest`** |
| `/state_machine/actions/{action_id}/status` | `GET` | `200` `Pending` → `Succeeded` / `Failed`；**交叉查询配方动作 `action_id=55` 亦返 `200 {"status":"Succeeded"}`！** |
| `/recipes` | `GET` | `200` `188` B，列出 `recipe_id: 0` 描述信息 |
| `/recipes/actions` | `POST` | 实测 `StartSingleJob` × 8（`action_id=13..55`, `job_id=1..8`）、`StartContinuous`（`action_id=61`, `job_id=9`）、`UnprepareRecipe`（`9`）→ `Initialized`、`PrepareRecipe`（`10`）→ `Ready` |
| `/recipes/actions/{action_id}/status` | `GET` | `200` `Pending` → `Succeeded`；**交叉查询状态机 `Stop` 动作 `action_id=8`/`293` 亦返 `200`！** |
| `/jobs` · `/recipes/{recipe_id}/jobs` | `GET` | **强制要求 `?limit=`**（缺省返 **`400`**: `missing field 'limit'`）；加 `?limit=50` 返 `200`（`8` 条 `SingleJob` `Finished`） |
| `/jobs/{job_id}` · `/jobs/{job_id}/results` | `GET` | `/jobs/8` 返 `200`；`/jobs/8/results?limit=50` 返 `200`；未知 ID `/jobs/999999` 返 **`404 NotFound`** |
| `/events` · `/events/{event_id}` | `GET` | 强制 `?limit=`；`events?limit=50` 返 `StateChanged`/`JobStarted`/`AcquisitionDone`/`Result`/`Ready` 事件流（注意 `AcquisitionDone`/`Result` 的 `origin` 为 `Device(4294967295)`）；未知 ID 返 `404` |
| `/results` · `/results/{result_id}` · `/recipes/{recipe_id}/results` | `GET` | 强制 `?limit=`；实测 `observability_*.mvapp` 含 `processing_times`（采集 `3.4–3.8 ms` / 处理 `9.6–13.7 ms`），`content: {}`、`data_components: {}`；未知 ID 返 `404` |
| `/results/{result_id}/data/{data_index}.png` | `GET` | 因 `data_components` 为空返 `404`；传 **`?quality=75` 优先触发 `400`**: `The query parameter 'quality' is only applicable when requesting a JPEG image` |
| `/results/{result_id}/data/{data_index}.jpg` | `GET` | 同上返 `404`（含 `?quality=75`；因样本无图像导出组件，未观测 `200` 二进制流） |
| `/errors` · `/errors/{error_id}` | `GET` | 强制 `?limit=`；`errors?limit=50` 返 `error_id=0/1`（`MV_CODE_ACTION_REJECTED`, `code: 49`, `Warning`）及 Run #1 中 `error_id=2`（`MV_CODE_CONNECTION_LOST`, `code: 21`, `Critical`）；未知 ID 返 `404` |

### 1.4 源码 Bug 实机复现：`action_status/index.html` 的 `Stop` 误轮询真相 `[观测事实]`

此前静态审核在 `examples\rest_plugin_clients\web\action_status\index.html`（L226–232）发现客户端将 `Stop` `POST` 至 `/state_machine/actions` 后却轮询 `/recipes/actions/{id}/status`。本轮在两个场景实测复现出**关键运行期真相**：
1. **`Ready` 态非法 `Stop`（`action_id=8`）**：误路径 `GET /api/v1/recipes/actions/8/status` 返回 `200 {"status":"Pending","errors":[]}`（与正路径完全一致，最终落定 `Failed` `code: 49`）。
2. **`ContinuousExecution` 态合法 `Stop`（`action_id=293`）**：误路径与正路径同时从 `200 Pending` 落定为 **`200 {"status":"Succeeded","errors":[]}`**（连续作业 `job_id=9` 共产出结果至 `result_id=86`、事件至 `event_id=213`）。
3. **反向交叉验证（`StartSingleJob`, `action_id=55`）**：在状态机端点 `GET /api/v1/state_machine/actions/55/status` 查询配方动作 ID，同样返回 **`200 {"status":"Succeeded","errors":[]}`**。
- **机制判定 `[机制级推断]`**：`pMVREST.dll` 底层将 `state_machine` 与 `recipes` 两类异步动作存入**同一张全局内存动作表（未按路由类别过滤 `action_id`）**；因此原厂示例虽然路由写错，但运行期**静默成功**，一旦未来版本收紧路由隔离则会立刻报错。

#### 图 ②：REST v1 生命周期与 `Stop` 误轮询双路由共享动作表实证时序图

```mermaid
sequenceDiagram
    participant C as REST Probe / 示例 Web Client
    participant R as pMVREST.dll (:8040 内存动作表)
    participant RTE as merlic_rte.exe

    C->>R: POST /api/v1/state_machine/actions {"action":"Stop"} (Ready 态)
    R-->>C: 200 {"action_id":8}
    C->>R: GET /api/v1/recipes/actions/8/status (误用路由)
    R-->>C: 200 {"status":"Pending"} (命中同一共享表)
    RTE-->>R: ActionRejected (0x4131, code=49, Warning)
    C->>R: GET /api/v1/state_machine/actions/8/status (正确路由)
    R-->>C: 200 {"status":"Failed","errors":[code:49]}

    C->>R: POST /api/v1/recipes/actions {"action":"StartContinuous","recipe_id":0}
    R-->>C: 200 {"action_id":61,"job_id":9}
    C->>R: POST /api/v1/state_machine/actions {"action":"Stop"}
    R-->>C: 200 {"action_id":293}
    par 误路径与正路径并查
        C->>R: GET /api/v1/recipes/actions/293/status
        R-->>C: 200 {"status":"Succeeded"}
    and
        C->>R: GET /api/v1/state_machine/actions/293/status
        R-->>C: 200 {"status":"Succeeded"}
    end
    Note over R: 反向验证 StartSingleJob action_id=55 经 /state_machine/actions/55/status 亦返 200 Succeeded
```

### 1.5 内置 REST Web App 实机截图（4 张独立正文铺图） `[观测事实]`

#### 图 1：REST Web App `/apps/states` 状态机视图（交互式 SVG 状态图）

![MERLIC REST Web App 状态机视图实机截图](./images/rt_rest_states.png)

#### 图 2：REST Web App `/apps/results` 结果列表视图

![MERLIC REST Web App 结果列表视图实机截图](./images/rt_rest_results.png)

#### 图 3：REST Web App `/apps/errors` 错误列表视图（含 `MV_CODE_ACTION_REJECTED` 记录）

![MERLIC REST Web App 错误列表视图实机截图](./images/rt_rest_errors.png)

#### 图 4：REST Web App `/apps/api` 内置 Swagger UI 文档视图（OpenAPI `1.2.0` / OAS `3.1.0`）

![MERLIC REST Web App API Docs 视图实机截图](./images/rt_rest_api_docs.png)

---

## 2. ZMQ/UDS 本地总线、`REST` 插件宿主与 `merlic_directory_agent.exe` 实测

### 2.1 `me-rt-ipc-probe` 目录下的 `AF_UNIX` 套接字布局 `[观测事实]`

- 当通过 `--name rt-ipc-probe`（或 INI `InstanceName`）指定实例名时，目录为 `C:\ProgramData\MERLIC_dihuge\me-rt-ipc-probe\`（而非随机 UUID）；实测 **`merlic_rte.exe` 监听零 TCP 端口**（纯 AF_UNIX，外部许可客户端连接 `::1:22350` CodeMeter，不经 `merlic_frontend.exe`）。
- 套接字文件布局（均为 `0` B 的 `AF_UNIX` ReparsePoint）：
  - **根目录（4）**：`cmd`、`evt`、`lock`、`log`；
  - **`cpm\`（2–3）**：`ev1`、`req`（Directory Agent JSON 声明含 `ev1`、`ev2`、`req`）；
  - **`fe\`（1）**：`svr`；
  - **`ism\`（3）**：`ev1`、`ev2`、`req`；
  - **插件宿主启动后新增**：`cph-<pid>\cfg`。
- **序列化协议栈预扫实证**（`ev_09ae176a...` / `ev_db15a14f...`）：`merlic_communication_plugin_host.exe` 内部集成 `MeZMQ` + **`cereal::BinaryInputArchive` / `JSONInputArchive` / `BinaryOutputArchive` / `JSONOutputArchive`**，经 `libzmq-mt-4_3_5.dll` 与 `merlic_rte.exe` 交互，并静态加载 `communicator.dll`（`ev_bd8d75ef...` / `ev_efd650c9...`，含 `MV_CODE_PREP_RECIPE` / `MV_CODE_UNPREP_RECIPE` 与 `MVInfo` / `MVInit_V2` 校验提示）。

### 2.2 `merlic_directory_agent.exe`（Boost.Beast `1.91.0`）服务注册、续约与 WS 代理 `[观测事实]`

1. **双监听与源码栈实证**（`ev_146bad25...` / `ev_474121c9...` + 日志）：
   - `Listening for connections on tcp://127.0.0.1:18080`
   - `Listening for connections on unix:///C:/ProgramData/MERLIC_dihuge/directory_agent/http`
   - 预扫字符串与错误栈确认编译自 **`boost_1_91_0` (`boost/beast/websocket/impl/*.hpp` + `win_iocp_socket_recv_op.hpp`)**，使用 `boost::asio::local::stream_protocol` 实现 AF_UNIX 流桥接。
2. **Creator vs RTE 注册服务差异（实抓 JSON 对比）**：
   - **`MERLIC Creator`**（`p2_da_instances_creator.json`，`internal: true`，随机 UUID 名）：仅注册 **`2`** 项服务——`fe` (`v1.0`, `merlicfrontend+ws`) 与 `ism` (`v2.0`, `merlicrtesetup+ws`)。
   - **`MERLIC RTE`**（`p2_da_instances_rte.json`，无 `internal` 字段，实例名 `rt-ipc-probe`）：注册 **`3`** 项服务——**`cpm`** (`v2.0`, `merlicrtesetup+ws`, 端点 `ev1/ev2/req`)、`fe` (`v1.0`, 端点 `svr`)、`ism` (`v2.0`, 端点 `ev1/ev2/req`)。
3. **租约 TTL 与续约周期实测**：
   - 初始注册 `TTL=20s`；
   - **Run #1**（`merlic_directory_agent.1.log`，**`n=146`** 次续约样本）：最小 **`9,911 ms`**、最大 **`10,097 ms`**、均值 **`9,999.8 ms`**；
   - **Run #2**（`merlic_directory_agent.log`，`n=6` 次 / `5` 间隔：`[9960, 10062, 9970, 9957, 9976]` ms）：均值 **`9,985.0 ms`**；
   - 精准证实 **`~10.0 s` 续约（恰为 `TTL=20s` 的一半）**。
4. **Live WebSocket ↔ AF_UNIX 代理**：
   - 连接建立日志：`[connection #568] Starting WebSocket proxy session: ws://127.0.0.1:18080/instances/rt-ipc-probe/fe/svr <-> unix:///C:/ProgramData/MERLIC_dihuge/me-rt-ipc-probe/fe/svr`；
   - 对应 RTE 日志：`Client requests connection from :0.`；
   - 断开异常日志：Boost.Asio `win_iocp_socket_recv_op.hpp:90` 捕获 `system:10054`（远程主机强迫关闭连接）。

#### 图 ③：RTE、Plugin Host 与 Directory Agent 服务注册、续约及 WebSocket 代理时序图

```mermaid
sequenceDiagram
    participant RTE as merlic_rte.exe (me-rt-ipc-probe)
    participant DA as merlic_directory_agent.exe (:18080 + UDS)
    participant HOST as plugin_host.exe (cph-PID)
    participant FE as merlic_frontend.exe

    RTE->>DA: 注册实例 rt-ipc-probe: cpm/fe/ism (TTL=20s)
    loop 每 ~10.0s (实测均值 9985–9999.8 ms)
        RTE->>DA: renewed lease: cpm, fe, ism (TTL=20s)
    end
    RTE->>HOST: 拉起 --subprocess --rte_instance rt-ipc-probe --id 1 --plugin REST
    HOST->>HOST: 创建 cph-PID/cfg 并加载 pMVREST.dll (5 tokio 线程)
    HOST->>RTE: libzmq + MeZMQ/cereal (cpm/ev1, req)
    FE->>DA: WS 握手 ws://127.0.0.1:18080/instances/rt-ipc-probe/fe/svr
    DA->>RTE: AF_UNIX 透传至 me-rt-ipc-probe/fe/svr
    RTE-->>FE: 接收连接 (Client requests connection from :0)
```

---

## 3. 双套 `sqlpp11@0.66` SQLite 数据库 Schema 实证（REA `inspect_sqlite_database`）

本轮使用 REA `7.2.0` 的 `inspect_sqlite_database`（SQLite **`3.54.1`**，UTF-8）直接读取了 RTE 新建的磁盘扩展图像库与从 `merlic_sqlite.dll` Qt `qrc` zlib 流（`@0x1cad68`, 压缩 `804` B → 解压 `11,264` B）提取的 `.mudb` 模板库，彻底澄清两套 `sqlpp11@0.66` 的表结构边界：

### 3.1 扩展图像存储库 `ext_images.db`（`merlic_rte.exe`） `[观测事实]`

- **文件特征**：`8,192` B，SHA-256 `e7e7466e7bd5033bf2c076a5372462a5ca1cb0cf78a1d92b1c9da1adf97eb0b7`；Evidence ID **`ev_25cb4c7740bda69c34a1e657ef6494b67bc4cca53ee013b8ec88622c845cc8b6`**。
- **关键参数语义**：`[ProcessIntegration] LocalImageStorePath` 为**完整 `.db` 文件路径**（并非目录）；`LocalImageStoreSize` 为**最大图像张数**（默认 `100`，本实测设 `6`）。
- **完整 DDL（仅 `1` 张表，`0` 索引 / `0` 视图 / `0` 触发器）**：

```sql
CREATE TABLE image_pool (
  "id" INTEGER PRIMARY KEY,
  "unique_id" INTEGER NOT NULL,
  image BLOB NOT NULL
)
```

> 说明：因 `observability_measure_distance_segment_circle_calibrated.mvapp` 无导出图像组件（`data_components: {}`），运行期间该表保持 `0` 行；BLOB 内部编码（是否为 `HSerializedItem` 或原始图像字节）与淘汰 SQL 未触发观测，保留为 `[未知项]`。

### 3.2 用户管理数据库模板 `.mudb` v2.1（`merlic_sqlite.dll`） `[观测事实]`

- **文件特征**：`template_extracted.mudb`，`11,264` B，SHA-256 `dfc3265db9e2bea0ed8f16b1e1af62d03ef8861eaf08b9329169fd0959b1ceb5`；全库 Schema Evidence ID **`ev_615a4fd31d7c78492bdcd6cbcb9335af5ae9be5d16160bc9e940e5c6510c0968`**（`6` 业务表 + `sqlite_sequence`，`0` 索引 / `0` 视图 / `0` 触发器）。

| 表名 | 单表查询 Evidence ID | 主键 / 外键约束 | 模板默认非敏感行（**已排除 `password` 列**） |
| :--- | :--- | :--- | :--- |
| **`information`** | `ev_a345b3d3a59ca023f52051092696183f27b6570671444922cb335dfad3f8af11` | `version TEXT NOT NULL`, `version_number TEXT NOT NULL` | `("VERSION", "2.1")` |
| **`users`** | `ev_dcc4f3ca5c83d9084432c78aee69dfa2f33fed94c771458829a83e375f12679a` | `id PK AUTOINCREMENT`, `name`, `password`（**排除未读**）, `allow_password_change DEFAULT '0'` | `(id=1, name="admin", allow_password_change=1)` |
| **`usergroups`** | `ev_303ca856947627b3b49bccbd6866428c285acb1964dcaa711a39845f87463f9d` | `id PK AUTOINCREMENT`, `name`, `view_id`, `type`, `description`, `display_order DEFAULT '0'` | `(id=1, name="administrator", view_id=0, type=0, description=NULL, display_order=0)` |
| **`user_usergroup`** | `ev_36c31d09d537fce63ca091be0c6cf05b0480b6a659fa06fffdc0111267308a73` | `FK(user_id → users.id)`, `FK(group_id → usergroups.id)` | `(user_id=1, group_id=1)` |
| **`usergroup_viewaccess`** | `ev_290077a2c21bbac37b4a1a3f55408ab314e1ba501cd4635f4c43663724d11961` | `FK(group_id → usergroups.id)`, `view_id`, `access DEFAULT '0'` | `(group_id=1, view_id=0, access=2)` |
| **`user_preferences`** | `ev_e3919f26fb5ae8a88899767656c809eb5825d5dd8592b3473e8108425c457749` | `FK(user_id → users.id)`, `key`, `value` | `0` 行 |

> 合规注记：预扫字符串（`ev_041e8869...`）仅定位了 `:/usermanagement_template.mudb`、`CREATE TABLE IF NOT EXISTS ...` DDL 与标识符 `salt1`（偏移 `0x1de428`），**未**提取或分析密码哈希算法、盐值或 `admin` 默认口令。

---

## 4. `merlic_frontend.exe`（Thrift `0.25.0`）与 OpenTelemetry OTLP/HTTP 实测

### 4.1 Frontend 实机画面、Thrift 协议栈与写锁状态机 `[观测事实]`

#### 图 5：`merlic_frontend.exe` 经 Directory Agent WebSocket 代理连接隔离 RTE 实机截图

![MERLIC Frontend 连接 rt-ipc-probe 实机截图](./images/rt_frontend_live.png)

- **UI 与进程证据**：`observe_native_ui`（`ev_00d076fddc2b3a01fc5908d52cfbbc6ea7e4131506784e6531dc8ae52c186a86`，标题 `Measure Distance Between Edge and Circle`，`16` 个 UIA 节点）；`sample_windows_process`（`ev_98461dd0...`）实证具名工作线程 **`32964:MerlicClientWorkerThread`**。
- **Thrift `0.25.0` 协议栈证实**（`ev_e6ca91b6...` / `ev_7a161caa...`）：`TSocket` + `TBufferedTransport` + `TBinaryProtocolT<TTransport, TNetworkBigEndian>` + `TMultiplexedProtocol`，方法参数类包括 `MerlicProvider_acquireWriteLock_pargs`、`MerlicProvider_releaseWriteLock_pargs`、`MerlicProvider_releaseWriteLockAndSave_pargs`。
- **双跳写锁与交替轮询节拍**（RTE Trace 日志实测）：
  - **获取写锁**：`RequestFrontendAccess` → `Ready` → **`Preoperational`** → **`FrontendAccess`**；释放时触发 `ReleaseFrontendAccess` 并反向切回；
  - **轮询节拍**：`Server.Client 0(:0)` 线程交替打印 `Queried runtime data.` 与 `Queried ROI data.`，交替间隔 **`46.5–52.0 ms`**（两次同类型 `Queried runtime data.` 间约 `98–100 ms`，对应 `[Frontend] CycleTime=50 ms` 默认配置）。

### 4.2 OTLP/HTTP `127.0.0.1:4318` 实抓解码与 **Fail-Closed `Error` 保护机制** `[观测事实]`

1. **传输协议实证**：`POST /v1/traces`，`User-Agent: OTel-OTLP-Exporter-Cpp/1.28.0`，`Content-Type: application/x-protobuf`，**无压缩**，且为 **`SimpleSpanProcessor`（每条 Span 结束即单独发送 1 次 HTTP POST，每次仅 `1` 个 Span）**！
2. **重大运行期发现——Fail-Closed 安全门闩**（Run #1 继承系统 `HTTP_PROXY` 返回 `502` 时实抓，`p4_otlp_failclosed_excerpt.log`）：
   - `[OTLP TRACE HTTP Exporter] ERROR: Export 1 trace span(s) error: 1`
   - `CRITICAL;PI;MERLIC fired EventError (Failed to export observability data. The configured OTLP endpoint is unreachable. RTE entered the "Error" state to prevent unmonitored operations. Verify the network/collector health, then command "Reset". This will unprepare the current recipe.)`
   - 状态机立即从 `FrontendAccess` 强切 **`Error`**（REST `/errors` 记录 `error_id: 2`, `code: 21`, `0x1115`, **`MV_CODE_CONNECTION_LOST`**, `Critical`），**拒绝在失去观测能力时继续受控运行**！
3. **完整解码的 4 条 Protobuf Trace Span（Run #2，共 `2,696` B）**：
   - 公共 `Resource` 属性：`service.name="MERLIC RTE"`、`service.instance.id="rt-ipc-probe"`、`service.version="26.10.0 (2026-10-14)"`、`process.pid=35276`、`process.owner="dihuge"`、`process.executable.path="D:\wt\MVTec\MERLIC-26.10\bin\x64-win64\merlic_rte.exe"`、`telemetry.sdk.{language="cpp", name="opentelemetry", version="1.28.0"}`；
   - 同一 **`trace_id = f51796fbd4ec26269f087370b1e2ccc5`**：

| 序号 / 文件（字节） | Span 名称 / Scope | `span_id` → `parent_span_id` | UTC 时间窗口 / 持续时长 | 关键属性（实解） |
| :--- | :--- | :--- | :--- | :--- |
| **`otlp_001.bin`** (`551` B) | `acquire_write_access`<br>`merlic.server.client_session` | `d5b4433b6539ccc8` → `564601c027593ad4` | `02:42:31.772Z–.773Z` (**`0.9829 ms`**) | `merlic.client.release_action="Save dialog"` |
| **`otlp_002.bin`** (`723` B) | `set_parameter_value`<br>**`MeSharedGui::UndoCommand::Tracer`** | `71d497ee947e24d8` → `564601c027593ad4` | `02:42:33.992Z–.993Z` (**`0.8087 ms`**) | `Minimum_Threshold (Parameter)` / `Define Thresholds (Evaluate_Expression)`: **`16.2` → `16.3`** |
| **`otlp_003.bin`** (`751` B) | `set_parameter_value`<br>**`MeSharedGui::UndoCommand::Tracer`** | `6bd099a0ff6479e3` → `564601c027593ad4` | `02:42:36.151Z–.152Z` (**`0.7861 ms`**) | `Minimum_Threshold (Parameter)` / `Define Thresholds (Evaluate_Expression)`: **`16.3` → `16.400000000000002`**（IEEE 754 浮点尾差直出） |
| **`otlp_004.bin`** (`671` B) | **`write_access_mode`**（根 Span）<br>`merlic.server.client_session` | `564601c027593ad4` → `null` | `02:42:31.772Z–02:42:49.393Z` (**`17,621.332 ms`**) | `merlic.user.name=""`, `merlic.user.groups=""`, `merlic.client.id=0`, `merlic.session.id=0`, `merlic.client.info="Client 0(:0)"`, `merlic.client.release_action="Save dialog"` |

#### 图 ④：双 SQLite 归属分流与 OTLP/HTTP 同步上报及 Fail-Closed 保护流程图

```mermaid
flowchart TD
    subgraph SQLiteStacks["双套 sqlpp11@0.66 SQLite 存储分流"]
        RTE_DB["merlic_rte.exe (自身静态链接)"] --> EXT["ext_images.db (LocalImageStorePath)\nimage_pool(id, unique_id, image BLOB)"]
        PLUG_DB["merlic_sqlite.dll (运行期加载 Qt 插件)"] --> MU["*.mudb v2.1 (用户管理库)\ninformation / users / usergroups\nuser_usergroup / usergroup_viewaccess / user_preferences"]
    end

    subgraph OTLPFlow["OTLP/HTTP 单 Span 同步导出与保护"]
        ACT["Frontend 写锁会话与参数变更\n(MeSharedGui::UndoCommand::Tracer)"] --> EXP["OTel-OTLP-Exporter-Cpp/1.28.0\nPOST /v1/traces (Protobuf, 无压缩)"]
        EXP --> RES{"Collector 返回 2xx?"}
        RES -- "是 (Run #2)" --> OK["Trace 日志: Export 1 trace span(s) success"]
        RES -- "否 (Run #1 HTTP 502)" --> FAIL["CRITICAL: MV_CODE_CONNECTION_LOST (0x1115)\n强制切入 Error 状态防止无监控运行"]
    end
```

---

## 5. `[观测事实]` / `[机制级推断]` / `[未知项]` 诚实边界汇总

- **`[观测事实]`**：本文全部 31 个新增 REA `7.2.0` Evidence ID（完整清单与 SHA-256 见 [REA与实机取证台账.md](../附录/REA与实机取证台账.md)）、OpenAPI `1.2.0` 19 端点响应、5 张独立正文截图、`me-rt-ipc-probe` 套接字布局、Directory Agent 续约均值（`9,985.0–9,999.8 ms`）、双 SQLite DDL 与非敏感模板行、Frontend Thrift 符号与 `~50 ms` 交替轮询、OTLP 4 条 Protobuf 解码 Span 及 `502` fail-closed `Error` 日志。
- **`[机制级推断]`**：(1) `pMVREST.dll` 的 `/state_machine/actions/{id}/status` 与 `/recipes/actions/{id}/status` 共享统一内存动作表而未校验类别，导致客户端误轮询 Bug 静默成功；(2) `merlic_rte.exe` 运行期加载 `merlic_sqlite.dll` 用于支撑带用户管理 `.mvapp` 的 `.mudb` 校验；(3) `OTel-OTLP-Exporter-Cpp` 采用 `SimpleSpanProcessor`（每次单 Span 无压缩同步上报）。
- **`[未知项]`**：
  1. `observability_*.mvapp` 未配置图像导出组件（`data_components: {}`），因此 REST `GET /api/v1/results/{id}/data/0.{png,jpg}` 返回 `200 OK` 二进制图像流及 `ext_images.db` `image_pool` 非空 BLOB 编码/FIFO 淘汰行为尚未实测；
  2. `.mudb` 取自内嵌 `usermanagement_template.mudb` 模板，未通过 Designer 创建真实用户账户，亦未分析密码哈希算法或盐值；
  3. 本轮未执行提权抓包（`PktMon.exe`），故 AF_UNIX 内部 `MeZMQ`/`cereal` 二进制帧字节流与 WebSocket 内 `Thrift` 二进制帧载荷未逐帧解包；
  4. `pMVREST.dll` Rust 机器码未反编译。
