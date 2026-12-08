# Changelog

格式参照 [Keep a Changelog](https://keepachangelog.com/)，版本号遵循 [SemVer](https://semver.org/)。版本规则见 [ROADMAP.md](ROADMAP.md#版本规则--versioning)。

## [0.4.0] - 2026-12-08

### Changed
- 模型偏好（`references/model-roster.md` §1）：从「拿不准就派 Opus」改为「选能胜任的最低一档」，分别写清 Haiku、Sonnet high、Opus medium 管哪类活和什么时候升级，Opus 派工过半时协调器自查。依据：一个真实项目 5 周的会话记录里，Haiku 子代理消息量降了 97%，Sonnet 执行位从 176 次降到 5 次，Opus 核心执行位单次耗时是 Sonnet 的 2–4 倍。派工仍由协调器判断，不加按档位拒绝的钩子。
- 子代理模板：侦察位改成「Haiku 交付不过关再覆盖为 sonnet」；核心执行位只接新页面、整页或新组件的前端，局部 UI 微调和规格写清的实现交执行位。
- 执行位与核心执行位模板加 `omitClaudeMd: true`，不常驻加载根指令，需要的规则留在 `prompt-preamble.md`（补了不删用户数据、密钥不进仓库、已发布迁移不改三条）。依据：预登记的盲法消融实验（完整指令 / 只给领域条款 / 最简根指令各 3 次，异厂模型盲评），中位分 7.92 / 7.92 / 7.59，差距没到预登记的 2 分。只测了规格清楚的实现任务，协调器不受影响；想恢复就删掉这一行。
- 调度模式与路由表（`references/dispatch.md`、`model-roster.md` §3、§4）：均衡模式下后端实现交 GPT Sol、前端实现交 GPT Astra（Gemini 可用时交 Neon），Claude 做前端方案、设计审查、复核和小活；路由表每格只给一个执行者，不在原生和外部之间临场挑；额度耗尽时的换通道顺序集中写在 §3。
- 派工闸（项目装了 `round-state` 钩子时）：均衡、省 Claude 或 Gemini 可用时，派执行类子代理要在 `description` 里写「路由：<行名>」，该行当前列没有 Claude 原生模型就拒绝并给出 `dispatch.sh` 命令；通道不可用、额度耗尽、用户限定通道时写「回落：<原因>」放行。依据：一个真实项目在均衡模式下派了 19 次 Opus 核心执行位，外部通道几乎没用上。

## [0.3.1] - 2026-12-01

### Fixed
- `templates/hooks/round-state.test.mjs`：子进程调用补上超时与 `killSignal`，避免测试无限挂住；钩子路径改用 `fileURLToPath`，仓库路径带空格时不再找不到文件。

## [0.3.0] - 2026-12-01

### Changed
- 路由表：新增「Gemini 可用时」一节，只改均衡和省 Claude 两种模式。前端方案由 Opus medium 出稿（省 Claude 下由 Gemini 4 Neon high 出），前端精准执行交 Neon medium、较大实现交 Neon high，前端不再派 GPT Astra；后端仍交 GPT Sol，GPT 额度用完时交 Neon high；路径验证交 Gemini 4 Hydrogen medium（评测命中 10/10、误报 0/3，中位 9.7 分钟，对照 Sonnet high 7.7 分钟）。并发、状态机、资金类不派 Gemini，依据是 Neon 两档漏了同一个超时边界分支。
- 对抗复核按 pstack 的 interrogate 补全：给攻击者复述意图，只留真实运行证明的 finding，写明每家丢弃了几条；抽象计划不做对抗复核，改用 2–3 个原型回答。
- 架构裁决：实现要靠 `any`、强制类型转换或多处同样的绕路才写得通，视为形状错了；多个模型各画形状时由另一个模型家族裁判。
- 形式化验证：补 TLA+ 建模常见坑（规则写成 INVARIANT、终态补结束动作防误报死锁、限住状态空间），新增 Lean 4 证明的闭合判据。

### Added
- `references/writing.md`：去 AI 味规则（改写自 pstack 的 unslop，补了中文规则），用于交流类文字（客服回复、弹窗通知、社媒文案）和英文 README、PR 正文；正式的中文公告与更新日志建议另用 humanizer-zh。
- SKILL.md：PR 守护（冲突 → 评审线程 → CI 的处理顺序，评论分修、驳回、上报）、安全暂停、说完成前的完成审计。

## [0.2.0] - 2026-11-26

开源配套钩子套件、底部状态栏参考、Claude Design 设计工作法与完整模型实测明细表。

### Added
- `templates/hooks/bash-guard.mjs`（含单测）：PreToolUse(Bash) 确定性守卫（Claude Code / Codex / Grok 共用），拦截直接合并 PR、绕过 git hooks、裸 force push、宽匹配 pkill、管道吞测试退出码，以及子代理专属纪律（不再派代理、不跑全量测试、不手写 sleep 轮询、前台超时 ≤ 290 秒）。
- `templates/hooks/round-state.mjs`（含单测）：Claude Code 全生命周期钩子，自动识别调度模式与通道开关、每次发言提醒按 BeanStack 推进并强制中文输出、落盘用户原话并在压缩/恢复后重注入契约与状态、实时写入子代理派工账本、收尾拦截未关闭的 `playwright-cli` 会话与手写 sleep 等待。
- `templates/hooks/compact-instructions.md`：PreCompact 压缩保真清单。
- `templates/claude-settings.json` 与 `templates/codex-hooks.json`：项目级钩子注册、`"language": "chinese"` 强制中文与 `SLASH_COMMAND_TOOL_CHAR_BUDGET=4000` 模板。
- `templates/statusline/`：Claude Code 底部状态栏脚本（`claude-statusline.sh` 与用户级指路桩 `user-statusline-stub.sh`），实时显示模型档位、10 格上下文与自动压缩线、订阅额度、BeanStack 模式及在途子代理。
- `install.sh` 新增项目级钩子/配置模板安装与 `--statusline` / `--no-hooks` 选项。

### Changed
- `skills/beanstack/SKILL.md`、`references/dispatch.md` 与中英文 README：补充 Claude 宿主下的 **Claude Design** 原型定稿 + `DESIGN.md` token 1:1 还原规范。
- `docs/model-eval.md`：补全原 10 题逐项实测表（含 3D、动效、前端、并发、支付、审查、看图、长文、文案）、人工 UI 盲评表、Gemini 4 Neon / Hydrogen / Orchestrator 轮与 Haiku 5.5 成本拐点表（评测框架代码仍暂留 v0.3）。

## [0.1.0] - 2026-11-26

首个公开版本，内容从上游生产仓库里实际在用的 BeanStack 导出。

### Added
- `skills/beanstack`：工作流技能本体。包括任务分流、开工对齐、探索、提案、先红测试、派工、收货、体验验收、冻结、PR，以及合并、发版、部署的授权规则。
- 11 份 reference：对齐、架构裁决、工程原则、验证与 TDD、形式化验证、派工、任务书开头、模型清单、外部 CLI、进度汇报、讲解。
- `scripts/dispatch.sh`：外部通道启动器，支持 codex、codex-review、grok、cursor、devin、agy、claude-api、cloud。带派工账本，识别额度耗尽和容量不足。
- `scripts/channels.sh`：检测本机 CLI 和版本，汇总派工账本。
- `scripts/usage-report.mjs`、`compact-replay.mjs`：从本机会话日志统计额度构成，回放不同自动压缩阈值下的费用。
- `templates/agents/`：6 个子代理定义（scout、exec、core、design、review、verify）。
- `templates/AGENTS.md`：项目基线模板。
- `install.sh`：安装用户级技能和项目模板。
- `docs/model-eval.md`：6 轮评测摘要。
