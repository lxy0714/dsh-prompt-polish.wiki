# 安装与升级

本页讲清三件事：**装哪个包、怎么装、装完怎么确认生效**，以及之后如何升级、回滚与卸载。

## 前置条件

| 项目 | 要求 / 现状 |
|---|---|
| 宿主 | DeepSeek Harness（DSH），需要带插件管理能力的版本 |
| 已验证版本 | **DSH `0.3.0-rc.1`** 桌面端，实际运行通过 |
| 其他版本 | **未验证**，不要假定兼容 |
| 运行时 | 纯 JavaScript：Host 用 Node 内置模块，Client 走 DSH 的模块加载器；无需编译、无需 `npm install` |
| Node 声明 | `package.json` 的 `engines.node` 为 `>=24.9.0`；实际运行由 DSH 自带运行时提供 |
| npm | **未发布 npm**。`package.json` 保留 `private: true` 防止误发布，不影响 GitHub 或 TGZ 安装 |

## 方式一：从 GitHub Releases 下载 TGZ（推荐）

打开 **[Releases · v1.0.0](https://github.com/lxy0714/dsh-prompt-polish/releases/tag/v1.0.0)**，页面附件有两个文件：

| 附件 | 大小 | 说明 |
|---|---|---|
| `dsh-prompt-polish-1.0.0.tgz` | 528,090 字节 | 可直接安装的固定版本包 |
| `SHA256SUMS.txt` | 95 字节 | TGZ 的 SHA-256 校验值 |

下载后先核对校验值（可选但推荐）：

```sh
# Linux / macOS，与两个下载文件放在同一目录
sha256sum -c SHA256SUMS.txt
```

```powershell
# Windows PowerShell
(Get-FileHash .\dsh-prompt-polish-1.0.0.tgz -Algorithm SHA256).Hash.ToLower()
# 应等于：
# a0cd78034b6f518ffdba11592f606613a01dd9ac8254a3ac6a409be26606baee
```

然后任选其一安装：

**A. 用 DSH 插件管理器**：添加本地 TGZ / 本地插件包，选择刚下载的 `dsh-prompt-polish-1.0.0.tgz`。

**B. 用命令行**：把 `<profile>` 换成你的实际 profile 名称（桌面端请用应用实际使用的 profile，不要盲目照抄示例）：

```sh
dsh plugin --profile <profile> add ./dsh-prompt-polish-1.0.0.tgz
```

> 发布前已在**隔离的临时 profile** 中实际执行过这条命令：退出码 0，注册包为 `dsh-prompt-polish 1.0.0`，未触碰真实用户 profile。执行环境的本机 `dsh` CLI 版本为 `0.2.2-rc.5`；插件的界面与调用验证是在 DSH `0.3.0-rc.1` 桌面端完成的。

## 方式二：直接从 GitHub 标签安装

不想手动下载文件时，可以让 CLI 通过 Git 安装固定标签：

```sh
dsh plugin --profile <profile> add github:lxy0714/dsh-prompt-polish#v1.0.0
```

这条命令同样在隔离 profile 中实测成功，安装结果为 `dsh-prompt-polish 1.0.0`，耗时约数秒（取决于网络与 pnpm 缓存）。

也可以省略 `#v1.0.0` 跟默认分支，但**固定标签更可复现**，建议始终带版本号。

## 方式三：克隆源码，从本地目录安装

```sh
git clone https://github.com/lxy0714/dsh-prompt-polish.git
cd dsh-prompt-polish
```

然后在 DSH 插件管理器里选择这个目录安装并启用。适合想读代码、改代码或参与开发的用户。注意本地改动不会被远程更新覆盖，升级需自行 `git pull` 或重新安装 Release。

## 安装后怎么确认生效

1. **刷新或重启 DSH**（首次启用通常需要重新加载引擎）。
2. **新建一个对话**，在输入框写任意草稿。
3. 看输入框工具栏右侧：模型选择器左边应出现 **✦ 润色**。
4. 点一下：应弹出贴着按钮上方的浮层，先显示「正在生成…」，随后出现「改动」对比。

如果按钮没出现：

- 打开 **设置 → 提示词润色**，确认「启用润色按钮」处于勾选状态；
- 确认刚才安装的 profile 就是你当前窗口使用的 profile；
- 确认 DSH 版本为 `0.3.0-rc.1`；
- 查看本机插件客户端日志（见 [故障排查与 FAQ](Troubleshooting-and-FAQ)）。

## 配置存在哪里

插件不把个人配置写进仓库，而是保存到 DSH 数据目录：

```text
$DSH_HOME/storages/dsh-prompt-polish.json
```

- 若未设置 `DSH_HOME` 环境变量，代码回退到 `~/.dsh/storages/dsh-prompt-polish.json`。
- 首次读取时会把 `cordis.patch.yml` 的默认值、已存文件合并并归一化；文件里的值优先于包默认值。
- 保存采用「写临时文件再原子改名」；读失败或 JSON 损坏时回退为空配置再走默认值。
- 文件里可能包含：`enabled`、`provider`、`model`、`strength`、`mode`、`followSession`、`showCost`、`styleNote`。
- 想恢复出厂行为：先在设置页手动改回，或备份后删除该 JSON，再重启/刷新 DSH。

字段含义与默认值见 [设置与模型](Settings-and-Models)。

## 升级

当前只有一个正式版本 `v1.0.0`。后续版本建议按固定标签升级：

1. 到 [Releases](https://github.com/lxy0714/dsh-prompt-polish/releases) 查看新版本与变更说明，先读兼容的 DSH 版本范围。
2. 下载新版本 TGZ，或在插件管理器中更新；命令行可重新执行对应版本的安装命令。
3. 刷新或重启 DSH，新建对话验证「润色」按钮与浮层。
4. 个人配置保存在 `storages/dsh-prompt-polish.json`，正常升级不会清除；若新版对字段有改名，读取时会归一化，未知强度回退 `standard`、未知玩法回退 `polish`。

> 升级前备份自己改过的源码与 `storages/dsh-prompt-polish.json`。不要直接改 profile 缓存 `node_modules` 里的包文件，更新会被覆盖。

## 回滚

- 如果之前安装了旧版本 TGZ：在插件管理器移除当前版本，再安装旧版本 TGZ，刷新/重启即可。
- 当前 `v1.0.0` 是首个版本，尚无更旧的正式 tag；未来每个 Release 都应保留固定标签与 TGZ，便于回滚。
- 回滚后如果旧版不认识新版的某个配置值，会按旧版默认值归一化；必要时手动恢复备份的配置文件。

## 卸载

1. 在 DSH 插件管理器中停用并移除 `dsh-prompt-polish`。
2. 刷新或重启 DSH；工具栏「润色」按钮与设置页区块消失。
3. 可选：删除 `$DSH_HOME/storages/dsh-prompt-polish.json` 与 `$DSH_HOME/logs/dsh-prompt-polish/`，清除个人偏好和本地诊断日志。

> 卸载只移除本插件。不要删除整个 profile、其他插件、会话历史或 DSH 主目录。

## 安装相关的常见疑问

**需要先 npm install 或构建吗？** 不需要。仓库是成品 JS，安装 TGZ/目录后由 DSH 直接加载。
**TGZ 里都有什么？** 共 13 个文件：`client.js`、`index.js`、`package.json`、`cordis.patch.yml`、`icon.svg`、`locale/en.json`、`locale/zh.json`、`README.md`、`LICENSE` 与 `docs/images/` 下 4 张实测图。没有 `node_modules`、私钥、缓存或日志。
**为什么从 GitHub 装了却没有 Release 页的文件？** Release 已附 TGZ 与校验文件；装不上时多半是网络访问 GitHub/pnpm 或 profile 选择问题，见 [故障排查与 FAQ](Troubleshooting-and-FAQ)。
