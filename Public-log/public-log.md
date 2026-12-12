# 更新日志

> 最新在最上。

## (31) 2026-12-12 · 选型调研：先查后写

- 总入口新增共享规范 `references/research-first.md`：写新模块、做外部集成、加依赖前，先查业务仓库、团队栈与成熟开源方案；过技术栈、许可、漏洞三道门槛后，决定采用、扩展、组合还是自研；装外部东西前先汇报、等用户拍板；结论写进技术方案的选型调研记录。
- 可选增强：第三方技能 ECC `search-first`、Agent-Reach，connector Context7、GitHub。规则全部内置，不装也能用；装了多一条搜索渠道，没装要说明哪条渠道没查。技能不替用户安装。
- 架构师：工作流程加「选型调研」一步，技术方案 2.2 加「选型调研记录」表与对应自检；后端、前端、技术测试加指针。
- 借鉴来源新增 affaan-m/everything-claude-code 的 search-first（MIT）与 mturac/skill-hunter（MIT，只借思路）。

## (29) 2026-11-19 · 首版：五个研发技能

- 新增 `vibe-development` 总入口：判断研发进行到哪一步，交给对应角色；持有四个角色共用的规范：团队技术栈、业务仓库布局、OpenAPI 接口契约、错误码口径。
- 新增 `vibe-development-architect`：开工前做技术可行性体检，按团队技术文档模板出技术方案，图用 Mermaid。
- 新增 `vibe-development-backend`：Python 3.12 + FastAPI + SQLModel + SQLite（单机单实例）+ Alembic，附可复制的公共代码模板与交付自检。
- 新增 `vibe-development-frontend`：一个技能管两端，后台 Ant Design Pro、C 端 ReactLynx；请求代码由 `openapi.json` 生成。
- 新增 `vibe-development-qa`：提测前的技术测试，包括单元、契约、迁移、组件、端到端、性能基线，以及技术测试报告模板。
- 借鉴来源与许可见 README。
