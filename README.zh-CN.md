<div align="right">

[English](README.md) | **中文**

</div>

<div align="center">

<img src="assets/icon.png" width="128" alt="data-synth icon">
<br/>

<h1>DataSynth</h1>

<h3>LLM 驱动的合成数据生成引擎</h3>

<p><strong>智能模板 · 并发生成 · Schema 验证 · 成本精算</strong><br/>
<em>从少量种子数据出发，自动识别模板、并发批量生成、校验 Schema 并估算成本</em></p>

[![CI](https://github.com/knowlyr/data-synth/actions/workflows/ci.yml/badge.svg)](https://github.com/knowlyr/data-synth/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/knowlyr-datasynth?color=blue)](https://pypi.org/project/knowlyr-datasynth/)
[![Downloads](https://img.shields.io/pypi/dm/knowlyr-datasynth?color=green)](https://pypi.org/project/knowlyr-datasynth/)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
<br/>
[![MCP Tools](https://img.shields.io/badge/MCP_Tools-9-purple.svg)](#mcp-服务器)
[![Data Types](https://img.shields.io/badge/Data_Types-3_auto--detected-orange.svg)](#核心创新)
[![Providers](https://img.shields.io/badge/Providers-Anthropic%20·%20OpenAI-red.svg)](#核心创新)

[官网介绍](https://knowlyr.com/opensource/data-synth.html) · [安装](#安装) · [快速开始](#快速开始) · [核心创新](#核心创新) · [MCP 服务器](#mcp-服务器) · [架构](#架构) · [形式化框架](#形式化框架) · [生态系统](#生态系统) · [参考文献](#参考文献)

</div>

---

**DataSynth**（`knowlyr-datasynth`）是种子驱动的合成数据生成工具，从少量种子样本（约 50 条）出发，自动识别数据类型（指令-回复、偏好对、多轮对话），通过并发批量调用 LLM、Schema 约束校验与跨批次去重生产训练数据，支持断点续跑（`--resume`）与运行前成本估算（`--dry-run`）。

## 安装

```bash
pip install knowlyr-datasynth
```

<details>
<summary>可选依赖</summary>

```bash
pip install knowlyr-datasynth[anthropic]  # Anthropic Claude
pip install knowlyr-datasynth[openai]     # OpenAI GPT
pip install knowlyr-datasynth[llm]        # 两者都装
pip install knowlyr-datasynth[mcp]        # MCP 服务器
pip install knowlyr-datasynth[all]        # 全部功能
```

</details>

## 快速开始

### API 模式

```bash
export ANTHROPIC_API_KEY=your_key

# 从 DataRecipe 分析结果生成
knowlyr-datasynth generate ./analysis_output/my_dataset/ -n 100

# 并发 + JSONL 输出
knowlyr-datasynth generate ./analysis_output/my_dataset/ -n 1000 --concurrency 3 --format jsonl

# 估算成本（不发起 API 调用）
knowlyr-datasynth generate ./analysis_output/my_dataset/ -n 1000 --dry-run
```

### 交互模式（无需 API Key）

```bash
# 生成 Prompt，在 Claude Code 等工具中手动调用
knowlyr-datasynth prepare ./analysis_output/my_dataset/ -n 10
```

<details>
<summary>Python SDK</summary>

```python
from datasynth import SynthEngine

engine = SynthEngine(model="claude-sonnet-4-20250514")
result = engine.generate(
    analysis_dir="./analysis_output/my_dataset/",
    target_count=100,
    concurrency=3,
)
print(f"Generated: {result.generated_count}")
print(f"Deduped: {result.dedup_count}")
print(f"Cost: ${result.cost_usd:.4f}")
```

</details>

<details>
<summary>配置文件</summary>

```bash
knowlyr-datasynth init    # 生成配置模板
knowlyr-datasynth generate ./output/ --config datasynth.config.json
```

```json
{
  "target_count": 1000,
  "model": "claude-sonnet-4-20250514",
  "temperature": 0.8,
  "batch_size": 5,
  "concurrency": 3,
  "data_type": "auto"
}
```

</details>

---

## 核心创新

### 1. 自动数据类型模板

根据 Schema 字段名自动检测数据类型，选用专用 Prompt 模板：

| 字段特征 | 检测为 | 专用模板 |
|:---|:---|:---|
| `instruction` + `response` | `instruction_response` | 指令-回复生成 |
| `prompt` + `chosen` + `rejected` | `preference` | 偏好对比数据（DPO/RLHF） |
| `conversation` | `multi_turn` | 多轮对话生成 |

也可手动指定：`--data-type preference`。

### 2. 并发生成与增量续跑

多批次并行调用 LLM（线程安全去重），中断后从已有输出继续：

```bash
# 并发 3 批次
knowlyr-datasynth generate ./output/ -n 1000 --concurrency 3

# 中断后续跑（自动跳过已有数据）
knowlyr-datasynth generate ./output/ -n 1000 --resume

# 自动重试 + 温度递增，兼顾容错和多样性
knowlyr-datasynth generate ./output/ -n 1000 --max-retries 5 --retry-delay 3 --temperature 0.4
```

### 3. Schema 验证与去重

生成的数据自动校验，不合规样本被过滤：
- **类型检查**：`text` / `int` / `float` / `bool` / `list`
- **约束检查**：`range`（数值范围）、`enum`（枚举值）、`min_length` / `max_length`
- **精确去重**：种子集 + 跨批次，避免重复数据

### 4. 精确成本估算

按模型实际定价计算成本，`--dry-run` 先估再生：

```bash
knowlyr-datasynth generate ./output/ -n 1000 --dry-run
```

<details>
<summary>模型定价表</summary>

| 模型 | 输入 ($/1K tokens) | 输出 ($/1K tokens) |
|:---|:---|:---|
| Claude Opus | $0.015 | $0.075 |
| Claude Sonnet | $0.003 | $0.015 |
| Claude Haiku | $0.00025 | $0.00125 |
| GPT-4o | $0.0025 | $0.01 |
| GPT-4o Mini | $0.00015 | $0.0006 |

</details>

### 5. 后置钩子与分布统计

生成完成后自动触发下游命令（支持 `{analysis_dir}` `{output_path}` `{count}` 变量），并可通过 `--stats` 输出字段分布报告（`synthetic.stats.json`）：

```bash
knowlyr-datasynth generate ./output/ -n 1000 \
  --post-hook "knowlyr-datacheck validate {analysis_dir}" \
  --stats
```

---

## MCP 服务器

```json
{
  "mcpServers": {
    "knowlyr-datasynth": {
      "command": "uv",
      "args": ["--directory", "/path/to/data-synth", "run", "python", "-m", "datasynth.mcp_server"]
    }
  }
}
```

提供 9 个 MCP 工具，覆盖 Prompt 准备、批量合成、成本估算与数据验证工作流。

---

## CLI 参考

<details>
<summary>完整命令列表</summary>

| 命令 | 功能 |
|:---|:---|
| `knowlyr-datasynth generate <dir> -n <count>` | 生成合成数据 |
| `knowlyr-datasynth generate ... --concurrency 3` | 并发批次 |
| `knowlyr-datasynth generate ... --resume` | 增量续跑 |
| `knowlyr-datasynth generate ... --dry-run` | 成本估算 |
| `knowlyr-datasynth generate ... --stats` | 分布统计 |
| `knowlyr-datasynth generate ... --data-type preference` | 手动指定数据类型 |
| `knowlyr-datasynth generate ... --post-hook "cmd"` | 后置钩子 |
| `knowlyr-datasynth generate ... --config config.json` | 配置文件 |
| `knowlyr-datasynth prepare <dir> -n <count>` | 交互模式 Prompt 生成 |
| `knowlyr-datasynth validate <data> <schema>` | 数据验证 |
| `knowlyr-datasynth init` | 生成配置模板 |

</details>

---

## 架构

```mermaid
graph LR
    Seed["种子数据<br/>(~50 条样本)"] --> Detect["类型检测器<br/>自动检测"]
    Detect --> Template["模板<br/>专用 Prompt"]
    Template --> Gen["生成器<br/>并发批量"]
    Gen --> Val["验证器<br/>Schema 约束"]
    Val --> Dedup["去重器<br/>种子集 + 跨批次"]
    Dedup --> Stats["统计<br/>分布报告"]
    Stats --> Hook["后置钩子<br/>（可选）"]

    style Gen fill:#0969da,color:#fff,stroke:#0969da
    style Val fill:#8b5cf6,color:#fff,stroke:#8b5cf6
    style Dedup fill:#2da44e,color:#fff,stroke:#2da44e
    style Seed fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Detect fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Template fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Stats fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Hook fill:#1a1a2e,color:#e0e0e0,stroke:#444
```

---

## 问题陈述

合成数据生产面临三个常见瓶颈：

| 根本性问题 | 形式化定义 | 现有方案局限 | DataSynth 的方法 |
|:---|:---|:---|:---|
| **成本-规模矛盾** | 人工标注成本 $c_h \gg c_{llm}$，但 LLM 生成缺少质量保证 | 简单批量调用无验证，容易量大质低 | Schema 验证 + 去重 + 重试温度递增，成本降至 $0.001–$0.01/条 |
| **模板盲选** | 指令-回复、偏好对、多轮对话需要不同的生成策略 | 通用 Prompt 生成所有类型，质量受限 | 自动检测数据类型，选用专用 Prompt 模板 |
| **生成断裂** | 大批量生成中断后需从头重来，已有结果浪费 | 无增量续跑，重复消耗 API 和成本 | 增量续跑 (`--resume`) + 并发批量 + 后置钩子自动质检 |

> DataSynth 不是通用 LLM 调用工具，而是 **LLM 训练数据的生产线**——从种子数据到合成数据的端到端管线，质量可验证、成本可预估、流程可恢复。

---

## 形式化框架

### 生成模型

合成数据生成形式化为映射函数：

$$G: (\mathcal{S}, \mathcal{T}, \theta) \to D'$$

其中 $\mathcal{S} = \{s_1, \ldots, s_k\}$ 为种子数据集（$k \approx 50$），$\mathcal{T}$ 为模板函数（由数据类型自动选择），$\theta = (\text{model}, \text{temperature}, \text{max\_tokens})$ 为生成参数，$D'$ 为合成数据集。

### 质量-多样性权衡

$$\max_\theta \;\mathbb{E}_{d \sim D'}[Q(d)] \quad \text{s.t.} \quad H(D') \geq H_{\min}$$

其中 $Q(d)$ 为样本质量（Schema 合规性），$H(D')$ 为数据集熵（多样性度量）。Schema 验证过滤不合规样本，重试时 $\theta_{\text{temp}} \leftarrow \theta_{\text{temp}} + 0.05$ 逐步提升生成多样性。

### 去重

精确匹配去重（种子集 + 跨批次）：

$$D'_{\text{final}} = \{d \in D' : d \notin \mathcal{S} \;\land\; \forall d' \in D'_{\text{prev}}, d \neq d'\}$$

### 成本模型

$$\text{Cost}(D') = \sum_{d \in D'} (t_{\text{in}}(d) \cdot p_{\text{in}} + t_{\text{out}}(d) \cdot p_{\text{out}})$$

其中 $t_{\text{in}}, t_{\text{out}}$ 为输入/输出 token 数，$p_{\text{in}}, p_{\text{out}}$ 为对应模型的每 token 单价。

---

## 生态系统

<details>
<summary>架构图</summary>

```mermaid
graph LR
    Radar["Radar<br/>数据发现"] --> Recipe["Recipe<br/>逆向分析"]
    Recipe --> Synth["Synth<br/>数据合成"]
    Recipe --> Label["Label<br/>数据标注"]
    Synth --> Check["Check<br/>质量验证"]
    Label --> Check
    Check --> Audit["Audit<br/>模型审计"]
    Crew["Crew<br/>协商引擎"]
    Agent["Agent<br/>RL 框架"]
    ID["ID<br/>身份运行时"]
    Crew -.->|能力定义| ID
    ID -.->|身份 + 记忆| Crew
    Crew -.->|轨迹 + 奖励| Agent
    Agent -.->|优化策略| Crew

    style Synth fill:#0969da,color:#fff,stroke:#0969da
    style Crew fill:#2da44e,color:#fff,stroke:#2da44e
    style Agent fill:#8b5cf6,color:#fff,stroke:#8b5cf6
    style ID fill:#e5534b,color:#fff,stroke:#e5534b
    style Radar fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Recipe fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Label fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Check fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Audit fill:#1a1a2e,color:#e0e0e0,stroke:#444
```

</details>

| 层 | 项目 | 说明 | 仓库 |
|:---|:---|:---|:---|
| 发现 | **AI Dataset Radar** | 数据集竞争情报、趋势分析 | [GitHub](https://github.com/liuxiaotong/ai-dataset-radar) |
| 分析 | **DataRecipe** | 逆向分析、Schema 提取、成本估算 | [GitHub](https://github.com/knowlyr/data-recipe) |
| 生产 | **DataSynth** | LLM 合成 · 智能模板 · Schema 验证 · 成本精算 | 当前项目 |
| 生产 | **DataLabel** | 零服务器标注 · LLM 预标注 · IAA 分析 | [GitHub](https://github.com/knowlyr/data-label) |
| 质量 | **DataCheck** | 规则验证、重复检测、分布分析 | [GitHub](https://github.com/knowlyr/data-check) |
| 审计 | **ModelAudit** | 蒸馏检测、模型指纹 | [GitHub](https://github.com/knowlyr/model-audit) |
| 身份 | **knowlyr-id** | 身份系统 + AI 员工运行时 | — |
| 协商 | **ensoul** | 对抗式多智能体协商 · 持久记忆进化 · MCP 原生 | [GitHub](https://github.com/knowlyr/ensoul) |
| 训练 | **knowlyr-gym** | Gymnasium 风格 RL 框架 · 过程奖励模型 · SFT/DPO/GRPO | [GitHub](https://github.com/knowlyr/knowlyr-gym) |

---

## 开发

```bash
git clone https://github.com/knowlyr/data-synth.git
cd data-synth
pip install -e ".[dev,mcp]" "mcp>=1.0,<2.0"
pytest
```

CI 通过 GitHub Actions 在 Python 3.10–3.13 上自动运行测试；Tag 推送后自动发布 PyPI 与 GitHub Release。

---

## 参考文献

- **Self-Instruct** — Wang, Y. et al., 2023. *Self-Instruct: Aligning LM with Self-Generated Instructions.* [arXiv:2212.10560](https://arxiv.org/abs/2212.10560) — 自指令生成方法
- **Alpaca** — Taori, R. et al., 2023. *Stanford Alpaca: An Instruction-following LLaMA Model.* — 种子数据驱动的合成指令生成
- **WizardLM** — Xu, C. et al., 2023. *WizardLM: Empowering Large Language Models to Follow Complex Instructions.* [arXiv:2304.12244](https://arxiv.org/abs/2304.12244) — 指令进化方法
- **UltraFeedback** — Cui, G. et al., 2023. *UltraFeedback: Boosting LMs with High-quality Feedback.* — 偏好数据合成
- **Constitutional AI** — Bai, Y. et al., 2022. *Constitutional AI: Harmlessness from AI Feedback.* [arXiv:2212.08073](https://arxiv.org/abs/2212.08073) — AI 反馈驱动的数据质量

---

## 许可证

[MIT](LICENSE)

---

<div align="center">
<sub><a href="https://knowlyr.com/opensource/data-synth.html">DataSynth</a> — LLM 驱动的合成数据生成引擎，质量-多样性优化</sub><br/>
<sub>Built by <a href="https://github.com/knowlyr">Knowlyr（集识光年）</a> · <a href="https://knowlyr.com">knowlyr.com</a> · <a href="https://knowlyrlab.com">Seven Eighths Lab</a></sub>
</div>
