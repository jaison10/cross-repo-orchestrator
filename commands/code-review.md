---
description: Run an independent code review on a repo, a branch, some commits or a path. Standalone — needs no prior pipeline state.
argument-hint: "[repo path] [what to review]"
---

Run the `code-reviewer` agent on: $ARGUMENTS

Pass the arguments to the agent as they are. They may hold a repo path, a description of what to review (for example `branch`, `last 3 commits`, `staged`, a file or folder), both, or nothing. The agent decides the scope; with nothing it uses the current working directory. This command is state-free and does not run any other stage.

If the path is not inside a git repo but its child folders are git repos, list the repo names in one line and stop; ask the user to run the command with one repo path.

If the agent's return contains `UNWRITTEN: <path>` blocks, write each fence body verbatim to that path yourself (create the folder if missing), then show only the summary. End with one line: `Full report: <path>` (the saved report's path).
