<div align="right">

**English** | [中文](README.zh-CN.md)

</div>

<div align="center">

<img src="assets/icon.png" width="128" alt="data-synth icon">
<br/>

<h1>DataSynth</h1>

<h3>LLM-Powered Synthetic Dataset Generation with Quality-Diversity Optimization</h3>

<p><em>Seed-to-scale synthetic data engine with auto-detected templates, concurrent generation, schema validation, and cost estimation.</em></p>

[![CI](https://github.com/knowlyr/data-synth/actions/workflows/ci.yml/badge.svg)](https://github.com/knowlyr/data-synth/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/knowlyr-datasynth?color=blue)](https://pypi.org/project/knowlyr-datasynth/)
[![Downloads](https://img.shields.io/pypi/dm/knowlyr-datasynth?color=green)](https://pypi.org/project/knowlyr-datasynth/)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
<br/>
[![MCP Tools](https://img.shields.io/badge/MCP_Tools-9-purple.svg)](#mcp-server)
[![Data Types](https://img.shields.io/badge/Data_Types-3_auto--detected-orange.svg)](#key-innovations)
[![Providers](https://img.shields.io/badge/Providers-Anthropic%20·%20OpenAI-red.svg)](#key-innovations)

[Project Page](https://knowlyr.com/en/opensource/data-synth.html) · [Installation](#installation) · [Quick Start](#quick-start) · [Key Innovations](#key-innovations) · [MCP Server](#mcp-server) · [Architecture](#architecture) · [Formal Framework](#formal-framework) · [Ecosystem](#ecosystem) · [References](#references)

</div>

---

**DataSynth** (`knowlyr-datasynth`) generates synthetic LLM training datasets from small seed sets (~50 samples). It auto-detects data types (instruction-response, preference pairs, multi-turn dialogue), runs concurrent batched LLM generation with schema validation and cross-batch deduplication, supports incremental `--resume`, and estimates exact per-model token cost before running.

## Installation

```bash
pip install knowlyr-datasynth
```

<details>
<summary>Optional dependencies</summary>

```bash
pip install knowlyr-datasynth[anthropic]  # Anthropic Claude
pip install knowlyr-datasynth[openai]     # OpenAI GPT
pip install knowlyr-datasynth[llm]        # Both Anthropic and OpenAI
pip install knowlyr-datasynth[mcp]        # MCP server
pip install knowlyr-datasynth[all]        # All extras
```

</details>

## Quick Start

### API Mode

```bash
export ANTHROPIC_API_KEY=your_key

# Generate from a DataRecipe analysis directory
knowlyr-datasynth generate ./analysis_output/my_dataset/ -n 100

# Concurrent generation with JSONL output
knowlyr-datasynth generate ./analysis_output/my_dataset/ -n 1000 --concurrency 3 --format jsonl

# Estimate token cost without making API calls
knowlyr-datasynth generate ./analysis_output/my_dataset/ -n 1000 --dry-run
```

### Interactive Mode (No API Key Required)

```bash
# Prepare prompts to run manually inside Claude Code or any AI IDE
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
<summary>Configuration File</summary>

```bash
knowlyr-datasynth init    # Generate a template config file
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

## Key Innovations

### 1. Auto-Detected Data Type Templates

Inspects schema field names to select a dedicated generation prompt template:

| Field Signature | Detected Type | Prompt Template |
|:---|:---|:---|
| `instruction` + `response` | `instruction_response` | Instruction-response generation |
| `prompt` + `chosen` + `rejected` | `preference` | Preference pairs (DPO / RLHF) |
| `conversation` | `multi_turn` | Multi-turn dialogue generation |

Override manually with `--data-type preference`.

### 2. Concurrent Generation with Incremental Resume

Runs multiple LLM batches in parallel with thread-safe deduplication, and resumes cleanly after interruption:

```bash
# Run 3 batches concurrently
knowlyr-datasynth generate ./output/ -n 1000 --concurrency 3

# Resume an interrupted run (skips existing samples)
knowlyr-datasynth generate ./output/ -n 1000 --resume

# Retries with automatic temperature escalation
knowlyr-datasynth generate ./output/ -n 1000 --max-retries 5 --retry-delay 3 --temperature 0.4
```

### 3. Schema Validation and Deduplication

Every generated record is checked before writing:
- **Type checks**: `text` / `int` / `float` / `bool` / `list`
- **Constraint checks**: `range`, `enum`, `min_length` / `max_length`
- **Exact deduplication**: Against both seed records and previously generated batches

### 4. Precise Cost Estimation

Estimates cost from per-model input/output pricing via `--dry-run`:

```bash
knowlyr-datasynth generate ./output/ -n 1000 --dry-run
```

<details>
<summary>Built-in model pricing table</summary>

| Model | Input ($/1K tokens) | Output ($/1K tokens) |
|:---|:---|:---|
| Claude Opus | $0.015 | $0.075 |
| Claude Sonnet | $0.003 | $0.015 |
| Claude Haiku | $0.00025 | $0.00125 |
| GPT-4o | $0.0025 | $0.01 |
| GPT-4o Mini | $0.00015 | $0.0006 |

</details>

### 5. Post-Generation Hooks &amp; Distribution Statistics

Trigger downstream tools automatically after generation (supports `{analysis_dir}`, `{output_path}`, `{count}`):

```bash
knowlyr-datasynth generate ./output/ -n 1000 \
  --post-hook "knowlyr-datacheck validate {analysis_dir}" \
  --stats
```

`--stats` writes a field distribution report to `synthetic.stats.json`.

---

## MCP Server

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

Exposes 9 MCP tools covering prompt preparation, synthesis, cost estimation, and validation.

---

## CLI Reference

<details>
<summary>Full CLI command list</summary>

| Command | Description |
|:---|:---|
| `knowlyr-datasynth generate <dir> -n <count>` | Generate synthetic data |
| `knowlyr-datasynth generate ... --concurrency 3` | Concurrent batches |
| `knowlyr-datasynth generate ... --resume` | Incremental resume |
| `knowlyr-datasynth generate ... --dry-run` | Cost estimation only |
| `knowlyr-datasynth generate ... --stats` | Export distribution statistics |
| `knowlyr-datasynth generate ... --data-type preference` | Override data type |
| `knowlyr-datasynth generate ... --post-hook "cmd"` | Post-generation shell hook |
| `knowlyr-datasynth generate ... --config config.json` | Load JSON config |
| `knowlyr-datasynth prepare <dir> -n <count>` | Generate prompts for interactive mode |
| `knowlyr-datasynth validate <data> <schema>` | Validate dataset against schema |
| `knowlyr-datasynth init` | Create template config file |

</details>

---

## Architecture

```mermaid
graph LR
    Seed["Seed Data<br/>(~50 samples)"] --> Detect["Type Detector<br/>Auto-detect"]
    Detect --> Template["Template<br/>Specialized Prompt"]
    Template --> Gen["Generator<br/>Concurrent Batches"]
    Gen --> Val["Validator<br/>Schema Constraints"]
    Val --> Dedup["Deduplicator<br/>Seed + Cross-batch"]
    Dedup --> Stats["Statistics<br/>Distribution Report"]
    Stats --> Hook["Post Hook<br/>(Optional)"]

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

## Problem Statement

Synthetic training data production runs into three recurring bottlenecks:

| Core Problem | Formalization | Limitation of Ad-Hoc Scripts | DataSynth Approach |
|:---|:---|:---|:---|
| **Cost-Scale Dilemma** | Human labeling cost $c_h \gg c_{llm}$, while naive LLM loops lack quality controls | Bulk prompting without validation produces duplicates and invalid records | Schema validation + deduplication + retry temperature escalation at $0.001–$0.01/sample |
| **Template Blindness** | Instruction-response, preference pairs, and multi-turn dialogues need different prompts | One generic prompt performs poorly across distinct schemas | Automatic data-type detection with specialized templates |
| **Generation Fragmentation** | Interrupted long runs discard progress and waste API spend | No checkpointing or resume support | Incremental `--resume` + concurrent batches + post-generation validation hooks |

> DataSynth is a production pipeline for LLM training data — from seed samples to validated synthetic datasets with predictable cost and resumable execution.

---

## Formal Framework

### Generation Model

Synthetic data generation is modeled as:

$$G: (\mathcal{S}, \mathcal{T}, \theta) \to D'$$

where $\mathcal{S} = \{s_1, \ldots, s_k\}$ is the seed dataset ($k \approx 50$), $\mathcal{T}$ is the template function selected by data type, $\theta = (\text{model}, \text{temperature}, \text{max\_tokens})$ are generation parameters, and $D'$ is the synthesized dataset.

### Quality-Diversity Trade-off

$$\max_\theta \;\mathbb{E}_{d \sim D'}[Q(d)] \quad \text{s.t.} \quad H(D') \geq H_{\min}$$

where $Q(d)$ measures schema compliance and $H(D')$ measures dataset diversity. Schema validation filters non-compliant outputs, while retries escalate temperature ($\theta_{\text{temp}} \leftarrow \theta_{\text{temp}} + 0.05$) to widen output diversity.

### Deduplication

Exact-match filtering against both seed examples and previous batches:

$$D'_{\text{final}} = \{d \in D' : d \notin \mathcal{S} \;\land\; \forall d' \in D'_{\text{prev}}, d \neq d'\}$$

### Cost Model

$$\text{Cost}(D') = \sum_{d \in D'} (t_{\text{in}}(d) \cdot p_{\text{in}} + t_{\text{out}}(d) \cdot p_{\text{out}})$$

where $t_{\text{in}}, t_{\text{out}}$ are input/output token counts and $p_{\text{in}}, p_{\text{out}}$ are per-token model prices.

---

## Ecosystem

<details>
<summary>Architecture Diagram</summary>

```mermaid
graph LR
    Radar["Radar<br/>Discovery"] --> Recipe["Recipe<br/>Analysis"]
    Recipe --> Synth["Synth<br/>Generation"]
    Recipe --> Label["Label<br/>Annotation"]
    Synth --> Check["Check<br/>Quality"]
    Label --> Check
    Check --> Audit["Audit<br/>Model Audit"]
    Crew["Crew<br/>Deliberation Engine"]
    Agent["Agent<br/>RL Framework"]
    ID["ID<br/>Identity Runtime"]
    Crew -.->|Capability definition| ID
    ID -.->|Identity + memory| Crew
    Crew -.->|Trajectories + rewards| Agent
    Agent -.->|Optimized policies| Crew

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

| Layer | Project | Description | Repo |
|:---|:---|:---|:---|
| Discovery | **AI Dataset Radar** | Dataset competitive intelligence and trend tracking | [GitHub](https://github.com/liuxiaotong/ai-dataset-radar) |
| Analysis | **DataRecipe** | Reverse analysis, schema extraction, cost estimation | [GitHub](https://github.com/knowlyr/data-recipe) |
| Production | **DataSynth** | LLM synthesis, auto-detected templates, schema validation, cost estimation | You are here |
| Production | **DataLabel** | Serverless annotation, LLM pre-labeling, IAA analysis | [GitHub](https://github.com/knowlyr/data-label) |
| Quality | **DataCheck** | Rule validation, duplicate detection, distribution analysis | [GitHub](https://github.com/knowlyr/data-check) |
| Audit | **ModelAudit** | Distillation detection, model fingerprinting | [GitHub](https://github.com/knowlyr/model-audit) |
| Identity | **knowlyr-id** | Identity system + AI employee runtime | — |
| Deliberation | **ensoul** | Structured dialectical deliberation, persistent memory, MCP-native | [GitHub](https://github.com/knowlyr/ensoul) |
| Agent Training | **knowlyr-gym** | Gymnasium-style RL framework, process reward models, SFT/DPO/GRPO | [GitHub](https://github.com/knowlyr/knowlyr-gym) |

---

## Development

```bash
git clone https://github.com/knowlyr/data-synth.git
cd data-synth
pip install -e ".[dev,mcp]" "mcp>=1.0,<2.0"
pytest
```

CI runs on GitHub Actions across Python 3.10–3.13. Tag pushes publish to PyPI and GitHub Releases automatically.

---

## References

- **Self-Instruct** — Wang, Y. et al., 2023. *Self-Instruct: Aligning LM with Self-Generated Instructions.* [arXiv:2212.10560](https://arxiv.org/abs/2212.10560)
- **Alpaca** — Taori, R. et al., 2023. *Stanford Alpaca: An Instruction-following LLaMA Model.*
- **WizardLM** — Xu, C. et al., 2023. *WizardLM: Empowering Large Language Models to Follow Complex Instructions.* [arXiv:2304.12244](https://arxiv.org/abs/2304.12244)
- **UltraFeedback** — Cui, G. et al., 2023. *UltraFeedback: Boosting LMs with High-quality Feedback.*
- **Constitutional AI** — Bai, Y. et al., 2022. *Constitutional AI: Harmlessness from AI Feedback.* [arXiv:2212.08073](https://arxiv.org/abs/2212.08073)

---

## License

[MIT](LICENSE)

---

<div align="center">
<sub><a href="https://knowlyr.com/en/opensource/data-synth.html">DataSynth</a> — LLM-powered synthetic dataset generation with quality-diversity optimization</sub><br/>
<sub>Built by <a href="https://github.com/knowlyr">Knowlyr（集识光年）</a> · <a href="https://knowlyr.com">knowlyr.com</a> · <a href="https://knowlyrlab.com">Seven Eighths Lab</a></sub>
</div>
