# harness-architect

> 为"用 AI 辅助开发的项目"设计科学的工程化协作方案，并教会你自己判断。
>
> 把资深开发者的隐性 AI 协作经验显性化、可教育化。

---

## 这个 skill 解决什么问题

新人 / 外行用 AI 写代码常常很糟：
- 不知道 CLAUDE.md 该写什么、写多长
- 不知道哪些事该用 hook 强制、哪些写文字约束就够
- 项目长大后越改越乱，AI 反复犯同样的错
- 不知道该装哪些辅助 skill / subagent

**harness-architect 干这些事**：
1. 分析你的项目 → 输出一份 `HARNESS_PLAN.md` 方案报告
2. 回答"为什么这么推荐" → 教学模式，深挖每条推荐的依据
3. 体检现有项目 → 找出已经做对的、做错的、该改的
4. **装机模式（v6 新增）**：不想学？敲 `/harness-init`——三个问题后直接生成
   CLAUDE.md + hooks + 可打印速查卡 + 配置笔记，装完实测验证
   （**只能命令启动**，对话里说"装机"不会执行，防止误触发写文件）

**不干这些**：
- 不写业务代码
- 不替代你做技术选型
- 模式 A/B/C 不创建项目文件（只出报告）；装机模式 D 经你确认后才动手，且只碰 harness 文件

---

## 安装

### 方式 A：装到当前项目（仅本项目可用）

```powershell
# Windows PowerShell（在你的项目根目录）
mkdir -Force .claude\skills
xcopy /E /I path\to\harness-architect .claude\skills\harness-architect\
```

```bash
# Mac / Linux
mkdir -p .claude/skills
cp -r path/to/harness-architect .claude/skills/
```

### 方式 B：装到全局（所有项目都能用）

```powershell
# Windows
mkdir -Force $env:USERPROFILE\.claude\skills
xcopy /E /I path\to\harness-architect $env:USERPROFILE\.claude\skills\harness-architect\
```

```bash
# Mac / Linux
mkdir -p ~/.claude/skills
cp -r path/to/harness-architect ~/.claude/skills/
```

---

## 怎么触发

skill 自动根据你的话切换三种模式。

### 模式 A：方案模式（出完整 HARNESS_PLAN.md）

你说：
- "用 harness-architect 给我这个项目出方案"
- "帮我设计 AI 协作工程"
- "我想开发一个 [项目类型]，怎么搭框架"
- "我项目越改越乱，做一次工程化梳理"

skill 会走四阶段：**画像 → 风险 → 方案 → 报告**，最后输出 `HARNESS_PLAN.md`。

### 模式 B：教学模式（学原理，不出报告）

你说：
- "为什么 CLAUDE.md 不能超过 60 行？"
- "解释一下 design-rules 模式是什么"
- "我想学 harness 工程从哪开始"
- "hook 和 CLAUDE.md 有什么区别？"

skill 会用"现象 → 原因 → 怎么判断 → 反例 → 下一步学什么"五段结构回答。

### 模式 C：体检模式（review 已有 harness）

你说：
- "我项目已经有 CLAUDE.md 了，帮我看看"
- "review 一下我的 .claude/"
- "我的 harness 还行吗"

skill 会扫你的现有文件，给三段诊断：**做对了什么 / 做错了什么 / 下一步改进**。

### 模式 D：装机模式（直接配好，v6 新增）

**唯一入口：敲 `/harness-init` 命令**（安装方法见下方"文件结构"一节）。

这是四个模式里唯一会写文件的，所以**不通过语义触发**——你在对话里说"装机""直接配好"，
skill 只会告诉你怎么敲命令，不会动手。显式开关，杜绝误触发。

`/harness-init` 后的流程：静默扫描项目 → 只问 3 个问题 → 一张"将要装什么"的清单（确认一次）→
直接生成 CLAUDE.md、lint hook、`.claude/HARNESS_NOTES.md`（配置笔记）、
`.claude/harness-cheatcard.html`（可打印速查卡）→ 实测 hook 真的能跑。

全程不讲原理——每条配置的依据以洞察编号记在笔记里，想听原理随时问"为什么 X"切教学模式。

---

## 第一次用？跟着学习路径走

skill 设计了 5 阶段学习路径：

| 阶段 | 你的状态 | 该读 | 该练 |
|------|---------|------|------|
| 1 新手 | 不知道 harness 是啥 | `cheatsheet.md` 第 1 节 + 洞察 1-6 | 跑一次完整 skill 看输出 |
| 2 上手 | 能用 skill 出方案 | cheatsheet 全篇 + 洞察 11-20 | 不跑 skill 手写一份对比 |
| 3 熟练 | 能修剪 skill 方案 | 洞察 21-28 + report-template | 给别人项目做 review |
| 4 演进者 | 能为新项目自己出方案 | 真实项目（HumanLayer 等）| 给团队定 harness 规范 |
| 5 教别人 | 能贡献新洞察 | — | 维护知识库 |

**第一次用，建议先读这两份**（共 ~20 分钟）：
- `references/cheatsheet.md` — 一页快速参考卡
- `references/learning-path.md` — 5 阶段学习路径

---

## 文件结构

```
harness-architect/
├── SKILL.md                              # skill 入口（≤80 行，渐进式披露 L2）
├── README.md                             # 本文件
├── references/                           # 知识库（按需 view，渐进式披露 L3）
│   ├── modes.md                          # 模式 A/B/C 详细执行手册（v5 新增）
│   ├── install-mode.md                   # 模式 D 装机手册 + 文件模板（v6 新增）
│   ├── cheatcard-template.html           # 速查卡 HTML 模板（模式 D 用）
│   ├── community-best-practices.md       # 核心：35 洞察 + 证据等级
│   ├── cheatsheet.md                     # 一页快速参考卡
│   ├── learning-path.md                  # 5 阶段学习路径（可学习性核心）
│   ├── risk-matrix.md                    # 6 类风险识别规则
│   ├── skill-registry.md                 # Skill/Hook/Subagent 推荐池
│   ├── mcp-registry.md                   # MCP 推荐池 + 来源/可用性说明
│   ├── domain-presets.md                 # 10 领域工具组合 + 第三方依赖声明
│   ├── profiling-questions.md            # 项目画像问题库
│   └── report-template.md                # HARNESS_PLAN 模板（L1 精简 + L2-4 完整）
├── examples/
│   ├── seedance-real-case.md             # 真实双仓项目脱敏体检（Level 3-4）
│   ├── level1-real-case.md               # Level 1 极简方案 worked example
│   ├── self-eval-v5.md                   # 洞察 35 Eval 思维的自我体检
│   └── HANDOFF-original.md               # skill 演进史
└── extras/
    └── harness-init.md                   # 可选 /harness-init 命令文件
```

**使用装机模式必须先安装 `/harness-init` 命令**（它是装机的唯一入口）。
把 `extras/harness-init.md` 复制到：

```powershell
# 项目级（只在本项目可用）
Copy-Item extras\harness-init.md .claude\commands\

# 全局（所有项目可用）
Copy-Item extras\harness-init.md $env:USERPROFILE\.claude\commands\
```

```bash
# Mac / Linux：项目级 / 全局
cp extras/harness-init.md .claude/commands/
cp extras/harness-init.md ~/.claude/commands/
```

之后在任何对话敲 `/harness-init` 进装机模式。**不复制命令文件就无法使用装机模式**——
对话里说"装机"只会得到引导提示，不会执行（这是刻意设计：写文件的模式必须显式启动）。

---

## 设计哲学

**1. 不要让用户依赖 skill**

skill 的目标是让用户**毕业**——能不跑 skill 也自己给项目搭对 harness。
所以每条推荐都引用洞察编号 + 真实样本数据，让用户能追溯、能自己判断。

**2. 少即是多**

skill 输出的 HARNESS_PLAN.md 默认是**修剪后**的方案，不是"全都给你装上"。
新人最容易踩的坑是过度工程——所以 Level 1 项目可能只推 CLAUDE.md ≤15 行 + 0 个 hook。

**3. 演进而不是一次写完**

harness 不是一次性产品。skill 输出的方案末尾会列"修剪信号 + 自演进指南"，
告诉用户什么时候该删条目、什么时候该升级到下一 Level。

**4. 知识库可追溯**

所有推荐都基于 `references/community-best-practices.md` 的 35 条洞察，
每条洞察都有来源 + 证据等级（🟢 Anthropic 官方 / 🟡 多源社区 / 🟠 单源实战）。
**不允许凭印象推荐**，🟠 级洞察当参考不当铁律。

---

## 知识源

| 来源 | URL | 贡献 |
|------|-----|------|
| Anthropic 官方 Best Practices | code.claude.com/docs/en/best-practices | 洞察 1-10 主要来源 |
| HumanLayer 主仓 + 12-factor | github.com/humanlayer/ | ASCII 图、thoughts/、6 命令工作流 |
| multica-ai/andrej-karpathy-skills | 57.4k⭐ | Karpathy 4 铁律 |
| awesome-claude-md | github.com/josix/awesome-claude-md | 4 类风格分野 |
| Cloudflare templates | github.com/cloudflare/templates | 工程实操型范本 |
| 真实生产项目（Seedance 双仓）| — | 洞察 21-28 实战来源 |
| 花叔《Agent Skills 橙皮书》| agentskills.io + 公众号「花叔」| 洞察 30-35：skill 设计模式 / 甜区 / 渐进式披露 |

---

## 常见问题

**Q：我项目已经在跑了，能让 skill 看看吗？**
A：能。说"review 一下我的 harness"或"我项目已有 CLAUDE.md 帮我看看"会进体检模式。

**Q：装机模式会乱改我的文件吗？**
A：不会。四条保险：① 只能 `/harness-init` 命令显式启动，对话里说"装机"不会触发执行；
② 动手前给你一张"将创建/修改什么"的清单，确认后才执行；
③ 只碰 harness 文件（CLAUDE.md、.claude/ 下的配置和笔记），绝不碰业务代码；
④ 已有的 CLAUDE.md / settings.json 走合并不覆盖，改了什么都记在 HARNESS_NOTES.md。

**Q：skill 推的某条我不想做行吗？**
A：行。skill 的推荐是建议，不是命令。但建议先在教学模式问"为什么推这条"，看看依据。
学到阶段 3 你就能自信地否决某些推荐了。

**Q：项目长大后该重跑 skill 吗？**
A：建议。规模翻倍 / 团队人数变化 / 出现新的失败模式时，重跑一次评估 Level 是否变化。

**Q：能用在 Cursor / Aider / 其他 AI 工具吗？**
A：核心洞察通用（CLAUDE.md 大部分原则适用所有 AI 协作场景），但 skill 的"自动触发"
依赖 Claude Code 的 skill 机制。其他工具上需要手动 `@harness-architect/SKILL.md` 引用。

**Q：怎么贡献新洞察？**
A：到 learning-path 阶段 5 之后，把你独有的反例 / 模式追加到 `community-best-practices.md`：
分配**新编号（永不复用旧编号）**、标注证据等级（🟢/🟡/🟠）、更新更新日志。

---

## 反馈与演进

skill 本身也在演进。如果你发现：
- 某条推荐和你实战不符
- 某个洞察样本量太小
- 某条阈值（如 60 行）在你项目上不准

请把反例写到项目里的 `.harness/custom-skills.md` 或 `.harness/feedback.md`，
下次跑 skill 时它会优先考虑你的本地经验。

---

*想直接开始 → 在 Claude Code 里说"用 harness-architect 给我这个项目出方案"*
*想先学 → 读 `references/cheatsheet.md` + `references/learning-path.md`*
*想看真实例子 → 大项目读 `examples/seedance-real-case.md`，小项目读 `examples/level1-real-case.md`*
