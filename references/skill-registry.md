# Skill / Hook / Subagent / Rule Registry

**核心认知**（来自 community-best-practices.md 洞察 6）：
AI 协作工具分四类，分工明确，不要混用：

| 机制 | 性质 | 何时用 |
|-----|-----|-------|
| **CLAUDE.md** | 建议性，每次会话加载 | 必须每次都知道的核心规则（≤60 行）|
| **Skills** | 按需加载，模型自主调用 | 偶尔用到的专门知识/工作流 |
| **Hooks** | 确定性，强制执行 | 每次都必须发生的事（lint/test）|
| **Subagents** | 独立上下文 | 大量读文件的调研、code review |

**关键规则**：能用 hook 强制保证的，不要靠 CLAUDE.md 文字劝说（洞察 6）。

---

## 〇、Claude Code 生态现状（2025-2026，v5.1 更新）

四类机制之外，做方案时还要知道这些**已存在的官方机制**——别推荐用户自建官方已有的东西：

| 机制 | 是什么 | 何时推荐 |
|------|--------|---------|
| **Plugins / 市场** | 把 skills + commands + agents + hooks + MCP 打包分发；`/plugin` 浏览安装 | 用户要复用社区成熟工作流时，**先查市场再考虑自建** |
| **Agent Skills 开放标准** | SKILL.md 已是跨工具标准（agentskills.io），20+ 产品支持（Cursor / Copilot / Codex / Gemini CLI…）| 团队混用多种 AI 工具时——写一份 SKILL.md 到处用 |
| **Hooks 事件模型** | 配置在 `.claude/settings.json`：PreToolUse / PostToolUse / UserPromptSubmit / SessionStart / Stop / PreCompact 等 | "post-edit-lint" = PostToolUse 匹配 Edit\|Write；hook 不只 git pre-commit 一种 |
| **Subagents** | `.claude/agents/*.md`，frontmatter 定义 name / description / tools / model | 见第三节 |
| **Headless / CI** | `claude -p` 无头模式跑在 CI 里 | Level 4 项目的自动 review / issue triage |
| **Claude Agent SDK** | 用 Claude Code 同款引擎构建自定义 agent 应用 | 用户的**产品本身**要做 agent 时（domain-presets 领域 6）|
| **Checkpoints / rewind** | 自动快照可回退代码改动 | 教用户替代"怕 AI 改坏不敢放手"的心理负担 |
| **后台任务** | 长命令后台运行不阻塞会话 | dev server / 长测试场景 |

> 本 registry 基于 2026 Q2 生态。每季度回查官方 release notes（code.claude.com/docs/en/release-notes）。

---

## 一、Skills 推荐池

### 1.1 Anthropic 官方内置 Skill 触发推荐

Claude Code 自带 `/init`，可以根据代码库自动生成初始 CLAUDE.md。

**何时推荐用户跑 `/init`**:
- 现有项目从未配置过 CLAUDE.md
- 用户经验水平 = 新人，不知道从哪开始

### 1.2 社区高质量 Skill / Plugin 来源

按用户技术栈和项目类型推荐安装方向（具体 plugin 通过 `/plugin` 浏览市场）：

| 场景 | 推荐方向 |
|-----|---------|
| TypeScript / Python typed | Code Intelligence Plugin（精确符号导航、自动错误检测）|
| 多 git worktree 工作 | Worktrees 配置 |
| 需要专用领域知识 | 在 `.claude/skills/` 下自建 SKILL.md |
| 复杂代码 review | security-reviewer subagent（见 §3.1） |

**Skill 市场（v5.1 新增，质量从高到低）**：

| 来源 | 特点 | 注意 |
|------|------|------|
| Anthropic 官方仓库（github.com/anthropics/skills）| 数量少但标杆质量，新手起步首选 | — |
| skills.sh（Vercel）| 开源目录，`npx skills add` 安装 | 非 Anthropic 官方 |
| SkillHub（skillhub.club）| 有 AI 评审机制，平均质量较高 | 数量较少 |
| AgentSkill.sh / SkillsMP | 数量大（10万-70万+）| **大量自动生成，装前必看 SKILL.md 内容** |

**选 skill 的 5 个标准**（按重要性，来自橙皮书实战）：
① 触发条件清晰 ② 执行步骤可验证 ③ 上下文占用合理（500-2000 字，洞察 30）
④ 不可逆操作有用户确认环节 ⑤ 维护活跃（半年没更新的可能已不兼容）

> 装 10 个质量参差的 skill 不如精选 3 个——每个 skill 都有认知成本和触发冲突风险（洞察 32）。

### 1.3 自定义 Skill 推荐模板（让用户自己建）

如果项目有特殊领域知识（如 "我们家的 UI 组件库怎么用"、"我们的 GraphQL 怎么写"），强烈推荐用户在 `.claude/skills/` 下自建 SKILL.md。

**SKILL.md 模板**（来自 Anthropic 官方）:

```markdown
---
name: api-conventions
description: REST API design conventions for our services
---
# API Conventions
- Use kebab-case for URL paths
- Use camelCase for JSON properties
- Always include pagination for list endpoints
```

**最佳实践**（ChrisWiles/claude-code-showcase + 洞察 30-35）:
1. 正文 500-2000 字甜区，>3000 字拆成两个；详细文档放 references/ 按需引用（洞察 30-31）
2. description 是触发器：列明确触发词 + 口语表达，营销话术是噪音（洞察 32）
3. 一个 skill 解决一类问题；多 skill 触发词不要重叠（洞察 33）
4. 写完用官方 **skill-creator** 走一遍 Create → Eval → Improve 闭环（洞察 35）——
   Eval 模式回答"这个 skill 教了 AI 什么它原本不会的"，差异小的内容删掉

---

## 二、Hooks 推荐池（确定性强制执行）

**何时用 hook**（洞察 6）：每次都必须发生、零例外的事。

### 2.1 必备 Hooks（几乎所有项目都该有）

| Hook 名 | 触发时机 | 作用 | 替代了什么 |
|--------|---------|------|-----------|
| `post-edit-lint` | 每次文件编辑后 | 跑 linter | 在 CLAUDE.md 写"请遵守 lint 规则" |
| `post-edit-typecheck` | 每次文件编辑后 | 跑类型检查（typed 语言）| 在 CLAUDE.md 写"注意类型" |
| `pre-commit-test` | commit 前 | 跑相关测试 | 提醒"记得跑测试" |

**生成 hook 的方式**（官方推荐）:
```
让 Claude 写: "Write a hook that runs eslint after every file edit"
```

### 2.2 防御性 Hooks（敏感项目）

| Hook 名 | 作用 |
|--------|------|
| `block-migrations-write` | 阻止 AI 直接改 migration 文件 |
| `block-env-leak` | 阻止 AI 把 .env 文件写到代码里 |
| `block-secret-pattern` | 阻止 commit 含 API key 模式的代码 |

---

## 三、Subagents 推荐池

**何时用 subagent**（洞察 6）：需要读大量文件但不想污染主上下文。

### 3.1 高频用法

| Subagent 名 | 用途 | 何时调用 |
|------------|------|---------|
| `security-reviewer` | 安全审计 | 完成关键功能后 |
| `test-writer` | 写测试 | 实现功能后写配套测试 |
| `code-reviewer` | 通用 review | Writer/Reviewer 模式 |
| `codebase-explorer` | 调研 | 入门新代码库 / 重构前调研 |

**security-reviewer 模板**（Anthropic 官方）:
```markdown
---
name: security-reviewer
description: Reviews code for security vulnerabilities
tools: Read, Grep, Glob, Bash
model: opus
---
You are a senior security engineer. Review code for:
- Injection vulnerabilities (SQL, XSS, command injection)
- Authentication and authorization flaws
- Secrets or credentials in code
- Insecure data handling
```

### 3.2 Writer/Reviewer 模式（社区高频模式）

```
Session A (Writer): 实现功能
Session B (Reviewer): 在干净上下文中 review A 的输出
Session A: 根据 B 的反馈修改
```

**什么项目该用**：业务复杂度 ≥ 业务型，且 AI 介入深度 ≥ 大部分。

---

## 四、CLAUDE.md 分层策略

**重要**：CLAUDE.md 不是一个文件，是一个**层级体系**（洞察 3）。

### 4.1 三层结构

```
~/.claude/CLAUDE.md          # 全局：个人偏好（所有项目共享）
.claude/CLAUDE.md            # 项目：团队约定（git commit）
./CLAUDE.local.md            # 本地：个人覆盖（gitignored）
```

### 4.2 模块层（Level 3+ 项目才用）

```
src/auth/CLAUDE.md           # 进入该目录时按需加载
src/api/CLAUDE.md
```

### 4.3 Path-Scoped Rules（替代模块 CLAUDE.md 的轻量方案）

```yaml
# .claude/rules/testing.md
---
paths: ["**/*.test.ts", "**/*.spec.ts"]
---
# Testing Rules
- Use Vitest, not Jest
- Mock external services with msw
```

---

## 五、按项目等级的推荐组合

### Level 1（极简）
- CLAUDE.md（≤15 行）
- 仅此而已

### Level 2（基础）
- CLAUDE.md（≤40 行）
- TODO.md
- 2 个 hooks: post-edit-lint, post-edit-typecheck

### Level 3（标准）
- 分层 CLAUDE.md（全局 + 项目 ≤60 行）
- TODO.md + DECISIONS.md
- `.claude/rules/` 体系
- 完整 hooks 集
- 1-2 个 subagents（code-reviewer 必备）
- 模块级 CLAUDE.md 或 path-scoped rules

### Level 4（高强度）
- 完整分层（4 级 CLAUDE.md）
- 完整 `.claude/rules/`
- 完整 hooks
- 多个 subagents（security/test/review）
- 自定义 skills（项目领域知识）
- CI 集成 Claude Code（`claude -p` headless 模式）

---

## 六、用户自定义机制

**如果用户项目有 `.harness/custom-skills.md`**，按本文档相同格式追加条目，**用户条目优先级最高**。

格式：
```markdown
### <skill 名>
- **类型**: Skill / Hook / Subagent / Rule
- **purpose**: ...
- **best_for**: ...
- **invoke_when**: ...
```

---

## 七、维护说明

本 registry 应定期更新：

- 每季度 web_search 一次"awesome-claude-md"、"claude code best practices"，看有没有新机制
- 用户每用一个新工具/插件解决了实际问题，鼓励他贡献到 `.harness/custom-skills.md`
- Anthropic 官方更新 docs 时同步更新（关注 code.claude.com/docs/en/best-practices 和 /memory）
