---
name: stack-router
description: Use at the start of any coding task, and whenever two installed skills could both apply, to pick the one skill that owns the step (gstack, mattpocock-skills, pstack, karpathy guidelines).
---

# Stack router

Four skill collections are installed side by side. Several of them cover the same step in different ways. This skill names one owner for each step, so you run one skill per step instead of two that compete.

## Always on

- Follow `andrej-karpathy-skills:karpathy-guidelines` while writing, reviewing or refactoring code. It stays active underneath whichever skill owns the step: state your assumptions, keep changes as small as possible, and set a check that proves you're done.
- gstack's destructive-command guard runs as a hook. Don't try to work around a block. Tell the user what it stopped and why.

## Who owns each step

| Step | Owner | Don't also run |
|---|---|---|
| A new idea, before any plan exists | gstack `/office-hours` | `grill-me`, `interrogate` |
| Pressure-testing a plan or design that already exists | `mattpocock-skills:grill-me` (with `grill-with-docs` when there are docs) | `/office-hours` |
| Reviewing the plan at product and architecture level | gstack `/autoplan` | `/plan-ceo-review` and `/plan-eng-review` on their own, which `/autoplan` already runs |
| Turning a plan into a spec, then tickets | `mattpocock-skills:to-spec`, then `to-tickets` | |
| Building a change that needs rigor (feature, refactor, perf) | `pstack:poteto-mode` | `mattpocock-skills:implement` |
| Test-first development | `mattpocock-skills:tdd` | `pstack:tdd` |
| A regression test for one bug you already understand | `pstack:tdd` | `mattpocock-skills:tdd` |
| Finding the cause of a bug | `pstack:poteto-mode` (its bug-fix playbook) | `mattpocock-skills:diagnosing-bugs`, unless the user names it |
| Reviewing a diff before it lands | gstack `/review` | `mattpocock-skills:code-review` |
| Adversarial stress test ("tear this apart") | `pstack:interrogate` | |
| Removing AI slop from code or prose | `pstack:unslop` | |
| Testing the running app in a browser | gstack `/qa` | |
| Opening the PR | gstack `/gstack-ship` | `mattpocock-skills:pr` |
| Explaining code or a concept to the user | `mattpocock-skills:teach` | `pstack:teach` |
| A retro on recent work | `mattpocock-skills:retro` | gstack `/retro` |
| Handing off to another session | `mattpocock-skills:handoff` | |

## Rules

1. When the user names a skill, run it, even if the table gives that step to another one.
2. Run one owner per step. If the owner isn't installed, use the skill in its "Don't also run" column and say so in one line.
3. gstack's skills are not prefixed and only exist once `/gstack:gstack-setup` has run. If `/review` or `/office-hours` is missing, tell the user to run that setup first.
4. The usual full loop is `/office-hours` → `/autoplan` → `to-spec` → `poteto-mode` → `/review` → `/qa` → `/gstack-ship`. Skip a step when the task doesn't need it. A one-line fix doesn't need `/office-hours`.
