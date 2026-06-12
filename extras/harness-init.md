---
description: 一键进入 harness-architect 装机模式：扫描项目 → 3 问 → 确认一次 → 直接配好 AI 协作环境
---

进入 harness-architect skill 的**装机模式（模式 D）**，为当前项目配置 AI 协作环境。

严格按 harness-architect 的 `references/install-mode.md` 5 步流程执行：

1. 静默扫描当前项目（技术栈 / 规模 / 已有 harness 资产，能推断的不问）
2. 三问（项目做什么 / 规模与维护者 / 有无高危特征），一次问完
3. 一屏"将创建/修改什么"清单，等我确认一次
4. 直接生成：CLAUDE.md、.claude/settings.json hooks、.claude/HARNESS_NOTES.md、
   .claude/harness-cheatcard.html
5. 实测验证 hook 生效，汇报 + 贴墙三习惯

红线：本命令是装机模式的**唯一入口**（对话语义不触发装机）；只碰 harness 文件，
绝不碰业务代码；已有文件合并不覆盖；不讲原理（依据记入笔记）。

补充要求：$ARGUMENTS
