# Clothing Store Competitor Analysis Agent

A conversational AI agent that analyzes clothing store competitors -- things like footfall patterns, peak hours, pricing strategies, and market positioning. Built as the final assignment for Analytics Vidhya's **Agentic AI Pioneer Program** (specifically the "Building your First AI Agent with LangGraph" course).

## What this does

The agent takes natural language questions about clothing store competitors and uses a combination of web search tools to gather and synthesize relevant data. It's built as a LangGraph pipeline, so the conversation flow is structured as a graph of nodes rather than a simple chain.

## Tech stack

- **LangGraph** for the agent pipeline and conversation flow
- **Anthropic (Claude)** as the LLM backbone
- **Tavily** for AI-optimized web search
- **Serper** (via `google-search-results`) for Google search results
- **LangChain** for tool integrations and prompt management
- **ChromaDB** for vector storage
- **Pydantic** for data validation

## Project structure

```
.
├── pyproject.toml          # Project config and dependencies (managed by uv)
├── uv.lock                 # Locked dependencies
├── .env.example            # Required API keys template
├── .python-version         # Python version pin
├── CLAUDE.md               # Project coding conventions
└── README.md               # You are here
```

## Setup

You need [uv](https://docs.astral.sh/uv/) installed.

```bash
# Clone the repo
git clone <repo-url>
cd building-your-first-ai-agent-with-langgraph

# Install dependencies
uv sync

# Set up your API keys
cp .env.example .env
# Then fill in your keys in .env
```

You'll need API keys for:
- [Anthropic](https://console.anthropic.com/) (Claude)
- [Tavily](https://tavily.com/)
- [Serper](https://serper.dev/)

## Running

```bash
uv run python <script_name>.py
```

(The main agent script is still being built -- this is the initial project setup.)
