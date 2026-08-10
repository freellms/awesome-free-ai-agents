<p align="center">
  <h1 align="center">Awesome Free AI Agents — Open-Source Autonomous Agent Tools</h1>
  <p align="center"><strong>A curated list of free AI agents, autonomous agent frameworks, and LLM-powered agent tools</strong> — all runnable on free-tier LLM APIs.</p>
</p>

<p align="center">
  <a href="http://freellms.org/" target="_blank" rel="noopener"><strong>🌐 Power your agents with free APIs from freellms.org</strong></a>
</p>

---

## What's inside?

A hand-picked directory of **free AI agent projects** — autonomous agents, coding agents, research agents, and agent frameworks. Every project here runs on free LLM APIs (Groq, Gemini, Mistral, OpenRouter, and more).

> **Get free API keys to power your agents:** <a href="http://freellms.org/" target="_blank" rel="noopener">freellms.org</a>

---

## Free AI Agent Directory

### Autonomous & General-Purpose Agents

| Agent | Description | Free LLM Backend |
|---|---|---|
| <a href="http://freellms.org/" target="_blank" rel="noopener">Open-source coding agent</a> | Autonomous coding assistant with tool use | Groq, Gemini, OpenRouter |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Research agent</a> | Multi-step web research & summarization | Mistral, Cohere, NVIDIA NIM |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Task-planning agent</a> | Breaks down goals into executable steps | Gemini, Groq, Cerebras |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Function-calling agent</a> | Tool-using agent with OpenAI-compatible API | All providers |

### Agent Frameworks (Free to Use)

| Framework | Type | Free Backend |
|---|---|---|
| <a href="http://freellms.org/" target="_blank" rel="noopener">OpenAI Agents SDK</a> | Agent orchestration | Any OpenAI-compatible free API |
| <a href="http://freellms.org/" target="_blank" rel="noopener">LangGraph-style agents</a> | Stateful agent graphs | Groq, Mistral, OpenRouter |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Crew-style multi-agent</a> | Collaborative agent teams | All free providers |
| <a href="http://freellms.org/" target="_blank" rel="noopener">ReAct agent loop</a> | Reason + act loop | Any free LLM API |

### Coding Agents (Free)

| Agent | Use Case | Free Provider |
|---|---|---|
| <a href="http://freellms.org/" target="_blank" rel="noopener">Claude Code</a> | Terminal coding agent | OpenRouter (free tier) |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Codex CLI</a> | OpenAI coding CLI | Groq, Gemini |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Cursor</a> | IDE coding assistant | Any free OpenAI-compatible API |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Aider</a> | Git-aware coding agent | Groq, Mistral, OpenRouter |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Cline</a> | VS Code agent | All free providers |

> **Full config snippets for every agent tool:** <a href="http://freellms.org/" target="_blank" rel="noopener">freellms.org</a>

---

## Quick Start — Power an Agent with a Free API

### 1. Get a free API key

```bash
# Groq — no credit card, instant key
export OPENAI_API_KEY="your-groq-key"      # get at freellms.org
export OPENAI_BASE_URL="https://api.groq.com/openai/v1"
```

### 2. Run any agent

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.groq.com/openai/v1",
    api_key="YOUR_FREE_KEY",                 # freellms.org
)

# Agent loop — reason + act
response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[{"role": "user", "content": "Plan and execute: research free LLM APIs"}],
    tools=[...],  # your agent tools
)
```

### 3. Pick your agent framework

Step-by-step setup for Claude Code, Cursor, Codex, Aider, Cline, and more: <a href="http://freellms.org/" target="_blank" rel="noopener">freellms.org</a>

---

## Why build agents on free LLM APIs?

- **Zero cost** — permanently free tiers, not trial credits
- **OpenAI-compatible** — any agent framework that accepts `baseURL` works
- **Multi-provider** — switch Groq → Gemini → Mistral without code changes
- **Production-usable** — generous limits for personal agent projects

Browse all free providers, get keys, and copy agent config snippets at <a href="http://freellms.org/" target="_blank" rel="noopener">**freellms.org**</a>.

---

## Related Resources

- <a href="http://freellms.org/" target="_blank" rel="noopener">Free LLM API keys</a>
- <a href="http://freellms.org/" target="_blank" rel="noopener">Free AI proxy gateway</a>
- <a href="http://freellms.org/" target="_blank" rel="noopener">Free OpenAI-compatible API</a>
- <a href="http://freellms.org/" target="_blank" rel="noopener">Free LLM models</a>
- <a href="http://freellms.org/" target="_blank" rel="noopener">Awesome free LLM APIs</a>

## License

MIT — agent tooling references sourced from <a href="http://freellms.org/" target="_blank" rel="noopener">freellms.org</a>.
