# 界面文案与配置字段参考

> 本页是给**本地化、改文案、排障与二次开发**用的速查参考，逐项对照 v1.0.0 当前源码（`HEAD` = `82a441e`，与 `v1.0.0` 标签同一提交）。文案取自 `client.js` 的 `S.zh` / `S.en`（[L33–L227](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L33-L227)），配置与错误码取自 `index.js`、`client.js` 的归一化与错误映射函数。实际行为与完整说明仍以 [功能指南](Feature-Guide)、[设置与模型](Settings-and-Models)、[HTTP 接口参考](API-Reference) 为准。

本页结构：[文案来源与规则](#文案来源与规则) · [文案速查](#文案速查) · [动态文案](#动态文案不由-s-提供的可见文本) · [配置字段](#配置字段) · [读写时机](#读取保存与广播时机) · [错误码映射](#错误码与-errortext-映射) · [修改文案步骤](#如何新增或修改文案) · [延伸阅读](#延伸阅读)

## 文案来源与规则

- **当前界面文案的 source of truth 是 `client.js` 里的 `S.zh` 与 `S.en`**。组件通过 `getStrings()` 取当前语言的整份对象：`ctx.get('locale').getLocale()` 的 `id` 转小写后以 `en` 开头则用 `S.en`，否则用 `S.zh`；locale 服务不存在、抛错或没有 `id` 时回退 `S.zh`（[client.js L1373–L1383](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L1373-L1383)）。
- 两种语言**键集完全一致，没有逐 key 回退**：`S.en` 缺某个 key 时不会自动拿 `S.zh` 顶上，而是得到 `undefined`。两边的顶层唯一 key 各 **61** 个、`settings` 子 key 各 **20** 个，共 **81** 个唯一文案键；下文全部列出。
- **重复键陷阱**：`S.zh` 与 `S.en` 都各自把 5 个强度标签（`sMinimal`…`sExhaustive`）和 6 个玩法标签（`modePolish`…`modeReview`）**写了两遍**，两遍当前值完全相同。JS 对象字面量中后写的覆盖先写的（zh：玩法首份 L68–L73、次份 L102–L107；强度首份 L75–L79、次份 L97–L101；en：玩法 L164–L169、L198–L203；强度 L171–L175、L193–L197）。**只改第一份不会生效**；修改时请两处同改，或直接删掉重复项只留一份并回归测试。
- **`locale/zh.json`、`locale/en.json` 不是界面文案来源**。它们是包级元数据/早期文案，仍停留在三档旧措辞，当前浮层、工具栏按钮、设置页都不读取它们来渲染（`client.js` 中没有加载它们；由 DSH/宿主把包元数据用于展示，`package.json` 的 `exports` 暴露 `./locale/*.json`）。只改这两个 JSON 不会改变界面文案。

| 位置 | 实际内容示例 | 是否控制当前界面 |
|---|---|---|
| `client.js` 的 `S.zh` / `S.en` | 5 档标签（`1 · 只修错字` … `5 · 详细规格`）、6 玩法、全部面板/设置/错误文案 | **是**。工具栏主按钮、浮层、设置页均从这里取 |
| `locale/zh.json` | `meta.description` 写「…强度（轻量 / 标准 / 深度）」；`settings.strengthMinimal/Standard/Thorough` 为「轻量 — 只修正错别字和语法 / 标准 — 优化表述、结构、上下文 / 深度 — 重写成结构完整的专业提示词」；旧设置名「润色模型提供方 / 润色模型 / 润色强度」等 | **否**。属于早期三档时期元数据，不参与渲染，容易误导 |
| `locale/en.json` | `meta.description` 写「…strength (light / standard / deep)…」；`settings.strengthMinimal/Standard/Thorough` 为「Light — / Standard — / Deep — …」；`composer.undo` 为「Undo polish」等 | **否**。同上；英文界面实际按钮是 `S.en.undo` 的「Undo」等 |
| Host `index.js` 的 `BATCH_SPECS[].label` | 固定中文「保守 / 标准 / 激进」，随 `/polish/batch` 响应返回，客户端直接展示 | 是三档方案标签的运行时来源，但**不在 `S` 中**，所以英文界面也显示中文 |

## 文案速查

下表「key」均指 `S.zh` / `S.en` 中同名的顶层 key（设置页子对象另标 `settings.xxx`）。「当前未被引用」表示在 `client.js` 的当前渲染/逻辑中没有读取它（可能是预留或历史遗留），改动它不会影响界面。

### 1. 工具栏主按钮与撤销 / 恢复 / 重新润色

| key | 中文（`S.zh`） | 英文（`S.en`） | 使用位置 / 含义 |
|---|---|---|---|
| `button` | 润色 | Polish | 工具栏主按钮空闲标签（`mainLabel` 在非忙碌且未处于「显示上次结果」时）；同时作为 `conversation.input.right` 插槽注册的 `label` 返回值 |
| `buttonAria` | 润色输入框里的提示词 | Polish the prompt in the composer | 主按钮的 `aria-label`（始终）；主按钮忙碌时的 `title` |
| `working` | 润色中… | Polishing… | 主按钮忙碌时显示的标签（Spinner + 此文字） |
| `empty` | 输入框是空的 | The composer is empty | 草稿为空/纯空白时点击主按钮，在工具栏按钮旁显示的红字（`role="alert"`）；`run` / `runBatch` 兜底的错误文本；此时不打开面板、不发起请求 |
| `repolish` | 重新润色 | Polish again | 面板关闭、非忙碌且当前草稿等于上次采用的结果时，主按钮的标签（`showingResult`） |
| `repolishTitle` | 用当前草稿再润色一次 | Polish the current draft once more | 主按钮处于「重新润色」状态时的 `title` |
| `undo` | 撤销 | Undo | 面板关闭、非忙碌且草稿等于最近结果时出现在主按钮旁的按钮文字 |
| `undoTitle` | 回到上一步 | Back one step | 「撤销」按钮的 `title` 悬停提示 |
| `redo` | 恢复 | Redo | 面板关闭、非忙碌且草稿等于记录的原文时出现的按钮文字（与「撤销」二选一显示） |
| `redoTitle` | 回到下一步 | Forward one step | 「恢复」按钮的 `title` 悬停提示 |
| `previewTitle` | 先看改动，再决定是否采用 | Review the change before applying | 主按钮空闲（非忙碌、非重新润色）时的 `title` 提示 |
| `preview` | 预览 | Preview | **当前未被引用（预留键）**：没有渲染位置 |

### 2. 面板标题、标签页、状态与操作按钮

| key | 中文（`S.zh`） | 英文（`S.en`） | 使用位置 / 含义 |
|---|---|---|---|
| `panelTitle` | 提示词润色 | Prompt polish | 浮层标题行文字；面板 `aria-label`；错误边界兜底面板的标题 |
| `panelClose` | 关闭 | Close | 右上角 `✕` 关闭按钮的 `title` 提示（`✕` 字符本身硬编码，不在此 key 中） |
| `panelDiff` | 改动 | Changes | 标签页「改动」文字；默认视图（`view='diff'`） |
| `panelResult` | 结果 | Result | 标签页「结果」文字；完整通读模型返回文本 |
| `panelOriginal` | 原文 | Original | 标签页「原文」文字；显示打开面板时的草稿快照（原文为空时显示硬编码占位 `—`） |
| `diffOnly` | 只看改动 | Changes only | 「改动」标签右侧复选框的文字；仅当当前视图是「改动」时渲染 |
| `panelWorking` | 正在生成… | Generating… | 单次生成中的加载提示（Spinner + 文字） |
| `panelHint` | Ctrl+Enter 采用 | Ctrl+Enter to apply | 底栏左侧的默认提示语：当本次既没有可显示的 usage 也没有有效耗时时显示（如生成中/无 usage）；`Ctrl` 字样两种语言相同，macOS 上实际也接受 `Cmd+Enter` |
| `unchanged` | （无变化） | (no change) | 内容区空态占位：非忙碌、无结果、无错误时显示；**不是**逐行「未变化」标记（未变化行在改动视图里是无底色文本） |
| `panelApply` | 采用 | Apply | 右下角主按钮文字，把当前结果写回草稿并关闭面板 |
| `panelApplyTitle` | 用这个结果替换草稿 | Replace the draft with this result | 「采用」按钮的 `title` 提示 |
| `panelRetry` | 重跑 | Run again | 底栏文字按钮「重跑」：用打开面板时的原文快照与当前选项再次调用 |
| `addTag` | 新增 | added | **当前未被引用（预留键）**：当前改动视图只用绿底/红底删除线，没有逐行新增/删除文字标签 |
| `removeTag` | 删除 | removed | **当前未被引用（预留键）**：同上 |

### 3. 错误提示键

| key | 中文（`S.zh`） | 英文（`S.en`） | 使用位置 / 含义 |
|---|---|---|---|
| `errNoModel` | 请先在设置里选择模型 | Choose a model in Settings first | `errorText()` 对错误码 `not-configured` 的映射；面板错误条或关闭后的按钮旁红字 |
| `errLlmUnavailable` | LLM 服务未就绪，请稍后重试 | The LLM service is not ready, please retry | `errorText()` 对 `llm-unavailable` 的映射 |
| `errEmpty` | 模型没有返回内容，请重试 | The model returned nothing, please retry | `errorText()` 对 `empty-result` 的映射；此外 `run()` 收到缺失/空白 `res.text` 时也直接设置为此文案 |
| `errTimeout` | 润色超时，请重试 | Polish timed out, please retry | `errorText()` 对客户端合成的 `timeout` 的映射（单次 180 秒 / 三档 300 秒被 `AbortController` 中止） |
| `errAborted` | 润色被中止，请重试 | Polish was aborted, please retry | `errorText()` 对 `aborted` 的映射（Host 从流 `finish.reason.kind==='aborted'` 归一） |
| `errFailed` | 润色失败 | Polish failed | 未命中上述映射时的兜底前缀：若 `e.message` 非空且不等于 `timeout`，显示 `errFailed + '：' + message`，否则只显示 `errFailed`（拼接细节见「错误码与 errorText 映射」） |

### 4. 玩法

| key | 中文（`S.zh`） | 英文（`S.en`） | 使用位置 / 含义 |
|---|---|---|---|
| `modeTitle` | 玩法 | Mode | 面板选项区第一行左侧标签（注意 `settings.modeTitle` 是另一个 key「默认玩法」） |
| `modePolish` | 标准润色 | Standard polish | `polish` 的界面标签：面板 6 个玩法胶囊之一（经 `MODE_LABEL_KEY` 映射）；也是设置页「默认玩法」下拉的选项文字 |
| `modeClarify` | 补全约束 | Fill in constraints | `clarify` 的界面标签；同上用于面板胶囊与设置页下拉 |
| `modeConcise` | 压缩精简 | Make it concise | `concise` 的界面标签 |
| `modeSteps` | 拆成步骤 | Split into steps | `steps` 的界面标签 |
| `modeTranslate` | 转英文 | Translate to English | `translate` 的界面标签 |
| `modeReview` | 挑毛病 | Critique only | `review` 的界面标签；文案本身已提示它偏向评审，实际返回审查清单而非改写稿 |

### 5. 强度

| key | 中文（`S.zh`） | 英文（`S.en`） | 使用位置 / 含义 |
|---|---|---|---|
| `strengthTitle` | 强度 | Strength | 面板选项区第二行左侧标签（设置页的对应标签是 `settings.strength`「默认强度」） |
| `sMinimal` | 1 · 只修错字 | 1 · Typos only | 第 1 档 `minimal` 的全称：面板强度数字条右侧显示当前档位名；每个数字按钮的 `title` 与 `aria-label`；设置页「默认强度」下拉选项 |
| `sLight` | 2 · 轻度通顺 | 2 · Light touch | 第 2 档 `light` 的全称；同上 |
| `sStandard` | 3 · 标准 | 3 · Standard | 第 3 档 `standard` 的全称；同上（初始默认档） |
| `sThorough` | 4 · 结构化重写 | 4 · Restructure | 第 4 档 `thorough` 的全称；同上 |
| `sExhaustive` | 5 · 详细规格 | 5 · Full spec | 第 5 档 `exhaustive` 的全称；同上 |

### 6. 模型、多方案与历史

| key | 中文（`S.zh`） | 英文（`S.en`） | 使用位置 / 含义 |
|---|---|---|---|
| `modelTitle` | 模型 | Model | 面板选项区第三行左侧标签（设置页固定模型标签是 `settings.model`「固定模型」） |
| `followDefault` | 跟随默认模型 | Follow default model | 面板模型下拉的第一个 `<option value="">` 文字；选它时请求不带 `provider/model`，由 Host 按配置解析路由，并非必然等于 DSH 默认模型 |
| `multiTitle` | 多方案 | Variants | 三档对比成功入历史时作为 `kind` 传给 `pushHistory`，写入历史条目的 `label` 字段；当前历史标签只显示摘要，不直接展示此文字 |
| `multiBtn` | 生成三档对比 | Compare three levels | 底栏「生成三档对比」按钮文字；点击后顺序调用保守/标准/激进三档 |
| `multiWorking` | 正在生成三档… | Generating three… | 三档对比进行中的加载提示（Spinner + 此文字，替代 `panelWorking`） |
| `multiCost` | 会连续调用 3 次 | Calls the model three times | 「生成三档对比」按钮的 `title` 悬停提示；不是常驻正文（三档费用提示只在悬停时可见） |
| `variant` | 方案 | Option | **当前未被引用（预留键）**：顶部方案标签实际展示的是 Host 返回的 `v.label`（保守/标准/激进） |
| `history` | 历史 | History | 选项区「历史」行左侧标签；仅当历史数组非空时整行才渲染 |
| `historyRestore` | 回到这一版 | Restore this version | 历史摘要标签的 `title` 提示；点击会把该条文本写回草稿并关闭面板 |
| `historyNone` | 暂无历史 | No history yet | **当前未被引用（预留键）**：历史为空时整行隐藏，没有空态文案渲染 |

### 7. 底栏用量与耗时

| key | 中文（`S.zh`） | 英文（`S.en`） | 使用位置 / 含义 |
|---|---|---|---|
| `costTitle` | 本次用量 | Usage | **当前未被引用（预留键）**：底栏不渲染标题，直接显示数值片段 |
| `costIn` | 输入 | in | `formatUsage()`：`usage.inputTokens` 为 number 时显示「输入 N」；结果片段如 `输入 106 / 输出 762` |
| `costOut` | 输出 | out | `formatUsage()`：`usage.outputTokens` 为 number 时显示「输出 M」 |
| `costTime` | 耗时 | time | 耗时前缀：`elapsedMs` 为大于 0 的 number 时显示 `耗时 X.X 秒`（保留 1 位小数） |
| `tokens` | tokens | tokens | `formatUsage()` 的回退单位：当既没有 `inputTokens` 也没有 `outputTokens` 数值、但 `totalTokens > 0`（或两者和 > 0）时显示 `N tokens` |
| `sec` | 秒 | s | 耗时后缀；英文如 `time 3.8 s`，中文如 `耗时 3.8 秒` |

### 8. 设置页（`S.zh.settings` / `S.en.settings`）

| key | 中文（`S.zh.settings`） | 英文（`S.en.settings`） | 使用位置 / 含义 |
|---|---|---|---|
| `title` | 提示词润色 | Prompt polish | `settings.section` 插槽注册的 `label`（设置导航/区块标题）；设置组件内部不另渲染第二个标题 |
| `enabled` | 启用润色按钮 | Enable the polish button | 「启用润色按钮」复选框标签；关掉后 `ComposerPolish` 直接返回 `null`（工具栏按钮与浮层都不渲染），设置页仍在 |
| `followSession` | 跟随默认模型 | Follow the default model | 「跟随默认模型」复选框标签；同时用作「固定提供方」下拉中空值选项的文字（`<option value="">`） |
| `provider` | 固定提供方 | Pinned provider | 「固定提供方」下拉的标签；选项文字为 `provider.name + ' (' + provider.id + ')'`；模型目录为空、保存中或 `followSession` 为真时禁用；选中变化时同时清空已选 `model` |
| `model` | 固定模型 | Pinned model | 「固定模型」下拉的标签；选项来自当前所选 provider 的模型目录，文字为模型 `name` 或缺省回退 `id`；当该 provider 模型列表为空时显示 `modelPlaceholder` 选项 |
| `strength` | 默认强度 | Default strength | 「默认强度」下拉的标签；5 个选项文字复用顶层 `sMinimal`…`sExhaustive`（经 `STRENGTH_LABEL_KEY`），不是独立文案 |
| `modeTitle` | 默认玩法 | Default mode | 「默认玩法」下拉的标签（key 名带 `Title`，但它位于 `settings` 内）；6 个选项文字复用顶层 `modePolish`…`modeReview` |
| `styleNoteTitle` | 长期偏好 | Standing preference | 「长期偏好」单行文本输入框的标签 |
| `styleNotePlaceholder` | 例如：不要用 emoji，段落短一些，中文回答 | e.g. no emoji, short paragraphs, answer in English | 长期偏好输入框的 `placeholder` |
| `styleNoteHint` | 这段偏好会附加到每次润色的要求里，留空表示不加。 | Appended to every polish request; leave empty to omit. | 输入框下方的说明文字（`.dshpp-note`） |
| `save` | 保存 | Save | 底部主按钮「保存」文字；保存中禁用；点击提交当前完整设置的归一化结果 |
| `saved` | 已保存 | Saved | 保存成功后的状态文字（`data-tone="ok"`） |
| `saving` | 保存中… | Saving… | 保存请求进行中的状态文字（`data-tone=""`），期间各控件短暂禁用 |
| `failed` | 保存失败 | Save failed | 保存失败状态前缀：实际显示 `保存失败：{error.message}`（英文也为全角冒号），`data-tone="error"` |
| `readFailed` | 读取设置失败 | Failed to load settings | 设置页首次加载 `getConfig()` 失败时的错误状态前缀：`读取设置失败：{message}`；随后仍会继续尝试加载模型并使用回退配置 |
| `loading` | 加载中… | Loading… | 首次加载配置与模型目录、`cfg` 尚未就绪时的占位状态文字 |
| `autoNote` | 修改后会自动保存 | Changes are saved automatically | 尚未发生任何保存/错误状态时，底部状态区的默认提示 |
| `noModels` | 没有发现可用模型 | No models found | **当前未被引用（预留键）**：界面空模型提示实际使用下面的 `noModelsHint` |
| `noModelsHint` | 没有可用模型：请先在 设置 → 模型 里配置提供方 | No models available: configure a provider in Settings → Models first | `GET /models` 返回空数组（或加载失败被吞为 `[]`）时，设置页加载阶段以错误色调显示的状态文字 |
| `modelPlaceholder` | 未选择模型 | No model selected | 「固定模型」下拉在当前 provider 没有可选模型时显示的占位 `<option>` 文字 |

## 动态文案（不由 `S` 提供的可见文本）

以下内容同样会出现在界面上，但它们来自 Host 响应、工具函数或硬编码字符；做本地化时不要漏掉，也不要到 `S` 里找。

| 位置 | 当前显示 / 生成规则 | 来源 |
|---|---|---|
| **三档方案标签** | 固定中文 `保守` / `标准` / `激进`（不随 locale 切换，英文界面也如此）；方案按钮的 `title` 为该档完整文本 `v.text`；某档有 `error` 时标签文字追加 ` · ${v.error.code}`（如 `保守 · aborted`） | Host `index.js` 的 `BATCH_SPECS`（[L69–L73](https://github.com/lxy0714/dsh-prompt-polish/blob/main/index.js#L69-L73)）；Client [L760–L771](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L760-L771) |
| **历史摘要** | 把结果文本中连续空白替换为单个空格并 `trim()` 后取前 80 个字符；`item.snip` 为空时显示 `—`；悬停 `title` 为 `historyRestore`；记录的 `label`（如 `多方案`）当前不显示 | Client `pushHistory` [L996–L1002](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L996-L1002) 与历史行 [L839–L852](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L839-L852) |
| **改动高亮** | 没有「新增/删除」文字徽标，只有整行样式：新增/改写行绿色底、删除行红色底加删除线、未变行无底色；文本为空的一侧不生成幽灵行；`addTag` / `removeTag` 未使用 | Client `PanelContent` [L682–L699](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L682-L699) 与 CSS `.dshpp-diff-*` |
| **空内容占位** | 「原文」视图原文为空时显示 `—`；非忙碌、无结果且无错误时内容区显示 `unchanged` 文案；没有任何结果/错误时不会显示空白结果正文 | Client [L689](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L689)、[L773–L780](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L773-L780) |
| **错误拼接分隔符** | `errorText()`、设置页 `readFailed` / `failed` 用硬编码全角冒号 `'：'` 拼接消息，**中英文相同**；`errFailed` 仅当消息非空且不等于 `timeout` 时才追加 `'：' + msg` | Client [L290–L300](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L290-L300)、[L1259](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L1259)、[L1293](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L1293) |
| **用量与耗时格式** | `costIn + ' ' + inputTokens + ' / ' + costOut + ' ' + outputTokens`（两段都有时用 ` / ` 连接）；耗时 = `costTime + ' ' + (elapsedMs/1000).toFixed(1) + ' ' + sec`；若 `usage` 对象存在但不含 `inputTokens` / `outputTokens` / 正数 `totalTokens`，不显示 token 反而可能只显示耗时或提示语 | Client `formatUsage` [L670–L679](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L670-L679)、`PolishPanel` [L711–L714](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L711-L714) |
| **模型选项文字** | 面板与设置页的 provider 分组名取 `provider.name`（缺失回退 `id`），模型选项取 `model.name`（缺失回退 `id`）；面板 `<optgroup>` 的 `label` 为 provider 名；设置页 provider 选项为 `name (id)`；这些名称来自 DSH `GET /models`，不属本插件文案 | Host `/models` [index.js L336–L358](https://github.com/lxy0714/dsh-prompt-polish/blob/main/index.js#L336-L358)；Client [L820–L837](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L820-L837)、[L1316–L1334](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L1316-L1334) |
| **面板图标与关闭字符** | 星形 `✦` 风格图标为内联 SVG（`Sparkle`），加载为 SVG 转圈（`Spinner`），关闭按钮显示硬编码字符 `✕`，`title` 才取 `panelClose`；这些字符没有独立文案 key | Client `Sparkle` / `Spinner` [L561–L571](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L561-L571)、关闭按钮 [L735](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L735) |

## 配置字段

配置由 Host 归一化并保存在 `$DSH_HOME/storages/dsh-prompt-polish.json`；未设置 `DSH_HOME` 时落在 `~/.dsh/storages/dsh-prompt-polish.json`（[index.js L79–L87](https://github.com/lxy0714/dsh-prompt-polish/blob/main/index.js#L79-L87)）。`index.js` 的 `DEFAULTS` 与 `client.js` 的 `normalizeConfig` 是字段规则的两个实现处，以下逐项对照：

| 字段 | 类型 | 默认值（`DEFAULTS`） | 合法值 / 归一化规则 | 保存、读取与实际用途 |
|---|---|---|---|---|
| `enabled` | boolean | `true` | Host `normConfig`：字段存在则 `!!src.enabled`，缺失用 fallback。Client `normalizeConfig`：`src.enabled !== false`。没有枚举限制 | 随 `POST /config` 保存；客户端设置页修改勾选后立即保存。`false` 时工具栏不渲染主按钮/浮层（设置页仍显示）；初始/已存配置由 Host 启动时读取 |
| `provider` | string | `''`（空字符串 = 未固定） | Host：仅接受 string，否则沿用 fallback（旧值/初始值）；不校验模型目录、不 trim、不设长度上限；`''` 表示清除固定。Client 设置页在加载与保存后按模型目录归一：若目录非空且保存的 provider 不存在，则清空 `provider` 与 `model`；若 provider 存在但 model 不在目录中，则自动选该 provider 的第一个模型 | 设置页「固定提供方」下拉变更时保存（同时把 `model` 置空再归一）；面板手选的模型**不写**此字段。Host `resolveRoute` 在无显式请求路由且 `followSession` 为假（或 DSH 默认缺失）时使用固定值 |
| `model` | string | `''` | 同 `provider`：Host 仅接受 string，非字符串沿用旧值；Client 按目录修正（见左）；`''` 表示未固定 | 同 `provider`；设置页需先选固定提供方才列出其模型；面板模型选择仅在当前组件内存，刷新回到默认 |
| `strength` | string（枚举） | `'standard'` | 合法枚举：`minimal`、`light`、`standard`、`thorough`、`exhaustive`。Host `normalizeChoice`：值不合法时回退 **`'standard'`**（不是保留旧值；例如旧值 `thorough` 后又写入非法字符串，结果变 `standard`）；缺失时才用 fallback。Client：不在枚举中回退 `'standard'` | 设置页「默认强度」下拉变更立即保存；决定新面板初始强度，并会通过共享配置同步到已打开面板（覆盖面板里未保存的临时选择）。面板里的临时强度只在本次请求发送；三档对比忽略它，固定用 2/3/4 档 |
| `mode` | string（枚举） | `'polish'` | 合法枚举：`polish`、`clarify`、`concise`、`steps`、`translate`、`review`。Host：不合法回退 **`'polish'`**（同样不是保留旧值）；缺失用 fallback。Client：不合法回退 `'polish'` | 设置页「默认玩法」下拉变更立即保存；决定新面板初始玩法并同步到已打开面板；面板临时玩法只在本次请求发送。Host `/polish` 与 `/polish/batch` 的 `mode` 缺省/空串取 `cfg.mode`，再校验枚举 |
| `followSession` | boolean | `true` | Host：存在则 `!!`，缺失 fallback；Client：`!== false`。无其他枚举 | 设置页「跟随默认模型」复选框变更立即保存；为真时 `resolveRoute` 优先取 DSH `agentDefaultModel.currentSelection()` 当前选择补全 provider/model；为真时设置页的固定提供方/固定模型下拉被禁用。面板请求是否带显式模型仍独立优先 |
| `showCost` | boolean | `true` | Host：存在则 `!!`；Client：`!== false`，随配置对象读写并持久化 | **当前保留字段**：设置页没有开关，面板/底栏也不读取它来决定是否显示用量；改它不会隐藏或显示用量。保留主要为向前兼容 |
| `styleNote` | string | `''` | Host：仅接受 string（否则 fallback），并 `.slice(0, 500)` 截断到最多 500 个 UTF-16 码元；Client 仅接受 string，不主动截断，发往 Host 后以返回的截断值为准。空字符串表示不附加 | 设置页输入时只更新本地 state；**失焦（blur）** 或点「保存」时才 `POST /config`；`input` 为 `type="text"` 单行框。非空时 Host `buildSystem` 把它拼在所有强度与玩法要求之后、引导语之前；对单次与三档都生效 |

补充规则：

- **Host 启动合并**：`apply(ctx, config)` 先 `initial = normConfig(config, DEFAULTS)`（`config` 来自 `cordis.patch.yml`，其中只显式给出 `enabled: true, provider: '', model: '', strength: 'standard'`，其余由 `DEFAULTS` 补齐），再 `current = normConfig({ ...initial, ...readStored() }, initial)`（[index.js L203–L217](https://github.com/lxy0714/dsh-prompt-polish/blob/main/index.js#L203-L217)）。磁盘 JSON 中出现的字段覆盖 initial 对应值；缺失字段沿用 initial；非法的枚举值会直接落到固定回退值 `standard` / `polish` 而不是 initial；JSON 不存在、读取失败或结构损坏时 `readStored()` 返回 `{}`（[index.js L98–L106](https://github.com/lxy0714/dsh-prompt-polish/blob/main/index.js#L98-L106)）。
- **`POST /config`**：把请求体浅合并到当前内存配置后 `normConfig`，立即更新内存 `current`，再 `writeStored(next)`，并返回完整新配置；未知字段被 `normConfig` 忽略；`writeStored` 用「写 `.tmp` 再 `rename`」原子替换，失败只返回 `false`，handler **不检查该返回值仍返回 `ok:true`**（[index.js L108–L119](https://github.com/lxy0714/dsh-prompt-polish/blob/main/index.js#L108-L119)、[L212–L217](https://github.com/lxy0714/dsh-prompt-polish/blob/main/index.js#L212-L217)、[L318–L321](https://github.com/lxy0714/dsh-prompt-polish/blob/main/index.js#L318-L321)）。
- **Client 布尔边角差异**：`client.js` 的 `normalizeConfig` 对 `enabled` / `followSession` / `showCost` 用 `!== false` 判真（例如只有显式 `false` 才关闭）；Host 对传入 patch 的对应字段用 `!!`（例如字符串 `"false"`、`0` 会变 `false`，字符串 `"true"` 为 `true`）。正常从界面保存的是真布尔值，两者结果一致；手改 JSON/API 调用时需注意类型。
- 客户端 `normalizeConfig(raw, providers)` 是设置页专用的**读取时/保存后**归一化：除上述布尔、枚举、字符串规则外，`styleNote` 非字符串时变 `''`；它不改写磁盘，只在设置页内存中展示、并作为下一次保存的基础（[client.js L1208–L1232](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L1208-L1232)）。

## 读取、保存与广播时机

| 时机 | 行为 |
|---|---|
| **Host 插件 `apply`（启动或重载时）** | 归一化 patch 配置 → 读取并合并磁盘 JSON → 得到内存 `current`；只在此启动阶段读盘，不监听文件变更。`GET /config` 返回 `current` 的浅拷贝；`/polish*` 每次读取当前 `current` 做路由/默认玩法强度 |
| **Client 插件 `apply`（页面加载时）** | `getConfig().then(publishConfig).catch(...)` 预热共享配置；`useSharedConfig()` 在 `sharedConfig` 为空时也会请求。配置通过 `publishConfig` 广播给按钮/设置页订阅者，无需刷新即可同步 |
| **设置页挂载** | 先显示 `settings.loading`；依次请求 `GET /config` 与 `GET /models`。`getConfig` 失败会以 `readFailed + '：' + message` 设错误状态，但仍继续；模型列表失败按 `[]` 处理。模型加载完成后 `setCfg(normalizeConfig(base, models))`，`cfg` 为空时显示 `loading`；若无模型则显示 `noModelsHint`。若 `getConfig` 失败会用一个回退 `base = { enabled: true, strength: 'standard', mode: 'polish' }` 发布并展示 |
| **设置页普通控件（复选框 / 下拉）** | `onChange` → `applyPatch`：先用当前 `cfg` 与补丁做 `normalizeConfig`，更新本地 `cfg`，随即 `persist(next)`：状态 `saving`、禁用控件 → `POST /config` → 成功则 `publishConfig(saved)`、`setCfg(normalizeConfig(saved, providers))`、状态 `saved`；失败则状态 `failed + '：' + message`。期间 `saving` 为真，控件禁用 |
| **设置页「长期偏好」文本框** | `onChange` 只把输入值写入本地 `cfg.styleNote`，**不保存**；`onBlur` 才 `applyPatch({ styleNote })` → `POST /config`。因此输入完直接关闭页面可能未提交。点「保存」按钮会 `persist(normalizeConfig(cfg, providers))` 提交当前全部字段（含尚未失焦的 `styleNote`） |
| **面板打开的首次模型目录加载** | 当 `open` 为真且 `modelOptions.length === 0` 时请求一次 `GET /models`，失败静默忽略；模型下拉在 `busy` 或列表为空时禁用。面板内模型选择 `value` 格式为 `providerId::modelId`；`routePayload()` 把 `selectedModel` 拆成 `provider`、`model`；`selectedModel === ''`（跟随默认模型）时不带这两个字段。选择不写配置 |
| **面板发起请求** | `routePayload()` 发送 `{ sessionId, mode, strength, provider?, model? }`。`/polish` 使用请求中的 `mode` / `strength`（缺省/空回退配置值）；`/polish/batch` 只取 `mode`，强度按 `BATCH_SPECS` 固定，`body.strength` 不参与。面板的 `mode`/`strength` 是本地 state；共享配置的 `cfg.mode` / `cfg.strength` 变化时 effect 会把它们同步为新的默认值 |
| **重跑 / 重试 / 三档对比** | 都是新的网络调用（单次超时 180 s，三档总超时 300 s）。单次与重跑用打开面板时的 `sourceRef` 原文快照；三档请求也使用该快照并共享同一 `provider/model/mode/sessionId`；模式切换只改本地 `mode`/`strength`，点「采用」才 `setDraft(result)` 并关面板 |

## 错误码与 errorText 映射

### 客户端 `errorText(e, t)` 的显示规则

`api()`（[client.js L246–L257](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L246-L257)）在 `fetch` 后解析 JSON：只要 `!res.ok`、响应体不是 JSON/为空，或 `data.ok === false`，就抛出 `Error(message)`，其中 `message = data.error.message || ('HTTP ' + res.status)`，`code = data.error.code || 'http-error'`。`post()`（[L265–L288](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L265-L288)）把 `AbortError` 转成 `Error('timeout')` 且 `code = 'timeout'`。随后 `errorText(e, t)`（[L290–L300](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L290-L300)）按 `e.code` 映射：

| `e.code` | 界面显示 | 触发 / 说明 |
|---|---|---|
| `not-configured` | `t.errNoModel`：中文「请先在设置里选择模型」/ 英文「Choose a model in Settings first」 | Host 400，路由解析后 provider 或 model 仍为空 |
| `llm-unavailable` | `t.errLlmUnavailable`：中文「LLM 服务未就绪，请稍后重试」/ 英文「The LLM service is not ready, please retry」 | Host 503，拿不到 `llm` 或缺少所需方法/流方法 |
| `empty-result` | `t.errEmpty`：中文「模型没有返回内容，请重试」/ 英文「The model returned nothing, please retry」 | Host 200 `ok:false`（单次输出 trim 后为空，或三档全部无文本）；另 `run()` 在 `/polish` 成功响应但 `res.text` 非字符串/空白时也直接显示 `errEmpty` |
| `timeout` | `t.errTimeout`：中文「润色超时，请重试」/ 英文「Polish timed out, please retry」 | 仅客户端：`post()` 的 `AbortController` 到 180 s（`/polish`）或 300 s（`/polish/batch`）后中止 fetch 且错误名为 `AbortError` |
| `aborted` | `t.errAborted`：中文「润色被中止，请重试」/ 英文「Polish was aborted, please retry」 | Host 流 `finish.reason.kind === 'aborted'` 归一为 `code:'aborted', message:'aborted'`（HTTP 200 `ok:false`） |
| 其他任意值或缺失（如 `llm-call-failed`、`empty-input`、`forbidden`、`route-error`、适配器自定义 code、`http-error`、网络异常） | 若 `e.message` 为非空字符串且不是 `'timeout'`：`t.errFailed + '：' + e.message`；否则只有 `t.errFailed`。中文前缀「润色失败」/ 英文前缀「Polish failed」，**分隔符永远是全角 `：`** | 例如模型抛错显示 `润色失败：<原始 message>`；HTTP 非 JSON 错误显示 `润色失败：HTTP 500`；网络层 `fetch` 抛错则显示 `润色失败：<浏览器错误消息>`；`empty-input` 正常情况下在客户端点按钮时已被 `t.empty` 拦住，不会走到接口 |

补充：空草稿点击主按钮时**不走 `errorText`**，而是直接在按钮旁显示 `t.empty`（「输入框是空的」/「The composer is empty」），下次草稿变化时清除。面板内的错误显示在内容区顶部 `.dshpp-errorbar`（`role="alert"`）；面板已关闭时的错误显示在工具栏主按钮旁 `.dshpp-error`（`role="alert"`，`title` 为完整错误文本）。

### 后端错误码（`index.js`）

通用信封：成功 `{ ok: true, value: ... }`；失败 `{ ok: false, error: { code, message } }`。**模型调用阶段的失败在 `/polish` 与 `/polish/batch` 使用 HTTP 200 但 `ok:false`**，所以必须检查 `ok` 而不能只看状态码。所有路由最先做来源校验，响应带 `cache-control: no-store`。

| HTTP | `code` | 触发路由与条件（实际 message 供排障） |
|---|---|---|
| 403 | `forbidden` | 所有路由：`Host` 缺失/非回环（只接受 `127.0.0.1[:port]`、`localhost[:port]`、`[::1]…`），或带 `Origin` 时其 host 与 `Host` 不一致/无法解析。message：`untrusted host` |
| 404 | `not-found` | 路径不匹配，或路径匹配但方法不对（handler 仅按 `method + urlPath` 判断）。message：`unknown endpoint ${urlPath}` |
| 400 / 413 / 500 | `route-error` | 请求体 JSON 解析失败（message `invalid JSON body`，400）、请求体超过 256 KiB（`request body too large`，413），或其他未捕获异常（HTTP 状态取异常 `status` 否则 500） |
| 400 | `empty-input` | `POST /polish`、`POST /polish/batch`：`text` 非字符串或 `trim()` 后为空。message：`empty text` |
| 400 | `not-configured` | `POST /polish`、`POST /polish/batch`：先取到 llm 并确认有 `stream` 后，路由解析的 provider 或 model 仍为空。message：`no provider/model configured` |
| 503 | `llm-unavailable` | `GET /models`：`ctx.get('llm')` 为空或没有 `listProviders`；`POST /polish` / `/polish/batch`：拿不到 llm 或没有 `stream`。message：`llm service unavailable` |
| 200 | `llm-call-failed` | `POST /polish`：`runOne` 同步/异步抛异常，message 为异常信息（`e.message` 为空时回退 `String(e)`）。批量中某一档抛异常会变成该档 `variants[i].error.code = 'llm-call-failed'`、`text:''`、`elapsedMs:0`，整体仍可能 `ok:true` |
| 200 | `aborted` | `POST /polish`：流 `finish.reason.kind === 'aborted'`，`{code:'aborted', message:'aborted'}`。批量中为对应档位的 `error` |
| 200 | 适配器 failure code（默认 `llm-error`） | 流 `finish.reason.kind === 'error'`：取 `reason.failure.code`（缺省 `llm-error`）与 `reason.failure.message`（缺省 `llm error`）；`/polish` 以 `ok:false` 返回，批量记入该档 `error` |
| 200 | `empty-result` | `POST /polish`：输出 `trim()` 后为空，message `model returned empty text`；`POST /polish/batch`：三档全部没有非空文本，message `all variants were empty` |

其他接口的失败口径：`GET /models` 对单个 provider 的 `listModels` 异常吞掉并当作空列表，该 provider 不出现在结果里，不产生错误码；`POST /log` 即使写盘失败也返回 `{ok:true,value:true}`（`appendClientLog` 吞异常）。`/config` 的 `writeStored` 失败也不会抛错，详见配置字段一节。

## 如何新增或修改文案

以下步骤面向修改源码的贡献者（当前 Wiki 任务只写文档，不在此改源码）：

1. **先定位文案与引用**：在 [client.js](https://github.com/lxy0714/dsh-prompt-polish/blob/main/client.js#L33-L227) 的 `S.zh` 与 `S.en` 中找到 key，用全局搜索确认所有引用（`t.<key>`、`strings.<key>`、`getStrings().button`、`getStrings().settings.title`、`MODE_LABEL_KEY` / `STRENGTH_LABEL_KEY` 映射，以及设置页复用顶层 `sXxx` / `modeXxx` 的方式）。不要把「未被引用」的 key 当成必现界面文案。
2. **同时改 `zh` 与 `en`，并处理重复键**：两套 key 集必须一一对应，不能只在一边新增。对 `sMinimal`…`sExhaustive` 与 `modePolish`…`modeReview`，要么同时改两处副本，要么删掉重复只留一份（删除后核对后一份的值与引用不变）。新增 key 时两套都加；不要破坏 key 命名和大小写。
3. **这些不是模板字符串**：`S` 里的值没有 `{name}` 之类的插值占位符，都是普通字符串。数字/错误消息由代码拼接（例如 `t.errFailed + '：' + msg`、`t.costTime + ' ' + ... + ' ' + t.sec`、`v.label + ' · ' + v.error.code`）。如果你改的是这类前缀/后缀，标点、空格、分隔符可能需要同时调整 `client.js` 的拼接处（并注意英文目前也用全角 `：`）；不要把变量占位写进值里期待自动替换。JS 字符串中的单引号/反斜杠要按语法转义，改完用 `node --check client.js` 验证。
4. **新增或删除玩法 / 强度不只是加标签**：仅改 `S` 不够。还要同步 Host `index.js` 的 `STRENGTHS` / `MODES`、`STRENGTH_PROMPTS` / `MODE_PROMPTS`（以及必要的 `maxTokens` 条件、三档 `BATCH_SPECS`），客户端 `client.js` 的 `STRENGTHS` / `MODES`、`STRENGTH_LABEL_KEY` / `MODE_LABEL_KEY`、`S.zh`/`S.en` 标签；设置页下拉与面板胶囊/分段按钮依靠这些数组和映射渲染；Host `normConfig` 与客户端 `normalizeConfig` 的枚举校验使用各自数组，旧配置中的未知值会回退 `standard` / `polish`。详见 [开发与验证](Development-and-Testing) 的「修改指南」。
5. **同步检查 `locale/*.json` 的定位**：只改 `locale/zh.json` / `locale/en.json` 不会影响当前界面。如果改的是包级元数据（`meta.title`、`meta.description` 或宿主展示用的字段），按需更新这两个文件与 `package.json` 的 `description`/文档；如果只是改浮层、设置页或工具栏文案，以 `S.zh` / `S.en` 为准。长期建议统一来源（见 [版本记录与后续路线](Release-History-and-Roadmap) 的国际化建议，尚未实现）。
6. **留意 Host 返回的可见文字**：`index.js` 的 `BATCH_SPECS[].label` 固定中文「保守/标准/激进」，直接显示在客户端方案标签上；若要让英文界面本地化，需改协议/客户端映射（例如 Host 返回稳定 id 由客户端取本地化文案），不能只在 `S.en` 加 key。非映射错误码的 `message`（Host 英文 message 或适配器原始 message）会直接拼在 `errFailed` 后面显示；改这些 message 会影响排障文本，但**不要随意改 `code`**，客户端 `errorText` 依赖 `not-configured` 等固定错误码。改提示词（`STRENGTH_PROMPTS` / `MODE_PROMPTS`）与改界面标签是两件事，前者会改变模型输出行为，需另行验证。
7. **跑检查并手动回归两种 locale**：`node --check client.js`（改到 Host 时也跑 `node --check index.js`）；当前仓库**没有自动化测试套件**，需在隔离 DSH profile 中分别以中文和英文 locale 实际加载检查：
   - 工具栏：空闲「润色 / Polish」、生成中「润色中… / Polishing…」、采用后「重新润色 / Polish again」、撤销/恢复与悬停 `title`；空草稿点击的提示；
   - 浮层：标题、三标签、`diffOnly` 复选框、加载文案（单次/三档）、`unchanged`、`panelHint`、按钮文字与 tooltip、三档标签与错误码后缀（注意英文下 Host 中文标签的现状）、历史行与 tooltip、底栏 usage/耗时格式；
   - 错误：可分别触发未配置模型（`not-configured`）等，检查前缀与全角冒号的显示；面板打开中与关闭后两种错误呈现位置；
   - 设置页：`loading`、各标签/复选框、`styleNote` placeholder 与说明、保存中/已保存/保存失败、读取失败、无模型提示、模型占位；
   - 布局：中英文长度不同，检查窄视口下胶囊/按钮的省略或换行、长英文模型名是否撑破控件；改完在明暗主题下也看一眼。
8. **记录验证范围**：在提交说明/Release notes 里写清改了哪些 key、验证的 locale 与 DSH 版本、是否同时改了 Host 或 `locale/*.json`。不要声称 `locale/*.json` 已生效或宣称未实际跑过的语言/屏幕阅读器验证。

## 延伸阅读

- [设置与模型](Settings-and-Models) —— 设置项行为说明与模型解析优先级（用户向）
- [HTTP 接口参考](API-Reference) —— 路由、请求/响应示例与错误码完整说明
- [架构说明](Architecture) —— 文案如何经 `getStrings()`、组件与 Host 协作
- [开发与验证](Development-and-Testing) —— 文件职责、修改指南、已验证内容与发布流程
- [故障排查与 FAQ](Troubleshooting-and-FAQ) —— 按界面现象定位错误
- [版本记录与后续路线](Release-History-and-Roadmap) —— 已知限制与国际化建议
- [实战手册](Prompt-Playbook) —— 玩法、强度与迭代技巧的实战说明
