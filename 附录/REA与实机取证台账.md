# MERLIC 26.10 REA 与实机取证台账

> **定位**：集中保存原 [探索进度与缺口总表.md](../探索进度与缺口总表.md) 第 `0.2–0.17` 节的全部历史 `rea-agents` v6.10.1 Evidence ID 与 Windows UIA / `PrintWindow` 实机核验摘要，以及后续 `A0–A9` 审核重构阶段新增的 REA 证据与边界记录。  
> **证据纪律**：严格区分 `[观测事实]` / `[机制级推断]` / `[未知项]`；所有 `Evidence ID` 原样保留，不将静态导出/导入检查表述为已观测运行态或已完成原生反编译。

---

## A0 阶段审核基线 REA 导出符号补采台账 `[观测事实]`

> 说明：执行 `A0` 前先检查当前 MCP 会话（`get_evidence_bundle` 命中 `315` 条历史记录），直接复用已保留的 `halconcpp.dll` 与 `hdevenginecpp.dll` 导出 Evidence，仅对原台账缺失导出记录的 `halcon.dll` 与 `halcondl.dll` 补采 `inspect_native_exports`；结果已汇总为 `audit_halcon_exports.json` 供 `audit_halcon_symbols.ps1` 全程核验。

| 目标文件 | 大小 / SHA-256 | REA 操作与 Evidence ID | 导出数 / 核心实证结论 |
| :--- | :--- | :--- | :--- |
| `bin\x64-win64\halcon.dll` | `73,696,632` B<br>`91678330dc0862ef23352c0ca2bee4b88b2582a0aa323c2f2355056e7eb26c61` | `inspect_native_exports`: `ev_5e4c12518f1d0e18a7d4761c35a27605885e6fe12b4032bd6536c53992150ace`<br>summary: `ev_eb0ba2a1223f29b9f4facbd28afbd5e078bc802fd5de115190905b7f8f1dfe1c` | **完整 `7,344` 导出**（0 issue）；提供 HALCON 底层 C 引擎算子符号基线（如 `HCropImageDomain` / `HXLDFitCircle` 等） |
| `bin\x64-win64\halconcpp.dll` | `6,488,952` B<br>`12b39600f5449b17a95ddddd7a895801b6ed61886ce0e529d1d38a49bb36a4a6` | 复用阶段 2 `inspect_native_exports`: `ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b` | **完整 `13,824` 导出**；提供 C++ 类与方法符号基线（`HMetrologyModel` / `HHomMat2D` 等） |
| `bin\x64-win64\halcondl.dll` | `61,769,592` B<br>`e63c6cf80b99ed9d1c66d6e320b7c0aa5de61b98885d4736b1e911b93b28b2b8` | `inspect_native_exports`: `ev_8007f38b981b1056275b2e6e18c561829ac96dade3ae46690a86fa05a89c58f6`<br>summary: `ev_8b26df0ebc6c2782f864de5aa6fd18ef98130d724ac450992fa9f29eb99ba02f` | **仅 `2` 项导出**（0 issue）：`HDLModuleGetSymbol`、`NvOptimusEnablementCuda`（证实 DL 算子经内部模块分发符号暴露，而非平铺 DLL 导出） |

**限制与未知项**：PE 导出表仅证明符号存在于镜像中，不证明运行时必然被某个 `.mvtool` 的 `<xb>` 加密体调用；转发导出目标 DLL 未打开。

---

## 历史阶段 1–8 REA 与实机取证记录（原总表 0.2–0.17 原样迁入）

### 0.2 阶段 1 REA 取证矩阵（`rea-agents` v6.10.1） `[观测事实]`

| 目标文件 | 大小 / SHA-256 | REA 操作与 Evidence ID | 核心实证结论 |
| :--- | :--- | :--- | :--- |
| `bin\x64-win64\merlic_creator.exe` | `79,586,168` B<br>`fa753a1ef77bd31441d1f3133a26f444c58ddcd4ba3d427c6a490da845344b77` | `inspect_pe_imports`: `ev_edecf7c273c4aef4c9e37aaddf737214633bf2ad0103f8f288b0503ed74abe02`<br>`inspect_native_exports`: `ev_2856092a0d00bb39283c6f37761cd087320df1605d39d3c943046f0b185b426b`<br>`inspect_pe_resources`: `ev_964ac044c5565f41a91f9aa72dd647ae72e6a3883ca63ac1762e2c7593e7d6c2`<br>`inspect_byte_entropy`: `ev_32d7b3e59fd0494833636753bdcd36ba8373249c8ce941d7a52659ca55751adc`<br>`inspect_pe_load_config`: `ev_48ed0c5fcceee3b26c6e9185ad8b0a30a4e30cd4c8995bb61a62f081825af6e8`<br>`inspect_binary_hardening`: `ev_ba5660dc7ff26ee026ea0bee35cb3da65b5674b7b9a27728d061626dbec4c4a9` | 57 DLL / 4,582 导入（0 delay-load）；950 导出（947 cereal + 3 QML）；49 资源；熵 `7.9197`（AxProtector）；4 条 TLS 回调位于 `__wibu05`，`IMAGE_GUARD_CF_INSTRUMENTED` |
| `bin\x64-win64\hdevenginecpp.dll` | `26,530,168` B<br>`7092d0098dd00472b39b6eef12b98f77a3fd4c00609483d374eb5ac3dabd4d83` | `inspect_native_exports`: `ev_3fc5243815493b7571e9a5f041ba7771cffc620ba246da189d3eb57af3a867c9`<br>`inspect_pe_imports`: `ev_eeb8db607d11ea32fd403cf52fc0dcf34ca32aed2522a759f2ebb4af2fa0748b`<br>`inspect_byte_entropy`: `ev_53b9c56400f2ea54cda299cb9956efcd96ea4418fabc60ec06aa9a0179583f6e` | **未加壳**（熵 `6.4551`）；1,045 导出（仅 ord `809` `GenerateProcedureFromXml` 被调用，ord `810` `GenerateProgram` 未使用）；9 DLL / 687 导入（含 `WS2_32.dll` 27） |
| `bin\x64-win64\hAcqFile.dll` | `227,856` B<br>`e9c5ff162bdb717b012afa4c3b124edf1600eee41f0bf90efd4efd0c01b47297` | 导出 `ev_5f215ca33131d92120d59ba30e99db2324a57bb26bb9cbe74020c4ae7fa72a72`｜导入 `ev_4ef92d4a4399e694a4b1ba3634ed5cc2303339711d6caf28009b8ec1f210a8c1`｜熵 `ev_ec16297f623d4e33e359b7a6ad88ffbb0af31db488be72b9133d32008ab8dbfe` | 导出 `FGFlags`, `FGInit`；导入 `AVIFIL32.dll` (13) + `KERNEL32.dll` (81)；熵 `6.5053`（未加壳，含末尾 `31,248` B 高熵块） |
| `bin\x64-win64\hAcqGenICamTL.dll` | `3,330,936` B<br>`190be8b8e2ccdfca2e376ac2b6e1b3b0b1d04bb49e67e746df2a70d257ee91b8` | 导出 `ev_791d1d77d1491adc1dbb5f572dd80369d4e515088aaaddba52d63f9765363492`｜导入 `ev_67faf62a99d5eada932cc6e3d23b5f05190003686138dbcafd13b67178aa8cd7`｜熵 `ev_9adb3fbcd4f76d84e75a9079226840157a8199ec7d42c115832a440fa4d1538c` | 导出 `FGInit`, `GetTLCallHooks`；仅 `KERNEL32.dll` (103)；熵 `6.1541`（未加壳） |
| `bin\x64-win64\hAcqGigEVision2.dll` | `5,507,960` B<br>`eb949644b66e011aa35b8b0f252388053fdefe2a5ec9e2899ae94e19f365115f` | 导出 `ev_40809ce6db11ec0d49300c895446556f5f477acec335aa7a7bc8073828d8f24b`｜导入 `ev_92e25e31a63119494c5cc9d86db556673dce3ed5679b632668f115f6f28e450f`｜熵 `ev_7758fdbd6256a994b7d31f052d86ceae40f2b60900a5adb3cc3586adb7958207` | 导出 `FGInit`, `GetTLCallHooks`；导入 `IPHLPAPI.DLL` (6) / `WS2_32.dll` (27) / `ADVAPI32.dll` (3) / `KERNEL32.dll` (125)；熵 `6.0873`（未加壳） |
| `bin\x64-win64\hAcqUSB3Vision.dll` | `4,889,976` B<br>`5d8799120f2c7890c30c75e8ea585f110ad741e2b5e91c57bc65210ae8fa90f3` | 导出 `ev_4192fd04274ff9b8a40f04b976a6ae9b92f114a163267d94a4b52cd8ae51e6ad`｜导入 `ev_024f1127813f9f8703318ab5d915b7201da0482d3ebeab57047afcbff653fff0`｜熵 `ev_ed5052b9871dcf235f4e0882bd9ebca7197b23dd36f3b0614f62b6bea409f746` | 导出 `FGInit`, `GetTLCallHooks`；导入 `libusb-1.0.dll` (60) / `SHELL32.dll::ShellExecuteExA` / `KERNEL32.dll` (116)；熵 `6.1066`（未加壳） |
| `examples\mvapps\demonstrate_evaluate_expression.mvapp` | `8,329,294` B<br>`096b59c1808319977c9f03e7fa08279493eb284ee00e56d1335d19e961cb1c24` | `inspect_artifact`: `ev_fe507c421914999d04e0e29cc97e26efe6ab262be539fc4cd33350eb6beeb2a5`（摘要 `ev_ef5a1e23c4ed42d6c9dd81c5aa79d6a5ae02fbb41e55e0e31f9384619ca2b6a6`，节点 `ev_b3e3c5517dbe9982f7ef45e189c22d1d9c8c4ad25f15a731416df031753843f6`） | 15 条目 → 13 唯一 SHA-256 节点（0 冲突）：实证 5 份 `Training_Image_*.hobj` 仅对应 3 个内容哈希（按工具目录冗余拷贝） |
| `examples\mvapps\adapt_brightness_for_measuring.mvapp` | `1,975,237` B<br>`a2ec4ee83c5f38e5c288091927760aed728e41d11d59b91e491d0bdf3f637897` | `inspect_artifact`: `ev_c6157ffb472eacefc8d8306d7907d2a94c3c9747c416e05531bdd8062e2aa945`（摘要 `ev_db10416c904449b76e5d57a983ff11e888cb28fbb088975d1b4ba0d35d7c95df`，节点 `ev_5f62dd1a0d769d37481d9e41499f2e84d23a2fa659d6e870d74a6bbd920e40c4`） | 7 条目 → 7 唯一 SHA-256 节点（0 冲突）：`Branch_On_Condition` 无专属子目录 |
| `examples\containers\observability\data\observability_measure_distance_segment_circle_calibrated.mvapp` | `628,868` B<br>`19d5864ffe8991276ad0c32842bbb4506e012667fd4586a4c2be0a57d62b285a` | `inspect_artifact`: `ev_77651663de23b74621c99b48946e73f508d0100234e917fe93736f0fbadbbb54`（摘要 `ev_f0e29b74dbeb6ce37d75699042d12e1d84e4f84810ceb9cfcc8325413748293e`，条目 `ev_80613a18860bf1e52178dfd35be070da17bbeb933f302289df4b3813084b4563`，节点 `ev_3b74adbaf4bae000aab1d9a5a85ead56b30526cda89f3f76b96c6b986d220ebc`） | 9 条目 → 9 唯一 SHA-256 节点（0 冲突）：全示例唯一含 `<Tool id="10" name="Image_Source">` 节点（无专属子目录，含 `semType="camera"` 与 `Tool_State` 错误码 `1`） |
| `bin\x64-win64\merlic_sqlite.dll`（阶段 7 预采） | `2,558,328` B<br>`78cb2f7cc9a98649514a5b33cc4c22bac8d79e24ad3c2f687d0e72eb0a857f7d` | `inspect_native_exports`: `ev_f96fc7a0c316dd2d12d7a9c58daf5ca5663b4bc2ace989a20fb23508ab5e3615` | 导出 `qt_plugin_instance`、`qt_plugin_query_metadata_v2`（供 `G3.3` SQLite 插件使用） |

> **辅证核验**：对 `tools\tools_zh_CN.qm` 的字符串检索证实 `Acquire_Image_From_File` 命中 **`6` 次**，`Tool_State` 命中 **`8` 次**，而 3 个内置工具（`Image_Source`、`Evaluate_Expression`、`Branch_On_Condition`）均命中 **`0` 次**。

### 0.3 阶段 1 实机 UIA / 截图动态核验摘要（Windows UIA + `PrintWindow`） `[观测事实]`

| 实机样本 / 界面 | 关键 UIA 类名与动态实证结论 |
| :--- | :--- |
| **启动对话框与试用弹窗**（PID `20664`） | 顶层窗口类 **`Qt6112QtForMVTecQWindowIcon`**（Qt 6.11.2 定制构建）；`View::StartupDialog` 为 **`QQuickWidget` (QML)**，含 26.10 用户反馈横幅；选中卡片联动右侧 `详情` 面板 |
| **主框架、`MenuEdit` 与 `PreferencesDlg`**（PID `20664`） | `QMenuBar` 与 **4 条 `QToolBar` 同行**（无 `F10` 启动 Frontend 按钮）；`InterfaceParametersDock` 内为两张 **`QTreeView`**；`MenuEdit` 仅 3 项（无流程图撤销/重做）；`PreferencesDlg` 为 `QQuickWidget`（4 标签，无 `QKeySequenceEdit`） |
| **`ToolLibrary` 实时搜索**（PID `20664`） | 默认仅显示 **10** 个顶层分类（`旧版` 隐藏）；搜索 `评估` 跨类命中并自动展开；搜索 **`串口` 动态露出 `旧版 -> 通讯 -> 从串口读取 / 写入串口`** |
| **`Acquire_Image_From_File`**（`adapt_brightness` / `demonstrate_evaluate_expression`） | `View::ToolBoardMainAreaGraphics` + `Gui::HalconWdg` + 5 ROI 按钮；`$MERLICEXAMPLEROOT` 实时展开；`Tool_State=[0; 确定]`；`26.23 ms` / `20.77 ms` |
| **`Evaluate_Expression`**（Tool `#8`） | `View::ToolBoardMainAreaExpression` + `View::ExpressionWidgetsContainer` + `AddExpressionButton`；`Red/Blue/Yellow=4/3/3` → `Max_Count=red`；`0.75 ms` |
| **`Branch_On_Condition`**（Tool `#2`） | `View::ToolBoardMainAreaCondition` + `View::ExpressionEditTextEdit`；`BottomArea` 实测 `条件`→`默认`(绿盾)→`Result`→`工具状态` \| 右侧 `默认触发器`→`Constant Image`；`0.05 ms` |
| **`Image_Source`**（空白工程 + `observability_*.mvapp`，PID `4796`） | `View::ToolBoardMainAreaImageSource` + `View::ImageSourceConfigurationHelpWidget`（无 ROI）；`View::ParameterQuickEdit`；`Tool_State=[1; 无法找到任何活动的...]`；运行日志证实加载 4 个 `hAcq` 驱动（`File 24.11.8` / `GenICamTL 24.11.24` / `GigEVision2 24.11.24` / `USB3Vision 24.11.28`）、监听 UDS `unix:///C:/ProgramData/MERLIC_dihuge/me-<uuid>`、D3D11 枚举 `RTX 4080` |

### 0.4 阶段 2 REA 取证矩阵（`rea-agents` v6.10.1） `[观测事实]`

| 目标文件 | 大小 / SHA-256 | REA 操作与 Evidence ID | 核心实证结论 |
| :--- | :--- | :--- | :--- |
| `bin\x64-win64\merlic_rte.exe` | `30,688,120` B<br>`0d756c2bcc6d44ab9a69142516aac6db87338b9cd3a28c3cb5c042df32c2fdd4` | 熵 `ev_78a57340fe13fe445beef812d30b9011b504a6ddba4b71511d7e71af67c692f1`（摘要 `ev_32bd36877cdf2bfef716e05989f883a739cd5ed93af5435e4eb788571f73bd32`）｜导入 `ev_c66c0f0553c72ffb2a918ddb3738e2c558894a48cb5e3e5bd8a0d127d501adae`｜导出 `ev_b44df45a7f6d898d34700e189df12483b03399f1107040985fc1b3d3b8d3ef2f`（摘要 `ev_d617605ac1b6cf112ddc139ebe956299f900b4cf019f5c52065219ed22225ffc`） | 熵 `7.5973`（AxProtector）；51 DLL / 2,024 导入（无 Widgets/QML/Concurrent，含 `MSVCP140_ATOMIC_WAIT` 9、`libssl`/`libcrypto` 65+181、`DeserializeObject`、`QTextCodec` 4）；947 导出（同 Creator `cereal`/`MeZMQ`/`MeRemoteConfig`） |
| `bin\x64-win64\merlic_directory_agent.exe` | `4,486,008` B<br>`9c576346b0dd5c988400e065452c154a53b8bd555c1795cea13961dac7d87c27` | 熵 `ev_ed6b9a077c13b3249a752ba2d7f9e3b00240fcbbc2b10bc79886e76b26881ae6`（摘要 `ev_875c711776d71c58dc6d9cbe8acbe21a9ae5c3c79be0b49b278bae1c12aa6251`）｜导入 `ev_021b0c5076061ba267a3e071b01128a008b72fed36ac76f4980ef780e64166e4`｜导出 `ev_b806d620b5b7277f47657370c8d61a30b13ec830b713595202fd0ffea82ee842`（0 导出） | **未加壳**（熵 `6.4872`）；19 DLL / 387 导入（**零 Qt**，纯 C++20 + OpenSSL + Winsock） |
| `bin\x64-win64\merlic_collect_support_information.exe` | `14,963,576` B<br>`934b976abe63718fef319cd24c20c4eb75f88fe67c2b5f26ed08c6fada6f59a9` | 熵 `ev_52348d10ba3feacd9d2ef9dca9e45706bcb41813a0b54a52f6384f2e2819a5bd`（摘要 `ev_e25648f62d623342926378ec79dd9642f0c4a8a900e5933af6791f58ba817ce3`）｜导入 `ev_756386fd18712d1e0b952755c3182133c738ccfeab19d337a376078c54b90f95` | 熵 `6.8416`；36 DLL / 619 导入（**零 Qt**，含 `halconcpp` 110、`IPHLPAPI`、`POWRPROF`、`SETUPAPI`、`PSAPI`） |
| `bin\x64-win64\Qt6Core5CompatMVTec.dll` | `884,600` B<br>`93db561392de9124849ce819c1200b74549682a090d7c899a5225cbbc83c1324` | 导出 `ev_1287d284b38bc351a0977588cac69134e3cc46888ad5787fa45f0595bd2b9849`（摘要 `ev_377da304e535ebe4ee8f8ee5df953b426e3336f24dbbd9e8ad153494fa42ca9f`） | 394 导出；`creator` 与 `rte` 仅引用 `QTextCodec` 4 方法 |
| `bin\x64-win64\Qt6ConcurrentMVTec.dll` | `49,528` B<br>`aa07e8cbdb8efbc45065c34d3ff1fbd2898becf42cd3e4bfc1e06bf18728f89c` | 导出 `ev_f78420bf12f0d0826c6643330a5afceb5416dbdf8419a7e4bf8d7a367dd1dc39`（视图 `ev_016b92c2a8a8fc62d1ef1a8aa50006230fba973df2d5735571d4629d35ed917b`） | 28 导出（`ThreadEngineBase`/`BlockSizeManager`）；**未**被 `creator`/`rte` 导入 |
| `bin\x64-win64\halconcpp.dll` | `6,488,952` B<br>`12b39600f5449b17a95ddddd7a895801b6ed61886ce0e529d1d38a49bb36a4a6` | 熵 `ev_f5441b12fee43e4a8004cec3f30dc98813aa3b9019e37c4ae880a773a004303e`（摘要 `ev_dadce1b93866e0fc3856dc2d1f7ef581c08715802019f439de6b441ffc0ad0f3`）｜导出 `ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`（摘要 `ev_1528ebab5f155a256278e471dc40173efde6218afbc76a0b105428ec2f152b50`） | **未加壳**（熵 `6.3555`）；13,824 导出 |
| `examples\recipes\read_barcode.mvapp` | `1,055,921` B<br>`9396ec668593431a22e18bf380ac562e5042528330f3eac1e91074d63361487f` | `inspect_artifact`: `ev_197eee9484efe016d2830cf00d1a2f672bdabbc66290e088e8682ccee656f3d8`（摘要 `ev_4a5bdad1fc04a1a0981282a8a5bb31a0a7bc9ab1f30a242e5e4387aa6e043f20`，条目 `ev_50f88e2fd45904d7de63d75c50a991d9a46cab13ece26724a368bec641203f9e`，节点 `ev_b98771eb4b7318ce4bfb0030d9179871b6d4567bdd7b4fa2a7ed6dffc71db701`） | 7 条目 → 7 唯一 SHA-256 节点（0 冲突）；含 `Read_Bar_Code_1/serialized_item_0,1` 与 2 项 `<Interface>` |
| `examples\recipes\verify_chip_number.mvapp` | `1,950,333` B<br>`9db600b5f948b093a31738d00665b5adb09aad2dbd095eb6d4af5ab952fc625f` | `inspect_artifact`: `ev_f2b4e4d1a854207b378c55f4e5bd2b9814b1394d1b54078b1185e10b6750dfa4`（摘要 `ev_c14e855f1ae1a3473b8ccd053615f8b84db7d69e7b8de0de254d716454f2d1da`，条目 `ev_86a07d1873dc8d67e9b319c393dd23245d95990a80704c3e22b45cf5686dcfb8`，节点 `ev_eeb3dd6c91f7eeb3d2c686869249547bb934310dea85dc9bd729a5b24a564bd6`） | 6 条目 → 6 唯一 SHA-256 节点（0 冲突）；含 `Image` 在内 5 项 `<Interface>` |

### 0.5 阶段 2 实机 UIA / 截图与明文库核验摘要 `[观测事实]`

- **`PreferencesDlg` 其余 3 标签页**（PID `28092`，不保存退出）：`颜色`（9 条双色条，`roi_活动`/`Roi 非活动` 未完全汉化）、`自定义工具`（远程调试默认关、端口 `57786`、`工具路径`/`其他过程路径`）、`流程集成`（`最大结果数量=10`、`扩展磁盘上的图像存储` 默认关、`最大图像数量=100`）；全 4 页确认无 `QKeySequenceEdit`。
- **`InterfaceParametersDock` 与 `F6` 单步**（`read_barcode.mvapp`）：两张 `QTreeView` 按 `DT_*` 类型分组（`LINT -> 0 Read_Line`、`STRING_80 -> 0 Extracted_Barcode`）；`ToolBar_RunOnce` 单步实测 `17.90 ms` → `18.03 ms`。
- **`tools\.internal\` 全景**：10 `.hdpl` + 3 `.hdvp`（共 **388 过程**：257 明文 + 131 `<xb>` 加密），揭示 **`ToolShares.hdpl`（64 过程）** 与 **`MERLICDefinedOperatorsRemoteDebugWrapper.hdpl`（28 个 `Me_*` 宿主算子）**；`merlic_creator_*.log` 实证 `Tool.Recognize_Color` 在 4 条工作线程并发打印日志。

### 0.6 阶段 3 REA 取证矩阵（`rea-agents` v6.10.1） `[观测事实]`

| 目标文件 | 大小 / SHA-256 前缀 | REA 操作与 Evidence ID | 核心实证结论 |
| :--- | :--- | :--- | :--- |
| `bin\x64-win64\communicator.dll` | `1,124,216` B<br>`54410a7a8b027c41...` | 熵 `ev_604d7fc4...`（摘要 `ev_58d8fb47...`）｜导入 `ev_73f5ab68...`｜导出 `ev_24a863b0...`（视图 `ev_85c41632...`） | **未加壳**（熵 `6.484`）；`13` DLL / `237` 导入（零 Qt/WS2/ZMQ）；`167` 导出（`156` `MV_*` + `4` 宿主控制 + `7` `cereal::detail`） |
| `bin\x64-win64\merlic_communication_plugin_host.exe` | `15,225,720` B<br>`b175e3a19f8ce030...` | 熵 `ev_4b7f8faa...`（摘要 `ev_92f56d0c...`）｜导入 `ev_ddbc5c35...`｜导出 `ev_106e69e6...`（摘要 `ev_06b6579d...`） | 熵 `6.879`；`31` DLL / `525` 导入（零 Qt，`communicator.dll` 3：`configure`/`freeConfigurationResponse`/`run`，`libzmq` 18）；`944` 导出（同 `MeZMQ`/`MeRemoteConfig`） |
| `bin\x64-win64\merlic_rte_setup.exe` | `80,028,536` B<br>`a2918daf3722021e...` | 熵 `ev_50fe4245...`（摘要 `ev_1949b2fa...`）｜导入 `ev_aac22b07...`｜导出 `ev_80d5a469...`（摘要 `ev_288789f9...`） | 熵 **`7.9158`**（AxProtector）；`56` DLL / `2,628` 导入（`Qt6*`、`libzmq` 19、`libssl` 29、`libcrypto` 18）；`961` 导出（序号至 `971`） |
| `bin\x64-win64\libzmq-mt-4_3_5.dll` | `460,152` B<br>`931ec8524fe94c04...` | 熵 `ev_71c180bf...`（摘要 `ev_8b3ff674...`）｜导出 `ev_6ec064b1...`（摘要 `ev_09dedfa7...`） | **未加壳**（熵 `6.3558`）；`70` 导出 |
| **全量 `11` 个 `pMV*.dll` 通讯插件** | `725 KB–13.08 MB` | 熵 `ev_99b5e4c0...` 等 + 导出 `ev_89709934...` 等（全表见 [G2.4 文档](../通用/图像源配置与26.10通信架构深度解析.md)） | **全部未加壳**（熵 `6.32–6.75`）；统一导出 **`MVDetails` / `MVInfo` / `MVInit_V2`**；`pMVREST.dll` 内部 `dll_name` 为 `rest_plugin.dll` |
| **全量 `4` 个 `mpi*.dll` + `hioHilscher-cifX.dll`** | `650 KB–933 KB` | `mpiHilscher`（`ev_86d25be9...`/`ev_d3d7c69b...`）、`mpiVirtualHilscherDevice`（`ev_8d6d9ce3...`/`ev_ca721afa...`）、`mpiDigitalIO`（`ev_cbb447e8...`/`ev_810c5f47...`）、`mpiGenTLIO`（`ev_d31f042e...`/`ev_40cee62d...`）、`hioHilscher-cifX`（`ev_d306e517...`/`ev_99cfc0ab...`） | `4` 个 `mpi*.dll`（熵 `6.76–6.97`）统一导出 **`Create` / `Destroy` / `GetApiVersion`**；`hioHilscher-cifX.dll`（熵 `6.1514`）导出 **`HIOIInit`** |
| `calibrate_for_ruler_simple.mvapp`<br>`calibrate_for_ruler_changed_distance.mvapp`<br>`calibrate_for_ruler_distorted.mvapp` | 均 `15` 条目 | `ev_9a2cc67e...`（摘要 `ev_93de4ac0...`）<br>`ev_dfff0f67...`（摘要 `ev_a33f75f6...`）<br>`ev_26192531...`（摘要 `ev_ac7368e3...`） | 均 `15→15` 唯一节点（0 冲突），含固定大小 `Calibrate_Camera_1/serialized_item_0..7`（`238/146/110/38×5` B，SHA-256 各异） |
| `measure_distance_segment_circle_calibrated.mvapp` | `9` 条目 | `ev_62fe969f...`（摘要 `ev_2d51ed51...`） | `9→9` 唯一节点（0 冲突）；`Determine_Pixel_Size` 无专属子目录 |

### 0.7 阶段 3 实机 UIA / 截图核验摘要（Windows UIA + `PrintWindow`） `[观测事实]`

- **`ImageSourceConfigurationDock` 与 `Calibrate_Camera`**（`calibrate_for_ruler_simple.mvapp`，PID `19440`，`10b_simple_ism_open.png` / `10f_simple_calibrate.png`）：展开并折叠恢复 `图像源配置` 面板（实证 `活动配置：<无>`、`ImageSourceConfigurationView_EditImageSource`、`View::ImageSourceConfigurationTableView` 3 列，未点击 `编辑...`）；双击 `标定相机` 胶囊进入 `View::ToolBoardMainAreaTraining` + `Gui::RoiWidget`，实测 `calplate_80mm.cpd`、`1.10 ms`，发现手册与实机标签差异（`校准错误训练` vs `标定误差训练`）及 Qt `objectName` 拼写 `TrainigDataLayout`。
- **`Rectify_Image`**（`calibrate_for_ruler_distorted.mvapp`，PID `23020`，`11_distorted_2.png`）：`182` UIA 节点，实测畸变校正图、`像素大小=0.047382463`、`24.15 ms`（XML 存档 `33.098 ms`）。
- **`Determine_Pixel_Size`**（`measure_distance_segment_circle_calibrated.mvapp`，PID `23828`，`12_dps_1.png`）：`191` UIA 节点，实测上游 `Measure_Circle` 动态喂入 `参考 ROI`、`实际距离=5.0 mm`、`像素大小=0.15860919`、`1.00 ms`；`Set_Calibration_Origin` 在 **`0 / 37`** 随附示例中出现。

### 0.8 阶段 4 REA 取证矩阵（`rea-agents` v6.10.1） `[观测事实]`

| 目标文件 | 大小 / SHA-256 前缀 | REA `inspect_artifact` Evidence ID（parent / summary） | 核心实证结论 |
| :--- | :--- | :--- | :--- |
| `examples\mvapps\check_presence_of_fuses.mvapp` | `4,382,131` B<br>`08816391709f986f...` | `ev_c8a4ed9f5ed0ddfccae48312946797873e40fa64d9816a3211bc28f793943933`<br>summary `ev_92f3811d23c73375230ded35394f6e445ae1a3d8023c580b8f16b77cdaeb8a19` | `11→11` 唯一节点（0 冲突）；含 `Check_Presence_With_Gray_Features_1/serialized_item_0,1,2`（`34/34/62` B）及 `Training_Image_3,4.hobj`（与 `demonstrate_evaluate_expression` **逐字节完全一致**） |
| `examples\mvapps\check_single_switches.mvapp` | `1,908,802` B<br>`17d3b4c289dfa266...` | `ev_800d8136c911917ae56e0abb8e277587a6a04727d30b6fd1462d1052954c20f9`<br>summary `ev_dc338e621ff520569ea66618703418443985beab077e4fb8d306516911b6f552` | **`12` 节点 / `13` 条目**（`Training_Image_3,4.hobj` 共享 SHA-256 `43df88c8858855ee...`）；含 `serialized_item_0,1,2`（`34/34/62` B） |
| `examples\mvapps\count_defect_clusters.mvapp` | `796,303` B<br>`cfbfb9ada9c7eeac...` | `ev_c23df612240dd1bc88490cbf5eb0c6c2f74c6ca54895500b7e999d47a8b0a594`<br>summary `ev_02329781b328fb209a51e15e2589901a7261df14edfe0275c6c90bd594579e86` | `5→5` 唯一节点；`Detect_Stain` / `Evaluate_Defect_Clusters` / `Evaluate_Regions` 均无专属子目录 |
| `examples\mvapps\detect_scratches_on_metal.mvapp` | `1,716,814` B<br>`a8c43c28f93ede8f...` | `ev_7b4440190f55705fa0141f7856c7c7676818b7204399117ff2526b4735d5f237`<br>summary `ev_ab45f0f06b550af10a7a8b7e594f6f73e27715e9af7b32d50a8319169df04048` | `5→5` 唯一节点；`Detect_Scratches` 无专属子目录 |
| `examples\mvapps\detect_only_scratches_with_photometric_stereo.mvapp` | `845,293` B<br>`e48eba03cfaf4c41...` | `ev_2bf836c0f3e443e0196e6bd609a2d689ec5814a12ff2b9359e19a6ffe2715718`<br>summary `ev_82ce622c86cc901f2e8ee471c864407b4ba3b67f0627a3db8ff34cea53167b2d` | `5→5` 唯一节点；`Detect_Scratches` 无专属子目录 |
| `examples\mvapps\create_image_with_overlays.mvapp` | `1,872,822` B<br>`884f0c4dc3a17913...` | `ev_dda0bda0ad4ed0b613760c2d00a4be7524f7089361f483fdf8101499275f9dc0`<br>summary `ev_5806f7a591879a5074483356e2475658ba2960f01d51a9784ac590dbd0a0976a` | **`14` 节点 / `15` 条目**（`Read_Bar_Code_2,3/serialized_item_0` 共享 SHA-256 `8a7c0a40b396e8e5...`）；`Evaluate_Contours` 位于 Tool Group `#5` |
| `examples\mvapps\check_correct_filling_in_3d_height_images.mvapp` | `1,296,378` B<br>`77ea3025dd2a0af6...` | `ev_477b9d36aac1de5ce45a724433aeb074d02c6497bd9f8adccc409594c2dd294e`<br>summary `ev_7d18d5aa3e40968cf62751eb03b05a240c062ebddbce2e9a0d6434b6b8aba041` | `14→14` 唯一节点；`Count_In_Back_Light` / `Evaluate_Regions` 均无专属子目录 |
| `examples\mvapps\measure_distance_between_corners.mvapp` | `1,654,358` B<br>`359ca61120cc6585...` | `ev_6987565228b8795e746db78c67b2704a8d8b90477e0d1259fe75dee3b0f8f64b`<br>summary `ev_ce96d47f2c755150d2b64ffa5dc8b583560049ae8426f550cdec059038396797` | `9→9` 唯一节点；`Measure_Oriented_Edge_Segment` / `Seg2Seg` / `Pt2Pt` 无专属子目录 |
| `examples\mvapps\check_saw_angles.mvapp` | `1,439,438` B<br>`c7e0d1b9f03a6793...` | `ev_cc133a13ecdf67de93eff434feda13298b1f1dd110162ca31deafe0d137943c6`<br>summary `ev_b11b247b4cdd151e71b49be4d518656828f7ee135f25a93127e1289f0faa73b0` | `7→7` 唯一节点；`Measure_Oriented_Edge_Segment`（3 ROI）/ `Seg2Seg` 无专属子目录 |
| `examples\mvapps\measure_distance_to_center_led.mvapp` | `1,090,568` B<br>`19fe1e6176d0efa7...` | `ev_91597ea9495e10d66ecbccdb631745468e335315fa04eafdfa8ccc3e9d59c4d5`<br>summary `ev_ef3ec4e09270de84cbc82e858ddf335e6356b554c994e0b0a6cc0239c44f8bf0` | **`11` 节点 / `13` 条目**（`Locate_With_Matching_5,6/Training_Image_5.hobj` 共享 SHA-256 `098d23dfc141c493...`）；`Measure_Parallel_Edges` / `Pt2Pt` 无专属子目录 |
| `examples\mvapps\segment_pill_defects.mvapp` | `201,817` B<br>`a95a4252673c71a0...` | `ev_b4d98d4de897cce51943c7d2493851a3348aeb752de9a516f7c3c04d8241497d`<br>summary `ev_fc8967403f26b0344cfc176ed815db32a7103d385034de57c578d0a1e400a8db` | `5→5` 唯一节点；实证 `Feature_Name=index` 下 `All_Regions_Accepted=1` 语义 |

> **复用阶段 1–3 REA 归档**：`demonstrate_evaluate_expression.mvapp`（`ev_fe507c421914999d04e0e29cc97e26efe6ab262be539fc4cd33350eb6beeb2a5`）、`measure_distance_segment_circle_calibrated.mvapp`（`ev_62fe969f...`）；`classify_and_inspect_wood.mvapp`（`101.2 MB`）按批准计划跳过归档遍历。

### 0.9 阶段 4 实机 UIA / 截图核验摘要（6 个官方示例） `[观测事实]`

| 实机样本 | 关键工具面板 / 节点数与实测结论 |
| :--- | :--- |
| ① `count_defect_clusters.mvapp` | `Detect_Stain`（`p4_1_cdc_s1.png`，`188` 节点，`数量=90`，`14.86 ms`）→ `Evaluate_Defect_Clusters`（`p4_1_cdc2_s1.png`，`197` 节点，`缺陷数=24`，`8.24 ms`）→ `Evaluate_Regions`（`p4_1_evr_s4.png`，`206` 节点，`[21892.0; 27870.0]`，`0.62 ms`） |
| ② `detect_scratches_on_metal.mvapp` | `Detect_Scratches`（`p4_2_scr_s2.png`，`213` 节点，`数量=1`，`长度=1159.2183`，`直线度=0.3206712`，`17.20 ms`） |
| ③ `measure_distance_between_corners.mvapp` | `Measure_Oriented_Edge_Segment` `#106`（`p4_3_cor_s1.png`，`214` 节点，`1.98 ms`）→ `Measure_Segment_To_Segment` `#108`（`p4_3_cor_s2.png`，`180` 节点，`99.501088°`/`6.0954447`，`0.75 ms`）→ `Measure_Point_To_Point` `#110`（`p4_3_cor_s3.png`，`183` 节点，`604.62545`/`-70.70915°`，`0.52 ms`） |
| ④ `check_presence_of_fuses.mvapp` | `Check_Presence_With_Gray_Features` `#51`（`p4_4_fus_s1.png`，`217` 节点，`View::ToolBoardMainAreaTraining` + `View::TrainingDataWdg`，`最大灰度值`/`灰度值偏差`，`训练质量=0.9342044`，`3.23 ms`） |
| ⑤ `create_image_with_overlays.mvapp` | 26.10 工具组 `#5` `Extract Positions (Group)`（`p4_5_ovl_g_s1.png`，`167` 节点，外露 `Extract X/Y Positions.特征值 = [633.00005; 636.5; 646.5] / [251.50154; 393.0; 787.0]`）→ 下游 `Add Code 39 Overlays`（`p4_5_evc_s1.png`，`210` 节点，`7.80 ms`） |
| ⑥ `check_correct_filling_in_3d_height_images.mvapp` | `Count_In_Back_Light` `#37`（`p4_6_cbl_s1.png`，`200` 节点，`数量=3`，`0.78 ms`）→ `Evaluate_Regions` `#38`（`p4_6_cbl_s2.png`，`202` 节点，直连 `real` 浮点 `Leveled_Image`，`灰度值中值 [0.063..0.074]`，`[0.077342398...`，`所有=0`，`0.47 ms`） |

### 0.10 阶段 5 REA 取证矩阵（`rea-agents` v6.10.1） `[观测事实]`

| 目标文件 | 大小 / SHA-256 前缀 | REA Evidence ID（parent / summary） | 核心实证结论 |
| :--- | :--- | :--- | :--- |
| `examples\mvapps\evaluate_ecc_200_print_quality.mvapp` | `35,418` B<br>`6af8f7dc76840a89...` | summary `ev_946bbf8db465656904058ebcafd24edb13ed3788fb50f8f31432412a6aa0f4cb` | `5→5` 唯一节点（`file=4, dir=1`）；无 `serialized_item_*`；含 `ISO/IEC 15415` `12` 项评级 |
| `examples\mvapps\read_lot_number_and_ECC200.mvapp` | `794,064` B<br>`0de74bfe478e8eb4...` | `ev_4a924bece3cb80a90041e541e42eeb867bc09648d3774a91df5bc96da067aba3`<br>summary `ev_7324933891fea675ce93deab1ef13a0e1797018f5a268a6295010db5016807a4` | `10→10` 唯一节点；`Read_Data_Matrix_ECC_200_2/serialized_item_0..3` 解码为明文 `HTUP` 参数表与 `6` 码制枚举 |
| `examples\mvapps\read_text_in_3d_height_images.mvapp` | `903,643` B<br>`d9b6ed2e643d3eaa...` | `ev_02b69a4f54d64fe9283ba74cd1b8f08f9c05c7c193959ff987485c21f0874675`<br>summary `ev_faee106aa82f237d07530173d65b0afe02276419861a81bf79aa4c3587f6a585` | `11→11` 唯一节点（两份 `5.07 MB` `Training_Image_4.hobj` 哈希各异）；`Read_Text_And_Numbers` 无专属子目录 |
| `examples\mvapps\read_best_before_date_with_orientation.mvapp` | `2,497,358` B<br>`3b32e71a3afac8de...` | `ev_e249877a08054ede92a52f6785d7507d66b37dc9f6e115054fe35f01ea6622f7`<br>summary `ev_0b0f0f7250f9a7f708193132e1a9f593f8553e5b40c05a88c36ec147c93a096e` | `7→7` 唯一节点；Deep OCR 双阶段参数固化在 XML，无专属子目录 |
| `bin\x64-win64\halcondl.dll` | `61,769,592` B<br>`e63c6cf80b99ed9d...` | 熵 `ev_62c5318f0539d1220cf7fe7bf248b493b05cb2fd19d80a27a118e550c95ad53a`（summary `ev_ea1194cb8c48bb7341b5f9a8622166cb7d9aea55cc7f88c9e539da09f46f8a14`）<br>导入 `ev_0d40c19a3be2496c1a84721f3115e5bef0acf9336a0dbcdaa1d87814d8b3c020` | **未加壳**（熵 `6.1177`）；仅静态导入 `4` 个 DLL（`halcon.dll` `570` 含 `fp_cudnnCTCLoss`、`libiomp5md.dll` `18`、`WS2_32.dll` `4`、`KERNEL32.dll` `119`） |

> **复用阶段 2 / 4 REA 证据**：`read_barcode.mvapp`（`ev_197eee94...`）、`verify_chip_number.mvapp`（`ev_f2b4e4d1...`）、`create_image_with_overlays.mvapp`（`ev_dda0bda0...`）、`halconcpp.dll`（`ev_e6de4b7c...`）。另核验 `ocr\`（3 `HMLPOCRF` `.omc` + 1 `OCRCNN` `.occ`）与 `dl\pretrained_deep_ocr_*.hdl`（4 `HDLMODEL`）头魔数与 SHA-256（详见 [OCR 专题](../工具/处理/读取/OCR双工具对比与模型格式专题解析.md)）。

### 0.11 阶段 5 实机 UIA / 截图核验摘要（5 个官方示例） `[观测事实]`

| 实机样本 | 关键工具面板 / 节点数与实测结论 |
| :--- | :--- |
| ① `read_barcode.mvapp` | `Read_Bar_Code` `#6`（`p5_1_rbc_s1.png`，`211` 节点，`码型=自动`，`最小控件宽度=2.0`，`已解码的数据=[KX-NT551NE...`，`3.27 ms`） |
| ② `evaluate_ecc_200_print_quality.mvapp` | `Read_Data_Matrix_ECC_200` `#2`（`p5_2_eccpq_s1.png`，`205` 节点，`ISO/IEC 15415`，`打印质量值=[4.0; 4.0; 4.0...`，`1.91 ms`） |
| ③ `read_lot_number_and_ECC200.mvapp` | `Read_Text_And_Numbers` `#142`（`p5_3_lot_a_s1.png`，`210` 节点，`DotPrint.omc` / `Dot_Print=1`，`201406/BBGBL`，`置信度=0.69`，`68.92 ms`） |
| ④ `read_text_in_3d_height_images.mvapp` | `Read_Text_And_Numbers` `#149`（`p5_4_ocr3d_s3.png`，`211` 节点，`UniversalDeepLearning.occ`，`3/4`，`置信度=1.0`，`4.45 ms`） |
| ⑤ `read_best_before_date_with_orientation.mvapp` | `Read_Text_And_Numbers_With_Deep_Learning` `#3`（`p5_5_deepocr_s1.png`，`193` 节点，`检测和读取`+`字符检测` 热力图，`pretrained_deep_ocr_detection_compact.hdl`，`09.04.22`，`13.66 ms`） |

### 0.12 阶段 6 REA 取证矩阵（`rea-agents` v6.10.1） `[观测事实]`

| 目标文件 | 大小 / SHA-256 前缀 | REA Evidence ID（parent / summary / exports / imports） | 核心实证结论 |
| :--- | :--- | :--- | :--- |
| `bin\x64-win64\hAI2ibOpenVINOLoader.dll` | `258,424` B<br>`b3938a28ed98f45a...` | 导出 `ev_4b7cfb723fddc39730f3d8b246f9415f1b7ce0228552b0e938604e61bc4b6042`<br>熵 `ev_2035ad9513ef1432848ec3afc024b2a5ea044ecbef9684242e53da5f61fd4e85`（summary `ev_7cfc6eb77641ebfc538c0b845e1c5bc517d889e47e5740e56783806988b11649`）<br>导入 `ev_15ad7863f01c9090fae979017192d013ad2d3cedbf8b64dbc69fc6747b84544a` | 未加壳（熵 `6.2024`）；导出 C ABI `HAI2GetAPIVersion`/`HAI2Init` + `DelayLoadOpenVINOForTester`；**delay-load `hAI2OpenVINO.dll`（2 函数）** |
| `bin\x64-win64\hAI2OpenVINO.dll` | `3,561,336` B<br>`72cf80337dda3e47...` | 导出 `ev_c40f38e46c90695588d5ef343131d5e0c3681a6855329a931b91e93d322d278c`<br>熵 `ev_5450e99de9f271c02eb54828ecd84a5ecb5024a166e4fcbf0c0dfaa339dbc248`（summary `ev_2e47c9c350eea4de2b03232b1547628d846224a12bdd1c96da4d5471046fa2af`）<br>导入 `ev_d91a87b32f84ac43a43b33029b29fd147235b4ee72f3d01f03a08d2dd359dff7` | 未加壳（熵 `6.454`）；仅 C++ 修饰导出（`GetAPIVersion`/`Init`）；**静态导入 `openvino.dll`（82 函数）** |
| `bin\x64-win64\hAI2ibTensorRT.dll` | `3,742,072` B<br>`60b12b6202e6d8d2...` | 导出 `ev_f348e50e62ce72131da9ca814d1a38a164f3ec8f6a5eecf1b5cc04a9d80c042f`<br>熵 `ev_02c69ce3923e06c7244c396abad61b1f5ddc1695d7fca9a6f380df0ddff1cd8b`（summary `ev_effc9b82bb8c9d591dcb5535a774f85b23459264a28e0a3d671d41496f405301`）<br>导入 `ev_5395e312beb7ad06ffff478296bcd2cd0cf33f80dd7b049f6d2329ff492508c5` | 未加壳（熵 `6.4684`）；导出 C ABI `HAI2GetAPIVersion`/`HAI2Init`；常规仅 `KERNEL32.dll` (114)，**delay-load `nvinfer_10`/`nvonnxparser_10`/`cudart64_12`** |
| `examples\mvapps\classify_pills.mvapp` | `217,926` B<br>`24a623dc8e1774b3...` | `ev_5b1492e6a9642e2f51ce7f1a4979d2069662b0ab51a0c17a667bca72252d5e35`<br>summary `ev_dcc0fe665b20b538ff774db90055678bf732446b5992f084f2662231708960cd` | `5→5` 唯一节点（`file=4, dir=1`）；外置 `pill_classifier.hdl` |
| `examples\mvapps\detect_anomalies_of_bottles_in_the_global_context.mvapp` | `171,005` B<br>`a2d6677644f7ae65...` | `ev_f8f0219728c230507362c48e343a7eb8e15dc5cc19ee44156bd5e0fa99c773ea`<br>summary `ev_9d5114d1bd37d1afaad772abb7d4211eccb4841d8fe3da98aa35a13ad5b3795e` | `5→5` 唯一节点（`file=4, dir=1`）；外置 `bottles_gc_anomaly_detector.hdl`；XML 含 `Tool_State=99` |
| `examples\mvapps\find_and_count_screw_types.mvapp` | `473,789` B<br>`49d03089d2533cb0...` | `ev_bae7298a5e6de8a774195c3ec7fdc75811f8c237909598d91555213c1482429f`<br>summary `ev_a729b70801340fbb37323e67d33df8ccc51ab963c96e8d154f9d344f9b63b73a` | `5→5` 唯一节点（`file=4, dir=1`）；定向检测 `screw_finder.hdl` |
| `examples\mvapps\segment_pills_by_shape.mvapp` | `655,251` B<br>`afdea5a95803f55e...` | `ev_88d00818f93df3876df990a30d0ebeafb0cbdbac1968e398acab45397ddf8ac2`<br>summary `ev_a2b9dcf60ead8c4ce68c9506c0c140fcdfbb469e51bb57f9e245105abc72b678` | `5→5` 唯一节点（`file=4, dir=1`）；实例分割 `pills_instance_segmentation.hdl` |
| `examples\mvapps\count_bottles_with_deep_learning.mvapp` | `13,274,102` B<br>`c91497940193f137...` | `ev_4b6e199838d5ac68dd5fe37336594fb349d8a9a21597d37d0bc6280e604424f5`<br>summary `ev_0e30e6054759f0a016ca969bd8490f66834bd9f3a7b9bf3b25dd6eab45c8f356` | `9→9` 唯一节点（`file=7, dir=2`）；含双份 `6,118,342` B `HDLCOUNT` 载荷 |

> **复用证据与流式核查**：复用阶段 4 `segment_pill_defects.mvapp`（`ev_fc896740...`）、阶段 5 `halcondl.dll`（`ev_ea1194cb...` / `ev_0d40c19a...`）、阶段 1–2 `dxgi`/`POWRPROF` 导入证据；`classify_and_inspect_wood.mvapp`（`96.53 MB`）与 `detect_anomalies_of_bottles.mvapp`（`104.39 MB`）按批准计划跳过 REA 全包遍历，流式解码证实 `serialized_item_0`（`96,875,466` B `HDLMODEL` `00 06 / 00 02 00 05`）与 `serialized_item_1`（`38` B `HTUP` = `Training_Error`）。另盘点 `thirdparty\cuda12_8\` **`17`** DLL、`thirdparty\openvino\` `7` DLL + `plugins.xml`（`CPU`/`GPU`/`NPU`）与 `tools\.internal\dl\*.hdpl` `6` 文件 / `223` 明文过程。

### 0.13 阶段 6 实机 UIA / 截图核验摘要（6 个官方示例） `[观测事实]`

| 实机样本 | 关键工具面板 / 节点数与实测结论 |
| :--- | :--- |
| ① `classify_pills.mvapp` | `Classify Pill (Classify_Image)`（`p6_1_cls_s1.png`，`198` 节点，`pill_classifier.hdl`，`显示热图=0`，`类数量=3`，`[ginseng-cont...`，`40.94 ms`） |
| ② `detect_anomalies_of_bottles_in_the_global_context.mvapp` | `Detect_Anomalies_in_the_Global_Context`（`p6_2_gc_s1.png`，`201` 节点，`全部`+`显示热图=1`，`有异常=1`，`异常匹配度=1.2434115`，实证 **`工具状态=[99; 目前，通过...`** ROI 忽略告警，`63.47 ms`） |
| ③ `find_and_count_screw_types.mvapp` | `Find Screws (Find_Objects)`（`p6_3_scr_s1.png`，`194` 节点，`screw_finder.hdl`，`定向`，`对象数量=7` 绿框，`77.00 ms`） |
| ④ `segment_pill_defects.mvapp` | `Segment Pill Defects (Segment_Image_Pixel_Precisely)`（`p6_4_seg_s1.png`，`190` 节点，`segment_pill_defects.hdl`，`所有类`，`[188472; 112...`，绿色缺陷像素掩膜，`64.99 ms`） |
| ⑤ `count_bottles_with_deep_learning.mvapp` | `Count_With_Deep_Learning`（`p6_5_cdl_s1.png`，`200` 节点，训练面板 `00 包括`，`最低分值=0.7`，`数量=24`，`[1.0; 0.92; 0.92; 0...`，`40.74 ms`） |
| ⑥ `detect_anomalies_of_bottles.mvapp` | `Detect anomalies of bottles (Detect_Anomalies)`（`p6_6_da_s3.png`，`247` 节点，3 跳 `82→83(67.96ms)→84(1.71ms)→85`，`320×320`/`图像分数=0.5`，`有异常=1`/`0.313...`/`训练错误=0.000837`，实证 UI 错译 `阙值`/`图像分数`/`异常匹配度阙值异常`，`78.33 ms`） |

### 0.14 阶段 7 REA 取证矩阵（`rea-agents` v6.10.1） `[观测事实]`

| 目标文件 | 大小 / SHA-256 前缀 | REA Evidence ID（parent / summary / exports / imports / config） | 核心实证结论 |
| :--- | :--- | :--- | :--- |
| `bin\x64-win64\merlic_frontend.exe` | `55,284,600` B<br>`d5daff7f845d7ebd...` | 熵 `ev_f512038905f6e1e14b3e3a6aaffcdf11c42514866dd3df53032347f79f0c8d67`（summary `ev_ca38e929a15df3f85c4503190a75d1d68e44a6f89beb565e5ec03b8624c09d70`）<br>导出 `ev_1ff64c4391e39b20b2cd29837f82d233daeab73a206711fed87815197038910d`（summary `ev_8840ccde9b362ad5c38ba96c1df1a6ee38b8bf4611ea7bd769bb366037917b9f`）<br>导入 `ev_2e0a26b291848c9ca340ed62abdc30cb26c726d3e1e06ebc79aceb2bc3feefa8`<br>load_config `ev_419534c0be6518ce77e244dbb74c97c3fd0ddb1f3669641f5e073217bbbd73ed`<br>hardening `ev_8c86010a6c2871c532fdcaa4664ab13d1a8e32432a84e425366f369eaacd97d4` | **未加壳**（熵 `6.8801`，无 `.wibu.exe`）；导出仅 `2` 项 `qml_register_types_MERLIC_{Dialog,Qml}`；`27` DLL / `1,608` 导入（零 `WebEngine`/`libzmq`/`halcon*`）；1 条 TLS 回调在 `.text` |
| `bin\x64-win64\plugins\usermanagement\merlic_sqlite.dll` | `2,558,328` B<br>`78cb2f7cc9a98649...` | 熵 `ev_1a45221076394710e29d8a82e391592e7a57998fadbfa8ebd734a8b2c89bde50`（summary `ev_ecce112f914862c55ad7a6afee915d3917af7aaa95e6b50540517b0f639e4182`）<br>导入 `ev_e30ec78f9db411295ae06eb2b732fe9da61cb0afe5623c0c0196ce21ca3bb0c5`（复用阶段 1 导出 `ev_f96fc7a0...`） | **未加壳**（熵 `6.1867`）；`11` DLL / `298` 导入（零 `sqlite3.dll`/`Qt6Sql*`，**静态编译 SQLite + `sqlpp11@0.66`**）；专司 `.mudb` 用户库 |
| `bin\x64-win64\lupdate.exe` | `1,019,256` B<br>`e969d2d8505bc673...` | 熵 `ev_0b786550cccdaaef3e97299681c58784108fdaa409a94d1f1968e2fb4b7596b8`（summary `ev_89e8498ddd4ed1444bfbef1ad0195aba2b7c8c8ce5813f10caa8a380035c2d24`）<br>导入 `ev_e99875ea9f2510bbeb594a7813587cb2657e4d9e925dcf13e4ece105d4125624` | 未加壳（熵 `6.4549`）；`14` DLL / `768` 导入（含 `Qt6QmlMVTec` 239 + `Qt6CoreMVTec` 434） |
| `bin\x64-win64\lrelease.exe` | `731,512` B<br>`3d57cd57ea0b6d06...` | 熵 `ev_e146e6f1900d913835709fae9f83b50ef7678947fa4063a074f815a5a8d87c5e`（summary `ev_c97d005232138091d9c0f1b4280693b416808be41081fca8d53a1f1327bf4c6e`）<br>导入 `ev_1d41568579b4319b343d53e90721db543d68f609018c42474d2b68cf2e5b9aac` | 未加壳（熵 `6.4523`）；`13` DLL / `469` 导入（仅 `Qt6CoreMVTec` 381，零 QML） |
| `bin\x64-win64\QtWebEngineProcess.exe` | `817,016` B<br>`e16285a8e3e588c9...` | 熵 `ev_8c36de9fd043865f5d61510097c4b417e756bf4aa4dc9cc0a395ce70500f8229`（summary `ev_3affb915780f0063444ebbe25f363e8658c73a013bfb85d28088f9a66e999311`）<br>导入 `ev_0f72c0d057ba8750e76ce7fbfd83fc44cf98d167674660571f04a95eabc6bd48` | 未加壳（熵 `6.3958`）；`23` DLL / `311` 导入（仅调用 `Qt6WebEngineCoreMVTec` 4 符号） |
| `bin\x64-win64\plugins\tls\qopensslbackendMVTec.dll` | `326,008` B<br>`18426c0545c5bc09...` | 熵 `ev_46ebaedd4c5ee9c1782cf202c5cf8d22403a5d6a33db26d1878714fc6cebdd00`（summary `ev_cd6b1b59b6c2973c15c1ca63514eb2b64fc880eb3e93a9bf21ce9c87274b01c3`）<br>导出 `ev_a383ac51002f529a17cefa38abf0d314187165638bc2a073103f80560e807ac3` | 未加壳（熵 `6.4868`）；导出 `qt_plugin_instance`、`qt_plugin_query_metadata_v2` |

> **辅证与复用**：全量 `qres` v3 解包 `24` `.mvwidget` + `SharedComponents.rcc`（`526,630` B 明文）；解析 `4` 份 `widgets_complete_*.qm`（`391` 词条 / `34` 上下文）；聚合 **`67` 份 `SPDX-2.3` SBOM**（`871` 包记录）、`help.zip`（`13,922` 条目）与 `www\`（`MERLIC Instance Directory`）；复用阶段 1 `merlic_creator.exe`（`ev_edecf7c2...`）、阶段 2 `merlic_rte.exe` / `collect_support_information`。

### 0.15 阶段 7 实机 UIA / 截图核验摘要（进程内 Designer 双样本 + WebEngine 子进程） `[观测事实]`

| 实机样本 / 观测点 | 关键 UIA 类名与实测结论 |
| :--- | :--- |
| ① `demonstrate_evaluate_expression.mvapp` → `F9` Designer（PID `30028`） | 进程内顶层窗口 **`CMainWindow`**（`hwnd=9374434`，`94` 节点，`p7_1_dee_designer.png`/`tab2.png`）；菜单 `文件/编辑/本地化/用户管理/帮助`；工具栏含撤销/重做/网格/`启动 Frontend`；`CEditableTabWidget`（`主菜单`误译/`Fuses Counts`/`Arithmetic`）、`CQuickView`（`MERLICRuntimeButton_QMLTYPE_462`）、`CToolBox`、`CPropertyWidget`；切至 `Fuses Counts` 核实 `imageDisplay1` 与 `MERLICTable` |
| ② `measure_distance_to_center_led.mvapp` → `F9` Designer（PID `29748`） | `CMainWindow`（`hwnd=4262440`，`92` 节点，`p7_2_led_designer.png`）；视图 `Main`/`Thresholds`/`Info`/`+`（无 `Me_tr{}` 保持英文）；`MERLICDialogButton` ×2 + `MERLICSemaphore`（`Good`） |
| ③ `QtWebEngineProcess.exe` 伴生子进程 | Creator 启动即常驻 `1` 个（`73.5–74.1 MB`）；打开 Designer 后数量不变；退出后 `REMAINING_CREATOR=0 REMAINING_WEP=0` |

### 0.16 阶段 8 REA 取证矩阵（`rea-agents` v6.10.1） `[观测事实]`

| 目标文件 | 大小 / SHA-256 前缀 | REA `inspect_artifact` Evidence ID（parent / summary / inv） | 核心实证结论 |
| :--- | :--- | :--- | :--- |
| `examples\mvapps\count_frozen_dough_with_training.mvapp` | `1,608,846` B<br>`7b1d54c5c3b77dcd...` | `ev_3481831cee1ed8bbb3e601af340adc6a61b9fd2c684e5a20134b749009cd755b`<br>summary `ev_d145646588ed2fb5d08ea9b2de0028c5c5771359ad6174c04da03f70c8d8b3fe`<br>inv `ev_9f370770c185248f6403a205111ac493fe2569b71429af0f7d5bbd429b06f279` | `7→7` 唯一节点（`file=5, dir=2`，0 冲突）；含 `Zoom_Image`（`Zoom_Factor=0.5`, `5.608 ms`）及 `MERLICTraining` 控件 |

> **复用证据与明文开发套件核查**：复用阶段 1–4 已有 REA 归档——`check_correct_filling_in_3d_height_images.mvapp`（`ev_477b9d36...`）、`detect_only_scratches_with_photometric_stereo.mvapp`（`ev_2bf836c0...`）、`create_image_with_overlays.mvapp`（`ev_dda0bda0...`）、`adapt_brightness_for_measuring.mvapp`（`ev_c6157ffb...`）、`check_saw_angles.mvapp`（`ev_cc133a13...`）、`count_defect_clusters.mvapp`（`ev_c23df612...`）、`read_text_in_3d_height_images.mvapp`（`ev_02b69a4f...`）、`hdevenginecpp.dll`（`ev_3fc52438...`）；并完整梳理 `examples\tool_development\`（`15` 文件，含 `ConvertTool.py` 与明文 `Check_Wafer.hdpl`）和 `help\tool_development\`（`400` 文件）。

### 0.17 阶段 8 实机 UIA / 截图核验摘要（4 个官方示例） `[观测事实]`

| 实机样本 | 关键工具面板 / 节点数与实测结论 |
| :--- | :--- |
| ① `check_correct_filling_in_3d_height_images.mvapp` | 5 跳全通：`Convert_Disparity_To_Height_Image`（`184` 节点，`3.72 ms`）→ `Crop_Image`（`164`，`0.77 ms`）→ `Remove_Outlier_Pixels`（`220`，`49.38 ms`）→ **`Level_Surface`**（`p8_1_3d_s4.png`，`204`，`0.98 ms`，`水平面偏移量=0.1` + `倾斜补偿`）→ **`Scale_Gray_Range_To_8_Bit`**（`p8_1_3d_s5.png`，`217`，`0.73 ms`，`缩放系数=4250.0`/`偏移量=-170.0`） |
| ② `detect_only_scratches_with_photometric_stereo.mvapp` | **`Reconstruct_Surface_With_Photometric_Stereo`**（`p8_2_ps_s1.png`，`241` 节点，3 路光源图，概念工具提示框，`20.06 ms`）→ **`Convert_Pixel_Type`**（`p8_2_ps_s2.png`，`169`，`缩放字节`，`2.51 ms`） |
| ③ `create_image_with_overlays.mvapp` | **`Add_Overlay_To_Image`** `#8`（`216`，`6.87 ms`）→ **`#9 Add Code 39 Overlays`**（`p8_3_ovl2_s2.png`，`210`，5 路输入含工具组 `X/Y`，绿 EAN-13 + 3 青 Code 39 叠框，`6.45 ms`） |
| ④ `adapt_brightness_for_measuring.mvapp` | **`Rotate_Image`** `#3`（`p8_4_ab_s1.png`，`182` 节点，`角度=0.0`/`保持图像大小=1`，`3.04 ms`，下游直连 `通过匹配确定对齐` 与双路 `调整亮度`） |

---



---

## A1 阶段补采 REA 与实机 UIA 补拍台账 `[观测事实]`

### A1.1 未建档 `hio*.dll` I/O 驱动导出表补采（`rea-agents` v6.10.1）

| 目标文件 | 大小 / SHA-256 | REA `inspect_native_exports` Evidence ID | 核心实证结论 |
| :--- | :--- | :--- | :--- |
| `bin\x64-win64\hioIOGenTL.dll` | `506,744` B<br>`fea9ccc386eb48edd26054a2e616600c38725f799d91c5b006d83515fdb7249f` | `ev_233888610b1841aeea5eda7cbff2e3f76292d583bde527f8304f4ef4dbc2237a` | 完整 `1` 项导出：`HIOIInit`（ord `1`，`0x18000a480`）；对应 26.10 RN `IOGenTL 22.11.4` |
| `bin\x64-win64\hioNIDAQmx.dll` | `473,976` B<br>`447ee3c36da0d9769a78a75736f3e1d511f70e2a6af848f75e45cfa424bbfec6` | `ev_c7d3ac7e14fbe894f23eee9f58cd3e42723f6efb67350d5c6975992877fbd45f` | 完整 `1` 项导出：`HIOIInit`（ord `1`，`0x1800108c0`）；对应 26.10 RN `NIDAQmx 24.11.5` |
| `bin\x64-win64\hioInterface.dll` | `391,544` B<br>`c91daf098a1dda043a437569e0890a8288d09dba07ed8b4a72945e7beeaac31d` | `ev_38a658d8945834188019794e8c0a9462ef47ba369e960b99431be56838f34e74` | 完整 `1` 项导出：`HIOIInit`（ord `1`，`0x180008200`）；与阶段 3 `hioHilscher-cifX.dll` 统一单入口 ABI |

### A1.2 临时不保存实机 UIA / `PrintWindow` 补拍（PID `18060`，基于 `calibrate_for_ruler_simple.mvapp`）

- **`Set_Calibration_Origin`**（`0/37` 首拍，`a1_sco_default.png`，`204` UIA 节点，`0.22 ms`）：自动连入 `Image`，仅点 ROI 按钮启用，未接 `Calibration_Data` 时默认 `Tool_State=[0; 确定]`。
- **`Evaluate_Expression`**（26.10 空表达式报错态，`a1_eval_expr_empty_rn.png`，`193` UIA 节点，`0.01 ms`）：占位符 `请输入一个表达式`、红色 `×` 错误徽标与 `ToolFlow` 卡片变红，但 `Tool_State` 仍为 `[0; 确定]`。
- **`Evaluate_Contours`**（独立面板首拍，`a1_eval_contours_default.png`，`228` UIA 节点，`0.69 ms`）：无 ROI 按钮，默认 `特征名称=长度` / `20.0..200.0`，空输入时 `所有轮廓均已被选取=1`。
- **退出清理**：未保存丢弃退出，`CLEANUP REMAINING=0`（无残留 `merlic_creator.exe` 或 `QtWebEngineProcess.exe`）。


---

## A2 阶段补采 REA 与导出符号复核台账 `[观测事实]`

> 说明：执行 `A2` 前复用当前 MCP 会话已保留的 `check_single_switches.mvapp`、`count_frozen_dough_with_training.mvapp`、`measure_distance_to_center_led.mvapp`、`halconcpp.dll` 与 `hdevenginecpp.dll` 导出 Evidence，仅对原台账缺失的 `4` 份对齐/匹配官方示例 `.mvapp` 执行 `inspect_artifact`（`summary` 视图），结束后已调用 `close_binary` 关闭会话。

### A2.1 未建档 `.mvapp` 归档 REA 补采（`rea-agents` v6.10.1）

| 目标文件 | 大小 / SHA-256 | REA `inspect_artifact` Evidence ID（parent / summary / inventory） | 核心实证结论 |
| :--- | :--- | :--- | :--- |
| `examples\mvapps\check_bent_leads.mvapp` | `2,387,157` B<br>`9f94545d93e61ebedbb74e8c8755d6d33eee9e9f2d6f73c20ba9b377bb507b4e` | parent: `ev_4b282ba404c5a9e77a58009b99fd734cba3aad454c52574c4becc0ff69f91ada`<br>summary: `ev_b3fca6c4681cd8845a290bebacd55b05b154997de25c2eb7ff3a684c99c06365`<br>inventory: `ev_af36674683ae58a9e9350523016d08b4c8c70fa7622d2a305591c709c3566b4c` | `9` 节点 / `10` 条目（`file=7, dir=3`，`0` 冲突）；`Check_Presence_With_Matching_3/` 仅含 `Training_Image_5,6.hobj`（无 `serialized_item_*`） |
| `examples\mvapps\check_pen_parts.mvapp` | `6,063,405` B<br>`1b760ff6b6e0b69e8467d65e919e468f95a4e8daa0827d28ab05656eb3c59b46` | parent: `ev_62eab36d221eae3e6bd901a70a5b234b9300b86955d1ab4a0b1fc8d1d1cfb700`<br>summary: `ev_2de21a6c44fa24ea198edd7860fc52aab3692bca769d87b84698413da1ae6e5c`<br>inventory: `ev_33b10d125a11cd84fd40dc5c12d2253cb8dbf53337546f9d4848c8aebc9bd591` | `17` 节点 / `17` 条目（`file=11, dir=6`，`0` 冲突）；含 `Determine_Alignment_With_Matching_1/` 与 `Count_With_Matching_2..5/` 的 `Training_Image_5.hobj`（无 `serialized_item_*`） |
| `examples\mvapps\determine_circle_quality.mvapp` | `1,788,522` B<br>`2023ed20fcd29eac45fcb0e921e14a4b193eed6c585d7974354993e290fb7dc9` | parent: `ev_9b3386cc2c2aa5427a103a0b7f1ccbef44009002d39b8d4e6f58a7a05ea71f24`<br>summary: `ev_4345d67dd379c2a8aa95ebbe52fb17e8f968890b8ac4a8731dc44723659c0070`<br>inventory: `ev_94971350e66085e909da26834696a04b9b753ebb69672956bd4b05477977fead` | `7` 节点 / `7` 条目（`file=5, dir=2`，`0` 冲突）；无 `serialized_item_*` |
| `examples\mvapps\recognize_color_of_cables.mvapp` | `13,887,795` B<br>`2aee29d22ebed2524b8e99fe2dffe2eeed28eb8cee6e00a29a028f7f9a58eda4` | parent: `ev_3064f2c7018da7028b83001b65278a7e1bb0baee9dfeb5f76101c941bf959a43`<br>summary: `ev_eb6d48113d4cad2b07e8879a4b703b1d6512f7c68706c80ee7671122ea66beea`<br>inventory: `ev_9bb1ccce1d2ac54d5b79bf57736124648ff540a28e32436fbcf5ce7f10dbe24d` | `10` 节点 / `14` 条目（`file=11, dir=3`，`0` 冲突）；`Determine_Alignment_With_Straight_Border_1/` **实证持久化 `serialized_item_0`（`552` B）与 `serialized_item_1`（`541` B）+ `Training_Image_3.hobj`（`15.05 MB`）** |

### A2.2 复用既有 DLL 导出 Evidence 复核

- **`hdevenginecpp.dll`**（复用阶段 1 `ev_3fc5243815493b7571e9a5f041ba7771cffc620ba246da189d3eb57af3a867c9`）：确认存在 **`ord=806 addr=0x18002b990 ?Execute@HDevProcedureCall@HDevEngineCpp@@QEAAXXZ`**，闭环消除 `Determine_Alignment_With_Straight_Border.md` 中 `Execute` 在 `halconcpp.dll` 扫描时的未命中告警。
- **`halconcpp.dll`**（复用阶段 2 `ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b`）：确认对齐与匹配核心算子导出符号存在。
- **限制与未知项**：`inspect_artifact` 仅盘点 ZIP 中央目录条目与内容哈希，不执行工程或解析加密 `.mvtool` 过程体；`examples\containers\rte\data\recognize_color_of_cables.mvapp`（`13,369,932` B）为独立副本，未单独打开建档。


---

## A3 阶段 REA 证据复用索引与 `tools\.internal\dl\` 核验台账 `[观测事实]`

> 说明：执行 `A3` 前通过 `binary_session`（`open=False`）与 `get_evidence_bundle`（`total_retained_records=334`）确认全部 `7` 个 DL/HALCON DLL 导出证据与 `6` 份常规示例 `.mvapp` 归档证据均已保留，本阶段**零重复调用 REA**；延续既批策略，`classify_and_inspect_wood.mvapp`（`101,221,193` B）与 `detect_anomalies_of_bottles.mvapp`（`109,460,602` B）跳过全包遍历，复用流式解码结果。

### A3.1 复用既有 REA Evidence ID 索引

| 类别 | 目标文件 | 复用 Evidence ID（完整） | 本批核验用途 |
| :--- | :--- | :--- | :--- |
| DLL 导出 | `halcon.dll` | `ev_5e4c12518f1d0e18a7d4761c35a27605885e6fe12b4032bd6536c53992150ace` | 确认 `HHandleTypeDLModelRef`、`HHandleTypeDLModelCountingRef`、`HHandleTypeDLModelOcrRef`、`HIODLMODEL_MAGIC_BYTES`、`HIODLMODELOCR_MAGIC_BYTES`、`HDLModuleIsLoadedCheck`、`HDLModuleSetSymbol` |
| DLL 导出 | `halconcpp.dll` | `ev_e6de4b7c7604209c0d7c97c760c0635a533b2e1181830d45bbd074cdbc1a2f4b` | 确认 `HDlModel::{ReadDlModel,WriteDlModel,ApplyDlModel,GetDlModelParam,SetDlModelParam,OptimizeDlModelForInference,TrainDlModelAnomalyDataset}` 与 `HDlModelCounting::{Create,Prepare,Apply,Read,Write,Get,Set}DeepCountingModel*`、`HDlDevice::QueryAvailableDlDevices`（同时证实不存在 `SerializeDeepCountingModel`/`DeserializeDeepCountingModel` 同名导出） |
| DLL 导出 | `halcondl.dll` | `ev_8007f38b981b1056275b2e6e18c561829ac96dade3ae46690a86fa05a89c58f6` | `HDLModuleGetSymbol`、`NvOptimusEnablementCuda` |
| DLL 导出 | `hAI2ibOpenVINOLoader.dll` | `ev_4b7cfb723fddc39730f3d8b246f9415f1b7ce0228552b0e938604e61bc4b6042` | AI² OpenVINO `21.5.5.4` 延迟加载器 |
| DLL 导出 | `hAI2OpenVINO.dll` | `ev_c40f38e46c90695588d5ef343131d5e0c3681a6855329a931b91e93d322d278c` | AI² OpenVINO 适配层 |
| DLL 导出 | `hAI2ibTensorRT.dll` | `ev_f348e50e62ce72131da9ca814d1a38a164f3ec8f6a5eecf1b5cc04a9d80c042f` | AI² TensorRT `25.11.4.0` 插件 |
| DLL 导出 | `hdevenginecpp.dll` | `ev_3fc5243815493b7571e9a5f041ba7771cffc620ba246da189d3eb57af3a867c9` | HDevelop 过程调度桥接层 |
| `.mvapp` 归档 | `classify_pills.mvapp` | `ev_5b1492e6a9642e2f51ce7f1a4979d2069662b0ab51a0c17a667bca72252d5e35` | `Classify_Image` 示例（`5→5` 节点） |
| `.mvapp` 归档 | `detect_anomalies_of_bottles_in_the_global_context.mvapp` | `ev_f8f0219728c230507362c48e343a7eb8e15dc5cc19ee44156bd5e0fa99c773ea` | `Detect_Anomalies_in_the_Global_Context` 示例（`Tool_State=99`） |
| `.mvapp` 归档 | `find_and_count_screw_types.mvapp` | `ev_bae7298a5e6de8a774195c3ec7fdc75811f8c237909598d91555213c1482429f` | `Find_Objects` 定向检测示例 |
| `.mvapp` 归档 | `segment_pills_by_shape.mvapp` | `ev_88d00818f93df3876df990a30d0ebeafb0cbdbac1968e398acab45397ddf8ac2` | `Find_Objects` 实例分割示例 |
| `.mvapp` 归档 | `segment_pill_defects.mvapp` | `ev_b4d98d4de897cce51943c7d2493851a3348aeb752de9a516f7c3c04d8241497d` | `Segment_Image_Pixel_Precisely` 示例 |
| `.mvapp` 归档 | `count_bottles_with_deep_learning.mvapp` | `ev_4b6e199838d5ac68dd5fe37336594fb349d8a9a21597d37d0bc6280e604424f5` | `Count_With_Deep_Learning` 双 `HDLCOUNT` 示例 |

### A3.2 `tools\.internal\dl\*.hdpl` 全量 SHA-256 核验（`6` 文件 / `223` 明文过程 / `0` 加密）

| 文件 | 大小（B） | SHA-256 | HALCON | 过程数 |
| :--- | ---: | :--- | :---: | :---: |
| `dl_anomaly_postprocessing.hdpl` | `10,019` | `c346fa47d72ad7d245039d65189f7942e7bfd5fee095f28387fc354e0927a590` | `22.05.0.1` | `5` |
| `dl_dataset.hdpl` | `312,649` | `6eb5dc68fb614b178dd64d65f6d806853d954b1cb46b31269de0fcccbb555236` | `26.05.0.0` | `40` |
| `dl_evaluation.hdpl` | `430,247` | `a210719218300c2c4bbc241667091e494e7e5dbb96cc70d252be2e6754f13ca0` | `26.05.0.0` | `38` |
| `dl_preprocessing.hdpl` | `348,339` | `74134e1a335dbaa6b729a0f4aa3fa8c82e9a5b1c1044a36e4ed655c28d0ac606` | `26.05.0.0` | `51` |
| `dl_training.hdpl` | `253,712` | `a10c8da441380f8dbdc5c2aeb87ac2d9c0c2365aaa0746512a5f0091618c323c` | `26.05.0.0` | `26` |
| `dl_visualization.hdpl` | `679,932` | `93b91b093c39a9149f936575593e848dedf8720b938dcc45dd112f826ed24fa3` | `26.05.0.0` | `63` |

### A3.3 实机截图归档核验（`6` 张正文铺图，零冗余 GUI 启动）
- 已目视核验并拷入各工具 `./images/`：`p6_1_cls_s1.png`（`451,812` B）、`p6_6_da_s3.png`（`319,070` B）、`p6_2_gc_s1.png`（`232,839` B）、`p6_3_scr_s1.png`（`709,165` B）、`p6_4_seg_s1.png`（`344,537` B）、`p6_5_cdl_s1.png`（`224,389` B）。明确排除 `p6_6_da_s1.png`（上游 `Determine_Alignment_With_Matching`）与 `p6_6_da_s2.png`（上游 `Align_Image`）。
- **限制与未知项**：`6` 个 `.mvtool` 全部 `43` 段过程体均为 `<xb>` 加密未解密；PE 导出存在性不证明运行时必然调用；未在本机实测 AI² `TensorRT(TM)` / `OpenVINO(TM)` 推理、OOD 扩展分类器、`_MouseMoved` 悬停浮窗、`segment_pills_by_shape.mvapp` 实机界面与工具内重新训练流程。


---

## A4 阶段 REA 证据复用索引与 `0/37` 实机补拍台账 `[观测事实]`

> 说明：全部 `7` 份读取/OCR 相关 `.mvapp` 与 `4` 份 HALCON/AI² DLL 导出 Evidence 均已在当前会话保留，本阶段**零重复调用 REA**；仅对 `3` 个 `0/37` 零示例工具执行单次只读不保存 Creator 实机补拍（基于 `evaluate_ecc_200_print_quality.mvapp`，丢弃退出，`CLEANUP REMAINING=0`）。

### A4.1 复用既有 REA Evidence ID 索引
- **`.mvapp` 归档（`7/7` 全覆盖）**：
  - `create_image_with_overlays.mvapp`：`ev_dda0bda0ad4ed0b613760c2d00a4be7524f7089361f483fdf8101499275f9dc0`
  - `evaluate_ecc_200_print_quality.mvapp`：`ev_41ca528feaab237bbb5a901161c76d761e489b166252bb1a150b37eb6852468c`
  - `read_barcode.mvapp`：`ev_197eee9484efe016d2830cf00d1a2f672bdabbc66290e088e8682ccee656f3d8`
  - `read_best_before_date_with_orientation.mvapp`：`ev_e249877a08054ede92a52f6785d7507d66b37dc9f6e115054fe35f01ea6622f7`
  - `read_lot_number_and_ECC200.mvapp`：`ev_4a924bece3cb80a90041e541e42eeb867bc09648d3774a91df5bc96da067aba3`
  - `read_text_in_3d_height_images.mvapp`：`ev_02b69a4f54d64fe9283ba74cd1b8f08f9c05c7c193959ff987485c21f0874675`
  - `verify_chip_number.mvapp`：`ev_f2b4e4d1a854207b378c55f4e5bd2b9814b1394d1b54078b1185e10b6750dfa4`
- **DLL 导出符号（`audit_halcon_exports.json` 复核）**：
  - `halconcpp.dll`（`ev_e6de4b7c...`）：`HBarCode`（`86` 符号）、`HDataCode2D`（`69` 符号）、`HTextModel`（`43` 符号）、`HOCRMlp`（`102` 符号）、`HOCRCnn`（`53` 符号）、`HDlModelOcr`（`CreateDeepOcr`/`ApplyDeepOcr`/`GetDeepOcrParam`/`SetDeepOcrParam`/`ReadDeepOcr`/`WriteDeepOcr`）；
  - `halcon.dll`（`ev_5e4c1251...`）：`HHandleTypeDLModelOcrRef`、`HIODLMODELOCR_MAGIC_BYTES`、`IPOCRCNNPreProcInputImage`；
  - `halcondl.dll`（`ev_8007f38b...`）：`HDLModuleGetSymbol`。

### A4.2 实机截图归档与 `0/37` 补拍（`PID=29552`，丢弃退出）
- **复用既有 `p5_*.png`（`5` 张，排除误标 `08_read_barcode_main.png`）**：`p5_1_rbc_s1.png`（`228,780` B）、`p5_2_eccpq_s1.png`（`97,545` B）、`p5_3_lot_a_s1.png`（`558,982` B）、`p5_4_ocr3d_s3.png`（`108,779` B）、`p5_5_deepocr_s1.png`（`311,921` B）。
- **新增 `0/37` 补拍（真实鼠标双击 `RealDblClick`，`CLEANUP REMAINING=0`）**：
  - `a4_qr_default.png`（`84,729` B，`251` UIA 节点）：`Read_QR_Code`，默认 `QR 码` / `Expected=1` / `Tool_State=3` / `8.23 ms`；
  - `a4_aztec_default.png`（`83,411` B，`244` UIA 节点）：`Read_Aztec_Code`，默认 `Expected=1` / `Tool_State=3` / `3.26 ms`；
  - `a4_pdf417_default.png`（`83,046` B，`244` UIA 节点）：`Read_PDF417`，默认 `Expected=1` / `Tool_State=3` / `8.51 ms`。
- **限制与未知项**：全部 `7` 个 `.mvtool` 共 `81` 段过程体均为 `<xb>` 加密未解密；`3` 个 `0/37` 工具因无随附实码示例仅实拍未检出态（`Tool_State=3`），未实测其解码成功态与 `Print_Quality_Features` 标签差异；首次 `PostMessage` 双击未触发插入，目视核验拦截后改用 `RealDblClick` 重拍成功。


---

## A5 阶段 REA 证据复用索引与 `0/37` 实机补拍台账 `[观测事实]`

> 说明：全部 `8` 份检查/缺陷检测/计数/定位官方主示例 `.mvapp` 与 `3` 份 HALCON DLL 导出 Evidence 均已在当前会话保留，本阶段**零重复调用 REA**；仅对 `5` 个 `0/37` 零示例工具执行单次只读不保存 Creator 实机补拍（基于 `check_correct_filling_in_3d_height_images.mvapp`，丢弃退出，`CLEANUP REMAINING=0`）。

### A5.1 复用既有 REA Evidence ID 索引
- **`.mvapp` 归档（`8/8` 主示例全覆盖；`examples\containers\rte\data\recognize_color_of_cables.mvapp` 为独立容器副本未单独打开）**：
  - `check_correct_filling_in_3d_height_images.mvapp`：`ev_477b9d36aac1de5ce45a724433aeb074d02c6497bd9f8adccc409594c2dd294e`
  - `check_presence_of_fuses.mvapp`：`ev_c8a4ed9f5ed0ddfccae48312946797873e40fa64d9816a3211bc28f793943933`
  - `check_single_switches.mvapp`：`ev_800d8136c911917ae56e0abb8e277587a6a04727d30b6fd1462d1052954c20f9`
  - `count_defect_clusters.mvapp`：`ev_c23df612240dd1bc88490cbf5eb0c6c2f74c6ca54895500b7e999d47a8b0a594`
  - `demonstrate_evaluate_expression.mvapp`：`ev_fe507c421914999d04e0e29cc97e26efe6ab262be539fc4cd33350eb6beeb2a5`
  - `detect_only_scratches_with_photometric_stereo.mvapp`：`ev_2bf836c0f3e443e0196e6bd609a2d689ec5814a12ff2b9359e19a6ffe2715718`
  - `detect_scratches_on_metal.mvapp`：`ev_7b4440190f55705fa0141f7856c7c7676818b7204399117ff2526b4735d5f237`
  - `recognize_color_of_cables.mvapp`：`ev_3064f2c7018da7028b83001b65278a7e1bb0baee9dfeb5f76101c941bf959a43`
- **DLL 导出符号（`audit_halcon_exports.json` 复核）**：`halcon.dll`（`ev_5e4c1251...`）、`halconcpp.dll`（`ev_e6de4b7c...`）、`halcondl.dll`（`ev_8007f38b...`）。实证 `TransFromRgb`、`LinesGauss`、`DynThreshold`、`MeanImage`、`Threshold`、`Connection`、`SelectShape`、`AreaCenter`、`SmallestCircle`、`ClosingCircle`、`DilationCircle`、`CoocFeatureImage`、`ClassifyImageClassGmm`、`ClassifyImageClassMlp`、`ClassifyImageClassLut`、`GrayFeatures`、`FitLineContourXld`、`Union1`、`AffineTransRegion`、`AffineTransContourXld`、`Intensity`、`SobelAmp`、`TopHat`、`BottomHat`、`ImagePointsToWorldPlane` 均存在。

### A5.2 实机截图归档与 `0/37` 补拍（`PID=28392`，丢弃退出）
- **保留 `Recognize_Color` 既有 `11` 张正文图**。
- **拷入既有 `p4_*.png`（`5` 张）**：`p4_4_fus_s1.png`（`325,449` B）、`p4_2_scr_s2.png`（`336,233` B）、`p4_1_cdc_s1.png`（`262,413` B）、`p4_1_cdc2_s1.png`（`269,715` B）、`p4_6_cbl_s1.png`（`184,859` B）。
- **新增 `0/37` 补拍（`ChildDblClick` 定位 Qt6 `QTreeView` 子 viewport 句柄，`CLEANUP REMAINING=0`）**：
  - `a5_cosgv_default.png`（`117,278` B，`203` UIA 节点）：`Count_Objects_with_Similar_Gray_Values`，`Min/Max_Gray=200/255`，`数量=0`，`Tool_State=[0; 确定]`，`0.71 ms`；
  - `a5_conub_default.png`（`119,244` B，`199` UIA 节点）：`Count_On_Non_Uniform_Background`，`对象属性=亮`/`近似宽度=10`，`数量=30`，`Tool_State=[0; 确定]`，`3.89 ms`；
  - `a5_lbt_default.png`（`114,281` B，`211` UIA 节点）：`Locate_Bright_Tips`，`最小灰度值=200`，`Tool_State=[0; 确定]`，`0.59 ms`；
  - `a5_libl_default.png`（`119,975` B，`214` UIA 节点）：`Locate_In_Back_Light`，`最小/最大面积=2/500`，检出紫色十字中心，`Tool_State=[0; 确定]`，`12.51 ms`；
  - `a5_losgv_default.png`（`119,091` B，`228` UIA 节点）：`Locate_Objects_with_Similar_Gray_Values`，`Min/Max_Gray=200/255` + `Min/Max_Area=100/125000`，`Tool_State=[0; 确定]`，`0.66 ms`。
- **限制与未知项**：全部 `11` 个 `.mvtool` 共 `75` 段过程体均为 `<xb>` 加密未解密；`5` 个 `0/37` 工具因无官方专用示例图仅以 3D 视差图实拍默认态，未实测 `easyTouch` 鼠标悬停/点击学习、标定世界坐标输出或 `Fitted_Circles` 叠加效果；`SetCursorPos` 在该会话返回 `moved=False`，改用 `ChildWindowFromPointEx` + `PostMessage(WM_LBUTTONDBLCLK)` 直投 `QTreeView` 子 viewport 稳定成功。


---

## A6 阶段 REA 证据复用索引与实机补拍台账 `[观测事实]`

> 说明：全部 `10` 份测量/综合测量官方示例 `.mvapp` 与 `3` 份 HALCON DLL 导出 Evidence 均已在当前会话保留，本阶段**零重复调用 REA**；执行只读不保存 Creator 补拍（丢弃退出，`CLEANUP REMAINING=0`），补齐 `3` 个有示例节点实况与 `4` 个 `0/37` 默认态共 `7` 张新 PNG。

### A6.1 复用既有 REA Evidence ID 索引
- **`.mvapp` 归档（`10/10` 全覆盖）**：
  - `adapt_brightness_for_measuring.mvapp`：`ev_c6157ffb472eacefc8d8306d7907d2a94c3c9747c416e05531bdd8062e2aa945`
  - `calibrate_for_ruler_changed_distance.mvapp`：`ev_dfff0f67...`
  - `calibrate_for_ruler_distorted.mvapp`：`ev_26192531...`
  - `calibrate_for_ruler_simple.mvapp`：`ev_9a2cc67e...`
  - `check_saw_angles.mvapp`：`ev_cc133a13ecdf67de93eff434feda13298b1f1dd110162ca31deafe0d137943c6`
  - `determine_circle_quality.mvapp`：`ev_9b3386cc2c2aa5427a103a0b7f1ccbef44009002d39b8d4e6f58a7a05ea71f24`
  - `measure_distance_between_corners.mvapp`：`ev_6987565228b8795e746db78c67b2704a8d8b90477e0d1259fe75dee3b0f8f64b`
  - `measure_distance_segment_circle_calibrated.mvapp`：`ev_62fe969f...`
  - `measure_distance_to_center_led.mvapp`：`ev_91597ea9495e10d66ecbccdb631745468e335315fa04eafdfa8ccc3e9d59c4d5`
  - `observability_measure_distance_segment_circle_calibrated.mvapp`：`ev_77651663de23b74621c99b48946797873e40fa64d9816a3211bc28f793943933`
- **`Me_*` 与 DLL 导出复核**：`audit_internal_procs.json` 证实存在 `Me_get_line`/`Me_insert_line` 而**不存在** `Me_get_segment`/`Me_insert_segment`；`audit_halcon_exports.json` 证实 `FitCircleContourXld`/`FitLineContourXld`/`EdgesSubPix`/`LinesGauss`/`MeasurePairs`/`MeasurePos`/`GenMeasureRectangle2`/`IntersectionLines`/`IntersectionLineCircle`/`DistancePl`/`DistancePp`/`ProjectionPl`/`AngleLl`/`AngleLx`/`ImagePointsToWorldPlane`/`HXLDFitCircle`/`HFitCircleGeometric`/`HXLDFitCircleAlgebraic` 均命中。

### A6.2 实机截图归档与补拍（`PID=32988 / 34296 / 26956`，全部丢弃退出）
- **保留 `5` 基线既有 `64` 张正文图**（`Fit_Circle` `13`、`Fit_Segment` `15`、`Measure_Circle` `17`、`Measure_Opposite_Edges` `6`、`Measure_Row_Spacing` `13`）。
- **拷入既有 `p4_3_cor_s1/s2/s3.png`（`3` 张）**：`p4_3_cor_s1.png`（`281,868` B，`Measure_Oriented_Edge_Segment` `#106`，`1.98 ms`）、`p4_3_cor_s2.png`（`266,815` B，`Measure_Segment_To_Segment` `#108`，`0.75 ms`）、`p4_3_cor_s3.png`（`264,901` B，`Measure_Point_To_Point` `#110`，`0.52 ms`）。
- **新增 `7` 张实机补拍（`CLEANUP REMAINING=0`）**：
  - `a6_mles_live.png`（`271,752` B，`235` 节点）：`Measure_Longest_Edge_Segment` `#116`，`55.047561` / `89.336345°` / `1.99 ms`；
  - `a6_cts_live.png`（`263,913` B，`215` 节点）：`Measure_Circle_To_Segment` `#117`，`16.091019` / `14.303785` / `0.68 ms`；
  - `a6_mpe_live.png`（`155,060` B，`249` 节点）：`Measure_Parallel_Edges` `#8`（`LED Center`），`1.7581614` / `0.80 ms`；
  - `a6_mlls_default.png`（`252,069` B，`228` 节点）：`Measure_Longest_Line_Segment`（`0/37`），`Tool_State=[3; ...]`，`11.21 ms`；
  - `a6_outliers_default.png`（`252,413` B，`231` 节点）：`Measure_Outliers`（`0/37`），`Tool_State=[0; 确定]`，`0.26 ms`；
  - `a6_stp_default.png`（`249,674` B，`212` 节点）：`Measure_Segment_To_Point`（`0/37`），`Tool_State=[0; 确定]`，`0.23 ms`；
  - `a6_ctp_default.png`（`249,599` B，`215` 节点）：`Measure_Circle_To_Point`（`0/37`），`Tool_State=[0; 确定]`，`0.25 ms`。
- **限制与未知项**：全部 `15` 个 `.mvtool` 共 `90` 段过程体均为 `<xb>` 加密未解密；`4` 个 `0/37` 工具仅实拍默认态/未检出态，未实测 `easyTouch` 点击学习、极端并行退化与标定相切态。



---

## A7a 阶段 REA 证据复用索引与实机补拍台账 `[观测事实]`

> 说明：全部 `4` 份预处理相关 `.mvapp` 与 `3` 份 HALCON DLL 导出 Evidence 均已在当前会话保留，本阶段**零重复调用 REA**；复用阶段 8 `p8_*.png` `5` 张，执行 `2` 次只读不保存 Creator 会话（`PID=28756 / 29036`，丢弃退出，`CLEANUP REMAINING=0`）补齐 `Zoom_Image` 与 `6` 个 `0/37` 工具共 `7` 张新 PNG。

### A7a.1 复用既有 REA Evidence ID 索引
- **`.mvapp` 归档（`4/4` 全覆盖；`classify_pills.mvapp` 仅作 RGB 彩图实机载体）**：
  - `check_correct_filling_in_3d_height_images.mvapp`：`ev_477b9d36aac1de5ce5a724433aeb074d02c6497bd9f8adccc409594c2dd294e`
  - `read_text_in_3d_height_images.mvapp`：`ev_02b69a4f54d64fe9283ba74cd1b8f08f9c05c7c193959ff987485c21f0874675`
  - `adapt_brightness_for_measuring.mvapp`：`ev_c6157ffb472eacefc8d8306d7907d2a94c3c9747c416e05531bdd8062e2aa945`
  - `count_frozen_dough_with_training.mvapp`：`ev_3481831cee1ed8bbb3e601af340adc6a61b9fd2c684e5a20134b749009cd755b`
  - （实机载体）`classify_pills.mvapp`：`ev_5b1492e6a9642e2f51ce7f1a4979d2069662b0ab51a0c17a667bca72252d5e35`
- **DLL 与 `.hdpl` 真值复用**：`halcon.dll`（`ev_5e4c1251...`，`HCropImageDomain`）、`halconcpp.dll`（`ev_e6de4b7c...`，`CropRectangle2`/`DisparityImageToXyz`/`Decompose3`/`InvertImage`/`TransFromRgb`/`Rgb1ToGray`/`MirrorImage`/`ZoomImageSize`/`ZoomImageFactor`/`RotateImage`/`FitSurfaceFirstOrder`/`FitSurfaceSecondOrder`/`GenImageSurfaceFirstOrder`/`GenImageSurfaceSecondOrder`/`SubImage`/`ScaleImage`/`MinMaxGray`/`GrayHisto`/`HistoToThresh`）、`halcondl.dll`（`ev_8007f38b...`）、`MERLICHelper.hdpl`（`audit_internal_procs.json`，SHA-256 `6a54e5d0...`，`Me_allow_only_one_roi`）。

### A7a.2 实机截图归档与补拍（`PID=28756 / 29036`，`CLEANUP REMAINING=0`）
- **保留 `Crop_Image` 既有 `22` 张正文图**。
- **拷入阶段 8 `p8_*.png`（`5` 张）**：`p8_1_3d_s1.png`（`101,650` B，`Convert_Disparity_To_Height_Image`，`3.72 ms`）、`p8_1_3d_s3.png`（`151,488` B，`Remove_Outlier_Pixels`，`49.38 ms`）、`p8_1_3d_s4.png`（`132,039` B，`Level_Surface`，`0.98 ms`）、`p8_1_3d_s5.png`（`156,395` B，`Scale_Gray_Range_To_8_Bit`，`0.73 ms`）、`p8_4_ab_s1.png`（`317,709` B，`Rotate_Image`，`3.04 ms`）。
- **新增 `7` 张实机补拍（全部通过 `read_file` 目视核验）**：
  - `a7a_zoom_live.png`（`407,845` B，`215` 节点）：`Zoom_Image` `#2`（`count_frozen_dough_with_training.mvapp`），`缩放系数=0.5`，**透传 RGB**，`2.52 ms`；
  - `a7a_gcc_live.png`（`221,613` B，`180` 节点）：`Get_Color_Channels`（`0/37`），默认显示蓝通道，`0.22 ms`；
  - `a7a_tcs_live.png`（`211,086` B，`211` 节点）：`Transform_Color_Space`（`0/37`），默认 `hsi` 显示色调通道，`0.67 ms`；
  - `a7a_ttg_live.png`（`198,443` B，`171` 节点）：`Transform_To_Grayscale_Image`（`0/37`），`0.55 ms`；
  - `a7a_igv_live.png`（`423,951` B，`168` 节点）：`Invert_Gray_Values`（`0/37`），**实证 `<docu> mc=false` 下仍逐通道反相 RGB 彩图**，`0.57 ms`；
  - `a7a_mirror_live.png`（`428,509` B，`191` 节点）：`Mirror_Image`（`0/37`），默认 `水平` 上下翻转，**实证透传 RGB**，`0.50 ms`；
  - `a7a_resize_live.png`（`420,582` B，`232` 节点）：`Resize_Image`（`0/37`），默认 `512×512`/`常数`，保留 RGB，`2.38 ms`。
- **限制与未知项**：全部 `13` 个 `.mvtool` 共 `50` 段过程体均为 `<xb>` 加密未解密；未实测 `Curvature Compensation`、`Automatic Suppression of Outliers`（非 Fast）、`diagonal` 镜像在非方图上的表现以及非 8 位浮点图在 `Invert_Gray_Values`/`Get_Color_Channels` 中的真实输出类型。



---

## A7b 阶段 REA 证据复用索引与实机补拍台账 `[观测事实]`

> 说明：全部 `3` 份图像滤镜/ROI 相关 `.mvapp` 与 `3` 份 HALCON DLL 导出 Evidence 均已在当前会话保留，本阶段**零重复调用 REA**；复用阶段 8 `p8_2_ps_s2.png` `1` 张，并在单次只读不保存 Creator 会话（`PID=10292`，丢弃退出，`CLEANUP REMAINING=0`）中补齐 `Adapt_Brightness` 与 `11` 个 `0/37` 工具共 `12` 张新 PNG。

### A7b.1 复用既有 REA Evidence ID 索引
- **`.mvapp` 归档（`3/3` 全覆盖）**：
  - `adapt_brightness_for_measuring.mvapp`：`ev_c6157ffb472eacefc8d8306d7907d2a94c3c9747c416e05531bdd8062e2aa945`
  - `detect_scratches_on_metal.mvapp`：`ev_7b4440190f55705fa0141f7856c7c7676818b7204399117ff2526b4735d5f237`
  - `detect_only_scratches_with_photometric_stereo.mvapp`：`ev_2bf836c0f3e443e0196e6bd609a2d689ec5814a12ff2b9359e19a6ffe2715718`
- **DLL 与 `.hdpl` 真值复用**：`halconcpp.dll`（`ev_e6de4b7c...`，`37/37` 候选导出命中：`ScaleImage`/`ScaleImageMax`/`ConvertImageType`/`GrayErosionShape`/`GrayDilationShape`/`GrayOpeningShape`/`GrayClosingShape`/`GrayTophat`/`GrayBothat`/`GrayRangeRect`/`MeanImage`/`BinomialFilter`/`GaussFilter`/`MedianImage`/`SmoothImage`/`SubImage`/`MultImage`/`AddImage`/`MaxImage`/`MinImage`/`AbsImage`/`HighpassImage`/`SobelAmp`/`Laplace`/`LinesGauss`/`EdgesImage`/`GenCircle`/`GenRectangle1`/`GenRectangle2`/`GenRegionPoints`/`GenRegionLine`/`Union1`/`ReduceDomain` 等）、`halcon.dll`（`ev_5e4c1251...`）、`halcondl.dll`（`ev_8007f38b...`）、`MERLICHelper.hdpl`（`audit_internal_procs.json`）。

### A7b.2 实机截图归档与补拍（`PID=10292`，`CLEANUP REMAINING=0`）
- **保留 `Convert_Region_to_ROI` 既有 `21` 张正文图**。
- **拷入阶段 8 `p8_2_ps_s2.png`（`1` 张）**：`368,055` B（`Convert_Pixel_Type` `#5`，`缩放字节`，`2.51 ms`）。
- **新增 `12` 张实机补拍（全部经 `read_file` 目视核验）**：
  - `a7b_ab_live.png`（`273,064` B，`215` 节点）：`Adapt_Brightness` `#5 Increase Brightness`，`增益=1.8`/`偏移=0`，`1.16 ms`；
  - `a7b_gm_default.png`（`207,566` B，`192` 节点）：`Apply_Gray_Morphology`（`0/37`），`开运算`/`3.0`，`2.95 ms`；
  - `a7b_cs_default.png`（`210,537` B，`236` 节点）：`Correct_Shading`（`0/37`），训练缩略图态，`0.00 ms`；
  - `a7b_ee_default.png`（`259,807` B，`193` 节点）：`Emphasize_Edges`（`0/37`），`索贝尔`/`1`，`1.69 ms`；
  - `a7b_mi_default.png`（`303,166` B，`228` 节点）：`Merge_Images`（`0/37`），实测 **`[1; 需要两个输入图像]`**，`0.22 ms`；
  - `a7b_rin_default.png`（`270,258` B，`190` 节点）：`Reduce_Image_Noise`（`0/37`），`二项式`/`2`，`2.08 ms`；
  - `a7b_cr2r_default.png`（`302,522` B，`208` 节点）：`Convert_ROI_to_Region`（`0/37`），`联合的区域`，空 ROI `Tool_State=[0; 确定]`，`0.24 ms`；
  - `a7b_cpt_default.png`（`295,024` B，`193` 节点）：`Create_Point`（`0/37`），`200.0/200.0`，`0.38 ms`；
  - `a7b_cc_default.png`（`300,312` B，`200` 节点）：`Create_Circle`（`0/37`），`200.0/200.0/100.0`，`0.46 ms`；
  - `a7b_csg_default.png`（`299,486` B，`207` 节点）：`Create_Segment`（`0/37`），**实测 `Y 轴起点=200`（`<docu> def='100'`）**，`0.36 ms`；
  - `a7b_cpr_default.png`（`307,573` B，`207` 节点）：`Create_Paraxial_Rectangle`（`0/37`），`200.0/200.0/60.0×100.0`，`0.48 ms`；
  - `a7b_crect_default.png`（`303,214` B，`217` 节点）：`Create_Rectangle`（`0/37`），`200.0/200.0/100.0×60.0/0.0`，`0.45 ms`。
- **限制与未知项**：全部 `14` 个 `.mvtool` 共 `52` 段过程体均为 `<xb>` 加密未解密；未实测 `Merge_Images` HDR/曝光融合双曝光图、`Correct_Shading` 切回处理视图全白 `255` 态与 `Create_*` 极端多值越界行为。



---

## A8a 阶段 REA 证据复用索引与实机补拍台账 `[观测事实]`

> 说明：全部 `4` 份常规后处理示例 `.mvapp` 与 `3` 份 HALCON DLL 导出 Evidence 均已在当前会话保留，本阶段**零重复调用 REA**（`classify_and_inspect_wood.mvapp` 延续跳过全包遍历）；通过只读不保存 Creator 会话（`PID=27976 / 21116 / 25632`，丢弃退出，`CLEANUP REMAINING=0`）补齐 `Determine_Data_History`、`Transform_Regions` 与 `6` 个 `0/37` 属性/排序工具共 `8` 张新 PNG。

### A8a.1 复用既有 REA Evidence ID 索引
- **`.mvapp` 归档（`4/4` 常规主示例全覆盖）**：
  - `check_saw_angles.mvapp`：`ev_cc133a13ecdf67de93eff434feda13298b1f1dd110162ca31deafe0d137943c6`
  - `count_defect_clusters.mvapp`：`ev_c23df612240dd1bc88490cbf5eb0c6c2f74c6ca54895500b7e999d47a8b0a594`
  - `detect_only_scratches_with_photometric_stereo.mvapp`：`ev_2bf836c0f3e443e0196e6bd609a2d689ec5814a12ff2b9359e19a6ffe2715718`
  - `detect_scratches_on_metal.mvapp`：`ev_7b4440190f55705fa0141f7856c7c7676818b7204399117ff2526b4735d5f237`
- **DLL 与 `.hdpl` 真值复用**：`halconcpp.dll`（`ev_e6de4b7c...`，`48/49` 候选命中，排除不存在的 `OuterCircle`）、`halcon.dll`（`ev_5e4c1251...`）、`halcondl.dll`（`ev_8007f38b...`）、`MERLICHelper.hdpl`（`audit_internal_procs.json`）。

### A8a.2 实机截图归档与补拍（`PID=27976 / 21116 / 25632`，`CLEANUP REMAINING=0`）
- **保留 `3` 基线既有 `46` 张正文图**（`Merge_Regions` `15`、`Apply_Region_Morphology` `15`、`Get_Paraxial_Rectangle_Properties` `16`）。
- **新增 `8` 张实机补拍（全部通过 `read_file` 目视核验）**：
  - `a8a_ddh_live.png`（`Determine_Data_History` `#58`，`200` 节点，未 `F5`/`F6` 前全 `0.0`/空缓冲，`0.26 ms`）；
  - `a8a_tr_live.png`（`Transform_Regions` `#78 Unite Defect Clusters`，`197` 节点，`并集`，`0.31 ms`）；
  - `a8a_gip_default.png`（`225,143` B，`241` 节点）：`Get_Image_Properties`（`0/37`），**实证 `日期` 显示年积日 `36...`**，`0.23 ms`；
  - `a8a_gpp_default.png`（`217,640` B，`178` 节点）：`Get_Point_Properties`（`0/37`），`0.20 ms`；
  - `a8a_gcp_default.png`（`219,208` B，`188` 节点）：`Get_Circle_Properties`（`0/37`），`0.24 ms`；
  - `a8a_gsp_default.png`（`220,773` B，`208` 节点）：`Get_Segment_Properties`（`0/37`），`0.19 ms`；
  - `a8a_grp_default.png`（`221,602` B，`198` 节点）：`Get_Rectangle_Properties`（`0/37`），`0.23 ms`；
  - `a8a_sc_default.png`（`60,298` B，`183` 节点）：`Sort_Coordinates`（`0/37`），**同屏实证 `排序依照` vs `排序依据`**，`0.40 ms`。
- **限制与未知项**：全部 `11` 个 `.mvtool` 共 `29` 段过程体均为 `<xb>` 加密未解密；未实测 `Determine_Data_History` `F5` 多帧滑窗与 `Reset=1`、以及 `Sort_Coordinates` 不等长数组报错态。


---

## A8b 阶段 REA 证据复用索引与实机补拍台账 `[观测事实]`

> 说明：本批开始前先通过 `binary_session`（`open=false`，`evidence_records=334`）与 `get_evidence_bundle` 核验全部 `7` 条历史 Evidence ID 均在内存中保留，**零重复调用 REA**。复用阶段 8 `p8_3_ovl2_s2.png`、`p8_2_ps_s1.png` 共 `2` 张；在单次只读不保存 Creator 会话（`PID=32160`，隔离工作目录 `scratch/a8b_sandbox_cwd`，`CLEANUP REMAINING=0`）中补齐 `9` 个 `0/37` 工具默认/空输入面板 PNG，补拍前后核验安装根目录、`bin\x64-win64\`、`examples\mvapps\` 与 `a8b_sandbox_cwd\` 均**零新增 `Me_*` 文件**。

### A8b.1 复用既有 REA Evidence ID 索引
- **`.mvapp` 归档（`2/2` 全覆盖）**：
  - `create_image_with_overlays.mvapp`：`ev_dda0bda0ad4ed0b613760c2d00a4be7524f7089361f483fdf8101499275f9dc0`
  - `detect_only_scratches_with_photometric_stereo.mvapp`：`ev_2bf836c0f3e443e0196e6bd609a2d689ec5814a12ff2b9359e19a6ffe2715718`
- **DLL 真值复用**：`halconcpp.dll`（`ev_e6de4b7c...`，预验 `54/56` 候选导出命中，剔除 `PhotometricStereoCalibrated` 与 `ParseFilename`）、`halcon.dll`（`ev_5e4c1251...`）、`halcondl.dll`（`ev_8007f38b...`）、`hdevenginecpp.dll`（`ev_3fc52438...`）、`merlic_creator.exe`（`ev_edecf7c2...`）。

### A8b.2 实机截图归档与补拍（`PID=32160`，`CLEANUP REMAINING=0`）
- **保留 `Delay_Execution` 既有 `10` 张正文图**。
- **拷入阶段 8 `p8_*.png`（`2` 张）**：`p8_3_ovl2_s2.png`（`Add_Overlay_To_Image` `#9`，`6.45 ms`）、`p8_2_ps_s1.png`（`Reconstruct_Surface_With_Photometric_Stereo` `#4`，`20.06 ms`）。
- **新增 `9` 张实机补拍（全部通过 `read_file` 目视核验）**：
  - `a8b_tile_default.png`（`79,744` B，`215` 节点）：`Tile_Images`，实测 **`[99; 该工具需要两个输入图像。]`**，`0.17 ms`；
  - `a8b_gei_default.png`（`82,726` B，`225` 节点）：`Get_Execution_Info`，`计数器=0`、`持续时间=0.0`、`时间=20261228_15...`，`0.40 ms`；
  - `a8b_rrf_default.png`（`72,487` B，`192` 节点）：`Read_Region_From_File`，默认 `Me_region.hobj` 不存在仍显 `[0; 确定]`、`当前文件名称` 空，`0.19 ms`；
  - `a8b_wrf_default.png`（`82,770` B，`216` 节点）：`Write_Region_To_File`，`创建目录=0`、区域未连、`[0; 确定]`，`0.28 ms`；
  - `a8b_rff_default.png`（`88,667` B，`239` 节点）：`Read_From_File`，`连接=0`、`已到文件末尾=1`、`[0; 确定]`，`0.38 ms`；
  - `a8b_wtf_default.png`（`87,968` B，`245` 节点）：`Write_To_File`，`连接=0`、`当前文件名称` 解析至 `.mvapp` 目录、`[0; 确定]`，`0.45 ms`；
  - `a8b_witf_default.png`（`83,359` B，`233` 节点）：`Write_Image_To_File`，实测 **`[1; 没有提供有效图像。]`**，`0.25 ms`；
  - `a8b_rfs_default.png`（`81,833` B，`232` 节点）：`Read_From_Serial_Interface`，无硬件 `连接=0`、`[0; 确定]`，`0.26 ms`；
  - `a8b_wts_default.png`（`82,372` B，`218` 节点）：`Write_To_Serial_Interface`，无硬件 `连接=0`、`数据=65`、`[0; 确定]`，`0.32 ms`。
- **限制与未知项**：全部 `12` 个 `.mvtool` 共 `53` 段过程体均为 `<xb>` 加密未解密；出于只读边界与无串口硬件，未执行磁盘写入（`Write_*`）或真实 COM 口建链实测，未实测 `Add_Overlay_To_Image_MouseClicked` 的 `Text_Position_Y_Out max=100` 钳位行为。


---

## A9 阶段终态核验与会话闭环记录 `[观测事实]`

- **REA 会话终态**：`binary_session` 实测 `open=False`、`evidence_records=334`、`retained_representation_bytes=75,457,472`、`cleanup_pending=False`、`persistence=memory`（`A0–A9` 收官期间未留存未关闭的原生会话；按批准方案 A 未将 `~75 MB` 便携包写入 Git 仓库，全部 Evidence ID 均已在本文完整归档）。
- **只读与进程闭环**：全程严格只读访问 `D:\wt\MVTec\MERLIC-26.10`（未改安装文件、官方 `.mvapp` 或 `MERLIC5.ini`，`A8b` 写入类工具补拍零新增 `Me_*` 文件）；收官复检 `REMAINING_GUI=0`（无残留 `merlic_creator.exe` / `QtWebEngineProcess.exe`）。
- **`Group` 容器证据复用**：`create_image_with_overlays.mvapp`（`ev_dda0bda0ad4ed0b613760c2d00a4be7524f7089361f483fdf8101499275f9dc0`）+ `scratch\p4_5_ovl_g_s1.png` + `help\manual\{zh-cn,en-us}\Content\Creator\Merlic_concepts\groups.html`。
- **5 套审计脚本终态复跑**：`audit_mvtool_matrix.ps1`、`audit_manual_and_qi.ps1`、`audit_halcon_symbols.ps1`、`audit_doc_compliance.ps1`、`audit_links_and_assets.ps1` 全部通过（明细见 [全量工具审核差异汇总报告.md §14](./全量工具审核差异汇总报告.md)）。


---

## R2 补采 REA 取证台账（未入账核心二进制 / Go CLI / `pMV*` & `mpi*` 明细 / 超大 `.mvapp` / `.internal\general\*`） `[观测事实]`

### R2.1 新补采 `6` 个未入账核心二进制（`rea-agents` v6.10.1）

| 目标文件 | 大小 / SHA-256 | REA 操作与 Evidence ID（parent / summary） | 核心实证结论 |
| :--- | :--- | :--- | :--- |
| `bin\x64-win64\halconc.dll` | `1,262,968` B<br>`4b380067516ada8aab03ce0b7bae8b023a24010cefd54634991b6d944b0fada9` | 导出 `ev_d0720495e73a82d8d8cddd9430a62738c7c460bc8f89f57322141a2697289002`（summary `ev_e2722e8e9f7a23a39bcb6f2067d55a4681aa37d456e6ed65e5c5530652e995ca`）<br>熵 `ev_05fad39188aad49378fbb032c1fdeb08f699f789b14b075c759855d16c73d078`（summary `ev_224633447eb51d168f7383d7419c2f62e81e59e0ae03e3bdb59404b5649c2041`） | **未加壳**（熵 `6.2974`）；完整 **`3,948`** 项 C API 导出（`0` issue），构成 HALCON C 接口封装层 |
| `bin\x64-win64\hioAdvantech.dll` | `403,320` B<br>`119bd3ca7b349f590efe1ce48ba3df9052ff6d82bdebac2d74e5a7dc8b49f9df` | 导出 `ev_6bde6bab34243c07c522755d5dfa84778242dcc9637e423f48b0549f06e33ceb`<br>熵 `ev_db45ef36fb107acefeade7e56f8e64244317c9cc4394ac437c6c15608ff1f27b`（summary `ev_8f504eafe4c9f43a799d873e522954aafe3f69da1635b8e5d1870a3764e1df5f`） | **未加壳**（熵 `6.3344`）；导出 **`1`** 项 **`HIOIInit`**（ord `1`，`0x18000a5c0`），与 `hioIOGenTL`/`hioNIDAQmx` 同构 |
| `bin\x64-win64\hioContec.dll` | `400,248` B<br>`6db0895c468351bcfd31753b028e35458058f5f542e58f45ec71f78734833a20` | 导出 `ev_a427184de5e4b19eae53c2bb9c15888c3357869342b7c05200b68f1e7eedfd4f`<br>熵 `ev_2e4d8c7914b29ea734d1d676cb9b46307cf3292130c6c32096e8b635f0a8be16`（summary `ev_9ad5ff1f5603cb1d1b29ad2268ccfce98de0a9ffc835237220972d2f1e12336e`） | **未加壳**（熵 `6.2802`）；导出 **`1`** 项 **`HIOIInit`**（ord `1`，`0x180009980`） |
| `bin\x64-win64\hAcqUSB3VisionElevate.exe` | `391,032` B<br>`a7f9a9471eb052228ef298160a18b6518e67b257652f3c2345517c76ba884081` | 熵 `ev_97f74541d4eb3f62c04917d24edf89139cc8a357728f21f7657de2c15fec54aa`（summary `ev_5b69221056a338cd464f21e3803edd4c197a1a8e71413ce6467783dc620d02d5`）<br>导入 `ev_c959c20b7e67ea5ab730c353a705e1c198789d94c4a9f4bae9fb35f624f05fca` | **未加壳**（熵 `6.236`）；PE32+ amd64，4 DLL / `91` 导入（含 **`libwdi.dll` 5 函数：`wdi_install_driver`/`wdi_prepare_driver` 等** 与 `SHELL32::ShellExecuteExA`），专司 USB3Vision WinUSB/libusb 提权装驱动 |
| `drivers\windows\GevStreamingFilter.exe` | `2,501,272` B<br>`c83ecbede0e3b16323a82f42414c8c40e0deb223bd89db4b52bde31670215f47` | 熵 `ev_fbd64b91487b2efadf463f2b1baee9c91ed08f719cd4eba8ccb512b7139bd1fb`（summary `ev_bcf12c5efcab03686c305f2a070ebf323f3f3cf48601941c8b5da7d792dadeea`）<br>导入 `ev_596e4c45f39fb1e5fc1729107527ce42e98e78b6b1c614928cb848590f9293d9` | **PE32 `i386` 32 位自解压安装器**（熵 **`7.9965`**，自偏移 `40,960` 起 `2,460,312` B 高熵压缩载荷）；7 DLL / `165` 导入（`ADVAPI32`、`SHELL32`、`ole32`、`COMCTL32`、`USER32`、`GDI32`、`KERNEL32`） |
| `som.d\somctl.exe` | `14,235,200` B<br>`f51be5ba40e25ec78d988c47b3ec4262c7b16ec387a5acbbc2d0adc3a7875f8e` | 熵 `ev_e05d307607e6bc4cba9a16e3622b2d0a7c3d7078abd220f1e4eed9bdcd232c7a`（summary `ev_2c1950e9badd3c816ae5221f75351379dcfe194ea6f43f3b89c4ac754c60d624`）<br>导入 `ev_c1d4f34e82207e798c9f85f28e0a8cd708d57dc53ac27b325867a0b4ed741119`<br>导出 `ev_91d3f562dad5b1f9f78b531d6b212a7523f65b273ecdca5c5044ae58bf6b67c2`（summary `ev_7256ec022593564d985eb91fe3d5946398c73cd00f5043ae188918b6d67d140e`）<br>**`inspect_go_binary`** `ev_37284399bd9fb0920b312c9b43baeb4697cbdfba574d1635946c8cbeb5ee3f01`（summary `ev_d5b56da312524a725f3fd1d40b0e8c326eb1587e5080d976e64c0ca6b1884207`） | **Go `1.27.3` `amd64` 二进制**（熵 `6.3473`，仅 `kernel32.dll` `48` 导入、`0` 导出）；模块路径 **`stash.mvtec.com/som/som/cmd/somctl`**，主版本 **`v1.8.2-0.20261104104911-4424f08fb78e+dirty`**（`23` 依赖 / `12` 编译设置，仅记录构建与边界身份，不涉许可内部） |

### R2.2 Wibu / CodeMeter 存根与运行库身份（仅哈希登记，严禁脱壳或 DRM 分析）

- **`5` 份完全同字节 `.wibu.exe` 启动存根**（各 `427,064` B，SHA-256 `5767dcf1d7442458746bb800e57a9f18f149f9f4a98ffef2fc00dab4eafb3a73`）：`merlic_collect_support_information.wibu.exe`、`merlic_communication_plugin_host.wibu.exe`、`merlic_creator.wibu.exe`、`merlic_rte_setup.wibu.exe`、`merlic_rte.wibu.exe`。
- **`codemeter\CodeMeterRuntime64.exe`**：`134,052,856` B，SHA-256 `6513a826a853a27a9bd99372949b5b10ac860472fc6af48e9fdd42247a7710ad`（第三方 CodeMeter 安装包）。

### R2.3 补齐既有 `11` `pMV*.dll` + `4` `mpi*.dll` + `hio*` 完整 Evidence ID 明细表（从内存会话直接提取，零重复调用）

| 文件名 | `inspect_byte_entropy` Evidence ID | `inspect_native_exports` Evidence ID |
| :--- | :--- | :--- |
| `hioHilscher-cifX.dll` | `ev_d306e517e0258ffa5361f4e76c3b900775380d4b0a0a0fc27014d323bf8d0ac5` | `ev_99cfc0ab42ac6efee441a30dd682e26eee167b1167473c1372bbbb9e28624e49` |
| `hioInterface.dll` | — | `ev_38a658d8945834188019794e8c0a9462ef47ba369e960b99431be56838f34e74` |
| `hioIOGenTL.dll` | — | `ev_233888610b1841aeea5eda7cbff2e3f76292d583bde527f8304f4ef4dbc2237a` |
| `hioNIDAQmx.dll` | — | `ev_c7d3ac7e14fbe894f23eee9f58cd3e42723f6efb67350d5c6975992877fbd45f` |
| `mpiDigitalIO.dll` | `ev_cbb447e8bcfa1fec8e714ede00d1d6ff444b39dd01e0ca2ca5dc2fbf59f77d02` | `ev_810c5f47f8a1b12c0d56147307d9be97e7bcebd4e49dc31a5d7fd327ba256aea` |
| `mpiGenTLIO.dll` | `ev_d31f042e24887e286344986c93e2d9e9aea6eb00458d9166ea434b59d284531d` | `ev_40cee62d35bf7313b09b9402fd281a14ff38de8fdde625165245a9b496aede23` |
| `mpiHilscher.dll` | `ev_86d25be98ba249a94f90cd83743c4f34061925b965bc0c200c8dccd7398ccb26` | `ev_d3d7c69b2592740b3281d8f4825cda1c446583e30fbc674a89c10b9756fa82c0` |
| `mpiVirtualHilscherDevice.dll` | `ev_8d6d9ce3e0cffadb31514ecd3e5b43aa1f2ee04f13bef7960d23ae656919eaa5` | `ev_ca721afa265c50fca0d6510b6c7ade8e07b4fae16b7541a753452804491d86e2` |
| `pMVaction-sender.dll` | `ev_3741fed86bd0dcb617fabefe8b2fef408a45d7f3ccbfdcff1c90335b52cc951b` | `ev_b50c32ccad8aa86ac8648f9881ff76d234976169b1c7f7c807fa5d31ae813f1f` |
| `pMVevent-logger.dll` | `ev_fc0108184106bdc327b8eb1f1817a88afbeb891c0a2e713170ffb9765188cc14` | `ev_740197496a62c843dcbbf94a49da5b40d1ab3542d9e9be0a8b3faefc1d249472` |
| `pMVMELSEC_Communication.dll` | `ev_99b5e4c07fffef2e6114b123fe66d8d7bc868b0424d3c6a15c1b8911c17fd1b9` | `ev_89709934afa0a9063800aac5c8e7d12ca2c24f56f8f5487e56d7f96563871c98` |
| `pMVMODICON.dll` | `ev_2f2c8614132ff412b4542644e23de89f26bad2d0e07b4afbd8bf8fc405695579` | `ev_394fe5f2d4deba7ac4b785f40866824476723bc04a6d5853c5c4f7c6e6245e59` |
| `pMVMQTT.dll` | `ev_8ee41a071c5601b885e5ec02a86d2d91e7f88df32dac10dfd2d6fcf1c3af365f` | `ev_7bf6ea2ea64a66ba644c6add4805382c4e26ab1a6f00051854f080b90327c477` |
| `pMVOPC_UA.dll` | `ev_50a7b694f557b4696526c9818e3b29b72f52f649dc34551ab96b6e921bca49fa` | `ev_11a09299dd2cde43ad238e7600858a0c851b55aea6feb1af5954c7632d994a1c` |
| `pMVREST.dll` | `ev_7dd0ae1a5b8062b294cc1c19305e9870b12817c4da0e8a6685b81872c5d60ca0` | `ev_9ffe702b0ab942018313e89573140d756b8c09516210b7136c428dd054f85911` |
| `pMVsave-images.dll` | `ev_fc97140db1b48727edcf638219a394600911c68fcdaef6aec56b58105587c6c1` | `ev_49aab81c7f18afdf3de5a9d17774fb4eabdffe536b945da1d227055616bf470c` |
| `pMVsave-results.dll` | `ev_71f1e93816ff68dea7efee195f3b8c2f14162d1f3ff225b0eb4c4a3d20153dc4` | `ev_73fdfa25294dfaab20e8a7d14caaf30e9264ee7218cbef9a16ad6a5693b4792d` |
| `pMVSiemens_IE_Databus.dll` | `ev_6ae1ce35b70959929083f781e6c6dddd02017077ec456ce8f4c6942034eee34f` | `ev_79ddfc6ac138c89696d4d6a45a9bcf2933456fe33c1f976094c785ab15ac7af1` |
| `pMVSIMATIC_S7.dll` | `ev_c4ea314ed2822be4c86504418b536ff81f9a5e1915b6de4223a43ad7f3c82236` | `ev_c91754ab437a18f45cba50e174e26335518da39be0fe38ad5801cf5682df820c` |

### R2.4 补录 `4` 项 `tools\.internal\general\*` 明文共享库身份

| 路径 | 大小 | SHA-256 |
| :--- | :---: | :--- |
| `tools\.internal\general\hand_eye.hdpl` | `156,681` B | `d477b32696595a87a0ddcb6b273a9f59f947c76996643d0b822c88052b4bcd03` |
| `tools\.internal\general\parse_filename.hdvp` | `6,507` B | `26bcdfed46d009fd1169629327b26adf5bcf64ebfebcb3780d8f21726514a202` |
| `tools\.internal\general\scale_image_range.hdvp` | `6,807` B | `e192665bfe6d2f0af07bbc760a3e77d3765b1ad84d663bdaccbf526e31183ebe` |
| `tools\.internal\general\tuple_shuffle.hdvp` | `1,836` B | `f59810151ee98bb93de4733361db2c8dc803d55297a189dc38473fecb0491412` |

### R2.5 `2` 份 `>100 MB` 示例 `.mvapp` 流式 ZIP 条目核查

- **`examples\mvapps\classify_and_inspect_wood.mvapp`**（`101,221,193` B，SHA-256 `d93e4d7262c1c151061c763bf4fdb88b6e469617d56d49c7d1ad699a785c1bbd`）：`40` 条目；`Detect_Anomalies_1/serialized_item_0`（`96,875,466` B）+ `serialized_item_1`（`38` B）+ `33` 份 `Training_Image_6..38.hobj`（各 `840,935` B）；`7` 节点：`#65 Acquire_Image_From_File`、`#66 Detect_Anomalies(Find Defects)`、`#67 Classify_Image(Classify Wood)`、`#68 Transform_Regions(Seperate Defects)`、`#69 Transform_Regions(Create borders)`、`#70 Apply_Region_Morphology(Transform borders)`、`#71 Evaluate_Regions(Evaluate anomaly regions)`。
- **`examples\mvapps\detect_anomalies_of_bottles.mvapp`**（`109,460,602` B，SHA-256 `e6349974f1345995623d2216a88375017185103da1938ba390c98445b384dfbc`）：`34` 条目；`Detect_Anomalies_3/serialized_item_0`（`96,875,466` B）+ `serialized_item_1`（`38` B）+ `25` 份 `Training_Image_6..30.hobj`（~`3.0 MB`/份）+ `Determine_Alignment_With_Matching_1/Training_Image_5.hobj`（`3,006,128` B）；`4` 节点：`#82 Acquire_Image_From_File`、`#83 Determine_Alignment_With_Matching`、`#84 Align_Image`、`#85 Detect_Anomalies(Detect anomalies of bottles)`。

### R2.6 阶段 `R2` 全量插件/I/O/ZMQ/GenICam 导入矩阵与 `pMVREST`/`hAcqUSB3VisionElevate` 静态补采

> 零重复调用既有证据；本批新增 `23` 份 `inspect_pe_imports`（全部 `delay_imports=0`）、`1` 份 `GenApi` 导出摘要、`2` 份 `inspect_pe_resources`、`1` 份 `inspect_rust_binary`（完整记录见 [Communicator_SDK、通信插件源码示例与REST多语言客户端架构深度解析.md](../通用/Communicator_SDK、通信插件源码示例与REST多语言客户端架构深度解析.md)）。

| 目标文件 | SHA-256 | `inspect_pe_imports` Evidence ID（DLL / 函数） | 关键实证备注 |
| :--- | :--- | :--- | :--- |
| `pMVaction-sender.dll` | `afb69a317cff5ee438070b32c7d07181abe0dbf10c5dff06157c7d2ac7cace20` | `ev_46133cabb8c32fea03858fbbf5a4fe78417d9e6063832234144833670b82890e` (`15 / 282`) | `communicator.dll(133)`, `WS2_32(13)`, `MSWSOCK(2)`, 动态 CRT |
| `pMVevent-logger.dll` | `f076c0cb102e1e8909cc6973889015a40005af77be4065beb1f9a3215af88316` | `ev_e0f97e624461982181e0b3b0c248a6d4bec11fd1e4e9f62bd840f2a04619c9fe` (`11 / 265`) | `communicator.dll(105)`, 动态 CRT |
| `pMVsave-images.dll` | `f472103d41772f957f27e0eb1a5c2e1936bcbb79e9da6fe067f69dfb47b5abf6` | `ev_b402b90714f6a50ec608bc78fd0dee63b6fa72119937b0c472c2a2324db3c3f3` (`11 / 363`) | `communicator.dll(136)`, 动态 CRT |
| `pMVsave-results.dll` | `fceee81cd50455eded2ec2c7cbff4edfa405ce262fcc432292979d90d2c8cec1` | `ev_7444c1df7a282420f7cc4f02153ca30bce3ad1aad4dcba1ba70ab1830f308b68` (`11 / 248`) | 无 `communicator.dll` / 无网络 |
| `pMVMELSEC_Communication.dll` | `68bebc9e612832bc9f354f44db27c05773d2dade50f65a1b9f408ac414f7d99f` | `ev_92568cb7ab5db8dd47205f08aad96c298a9fd5c64cd3d26f10304f9352bcbc1b` (`15 / 312`) | `WS2_32(24)` 自研 Socket MC 协议 |
| `pMVMODICON.dll` | `018467f472395d20778e9f653307a11f196ba023f43b70e6df38824b85f237ae` | `ev_fbaac4898ec45568d197ea3bf71cd8c9b70ae10ebf4a19c8da1eb5702baac4d4` (`15 / 269`) | `modbus.dll(6)`, `WS2_32(5)` |
| `pMVMQTT.dll` | `6bf116b7df6b85653fa6efd4dd8c4a6ad3bd344e41cdfac1091c93e8b38b928b` | `ev_56ea931f6880aa7911d2dabba0a9d9393dfc5872c3cf92e998c4d884e6023f95` (`12 / 209`) | `mosquitto.dll(20)` |
| `pMVOPC_UA.dll` | `d2b3ffcd5feb1b594cd1641ef6670bdb14f7021e6f1d5c1acf243c061cbd424e` | `ev_60a41b304205df1752d3b126b078159899a8b228bc5bb202ceda4fb3fdd6c006` (`27 / 1248`) | `uastack.dll(644)`, `libcrypto-3-x64.dll(194)` |
| `pMVREST.dll` | `5ba86bcf40c5aae80c32e92feb989f4367649d97b51a16a02aa7b87d1482f601` | `ev_576327f50bb6a7daf3b154dfc10cabae3f6e0df90550a82c84422d2d08860e98` (`14 / 123`) | `ws2_32(18)`, `ntdll(5)`, `bcrypt(1)` |
| `pMVSiemens_IE_Databus.dll` | `0d1b6b442ff73ec02dfda87611e3f0ac5e34907a8f337780d94643b688c41c72` | `ev_37f1fa47bf5591bf2334d02440dc46c10bc6cb8baa35217738c648333453aaf0` (`15 / 296`) | `mosquitto.dll(20)`, `WS2_32(5)` |
| `pMVSIMATIC_S7.dll` | `4bca4f677f19b5932f2676d17335f701b1808bc2ee9b32188da6833f9ba7df00` | `ev_892556556c40a83e45e3eecd6abc8aa9be36508a37745d317a2e186f46f10e54` (`14 / 292`) | `snap7.dll(9)`, `WS2_32(5)` |
| `mpiDigitalIO.dll` | `ea4c74f225f451fb834d68d85a06e1f3d59e8a916e70b116c4a185b38b378cb6` | `ev_1a00c001619e4365c3156d94eed4e4e4e27633f0d19d36ac9cbdd53652e0cd18` (`9 / 195`) | `halconcpp.dll(33)` |
| `mpiGenTLIO.dll` | `cfa96d40310c18c2c8a9d7283def2ca3a6a9176514d60d377f7ef35814644ff3` | `ev_5c699927c13862f32183f49d729163f0af4dea1502af0161b1bd92565c83a4b` (`9 / 201`) | `halconcpp.dll(31)` |
| `mpiHilscher.dll` | `d9c362764d6864efd84dd9a5a77347e798a1a0c3e9703d5c956c7cab8ed31780` | `ev_152472d3340f479d2f18735d2fd166d18836b01e61446639005b86382bcafa26` (`7 / 150`) | `halconcpp.dll(37)` |
| `mpiVirtualHilscherDevice.dll` | `b90e317fc080eb20d8ead5e31964975b0fabbef3dc7702aa087c16a9668bdeb1` | `ev_c1b48f1581ff037431d3fccad3d582ae09ae4c259ef8a316970d357257169ccf` (`7 / 121`) | 无 `halconcpp.dll`（纯仿真） |
| `hioAdvantech.dll` | `119bd3ca7b349f590efe1ce48ba3df9052ff6d82bdebac2d74e5a7dc8b49f9df` | `ev_6ef60ed1a7a6b099a24642db5cf6828ba4ba449c35e1d2e3153238c3ed2e228d` (`1 / 80`) | 仅 `KERNEL32(80)` |
| `hioContec.dll` | `6db0895c468351bcfd31753b028e35458058f5f542e58f45ec71f78734833a20` | `ev_a0f96058828b61261b6248da904ab881878d48939697275f53f71801f6ab8ed1` (`1 / 76`) | 仅 `KERNEL32(76)` |
| `hioHilscher-cifX.dll` | `953afaec0de6375393fd05bec76f098f41943a79db784c2d2807777cc6ad45d9` | `ev_86ae749db1750b3d6a3c6e4f1a84c5056716a89366c94c87cecb5b95ab4ead31` (`2 / 110`) | `cifX32DLL.dll(30)`, `KERNEL32(80)` |
| `hioInterface.dll` | `c91daf098a1dda043a437569e0890a8288d09dba07ed8b4a72945e7beeaac31d` | `ev_576438edd4f60a089d69d830de6a703619a84e1fac6c803b11ed31fb99713465` (`1 / 76`) | 仅 `KERNEL32(76)` |
| `hioIOGenTL.dll` | `fea9ccc386eb48edd26054a2e616600c38725f799d91c5b006d83515fdb7249f` | `ev_bee775957d29d56d5142f66d36c6c005b8c04bf1ba582a19d6dbdbee1cdb0558` (`3 / 122`) | `halcon.dll(17)`, `halconcpp.dll(25)`, `KERNEL32(80)` |
| `hioNIDAQmx.dll` | `447ee3c36da0d9769a78a75736f3e1d511f70e2a6af848f75e45cfa424bbfec6` | `ev_bcece5d1fc8c950256aaf5a3e0c33ab243001f2976838a4786f9ac8327fc893a` (`2 / 115`) | `nicaiu.dll(35)`, `KERNEL32(80)` |
| `libzmq-mt-4_3_5.dll` | `931ec8524fe94c0410136984599a1c026a521842e01fad4009ebdeb2e76186d9` | `ev_9439c876937a5f5cb90486ee48843bd1b2380884bbbbe1a4699c2064e555379b` (`14 / 168`) | `WS2_32(29)`, `IPHLPAPI(2)`, `ADVAPI32(2)` |
| `GenApi_MD_VC142_v3_5.dll` | `9c564cce07a4fb7139030f007e773338c994224b0b7b847dd4c620a64394eb31` | `ev_14232e84473a329ca9da56d1557f643e3e48f9c6e9b79240019589305b50d4d8` (`17 / 376`) | `GCBase(98)`, `NodeMapData(62)`, `MathParser(12)`, `Log(6)`, `XmlParser(4)` |

- **额外静态结构补采（`4` 项）**：
  - `GenApi_MD_VC142_v3_5.dll` `inspect_native_exports`：`ev_fce69063721adc9b6ff547df0797e9d4043417875e69e8f7ff20c57e359e4e36`（summary `ev_4933aa6efbaacf03ce87dd917acce7f16d5718b08320afdb850e3b1e2c314205`，**`573`** 导出、`0` issue）。
  - `hAcqUSB3VisionElevate.exe` `inspect_pe_resources`：`ev_433045b582449c117cc0679a1a5aa0a7f0ac476420ba733e9ec03e83a6b45ab1`（唯一 `RT_MANIFEST` `381` B，offset `360,032`，SHA-256 `4bb79dcea0a901f7d9eac5aa05728ae92acb42e0cb22e5dd14134f4421a3d8df`，实证 `level='asInvoker'`）。
  - `pMVREST.dll` `inspect_pe_resources`：`ev_08986a34a7bfac306c197fd1da82fa64a35ef5f9771c74656176ff232f5eb05f`（唯一 `RT_VERSION` `596` B，offset `6,098,016`，证实 `425,984` B 高熵段不在 `.rsrc`）。
  - `pMVREST.dll` `inspect_rust_binary`：`ev_2ef4b5ce08dd289ef08f54c263b27edf00315143659ecb328e13c2c870e964b8`（summary `ev_e08dcc9100e01948ed53b59739ffe2a8e9f3104c35ce95960beda111c4725854`，无 `.dep-v0`，推断 `/rustc/25ef9e3d85d934b27d9dada2f9dd52b1dc63bb04/` offset `1,990,048`）。
- **限制与未知项**：本机无 Ghidra/IDA/Kuna 反编译引擎；`pMVREST.dll` `425,984` B 高熵段内容与 `8` 个标准插件对 `communicator` 符号的实际绑定路径未动态观测；全程未启动插件宿主或监听端口。

### R3.1 阶段 `R3` 补充静态取证（TLS 插件导入表与 `merlic_frontend.exe` 资源表）

| 目标文件 | SHA-256 | REA 操作与 Evidence ID | 核心实证结论 |
| :--- | :--- | :--- | :--- |
| `bin\x64-win64\plugins\tls\qopensslbackendMVTec.dll` | `18426c0545c5bc09558d6d2c6aac5b23a36c78b8ad6c48a353b17f18421c0aca` | `inspect_pe_imports` `ev_20cf6d02ff158787e4fbfd1f1bc8945bb57d670f1f45777381e660f3654eed1d` (`10 / 448`, `0` delay, `imphash=871b15c693f1e1dc346f9d634938b9a7`) | 导入 `CRYPT32.dll(8)`、`Qt6NetworkMVTec.dll(194)`、`Qt6CoreMVTec.dll(199)` 与 CRT；**未静态导入 `libssl`/`libcrypto`**（运行期动态解析 `[机制级推断]`） |
| `bin\x64-win64\merlic_frontend.exe` | `d5daff7f845d7ebde5b089a68a89e389151335c0e46fdd5c16177d5b67f421ba` | `inspect_pe_resources` `ev_59ee01d3d578254b945934eeb0c71ea854ba017ab89113ef6b10ae86d215e2dd`（`complete`，`43` 项资源 / `3` `icon_groups`） | `38` `RT_ICON` (`id:3`) + `3` `RT_GROUP_ICON` (`id:14`) + `1` `RT_VERSION` (`684` B, offset `55,228,672`) + `1` `RT_MANIFEST` (`1,222` B, offset `55,229,360`)；**无自定义 QML 资源项** |

- **本阶段新增截图归档（`scratch/ → 通用/images/`）**：`p7_1_dee_designer.png`（`91,029` B）、`p7_2_led_designer.png`（`97,516` B）、`p7_1_dee_tab2.png`（`82,968` B）、`p4_5_ovl_g_s1.png`（`333,667` B）。

### R4.1 阶段 `R4` 隔离运行时边界实测与产物 REA 熵核验台账 `[观测事实]`

> **隔离与清理核验**：全部实测在 `scratch\r4_sandbox\` 副本 `.mvapp` 与 `-WorkingDirectory scratch\r4_sandbox` 下完成；运行前后对比 `D:\wt\MVTec\MERLIC-26.10`（根目录 / `bin\x64-win64\` / `examples\mvapps\` 共 `167` 文件）**`INSTALL_DIFF=0 (100% CLEAN)`**；退出后 **`CLEANUP REMAINING=0`**。本批新增 `3` 份 REA `inspect_byte_entropy` 记录（会话记录总数 `388 → 391`）。

| 探针 / 目标产物 | 大小 / SHA-256 | REA `inspect_byte_entropy` Evidence ID / 关键实证 | 闭环结论 |
| :--- | :--- | :--- | :--- |
| **T1** `Add_Overlay_To_Image_MouseClicked`（`t1_overlay.mvapp`） | 截图 `r4_overlay_click.png`（`308,351` B） | Windows UIA + `RealClick` `(1016, 615)`（`HalconWdg` `685,293,601×403` 约 `55%W, 80%H`） | `R4_CLICK_TEST` 由左上角 `(50,50)` 移至右下角约 `80%` 高度处（远大于 `100`，`7.24 ms`，`[0; 确定]`），**证伪 `Text_Position_Y_Out max=100` 运行期钳位** |
| **T2** `Invert_Gray_Values`（`t2_invert_v4.mvapp`） | `r4_invert_real_props.png`（`100,523` B）<br>`r4_invert_uint2_props.png`（`123,931` B） | `Get_Image_Properties` 串联实测（`uint2` 原始视差 `640×480` + `real` 调平高度图 `46x×35x`） | 输出保留 `ui...`（`uint2`，`0.24 ms`）与 `re...`（`real`，`0.26 ms`），均 `[0; 确定]`；**证实 `<docu>` `Inverted_Image=byte` 滞后** |
| **T3** `Determine_Data_History`（`t3_ddh.mvapp`） | `r4_ddh_f6_step3.png`（`85,045` B）<br>`r4_ddh_reset_after.png`（`84,885` B） | `Lower=88.6, Upper=88.8` 连续 `F6` + `ParameterQuickIncrease.Reset` | `F6 #1/#3` 累积 `长度=3/9`；`Reset` 瞬时清空至 `0` 并自动复位为 `0`，随后 `F6 #4` 写入 `3` 样本；**重大发现：`Percent_Good/Bad` 实测输出浮点小数**（`66.6...`/`33.3...`/`55.5...`/`44.4...`），而非 `<docu>` 的 `integer` |
| **T4** `sub_ne2\r4_ne2.hobj`（非空 `#80` 写入） | `2,293` B<br>`83a66fb5706412cdb0684fedd110eec9a7d2e88cb44ee77dc75782bfa15029f7` | `ev_cd4a55993f80cc6a10714df3f163c1e3449a032b1d87657d3b3b100a731a214f`（熵 **`5.5202`**，`runs=[]`） | 头 `48-4F-42-4A-00-03-...-03-...`、尾 `48-4F-42-4A`；`#94` 回读 `已选取=3`、`所有=1`、`[26496.0...`（`0.77 ms`，`r4_wrf_hobj_loopback.png`） |
| **T4** `sub_ne2\r4_ne2.reg`（非空 `#80` 写入） | `2,232` B<br>`da2181b3a4f35714a8f661bbc4251110197b8991545c8628fbb39cd2d9e26f3b` | `ev_41117e4395637a2161d2ac7bf8884694b45d6e68a9c59fb982014b54ea35e59c`（熵 **`5.4038`**，`runs=[]`） | 头 `FF-FF-FF-FF-00-00-01-2F...`（较 `.hobj` 少 `61` B，尾 20 B 一致）；`#95` 回读 `已选取=3`、`所有=1`、`[26496.0...`（`0.87 ms`，`r4_rrf_reg_loopback.png`） |
| **T4** `sub\r4_test.hobj`（空区域对照） | `19` B<br>`9f6834821bbbcba4f6e9bce88c0b065309e89ba114b57822db5e60fb910a7e5f` | `ev_e9e07460168fd5b2940337af095db005400ff521b42e869f567bc959e448588e`（熵 **`2.0785`**，`runs=[]`） | 空容器 `48-4F-42-4A-00-03-00..00-48-4F-42-4A`；对照空 `r4_test.reg` 为 `0` B（均 `[0; 确定]`） |

- **限制与未知项**：REA 原生 `observe_native_ui` 仅支持 macOS，Windows 实机操作由 UIA + `RealClick`/`RealDblClick` + `PrintWindow` 完成；窄参数框显示存在前缀/小数截断（如 `ui...`/`re...`/`66.6...`/`26496.0...`），未通过 Frida/内存读取抓获未截断内部值；`int1`/`int2`/`int4`/`int8`、`Create_Directories=0` 报错码与 `Buffer_Size` 满载滑窗淘汰尚未实测。

---

## REA `7.2.0` 运行态协议与 IPC 实测补采台账（`+31` 条，总计 `422` 条 / `unknowns=0`） `[观测事实]`

> 说明：基于 `rea-agents` **`7.2.0`**（导出包 `merlic_26_10_rea_bundle_v72.json`，`24,291,258` B，累计 **`422`** 条记录 / `0` unknowns）；新增 **`31`** 条记录（`7` `inspect_file_strings` + `7` `inspect_analysis_view` + `8` `inspect_sqlite_database` + `4` `sample_windows_process` + `5` `observe_native_ui`）。完整解读见 [运行态协议实测_REST_ZMQ_UDS_双SQLite与OTLP观测全解析.md](../通用/运行态协议实测_REST_ZMQ_UDS_双SQLite与OTLP观测全解析.md)。

### 1. `inspect_file_strings` 与摘要视图（`14` 条）

| 目标文件 | SHA-256 | `inspect_file_strings` Parent EV | `inspect_analysis_view` Summary EV |
| :--- | :--- | :--- | :--- |
| `communicator.dll` | `54410a7a8b027c41a546dca52f71b61c5d791d6d163190a263803faecb47a804` | `ev_bd8d75efb7badd9a0cc11d800c6ee6bdc3459cd2ac679202995ba752c54160c5` | `ev_efd650c952dbeeab185938264f262d659eefc468218996501db11e4759abb948` |
| `merlic_communication_plugin_host.exe` | `b175e3a19f8ce030a4e03ade046d62f3fed425f7bc401bbb9b54e17069911e98` | `ev_09ae176a96ffd676022de1b7da043c3d28186f32d99c28cefa16a9ae38c6744c` | `ev_db15a14f5bdfe9d4e60d420f188b10dcfb9955057c3d36760b7501d2396f06f6` |
| `merlic_directory_agent.exe` | `9c576346b0dd5c988400e065452c154a53b8bd555c1795cea13961dac7d87c27` | `ev_146bad25a8b028c3675dc5454b12af6bf4b4056489d8350c96d87fb15a82f5a2` | `ev_474121c92627674c59d781238ba9bfbea42b140f8755bb5d899173e910924ee5` |
| `merlic_frontend.exe` | `d5daff7f845d7ebde5b089a68a89e389151335c0e46fdd5c16177d5b67f421ba` | `ev_e6ca91b650eeb8f6236e4ebf1c6d4731833f704481f49244a352cf4f2de2fdf6` | `ev_7a161caab7688a2a5d5c16a90387c904ef39005f92dd1e65a780a182fbec4023` |
| `merlic_rte.exe` | `0d756c2bcc6d44ab9a69142516aac6db87338b9cd3a28c3cb5c042df32c2fdd4` | `ev_3c2e79b4a7684c4325e6cf40000bc9d7c216a40f4fd658c7ba40ad3ca4ae29a0` | `ev_b97b8d5a08718f07926f7f7998b148473c0c3c4a6b12c2c85bb2de93fbf8a895` |
| `merlic_sqlite.dll` | `78cb2f7cc9a98649514a5b33cc4c22bac8d79e24ad3c2f687d0e72eb0a857f7d` | `ev_041e88699ff260b7d3b95065a9f865cf3d6c94d7b27102f07135be802c05369c` | `ev_d1f43e1d04606ecb7c08c379e75662bb550ea6b54268f4a61ebdcdf35cef56bf` |
| `pMVREST.dll` | `5ba86bcf40c5aae80c32e92feb989f4367649d97b51a16a02aa7b87d1482f601` | `ev_21929f88314e3bbd362dc87cdae2cdd15e55c222d4b50721a2104a377fe86960` | `ev_4b4c4bfbdefef3c1cce1a1054774f0128b2218f7067fa84457c821883ffef372` |

### 2. `inspect_sqlite_database`（`8` 条，SQLite `3.54.1`）

| 数据库 / 范围 | SHA-256 | Evidence ID | 备注 |
| :--- | :--- | :--- | :--- |
| `ext_images.db`（全库 `8,192` B） | `e7e7466e7bd5033bf2c076a5372462a5ca1cb0cf78a1d92b1c9da1adf97eb0b7` | `ev_25cb4c7740bda69c34a1e657ef6494b67bc4cca53ee013b8ec88622c845cc8b6` | 单表 `image_pool` |
| `template_extracted.mudb`（全库 `11,264` B） | `dfc3265db9e2bea0ed8f16b1e1af62d03ef8861eaf08b9329169fd0959b1ceb5` | `ev_615a4fd31d7c78492bdcd6cbcb9335af5ae9be5d16160bc9e940e5c6510c0968` | `6` 业务表 + `sqlite_sequence` |
| `template_extracted.mudb`（`information`） | `dfc3265db9e2bea0ed8f16b1e1af62d03ef8861eaf08b9329169fd0959b1ceb5` | `ev_a345b3d3a59ca023f52051092696183f27b6570671444922cb335dfad3f8af11` | `("VERSION","2.1")` |
| `template_extracted.mudb`（`users` 非敏感列） | `dfc3265db9e2bea0ed8f16b1e1af62d03ef8861eaf08b9329169fd0959b1ceb5` | `ev_dcc4f3ca5c83d9084432c78aee69dfa2f33fed94c771458829a83e375f12679a` | 排除 `password` 列 |
| `template_extracted.mudb`（`usergroups`） | `dfc3265db9e2bea0ed8f16b1e1af62d03ef8861eaf08b9329169fd0959b1ceb5` | `ev_303ca856947627b3b49bccbd6866428c285acb1964dcaa711a39845f87463f9d` | `(1,"administrator",0,0,NULL,0)` |
| `template_extracted.mudb`（`user_usergroup`） | `dfc3265db9e2bea0ed8f16b1e1af62d03ef8861eaf08b9329169fd0959b1ceb5` | `ev_36c31d09d537fce63ca091be0c6cf05b0480b6a659fa06fffdc0111267308a73` | `(1,1)` |
| `template_extracted.mudb`（`usergroup_viewaccess`） | `dfc3265db9e2bea0ed8f16b1e1af62d03ef8861eaf08b9329169fd0959b1ceb5` | `ev_290077a2c21bbac37b4a1a3f55408ab314e1ba501cd4635f4c43663724d11961` | `(1,0,2)` |
| `template_extracted.mudb`（`user_preferences`） | `dfc3265db9e2bea0ed8f16b1e1af62d03ef8861eaf08b9329169fd0959b1ceb5` | `ev_e3919f26fb5ae8a88899767656c809eb5825d5dd8592b3473e8108425c457749` | `0` 行 |

### 3. `sample_windows_process` 与 `observe_native_ui`（`9` 条）

| 操作 / 进程（PID） | SHA-256 | Evidence ID | 核心观测 |
| :--- | :--- | :--- | :--- |
| `sample_windows_process` `merlic_directory_agent.exe` (`36612`) | `9c576346b0dd5c988400e065452c154a53b8bd555c1795cea13961dac7d87c27` | `ev_b79224c7ae9f0251b8696801da2ed2c0dad9967813791c963e6590ada585b2c0` | `7` 采样 / `26` 模块 / `95` 句柄 / `5→4` 线程 |
| `sample_windows_process` `merlic_communication_plugin_host.exe` (`33796`) | `b175e3a19f8ce030a4e03ade046d62f3fed425f7bc401bbb9b54e17069911e98` | `ev_f87b7681e0ed13ea8299b2e52d28235cd69ad0506d6cb62af670b06baf243a0c` | `7` 采样 / `60` 模块 / `364` 句柄 / `5` 个 `tokio-runtime-worker` |
| `sample_windows_process` `merlic_rte.exe` (`35332`) | `0d756c2bcc6d44ab9a69142516aac6db87338b9cd3a28c3cb5c042df32c2fdd4` | `ev_c308711886636da4af1bfa354038e50ddee82e66bd2861007ec935b6ec9d0ca4` | `7` 采样 / `100` 模块（含 `merlic_sqlite.dll`）/ `614` 句柄 / `71` 线程 |
| `sample_windows_process` `merlic_frontend.exe` (`35932`) | `d5daff7f845d7ebde5b089a68a89e389151335c0e46fdd5c16177d5b67f421ba` | `ev_98461dd02dead06240de6465a94b439a774e2e811223b4d9cc2bec38061e8767` | `9` 采样 / `154` 模块 / `771→736` 句柄 / `MerlicClientWorkerThread` |
| `observe_native_ui` `merlic_frontend.exe` | `d5daff7f845d7ebde5b089a68a89e389151335c0e46fdd5c16177d5b67f421ba` | `ev_00d076fddc2b3a01fc5908d52cfbbc6ea7e4131506784e6531dc8ae52c186a86` | `Measure Distance Between Edge and Circle`（`16` 节点） |
| `observe_native_ui` `merlic_rte_setup.exe` | `a2918daf3722021eb3b7b828d69609699a35c0c1328434ed46fea52a42374f29` | `ev_f2396131e6cbeea6d35b761af54009185b6268d2e88bece1fe1ab5d80c0f4a93` | `Connect to instance`（`5` 节点） |
| `observe_native_ui` `merlic_rte_setup.exe` | `a2918daf3722021eb3b7b828d69609699a35c0c1328434ed46fea52a42374f29` | `ev_c5d2a216534bfe52577bfdf602f798e9d4d5244b36a3adce173ad0f67552b83d` | `Communication` 选项卡（`21` 节点） |
| `observe_native_ui` `merlic_rte_setup.exe` | `a2918daf3722021eb3b7b828d69609699a35c0c1328434ed46fea52a42374f29` | `ev_7d345d1ef585a583222a36e0653ae7cc8195bdd730f19daf76e22d80631a966f` | `rt-ipc-probe` 操作态快照 1 |
| `observe_native_ui` `merlic_rte_setup.exe` | `a2918daf3722021eb3b7b828d69609699a35c0c1328434ed46fea52a42374f29` | `ev_8ff7b7e9b67dd4530d582f3abbb22197b07d9f1cceb639fb1b23288122aba30b` | `rt-ipc-probe` 操作态快照 2 |

### 4. 本轮归档截图（`通用/images/rt_*.png`，`5` 张）

| 文件名 | 大小 (B) | SHA-256 |
| :--- | ---: | :--- |
| `rt_rest_states.png` | `67,241` | `0d9c23e655ffb0bc948f62df5538b93e4d1514be552ef8becd4b7cb90a9e83d9` |
| `rt_rest_results.png` | `24,646` | `3dcc1f677b83acc12d7da7a6bb5b74d399a4f233875b9ee4e58f6122c582caee` |
| `rt_rest_errors.png` | `34,821` | `7740925ab3b93d874ee86ee601989ebb5b2f5d1130bedd87b10c332ca4d2cea9` |
| `rt_rest_api_docs.png` | `174,151` | `87086b43e229ec20f6c350c05f3e67ca674981967a6b8dba5fff5570770214a2` |
| `rt_frontend_live.png` | `203,485` | `5ba94d6043a106909f2f237e9bd66edc16748f9bf6062f934e04d96f72d19fed` |

---

## REA `7.2.0` 开发链路实战补采台账（`DEV.DBG` 独立导出包 `19` 条，`unknowns=0`） `[观测事实]`

> 说明：本轮基于 `rea-agents` **`7.2.0`** 独立导出包 `merlic_26_10_rea_bundle_v72_dev.json`（`3,405,464` B，**`19`** 条记录 / `0` unknowns；历史 `422` 条基线保留于 `merlic_26_10_rea_bundle_v72.json`）。完整解读见 [开发链路实战_通信插件SDK实编与HDevelop远程调试协议深度解析.md](../通用/开发链路实战_通信插件SDK实编与HDevelop远程调试协议深度解析.md)。

### 1. `pMVrt_probe_{mt,md}.dll` 双构建与 `hdevenginecpp.dll` 静态证据（`16` 条）

| 目标文件 | 大小 (B) / SHA-256 | 操作与 Evidence ID | 核心观测 |
| :--- | :--- | :--- | :--- |
| `pMVrt_probe_mt.dll`（`/MT`） | `288,768` / `d9caa100b266c4b01c174711739f02caa65bed3106e5529a235e9e31f1246e06` | `inspect_pe_imports` `ev_8054697e9f283f2ff9abe1e29d20e46f1b8ff64eb6b6793e8943ab5e58a8b290`<br>`inspect_native_exports` `ev_f4a4f10ff457eb0beedc4ba53efd996ddabfce669d06e4f59d3d7d108b3fd875`<br>`inspect_byte_entropy` `ev_1ee4abadaa7b14b998b849b004692d817e5d046e874a5a1a30e4396baec56a46`（summary `ev_95fd8f01b35cbc03c6967310997f5a48c9495388b5305ad977cc8ea24775b59a`）<br>`inspect_binary_hardening` `ev_f19b400ebccd1619de7045f6d136cf6f84d04433fc9c89234fe5067517d7a58a` | `2` DLL（`communicator.dll(31)`, `KERNEL32(89)`）；导出 `MVDetails`/`MVInfo`/`MVInit_V2`；熵 `6.3105`；CFG/ASLR/DEP 开启（未签名） |
| `pMVrt_probe_md.dll`（`/MD`） | `41,984` / `8324cfe2e46018de2ef6932e9350bce2c56a55d04ed2ce646c997c3bab5b803f` | `inspect_pe_imports` `ev_9c864c5b42adf4b2fbfff3d268f665f98668c206b332bfe173119805ce271584`<br>`inspect_native_exports` `ev_3b7366f763ce24ffee084c0e16119ae2d69b30fb489356a83d9322299cf80fa3`<br>`inspect_byte_entropy` `ev_b1fa50315fc39b55fc889313bcc65a79e27cd374aca3da13fece75197eb18acd`（summary `ev_9ea8ce8d1e60b1630a3197f316ffc46f35c3366d67982629e16304813b9b7e4e`）<br>`inspect_binary_hardening` `ev_bf5e68e77e1b5b94a26624e792d376a70950ff5a9c4e182baa4870d131a8d104` | `9` DLL（含 `MSVCP140(41)`, `VCRUNTIME140(9)`, `api-ms-win-crt-*`）；导出同左；熵 `5.7783`；加固同左 |
| `hdevenginecpp.dll` | `26,530,168` / `7092d0098dd00472b39b6eef12b98f77a3fd4c00609483d374eb5ac3dabd4d83` | `inspect_file_strings` `ev_9ab7b39281e27aaa8db8081f52ce3bc5f7daf1db83faf6010a41166f78378c65` / `ev_7afdcfca007131a643c3bb109dcd56e1bd2b1b9bbf3ca308f8cbc8149bfdae68` / `ev_de727f88fd3133b7eb668ffde3d1daa59864da6603a880687083ac6c402e90bf`<br>`inspect_analysis_view` `ev_00b8119b0055266b7db14cb66e54a6d7b44cdcfec2835dd9143a0f65883f6e44` / `ev_211cfe87a975a8fad96a4b8a50dbdda6b71d42be28553b4092121cd9d0db0f5a` / `ev_60478d03a5c8abe19d0c666161da121fb074f6f188d3a3de265ef2b28afdd4d9` | 定位 `0x127071f` 注册服务 `session`/`debug`/`notifications` 与 `30` 个 Apache Thrift `HenDebug*` RPC |

### 2. 运行态进程采样（`3` 条 `sample_windows_process`）

| 进程（PID） | SHA-256 | Evidence ID | 核心观测 |
| :--- | :--- | :--- | :--- |
| `merlic_communication_plugin_host.exe` (`33540`, MD) | `b175e3a19f8ce030a4e03ade046d62f3fed425f7bc401bbb9b54e17069911e98` | `ev_be0a3679931fae4197d4086c68054353774592aad617978c4cfd1bfd168fa2b1` | `57` 模块 / `339` 句柄 / `18` 线程 / `17,915,904` B priv / `28,692,480` B WS |
| `merlic_communication_plugin_host.exe` (`30928`, MT) | `b175e3a19f8ce030a4e03ade046d62f3fed425f7bc401bbb9b54e17069911e98` | `ev_da218ca84d6056b102ac3a8f1d475dafb8cb583b2ce65f6d47e7d46e4c95908e` | `57` 模块 / `339` 句柄 / `18` 线程 / `17,932,288` B priv / `28,848,128` B WS |
| `merlic_creator.exe` (`36516`, 自定义工具挂载态) | `fa753a1ef77bd31441d1f3133a26f444c58ddcd4ba3d427c6a490da845344b77` | `ev_77a52feca38f3c1f507b4cb7f06f487ebba4db97e9e04eb93c4591ef0768762e` | `215` 模块 / `193` 线程 / `1,969` 句柄 / `1,627,353,088` B priv / `1,470,398,464` B WS |

### 3. 本轮归档截图与核心脚本哈希（`通用/images/dev_*.png`，`2` 张）

| 文件名 | 大小 (B) | SHA-256 |
| :--- | ---: | :--- |
| `dev_probe_callbacks_live.png` | `232,738` | `0d7bec862ee594ecee998222f906edc1222af9a09490067c8724605f4041b100` |
| `dev_check_wafer_quickinfo.png` | `304,266` | `5f11c02fc8ea723104258027e3c641f4dff310ed35ac60b2866d2cfbeb9ae943` |
| `MERLICDefinedOperators.hdpl`（对照基准） | `62,430` | `498ecf5a39203919a7a5a49fe9f52f4b1477151d7f5ea5ac935bccd8f7f6dacc` |
| `MERLICDefinedOperatorsRemoteDebugWrapper.hdpl`（对照基准） | `62,870` | `249606f178d7e422b1b375ffd18fd5bec05c772a7662e999ace0768eefd94037` |
| `Check_Wafer.hdpl` / `ConvertTool.py` | `6,150` / `6,295` | `f25a8a993bba7400...` / `7f992a4cd67de328...` |

---

## REA `7.2.0` §15.4 边界、AI² 后端与多语言实测补采台账（`EXT.AI2` 增量 `6` 条，`unknowns=0`） `[观测事实]`

> 说明：本轮基于 `rea-agents` **`7.2.0`** 导出 `merlic_26_10_rea_bundle_v72_ext.json`（`5,795,672` B，SHA-256 `e337a66c85832edd77f4bf7ff65e72d05ff81142db840b8cd415166933cfea1c`，共 **`25`** 条记录 = 复用会话内 `DEV.DBG` `19` 条 + 本专题新增 **`6`** 条，`unknowns=0`）。完整解读见 [运行期边界_AI2后端实测与多语言流水线深度解析.md](../通用/运行期边界_AI2后端实测与多语言流水线深度解析.md)。

| 目标 | 操作 | Evidence ID（parent / summary） | 核心实证 |
| :--- | :--- | :--- | :--- |
| `hAI2ibTensorRT.dll`（`3,742,072` B） | `inspect_file_strings` | `ev_eb5e5425489ec6f07e7fc12bdd71d9a4480ae23dc7d1dc09489992a61efb1e01`<br>summary `ev_6e124248cea826ddaa1b9259c18440fbe2e4f47309c28e0595780c69cc270a82` | `7,973` 字符串；确认 `thirdparty/cuda12_8` 与预加载/延迟加载 DLL 清单 |
| `hAI2OpenVINO.dll`（`3,561,336` B） | `inspect_file_strings` | `ev_510170627dbc1d65ad147f6a20730743e6553cbaafdfb8a2de7be954fe42f843`<br>summary `ev_fd5aef6091290a62a79b4070536a6bf557576100b2687600096a3723bf3f8da6` | OpenVINO 适配层字符串增量基线 |
| `merlic_creator.exe`（PID `15160`，`classify_pills.mvapp`） | `sample_windows_process` | `ev_9b10cef746d64aeb0432bbf97089383d8053966ebd2319846367654eca1a0d15` | `256` 模块（`+41`）/ `205` 线程 / `2,067` 句柄 / `4.24 GiB` Priv / `4.87 GiB` WS；**`25` 个 AI²/DL DLL 在 `auto` 加载态提前映射**（零 `TimesAI`/`cuda-11` 串扰） |
| `merlic_frontend.exe`（PID `23180`，热切态） | `sample_windows_process` | `ev_3d997218d9b1bcc274b788a01b28b436dee5704befad0404c5eb23ff46c21d26` | `152` 模块（`0` 第三方）/ `52` 线程 / `770` 句柄 / `198.1 MiB` Priv / `193.1 MiB` WS；无 HALCON/AI²/ZMQ 依赖 |

### 新增正文截图与模型哈希（`通用/images/ext_*.png`，`4` 张）

| 文件名 | 大小 (B) | SHA-256 |
| :--- | ---: | :--- |
| `ext_ddh_fifo_smoothing.png` | `91,541` | `fcf9045b416161a86245a981a6be64c31a461dbbbada9f7a20e3082f00cc10aa` |
| `ext_ai2_classify_rtx4080.png` | `489,281` | `f6acd6fb9991039ed553faaa9a9d0cb0aea7224f1bdf4a065aaa904e49ae93ff` |
| `ext_i18n_frontend_before.png` | `251,452` | `d58a427d2a1072c00e64b2147c242be99d57624f54fa84ef094d121036bff97c` |
| `ext_i18n_frontend_after.png` | `261,294` | `fa8c9a55a1a257ec525cb1b47d97904ccd1d95b4f4456275ae315a7e7e59c317` |
| `pill_classifier.hdl`（模型基准） | `3,022,529` | `41cf40827c9e6eadaf6114541d88c4fb2b7ab6da0cebab5406ea277b4b64f471` |
| `segment_pill_defects.hdl`（模型基准） | `10,702,001` | `a6fbe1ae87211174d657cc446fa2a9f5d16142b492d7713fdf14ad4d1bd07974` |
