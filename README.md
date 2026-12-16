# Multi-Agent News Pipeline

A command-line system where **5 specialised AI agents work in sequence** to turn a news topic into a structured, neutral news report. Each agent has one job, and passes its output to the next agent.

Built with **Python** and **Azure OpenAI**.

## The agents

| # | Agent | What it does |
|---|---|---|
| 1 | **Topic Analyst** | Breaks the topic down into who, what, where, when and why, plus background and open questions |
| 2 | **Evidence Analyst** | Rates each claim as High, Medium or Low confidence, or Insufficient information |
| 3 | **Story Planner** | Turns the analysis into a story structure: main angle, key details, impact, what to avoid |
| 4 | **Headline Writer** | Writes 3 neutral, non-clickbait headlines and ranks them |
| 5 | **Senior Editor** | Combines everything into the final report: Headline, Summary, Article and Editor Notes |

## How it works

```
News topic
   │
   ▼
Topic Analyst ──► Evidence Analyst ──► Story Planner ──► Headline Writer
   │                    │                    │                  │
   └────────────────────┴────────────────────┴──────────────────┘
                                   │
                                   ▼
                            Senior Editor
                                   │
                                   ▼
                  Final report (Headline, Summary, Article, Editor Notes)
```

Each agent is an LLM call with its own system prompt. Later agents receive the outputs of earlier ones, so the final editor sees the full analysis, the evidence ratings, the story plan and the headline options.

## Keeping it accurate

- Every agent is told **not to invent facts**.
- The Evidence Analyst separates well-supported claims from uncertain ones.
- The Senior Editor follows those ratings, removes unsupported claims, and lists remaining uncertainties in **Editor Notes**.
- If any agent call fails, the pipeline prints the error and continues instead of crashing.

**Note:** the agents do not search the web. They work only from the topic text you enter and the model's own knowledge, so the report is only as reliable as that input.

## Tech stack

`Python` · `Azure OpenAI` · `OpenAI Python SDK` · `python-dotenv` · `Multi-agent prompting`

## Setup

1. Create an Azure OpenAI resource and a chat model deployment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Copy `.env.example` to `.env` and fill in your own values. Never commit `.env`.
4. Run:
   ```bash
   python main.py
   ```
5. Enter a news topic when asked. Each agent's output is printed, followed by the final report.

## Possible improvements

- Add a research agent that pulls real articles from a news API, so the pipeline works from sources
- Return structured JSON from each agent instead of free text
- Add a simple web interface
