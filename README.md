# vibe development

一套 Claude Code 研发技能：拿到已过评审的 PRD，按团队技术栈出技术方案、写后端、写前端、做提测前的技术测试。

```
PRD（vibe-designing 产出）
  → vibe-development-architect   技术方案（团队技术文档模板）
  → vibe-development-backend     Python 3.12 + FastAPI + SQLModel + SQLite + Alembic
  ∥ vibe-development-frontend    后台 Ant Design Pro + C 端 ReactLynx
  → vibe-development-qa          单元 · 契约 · 集成 · 端到端 · 性能基线 → 技术测试报告
  → 提测，交 vibe-designing-qa 做业务验收
```

## 技能

| 技能 | 角色 | 产出 |
|---|---|---|
| `vibe-development` | 总入口 | 判断阶段、路由；持有共用规范：技术栈、仓库布局、接口契约、错误码 |
| `vibe-development-architect` | 技术架构师 | `docs/技术方案-*.md` |
| `vibe-development-backend` | 后端开发 | 后端代码、Alembic 迁移、根目录 `openapi.json` |
| `vibe-development-frontend` | 前端开发 | 后台与 C 端代码，请求代码由 `openapi.json` 生成 |
| `vibe-development-qa` | 技术测试 | 测试代码、`docs/技术测试报告-*.md` |

## 主要约定

- **接口只有一份真源**：FastAPI 生成的 `openapi.json` 放仓库根目录、随代码提交；前端请求代码由它生成、不手改。
- **一套错误码**：Ant Design Pro 的 `success / data / errorCode / errorMessage / showType` 结构，`errorCode` 用 `<模块>_<原因>` 字符串。
- **SQLite 单机单实例**：需求超出时把问题交给用户，不自行换库或加中间件。
- **后端、前端只交代码**；测试代码与技术测试报告归 qa。
- **自己定的默认值标 🔶、要用户答的标 🔵**，在回复末尾汇总。
- **先查后写**：写新模块、做外部集成、加依赖前，先查业务仓库、团队栈和成熟开源方案，过技术栈、许可、漏洞三道门槛，再决定采用、扩展还是自研；结论写进技术方案的选型调研记录。
- **安全与缺陷**：后端交付前按安全自检过一遍（数据归属、注入、密钥、限流、上传等）；修缺陷先写能复现的失败测试再修根因，复现测试留作回归。
- **改已有功能与线上稳定**：改已有模块先写特征测试钉住现状，结构与行为分开提交；交付前搜残留桩与吞异常；外部调用设超时、限并发、只重试安全的请求；C 端写接口带幂等键防重复提交；一次发版的迁移只做「加」。
- **C 端契约兼容**：改 C 端接口先判兼容还是破坏，破坏性改动走「先加、再切、后删」，旧版 bundle 不被打坏。
- **多 agent 分模块开发**：模块多、前后端都要做时，总入口当编排者，按模块切工作包，上面列业务流程（用户从入口到看到结果的一件事），先接通排第一的那条、每接通一段就从入口走一次；技术方案覆盖整个需求，接口契约按开发阶段写、一次只冻一个阶段，冻结后才开工；可写文件不重叠，`openapi.json`、迁移链等共用文件只由编排者串行改；写代码、冷读审核、写测试分开派，状态写成「状态词 @证据层级」，循环到完成定义（含技术测试的提测准入）全部满足，改方案、改契约、推送部署前停下问用户。
- **agent 工作环境随仓库走**：业务仓库根目录放 `AGENTS.md`（`CLAUDE.md` 只一行引入它）、一条命令跑完的检查脚本、Claude Code / Codex / OpenCode 的权限配置和停下前自动检查的钩子；测试与检查配置算判卷标准，改动要声明更严还是更松，放宽要用户同意；按改动内容定风险等级，只能往高报；先过体检再放手让 agent 无人值守。开发这层碰到问题，先查工具官方文档，再查 developertoolkit.ai。
- **本机开发、服务器运行**：部署与回退、备份恢复、定时任务、服务器上的 agent，以及 Windows 往 Linux 跑脚本的常见坑，做法写在总入口里：先只读盘点、读不到就判失败、改完走一次真实业务调用、连接断开先查实际状态不重跑、回退类代码先写规则和故障矩阵。
- **方案不做重、卡住就止损、出问题就复盘**：技术方案先写使用事实（谁用、多少量、出错的代价），每个设计项都要有来由，超过门槛给「最小可用 / 推荐 / 完整」取舍表由用户选；同一处修了两次还不过就停手，判断卡在哪一类，限时自己找办法，不行就带选项问用户；每次返工当轮记下原因和以后怎么防，提测前出一份复盘，重复出现的问题升级成规则或检查。
- **主动推进，即时向幕僚长汇报**：总指挥和各岗位不等人来问，每轮扫一遍在途的子代理，看超时、受阻、等依赖、反复返工、绕开问题这些信号，能解决的当下解决；进度到节点就报，卡点、阻碍、疑问发现当下就报给幕僚长。需求范围内的由幕僚长定，推送部署、接受风险、动需求仍要用户本人定。

## 安装

把 `*.skill`（ZIP）解压到 `~/.claude/skills/` 下，每个技能一个目录。

## 可选增强

选型调研时可以多用下面几条渠道。都是可选的：技能里规则齐全，不装也能用；装了只是查得更全。技能不会替你安装，安装方法见总入口 `references/research-first.md` 第 2 节。

| 名称 | 类型 | 用途 | 许可 |
|---|---|---|---|
| ECC `search-first`（affaan-m/everything-claude-code） | 第三方技能（只装这一个） | 先查后写的预检与决策流程 | MIT |
| Agent-Reach（Panniantong/Agent-Reach） | 第三方技能 + CLI | 联网读取的补充渠道 | MIT |
| Context7（upstash/context7） | MCP connector | 按版本查库文档 | MIT |
| GitHub（官方 MCP 或 `gh` CLI） | connector | 搜仓库、搜代码 | — |

## 借鉴来源与许可

各技能只借思路、用自己的话写，出处写在各自 `SKILL.md` 末尾的「借鉴来源」：

| 来源 | 许可 |
|---|---|
| tt-a1i/archify | Apache-2.0 |
| Jeffallan/claude-skills | MIT |
| PramodDutta/qaskills | MIT |
| vercel-labs/agent-skills | MIT |
| vercel-labs/agent-browser | Apache-2.0 |
| wshobson/agents | MIT |
| affaan-m/ECC（原 everything-claude-code；search-first，以及安全审查、契约变更、修缺陷、代码审查、防放宽测试的规则，只借思路） | MIT |
| wondelai/skills（残留桩与吞异常、改已有功能、外部调用稳定性、幂等键、请求日志与迁移只加的规则；harness-audit 的 agent 工作环境体检与配置写法，只借思路） | MIT |
| developertoolkit.ai（agent 工作环境的方法：放手程度、改动风险、判卷保护、PR 证据、并行隔离；只借方法、用自己的话写，并列为排查问题时查阅的资料） | 无开放许可，未搬用原文 |
| github/spec-kit（覆盖表、收尾补漏、约定门禁的思路）、agents.md | MIT |
| OpenCode 官方文档与源码（权限、只读子代理、停下前检查插件的写法） | MIT |
| GitHub Copilot 文档（agent 开的 PR 的审批与钩子） | CC BY 4.0 |
| Claude Code 官方文档与 Anthropic 工程博客、OpenAI Harness engineering 与 Codex 文档、martinfowler.com 的 Exploring Generative AI 系列、Addy Osmani、Simon Willison、humanlayer/12-factor-agents（agent 工作环境的方法论与问题排查，只借方法、用自己的话写） | 无开放许可或 CC BY-SA，未搬用原文 |
| mturac/skill-hunter（只借思路） | MIT |
| obsidianmd/obsidian-skills（只调用） | MIT |
