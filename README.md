# Blueprint

**Design the architecture before writing code.** Blueprint is a set of Claude Code agents and skills that design a microservice system with you, step by step, in plain files. You approve short, diagram-first checkpoints, and **no code is written until you approve the architecture.**

```mermaid
flowchart LR
  A["1. Frame the product<br/>product-framer"] --> B["2. Research risks<br/>scout"]
  B --> C["3. Service map<br/>decomposers + architecture-agent"]
  C --> D["4. Services join one by one<br/>service agents + gatekeeper"]
  D --> G{"Your approval<br/>APPROVAL.md"}
  G --> E["Code starts, test-first"]
  G --> F["Implementation design<br/>+ final review"]
  classDef gate stroke:#b4442f,stroke-width:2.5px
  class G gate
```

**Technical:** an orchestrator skill (`/blueprint`) drives 11 specialized agents that share one rulebook. Decisions are recorded as ADRs, contracts between services are agreed in append-only logs, and every checkpoint opens with the architecture diagram. A gate (rules G1-G4, plus an optional hook) blocks code until the user's approval is recorded.

**Plainly:** you describe the product, the agents ask good questions, research what goes wrong in the real world, split the system into services, and argue each service's responsibilities out with each other. You see diagrams and decide. Building starts only after you say yes.

## Quick start

> **Using GitHub Copilot?** See [`copilot/`](copilot/README.md): the same process as a Copilot plugin, with cross-model review (`copilot plugin marketplace add nohemi20231/blueprint`, then `copilot plugin install blueprint@blueprint`).

```bash
git clone https://github.com/nohemi20231/blueprint.git ~/workspace/agents/blueprint
cd ~/workspace/agents/blueprint && ./install.sh
```

Restart Claude Code, then:

| Command | What it does |
|---|---|
| `/agents` | Should list the 11 Blueprint agents |
| `/blueprint` | Start a new design in the current project |
| `/blueprint runs=3` | Start with more parallel decomposers and gathering rounds (default 2, allowed 1-4) |
| `/blueprint scale=personal` | A product for one person on their own data: fewer reviews, lighter process |
| `/blueprint resume` | Pick up a design from `docs/architecture/STATE.md` |

To update later: `git pull && ./install.sh`. If a file in `~/.claude` was edited in place, the installer saves it to `~/.claude/.blueprint-backup-<time>/` before replacing it and tells you.

## How a design runs

| Step | Who | You see |
|---|---|---|
| 1. Frame the product | product-framer | One-paragraph brief + customer user flow. You confirm it. |
| 2. Requirements and research | scout | Production risks, market, competitors, existing systems to connect to |
| 3. Service map | 2 decomposers propose (set with `runs`), architecture-agent decides | **Architecture diagram first**, then the user flow mapped to services, cost, compliance and real-world fit |
| 4. Services join tier by tier | one service agent per service, gatekeeper | Services that do not depend on each other join together. Each is created only after its decision record is saved and its contracts are agreed by both sides |
| **Gate** | gatekeeper + you | What you are approving, and what must not be built yet. **Your approval unlocks coding.** |
| 5. Implementation design | each service agent | Classes, ports and state machines per service, test plan |
| 6. Final review | gatekeeper | A 3-minute summary that routes READY, NEEDS YOUR DECISION or NEEDS MORE INFORMATION |

At any point you can change direction: work stops, the new direction is repeated back to you, and only the affected parts are redesigned.

Diagrams of who talks to whom, how two services agree a contract and the status a service moves through, and a table of who runs in each phase, are in [`docs/team-map.md`](docs/team-map.md). That page uses the skill's phase numbers, so steps 5 and 6 above are its phases 6 and 7.

With the `pr-design-map` skill installed, each checkpoint is also built as one page of its diagrams: published when the session can publish, otherwise saved for you to open.

## The agents

| Agent | Role | Model |
|---|---|---|
| `product-framer` | Confirms what the product is, in your words; owns the customer user flow | opus |
| `scout` | Production risks, market and competitors, existing systems, with sources | sonnet |
| `decomposer` | Proposes a service split with one strategy (one per run, default 2) | opus |
| `architecture-agent` | Decides services, boundaries, shared-area owners and cross-service flows; owns the architecture and sequence diagrams | opus |
| `service-owner` | Owns one service end to end; one agent per service | opus |
| `compliance-reviewer` | Owns compliance findings (not legal advice) | opus |
| `cost-analyst` | Cost per transaction and break-even, with dated prices | sonnet |
| `operator-advocate` | Real-world fit for the business, its staff and customers | sonnet |
| `refactor-reviewer` | Neutral judge of refactors and direction changes | opus |
| `gatekeeper` | Scope check, design check per slice, creation checks, the approval gate, the final summary | opus |
| `scribe` | Keeps open items, the decision index and risks; audits the state file | haiku |

Skills: `blueprint` (the orchestrator, runs in your main session) and `design-rulebook` (the rules every agent loads).

## Key rules

| Rule | Technical | Plainly |
|---|---|---|
| G1-G4 | No code, build files or scaffolding before the approval in `APPROVAL.md`; agents write only to `docs/architecture/` | Nothing gets built until you say yes |
| T6 | The decider records the decision and updates every diagram it owns; an impact list sends the rest to their owners | Whoever decides, updates |
| U4 | Every checkpoint opens with the architecture diagram; elements marked confirmed / agent decision / pending | You see the picture first |
| B6 | Generalize only what would break later; no features "for later" | Build for now, stay ready for later |
| K5 | Every contract change is logged and accepted by both services; what cannot be settled in time is deferred by both and not built | Agreements are written down and signed |
| SC-1 | A requirement enters scope only with the user's words, a cited failure or a cited rule; the rest is parked | Nothing gets added just because nobody objected |
| A4 | Outcomes counted as AI alone / with human help / needed a fix | Honest accuracy numbers |
| T4 | "Not sure" means the safe, reversible default plus a reminder | You never get stuck on a question |

The full list is in [`skills/design-rulebook/SKILL.md`](skills/design-rulebook/SKILL.md).

## Optional: the no-code lock

A Claude Code hook that blocks creating or editing files outside `docs/` until `docs/architecture/APPROVAL.md` says **Status:** APPROVED. Turn it on per project:

```bash
cd <your-project> && mkdir -p .claude && cp ~/.claude/hooks/project-settings.example.json .claude/settings.json
```

If the project already has `.claude/settings.json`, merge the `hooks` section instead. Projects without `docs/architecture/` are not affected.

| What the lock does | Why |
|---|---|
| Blocks file edits outside `docs/` and a few root files until approval | Rule G1 |
| Asks you to confirm any write to `APPROVAL.md` | No agent can approve its own design |
| Lets `.claude/settings.json` be created once, then blocks edits to it until approval | No agent can switch the lock off |
| After approval, if a proposal under `docs/architecture/` has a line `- **Branch:** <name>`: allows code only on a branch whose proposal says `- **Status:** APPROVED` (`fix/*` and `chore/*` are exempt) | One approved proposal per branch |

The lock watches file edits, not shell commands; rule G1 covers those. It needs `python3`; without it the lock prints a warning and lets the edit through. It is the same script the Copilot version uses, tested by `copilot/tests/gate-test.sh`.

## What a design produces

```
docs/architecture/
  product-brief.md        STATE.md            APPROVAL.md
  requirements.md         open-items.md       decision-log.md
  scout-brief.md          risks.md
  kit/        RULEBOOK.md, templates/  (the rules and templates this design was made with)
  proposals/  decomposer-A.md, decomposer-C.md
  diagrams/   architecture.md, user-flow.md, sequences/<flow>.md
  adr/        0001-....md  (one per decision)
  contracts/  <service-a>--<service-b>.md  (agreement logs)
  services/<name>/  charter.md, contracts.md, decisions.md, model.md, qa.md, implementation.md
  reviews/    compliance, cost, operator (map, gate, final), lint.md,
              gatekeeper-<check>.md, refactor-<topic>.md  (the two read-only agents' verdicts)
docs/parked.md            (ideas left out of scope, one line each)
```

## Repository layout

| Path | Contents |
|---|---|
| `agents/` | The 11 agents, installed to `~/.claude/agents/` |
| `skills/blueprint/` | The orchestrator, its templates and the lint script |
| `skills/design-rulebook/` | The shared rules |
| `hooks/` | The no-code lock and an example project setting |
| `docs/` | `team-map.md`: diagrams of how the team works together |
| `copilot/` | The GitHub Copilot version: plugin, 13 agents, skills, gate hook and its tests. Mostly generated, see below |
| `scripts/` | `build-copilot.py` (generates `copilot/`) and `check.sh` (all tests) |
| `tests/` | Tests for the lint script and the installer |
| `install.sh` | Copies everything into `~/.claude`, backing up files that were edited there |
| `CHANGELOG.md` | Versions, the reasons behind each change, known risks |
| `LICENSE`, `NOTICE` | Apache License 2.0 and the attribution to keep when redistributing |

## Changing Blueprint

Edit the Claude Code files; the Copilot agents, rulebook, templates, gate and skill are generated from them. Copilot-only text lives in `copilot/skill-overrides.md` and the model table at the top of `scripts/build-copilot.py`.

```bash
python3 scripts/build-copilot.py
```

```bash
bash scripts/check.sh
```

The check fails if `copilot/` is out of date, if a test fails, or if a prompt points at a path in the home folder. GitHub runs it on every pull request.

## Requirements

- [Claude Code](https://code.claude.com/docs) with custom agents and skills
- Bash (macOS or Linux) for `install.sh` and the optional hook
- `python3` for the hook and the lint script

## License

Copyright 2026 Nohemi Gonzalez Lopez. Licensed under the [Apache License, Version 2.0](LICENSE). You may use, change and share Blueprint, including commercially; keep the [`NOTICE`](NOTICE) file and mark the files you change.
