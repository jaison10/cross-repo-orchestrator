---
description: Open a markdown report or plan in the browser as a readable page (diagrams, collapsible sections). No pipeline run.
argument-hint: "[plan | analysis | task name | path to a .md file]"
---

You are the main thread. Load the `browser-gate` skill and follow it.

What to show: $ARGUMENTS

1. Pick the file with the first rule that applies. `<key>` is the key of the current folder as the `orchestration` skill defines it (repo-key, or parent-key when the folder holds several repos); task folders are under `~/.orchestrator/<key>/tasks/` (expand `~` yourself).
   - A path to an existing `.md` file (full or relative to the current folder): that file. Never required.
   - A kind word: `plan` is `plan.md`, `analysis` is `analysis-report.md`, `verification` is `verification-report.md`, `review` is `review-report.md` (or the newest `~/.orchestrator/<repo-key>/reviews/review-*.md` from `/orch:code-review`; take whichever is newer), `test` is `test-report.md`. Use that file from the newest task folder that has it. A task-name word too (matches a folder name, case-insensitive, e.g. `refund`): use that folder's file, newest match if several.
   - Only a task-name word, no kind: that folder's `plan.md`, else its `analysis-report.md`.
   - Nothing, or only words that match nothing: the newest task folder's `plan.md`, else its `analysis-report.md`.
   - Nothing found: say so in one line and stop. If a path was given but is missing or not `.md`, say so and stop.
2. Compute `repo-key` for the current folder as the `orchestration` skill defines it, and a task-slug `show-<file-stem>-<YYYY-MM-DD>` (if that task folder exists, append the first free `-2`, `-3`, ..., as in `orchestration`). GATE_DIR is `~/.orchestrator/<repo-key>/tasks/<task-slug>/gates/` (expand `~` yourself).
3. Read the file only to pass its text on. If it has no `## ` headings, put the whole text under one `## Report` heading. Do not rewrite or shorten it.
4. Always show it in the browser, whatever the config `ui` says. Always run `orchestrator-gate start` (it starts the server or confirms it is up; `orchestrator-gate` is the full quoted path from `browser-gate`, "The binary").
5. Write `gate-1.json` there (write `.tmp`, then rename) with `round: 1`, `view: "report"`, `title` `Report · <file name>`, `understanding` (the text). Use the browser-gate flow: `open`, then `wait`. Actions:
   - `approve` means Done: stop.
   - `console` ("Show in terminal instead"): print the file's text in the console.
   - `ask`: dispatch a read-only subagent given only the file path (no repo source). Put its short answer (per `orchestration` "Answering the user") in `thread` with `to`, raise `round` by 1, and `wait` again. browser-gate step 4's "task paths" wording does not apply here.
6. Only if `start` fails: print the file's text in the console instead and report its exact error line.
