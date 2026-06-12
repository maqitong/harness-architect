# HARNESS_PLAN.md（报告模板）

阶段 4 严格按模板填充。所有 `{{...}}` 必须替换为具体内容。

报告必须：
- 引用 community-best-practices.md 中的具体洞察编号 + 证据等级作为依据
- 明确标注每条推荐的等级（Level 1-4）
- 包含修剪信号（防止 harness 膨胀）
- 包含自演进指南

## 模板选择规则（v5 新增）

| 项目定级 | 用哪个模板 | 原因 |
|---------|-----------|------|
| **Level 1** | 下方"L1 精简模板"（报告 ≤60 行）| 给 300 行的脚本一份 9 章大报告，报告本身就是过度工程 |
| **Level 2-4** | 完整模板 | — |

---

## L1 精简模板

```markdown
# AI 协作方案（极简版）

> harness-architect 生成 · {{日期}} · Level 1
> 少即是多——这份方案没推荐的东西，是**故意**不推荐的（依据：决策矩阵 Level 1）。

## 你的项目

{{类型}} / {{规模}} / {{技术栈}}，{{维护者}}维护，AI 介入{{深度}}。

## 只需要做三件事

### 1. CLAUDE.md（≤15 行）

Karpathy 4 铁律（洞察 12 🟡）+ {{1-3 条项目特有命令/约束}}：

{{给出完整的、可直接粘贴的 CLAUDE.md 内容}}

### 2. Hook

{{0-1 个；有则给出生成方式，没有则明确写"不需要，项目规模不到"}}

### 3. 日常工作流

- 新任务先 `/clear`
- 同一问题纠正 2 次没对 → `/clear` 重开（🟢 官方）
- 每次 AI 犯错后："Update CLAUDE.md so you don't make that mistake again"（洞察 7 🟢）

## 什么时候回来重跑

规模超过 ~500 行 / 开始多人维护 / AI 反复犯同样的错 → 重跑 harness-architect 评估是否升 Level 2。
```

---

## 完整模板（Level 2-4）

```markdown
# AI 协作工程方案

> 由 harness-architect 生成 · {{日期}}
> 知识源：Anthropic 官方文档 + 社区高质量实践（HumanLayer、Boris Cherny、awesome-claude-md 等）
>
> ⚠️ **本方案是起点，不是终点**。harness 应该随项目演进持续修剪和补充。

---

## 一、项目画像

| 维度 | 评估结果 |
|------|---------|
| 项目类型 | {{...}} |
| 预期规模 | {{...}} |
| 技术栈 | {{...}} |
| 维护者数量 | {{...}} |
| 用户经验水平 | {{...}} |
| AI 介入深度 | {{...}} |
| 业务复杂度 | {{...}} |

**Harness 等级评定**: **Level {{1/2/3/4}}** — {{等级描述}}

> 等级判断依据：参考 community-best-practices.md "决策矩阵：什么项目用什么强度的 harness"
> 不要套用更高等级——过度工程比工程不足更常见。

---

## 二、识别出的关键风险

以下风险使用 Anthropic 官方失败模式命名，便于你搜索原始文档。

### 🔴 {{Risk Code}}: {{Risk Name}}
- **官方定义**: "{{原文}}"
- **本项目判断依据**: {{画像哪几个维度触发}}
- **如不处理后果**: {{...}}
- **依据**: community-best-practices.md 洞察 {{N}}

（按实际识别风险数列出，2-5 条，按严重度排序）

---

## 三、推荐的 Harness 组合

**核心原则**（洞察 6）：四类机制各司其职——
- CLAUDE.md：建议性，每次加载
- Skills：按需加载
- **Hooks：确定性强制（能用 hook 的不要靠文字劝说）**
- Subagents：独立上下文

### 3.1 CLAUDE.md 内容清单

**位置**: `{{.claude/CLAUDE.md 或其他}}`
**目标长度**: ≤ {{15/40/60}} 行（基于 Level {{N}}）
**Token 预算**: ~{{500/800/1500}} tokens（来自 community-best-practices.md 洞察 15）
**风格**: {{行为准则型/工程实操型/架构地图型/强约束流程型/混合型}}（参考洞察 11）

#### 3.1.1 基础部分（强烈建议所有项目都包含）

**Karpathy 4 铁律**（来自 57.4k⭐ 验证，洞察 12）——这部分直接抄作业：

```markdown
## AI Behavior Guidelines

### 1. Think Before Coding
- State assumptions explicitly. If uncertain, ask.
- Don't pick silently when multiple interpretations exist.
- If something is unclear, stop and ask.

### 2. Simplicity First
- Minimum code that solves the problem.
- No features beyond what was asked.
- If you write 200 lines and it could be 50, rewrite it.

### 3. Surgical Changes
- Don't "improve" adjacent code.
- Match existing style, even if you'd do it differently.
- Every changed line should trace to the user's request.

### 4. Goal-Driven Execution
- Transform tasks into verifiable goals.
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
```

#### 3.1.2 架构图（Level 3+ 必备，来自洞察 13）

放在 CLAUDE.md 顶部，让 AI 一眼看懂系统：

```
{{基于本项目画一个 ASCII 模块关系图}}
```

#### 3.1.3 项目特定部分

应包含（仅必要项，参照 Anthropic 官方 include/exclude 表）:

```markdown
# {{项目名}}

{{1-2 句项目核心信息}}

## Bash 命令
- {{Claude 猜不到的关键命令，如 npm run dev、pytest -k}}

## 代码风格（仅与默认不同的部分）
- {{...}}

## 工作流
- {{...}}

## 关键约束（项目特有）
- {{...}}
```

**禁止写入** CLAUDE.md（来自洞察 4，会稀释注意力）:
- ❌ Claude 读代码就能知道的事
- ❌ 语言标准约定
- ❌ 详细 API 文档（链接到 docs 即可）
- ❌ "做一个资深工程师"这类无效指令
- ❌ 已经被 hooks 强制保证的内容（如 lint 规则）

### 3.2 Hooks 配置（强制执行层）

**为什么用 hooks**: 洞察 6 — Hooks 是确定性的，每次必发生；CLAUDE.md 只是建议。

推荐配置:

| Hook | 触发时机 | 命令 | 解决什么风险 |
|------|---------|-----|------------|
| {{post-edit-lint}} | {{...}} | `{{具体命令}}` | {{R3}} |
| {{...}} | {{...}} | {{...}} | {{...}} |

**生成方式**: 在 Claude Code 里说 `"Write a hook that {{具体描述}}"`

### 3.3 Skills / Subagents（按需加载）

| 名称 | 类型 | 作用 | 调用时机 |
|-----|------|------|---------|
| {{...}} | {{Skill/Subagent}} | {{...}} | {{...}} |

### 3.4 辅助文件清单

| 文件 | 必要性 | 内容大纲 |
|-----|-------|---------|
| TODO.md | {{必要/可选}} | {{...}} |
| DECISIONS.md | {{...}} | {{...}} |
| {{...}} | {{...}} | {{...}} |

**重要**: Level 1 项目不需要 TODO.md 等辅助文件。**少即是多**。

### 3.5 MCP + 业务 skill 工具组合（v4 新增，按项目领域）

**项目领域识别**：根据画像 Q9 + Q10，本项目属于 `domain-presets.md` 领域 {{N}}：**{{领域名称}}**。

**为什么这个组合**：洞察 29 — 工具组合按领域选，不是按技术栈选。
本组合解决领域 {{N}} 项目的核心外部能力需求：{{外部能力需求}}。

#### 必装 MCP（基础能力）

| MCP | 用途 | 节省的工作量 |
|-----|-----|------------|
| `mcp__context7` | 实时文档查询 | 不用贴文档进对话 |
| `mcp__exa` | 网页搜索 | Level 2+ 几乎必备 |
| `mcp__{{X}}` | {{特定领域能力，如 fal-ai/stripe/playwright}} | {{省 N 行 client 代码}} |
| ... | ... | ... |

**详细介绍**：见 `mcp-registry.md` 对应章节。

#### 必装 skill

| skill | 类型 | 作用 |
|-------|------|------|
| `ecc:claude-api` | 必装（含 LLM 调用项目）| prompt caching + tool use 模式 |
| `ecc:tdd-workflow` | 必装（除非项目极小）| AI 协作必备保险 |
| `ecc:{{业务 skill 1}}` | 必装（领域特定）| {{...}} |
| `ecc:{{业务 skill 2}}` | 必装（领域特定）| {{...}} |
| ... | ... | ... |

#### 强推 skill（Level 2+ 加上）

| skill | 何时加 |
|-------|--------|
| `ecc:{{X}}` | {{...}} |
| `ecc:{{Y}}` | {{...}} |

#### 避雷（本领域容易装错的）

- ❌ {{反例 1，例：自己撸 fal-ai client 而不用 MCP}}
- ❌ {{反例 2}}
- ❌ {{反例 3}}

#### CLAUDE.md 的"AI 工具使用规则"段（直接抄）

```markdown
## AI 工具使用规则
- 查 {{X 库}} 最新 API → 用 `context7` MCP
- 做 {{业务场景 1}} → 用 `{{MCP X}}`，不要自己撸 client
- 做 {{业务场景 2}} → 用 `{{skill X}}`
- 用户贴截图报 bug → 用 `zai diagnose_error_screenshot`
```

这 4-6 行直接复制进 CLAUDE.md，让 AI 一启动就知道何时调哪个工具。

---

## 四、推荐的日常工作流

### 4.1 基础工作流（Anthropic 官方四阶段，洞察 8）

```
1. /clear (如果是新任务)
2. 进入 Plan Mode（按 Shift+Tab 进入计划模式）
   → AI 只读文件，不改动
3. 让 AI 出实现方案
   → 必要时 Ctrl+G 在编辑器里改方案
4. 退出 Plan Mode，执行方案
5. AI 自验证（跑 hook、测试）
6. 你 review，commit
```

### 4.2 进阶工作流：HumanLayer 6 命令法（Level 3+ 推荐，洞察 17）

社区已有成熟的 slash command 包，建议安装：

1. `/research_codebase` — 调研代码库
2. `/create_plan` — 出实施方案（产物存到 thoughts/shared/plans/）
3. `/implement_plan` — 执行方案
4. `/validate_plan` — 验证实施
5. `/describe_pr` — 生成 PR 描述
6. `/commit` — 提交

安装方式：参考 `github.com/jeffh/claude-plugins` 或 `github.com/humanlayer/humanlayer/.claude/commands/`。

### 4.3 关键纠错规则（来自 Anthropic 官方）

**两次纠正规则**: 同一问题纠正 2 次还没对 → 立即 `/clear` 重开，用更精确的 prompt。

**60% 上下文规则**（洞察 14）：context 用到 60% 就主动 `/clear`，留 40% 给后续工作。超过 60% 后 AI 表现明显下降。

**自演进规则**: 每次纠错后，对 AI 说：
> "Update CLAUDE.md so you don't make that mistake again."

这会让 CLAUDE.md 像代码一样持续生长。

### 4.4 调研规则（防 Infinite Exploration）

需要调研代码库时，**不要直接让 AI 读文件**，让它用 subagent：
```
"Use a subagent to investigate {{具体问题}}"
```

subagent 在独立上下文调研，回报摘要，不污染你的主对话。

**Level 3+ 项目**：考虑安装 HumanLayer 风格的细分 subagent（洞察 19）：
- `codebase-locator` — 找文件
- `codebase-analyzer` — 分析实现
- `codebase-pattern-finder` — 找模式

不要用"通用 code reviewer"，**职责越细，效果越好**。

### 4.5 长期记忆：thoughts/ 目录模式（Level 3+ 推荐，洞察 18）

建立 `thoughts/shared/` 目录，永久保留 AI 的调研和计划：

```
thoughts/
└── shared/
    ├── research/
    │   └── 2026-MM-DD-ENG-XXXX-{description}.md
    └── plans/
        └── 2026-MM-DD-ENG-XXXX-{description}.md
```

下次类似任务，让 AI 先查 thoughts/ 看历史调研，**避免重复造轮子**。

---

## 五、需要警惕的信号

出现以下信号时**停下来重新评估**：

- ⚠️ **CLAUDE.md 超过 {{60}} 行** → 修剪。每行问"删掉它 Claude 会不会出错？"
- ⚠️ **AI 反复忽略 CLAUDE.md 的某条规则** → 规则被噪音淹没了，要么删要么转成 hook
- ⚠️ **同一个 bug 改 3 次没修好** → 大概率设计问题，`/clear` 重开
- ⚠️ **AI 开始用你看不懂的语法** → 让它换简单写法
- ⚠️ **单文件超过 {{200}} 行** → 让 AI 拆分
- ⚠️ **AI 主动建议"重构一下"** → 警惕，新人项目最怕被拖进无止境重构
- ⚠️ **`/memory` 显示加载了太多文件** → CLAUDE.md 层级或 @import 有冗余

---

## 六、自演进指南

**Harness 不是一次写完的**（洞察 7）。建议节奏：

| 时机 | 动作 |
|-----|------|
| 每次 AI 犯错 | 让 AI 把教训写进 CLAUDE.md |
| 每周末 | 跑 `/memory` 看实际加载内容，修剪冗余 |
| 项目规模翻倍 | 重新跑 harness-architect 评估等级 |
| 团队规模变化 | 重新评估，可能要从 Level 2 升到 Level 3 |
| AI 反复忽略某规则 | 该规则要么删、要么转 hook |

---

## 七、下一步行动清单

按顺序执行（每个动作的预估时间已标出）：

- [ ] **1. 运行 `/init`**（2 分钟）让 Claude Code 生成基础 CLAUDE.md
- [ ] **2. 编辑 `.claude/CLAUDE.md`**（10 分钟）按本报告"3.1"修剪和补充
- [ ] **3. 配置 hooks**（15 分钟）按本报告"3.2"，直接让 Claude 写
- [ ] **4. {{创建辅助文件，按 Level 决定}}**（{{时间}}）
- [ ] **5. 安装推荐 plugins**（5 分钟）`/plugin` 浏览市场
- [ ] **6. 创建 subagents**（{{Level 3+ 才需要}}）按本报告"3.3"
- [ ] **7. 熟悉日常工作流**（看一遍本报告"四"）
- [ ] **8. {{规模阈值}}时回来重跑 harness-architect**

---

## 八、知识源回查

本方案的每条推荐都可以在以下源头查证：

- [Anthropic Claude Code Best Practices](https://code.claude.com/docs/en/best-practices) — 官方原文
- [Anthropic Effective Context Engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — 上下文工程
- [HumanLayer: Writing a Good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md) — 指令上限分析
- [abhishekray07/claude-md-templates](https://github.com/abhishekray07/claude-md-templates) — 188 ⭐ 的模板集
- 本 skill 的 `references/community-best-practices.md` — 提炼后的事实库

---

## 九、本方案的局限性

- 本方案基于初始画像，**项目演进 50%+ 应重新生成**
- 推荐的 plugins/skills 基于 2026 Q1 社区生态，可能已有新选择
- {{其他基于具体项目的局限性}}

---

*遇到问题或想调整方案，继续和 harness-architect 对话。也可以让它"重新调研社区最新实践"。*
```

---

## 填充时的硬要求

1. **每个 `{{...}}` 必须替换**，不要留占位
2. **风险段落引用官方原文**（来自 community-best-practices.md 洞察 9 的英文原话）
3. **每条推荐标 Level**，确保新人不会过度工程
4. **CLAUDE.md 示例必须基于本项目实际**，不要用通用模板
5. **行数上限要写明**（基于 Level 给出 15/40/60 三档之一）
