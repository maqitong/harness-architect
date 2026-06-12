# Risk Matrix

阶段 2 风险识别规则。**使用 Anthropic 官方的失败模式命名**（来自 community-best-practices.md 洞察 9），增强权威性和用户认知一致性。

---

## R1. Kitchen Sink Session（上下文流失）

**官方原文**: "You start with one task, then ask Claude something unrelated, then go back to the first task. Context is full of irrelevant information."

**触发条件**:
- 项目规模 ≥ 500 行
- AI 介入深度 = 大部分 / 几乎全部
- 维护者数量 ≥ 2

**对策依据**: community-best-practices.md 洞察 1（上下文是核心约束）

**推荐 harness**:
- TODO.md（明确当前任务边界）
- 教用户使用 `/clear` 命令
- 使用 subagents 隔离调研任务

---

## R2. Infinite Exploration（跨模块污染 / 上下文爆炸）

**官方原文**: "You ask Claude to 'investigate' something without scoping it. Claude reads hundreds of files, filling the context."

**触发条件**:
- 项目规模 ≥ 2000 行
- 模块数 ≥ 3
- 项目类型 ∈ {Web App, SDK, 业务系统}

**对策依据**: 洞察 6（subagents 用法）+ 洞察 10（path-scoped rules）

**推荐 harness**:
- 强制使用 subagents 做调研
- 模块级 CLAUDE.md（src/X/CLAUDE.md，按需加载）
- path-scoped rules（.claude/rules/ 配 YAML frontmatter）

---

## R3. Trust-then-Verify Gap（幻觉 / 看起来对实际错）

**官方原文**: "Claude produces a plausible-looking implementation that doesn't handle edge cases."

**触发严重度分级**:
- **高严重度**: 用户经验 = 外行 OR 技术栈 = 小众/实验性 OR AI 介入深度 = 几乎全部
- **中严重度**: 其他情况

**对策依据**: 洞察 5（自验证是最高杠杆）+ 洞察 6（hooks 是确定性的）

**推荐 harness**:
- **必须**配置自动化验证 hook：lint、typecheck、test
- CLAUDE.md 列出技术栈白名单（防止 AI 引入虚构依赖）
- 推荐使用 code intelligence plugin（如果存在）

---

## R4. Over-Specified CLAUDE.md（注意力稀释）

**官方原文**: "If your CLAUDE.md is too long, Claude ignores half of it because important rules get lost in the noise."

**这是大多数新人最容易踩的坑**，因为直觉认为"约束越多越好"。

**触发条件**:
- 用户经验 = 外行 / 新人（最容易过度写）
- 即使是有基础用户，只要 AI 介入深度高，也容易随手往 CLAUDE.md 加东西

**对策依据**: 洞察 2（150-200 指令上限）+ 洞察 4（include/exclude 表）

**推荐 harness**:
- 严格 60 行上限提醒
- 在 HARNESS_PLAN 里明确"什么不该写进 CLAUDE.md"
- 教用户用 `/memory` 命令检查实际加载内容

---

## R5. Correcting Over and Over（失控复杂度）

**官方原文**: "Claude does something wrong, you correct it, it's still wrong, you correct again. Context is polluted with failed approaches."

**触发条件**:
- 用户经验 = 外行 / 新人
- AI 介入深度 = 大部分 / 几乎全部
- 业务复杂度 = 业务型 / 含算法

**对策依据**: 洞察 8（Plan Mode 先行）+ Anthropic 官方"两次纠正规则"

**推荐 harness**:
- 工作流强制 Plan Mode 先行（Explore → Plan → Code）
- 教用户"两次纠正规则"：纠正 2 次没对就 `/clear` 重开
- 单文件行数硬上限（通过 hook 强制）

---

## R6. Reinvention（重复实现）

**这一条不在 Anthropic 官方失败模式里**，但社区实践（HumanLayer 的 architecture diagram pattern）有相关讨论。

**触发条件**:
- 规模 ≥ 2000 行
- 维护者数量 ≥ 2 OR AI 介入深度 = 几乎全部

**对策**:
- HumanLayer 风格的 architecture 图（在 CLAUDE.md 顶部画一个简单的模块关系图）
- CAPABILITIES.md（已实现能力清单，让 AI 写新功能前先查）

---

## 判断规则

1. **不要把所有风险都标"高"**。通常一个项目高风险 2-4 个。
2. **几乎所有 AI 全权项目都要标 R3（幻觉）和 R4（CLAUDE.md 过载）**。这是新人通病。
3. 输出时，**用官方命名**（"Kitchen Sink Session" 等），让用户搜索就能找到 Anthropic 文档。
4. 严重度排序输出，最高在前。

---

## 与 community-best-practices.md 的映射表

| 风险代码 | 对应洞察 | 对应推荐机制 |
|---------|---------|------------|
| R1 Kitchen Sink | 洞察 1, 6 | TODO.md + subagents |
| R2 Infinite Exploration | 洞察 6, 10 | subagents + path-scoped rules |
| R3 Trust-then-Verify | 洞察 5, 6 | hooks（lint/test）+ 白名单 |
| R4 Over-Specified | 洞察 2, 4 | 严格 60 行上限 + include/exclude 表 |
| R5 Correcting Loop | 洞察 8 | Plan Mode + 两次纠正规则 |
| R6 Reinvention | 社区实践 | Architecture 图 + CAPABILITIES.md |
