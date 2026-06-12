# MCP Server Registry

> 主流 MCP（Model Context Protocol）server 推荐池。
> **MCP 是什么**：让 AI 直接调用外部能力（搜网页、跑浏览器、查数据库、调 GitHub API）的协议，
> 一次配置，所有 Claude Code 会话都能用。
>
> **核心认知**：MCP 替代"自己写 API client"。能装的 MCP 千万别自己撸 SDK 调用。

---

## 安装前必读：来源与可用性（v5 新增）

| 类型 | 例子 | 注意 |
|------|------|------|
| 官方 / 准官方 | playwright、github、postgres | 文档全，装了就能用 |
| 社区 | exa、context7、sequential-thinking、memory | 质量好，但多数要配 API key |
| 平台绑定 | zai（智谱）、web-search-prime、web-reader、zread | 依赖特定服务商账号，**用户环境可能根本没有** |

推荐任何 MCP 前的三步：
1. 确认用户环境**已装或能装**（有对应账号 / key）——推荐装不上的工具比不推荐更糟
2. 装完让用户**在干净对话里测一次**（配置错时报 401/404，AI 不知道是配置问题）
3. 写进 CLAUDE.md 的"AI 工具使用规则"段（见文末写法）——光装不教，AI 跑回老方法

---

## 分类索引

| 类别 | 主要 MCP | 用一句话 |
|------|---------|---------|
| **文档查询** | context7、web-reader | 让 AI 用最新版库文档而不是训练数据 |
| **网页搜索** | exa、web-search-prime | 给 AI 联网能力 |
| **浏览器自动化** | playwright、chrome-devtools、browser-tools | 让 AI 真跑浏览器测 UI |
| **代码托管** | github、zread | 操作 PR / Issue / 代码库 |
| **AI 媒体生成** | fal-ai | 图像 / 视频 / 音频统一入口 |
| **多模态理解** | zai | 截图诊断 / UI diff / 视频理解 |
| **记忆 / 知识** | memory | 长期记忆 + 知识图谱 |
| **结构化推理** | sequential-thinking | 让 AI 分步骤想 |
| **数据库 / 服务** | postgres、supabase、stripe、notion、linear | 业务系统集成 |

---

## 详细推荐

### 类别 1：文档查询（几乎所有项目都该装）

#### `mcp__context7`

**用途**：实时拉取主流库 / 框架 / SDK 的最新文档。

**何时装**：
- ✅ 项目用了任何主流框架（React、Next.js、Django、Spring Boot、Anthropic SDK 等）
- ✅ 你怀疑 AI 的"训练数据知识"已过时
- ✅ 升级 / 迁移版本时（如 React 18 → 19）

**何时不装**：
- ❌ 纯自研业务代码，几乎不依赖第三方库
- ❌ 项目用的库非常小众（Context7 可能没收录）

**配对 skill**：`ecc:documentation-lookup` / `ecc:docs`

**项目特征**：`package.json` / `pyproject.toml` 里有任何主流库依赖 → 装。

**节省**：每次 AI 写代码前**不需要**让你贴文档进对话。

---

#### `mcp__web-reader`

**用途**：让 AI 读任意网页的内容。

**何时装**：
- ✅ 项目需要研究外部资源（博客、官方公告、API 文档不在 context7 里的）
- ✅ 用户经常在对话里贴 URL 让 AI 看

**何时不装**：
- ❌ 项目封闭（如本地 CLI 工具）

**对比**：
- `context7` 强在**主流库**的精确文档
- `web-reader` 强在**任意网页**的兜底读取
- 两个互补，常常一起装

---

### 类别 2：网页搜索（中型以上项目几乎必装）

#### `mcp__exa`（神经搜索）

**用途**：高质量的网页 / 代码 / 公司 / 人物搜索，比 Google 更聚焦"开发者价值"。

**何时装**：
- ✅ 项目需要查"最新的 X 库怎么用"、"竞品如何实现 Y"
- ✅ 做产品调研 / 竞品分析
- ✅ Deep research 类任务（多源综合）

**何时不装**：
- ❌ Level 1 极简项目

**配对 skill**：`ecc:exa-search`、`ecc:deep-research`

**用例对比**：
```
任务："找一下其他 AI 视频生成 SaaS 怎么处理失败任务的退款"
- 不装 exa：AI 凭训练数据猜，可能给过时方案
- 装了 exa：AI 实时搜 3 个项目的 GitHub issue + 博客，给基于证据的方案
```

---

#### `mcp__web-search-prime`

**用途**：通用网页搜索（对比 exa 偏开发者，prime 更通用）。

**何时装**：
- ✅ 项目内容偏运营 / 市场 / 内容创作（不只是技术）
- ✅ 想要冗余兜底（exa 没找到时换 prime）

**何时不装**：
- ❌ 已装 exa 且效果够

---

### 类别 3：浏览器自动化（前端 / Web 项目必装）

#### `mcp__playwright`

**用途**：完整的浏览器自动化（点击、填表、截图、网络请求拦截、断言）。

**何时装**：
- ✅ 任何前端项目（让 AI 自验证 UI 改动）
- ✅ E2E 测试自动化
- ✅ 网页爬虫 / 数据提取

**何时不装**：
- ❌ 纯后端 API 项目（没 UI）

**配对 skill**：`ecc:e2e-testing`、`ecc:browser-qa`、`ecc:canary-watch`

**项目特征**：有 `index.html` / React 路由 / Next.js → 装。

**杀手锏**：让 AI 改完 UI 后**自己跑浏览器截图比对**，这是洞察 5（让 AI 自验证）的最强实现。

---

#### `mcp__chrome-devtools` / `mcp__browser-tools`

**用途**：和 Playwright 类似，但侧重**调试**——console、network、performance、lighthouse。

**何时装**：
- ✅ 调试性能问题、Core Web Vitals
- ✅ 排查"在我浏览器里跑挂了"类问题
- ✅ 已有 Playwright 但要补调试能力

**何时不装**：
- ❌ 已装 Playwright 且项目不重性能调试

**配对 skill**：`chrome-devtools-mcp:a11y-debugging`、`chrome-devtools-mcp:debug-optimize-lcp`、`chrome-devtools-mcp:memory-leak-debugging`

**选择口诀**：测试用 Playwright，调试用 chrome-devtools，两个都装最好。

---

### 类别 4：代码托管

#### `mcp__github`

**用途**：操作 GitHub repo / PR / Issue / CI 状态，无需切到浏览器。

**何时装**：
- ✅ 项目托管在 GitHub
- ✅ 想让 AI 帮你 triage issue、写 PR description、查 CI 失败原因

**何时不装**：
- ❌ 用 GitLab / Gitee（这两个有各自的 MCP，或用 `gh` CLI 替代）

**配对 skill**：`ecc:github-ops`、`ecc:opensource-pipeline`

---

#### `mcp__zread`

**用途**：浏览**任意开源仓库**的结构、读文件、搜文档（不用 git clone）。

**何时装**：
- ✅ 经常需要参考其他开源项目实现
- ✅ 研究"X 库内部是怎么实现 Y 的"
- ✅ 学习模式（看 HumanLayer / Karpathy 的 CLAUDE.md 长什么样）

**何时不装**：
- ❌ 完全闭源 / 不需要外部代码参考

---

### 类别 5：AI 媒体生成

#### `mcp__fal-ai`

**用途**：图像 / 视频 / 音频 / TTS 生成的统一入口。集成 fal.ai 上几百个模型。

**何时装**：
- ✅ 项目要生图 / 生视频 / 生音频
- ✅ 不想为每个模型撸一遍 client
- ✅ 项目类型：AI 内容生成 SaaS、创意工具、视频剪辑、配音工具

**何时不装**：
- ❌ 项目只用文本 LLM，不涉及多模态

**配对 skill**：`ecc:fal-ai-media`

**真实案例**：Seedance 项目就是个对照——他们**自己撸**了火山方舟 / Gemini / Nano Banana 的 client，
代码量大约 2000 行（在 `app/services/image_generation.py` 等）。如果一开始装了 fal-ai MCP，
能减 80% 这部分代码。

---

### 类别 6：多模态理解（视觉诊断）

#### `mcp__zai`

**用途**：分析图像 / 视频 / 截图 / 技术图。包含：
- 截图 OCR
- UI diff 比对
- 错误截图诊断
- 视频内容理解
- UI → 代码（artifact 生成）

**何时装**：
- ✅ 前端项目（让 AI 看截图找 UI bug）
- ✅ 视觉密集型应用（生图、视频、设计工具）
- ✅ 用户报 bug 时常贴截图

**何时不装**：
- ❌ 纯后端 / CLI 工具

**用例**：用户贴一张错误截图 → `zai diagnose_error_screenshot` → AI 直接定位代码错误位置。

---

### 类别 7：记忆 / 知识图谱

#### `mcp__memory`

**用途**：长期 entity-relation 记忆。让 AI 跨会话记住"X 项目用了哪个数据库 / Y 同事负责什么"。

**何时装**：
- ✅ 长期项目，AI 介入深度高
- ✅ 多人协作，需要共享上下文
- ✅ 想替代"每次都贴一遍 README"

**何时不装**：
- ❌ 一次性 / 短期项目
- ❌ 项目特性可以从代码完全推断（不需要外部记忆）

**注意**：Claude Code 自带的 `memory/` 文件系统（在 `~/.claude/projects/X/memory/`）
是更轻量的方案。MCP memory 是图谱型，适合 entity 多 / 关系复杂的场景。

---

### 类别 8：结构化推理

#### `mcp__sequential-thinking`

**用途**：让 AI 显式分步骤思考，每步可修正。

**何时装**：
- ✅ 业务复杂度高（多步骤决策）
- ✅ 调试复杂 bug
- ✅ 设计 / 规划类任务

**何时不装**：
- ❌ Level 1-2 简单项目
- ❌ AI 默认的 thinking 已经够

**对比**：Claude 4.x 内建 extended thinking 在多数场景已经够。这个 MCP 在"需要让用户看到思考过程 / 中间结果可干预"时才有差异化价值。

---

### 类别 9：数据库 / 服务集成（按项目领域选）

按项目类型分别装，不要一上来全装。

| MCP | 适用项目 |
|-----|---------|
| `mcp__postgres` | 后端有 PostgreSQL |
| `mcp__supabase` | 用 Supabase 做 BaaS |
| `mcp__stripe` | 订阅 / 支付 |
| `mcp__notion` | 文档 / 知识库管理 |
| `mcp__linear` | 项目管理 / 任务追踪 |
| `mcp__slack` | 团队沟通自动化 |

**选择原则**：你已经在用这个服务 → 装它的 MCP。**没在用就别装**——不要"以后可能用得着"地预装。

---

## 通用安装建议

### 最小集（任何项目都该装）

```
mcp__context7        # 实时文档查询
mcp__exa             # 网页搜索（Level 2+ 项目几乎必备）
```

两个加起来不消耗多少 context，给项目带来质变能力。

### Web 前端项目额外

```
mcp__playwright      # E2E + 自验证
mcp__chrome-devtools # 调试
mcp__zai             # 截图诊断
```

### AI 内容生成项目额外

```
mcp__fal-ai          # 图/视频/音频生成
mcp__zai             # 视觉理解 / 视频分析
```

### 数据 / 后端项目额外

```
mcp__postgres / mcp__supabase  # 数据库
mcp__github                     # PR / CI 自动化
```

---

## 反模式（避免）

| 反模式 | 后果 | 修正 |
|--------|------|------|
| **一次装 10+ 个 MCP "以备不时之需"** | 每次启动都加载所有 MCP 描述，污染 context | 按需装 |
| **装了 MCP 但不告诉 AI 何时用** | AI 不知道有这个能力，跑回老方法 | 在 CLAUDE.md 或 skill 里写"做 X 用 Y MCP" |
| **自己撸 SDK 调用主流服务** | 重复造轮子，bug 多 | 先查有没有对应 MCP |
| **MCP 装了但配置错** | 调用时报 401/404，AI 不知道是配置问题 | 装完立即在干净对话里测一次 |
| **混用同类 MCP**（如同时装 playwright + chrome-devtools 但混用）| AI 不一致 | CLAUDE.md 明确"测试用 X，调试用 Y" |

---

## 怎么把 MCP 写进 CLAUDE.md

不要直接列"装了 X、Y、Z MCP"。**告诉 AI 何时该用哪个**：

```markdown
## AI 工具使用规则

- 查任何主流库的最新 API → 用 `context7`
- 找其他开源项目怎么实现 X → 用 `exa` web search
- UI 改完要验证 → 用 `playwright` 跑 e2e + 截图
- 用户贴截图报 bug → 用 `zai diagnose_error_screenshot` 先看
- 生图 / 视频 → **不要**自己撸 client，用 `fal-ai` MCP
```

这种写法既简短（< 10 行）又能让 AI 主动调用工具。

---

## 与 skill 的配对模式

每个 MCP 通常配套一个 ecc skill，提供"用这个 MCP 的最佳实践模式"：

| MCP | 配套 skill |
|-----|----------|
| context7 | ecc:documentation-lookup |
| exa | ecc:exa-search、ecc:deep-research |
| playwright | ecc:e2e-testing、ecc:browser-qa |
| fal-ai | ecc:fal-ai-media |
| github | ecc:github-ops |
| chrome-devtools | chrome-devtools-mcp:* 系列 |

**推荐策略**：**MCP + 配套 skill 一起装**。MCP 是能力，skill 是用法。光装 MCP 不教 AI 怎么用，效果会打折。

---

*想看按项目领域推荐的标配工具组合 → `domain-presets.md`*
