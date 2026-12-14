# 版本记录与后续路线

> 本页把**真实提交历史**、v1.0.0 发布与安装索引、**当前已实现**能力、**已知限制**与**尚未实现的改进建议**放在一处，方便使用者判断现状、维护者规划下一步。历史事实逐一按本地仓库的 `git log`、`git show`、标签对象与当前文件核对；写作时仓库 `HEAD` 为 `82a441e`（`main` 与 `origin/main` 同步），共 3 笔提交，只有 1 个标签 `v1.0.0`。路线图部分纯属建议，不是维护者承诺。

本页结构：[版本时间线](#版本时间线) · [v1.0.0 发布与安装索引](#v100-首个正式版release-附件与安装索引) · [当前已实现](#当前已实现) · [已知限制](#已知限制) · [后续可改进方向](#后续可改进方向建议尚未实现) · [如何参与](#如何参与)

## 版本时间线

口径：时间为提交的作者/提交时间（东八区，`+08:00`），三笔提交的作者与提交者均为 `lxy0714`；历史是一条线性链 `5a2242c → 4a115f4 → 82a441e`，没有合并提交、其他分支或更早标签。**代码文件在首笔提交后未再改动**：`git diff 5a2242c HEAD -- client.js index.js package.json cordis.patch.yml locale icon.svg` 为空；后两笔都是文档/素材提交。

| 版本 / 阶段 | 提交（短哈希与标题） | 日期（+08:00） | 实际变更（`git show --stat` 核对） | 验证与说明 |
|---|---|---|---|---|
| 插件入库快照（未单独打标签） | `5a2242c` `feat: add dsh-prompt-polish plugin` | 2026-12-14 20:58:29 | **8 个文件，+2071 行**：`client.js`（1425 行）、`index.js`（484 行）、`cordis.patch.yml`（9 行）、`icon.svg`（6 行）、`locale/en.json`、`locale/zh.json`（各 29 行）、`package.json`（46 行）、`README.md`（当时 43 行）。此时仓库**还没有** `LICENSE`、`.gitignore` 与 `docs/images/` | 首版 README 只是早期简述：按钮写作「✨ 润色」，强度仍用「轻量 / 标准 / 深度」三档旧措辞，配置位置写的是 profile 的插件设置；**当前代码已是预览面板 + 五档 + 六玩法**，以当前 README 与 Wiki 为准。首版 `package.json` 已写 `"version": "1.0.0"`、`"private": true`，但此提交没有 tag/Release |
| 发布前文档定稿（无独立标签） | `4a115f4` `docs: rewrite README and add usage screenshots` | 2026-12-14 21:00:27 | **7 个文件，+125 / −26 行**：重写 `README.md`（约 114 行变更）；新增 `.gitignore`（+16 行）、`LICENSE`（+21 行，MIT，Copyright (c) 2026 lxy0714）；新增 `docs/images/` 4 张实测 PNG：`01-compose-button.png`（1180×222，50,956 字节）、`02-diff-preview.png`（812×576，187,814 字节）、`03-result-view.png`（812×552，158,804 字节）、`04-three-variants.png`（812×480，110,992 字节） | `git log --name-status` 确认新增/修改清单；PNG 尺寸与字节数由本地文件头/文件大小复核。README 增加功能介绍、用法、设置、边界与「实测图片」；MIT 许可证与截图是在这一笔才入库的 |
| **v1.0.0**（首个正式版；annotated tag `v1.0.0`） | `82a441e` `docs: add release download and install instructions` | 2026-12-14 21:06:27 | **1 个文件，+24 / −3 行**：`README.md` 补充 v1.0.0、仅 DSH `0.3.0-rc.1` 实测声明、三种安装方式（Releases 的 TGZ 推荐、GitHub 固定标签、克隆源码本地目录）及安装后确认按钮的提示。同时间创建 annotated tag `v1.0.0`，**指向 `82a441e`**，标签消息为 `Release dsh-prompt-polish v1.0.0` | `git cat-file -p v1.0.0` 显示 tag 类型为 annotated tag、object 为 `82a441e8…`；`git rev-list -n 1 v1.0.0` 与 `HEAD` 一致；`git tag` 只有 `v1.0.0`。README 最终 126 行；代码/资源零改动。发布前的 TGZ 构建与隔离 profile 安装验证记录见 [开发与验证](Development-and-Testing)，不属于 git 提交内容 |

**完整提交对象**（便于核对）：`5a2242caa9ddddcc348fabd202996392324a9fc3`、`4a115f4e8822fe1b6479e1cd949b0a8641ed466c`、`82a441e8fa07ea0bddb97cd8edc69eed5979f608`；标签对象 `v1.0.0` 为 annotated tag，tagger 时间 2026-12-14 21:06:27 +0800。

### 复核命令

在仓库目录中可用以下只读命令复现上面的历史事实：

```sh
git log --all --decorate --date=iso-strict --pretty=format:'%h %ad %d %s'
git show --stat --oneline 5a2242c
git show --stat --oneline 4a115f4
git show --stat --oneline 82a441e
git cat-file -p v1.0.0
git rev-list -n 1 v1.0.0
git diff --stat 5a2242c HEAD -- client.js index.js package.json cordis.patch.yml locale icon.svg
git tag -n99
npm pack --dry-run --json
```

读表时注意：

- 前两行是**入库快照**与**发布前文档定稿**，不是两个已发布版本；`v1.0.0` 是唯一正式 tag。
- `package.json` 的 `version` 从首笔提交起已是 `1.0.0`，代码未因后两笔文档提交而改变；版本号一致不代表曾为早期快照单独发版。
- TGZ 附件、`SHA256SUMS.txt` 与隔离 profile 安装验证属于发布产物/发布验证记录，不是 git 提交对象；Git 历史只记录三笔提交，不包含 GitHub Release 页面的下载量、星标或访问统计，本页也不编造这些数字。
- 本页写作时仓库里**只有 v1.0.0 一个正式版本**，没有后续提交、没有 `CHANGELOG` 文件、没有预发布 tag；README、`package.json`、tag 名称与现有 Wiki 的版本号一致。
- 能力现状以当前代码与 [功能指南](Feature-Guide) 等现行文档为准；首版 README 里的三档旧措辞只用于说明版本演进，不应拿来描述现在的界面。

## v1.0.0 首个正式版、Release 附件与安装索引

v1.0.0 是仓库当前唯一的正式版本，也是唯一带 tag 的提交快照。`package.json` 保留 `"private": true`，**未发布 npm**；公开发布走 GitHub（Releases / 固定标签 / 仓库源码），MIT 许可允许使用、修改、fork 与再分发，但需保留许可证与上游归属。

### Release 附件

| 产物 | 大小 | 说明与核对口径 |
|---|---|---|
| `dsh-prompt-polish-1.0.0.tgz` | 528,090 字节（打包后）；解包 601,354 字节 | [v1.0.0 Release](https://github.com/lxy0714/dsh-prompt-polish/releases/tag/v1.0.0) 的安装包附件。本页编写时在仓库执行 `npm pack --dry-run --json`，得到同名包、`size: 528090`、`unpackedSize: 601354`，共 **13 个文件**：`LICENSE`、`README.md`、`client.js`、`cordis.patch.yml`、`docs/images/` 4 张 PNG、`icon.svg`、`index.js`、`locale/en.json`、`locale/zh.json`、`package.json`；无 `node_modules`、无构建产物、无 `.tgz` 自身 |
| `SHA256SUMS.txt` | 95 字节 | Release 同页校验文件。现有 [安装与升级](Installation-and-Upgrade) 记载的 TGZ SHA-256 为 `a0cd78034b6f518ffdba11592f606613a01dd9ac8254a3ac6a409be26606baee`。**本地 git 仓库不包含 Release 附件，本页未从 GitHub 重新下载或重算该哈希**；此值来自现有发布记录，下载后请以 Release 页面附件与 `SHA256SUMS.txt` 为准 |

> 说明：仓库的 git 对象里只有源码、文档、许可证与 4 张截图，**不包含** `dist/` 或 TGZ 二进制；Release 页面的附件上传、下载量等属于 GitHub 侧数据，不能用本地 `git log` 证实。上面的「528,090 字节 / 13 个文件」是本地可复现的打包核对；SHA-256 与校验文件大小沿用现有 Wiki 的发布实测记录，未在本页重新联网核验。

### 安装方式索引

| 方式 | 入口 / 命令 | 适合谁 | 详见 |
|---|---|---|---|
| **Releases 下载 TGZ（推荐）** | 从 [Releases v1.0.0](https://github.com/lxy0714/dsh-prompt-polish/releases/tag/v1.0.0) 下载 `dsh-prompt-polish-1.0.0.tgz`，用 DSH 插件管理器添加；或 `dsh plugin --profile <profile> add ./dsh-prompt-polish-1.0.0.tgz`（把 `<profile>` 换成实际 profile） | 想要固定版本、可离线保存、可校验完整性的人 | [安装与升级](Installation-and-Upgrade) 的「方式一」；README [安装章节](https://github.com/lxy0714/dsh-prompt-polish/blob/main/README.md#安装) |
| **GitHub 固定标签直装** | `dsh plugin --profile <profile> add github:lxy0714/dsh-prompt-polish#v1.0.0` | 不想手动下载文件，又希望对版本可复现的人 | [安装与升级](Installation-and-Upgrade) 的「方式二」 |
| **克隆源码，本地目录安装** | `git clone https://github.com/lxy0714/dsh-prompt-polish.git`，在 DSH 插件管理器选择该目录安装并启用 | 想读代码、改代码或参与贡献的人 | [安装与升级](Installation-and-Upgrade) 的「方式三」；[开发与验证](Development-and-Testing) |
| **npm 安装** | 暂无。`package.json` 为 `private: true`，当前仅发布 GitHub | — | README「安装」明确说明未发布 npm |

安装与兼容前提：当前只在 **DSH `0.3.0-rc.1` 桌面端**实测通过，其他 DSH 版本未验证、不要假定兼容；纯 JavaScript，无第三方运行时依赖、无构建步骤；`package.json` 声明 `engines.node >= 24.9.0`，实际运行由 DSH 自带运行时提供。安装后刷新或重启 DSH，新建对话，输入框工具栏右侧应出现「✦ 润色」；若没有，先检查 设置 → 提示词润色 →「启用润色按钮」。升级、回滚、卸载与配置位置见 [安装与升级](Installation-and-Upgrade)；`docs/images/` 4 张截图与 README「实测图片」对应。

## 当前已实现

以下为 v1.0.0 代码与文档中**已经存在**的能力速查，只列要点并链到现有页面，不在本页重复全文。

| 能力域 | 当前状态与关键事实 | 详见 |
|---|---|---|
| **5 档强度** | `STRENGTHS = ['minimal','light','standard','thorough','exhaustive']`，界面为 1–5 分档：只修错字、轻度通顺、标准、结构化重写、详细规格；每档有独立系统提示词。默认 `standard`；`exhaustive`（或玩法 `steps`）的 `maxTokens` 为 6000，其余 4096 | [功能指南](Feature-Guide) 的「5 档强度」；[index.js](https://github.com/lxy0714/dsh-prompt-polish/blob/main/index.js#L36-L50) |
| **6 种玩法** | `MODES = ['polish','clarify','concise','steps','translate','review']`，对应标准润色、补全约束、压缩精简、拆成步骤、转英文、挑毛病。玩法附加要求叠加在强度基础提示词之后：`clarify` 用「待确认：」列缺失项；`concise` 目标 ≤ 原文 2/3；`steps` 输出有序动作清单；`translate` 只出英文并保留专有名词/代码/路径；`review` **不改写**提示词，输出中文审查意见清单 | [功能指南](Feature-Guide) 的「6 种玩法」；[index.js](https://github.com/lxy0714/dsh-prompt-polish/blob/main/index.js#L53-L67)；[实战手册](Prompt-Playbook) |
| **三档对比** | 「生成三档对比」在同一任务里**顺序**调用 3 次：保守=`light`、标准=`standard`、激进=`thorough`；覆盖强度条选择，玩法/模型/`styleNote` 保持生效。各档独立捕获失败，部分成功仍返回；首个成功档自动选中，失败标签带错误码；客户端总超时 300 秒，最多可能产生 3 次模型用量 | [功能指南](Feature-Guide) 的「生成三档对比」；[HTTP 接口参考](API-Reference)；[index.js](https://github.com/lxy0714/dsh-prompt-polish/blob/main/index.js#L69-L73) |
| **历史、撤销 / 恢复、重新润色** | 成功生成进入面板内存历史，最多 5 条、新的在前，摘要取规范化空白后的前 80 字符；点历史条目写回草稿并关闭面板。采用后「撤销」回本轮原文、「恢复」回结果，按草稿是否等于记录的 `original` / `result` 显示；手动编辑后两按钮隐藏。显示结果时主按钮变「重新润色」，以当前草稿为新起点。刷新/关闭页面清空 | [功能指南](Feature-Guide) 的「历史」「采用、撤销、恢复、重新润色」；[client.js](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L983-L1122) |
| **设置与模型路由** | 持久化配置 8 个字段：`enabled`、`provider`、`model`、`strength`、`mode`、`followSession`、`showCost`、`styleNote`（上限 500 字符）。设置页普通控件变更即 `POST /config`，`styleNote` 失焦保存，另有手动「保存」按钮。面板选项只对本次组件状态生效。`resolveRoute` 顺序：请求显式带齐 `provider + model` → 若 `followSession` 为真取 DSH 当前默认选择 → 配置固定值 → DSH 默认兜底；仍缺返回 `not-configured` | [设置与模型](Settings-and-Models)；[界面文案与配置字段参考](UI-Strings-Reference)；[index.js](https://github.com/lxy0714/dsh-prompt-polish/blob/main/index.js#L242-L260) |
| **HTTP 接口** | Host 注册前缀 `/_dsh/prompt-polish`，路由：`GET /config`、`POST /config`、`POST /log`、`GET /models`、`POST /polish`、`POST /polish/batch`；JSON 信封 `{ok,value}` / `{ok:false,error:{code,message}}`；请求体上限 256 KiB；回环 Host + 同源 Origin 校验；`cache-control: no-store`。模型调用阶段的失败（`llm-call-failed`、流内 failure、`empty-result`）在 `/polish*` 为 HTTP 200 但 `ok:false` | [HTTP 接口参考](API-Reference)；[index.js](https://github.com/lxy0714/dsh-prompt-polish/blob/main/index.js#L305-L479) |
| **安全边界** | 只把输入框草稿文本作为唯一 user message 发给所选模型（另有系统提示词、非空 `styleNote`、可选 `sessionId`）；不读附件/工作区/会话历史，不自动发送、不写会话历史。仅回环主机可访问，无独立 API Key/OAuth/CSRF token；本地配置明文保存，客户端诊断日志只写本机。采用 = `setDraft` 整段纯文本替换，可能影响 `@` 引用/附件绑定。模型输出与长度/语言等要求不保证遵守 | [安全与边界](Security-and-Boundaries)；[故障排查与 FAQ](Troubleshooting-and-FAQ)；[实战手册](Prompt-Playbook) 的安全提示 |
| **界面、双语文案与打包** | Client 通过 `conversation.input.right`（id `prompt-polish-button`，order 12）注入按钮、通过 `settings.section`（id `dsh-prompt-polish-settings`，order 62）注入设置页；界面文案内嵌 `client.js` 的 `S.zh` / `S.en`，按 DSH locale id 是否以 `en` 开头选择，其他回退中文。包声明 `type: module`、`private: true`、MIT；导出 index/client/locale/icon；`files` 含 4 张 `docs` 截图 | [架构说明](Architecture)；[界面文案与配置字段参考](UI-Strings-Reference)；[package.json](https://github.com/lxy0714/dsh-prompt-polish/blob/main/package.json) |

## 已知限制

以下汇总 [设计笔记](Design-Notes) 的「已知取舍与可改进项」与当前源码可核对的事实，均为 v1.0.0 现状；标明来源是为了避免把设计取舍误当成 bug，或把建议误当成已实现功能。

| 方面 | 当前现状（依据） | 影响 / 备注 | 参考 |
|---|---|---|---|
| **焦点管理** | 面板打开时代码没有把焦点移入对话框、没有焦点陷阱或关闭后焦点归还；`openPanel` 只计算锚点并发起生成，Tab 仍可走到背景页面 | 键盘用户需要多次 Tab 才能进入面板；属于可访问性缺口，不是视觉问题 | [设计笔记](Design-Notes) 的「已知取舍与可改进项」 |
| **ARIA 语义不完整** | 面板容器有 `role="dialog"` 与 `aria-label`（取 `panelTitle`）；「改动 / 结果 / 原文」是带 `data-on` 的普通按钮，没有 `tablist` / `tab` / `aria-selected` / `aria-controls` 关系；无 `aria-modal`。强度按钮有 `title` 与 `aria-label` 全称，关闭按钮用文字 `✕` 与 `title` | 屏幕阅读器能听出是对话框，但标签页角色、选中状态与模态关系表达不完整；未做过屏幕阅读器实测 | [设计笔记](Design-Notes)；[client.js](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L721-L757) |
| **锚点不实时跟随** | 浮层位置在 `openPanel()` 时用按钮 `getBoundingClientRect()` 计算一次 `right` / `bottom`，没有监听窗口 `resize` / `scroll` 或输入框移动；计算失败/无锚点时回退到 `right: 24px; bottom: 120px` | 调整窗口大小或输入框移动后浮层可能偏离按钮，需关闭再打开；极矮窗口下选项区与底栏占固定高度，正文可视区可能很小但可滚动 | [设计笔记](Design-Notes)；[client.js](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L1054-L1080) |
| **历史仅内存 5 条** | `HISTORY_MAX = 5`；历史存在 `ComposerPolish` 的 React state 中，纯文本摘要，没有持久化、搜索、逐条对比、收藏或导出；刷新/关闭页面即失。打开面板时的初始生成也算一条；三档对比只记一条（取首个成功档文本），`label` 字段会被写入记录但当前历史标签不展示它 | 无法回看较早版本或跨会话保留；重要内容需自行保存 | [功能指南](Feature-Guide) 的「历史」；[设计笔记](Design-Notes)；[client.js](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L996-L1002) |
| **无复制按钮** | 当前面板没有一键复制结果或历史条目的按钮/动作；只有采用、重跑、三档对比、历史写回与关闭等操作。尤其 `review` 返回审查报告、不适合直接采用时，用户只能自行阅读/手抄或先把报告采用进草稿再处理 | 这是已记录的 UX 可改进项；在补齐前，读 `review` 时请先记下要点再关闭，避免误采用覆盖原草稿 | [设计笔记](Design-Notes)；[故障排查与 FAQ](Troubleshooting-and-FAQ) 的 Q10；[实战手册](Prompt-Playbook) |
| **差异按行比较** | `diffLines(a, b)` 按行做 LCS，合并相邻同类型行；高亮是整行红底删除线 / 绿底新增。没有词级或字符级高亮、没有忽略空白选项。行数乘积 `n*m > 250000` 时放弃 LCS，直接整段删除 + 整段新增；任一侧为空有快速路径 | 整段重写或换行变化会显示为大片整行删除/新增；同一行改一个标点也按整行替换显示；大草稿的 diff 退化更粗，但不卡顿。diff 是文本比较不是语义评分 | [设计笔记](Design-Notes)；[架构说明](Architecture)；[client.js](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L328-L371) |
| **`locale/*.json` 元数据滞后** | 当前界面实际文案的 source of truth 是 `client.js` 的 `S.zh` / `S.en`。`locale/zh.json`、`locale/en.json` 仍写着早期三档措辞（如「轻量 / 标准 / 深度」、英文 `light / standard / deep`）和旧设置名（如「润色模型提供方」「润色模型」「润色强度」），不参与浮层/设置页渲染 | 只改 `locale/*.json` 不会改变界面文案；翻译者或排障者可能被旧元数据误导。详见 [界面文案与配置字段参考](UI-Strings-Reference) | [设计笔记](Design-Notes)；[locale/zh.json](https://github.com/lxy0714/dsh-prompt-polish/blob/main/locale/zh.json)；[locale/en.json](https://github.com/lxy0714/dsh-prompt-polish/blob/main/locale/en.json) |
| **无自动化测试套件** | `package.json` 没有 `scripts`、`dependencies`、`devDependencies`；仓库没有测试文件或 CI 配置。现有验证记录来自开发期间的 Host 进程内脚本、React 桩测试、diff 探针与真实界面走查，见 [开发与验证](Development-and-Testing) 的「发布前已验证内容」 | 不是可重复执行的 `npm test` / CI 门禁；后续改动需要人工回归，容易引入不易察觉的回归。社区贡献目前只能跑 `node --check` 加人工/自写测试 | [开发与验证](Development-and-Testing)；[package.json](https://github.com/lxy0714/dsh-prompt-polish/blob/main/package.json) |
| **实测兼容范围窄** | README 与本 Wiki 只声明在 DSH `0.3.0-rc.1` 桌面端实测通过；真实界面验证使用的是 `dp / deepseek-v4.1-flash`。其他 DSH 版本、其他提供方/模型、其他操作系统或屏幕阅读器未验证 | DSH 内部插槽、Client 模块加载器或 LLM 流式 chunk 形状若变化，插件可能挂载失败或需要适配；换模型后改写风格与是否遵守要求可能变化 | [安装与升级](Installation-and-Upgrade)；[开发与验证](Development-and-Testing)；[安全与边界](Security-and-Boundaries) |
| **输出约束只是提示词要求** | 强度与玩法都是系统提示词里的自然语言要求，Host 没有对输出做长度、语言、格式、事实或代码保真的程序校验/后处理；只在流结束后 `trim()`，空文本归为 `empty-result` | `concise` 的 ≤ 原文 2/3、`translate` 的只出英文、`steps` 的单动作、`clarify` 的不编造或「待确认：」格式都可能不被完全遵守；采用前必须人工核对 | [安全与边界](Security-and-Boundaries)；[实战手册](Prompt-Playbook) |
| **写盘失败可能静默 / `showCost` 无开关** | `POST /config` 在调用 `writeStored(next)` 前就更新内存 `current`，而 `writeStored` 返回 `false` 时 handler 仍返回 `ok:true` 与「已保存」；磁盘只读/满等情况下重启后可能回到旧值。`showCost` 会被归一化并持久化，但当前设置页没有对应开关，面板也未按它隐藏用量。另有边角差异：Host 对传入布尔字段用 `!!` 强制转换（如字符串 `"false"` 为真），客户端 `normalizeConfig` 以 `!== false` 判真 | 若「已保存」后重开丢失，检查 `$DSH_HOME` 目录写权限/磁盘；不要手改 JSON 成非布尔值。`showCost` 目前只是保留字段，改它不会改变界面行为 | [HTTP 接口参考](API-Reference)；[设置与模型](Settings-and-Models)；[故障排查与 FAQ](Troubleshooting-and-FAQ) |
| **超时取消的边界** | 客户端 `post()` 用 `AbortController` 在 180 秒（单次）/300 秒（三档）后中止 `fetch`，把 `AbortError` 映射为 `timeout`。Host 的 `runOne` 签名接受 `signal`，但 HTTP handler 调用 `runOne` 时没有传入外部 signal；`/polish*` 也没有从请求接入取消通道 | 界面报超时并允许重试；但上游 LLM 流是否随浏览器断开而停止取决于 DSH 运行时/适配器，不能假定一定已取消或未计费。重试/重跑是新调用 | [架构说明](Architecture)；[HTTP 接口参考](API-Reference)；[client.js](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L265-L288) |
| **英文界面与文案细节未完全统一** | 三档标签来自 Host `BATCH_SPECS[].label` 的固定中文「保守 / 标准 / 激进」，英文界面下方案标签仍显示中文；`errorText` 与服务保存/读取失败状态在两种 locale 下都用硬编码全角冒号 `：` 拼接错误消息；`S.zh` / `S.en` 各自把 5 个强度与 6 个玩法标签重复写了两遍（值相同，后者生效）；另有 7 个当前未被引用的文案键 | 英文界面存在中英混排与标点不统一；改文案时若只改重复键的第一份不会生效；删改未引用键前需确认是否计划启用。详见 [界面文案与配置字段参考](UI-Strings-Reference) | [界面文案与配置字段参考](UI-Strings-Reference)；[client.js](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L33-L227)；[index.js](https://github.com/lxy0714/dsh-prompt-polish/blob/main/index.js#L69-L73) |

补充：模型目录不可用时，面板的 `GET /models` 失败会被静默忽略（模型下拉保持不可用/为空），设置页则会显示「没有可用模型」提示；这类空态与会话/页面状态相关，排障见 [故障排查与 FAQ](Troubleshooting-and-FAQ)。所有「未验证」项都请当作未知，而不是通过。

## 后续可改进方向（建议，尚未实现）

> **以下全部是建议，不是已实现功能，也不是维护者承诺或排期。** 优先级（高 / 中 / 低）只是本页基于现状的成本—收益判断，不是仓库中的计划文件；实际是否做、何时做、做成什么样，以维护者在 Issues 中的决定为准。任何一条都不应被写成 v1.0.0 的现有能力。

### 体验（UX 与可访问性）

| 优先级 | 建议方向 | 为什么值得优先 / 需要注意 |
|---|---|---|
| **高** | 补齐面板焦点管理：打开时聚焦面板或首个可操作项、约束焦点留在面板内、关闭/Esc/采用后把焦点还给「润色」按钮；同步补全 `tablist` / `tab` / `aria-selected` / `aria-controls`、`aria-modal` 等语义并做键盘与屏幕阅读器走查 | 直接决定键盘与读屏用户能否顺畅使用预览式核心流程；改动集中在 `client.js`，可先写组件测试再人工验收。当前已明确记录为缺口 |
| **高** | 增加「复制结果 / 复制历史条目」按钮（含清晰的复制成功反馈），让 `review` 审查报告可以带走而不必采用覆盖草稿；可一并提供从历史写回前确认或与当前草稿对比 | 收益高、实现相对局部；直接缓解「无复制按钮」导致的误采用风险与手动抄写成本。需要注意仅操作本地文本，不改变现有采用/撤销链语义 |
| **中** | 锚点跟随：监听窗口 `resize`、滚动、布局变化（如 `ResizeObserver` / 重新测量按钮）更新浮层位置；为极窄/极矮视口折叠选项区或改成可展开抽屉 | 减少缩放/移动后浮层漂移与正文区过小的问题；需要处理滚动性能与边缘位置夹取，并回归明暗主题和窄窗口 |
| **中** | 改进历史与对比体验：可选历史搜索/收藏/逐条与当前草稿对比；词级或字符级 diff、忽略空白选项、长文本折叠或并排视图 | 多轮重跑和长提示词审阅的核心痛点；但复杂度和 UI 密度会增加，需先定「默认简洁、按需展开」的交互。若做持久化，建议默认关闭并明确隐私提示 |
| **低** | 收敛字段与界面一致性：为 `showCost` 提供真实开关或移除/标记废弃；统一 `S.zh` / `S.en` 重复键与未引用键 | 降低维护与配置困惑；不影响主流程，适合随其他改动顺手清理，并配合单元测试防回归 |

### 可靠性

| 优先级 | 建议方向 | 为什么值得优先 / 需要注意 |
|---|---|---|
| **高** | 显式处理配置写盘失败：Host 把 `writeStored` 的结果反映到响应（或至少返回可识别状态），客户端显示真正的保存失败并允许重试，避免「已保存」但重开丢失 | 直接影响用户对设置是否生效的信任；现有 [故障排查与 FAQ](Troubleshooting-and-FAQ) 已把它列为可能情况。涉及响应语义时需同步更新 API 文档与测试 |
| **高** | 打通取消/超时：核对 DSH LLM 适配器的 `AbortSignal` 支持，把请求断开/取消信号传到 Host 的 `runOne` 与 `ctx.llm.stream`，并明确取消后用量与错误码语义 | 目前客户端超时只是中止 `fetch`，上游可能继续消耗；对慢模型与三档对比尤其重要。需要真实运行时验证，不可仅凭接口签名假定已支持 |
| **中** | 完善加载与失败反馈：面板模型目录加载失败时给出可见错误与重试入口（而非静默空下拉）；区分模型目录为空、请求失败与未选模型；三档部分失败时在方案标签之外给出更明确的计费/耗时汇总 | 减少「下拉为什么是空的」「为什么点了没反应」的排障成本；涉及新增提示文案与空态设计，需同步 zh/en 并控制面板密度 |
| **中** | 为输出硬约束增加**只提醒不篡改**的自检或提示（例如疑似未达目标长度、含中文残留的翻译、缺少步骤结构时提示人工核对，而不是静默拒绝/改写模型输出） | 自然语言要求无法保证遵守，轻量提醒可降低误采用；但误报、额外实现复杂度与「看起来像保证」的风险需评估，必要时保持可关闭 |
| **低** | 统一配置归一化边界（Host `!!` 与客户端 `!== false` 对齐、明确 `styleNote` 截断提示）；在模型列表/保存失败路径补更一致的测试 | 属于边角一致性；有测试护栏后再动风险更低 |

### 工程化

| 优先级 | 建议方向 | 为什么值得优先 / 需要注意 |
|---|---|---|
| **高** | 在仓库内加入可重复运行的自动化测试（可用 Node 内置测试运行器保持零运行时第三方依赖）：覆盖 `normConfig`、`resolveRoute`、`runOne` 的流解析与失败映射、HTTP 路由校验/错误码（伪 LLM 注入）、`diffLines`、`errorText`、`pickUsage`、客户端纯配置归一化等；在 `package.json` 增加 `scripts` | 当前验证是开发期一次性脚本与人工走查，不在仓库、不能一键复跑；先有测试才能安全做上述重构。保持 Host 零第三方运行时依赖的约束 |
| **高** | 建立持续集成（如 GitHub Actions）：每次推送/PR 跑 `node --check`、自动化测试、`npm pack --dry-run` 并断言包内容/文件数不意外膨胀；发布流程复用同一套检查 | 把「发布前已验证」变成可复现门禁，减少手工遗漏；需注意 CI 中不接触用户 profile/密钥，也不自动发布未经确认的版本 |
| **中** | 为界面补组件/端到端回归与截图基线（选择独立测试环境/profile；覆盖默认改动视图、结果/原文、错误条、三档部分失败、历史、设置保存、明暗主题与窄视口） | 预览面板与状态机是产品核心，目前只有人工截图记录；测试环境若依赖 DSH 运行时，搭建成本较高，可先做可独立测试的纯组件层 |
| **中** | 把纯逻辑从 `client.js` 大对象中拆出可测试模块或至少暴露测试入口；用脚本生成 TGZ 与 `SHA256SUMS.txt` 并校验 Release 附件；考虑在仓库内维护 `CHANGELOG.md` 或规范 Release notes | 降低单文件维护、重复文案与手工发布出错的风险；拆分需确认仍兼容 DSH 的 Client 模块加载方式，不能破坏无构建安装体验 |
| **低** | 评估静态类型/接口检查（如可选 JSDoc + `tsc --checkJs` 或等价检查，不引入运行时依赖） | 有助于长期维护，但会新增工具链与配置成本；在测试与 CI 建立后再考虑更稳妥 |

### 国际化

| 优先级 | 建议方向 | 为什么值得优先 / 需要注意 |
|---|---|---|
| **高** | 统一文案源：让 `S.zh` / `S.en` 与 `locale/zh.json` / `locale/en.json` 同步（单一来源生成或至少加一致性检查）；去掉 S 对象里重复的强度/玩法键，清理或正式启用当前未引用的键；把这段决定写进贡献指南 | `locale/*.json` 仍停留在早期三档措辞，已出现用户/翻译者被旧元数据误导的风险；重复键会导致只改一份不生效。先统一来源是后续本地化的基础，改动需同时回归中英文与设置页/面板 |
| **中** | 收尾英文界面：三档标签由 Host 中文 `label` 改为稳定 id（如 `conservative` / `standard` / `aggressive`）加客户端本地化映射，或 Host 返回可本地化的 label key；英文状态文案的错误拼接统一用合适标点（避免硬编码全角冒号）；通读 `S.en` 术语与按钮宽度 | 目前英文环境仍会看到「保守 / 标准 / 激进」与中文风格标点，影响一致性；改 Host 返回结构时要兼容客户端对 `v.label` 的使用并补测试 |
| **中** | 明确并改善输出语言策略：当前 `index.js` 的系统提示词以中文书写，除 `translate` 明确要求英文外，其余主要期望中文输出；可评估是否需要输出语言选项、英文系统提示词或多语言版本，并做跨语言效果验证 | 只做界面翻译不等于完整国际化；不同语言下长度、术语与格式约束可能需要不同写法。任何调整都应同步文档、提示词与测试，避免仅凭直觉改核心提示词 |
| **低** | 按真实需求新增更多界面语言与本地化贡献指引（术语表、截图/宽度检查清单、locale 回归用例）；在此之前维持「非 `en` 回退 `zh`」的现状说明 | 目前只有中/英两套内嵌文案，没有数据表明需要更多语种；在统一来源与英文收尾之后再做更划算，也便于社区贡献 |

### 一份仅供讨论的设想路线图

> **⚠️ 以下是设想，不是发布计划。** 仓库目前只有 `v1.0.0`；下表列出的 `v1.0.x`、`v1.1`、`v1.2` 等名称**没有对应的 tag、分支、里程碑或承诺**，仅用于把上面的建议按依赖关系排个讨论顺序。任何项目都可能延后、拆出、合并或不做；请勿把它们当作可下载版本、时间表或既有功能。

| 设想版本（均无对应 tag） | 若推进的主题 | 候选内容（全部尚未实现，均为建议） | 进入前提 |
|---|---|---|---|
| **v1.0.x（设想）** | 可回归的基础 | 自动化单测 + `package.json` 脚本 + CI；清理重复/未引用文案键并明确 `locale/*.json` 的关系；补写贡献与发布检查清单 | 维护者愿意先投入测试与文档基础；不改变现有用户可见行为；测试在本地与 CI 可稳定通过 |
| **v1.1（设想）** | 审阅体验与可访问性 | 复制按钮/历史复制、焦点管理与 ARIA 完善、锚点跟随与极矮视口布局、三档标签与英文标点收尾 | 设计与键盘/读屏/窄窗口人工验收通过；改动仍保持零构建、无新增运行时依赖，并补对应组件测试 |
| **v1.2（设想）** | 可靠、可回溯 | 写盘失败显式反馈、取消信号透传、模型目录加载失败可重试、可选的词级 diff / 历史搜索或本地收藏（隐私默认优先）、可选的输出约束人工提醒 | DSH 取消语义已核实；协议/配置变更向后兼容并有测试；若涉及持久化历史需先做隐私评估与开关设计 |
| **更远（不指定版本号）** | 国际化与兼容性 | 系统提示词/输出语言策略、多语种界面与本地化流程、更多 DSH 版本与模型/提供方的兼容验证矩阵 | 有明确需求与维护资源；具备可复现测试环境与跨版本验证方案；不会把未验证范围写成兼容承诺 |

## 如何参与

### 反馈问题

- 到仓库 [Issues](https://github.com/lxy0714/dsh-prompt-polish/issues) 反馈。建议附上：**插件版本**（当前 `v1.0.0`）、**DSH 版本**（已实测 `0.3.0-rc.1`）与操作系统、使用的是默认/固定/面板手选的模型路由（可只写提供方或模型类型，不必泄露账号）、最小复现步骤、期望与实际结果、面板上的错误原文/错误码，以及已脱敏的本机 `client.log` 片段。
- **不要上传**：访问令牌、API Key、整个 profile、会话原文、私人或客户草稿、未经脱敏的 `storages/dsh-prompt-polish.json`（其中可能含你的长期偏好）。分享日志前先检查并脱敏；更多排障信息见 [故障排查与 FAQ](Troubleshooting-and-FAQ)。
- 如果遇到的是某个建议/设想路线图里的能力缺失：请在 Issue 中说明你的使用场景与期望，而不要把它描述成已承诺功能或已有版本。

### 贡献代码前先读开发与验证

- 必读 [开发与验证](Development-and-Testing)：仓库结构、文件职责（`index.js` 为 Host、`client.js` 为 Client）、本地检查方式（`node --check index.js`、`node --check client.js`；**无需 `npm install`、无构建步骤**）、现有验证记录与发布流程都在那里。
- 这是一个 MIT 许可的小体量纯 JS 插件：无第三方运行时依赖、无编译；提交前请先自行做语法检查与针对改动的手工/自写测试，并在变更说明里如实写清验证过的 DSH 版本、模型、界面路径与未验证范围；不要提交 `dist/`、`*.tgz`、个人配置或日志。
- 改文案/本地化前读 [界面文案与配置字段参考](UI-Strings-Reference)；改玩法/强度/路由前读 [架构说明](Architecture) 与 [HTTP 接口参考](API-Reference)；发布 TGZ 与 Release 的维护步骤见 [开发与验证](Development-and-Testing) 的「发布一个新版本」。

## 延伸阅读

- [安装与升级](Installation-and-Upgrade) —— Release 附件、校验、启用确认、升级/卸载
- [开发与验证](Development-and-Testing) —— 仓库结构、验证记录、贡献与发布流程
- [设计笔记](Design-Notes) —— 设计取舍与已知限制的原始记录
- [架构说明](Architecture) / [HTTP 接口参考](API-Reference) —— 实现与接口细节
- [界面文案与配置字段参考](UI-Strings-Reference) —— 文案、配置、错误码速查
- [实战手册](Prompt-Playbook) —— 怎么实际把草稿润成好提示词
- [故障排查与 FAQ](Troubleshooting-and-FAQ) —— 按界面现象定位问题与错误对照
