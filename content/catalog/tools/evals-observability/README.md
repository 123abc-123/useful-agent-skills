# 评测与可观测性

Agent/LLM 评测、Tracing、训练监控和测试缺口审计。 机器可读数据见 [`content/data/tools/evals-observability.json`](../../../data/tools/evals-observability.json)，网页入口见 [Evals & Observability](https://123abc-123.github.io/useful-agent-skills/tools/evals-observability/)。

> 最近核验：2026-09-19。`passed` 才表示有实机证据；当前运行状态请查看 JSON 或网页卡片。

## 先选你要解决的问题

| 我的需求 | 推荐路径 |
|---|---|
| RAG 回答不好，建立评测 | [按需求查看首选与备选](https://123abc-123.github.io/useful-agent-skills/tools/evals-observability/?task=rag#results) |
| 比较 Agent 两个版本 | [按需求查看首选与备选](https://123abc-123.github.io/useful-agent-skills/tools/evals-observability/?task=compare#results) |
| 定位调用慢、失败与成本问题 | [按需求查看首选与备选](https://123abc-123.github.io/useful-agent-skills/tools/evals-observability/?task=trace#results) |

网页默认筛选编辑评分 ≥85、来源仓库 ≥1,000 Star、来源已核验且未归档的推荐项；不足门槛的候选可手动展开。评分是编辑选型分，Star 是仓库热度，两者都不是实机效果证明。

## 精选条目

| Skill | 作用 | 兼容性 | 建议 | 评分 | 风险 | 来源 |
|---|---|---|---|---:|---|---|
| `phoenix-evals` | 为 LLM 与 RAG 应用设计 evaluator、数据集和回归评测。 | 标准 Skill；需要 Python 与 Phoenix 依赖。 | recommended | 92 | medium | [固定源码](https://github.com/github/awesome-copilot/blob/4f4796f0bf30e105700f97ed8408c12b6aa95e06/skills/phoenix-evals/SKILL.md) |
| `phoenix-tracing` | 为 LLM、RAG 与 Agent 调用链添加 tracing 并分析延迟、错误和上下文。 | 标准 Skill；需要 Phoenix/OpenTelemetry 相关依赖。 | recommended | 91 | medium | [固定源码](https://github.com/github/awesome-copilot/blob/4f4796f0bf30e105700f97ed8408c12b6aa95e06/skills/phoenix-tracing/SKILL.md) |
| `google-agents-cli-eval` | 使用数据集、scorer 与实验对 Agent 行为做可重复评测和失败分析。 | 依赖 Google Agents CLI；Pi/OpenCode 可调用 CLI，但尚未实测。 | recommended | 90 | medium | [固定源码](https://github.com/google/agents-cli/blob/5597738f14b5d4a490dfdefa282bc229003b7bbe/skills/google-agents-cli-eval/SKILL.md) |
| `mlflow-evaluation` | 使用 MLflow 数据集、scorer、trace 和结果分析比较 Agent 版本。 | 需 MLflow 3.8+。先用脱敏输出与本地规则，远程裁判可能计费。Pi 和 OpenCode 均未实测。 | trial | 89 | high | [固定源码](https://github.com/mlflow/skills/blob/5ca5553403df3a434fba01782b06d0cf1f42f469/mlflow-evaluation/SKILL.md) |
| `mlflow-trace-instrumentation` | 为 Python 或 TypeScript LLM 应用接入 MLflow tracing 并验证链路。 | 需 Python 或 TypeScript 埋点依赖。核对追踪后端与敏感字段后再写入。Pi 和 OpenCode 均未实测。 | trial | 88 | high | [固定源码](https://github.com/mlflow/skills/blob/5ca5553403df3a434fba01782b06d0cf1f42f469/mlflow-trace-instrumentation/SKILL.md) |
| `huggingface-trackio` | 记录训练指标、配置异常告警并查询实验结果。 | 可同步 Hugging Face Space；远端 Space 默认公开，需要显式检查隐私设置。 | recommended | 89 | medium | [固定源码](https://github.com/huggingface/skills/blob/abc20ae526d8b4c0e4dff89f904adce28a4a0eb6/skills/huggingface-trackio/SKILL.md) |
| `test-gap-audit` | 只读审计缺失、薄弱或过时的测试，并给出按风险排序的测试建议。 | 纯指令型、默认只读，适合 Pi/OpenCode。 | recommended | 89 | low | [固定源码](https://github.com/github/awesome-copilot/blob/4f4796f0bf30e105700f97ed8408c12b6aa95e06/skills/test-gap-audit/SKILL.md) |

## 安装命令

```bash
# phoenix-evals
npx skills add github/awesome-copilot --skill phoenix-evals -a pi -a opencode --copy

# phoenix-tracing
npx skills add github/awesome-copilot --skill phoenix-tracing -a pi -a opencode --copy

# google-agents-cli-eval
npx skills add google/agents-cli --skill google-agents-cli-eval -a pi -a opencode --copy

# mlflow-evaluation
npx skills add mlflow/skills --skill mlflow-evaluation -a pi -a opencode --copy

# mlflow-trace-instrumentation
npx skills add mlflow/skills --skill mlflow-trace-instrumentation -a pi -a opencode --copy

# huggingface-trackio
npx skills add huggingface/skills --skill huggingface-trackio -a pi -a opencode --copy

# test-gap-audit
npx skills add github/awesome-copilot --skill test-gap-audit -a pi -a opencode --copy

```

## 采用建议

先确定评测目标和数据集，再选择 Phoenix、MLflow 或 Google Agents CLI。训练指标同步到远端前检查项目是否公开。

分数用于比较工作价值、兼容性、维护、来源和风险，不代表安全认证。安装前仍需审查 `SKILL.md`、脚本、依赖、网络行为与固定 commit。
