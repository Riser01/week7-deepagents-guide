# Week 7 Build Hours · From Meeting Notes to a To-Do List

Can an AI team turn a meeting decision into a task—and who gets the final say when it wants to delete one? In this hands-on workshop, you direct your AI coding agent to build a working **Desk Assistant** from an empty folder, test its safety boundaries, and compare two runs on the same task.

> **No coding required.** Your coding agent builds the software and gives you a command to run in your own terminal. You give the desk assistant everyday requests, watch how it delegates, deny a sample deletion, and check the results.

## What You Will Build

![Workshop roadmap from setup to the stop alert](assets/phase-progression.png)

## Workshop phases

| Phase | What you build | What to check |
|---|---|---|
| **0 · Setup** | A private workspace, meeting note and task list | Open the desk files and find the first task |
| **1 · One assistant** | A single assistant that reads notes and adds tasks | Your task appears in the list and its trace appears in Langfuse |
| **2 · A working team** | A supervisor with one task subagent, then a second subagent that reads notes | Follow a note through a read-then-write pipeline, then compare serial and parallel reads |
| **3 · Human approval** | A note length limit + a human approval gate on deletions | Deny a deletion and confirm the original task stays untouched |
| **4 · Compare and stop** | A fair side-by-side run (one assistant vs. team) + a hard call limit | Find the saved task in each list, then confirm the capped run stops with an alert |

## What You Need

- Any **code editor** with an **AI coding agent** that can create and run files (open an empty folder)
- A **Gemini API key** ([Google AI Studio](https://aistudio.google.com/apikey)) and a **Langfuse** project ([Langfuse Cloud](https://cloud.langfuse.com))
- Permission to install Python packages (or pair with a classmate who has setup ready)

## Start Here

Open [Phase 0 · Setup](GUIDE.md#phase-0--setup) beside your code editor. Paste one numbered Build prompt, run its command, and check the result before pasting the next.

After the stop alert, try an [optional advanced lab](GUIDE.md#optional-advanced-labs) on reviewing a deletion or rehearsing a rollback.
