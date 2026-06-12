# HANDOFF: harness-architect Skill 设计上下文

> 本文档是从 Claude.ai 网页端对话迁移到 Claude Code 的接力文档。
> 读完本文档后，你（Claude Code 中的 Claude）应该能无缝接续之前的工作。
> 对话原始日期：2026-05-20

---

## 0. 快速理解（30 秒读完）

**用户在做什么**：设计一个叫 `harness-architect` 的 Claude Code skill。

**这个 skill 干什么**：当用户用 AI 开发一个项目时，**这个 skill 分析项目，输出一份 Markdown 报告**，告诉用户：
- CLAUDE.md 该怎么写（多长、写什么、不写什么）
- 该装哪些 hooks / skills / subagents
- 日常和 AI 协作的工作流是什么样
- 什么信号出现要警惕

**这个 skill 不干什么**：不写业务代码、不直接创建项目文件、只输出方案报告（HARNESS_PLAN.md）。

**用户的核心痛点**：基础差的新人用 AI 写代码很糟，不懂 harness 工程。资深开发者凭经验知道怎么搭 CLAUDE.md、用哪些 skill，但新人完全不知道这些 know-how 存在。

---

## 1. 已完成的产物（资产清单）

skill 完整目录结构：

```
harness-architect/
├── SKILL.md                              # skill 入口
└── references/
    ├── community-best-practices.md       # ⭐ 核心知识库（20 个洞察）
    ├── risk-matrix.md                    # 风险识别规则
    ├── skill-registry.md                 # Skill/Hook/Subagent 推荐池
    ├── profiling-questions.md            # 项目画像提问库
    └── report-template.md                # HARNESS_PLAN 报告模板
```

**这些文件用户应该已经放在项目里了**。如果在 `~/.claude/skills/harness-architect/` 或项目的 `.claude/skills/` 下，请先 `view` 一遍熟悉内容。

---

## 2. 关键设计决策（不要推翻）

### 2.1 部署目标
- **环境**：Claude Code（命令行，能读写文件）
- **输出**：Markdown 报告（HARNESS_PLAN.md），**不创建** CLAUDE.md 等项目文件
- **生成方式**：四阶段流水线（画像 → 风险 → 方案 → 报告）

### 2.2 知识库优先级
所有推荐**必须基于** `references/community-best-practices.md`，不要凭训练印象推荐。这个文件来自真实社区调研，权威性很高。

### 2.3 核心原则（来自 Anthropic 官方 + 真实样本）
1. Context 是核心约束
2. 少即是多（CLAUDE.md ≤60 行）
3. 能用 hook 强制的不靠文字劝说
4. 让 AI 能自验证 > 任何文字约束
5. harness 是演进的，不是一次写完
6. **默认引入 Karpathy 4 铁律**（57.4k⭐ 验证）
7. 中型以上项目必有 ASCII 架构图

### 2.4 项目分级（Level 1-4）
不同规模的项目用不同强度的 harness：
- **Level 1**（极简，<300 行）：CLAUDE.md ≤15 行，其他都不要
- **Level 2**（基础，300-2000 行）：CLAUDE.md ≤40 行 + TODO.md + 几个 hooks
- **Level 3**（标准，2000-10000 行）：分层 CLAUDE.md + rules + thoughts/ + subagents
- **Level 4**（高强度，10000+ 行）：完整体系 + CI 集成

**关键洞察**：**过度工程比工程不足更常见**，新人会想"全都要"。skill 要主动告诉用户"什么不要装"。

---

## 3. 知识库的 20 个洞察（按重要度排序）

### 来自 Anthropic 官方（洞察 1-10）
1. **Context 是核心约束**，性能随上下文填满下降
2. **150-200 指令上限**，超过模型开始忽略（HumanLayer 60 行基准）
3. **CLAUDE.md 是分层的**：全局/项目/本地/模块
4. **官方 include/exclude 表**：什么该写什么不该写
5. **让 AI 自验证是最高杠杆**：测试、截图、可运行输出
6. **Skills vs CLAUDE.md vs Hooks vs Subagents** 分工明确
7. **CLAUDE.md 应该"长出来"**：每次 AI 犯错让它自己写进去
8. **官方四阶段流**：Explore → Plan → Code → Commit
9. **5 大失败模式标准命名**：Kitchen Sink、Trust-then-Verify 等
10. **Path-scoped rules** 是 CLAUDE.md 的补充

### 来自真实社区样本（洞察 11-20）
11. **CLAUDE.md 4 类风格分野**：行为准则型/工程实操型/架构地图型/强约束流程型
12. **Karpathy 4 铁律**（57.4k⭐）：所有 AI 项目都该抄
13. **ASCII 架构图**（HumanLayer 模式）：5 行图胜过 100 行文字
14. **60% 上下文规则**：context 用到 60% 就 /clear
15. **Token 预算模式**（dokploy）：500/800/1500 三档
16. **强制选 persona 模式**（HumanLayer 12-factor）
17. **HumanLayer 6 命令工作流**：research_codebase → create_plan → implement_plan → validate_plan → describe_pr → commit
18. **thoughts/ 目录模式**：永久保留调研和计划
19. **Specialized research agents**：subagent 要细分（codebase-locator、analyzer、pattern-finder）
20. **Cloudflare 零废话风格**：成熟工程师项目 = 命令大全 + 验收清单

完整内容在 `references/community-best-practices.md`。**用户最关心的、最有 anchor 价值的是洞察 12（Karpathy）和 13（ASCII 图）**。

---

## 4. 用户的开放问题（待续）

用户在对话最后提到要分析两个具体项目：

```
F:\MyWork\工作\321CODE\ChaoJiDaoYan-seedance-v0.5\chao-ji-dao-yan-seedance-api
F:\MyWork\工作\321CODE\ChaoJiDaoYan-seedance-v0.5\chao-ji-dao-yan-seedance-web
```

这是一个**前后端分离的项目**（一个 API 后端 + 一个 Web 前端）。用户想让我们分析现有的提示词工程和 harness 工程有什么可取之处。

**接力时该做的事**：
1. `view` 这两个目录，重点看：
   - `CLAUDE.md`（如果有）
   - `.claude/` 目录（settings、rules、skills、commands、agents）
   - `.cursor/rules/`（如果用 Cursor）
   - `AGENTS.md`、`README.md`
   - `prompts/`、`docs/ai/` 等目录
2. 对照 community-best-practices.md 的 20 个洞察做评估
3. 特别关注**前后端协同**的部分：
   - 有没有共享 API 契约文档
   - 命名约定是否一致
   - 错误码/数据格式是否统一规范

---

## 5. 未来还可以做的事（用户提过但还没做）

按优先级：

### 高优先级
- **a) 用 skill 跑一个真实项目，看实际效果**（分析用户的 seedance 项目就是这件事）
- **b) 让 skill 自我升级**：每隔几个月调用 web_search 自动调研社区新动态，更新 community-best-practices.md

### 中优先级
- **c) 深挖每种语言 stack 的最佳 CLAUDE.md**（Go、Rust、Django、Rails 各搜 2-3 个样本）
- **d) 深挖每类项目的最佳 hooks 配置**（前端、后端、数据工程各一套）
- **e) 设计第二个 skill `harness-builder`**：读 HARNESS_PLAN.md 自动生成 CLAUDE.md 等具体文件

### 低优先级
- **f) 做"反面教材库"**：收集写得不好的 CLAUDE.md，让 skill 知道什么是坏味道
- **g) 真实跑出的 HARNESS_PLAN 案例**放到 `examples/` 目录
- **h) 红线自动检查**：扫代码看有没有违反 CLAUDE.md 约定

---

## 6. 重要的 URL 资源（核心引用源）

skill 的所有推荐都可以追溯到这些源头：

**Anthropic 官方**：
- https://code.claude.com/docs/en/best-practices
- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- https://code.claude.com/docs/en/memory

**真实项目样本**：
- https://github.com/multica-ai/andrej-karpathy-skills（57.4k⭐，Karpathy 4 铁律来源）
- https://github.com/humanlayer/humanlayer（ASCII 图、thoughts/、6 命令工作流）
- https://github.com/humanlayer/12-factor-agents（强约束 persona 模式）
- https://github.com/cloudflare/templates（工程实操型范本）
- https://github.com/abhishekray07/claude-md-templates（分层模板）
- https://github.com/josix/awesome-claude-md（真实项目汇总）
- https://github.com/MuhammadUsmanGM/claude-code-best-practices（11 套 stack 模板）

---

## 7. 用户的协作偏好（从对话中观察到）

- **追求扎实**：每次都要看到真实效果和真实依据，不接受"凭印象"
- **关注新人体验**：核心目标用户是基础差的新人和外行
- **重视演进**：不要一次性完美方案，要可持续维护
- **沟通风格**：直接、不要客套、要看实际产出
- **决策方式**：用结构化按钮（ask_user_input_v0）效率高，对话时用过

---

## 8. 接下来该做什么

**如果用户没有具体指令，先做这件事**：

1. 读完本文档
2. `view` skill 目录，熟悉所有 references
3. 问用户："我已经熟悉了 harness-architect 的全部上下文。你接下来想：
   - a) 分析 seedance-api 和 seedance-web 两个项目？（用户上次提到）
   - b) 继续完善 skill（深挖某个方向）？
   - c) 用 skill 跑一个真实项目演示？
   - d) 其他？"

**不要做的事**：
- 不要从零重新设计 skill
- 不要凭印象给推荐（必须基于 community-best-practices.md）
- 不要直接创建 CLAUDE.md 等用户项目文件（skill 只输出报告）
- 不要堆砌方案（Level 判断要保守）

---

## 9. 一句话总结

**这个 skill 的价值不在于"自动化生成脚手架"，而在于"把资深开发者的隐性 AI 协作经验显性化、可教育化"。它的核心资产是 community-best-practices.md 里的 20 个洞察，所有功能都围绕这个知识库展开。**
