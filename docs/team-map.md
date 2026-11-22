# How the Blueprint team works together

The agents never talk to each other or to you. The orchestrator hands out every task, and what the team knows lives in the files under `docs/architecture/`.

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
    ov["outside reviewer"]
  end
  subgraph judges["Judges, read-only"]
    gk["gatekeeper"]
    rr["refactor-reviewer"]
  end
  subgraph record["Record"]
    sb["scribe"]
    ls["lint script"]
    rs["record script"]
  end

  orch <-->|"task, summary"| frame
  orch <-->|"task, summary"| design
  orch <-->|"task, summary"| review
  orch <-->|"task, verdict"| judges
  orch <-->|"task, summary"| record

  files[("shared files<br/>docs/architecture/")]
  frame <-->|"reads, writes"| files
  design <-->|"reads, writes"| files
  review <-->|"reads, writes"| files
  record <-->|"reads, writes"| files
  judges <-.->|"reads only"| files

  classDef hub stroke:#2bb3e8,stroke-width:3px
  classDef store stroke:#a0683a,stroke-width:3px
  class orch hub
  class files store
  style frame stroke:#2fbf4a,stroke-width:2px
  style design stroke:#9b6bff,stroke-width:2px
  style review stroke:#ff8a3d,stroke-width:2px
  style judges stroke:#e0383e,stroke-width:2px
  style record stroke:#ff4fa3,stroke-width:2px
```

Every arrow passes through the orchestrator or the shared files. No agent talks to another agent.

The Copilot version has three decomposers, one per model family. Everything else is the same.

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
  Note over O: lint: every REQUEST has a reply
  O->>L: sets the status line to AGREED
  Note over A,B: at most "runs" rounds (default 2), then both sign DEFERRED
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
```

A service is CREATED only after its ADR is saved and the gatekeeper says CREATE. BLOCKED loops until it is fixed or rejected.

## Who runs in each phase

| Agent | 1 Frame | 2 Requirements | 3 Service map | 4 Services join | 4b Approval gate | 6 Software design | 7 Final review | When needed |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| `product-framer` | ● | | | | | | | direction change |
| `scout` | | ● | | | | | | direction change |
| `decomposer` | | | ● | | | | | |
| `architecture-agent` | | | ● | ● | | | | amendment |
| `service-owner` | | | | ● | | ● | | amendment |
| `compliance-reviewer` | | | ● | | ● | | ● | |
| `cost-analyst` | | | ● | | ● | | ● | |
| `operator-advocate` | | | ● | | ● | | ● | |
| outside reviewer | | | | | ● | | | |
| `gatekeeper` | | ● | | ● | ● | | ● | |
| `refactor-reviewer` | | | | | | | | refactor session |
| `scribe` | | | | | | | | after the record changes |

The main flow runs left to right. Phase 5, the refactor session, runs only when a boundary or an owner changes.
