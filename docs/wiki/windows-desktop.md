# Windows 桌面版

## 安装

1. 在 [GitHub Releases](https://github.com/caork/aka-releases/releases) 下载当前版本的单体 Windows complete `aka-<ver>-windows-x86_64-setup.exe` 及其 detached `.sig`。未来正式发行不提供普通 Windows 安装包。GitHub complete 内嵌 Java、TypeScript/JavaScript、Rust 的签名 packs；Python 与 C/C++ 可导入外部预生成的 `index.scip`。
2. 用 GitHub 同一 Release 的 `SHA256SUMS` 核对安装文件哈希；桌面更新也会校验 updater `.sig`。同一 Release 附带的 PDF 用户手册 `aka-<ver>-user-guide.pdf` 与本 Wiki 内容一致，可离线阅读，也由该 `SHA256SUMS` 覆盖。同一 Release 里的 DevMind 插件包只供 DevMind / DeepSeek Harness（dsh）使用，安装桌面版不需要它，见 [DevMind 插件包](#devmind-plugin)。
3. 运行 NSIS 安装程序并完成安装。正式发布只提供该安装方式。
4. 启动 AKA，使用 **Add repository** 导入本地目录、Git 地址或 zip；索引完成后即可在 Search、Graph、Symbol 中浏览同一份 generation。

首次分析使用内置 Rust `aka-parse`，不要求 Java、Python、Node.js、C/C++ 或 Rust 工具链。对于单纯的导航、全文代码搜索和图浏览，complete 包同样可直接使用。

## 索引与数据的存放位置

桌面版把全部运行时数据放在当前用户的应用数据目录下，不写入安装目录，也不需要管理员权限：

```text
%APPDATA%\com.aka.desktop\aka-home\
  registry.json                  项目注册表
  settings.json                  全局设置
  toolchains\                    已安装的语义 pack 与受管运行时
  checkouts\                     从 Git 地址导入时的受管工作副本
  repos\<项目名>-<哈希>\
    current                      当前 generation 的指针
    generations\<id>\            不可变索引世代：图、搜索索引、布局
    cas\                         世代间共享的源码快照
```

哈希取自项目的绝对路径，所以同名但位于不同路径的两个项目不会互相覆盖。整个目录可以整体备份；不要手工改动里面的 generation、CAS、图或搜索索引文件。移除项目请在界面里操作，删除整个目录相当于重置所有索引。

需要把数据放到别的磁盘时，在启动 AKA 之前设置环境变量 `AKA_HOME` 指向目标目录。日志另外存放，优先写安装目录下的 `logs\aka-desktop.log`，该目录不可写时回落到 `%APPDATA%\com.aka.desktop\logs`。

## 索引时长

索引默认没有时间上限，跑到结束为止；设置界面里也没有时间预算这一项。需要提前收尾时，在索引界面点 **Skip**：AKA 会结束剩余的可选语义分析，并把已经跑完的部分作为一个 generation 发布。

需要固定的硬上限时，在 `$AKA_HOME/settings.json` 写 `"indexMaxSecs": <秒>`（不写这一项，或写 `0`，就是没有上限；有效范围 10–86400 秒，超出会被夹到边界并给出提示）。自动化场景仍可用环境变量 `AKA_INDEX_MAX_SECS` 给单次运行加上限，它优先于 `settings.json` 里的值。

大仓库第一次索引可能很久。跑得异常慢时先阅读 [故障排查](maintenance.md#indexing)；不要反复删除应用数据。安装了语义 pack 的仓库若某项增强被跳过，基础 generation 仍会保持可用，界面会标记缺少的可选能力。

## Java、TypeScript、Rust packs 与外部 SCIP

语义 pack 为语言关系和符号精度提供增强。安装后默认启用；也可以在仓库设置中单独关闭。选择与你的项目匹配的 pack：

| 项目语言 | Pack ID | 准备条件 |
| --- | --- | --- |
| Java | `java` | JDK 17 或更高；项目依赖应可由 Maven、Gradle 或既有构建环境解析。 |
| Python | 无 Windows pack | 上游 `scip-python` 0.6.6 的 Windows path-separator 修复尚未合并；可导入外部预生成的 `index.scip`。 |
| TypeScript / JavaScript | `typescript` | Node.js 18 或 20；项目通常应已有 `node_modules`。Vue 仅由 Tier-0 和 `<script>` 内 TS/JS 能力覆盖。 |
| C / C++ | 无 Windows pack | 上游没有 Windows 原生支持；可导入外部预生成的 `index.scip`。 |
| Rust | `rust` | 本机 Cargo/Rust toolchain，供 metadata、build script 与 proc-macro 使用。 |

打开 **Settings > Semantic packs** 可检查或安装更新的语义 pack。AKA 只从 GitHub `aka-packs` 检查可更新的语义 pack、规则包和其他非产品资产；发现更新只会提示，必须由你点击安装。

GitHub Windows complete 是单体 NSIS 安装包，内置 Java、TypeScript/JavaScript、Rust 三个签名 `.aka-pack`，也是唯一的 Windows desktop updater 目标。可从 GitHub [AKA Packs Releases](https://github.com/caork/aka-packs/releases) 转移匹配的签名 `.aka-pack`，然后在对应语言点击 **Import local package**。选择 `.aka-pack` 本身，不要选择任意 archive。导入会校验 pack 身份、平台、文件大小、SHA-256 和 Ed25519 签名；未通过校验的文件不会安装。`v0.1.45` Windows complete、`v0.1.49` 与 `packs-v0.1.11` 派生包是已公开历史资产。

Windows 只为 Java、TypeScript/JavaScript、Rust 提供受支持 pack；Python 与 C/C++ 使用外部预生成 `index.scip` 时保留其外部 producer provenance。

## 更新

AKA 在启动时检查一次，并每 30 分钟仅检查版本。桌面更新源仅为 GitHub `aka-releases`。发现新版本时，窗口右上角会出现更新按钮。

点击按钮后才会下载、校验 Tauri updater 签名、安装并自动重启。AKA 不会在后台自动下载或安装更新。若更新按钮没有出现，或校验失败，请见 [更新与故障排查](maintenance.md#updates)。

## 本地 MCP

桌面版运行时，本机 MCP 地址为 `http://127.0.0.1:4112/mcp`。将支持 Streamable HTTP MCP 的开发工具连接到这个地址，即可复用桌面版创建的索引；不要把该本机地址直接暴露到不可信网络。

桌面版启动时会自动检测本机的 Claude Code、Codex、OpenCode 与 Code Agent，为它们安装或更新 AKA 的 MCP 配置和 `aka-code-graph` skill，详见 [AI 编码助手接入](agent-integration.md)。

## <a id="devmind-plugin"></a>DevMind 插件包

自 `v0.1.81` 起，每个正式 Release 附带 DevMind 插件包 `aka-<ver>-devmind-win32-x64.tgz`。它是嵌入 DevMind 与 DeepSeek Harness（dsh）的 Windows x64 集成包，不是另一种独立产品：插件把 `aka.dll` 加载进 dsh 进程，在本机回环地址上提供 REST API、Web 工作区与 Streamable HTTP MCP，并把 MCP 接入 dsh 自带的 MCP 客户端，模型看到的工具名为 `mcp__aka__*`。

包内已带 `aka.dll` 与 koffi，安装不需要联网。先用同一 Release 的 `SHA256SUMS` 核对哈希，再安装到指定 profile 并启动：

```powershell
dsh plugin --profile <name> add ./aka-<ver>-devmind-win32-x64.tgz
dsh --profile <name>
```

移除插件用 `dsh plugin --profile <name> remove aka-devmind`。

在 dsh Web 界面侧栏的 **插件（Plugins）→ AKA** 页调整插件。保存后立即写入该 profile，并在运行中的插件内重启监听，不需要重启 dsh：

| 设置项 | 默认值 | 含义 |
| --- | --- | --- |
| 启用 AKA 服务（`enabled`） | 开 | 关闭后两个端口都关闭，`mcp__aka__*` 工具随之移除；索引数据和正在运行的索引任务保留。 |
| REST 与门户地址（`restAddr`） | `127.0.0.1:4121` | REST API 与 Web 工作区；在 `http://127.0.0.1:4121/` 导入、重建和删除仓库。页面上的「打开 AKA 门户」链接指向这里。 |
| MCP 地址（`mcpAddr`） | `127.0.0.1:4122` | Streamable HTTP MCP，路径为 `/mcp`。修改后 dsh 的 MCP 客户端自动改连新地址。 |
| 停止等待时间（`stopTimeoutMs`） | `10000` | 关闭监听时等待已有连接结束的毫秒数。 |

地址格式为 `host:port`，格式不对时保存按钮不可用；留空或点「恢复默认」即回到默认值。这四项也可以写在该 profile 的 `cordis.patch.yml` 的 `aka` 一行，设置页会把它们标为「已覆盖」。

索引数据目录 `akaHome` 不在设置页上，默认 `%LOCALAPPDATA%\aka-devmind\aka-home`，与桌面版的 `%APPDATA%\com.aka.desktop\aka-home` 分开。它在 dsh 进程运行期间固定不变，只能在 `cordis.patch.yml` 的 `aka` 一行修改，改完重启 dsh。

桌面版使用 4111/4112，插件默认使用 4121/4122，两者可以在同一台电脑上同时运行，各自维护独立的索引。端口已被占用时 AKA 不会启动、也不会自动改用其他端口，门户链接打不开；插件本身保持加载，失败原因（含地址）追加在 `akaHome` 下的 `logs\capi.log`。在设置页改为空闲地址并保存即可启动。卸载插件（切换 profile、移除或修改 `akaHome`）会关闭这两个端口，正在运行的索引任务继续执行，下次加载后在同一引擎上恢复服务。索引任务以 dsh 进程的子进程启动 `git`，安装了语义 pack 时还会启动对应的语言索引器。

插件包由同一 Release 的 `SHA256SUMS` 覆盖，但不在 `latest.json` 中，桌面版的更新检查不涉及它。

有关许可、第三方 notice 和 MIT 派生来源的说明，见 [许可证与通知](licenses.md)。
