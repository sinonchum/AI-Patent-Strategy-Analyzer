# AI-Patent-Strategy-Analyzer
An automated n8n workflow that performs deep patent feasibility analysis, prior art search, and risk assessment using OpenAI &amp; Google Search.
# AI Patent Strategy Analyzer (n8n Workflow)

[![n8n-Workflow](https://img.shields.io/badge/n8n-Workflow-orange)](https://n8n.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An intelligent automation tool for inventors, entrepreneurs, and IP professionals to instantly evaluate patent ideas. This workflow combines **Real-time Web Search** with **LLM reasoning** to generate professional patent assessment reports.

> **Why Open Source?** We believe professional patent insights should be accessible to every innovator. Use this tool to save thousands in preliminary legal fees.

---

## ✨ Key Features

- **🌐 Live Prior Art Search:** Uses Google Search API to find existing technologies before analysis.
- **🧠 Deep AI Reasoning:** Evaluates novelty and inventiveness (Non-obviousness) based on provided descriptions.
- **⏱️ Timeline Prediction:** Estimates milestones for filing, publication, and grant phases.
- **⚖️ Risk Radar:** Identifies potential 102 (Novelty) and 103 (Inventiveness) rejection risks.
- **📧 Professional HTML Report:** Delivers a sleek, structured report directly to your inbox/interface.

---

## 🚀 Getting Started

### Prerequisites
1. An [n8n](https://n8n.io/) instance (Desktop, Cloud, or Self-hosted).
2. [OpenAI API Key](https://platform.openai.com/) for the AI brain.
3. [SerpApi](https://serpapi.com/) or Google Search API key for the "HTTP Request" node.

### Installation
1. Download the [`AI_Patent_Strategy_Analyzer_v1.0.json`](./AI_Patent_Strategy_Analyzer_v1.0.json) file from this repo.
2. In n8n, click on **Nodes** -> **Import from File**.
3. Connect your API credentials to the **OpenAI Node** and **HTTP Request Node**.
4. Click **Execute Workflow**.

### 💡 Pro Tip for Better Accuracy
To get more precise Prior Art (existing technology) results, you can add a `keywords` field in the **Edit Fields** node:
1. Open the **Edit Fields** node.
2. Add a new string assignment with the name `keywords`.
3. Fill in specific technical terms (e.g., "GNN, semiconductor, low-latency").
The workflow will automatically combine these keywords with your title to perform a much deeper Google search.
---

## 📊 Sample Output
The workflow generates a structured HTML report including:
- **Executive Summary**
- **Prior Art Findings**
- **Estimated Examination Timeline**
- **Improvement Recommendations**

---

## ⚠️ Disclaimer
*This tool is powered by AI and is for informational purposes only. It does not constitute legal advice. Always consult with a qualified patent attorney before filing.*

---

## 🤝 Contributing
Contributions are welcome! If you have ideas for EPO/USPTO API integrations, feel free to open an issue or PR.

**Author:** Simon Quinn/sinonchum
