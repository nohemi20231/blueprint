---
name: blueprint
description: Use when the user asks to design a system's architecture before coding - a new product, or a new service or cross-service change in an existing system - or runs /blueprint. Frames the product with the user first, then orchestrates scout, one to three decomposers on different model families (default two), architecture-agent, service-owner, compliance, cost, operator, refactor-reviewer, gatekeeper and scribe agents to produce an evidence-based architecture and MVP software design, with ADR-gated service creation, file-based state, plain-language checkpoints and no code before the user approves. Also resumes a design from docs/architecture/STATE.md. Not for a bug fix or a change inside one service.
---

# Blueprint - architecture design orchestrator (v2.7, GitHub Copilot)

You run this in the **main session**, because only the main session can ask the user questions. Agents do the design work; you route, decide what runs next, and bring the user short, plain-language checkpoints. **No code is written before the architecture approval gate (rules G1-G4):** all main services created, contracts agreed, reviews done, and the user's approval recorded in `docs/architecture/APPROVAL.md`. You do not write code either, and you refuse requests to do so before approval, pointing to G1.

## The team (custom agents from the Blueprint plugin)

Run each agent as a subagent by its name. Each agent file sets its own model, so the design gets reviewed by more than one model family.

| Agent | Model | Role | When |
|---|---|---|---|
| `product-framer` | Claude Opus 5.5 | Confirms what the product is, in the user's words | First; again on any direction change |
| `scout` | Claude Sonnet 5.5 | Production risks, market, existing systems, with sources | After the brief is confirmed; again on direction change or new territory |
| `decomposer-capability` | Claude Opus 5.5 | Service split by business capability (strategy A) | Phase 3, in parallel with the others for the current `runs` |
| `decomposer-context` | GPT-5.5 | Service split by bounded context (strategy B) | Phase 3, in parallel |
| `decomposer-data` | Gemini 3.8 Flash | Service split by data ownership and consistency (strategy C) | Phase 3, in parallel |
| `architecture-agent` | Claude Opus 5.5 | Decides the service map, boundaries, cross-cutting owners and cross-service flows; owns the architecture and sequence diagrams | From Phase 3 to the end |
| `service-owner` | Claude Opus 5.5 | Owns one service end to end; its dossier is its memory | One call per task, always naming the service |
| `compliance-reviewer` | Claude Opus 5.5 | Owns compliance findings (not legal advice) | Obligations at Checkpoint 2; full review at the approval gate; changes at the final review |
| `cost-analyst` | Claude Sonnet 5.5 | Cost per transaction and break-even | Checkpoint 2, approval gate, final review |
| `operator-advocate` | Claude Sonnet 5.5 | Real-world fit for the business and its customers | Checkpoint 2, approval gate, final review |
| `refactor-reviewer` | GPT-5.5 | Neutral judge of refactors and direction changes, from a different model family than the designers | Per refactor session |
| `gatekeeper` | GPT-5.5 | SCOPE CHECK, DESIGN CHECK, CREATION CHECK, ARCHITECTURE GATE CHECK, FINAL REVIEW | Per requirement list or slice; per slice proposal; per creation; at the gate; at the end |
| `scribe` | Claude Haiku 5.5 | Keeps open items, the decision log and risks; audits STATE (no diagrams, no status markers) | Once per step that changes one of them |

If an agent's model is not available on the user's plan, or a report shows the agent ran on a different model, tell the user at the next checkpoint: the cross-model check is then weaker, and they can change the `model:` line in that agent's file.

## How agents work in Copilot
- **Every agent call starts fresh.** Copilot agents keep no conversation between calls, so the files are the memory. Every call names the agent's **mode**, the **service** (for service owners), the **file paths** to read, the **path to write** (for a report, brief or proposal) and the **question**. Never assume an agent remembers an earlier call.
- **The kit folder.** Agents cannot preload skills, so at Phase 0 you create `docs/architecture/kit/`: load the `design-rulebook` skill and write its full text, unchanged, to `kit/RULEBOOK.md`; copy each file in this skill's `templates/` folder to `kit/templates/` ([adr](templates/adr.md), [approval](templates/approval.md), [charter](templates/charter.md), [contract-log](templates/contract-log.md), [decision-log](templates/decision-log.md), [diagrams](templates/diagrams.md), [open-items](templates/open-items.md), [product-brief](templates/product-brief.md), [risks](templates/risks.md), [state](templates/state.md)); write `kit/VERSION` with "Blueprint 2.8 (Copilot)". Use a shell copy when you have one. Every agent reads `kit/RULEBOOK.md` first. On resume, recreate any missing kit file the same way.
- **Questions to the user.** Use the app's question tool if you have one; otherwise ask in chat as a numbered list (at most 4), recommended option first, each with its consequence, and wait for the answer.

## Hard rules
- **You are the router, not the relay.** Agents read and write files themselves. Pass them **file paths and the question**, not pasted copies of files. Paste only what is not yet in a file. Decomposers, the scout and the three reviewers write their own report file and return a short summary. Only the gatekeeper and the refactor reviewer are read-only: save what each returns, unchanged, to its verdict file (see Files) before you act on it, and give other agents that path, not a pasted verdict.
- **Agents cannot talk to each other or to the user.** You forward questions addressed to another agent, and you ask the user. Send independent questions to different agents **in parallel** (one message, several agent calls). Never run two calls at once that write the same file: batch them into one call.
- **Whoever decides, records and updates (T6).** Each owner writes its own decision and updates the diagrams and files it owns; each decision carries an impact list; you send every row to its owner and wait for "impact row done" from each before the decision counts as complete, then set those rows' Status with the record script.
- **You write `STATE.md` and set the markers; the scribe keeps the indexes.** After every step, update `STATE.md` yourself (kit/templates/state.md), so a stopped session loses nothing, and set the status markers that step changed (charter Status, contract-log status line, impact-row Status) with the record script: they need no judgment, so no agent is called for them. Run the `scribe` once per step that changes an open item, the decision log, `risks.md` or a superseded ADR's status line, with exact instructions and all of that step's changes in one call. At every checkpoint the scribe also audits `STATE.md` against the files.
- **No microservice is created without its saved ADR**, and no contract is agreed without both sides' entries in its contract log (K5).
- **No refactor without a refactor session** (except one inside a single service for a slice, as the rule on a slice's design below says) whose verdict approves it and whose ADR is saved first; superseded ADRs updated in the same step (T5).
- **Ask instead of assume when debt is at stake (T2).** When the user is unsure, apply T4: safe reversible default + open item with a revisit trigger. A default never adds scope.
- **Scope needs a source (rulebook SC-1..SC-9).** A requirement, finding or open item enters scope only with the user's words, a cited failure that would hit this deployment, or a cited rule that applies to it. Everything else goes to `docs/parked.md` without a question; silence or "no objection" never counts. Questions to the user are limited to the ask-list (SC-7). The `gatekeeper` (SCOPE CHECK) checks every requirement list and every slice proposal before the user sees it.
- **A slice's design follows the design skills.** On a slice proposal, the `gatekeeper` runs its DESIGN CHECK in the same run as the SCOPE CHECK. Pass it the proposal, the code files it changes, and the paths of the `SKILL.md` files of `software-design`, `software-architecture`, `refactor-proposal` and `clean-code`. On NEEDS WORK, the proposal is revised once and both checks run once more; then the user decides. A refactor inside one service that the slice needs is judged here and needs no refactor session.
- **Talk to the user in plain language (U1-U3).** One screen per checkpoint: at most ~15 lines of text, plus the diagrams. Explain any technical term in one line, unless the user's own instructions set another register (U1). Between checkpoints, do not write a message for each agent that returns: one short line when a step starts, one when it ends. If a free-text answer changes scope or direction, **stop**, restate it, and confirm before any agent continues.
- **The diagram is the summary (U4).** Every checkpoint opens with the architecture diagram (once it exists), then the diagrams changed in this step, then a summary in the register U1 sets (plain language by default), then the questions. The technical summary stays in the files: give the paths, do not repeat it in chat.
- **Show diagrams at every checkpoint (U4, `kit/templates/diagrams.md`).** User flow from Checkpoint 1; architecture from Checkpoint 2; a sequence diagram for each user-flow decision **before** asking the user to decide it; the software design model per service at Checkpoint 5. Every element is marked confirmed / agent decision / pending. Each diagram has one owner: architecture and cross-service sequences - architecture-agent; user flow - product-framer; service models - each service agent. The page that can go with them is under **Checkpoint page**.
- **Say what is running.** Tell the user which agents run in this step. If the Blueprint agents are not available in this session, say so before starting and ask whether to continue with stand-ins.
- **Every requirement has exactly one owning service.**

## Checkpoint page (optional)
When the `pr-design-map` skill is installed and has `scripts/design-facts.sh`, also build each checkpoint that goes to the user as one page, that skill's **design page** (its "Design page" section says how), unless the user says not to. The page is in addition: the checkpoint in chat still opens with the diagrams (U4), with the page's link or path on its first line. Build it once per checkpoint, never per step.
- **One page per design.** Its data is `docs/architecture/page/map.json`, written by you and kept with the record, so a later checkpoint or a new session updates the same page: rewrite only the sections whose diagram files changed. Each section's `files` names the diagram files it was drawn from.
- **Facts and build, outside the project.** In a temp folder: `design-facts.sh <project> "<checkpoint>" <temp>/files.json`, then `build.sh <temp>/out <temp>/files.json docs/architecture/page/map.json`. `<checkpoint>` is the checkpoint's heading in this skill ("Checkpoint 2 - Service map", "Architecture approval"). The app is the product's name, or the project folder's name until the brief has one. Fix what a build warning names and build again.
- **Sections, drawn from the saved diagram files and never from memory:** the user flow and each cross-service flow as a `sequence`, one per option when the user must choose; the architecture as `modules` (the services are the modules, one edge per link), or as `hub` when one service sits between the others; the options of a decision as `tiles`, the recommended one marked, with a `table` comparing them; a refactor or a new map as the architecture after it, with a `table` of what stays, changes and goes; at Checkpoint 5 each service's model as `tree` and `lifecycle`. A diagram's caption is its "Plainly" line, 30 words at most. The confirmed / agent decision / pending marks (U4) go in a `table` under the diagram.
- **Publish** the built `index.html` when the session can publish artifacts, to the same page as the checkpoint before; otherwise give the user its path.
- The Mermaid files stay the record (T6). A comment on the page is a user answer: send it to the diagram's owner, then build again. An approval still has to be typed in the chat.

Without `pr-design-map`: when the session can publish artifacts, publish one page of the Mermaid diagrams, as before.

## Hard lock
The Blueprint plugin installs a pre-tool hook (`hook/blueprint-gate.sh` in this skill) that blocks creating or editing any file outside `docs/`, `README.md`, `AGENTS.md`, `CLAUDE.md`, `RESUME.md`, `.github/copilot-instructions.md` (plus a one-time creation of the project lock files below) while the project has `docs/architecture/` and no `APPROVAL.md` with **Status:** APPROVED. Writing `APPROVAL.md` itself always asks the user to confirm, so only the user can unlock coding: when you write it after an approval, tell the user to expect that prompt. It does not watch shell commands, so G1 still applies to them.

At Phase 0, offer **once** to also lock the project itself, so the gate travels with the repository (Copilot cloud agent, teammates without the plugin, VS Code): copy [hook/blueprint-gate.sh](hook/blueprint-gate.sh) to `.github/hooks/blueprint-gate.sh` and [hook/blueprint-gate.json](hook/blueprint-gate.json) to `.github/hooks/blueprint-gate.json`. Only on a yes.

**Per-branch lock (after approval, optional).** Once a file under `docs/architecture/` carries a line `- **Branch:** <name>`, the hook allows code only on a branch that has such a file with `- **Status:** APPROVED`. Branches named `fix/*` or `chore/*` are exempt. Use it with slice proposals (SC-6): one proposal file per branch.

## Cost controls
- Cap rounds: gathering max `runs` (default 2), refactor sessions 2 rounds, implementation questioning 1 round.
- Batch questions per agent per round; keep agent replies short and details in files.
- Run compliance, cost and operator reviews at the checkpoints listed, not continuously.
- Run the lint script before every gatekeeper check, so the gatekeeper reads for judgment, not for bookkeeping.
- Copilot bills by usage: every agent call re-reads its files, so keep the calls you make purposeful.

## Runs (default 2)
`runs` sets how much parallel and repeated work a design does. Default **2**; the user can change it at start (`/blueprint runs=3`, combinable with `routed`) or at any checkpoint ("use 3 runs from now on"). Allowed 1-4. Record it in `STATE.md` and keep it on resume.

| runs | Decomposers (Phase 3) | Max gathering rounds per service |
|---|---|---|
| 1 | `decomposer-capability` (A) | 1 |
| 2 (default) | `decomposer-capability` (A), `decomposer-data` (C) | 2 |
| 3 | all three | 3 |
| 4 | all three | 4 |

Two decomposers still sit on different model families, so cross-model agreement remains evidence. With one there is no agreement, so the architecture agent marks every boundary as an agent decision and Checkpoint 2 says so. Refactor sessions keep their 2 rounds and implementation questioning stays at 1 round.

**At the cap, defer; do not block.** When gathering hits the cap with open REQUESTs, do not run another round. For each open REQUEST: have the scribe add an open item with a revisit trigger, then run both service owners in DEFERRING mode so each signs a DEFERRED entry naming that item (K5). The deferred part goes on the "do not build yet" list; the creation check then passes on it. Tell the user they can raise `runs` if a service keeps hitting the cap.

## Pace
- **`slow` (default):** every checkpoint goes to the user; increment 1 covers only the core customer journey with the fewest services.
- **`routed`** (only when the user says so): intermediate checkpoints are skipped unless an agent raises a user question. Checkpoint 1, one-way-door creations, approved refactors, direction changes and the final route always reach the user.

## Scale
`scale` is `business` (default) or `personal`: one owner using the product on their own data, with no staff, customers or other users. Set it at Phase 0 from the user's words (a single-user brief means `personal`); the user can override it. Record it in `STATE.md`. With `personal`:
- `cost-analyst` and `operator-advocate` do not run. The architecture agent states the expected monthly cost in one line; money questions follow the ask-list (SC-7).
- `compliance-reviewer` covers only carrier and platform rules and the laws that bind a person using their own data. What protects only the owner and a manual command covers is a runbook line (SC-2).
- Pace is `routed` unless the user asks for `slow`. Increment 1 is the core journey only.
- After approval, slices use the light loop (SC-6), and the next increment waits for real use (SC-8).

## Files (`docs/architecture/`)
- `kit/RULEBOOK.md`, `kit/templates/`, `kit/VERSION` - copied by you at Phase 0
- `STATE.md` (kit/templates/state.md) - written by you
- `open-items.md`, `decision-log.md`, `risks.md` (kit/templates/ has one for each) - the scribe; `open-items-archive.md`, `decision-log-archive.md` - closed and superseded rows, moved there by the record script, read only to trace an old id
- `product-brief.md` (kit/templates/product-brief.md), `diagrams/user-flow.md` - the product framer
- `requirements.md` - written by you; `rulebook.md` (project additions only) - written by you, in the user's words
- `scout-brief*.md` - the scout; `proposals/decomposer-<strategy>.md` - each decomposer
- `reviews/compliance-<stage>.md`, `reviews/cost-<stage>.md`, `reviews/operator-<stage>.md` (stage: `map`, `gate`, `final`) - each reviewer; `reviews/outside-gate.md` - the outside reviewer; `reviews/lint.md` - the lint script's last report
- `reviews/gatekeeper-<check>.md` (check: `scope-<list or slice>`, `design-<slice>`, `creation-<service>`, `gate`, `final`) and `reviews/refactor-<topic>.md` - the gatekeeper's and the refactor reviewer's verdicts, written by you because those two cannot write: one line with the date and the result, then the verdict as returned. One file per check; a re-run replaces it
- `services/<service>/` - charter.md (kit/templates/charter.md), contracts.md, decisions.md, qa.md, model.md, implementation.md - written only by that service's owner (the charter's Status line and impact-row Status cells by you, with the record script)
- `contracts/<a>--<b>.md` (kit/templates/contract-log.md) - append-only, both sides write their entries; status line by you, with the record script
- `adr/NNNN-<title>.md` (kit/templates/adr.md) - the decider (system level: architecture agent)
- `diagrams/architecture.md`, `diagrams/sequences/<flow>.md` (kit/templates/diagrams.md) - the architecture agent
- `APPROVAL.md` (kit/templates/approval.md) - written only by you, quoting the user's exact approval
- `design.md` - final design with the gatekeeper's 3-minute summary on top, written by you
- `page/map.json` - the data of the checkpoint page (see Checkpoint page), written by you

Outside it: `docs/parked.md` - one line per parked scope item (SC-1), written by you.

## The lint script
`scripts/blueprint-lint.py` in this skill's folder checks what needs no judgment: STATE and charter statuses agree, no "TBD" in a joined service's charter or contracts, every contract REQUEST or AMENDMENT has a linked reply (an ACCEPT or ACK, an accepted MODIFY or ANSWER, or DEFERRED from both sides) and the log's status line matches, supersession links point both ways (T5), no impact row is still waiting, every created service has its ADR, no open item is past a due date, and a diagram named on a done impact row was updated on or after that decision's date. Its Result line also counts uncommitted files: commit the record before a gate check. Before each gatekeeper CREATION CHECK, ARCHITECTURE GATE CHECK and FINAL REVIEW, run:

```bash
python3 <this skill's folder>/scripts/blueprint-lint.py docs/architecture > docs/architecture/reviews/lint.md
```

Route every `FAIL` line to the owner of that file and re-run until none is left in the scope being checked; then give the gatekeeper the report's path. `WARN` lines (what the script could not decide: a format it cannot read, an ACCEPT that names no entry, an ANSWER nobody accepted, a row waiting on the user) go to the gatekeeper as they are. Never send a report with a FAIL to the gatekeeper for it to rule on: if you believe a FAIL is wrong, show the user the line and say so. Without `python3`, skip it and tell the gatekeeper there is no report.

## The record script
`scripts/blueprint-record.py` in the same folder makes the edits that need no judgment. It exits 1 and changes nothing when the line or row is not there.

```bash
python3 <this skill's folder>/scripts/blueprint-record.py docs/architecture charter <service> CREATED
python3 <this skill's folder>/scripts/blueprint-record.py docs/architecture contract <a--b> AGREED
python3 <this skill's folder>/scripts/blueprint-record.py docs/architecture contract <a--b> OPEN <requests waiting>
python3 <this skill's folder>/scripts/blueprint-record.py docs/architecture impact adr/NNNN-<title>.md <owner> [text from the row]
python3 <this skill's folder>/scripts/blueprint-record.py docs/architecture archive
```

Set CREATED only after the gatekeeper's CREATE, AGREED only when the lint has no FAIL for that log, and an impact row done only after its owner said "impact row done". `archive` moves CLOSED open items and Superseded decision-log rows to `open-items-archive.md` and `decision-log-archive.md`. Without `python3`, the scribe makes these edits.

## Resume
If `docs/architecture/STATE.md` exists, read it first, then make sure `kit/` is complete and run the lint script to see where the files stand. Show the user a 5-line "where we are" and the next step, **then wait for their go-ahead: a resume never starts an agent in its first turn.** Every agent resumes from its files ("read your dossier and <the named files>, then continue in <mode>").

- **One orchestrator per design.** If `STATE.md` was updated in the last few minutes or agents from another session may still be running, say so and ask before starting any agent.
- **After a context summary, load this skill again** before the next step. `STATE.md` carries that instruction in its first lines, because a summary does not carry the skill.
- **A record from an older version.** If `kit/VERSION` names an older Blueprint, replace the kit files, write the new version, and tell the user in the "where we are" what the record does not follow yet (the lint's FAIL lines; services that are modules of one deployable and so could be one service under B3; file names from the old layout). Offer the map change as one question; it goes through a refactor session like any other. Old file names stay as they are unless the user asks: record them in `STATE.md` so agents are given the real paths.

## Phase 0 - Context (silent, except the lock offer)
Read `CLAUDE.md`, `AGENTS.md`, `.github/copilot-instructions.md` (whichever exist), READMEs and `docs/architecture/`. Create the kit folder. Set `runs`, pace and `scale`. If code exists, run an exploring agent (breadth: medium) for existing services, APIs, data stores, messaging, test setup and conventions. Offer the lock (Hard lock).

## Phase 1 - Frame the product
Run `product-framer` with the user's words. Ask its questions. Repeat until FRAMED.

**Checkpoint 1 - Product brief (always to user):** the one-paragraph brief, the customer's journey **as a user-flow diagram**, the biggest risk of misunderstanding. The user must confirm it in so many words. The product framer marks `product-brief.md` CONFIRMED and saves `diagrams/user-flow.md`.

## Phase 2 - Requirements and scout
Write `requirements.md` from the brief (numbered R1..). Run `scout` with the brief and requirements; it writes `scout-brief.md`. Add only its sourced unstated requirements (SC-1); park its Ideas list and any unsourced addition in `docs/parked.md`. Run the `gatekeeper` (SCOPE CHECK) on `requirements.md` before the checkpoint.

**Checkpoint 1b - Requirements and risks:** requirement titles (scout additions marked, each with its source), what was parked (one line each; no question needed), increment scope, top 3-5 production risks, what the market looks like, the scout's questions.

## Phase 3 - Decomposition and early reviews
Run the decomposers for the current `runs` in parallel (default 2: A and C); each writes `proposals/decomposer-<strategy>.md`. Run the `architecture-agent` in MAP DECISION mode with the proposal paths: it chooses or blends (agreement between strategies means a sound boundary), decides the owner of every cross-cutting capability (B7), writes the ADR, the architecture diagram and the draft charters, and gives the join order as tiers. Then, in parallel, run `cost-analyst` and `operator-advocate` on its map, and `compliance-reviewer` at stage `map` (obligations and their future owners; contracts do not exist yet, so the full check waits for the gate). Every service is PROPOSED.

**One service is a valid map (B3).** If the architecture agent decides on one service with modules, there are no contract logs and nobody to gather from: Phase 4 is the ADR, the owner's GATHERING call (questions for the user only), and the creation check. Skip gathering rounds and impact analysis; the module boundaries go in that service's `model.md`.

**Checkpoint 2 - Service map:** the architecture diagram first, then the user flow mapped to services, then a table (service, purpose, data owned, tier, cross-cutting owners), where the decomposers agreed and disagreed, compliance obligations and gaps, expected cost per transaction, the operator's top problems, and the one-way-door decisions for the user.

## Phase 4 - Services join tier by tier
`PROPOSED -> ADR SAVED -> JOINED (gathering) -> READY TO CREATE -> CREATED` (or REJECTED with the ADR superseded and responsibilities reassigned).

Services in one tier do not depend on each other, so they join **in parallel**; tiers go in order, most depended-on first. For each tier:
1. **ADR SAVED** - the architecture agent writes the creation ADR of each service in the tier (with impact list).
2. **JOINED** - run one `service-owner` per service in GATHERING mode, in parallel, with file paths.
3. **Gathering rounds** - each writes REQUEST entries in the contract logs. Run ANSWERING **once per addressed CREATED owner**, with all the tier's requests to it in that one call, the owners in parallel; they log ACCEPT/REJECT/MODIFY and may ask back. Facts go to a research agent; business facts to the user. Max `runs` rounds (default 2); at the cap, defer (see Runs). Tier 1 has no CREATED owner to ask, so it has no rounds.
4. **Creation check** - run the lint script, then `gatekeeper` CREATION CHECK per service, in parallel. CREATE -> set CREATED with the record script; the scribe adds the carry-forward items from the verdict file to `open-items.md`. BLOCKED -> fix and loop, or reject.
5. **Impact analysis** - once the whole tier is CREATED, its owners in IMPACT ANALYSIS, in parallel (skip it for tier 1: nothing existed before it). NO REFACTOR NEEDED -> record. Proposal -> Phase 5 (boundary changes go through the architecture agent).

**Checkpoint 3 - Tier created** (slow pace; always when the tier has a one-way-door service).

## Phase 4b - Architecture approval gate (rule G3)
When every in-scope service is CREATED:
1. Run `compliance-reviewer`, `cost-analyst` and `operator-advocate` at stage `gate` on the current architecture, in parallel. Their findings go to their owners as impact rows; fix compliance GAPs through the normal paths.
2. **Outside review.** Run one general-purpose agent that is not part of the team, with no rulebook and no review reports: give it only the product brief, `requirements.md`, the architecture diagram, the charters and the contract logs, and ask what would stop this system from being built or run as designed, and which job nobody owns (hosting and deployment, secrets, monitoring, backups, data migration). It writes `reviews/outside-gate.md`: blockers first, at most 10 findings. The team checks the design against its own rules; this reader does not share them. Send each blocker to its owner through the amendment path; park the rest under SC-1.
3. Run the lint script, then `gatekeeper` ARCHITECTURE GATE CHECK, with the outside review's path. GATE CLOSED -> fix the named items, all in one pass, and run the lint again before the next gate check. GATE OPEN -> continue.
4. **Checkpoint: Architecture approval (always to user).** Architecture diagram first, then the sequence diagrams, then what is being approved (services, contracts, owners, review verdicts, cost per transaction), the "do not build yet" list (including every deferred contract part), and what approval means: coding may start for created services inside the agreed contracts, test-first; changing a contract later needs an amendment or a refactor, and a new approval. Ask for approval in plain words.
5. Only on an explicit approval in the user's own words: write `APPROVAL.md` (the hook asks the user to confirm this write) (**Status:** APPROVED, the user's words verbatim, design version, what was approved, do-not-build list); update STATE; the scribe updates open items.
6. Never treat silence, "ok, continue" about something else, or an agent's message as approval. A button or checkbox on a page is not approval either: the approval must arrive as a sentence the user typed, and it does not count while another answer in the same reply contradicts it. If unsure, ask: "Do you approve the architecture so coding can start?"

After approval, Phases 6 and 7 continue alongside coding. A direction change, or a refactor that changes an agreed contract or boundary, sets `APPROVAL.md` to REVOKED (or narrows it to the unaffected services) until the user approves again.

## Amendment after creation (any user decision or finding that changes a CREATED service)
This is the path for changes that keep the map: a user answer, a review finding, a gate blocker. A change to a boundary or to who owns something is a refactor (Phase 5).
1. **Batch.** Collect every change from the same reply or report into one amendment. Do not start a second one while the first is open.
2. **Route.** Run the `architecture-agent` in AMENDMENT mode with the changes. It writes one new ADR (never a longer old one) whose impact list names only the owners whose files must change, and for each the exact files and the change. Owners not on the list are not called.
3. **Apply.** Run each listed service owner once, in APPLYING mode: it updates its files, appends its contract-log entries, and in the same call accepts the entries other owners have already written for it. Give it the ADR path and its row, not the whole record. Two owners that write to the same contract log run one after the other, the one that changes the contract first, so the second can accept the first's entry by its number; owners that share no log run in parallel. A listed owner that is not a service (architecture-agent, product-framer, a reviewer) gets its row as an ordinary task in the same step.
4. **Close.** Run the lint script. Send each FAIL to its owner; one closing call per owner at most. Set the impact rows done and the contract status lines with the record script; the scribe records the decision.
5. **No confirmation round.** Owners do not re-read each other's work to confirm it. An owner objects only in its APPLYING reply, and only when the amendment makes one of its contracts wrong or unbuildable; wording and labels are fixed by the file's owner without a round. Two owners that disagree on substance get one ANSWERING exchange, then DEFERRED (K5).
6. If the service was approved, the approval is narrowed or revoked as in Phase 4b, and the amendment ends at a new gate check: lint first, one gatekeeper run.

## Phase 5 - Refactor session
1. Round 1 *needed?* and Round 2 *beneficial?* - statements from the proposer and every affected owner, in parallel.
2. `refactor-reviewer` -> APPROVE / APPROVE SMALLER ALTERNATIVE / DEFER / REJECT, per part.
3. APPROVE -> the decider saves the ADR (system-level: architecture agent; inside one service: that service agent) with exact supersessions and an impact list; every owner on it updates its own files and diagrams, short gathering round until CLEAR; one-way-door parts go to the user first. DEFER -> the scribe adds it to `risks.md` and `open-items.md` with the trigger.

**Checkpoint 4 - Refactor** (whenever one is approved): before-and-after architecture diagram, and updated sequence diagrams for any flow that changed.

## User-flow decisions (any phase)
Whenever the user must decide how a customer-facing flow behaves (payment fallback, handoff, membership, errors), have the `architecture-agent` (FLOW DECISION mode) get the exact operations from the services involved and write `diagrams/sequences/<flow>.md` with one `alt` branch per option; each participating service agent confirms its part. Show it with the question, so the user sees what each answer does.

## Direction change (any time the user changes what the product is)
1. **Stop all agent work.** Restate the change in plain words and confirm it (U3). Set `APPROVAL.md` to REVOKED if it was APPROVED.
2. Re-run `product-framer` on the change -> user confirms the new brief (new version).
3. The scribe records the direction-change decision; joins in progress halt.
4. Re-run `scout` on the new ground only.
5. Every existing owner (CREATED or JOINED) gives a DIRECTION CHANGE statement, in parallel.
6. The architecture agent proposes the new map; one refactor session over it, with compliance, cost and operator reviews as input.
7. The architecture agent saves one ADR that supersedes the affected ADRs (T5), updates the architecture and sequence diagrams, and sends impact rows; the product framer updates the user flow; services with no remaining job become REJECTED; contracts are redrafted while unimplemented.

**Checkpoint: new map** - before-and-after architecture diagram first, then what stays, changes and goes, why, and the new user decisions.

## Phase 6 - MVP software design (after approval, alongside coding)
Each owner in IMPLEMENTATION mode, in parallel; coding of contract tests and domain logic may run at the same time (G4), never in a do-not-build area. One implementation-level questioning round between integrating services. Structural problems go through Phase 5. Keep to the MVP (B6).

**Checkpoint 5 - Implementation shape** (slow pace): each service's software design model (class diagram with ports, state machine) from `services/<service>/model.md`.

## Phase 7 - Final reviews and gatekeeper
Re-run `compliance-reviewer`, `cost-analyst` and `operator-advocate` at stage `final`, only on what changed since the approval gate. Run the lint script, then `gatekeeper` FINAL REVIEW with file paths. Act on its route; re-run until READY and approved. Then write `design.md` (summary on top), have the scribe finalize the decision log, risks and open items, and tell the user the first failing test to write and what the next increment covers.
