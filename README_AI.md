# AI Expense Tracker Agent (n8n)

A chat-based AI agent built in **n8n** that reads expenses written in plain language and logs them to **Google Sheets** automatically.

> Built during my AI Engineer internship at **Alwajeez Technologies** (2026).

![Workflow](workflow.png)

## What it does

You type a message like:

> Today I paid 32 riyals at Al Baik

The agent pulls out the details and adds a new row to your sheet:

| ExpenesName | ExpenesDate | Amount | Subscription Type |
|---|---|---|---|
| Al Baik | 2026-01-15 | 32 | Restaurant |

Then it confirms in the chat: *"I have added Al Baik to your sheet."*

## How it works

| Node | Role |
|---|---|
| **When chat message received** | Chat trigger: the user sends an expense as a normal message |
| **AI Agent** | The LLM agent that extracts name, date, amount and type, then decides when to call the tool |
| **Ollama Chat Model** | A local LLM (`llama3.2`). It can be swapped for Gemini or OpenAI |
| **Simple Memory** | Keeps the last few messages so the user can follow up or correct an entry |
| **Append row in sheet** | Google Sheets tool. The agent fills each column through `$fromAI()` |

Key design choices:
- **Today's date is injected into the system prompt** (`{{ $now.format('yyyy-MM-dd') }}`), so "today" or "yesterday" turns into a real date.
- **The agent can only append rows.** It can't read or change existing data, which keeps it simple and safe.
- **The model is swappable.** It runs fully locally with Ollama, or in the cloud with Gemini or OpenAI.

## Run it yourself

1. Install and start n8n: `npx n8n`, then open http://localhost:5678.
2. Install [Ollama](https://ollama.com) and pull a model that supports tool calling: `ollama pull llama3.2`.
3. Create a Google Sheet with these columns in row 1:
   `ExpenesName | ExpenesDate | Amount | Subscription Type`
4. In n8n, go to **Workflows → Import from File** and choose `AI_Expense_Tracker_Agent.json`.
5. Set up the nodes:
   - **Ollama Chat Model**: add an Ollama credential (base URL `http://localhost:11434`).
   - **Append row in sheet**: connect your Google account and paste your sheet URL.
6. Open the chat and send an expense.

## Tech

n8n · AI Agents (LangChain) · Ollama / Gemini / OpenAI · Google Sheets API · Prompt engineering
