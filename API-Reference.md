# HTTP 接口参考

> 这是插件内部同源接口的参考，供排障、审计或二次开发使用；它不是稳定的公共 API，未来版本可能调整。所有路由由 Host 通过 `ctx.webServer.register({kind:'prefix', path:'/_dsh/prompt-polish'})` 注册。

## 通用约定

- **前缀**：`/_dsh/prompt-polish`
- **请求/响应体**：JSON，UTF-8；请求体最大 256 KiB（超出 HTTP 413）。
- **响应头**：`content-type: application/json; charset=utf-8`、`cache-control: no-store`。
- **成功信封**：`{ "ok": true, "value": ... }`
- **失败信封**：`{ "ok": false, "error": { "code": "...", "message": "..." } }`
- **来源校验**（所有路由最先执行）：
  - `Host` 必须存在且为回环地址：`127.0.0.1[:port]`、`localhost[:port]` 或 `[::1]...`；
  - 若带 `Origin`，其 host 必须与 `Host` 相同（同源）；不带 `Origin` 的请求（如部分同源 GET）允许。
  - 不满足 → HTTP **403** `{ok:false,error:{code:"forbidden",message:"untrusted host"}}`。
- **未知路径** → HTTP **404** `not-found`。
- 未捕获异常 → HTTP 状态取异常的 `status`（若有）否则 **500**，`code:"route-error"`。
- **注意**：模型调用阶段的失败（`llm-call-failed`、模型返回的 failure、`empty-result`）在 `/polish` 与 `/polish/batch` 里使用 **HTTP 200**，但 `ok:false`；调用方必须检查 `ok`，不能只看 HTTP 状态。

## 路由一览

| 方法 | 路径 | 用途 |
|---|---|---|
| GET | `/config` | 读取当前 Host 配置 |
| POST | `/config` | 部分更新并持久化配置 |
| POST | `/log` | 追加一条客户端诊断日志 |
| GET | `/models` | 列出可用 provider 及其模型 |
| POST | `/polish` | 单次润色（或所选玩法/强度的一次调用） |
| POST | `/polish/batch` | 顺序生成三档方案 |

## GET `/config`

返回 `normConfig` 后的当前配置对象：

```json
{
  "ok": true,
  "value": {
    "enabled": true,
    "provider": "",
    "model": "",
    "strength": "standard",
    "mode": "polish",
    "followSession": true,
    "showCost": true,
    "styleNote": ""
  }
}
```

无请求体、无查询参数。

## POST `/config`

部分更新：把请求体浅合并进当前配置后归一化并原子写入 `$DSH_HOME/storages/dsh-prompt-polish.json`，返回新的完整配置。未知字段被忽略；非法类型/枚举回退规则：

| 字段 | 归一化规则 |
|---|---|
| `enabled` / `followSession` / `showCost` | 出现则布尔化（`!!`），未出现沿用当前值 |
| `provider` / `model` | 字符串才接受；否则沿用旧值。空字符串表示清除固定 |
| `strength` | 必须在 5 个枚举内，否则回退 `standard`（注意：若传入未知值，会被钳成 `standard` 而不是保留旧值） |
| `mode` | 必须在 6 个枚举内，否则回退 `polish` |
| `styleNote` | 字符串则截断到 500 字符；非字符串沿用旧值 |

请求示例：

```json
{ "enabled": true, "followSession": false, "provider": "dp", "model": "deepseek-v4.1-flash" }
```

响应：`{ "ok": true, "value": { ...更新后的完整配置... } }`。此接口不做模型目录校验；provider/model 是否仍有效由客户端设置页归一化与实际调用错误暴露。`writeStored` 失败时不会抛错，内存配置仍会更新，但磁盘可能未写入（建议保存后观察重开后的值）。

## POST `/log`

追加一行 JSON 到 `$DSH_HOME/logs/dsh-prompt-polish/client.log`。永不因日志失败影响调用方（Host 内 `appendClientLog` 吞异常）。

请求字段（均被服务端裁剪）：

| 字段 | 限制 | 缺省 |
|---|---|---|
| `where` | 字符串，截 120 字符 | `"unknown"` |
| `message` | 字符串，截 2000 字符 | `""` |
| `stack` | 字符串，截 4000 字符 | `""` |

`time` 由 Host 填 ISO 时间。响应 `{ "ok": true, "value": true }`。

## GET `/models`

调用 `ctx.get('llm')`：

1. `llm.listProviders()` → 每个 provider 调 `await llm.listModels(p.id)`；
2. 模型数组为空的 provider 不返回；单个 provider 列表抛错则当作空跳过；
3. 返回：

```json
{
  "ok": true,
  "value": [
    {
      "id": "dp",
      "name": "dp",
      "models": [
        { "id": "deepseek-v4.1-flash", "name": "DeepSeek-V4.1-Flash" }
      ]
    }
  ]
}
```

`name` 缺失时回退为 id。若 `llm` 不存在或没有 `listProviders` 方法：HTTP **503**，`code:"llm-unavailable"`。

## POST `/polish`

### 请求

```json
{
  "text": "帮我写一个登录页，要有邮箱校验和记住我",
  "mode": "polish",
  "strength": "standard",
  "provider": "dp",
  "model": "deepseek-v4.1-flash",
  "sessionId": "可选：当前会话 id"
}
```

| 字段 | 必需 | 说明 |
|---|---|---|
| `text` | 是 | 仅接受字符串且 `trim()` 后非空，否则 HTTP 400 `empty-input` |
| `strength` | 否 | 缺省或空值取 `cfg.strength`；再经枚举校验，非法回退 `standard` |
| `mode` | 否 | 缺省或空值取 `cfg.mode`；再经枚举校验，非法回退 `polish` |
| `provider` + `model` | 否 | 两者同时非空才作为显式路由；只给一个不构成显式路由，另一个会按常规顺序补全 |
| `sessionId` | 否 | 非空字符串才透传给 `ctx.llm.stream` |

路由与失败顺序：读配置 → `resolveRoute` → 取 `llm`（缺 `stream` → 503 `llm-unavailable`）→ provider/model 任一为空 → HTTP 400 `not-configured` → `runOne`。`runOne` 抛异常 → HTTP 200 `{ok:false,error:{code:"llm-call-failed",message}}`；流内 failure → HTTP 200 `{ok:false,error:{code,message}}`（如 `aborted`）；`trim()` 后文本为空 → HTTP 200 `empty-result`。

### 成功响应

```json
{
  "ok": true,
  "value": {
    "text": "请帮我编写一个登录页面。页面需包含以下内容：\n1. 邮箱输入框……",
    "usage": { "inputTokens": 106, "outputTokens": 762 },
    "elapsedMs": 3820,
    "provider": "dp",
    "model": "deepseek-v4.1-flash",
    "strength": "standard",
    "mode": "polish"
  }
}
```

- `text`：拼接全部 `text-delta` 后 `trim()` 的结果。
- `usage`：取最后一次 `usage` chunk 中能收集到的有限数值字段；没有则 `null`。不同适配器字段名可能不同，常见示例 `inputTokens` / `outputTokens`。
- `elapsedMs`：Host 侧测得的调用耗时。
- `provider` / `model`：实际解析出的路由；`strength` / `mode`：实际生效的归一化值。

### `/polish` 错误码速查

| HTTP | code | 触发 |
|---|---|---|
| 403 | `forbidden` | Host 非回环或 Origin 跨源 |
| 413 / 400 / 500 | `route-error` | 请求体超限、JSON 解析失败、其他未捕获异常（message 说明原因） |
| 400 | `empty-input` | `text` 非字符串或空白 |
| 400 | `not-configured` | 路由后 provider 或 model 仍为空 |
| 503 | `llm-unavailable` | `ctx.get('llm')` 为空或无 `stream` 函数 |
| 200 | `llm-call-failed` | `runOne` 同步/异步抛错（message 为异常信息） |
| 200 | `aborted` / 适配器 failure code | 流结束原因 `aborted` 或 `error` |
| 200 | `empty-result` | 模型返回空文本 |
| 404 | `not-found` | 路径/方法不匹配 |

## POST `/polish/batch`

### 请求

与 `/polish` 相同的 `text`、`mode`、`provider`/`model`、`sessionId`；**没有** `strength` 字段（三档强度固定）：

```json
{ "text": "帮我写一个登录页，要有邮箱校验和记住我", "mode": "polish" }
```

校验顺序同 `/polish`；`empty-input` 400、`llm-unavailable` 503、`not-configured` 400、显式路由/默认选择规则相同。`mode` 缺省或空取 `cfg.mode`，非法回退 `polish`。

然后按顺序对以下三档各调用一次 `runOne`，共享同一 `provider/model/mode/sessionId`：

| 顺序 | id | label | strength |
|---|---|---|---|
| 1 | `conservative` | 保守 | `light` |
| 2 | `standard` | 标准 | `standard` |
| 3 | `aggressive` | 激进 | `thorough` |

每档独立捕获异常与流失败：成功条目 `text` 非空；失败条目 `text` 为 `""` 且带 `error:{code,message}`；异常条目 `elapsedMs:0` 且 `error.code:"llm-call-failed"`。全部三档都没有文本 → HTTP 200 `{ok:false,error:{code:"empty-result",message:"all variants were empty"}}`。

### 成功响应

```json
{
  "ok": true,
  "value": {
    "variants": [
      {
        "id": "conservative",
        "label": "保守",
        "strength": "light",
        "text": "帮我写一个登录页，包含邮箱校验和「记住我」功能。",
        "usage": { "inputTokens": 96, "outputTokens": 147 },
        "elapsedMs": 920
      },
      {
        "id": "standard",
        "label": "标准",
        "strength": "standard",
        "text": "请帮我编写一个登录页面……",
        "usage": { "inputTokens": 98, "outputTokens": 380 },
        "elapsedMs": 1800
      },
      {
        "id": "aggressive",
        "label": "激进",
        "strength": "thorough",
        "text": "请编写一个完整的登录页面，满足以下要求……",
        "usage": { "inputTokens": 100, "outputTokens": 620 },
        "elapsedMs": 3200
      }
    ],
    "provider": "dp",
    "model": "deepseek-v4.1-flash",
    "mode": "polish"
  }
}
```

> 上例中 `usage` 数值为说明字段形状的示意；真实数字以你的模型返回为准。`text` 内容是真实实测生成的简化示意。

## 一次请求的时序

```text
Client                                    Host(index.js)                        LLM 适配器
  │ POST /polish {text,mode,strength,...}      │                                    │
  ├───────────────────────────────────────────▶│ isAllowed?                         │
  │                                            │ resolveRoute(body,cfg)             │
  │                                            │ getConfig()                        │
  │                                            │ ctx.get('llm').stream({...}) ──────▶│
  │                                            │◀── text-delta / usage / finish ────┤
  │◀── {ok:true,value:{text,usage,...}} ───────┤ trim / failure / empty 判定         │
  │ setResult / setUsage / setElapsedMs        │                                    │
  │ pushHistory / setView('diff')              │                                    │
```

客户端对 `/polish` 设 180 秒超时，对 `/polish/batch` 设 300 秒超时，均用 `AbortController` 中止 `fetch`；中止后可能表现为客户端错误或 Host 侧 `aborted`，取决于取消到达的时机。

## 相关源码位置

- Host 路由与全部错误码：`index.js` 的 `handler`（约第 305–479 行）。
- 客户端 API 封装和错误文案：`client.js` 顶部 `API`、`S.zh/S.en` 的 `err*` 字段与 `api`/`post` 函数。
- 配置默认值与归一化：`index.js` 的 `DEFAULTS`、`normConfig`；客户端设置页另有面向模型目录的 `normalizeConfig`。
