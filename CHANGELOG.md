# Changelog

Each version came from a lesson in a real design session.

## 2.8.1 - Design check
One agent and skill text; the kit is unchanged, so a record made with 2.8 needs nothing.

| Change | Why |
|---|---|
| The gatekeeper has a fifth check, DESIGN CHECK, run with the SCOPE CHECK on a slice proposal. It reads the `software-design`, `software-architecture`, `refactor-proposal` and `clean-code` skills and answers SOUND or NEEDS WORK, each finding with the rule it breaks | Only the author judged how a slice was designed: the scope check asks where an item comes from, and the QA compares the code with the approved design. A class name nobody but its author understood passed both and was caught by the owner |
| The scope check keeps a refactor that a sourced item needs, by a named rule of a design skill; over the slice cap it becomes its own slice, never a parked item. Inside one service it needs no refactor session | Such a refactor has no source of its own, so the scope check would have cut what the design check asks for |
| Diff size counts for nothing in that check | A small diff is often one more branch, which `refactor-proposal` and `clean-code` rule out |

Not verified in a real design yet.

## 2.8 - Rulebook agrees with the coding skills
The kit's `RULEBOOK.md` and one template change, so a record made with 2.7 gets the new kit on resume (its `kit/VERSION` names the older Blueprint). Two agents follow the new T3.

| Change | Why |
|---|---|
| I2: an interface needs several implementations that exist now, in code or required by the current change; "realistically planned", the within-a-year question and the vendor-replacement question are gone. A strategy or handler that replaces a conditional counts as several implementations; one implementation with no boundary to protect is not justified | B6 forbids ports for a future use with no second instance, and the `software-design` interface rubric says the same; the old item 1 allowed them. A port is justified by keeping the domain independent (item 2), not by how likely a replacement is |
| T3: a refactor needs a concrete new ask the design cannot take cheaply, or a rule broken in the code or design the change touches; clean-up of code a change already touches needs no refactor session. `refactor-reviewer` and `service-owner` check the new T3 | The `refactor-proposal` skill justifies a refactor by an ask; T3 allowed any measurable debt |
| SC-6: every PR gets its design map; the full process adds agents, an ADR, contract logs and decision-log rows | The `pr-design-map` skill puts a map on every PR; SC-6 kept it for the full process only |
| U1, U4 and the checkpoint rule: the user's own instructions (`CLAUDE.md`, `AGENTS.md` or `.github/copilot-instructions.md`) set the register; plain language stays the default | A user whose instructions ask for a technical register got plain-language checkpoints |
| Also in the new kit, merged since 2.7.2 without a version: SC-1 counts a cited page only once it was read, and `templates/open-items.md` has a `Closes when` column | A 2.7 record never received them, because the kit version did not change |

Not verified in a real design yet.

## 2.7.2 - Verdict files
Skill text only; the kit and the agents are unchanged, so a record made with 2.7 needs nothing.

| Change | Why |
|---|---|
| The gatekeeper's and the refactor reviewer's verdicts each have a file, `reviews/gatekeeper-<check>.md` and `reviews/refactor-<topic>.md`. The orchestrator writes it, unchanged, before it acts on the verdict | Both agents are read-only, and the skill said "you save what they return" without a path: one gate verdict was saved under a name the orchestrator made up, and a verdict that is only in the chat does not survive a resume |
| The scribe reads a creation check's carry-forward items from the verdict file | The orchestrator is the router, not the relay: other agents get the path, not a pasted verdict |

Not verified in a real design yet.

## 2.7.1 - Checkpoint page
Skill text only; the kit and the agents are unchanged, so a record made with 2.7 needs nothing.

| Change | Why |
|---|---|
| With the `pr-design-map` skill installed, each checkpoint is also built as one page, that skill's design page: flows as `sequence`, the architecture as `modules` or `hub`, the options of a decision as `tiles` with a comparison `table`, a caption under every diagram | The skill said to publish "one diagrams page" and gave no rule for what it shows or how it looks, so every page came out different |
| The page's data is `docs/architecture/page/map.json`; the page itself is built outside the project, published when the session can publish and otherwise saved for the user to open | The data is small and has to survive a new session; the built page is large, and a record every agent call pays for should not hold it |
| Without `pr-design-map` nothing changes: a session that can publish still publishes one page of the Mermaid diagrams | The page is an addition, not a new requirement |

Not verified in a real design yet.

## 2.7 - Lessons from two approval gates
Each row comes from mining the sessions of a real design at its approval gate, before and after 2.6.

| Change | Why |
|---|---|
| The lint reads real contract logs: compound types (`ACCEPT (#3)`, `OFFER + REQUEST`), `#n` references in the Type and Subject cells, ranges, `ACK` and accepted `ANSWER` replies, counter-amendments, `20a` entry numbers, and notes on a charter's ADRs line. A reply counts only from the other service and a REJECT never accepts. 37 tests, up from 14 | On three real records it reported 79, 31 and 5 FAILs, nearly all from the parser; the gatekeeper had to rule them out by hand and the gate opened with 79 FAILs |
| The lint also fails an open item past its due date and a diagram older than a done impact row that names it, and counts uncommitted files | Three gate checks in a row closed on stale text and due dates, not on design |
| The orchestrator may not hand the gatekeeper a report with a FAIL; the gatekeeper reports every failing item in one run | Six gate runs were needed to open one gate |
| `blueprint-record.py` sets charter, contract-log and impact-row status and archives closed rows (36 tests). The scribe keeps only the indexes | One scribe call made 87 edits at 309K tokens of context, and most tool errors were its failed text matches |
| Amendment path: one new ADR per batch of changes, routed by its impact list to the affected owners only; one APPLYING call per owner; no confirmation round | One batch of user answers after creation started 41 service-owner agents in four waves and cost about $200 |
| `archive` moves CLOSED open items and Superseded decisions out of the main files; one decision per ADR, no amendment sections; agents are given exact files | `open-items.md` had grown to 102 KB and one ADR to 138 KB, so a one-entry acknowledgement cost 105K tokens |
| Outside review before the gate check: one general-purpose agent with no rulebook writes `reviews/outside-gate.md` | An independent reviewer found 3 blockers after the team's own reviews had passed, including that nobody owned the runtime platform |
| Resume shows where the design stands and waits; one orchestrator per design; `STATE.md` tells the orchestrator to load the skill again after a context summary | A resume started agents in its first turn and a second session repeated it, leaving two agents running; after two summaries one session ran without the skill loaded |
| A record from an older version: the kit is replaced, and the user is told what it does not follow yet | A 2.5 record resumed under 2.6 kept ten modules of one deployable as ten services |
| Approval must be a sentence the user typed; a button is not approval | An approval page accepted a click with an empty box next to an answer that contradicted it |
| One line per step between checkpoints, not one message per agent return | 56 messages were written with nobody reading |

Not verified in a real design yet: Phases 0-3 under 2.6 or 2.7 (tiers, DEFERRED entries, `scale`, the one-service map), and the amendment path.

## 2.6 - Scope rules, one tested gate, tiers, one source for both versions
| Change | Why |
|---|---|
| Scope rules SC-1..SC-9, the `scale` setting (`business` or `personal`), the gatekeeper's SCOPE CHECK and `docs/parked.md` | These were in use in `~/.claude` but never committed; the next `./install.sh` would have deleted them |
| `install.sh` backs up any installed file that differs before replacing it | Same reason: an edit made in `~/.claude` must not be lost silently |
| One gate script for Claude Code and Copilot (`hooks/no-code-before-approval.sh`, in Python, 42 tests). Writing `APPROVAL.md` asks the user; `.claude/settings.json` can be created once and not edited before approval; the rest of `.claude/` counts as code | The old Claude hook let any agent approve its own design or switch the hook off, and without `python3` its fallback let everything through on macOS |
| Per-branch lock: once a proposal names its branch, code needs an approved proposal for the current branch | In use in `~/.claude`, now in the shared gate with tests |
| DEFERRED contract entries (K5): at the round cap both sides sign a deferral that names an open item; the part is "do not build yet" | The round cap sent open requests to `open-items.md`, and the gatekeeper then blocked the service on them every time |
| Services join tier by tier; services in one tier join in parallel, one ANSWERING call per existing owner per round, tier 1 skips gathering, impact analysis once per tier | Joining one service at a time was the slowest and most expensive part of a design |
| One service with modules is a valid result (B3); the contract steps are skipped | The process assumed several services |
| Decomposers, scout and reviewers write their own files (`proposals/`, `scout-brief.md`, `reviews/`) and return a short summary | The orchestrator was pasting their reports around, and decomposer proposals were lost on resume |
| Agents work from their files in Claude Code too; `STATE.md` no longer stores agent IDs | An agent ID from an earlier session cannot be continued |
| The orchestrator writes `STATE.md`; the scribe sets status markers (charter, contract log, ADR, impact rows), keeps open items, the decision log and `risks.md`, and audits STATE | Nobody was assigned the charter status or impact-row status; a scribe call per step added a window where STATE was stale |
| Lint script (`skills/blueprint/scripts/blueprint-lint.py`, 14 tests) runs before every gatekeeper check | Status agreement, replies to requests and supersession links need no judgment; the gatekeeper now reads for what does |
| Compliance at Checkpoint 2 lists obligations only; the full check runs at the approval gate | There are no contracts or data flows to check at the service map |
| Rules and templates are copied to `docs/architecture/kit/` in both versions; no prompt points at `~/.claude` | Home-folder paths broke project and plugin installs |
| `copilot/` agents, rulebook, templates, gate and skill are generated by `scripts/build-copilot.py`; `scripts/check.sh` and CI fail when they are stale | The two versions had already drifted |
| Templates for `decision-log.md` and `risks.md`; the ADR template has the impact list and a Supersedes line; `STATE.md` records runs and scale | These files had no template or no owner |
| Gatekeeper checks are called by name, not "Job 1-4"; checkpoints show the diagram and a plain summary, the technical summary stays in the files | The job numbers were out of order; a checkpoint could not fit on one screen |
| The skill description is narrower and has an argument hint | It could start an 11-agent design for any change to a service |

Not done: packaging the Claude Code version as a plugin. It could not be tested here, so `install.sh` stays.

## 2.5 - Runs setting, default 2
- New `runs` setting (1-4, default 2) sets how many decomposers run in parallel and the maximum gathering rounds per service. Set it with `/blueprint runs=3` or at any checkpoint; it is saved in `STATE.md`.
- Default is now 2 decomposers (A business capability and C data ownership; in Copilot, Claude and Gemini) and 2 gathering rounds, down from 3 and 4. Open requests at the cap go to `open-items.md` instead of another round.
- *Why:* designs ran too long; the user wanted faster runs with fewer checks, and the number adjustable per design.

## 2.4 - GitHub Copilot version
- New `copilot/` plugin for the GitHub Copilot app and CLI: the `/blueprint` orchestrator, the rulebook, 13 agents and the no-code gate. The repo is also a plugin marketplace (`.github/plugin/marketplace.json`).
- Cross-model review: the gatekeeper and refactor reviewer run on GPT, and the three decomposers run on Claude, GPT and Gemini.
- The orchestrator copies the rulebook and templates into `docs/architecture/kit/`, because Copilot agents cannot preload skills.
- Agents start fresh on every call and work from their files, because Copilot agents cannot be resumed.
- The gate script is written for the hook input of Copilot (app, CLI, cloud agent), VS Code and Claude Code, with tests on sample payloads. Writing `APPROVAL.md` asks the user to confirm, so no agent can approve its own design; symlinks and edits to the project lock are blocked.
- *Why:* the team uses Copilot, and a reviewer from a different model family catches what same-family reviewers miss.

## 2.3 - No code before approval
- Rules G1-G4: no code, build files or scaffolding before the user approves the architecture; agents write only to `docs/architecture/`.
- Architecture approval gate after the main services are created (gatekeeper Job 3). Cost, compliance and operator reviews run before it.
- The user's approval is saved word for word in `APPROVAL.md`, with a "do not build yet" list. A direction change revokes it.
- Optional hook `no-code-before-approval.sh` that blocks file edits outside `docs/` until approval.
- *Why:* the rule existed only in the orchestrator, agents could write anywhere, and approval was never recorded.

## 2.2 - Whoever decides, updates
- New `architecture-agent`: owns the service map, boundaries, shared-area owners and cross-service flows, plus the architecture and sequence diagrams.
- Rule T6: the decider records and updates its own diagrams; an impact list sends the rest to their owners; the gatekeeper checks every row is done.
- Rule B7: every shared area (users and login, roles, payments, notifications) has one owning agent.
- Checkpoints open with the architecture diagram. The scribe only indexes.
- Renamed the orchestrator to `/blueprint`.
- *Why:* the user wanted decision owners to keep their diagrams current and one agent owning architecture decisions.

## 2.1 - Diagrams
- Rule U4: user flow, architecture, a sequence diagram per user-flow decision and a software design model per service, each marked confirmed / agent decision / pending.
- *Why:* no diagram of the current design existed, and the one saved was out of date.

## 2.0 - Lessons from the first session
| Change | Why |
|---|---|
| Product framing first | The product was redefined three times after design had started |
| Direction-change procedure | Changes were handled ad hoc and caused rework |
| STATE.md, open-items.md, contract logs, scribe | Agreements were lost when the session disconnected |
| Agents read and write files themselves; parallel answers | The main session relaying everything was the bottleneck |
| compliance-reviewer, cost-analyst, operator-advocate | Compliance, economics and real-world fit had no owner |
| Scout covers market, competitors and existing systems | That research proved decisive |
| Rules B6, K4, K5, O4, A4, A5, T4, T5, U1-U3 | Speculative features, unknown values, secrets in events, hidden human help, "not sure" answers, mixed-up record numbers, jargon |

## 1.0 - First version
Orchestrator skill with scout, decomposer, service-owner, refactor-reviewer and gatekeeper agents; ADR-gated service creation; one service joins at a time.

## Known risks and mitigations
| Risk | Mitigation |
|---|---|
| More agents means more cost per design | Reviews only at checkpoints; round caps; smaller models for scout, cost, operator, scribe |
| Reviewers can disagree (cost vs compliance) | They report at checkpoints; the user decides; the refactor-reviewer weighs them |
| The main session still routes questions | Agents read and write files directly; independent questions go out in parallel |
| The architecture agent can become a bottleneck | It decides only system-level questions; service internals stay with service agents |
| Coding starts before internal designs are final | Contracts frozen at approval; test-first; "do not build yet" areas blocked; contract changes need re-approval |
| The hook blocks a legitimate non-code file | Allowed paths are listed in the script |
| Parallel joins write the same file at once | Services in one tier do not depend on each other; each existing owner gets one ANSWERING call per round |
| A deferred contract part gets built anyway | Both sides mark it "do not build yet"; it is listed at the approval checkpoint; the final review checks nothing was built on it |
| The lint script misreads a hand-edited file | It reports WARN instead of guessing, and the gatekeeper checks that item itself |
| A generated Copilot file is edited by hand | `scripts/check.sh` and CI fail until the source is edited instead |
| Diagrams or STATE drift from reality | Owners update in the same step; the scribe reports inconsistencies; the gatekeeper cross-checks |
| compliance-reviewer sounds like legal advice | Labelled not legal advice; high-stakes items marked "confirm with counsel" |
| Prices and the operator view are estimates | Prices sourced and dated; operator points split into evidence and assumptions to validate |
