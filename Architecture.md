# 架构说明

提示词润色是一个**两半式 DSH bundle**：Host 端在 Node 侧注册同源 HTTP 路由并调用 DSH 的 LLM 服务；Client 端在 Web 界面注入一个工具栏按钮与设置页。两半通过 `/_dsh/prompt-polish/*` 通信，不共享进程内对象。

## 总览

```text
┌──────────────────────── DSH Web 界面（浏览器/Electron 渲染层）────────────────────────┐
│                                                                                        │
│  conversation.input.right 插槽                         settings.section 插槽            │
│  ┌──────────────────────────────┐                     ┌──────────────────────────────┐ │
│  │ ComposerPolish               │                     │ SettingsPage                 │ │
│  │  • ✦ 润色 / 重新润色按钮      │                     │  • 启用 / 跟随默认 / 固定模型 │ │
│  │  • 撤销 / 恢复                │                     │  • 默认强度 / 玩法 / 长期偏好 │ │
│  │  • PolishPanel (Portal→body) │                     │  • 变更即 PATCH 配置          │ │
│  └──────────────┬───────────────┘                     └──────────────┬───────────────┘ │
│                 │ fetch(JSON, same-origin)                           │ fetch            │
└─────────────────┼───────────────────────────────────────────────────┼──────────────────┘
                  ▼                                                   ▼
┌──────────────────────────────────── DSH Host（Node）────────────────────────────────────┐
│  index.js  apply(ctx, config)                                                            │
│    ctx.effect → ctx.webServer.register({kind:'prefix', path:'/_dsh/prompt-polish'})      │
│    handler：isAllowed → 路由分发 → getConfig/saveConfig → resolveRoute → runOne           │
│       ├─ ctx.get('llm').stream({provider, model, system, messages, maxTokens, ...})     │
│       ├─ ctx.get('agentDefaultModel').currentSelection()   （跟随默认模型时）              │
│       └─ 原子读写 $DSH_HOME/storages/dsh-prompt-polish.json                              │
│    日志：追加 $DSH_HOME/logs/dsh-prompt-polish/client.log                                 │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

## 仓库文件职责

| 文件 | 角色 | 要点 |
|---|---|---|
| `index.js` | Host 代码（ESM） | 仅导入 `node:fs`、`node:path`、`node:os`；导出 `name`、`inject=['webServer']`、`apply(ctx, config)` |
| `client.js` | Client 代码（UMD 风格） | `window.__ModuleLoader__.load({ id:'dsh-prompt-polish', factory(require){...} })`；`require('react')`；可选 `react-dom` 做 Portal |
| `package.json` | 包清单 | `type: module`、`private: true`、`license: MIT`、`exports` 指向 index/client/locale/icon；`dsh.bundle.patch` 与 `dsh.client` 声明 |
| `cordis.patch.yml` | bundle 挂载补丁 | `insert` 一条 id/name 均为 `dsh-prompt-polish` 的 Host 行，初始 `enabled: true, provider:'', model:'', strength:'standard'` |
| `locale/zh.json`、`locale/en.json` | 包元数据 | 标题、描述、部分早期文案；当前界面完整文案实际内嵌在 `client.js` 的 `S.zh` / `S.en` |
| `icon.svg` | 图标 | 通过包 `exports["./icon"]` 暴露 |
| `docs/images/*.png` | 实测截图 | 4 张，README 引用；TGZ 包也包含（`package.json.files` 含 `docs`） |
| `README.md`、`LICENSE`、`.gitignore` | 仓库文档与元文件 | README 末尾为「实测图片」章节；MIT 许可证；忽略依赖/缓存/密钥等 |

## Host 端（`index.js`）

### 插件入口

```js
export const name = 'dsh-prompt-polish';
export const inject = ['webServer'];
export function apply(ctx, config = {}) { ... }
```

- 初始配置：`normConfig(config, DEFAULTS)`，再与磁盘已存配置合并归一化。
- 通过 `ctx.effect(() => ctx.webServer.register({kind:'prefix', path:ROUTE_PREFIX, handler}), '...routes')` 注册路由，卸载插件时由 Cordis 自动清理。
- `ctx.get('llm')` 取 LLM 服务；`ctx.get('agentDefaultModel')` 取默认模型选择器。取不到时对应路径返回明确错误，而不是崩溃。

### 模块内职责划分

| 函数/常量 | 作用 |
|---|---|
| `DEFAULTS`、`STRENGTHS`、`MODES`、`STRENGTH_PROMPTS`、`MODE_PROMPTS`、`BATCH_SPECS` | 配置默认值、枚举、各档系统提示词、三档方案定义 |
| `normalizeChoice` / `normConfig` | 将外部输入钳制到合法枚举与类型；`styleNote` 截 500 字符；布尔归一 |
| `storageFile` / `logFile` | 根据 `DSH_HOME`（缺省 `~/.dsh`）定位配置与客户端日志 |
| `readStored` / `writeStored` | 读 JSON；写时先写 `.tmp` 再 `rename` 原子替换；异常返回空对象/false，不让日志或磁盘问题打断请求 |
| `pickUsage` | 只收集 usage 对象里有限的 number 字段，兼容不同适配器命名 |
| `defaultRoute` / `resolveRoute` | 实现模型路由优先级（浮层手选 > 跟随默认 > 固定 > 默认兜底） |
| `buildSystem(strength, mode)` | 拼装基础强度提示词 + 玩法附加要求 + 长期偏好 + 引导语。读取的是模块闭包里的 `current.styleNote` |
| `runOne` | 调 `llm.stream(...)`，遍历 chunk：`text-delta` 累加、`usage` 记录、`finish` 捕获 error/aborted；返回 `{text,usage,failure,elapsedMs}` |
| `isLoopbackHost` / `isAllowed` | 只放行回环 Host（127.0.0.1 / localhost / [::1]），若带 Origin 则必须与 Host 同源 |
| `readJsonBody` / `writeJson` | 请求体读取（默认上限 256 KiB，超出 413；坏 JSON 400）；所有响应 JSON + `no-store` |
| `handler` | 路由分发与统一错误封装 |

### 调用 LLM 的真实形状

```js
const stream = llm.stream({
  provider,
  model,
  system: buildSystem(strength, mode),
  messages: [{ role: 'user', content: [{ type: 'text', text }] }],
  maxTokens: (strength === 'exhaustive' || mode === 'steps') ? 6000 : 4096,
  ...(sessionId ? { sessionId } : {}),
  ...(signal ? { signal } : {}),
});
for await (const chunk of stream) {
  // chunk.type === 'text-delta' → chunk.text
  // chunk.type === 'usage'      → chunk.usage
  // chunk.type === 'finish'     → chunk.reason.kind === 'error' | 'aborted' | 正常
}
```

- `sessionId` 由客户端从当前会话传入；Host 原样透传给 LLM 服务（若提供），便于适配器做会话关联。`signal` 参数在 `runOne` 签名中支持，但当前 HTTP 路径没有从请求接入外部 AbortSignal。
- 失败判定：`finish.reason.kind === 'error'` 取 `reason.failure.code/message`；`aborted` 映射为 `{code:'aborted'}`；输出经 `trim()` 后为空则返回 `empty-result`。
- `elapsedMs` 用 `Date.now()` 量整个流消费时长。

### 三档对比的执行策略

`POST /polish/batch` 对 `BATCH_SPECS` 顺序 `for...of` 执行 `runOne`：

- 每档独立 `try/catch`，失败也生成一个 `variants` 条目（带 `error` 字段），不中断后续档位；
- 只要至少一档 `text` 非空就整体返回 `ok:true`，`value` 包含全部 `variants` 与路由/玩法信息；
- 注释说明顺序调用的原因：同一路由上三次并发容易触发限流，而且调用方是逐步展示的。

## Client 端（`client.js`）

### 模块加载与导出

文件首行即 `window.__ModuleLoader__.load({ id: 'dsh-prompt-polish', factory(require) { ... } })`，factory 返回 `{ inject:['slots'], apply(ctx) }`。内部按职责分为：

| 区块 | 关键内容 |
|---|---|
| 常量与文案 | `API`、枚举、`TIMEOUT_MS=180000`、`BATCH_TIMEOUT_MS=300000`、`HISTORY_MAX=5`、`S.zh` / `S.en` |
| API 封装 | `api()`、`getConfig`、`saveConfig`、`getModels`、`polish`、`polishBatch`；`post` 用 `AbortController` 做超时中止；错误对象带 `.code` |
| 共享配置 | `sharedConfig`、`configSubs`、`publishConfig`、`useSharedConfig`：设置页保存后按钮同步更新，不必刷新 |
| 文本比较 | `diffLines(a,b)`：按行 LCS，合并相邻同类型；空侧快速返回删/增；`n*m > 250000` 时放弃 LCS 直接全文删+增防卡顿 |
| Portal 与样式 | `getReactDom()`、`ensureStyle()` 注入 `<style id="dsh-prompt-polish-css">`；`css` 使用宿主的 `--dsw-*` 变量；插件卸载 effect 移除 style |
| 诊断 | `reportError(where, err)` POST 到 `/log`；注册 `error` / `unhandledrejection` 监听，仅匹配本插件相关文本时上报；初始化一次 `probe` 记录插槽能力（不含草稿正文，仅长度与键名） |
| 错误边界 | `PanelBoundary`（若 React.Component 存在）：捕获面板子树渲染异常，显示新样式错误面板并提供关闭，防止整个输入框控件被 React 卸载 |
| 展示组件 | `PanelBoundary`、`formatUsage`、`PanelContent`、`PolishPanel`、`Sparkle`/`Spinner` 等图标 |
| 组合控件 | `makeComposer(getStrings)` → `ComposerPolish`；`makeSettings(getStrings)` → `SettingsPage` |
| 插件入口 | `apply(ctx)`：注入全局样式、预热配置、注册两个插槽 |

### React 状态与关键 refs（ComposerPolish）

- `draft = props.useInput(s => s?.draft || '')`；`inputActions.setDraft` 是唯一写回通道。
- 本地 `useState`：`busy`、`batchBusy`、`err`、`open`、`original`、`result`、`view`（`diff|result|original`）、`diffMode`、`mode`、`strength`、`selectedModel`、`modelOptions`、`usage`、`elapsedMs`、`variants`、`selectedVariant`、`history`、`anchor`。
- `sourceRef`：打开面板时的草稿快照；`btnRef`：用于读取按钮矩形计算锚点；`chainRef = {original,result}`：撤销/恢复链；`probedRef`：只上报一次插槽自检。
- `showingResult = draft === chainRef.current?.result`，`showingOriginal = draft === chainRef.current?.original`，决定主按钮是否显示「重新润色」以及显示撤销还是恢复。
- 关键函数：`run({source})` 单次；`runBatch()` 三档；`openPanel()` 设快照/清空/测量锚点/发起首次生成；`apply()` 写回并关面板；`retry()` 用 `sourceRef` 重跑；`selectVariant(v)` 切换方案；`restoreHistory(item)` 写回历史版；`doUndo()` / `doRedo()`；`close()`。
- 快捷键 effect 监听 `window.keydown`，在 `open` 时挂载：Esc 关闭；Ctrl/Cmd+Enter 在 `!busy && result` 时调用 `apply()`。依赖 `[open,busy,result]`，结果变化会重新订阅以拿到最新闭包。

### 面板渲染与 Portal

- `TopPortal` 尝试 `getReactDom().createPortal(children, document.body)`；若 `react-dom` 不可用或抛错，则原样内联渲染子节点，保证按钮不会消失。
- 面板打开时 Portal 输出两层：`.dshpp-backdrop`（fixed 全屏透明点击捕获，`onMouseDown` 调 `close`）和 `.dshpp-panel`（fixed、`z-index:9998`、按 `anchor` 设置 `right` / `bottom`；无 anchor 时回退 `right:24px; bottom:120px`）。
- `anchor` 在 `openPanel()` 通过 `btnRef.current.getBoundingClientRect()` 计算：`right = max(12, innerWidth - rect.right)`，`bottom = max(12, innerHeight - rect.top + 10)`。
- 标签切换 `setView('diff'|'result'|'original')`；`PanelContent` 对 diff 用 `useMemo` 缓存 `diffLines(original,result)`；勾选 `只看改动` 时跳过 `same` 行。
- 调用 `PanelContent` 时通过 `h(PanelContent, {...})` 正常组件渲染，避免把 React 元素当组件类型传入（历史 bug 教训）。

### 样式系统

- `ensureStyle()` 在 `document.head` 创建/复用 `<style id="dsh-prompt-polish-css">`，插件 apply 的 effect 在卸载时移除。
- 类名前缀 `dshpp-`，全部为插件私有；主要分组：工具栏按钮（`.dshpp-btn`、`.dshpp-spin`、`.dshpp-error`）、浮层（`.dshpp-backdrop`、`.dshpp-panel`、`.dshpp-head*`、`.dshpp-tabs`、`.dshpp-stage*`、`.dshpp-diff-*`、`.dshpp-variants`、`.dshpp-opts`、`.dshpp-opt-row`、`.dshpp-chips`、`.dshpp-chip`、`.dshpp-strength`、`.dshpp-seg*`、`.dshpp-select`、`.dshpp-hist-*`、`.dshpp-foot`、`.dshpp-meta`、`.dshpp-ghost`、`.dshpp-primary`、`.dshpp-pending`、`.dshpp-errorbar` 等）、设置页（`.dshpp-settings*`、`.dshpp-actions`、`.dshpp-save`、`.dshpp-status`、`.dshpp-note`）。
- 色彩以 `var(--dsw-alias-*)` 为主，增删底色用 `color-mix(in srgb, var(--dsw-alias-state-success-primary) 15%, transparent)` 之类与宿主主题自适应。
- 交互态用 `data-on="true"` / `:disabled` / `:hover` 控制；无 CSS-in-JS 或预处理器，无构建步骤。

### 插槽注册（apply(ctx)）

| 插槽 | id | order | 组件 | label |
|---|---|---|---|---|
| `conversation.input.right` | `prompt-polish-button` | 12 | `ComposerPolish` | 本地化 `button`（润色 / Polish） |
| `settings.section` | `dsh-prompt-polish-settings` | 62 | `SettingsPage` | 本地化 `settings.title`（提示词润色） |

通过 `ctx.slots.inject(name, () => ctx.slots.register(meta, Component))` 注册，返回的清理由 `ctx.effect` 管理。`getStrings()` 读取 `ctx.get('locale').getLocale()`，id 以 `en` 开头返回 `S.en`，否则 `S.zh`。

## 配置的数据流

```text
cordis.patch.yml 初始值 ──┐
                           ├─▶ normConfig(initial + readStored()) ─▶ current（Host 内存）
storages/dsh-prompt-polish.json ┘                                         │
      ▲                                                                   │ GET /config
      │ POST /config（合并 current → normConfig → writeStored 原子写）      ▼
      └───────────────────────────────────────────────────── React settings / composer
                                                                          │ publishConfig
                                                                          ▼
                                                             sharedConfig + 订阅者（按钮/设置页）
```

- `GET /config` 返回 Host 当前配置副本；客户端启动时预热 `getConfig().then(publishConfig)`。
- 设置页修改后 `saveConfig(next)` → 成功后 `publishConfig(saved)` 并 `setCfg(normalized)`；失败保留原状态并显示错误。
- 面板的临时 mode/strength 会随共享配置的 `cfg.mode`/`cfg.strength` 变化而被 effect 重新同步；面板里改选项本身**不**调用 `saveConfig`。

## 错误边界与诊断链路

1. `h()` 守卫在 `React.createElement` 前检查 type 为空，立即记录 `createElement-undefined`（含调用栈片段）并返回 null，避免 React 只报压缩后的 #130。
2. `PanelBoundary.getDerivedStateFromError` 渲染兜底错误面板；`componentDidCatch` 记录 `panel-boundary`，同时 `console.error`。
3. `reportError` 与全局 `error` / `unhandledrejection` 通过 `POST /_dsh/prompt-polish/log` 发送；Host `appendClientLog` 写入 `$DSH_HOME/logs/dsh-prompt-polish/client.log`（每行一条 JSON：time/where/message/stack），限制字段长度并永不因日志失败影响业务。
4. 路由 handler 最外层 `try/catch` 将未知异常归一为 `{ok:false,error:{code:'route-error',message}}`，HTTP 状态取 `e.status` 或 500。

更细的接口字段见 [HTTP 接口参考](API-Reference)；排查步骤见 [故障排查与 FAQ](Troubleshooting-and-FAQ)。
