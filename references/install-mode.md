# Install Mode — 模式 D：装机模式手册

> 目标用户：**不想学 harness、只想被带着做对的程序员**。
> 原则：少问、快装、可验证、留笔记、**不讲原理**——想听原理的用户会自己问，那时切模式 B。
> 与模式 A 的区别：A 产出报告让用户自己动手；D 经一次确认后**直接配置好**。

---

## 红线（执行前必读）

0. **唯一入口：`/harness-init` 显式命令**。语义触发（用户在对话里说"装机 / 直接配好"）
   **一律不进入本模式**——只告知用户敲 `/harness-init`，未安装命令文件的给出复制命令
   （`extras/harness-init.md` → `.claude/commands/`），并提供模式 A 作为替代
1. **只创建/修改 harness 文件**：`CLAUDE.md`、`.claude/settings.json`、`.claude/rules/**`、
   `.claude/HARNESS_NOTES.md`、`.claude/harness-cheatcard.html`。
   **绝不碰业务代码、CI 配置、git 配置**
2. **绝不静默覆盖**：
   - CLAUDE.md 已存在 → 展示"保留什么 / 追加什么 / 建议删什么"，确认后才动
   - settings.json 已存在 → 先读取，**合并**进 hooks 字段，用户原有配置一字不动
3. **决策依据写进 NOTES，不写进对话**——每条配置在 HARNESS_NOTES.md 里标洞察编号，
   对话里只说装了什么，不解释为什么
4. **装完必须实测**——没验证过的 hook 等于没装（洞察 5）

---

## 流程（5 步，目标 10 分钟内完成）

### 第 1 步：静默扫描（能推断的不问）

| 看什么 | 推断什么 |
|--------|---------|
| package.json / pyproject.toml / go.mod / Cargo.toml | 技术栈 + **已有的** lint / test / format 命令 |
| 主语言文件行数合计 | 规模 → Level 初判 |
| `git log --format='%ae' \| sort -u` | 维护者数量 |
| README / 目录结构 | 项目领域初判 |
| 已有 CLAUDE.md / .claude/ / .cursor/ | 已有 harness 资产 → 决定全新装还是增量补 |

### 第 2 步：三问（一次问完，不分批）

只问扫描推断不出的；已推断的改为"我看到 X，对吗"式确认：

1. **这个项目做什么？**（一句话 → 匹配 domain-presets.md 领域 1-10）
2. **预计规模 / 几个人维护？**（扫描已有数据则跳过）
3. **有没有高危特征？**——支付 / 医疗 / 交易 / 用户隐私数据
   （有 → 安全 hook 必装 + "改动先写测试"写入 CLAUDE.md）

### 第 3 步：一屏清单，确认一次

按 Level + 领域查 `domain-presets.md` / `skill-registry.md`，输出**一张表**（不是报告）：

| 将创建/修改 | 内容概要 | 依据 |
|------------|---------|------|
| CLAUDE.md（N 行）| 铁律 + 真实命令 + 项目约束 | 洞察 12 / 4 |
| .claude/settings.json | PostToolUse lint hook | 洞察 6 |
| .claude/HARNESS_NOTES.md | 配置笔记 + 演进日志 | — |
| .claude/harness-cheatcard.html | 可打印速查卡 | — |
| （待办，不代装）MCP：xxx | 给安装命令，用户自己跑 | 洞察 29 |

等用户确认 / 删减。**只确认这一次**（洞察 33"先确认再动手"），确认后一口气装完，中途不再打断。

### 第 4 步：执行（顺序固定）

1. **CLAUDE.md** —— 按 Level 行数预算（L1 ≤15 / L2 ≤40 / L3 ≤60），骨架见模板库
2. **`.claude/settings.json`** —— hooks 模板见下；已有文件先读再合并
3. **`.claude/HARNESS_NOTES.md`** —— 模板见下
4. **`.claude/harness-cheatcard.html`** —— 读 `cheatcard-template.html`，替换全部 `{{...}}` 占位符
   （L1/L2 删掉架构图区块；命令必须用本项目**真实命令**）
5. 检查 `.gitignore` 含 `CLAUDE.local.md`（没有就加一行）

### 第 5 步：验证 + 收尾

1. **实测 hook**：编辑一个无害文件触发 PostToolUse，确认 lint 真的跑了
   - 失败 → 按洞察 28 优雅降级（保证不阻塞），把"hook 待修"写进 NOTES 待办，如实告知用户
2. 汇报（≤10 行）：装了什么 + 验证结果 + **贴墙三习惯**：
   - 新任务先 `/clear`
   - 纠正 2 次没对 → `/clear` 重开
   - 改完让 AI 自己跑 `{{本项目验证命令}}`
3. 结尾固定一句：
   > 速查卡在 `.claude/harness-cheatcard.html`（浏览器打开，可打印贴桌上）。
   > 每条配置的依据都在 `.claude/HARNESS_NOTES.md` 里标了编号——想听原理，问我"为什么 X"。

---

## 模板库

### CLAUDE.md 骨架（按 Level 填充，行数是硬预算）

```markdown
# {{项目名}}

{{一句话：做什么 + 技术栈}}

## 铁律
- 先想清楚再写；不确定就问（多种理解时列出来让用户选）
- 最少代码解决问题，不加没要求的功能
- 改完必须跑 {{验证命令}} 自验证后再交付

## 命令
- 开发：{{...}}
- 测试：{{...}}
- lint：{{...}}

{{L1 到此为止（再加至多 2 条项目特有约束）；
  L2 加"关键约束"段；L3 加顶部 ASCII 架构图 + 跨模块约定}}
```

填充规则：
- 命令必须是**第 1 步扫描出来的真实命令**，不是猜的
- 高危项目 → 加一条"涉及 {{支付/隐私/交易}} 的改动必须先写测试再实现"
- 禁止写洞察 4 exclude 表里的内容（语言通用约定 / "写干净代码" 等废话）

### hooks 模板（写入 .claude/settings.json）

Node / TS（项目已有 eslint）：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path // empty' 2>/dev/null); case \"$f\" in *.ts|*.tsx|*.js|*.jsx) npx eslint --fix \"$f\" >&2 || true;; esac"
          }
        ]
      }
    ]
  }
}
```

Python（项目已有 ruff）：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path // empty' 2>/dev/null); case \"$f\" in *.py) ruff check --fix \"$f\" >&2 || true;; esac"
          }
        ]
      }
    ]
  }
}
```

**适配规则（比模板本身重要）**：
- 优先用项目**已有的** lint 配置；没有 linter → 列入第 3 步清单单独确认要不要装，不擅自装
- `jq` 不存在（Windows 常见）→ 降级为整项目快速 lint（`npm run -s lint || true`），
  并在 NOTES 记一条"可优化为单文件 lint"
- 一律非阻塞（`|| true`，输出走 stderr 提示 AI 修）——过严的 hook 会被全员绕过（洞察 28）
- 高危项目加 PreToolUse 保护：匹配 `.env` / 密钥文件写入 → 退出码 2 阻断

### HARNESS_NOTES.md 模板

```markdown
# Harness Notes — {{项目名}}

> harness-architect 装机模式生成 · {{日期}}
> 这是你的 harness 笔记：装了什么、为什么、什么时候该改。AI 和你都会维护它。

## 当前配置

| 配置 | 位置 | 为什么（依据）| 什么时候删/升级 |
|------|------|--------------|----------------|
| CLAUDE.md（{{N}} 行）| ./CLAUDE.md | 洞察 {{...}} | 超过 {{Level 上限}} 行 → design-rules 分流 |
| lint hook | .claude/settings.json | 洞察 6：能强制就不劝说 | lint 进 CI 后可简化 |
| 速查卡 | .claude/harness-cheatcard.html | — | 命令变了记得让 AI 重新生成 |

## 待办（需要你自己做的）

- [ ] {{如：装 context7 MCP：`claude mcp add context7 -- npx -y @upstash/context7-mcp`}}

## 贴墙三习惯

1. 新任务先 `/clear`
2. 纠正 2 次没对 → `/clear` 重开
3. 改完让 AI 自己跑 `{{验证命令}}`

## 演进日志

| 日期 | 改了什么 | 原因 |
|------|---------|------|
| {{日期}} | 初始装机（Level {{N}}，领域 {{X}}）| — |

## 出现这些信号，回来找我

- CLAUDE.md 超过 {{Level 上限}} 行 → 对 AI 说 "review 我的 harness"
- AI 反复忽略某条规则 → 删掉或转 hook
- 项目规模翻倍 / 加人 → 对 AI 说 "重新装机评估"
```

---

## 与其他模式的衔接

- 装机中途用户问"为什么装这个" → 暂停，切模式 B 回答，答完问"继续装吗？"
- 装完用户说"看看装得对不对" → 模式 C（体检刚装的东西完全成立）
- 用户要完整论证 / 团队评审材料 → 模式 A 出 HARNESS_PLAN.md
