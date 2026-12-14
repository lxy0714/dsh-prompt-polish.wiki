# 开发与验证

本页面向想读代码、改行为或发布新版本的维护者。先说清现状：**这是一个小体量、零构建、无第三方运行时依赖的纯 JS 插件；仓库目前没有内置自动化测试脚本**，发布验证主要依靠语法检查、Host 级测试脚本与真实 DSH 界面走查。

## 本地获取与目录

```sh
git clone https://github.com/lxy0714/dsh-prompt-polish.git
cd dsh-prompt-polish
node --check index.js
node --check client.js
```

- 需要 Node（开发机用较新版本即可；包声明 `engines.node >=24.9.0`）。
- **没有 `npm install` 必要**：`package.json` 没有 `dependencies` / `devDependencies`，也没有 `scripts` 和构建配置。
- 日常调试通常是把本目录安装/链接进一个隔离 DSH profile，重启或刷新 DSH 后测试界面。请不要拿真实 profile 做破坏性测试；先备份配置。

## 文件速查

| 想改什么 | 改哪里 |
|---|---|
| 强度档位、各档提示词、最大 token | `index.js`：`STRENGTHS`、`STRENGTH_PROMPTS`、`runOne` 的 `maxTokens` |
| 玩法与附加要求 | `index.js`：`MODES`、`MODE_PROMPTS`；客户端 `client.js` 的 `MODES` 与 `MODE_LABEL_KEY`、`S.zh/en` |
| 三档对比的档位/标签 | `index.js`：`BATCH_SPECS`（id、强度与标签）；界面按返回的 `variants` 动态展示 |
| 配置默认值/字段 | `index.js`：`DEFAULTS`、`normConfig`；设置页 `client.js` 的 `normalizeConfig`、`makeSettings` |
| 模型路由优先级 | `index.js`：`defaultRoute`、`resolveRoute` |
| HTTP 路由、校验、错误码 | `index.js`：`handler` 及各 helper |
| 工具栏按钮与浮层交互 | `client.js`：`makeComposer` → `ComposerPolish`、`PolishPanel`、`PanelContent` |
| 设置页 | `client.js`：`makeSettings` → `SettingsPage` |
| 界面文案（中/英） | `client.js`：`S.zh`、`S.en`（当前界面实际使用源） |
| 样式 | `client.js`：`const css = \`...\``；`ensureStyle()` 注入；改完可只刷新页面 |
| 插件元数据/包导出 | `package.json`、`cordis.patch.yml`、`locale/*.json`（元数据） |

> 界面文案的 source of truth 是 `client.js` 里的 `S`；`locale/zh.json`、`locale/en.json` 目前只提供包级标题/描述与早期文案，仍写着“轻量/标准/深度”三档旧措辞，**不会**覆盖浮层里的五档标签。若要做完整的本地化重构，建议把二者统一。

## 修改指南

### 新增/调整一个强度

1. 在 `STRENGTHS` 数组加 id（顺序即界面 1–5 的顺序）。
2. 在 `STRENGTH_PROMPTS` 写该档系统提示词（要求：直接输出正文、不要解释）。
3. `runOne` 的 `maxTokens` 判断里按需要提高上限（当前只有 `exhaustive` 6000）。
4. `client.js`：`STRENGTHS` 同步顺序；`STRENGTH_LABEL_KEY` 加映射；`S.zh` / `S.en` 加 `sXxx` 标签文案与设置项下拉显示。
5. 由于界面用数字 `1..N` 渲染分段按钮，数字自动适配；右侧档位名来自文案。
6. `normConfig`/`normalizeConfig` 的枚举校验会自动包含新 id；旧的已存配置若含未知值会回退 `standard`。

### 新增一个玩法

1. `index.js`：`MODES` 加 id；`MODE_PROMPTS` 加附加要求（空字符串表示仅按强度）。
2. `client.js`：`MODES` 同步；`MODE_LABEL_KEY` 映射；`S.zh`/`S.en` 加 `modeXxx` 文案。
3. 若该玩法返回的是报告/清单而非提示词，考虑在界面提示不要直接采用（参考 `review` 的注意事项）；必要时调整 `maxTokens` 条件。

### 改模型行为

- `index.js` 是唯一与 DSH LLM 服务交互的地方；Client 只调用本地 `/models`、`/polish`、`/polish/batch`。
- 不要假设所有适配器的 usage 字段一致；继续使用 `pickUsage` 只收有限数值。
- 若增加新的 per-request 字段，要同时更新 `routePayload()`（Client）与 Host 归一化/校验。

### 改界面

- 样式都在 `client.js` 的模板字符串里，注意反引号/`${}` 转义；类名保持 `dshpp-` 前缀避免污染宿主。
- 面板通过 Portal 渲染到 `document.body`；若改成别的定位方式，保留 `TopPortal` 的失败回退（`react-dom` 不可用时内联渲染），并确保 `PanelBoundary` 仍能兜底。
- `h()` 是受保护的 `React.createElement` 包装：不要把条件表达式的结果或 React 元素当成组件类型传给 `h(type, ...)`；条件子节点用 `cond ? h(...) : null`。
- 改完先在明暗两套 DSH 主题下检查对比度与溢出；再测窄窗口与长文本滚动。

## 发布前已验证内容（v1.0.0 实测记录）

以下是 v1.0.0 发布前做过的验证，属于发布验证而非仓库内置测试套件：

| 层面 | 验证项 | 结果 |
|---|---|---|
| Host 路由（进程内 handler + 伪 LLM） | `/config` 默认值、强度 5/5、玩法 6/6、非法值钳制 `standard/polish` | 通过 |
| Host 路由 | 空文本 → 400 `empty-input`；未知路径 → 404；非回环 Host → 403；缺 LLM 服务 → 503（已修复为正确错误而非崩溃） | 通过 |
| Host → LLM | 5 个强度生成的 system prompt 互不相同；6 个玩法附加要求互不相同；`exhaustive` 与 `steps` 的 `maxTokens` 为 6000；`styleNote` 进入 system prompt；`sessionId` 透传 | 通过 |
| Host → LLM | `/polish` 返回 text、usage、elapsedMs、provider、model、strength、mode；`/polish/batch` 顺序返回三档 variants；全部失败归一为 `empty-result` | 通过 |
| Client 逻辑（React 桩） | 打开面板、首次生成、采用更新草稿、撤销/恢复显示、三档切换、历史上限 5 与恢复、强度/玩法切换、恢复历史 | 通过 |
| Diff | LCS 无损输出两侧文本；纯新增/纯删除/空原文/相等文本；900 行仍快速返回 | 通过 |
| 真实 DSH `0.3.0-rc.1` 界面 | 输入「帮我写一个登录页，要有邮箱校验和记住我」→ 点「✦ 润色」→ 改动对比（含增删高亮）→ 点「结果」标签 → 点「生成三档对比」出现保守/标准/激进 → 点「采用」写回草稿并出现撤销/重新润色 | 通过 |
| 发布与安装 | `npm pack` 生成 13 文件 TGZ（528,090 字节）；SHA-256 写入附件；Release 页 HTML 列出两个附件；TGZ 安装与 `github:...#v1.0.0` 安装在隔离 profile 成功 | 通过 |
| 未覆盖 | 非 `0.3.0-rc.1` DSH 版本、其他提供方/模型、所有边界组合的自动化回归、长时压力、屏幕阅读器实测 | 未验证 |

> 这些验证是开发期间的一次性探针/人工走查，不在仓库里；不要把它们当成 `npm test` 可复现的 CI 结果。后续贡献建议补上可重复的自动化测试。

## 发布一个新版本（维护者流程）

1. **更新版本号**：修改 `package.json` 的 `version`（如 `1.0.1` / `1.1.0`）；需要时更新 `README.md` 的版本引用、发布说明与截图；`CHANGELOG` 目前没有单独文件，可在 Release notes 记录。
2. **跑语法与人工检查**：

   ```sh
   node --check index.js
   node --check client.js
   ```

   用隔离 profile 安装本地目录，按上面的验证矩阵至少回归：安装启用、单次润色、强度/玩法、三档、采用、撤销/恢复、设置保存。
3. **提交并打标签**：

   ```sh
   git add -A
   git commit -m "Release x.y.z: ..."
   git tag -a vX.Y.Z -m "Release dsh-prompt-polish vX.Y.Z"
   git push origin main
   git push origin vX.Y.Z
   ```

4. **构建 TGZ 与校验文件**：

   ```sh
   npm pack --pack-destination ./dist
   # 生成 dist/dsh-prompt-polish-X.Y.Z.tgz
   ```

   计算 SHA-256 并写入 `SHA256SUMS.txt`（两空格分隔文件名）。Windows PowerShell 示例：

   ```powershell
   $h = (Get-FileHash .\dist\dsh-prompt-polish-X.Y.Z.tgz -Algorithm SHA256).Hash.ToLower()
   "$h  dsh-prompt-polish-X.Y.Z.tgz" | Set-Content .\dist\SHA256SUMS.txt -Encoding ascii
   ```

5. **创建 GitHub Release 并上传附件**：

   ```sh
   gh release create vX.Y.Z .\dist\dsh-prompt-polish-X.Y.Z.tgz .\dist\SHA256SUMS.txt `
     --repo lxy0714/dsh-prompt-polish `
     --title "提示词润色 / Prompt polish vX.Y.Z" `
     --notes-file .\dist\notes.md --verify-tag
   ```

   Release notes 至少包含：本版变更、兼容的 DSH 版本、安装两种命令、TGZ 校验值。发布后核对 Release 页面附件与 README 安装链接/版本是否同步。
6. **不要**把 `dist/`、`*.tgz` 提交进仓库（`.gitignore` 已忽略 `*.tgz`/`*.zip` 等）；也不要把个人配置或日志加进去。

## 代码风格与约定

- Host 是 ESM（`import fs/path/os`）；Client 是 DSH 模块加载器工厂，非独立 npm 包。
- 不引入第三方运行时依赖；不依赖构建工具；新增逻辑优先用标准 Web/Node API。
- 诊断日志不输出草稿正文；`reportError` 仅发本地 `/log`，不要加远程遥测。
- 修 UI 时保持真实界面验证并更新 `docs/images/` 截图与 README「实测图片」章节（若界面发生可见变化）。
- 尊重参考仓库的提交风格：英文、描述动作、正文说明验证边界；不夸大未测范围。
