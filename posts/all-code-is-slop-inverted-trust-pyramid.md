---
title: All Code Is Slop (Except Mine)：倒置信任金字塔、pstack 与个人落地
date: '2026-12-04'
draft: false
tags:
- coding-agent
- agent-workflow
- skills
- pstack
categories:
- learning-notes
summary: 整理 Lauren Tan 演讲《All Code Is Slop (Except Mine)》的倒置信任金字塔（L1–L5）与外环自动化思路，并记录我参考 pstack 在 AtticusZeller/skills 中落地的三角色内环工作流与护栏体系。
math: false
showtoc: true
tocopen: true
---

## 概览

本文整理 Lauren Tan 在 AI Engineer 2026 的演讲 *All Code Is Slop (Except Mine)* 及配套的 `pstack` 实践，并补充我参考这套框架在个人 skills 仓库中的落地方式。

- **核心瓶颈是信任**：Agent 时代的软件开发需要从“Agent 写代码、人类肉眼查”的低信任循环，转向“Agent 自证并自动修复”的高信任循环。
- **倒置信任金字塔（L1–L5）**：优先把纠偏沉淀到确定性的代码库架构（L1）与静态检查/测试（L2），再辅以运行时与形式化验证（L3），尽量压缩易腐烂的文档软规则（L4），把人工审阅（L5）留给高杠杆决策与证据审计。
- **外环自动化前提**：只有在内环（Inner Loop）质量足够可靠时，才能把外部事件接入外环（Outer Loop）做自动触发与多 Agent 调度（Don't automate a bad loop）。
- **个人 workflow 落地**：围绕信任金字塔，将实践收敛到跨工具的 [AtticusZeller/skills](https://github.com/AtticusZeller/skills)，用 `plan-issue → ship-issue → verify-pr` 三角色分离跑稳内环，并通过 `/correct`、`/reflect` 与 `/eval` 持续把经验往上推。

## 背景与参考

- 演讲主页：[All Code Is Slop (Except Mine) — Lauren Tan](https://ai.engineer/code/2026/talks/lauren-tan)
- 完整讲稿与幻灯片：[All Code Is Slop (Except Mine) Transcript](https://shared.btbytes.com/2026/all-code-is-slop-except-mine.html)
- 配套技能库：[cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack/skills)
- 个人落地仓库：[AtticusZeller/skills](https://github.com/AtticusZeller/skills)

以下是对演讲的整理（结合个人思考与 `pstack` 源码实践补充）。

现代 Agent 驱动的 Software Factory，瓶颈不是并发多少个 Agent，而是**信任（Trust）**。
![Pasted image 20261130160632](/images/all-code-is-slop-inverted-trust-pyramid-515065be84da.png)

*代码库本身就是 Agent 的记忆，也是 Agent 最大的输入。文档和注释是最容易腐烂的软规则——它们不像代码那样可以被测试和自动验证。因此，文档和注释只应记录代码本身无法表达的外部信息（例如算法复现的设计方案与外部约束）。*

![Pasted image 20261130160909](/images/all-code-is-slop-inverted-trust-pyramid-8161fc571ad5.png)

开发者需要完成从**低信任循环**到**高信任循环**的过渡：
- **低信任循环（多数人卡在这里）**：Agent 写 slop → 人类肉眼验证 → 发现问题再改。
- **高信任循环（目标状态）**：Agent 写好代码 → Agent 自证 → 发现问题自动修复。

## Inverted Trust Pyramid

Lauren Tan 提出**倒置信任金字塔（The Poteto Pyramid）**，用来回答一个核心问题：我们应该把时间花在哪些层级，才能让 Agent 的行为和产出更值得信任？

![poteto-inverted-trust-pyramid](/images/all-code-is-slop-inverted-trust-pyramid-de05623e0409.jpg)


金字塔自上而下共 5 层（越往下运行成本越高、确定性越弱）：
1. **Codebase**（good API design, architecture, refactoring）——确定性
2. **Static Analysis**（lints, types, compilers, tests, CI）——确定性
3. **Verification**（formal, runtime）
4. **Prose**（rules, skills, `AGENTS.md`）
5. **Human Review**

前两层是**确定性的（deterministic）**，可以用这两层共同约束 Agent 的自由度，强制它默认做正确的事。每次纠偏 Agent 时，**优先把修正沉淀为确定性的代码/检查，而不是在 `rules` 或 `AGENTS.md` 里再加一行文字**。

### Codebase and Organic Architecture


Lauren 把代码库比作花园，认为它是一种**有机结构**：以前工程师每天只 review 同事的几个 PR，现在每个工程师背后是成百上千个 Agent，代码像连续不断的流一样涌入，几乎像有生命的植物在生长。

![Pasted image 20261130165100](/images/all-code-is-slop-inverted-trust-pyramid-f1004a018af8.png)

在这个类比中，**代码库结构、施加的约束和设置的护栏，就是新代码围绕生长的“水泥地基”**。

因为代码库是 Agent 最主要的输入，很多 Agent 会默认沿用现有仓库的写法
- 好的范式会被复用，但任何临时方案（workaround）、反模式（anti-pattern）、废弃代码和技术债务，同样会被下一个 Agent 直接复制


![Pasted image 20261130165539](/images/all-code-is-slop-inverted-trust-pyramid-c34dbeb69f93.png)


这就像花园里长出了杂草或出现了害虫，在你察觉之前，它们就已经蔓延到了各个角落。

因此，软件工程师的工作越来越像“园艺”：把代码库**本身的质量**拉高、及时**清理杂草**并**完善护栏**，是最值得投入精力的环节。



#### Dune

**Dune** 是他们为 Grok Bot 创建的客户端框架（类似 Electron 版的 Next.js），用来落地**有机架构**的理念。它在技术上并不花哨，核心价值在于把桌面端开发踩过的坑编码成了**框架级约束**（`app framework` + `one folder per feature` + `strict import bans` + `no comments in code`）：

![Pasted image 20261130182516](/images/all-code-is-slop-inverted-trust-pyramid-a6efbb56b576.png)

例如 React 的 `useEffect` 极易被误用，Agent 也不擅长拿捏边界。他们的做法是在业务代码里直接禁用 `useEffect`，只允许封装在 Dune 框架内部，从而从根本上消灭这类 Review 问题。

> 这和no comments原则类似，agent用不好注释，反而容易扩散错误模式。

接下来针对 目录结构展开，这也是我关心的事情

![Pasted image 20261130183707](/images/all-code-is-slop-inverted-trust-pyramid-17ce317505d9.png)


目录本身就是一种形式的context ，他们对 模块之间的依赖写了明确的lint约束

![Pasted image 20261130184026](/images/all-code-is-slop-inverted-trust-pyramid-132435cfa4f0.png)

他们在 Cursor 上看到的一个anti-pattern，Cursor 是一款 Electron 应用，就是agent经常把主线程代码导入渲染线程，这会导致任务冗长和卡顿。

因此Dune 通过顶层目录 `electron-renderer/` 与 `electron-main/` 显式表达进程边界（共享类型单独放在 `shared/`），并用依赖图分析器与 Lint 规则严禁跨进程 import。

> 但是 这个anti-pattern 估计在 Electron这种 app frame会很常见，因此约束了导入规则，但不清楚在 其他背景，深度学习等等模式是否常见，但是可以很确定的是，agent没有那么 大局观，更像局部单点修复型容易出现这些情况


#### no-comments

然后是no-comments 的规则的引出
![Pasted image 20261130184510](/images/all-code-is-slop-inverted-trust-pyramid-1c36613b62b6.png)

演讲举了一个计时器案例——一次很小的 `setTimeout(..., 0)` 临时修复因为写了注释，会被agent当成正确的修复方式，被 Agent 复制到共享模块并蔓延到 183 处，导致大量 GC 和严重卡顿

> 这其实是反对 quick fix 的反面案例。有一些 quick fix 反而是引入 bug，但是通常期望 agent quick fix 也有对应的 [/principle-fix-root-causes](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-fix-root-causes/SKILL.md)，我倾向 fix 默认手动运行这个，让 agent 从根因去解决而不是 quick fix



![Pasted image 20261130185311](/images/all-code-is-slop-inverted-trust-pyramid-9159633fd6a6.png)

因此他们在 Grok Bot 里吸取了教训，决定直接封禁 99% 的注释，因为 comments 很容易过时，而且人类现在也不看了，还给了 Agent 在解决一个困难问题时一个逃生的出口。
而且最头疼的是，这种 comment 是不可执行的，不像代码可以执行和验证。

> 针对 comments 在 Python、Shell、TS 中的拦截和清理，我发布了 [no-comments](https://github.com/AtticusZeller/no-comments)

简而言之，注释只保留无法在代码中体现的信息，代码作为第一表达。

![Pasted image 20261130191328](/images/all-code-is-slop-inverted-trust-pyramid-2d3ef1913057.png)
他们对于 codebase 和 static analysis 的一般原则是，对于修复 bug，会尽量变成确定性的 lint，或者调整更好的 API 设计和架构这两个层面。

> 每次修 bug 或纠正 Agent，优先走“架构消除 → 类型/Lint 拦截 → 行为测试 → 文档/规则兜底”的升级路径，对应 `pstack` 的 [`/correct`](https://github.com/cursor/plugins/blob/main/pstack/skills/correct/SKILL.md) 与 [`/principle-encode-lessons-in-structure`](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-encode-lessons-in-structure/SKILL.md)。

#### Python 项目如何落地第 1–2 层（目录、导入约束与测试结构）

在深度学习和科研代码里，跨边界乱 import（如 `policy/` 反向 import `train/`、推理热路径引入训练期重依赖）同样高频。下面这套面向 Python 项目的通用分层与工具组合，具体配置因仓库而异，适合按项目按需接入：

- **目录与模块设计（第 1 层）**：参照 [`/principle-boundary-discipline`](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-boundary-discipline/SKILL.md)（已直接从上游引入个人 skills），按职责和运行边界切分顶层目录（例如 `core/` 或 `domain/` 纯逻辑、`adapters/` 外部 IO/硬件/ROS/配置加载、`entrypoints/` CLI/训练脚本、`shared/` 公共类型）。所有校验、类型收窄和错误处理集中在系统边界完成，内部 `.py` 保持纯函数并只通过 `__init__.py` 暴露公共接口，及时删除旧实现与死代码。
- **导入关系与静态检查工具链（第 2 层）**：
  - `ruff`：常规 lint 与格式化，以及通过 `TID251`（`flake8-tidy-imports`）禁用特定高危 API。
  - `ty`（或 `mypy` / `pyright`）：类型系统约束，让非法状态写不出来。
  - [**tach**](https://github.com/tach-org/tach) 或 [**import-linter**](https://github.com/astral-sh/ruff/discussions/20699)：负责跨目录分层架构与模块依赖图检查（禁止循环依赖、禁止跨层 import、强制走公共接口），直接接入 pre-commit 和 CI。
- **测试模块结构（第 2 层）**：按速度与层级镜像拆分为 `tests/unit/`、`tests/integration/`、`tests/contract/`、`tests/regression/`，并可对 `tests/unit/` 同步施加导入边界检查（参考 [Kosli 的分层实践](https://www.kosli.com/blog/when_ai_writes_the_code_the_quality_bar_has_to_rise/)）。编写测试遵循 [`/principle-test-behavior-not-implementation`](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-test-behavior-not-implementation/SKILL.md)（同样已直接从上游引入）：只通过公共接口验证外部可观测行为，删除“破坏行为仍能通过”或“只改内部实现就挂”的脆弱测试。

### Verification

第 3 层是让 Agent 真正自治的关键，约 **70% 的 token** 消耗在这一阶段。代码审查的重心也随之转移：不再逐行读 diff，而是审查验证产物（录屏、截图、状态图、形式化结果）。这一层包含 **Runtime** 和 **Formal** 两条主线：

![Pasted image 20261130195033](/images/all-code-is-slop-inverted-trust-pyramid-8b7c6274f003.png)


#### Runtime Verification

跳出静态代码检查，让 Agent 像真实用户一样启动并操作应用（例如借助 Chrome DevTools 协议、CLI 或调试接口），获取可核查的外部证据。
- 核心结构是 **Feature Map + 可复用的自定义 CLI/driver**
![Pasted image 20261130200126](/images/all-code-is-slop-inverted-trust-pyramid-a396c69c2ac6.png)

- **Feature Map**：从用户视角描述系统有哪些功能、用户如何到达、什么现象证明它工作正常，为人类和 Agent 建立共享词汇表。
- **自定义 CLI / Driver**：**封装操作入口**，减少 Agent 每次摸索操作步骤消耗的 token，且驱动脚本本身可测试。

这里对应 `pstack` 中 [`/create-verification-skill`](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md)，适用于任意语言与形态（Web/Electron、CLI/TUI、后端服务、仿真/训练管线），标准骨架为 `.cursor/skills/verify-<app>/`：

| 模块 | 核心要求 |
| --- | --- |
| **`SKILL.md`（6 段）** | `Launch`（从空状态启动并确认真正 ready）→ `Doctor`（只读健康检查）→ `Drive`（稳定句柄/CLI 驱动）→ `Evidence`（明确捕获证据与副作用校验）→ `Cleanup`（只杀自己起的进程，绝不删证据）→ `Helpers`（封装好的可执行脚本）。 |
| **`features/`（Feature Map）** | `README.md` 索引 + 每个核心功能一个文档，固定 4 个 H2：`Sub-features`、`How to get to it (user POV)`、`Driving it with <harness>`、`Gotchas`。 |
| **配套技能** | 用 [`/maintain-verification-skill`](https://github.com/cursor/plugins/tree/main/pstack/skills/maintain-verification-skill) 同步更新地图；涉及性能或算法指标对比时，用 [`/benchmark-checklist`](https://github.com/cursor/plugins/blob/main/pstack/skills/benchmark-checklist/SKILL.md) 核查缓存污染、配置一致性与物理极限。 |

#### Formal Verification 与高阶测试

- **TLA+（模型检测）**：将多端通知等核心流程建模为状态机，穷举所有可能的状态迁移路径，检查不变量是否永远成立。
- **Lean（定理证明）**：对自研虚拟列表等关键算法做逐步逻辑证明，确保不存在闪烁或抖动。
- **Property-based Testing（基于属性的测试）**：使用 Bombadil 对运行中的 UI 做属性探索，发现人工用例未覆盖的边界 bug。

![Pasted image 20261130200948](/images/all-code-is-slop-inverted-trust-pyramid-6298c13b6e52.png)

> **关于适用领域的补充**：形式化验证并非只适用于前端，反而最契合**并发状态机、分布式协议、机器人控制调度**以及核心算法。配合 [`/create-formal-verification-skill`](https://github.com/cursor/plugins/tree/main/pstack/skills/create-formal-verification-skill)，Agent 极大降低了编写 TLA+ 模型与 Lean 证明的门槛（这块具体用法后续再单独探索）。

还分享了 [`/statechart`](https://github.com/cursor/plugins/tree/main/pstack/skills/statechart)，它从用户视角把状态机画出来，配合截图与录屏一起审阅。

![Pasted image 20261130204108](/images/all-code-is-slop-inverted-trust-pyramid-9a9f8dcbd5e1.png)

> 更像是教会 Agent 怎么看 Feature Map，再到驱动真实 app 的 CLI 获取对应的“证据”反馈给 Agent——也就是教会 Agent 如何参考手册并使用对应的 CLI 获取手册里面需要的证据。

在这些规范下面，我觉得算是非常规范的实现验证 pipeline，以至于大量的代码合并都可以很好地进行。
![Pasted image 20261130212636](/images/all-code-is-slop-inverted-trust-pyramid-bb8f56d2f55f.png)

### Prose and Human Review

- 第 4 层（`rules`、`skills`、`AGENTS.md`）是软规则，只在**需要人类判断力**（judgment）时使用
- 第 5 层（Human Review）是成本最高、应当留给高杠杆决策的环节。

**结合 `pstack` 对第 4–5 层的拆解**

- **`AGENTS.md` 写什么（保持极薄）**：只保留**无法用代码/Lint 强制的全局判断原则**、仓库**入口索引**，以及 [`/correct`](https://github.com/cursor/plugins/blob/main/pstack/skills/correct/SKILL.md) 要求的 **Rule Table**（记录每条规则及对应的强制检查工具）。一旦某类错误已被第 1–2 层彻底封死，就从 `AGENTS.md` 中删除对应条款。
- **什么沉淀为 `skills`（按需加载）**：只沉淀**重复出现 ≥ 2 次**的纠偏与多步工作流（一次踩坑只是轶事，不要急着固化）。日常可通过 [`/reflect`](https://github.com/cursor/plugins/tree/main/pstack/skills/reflect) 从会话历史提炼会改变未来决策的规则，通过 [`/automate-me`](https://github.com/cursor/plugins/blob/main/pstack/skills/automate-me/SKILL.md) 生成个人 `-mode` 技能；专用操作手册（如 `verify-<app>`、`babysit`、`shipping`）独立封装。
- **Human Review 的角色与心智模型转变**：从“逐行挑细节 bug 的人工 Linter”，转变为 **“决策与证据审计者（Auditor）” + “环境园丁（Gardener）”**。面对 PR 或长时运行任务，优先查看 [`/show-me-your-work`](https://github.com/cursor/plugins/blob/main/pstack/skills/show-me-your-work/SKILL.md) 产出的 `Attention` 风险提示与 `decisions.tsv`（时间、阶段、决策、理由、证据指针、结果），再查验运行时证据；只有发现架构腐化、验证盲区或重复犯错时，才下沉修改代码并用 `/correct` 升级护栏。

- **算法设计/研究类项目的特殊性**：在算法原型与复现阶段，设计方案（数学定义、实验假设、评估指标）处在最上层，它本质上是任务级 **Spec（输入契约）**，而不是零碎的 `AGENTS.md` 软规则。进入实现阶段后，张量 shape/dtype 与接口约束归第 2 层，实验管线自检与指标核查归第 3 层（`verify-<pipeline>` + `/benchmark-checklist`），代码结构依然靠第 1–2 层守住。

## Outer Loop

信任金字塔打磨的是 **Inner Loop（内环代码质量）**，而 **Outer Loop（外环自动化）** 负责把外部事件（X 反馈、Linear 工单、Slack 消息、定时任务、Datadog/Sentry 告警等）接入 Shared Team Bot（如 Grok Bot），自动触发内环开发与修复。

![Pasted image 20261130213120](/images/all-code-is-slop-inverted-trust-pyramid-f35952a91d08.png)

其实对于软件开发，我觉得用户的职责变为了把 inner loop 环境给 Agent 配置好，外部 trigger 自动化开发的 software factory。

核心前提是 **Don't automate a bad loop**：如果内环还在产出 slop，自动化只会更快地制造更多垃圾并浪费 token。只有内环足够可靠，才能做到发版自动触发全量应用 fuzzing、自动提修复 PR 甚至自动合并。
![Pasted image 20261130213102](/images/all-code-is-slop-inverted-trust-pyramid-4f67d2d95834.png)

**Outer Loop 的任务调度与并发配比（参考 `pstack`）**

结合 [07-overnight.md](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/07-overnight.md)、[autopilot-full.md](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/autopilot-full.md)、[shipping.md](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/shipping.md) 与 [`/swarm`](https://github.com/cursor/plugins/blob/main/pstack/skills/swarm/SKILL.md)，多 Agent 调度采用**三权分立 + 按独立 PR 切分**：

| 角色 | 数量与粒度 | 职责边界 |
| --- | --- | --- |
| **Coordinator（总控）** | 1 个（每个 Project 一条持久线程） | 不写代码；负责拆解队列、派发云端 Worker、维护全局状态与决策日志、汇总最终 verdict。 |
| **Owner Worker（实现）** | 1 个独立任务 / Issue = 1 个 Owner = 1 个 PR | 直接从 `trunk` 并行拉分支（尽量不 stack，强依赖才走 `autopilot-stack` / `shipping` 自底向上合入）；端到端负责实现、`/deslop`、`/no-comments`、自证、babysit CI 直到合入。 |
| **Verifier（验证/Review）** | 首次 code-ready 派 1 组 Swarm（N 个并行云端 Verifier）；后续小修/rebase 只派 1 个新鲜 Verifier | 与实现者严格隔离（Owner 绝不自证自合），独立跑真实产物输出 `PASS` / `PASS+NOTES` / `FAIL`；长任务审计可额外引入跨模型家族二审。 |

**流水线两条铁律**：

1. **每个阶段都有权叫停产线（Stop the line）**：Triage 判无效、Repro 无法复现、Fixer 判风险过高时直接止损，不把坏任务推给下游。
2. **阶段间只交接证据，不交接口头结论**：按“最小可独立验证单元”切分任务，给 `/loop` 明确的 pass/fail 终止条件，而非按固定时长运行。

## 个人落地：从 `pstack` 到 `AtticusZeller/skills`

听完这场演讲并拆完 `pstack` 后，我把参考它形成的个人工作流整理进了公开仓库 [AtticusZeller/skills](https://github.com/AtticusZeller/skills)。因为日常会跨 Codex、Claude Code、Pi 和 Antigravity 四个工具工作，我没有直接照搬 Cursor 绑定的插件形态，而是用一份 [manifests/skills.json](https://github.com/AtticusZeller/skills/blob/main/manifests/skills.json) 统一管理三层作用域（`global` 全局、`skillset` 脱离代码仓的任务组、`bundle` 按项目安装的专有技能）：通用工程原则直接复用上游 `cursor/plugins`（4 个 `principle-*`、`how`/`why`、`unslop`/`technical-writing`）和 [AtticusZeller/no-comments](https://github.com/AtticusZeller/no-comments)（`clean-comments`），涉及多工具适配、手动触发护栏或个人交付节奏的部分则在仓库里改写。

### 围绕信任金字塔的技能编排

整套技能仍然严格围绕倒置信任金字塔 L1–L5 分层，尽量把规则往确定性更高的层级推：

| 金字塔层级 | 个人落地技能 / 规则 | 解决的核心问题 |
| --- | --- | --- |
| **L1 Codebase** | 上游 `principle-boundary-discipline`、`principle-fix-root-causes`、`principle-encode-lessons-in-structure`；全局 `AGENTS.md` 中的范围与无注释约定 | 把边界纪律、根因修复和代码自表达定为默认基线，优先通过结构和接口压缩出错空间。 |
| **L2 Static Analysis** | [no-comments](https://github.com/AtticusZeller/no-comments)（`clean-comments`）、[repo-docs](https://github.com/AtticusZeller/skills/blob/main/skills/repo-docs/SKILL.md)、[correct](https://github.com/AtticusZeller/skills/blob/main/skills/correct/SKILL.md)、上游 `principle-test-behavior-not-implementation` | 用确定性检查兜住容易腐烂的软规则：拦截注释扩散；用 `repo-docs` 的 `check-docs.sh` 锁死 `README.md` 与 `AGENTS.md` 的职责和行数，并限定仓库文档只留 `<topic>-spec.md`、`experiments.md` 等代码无法还原的知识；同一类错误反复出现时通过 `/correct` 开护栏 issue，并要求先重现旧错证明新检查确实会拦截。 |
| **L3 Verification** | [create-verification-skill](https://github.com/AtticusZeller/skills/blob/main/skills/create-verification-skill/SKILL.md)、[eval](https://github.com/AtticusZeller/skills/blob/main/skills/eval/SKILL.md) | 为具体仓库生成跨工具的 `.agents/skills/verify-<repo>/` 与 Feature Map；同时把 L3 自证用回 skill 自身——新 skill 或大改合入前必须走 `/eval`，在隔离沙盒里跑真实任务并审计原始 transcript，不只信静态 lint 或 Agent 自述。 |
| **L4 Prose** | 全局薄规则（`common.md`）、[reflect](https://github.com/AtticusZeller/skills/blob/main/skills/reflect/SKILL.md)、文档与技能行数门禁 | 约束 `AGENTS.md`（目标 60 行 / 上限 100 行）和个人 `SKILL.md`（硬上限 80 行）保持极薄；会话结束后通过 `/reflect` 提炼长期教训并直接向源仓库提 draft PR，同时删掉已被 L1–L3 接管的废旧文字规则。 |
| **L5 Human Review** | [show-me-your-work](https://github.com/AtticusZeller/skills/blob/main/skills/show-me-your-work/SKILL.md)、[codebase-map](https://github.com/AtticusZeller/skills/blob/main/skills/codebase-map/SKILL.md) | 让人工审阅聚焦在决策与证据上：长任务在本地维护只追加的 `decisions.tsv`，交接前做 transcript 自审计并由不同模型家族做 `Attention` 风险扫描；摸清陌生代码库时用 `/codebase-map` 在 `/tmp` 生成绑定 commit 的临时结构图，不污染仓库。 |

### 内环交付 Workflow：三角色分离与护栏棘轮

实际跑起来时，我把早期由单个 skill 包办计划与实现的 `develop-feature` 拆成了**三角色分离**，把演讲里的“三权分立”直接落到了自己的日常 Inner Loop 里：

1. **Coordinator 定契约（[`/plan-issue`](https://github.com/AtticusZeller/skills/blob/main/skills/plan-issue/SKILL.md)）**：只读调研代码库（配合 `/how`、`/why`），写出一份带明确 `L1`–`L5` 验收命令与可观测 `Done` 标准的 GitHub Issue；涉及算法或研究工作时直接链接仓库里的 `<topic>-spec.md`，避免重复抄公式。在拿到我明确的 `[CONFIRMED]` 前，不写任何产品代码。
2. **Owner 独立交付（[`/ship-issue`](https://github.com/AtticusZeller/skills/blob/main/skills/ship-issue/SKILL.md)）**：严格按 `1 issue = 1 owner = 1 worktree = 1 PR` 在独立 worktree 里实现，按序跑完仓库的 L2 静态/测试门禁与 L3 运行时验证，按需同步 `repo-docs` 和 `show-me-your-work` 摘要，并在 PR 里附上绑定 `head_sha` 的实测证据、盯到 CI 变绿。一旦发现前提不成立或契约有缺口，立刻发 `[STOP-THE-LINE]` 交回 Coordinator；Owner 严禁自证，也不允许自合。
3. **独立 Verifier 冷启动验收（[`/verify-pr`](https://github.com/AtticusZeller/skills/blob/main/skills/verify-pr/SKILL.md)）**：由非作者 Agent 对照已确认 Issue 审阅全量改动，并在精确的 `headRefOid` 上独立重跑 L2/L3 门禁（纯 rebase 改动通过 `patch-id` 校验继承前一次结论），输出机器可读的 `[VERDICT: PASS / PASS+NOTES / FAIL]`。我只需要看 verdict、关键决策和 L5 项，再决定合并。

在交付闭环之外，日常靠两条反向棘轮不断把经验推向金字塔上层：单次会话里摸索出的长期规则走 `/reflect` 沉淀并顺手清理过时 prose；同一类错误在仓库里反复出现时走 `/correct`，立一个 guardrail issue 重新走一遍 `plan-issue → ship-issue → verify-pr`，把教训锁死在 L1–L3。

### 当前刻意没做的边界

- **形式化验证（TLA+ / Lean）与 `/statechart`**：目前暂未接入个人 skills 仓库，留待后续遇到并发状态机或机器人控制调度这类强不变量场景时再试。
- **Outer Loop 全自动无人值守流水线**：现阶段没有搭 Shared Team Bot，也不做外部事件自动发 PR / 自动合并。呼应演讲里的 **Don't automate a bad loop**，先把 Inner Loop 的信任金字塔门禁和三角色协作跑稳，比急着上外环自动化更重要。
