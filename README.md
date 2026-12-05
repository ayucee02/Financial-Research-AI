# 📊 Financial Research AI

**An AI-powered multi-agent financial research system built using CrewAI and Streamlit.**

Financial Research AI automates company research through a coordinated workflow of specialized AI agents. It gathers information, performs financial analysis, and generates structured research reports through an interactive dashboard.

[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen?style=for-the-badge)](https://financial-research-ai-kdxhpzvnd5dzgxhtavg2ka.streamlit.app/)

[![GitHub](https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github)](https://github.com/ayucee02/Financial-Research-AI)
## 🚀 Features

- **Multi-Agent Architecture:** Specialized AI agents collaborate to perform financial research and analysis.
- **Automated Research:** Generate company research reports by entering a company name.
- **Financial Analysis:** Analyze gathered information and identify relevant insights.
- **Interactive Dashboard:** Streamlit-based interface for initiating research and viewing results.
- **Event Tracking:** Monitor agent and task execution through a real-time activity timeline.
- **Report Generation:** View reports in Markdown and download them for later reference.


## 📸 Application Preview

### Financial Research Dashboard
![Dashboard](screenshots/dashboard.png)

### Agent Activity Timeline
![Agent Activity Timeline](screenshots/agent-timeline.png)

## 🏗️ Architecture

The application uses a sequential multi-agent workflow.

1. **Senior Financial Researcher:** Conducts company research and gathers relevant information.
2. **Market Analyst and Report Writer:** Analyzes the research findings and prepares a structured report.

The CrewAI framework coordinates agent execution, while Streamlit provides the user-facing interface.

## 🛠️ Tech Stack

- Python
- CrewAI
- Streamlit
- Large Language Models (LLMs)
- Gemini API
- YAML
- Git and GitHub

## 📂 Project Structure

```text
Financial-Research-AI/
│
├── app.py
├── src/
│   └── financial_researcher/
│       ├── config/
│       │   ├── agents.yaml
│       │   └── tasks.yaml
│       ├── tools/
│       ├── crew.py
│       ├── main.py
│       └── event_tracker.py
│
├── knowledge/
├── output/
├── .env
├── .gitignore
├── pyproject.toml
├── uv.lock
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/ayucee02/Financial-Research-AI.git
cd Financial-Research-AI
```

### 2. Install dependencies

Install [uv](https://docs.astral.sh/uv/) if you haven't already.

```bash
uv sync
```

### 3. Configure environment variables

Create a `.env` file in the project root and add the API credentials required by your configured LLM provider.

**Never upload your API keys or `.env` file to GitHub.**

### 4. Run the application

```bash
uv run streamlit run app.py
```

The dashboard will open in your browser.

## 📸 Application Preview

Screenshots of the dashboard and generated research reports will be added here.

## 🎯 Learning Outcomes

- Building multi-agent AI applications using CrewAI.
- Designing sequential agent workflows.
- Integrating AI agents with a Streamlit frontend.
- Implementing event-based execution tracking.
- Generating structured reports using LLMs.
- Managing Python projects and dependencies using uv.

## 📚 Acknowledgements

This project is based on the Financial Researcher reference implementation from [Ed Donner's Agentic AI course repository](https://github.com/ed-donner/agents).

It was developed and extended as part of my exploration of multi-agent AI systems.
