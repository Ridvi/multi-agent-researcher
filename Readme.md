# 🧠 Multi-Agent Research Assistant

### Horizon Insights

*LLaMA 2 / Mistral + Ollama + Streamlit*

---

## 🌍 Project Overview

Horizon Insights is a competitive intelligence and research firm that requires fast, structured, and reliable research on:

* Companies
* Markets
* Emerging technologies
* Industry trends

Traditional single-model AI systems often struggle with multi-step reasoning and structured validation.
This project implements a **Multi-Agent Research System**, where specialized AI agents collaborate like a professional research team.

---

## 🎯 Project Goal

Build a collaborative AI research assistant that:

### 📥 Input

* A research topic
  Example:

  ```
  AI trends in healthcare
  EV market growth in Southeast Asia
  Open-source LLM competition landscape
  ```

### 🤖 Agent Responsibilities

#### 🔎 Search Agent

* Collects raw research notes
* Gathers high-level findings
* Simulates structured information retrieval

#### 📝 Summarizer Agent

* Condenses search findings
* Extracts key themes and insights
* Produces concise research summaries

#### ✅ Fact-Checker Agent

* Reviews content for:

  * Logical gaps
  * Hallucinations
  * Bias
  * Missing context
* Suggests improvements

#### 📊 Report Generator Agent

* Produces a polished, executive-style research brief
* Structured for decision-makers

---

## 📤 Output

* Raw search notes
* Condensed research summary
* Fact-check feedback
* Executive-style final report

---

## 🧠 Models Used

### LLaMA 2 (via Ollama)

* Strong instruction following
* Reliable structured generation
* Good for multi-step reasoning

### Mistral (Optional Alternative)

* Faster inference
* Lightweight
* Efficient for iterative agent workflows

Both models support:

* Agent-style task delegation
* Prompt-based task decomposition
* Multi-stage reasoning

---

## 🏗 Architecture Overview

This project uses a **manual CrewAI-style orchestration system**.

The orchestrator:

1. Receives the research topic
2. Calls each agent sequentially
3. Passes outputs between agents
4. Produces structured final results

Designed to be extensible to:

* LangGraph
* AutoGen
* CrewAI
* Agentic workflows with memory
* Tool-augmented agents

---

## 📂 Project Structure

```
multi-agent-researcher/
│
├── agents/
│   ├── search_agent.py
│   ├── summarize_agent.py
│   ├── checker_agent.py
│   └── report_agent.py
│
├── orchestrator.py
├── frontend.py
├── requirements.txt
└── README.md
```

---

## ✨ Features

* Multi-agent architecture
* Modular and extensible design
* Structured research workflow
* Executive-ready output format
* Streamlit interactive UI
* Local LLM inference using Ollama

---

## 🔄 System Workflow

1️⃣ User enters research topic
2️⃣ Orchestrator calls **Search Agent**
3️⃣ Output passed to **Summarizer Agent**
4️⃣ Summary reviewed by **Fact-Checker Agent**
5️⃣ Improved insights sent to **Report Generator Agent**
6️⃣ Final report displayed in Streamlit

---

## 🚀 How to Run

### 1️⃣ Install Ollama

Download from:
[https://ollama.ai](https://ollama.ai)

---

### 2️⃣ Pull Model

For LLaMA 2:

```bash
ollama pull llama2
```

For Mistral:

```bash
ollama pull mistral
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4️⃣ Start Model (Optional Manual Run)

```bash
ollama run llama2
```

---

### 5️⃣ Launch Application

```bash
streamlit run frontend.py
```

---

## 📌 Example Use Case

**Input Topic:**
AI trends in healthcare

**System Output:**

* 🔎 Raw Findings
* 📝 Key Trend Summary
* ✅ Fact-Check Observations
* 📊 Executive Research Brief

---

## 📈 Future Enhancements

* Web search API integration
* Memory-enabled agents
* Tool-augmented agents
* Parallel agent execution
* PDF export for reports
* Citation support
* Autonomous research loops


