# Week 7 Build Hours — Multi-Agent Desk Assistant with LangChain Deep Agents

Build a real, live **multi-agent Personal Desk Assistant** (To-Do list, Calendar, Inbox & Notes) from an **empty folder** using your coding agent (Cursor, VS Code Copilot, Claude Code, or Windsurf) — **no starter code, no over-engineering**.

Powered by:
- **LangChain Deep Agents** (`deepagents`, built on **LangGraph**) — batteries-included planning, isolated subagents, and native human-in-the-loop (`interrupt_on`) approval gates in a few lines of Python.
- **Google Gemini** (`langchain-google-genai`) — real live LLM calls on Google AI Studio's free tier (`gemini-3.8-flash` & `gemini-2.5-flash-lite`).
- **Langfuse** (`langfuse`) — live observability traces showing every parent agent, subagent, tool call, token count, latency, and cost.

---

## Why There Is No Starter Code Here

This repository intentionally contains **only two files**:
1. **`README.md`** (this overview)
2. **`GUIDE.md`** (your step-by-step Build Hours prompt guide)

Instead of inheriting thousands of lines of boilerplate, you will practice **spec-first agentic engineering**:
1. Open an empty folder in VS Code / Cursor.
2. Paste **Prompt 1** so your coding agent writes `SPEC.md` and seeds your local `desk/` Markdown files.
3. Follow **Phases 2 → 5** using short, self-contained copy-paste prompts to grow a simple single agent into a guarded, multi-agent team with production controls.

---

## What You Will Build (Phase by Phase)

| Phase | Build Hour | What You Build | Week 7 Concept |
|---|---|---|---|
| **Phase 0** | Pre-work (10 min) | Empty folder, Python 3.11+ `.venv`, free Gemini & Langfuse keys in `.env` | Environment, live LLM & hosted observability |
| **Phase 1** | AM-1a (15 min) | Coding agent writes `SPEC.md` + local `desk/` files (`todo-list.md`, `calendar.md`, `inbox.md`, `notes.md`) | Spec-first workflow; safe local sandbox |
| **Phase 2** | AM-1b (30 min) | Single Deep Agent (`create_deep_agent`) + Gemini + Langfuse trace | Single-agent baseline, tool calling, live traces |
| **Phase 3a** | AM-2a (20 min) | Two-agent split (Coordinator + Executor subagent) + planted-note attack drill | Planner/Executor handoffs & prompt injection |
| **Phase 3b** | AM-2b (25 min) | Code-level note cap (`600` chars) + native `interrupt_on` `[y/N]` approval gate | Defense-in-depth: code barrier + HITL gate |
| **Phase 4** | PM-1 (50 min) | Multi-agent team: `tasks-agent`, `calendar-agent`, `inbox-agent` + bounded `reviewer-agent` | Supervisor/Router, least privilege, isolated context, Reviewer |
| **Phase 5** | PM-2 (45 min) | Per-subagent model routing, `--max-calls` cap, `--read-only` kill switch, `--release` rollback, `--compare` | Cost/latency overhead, routing, caps, rollback, monitoring |

---

## Architecture Progression

```text
Phase 2 (Single)          Phase 3 (Two-Agent + Gate)       Phase 4–5 (Simple Guarded Team)
                                                              ┌──► tasks-agent    [interrupt_on: delete_task]
User ──► Deep Agent       User ──► Coordinator                ├──► calendar-agent [interrupt_on: cancel_event]
          (all tools)                │                        ├──► inbox-agent    (read-only, capped notes)
                                     ▼                        └──► reviewer-agent (no tools, max 2 rounds)
                                   Executor ──► [y/N Gate]    ▲
                                                              └── Coordinator (model routing + call cap + Langfuse)
```

---

## Ready to Start?

Open **[`GUIDE.md`](GUIDE.md)** and start at **Phase 0: Setup** (recommended before Sunday's session).
