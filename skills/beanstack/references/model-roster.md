# 模型清单

唯一写模型 ID 的地方，定档依据在项目的模型评测文档。Claude 子代理写别名，外部通道写当前 ID（以 `scripts/channels.sh --list-models` 为准）。用户点名新版本就改对应行。本机专属事实写 `~/.agents/model-roster.local.md`。启动失败要记录，不声称已调用。

## 1. 角色（Claude 原生子代理）

选能胜任的最低一档，按任务形状定，不因为「拿不准」往上加（2026-12-07 审计：照「拿不准就 Opus」执行后，Haiku 用量降了 97%，Sonnet 实现从 176 次降到 5 次，单元耗时变成原来的 2–4 倍）：

- **Haiku**：只读侦察、找调用点、读长文和日志、批量核对；一两个文件照做的改动、文案初稿。侦察默认不覆盖模型。
- **Sonnet high**：规格写清的实现，包括后端、脚本、测试、修复 finding、局部 UI 微调（不改字号、间距、组件档位）；路径验证、视觉验收。
- **Opus medium**：新页面、整页或新组件的前端实现与方案；跨模块、要取舍的实现；money、auth、权限、迁移、部署；复核。
- 升级：上一档交付不过关，先查是任务书缺信息还是能力不够；确认是能力问题，再带着失败证据升一档。
- 一轮里 Opus 派工过半时，回头看有没有能下放的单元；交付的「模型使用」写每次派工的模型和理由。

| 角色 | 定义 | 模型 | 档位 | 做什么 |
|---|---|---|---|---|
| 协调器 | 用户会话 | Claude 宿主：Opus medium（大重构用 Fable）；OpenBot / Antigravity 宿主：Gemini 4 Neon high；Codex 宿主：Astra medium | 会话设置 | 宿主即协调器，默认走均衡模式，只在阶段之间换 |
| 侦察 | 侦察定义 | `haiku` | `high` | 只读检索、读长文、日志归纳、云端调研；Haiku 交付不过关再升 `sonnet` |
| 执行 | 执行定义 | `sonnet`（小实现、文案初稿覆盖为 `haiku`） | `high` | 规格写清的后端、脚本、测试、小修、前端精准微调 |
| 核心执行 | 核心执行定义 | `opus` | `medium` | 新页面、整页或新组件的前端；跨模块或要取舍的实现；money、auth、迁移、部署 |
| 设计 | 设计定义 | `opus` | `medium` | 设计简报、规范审查、翻任务书 |
| 复核 | 复核定义 | `opus` | `medium` | 常规与高风险复核 |
| 视觉验收 | 复核定义 | `sonnet` | `medium` | 新页面、整体改版逐路由查规范 |
| 路径验证 | 验证定义 | `sonnet` | `high` | 按用户原话走用户路径 |
| 顾问 | 复核定义 | `fable`（不可用时 `opus`） | `medium` | 关键决策一次性问询 |

- 阶梯：Haiku high → Sonnet high → Opus medium → `fable`（最后一级是经验判断）。不用 Sonnet medium 写代码。先诊断再升级，带上失败证据；已在 high 的换更大模型，不加到 xhigh。
- 覆盖定义时 `model`、`effort` 都写（只传 `model: opus` 会得到 Opus high）。多想少想靠档位，不靠提示词。
- Haiku 的调研结论要核实，侦察题拆窄（单路 10 万 token 内）。
- Sonnet high、Astra medium 做前端只做规格已定的精准执行，不改字号、间距、组件档位。

## 2. 外部通道

| 通道 | 用途 | 模型 ID | 档位 | 本机需要 |
|---|---|---|---|---|
| Codex（Sol） | 2026-12-12 起暂停，三种模式都不派（用户拍板）；原来的并发、状态机、资金类后端、精确实现、异系复核改交 Astra medium | `gpt-6.2-sol` | `xhigh` | `codex` CLI |
| Codex（Astra） | 前端设计、方案、审查，3D 强（经验判断），用 xhigh；原交 Sol 的后端、精确实现、异系复核用 medium（2026-12-12 用户拍板，依据项目模型评测 §10）。路由表格子写档位，派工时按格子传 `--effort` | `gpt-6.3-astra` | `xhigh` | 同上，额度约 Sol 的 5 倍；6.3 各档实测见 `docs/engineering/model-eval.md` §10 |
| Codex 内置子代理 | Codex 做协调器时的子代理，含路径验证 | `gpt-6.3-astra` | `medium` | 显式传模型与档位 |
| Grok | 互联网与 X 检索；规格明确的后端；审查第二意见；额度兜底复核 | `grok-4.7-build-fast` | `xhigh` | `grok` CLI；偏慢 |
| Cursor 里的 Grok | 官方 Grok 额度用尽后 | `grok-4.7-xhigh-fast` | 含在 ID 里 | `agent` CLI |
| Claude API | 用户当次说「用 API」时分担额度 | 别名或完整 ID | 显式 `--effort` | `claude` CLI + 密钥，设 `--budget` |
| Gemini Neon | 「Gemini：可用」时的前端实现主力：较大实现、省 Claude 下的设计稿交 high，精准执行交 medium；GPT 额度耗尽时接后端（high） | `gemini-4-neon-high` / `gemini-4-neon-medium` | 含在 ID 里 | `agy` CLI |
| Gemini Hydrogen | 「Gemini：可用」时只做路径验证 | `gemini-4-hydrogen-medium` | 含在 ID 里 | 同上 |
| Gemini Argon / Flash | Neon 不可用时回退 / 最后备用只读 | `gemini-4-argon-high` / `gemini-3.8-flash-high` | 含在 ID 里 | 同上 |

- 只在用户点名时用：Cursor 里的其它模型、Devin、agy 里的 Claude、Gemini Carbon、GPT Terra、Luna。
- GPT：三种模式都只派 6.3 Astra，Sol 暂停（2026-12-12 用户拍板，依据项目模型评测 §10）。日常修复、后端、测试、精准前端与异系复核统一交 Astra medium（16/16 全过、token 约为 xhigh 的 1/4），仅疑难排查失败升级时用 high，纯 UI 审美方案才保留 xhigh；按 §4 路由表派，「Gemini：可用」时看带 Gemini 的列，Neon、Hydrogen 的格不变。用户说「用 / 不用 Astra」以用户为准。Codex 会往仓库写报告，任务书要禁止。宿主即协调器（Claude / Gemini / Codex 均可作为当前会话协调器），写代码与审代码保持异系分离；外部执行做不好换通道，不一路盲目加档。
- Fast（读回合注入）：GPT 用户明确允许才加 `--fast`；Grok 默认 fast，用户说不用时改 `grok-4.7`（Cursor 里 `grok-4.7-xhigh`）；Claude fast 要账号开了额外用量。

## 3. 优先级与额度兜底

- Grok 官方 CLI → Cursor；GPT 走官方 Codex CLI；不走第三方封装。看图交 Claude。
- 路由表点到的外部通道 `reason=quota` 或启动失败，按这个顺序换：Astra medium → Grok（Gemini 可用时前端活 → Neon，后端活 → Neon high → Grok）；Astra xhigh → Opus medium；Neon → 同模式未开 Gemini 那一列；Hydrogen → Sonnet high；Grok → 只读交 Gemini Flash。换到原生子代理时在 `description` 写「回落：<原因>」。

## 4. 路由表

协调器派工按这张表，**未指定模式时全仓默认看「均衡」列**（Gemini 可用时看「均衡 + Gemini」列）；每格只有一个执行者（复核行可以是两路并行，用 ` + ` 连接）。行名就是派原生子代理时 `description` 里写的「路由：<行名>」。回合注入显示「Gemini：可用」时看带「+ Gemini」的列。项目钩子按这张表门控：格子里没有 Claude 原生模型时，派原生子代理会被拒（派工闸，见 `dispatch.md`）。改格子就是改派工行为，钩子同步生效。

| 任务 | 默认 | 默认 + Gemini | 均衡 | 均衡 + Gemini | 省 Claude | 省 Claude + Gemini |
|---|---|---|---|---|---|---|
| 前端方案 | Opus medium | Opus medium | Opus medium | Opus medium | Astra xhigh | Neon high |
| 前端实现 | Opus medium | Opus medium | Astra xhigh | Neon high | Astra xhigh | Neon high |
| 前端精准执行 | Sonnet high | Neon medium | Astra medium | Neon medium | Astra medium | Neon medium |
| 跨模块方案 | Opus medium | Opus medium | Opus medium | Opus medium | Astra xhigh | Astra medium |
| 关键后端 | Opus medium | Opus medium | Astra medium | Astra medium | Astra medium | Astra medium |
| 并发状态机资金 | Opus medium | Opus medium | Astra medium | Astra medium | Astra medium | Astra medium |
| 后端实现 | Sonnet high | Sonnet high | Astra medium | Astra medium | Astra medium | Astra medium |
| 小实现 | Haiku high | Haiku high | Haiku high | Haiku high | Astra medium | Astra medium |
| 文案 | Haiku high | Haiku high | Haiku high | Haiku high | Astra medium | Astra medium |
| 侦察 | Haiku high | Haiku high | Haiku high | Haiku high | Haiku high | Haiku high |
| 互联网调研 | Grok + Haiku high | Grok + Haiku high | Grok + Haiku high | Grok + Haiku high | Grok | Grok |
| 路径验证 | Sonnet high | Hydrogen medium | Sonnet high | Hydrogen medium | Grok | Hydrogen medium |
| 视觉验收 | Sonnet high | Sonnet high | Sonnet high | Sonnet high | Sonnet high | Sonnet high |
| 设计审查 | Opus medium | Opus medium | Opus medium | Opus medium | Astra xhigh | Opus medium |
| 常规复核 | Opus medium + Haiku high | Opus medium + Haiku high | Opus medium + Haiku high | Opus medium + Haiku high | Astra xhigh + Haiku high | Astra xhigh + Haiku high |
| 高风险复核 | Opus medium + Astra medium | Opus medium + Astra medium | Opus medium + Astra medium | Opus medium + Astra medium | Astra xhigh + Grok | Astra xhigh + Grok |
| 顾问 | Fable medium | Fable medium | Fable medium | Fable medium | Fable medium | Fable medium |

行的范围：
- **前端方案**：新页面、整页改版、动效的方案与设计稿（Claude 宿主继续优先 Claude Design；其余宿主优先 OpenDesign + 设计系统规范并过静态防 AI 味检查 0 P0）。**前端实现**：定稿后范围较大的前端实现。**前端精准执行**：规格已定的局部微调，不改字号、间距、组件档位。
- **关键后端**：money、auth、权限、迁移、部署。**并发状态机资金**：竞态、锁、重试、状态机、资金流。交外部模型时协调器亲自读 diff 并实测，异系复核仍按项目规则另派。
- **后端实现**：规格写清、稍需思考的后端、脚本、测试。**小实现**：一两个文件、照做即可的改动。
- **视觉验收**：逐路由按设计规范查截图（看图交 Claude）。**设计审查**：设计简报、规范审查、把定稿翻成任务书。

Gemini 的边界：
- 并发、状态机、资金类，以及文案、看图、复核、方案取舍，都不派 Gemini。依据：Neon medium 和 high 漏了同一个超时边界分支（项目模型评测 §8）。长规格、多分支的前端逻辑也交 Astra medium 或 Opus medium（在 `description` 写「回落：长规格前端逻辑」）。
- 前端不派 Astra（用户说「用 Astra」时以用户为准，写「回落：用户点名 Astra」）；Astra 在 Gemini 列只留在复核位和原 Sol 的后端格（medium）。
- 升降档：Neon medium 交付不过关，先查任务书，再升到 Neon high；Neon high 两轮不过，改派 Opus medium。
