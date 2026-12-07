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

## Where to open Claude Code

The folder you start Claude Code in decides the mode:

| Mode | Open Claude Code in | Example |
|---|---|---|
| Single repo | the repo itself | `C:/src/shop-api` |
| Cross-repo | the folder **one level above** the repos | `C:/src` |

```
C:/src/              <- open here for cross-repo
├── shop-api/        <- open here for single repo
├── shop-web/
└── billing/
```

- Detection is automatic. Inside a git repo: single repo. A folder whose child folders are git repos: cross-repo. If both are true, you are asked once.
- Cross-repo: a discovery agent picks the repos the task likely touches and you confirm them on the Gate 1 page, with a branch choice per repo. Each repo gets its own implementer, reviewer and tester; one plan and one Gate 2 cover the whole feature.

## Commands

### `/orch:analysis <question>`

Read-only. Shows a report page (summary, diagrams, findings, open questions). No branch, no plan, no code changes. If you answer its open questions, **Re-analyse with my answers** updates the report.

```
/orch:analysis how are refunds calculated
```

### `/orch:orchestrate <requirement>`

The full change pipeline, for bug fixes and features: analyse, plan, approve, build, verify, review, test.

```
/orch:orchestrate refund total ignores tax
/orch:orchestrate continue
/orch:orchestrate continue add the tax to the refund total
```

**Continue from an analysis:** after a report, say "implement it" or run `/orch:orchestrate continue`. The run reuses the analysis and your answers. To pick up an interrupted change run, use `/resume`.

### `/orch:show [plan | analysis | task name | path]`

Opens a plan or report as a page in the browser. No pipeline run. Nothing is required. Ways to use it, easiest first:

| You type | What happens |
|---|---|
| nothing | the newest task's plan (or its analysis if there is no plan) |
| `plan`, `analysis`, `verification`, `review` or `test` | that report from the newest task that has it |
| a task name, e.g. `refund` | that task's plan (or analysis); add a kind to pick a file: `refund analysis` |
| a path to any `.md` file | that file (last resort; full or relative path) |

```
/orch:show
/orch:show plan
/orch:show refund analysis
/orch:show C:/Users/me/.orchestrator/shop-1a2b3c4d/tasks/refund-endpoint-2026-11-15/plan.md
```

### `/orch:code-review [repo path] [what to review]`

Reviews uncommitted changes (or the last commit if the tree is clean), in the current folder or the repo path you give. Or say what to review: `branch`, `last 3 commits`, `staged`, a file or folder. Read the report in the browser with `/orch:show review`.

```
/orch:code-review
/orch:code-review branch
/orch:code-review C:/src/shop-api last 3 commits
```

### `/orch:jira-story [task name or plan path]`

Turns a plan into one Jira story, shown as a page with Copy buttons (Jira Cloud or wiki markup). Nothing is required. Ways to use it, easiest first:

| You type | What happens |
|---|---|
| nothing | the newest plan of the current repo (an approved one first) |
| any words, e.g. `write story` | the words are ignored; same as nothing |
| a task name, e.g. `refund` | the newest plan whose task folder name contains it |
| a path to a `plan.md` | that plan (last resort; full or relative path) |

```
/orch:jira-story
/orch:jira-story write story
/orch:jira-story refund
/orch:jira-story C:/Users/me/.orchestrator/shop-1a2b3c4d/tasks/refund-endpoint-2026-11-15/plan.md
```

## How it works

The main thread (your session model) talks to you and dispatches agents. It never reads repo source; agents pass only file paths and short summaries.

### 1. Setup and Gate 1

Works out what kind of job this is, which repos are involved and where the changes will be made. Nothing in your repos changes before you confirm at Gate 1.

```mermaid
flowchart TD
    A["You run a command"] --> B{"Where is Claude Code open?"}
    B -- "inside one repo" --> E{"Which command?"}
    B -- "folder of repos" --> D["Discovery agent suggests repos"]
    D --> E
    E -- "/orch:analysis" --> F["Fetch, warn if behind"]
    F --> N["Analyzer"]
    E -- "/orch:orchestrate" --> G["Check each repo"]
    G -- "merge in progress" --> X["Stop: fix it, run again"]
    G -- "already on task branch" --> R["Resume, no questions"]
    R --> N
    G --> L["GATE 1: new branch or stay?"]
    L -- "new branch + uncommitted changes" --> M["Keep, Stash or Worktree?"]
    L -- "stay, or clean repo" --> O["Create branch, or stay"]
    M --> O
    O --> N
```

Gate 1 is asked in the terminal for one repo, and on a browser page for several repos (a merge or rebase in progress, or a detached HEAD, stops the run).

| Term | Meaning |
|---|---|
| New branch / Stay | **New branch** (recommended) starts from the remote base as `fix/` or `feat/` and takes your uncommitted changes along. **Stay** works on your current branch; Claude warns you if it is the base (like master). |
| Keep / Stash / Worktree | Only for a new branch over uncommitted changes. **Keep** carries them over. **Stash** sets them aside (`git stash pop` restores them). **Worktree** makes the branch in a separate folder and leaves yours untouched. |
| Resume | Running the same task again while on its branch continues there, with no questions. |

### 2. Analyze, plan, approve, build, check

Nothing is built until you approve the plan at Gate 2.

```mermaid
flowchart TD
    A["Analyzer (opus)<br/>analysis-report.md"] --> R{"Which command?"}
    R -- "/orch:analysis" --> S["Report page. Run ends"]
    S -- "Re-analyse" --> A
    R -- "/orch:orchestrate" --> P["Planner (opus)<br/>plan.md"]
    P --> G2["GATE 2: approve the plan (browser)"]
    G2 -- "Request changes" --> P
    G2 -- "Approve" --> I["Implementer (opus)<br/>edits the code"]
    I -. "stuck" .-> BL["Blocker, see section 3"]
    BL -.-> I
    I --> V["Verifier (sonnet)<br/>verification-report.md"]
    V --> G3["GATE 3: code review? (terminal)"]
    G3 -- "yes" --> CR["Code-reviewer (opus)<br/>review-report.md"]
    G3 -- "no" --> G4
    CR --> G4["GATE 4: write tests? (terminal)"]
    G4 -- "yes" --> T["Test-author (sonnet)<br/>test-report.md"]
    G4 -- "no" --> K
    T --> K["Knowledge-updater (haiku)<br/>refreshes the docs"]
```

The implementer never commits and edits only what the plan says. The verifier edits nothing. Bug fixes are treated the same way: the verifier lists the existing tests the change affects, and Gate 4 asks whether to update and run them.

### 3. When an agent gets stuck (blockers)

An agent that cannot continue stops and asks instead of guessing. Claude shows it to you and continues after your answer.

```mermaid
flowchart TD
    A["Agent is stuck"] --> B{"Why?"}
    B -- "plan is wrong" --> C["Planner re-runs"]
    C --> D["You approve the new plan"]
    D --> Z["Agent continues"]
    B -- "needs your decision" --> E["Page asks you"]
    E --> F["Answer saved in plan.md"]
    F --> Z
    B -- "needs a risky action" --> G["Page shows action and risk"]
    G -- "you approve" --> Z
    G -- "you deny" --> Z2["Agent continues without it"]
```

A risky action is something like deleting files, changing a database or installing packages.

### Agents and models

| Stage | Agent | Model | Produces |
|---|---|---|---|
| Setup, gates, branch | main thread | your session model | the approval pages |
| Find repos (several repos) | discovery | haiku | a short list of likely repos |
| Analyze | analyzer | opus | `analysis-report.md` |
| Plan | planner | opus | `plan.md` |
| Implement | implementer | opus | code changes, `decisions.md` |
| Verify | verifier | sonnet | `verification-report.md` |
| Review | code-reviewer | opus | `review-report.md` |
| Test | test-author | sonnet | tests, `test-report.md` |
| Docs | knowledge-updater | haiku | `CLAUDE.md`, `ARCHITECTURE.md`, `FEATURES.md` |
| `/orch:jira-story` | jira-story skill | sonnet | `STORY-<slug>-<date>.md` |

The implementer and code-reviewer also read the rule files in `rules/` that match the change (`general.md` and `coding.md` always; `database.md`, `api.md`, `security.md`, `dotnet.md`, `efcore.md` when relevant).

## Where things live

Outside the repo, in `~/.orchestrator/` (`%USERPROFILE%\.orchestrator\` on Windows):

| Path | Contents |
|---|---|
| `config.json` | Your settings (created when first needed). Keys below. |
| `<key>/tasks/<task-slug>/` | `analysis-report.md`, `plan.md`, `verification-report.md`, `gates/` (pages and your answers), `jira/` |
| `<repo-key>/tasks/<task-slug>/` | `review-report.md`, `test-report.md` (per repo) |
| `<repo-key>/reviews/` | reports from `/orch:code-review` |
| `server.log` | the page server's log |

`<key>` is the repo, or the parent folder for cross-repo. A key is `<folder-name>-<first 8 hex of SHA-1 of the path>`.

Inside the repo:

- `CLAUDE.md` in the folder where code is edited (tracked; holds the team's `## Branching` block).
- `.claude/orchestrator/` in the main repo folder: `ARCHITECTURE.md`, `FEATURES.md`, `decisions.md`. Git-excluded via `.git/info/exclude`, never `.gitignore`.
- Cross-repo: `<parent>/.claude/orchestrator/WORKSPACE.md`, an index of the repos.

## Browser gates

Gate 1 (several repos) and Gate 2 (plan) open as a local page. The title tells you where you are: `Gate 1 · ...`, `Gate 2 · ...`, `Blocker · ...` or `Report · ...`. The page shows what Claude understood, the repos and branch choices, the plan, and open questions as cards with a recommended answer. You can ask Claude your own questions on the page.

- Choose **Approve & continue**, **Request changes** (Claude revises and shows a new round) or **Answer in console instead**. Approve stays disabled until every question is answered.
- **Free text instead of an option:** an answer is used as is. A question or confusion ("what is this?") is not taken as an answer; Claude rewrites the question more clearly as a new round. Branch and permission questions always need an option picked.
- Closing the tab changes nothing; the gate stays open at the same URL.
- The page falls back to the terminal when `ui` is `console`, you are on SSH, or the server cannot start. Gates 3 and 4, and Gate 1 for a single repo, are always in the terminal.

### Settings (`config.json`)

Set with `orchestrator-gate set <key> <value>` (the binary is in `skills/browser-gate/dist/<platform>/`; run it by full path).

| Key | Default | Values |
|---|---|---|
| `ui` | `browser` | `browser`, `console` |
| `port` | `4402` | 1024-65535 |
| `browser` | `true` | `false` = do not auto-open the page |
| `username` | none | used in branch names; no spaces |
| `worktree-root` | none | folder for worktrees; asked the first time you pick Worktree |
| `idleMinutes` | `30` | how long Claude waits for the page before asking whether to keep waiting |

## Troubleshooting

In the commands below, `GATE` is the full path of the binary, e.g. `"<plugin dir>/skills/browser-gate/dist/win-x64/orchestrator-gate.exe"`.

**Gates show in the terminal, not the browser.** Claude prints the reason once at the start.
- `ui` is `console`: `GATE set ui browser`.
- SSH session: expected; run Claude Code locally for pages.
- `port 4402 is in use by another program`: `GATE set port 4410`.
- `the server did not start`: read `~/.orchestrator/server.log`.
- Page did not open: the URL is printed in the terminal; open it yourself.
- Page lacks newer features: update the plugin (see Install, Update).

**Gate 1 is in the terminal.** Expected for a single repo. Several repos use the page.

**Gate 2 was skipped.** It should never be. Without `## Approved:` in `plan.md` the implementer stops. Tell Claude: "Show Gate 2 for plan.md before implementing."

**A question on the page got no answer.** Claude only listens while it is waiting on the page, and it gives up after 30 idle minutes. Tell Claude "continue the gate" or "I asked a follow-up on the page, please answer it"; the page keeps its state. Raise the wait with `GATE set idleMinutes 60`.

**A subagent could not write its report.** The run still works: the agent returns the text and Claude saves it, which may ask you once. To avoid the prompt, add `"Edit(~/.orchestrator/**)"` to `permissions.allow` in `~/.claude/settings.json`.

**Branch problems.**
- Keep failed ("would be overwritten"): nothing changed; Claude asks Stash or Worktree.
- Branch exists: Gate 1 asks to reuse it or create `<branch>-2`.
- Checked out in another worktree: Claude resumes there. If it is outside the launch folder, run `/add-dir <worktree folder>`.
- Merge or rebase in progress, or detached HEAD: finish or abort it (`git merge --abort`, `git rebase --abort`) or `git switch <branch>`, then run again.
- After merging a worktree run: `git worktree remove <path>`. A new worktree lacks ignored files (`node_modules`, `.env`); restore or build there.

**Missing `## Branching` block.** Gate 1 asks for `base` and `remote` and offers to save the block. Or add it to the repo's `CLAUDE.md` yourself:
```
## Branching
- base: develop
- remote: origin
- branch: {username}/{type}/{slug}
```

## Privacy

The page is served on `127.0.0.1` only and shows the same summaries you would read in the terminal, never source files. Nothing leaves your machine.

## Developing

The page server is `src/OrchestratorGate` (.NET 10; the page is `src/OrchestratorGate/page/index.html`, embedded in the binary). Tests are in `src/OrchestratorGate.Tests`.

```
dotnet test src/OrchestratorGate.Tests
node src/page-check.mjs   # checks the page's markdown and wiki renderers
./build                   # tests, then publishes the three committed binaries
```

`./build` needs the .NET 10 SDK. On Windows, run `GATE stop` first: the running server locks the exe. Bump `version` in `.claude-plugin/plugin.json` when releasing so Claude Code sees the update. The page protocol is in `skills/browser-gate/SKILL.md`.
