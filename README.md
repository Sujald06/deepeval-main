<div align="center">

# 🚀 DeepEval — LLM Evaluation Framework

### Comprehensive Evaluation & Testing Framework for Large Language Model Applications

Evaluate, benchmark, monitor, and improve AI systems with production-ready LLM evaluation pipelines.

---

<picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero/wordmark-dark.svg">
    <img alt="DeepEval" src="assets/hero/wordmark-light.svg" width="520">
</picture>

---

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge\&logo=python)]()
[![LLM Evaluation](https://img.shields.io/badge/LLM-Evaluation-orange?style=for-the-badge)]()
[![Framework](https://img.shields.io/badge/Framework-DeepEval-black?style=for-the-badge)]()
[![License](https://img.shields.io/badge/License-Apache_2.0-green?style=for-the-badge)]()

</div>

---

# 📌 Overview

DeepEval is an advanced open-source evaluation framework designed for testing and benchmarking Large Language Model (LLM) applications.

The framework provides production-ready evaluation pipelines for AI agents, RAG systems, chatbots, and LLM-powered workflows using metrics such as hallucination detection, answer relevancy, faithfulness, task completion, bias analysis, and more.

Inspired by modern software testing methodologies, DeepEval enables developers to perform reliable, scalable, and automated testing for AI systems with support for both local and cloud-based workflows.

---

# ✨ Core Features

* 🧠 Advanced LLM Evaluation Pipelines
* 📊 RAG & Agentic AI Performance Testing
* 🔍 Hallucination & Faithfulness Detection
* 📐 Research-Backed Evaluation Metrics
* ⚡ Local & Cloud-Based Evaluation Support
* 🧩 Modular Custom Metric System
* 🔗 Seamless Integration with AI Frameworks
* 🚀 CI/CD Ready Testing Workflows
* 📚 Synthetic Dataset Generation
* 🏆 LLM Benchmarking & Comparative Analysis

---

# 🔥 Supported Evaluation Metrics

## Agentic AI Metrics

* Task Completion
* Goal Accuracy
* Tool Correctness
* Plan Adherence
* Step Efficiency
* Tool Usage Evaluation

---

## RAG Evaluation Metrics

* Answer Relevancy
* Faithfulness
* Contextual Recall
* Contextual Precision
* Contextual Relevancy
* RAGAS Scoring

---

## Conversational Metrics

* Conversation Completeness
* Knowledge Retention
* Turn Relevancy
* Role Adherence
* Multi-Turn Faithfulness

---

## Additional AI Safety Metrics

* Hallucination Detection
* Toxicity Evaluation
* Bias Detection
* Prompt Alignment
* JSON Correctness
* Summarization Quality

---

# 🏗️ Tech Stack

| Category                 | Technologies                         |
| ------------------------ | ------------------------------------ |
| **Programming Language** | Python                               |
| **LLM Evaluation**       | DeepEval                             |
| **AI Framework Support** | LangChain, CrewAI, OpenAI, Anthropic |
| **Testing Framework**    | Pytest                               |
| **Architecture**         | LLM-as-a-Judge                       |
| **Deployment**           | Local & Cloud Evaluation             |

---

# 🔌 Framework Integrations

DeepEval integrates seamlessly with modern AI ecosystems including:

* OpenAI
* LangChain
* LangGraph
* CrewAI
* Anthropic Claude
* LlamaIndex
* Pydantic AI
* AWS AgentCore
* OpenAI Agents SDK

---

# 📂 Project Structure

```bash id="4m2s9y"
deepeval/
│
├── metrics/                # Evaluation metrics
├── integrations/           # Framework integrations
├── test_case/              # Test case management
├── tracing/                # Observability & tracing
├── datasets/               # Dataset generation & handling
├── benchmarks/             # Benchmark evaluations
├── docs/                   # Documentation
└── examples/               # Example implementations
```

---

# ⚙️ Installation & Setup

## 1️⃣ Clone the Repository

```bash id="g7ph4x"
git clone https://github.com/Sujald06/deepeval.git
cd deepeval
```

---

## 2️⃣ Create Virtual Environment

```bash id="e8n20m"
python -m venv venv
```

### Windows

```bash id="x5lhwa"
venv\Scripts\activate
```

### macOS / Linux

```bash id="s0m95h"
source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

```bash id="6dml2s"
pip install -U deepeval
```

---

# 🚀 Quick Start

## Create a Test File

```bash id="frh2sp"
touch test_chatbot.py
```

---

## Example Evaluation Test

```python id="rtxj8u"
from deepeval import assert_test
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCase, SingleTurnParams

correctness_metric = GEval(
    name="Correctness",
    criteria="Evaluate whether the response is factually correct.",
    evaluation_params=[
        SingleTurnParams.ACTUAL_OUTPUT,
        SingleTurnParams.EXPECTED_OUTPUT
    ],
    threshold=0.5
)

test_case = LLMTestCase(
    input="What if these shoes don't fit?",
    actual_output="You can request a refund within 30 days.",
    expected_output="We provide a 30-day refund policy."
)

assert_test(test_case, [correctness_metric])
```

---

## Run Evaluation

```bash id="2xgj3v"
deepeval test run test_chatbot.py
```

---

# 🔍 Key Capabilities

* End-to-End LLM Testing
* Component-Level Evaluation
* Multi-Turn Conversation Evaluation
* Prompt Optimization
* AI Benchmarking
* Observability & Tracing
* Automated Regression Testing
* Synthetic Dataset Generation

---

# 💡 Real-World Applications

* AI Agent Evaluation
* RAG Pipeline Testing
* Enterprise AI Quality Assurance
* Chatbot Performance Monitoring
* LLM Benchmarking Systems
* AI Safety & Compliance Testing
* Prompt Engineering Optimization

---

# 📈 Future Enhancements

* ✅ Advanced Guardrails
* ✅ Custom DAG Metrics
* ✅ Real-Time Monitoring Dashboard
* ✅ Automated Failure Analysis
* ✅ Multi-Model Benchmarking
* ✅ Enterprise Reporting Pipelines

---

# 👨‍💻 Maintained By

## Sujal Deshmukh

AI/ML Enthusiast focused on building scalable AI systems, evaluation pipelines, and intelligent automation platforms.

### 🌐 Portfolio

[Portfolio Website](https://sujaldeshmukh.vercel.app/?utm_source=chatgpt.com)

### 🐙 GitHub

[Sujald06 GitHub](https://github.com/Sujald06?utm_source=chatgpt.com)

### 💼 LinkedIn

[Sujal Deshmukh LinkedIn](https://www.linkedin.com/in/sujal-deshmukh-a93060349/?utm_source=chatgpt.com)

### 📧 Email

[sujaldeshmukhwork@gmail.com](mailto:sujaldeshmukhwork@gmail.com)

---

# 🤝 Contribution

Contributions, issues, and feature requests are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push the branch
5. Open a Pull Request

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

---

# 📜 License

This project is licensed under the Apache 2.0 License.

---

Customized and professionally maintained for portfolio and educational purposes. 
