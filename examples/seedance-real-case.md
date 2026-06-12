# Real Case Study — "Seedance 风格"双仓项目 harness 实录

> **来源**：2026-05-20 基于真实生产项目（已脱敏，化名"Seedance"）的双仓库 harness 扫描。
> **价值**：让你看到 "Level 3-4 项目 + 长周期演化" 的真实 harness 长什么样、做对了什么、踩过什么坑。
> **配套**：本案例是 community-best-practices.md 洞察 21-28 的实战来源。

---

## 项目画像

- **类型**：AI 辅助创意工具（视频/图像生成 SaaS）
- **结构**：前后端分仓的工作区（不是 monorepo，两个独立 Git 仓库 + 一个工作区根目录）
- **规模**：~13k LoC（API） + ~50k LoC（Web），800+ 测试用例
- **维护**：1-3 人，AI 介入深度高（大部分代码 AI 生成 + 人工 review）
- **演化**：~12 个月，跨多个 Phase 重构（Phase 1→9）
- **Harness 等级**：**Level 4**（多仓 + 长周期 + 复杂业务 + 重 AI 协作）

---

## 文件资产盘点

```
ChaoJiDaoYan-seedance-v0.5/                # 工作区根
├── CLAUDE.md                              # 107 行，导航型 ROOT
├── chao-ji-dao-yan-seedance-api/          # 后端仓
│   ├── CLAUDE.md                          # 547 行，架构地图
│   ├── .githooks/
│   │   ├── pre-commit                     # 72 行，alembic schema 检查
│   │   └── README.md                      # 假阴/假阳矩阵
│   ├── docs/
│   │   ├── CONTRIBUTING.md                # 含 AUTO-GENERATED 命令块
│   │   ├── design-rules/                  # 35 个 per-module 规则文件
│   │   │   ├── database-migration.md
│   │   │   ├── segment-plot-task-flow.md
│   │   │   └── ... (33 more)
│   │   ├── rfcs/archive/
│   │   └── sse-events.md
│   ├── app/skills/                        # 项目自建 34 个 LLM prompt skill
│   └── scripts/
│       └── export_skill_constants.py      # 跨端常量自动导出
└── chao-ji-dao-yan-seedance-web/          # 前端仓
    ├── CLAUDE.md                          # 726 行，架构地图
    ├── docs/design-rules/                 # 33 个 per-module 规则文件
    ├── .claude/PRPs/plans/completed/      # 已完成方案存档
    ├── Myplan.md ❌                       # 反例：散落 root
    ├── TODO.md ❌
    ├── TODO2.md ❌
    ├── todo3.md ❌
    ├── todo4.md ❌
    ├── todo5.md ❌
    ├── REFACTOR-PLAN.md ❌
    ├── LANDING-AUTH-PLAN.md ❌
    └── ... 共 14 个散落 *.md ❌
```

---

## 做对了什么（值得抄）

### 1. ROOT CLAUDE.md 自降权威（洞察 22）

```markdown
## 深入工作前先读哪里

每个子项目都有自己的详细 CLAUDE.md，**切换到子项目目录工作时必须先读对应文件**
（它们比本文件权威得多）：

- 后端架构 → chao-ji-dao-yan-seedance-api/CLAUDE.md
- 前端 Zustand store → chao-ji-dao-yan-seedance-web/CLAUDE.md
```

**为什么对**：多仓 / monorepo 场景下，ROOT 文件最容易膨胀成"啥都想说"，
然后子项目的更权威信息被淹没。**明说"我没那么权威"**是反直觉但正确的设计。

ROOT CLAUDE.md 内容：
- 仓库结构表（2 行）
- 必读链接（5 行）
- 全局约定（10 行）
- 启动整套系统（15 行）
- 常用命令速查（30 行）
- 跨端协作 checklist（20 行）
- 重要陷阱（10 行）

总共 107 行，**全部是导航 + 跨端约定**，没有任何业务细节。

---

### 2. design-rules 分流体系（洞察 21）

后端 CLAUDE.md 顶部明确写：

```markdown
## 模块级设计规则（强制）

每个功能模块（feature / domain）的**具体设计原则、约束、字段语义、跨层契约**必须沉淀到
`docs/design-rules/{module-slug}.md`。本 CLAUDE.md 只承载架构级 / 跨模块的通用约定，
不重复抄录单模块细节。

### 何时新建 / 更新规则文件

| 触发场景 | 操作 |
|---------|------|
| 新增一个端到端业务模块 | **必须**创建 docs/design-rules/{slug}.md |
| 修改既有模块的字段语义 / API 契约 | **必须**同步更新对应规则文件 |
| 仅做实现 bug 修复（不改契约）| 不需要改规则文件 |
| 跨模块的通用约定 | 写在 CLAUDE.md，不进 design-rules |
```

每个 design-rule 文件强制 5 段结构：
1. **适用范围**（哪些代码路径 / 表 / 路由受此规则约束）
2. **核心原则**（一行一条的硬约束，编号 1./2./3.）
3. **数据契约**（字段类型 / 索引 / 状态机 / 排序口径）
4. **跨层接口**（请求/响应 schema / 路由顺序 / 模块依赖）
5. **反例**（明确禁止的实现，含原因或正确做法）

**效果**：CLAUDE.md 即便 547 行，本质上也是"目录式 + 跨模块约定"，
具体业务规则在 35 个独立文件里。AI 只在改对应模块时才加载对应规则。

---

### 3. 历史 bug inline 注解（洞察 23）

CLAUDE.md 直接挂 commit SHA：

```markdown
**默认供应商解析**：get_*_provider() 均按 显式传入 > DB system_config > env settings 解析。
（历史 bug：get_text_provider 曾漏接 system_config 导致管理员把默认模型改成豆包但后端仍走
DeepSeek，已于 06dee5e 统一修复。）
```

**为什么对**：
- AI 编辑相关代码时**正好看到这个注解**，比翻 ADR 即时
- commit SHA 可点击追溯
- 不会变成大量信息——只挂在真踩过坑的地方
- 比"做 X 时小心 Y"的泛警告更精准

---

### 4. Pre-commit hook 优雅降级（洞察 28）

```bash
# 1. 快路径：无 model 改动直接 exit 0（不阻塞）
staged_models=$(git diff --cached --name-only | grep '^app/models/.+\.py$' || true)
if [ -z "$staged_models" ]; then
    exit 0
fi

# 2. 平台兼容降级：找不到 uv 也放行 + 警告
if ! command -v uv >/dev/null 2>&1; then
    echo "[pre-commit] 警告：未在 PATH 中找到 uv，跳过检查。" >&2
    exit 0
fi

# 3. 失败消息：三档逃生口 + 直接指向 design-rule
echo "修复路径：
  方式 A（最常见）—— 生成新 migration
  方式 B —— 本地 DB 升级到最新 head
  方式 C —— 紧急绕过（不推荐，下次 review 必查）：git commit --no-verify
详见 docs/design-rules/database-migration.md「开发流程」章节。"
```

**配套 README** 直接列出 hook 的**假阴/假阳矩阵**：

| 场景 | hook 行为 | 是否正确 |
|---|---|---|
| 改 model + 已写 migration + 已跑 upgrade | ✅ 通过 | ✅ 正确 |
| 改 model + 已写 migration + **未跑** upgrade | ✅ 通过 | ⚠️ **假阴性** |
| 改 model + **未写** migration | ❌ 拒绝 | ✅ 正确（核心目标）|
| 没改 model 但本地 DB 手动改过 | ❌ 拒绝 | ⚠️ **假阳性** |

让开发者建立**正确预期**：hook 是"最大概率拦下"，不是 100% 守门。

---

### 5. 跨端常量自动导出（洞察 26）

后端是单一权威源（`app/skills/*` 目录），通过脚本生成前端 TS 文件：

```bash
uv run python scripts/export_skill_constants.py
# 输出: chao-ji-dao-yan-seedance-web/src/generated/skill-actions.ts
# 文件顶部标记: AUTO-GENERATED, DO NOT EDIT
```

ROOT CLAUDE.md 的跨端协作 checklist 明示：

> "新增 AI skill → 后端 app/skills/{id}/ 三件套 + 测试；
>  跑 export_skill_constants.py 同步前端 SKILL_IDS。"

**效果**：12 个月演进过程，30+ 个 skill ID 始终前后端一致，没有出过漂移 bug。

---

### 6. 持久化任务模式（编号 checklist 的力量）

一个高复用模式被写成 **8 条编号强制约定**：

```markdown
**强制约定（后端）**：
1. 任务表必含字段：id / user_id / status / progress_* / result_* / error_message / timestamps
2. Worker 用独立 session，状态机推进必须通过 UPDATE WHERE status='pending'
3. 积分扣费在 LLM 调用**成功后**才扣；失败路径绝不扣
4. 路由注册顺序：任务路由必须在 catch-all 之前 include
5. 同业务并发去重：UNIQUE partial index ON (user_id, business_key) WHERE status IN ('pending','running')
6. Stale 清理：worker 加 asyncio.wait_for(900s) 兜底
7. 结果回写：worker 成功后**直接写入业务主数据**，让刷新后无需重新生成
8. 必备测试：enqueue / poll-until-done / 失败不扣费 / 同业务并发去重 409 / 路由顺序回归
```

这个模式在项目里被复用 5 次（生图、视频、分段、剧本、解析），**每次新增同类任务**只要按编号过 checklist，不需要重新设计。

**为什么编号比 prose 好**：PR review 时可以精确说"违反约定 #3"。

---

## 做错了什么（反面教材）

### 1. 前端 root 散落 14 个 *.md（洞察 27 的反例来源）

```
chao-ji-dao-yan-seedance-web/
├── CLAUDE.md
├── README.md
├── Myplan.md            ← 早期个人草稿
├── TODO.md              ← 进行中任务（旧）
├── TODO2.md             ← 进行中任务（更旧）
├── todo3.md             ← 进行中任务（更更旧）
├── todo4.md             ← 进行中任务（更更更旧）
├── todo5.md             ← 进行中任务（最旧但忘删）
├── REFACTOR-PLAN.md     ← Phase 1 重构计划
├── LANDING-AUTH-PLAN.md ← Phase 6 落地页改造
├── P1-REMAINING.md      ← Phase 1 遗留
├── SECURITY-AUDIT.md    ← 一次安全审计的笔记
├── UX-REDESIGN-PLAN.md  ← UX 重设计计划
├── Seedance2.md         ← 早期产品命名讨论
├── frontend-plan.md
├── git-conflict-guide.md
└── todo-storyboard.md
```

**为什么是反例**：
- AI 启动会扫根目录，所有 `.md` 都变成"潜在指令"
- 旧 plan 内容可能和现状矛盾（"TODO: 实现 X" — 但 X 早已实现）
- 真正权威的 CLAUDE.md / README.md 信号被淹没
- 这是 PRPs/ 模式建立**之前**的产物，已经有 `.claude/PRPs/plans/completed/` 做正确归档了，
  但**旧文件没清理**

**怎么修**：
- 已完成的 → 移到 `.claude/PRPs/plans/completed/` 或 `thoughts/shared/plans/`
- 进行中的 → 收敛到唯一一个 TODO.md（或用 PR / Issue 管理）
- 草稿 → 升格为 design-rule 或删除
- ROOT CLAUDE.md 顶部明示"任务计划在 X 目录，不要读 root 散落 md"

**这是 harness 演进失败的先行指标**：新 harness 模式（PRPs/）建立了但旧痕迹没清。

---

### 2. CLAUDE.md 偏长（547 / 726 行）

按 cheatsheet 第 3 节阈值，超过 200 条指令上限的项目模型会开始忽略。Seedance 项目通过
**design-rules 分流**部分补救了这个问题，但 CLAUDE.md 本身仍偏长。

**更激进的解法**（项目没做）：
- 把 CLAUDE.md 的"资产管理 Phase 7-9"这种**历史 phase 记录**移到 design-rule 或 CHANGELOG
- 把 LLM 端点表移到 docs/api-endpoints.md
- 把测试覆盖目标移到 CONTRIBUTING.md

理论上能压到 ~200 行。

---

## 如果用 harness-architect skill 给它出方案，会出什么

假设跑 skill，预期 HARNESS_PLAN.md 会包含：

### 画像
- 等级：**Level 4**
- 主要风险：R2（Infinite Exploration）、R3（Trust-then-Verify）、R4（Over-Specified CLAUDE.md）

### 推荐保留的（已做对）
- ✅ ROOT 导航型 CLAUDE.md（洞察 22）
- ✅ design-rules/ 分流（洞察 21）
- ✅ 历史 bug inline 注解（洞察 23）
- ✅ 优雅降级的 pre-commit hook（洞察 28）
- ✅ 跨端常量自动导出（洞察 26）

### 推荐修剪的
- ⚠️ 前端 root 14 个散落 *.md → 归档清理（洞察 27）
- ⚠️ CLAUDE.md 长度 → 把历史 phase 记录移出去（洞察 2、4）

### 推荐新增的
- 🆕 thoughts/shared/research/ 目录补充 design-rules/（洞察 18）
  ——design-rules 是"现在的契约"，thoughts/ 是"当时为什么"
- 🆕 architecture ASCII 图放 ROOT CLAUDE.md 顶部（洞察 13）
  ——5 行图说明 ROOT → API → 各 provider 关系
- 🆕 specialized research subagent（洞察 19）
  ——codebase-locator / codebase-analyzer 替代"通用调研"

---

## 你能学到什么

按 learning-path 的阶段对照看：

**阶段 1-2（新手 / 上手）**：
- 看"做对了什么"全 6 条，理解每条对应哪个洞察
- 重点理解 design-rules 分流是怎么解决 CLAUDE.md 过长的

**阶段 3（熟练）**：
- 自己去 GitHub 找一个 Star 多的项目，比对它的 CLAUDE.md 和 Seedance 的差异
- 尝试用 cheatsheet 第 6 节 include/exclude 表，把 Seedance 的 547 行 CLAUDE.md 压到 200 行
  （是否能成？哪些不能砍？为什么？）

**阶段 4（演进者）**：
- 思考：Seedance 已经 Level 4 了，下一步该怎么演进？
  （比如新加一个 BFF 仓库时怎么不增加心智负担？）
- 思考：如果 AI 协作工具升级了（Claude Code 5.x 出来），现有 harness 哪些可以删？

**阶段 5（教别人）**：
- 思考：Seedance 的"持久化任务模式"是不是该升格为通用洞察？
  （它是项目特有的模式，还是通用模式？）

---

## 关键认知

> **harness 演进是有"代价"的——旧痕迹不清掉就成包袱**。
>
> Seedance 是个好学习样本不是因为它完美，而是因为它**真实**：
> 做对了很多 v3 洞察验证的事，同时也踩了 14 个散落 *.md 这种典型坑。
>
> 真实项目就长这样。你的项目以后也会长这样。**关键是要会识别哪些是"做对了",
> 哪些是"做错了但还没修"**。

---

*回到主流程 → SKILL.md*
*想看 35 个洞察的全文 → references/community-best-practices.md*
*想知道自己在哪个学习阶段 → references/learning-path.md*
