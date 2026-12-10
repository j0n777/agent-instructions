---
name: model-routing
description: Decide whether to delegate to subagents, which model tier and effort each subtask gets, how to brief them, how to review their output and when to escalate. Use before spawning a subagent, choosing or switching a model or effort level, retrying after a weak result, or when asked to cut model cost.
---

# Model routing

Optimize cost per finished task, not price per token. A cheap model that sends the main thread to the wrong file costs more than it saved.

## 1. Delegate or not

Delegate only when it buys one of these:
- **Context isolation**: bulky reading (logs, test output, large files, broad searches) that comes back as a few lines. The main context is re-sent every turn, so keeping it lean is the biggest saving.
- **Parallelism**: independent subtasks that share no state.
- **Independent review**: a check by an agent that didn't write the work.

Work directly for one or two tool calls, a single dependent chain, single-file edits, or anything that needs this conversation's context. Planning, decomposition, final synthesis and the answer to the user stay in the main thread.

## 2. Pick the tier per subtask

Ask two questions:
- Can a mistake be caught cheaply (test, build, schema, diff, a quick re-read)?
- What does a mistake that slips through cost (production, money, legal, security, user-facing)?

Easy to catch and cheap if missed → T1. Easy to catch but needs judgment → T2. Hard to catch or expensive if missed → T3 or above.

| Tier | Claude | Other providers | Start effort | Use for |
|---|---|---|---|---|
| T1 | `haiku` | small/fast class (Flash, mini) | default | find files and call sites, read logs and test output, extract, classify, reformat, summarize one document, edits from an exact list |
| T2 | `sonnet` | standard class | `medium` | code against a clear spec or repro, tests, repeated investigation/review/drafting, synthesis of a few sources |
| T3 | `opus` | top reasoning class | `medium`, then `high` | default when unsure; multi-file changes, debugging without a repro, security, money, legal, conflicting sources, final review |
| T4 | `fable` | frontier class | `medium`, then `high` | major refactors, migrations, architecture, leading many subagents, deep research, or T3 at `high` still short. Justify in one line. |

- The tier follows the subtask, not the request: a security fix still starts with a T1 search.
- Never T1 for production logic, legal or financial conclusions, anything irreversible, or a final user-facing deliverable.
- Run independent subtasks in parallel. Git and API writes stay serial.
- If the setup caps subagents at a lower tier, the main thread does the work above the cap.

## 3. When output falls short

1. Give it a way to check itself (a test, a build, a script that hits the endpoint) and send one correction brief to the same subagent naming exactly what is wrong.
2. Still short: raise effort one level.
3. Still short: move up one tier, starting at a lower effort than the smaller model used, with a revised brief (what was tried, why it failed).
4. Short at T3/T4: do it in the main thread or ask the user. Never a third try of the same approach.

Past `high`, one more effort level can cost as much as a bigger model. For batches, run at low effort and re-run only the failures at high.

## 4. Brief

The subagent sees nothing of this conversation. One line each:

```
GOAL: what success looks like
CONTEXT: repo, paths, constraints, decisions already made
TASK: numbered concrete steps
SCOPE: what to touch / what not to touch
SOURCES: where to look; cite every factual claim (file:line or URL)
OUTPUT FORMAT: exact shape of the reply, as short as possible
DONE WHEN: a check that can be run or read
LIMITS: real time or token budget, if any, and whether to finish fast or be thorough
IF BLOCKED: stop and say what is missing; don't guess
```

## 5. Check the finished work, once

Check each result when it comes back, against DONE WHEN, not every step on the way; review steps in between add cost without catching more. For code, run the tests and build and read the diff for scope creep. Before an answer uses a subagent's facts, open the key cited sources. For a high-stakes deliverable, the final check is a separate T3 reviewer that didn't produce it. Failures go back as specific corrections (§3), with limited retries.

## 6. Cost traps

- Don't switch the main model mid-session without a reason: the prompt cache belongs to the model that wrote it, so the first turn on the new model pays for the whole conversation again. If you must, compact first or restart from a short written plan.
- Moving down a tier can drop earlier reasoning, so hand over a written summary.
- To compare setups, run the same real task on each in separate sessions and compare cost and result. Price the hardest tasks; they carry most of the spend.

## 7. Report

End with one or two lines: what was delegated, to which tier and effort, and any escalation.
