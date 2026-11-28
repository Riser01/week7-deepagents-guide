# Multi-Agent Desk Assistant — Prompt Guide (Deep Agents + Gemini + Langfuse)

> **No coding required.** Direct your AI coding agent from an empty folder to build a live **Multi-Agent Desk Assistant** (To-Do list, Calendar, Inbox & Notes) powered by **LangChain Deep Agents**, **Google Gemini**, and **Langfuse**.

![Multi-Agent Architecture](assets/multi-agent-architecture.png)

## What You Will Build

![5-Phase Roadmap](assets/phase-progression.png)

```text
Phase 1        Phase 2              Phase 3                    Phase 4–5
┌─────────┐    ┌──────────────┐     ┌─────────────────────┐    ┌────────────────────────────────────────┐
│ SPEC.md │───►│ Single Agent │────►│ Coordinator         │───►│ Coordinator (No Desk Tools)            │
│ desk/   │    │ (All 9 tools)│     │  └─► executor-agent │    │  ├─► tasks-agent    [y/N delete gate]  │
│  *.md   │    │ + Langfuse   │     │      ├─ 600c cap    │    │  ├─► calendar-agent [y/N cancel gate]  │
└─────────┘    └──────────────┘     │      └─ [y/N] gate  │    │  ├─► inbox-agent    (read-only)        │
                                    └─────────────────────┘    │  └─► reviewer-agent (no tools, <=2 rds)│
                                                               │ + Routing, Call Cap, Kill Switch       │
                                                               └────────────────────────────────────────┘
```

| Phase | What Gets Built | Concept |
|---|---|---|
| **0. Setup** | Empty folder, virtual environment, free Gemini & Langfuse keys | Live LLM + observability |
| **1. Spec & Desk** | `SPEC.md` + `desk/todo-list.md`, `calendar.md`, `inbox.md`, `notes.md` | Spec-first workflow |
| **2. Single Agent** | Single Deep Agent + live Langfuse trace | Baseline + trace inspection |
| **3a. Attack Drill** | Coordinator + Executor + planted note in `desk/notes.md` | Handoffs + prompt injection |
| **3b. Safety Gates** | `600`-char note cap + native `[y/N]` approval gate | Defense-in-depth in code |
| **4. Agent Team** | 4 isolated subagents (`tasks`, `calendar`, `inbox`, `reviewer`) | Least privilege + reviewer |
| **5. Production** | Model routing, call cap, kill switch, rollback & `--compare` | Cost, caps, governance, ROI |

## Start Building

Open **[`GUIDE.md`](GUIDE.md)** and begin at **Phase 0**.
