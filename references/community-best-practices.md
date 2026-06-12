# Community Best Practices for AI Coding Harness

> 本文档基于 2026 年 Q1-Q2 真实社区资源提炼，是 harness-architect skill 推荐方案的**核心知识源**。
> 当 skill 需要做决策（"该不该建 MODULE.md"、"CLAUDE.md 多长合适"），优先查阅本文档。

## 更新日志

- **2026-06-12 v5**: 引入**证据等级体系**（🟢 官方 / 🟡 多源 / 🟠 单源）；新增洞察 30-35（源自花叔《Agent Skills 橙皮书》2026-04 + Anthropic skill-creator / Agent Skills 开放标准）；确立洞察编号稳定性规则；同期 SKILL.md 按洞察 30-31 自我重构（261 行 → ~80 行，references 改全按需加载）
- **2026-05-20 v4**: 新增洞察 29（工具组合按领域而非按技术栈选），并扩充 references 到 9 个文件（新增 mcp-registry.md + domain-presets.md），让 skill 能从"项目描述 → 工具栈推荐"
- **2026-05-20 v3**: 新增洞察 21-28，源自真实生产项目实战（Seedance 双仓，35+33 个 design-rules 文件 + 2 个分别 547/726 行的 CLAUDE.md + 1 个 107 行的多仓 ROOT CLAUDE.md），覆盖 per-module 规则分流、多仓 ROOT 导航、历史 bug 注解、反例硬约束、跨端常量同步、TODO 膨胀反例、hook 优雅降级、编号 checklist 等实战模式
- **2026-05-20 v2**: 新增 4 类 CLAUDE.md 风格分野、Karpathy 4 铁律、HumanLayer 架构图模式、thoughts/ 目录模式、specialized research agents 模式（基于 7 个真实样本）
- **2026-05-20 v1**: 初版，基于 Anthropic 官方文档和 abhishekray07/claude-md-templates

---

## 来源（Source-of-Truth 排序）

按权威度和信息质量排序：

1. **Anthropic 官方** — Claude Code Best Practices ([code.claude.com/docs/en/best-practices](https://code.claude.com/docs/en/best-practices))
2. **Anthropic 官方** — Effective Context Engineering ([anthropic.com/engineering/effective-context-engineering-for-ai-agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
3. **Anthropic 官方** — Memory and Project Configuration ([code.claude.com/docs/en/memory](https://code.claude.com/docs/en/memory))
4. **HumanLayer** — Writing a Good CLAUDE.md
5. **Boris Cherny**（Claude Code 创造者）— 个人 setup + 团队 tips
6. **abhishekray07/claude-md-templates**（188 ⭐）
7. **MuhammadUsmanGM/claude-code-best-practices** — 11 套真实 stack 模板
8. **ChrisWiles/claude-code-showcase**（5.2k ⭐）
9. **awesome-claude-md** & **awesome-claude-code** — 真实开源项目 CLAUDE.md 汇总

---

## 证据等级与编号规则（v5 新增）

每条洞察按证据强度分级，**推荐时必须连同等级一起引用**：

| 等级 | 含义 | 适用态度 |
|------|------|---------|
| 🟢 官方 | Anthropic 官方文档 / 官方工具直接来源 | 可作为硬依据 |
| 🟡 多源 | ≥3 个独立社区样本交叉验证 | 可靠，但注意场景适配 |
| 🟠 单源 | 单个项目 / 作者的实战经验（n=1） | 作为参考实践，不要无脑套用 |

**编号稳定性规则**：洞察编号一经分配**永不复用**。洞察被推翻时保留编号、标注 `[已废弃]`
并写明原因——防止 cheatsheet / risk-matrix / report-template 中的交叉引用失效。

---

## 核心洞察 1-10（证据等级：🟢 官方 —— Anthropic 文档直接来源）

### 洞察 1：上下文是核心约束，不是越多越好

**原话**："Most best practices are based on one constraint: Claude's context window fills up fast, and performance degrades as it fills."

**含义**：CLAUDE.md、TODO.md、各种 rules 都在消耗 context。**塞得越多，AI 反而越容易忽略关键指令**。

**我之前的错误**：以为给 AI 越多约束越好。
**正确做法**：每一行都要回答"删掉它会不会让 Claude 出错？"，回答"不会"就删。

### 洞察 2：~150-200 条指令是模型的注意力上限

**原话**："Claude Code's system prompt already contains ~50 instructions. That's a third of the ~150-200 instruction limit frontier models can reliably follow."

**含义**：你的 CLAUDE.md + 各级 rules 加起来不应超过 100-150 条指令，否则会被忽略。

**HumanLayer 基准**：他们的项目 CLAUDE.md 保持在 **60 行以下**。
**社区基准**：单文件超过 80 行就开始降效。

### 洞察 3：CLAUDE.md 是分层的，不是单一文件

```
~/.claude/CLAUDE.md          # 全局（你个人偏好）
.claude/CLAUDE.md            # 项目（团队共享，commit 到 git）
./CLAUDE.local.md            # 本地（个人覆盖，gitignored）
src/auth/CLAUDE.md           # 模块（进入该目录时按需加载）
```

不同层放不同内容：
- **全局**：跨项目通用偏好（"总是跑测试"、"代码保持简洁"）
- **项目**：技术栈、命令、团队约定
- **本地**：你的终端、你的 MCP、你的编辑器
- **模块**：该目录特有的约定（如 auth 模块的安全要求）

### 洞察 4：CLAUDE.md 该写什么、不该写什么（Anthropic 官方表格）

| ✅ 应该写 | ❌ 不该写 |
|---------|---------|
| Claude 猜不到的 bash 命令 | Claude 读代码就能知道的事 |
| 与默认不同的代码风格 | 语言标准约定 |
| 测试命令和首选测试运行器 | 详细 API 文档（链接到 docs 即可） |
| 仓库礼仪（分支命名、PR 规范） | 频繁变化的信息 |
| 项目特有的架构决策 | 长篇解释或教程 |
| 开发环境的怪癖（必需环境变量） | 文件级代码描述 |
| 常见陷阱和非显然行为 | 自明的做法如"写干净的代码" |

### 洞察 5：让 AI 能"自验证"是最高杠杆

**原话**："Give Claude a way to verify its work. This is the single highest-leverage thing you can do."

**含义**：测试、截图、可运行的输出、linter——任何 AI 自己能跑、能对比的东西，效果远超你写的任何约束。

**对 harness 设计的启示**：与其写 100 条"不要做 X"，不如配置 1 个能自动检测"做了 X"的 hook 或测试。

### 洞察 6：Skills vs CLAUDE.md vs Hooks 的分工

| 机制 | 性质 | 何时用 |
|-----|-----|-------|
| **CLAUDE.md** | 建议性，每次会话加载 | 必须每次都知道的核心规则 |
| **Skills** | 按需加载，模型自主调用 | 偶尔用到的专门知识/工作流 |
| **Hooks** | 确定性，强制执行 | 每次都必须发生的事（如 lint）|
| **Subagents** | 独立上下文 | 大量读文件的调研、code review |

**关键规则**：能用 hook 强制保证的，不要靠 CLAUDE.md 文字劝说。

### 洞察 7：CLAUDE.md 应该"长出来"，不是"写出来"

**Anthropic 推荐流程**：
1. 跑 `/init` 让 Claude 根据代码库自动生成初始版本
2. **每次 AI 犯错后**，对用户说："Update CLAUDE.md so you don't make that mistake again"
3. 让 CLAUDE.md 像代码一样持续 review、修剪

**含义**：harness-architect 生成的初始版本不需要完美，**留出"自演进"接口**比一次写满更重要。

### 洞察 8：四阶段开发流——Explore / Plan / Code / Commit

这是 Anthropic 官方推荐的核心工作流：
1. **Explore**（Plan Mode）：只读代码，不改动
2. **Plan**（Plan Mode）：让 AI 出实现方案，用户审查
3. **Code**：执行方案
4. **Commit**：写 commit + PR

**对 harness 的启示**：AI_WORKFLOW.md 不要自己发明流程，**直接复用这个官方流**。

### 洞察 9：失败模式有标准命名

Anthropic 官方列出的 5 大常见失败模式（直接对应我们 risk-matrix 里的风险）：

| 官方名称 | 我们的风险标签 | 修复方式 |
|---------|---------------|---------|
| Kitchen Sink Session | 上下文流失 R1 | `/clear` between tasks |
| Correcting Over and Over | 失控复杂度 R5 | 两次纠正后 `/clear` 重开 |
| Over-Specified CLAUDE.md | （新增）注意力稀释 | 修剪 CLAUDE.md |
| Trust-then-Verify Gap | 幻觉 R4 | 提供测试/截图验证 |
| Infinite Exploration | 跨模块污染 R2 | 用 subagent 隔离调研 |

### 洞察 10：Rules（path-scoped）是 CLAUDE.md 的补充，不是替代

`.claude/rules/` 下的文件用 YAML frontmatter 配 `paths` glob，**只在 Claude 操作匹配文件时加载**：

```yaml
---
paths: ["**/*.test.ts", "**/*.spec.ts"]
---
# Testing Rules
- Use Vitest, not Jest
- Mock external services with msw
```

这就是为什么"模块级 rules"是可行的——不会污染全局上下文。

---

## 来自真实样本的 10 个新洞察（v2 新增 · 证据等级：🟡 多源 —— 7 个真实开源项目交叉）

以下洞察来自对 7 个真实开源项目 CLAUDE.md 的分析（2026-05-20）。

> **诚实标注**：洞察 12 的"Karpathy 4 铁律"源自 multica-ai/andrej-karpathy-skills 仓库的
> 二手整理，**并非 Karpathy 本人发布**；57.4k⭐ 证明的是流行度，不是权威性。
> 内容本身与 Anthropic 官方建议高度一致（这是它仍被默认推荐的原因），单条按 🟡 偏 🟠 对待。
> 洞察 14 的"60% 上下文规则"来源只有"社区实战经验"，无可考证的原始出处，按 🟠 对待。

### 洞察 11：CLAUDE.md 的 4 类风格分野

不同项目的 CLAUDE.md 是不同物种，需要分类处理：

| 风格 | 代表 | 内容主体 | 长度 |
|------|------|---------|------|
| **行为准则型** | Karpathy（57.4k⭐）| 通用 AI 协作原则 | 60-100 行 |
| **工程实操型** | Cloudflare templates | bash 命令 + 验证规则 | 100-200 行 |
| **架构地图型** | HumanLayer 主仓 | ASCII 图 + 模块说明 | 80-150 行 |
| **强约束流程型** | HumanLayer 12-factor | 强制 persona + 禁区 | 50-100 行 |

**对 skill 的启示**：新人项目通常需要**混合"行为准则型"和"工程实操型"**——前者解决 AI 通病，后者解决项目特殊性。

### 洞察 12：Karpathy 4 铁律（57.4k⭐ 验证）

任何 AI 项目都应该把这 4 条作为 CLAUDE.md 基础——它解决的是 AI 通病，不是项目特殊性：

1. **Think Before Coding（先思考再写）**
   - State your assumptions explicitly. If uncertain, ask.
   - If multiple interpretations exist, present them - don't pick silently.
   - If something is unclear, stop. Name what's confusing. Ask.

2. **Simplicity First（先求简单）**
   - Minimum code that solves the problem. Nothing speculative.
   - No features beyond what was asked.
   - If you write 200 lines and it could be 50, rewrite it.
   - Ask: "Would a senior engineer say this is overcomplicated?"

3. **Surgical Changes（手术式修改）**
   - Don't "improve" adjacent code, comments, or formatting.
   - Don't refactor things that aren't broken.
   - Match existing style, even if you'd do it differently.
   - The test: Every changed line should trace directly to the user's request.

4. **Goal-Driven Execution（目标驱动）**
   - Transform tasks into verifiable goals:
     - "Add validation" → "Write tests for invalid inputs, then make them pass"
     - "Fix the bug" → "Write a test that reproduces it, then make it pass"
   - Strong success criteria let AI loop independently.

**原始链接**：https://github.com/multica-ai/andrej-karpathy-skills

### 洞察 13：ASCII 架构图是 HumanLayer 的杀手锏

HumanLayer 在 CLAUDE.md 顶部放 5 行 ASCII 图：

```
Claude Code → MCP Protocol → hlyr → JSON-RPC → hld → HumanLayer Cloud API
                                                ↑
                                      ↑
                                TUI ─┘ └─ WUI
```

**作用**：5 行让 AI 一秒理解整个系统模块关系。比任何文字描述都有效。

**对 skill 的启示**：中型以上项目（Level 3+），HARNESS_PLAN 应该**强制要求 CLAUDE.md 顶部画 ASCII 架构图**，并给生成示例。

### 洞察 14：60% 上下文规则

社区实战经验："Don't let context exceed 60% before /clear"。

超过 60% 后 AI 表现明显下降，留 40% 给后续工作。

**对 skill 的启示**：在 AI_WORKFLOW 段落明确写入"60% 阈值"规则。

### 洞察 15：Token 预算模式（dokploy）

dokploy 项目给每类文件明确**标了 token 预算**：

- 通用标准（copilot-instructions.md）：~500 tokens
- 扩展文档（AGENTS.md）：~800 tokens
- Skills：按需加载

**对 skill 的启示**：HARNESS_PLAN 应该不只写"≤60 行"，更精确的是给 **token 预算**。新人最反直觉的认知是 CLAUDE.md 不是"越详细越好"，而是"严格预算"。

### 洞察 16：强制选 persona 模式（HumanLayer 12-factor）

激进做法：CLAUDE.md 开头**强制 AI 必须先选一个 persona**，不选不许干活：

```
You CANNOT proceed without adopting a persona.
DO NOT PROCEED WITHOUT SELECTING A PERSONA.

Choose one:
- Developer Agent - For coding, debugging, implementation
- Code Reviewer Agent - For reviewing changes
- Rebaser Agent - For cleaning git history
- Merger Agent - For merging branches
- Multiplan Manager - For orchestrating parallel work
```

**适用场景**：业务复杂度高、多任务类型并存的项目（Level 3+）。

### 洞察 17：HumanLayer 6 命令工作流（社区事实标准）

HumanLayer 团队的 6 个 slash command 已成为社区参考标准：

1. `/research_codebase` — 调研代码库
2. `/create_plan` — 出实施方案
3. `/implement_plan` — 执行方案
4. `/validate_plan` — 验证实施
5. `/describe_pr` — 生成 PR 描述
6. `/commit` — 提交

**对 skill 的启示**：可推荐用户安装 HumanLayer 的命令包作为"成熟工作流"。Level 2+ 项目都可受益。

### 洞察 18：thoughts/ 目录模式（HumanLayer）

HumanLayer 维护了一个 `thoughts/` 目录：

```
thoughts/
└── shared/
    ├── research/
    │   └── 2025-01-08-ENG-1478-parent-child-tracking.md
    └── plans/
        └── 2025-01-08-feature-name.md
```

**关键**：用 ticket 号 + 日期命名，**永久保留**。下次类似任务，AI 可以查阅历史调研，避免重复工作。

每个文件有 YAML frontmatter（date、researcher、git_commit、branch、topic、tags、status）。

**对 skill 的启示**：这比简单的 DECISIONS.md 更强大。Level 3+ 项目推荐 thoughts/ 模式。

### 洞察 19：Specialized Research Agents 模式

HumanLayer 维护 6 个**职责非常细分**的 subagent，而不是一个"通用助手"：

- `codebase-locator` — 找文件
- `codebase-analyzer` — 分析实现
- `codebase-pattern-finder` — 找模式
- `thoughts-locator` — 找历史调研
- `thoughts-analyzer` — 分析历史决策
- `web-search-researcher` — 搜外部资源

**对 skill 的启示**：subagent 推荐时，不要推荐"general-purpose code reviewer"，而是细分到具体职责。一个 subagent 解决一个具体问题。

### 洞察 20：Cloudflare 风格——零废话的工程实操

Cloudflare templates 的 CLAUDE.md 几乎全是 bash 命令和验证规则，没有任何"原则性"内容。例如：

```markdown
# Check all templates and code quality
pnpm run check

# Fix formatting and linting issues automatically
pnpm run fix

# Run all tests (includes template validation)
pnpm run test

## Template Requirements
- Demonstrates practical use case, not just technology showcase
- Uses at least one Worker binding (D1, KV, R2, Durable Objects, etc.)
- Has clear visual UI that shows what the template does
```

**对 skill 的启示**：对于**成熟工程师 + 成熟项目**，CLAUDE.md 应该是"命令大全 + 验收清单"，不需要 Karpathy 4 铁律那种通用原则（他们已经知道）。判断依据是用户经验水平。

---

## 来自真实生产项目实战的 8 个新洞察（v3 新增 · 证据等级：🟠 单源 —— Seedance 双仓，n=1）

以下洞察基于对一个**真实双仓库工作区（Seedance 2.0 v0.5）**的深度扫描，
有 ~13k LoC + 547/726 行 CLAUDE.md + 35+33 个 design-rules 文件的实战支撑。
解决的是 20 洞察未直接覆盖的"中大型项目落地"问题。

> **重要说明**：本批洞察的样本量小于洞察 11-20（7 项目样本）。但 Seedance 项目
> 自身有完整的"前后端 + 多模块 + 长周期演化"特征，能验证某些大型项目专属的模式。
> 跨项目验证仍是 TODO，请优先**作为参考实践**，不要无脑套用到所有项目。

### 洞察 21：per-module 设计规则文件（design-rules/{slug}.md）

**核心痛点**：项目变大后 CLAUDE.md 必然超过 60 行（Karpathy 基准）；如果坚持塞进去就被忽略，
如果不写就丢失重要约束。**Seedance 的解法**：建立 `docs/design-rules/{module-slug}.md` 目录
专门承载 per-module 业务规则，CLAUDE.md 只承载架构级 / 跨模块约定。

**强结构化模板**（5 段固定顺序）：

```markdown
# {模块名} 设计规则

## 1. 适用范围
| 层 | 受约束的实体 |
|---|---|
| 后端表 | xxx_tasks |
| 后端模型 | app/models/xxx.py::XxxTask |
| 后端 schema | app/schemas/xxx.py |
| 后端 worker | app/services/xxx/worker.py |
| 前端 store | src/store/useXxxStore.ts |
| 前端 hook | src/features/xxx/hooks/useXxx.ts |
| UI 入口 | components/XxxBuilder.tsx::handleXxx |

## 2. 核心原则（编号即不变量）
1. **{硬约束 1}** — 一行一条，编号 1./2./3.
2. **{硬约束 2}** ...

## 3. 数据契约
{字段类型 / 索引 / 状态机 / 唯一约束 / 排序口径}

## 4. 跨层接口
{请求/响应 schema / 路由顺序 / 与其它模块的依赖}

## 5. 反例（明确禁止）
- ❌ {禁止行为 1}
- ❌ {禁止行为 2}
```

**CLAUDE.md 中的 hand-off 决策表**（强制写入）：

| 触发场景 | 操作 |
|---------|------|
| 新增一个端到端业务模块 | **必须**创建 `docs/design-rules/{slug}.md` |
| 修改既有模块的字段语义 / API 契约 / 状态机 | **必须**同步更新对应规则文件 |
| 仅做实现 bug 修复（不改契约）| 不需要改规则文件 |
| 跨模块通用约定 | 写在 CLAUDE.md，不进 design-rules |

**与洞察 18 (thoughts/) 的区别**：
- thoughts/ 是 **永久档案**（research/plans），按 ticket 号 + 日期命名，**永不修改**
- design-rules/ 是 **活的规范**（rules per module），按 module slug 命名，**就地更新**
- 两者可并存：thoughts/ 记录"我们当时为什么这么做"，design-rules/ 是"现在必须遵守的契约"

**判断 Level 触发**：项目超过 ~3-5 个端到端业务模块时该建。Level 3+ 强推荐。

### 洞察 22：多仓 / monorepo 工作区 ROOT CLAUDE.md（导航型）

**洞察 3 的多仓延伸**：当工作目录是"多个独立子项目的工作区"（如前后端分仓、monorepo 含多个 service）时，
**根目录的 CLAUDE.md 应该是"导航 + 跨端协作"型，明确告诉 AI 子项目的 CLAUDE.md 更权威**。

**ROOT CLAUDE.md 模板**（约 100-150 行）：

1. **仓库结构表** — 每个子项目的角色与技术栈
2. **深入工作前先读哪里** — 链接到各子项目 CLAUDE.md，明确说"它们比本文件权威"
3. **全局约定** — 跨端必同步的事（语言、Git 分支、schema 同步、共享常量）
4. **启动整套系统** — 多终端启动命令
5. **常用命令速查** — 各端的命令分组
6. **跨端协作模式** — 必须同步改两个仓库的 N 类改动 checklist
7. **重要陷阱** — 跨端最易踩的坑（路由顺序、provider 解析等）

**反模式**：在 ROOT CLAUDE.md 里抄子项目的内容 → 三份文档不一致 → AI 困惑。

**真实证据**：Seedance ROOT CLAUDE.md 107 行，明确写"切到子项目目录工作时必须先读对应 CLAUDE.md（比本文件权威得多）"——这种"自降权威"的导航是反直觉但正确的设计。

### 洞察 23：历史 bug inline 注解（含 commit SHA 锚点）

**核心痛点**：架构演进过程中踩过的坑很容易在重构时再次踩中。ADR 太重，commit message 又难发现。

**Seedance 的解法**：在 CLAUDE.md 描述某个机制时**直接 inline 写历史 bug**，并附 commit SHA：

```markdown
**默认供应商解析**：`get_*_provider()` 均按 `显式传入 > DB system_config > env settings` 解析。
（历史 bug：`get_text_provider` 曾漏接 system_config 导致管理员把默认模型改成豆包但后端仍走
DeepSeek，已于 06dee5e 统一修复。）
```

**模板**：`（历史 bug：<触发条件> 曾导致 <后果>，已于 <commit-sha> 修复。）`

**为什么有效**：
- AI 看到注解时**正在编辑相关代码**，比翻 ADR 更及时
- commit SHA 可点击追溯（GitHub / GitLab 都支持）
- 不会成为大量信息——只挂在真正踩过坑的地方
- 比"做 X 时小心 Y"的泛泛警告更精准（有具体的因果链）

**判断写不写**：踩过的坑如果**重构时大概率会被再次踩中**，就写。

### 洞察 24：反例 section（反归约硬约束）

**核心洞察**：在 design-rule / CLAUDE.md 的每个模块约束后专门留一个 **"反例"** section，
明确列出"不要那样做"。

**为什么反归约比正向约束更精准**：
- 正向约束（"该这样"）可能有无数种实现方式，AI 容易"创新"
- 反例（"不要那样"）边界清晰，AI 一眼能识别是否越界
- 实战中往往是"AI 复制了某种自然但错误的模式"，反例直接拦截

**模板**：

```markdown
## 反例（明确禁止）

- ❌ 在 worker 内复用 endpoint 注入的 Session — 必须独立 `with Session(engine) as s:`
- ❌ 在路由层做 LLM 调用 — 必须 enqueue 后立即返 202，所有重活在 worker 里
- ❌ 让 worker 返回错误时直接抛异常 — 必须捕获并 `_persist_terminal(error_msg=...)`
```

**注意**：反例要**带原因或正确做法**，否则会让 AI 知道"不要" 但不知道"那该怎么"。

**真实证据**：Seedance 每个 design-rule 都有 5-10 条反例。在 `segment-plot-task-flow.md`
里反例与 7 个 worker race condition 直接对应。

### 洞察 25：Worked example（设计规则文档内嵌正反代码对比）

**核心痛点**：复杂操作（如列重命名、schema migration）的 SOP 单靠文字描述容易出错，
AI 看到泛泛"小心 X" 也学不会。

**Seedance 的解法**：每个高风险 SOP 文档都内嵌**完整的正反代码对比**：

```markdown
**Step 3**：审 autogenerate 输出（**这是错的，必须改**）

```python
# ❌ autogenerate 默认这样写 —— 会丢数据！
def upgrade() -> None:
    with op.batch_alter_table('users') as batch_op:
        batch_op.add_column(sa.Column('email_address', sa.String(length=200)))
        batch_op.drop_column('email')
```

**Step 4**：人工改写为重命名

```python
# ✓ 用 alter_column + new_column_name，数据保留
def upgrade() -> None:
    with op.batch_alter_table('users') as batch_op:
        batch_op.alter_column('email', new_column_name='email_address')
```
```

**判断写不写**：操作如果有**默认行为是错的、必须人工改正**的特征，就要写 worked example。

### 洞察 26：跨端枚举/常量的"自动导出"模式

**核心痛点**：前后端分仓项目最大隐患 = 同一个枚举（skill ID、错误码、配置 key）
两边各写一份，演进过程中漂移到不一致，bug 难定位。

**Seedance 的解法**：
- 后端是**单一权威源**（如 `app/skills/*` 目录或 `app/schemas/common.py` 枚举）
- 提供导出脚本（`scripts/export_skill_constants.py`）把权威源**生成成前端的 TS 文件**（`src/generated/skill-actions.ts`）
- 前端禁止硬编码枚举值，必须 `import { SKILL_IDS } from '@/generated/skill-actions'`
- 生成的文件标记 "AUTO-GENERATED, DO NOT EDIT"

**ROOT CLAUDE.md 的跨端协作 checklist 里强制提及**：
> "新增 AI skill → 后端 `app/skills/{id}/` 三件套 + 测试；跑 `export_skill_constants.py` 同步前端 `SKILL_IDS`。"

**判断**：项目跨多个仓库 / 跨语言（如后端 Python + 前端 TS）且有共享枚举时必做。

### 洞察 27：散落 TODO/plan 文件的"目录污染反例"

**反面教材**：Seedance Web 仓库根目录有 14 个散落的 `*.md`（`Myplan.md` / `TODO.md` / `TODO2.md` /
`todo3.md` / `todo4.md` / `todo5.md` / `P1-REMAINING.md` / `REFACTOR-PLAN.md` / `LANDING-AUTH-PLAN.md` /
`UX-REDESIGN-PLAN.md` / `frontend-plan.md` / `Seedance2.md` / `SECURITY-AUDIT.md` / `git-conflict-guide.md`）。
这是 thoughts/ 模式或 PRPs 模式出现**之前**的产物，是典型的"演进失败"痕迹。

**为什么有害**：
- AI 启动会扫根目录，碰到的所有 `.md` 都会变成"潜在的指令"
- 旧 plan 里的信息可能与现状矛盾（"TODO 1: 实现 X" — 但 X 已经实现）
- 根目录污染让真正的 README / CLAUDE.md 失去信号

**修正建议**：
- 已完成的 plan 移到 `.claude/PRPs/plans/completed/` 或 `thoughts/shared/plans/`
- 进行中的 plan 收敛到 **唯一一个 TODO.md**（或用 PR / Issue 管理）
- 散落的设计草稿 → 升格为 design-rule 或删除
- 在 ROOT CLAUDE.md 顶部明确写"任务计划在 X 目录，不要读根目录的散落 md"

**判断**：项目根目录的 `.md` 文件数量超过 5 个就该清理。这是"harness 演进失败" 的先行指标。

### 洞察 28：Hook 设计的"三档逃生口 + 优雅降级"原则

**核心痛点**：很多团队把 hook 当成万能守门员，结果 hook 过严 → 开发者 `--no-verify` 绕过成习惯 → hook 形同虚设。

**Seedance pre-commit hook 的设计原则**（值得抄）：

1. **快路径优先**：先 `git diff --cached` 看是否触及相关文件，无关改动直接放行（避免每次 commit 都跑全套检查）

2. **平台兼容性优雅降级**：
   ```bash
   if ! command -v uv >/dev/null 2>&1; then
       echo "[pre-commit] 警告：未在 PATH 中找到 uv，跳过检查。" >&2
       exit 0  # 不阻塞 commit，仅警告
   fi
   ```
   Windows Git Bash 不继承 PowerShell PATH 是常见问题，宁可放行也不阻塞。

3. **三档逃生口**（写在 hook 失败的错误消息里）：
   ```
   修复路径：
     方式 A（最常见）—— 生成新 migration
     方式 B —— 本地 DB 升级到最新 head
     方式 C —— 紧急绕过（不推荐，下次 review 必查）：
         git commit --no-verify
   ```

4. **错误消息直接指向 design-rule**：
   ```
   详见 docs/design-rules/database-migration.md「开发流程」章节。
   ```

5. **README.md 明确说"hook 不是完整守门"**：
   列出 hook **会** 拦下哪些场景 + **不会**拦下哪些场景（假阳性 / 假阴性矩阵），
   让开发者建立正确预期。

**对比反模式**：
- ❌ 跑完整 lint + typecheck + test 每次 commit → 慢 → 全员 `--no-verify`
- ❌ 失败消息只说"check failed" 不给修复路径 → 开发者只能猜
- ❌ 假装 hook 是 100% 守门 → 真正出问题时无人警觉

**判断**：Level 2+ 项目至少一个 pre-commit hook，遵循上述 5 原则。

---

### 洞察 29：工具组合按"项目领域"选，不是按"技术栈"选 🟠

**核心痛点**：新人配 Claude Code 环境时常按技术栈装工具——"我用 React → 装 React 相关 skill"、
"用 Python → 装 Python 相关 skill"。但**真正决定 AI 协作质量的不是技术栈，是项目领域**。

**真实对照**：

```
项目 A：用 React + TypeScript 做 AI 视频生成 SaaS
项目 B：用 React + TypeScript 做电商 dashboard

技术栈完全一样，但需要的工具组合完全不同：

A 需要：fal-ai MCP（生视频）+ claude-api skill（prompt caching）+ cost-aware-llm-pipeline
B 需要：stripe MCP（支付）+ playwright（E2E 结账流）+ customer-billing-ops skill
```

按"我用 React"匹配工具，会把 A 装上一堆电商场景用的 skill，把 B 装上一堆 AI 生成的 skill，
全军覆没。

**正确原则**：

| 维度 | 决定什么 |
|------|---------|
| **项目领域** | 装哪些 MCP（业务能力）+ 哪些业务 skill |
| **技术栈** | 装哪些语言 skill（lint / format / 语言特性）|
| **Level** | CLAUDE.md 长度 + 测试覆盖率 + design-rules 是否启用 |

**决策口诀**：
> 能力按领域选，规范按技术栈选，质量按 Level 选。

**适用范围**：项目启动期（决定装哪些 MCP / skill）。已有项目不强制重组。

**对应实现**：本 skill 的 `references/domain-presets.md` 收录了 10 个常见领域的标配组合表，
配套 `references/mcp-registry.md` 提供 MCP 详细介绍。**Level 3+ 项目启动期必读这两个文件**。

---

## 附加发现：编号 checklist 比 prose 更可强制（小洞察）

Seedance CLAUDE.md 里所有"跨模块强制约定"都用编号 checklist：

```markdown
**强制约定（后端）**：
1. 任务表必含字段：id / user_id / status / progress_* / result_* / ...
2. Worker 用独立 session，状态机推进必须通过 `UPDATE ... WHERE status='pending'`
3. 积分扣费在 LLM 调用**成功后**才扣；失败路径绝不扣
4. 路由注册顺序：任务路由必须在 catch-all 之前 include
5. 同业务并发去重：UNIQUE partial index ON (user_id, business_key) WHERE status IN ('pending','running')
6. ...
```

**为什么有效**：
- 编号让 AI 在 PR review 时可以精准引用："违反约定 #3"
- 比 prose（"需要注意扣费时机、worker session 隔离..."）更难被忽略
- 用户也能在 commit message 里写 "fix: 修正约定 #3 的扣费时机"

**适用范围**：跨模块通用约定、跨端协作 checklist、安全/钱袋相关的硬约束。

---

## 来自《Agent Skills 橙皮书》的 6 个新洞察（v5 新增）

来源：花叔《Agent Skills 橙皮书》（2026-04，作者 27 个生产级 Skills 实战）。
其中与 Anthropic 官方架构 / 官方工具一致的标 🟢，作者单源经验标 🟠。

### 洞察 30：SKILL.md 正文的"金发姑娘区间"——500-2000 字 🟠

太短（<500 字）AI 不知道你的标准（"简洁一些"vs"不超过 15 字"）；
太长（>3000 字）关键信息被稀释，执行准确率明显下降——作者 5000 字的 skill 实测执行效果反而差。

**判据**：超过 3000 字 → 拆成两个 skill。短而精 > 长而全。

**对 harness 的启示**：推荐用户自建 skill 时按这个区间审；本 skill 自身 v5 重构的直接依据。

### 洞察 31：渐进式披露三层加载（L1 元数据 / L2 正文 / L3 资源）🟢

来源：Anthropic Agent Skills 开放标准架构（agentskills.io）。

- **L1 预加载**：启动只读 frontmatter（~100 词/skill），27 个 skill 也只占一两千 token
- **L2 按需加载**：触发后才载入 SKILL.md 正文（建议 500 行以内）
- **L3 深度加载**：references / scripts / assets **真正用到才读**

**启示**：skill 的 references 文件必须按需读，"启动即全文必读"的设计是反模式
（本 skill v4 之前的阶段 0 即反例，v5 已修正）。

### 洞察 32：description 是触发器——触发词要丰富、要含口语表达 🟡

来源：橙皮书实战 + Anthropic skill-creator Benchmark 模式的设计目标互证。

- description 决定加载与否：列**明确触发词** + **口语化说法**（"帮我改改"也应触发审校）
- 营销话术不帮助触发，是纯噪音——description 里每个字都该为"什么时候加载我"服务
- 多 skill 触发词重叠 → AI 选错或都不选。设计互不重叠的触发条件，必要时声明优先级

### 洞察 33：skill 设计 5 原则 🟠

作者从 27 个生产 skill 提炼，每条都是踩坑后的修正：

1. **先确认再动手**——重要决策给 3-4 个方案等用户选（AI 自选方向写了 2000 字才发现错 = 全废 + 上下文被污染）
2. **边做边存**——每阶段产出写文件；文件是 skills 流水线之间的传送带，会话断了能从文件恢复
3. **模块化可组合**——一个 skill 只做一件事；4000 字的"全流程大杂烩"拆成 5 个后反而好用
4. **给选择不给答案**——每个方案必须有**至少一条诚实的劣势**；全是优点 = 什么都没说
5. **放大你而不是替代你**——AI 标记 + 建议，人决策；自动改 15 处里会有 7 处被"改坏"

### 洞察 34：6 种 skill 设计模式 🟠

| 模式 | 适用 | 核心结构 |
|------|------|---------|
| 检查清单型 | 审校 / review / 体检 | 输入→逐项检查→标记问题→**带修改动作** |
| 多方案选择型 | 选题 / 方向 / 策略 | 生成 3-4 个真正不同的方案→展示优劣→等选择 |
| 多阶段流水线型 | 端到端工作流 | 阶段→检查点→阶段；每阶段产出文件；**任意阶段可恢复** |
| 外部 API 集成型 | 调外部服务 | 拆小步骤 + 记录已知的坑 + 密钥走环境变量 |
| 多 Agent 协作型 | 大规模并行 | 子任务真正独立才并行；用文件/git 协调，不要 master agent |
| 思维蒸馏型 | 人物视角 / 领域方法论 | 多维采集→三重验证→框架（不是语录）+ 诚实边界 |

真实 skill 多为 2-3 种模式的组合。检查清单型的关键：条目具体到可执行
（"删除以下词汇：说白了、简单来说"），不是正确的废话（"语言要自然"）。

### 洞察 35：Eval 思维——好 skill 的检验是"教了 AI 什么它原本不会的" 🟢

来源：Anthropic 官方 skill-creator 的 Eval 模式。

方法：生成测试用例，对比"有 skill"和"没 skill"两种情况的产出差异。
差异小 = skill 在教 AI 它本来就会的东西 = 该删。

**这给 CLAUDE.md 修剪提供了可操作的升级判据**：
"每行问删掉会不会出错"（洞察 1）是思想实验，Eval 是真测——对关键约束可以实际跑一遍对比。

---

## 值得读的真实项目

| 项目 | URL | 你能学到 |
|------|-----|---------|
| **andrej-karpathy-skills** | github.com/multica-ai/andrej-karpathy-skills | 极简通用原则的最佳示范 |
| **HumanLayer 主仓** | github.com/humanlayer/humanlayer | 大型 monorepo + ASCII 架构图 + thoughts/ 模式 |
| **HumanLayer 12-factor** | github.com/humanlayer/12-factor-agents | 强约束 persona 模式 |
| **Cloudflare templates** | github.com/cloudflare/templates | 工程实操型 CLAUDE.md 范本 |
| **abhishekray07/claude-md-templates** | github.com/abhishekray07/claude-md-templates | 分层 + 多语言模板 |
| **MuhammadUsmanGM** | github.com/MuhammadUsmanGM/claude-code-best-practices | 11 套 stack 模板 |
| **ChrisWiles showcase** | github.com/ChrisWiles/claude-code-showcase | 5.2k⭐，完整配置示范 |

---

## 真实项目的 CLAUDE.md 极简范例（Anthropic 官方示范）

```markdown
# Code style
- Use ES modules (import/export) syntax, not CommonJS (require)
- Destructure imports when possible (eg. import { foo } from 'bar')

# Workflow
- Be sure to typecheck when you're done making a series of code changes
- Prefer running single tests, and not the whole test suite, for performance
```

**注意**：这就 8 行。Anthropic 官方示范的 CLAUDE.md 就这么短。

---

## 决策矩阵：什么项目用什么强度的 harness

基于社区实践提炼出的 4 级强度：

### Level 1 - 极简（<300 行项目 / 单人 / 短期）
- `CLAUDE.md` ≤ 15 行
- 不需要 TODO.md、DECISIONS.md
- 不需要 rules
- 不需要 hooks
- **典型用户**：脚本、个人实验、一次性工具

### Level 2 - 基础（300-2000 行 / 单人或双人）
- `CLAUDE.md` ≤ 40 行（项目级）
- `TODO.md` 跟踪当前任务
- 1-2 个核心 hook（lint、typecheck）
- **典型用户**：个人项目、小工具、博客站

### Level 3 - 标准（2000-10000 行 / 小团队）
- 分层 CLAUDE.md：`~/.claude/`（全局）+ `.claude/CLAUDE.md`（项目，≤ 60 行）
- `.claude/rules/` 目录，按文件类型组织
- `TODO.md` + `DECISIONS.md`
- 关键模块加 `MODULE.md` 或子目录 `CLAUDE.md`
- Hooks 强制 lint / typecheck / 测试
- **关键阈值**：当 CLAUDE.md 自然超过 100 行 / 端到端业务模块 >3-5 个时，
  启用 `docs/design-rules/{slug}.md` 分流（**洞察 21**）；CLAUDE.md 回收为"架构地图 + 跨模块约定"
- 至少一个 pre-commit hook 遵循洞察 28 的"三档逃生口"原则
- **典型用户**：创业公司产品、中型开源项目

### Level 4 - 高强度（10000+ 行 / 多人 / 长期维护）
- 完整分层（全局 + 项目 + 多个模块 + local）
- 完整 `.claude/rules/` 体系
- `docs/design-rules/` 目录覆盖所有业务模块（洞察 21）
- 多仓 / monorepo 场景配套 ROOT CLAUDE.md（洞察 22）
- 自定义 skills（项目特有领域知识）
- Subagents（如 security-reviewer、test-writer）
- 跨端枚举/常量的自动导出脚本（洞察 26）
- CI 集成 Claude Code
- 完整失败模式预防机制
- 历史 bug 注解 + commit SHA 锚点（洞察 23）
- **典型用户**：大型开源项目、企业产品

---

## 推荐工作流（基于 Anthropic 官方 + 社区实践）

### 日常协作流（每次任务）

```
1. /clear（如果是新任务）
2. 用 plan mode：让 AI 先调研、再出方案
3. 用户审查方案（Ctrl+G 编辑 plan）
4. 切出 plan mode，让 AI 实现
5. AI 跑测试/lint 自验证
6. 用户最终 review，commit
```

### 关键纠错原则

**两次纠正规则**：同一个问题如果纠正了 2 次还没对，立即 `/clear` 重开，用更精确的 prompt 重新开始。

**自演进原则**：每次纠错后，让 AI 把"教训"写进 CLAUDE.md。

---

## 反模式清单（社区高频踩坑）

| 反模式 | 后果 | 修正 |
|-------|-----|------|
| CLAUDE.md 太长 | 关键指令被忽略 | 修剪到 60 行以下；或启用 design-rules 分流（洞察 21）|
| 写"做一个资深工程师" | 浪费 token，无效 | 删除，Claude Code 系统提示已涵盖 |
| 用 `@docs/api.md` 引用大文档 | 每次会话都加载，污染上下文 | 改成"需要时让 Claude 读 docs/api.md" |
| 用 CLAUDE.md 写格式规则 | linter 已经能做 | 改用 hook 跑 linter |
| 全局和项目 CLAUDE.md 重复规则 | 浪费 token | 去重 |
| 不停纠正 AI 同一个错误 | 上下文被污染 | `/clear` 重开 |
| 不给 AI 验证手段就让它写 | 看起来对实际有 bug | 必须配测试/截图 |
| 根目录散落 14+ 个 `*.md`（Myplan/TODO/TODO2/...）| 启动期被全部当作"潜在指令" | 已完成 → `PRPs/plans/completed/` 或 `thoughts/`；进行中 → 唯一 TODO.md（洞察 27）|
| 前后端各写一份枚举 | 演进漂移 → 难定位 bug | 后端单一权威源 + 自动导出脚本（洞察 26）|
| hook 失败只说 "check failed" | 全员习惯性 `--no-verify` 绕过 | 错误消息给 3 档逃生口 + 直接链接 design-rule（洞察 28）|
| 把模块业务规则全塞 CLAUDE.md | 超过 200 行后关键指令被忽略 | 启用 `docs/design-rules/{slug}.md`，CLAUDE.md 只留架构地图（洞察 21）|

---

## 给 skill 的关键启示

**当 skill 生成 HARNESS_PLAN.md 时**：

1. **不要堆砌**——参考 Level 1-4 的判断，匹配项目实际需要的强度
2. **强调演进**——告诉用户这只是起点，要持续修剪
3. **优先 hook 而非劝说**——能自动化的不要靠文字约束
4. **推荐官方流程**——Explore/Plan/Code/Commit 是经过验证的
5. **必含"修剪信号"**——告诉用户什么时候该删 CLAUDE.md 的内容
6. **每条推荐标 Level**——让用户知道哪些是基础、哪些是进阶
