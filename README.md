# 🤖 Build Your Own Coding Agent

An LLM-powered coding assistant written from scratch in Python — the agent loop, the tool-calling
protocol and a loadable skills system, with no agent framework underneath it.

Built as part of the [CodeCrafters](https://codecrafters.io) "Build Your Own Claude Code"
challenge. **~360 lines · 27 commits.**

---

## 🧠 What an agent actually is

Stripped of the marketing, a coding agent is a loop:

```
   user prompt
        │
        ▼
 ┌──▶ send conversation + tool definitions to the model
 │         │
 │         ▼
 │    model replies
 │         │
 │    ┌────┴─────┐
 │    │          │
 │  tool_call   plain text ──▶ print it, done
 │    │
 │    ▼
 │  run the tool locally, capture the result
 │    │
 │    ▼
 └── append the result to the conversation as a tool message
```

The model never executes anything itself. It emits a structured request, the harness runs it, and
the output is fed back as another message. Everything else — file editing, running commands,
multi-step planning — is built on that one exchange.

---

## ✨ Features

| | |
|---|---|
| 🔁 **Agent loop** | Multi-turn conversation with tool results fed back until the model stops calling tools |
| 🛠️ **Tool calling** | OpenAI-compatible function/tool schemas built at runtime |
| 📦 **Skills system** | Loads skill definitions from a directory — metadata and body parsed separately, so skill text is only pulled in when needed |
| 🧩 **Prompt templating** | `substitute_arguments` and `resolve_prompt` fill placeholders in skill prompts before dispatch |
| 🔌 **Provider-agnostic** | Uses the OpenAI SDK pointed at OpenRouter, so the model is swappable by env var |
| 🖥️ **Shell execution** | Commands parsed with `shlex` and run via `subprocess` |

---

## 🛠️ Stack

`Python` · `openai` SDK · OpenRouter · `argparse` · `subprocess` · `shlex` · `pathlib`

---

## ⚙️ Configuration

Set via environment variables:

```bash
export OPENROUTER_API_KEY="your_key_here"

# optional — these are the defaults
export OPENROUTER_BASE_URL="https://openrouter.ai/api/v1"
export OPENROUTER_MODEL="anthropic/claude-haiku-4.5"
```

Because it speaks the OpenAI-compatible API, pointing `OPENROUTER_BASE_URL` at any other
compatible endpoint (including a local one) works without code changes.

---

## 🚀 Running

```bash
git clone https://github.com/Dileep-3dev/codecrafters-claude-code-python.git
cd codecrafters-claude-code-python

./your_program.sh
```

Requires Python 3.x and [`uv`](https://docs.astral.sh/uv/).

---

## 📁 Structure

```
codecrafters-claude-code-python/
├── app/
│   └── main.py          # skills loading, tool definitions, agent loop
├── your_program.sh
├── pyproject.toml
└── codecrafters.yml
```

Key functions in `main.py`:

| Function | Role |
|---|---|
| `load_skills` | Reads skill metadata and bodies from the skills directory |
| `build_tools` | Assembles the tool schemas sent to the model |
| `resolve_prompt` / `substitute_arguments` | Prompt templating |
| `run_agent` | The loop — dispatch, execute tool calls, feed results back |

---

## 🧠 What I learned

- That the "magic" in an AI assistant is a plain loop plus a well-specified tool schema
- How tool-call messages thread back into conversation state, and why ordering matters
- Why loading skill *metadata* separately from skill *bodies* keeps the context window usable
- That provider-agnostic design costs almost nothing if you target the OpenAI-compatible shape

---

## 🗺️ Next

- [ ] Streaming responses instead of waiting for the full completion
- [ ] Token accounting and context-window trimming for long sessions
- [ ] A confirmation step before any destructive tool call
- [ ] Tests covering the loop with a mocked model

---

## 👨‍💻 Author

**Dileep Modalavalasa**
[GitHub](https://github.com/Dileep-3dev) · [LinkedIn](https://www.linkedin.com/in/dileep-modalavalasa-7b3b24343/)
