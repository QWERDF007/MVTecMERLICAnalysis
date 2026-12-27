# 用户管理与 SQLite 插件架构深度解析（`G3.3`）

> **专题编号**：`G3.3`（阶段 7）｜**分析基线**：`bin\x64-win64\plugins\usermanagement\merlic_sqlite.dll`（`2,558,328` B）、`sboms\x64-win64\merlic_sqlite.dll.spdx.json`、`MERLICLogin` / `MERLICChangePassword` / `MERLICWriteAccessSwitch`  
> **关联文档**：[MVApp参数结果、配方与扩展图像存储深度解析.md](./MVApp参数结果、配方与扩展图像存储深度解析.md)（`G2.2`）｜[Frontend小组件体系与24个MVWidget资源深度解析.md](./Frontend小组件体系与24个MVWidget资源深度解析.md)（`G3.2`）

---

## 1. `merlic_sqlite.dll` REA 静态画像 `[观测事实]`

| 维度 | 实测结果 | Evidence ID / 来源 |
| :--- | :--- | :--- |
| 文件路径 | `bin\x64-win64\plugins\usermanagement\merlic_sqlite.dll` | — |
| 体积 / SHA-256 | `2,558,328` B / `78cb2f7cc9a98649514a5b33cc4c22bac8d79e24ad3c2f687d0e72eb0a857f7d` | — |
| 熵值 | **`6.1867`**（**未加壳**，`625` 块 / `11` 高熵段位于尾部） | 摘要 `ev_ecce112f914862c55ad7a6afee915d3917af7aaa95e6b50540517b0f639e4182`<br>parent `ev_1a45221076394710e29d8a82e391592e7a57998fadbfa8ebd734a8b2c89bde50` |
| 导出表（2 项） | **`qt_plugin_instance`**、**`qt_plugin_query_metadata_v2`** | 阶段 1 `ev_f96fc7a0c316dd2d12d7a9c58daf5ca5663b4bc2ace989a20fb23508ab5e3615` |
| 导入表（`11` DLL / `298` 函数，0 delay-load） | **`Qt6CoreMVTec.dll` (81)**、`KERNEL32.dll` (86)、`MSVCP140.dll` (55)、`VCRUNTIME140*.dll` (21)、6 个 `api-ms-win-crt-*` (55)；`imphash`: `078027154a1ea048a93b33ab36ed3eeb` | `ev_e30ec78f9db411295ae06eb2b732fe9da61cb0afe5623c0c0196ce21ca3bb0c5` |
| SPDX SBOM（6 包） | `MVTec MERLIC SQLite Plugin Library@26.10.0`、`sqlpp11@0.66` (`BSD-2-Clause`)、`date@3.0.4` (`MIT`)、`boost@1.91.0` (`BSL-1.0`)、`fmt@12.2.0` (`MIT`)、`rapidjson@1.1.0+...` (`MIT`) | `sboms\x64-win64\merlic_sqlite.dll.spdx.json` |

### 关键架构实证
1. **静态编译 SQLite（零外部 `sqlite3.dll` / `Qt6Sql*`）`[观测事实]`**：`merlic_sqlite.dll` 仅导入 `Qt6CoreMVTec.dll` 与操作系统/CRT 库，**完全不依赖** `sqlite3.dll` 或 `Qt6SqlMVTec.dll`，结合 SBOM 中的 **`sqlpp11@0.66`** 可确认其采用 `sqlpp11` C++ 类型安全 SQL DSL 封装内嵌静态 SQLite 引擎（`2.56 MB` 体积正与静态 SQLite + Boost/sqlpp11 吻合，`[机制级推断]`）。
2. **与阶段 2 `G2.2`（扩展图像存储数据库）的交叉澄清 `[观测事实]`**：核查 `merlic_rte.exe.spdx.json` 发现 **`merlic_rte.exe` 本身同样直接链接了 `sqlpp11@0.66` 与 `date@3.0.4`**（而 `merlic_creator.exe.spdx.json` 中无 `sqlpp11`）。因此：
   - `plugins\usermanagement\merlic_sqlite.dll` 专司 **Frontend 用户管理 `.mudb` 数据库**插件（通过 Qt 插件接口加载）；
   - `merlic_rte.exe` 的扩展图像存储数据库由 RTE 进程内自身依赖的 `sqlpp11`/SQLite 独立承担，不依赖 `plugins\usermanagement\merlic_sqlite.dll`。

---

## 2. 用户管理功能模型与 `.mudb` 数据库 `[观测事实]`

依据 `enabling_user_management.html`、`defining_user_settings.html`、`user_login_in_frontend.html` 与 `write_access_in_frontend.html`：

| 机制 | 行为与约束 |
| :--- | :--- |
| **持久化文件** | 与 `.mvapp` **同名、同目录**，后缀为 **`.mudb`**（`MERLIC User Database`）。删除或移动 `.mudb` 后重新启用会新建空白库。 |
| **默认状态** | 默认关闭（`<userManagement enable="false"/>`），所有用户均拥有 Frontend 全视图读写权限；实测 `37` 份官方示例均未附带 `.mudb`。 |
| **启停约束** | 在 Designer `用户管理 → 启用用户管理` 切换；**停用时必须输入管理员密码**。 |
| **账号与群组模型** | 支持新建用户、密码、`"允许用户更改密码"` 标志、群组拖拽分配（**每用户最多隶属 1 个群组**）；按**视图（View）**粒度授予 `读写` / `只读` / `无访问权限`（无权限视图在 Frontend 隐藏）。 |
| **日志匿名化** | `MERLIC5.ini` `[Server]` 段暴露 `AnonymizeFrontendLog=false`（默认记录执行变更的用户名；设 `true` 则匿名化）。 |

---

## 3. 运行期控件协同与写锁（Write Lock）架构 `[观测事实]`

```mermaid
sequenceDiagram
  participant User as 操作员 (Frontend)
  participant QML as MERLICLogin / ChangePassword / WriteAccessSwitch
  participant Server as Creator / RTE Frontend Server
  participant DB as .mudb (merlic_sqlite.dll)
  User->>QML: 输入凭据 / 点击登录
  QML->>Server: merlicClientViewModel.doLogin(...)
  Server->>DB: 验证账号与群组视图权限（Qt 插件）
  DB-->>Server: 视图权限 (RW / RO / Hidden) + allowChangePwd
  Server-->>QML: 更新可见视图与 writeIsPermitted
  opt 生产态连接 MERLIC RTE
    User->>QML: 切换 WriteAccessSwitch
    QML->>Server: acquireWriteLock() / releaseWriteLock()
    Note over Server: 互斥锁定其余 Frontend（WriteLockTimeout=10000ms）
  end
```

- **默认写权限差异**：Frontend 连接 **Creator** 时自动授予写权限；连接 **RTE** 时默认禁用写权限（控制权归 PLC/通信插件），必须由设计者在 MVApp 中放置 **`MERLICWriteAccessSwitch`**（且可置于仅特定群组可见的受限视图中）才能临时获取写锁。
- **并发互斥**：`[Server] MaxConnections=10`、`WriteLockTimeout=10000 [ms]`；单实例交互时锁定其他并发 Frontend，空闲超时后释放写锁。
- **对应 `RuntimeOnly` 小组件**（详见 `G3.2`）：
  - `MERLICLogin.mvwidget` → `merlicClientViewModel.doLogin`
  - `MERLICChangePassword.mvwidget` → `merlicClientViewModel.currentUser`、`doPasswordChange`
  - `MERLICWriteAccessSwitch.mvwidget` → `merlicClientViewModel.acquireWriteLock`、`releaseWriteLock`

---

## 4. 诚实边界

- `[未知项]` 因未创建或读取真实 `.mudb` 文件（避免修改环境及触碰用户凭据），`.mudb` 的内部表结构、密码哈希算法及盐值未做静态/动态分析。
- `[未知项]` 本机无原生反编译引擎，未反编译 `merlic_sqlite.dll` 内 `sqlpp11` 查询语句及 Qt 插件元数据 JSON。
