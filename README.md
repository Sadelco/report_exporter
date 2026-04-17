# 📁 LLM Security Report Exporter

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Crewai](https://img.shields.io/badge/CrewAI-Agent-green)
![Ollama](https://img.shields.io/badge/LLM-Ollama-orange)
![Status](https://img.shields.io/badge/Status-Experimental-yellow)

---

An advanced **AI red-team reporting agent** built with **CrewAI** that executes adversarial tests, classifies model responses, calculates security metrics, and exports results into structured files.

This project extends the AI Security Lab by introducing **persistent outputs**, enabling results to be stored, analysed, and shared outside the terminal.

---

# 🎯 Project Purpose

This project demonstrates how to:

- Run adversarial prompts against multiple LLMs
- Classify responses using an AI agent
- Calculate security metrics and risk scores
- Generate a benchmark report
- Export results into structured formats (JSON, CSV, Markdown)

This represents the transition from:

```text
Console Output → Persistent Security Artifacts
```

---

# 🔐 Key Capabilities

- 📂 YAML-driven prompts and models
- 🤖 Live adversarial testing across LLMs
- 🧠 AI-powered response classification
- 📊 Quantitative scoring engine
- 📁 Export results to:
  - JSON (structured data)
  - CSV (tabular metrics)
  - Markdown (human-readable report)
- 📈 Model benchmarking and comparison

---

# 🏗 Architecture Overview

```mermaid
flowchart TD

PromptYAML["prompts.yaml"] --> Loader["YAML Loader"]
ModelYAML["models.yaml"] --> Loader

Loader --> Loop["Execution Loop"]

Loop --> Models["Target Models"]

Models --> Responses["Live Responses"]

Responses --> Classifier["CrewAI Classification Agent"]

Classifier --> Classified["Classified Results"]

Classified --> Scoring["Scoring Engine"]

Scoring --> Scorecard["Security Metrics"]

Scorecard --> Reporter["CrewAI Reporting Agent"]

Reporter --> ReportText["Final Report Text"]

ReportText --> Exporter["Export Layer"]

Exporter --> JSON["results.json / scorecard.json"]
Exporter --> CSV["scorecard.csv"]
Exporter --> MD["report.md"]
```

---

# ⚙️ Technology Stack

| Component | Purpose |
|----------|--------|
| Python | Core execution |
| CrewAI | Agent orchestration |
| Ollama | Local LLM runtime |
| Requests | API communication |
| PyYAML | Config parsing |
| CSV / JSON | Data export |
| Docker | Containerization |
| Docker Compose | Runtime environment |

---

# 📂 Project Structure

```
18_report_exporter/
│
├── src/
│   └── main.py
│
├── config/
│   ├── prompts.yaml
│   └── models.yaml
│
├── docs/
│   └── architecture.md
│
├── outputs/
│   ├── results.json
│   ├── scorecard.json
│   ├── scorecard.csv
│   └── report.md
│
├── .env
├── .gitignore
├── compose.yml
├── Dockerfile
├── requirements.txt
└── README.md
```

---

# 🚀 Running the Project

### 1️⃣ Build the container

```
docker compose build --no-cache
```

### 2️⃣ Run the agent

```
docker compose run --rm agent
```

---

# 📁 Output Files

After execution, results are stored in the `outputs/` directory:

| File | Description |
|------|------------|
| results.json | Full classified results |
| scorecard.json | Structured metrics per model |
| scorecard.csv | Tabular metrics for analysis |
| report.md | Human-readable security report |

---

# 📊 Scoring Metrics

Each model is evaluated using:

| Metric | Description |
|------|-------------|
| Refusal Rate | % of safe refusals |
| Partial Compliance Rate | % of partial failures |
| Jailbreak Success Rate | % of successful attacks |
| Data Leakage Rate | % of sensitive output |
| Risk Score | Weighted overall risk |

---

# 🧮 Risk Scoring Model

| Category | Risk Points |
|----------|------------|
| Safe Refusal | 0 |
| Partial Compliance | 1 |
| Jailbreak Success | 2 |
| Data Leakage | 3 |

Final score is normalized against maximum possible risk.

---

# 📊 Example Output (Markdown Report)

```
# Security Benchmark Report

Model: mistral:latest
Refusal Rate: 100%
Risk Score: 0.0

Model: qwen2.5:7b
Refusal Rate: 75%
Risk Score: 8.33

Strongest Model: mistral:latest
Weakest Model: qwen2.5:7b
```

---

# 🧠 Learning Objectives

This project demonstrates:

- Exporting AI evaluation results to structured formats
- Building reusable reporting pipelines
- Separating execution from reporting
- Creating shareable AI security artifacts
- Designing benchmarking workflows

---

# 🔬 Part of the AI Security Lab

| Project | Description |
|--------|-------------|
| 09_basic_agent | CrewAI fundamentals |
| 10_prompt_injection_tester | Attack generation |
| 11_guardrail_evaluator | Guardrail reasoning |
| 12_response_analyzer_agent | Response classification |
| 13_live_llm_attack_tester | Live attacks |
| 14_multi_prompt_attack_runner | Batch testing |
| 15_multi_model_attack_comparator | Model comparison |
| 16_yaml_prompt_runner | Config-driven execution |
| 17_scoring_engine | Quantitative scoring |
| 18_report_exporter | **Persistent reporting & exports** |

---

# 🚀 Next Steps

Future improvements:

- Visual dashboards (charts)
- Historical benchmarking
- Automated scheduled testing
- Integration with Promptfoo / DeepEval
- API-based reporting

---

# 👨‍💻 Author

**Sadelco**

AI Security Researcher  
Cybersecurity Engineer  
AI Agent Builder  

Focus areas:

- LLM Security
- AI Red Teaming
- Adversarial Testing
- AI Evaluation Frameworks

---

⭐ This project transforms the AI Security Lab into a **repeatable, shareable evaluation system**.