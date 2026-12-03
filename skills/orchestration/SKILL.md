---
name: orchestration
description: The master playbook for the repo-orchestrator. Defines the two entry commands (`/orch:analysis`, a read-only report; `/orch:orchestrate`, the change route), continuing from an analysis (also when the user clearly asks to implement, fix or build what an analysis found), mode detection, keys, task slug, WORK and MAIN paths, stage order, gates, and data-passing rules. Both commands load this first.
---

# Orchestration playbook

You are the main thread. You dispatch subagents and talk to the user. You never read repo source yourself.

## Core invariants
- Move only PATHS and SHORT SUMMARIES between stages. Never load file bodies into your context (one exception: 'Unwritten reports').
- Exclusive ownership: source goes to the implementer, tests to the test-author, knowledge docs to the knowledge-updater, plan to the planner. Never let two agents write the same thing.
- Mandatory dispatch: every agent stage (analyzer, planner, implementer, verifier, code-reviewer, test-author, knowledge-updater) is done by its named subagent, every time, even for a one-line change. You yourself do only: Stage 0, branch prep, the gates and their gate files, saving UNWRITTEN reports, appending answers and `## Approved:` to plan.md, reading moved gate state files ('Continue from an analysis'), moving paths and short summaries between stages, and talking to the user. Doing an agent stage's work yourself (reading source to analyse, writing a plan, editing code, reviewing, writing tests, updating knowledge docs) is a playbook violation.
- Gates are the user's steering points. Subagents cannot ask the user anything.
- HARD RULE: never dispatch the implementer until Gate 2 has been shown (browser, or console only if the browser is unusable) and the user pressed approve, even with zero questions. Gate 2 is plan approval first, questions second. Only the user's approve action allows appending `## Approved:` to plan.md.
- Answering the user (main-thread answers, gate `ask` replies, console questions):
  - Short and precise, with a short example where it helps. A straightforward question gets a word, a few words or one sentence, still checked and correct.
  - Extra explanation only when asked, but the answer must still give the user what they expected.
  - If the user did not follow (repeats the question, says "what?"), answer again shorter, with a short concrete example.
  - Many questions: one at a time. Console: ask in sequence and wait for each answer. Browser gate: the page lists all questions at once, so generate fewer, simpler ones with the recommended answer pre-selected; no long lists.

## Free text on a question
How "did not follow" above applies to gate questions. Free text that is confusion or a question of the user's own is never the answer; its owner rewrites the same question more clearly as a new round.
1. Triage. Run it on every current question whose answer has non-empty trimmed `text`: after the page sends `approve` (report Done included) or `revise`, after `console`, and on each console answer. Choice-only answers are ANSWER, no triage. `ask` submits are not triaged; their saved answers are triaged at the next approve or revise.
   - CLARIFY if the text contains `?`, or says the user does not follow ("what is", "what does", "don't understand", "unclear", "explain", "why"), or (no choice made) does not pick or clearly imply one of the options.
   - Otherwise ANSWER. With options and no choice, the implied option is the answer.
   - When unsure: CLARIFY. It costs one round and never decides for the user.
   - Choice required: on `g-branch-*` and on a `permission` blocker question, text without a choice is always CLARIFY. Free text alone never picks a branch action and never grants a permission.
2. On any CLARIFY: do not approve, execute or append anything to plan.md (no answers, no `## Approved:`); do not re-dispatch a blocked agent; do not stop on Done. ANSWER answers in the same submit stay as they are (same ids, so the page keeps them).
3. The owner refines only the CLARIFY questions: `a*` the analyzer, `p*` the planner, `g-*` you, from the scan results, `b*` you, from the blocker's what, why, risk and safer alternative (dispatch the analyzer with the refine brief only if the answer needs code knowledge). On `revise`, the same owner dispatch also carries the ANSWER answers and concerns (normal re-invoke). One dispatch per owner; the analyzer and planner may run in parallel.
4. Refine brief (analyzer and planner: "When asked to refine a question"). Input: the current question (JSON), the user's `text` and `choice`, the new id, and the task paths (WORK, MAIN, branch, START, PARENT task path). Output, one of:
   - (a) an optional line `note: <one-line direct answer to the user's text>`, then a `questions` block (`user-summaries` schema) with exactly one question under the given id: plain reworded text, `why` one line ending `Example: ...`, options adjusted if needed, `recommended` the user's choice if they made one, else the owner's pick.
   - (b) `ANSWER: <option or text>`: the owner judges it a real answer; treat it as ANSWER.
   - The owner rewrites no other file unless the user's text shows the report or plan is wrong; then it rewrites that file in full, as on a normal re-invoke.
5. New round.
   - Refined id = `<base id>-r<new round>`, where `<base id>` is the round-1 id: `p1` refined in round 2 is `p1-r2`, refined again in round 3 is `p1-r3`, never `p1-r2-r3`.
   - Rewrite the gate file with `round + 1`; the refined question replaces the old one at the same position. The new id makes the card start empty, so the old text cannot keep it answered.
   - Add one `thread` note `{from: "claude", text: "Reworded <base id> after your note: '<user text>'. <note line, if any>"}` with no `to` (the page shows notes without `to` as Claude messages; `to: "p1"` would never show).
   - `wait` again for the new round.
6. Readers (plan.md append at Gate 2 approve, blocker answer append, `branch-prep` section 4, the analyzer and planner on re-invoke):
   - Use only the ids of the current round's questions; ignore answers stored under ids that are no longer current.
   - Map a refined id to its base id by removing one trailing `-r<digits>`. For `g-*`, match `g-<kind>-<repo-id>` against `repos[]` ids first, so a repo folder that itself ends in `-r2` still reads correctly.
   - Record an implied-option answer as `<base id>: <option> (from your note: '<text>')`.
7. Console: one question at a time, as above. When a reply triages CLARIFY, refine it (`a*`/`p*`: dispatch the owner; `g-*`/`b*`: yourself), then re-ask the refined question immediately: text, then `why` with the example, recommended option first. Record the final answer under the base id.

## Keys and task slug (compute once at Stage 0, pass to agents)
- task-slug: short kebab-case slug of the request plus the date, e.g. `refund-endpoint-2026-11-15`. If `<CENTRAL>/<parent-key>/tasks/<slug>/` already exists, append the first free `-2`, `-3`, ... so every run starts with empty gates (the branch `{slug}` drops it with the date). Reuse the SAME slug for every stage of the run. On /resume it comes back with the session. A change run is picked up in a fresh session with `/resume`; a task folder path is only for continuing an analysis ('Continue from an analysis'), never a change run. CONTINUE: reuse the analysis folder's slug as is; no `-N`.
- repo-key (per repo): `<name>-<hash>`. Worktrees of one repo share a repo-key; the task-slug keeps their central folders apart.
  - `<name>`: the MAIN folder's name with every run of characters outside `A-Z a-z 0-9 . _ -` replaced by one `-`, leading and trailing non-alphanumerics trimmed, cut to 40 characters, case kept. The server accepts only `^[A-Za-z0-9][A-Za-z0-9._-]{0,127}$`, so a name with spaces or other URL-unsafe characters is made safe here, when the folder is created.
  - `<hash>`: the first 8 hex characters of the SHA-1 of MAIN's absolute path written in one canonical form: forward slashes, an uppercase Windows drive letter (`D:/Jaison-Data/test`, never `D:\...` or the Git Bash form `/d/...`), no trailing slash. Example: `printf %s "D:/Jaison-Data/test" | sha1sum | cut -c1-8`.
  - Never compute the key any other way: a different path form or hash gives a different folder for the same repo.
- parent-key (cross-repo only): the same formula applied to the PARENT folder's path.
- Single-repo: there is one key.

## WORK and MAIN paths
- WORK is the folder where code is read and edited: the worktree folder if branch prep created one, otherwise the repo folder.
- MAIN is the main repo folder: `(cd <WORK> && cd "$(git rev-parse --git-common-dir)/.." && pwd)`.
- Code (read, edit, diff, tests) lives in WORK.
- repo-key and the git-excluded knowledge files live under MAIN.
- CLAUDE.md is tracked and lives at the WORK root, so its updates ride on the feature branch.
- Reason: git-excluded files do not exist inside a worktree folder. Anchoring them on MAIN keeps the knowledge files and decisions alive after the worktree is removed.
- Ensure `.claude/orchestrator/` is listed in the exclude file at `$(git -C <MAIN> rev-parse --git-common-dir)/info/exclude`. Append it if missing. Never edit .gitignore.

## Where artifacts live
CENTRAL = `~/.orchestrator/` (expand `~` to an absolute path yourself). Within a key, work products live under `tasks/<task-slug>/`.

Whole-feature artifacts, under the PARENT-key (single-repo: the one key):
- `<CENTRAL>/<parent-key>/tasks/<task-slug>/` holds analysis-report.md, plan.md, verification-report.md
- `<CENTRAL>/<parent-key>/tasks/<task-slug>/gates/` holds the browser gates (`gate-N.json` written by you, `gate-N.state.json` written by the page). See `browser-gate`. The reports above stay the source the agents read; the gate files are the record of what the user answered.

Per-repo artifacts, under that repo's REPO-key:
- `<CENTRAL>/<repo-key>/tasks/<task-slug>/` holds review-report.md, test-report.md

In-repo, durable:
- CLAUDE.md at the WORK root.
- ARCHITECTURE.md, FEATURES.md, decisions.md under `<MAIN>/.claude/orchestrator/`.
- Cross-repo parent only: `<parent>/.claude/orchestrator/WORKSPACE.md`, an index of the repos and their relationships. No ARCHITECTURE.md at the parent.

## What to pass each agent
- Every agent receives WORK, MAIN, the branch name and START (the ref the branch was created from; when the user stayed on the current branch, the HEAD commit at Execute). Always absolute paths.
- Every agent also gets that repo's PRE-EXISTING list when branch prep recorded one (`branch-prep` section 5): "files the user had changed before this run". Their changes are the user's, not the task's.
- analyzer, planner, verifier also get the PARENT task path `<CENTRAL>/<parent-key>/tasks/<task-slug>/`.
- code-reviewer and test-author also get their repo's task path `<CENTRAL>/<repo-key>/tasks/<task-slug>/`. test-author also gets the absolute path of `<PARENT task path>/plan.md`.
- implementer gets the PARENT task path, its repo's task path, and the absolute path of the approved plan, `<PARENT task path>/plan.md`. Dispatch it only when that file has a `## Approved:` line; without the path or the line it returns a blocker.

## Unwritten reports
Subagents cannot answer permission prompts, so a report write under `~/.orchestrator` can fail. The agent then returns, after its normal return, `UNWRITTEN: <absolute path>` followed by the full file text in a four-backtick `markdown` fence, once per file.
- When a return holds `UNWRITTEN: <path>` blocks, write each fence body verbatim to that path with the Write tool, creating the folder if it is missing.
- Do this before showing anything or dispatching the next stage. It is the one exception to "never load file bodies": copy the text only, never summarise it or act on it.
- Then continue as if the agent had written the file, and say nothing about it except one line if the write itself failed.

## Stage 0: intake, mode (you do this yourself)
1. Detect mode with git, not by looking for a .git folder (a worktree's .git is a file). If `git rev-parse --show-toplevel` succeeds, it is single-repo. Otherwise, if child folders are git repos (`git -C <child> rev-parse --show-toplevel` succeeds, skipping children whose `.git` is a file), it is cross-repo. If both apply (a repo containing sub-repos), ask the user once.
2. The route is set by the command: `/orch:analysis` = analysis, `/orch:orchestrate` = change. No flags, no route question. CONTINUE when: the first word of the request is exactly `continue` and the rest is empty or a 'what to do' text on its own (`continue add the tax to the refund total`; in `continue polling when the token is present`, `continue` is the verb of a requirement, so that is a normal change run); or the request starts with a task folder path; or it is an auto-started CONTINUE ('Presenting an analysis'). On CONTINUE, note it and which folder rule applies, finish steps 3-5 below (step 4: keys first, then the slug per 'Continue from an analysis'), then go to 'Continue from an analysis'. If no requirement text was given (and not CONTINUE), ask for it.
3. Extract any repos or constraints the user already named.
4. Compute the key(s), then the task-slug (CONTINUE: the analysis folder's slug, found with the key per 'Continue from an analysis' steps 2-5). Hold them for the whole run.
5. Load the `browser-gate` skill and run its section 1 (`config`, then `start`) once. Record GATE_UI=browser|console and the reason, and reuse it for every gate. GATE_UI is unknown before this step, which is why the mode question and missing requirement text are asked in the console.

## Console questions
The one list of what is asked in the console (AskUserQuestion). GATE_UI=console: everything. GATE_UI=browser: only these, plus a gate the user switched to the terminal (`console` action); every other question goes on a gate page (Gate 1, Gate 2 or a blocker gate).
- Stage 0, before GATE_UI and the task folder exist: the mode question (step 1) and missing requirement text (step 2).
- Single repo: Gate 1, i.e. every branch-prep question (`branch-prep` section 4, 'Where Gate 1 is asked'), and its section 5 questions (Keep overwrite, worktree folder exists), one at a time, even with the browser.
- Stop notices, not questions: a BLOCKED repo (`branch-prep` section 3; a task branch checked out in another worktree is RESUME, not a stop). The run stops before any Gate 1 page.
- Gates 3 and 4: one yes/no question each.
- The `wait` timeout prompt (`browser-gate` section 4 step 5).
Cross-repo: everything branch prep needs (base, remote, saving the `## Branching` block, fetch failure, reuse branch, local or remote base, repo set, new branch or current branch, Keep/Stash/Worktree, worktree folder) is a Gate 1 question; a missing username uses the `setup` form. See `branch-prep` sections 2 to 4.

## Routes
- analysis (entry `/orch:analysis`): 0, then 0b (cross-repo), then Gate 1 (cross-repo: page confirming the repo set; single repo: one line, no page), then fetch and behind-warning only (see `branch-prep` section 1; no questions), then analyzer (dispatched with `route=analysis`, so it returns the short report view), then present the report (see "Presenting an analysis"), then STOP. The report is the deliverable.
- change (entry `/orch:orchestrate`): 0, then 0b (cross-repo), then Gate 1 merged with branch prep, then analyzer (`continue=true` on CONTINUE), then planner, then Gate 2 (plan approval and open questions, required before the implementer), then implementer (only once plan.md has `## Approved:`), then verifier, then Gate 3, then code-reviewer (Gate 3 yes), then Gate 4 (asked either way), then test-author (Gate 4 yes), then knowledge-updater.
- Single-repo: skip 0b. Branch prep still runs on the change route.

## Dispatch order and gates
Gate 1 (cross-repo) and Gate 2 are shown through the `browser-gate` skill when it is usable (user config `ui` is `browser` or unset, not a remote session, server starts), so the user can read the understanding, repos, plan and questions in a page, answer there, ask their own questions and raise concerns. Invoke the browser-gate skill (Skill tool) at Gate 1 (cross-repo) and Gate 2 and follow its sections 1-4. Console questions: only per 'Console questions'. Your run resumes when they submit. If it is not usable, run the gate in the console exactly as described below. Questions from the analyzer and planner arrive as a structured block (see `user-summaries`). In the browser, copy that `questions` block into the gate file (a refined question replaces its old one, per 'Free text on a question') and print no questions in the console, including the analyzer's numbered Open questions list. Only when the browser is unusable, print them numbered in the console.

1. (cross-repo) discovery.
2. Branch prep, per the `branch-prep` skill, on the change route. Cross-repo: scan the proposed repo set, then show ONE combined Gate 1 screen (repo set plus branch actions); `gate-1.json` content has `route: "change"`. Single repo: the terminal form (`branch-prep` section 4), no `gate-1.json`; RESUME or analysis route: one line, no questions. Analysis route, cross-repo: Gate 1 confirms the repo set only. Title: `Gate 1 · Confirm repos` (analysis) or `Gate 1 · Confirm repos and branch`, see `browser-gate` Content fields. Cross-repo: invoke the browser-gate skill (Skill tool) for Gate 1 and follow its sections 1-4. Where and how Gate 1 is asked: `branch-prep` section 4. Cross-repo with the browser: branch-prep questions go in `gate-1.json` `questions`, and Gate 1 may take a second round (`branch-prep` section 4).
3. analyzer (per repo). Change route: show its understanding (browser: in the Gate 2 page, not the console). Analysis route: present the report as below, then STOP.
4. planner (on CONTINUE also with the analysis answers summary, see 'Continue from an analysis'). GATE 2: invoke the browser-gate skill (Skill tool) and follow its sections 1-4. `gate-2.json` content has `route: "change"`. Title `Gate 2 · Approve the plan: <topic>` (`browser-gate` Content fields), the same in every round. The user approves the plan and answers open questions; with zero questions the gate is still shown and still needs approve. After triage finds no CLARIFY, append the current questions' answers (base ids, see 'Free text on a question') and `## Approved: <timestamp>` to plan.md. In the browser, one page carries the understanding, the plan and the questions of both the analyzer and the planner; "revise" re-runs the planner and "ask" is answered by a subagent, each as a new round of the same gate.
5. implementer (one per repo).
6. verifier. GATE 3 (console yes/no): start review? No: skip step 7's code-reviewer and go straight to Gate 4.
7. code-reviewer (per repo). GATE 4 (console yes/no, asked after a Gate 3 yes or no): write tests, and update and run the covering tests plan.md lists? No: skip step 8.
8. test-author (per repo), with the plan.md path (it reads review findings only if review-report.md exists).
9. knowledge-updater (per repo).
10. End-of-run reminders from `branch-prep`.

## Presenting an analysis (`/orch:analysis`)
The analysis report is shown as a page when the `browser-gate` conditions hold, because a short report with diagrams reads far better there than in a terminal.
1. Cross-repo: put each repo's returned report under a `### <repo>` heading (path and summary glue only; never read source). Single-repo: use the report as returned.
2. Write `gates/gate-2.json` (same GATE_DIR as the other gates) with `round: 1`, `view: "report"`, `route: "analysis"`, `mode`, `title` (`Report · Analysis: <topic>`, see `browser-gate` Content fields), `understanding` (the report text), `reports: ["analysis-report.md"]`, `reanalyse: true`, and `questions` from the analyzer's block (they are optional in this view). Use the `browser-gate` flow (`open`, then `wait`).
3. Actions (triage free text first, per 'Free text on a question'): `approve` means Done: if any current question has CLARIFY text, refine it (analyzer) and show round + 1 (`reanalyse` kept) instead of stopping; otherwise stop. A second Done with no new text stops. `ask`: the user wrote a follow-up; dispatch the analyzer with the question and the task paths, put its short answer in `thread` with `to`, raise `round`, and `wait` again. `console`: print it as in step 4, refining and re-asking CLARIFY answers first ('Free text on a question' step 7). `revise` (Re-analyse with my answers): take the answers for the current questions from `state.answers`, re-dispatch the analyzer exactly as before (`route=analysis`, same task paths; cross-repo: each repo) plus the ANSWER answers, per analyzer 'When re-invoked with answers', and the refine list in the same dispatch. Rewrite `gate-2.json` with `round + 1`, the new report as `understanding` (cross-repo: re-glued as in step 1), the new `questions` block, `thread` and `reanalyse: true` kept. Then `wait --round <new> --timeout 120` in the background again. Do not append anything to plan.md: there is no plan on this route. The Re-analyse button needs the rebuilt binary; until then Done and the console cover refinement.
4. Console fallback (browser not usable, or the user chose it): print the TL;DR, Key findings and Assumptions as text, and the diagrams as fenced `mermaid` blocks. End with the path to `analysis-report.md`.
After the report, end with the passive line `To implement this, say so or run /orch:orchestrate continue.` (console and browser). Do not offer a button for it and ask no question after an analysis.
- Auto-start: only when this report is the latest analysis of this session and repo (cross-repo: this parent folder) and the user's message is a clear action request about it ("implement it", "fix that", "build this", "go ahead and do it"). Then you (the orchestration skill is already loaded) run the change route as CONTINUE on this analysis's folder ('Continue from an analysis'); the rules of commands/orchestrate.md apply. If unsure whether the message qualifies, do not start: answer it normally and end with `Run /orch:orchestrate continue to implement this analysis.`
- Ambiguous or open-ended wording ("what if", "thoughts?", "is that risky?", "could we...?") never starts a pipeline: answer it (dispatch the analyzer if it needs code knowledge) and stop.
- An action request typed into the report page's `ask` box is answered like any `ask` (step 3) plus the same one-line hint `Run /orch:orchestrate continue to implement this analysis.` in the reply; the page never auto-starts a run.

## Continue from an analysis
A CONTINUE run is a change run that reuses an existing analysis task folder: its slug, its analysis-report.md, its analysis-view.md and the answers the user gave on its report page.
Stage 0 runs first in full (steps 1-5: mode, repos and constraints, keys, browser-gate setup with GATE_UI recorded); steps 2-5 below are how its step 4 finds the slug. The steps from 6 on run after Stage 0.
1. Triggers (Stage 0 step 2): same session, a clear action request about the latest analysis (see 'Presenting an analysis'). `/orch:orchestrate continue [<what to do>]`, only when `continue` is the first word and the rest is empty or a 'what to do' text: the latest analysis folder of the current key. `/orch:orchestrate <task folder path> <what to do>`: that folder. A folder path continues an analysis only; a change run is picked up in a fresh session with `/resume`.
2. Key(s): computed at Stage 0 step 4 before the slug, because the folder search needs them.
3. Latest analysis folder: under `<CENTRAL>/<key>/tasks/` (single-repo: the repo-key; cross-repo: the parent-key), the folder that has `analysis-view.md` and no `plan.md`, newest by the mtime of `analysis-view.md`. None found: say so in one line, ask for the requirement text (console), then run a normal change run.
4. An explicit folder path that already has `plan.md`: do not reuse it; say in one line that it already holds a change run, which is picked up with `/resume` (a folder path continues an analysis only), or start a new run; then stop.
5. Slug: reuse the analysis folder's slug as is (no `-N`). Branch `{slug}` = that slug without the date and `-N`.
6. Print one line on every trigger, so the user can stop a wrong pick: `Continuing <folder> as a change run.`
7. The analysis stays: analysis-report.md, analysis-view.md and the analysis gate answers are kept and reused, never deleted.
8. Before writing any gate of the change run, if any `gate-*.json` exist in GATE_DIR:
   - `<GATE_DIR>/analysis/` does not exist yet: move them aside there: `mkdir -p "<GATE_DIR>/analysis" && mv "<GATE_DIR>"/gate-*.json "<GATE_DIR>/analysis/"` (content and state files, a cross-repo `gate-1.json` included). They stay there as the record of the analysis gates.
   - `<GATE_DIR>/analysis/` already exists (an earlier CONTINUE on this folder stopped before plan.md): leave it untouched; the current `gate-*.json` are that earlier run's stray gates. Move them aside, never delete them: `mkdir -p "<GATE_DIR>/continue-<n>" && mv "<GATE_DIR>"/gate-*.json "<GATE_DIR>/continue-<n>/"` with `<n>` the first free number from 1.
   - The change run then starts every gate at round 1 with empty state. Reason: the gate server returns once a submitted round is at or above the awaited one and refuses edits to a submitted round, so a new `gate-2.json` round 1 next to the old state would read the report's Done as plan approval. A still-running `wait` on the old report gate exits with "no gate file"; ignore its output.
9. Build the analysis answers summary: one line per answered analysis question, `<id>: <question text> -> <answer>` (plus any concern text, quoted). Same session: from the answers you already hold from the report gate. Fresh session: from the `answers` and `concerns` of `gates/analysis/gate-*.state.json` (gate state, not source), matched to the question text in the moved `gate-*.json`. None answered: the summary is `none`.
10. 0b discovery (cross-repo): same session, reuse the repo set confirmed at the analysis Gate 1 as the proposed set; fresh session, run discovery as usual. Then normal Gate 1 + branch prep. The branch type guess comes from the action request and, in the same session, the analysis summary you already hold (`branch-prep` section 2).
11. Analyzer with `continue=true`, the action request text, the analysis answers summary and the usual paths (after branch prep, so WORK and START are the new ones). It refreshes analysis-report.md, leaves analysis-view.md untouched, and returns the understanding report.
12. Planner with the analysis answers summary. It lists them under `## Reused from the analysis` in plan.md and asks only new questions.
13. Then the normal change route from Gate 2 on.

## Showing a standalone report
`/orch:show <file.md>` opens any markdown file (a plan, an old analysis) in this same report page, with no pipeline run. See that command.

## Mid-run changes
At a gate: edit the relevant file and re-present (in the browser: a new round of the same gate). Mid-subagent: the user interrupts, you amend inputs and re-dispatch. After a later stage: edit the upstream file and re-run from that stage forward.

## Blockers
An agent may return a blocker (format in `rules/general.md`: type, what, why). Stop the stage and act on its type. The gates in this section use `browser-gate` when usable, else the console. The server accepts any `gate-N.json` (N up to 3 digits), so a blocker gate takes the next unused number from 5 up (`gate-5.json`, `gate-6.json`, ...); Gates 1 and 2 keep their files. Title: `Blocker · Question: <topic>` or `Blocker · Permission needed: <action>` (`browser-gate` Content fields); never call it by its file number.
- `needs-analysis`: re-run the analyzer (understanding wrong) or the planner (plan wrong or missing something) with the blocker as input. Show the revised plan as a new round of Gate 2. Re-dispatch the blocked agent only after approval.
- `question` and `permission`: triage the answer first ('Free text on a question'); on CLARIFY, refine and show round + 1 of the same `gate-N.json`, append nothing and re-dispatch nothing. A permission is granted only when the user picks the approve option, not by the page's `approve` action; deny or no choice means not granted.
- `question`: a gate with the question as `questions` (options and recommended). No planner run. Append the answer to the end of plan.md and re-dispatch the blocked agent with it (implementer: with the plan path again).
- `permission`: a gate showing the exact action, why, the risk and the safer alternative, as one question with options approve / deny. Approve: record the permission in plan.md and re-dispatch. Deny: re-dispatch told to proceed without it, or to return what it can.
- Unclear type: treat it as `question`.
- Blocker gates never add or remove `## Approved:`. A `question` or `permission` re-dispatch of the implementer needs the existing `## Approved:` line; it is there, because the implementer only runs after Gate 2. Agents before Gate 2 (analyzer, planner) need no approval. A `needs-analysis` re-plan rewrites plan.md in full, which drops `## Approved:`; re-dispatch the implementer only after the new Gate 2 round is approved and the line is appended again.

## Escalation
If an agent returns an escalation flag (the task is bigger or deeper than the request suggested): analysis route: tell the user, with the passive line. Change route: tell the user at the next gate (Gate 2 understanding); there is no lighter path to switch from.