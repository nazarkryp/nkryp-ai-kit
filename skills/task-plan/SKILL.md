---
name: task-plan
description: Plan a feature as slices of small tasks with checkpoints, saved in docs/plans, or continue a saved plan.
disable-model-invocation: true
argument-hint: "<feature> | continue <feature>"
---

# Task plan

Arguments: `$ARGUMENTS`. When this shows a placeholder, use the text that the user wrote after the skill name.

- No arguments, and this chat discussed exactly one feature that has no plan yet (for example in a grilling session): say in one line which feature you plan, then go to **New plan** for it.
- No arguments in any other case: ask in chat what to plan, as plain text. Name the features that this chat discussed, if there are any. List each plan in `docs/plans/` that has unchecked tasks, so the user can continue one. End the turn. Read nothing else and plan nothing until the user answers.
- `continue` without a feature: ask in chat the same way which plan to continue.
- `continue <feature>`: go to **Continue a plan**.
- Any other text: go to **New plan**.

The plan file is `docs/plans/<feature>.md`, with `<feature>` in kebab-case. One file holds one plan.

The **dispatch skill** is `dispatch-agents`, or `dispatch-agents-light` / `dispatch-agents-pro` when the user loaded one.

A **settled decision** is a choice that the user made or accepted in this chat before the plan, for example in a grilling session.

Where a step names `AskUserQuestion` and your agent has no such tool, ask in the chat: number the options, put the recommended option first, then end the turn and wait for the answer.

## New plan

1. **Scope.** Collect the settled decisions and the facts that this chat already found, and build on them. Then read only what is still missing from: the files the request names, one similar feature as an example, and the contracts the feature calls. Ask every remaining unknown with `AskUserQuestion`. Ask about a settled decision again only when the code contradicts it, and name the contradiction. The step is done when no question is open.
2. **Existing plan.** Look for `docs/plans/<feature>.md`. If it exists and has unchecked tasks, update it in place. Keep its checked tasks.
3. **Slices.** Split the feature into slices. A slice is one behaviour the user can see in the app. Order the slices so the riskiest one comes first.
4. **Tasks.** Split each slice into tasks in this order:
   - **Contract**: the types and endpoints that the layers share, every copy of them, and the docs that record them. Skip it when the slice keeps the contract.
   - **Layer**: one task per layer that uses the contract (for example server, then client). Add a test only for risky behaviour.

   Each task touches 5 files or fewer. Split a larger task by feature folder. Mark tasks `parallel` by the track rules in the dispatch skill. The layer tasks of one slice are `parallel` after its contract.
5. **Checkpoints.** Put one checkpoint after each slice. Use the checkpoint template below.
6. **Approval.** Write the full plan as a chat message, then ask one question: does the user approve this plan? The approval is the only question in its call, because the answer to another question can change the plan. Get the answers that shape the plan before you send it.
   - When you have a tool that shows a message before the turn ends (for example `send_to_user` in T3 Code), send the plan with it. Then ask with `AskUserQuestion`. Give each option a label and one sentence, and leave `preview` empty.
   - When you have no such tool, put the question under the plan with numbered options, then end the turn and wait for the answer.

   When the user wants a change, update the plan, send it again, and repeat this step. After the approval, write `docs/plans/<feature>.md` with the plan file template. The step is done when the file matches the approved plan and its Decisions section holds every settled decision.
7. **Next action.** Give the path of the plan file and one line about the first tasks. Then ask two questions in one `AskUserQuestion` call:
   - **How the plan runs**: "Subagents" (the dispatch skill) or "Main agent only". Recommend the option that the plan supports: two or more tasks that can run at the same time favour Subagents; a few small tasks in one layer favour Main agent only.
   - **When it starts**: "Continue now (Recommended)" runs **Continue a plan** for this plan in the same session; "Not now" ends the turn with the command that starts the plan later, for example `/nkryp-ai-kit:task-plan continue <feature>`.

   Write the first answer into the Execution line of the plan file, then do the second. The step is done when the user answered both and the file has its Execution line.

## Continue a plan

1. Read `docs/plans/<feature>.md`. Use its Execution line. For a plan without the line, ask once with `AskUserQuestion` (the same two options as in New plan, step 7) and write the answer into the file. When the user names the other mode for this run, use it and update the line.
2. Work on one slice at a time: the first slice that has an unchecked task, build box or test box. In it, take every unchecked task whose dependencies are checked.
3. With `subagents`: hand the ready tasks to the dispatch skill. Each task's **Files** list is its owner list, and its **Approach** line goes into the brief. With `main agent`: implement each task yourself, one at a time. Run each task's check. Tick each box in the plan file.
4. Repeat steps 2 and 3 until every task of the slice is checked. Then run its checkpoint: run the checks, fix what fails, and tick the boxes.
5. Report the slice: its result, the plan fixes you made, and one line that says where the user can see it in the app. After the last slice, end the turn with this report.
6. When another slice is left, ask how to go on. A slice can be big, so the next one starts only after the user's answer. Show the report first: send it with a tool that shows a message before the turn ends (for example `send_to_user` in T3 Code), then ask with `AskUserQuestion`. When you have no such tool, put the question under the report and end the turn.
   - **Continue with slice N: <behaviour> (Recommended)**: go to step 2 for that slice.
   - **Not now**, "The finished tasks are saved in the plan file": end the turn with the command that starts slice N, in this session or a new one, for example `/nkryp-ai-kit:task-plan continue <feature>`.

   Offer exactly these two options. When the user writes about a problem instead, fix it, then repeat from step 4.

A small fix inside the approved design (a file moves to another task, a task grows past 5 files): make it, note it in the plan file, and list it in the report of its slice. A change of behaviour or scope: stop, propose the change, and wait for approval.

## Checks

| Part | Check |
|---|---|
| Task | The build command for its layer, from the project instructions. |
| Checkpoint | The tests that cover the changed layers, once, as the project instructions describe. |

The dispatch skill decides who writes and who reviews high-risk tasks.

## Task template

```markdown
### Task N: <short title> — <contract | layer name>

- [ ] Done
- **Goal:** one sentence.
- **Approach:** the existing code to copy, where the logic goes, and the decisions that apply.
- **Acceptance criteria:** at most 3, each one testable.
- **Check:** the command from the Checks table, or another check that the agent runs itself.
- **Depends on:** task numbers, or "none". Add `parallel` when it applies.
- **Files:** the paths the task creates or changes.
```

## Checkpoint template

```markdown
### Checkpoint: <slice name>

- [ ] Builds pass
- [ ] Tests for the changed layers pass
```

## Plan file template

```markdown
# Plan: <feature>

Execution: subagents | main agent

## Goal
One paragraph: what the user can do when the plan is done.

## Decisions
- <decision>: <reason>. Rejected: <option the user turned down, and why>, when there is one.

## Slice 1: <behaviour>
<tasks, then the checkpoint>

## Slice 2: <behaviour>
<tasks, then the checkpoint>

## Risks
| Risk | Impact | Mitigation |
|---|---|---|
```
