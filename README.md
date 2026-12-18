# skill-stack

One Claude Code marketplace that installs four agent-skill collections together, plus a small router skill that decides which one handles each step.

| Plugin | Source | What it adds |
|---|---|---|
| `stack-router` | this repo | Names one owner per step where the collections overlap |
| `andrej-karpathy-skills` | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | Always-on coding guidelines from Karpathy's notes on LLM coding pitfalls |
| `mattpocock-skills` | [mattpocock/skills](https://github.com/mattpocock/skills) | Grilling, spec and ticket flows, TDD, domain modelling |
| `pstack` | [cursor/plugins › pstack](https://github.com/cursor/plugins/tree/main/pstack) | `poteto-mode` rigorous workflows, interrogate, unslop, principles |
| `gstack` | [garrytan/gstack](https://github.com/garrytan/gstack) | `/office-hours`, `/autoplan`, `/review`, `/qa`, `/gstack-ship`, destructive-command guard |

Nothing is copied from the upstream repos. Each plugin is fetched from its own source, so updates come straight from the authors.

## Install

In Claude Code:

```
/plugin marketplace add sammy6g-lang/skill-stack
/plugin install stack-router@skill-stack
/plugin install andrej-karpathy-skills@skill-stack
/plugin install mattpocock-skills@skill-stack
/plugin install pstack@skill-stack
/plugin install gstack@skill-stack
```

Then, once each:

1. `/gstack:gstack-setup` clones gstack and builds its tools. This needs Git and [Bun](https://bun.sh). It adds gstack's Core-10 skills (unprefixed, such as `/review`) and its guard hook.
2. `/pstack:setup-pstack` picks pstack's models and reasoning budget.
3. `/mattpocock-skills:setup-matt-pocock-skills`, run once in each repo where you use Matt's skills.

The repo is private, so Claude Code needs GitHub access to it (`gh auth login`, or a `GITHUB_TOKEN` for background updates).

## How the overlaps are settled

`stack-router` gives one owner to each step. See [the routing table](plugins/stack-router/skills/stack-router/SKILL.md). In short:

- **Idea:** gstack `/office-hours`. **Existing plan:** Matt's `grill-me`.
- **Spec and tickets:** Matt's `to-spec` and `to-tickets`.
- **Build and debug:** pstack `poteto-mode`.
- **TDD:** Matt's `tdd`, or pstack's `tdd` for a single regression test.
- **Review:** gstack `/review`. **Adversarial test:** pstack `interrogate`.
- **QA and PR:** gstack `/qa` and `/gstack-ship`.
- **Always on:** Karpathy guidelines.

If you type a skill by name, that skill runs, whatever the table says.

## Credits

All four upstream collections are MIT-licensed and belong to their authors: Garry Tan (gstack), Matt Pocock (skills), Lauren Tan / poteto at Cursor (pstack), and forrestchang (andrej-karpathy-skills, based on Andrej Karpathy's observations). This repo only references them.
