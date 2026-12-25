# Project state

Paste this into any new AI session, or hand it to a colleague, and they are current in one
message. It is a briefing, not documentation — kept short on purpose.

## What this is

An enterprise **.NET reference implementation** showing how an *existing* .NET application
gains **multi-agent AI orchestration without being rewritten**. The .NET services stay as
they are and expose typed tools through an MCP server; a Python (LangGraph) supervisor
orchestrates four specialist agents over them. Built as the **.NET CoE reference at
HCLTech**, reviewed **mid-January 2027**. The audience is engineers inside and outside the
company who will adopt it for their own projects — so clone-and-run and honest security are
the point, not a flashy demo.

## The architecture in one diagram

```mermaid
flowchart TD
  U["User · bearer token"] --> G["Gateway · .NET · validates token"]
  G -->|"user token propagates"| O["Orchestrator · Python · LangGraph supervisor"]
  O --> A1["Catalogue agent · search, RAG, compare"]
  O --> A2["Cart agent · reversible writes"]
  O --> A3["Orders agent · HITL gate on placement"]
  O --> A4["Support agent · RAG over policy"]
  A1 --> M["MCP server · .NET · typed tools"]
  A2 --> M
  A3 --> M
  A4 --> M
  M -->|"user token propagates"| C["Catalogue · .NET"]
  M -->|"user token propagates"| CT["Cart · .NET"]
  M -->|"user token propagates"| OR["Orders · .NET"]
  M -->|"user token propagates"| US["Users · .NET"]
  classDef net fill:#512BD4,stroke:#2e1878,color:#fff
  classDef py fill:#1D9E75,stroke:#0E5C43,color:#fff
  classDef ext fill:#B4B2A9,stroke:#6b6a63,color:#111
  class U ext
  class G,M,C,CT,OR,US net
  class O,A1,A2,A3,A4 py
```

The **user's identity propagates** along every edge labelled *user token propagates* — from
the gateway, through the orchestrator and MCP server, into each service, which enforces
user-level access control itself. The **HITL gate** sits at the Orders agent: order
placement is *proposed*, never committed, until the user confirms.

## The six use cases

1. **Product discovery with RAG** — natural-language search grounded in product specifications.
2. **Order history** — *the identity case*: a user sees only their own orders, enforced downstream.
3. **Cart assembly** — stateful, reversible writes across a conversation.
4. **Order placement behind the HITL gate** — the agent proposes a structured order; nothing commits until approved.
5. **Policy questions** — RAG over a *second* corpus (policy documents), routed to the Support agent.
6. **Ambiguous multi-domain request** — forces the supervisor to decompose across agents.

Plus the **four negative cases** (D10), built and demonstrated deliberately: prompt
injection via retrieved content · cross-user access attempt · runaway tool loop ·
hallucinated action rejected by schema validation.

## Current status

| Component | Status | Notes |
|---|---|---|
| Azure platform (Terraform/Terragrunt, AKS, Argo CD) | 🟡 Code in place | 12 modules + 12 units adapted and parameterised; **never run against Azure** |
| Environment lifecycle pipelines (up/down/stop/start) | 🔴 Not started | Project-prefix input (D8). New work — the earlier repo was run by hand |
| Five .NET services (Gateway, Users, Catalogue, Cart, Orders) | 🔴 Not started | System of record. Helm values, Argo CD elements and CI/CD callers already exist, dormant |
| Identity (Entra app reg, workload identity, propagation) | 🔴 Not started | The central security demo (D5) |
| Retrieval (ingestion, embeddings, Azure AI Search, identity filtering) | 🔴 Not started | Two corpora. The `ai-search` module is new work (P0-6) |
| MCP server (.NET, typed tools) | 🔴 Not started | The runtime boundary (D2) |
| Python orchestrator (LangGraph supervisor + 4 agents) | 🔴 Not started | Supervisor pattern (D1) |
| HITL gate + bounded autonomy | 🔴 Not started | D6, D7 |
| Negative cases | 🔴 Not started | D10 — first-class |
| Observability, evaluation, cost | 🔴 Not started | One trace across both runtimes |
| Azure OpenAI / Foundry access, budget alert | 🟢 Done by hand (24 Dec 2026) | Chat and embedding deployments verified in the playground. The `openai` and `governance` Terraform paths are still to be reconciled with what exists (P0-5, P0-7) |
| Documentation + articles | 🟡 Started | README, `infrastructure/README.md`, `deploy/README.md` and `CLAUDE.md` written. Guides, ADRs and diagrams are Phase 5 |

## Constraints

- **Azure OpenAI on a personal account, no company sponsorship** — cost discipline is real.
  Development uses the **`gpt-5.4-mini`** chat deployment already created (it replaced the
  earlier plan of gpt-4o-mini). **Stop AKS and PostgreSQL between sessions**; a
  stopped **PostgreSQL Flexible Server auto-starts after 7 days**, so set a reminder if it
  stays down.
- Roughly **2–3 hours on weekdays**, more at weekends, alongside a full-time project.
- **Christmas to New Year leave is the largest available block** — plan the heaviest work there.
- **Review mid-January 2027** — the fixed deadline.

## What reusable assets exist

**Already moved in** (7 Nov 2026) from the earlier AntKart repository: `AK.BuildingBlocks`
(minus messaging and email), 12 Terraform modules and 12 Terragrunt units, the generic Helm
chart, the Argo CD AppProject and ApplicationSet, the cert-manager issuers, and the CI/CD
workflows — restructured into three reusable workflows plus fourteen thin callers. See the
*Changed plan* entry in [BACKLOG.md](BACKLOG.md) for what was dropped and why.

**Still new work**, not adaptable: the `ai-search` and `openai` modules, the environment
lifecycle pipelines, the MCP server, and everything Python.

## How to work on this

- Read **[BACKLOG.md](BACKLOG.md)** for the current item — one in progress at a time.
- **Update status at the end of a session, not during** — the session is for building.
- The plan **is expected to change** as the build teaches things. **Rewrite it** rather than
  force the build to match a stale plan; log what moved in BACKLOG's *Changed plan* section.
- Decisions in **[DECISIONS.md](DECISIONS.md)** are locked — don't re-litigate them mid-build;
  supersede with a dated entry if one genuinely has to change.

## Where the sprint plan is

The dated plan to 29 Jan 2027, the tier definitions, the cut order and the open questions are in
[BACKLOG.md](BACKLOG.md) (*Sprint plan* and *Open questions*). Read the open questions first.
