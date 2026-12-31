# ai-development-workflow

用 Codex 初始化和维护项目自己的开发文档。日常开发通过项目的 AGENTS.md、工作流和功能页衔接，换机时带上这些资料即可继续使用。

## 如何使用

安装单元为 [skills/ai-development-workflow](skills/ai-development-workflow/) 整个目录。新版仅显式调用，需安装包含 [openai.yaml](skills/ai-development-workflow/agents/openai.yaml) 的版本。旧版的安装验收不覆盖本次调整。

- 初始化时说“`$ai-development-workflow` 初始化这个项目，保留已有规则和分工。”
- 升级前说“`$ai-development-workflow` 比较项目工作流与新版模板，先讨论差异。”仅合并已授权的内容。
- 提取经验时说“`$ai-development-workflow` 分析这个项目有哪些可复用的开发经验。”默认只提建议。

轻量工具默认一份 AGENTS.md，标准非 Cocos 项目八份 MD，标准 Cocos 项目九份。已有资料优先复用。初始化不代跑导出、构建或提交，后续日常指令无需调用 Skill。

## 日常协作

| 你的指令 | Codex 的工作范围 |
|---|---|
| 先摸底，与我讨论 | 只读调查现状、已有决策和影响，列出需要拍板的问题 |
| 先写 MD | 只更新约定文档，写清方案、分工和验收点 |
| 开始改 | 按已确认方案直接实施并验证 |
| 检查一下 | 只读核对，说明问题、依据和未核实项 |
| 分析一下影响面 | 追踪依赖和受影响行为，给出回归建议 |
| 测试成功，收尾 | 按实际验收范围更新必要记录，交代遗留事项 |

例如“检查一下收尾是否完整”只检查。已有功能优先维护原任务页，新会话从项目资料恢复，不需要重新粘贴整段讨论。

## 仓库导航

- [入口](skills/ai-development-workflow/SKILL.md)、[初始化与维护说明](skills/ai-development-workflow/references/)及[九份项目模板](skills/ai-development-workflow/assets/templates/)
- [建设方案](AI游戏开发工作流与Skill建设方案.md)、[验收场景](tests/第二轮验收场景.md)及[变更记录](CHANGELOG.md)
