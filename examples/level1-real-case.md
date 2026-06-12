# Level 1 真实案例：照片整理 CLI 脚本

> harness-architect 的 Level 1 worked example。
> 看点不是"推荐了什么"，是**没推荐什么**——Level 1 的核心技能是克制。
> 对照阅读：`seedance-real-case.md` 是光谱另一端（Level 3-4 双仓）。

---

## 项目背景

用户（化名小李）：会一点 Python 的新人，想做一个"按拍摄日期自动整理照片"的命令行脚本。
几千张照片散在十几个文件夹，手动整理过两次，这次想让 AI 写个工具一劳永逸。

## 阶段 1：画像（新人，8 问简化为 4 问）

| 维度 | 结果 |
|------|------|
| 项目类型 | CLI 脚本工具 |
| 预期规模 | ~200-300 行（单文件）|
| 技术栈 | Python + Pillow（读 EXIF）|
| 维护者 | 1 人 |
| 经验水平 | 新人（Q5 直接问出来的，不是猜的）|
| AI 介入深度 | 几乎全部 |
| 业务复杂度 | 纯工具型 |
| 项目领域 | 领域 3：代码工具 / CLI |

**Level 评定：Level 1**（决策矩阵：<300 行 / 单人 / 短期）

## 阶段 2：风险（只标 2 个，不要全标高）

1. 🔴 **R3 Trust-then-Verify Gap**（高）——AI 全写 + 新人看不出 bug + **操作对象是不可恢复的照片文件**
2. 🟡 **R4 Over-Specified CLAUDE.md**（中）——新人通病，提前打预防针

R1 / R2 / R5 / R6 不标：单文件项目谈不上跨模块污染、重复实现。

## 阶段 3-4：方案（L1 精简模板实例）

### 1. CLAUDE.md（12 行，项目根目录）

```markdown
# photo-organizer

按 EXIF 拍摄日期整理照片的 CLI 脚本。单文件 organize.py。

## 铁律
- 先想清楚再写；不确定就问我（多种理解时列出来让我选）
- 最少代码解决问题，不要加我没要求的功能
- 每次修改后必须先跑 `python organize.py --dry-run ~/test-photos` 看输出再交付
- 任何会移动/删除文件的逻辑，必须先有 --dry-run 路径

## 命令
- 测试运行：python organize.py --dry-run <dir>
- 真实运行：python organize.py <dir>
```

为什么是这 12 行：

- 前两条 = Karpathy 4 铁律按本项目裁剪（洞察 12 🟡）——4 条砍成 2 条，
  Surgical Changes 对单文件项目意义不大，砍掉
- 后两条 = R3 的对策：**--dry-run 就是这个项目的"自验证"**（洞察 5 🟢）——
  不装任何测试框架，让 AI 每次先空跑给用户看结果。
  风险对策不是"加机制"，是把唯一致命风险（误删照片）转化成 AI 可自验证的设计
- 没有"写干净的代码"这类废话（洞察 4 🟢 exclude 表）

### 2. Hook：0 个

规模不到。lint 对 300 行的个人脚本是仪式感，不是保险。
CLAUDE.md 第 3 条（dry-run 自验证）以零成本承担了 hook 的职责。

### 3. 工具：0 个 MCP，0 个第三方 skill

- 不装 context7：Pillow 的 EXIF API 十年没变，训练数据足够
- 不装 ecc:*：领域 3 的"必装"按 Level 2+ 设计，Level 1 全部跳过
- 不建 TODO.md / design-rules / subagent / thoughts/：全是过度工程

### 4. 工作流（口头约定，不写文件）

1. 新任务 `/clear`
2. 让 AI 先说思路再写代码（新人专属：思路看不懂就别让它写）
3. 每次改完跑 --dry-run，肉眼比对 5 张照片的预期去向
4. 纠正 2 次没对 → `/clear` 重开（🟢 官方）

---

## 这个案例的教学点

**新人会想全都要**。按"网上教程"配置，小李大概会装上：
pre-commit hook + pytest + TODO.md + 3 个 MCP + 一套 ecc skill——
对一个 300 行脚本，配置时间 > 写脚本时间，且每一项都在消耗注意力（洞察 1 🟢）。

**Level 1 的全部 harness = 12 行 CLAUDE.md + 一个 --dry-run 习惯。**

## 重跑信号

出现任一情况，回来重跑 harness-architect：

- 脚本长到 500+ 行 / 拆成多个文件
- 想加 GUI 或发布给别人用
- AI 开始反复犯同一个错（说明 12 行里缺了一条该有的约束）

---

*回到主流程 → SKILL.md*
*想看另一端 → examples/seedance-real-case.md（Level 3-4 双仓体检）*
