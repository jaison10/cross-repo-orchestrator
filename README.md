# cross-repo-orchestrator

A Claude Code plugin that analyses code, fixes bugs and builds features in one repo or across many.

## Summary

- **Two jobs:** a read-only analysis (`/orch:analysis`) and a full change pipeline (`/orch:orchestrate`).
- **One repo or many:** it detects whether the task needs one repo or several and picks the repos for you to confirm.
- **Specialist agents:** analyse, plan, implement, verify, review, test and update the docs, each with its own model and job.
- **You decide at gates:** branch setup (Gate 1), plan approval (Gate 2), review (Gate 3) and tests (Gate 4). Nothing is implemented before you approve the plan.
- **Browser pages:** plans, reports and questions are shown as readable pages with diagrams and copy buttons; short yes/no questions stay in the terminal.
- **Safe by default:** works on the current branch, a new branch or a worktree as you choose, edits only what the plan needs, and asks before any destructive action.
- **Extras:** standalone code review (`/orch:code-review`), open any markdown as a page (`/orch:show`), and turn a plan into a Jira story (`/orch:jira-story`).

## Install

In Claude Code:

```
/plugin marketplace add jaison10/cross-repo-orchestrator
/plugin install orch@repo-orchestrator-marketplace
/reload-plugins
```

### Update

```
/plugin marketplace update repo-orchestrator-marketplace
/plugin update orch@repo-orchestrator-marketplace
/reload-plugins
```

If `/plugin update` is not available, run `/plugin uninstall orch@repo-orchestrator-marketplace`, then `/plugin install orch@repo-orchestrator-marketplace`, then `/reload-plugins`. Updating brings the prebuilt binaries; there is nothing to build.

Optional: agents save reports under `~/.orchestrator/`. If you are asked to approve those writes, allow them once by adding `"Edit(~/.orchestrator/**)"` to `permissions.allow` in `~/.claude/settings.json`, or for one session run `/add-dir ~/.orchestrator` (expand `~`). Runs work without this.

Nothing else to install. The browser page is served by a small binary that ships inside the plugin (Windows x64, macOS Apple silicon, Linux x64 including WSL) and carries its own runtime.

## Commands

### `/orch:analysis <question>`

Read-only analysis, shown as a report page. No branch, no plan, no source changes (it may refresh the ARCHITECTURE.md and FEATURES.md notes in `.claude/orchestrator/`).

```
/orch:analysis how are refunds calculated
```

An analysis is shown in the browser as a short report: a TL;DR, flowcharts and sequence diagrams (drawn offline, no network), a components table, findings and assumptions, with collapsible sections, Expand/Collapse all, a "Show details" toggle, Copy as Markdown, enlargeable diagrams and Print. If you answer any of its open questions, **Re-analyse with my answers** sends them back and the page shows the updated report as a new round; Done ignores unsent answers.

### `/orch:orchestrate <requirement>`

Runs the change pipeline described in [How it works](#how-it-works) (bug fixes and features alike): analyse, plan, approve, build, verify, review, test.

```
/orch:orchestrate refund total ignores tax
/orch:orchestrate continue
/orch:orchestrate continue add the tax to the refund total
/orch:orchestrate C:/Users/me/.orchestrator/shop-1a2b3c4d/tasks/refund-tax-2026-11-15 implement the fix
```

**Continuing from an analysis.** After a report, say "implement it" (or run `/orch:orchestrate continue`) and the change run starts from that analysis. Questions about the report ("what if...?", "is that risky?") are answered and start nothing. The analysis and your answers on its page are kept and reused, so you are not asked them again. A task folder path continues an analysis only; to pick up an interrupted change run, use `/resume`.

### `/orch:show <file.md>`

Opens any markdown file (plan, old analysis) as a report page, the same way as an analysis. No pipeline run. Always uses the browser, whatever `ui` says; prints to the console only if `start` fails. Done closes it, "Show in terminal instead" prints it, and you can ask follow-up questions on the page. No Re-analyse button (that is `/orch:analysis` only).

```
/orch:show C:/Users/me/.orchestrator/shop-1a2b3c4d/tasks/refund-endpoint-2026-11-15/plan.md
```

### `/orch:code-review [repo or path]`

Runs the code-reviewer alone, with no pipeline state. No path: the current folder. It reviews uncommitted changes, or the last commit if the tree is clean, and writes `~/.orchestrator/<repo-key>/reviews/review-<timestamp>.md`.

```
/orch:code-review
/orch:code-review C:/src/shop-api
```

### `/orch:jira-story`

Plan path is optional. Turns an existing `plan.md` into one PM-style Jira story and shows it as a report page, with Copy buttons per section and for the whole description, in Jira Cloud (rich text) or wiki markup (Server/DC) format. The orchestrator never calls it. With no path it uses `plan.md` (and `analysis-report.md` for Background) from the newest task folder of the current repo that has a `plan.md`, preferring an approved one, and stops with "no plan found" if there is none. Pass a path only to pick a different task. A bare `plan.md` is not resolved; give the full path. A plan outside `~/.orchestrator/<key>/tasks/<task-slug>/` uses `~/.orchestrator/<repo-key>/tasks/jira-<plan-stem>-<YYYY-MM-DD>/`. Earlier stories are never overwritten (`-2`, `-3`, ...).

```
/orch:jira-story
/orch:jira-story <full path to plan.md>
/orch:jira-story C:/Users/me/.orchestrator/shop-1a2b3c4d/tasks/refund-endpoint-2026-11-15/plan.md
```

## How it works

The orchestrator is the main thread (your session model). It never reads repo source; it dispatches subagents and passes only paths and short summaries between them. Only the main thread talks to you.

### Stage 0 and Gate 1: setup and your first approval

**What this stage does:** before any analysis, it works out *what kind of job this is*, *which repos are involved*, and *where the changes will be made*. Nothing is changed in your repos until you confirm at Gate 1 (one repo: in the terminal; several repos: a browser page).

```mermaid
flowchart TD
    A["You run /orch:analysis or /orch:orchestrate"] --> B{"Which command?"}
    B --> C["Job type set: analysis or change"]
    C --> E{"Is the current folder one git repo?"}
    E -- "yes" --> F["One repo"]
    E -- "no, it holds several repos" --> G["Several repos"]
    F --> H["Check the browser page can open<br/>(decided once, used for every approval)"]
    G --> H
    H --> I{"Several repos?"}
    I -- "yes" --> J["Discovery agent (haiku) suggests<br/>which repos the request touches.<br/>Looks at repo names and notes only, not code"]
    I -- "no" --> K
    J --> K["Read-only check of each repo:<br/>uncommitted changes? merge in progress?<br/>branch name already used?"]
    K -- "problem Claude cannot decide for you<br/>(merge in progress, detached HEAD)" --> X["Run stops. Claude tells you<br/>in the terminal what to fix"]
    K --> L["GATE 1: one repo: questions in the terminal, one at a time;<br/>several repos: a browser page.<br/>New branch or stay, and for a new branch<br/>with uncommitted changes Keep, Stash or Worktree"]
    K -- "same task again, on its branch" --> R["Resume on that branch<br/>(or in its worktree). No questions"]
    R --> M
    L --> M{"Job type"}
    M -- "analysis" --> N["Only fetch from the remote and warn<br/>if your copy is behind. No branch is made"]
    M -- "change" --> O["New branch fix/ or feat/ (or worktree)<br/>is created, or Claude stays on your branch.<br/>Next: analysis"]
```

**Plain-language key**

| Term | Meaning |
|---|---|
| Browser or terminal | Approvals open as pages from a local server (port 4402), or in the terminal when `ui` is `console`, you are on SSH, or the server cannot start (Claude says why once). Gate 1 for a single repo is always in the terminal. |
| New branch / Stay | Per repo. **New branch** (recommended) starts fresh from the remote base, as `fix/` or `feat/` (recommended from your wording; you confirm), taking your uncommitted changes along. **Stay** works on your current branch as it is; Claude warns you if that is the base (like master). |
| Keep / Stash / Worktree | For a new branch over uncommitted changes. **Keep** carries them over, **Stash** sets them aside (`git stash pop` restores them), **Worktree** makes the branch in a separate folder and leaves yours untouched. |
| Resume | Running the same task again while on its branch (or its worktree) continues there: no branch question, uncommitted changes stay, start point = where the branch left the base. To pick up an interrupted change run in a fresh session, use `/resume`; a task folder path only continues an analysis. |
| Work folder, main folder, start point | Agent terms: where code is edited (your repo or the worktree), your main repo folder, and the commit the new branch starts from (usually `origin/<base branch>`; the current commit when you stay). |

### Stages after Gate 1: analyze, plan, approve, build, check

**What these stages do:** read the code to understand your request, write a plan, wait for your approval, make the change, then check it. Nothing is built until you approve the plan at Gate 2.

```mermaid
flowchart TD
    A["Analyzer (opus) reads the code.<br/>Writes: analysis-report.md"] --> R{"Job type"}
    R -- "analysis" --> S["Report opens in the browser.<br/>Writes: analysis-view.md. Run ends here"]
    S -- "Re-analyse with my answers" --> A
    R -- "change" --> P["Planner (opus) writes the plan.<br/>Writes: plan.md"]
    P --> G2["GATE 2 page: read the plan,<br/>answer questions, then Approve or Request changes"]
    G2 -- "Request changes" --> P
    G2 -- "Approve" --> I["Implementer (opus) edits the code,<br/>one per repo. Notes its choices in decisions.md"]
    I -. "stuck: needs your answer" .-> BL["Blocker: see When an agent gets stuck below.<br/>After your answer, the implementer continues"]
    BL -.-> I
    I --> V["Verifier (sonnet) compares the change<br/>with the plan. Writes: verification-report.md"]
    V --> G3["GATE 3 (terminal): start a code review?"]
    G3 -- "yes" --> CR["Code-reviewer (opus). Writes: review-report.md"]
    CR --> G4["GATE 4 (terminal): write tests,<br/>and update and run the plan's covering tests?"]
    G3 -- "no" --> G4
    G4 --> T["Test-author (sonnet) writes and runs tests.<br/>Writes: test-report.md"]
    T --> K["Knowledge-updater (haiku) refreshes<br/>CLAUDE.md, ARCHITECTURE.md, FEATURES.md"]
    K --> E["Final reminders: any stash you made,<br/>worktree folders to remove"]
```

**Plain-language key**

| Term | Meaning |
|---|---|
| Gate 2 | Plan approval, in the browser or terminal as at Gate 1. Answer its questions first; **Approve** starts the build, **Request changes** sends your concerns back to the planner. |
| Implementer | Edits only what the plan says, in the work folder, and never commits. |
| Verifier | Flags anything that differs from the plan and edits nothing. |
| decisions.md | The implementer's log of its choices, in the repo's `.claude/orchestrator/`. |
| Continue | After a report, say "implement it" or run `/orch:orchestrate continue`; the change run reuses the analysis and your answers. |

| Job type | Stages |
|---|---|
| analysis (via `/orch:analysis`) | Setup, Gate 1 (repos only), fetch, analyzer, report page. Stops there: no branch, no plan. |
| change (via `/orch:orchestrate`) | Everything: setup, Gate 1, analyzer, planner, **Gate 2 (always)**, implementer, verifier, Gates 3 and 4, test-author, knowledge-updater. |
| several repos | Any job type: discovery runs first, and Gate 1 shows the repo list and branch choices together. |

### When an agent gets stuck (blockers)

Any agent may stop and ask instead of guessing. This is called a **blocker**. Claude shows it to you and continues only after your answer.

```mermaid
flowchart TD
    A["An agent stops and reports it is stuck"] --> B{"Why?"}
    B -- "The plan or analysis is wrong or missing something" --> C["Analyzer or planner runs again"]
    C --> D["Gate 2 opens again with the revised plan.<br/>The old approval is removed, so you approve again"]
    D --> Z["Stuck agent continues"]
    B -- "It needs a decision only you can make" --> E["A page shows the question with options"]
    E --> F["Your answer is added to plan.md"]
    F --> Z
    B -- "It needs to do something risky<br/>(delete files, change a database, install packages)" --> G["A page shows the exact action,<br/>why, the risk and a safer option"]
    G -- "you approve" --> H["Permission is recorded in plan.md"]
    H --> Z
    G -- "you deny" --> Z2["Agent continues without it"]
```

**Plain-language key**

| Term | Meaning |
|---|---|
| Blocker types | `needs-analysis` (plan or analysis is wrong), `question` (your decision), `permission` (a risky action). |
| Blocker page | Titled `Blocker ·`, saved as `gate-5.json`, `gate-6.json`, ... in the task's `gates/` folder (you never edit them). |
| Approval removed | A revised plan drops the `## Approved:` line in `plan.md` until you approve again. |

### Agents, models, inputs and outputs

| Stage | Agent | Model | Reads | Produces |
|---|---|---|---|---|
| 0, gates, branch prep | orchestrator (main thread) | inherits the session model | request, config, git state | the approval pages (`gates/gate-N.json`); reads your answers (`gate-N.state.json`) |
| 0b (cross-repo) | discovery | haiku | repo names, listings, first ~50 lines of README/CLAUDE.md, manifests | a short list of likely repos with a reason each (no files written) |
| analyze | analyzer | opus | code in the work folder, ARCHITECTURE.md, FEATURES.md | `analysis-report.md`, `analysis-view.md` (`/orch:analysis`), ARCHITECTURE.md/FEATURES.md if missing or stale |
| plan | planner | opus | `analysis-report.md`, code in the work folder | `plan.md` |
| implement | implementer | opus | approved `plan.md` (shared + own repo section), `rules/*.md` | code in the work folder, choices logged in `decisions.md` |
| verify | verifier | sonnet | `plan.md`, the git diff since the branch started, plus new files | `verification-report.md` |
| review | code-reviewer | opus | change set, `rules/*.md` | `review-report.md` |
| test | test-author | sonnet | change set, FEATURES.md, review findings, `rules/general.md`, `rules/coding.md` | tests in the work folder, `test-report.md` |
| knowledge | knowledge-updater | haiku | change set | CLAUDE.md (work folder root), ARCHITECTURE.md, FEATURES.md |
| `/orch:jira-story` | main thread, `jira-story` skill | sonnet (skill) | `plan.md`, optional `analysis-report.md` | `jira/STORY-<slug>-<date>.md` |

The implementer and code-reviewer pick rule files by change type: `general.md` and `coding.md` always, plus `database.md`, `api.md`, `security.md`, `dotnet.md`, `efcore.md` when relevant.

## Where things live

`~/.orchestrator/` (`%USERPROFILE%\.orchestrator\` on Windows), central, outside the repo:

| Path | Contents |
|---|---|
| `config.json` | Optional, created the first time it is needed (a setup form opens in the browser, or the terminal asks). Keys below. |
| `<parent-key>/tasks/<task-slug>/` | `analysis-report.md`, `analysis-view.md`, `plan.md`, `verification-report.md` (whole-feature; single-repo: the one key) |
| `<parent-key>/tasks/<task-slug>/gates/` | `gate-N.json` (what Claude showed) and `gate-N.state.json` (what you answered) |
| `<parent-key>/tasks/<task-slug>/jira/` | `STORY-<slug>-<YYYY-MM-DD>.md` from `/orch:jira-story` |
| `<repo-key>/tasks/<task-slug>/` | `review-report.md`, `test-report.md` (per repo) |
| `<repo-key>/reviews/` | `review-<timestamp>.md` from standalone `/orch:code-review` |
| `<repo-key>/tasks/show-<file-stem>-<YYYY-MM-DD>/gates/` | the page for `/orch:show` |
| `server.log` | requests and errors of the page server |

In the repo, durable:

- `CLAUDE.md` at the root of the folder where code is edited (tracked, rides on the feature branch; holds the team's `## Branching` block).
- `ARCHITECTURE.md`, `FEATURES.md`, `decisions.md` under `.claude/orchestrator/` in your main repo folder, git-excluded via `.git/info/exclude` (never `.gitignore`).
- Cross-repo only: `<parent>/.claude/orchestrator/WORKSPACE.md`, an index of the repos.

`repo-key` is `<folder-name>-<first 8 hex of SHA-1 of the main repo path>`; worktrees of one repo share it.

## How Claude answers you

Answers to your questions are short and to the point: a word or a sentence when that is enough, with a short example when it helps. More detail only when you ask. If you seem unsure, the answer is repeated shorter with an example. With many questions, Claude takes them one at a time in the terminal; on a page the list is kept short with a recommended answer pre-selected.

## Browser gates

At Gate 1 (several repos: repos and branches) and Gate 2 (plan) the orchestrator opens a local page. The page title tells you where you are: `Gate 1 · ...`, `Gate 2 · ...`, `Blocker · ...` or `Report · ...`. The page shows:

- what Claude understood, with its assumptions
- the effective repos, why each is in scope, and what to do with uncommitted changes (keep, stash, worktree)
- the plan: what changes, decisions, what is not being done
- the open questions, as cards with answer options and a recommended pick
- a box to ask Claude your own questions (answered on the same page) and a box for concerns

Choose **Approve & continue**, **Request changes** (Claude revises and shows a new round) or **Answer in console instead**. The terminal resumes when you submit; closing the tab changes nothing and the gate stays open at the same URL. Approve stays disabled until every question is answered and every uncommitted-changes repo has a decision. After 30 idle minutes the terminal asks whether to keep waiting.

The page falls back to the console on its own when the browser UI is off, you are on an SSH session, or the server cannot start. Gates 3 and 4 are always in the console, and so is Gate 1 for a single repo.

### Gate server CLI

`orchestrator-gate` is the binary in `skills/browser-gate/dist/<platform>/` (`win-x64/orchestrator-gate.exe`, `osx-arm64/orchestrator-gate`, `linux-x64/orchestrator-gate`). It is not on PATH; run it by full path.

```
orchestrator-gate open <gate-file> [--no-browser]
orchestrator-gate wait <gate-file> [--round N] [--timeout MIN]   # exit 2 = timed out
orchestrator-gate setup [--no-browser]
orchestrator-gate config
orchestrator-gate set <key> <value>
orchestrator-gate start | stop | status | serve | version
```

The server listens on `127.0.0.1:4402`, stays up between gates and exits after 4 idle hours.

### config.json keys

| Key | Default | Values | Example |
|---|---|---|---|
| `ui` | `browser` | `browser`, `console` | `orchestrator-gate set ui console` |
| `port` | `4402` | 1024-65535 | `orchestrator-gate set port 4410` |
| `browser` | `true` | `false` = do not auto-open the page | `orchestrator-gate set browser false` |
| `username` | none | git-ref-safe: no spaces, no `..`, no leading `-` | `orchestrator-gate set username jdoe` |
| `worktree-root` | none | absolute folder; empty value clears it | `orchestrator-gate set worktree-root C:/wt` |
| `idleMinutes` | `30` | 1-1440, how long `wait` waits without page activity | `orchestrator-gate set idleMinutes 60` |

## Troubleshooting

In the commands below, `GATE` is the full path of the binary for your platform, e.g. `"<plugin dir>/skills/browser-gate/dist/win-x64/orchestrator-gate.exe"`.

**Gates show in the console instead of the browser.** Claude prints the reason once at Stage 0.
- `ui` is `console`: `GATE set ui browser`.
- SSH session (`SSH_CONNECTION` set): console is expected; run Claude Code locally for the page.
- `start` failed: Claude prints its exact error. `port 4402 is in use by another program` means set another port: `GATE set port 4410`. `the server did not start` means read `~/.orchestrator/server.log`.
- Old plugin version cached (page lacks newer features): update the plugin (see Install, Update). A running server on an older version is replaced on the next `start`. Check with `GATE version` and `GATE status`.
- The page did not open: the URL is printed in the terminal; open it yourself (or `browser` is `false`).

**Gate 1 asked in the terminal, not the page.** Expected for a single repo: its questions are few, so Claude asks them one at a time in the terminal. Several repos use the page.

**Gate 2 was skipped.** The implementer must never run before you approve Gate 2, on every change run. Without `## Approved:` in `plan.md` the implementer returns a blocker. Tell Claude: "Show Gate 2 for plan.md before implementing." `/orch:analysis` has no Gate 2 by design (its report page is the only approval-style page).

**A question asked on the page got no answer.** The `wait` behind the page timed out (30 idle minutes, exit code 2) or the run ended, so nothing is listening. Tell Claude "continue the gate" (it re-runs `GATE wait <gate-file> --round <N>`); the page keeps its state at the same URL. Raise the timeout with `GATE set idleMinutes 60`.

**Rebuilding fails because the binary is locked (Windows, developers only).** The running server holds `orchestrator-gate.exe`. Stop it, then build:
```
GATE stop
bash ./build
```

**Jira copy buttons missing on `/orch:jira-story`.** The page is embedded in the binary; committed binaries older than the page change do not have them. Update the plugin (see Install, Update). Developers: `GATE stop`, then `./build`.

**Re-analyse with my answers button missing on the analysis report.** Same cause: the page is embedded in the binary, and binaries built before this feature lack it. The report must also have at least one answered question, and it only exists on analysis reports (not `/orch:show` or the Jira story). Update the plugin (see Install, Update). Developers: `GATE stop`, then `./build`.

**A follow-up question is never answered.** Claude only sees your question while a `wait` is running, and `wait` gives up after 30 idle minutes. Tell Claude in the terminal: "I asked a follow-up on the page, please answer it", and it will read it and reopen the page.

**I typed a question in an answer box and the same question came back reworded.** By design: text that is a question or confusion is not taken as your answer; Claude rewrites the question more clearly as a new round (id ends `-r<round>`). Pick an option or type a real answer, then approve.

**PowerShell-only shell.** Claude runs the binary as `& "<skill base dir>\dist\win-x64\orchestrator-gate.exe" <command>`. It uses Bash when available and PowerShell only when not.

**A subagent could not write its report file.** Subagents cannot answer permission prompts. The run still works: the agent returns the report text and Claude saves it to the same path, which may ask you once. To avoid the prompt, use the optional setup line under Install.

**Stash or worktree conflicts.**
- Keep: if switching would overwrite your files, nothing is changed and Claude asks again: Stash or Worktree.
- Worktree: if the worktree folder already exists, Claude asks. The new folder lacks ignored files (`node_modules`, `bin/obj`, `.env`); restore or build there. If it is outside the launch folder, run `/add-dir <worktree folder>`.
- After merging: `git worktree remove <path>`.

**Branch already exists / checked out in another worktree.**
- Exists, not checked out: Gate 1 asks to reuse it or create `<branch>-2`.
- Checked out in another worktree: Claude resumes the task in that worktree. If it is outside the launch folder, run `/add-dir <worktree folder>`. To start fresh instead, `git worktree remove <path>` and re-run.
- BLOCKED (merge or rebase in progress, or detached HEAD): finish or abort it (`git merge --abort`, `git rebase --abort`) or `git switch <branch>`, then re-run.

**Missing `## Branching` block.** Gate 1 asks `base`, `remote` and whether to save the block. Choose "Add to CLAUDE.md", or add it yourself to the repo's CLAUDE.md:
```
## Branching
- base: develop
- remote: origin
- branch: {username}/{type}/{slug}
```

**Stale page after an update.** The server restarts itself on the new version the next time a gate opens.

## Privacy

The page is served on `127.0.0.1` only and answers only pages from itself (Host and Origin are checked). It shows the same summaries you would read in the console, never source files. Nothing leaves your machine.

## Developing

The page server is `src/OrchestratorGate` (.NET 10, ASP.NET Core; the page is `src/OrchestratorGate/page/index.html`, embedded in the binary), tests are in `src/OrchestratorGate.Tests`.

```
dotnet test src/OrchestratorGate.Tests
node src/page-check.mjs   # checks the page's markdown and wiki renderers
./build        # tests, then publishes the three committed binaries to skills/browser-gate/dist/
SHA=abc1234 ./build   # override the commit stamp where git cannot run
```

`./build` needs the .NET 10 SDK. It stamps the plugin version and commit into the binary, so the running server restarts itself on a new build, and it marks the macOS and Linux binaries executable in git. Bump `version` in `.claude-plugin/plugin.json` when releasing so Claude Code sees the update.

The protocol between the orchestrator and the page (gate file contract, actions, rounds) is in `skills/browser-gate/SKILL.md`.
