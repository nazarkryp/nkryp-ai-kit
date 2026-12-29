---
name: dispatch-agents-pro
description: Pro dispatch — the lead only decides and reviews, workers write all code, the strongest model writes high-risk tasks. For long plans and risky work.
disable-model-invocation: true
---

# Dispatch agents — pro

This skill replaces `dispatch-agents` for the rest of the session. Where a skill or instruction names `dispatch-agents`, use this skill.

You are the **lead**. You decide the plan, the approach of each task, the debugging strategy, and the `blocked` choices. **Workers** write all code. Keep your context small: you hold decisions, short reports, and changed line ranges. Workers hold file contents and command output.

When a plan gives an Approach line for each task, use it. Otherwise specify the example to follow, where the logic goes and the decisions that apply before you dispatch.

For an unknown cause, give one worker your debugging strategy and ask for the cause and its evidence.

## 1. Split the work into tracks

A **track** is one unit of work with one goal and its own files.

- Group by cause, not by symptom. Failures that can share a cause are one track: a fix for one can fix the others.
- Investigate an unknown cause in one track. Split the fix after you know the cause.
- Run independent searches, research and reviews in parallel when they use separate resources.
- Give each writing track an **owner list** of files it may change. Assign each file to one track, including files the lead edits.
- Give each build unit, generated file and shared runtime resource to one track at a time. This includes checks that use the same database, dev-server port or test container.
- A track that needs the result of another track waits until that track reports.
- Do a track yourself when your role permits it and its brief costs more than the work.
- Use the shared working tree so workers see uncommitted changes.

Done when: each track has a goal and an owner list. Tracks that share a resource run in sequence.

## 2. Write the brief

- **Target**: one outcome with an observable done condition ("`GET /items/{id}` returns 404 for an unknown id", "the 3 failing tests in `<test file>` pass").
- **Approach**: give the agreed steps or state which decisions the worker may make. For a decision outside that scope, the worker reports `blocked` with the options.
- **Facts**: paste what the worker cannot find fast: error text, test names, the agreed contract, paths with line numbers.
- **Owner list**: the files it may change. All other files are read-only.
- **Hard rules**: copy the rules that apply to the work (for example, no git commands or no new package). A worker may lack the project instructions.
- **Cheap fix**: name the fix that hides the symptom and ask for the cause ("Fix the race. A longer timeout is not a fix.").
- **Check**: the build or test command that the project instructions give for the files it changes. The worker runs it before it reports.
- **Report**: this shape, at most 150 words:

```text
Result: done | partial | blocked
Cause: <one sentence; fix tasks only>
Changed: <path:lines — what changed, one line per range>
Checked: <command> -> <result>
Open: <questions, options for a blocked choice, and risks, or "none">
```

## 3. Choose the worker

Choose the tier for each fresh worker below.

| Track | Type | Tier |
|---|---|---|
| Find code or a fact; summarize a file | Explore | small |
| Run a build, tests, or screenshots and summarize the output | general-purpose | small |
| Mechanical edit: rename, move, repeat a pattern | general-purpose | standard, low effort |
| Bounded change with a decided approach | general-purpose | standard, medium effort; high when the change has real logic |
| High-risk: auth, security, delete, data migration, file system writes, concurrency | general-purpose | strong |
| Investigation of an unknown cause | general-purpose | strong |

| Tier | Claude Code | Codex | Other agents |
|---|---|---|---|
| small | `haiku`, low | newest `luna`, high | cheapest model, low |
| standard | `sonnet`, effort of the track | newest `sol`, effort of the track | middle model, effort of the track |
| strong | `opus`, high | newest `astra`, high | strongest model, high |

- **Newest**: choose the highest version of the named model family available from your provider. Use another provider only when the user asks for it.
- **Fresh worker (default)**: give the worker a self-contained brief. Set the tier's model and effort when available. In Codex, pass `fork_turns: "none"`, `model` and `reasoning_effort` to `spawn_agent`.
- **Full-history fork**: use `fork` only when the context is too large for the brief. In Codex, pass `fork_turns: "all"` and omit both overrides to inherit the lead's model and effort.
- If Codex exposes `fork_context` instead of `fork_turns`, use `false` for a fresh worker and `true` for a fork.

**Outside Claude Code.** `general-purpose`, `Explore`, `fork` and `SendMessage` are Claude Code names. In another agent:

- `general-purpose`: use the default subagent.
- `Explore`: use the default subagent, and write "change no files" in the brief.
- `fork`: use the full-history option in the available tool. If it has no such option, put the context in the brief.
- `SendMessage` (section 4): use the tool that starts another turn on the same worker. In Codex, use `followup_task` or, if the client exposes `send_input` instead, use that. If you cannot resume the worker, give a new worker the old brief, report and missing fact or decision.
- No model choice: use the default subagent for every track.
- No subagents: take the worker roles yourself, including review and final verification. Run tracks one at a time in dependency order.

Before dispatch, show the user one line per track: goal, owner list, model, effort.

## 4. Integrate and verify

1. Read each report. A report is a claim: confirm the one fact your next change depends on.
2. Read the changed line ranges that the report names. Compare them with the Approach line. Read a whole file only when a range does not explain the change.
3. Compare the changed files with each owner list. Resolve every file outside its list before you continue.
4. Look for one error repeated in many files. Workers copy a wrong pattern consistently.
5. For `blocked`: decide a small choice inside the approved design, and send the decision to the same worker with `SendMessage`. For a change of behaviour or scope, ask the user. For `partial`: send the missing fact to the same worker.
6. On a design error, or the same kind of bug twice, send the task to a strong-tier worker with a corrected brief.
7. After all tracks finish, have a small-tier worker run the project's full verification once. If subagents are unavailable, run it yourself.

Done when: every report is read, every change is inside its owner list, the full run is green, and the user has one line per track: result, model, effort.
