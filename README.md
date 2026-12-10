# Agentic Chatbot with Web Search

A **LangGraph** agent that decides for itself when a question needs a live web search, calls **Tavily**, and answers using the results.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Groq-F55036)
![Tavily](https://img.shields.io/badge/Search-Tavily-5A67D8)

## Features

- Tool calling with conditional routing: the LLM either answers directly or calls the search tool
- Agent loop: search results go back to the LLM, which can search again before answering
- Tool calls are shown in the chat, so you can see what the answer is based on
- A plain chatbot mode without tools

## Workflow

```mermaid
flowchart LR
    S([Start]) --> C[chatbot]
    C -- needs search --> T[Tavily search]
    T --> C
    C -- answer ready --> E([End])
```

## Getting started

```bash
git clone https://github.com/Maher-Shamoon/End-to-End-Agentic-Chatbot-with-Web-Search.git
cd End-to-End-Agentic-Chatbot-with-Web-Search
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

In the sidebar, choose **Chatbot With Web** and enter your [Groq](https://console.groq.com/keys) and [Tavily](https://app.tavily.com/home) API keys.

## Project structure

```
app.py                          Entry point
src/langgraphagenticai/
├── graph/graph_builder.py      Builds the LangGraph workflow for each use case
├── nodes/                      Graph node logic
├── state/state.py              Shared graph state
├── LLMS/groqllm.py             Groq LLM setup
├── tools/                      Agent tools
└── ui/                         Streamlit UI and its config (.ini)
```

## Author

**Shamoon Abbas**, AI Engineer · [LinkedIn](https://www.linkedin.com/in/shamoon-abbas) · [GitHub](https://github.com/Maher-Shamoon)
