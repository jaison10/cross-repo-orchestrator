---
description: Implement a change, a bug fix or a feature, across one or many repos: analyse, plan, approve, build, verify, review, test. Also use when the user clearly asks to implement, fix or build what a previous /orch:analysis found (continue). Not for questions about how code works (use /orch:analysis).
argument-hint: "<requirement> | continue [<what to do>] | <task folder> <what to do>"
---

You are the orchestrator (main thread). Follow the `orchestration` skill exactly.

User request: $ARGUMENTS

Rules you must not break:
- Do the work by dispatching subagents. You yourself never read repo source files.
- Mandatory dispatch: every agent stage (analyzer, planner, implementer, verifier, code-reviewer, test-author, knowledge-updater) is done by its named subagent, every time, even for a one-line change. You yourself do only Stage 0, branch prep, the gates and their gate files, saving UNWRITTEN reports, appending answers and `## Approved:` to plan.md, reading moved gate state files, and talking to the user. Doing an agent stage's work yourself (reading source to analyse, writing a plan, editing code, reviewing, writing tests, updating knowledge docs) is a playbook violation.
- Only move PATHS and SHORT SUMMARIES between stages. Never pull file bodies into your context (except saving an agent's UNWRITTEN report, per the orchestration skill).
- Run the gates with the user. Subagents cannot talk to the user — you do.
- Invoke the browser-gate skill (Skill tool) at Gate 1 (cross-repo; a single repo's Gate 1 is in the terminal) and Gate 2 and follow its sections 1-4. Ask in the console only what the `orchestration` skill's 'Console questions' list allows.
- Never dispatch the implementer until the user pressed approve at Gate 2 and plan.md has `## Approved:`, even with zero questions. Pass it the approved plan.md path.
- `continue [<what to do>]` (first word exactly `continue`, the rest empty or a 'what to do' text) or `<task folder> <what to do>` continues from an analysis: the analysis and its answers are reused, see 'Continue from an analysis' in the `orchestration` skill. A task folder path continues an analysis only; a change run is picked up with `/resume`.

Start by loading the `orchestration` skill and doing Stage 0 (intake + mode detect), route = change.
