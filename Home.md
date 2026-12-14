# 提示词润色 · Wiki

> 在 DeepSeek Harness 输入框旁，一键把草稿改写成更清晰、更具体的提示词——**先预览改动，再决定是否采用**。

![提示词润色的改动对比浮层](https://raw.githubusercontent.com/lxy0714/dsh-prompt-polish/main/docs/images/02-diff-preview.png)

提示词润色（`dsh-prompt-polish`）是面向 **DeepSeek Harness** 的 Web 界面插件。它不换模型、不替你发送消息：只把输入框里的草稿交给你选择的模型改写一次，再把结果放进一个贴着「润色」按钮弹出的面板里，由你决定采用还是关掉。

当前发布版本：**v1.0.0**（2026-12-14）。

## 一分钟了解

| 你想知道的 | 简短回答 |
|---|---|
| 它会自动发送消息吗？ | **不会**。只替换输入框草稿，发送仍由你点发送按钮。 |
| 它用什么模型？ | 默认跟随 DSH 当前默认模型，也可在面板或设置里固定 provider / model。 |
| 能改成什么样？ | 5 档强度 × 6 种玩法，另有「保守 / 标准 / 激进」三档对比。 |
| 结果不好怎么办？ | 关闭面板草稿不变；采用后可「撤销」回原文，也可「重新润色」。 |
| 会花多少？ | 单次一次调用；三档对比连续 3 次。面板底部会显示 token 用量与耗时（模型返回 usage 时）。 |
| 支持哪些 DSH 版本？ | 目前只在 DSH `0.3.0-rc.1` 上实测通过，其他版本未验证。 |

## 一个典型回合

1. 在输入框写下草稿，例如「帮我写一个登录页，要有邮箱校验和记住我」。
2. 点工具栏右侧的 **✦ 润色**。
3. 面板贴着按钮上方弹出，先显示「改动」：红色划线是删掉的原文，绿色底是新增内容。
4. 切到「结果」看通读版本，或切到「原文」对照。
5. 不满意可换玩法、强度、模型再点「重跑」；或点「生成三档对比」一次得到三份方案。
6. 满意就点 **采用**（或按 `Ctrl+Enter`），结果写回输入框；按 `Esc` 或点面板外则放弃本次预览。

## 核心特性

- **预览式交互**——「改动 / 结果 / 原文」三个标签 +「只看改动」开关；关闭不会丢草稿。
- **5 档强度**——从「1 · 只修错字」到「5 · 详细规格」，每档有独立的系统提示词。
- **6 种玩法**——标准润色、补全约束、压缩精简、拆成步骤、转英文、挑毛病。
- **三档对比**——保守 / 标准 / 激进一次生成，点标签即可切换预览。
- **可回溯**——撤销、恢复、重新润色；面板内保留最近 5 条生成历史。
- **可控成本**——显示输入/输出 token 数与耗时；三档对比会明确提示连续调用 3 次。
- **可定制**——固定模型、默认强度/玩法、长期偏好；设置自动保存。

## Wiki 导航

| 页面 | 内容 | 推荐给 |
|---|---|---|
| [安装与升级](Installation-and-Upgrade) | 三种安装方式、Release 附件与校验、启用确认、升级/回滚/卸载、配置位置 | 第一次安装、升级的人 |
| [功能指南](Feature-Guide) | 面板结构、改动对比、5 档强度、6 种玩法、三档对比、历史、撤销/恢复/重新润色、快捷键 | 所有用户 |
| [实战手册](Prompt-Playbook) | 输入六要素、12 个常见使用场景的玩法与强度推荐、示意示例、迭代与审阅技巧、`styleNote` 与安全提示 | 想写出更好提示词的人 |
| [设置与模型](Settings-and-Models) | 设置页逐项说明、模型解析优先级、模型列表从哪来、长期偏好、持久化 | 想调默认行为的人 |
| [设计笔记](Design-Notes) | 为什么从居中大弹窗改成锚定浮层；布局层次、状态、色彩、可改进点 | 对 UI/UX 或二次开发感兴趣的人 |
| [架构说明](Architecture) | Host / Client 两半如何协作、文件职责、请求时序、配置、样式、插槽、错误边界 | 开发者、审计者 |
| [HTTP 接口参考](API-Reference) | `/_dsh/prompt-polish/*` 路由、请求/响应示例、错误码、校验规则 | 排查问题、做集成的人 |
| [界面文案与配置字段参考](UI-Strings-Reference) | `S.zh` / `S.en` 全量文案 key、动态文案、配置字段/默认值/读写时机、错误码与 `errorText` 映射、改文案步骤 | 做本地化、改文案、排障的人 |
| [版本记录与后续路线](Release-History-and-Roadmap) | 真实提交时间线与 v1.0.0 发布/安装索引、已实现与已知限制、明确标为建议的改进方向和设想路线图 | 维护者、关注项目演进的人 |
| [安全与边界](Security-and-Boundaries) | 数据发往哪里、本机日志、同源防护、采用替换草稿的影响、成本与隐私注意 | 所有人，尤其重视隐私的人 |
| [开发与验证](Development-and-Testing) | 仓库结构、本地语法检查、已验证内容、如何新增玩法/强度、发布 TGZ 与 Release 流程 | 贡献者、维护者 |
| [故障排查与 FAQ](Troubleshooting-and-FAQ) | 按钮不显示、模型报错、超时、历史丢失、成本疑问等常见问题 | 遇到问题的人 |

## 推荐阅读路径

**只想用起来**
[安装与升级](Installation-and-Upgrade) → [功能指南](Feature-Guide) → [故障排查与 FAQ](Troubleshooting-and-FAQ)

**想写出更好提示词**
[功能指南](Feature-Guide) → [实战手册](Prompt-Playbook) → [安全与边界](Security-and-Boundaries)

**想把它调成自己的习惯**
[功能指南](Feature-Guide) → [设置与模型](Settings-and-Models) → [设计笔记](Design-Notes)

**想读代码或改代码**
[架构说明](Architecture) → [HTTP 接口参考](API-Reference) → [开发与验证](Development-and-Testing)

**想维护、改文案或了解版本**
[版本记录与后续路线](Release-History-and-Roadmap) → [界面文案与配置字段参考](UI-Strings-Reference) → [开发与验证](Development-and-Testing)

## 项目状态与链接

- **版本**：`v1.0.0`（`package.json`、Git 标签、GitHub Release 一致）
- **已实测环境**：DSH `0.3.0-rc.1`，桌面端；实测模型 `dp / deepseek-v4.1-flash`
- **实测过的真实界面流程**：输入草稿 → 点润色 → 改动对比 → 切到结果 → 生成三档对比 → 采用替换草稿；发布前还以隔离 profile 实测了 TGZ 与 GitHub 标签两种 CLI 安装
- **代码/运行时**：纯 JavaScript，无第三方运行时依赖、无编译步骤；`package.json` 声明 `engines.node >= 24.9.0`
- **许可证**：[MIT 许可证](https://github.com/lxy0714/dsh-prompt-polish/blob/main/LICENSE)
- **源码**：<https://github.com/lxy0714/dsh-prompt-polish>
- **下载**：[Releases v1.0.0](https://github.com/lxy0714/dsh-prompt-polish/releases/tag/v1.0.0)
- **反馈**：[Issues](https://github.com/lxy0714/dsh-prompt-polish/issues)
- **实测截图**：[README 的「实测图片」章节](https://github.com/lxy0714/dsh-prompt-polish#实测图片)

## 几条重要提醒

> **采用会整体替换当前草稿。** 如果草稿里有 `@` 文件引用或附件，采用前请确认是否需要保留。
>
> **结果由模型生成，不保证正确。** 尤其是「挑毛病」模式的输出是审查意见清单，不是改写后的提示词；直接采用会把输入框换成审查清单。
>
> **撤销、恢复、历史只活在当前页面内存里。** 刷新或关闭页面后清空；请在采用后尽快发送或自行保存需要的内容。

细节见 [安全与边界](Security-and-Boundaries) 与 [故障排查与 FAQ](Troubleshooting-and-FAQ)。
