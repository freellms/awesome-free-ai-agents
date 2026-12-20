<p align="center">
  <h1 align="center">Awesome Free AI Agents — Open-Source Autonomous Agent Tools</h1>
  <p align="center"><strong>A curated list of free AI agents, autonomous agent frameworks, and LLM-powered agent tools</strong> — all runnable on free-tier LLM APIs.</p>
</p>

<p align="center">
  <a href="https://freellms.org/providers/" target="_blank" rel="noopener"><strong>🌐 Power your agents with free APIs from freellms.org</strong></a>
</p>

---

## What's inside?

A hand-picked directory of **free AI agent projects** — autonomous agents, coding agents, research agents, and agent frameworks. Every project here runs on free LLM APIs (Groq, Gemini, Mistral, OpenRouter, and more).

> **Get free API keys to power your agents:** <a href="https://freellms.org/providers/" target="_blank" rel="noopener">freellms.org/providers</a>

---

## Free AI Agent Directory

### Autonomous & General-Purpose Agents

| Agent | Description | Free LLM Backend |
|---|---|---|
| <a href="https://github.com/OpenHands/OpenHands" target="_blank" rel="noopener">OpenHands</a> | Open-source AI software development agent — writes code, runs commands, browses the web | Any OpenAI-compatible API (Groq, OpenRouter, …) |
| <a href="https://github.com/aaif-goose/goose" target="_blank" rel="noopener">Goose</a> | Open-source, extensible local AI agent (CLI + desktop) that goes beyond code suggestions | Any OpenAI-compatible API |
| <a href="https://github.com/openinterpreter/openinterpreter" target="_blank" rel="noopener">Open Interpreter</a> | Coding agent that runs code locally from natural-language instructions | OpenAI-compatible endpoints, open models |
| <a href="https://github.com/SWE-agent/SWE-agent" target="_blank" rel="noopener">SWE-agent</a> | Takes a GitHub issue and autonomously fixes it in a sandboxed repo | OpenAI-compatible / LiteLLM providers |
| <a href="https://github.com/google-gemini/gemini-cli" target="_blank" rel="noopener">Gemini CLI</a> | Open-source terminal AI agent that brings Gemini into your shell | Google Gemini free tier |
| <a href="https://github.com/Townsvilledh/free-agent" target="_blank" rel="noopener">Lille</a> | Free, open-source (MIT) autonomous AI agent for Android — persistent chats, tasks in a visible browser panel, encrypted backup to your own Google Drive, capped companion wallet (USD 5/tx, USD 20/day) | Free routes built in — no API key to buy |

### Agent Frameworks (Free to Use)

| Framework | Type | Free Backend |
|---|---|---|
| <a href="https://github.com/openai/openai-agents-python" target="_blank" rel="noopener">OpenAI Agents SDK</a> | Multi-agent orchestration | Any OpenAI-compatible free API |
| <a href="https://github.com/langchain-ai/langgraph" target="_blank" rel="noopener">LangGraph</a> | Stateful agent graphs | Groq, Mistral, OpenRouter |
| <a href="https://github.com/crewAIInc/crewAI" target="_blank" rel="noopener">CrewAI</a> | Role-based multi-agent crews | Any OpenAI-compatible free API |
| <a href="https://github.com/pydantic/pydantic-ai" target="_blank" rel="noopener">Pydantic AI</a> | Typed agent framework | OpenAI-compatible providers |
| <a href="https://github.com/huggingface/smolagents" target="_blank" rel="noopener">smolagents</a> | Barebones code-writing agents | Hugging Face Inference Providers, OpenAI-compatible |
| <a href="https://github.com/agno-agi/agno" target="_blank" rel="noopener">Agno</a> | Proactive agent platform (teams, memory, tools) | Many providers, incl. free tiers |
| <a href="https://github.com/microsoft/semantic-kernel" target="_blank" rel="noopener">Semantic Kernel</a> | Enterprise agent SDK | Any OpenAI-compatible API |
| <a href="https://github.com/langgenius/dify" target="_blank" rel="noopener">Dify</a> | Agentic workflow & RAG platform | Many providers, incl. free tiers |
| <a href="https://github.com/FoundationAgents/MetaGPT" target="_blank" rel="noopener">MetaGPT</a> | Multi-agent software company | OpenAI-compatible |
| <a href="https://github.com/n8n-io/n8n" target="_blank" rel="noopener">n8n</a> | Workflow automation with native AI capabilities | Many providers |

### Coding Agents (Free)

| Agent | Use Case | Free Provider |
|---|---|---|
| <a href="https://github.com/anthropics/claude-code" target="_blank" rel="noopener">Claude Code</a> | Terminal coding agent | OpenRouter Anthropic-compatible endpoint (free tier after one-time $10 top-up) |
| <a href="https://github.com/openai/codex" target="_blank" rel="noopener">Codex CLI</a> | OpenAI coding agent CLI | Groq, Gemini (OpenAI-compatible) |
| <a href="https://github.com/cursor/cursor" target="_blank" rel="noopener">Cursor</a> | IDE coding assistant | Any free OpenAI-compatible API |
| <a href="https://github.com/Aider-AI/aider" target="_blank" rel="noopener">Aider</a> | Git-aware terminal pair programmer | Groq, Mistral, OpenRouter |
| <a href="https://github.com/cline/cline" target="_blank" rel="noopener">Cline</a> | VS Code autonomous coding agent | All OpenAI-compatible free providers |
| <a href="https://github.com/anomalyco/opencode" target="_blank" rel="noopener">OpenCode</a> | Open-source terminal coding agent | Many providers, incl. free tiers |

> **Full config snippets for every agent tool:** <a href="https://freellms.org/config/" target="_blank" rel="noopener">freellms.org/config</a> — and ready-to-copy files in <a href="https://github.com/freellms/awesome-freellm-apis/tree/main/code-examples" target="_blank" rel="noopener">awesome-freellm-apis/code-examples</a> (including the <a href="https://github.com/freellms/awesome-freellm-apis/blob/main/code-examples/claude-code.md" target="_blank" rel="noopener">Claude Code guide</a>).

---

## Quick Start — Power an Agent with a Free API

### 1. Get a free API key

```bash
# Groq — no credit card, instant key
export OPENAI_API_KEY="your-groq-key"      # console.groq.com/keys
export OPENAI_BASE_URL="https://api.groq.com/openai/v1"
```

### 2. Run any agent

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.groq.com/openai/v1",
    api_key="YOUR_FREE_KEY",                 # console.groq.com/keys
)

# Agent loop — reason + act
response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[{"role": "user", "content": "Plan and execute: research free LLM APIs"}],
    tools=[...],  # your agent tools
)
```

### 3. Pick your agent framework

Step-by-step setup for Claude Code, Cursor, Codex, Aider, Cline, and more: <a href="https://freellms.org/config/" target="_blank" rel="noopener">freellms.org/config</a>

---

## Why build agents on free LLM APIs?

- **Zero cost** — permanently free tiers, not trial credits
- **OpenAI-compatible** — any agent framework that accepts `baseURL` works
- **Multi-provider** — switch Groq → Gemini → Mistral without code changes
- **Production-usable** — generous limits for personal agent projects

Browse all free providers, get keys, and copy agent config snippets at <a href="https://freellms.org/providers/" target="_blank" rel="noopener">**freellms.org**</a>.

---

## Related Resources

- <a href="https://github.com/freellms/free-llm-api-keys" target="_blank" rel="noopener">Free LLM API keys</a>
- <a href="https://github.com/freellms/free-ai-proxy-gateway" target="_blank" rel="noopener">Free AI proxy gateway</a>
- <a href="https://github.com/freellms/free-openai-compatible-api" target="_blank" rel="noopener">Free OpenAI-compatible API</a>
- <a href="https://github.com/freellms/free-llm-models" target="_blank" rel="noopener">Free LLM models</a>
- <a href="https://github.com/freellms/awesome-freellm-apis" target="_blank" rel="noopener">Awesome free LLM APIs</a>

## License

MIT — agent tooling references sourced from <a href="https://freellms.org/" target="_blank" rel="noopener">freellms.org</a>. See [LICENSE](LICENSE).