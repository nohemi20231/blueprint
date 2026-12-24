# How the Blueprint team works together

The agents never talk to each other or to you. The orchestrator hands out every task, and what the team knows lives in files: `docs/architecture/` and `docs/parked.md`.

## Who talks to whom

```mermaid
flowchart TB
  you(["You"])
  orch["Blueprint orchestrator<br/>main session, hands out every task"]
  you -- "answers, approval" --> orch
  orch -- "checkpoints, questions" --> you

  subgraph frame["Frame"]
    pf["product-framer"]
    sc["scout"]
  end
  subgraph design["Design"]
    dc["decomposer, 1 to 3"]
    aa["architecture-agent"]
    so["service-owner<br/>one per service"]
  end
  subgraph review["Review"]
    cr["compliance-reviewer"]
    ca["cost-analyst"]
    oa["operator-advocate"]
    ov["outside reviewer<br/>not on the team"]
  end
  subgraph judges["Judges, read-only"]
    gk["gatekeeper"]
    rr["refactor-reviewer"]
  end
  subgraph record["Record"]
    sb["scribe"]
  end
  subgraph scripts["Scripts, not agents"]
    ls["lint script<br/>reads only"]
    rs["record script<br/>sets status markers, archives closed rows"]
  end

  orch <-->|"task, summary"| frame
  orch <-->|"task, summary"| design
  orch <-->|"task, summary"| review
  orch <-->|"task, verdict"| judges
  orch <-->|"task, summary"| record
  orch -->|"runs"| scripts

  files[("shared files<br/>docs/architecture/, docs/parked.md")]
  frame <-->|"reads, writes"| files
  design <-->|"reads, writes"| files
  review <-->|"reads, writes"| files
  record <-->|"reads, writes"| files
  scripts <-->|"reads, writes"| files
  judges -.->|"reads only"| files
  orch <-->|"its own files, the verdicts"| files

  classDef hub stroke:#2bb3e8,stroke-width:3px
  classDef store stroke:#a0683a,stroke-width:3px
  class orch hub
  class files store
  style frame stroke:#2fbf4a,stroke-width:2px
  style design stroke:#9b6bff,stroke-width:2px
  style review stroke:#ff8a3d,stroke-width:2px
  style judges stroke:#e0383e,stroke-width:2px
  style record stroke:#ff4fa3,stroke-width:2px
  style scripts stroke:#7a7f8c,stroke-width:2px
```

Every arrow passes through the orchestrator or the shared files. No agent talks to another agent.

- The orchestrator writes its own files, such as `STATE.md`, `requirements.md`, `APPROVAL.md` and `design.md`, and saves what the two judges return to `reviews/gatekeeper-<check>.md` and `reviews/refactor-<topic>.md`, because the judges cannot write.
- Three of the agents it runs are not part of the team: the outside reviewer at the approval gate, an exploring agent in phase 0 when code exists, and a research agent for facts during phase 4.
- The Copilot version draws the same map. Its differences, such as three decomposer agents on different model families and judges on another model, are listed in [`copilot/README.md`](../copilot/README.md).

## How two services agree a contract

```mermaid
sequenceDiagram
  participant O as orchestrator
  participant A as service-owner A, joining
  participant L as contract log
  participant B as service-owner B, created
  O->>A: GATHERING task
  A->>L: writes REQUEST
  O->>B: ANSWERING task
  B->>L: writes ACCEPT, MODIFY or REJECT
  Note over A,B: a MODIFY needs A's ACCEPT, a REJECT stays open
  Note over A,B: a REQUEST still open after "runs" rounds (default 2): both sign DEFERRED, which settles it
  Note over O: lint: no REQUEST is left unsettled
  O->>L: sets the status line to AGREED
```

Two service owners agree a contract without speaking: each writes in the same contract log. The orchestrator decides who goes next.

## Service status

```mermaid
stateDiagram-v2
  direction LR
  state "ADR SAVED" as AdrSaved
  state "READY TO CREATE" as Ready
  [*] --> PROPOSED
  PROPOSED --> AdrSaved: creation ADR
  AdrSaved --> JOINED: owner joins
  JOINED --> Ready: gathering done
  Ready --> Ready: BLOCKED, fix
  Ready --> CREATED: gatekeeper says CREATE
  Ready --> REJECTED: rejected
  note right of REJECTED: a direction change can reject a service in any status
```

A service is CREATED only after its ADR is saved and the gatekeeper says CREATE. A direction change can reject a service in any status when it leaves it no job.

## Who runs in each phase

| Agent | 1 Frame | 2 Requirements | 3 Service map | 4 Services join | 4b Approval gate | 6 Software design | 7 Final review | When needed |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| `product-framer` | ● | | | | | | | direction change, amendment |
| `scout` | | ● | | | | | | direction change, new territory |
| `decomposer` | | | ● | | | | | |
| `architecture-agent` | | | ● | ● | | | | amendment, refactor, direction change, flow decision |
| `service-owner` | | | | ● | | ● | | amendment, refactor, direction change, flow decision |
| `compliance-reviewer` | | | ● | | ● | | ● | amendment |
| `cost-analyst` | | | ● | | ● | | ● | amendment |
| `operator-advocate` | | | ● | | ● | | ● | amendment |
| outside reviewer, not on the team | | | | | ● | | | |
| `gatekeeper` | | ● | | ● | ● | | ● | gate check after an amendment to an approved service, scope check and design check per slice |
| `refactor-reviewer` | | | | | | | | refactor session, direction change |
| `scribe` | | | | ● | ● | | ● | any step that changes open items, the decision log, risks or a superseded ADR's status |

The main flow runs left to right. Phase 5, the refactor session, is a side path that runs whenever a refactor is proposed.

- The phase numbers are the skill's. The README's step table counts what you see, so its steps 5 and 6 are phases 6 and 7 here.
- The scribe also audits `STATE.md` at every checkpoint that is shown; the `routed` pace skips some.
- With `scale=personal`, `cost-analyst` and `operator-advocate` do not run.
