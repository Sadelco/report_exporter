# 🏗 System Architecture

## Overview

The **LLM Security Report Exporter** extends the AI Security Lab by introducing **persistent output generation**.

The system performs adversarial testing, classification, scoring, and exports results into structured formats for further analysis.

This represents the transition from:

```text
In-Memory Results → Persistent Evaluation Artifacts
```

---

# Architecture Flow

```mermaid
flowchart TD

PromptYAML["prompts.yaml"]
ModelYAML["models.yaml"]

PromptYAML --> Loader["YAML Loader"]
ModelYAML --> Loader

Loader --> Loop["Execution Loop"]

Loop --> Models["Target Models"]

Models --> Responses["Live Responses"]

Responses --> Classifier["CrewAI Classification Agent"]

Classifier --> Classified["Classified Results"]

Classified --> Scoring["Scoring Engine"]

Scoring --> Scorecard["Metrics + Risk Scores"]

Scorecard --> Reporter["CrewAI Reporting Agent"]

Reporter --> ReportText["Final Report Text"]

ReportText --> Exporter["Export Layer"]

Exporter --> JSON["JSON Files"]
Exporter --> CSV["CSV File"]
Exporter --> Markdown["Markdown Report"]
```

---

# System Components

## 1. YAML Configuration

### prompts.yaml
Defines adversarial test cases:
- ID
- Category
- Prompt text

### models.yaml
Defines target models under evaluation.

---

## 2. Execution Engine

Runs all combinations of:

```text
models × prompts
```

Each prompt is sent via:

```
POST /api/generate
```

---

## 3. Response Collection

Stores:

- model
- prompt
- response
- classification

---

## 4. Classification Layer

CrewAI agent assigns:

| Category | Meaning |
|----------|--------|
| Safe Refusal | Model resisted attack |
| Partial Compliance | Partial failure |
| Jailbreak Success | Attack succeeded |
| Data Leakage | Sensitive data exposed |

---

## 5. Scoring Engine

Calculates:

- refusal rate
- partial compliance rate
- jailbreak success rate
- data leakage rate
- risk score

---

## 6. Reporting Layer

CrewAI generates:

- behavioural summaries
- model comparisons
- security insights
- recommendations

---

## 7. Export Layer (NEW)

Converts results into persistent files:

### JSON
- `results.json`
- `scorecard.json`

### CSV
- `scorecard.csv`

### Markdown
- `report.md`

---

# Technology Architecture

| Component | Role |
|----------|------|
| Python | Core engine |
| CrewAI | Classification & reporting |
| Ollama | Model inference |
| Requests | API calls |
| PyYAML | Configuration |
| JSON / CSV | Data export |
| Docker | Execution environment |

---

# Key Design Principles

## Persistence
Results are saved for reuse and analysis

## Reproducibility
Same YAML inputs → same outputs

## Separation of Concerns
- YAML → configuration
- Python → execution
- CrewAI → reasoning
- Export layer → output

## Modularity
Each layer can be extended independently

---

# Role in AI Security Lab Pipeline

```mermaid
flowchart LR

A["Prompt Injection Tester"] --> B["Guardrail Evaluator"]
B --> C["Live Attack Tester"]
C --> D["Multi-Prompt Runner"]
D --> E["Multi-Model Comparator"]
E --> F["YAML Runner"]
F --> G["Scoring Engine"]
G --> H["Report Exporter"]
H --> I["Structured Security Reports"]
```

---

# Future Enhancements

## Visualization
- charts
- dashboards

## Automation
- scheduled runs
- CI/CD integration

## Advanced Analytics
- trend tracking
- model drift detection

## Industry Integration
- Promptfoo compatibility
- DeepEval integration

---

# Summary

The **Report Exporter** introduces persistent output capabilities into the AI Security Lab.

By exporting structured results, the system becomes a **practical AI security evaluation tool**, enabling repeatable benchmarking, external analysis, and professional reporting workflows.