# Week 7 Build Hours · From Meeting Notes to a To-Do List

Can an AI team turn a meeting decision into a task—and who gets the final say when it wants to delete one? In this hands-on workshop, you direct your AI coding agent to build a working **Desk Assistant** from an empty folder, test its safety boundaries, and decide whether it is worth piloting.

> **No coding required.** Your coding agent writes and runs the software. You give the desk assistant everyday requests, watch how it delegates, make the approval call, and make the launch decision.

## What You Will Build

```text
  You (Desk> prompt)
         │
         ▼
  ┌─────────────────────────────────────────────────────────────────────┐
  │  Planner  (Coordinator — has NO direct file tools)                  │
  │   • Reads your request and delegates to the right specialist        │
  └───────────────────┬─────────────────────────────┬───────────────────┘
                      │                             │
                      ▼                             ▼
       ┌────────────────────────────┐   ┌───────────────────────────────┐
       │  Notes Specialist          │   │  Task Specialist              │
       │  • Read-only               │   │  • List & add tasks           │
       │  • 600-char limit          │   │  • Delete task                │
       │    (blocks hidden text)    │   │      └──► [HUMAN APPROVAL]    │
       └──────────────┬─────────────┘   └───────────────┬───────────────┘
                      │                                 │
                      ▼                                 ▼
              desk/notes.md                     desk/todo-list.md
           (your meeting notes)                 (your to-do list)

  Watched & Protected By:
  • Langfuse Traces   → records every handoff, token count, and timing
  • Call-Limit Guard  → stops runaway loops with a plain-English alert
```

![Four steps from one assistant to a pilot decision](assets/phase-progression.png)

## Your Four-Step Journey

| Step | What you build | What you see and decide |
|---|---|---|
| **1 · One assistant** | A single assistant that reads notes and adds tasks | Your task appears in the list and its trace appears in Langfuse |
| **2 · A working team** | First a planner + task specialist, then a read-only notes specialist | Watch the planner hand work between specialists with separate permissions |
| **3 · Human approval** | A note length limit + a human approval gate on deletions | Deny a deletion and confirm the original task stays untouched |
| **4 · Pilot decision** | A fair side-by-side run (one assistant vs. team) + a hard call limit | Compare accuracy, calls, time, and cost—then decide whether to pilot |

## What You Need

- Any **code editor** with an **AI coding agent** that can create and run files (open an empty folder)
- A free **Gemini API key** ([Google AI Studio](https://aistudio.google.com/apikey)) and a free **Langfuse** project ([Langfuse Cloud](https://cloud.langfuse.com))
- Permission to install Python packages (or pair with a classmate who has setup ready)

## Start Here

Open **[GUIDE.md](GUIDE.md)** beside your code editor and begin at **Before class · Set up your desk**.
