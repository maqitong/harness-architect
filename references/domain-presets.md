# Domain Presets — 按项目领域的"标配工具组合"

> 当你说"我想做一个 X 项目"时，skill 应该直接告诉你装什么 MCP / skill / hook，
> 而不是泛泛推荐"配置一个 lint hook"。
>
> 本文档是从"项目描述"到"工具组合"的查表。

---

## 怎么用

1. **看项目特征锚定**：用关键词匹配项目类型（多个匹配选最贴近的）
2. **必装 = 真的就装这些**（默认 yes，要明示理由才能不装）
3. **强推 = Level 2+ 推荐**（Level 1 可省）
4. **避雷 = 容易装错的**

不在表里的项目，**最接近的领域 + 通用最小集**（见 mcp-registry.md 末尾）。

---

## 前提：先确认工具可用性（v5 新增，推荐前必读）

本文件推荐的工具分三类来源，**推荐给用户前必须先确认其环境里装没装**——
推荐一个用户根本装不上的工具，比不推荐更糟：

| 前缀 | 来源 | 不可用时怎么办 |
|------|------|--------------|
| `ecc:*` | everything-claude-code 第三方 skill 集合（**不是 Claude Code 内置**）| 用下方"通用替代表"，或建议用户自建同名 SKILL.md |
| `mcp__*` | 各家 MCP server（官方 / 社区 / 平台绑定混杂）| 见 mcp-registry.md"安装前必读"节 |
| 无前缀 | Claude Code 内置（/init、/plugin、/memory 等）| 总是可用 |

**通用替代表**（高频 ecc skill 的无依赖等价物）：

| 推荐的 ecc skill | 没装 ECC 时的替代 |
|-----------------|------------------|
| `ecc:tdd-workflow` | CLAUDE.md 写 4 行 TDD 约定（"先写测试，红→绿→重构"）+ pre-commit 测试 hook |
| `ecc:claude-api` | context7 MCP 查 Anthropic SDK 文档 + design-rule 里写 prompt caching 约定 |
| `ecc:cost-aware-llm-pipeline` | design-rule 写一张模型路由表（简单任务→小模型，复杂→大模型）|
| `ecc:e2e-testing` | playwright MCP + 项目内自建测试约定文件 |
| `ecc:git-workflow` / `ecc:coding-standards` | CLAUDE.md 仓库礼仪段（洞察 4 官方表已覆盖大半）|

原则：**skill 是知识打包，不是能力本身**（洞察 32 的推论）——装不了第三方 skill 时，
把同等知识写成项目自己的 design-rule 或自建 SKILL.md（500-2000 字，洞察 30），效果等价。

---

## 通用最小集（所有项目都该装）

无论什么领域，开发初期都该装这两个：

```
mcp__context7   # 实时文档查询
mcp__exa        # 网页搜索（Level 2+ 几乎必备）
```

配套 skill：`ecc:documentation-lookup`、`ecc:exa-search`。

下面 10 个领域的推荐都是**在这个最小集之上叠加**。

---

## 领域 1：AI 内容生成 SaaS（视频 / 图像 / 音频 / 文案）

**项目特征锚定**：
- 关键词："AI 视频生成"、"AI 配音"、"AI 写作助手"、"AI 海报"、"分镜生成"、"剧本"
- 技术栈：用 OpenAI / Anthropic / 火山方舟 / Gemini / Replicate / Runway
- 业务流：用户输入 → LLM 处理 → 多媒体输出 → 持久化

**真实样本**：Seedance 双仓（HANDOFF.md 提到的）就是这类。

### 必装 MCP

- `mcp__fal-ai` — 图/视频/音频统一入口（**省 80% 自撸 client 代码**）
- `mcp__zai` — 视频 / 截图 / UI 理解（生成后的内容质检）
- `mcp__playwright` — UI 自验证（如果有前端）

### 必装 skill

- `ecc:claude-api` — prompt caching 必装，省 60-90% token 成本
- `ecc:cost-aware-llm-pipeline` — 按任务复杂度路由模型（简单任务用 Haiku，复杂用 Opus）
- `ecc:fal-ai-media` — 用 fal-ai MCP 的具体模式

### 强推 skill（Level 2+）

- `ecc:prompt-optimizer` — 系统化优化 prompt
- `ecc:context-budget` — 内容生成项目 prompt 通常很长，要控制
- `ecc:e2e-testing` — 生成结果质检

### 必装 hook

- pre-commit：`bandit` / `gitleaks` 防止 `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` 误 commit
- post-edit：lint + typecheck

### 避雷

- ❌ **不要**为每个 LLM 供应商撸自己的 client（用 fal-ai / context7 找 SDK 模式）
- ❌ **不要**在 CLAUDE.md 写"注意保护 API key"（用 hook 强制，洞察 6）
- ❌ **不要**忽略 prompt caching（**多花 5 倍钱**，这是新人 No.1 踩坑）

### CLAUDE.md 该写什么

```markdown
## AI 工具使用规则
- 查 Anthropic SDK / OpenAI SDK 最新 API → 用 context7
- 生图 / 生视频 / 生音频 → 用 fal-ai MCP，不要自己撸 client
- 长 prompt（>1KB）必须用 prompt caching（见 ecc:claude-api skill）
- 错误截图 → 用 zai diagnose_error_screenshot
```

---

## 领域 2：数据爬虫 / 监控 / 信息聚合

**项目特征锚定**：
- 关键词："爬虫"、"抓取"、"监控价格"、"竞品数据"、"舆情"、"招聘信息聚合"
- 技术栈：Python + requests / Playwright / Scrapy
- 业务流：定时拉取 → 解析 → 入库 → 通知

### 必装 MCP

- `mcp__playwright` — 处理 JS 渲染的网页
- `mcp__exa` — 高质量搜索替代部分爬虫场景

### 必装 skill

- `ecc:data-scraper-agent` — 直接是这个领域的 skill
- `ecc:regex-vs-llm-structured-text` — 决定何时用 regex 何时用 LLM 解析

### 强推 skill

- `ecc:canary-watch` — 监控类项目可复用模式
- `ecc:cost-aware-llm-pipeline` — 大量 LLM 解析时省钱
- `ecc:postgres-patterns` — 数据持久化

### 必装 hook

- post-edit：lint + typecheck
- 数据完整性 hook：抓取的数据必须先通过 schema 验证才能入库（用 Pydantic / Zod）

### 避雷

- ❌ **不要**给所有数据都用 LLM 解析（贵 + 慢，结构化数据用 regex / parser）
- ❌ **不要**不做请求频控（容易被封 IP）
- ❌ **不要**把 cookies / 登录 token 写进代码（用 .env + hook 防泄漏）

---

## 领域 3：代码工具 / Dev tool / CLI 工具

**项目特征锚定**：
- 关键词："命令行工具"、"代码生成"、"自动化脚本"、"开发者工具"、"VSCode 插件"
- 技术栈：Rust / Go / Node / Python，通常无前端

### 必装 MCP

- `mcp__github` — 几乎是这类项目的归宿
- `mcp__zread` — 看别人 dev tool 怎么实现的

### 必装 skill

- `ecc:claude-api` — 如果工具内含 LLM 调用
- `ecc:cli-friendly` 类的（如果存在）

### 强推 skill（按语言）

- Rust 项目：`ecc:rust-patterns`、`ecc:rust-testing`
- Go 项目：`ecc:golang-patterns`、`ecc:golang-testing`
- Node：`ecc:bun-runtime`（如果用 Bun）

### 必装 hook

- post-edit：format + lint（Rust: rustfmt / Go: gofmt / Node: prettier）
- pre-commit：测试 + typecheck

### 避雷

- ❌ **不要**装 Playwright（CLI 工具没浏览器需求）
- ❌ **不要**装 fal-ai（除非工具本身做 AI 内容生成）
- ❌ **不要**忽略 distribution（CLI 工具的最大坑是"能跑但用户装不上"——必须有 install script）

---

## 领域 4：电商 / 订阅 SaaS / 支付

**项目特征锚定**：
- 关键词："电商"、"订阅"、"会员"、"支付"、"积分"、"返佣"
- 技术栈：通常是 Next.js / Django + Stripe / PayPal

### 必装 MCP

- `mcp__stripe`（如果用 Stripe）
- `mcp__playwright` — 必须 E2E 测试结账流（最容易出钱袋 bug 的地方）
- `mcp__postgres` 或 `mcp__supabase` — 业务数据持久化

### 必装 skill

- `ecc:customer-billing-ops` — 订阅 / 退款 / 流失 workflow
- `ecc:finance-billing-ops` — 业务侧的billing 真相审计
- `ecc:django-security` 或 `ecc:laravel-security`（按框架）— 支付项目最容易出安全漏洞

### 强推 skill

- `ecc:e2e-testing` — 钱袋路径必须 E2E
- `ecc:security-review` — 上线前必做
- `ecc:database-migrations` — 订阅 schema 经常变

### 必装 hook

- pre-commit：测试 100% 覆盖钱袋相关代码（CLAUDE.md 100% 覆盖率要求 + hook 检查）
- pre-commit：`gitleaks` 防止 Stripe secret 误 commit
- post-edit：lint + typecheck

### 避雷

- ❌ **不要**让 AI 直接改钱袋路径不写测试（写一行业务代码必须先写测试，TDD 强制）
- ❌ **不要**用 `window.confirm()` 做"确认扣费"（用品牌化 modal，洞察来自 Seedance 实战）
- ❌ **不要**把 Stripe secret 放前端（必须后端代理，参考 Seedance "前端 bundle 不含任何 AI SDK" 模式）

---

## 领域 5：数据分析 / Dashboard / BI

**项目特征锚定**：
- 关键词："Dashboard"、"BI"、"指标"、"报表"、"分析平台"
- 技术栈：通常含 ClickHouse / Postgres / Grafana / Metabase

### 必装 MCP

- `mcp__postgres` 或 `mcp__clickhouse-io`（如果有）
- `mcp__playwright` — Dashboard UI 必须自验证

### 必装 skill

- `ecc:clickhouse-io`（如果用 ClickHouse）
- `ecc:dashboard-builder` — 真正以"操作员问题"为中心建 dashboard
- `ecc:postgres-patterns` — 查询优化

### 强推 skill

- `ecc:benchmark` — Dashboard 慢的根因分析
- `ecc:deep-research` — 业务指标定义研究

### 必装 hook

- post-edit：SQL 格式化 + 字段命名 lint
- pre-commit：跑核心查询的回归测试（防止数据口径漂移）

### 避雷

- ❌ **不要**让 AI 写没注释的复杂 SQL（业务指标的口径要写在注释里）
- ❌ **不要**装一堆图表库（统一一个，如 ECharts 或 Recharts）

---

## 领域 6：AI Agent / 自动化 / 工作流编排

**项目特征锚定**：
- 关键词："Agent"、"自动化"、"工作流"、"任务编排"、"AI 助手"
- 业务流：用户输入 → Agent 多步骤决策 → 调用多个工具 → 输出

### 必装 MCP

- `mcp__sequential-thinking` — 让 Agent 显式思考
- `mcp__memory` — 跨会话记忆
- 按 Agent 要调用的服务装对应 MCP

### 必装 skill

- `ecc:agent-harness-construction` — Agent action space / tool / observation 设计
- `ecc:autonomous-agent-harness` — 持续运行的 Agent 设计
- `ecc:claude-api` — Tool use 必读
- `ecc:cost-aware-llm-pipeline` — Agent 极易烧钱，必装

### 强推 skill

- `ecc:agent-eval` — Agent 必须有 eval framework
- `ecc:agent-payment-x402`（如果 Agent 涉及付费 API）
- `ecc:llm-trading-agent-security`（如果 Agent 涉及金融）
- `ecc:safety-guard` — Agent 防越权 / 防滥用

### 必装 hook

- pre-commit：Agent 行为变更必须跑 eval suite（防止回归）
- post-edit：lint + typecheck

### 避雷

- ❌ **不要**给 Agent 太多 tool（>15 个工具会让 Agent 选错，参考 agent-harness-construction）
- ❌ **不要**没有 budget 控制就让 Agent 跑（每次循环消耗 token，长期可能炸账单）
- ❌ **不要**让 Agent 直接动用户数据库（必须有 HITL 确认环节，参考 Seedance HITL 模式）

---

## 领域 7：健康医疗 / EMR / 临床决策

**项目特征锚定**：
- 关键词："医疗"、"EMR"、"EHR"、"诊断"、"处方"、"病历"、"CDSS"
- 监管：HIPAA / 国内卫健委合规要求

### 必装 MCP

- 通用最小集足够（这领域慎装多余 MCP，数据隐私要求高）

### 必装 skill（按重要度）

- `ecc:healthcare-phi-compliance` — PHI / PII 防泄漏
- `ecc:healthcare-cdss-patterns` — 临床决策支持系统
- `ecc:healthcare-emr-patterns` — EMR 设计
- `ecc:healthcare-eval-harness` — 患者安全评估必须自动化
- `ecc:hipaa-compliance` — 如果服务美国市场

### 必装 hook

- pre-commit：`gitleaks` + PHI 模式检测（病历号 / 身份证号正则匹配）
- pre-commit：核心业务测试 100% 覆盖
- post-edit：lint + typecheck

### 避雷

- ❌ **不要**让 AI 自己出诊断建议不经 CDSS 校验
- ❌ **不要**用国外 LLM 处理国内患者数据（合规风险）
- ❌ **不要**记日志记入 PHI（必须脱敏后再写日志）

---

## 领域 8：金融 / 交易 / DeFi

**项目特征锚定**：
- 关键词："交易"、"量化"、"DeFi"、"AMM"、"钱包"、"流动性"、"借贷"
- 监管：极高，币圈 / 传统金融都不能掉以轻心

### 必装 MCP

- `mcp__github` — 安全审计 issue 追踪
- 通用最小集

### 必装 skill

- `ecc:llm-trading-agent-security` — Agent 交易必装
- `ecc:defi-amm-security` — DeFi AMM 项目必读
- `ecc:evm-token-decimals` — EVM 项目最常踩的坑
- `ecc:nodejs-keccak256` — 防止 hash 错乱
- `ecc:security-review` — 上线前必做

### 必装 hook

- pre-commit：测试 100% 覆盖
- pre-commit：合约 / 钱包代码必须 type-checked + linter 严格模式
- pre-commit：第三方依赖 audit（如 `npm audit`）

### 避雷

- ❌ **不要**让 AI 直接动私钥相关代码（必须人工 review 每一行）
- ❌ **不要**省略 simulation（任何要发链上的交易必须先 simulate）
- ❌ **不要**没 budget 限制就 deploy Agent 到主网

---

## 领域 9：内容平台 / 社交 / 创作者工具

**项目特征锚定**：
- 关键词："社交"、"内容平台"、"创作者"、"博客系统"、"newsletter"、"播客"
- 业务流：UGC / 内容生产 → 分发 → 互动

### 必装 MCP

- `mcp__playwright` — UI 重项目
- `mcp__zai` — 图片 / 视频内容理解
- 平台 MCP 按业务选（Notion / X / LinkedIn 等如果有）

### 必装 skill

- `ecc:content-engine` — 多平台内容系统
- `ecc:brand-voice` — 内容语调一致性
- `ecc:article-writing` — 长文写作
- `ecc:seo` — 内容平台必装

### 强推 skill

- `ecc:crosspost` — 跨平台分发
- `ecc:frontend-design` — UI 设计感
- `ecc:design-system` — 设计一致性

### 必装 hook

- post-edit：lint + typecheck
- 内容质量 hook：如果有自动生成内容，跑一个 LLM-as-judge 检查质量

### 避雷

- ❌ **不要**用一套 prompt 生成所有平台内容（不同平台用不同 voice，参考 content-engine）
- ❌ **不要**忽略 a11y（社交平台 a11y 失分会被骂）

---

## 领域 10：教育 / 学习工具 / 课程平台

**项目特征锚定**：
- 关键词："教育"、"学习"、"课程"、"刷题"、"AI 助教"、"知识图谱"
- 业务流：内容组织 → 学习路径 → 进度追踪 → 反馈

### 必装 MCP

- `mcp__memory` — 学习记录 / 知识图谱适合
- `mcp__playwright` — UI 测试

### 必装 skill

- `ecc:claude-api` — AI 助教必装
- `ecc:cost-aware-llm-pipeline` — 学习场景对话多，省钱
- `ecc:context-budget` — 个性化推荐对话上下文管理

### 强推 skill

- `ecc:learning-path`（如果有该 skill；本 skill 自带 references/learning-path.md 可参考）
- `ecc:agent-eval` — 教学效果评估

### 必装 hook

- post-edit：lint + typecheck
- 学习数据完整性 hook：进度数据 schema 严格校验

### 避雷

- ❌ **不要**让 AI 直接出题（有事实错误风险），让 AI 改编已有题库
- ❌ **不要**用同一个 prompt 教所有水平的用户（按 learner level 分级）

---

## 不匹配领域时怎么办

如果你的项目不在以上 10 个领域：

1. 选**最接近的**领域，按它的"必装"先装
2. 跑一遍 skill 方案模式，让它给针对性 HARNESS_PLAN
3. **欢迎贡献**：你的项目领域有"标配组合"沉淀下来后，到 learning-path 阶段 5 时把它写入这个文件

---

## 跨领域共性（无论哪个领域都成立）

### 必装的 ecc skill（不分领域）

- `ecc:tdd-workflow`（除非项目极小）— TDD 是 AI 协作的最佳保险
- `ecc:git-workflow` — git 礼仪
- `ecc:coding-standards` — 通用代码规范

### 通常不该装的

- `ecc:remotion-video-creation` — 仅 Remotion 项目
- `ecc:swift-actor-persistence` — 仅 iOS 项目
- 各种 `ecc:springboot-*` — 仅 Spring Boot 项目
- 各种 `ecc:laravel-*` — 仅 Laravel 项目

**原则**：技术栈强相关的 skill 按项目选，**不要**预装所有语言的 skill。

---

## 决策口诀

> **能力按领域选，规范按技术栈选，质量按 Level 选**。
>
> 领域决定 MCP + 业务 skill。
> 技术栈决定语言 skill + lint hook。
> Level 决定文档密度 + 测试覆盖率。

---

*想看每个 MCP 详细介绍 → `mcp-registry.md`*
*想看完整方案模板 → `report-template.md`*
*回到 skill 入口 → `SKILL.md`*
