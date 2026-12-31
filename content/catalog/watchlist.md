# 观察清单

这些项目有价值，但当前较新、采用度较低、兼容性未完全确认，或更像完整框架而非可直接复制的 Skill。建议在沙箱仓库评估，不直接作为团队标准。

| 项目 | 为什么关注 | 当前限制 | 链接 |
|---|---|---|---|
| NVIDIA SkillEvaluator | 2026-11-23 复核官方 SKILL.md、许可证与安装说明；区分静态质量检查、语义去重和有/无 Skill 的 Agent 对照评测，帮助判断 Skill 是否适合任务 | Apache-2.0；Python 3.12–3.14。扫描器可能下载依赖，模型阶段需要凭据并产生 API 费用；Tier 3 启动 Agent 与 Docker 等后端，CI 初始化可创建 PR/发布报告。官方列出 OpenCode、Codex、Claude Code，未确认 Pi；Windows 本地沙箱适配待核验。尚未固定 commit、未实机运行，不进入默认推荐 | [具体 Skill](https://github.com/NVIDIA/SkillEvaluator/blob/main/skills/skillevaluator/SKILL.md) · [安装边界](https://github.com/NVIDIA/SkillEvaluator/blob/main/docs/installation.mdx) |
| Superpowers v7.0.1 `brainstorming` 升级 | 2026-10-23 复核：先读项目上下文再提问，避免重复追问；明确区分用户主动要求讨论与自动触发，并强化方案选择和设计文档确认。明确小任务和用户退出提问仍有例外 | 此项跟踪新版升级，现有 Tools 条目仍固定于 v6.4.2。新版保留强触发描述，项目级流程涉及子 Agent、设计文档提交和经用户同意后启动的可视化服务；需复核 Pi/OpenCode 的工具映射及后台服务边界，尚未实机验证 | [固定 Skill 源码](https://github.com/obra/superpowers/blob/2ce8aa15d05bd57213e6f746f953aafb7ded7a8b/skills/brainstorming/SKILL.md) · [发布说明](https://github.com/obra/superpowers/releases/tag/v7.0.1) |
| Agent Harness Skills | OpenCode 原生，按评估、契约、验证、trace、交付拆分得很清楚 | 项目较新，真实案例仍少 | [GitHub](https://github.com/yfge/agent-harness-skills) |
| Better Harness | 自动审计仓库 Harness，社区关注增长较快 | 未明确支持 Pi/OpenCode，需要适配 | [GitHub](https://github.com/QoderAI/better-harness) |
| Data Analysis & ML Agent Skills | 强调证据、防泄漏、结论验证和失败诊断 | 社区采用度低，需要验证内容深度 | [GitHub](https://github.com/aiopshwang/data-analysis-ml-agent-skills) |
| Data Science Agent Skills | 覆盖数据科学生命周期和治理 | 社区项目，需逐项审查 | [GitHub](https://github.com/Emily2040/data-science-agent-skills) |
| Agent Skill Scanner | 尝试自动发现 Skill 中的恶意或危险行为 | 扫描无法替代人工审查 | [GitHub](https://github.com/syntax-syndicate/agent-skill-scanner) |
| Superagent Skills / `skill-security` | 把正则、AST、taint 和 YARA 用到 Skill 审查 | 社区实现，误报漏报需评估 | [GitHub](https://github.com/superagent-ai/skills) |
| khasky/awesome-agent-skills | 含评审、调试、安全和文本处理等便携 Skill | 逐项质量与维护状态不同 | [GitHub](https://github.com/khasky/awesome-agent-skills) |
| junminhong/awesome-agent-skills | 大型链接索引，适合发现新来源 | 收录不等于验证或推荐 | [GitHub](https://github.com/junminhong/awesome-agent-skills) |
| madebywild/agent-harness | 跨客户端同步 Harness 配置的思路 | Pi/OpenCode 支持不明确 | [GitHub](https://github.com/madebywild/agent-harness) |
| SUNRNEHUI/agent-harness | 运行时中立契约值得跟踪 | 新项目，当前适配器有限 | [GitHub](https://github.com/SUNRNEHUI/agent-harness) |
| pi-open-agents | 用同一套定义管理 Pi 主 Agent、子 Agent、模型、权限和 OpenCode 兼容配置 | MIT、新项目约 16 stars；涉及子进程与工具权限，需先做隔离实测 | [GitHub](https://github.com/andrea-tomassi/pi-open-agents) |
| agent-skill-eval | 通过真实 OpenCode、Codex 或 Claude Harness 做启用/禁用 Skill 的基线对比，记录 pass@k、状态差异、token、成本和耗时 | 新项目、采用度低；需要已认证的 Agent CLI 和裁判模型 API，执行时使用跳过权限参数且暂不支持 Pi | [GitHub](https://github.com/tardigrde/agent-skill-eval) |
| agent-skills-creator | 覆盖 Skill 创建、审计、路由评测和结构验证，适合学习完整生命周期 | 依赖 Bash、Ruby 和 Perl；尚无 Pi/OpenCode 实机证据，Windows 可移植性需验证 | [GitHub](https://github.com/mblode/agent-skills/blob/main/skills/agent-skills-creator/SKILL.md) |
| `eval-driven-dev` | 为 Python LLM 应用建立真实模型调用、数据注入和 evaluator 驱动的质量闭环 | 安装脚本会升级自身与依赖并启动后台 Web 服务，自动副作用较大；需在隔离项目审查后试用 | [固定源码](https://github.com/github/awesome-copilot/blob/4f4796f0bf30e105700f97ed8408c12b6aa95e06/skills/eval-driven-dev/SKILL.md) |
| Elastic `observability-llm-obs` | 从 Elastic 中已有的 APM/OTLP 遥测回答 LLM 延迟、错误率、token、成本字段、响应质量和 Agent 调用链问题 | Apache-2.0；需要 Elastic CLI ≥ 0.2 和已采集遥测的 Elasticsearch/Kibana 环境，尚无 Pi/OpenCode 实机证据 | [固定源码](https://github.com/elastic/agent-skills/blob/baa511126ba2dc37b52e273b52734f8e4e0d323c/plugins/observability/skills/llm-obs/SKILL.md) |
| AWS `skill-eval` | 从安全、功能质量、触发精度和成本效率四个维度评测 Agent Skill，适合安装前审计和版本对比 | MIT-0；项目较新、采用度仍低，完整评测需要额外运行环境，尚未验证 Pi/OpenCode | [固定源码](https://github.com/aws-samples/sample-agent-skill-eval/blob/13b2277b300d2beafa09bbbe425ca0cc41f34c8d/SKILL.md) |
| Datadog `agent-observability-trace-rca` | 沿生产 LLM trace 的 span 树从评测失败、运行错误或结构异常定位根因 | MIT；需要 Datadog LLM Observability MCP 或 Pup 后端及凭据，工具绑定较强，需隔离评估 | [固定源码](https://github.com/datadog-labs/agent-skills/blob/7f8b08f4fa57211ac1b2b42d9771c9e0c4d79124/agent-observability/agent-observability-trace-rca/SKILL.md) |
| Vercel `agent-browser` | skills.sh 约 100 万次总安装、近 24 小时约 1.1 万次，来源仓库 43,552 Star（2026-10-06）；提供浏览器、Electron、探索测试、HAR 与截图工作流 | Apache-2.0；安装会下载 Chrome，CLI 会启动浏览器守护进程，提供自动升级，并默认发现页面提供的 WebMCP 工具。页面工具元数据属于不可信输入；当前 `SKILL.md` 含 `hidden: true`，OpenCode 有未关闭的无法发现问题，先留在观察清单 | [Skill 源码](https://github.com/vercel-labs/agent-browser/blob/main/skills/agent-browser/SKILL.md) · [兼容性 Issue](https://github.com/vercel-labs/agent-browser/issues/1337) |
| Hugging Face `huggingface-best` | 从官方 benchmark leaderboard 找模型，补充参数量、许可证和设备适配，适合模型选型 | Apache-2.0；描述使用“Always use”强触发，执行时读取本机 HF token 并联网查询，且榜单缺失时会降级为热度搜索；先评估触发范围和凭据处理 | [固定源码](https://github.com/huggingface/skills/blob/cfcd0a8100524dd3b9680c3bd4418c6b2640853a/skills/huggingface-best/SKILL.md) |
| Hugging Face UPskill | 从任务、现有 Skill 或 Agent trace 生成 Skill，并执行有/无 Skill 的基线对照评测 | Apache-2.0、约 750 Star；可调用模型 API 或 Hugging Face Jobs，涉及凭据、远程算力与费用，尚无 Pi/OpenCode 实机证据 | [固定 README](https://github.com/huggingface/upskill/blob/5462a245bed95aab3a5d2264197e893d27318663/README.md) |
| Hugging Face SageMaker 部署 Skill 组 | 官方新增长链路：从 AWS 上下文、IAM、镜像选择到实时、缩零或异步 SageMaker Endpoint，并默认配置自动伸缩、CloudWatch 告警和资源标签 | Apache-2.0；会使用 AWS 身份与凭据、运行部署脚本并创建持续计费的云资源，属于高影响动作。尚无本仓库 Pi/OpenCode 实机证据，只适合在隔离账户和预算边界内评估 | [规划 Skill](https://github.com/huggingface/skills/blob/main/skills/hf-cloud-sagemaker-deployment-planner/SKILL.md) · [部署 Skill](https://github.com/huggingface/skills/blob/main/skills/hf-cloud-sagemaker-production-defaults/SKILL.md) |
| `principal-pi-skills` v4.6.0 | 面向 Pi 的 8 个高级工程 Skill，覆盖决策、架构、计划、实现、评审、调试、调查和 Git 操作；用文件交接计划与验证证据，减少主会话噪声 | MIT、项目几乎无社区采用；安装会加载启动扩展，选装步骤会写入 5 个子 Agent。仅正式支持 Pi，未声明 OpenCode 兼容；旧版 2.3.0 曾有可删除任意路径的破坏性缺陷，必须固定到已审查的新版本并隔离实测 | [仓库与安装说明](https://github.com/mojomanyana/principal-pi-skills) · [Pi 包页面](https://pi.dev/packages/principal-pi-skills) |

## 晋级条件

观察项目进入主清单前，至少满足：

- 有真实 `SKILL.md` 或明确可运行的 Harness，而非只有链接汇总；
- 许可证清楚，维护者和来源可追溯；
- 最近仍有维护，Issue 中没有未处理的重大安全问题；
- 能说明具体节省哪一步工作，而非只有泛化宣传；
- 在 Pi 或 OpenCode 上能直接运行，或适配成本清楚；
- 对脚本、依赖、网络和敏感信息行为完成审查。

## 2026-12-29 · Hugging Face 社区评测

[原仓库](https://github.com/huggingface/skills) 的主分支已无法访问原路径 `skills/huggingface-community-evals/SKILL.md`，当前技能表也未列出该名称。已撤出默认安装。重新收录前需确认替代入口，并复核模型下载、执行依赖和远程评测费用。

## 2026-12-31 · MLflow 远程评测与追踪

[评测](https://github.com/mlflow/skills/blob/5ca5553403df3a434fba01782b06d0cf1f42f469/mlflow-evaluation/SKILL.md) 和 [埋点](https://github.com/mlflow/skills/blob/5ca5553403df3a434fba01782b06d0cf1f42f469/mlflow-trace-instrumentation/SKILL.md) 仅供按需试用。两个目录只含文档和参考材料，执行示例仍会调用项目依赖。先用脱敏的已有输出和本地规则。启用远程裁判前确认供应商凭据、数据范围和费用，写入 trace 前核对 MLFLOW_TRACKING_URI 与实验权限。仓库另提供的 Hook 不在此次安装范围内。
