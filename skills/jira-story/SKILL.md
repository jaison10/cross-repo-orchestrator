---
name: jira-story
description: Generates a short, precise Jira story from an existing implementation plan and shows it in the browser with Jira copy buttons. User-invoked only, never run by the orchestrator.
argument-hint: "[task name or plan path]"
disable-model-invocation: true
model: sonnet
---

# Jira story generator

Turn an existing plan into one short, precise Jira story for the engineers who build it. This is a rewrite task: do not analyse code, do not re-plan.

Runs on the main thread. You write every file yourself; never hand writing to a subagent (subagents cannot write reports).

## Input
Pick the plan with the first rule that applies to `$ARGUMENTS`:
1. A path to an existing `.md` file (full or relative to the current folder): use it. This is the last resort for the user, never required.
2. Words that match a task folder name under `~/.orchestrator/<key>/tasks/` (case-insensitive, any word, e.g. `refund` matches `refund-tax-2026-11-15`): use the newest matching folder that contains `plan.md`.
3. Anything else, or nothing: ignore the words (`write story`, `please`). Under the same `tasks/` folder, take the task folders that contain `plan.md`; use the newest by plan.md modified time whose plan.md has a `## Approved:` line, or the newest with plan.md if none is approved.

`<key>` is the key of the current folder, as `orchestration` defines it: the repo-key, or the parent-key when the folder holds several repos. Optionally read `analysis-report.md` from the same folder, for Why only.
If rule 2 words match no folder, say so in one line and continue with rule 3. If no plan is found, say so and stop. Do not invent one.
4. The task folder is the plan's folder. If a user-given plan path is not inside `~/.orchestrator/<key>/tasks/<task-slug>/`, use `~/.orchestrator/<repo-key>/tasks/jira-<plan-stem>-<YYYY-MM-DD>/` instead (repo-key as the `orchestration` skill defines it) for both `jira/` and `gates/`.

## Template

```markdown
# <Title: what is fixed or changed, see Title rules>

## Why
<1-2 lines: the problem and its impact>

## What
- <required behaviour or change, observable>

## Solution
- <exact change, with `TableName.column`, `EnumName.VALUE`, `ERROR_CODE`, `ClassName` in inline code>

## Acceptance criteria
- <testable outcome, exact names in inline code>

## Notes
- <major concern only: breaking change, migration, data risk, open blocker>
```

### Title rules
- Imperative and specific: starts with the action (Allow, Fix, Add, Remove, Block, Rename, ...) and names what is solved.
- Names the component or entity and, when it matters, the status/value or system (e.g. "Allow Reject and Mark delivered for UNDELIVERED card requests in CCCS", "Fix duplicate refund when payment retry times out").
- At most ~12 words, plain text: no inline code, no markdown, no trailing period, no ticket or task ids.
- Never a persona or user-story form: no "As a", "I want", "so that", no role names as subject. Never generic ("Improve card flow", "Update service").
- Cross-repo: one title for the whole outcome, no repo list.

Limits:

| Section | Required | Limit |
|---|---|---|
| Title | yes | see Title rules, max ~12 words. |
| Why | yes | 1-2 lines. |
| What | yes | 1-4 bullets. Cross-repo: prefix a bullet with `**<repo>**:` when the repo matters. |
| Solution | when the plan names a concrete technical change (almost always) | 1-4 bullets, may nest one level, at most 2 sub-points. Cross-repo: one bullet per repo, prefixed `**<repo>**:`. |
| Acceptance criteria | yes | 2-5 plain `-` bullets. Never `- [ ]`. |
| Notes | only for a major concern | at most 2 bullets. Omit the heading otherwise. |
| Every bullet | | at most 20 words. Table only when shorter than bullets. |

Small change (one-repo, one-file plan): What and Solution may each be a single bullet. Never pad.

## Where each section comes from
- Title: the concrete outcome from plan "What will change" plus the entity/component named in the requirement. Not the requirement's wording if that is vague or persona-style.
- Why: requirement + analysis Goal / plan intro. Not analysis assumptions or evidence.
- What: plan "What will change".
- Solution: plan "Key decisions" + per-repo sections (names of columns, enums, error codes, classes, config keys, endpoints). Cross-repo: one bullet per repo, in the plan's change order.
- Acceptance criteria: "What will change" as testable outcomes, naming the exact values that prove it.
- Notes: plan "Technical notes" (breaking change, migration) and still-open questions that block delivery. A cross-repo ordering constraint goes here only if deploying in the wrong order breaks something.
- Dropped sources: plan "Order / dependencies" (except the Notes case above), "What I'm NOT doing" (only into Notes if a reader would otherwise assume it is in scope), analysis assumptions.

## Rules
- Short and precise. Engineer-facing. No filler, no persona or "As a / I want / so that" sentence anywhere, no "None" sections: omit optional sections instead.
- Exact names in inline code in the body: columns, enums, error codes, classes, config keys, endpoints. One name per code span; no `{`, `}`, `|` in it (write path parameters as `:id`, e.g. `/cards/:id/reject`); no code blocks; no file paths.
- Bullets are plain `-`; never `- [ ]` checkboxes (Jira Cloud turns those into action items).
- Never mention: branch names, worktree or task paths, START commits, task slugs, the analysis, the plan, gates, the orchestrator, ADR ids, run or evidence dates, analysed branches. Rewrite such facts as the product fact or drop them.
- Nothing invented; a fact the plan does not give is "TBD". No priority, labels, story points or metadata line.
- Keep `## ` headings exactly as named, in template order, no other `## ` (the page splits and copies on them). No Sub-tasks section.
- Cross-repo work is ONE story; name the repo inside What / Solution bullets.
- Acceptance criteria are observable results, not implementation steps.
- Cut, never summarise into longer lines.

## Output
1. Write the story to `<task folder>/jira/STORY-<slug>-<YYYY-MM-DD>.md`. Create the folder if missing. Never overwrite an earlier story: if the name exists, add `-2`, `-3`, and so on.
2. Browser step. Load `browser-gate` and use its "The binary" and section 4.
   - Always run `orchestrator-gate start` and ignore the config `ui` (same as `/orch:show`). If `start` fails, go to step 3 and report its exact error line.
   - GATE_DIR = `<task folder>/gates/`. N = (highest number among the existing `gate-<n>.json` files there, ignoring `.state.json`) + 1, at least 5. If N would exceed 999, say so and stop.
   - Write `gate-N.json.tmp` with `round` 1, `title` "Report · Jira story: <Title>", `route` "jira-story", `view` "report", `copy` "jira" and `understanding` = the story text exactly as saved (JSON-escaped), then `mv` it over `gate-N.json`.
   - Run `orchestrator-gate open <gate-file>`, tell the user the URL, then `orchestrator-gate wait <gate-file> --round <round>` with `run_in_background`.
   - Act on the result:
     - `approve` (Done): stop.
     - `console`: print the story in chat.
     - `ask`: answer from the plan and story you already read (no code reading, no subagent), per `orchestration` "Answering the user". If the user asks for a change to the story, apply it within the template limits and overwrite only this run's STORY file and `understanding`. Add the reply to `thread` with `to`, raise `round` by 1, rewrite via `.tmp` + `mv` and `wait` again.
     - Exit code 2 (timeout): follow `browser-gate` section 4 step 5: ask in the console whether to keep waiting (`wait` again), show the story in the terminal, or stop. The story is already saved either way.
   - In browser mode the chat shows only the story path, the URL and the TBD line.
3. Console fallback (`start` failed): show the story in chat.
4. End with one line listing any "TBD" items to fill in before pasting into Jira.
