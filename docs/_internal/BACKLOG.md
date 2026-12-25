# Backlog

Every work item, coarse enough to stay maintained. Each item is roughly a half-day to
two-day chunk. One item is **in progress** at a time; update status at the **end** of a
session, not during.

**Status convention:** 🔴 Not started · 🟡 In progress · 🟢 Done · ⏸️ Blocked (say what by)

Everything starts 🔴. Decisions referenced as **D1–D10** live in
[DECISIONS.md](DECISIONS.md).

---

## Phase 0 · Prerequisites (week 1)

| ID | Item | Detail | Status | Blocked by |
|----|------|--------|:------:|------------|
| P0-1 | Azure OpenAI access request | Gates all agent work. **Done 24 Dec 2026**: a Foundry resource and project exist in a dev resource group (created by hand in the portal), with a chat deployment (`gpt-5.4-mini`, Global Standard — answered in the playground) and an embedding deployment (model name still to be confirmed; check the vector dimension before creating the search index). Keyless roles assigned to the developer user | 🟢 | — |
| P0-2 | Service principal, four permission planes | Azure RBAC, Entra directory, Key Vault data plane, Kubernetes authorization | 🔴 | — |
| P0-3 | Repo skeleton and solution structure | Solution, `nuget.config`, ignore files, `CLAUDE.md`, READMEs — **done**. Service folders themselves not created (they arrive with P1-4) | 🟡 | — |
| P0-4 | Terraform + Terragrunt adapted | 12 modules + 12 units, parameterised by project prefix in `root.hcl` (D8). `role-assignments` dropped — Function-App-specific. **Not yet run against Azure** | 🟢 | — |
| P0-5 | Budget alert on the resource group | Cost discipline is real — personal Azure account. A budget alert was created by hand in the portal on 24 Dec 2026. The `governance` unit still exists and is unapplied; when it is applied, remove the manual alert so the two do not duplicate | 🟢 | — |
| P0-6 | `ai-search` Terraform module | **New, not adapted.** Check the FREE tier first — 50 MB and 3 indexes may be enough for two small corpora, against ~$75/month for Basic | 🔴 | — |
| P0-7 | `openai` Terraform module | **New, not adapted.** The `deployments` map depends on which models P0-1 actually grants. P0-1 is done by hand, so this module should **import or mirror** what exists (chat `gpt-5.4-mini`, one embedding model) rather than create a second resource | 🔴 | — |
| P0-8 | Decide the public/internal split for this repo | `docs/_internal/` is **tracked**, so the `.gitignore` entry does nothing — the planning files are in the repo's history. Either make Src5 private or move them out | 🔴 | — |

## Phase 1 · Platform (weeks 1–3)

| ID | Item | Detail | Status | Blocked by |
|----|------|--------|:------:|------------|
| P1-1 | Lifecycle workflows | `infra-up`, `infra-down`, `infra-plan`, `env-stop`, `env-start` (D8). **New** — the earlier repo had no such pipelines, it was run by hand | 🔴 | P0-4 |
| P1-2 | Core Azure resources | Provisioned and verified from the pipelines | 🔴 | P1-1 |
| P1-3 | AKS, Argo CD, ingress, cert-manager | Cluster and GitOps delivery baseline | 🔴 | P1-2 |
| P1-4 | Five .NET services deployed | Gateway, Users, Catalogue, Cart, Orders — deployed and healthy (D3). Helm values, Argo CD elements and CI/CD callers already exist and are dormant | 🔴 | P1-3 |
| P1-6 | Orchestrator Python skeleton | `orchestrator/` — `pyproject`, `requirements-dev.txt`, ruff/mypy config, the three health endpoints. Its CI workflow references this folder and is dormant until it exists | 🔴 | — |
| P1-7 | Local run path (compose) | One command brings up the services, Postgres, Redis and the orchestrator without AKS — so the first review and clone-and-run do not depend on a running cluster or on cost. **New** | 🔴 | P1-4 |
| P1-5 | Identity | Entra app registration, workload identity, token validation at the gateway and re-validated per service | 🔴 | P1-4 |

## Phase 2 · Retrieval (weeks 4–5)

| ID | Item | Detail | Status | Blocked by |
|----|------|--------|:------:|------------|
| P2-1 | Document ingestion and chunking | The ingest pipeline — split with overlap | 🔴 | — |
| P2-2 | Embeddings and vector store | Azure AI Search as the retrieval layer | 🔴 | P2-1 |
| P2-3 | Retrieval with identity filtering | **A naive vector store leaks across users** — filter at retrieval by caller identity (D5) | 🔴 | P2-2, P1-5 |
| P2-4 | Two corpora | Product specifications, and policy documents | 🔴 | P2-2 |

## Phase 3 · Orchestration (weeks 6–7)

| ID | Item | Detail | Status | Blocked by |
|----|------|--------|:------:|------------|
| P3-1 | MCP server in .NET | Exposes typed tools over the existing services — the runtime boundary (D2) | 🔴 | P1-4 |
| P3-2 | Python orchestrator skeleton | LangGraph scaffold | 🔴 | — |
| P3-3 | Supervisor and routing | The routing node (D1) | 🔴 | P3-2 |
| P3-4 | Four specialist agents | Catalogue, Cart, Orders, Support (D4) | 🔴 | P3-3, P3-1 |
| P3-5 | Identity propagation end to end | User token: gateway → orchestrator → MCP → service (D5) | 🔴 | P3-4, P1-5 |
| P3-6 | HITL gate on order placement | Agent proposes a structured order; nothing commits until approved (D6) | 🔴 | P3-4 |
| P3-7 | Bounded autonomy | Step cap, token budget, recursion guard on handoffs, idempotent tools (D7) | 🔴 | P3-3 |

## Phase 4 · Enterprise hardening (week 8)

| ID | Item | Detail | Status | Blocked by |
|----|------|--------|:------:|------------|
| P4-1 | Four negative cases | Prompt injection via retrieved content, cross-user access attempt, runaway tool loop, hallucinated action rejected by schema validation (D10) | 🔴 | P3-5, P3-7 |
| P4-2 | Observability | **One trace** spanning the Python orchestrator and the .NET services | 🔴 | P3-5 |
| P4-3 | Evaluation | Golden dataset; regression check when the model version changes | 🔴 | P3-4 |
| P4-4 | Cost | Token telemetry, caching, budget alerting. Measure first why a one-word prompt used about 4,000 tokens in the Foundry playground (system prompt, tools or counting) | 🔴 | P4-2 |
| P4-5 | Prometheus and Grafana | Metrics and dashboards for service health, tokens and cost per request, agent runs, denied tool calls. Local via compose first; AKS later. **New** — the repo currently provisions Log Analytics and Application Insights only | 🔴 | P4-2 |

## Phase 5 · Documentation (week 9)

| ID | Item | Detail | Status | Blocked by |
|----|------|--------|:------:|------------|
| P5-1 | README + getting-started | With the **cost warning** and the one-time setup | 🔴 | — |
| P5-2 | Diagrams | C4 diagrams, agent loop diagram, sequence flow per use case, the identity chain | 🔴 | — |
| P5-3 | ADRs | Derived from [DECISIONS.md](DECISIONS.md) | 🔴 | — |
| P5-4 | Guides | RAG, agents, MCP, security, observability, deployment | 🔴 | — |
| P5-5 | Runnable demo scripts | Six use cases + four negative cases | 🔴 | P4-1 |
| P5-6 | Concept cards | 15 one-page cards (agent, tool calling, RAG, embeddings, hybrid search and citations, MCP, supervisor, HITL gate, identity propagation, prompt injection, bounded autonomy, managed identity, workload identity, observability, evaluation), each with a diagram and an explain-it-in-3-sentences line. Public paths only | 🔴 | — |
| P5-7 | Evidence and public-readiness | Redacted screenshots, traces, test and eval results; full-history secret scan; checklist before the public copy is made | 🔴 | — |

## Phase 6 · Articles (week 10 onward)

The **hub article**, then **16 sub-articles** in five groups. Each is its own backlog item.

| ID | Item | Group | Status | Blocked by |
|----|------|-------|:------:|------------|
| P6-1 | Hub article | — | 🔴 | — |
| P6-2 | Kubernetes for .NET developers | Foundations | 🔴 | — |
| P6-3 | Azure security fundamentals | Foundations | 🔴 | — |
| P6-4 | Observability end to end | Foundations | 🔴 | — |
| P6-5 | Supervisor | Orchestration | 🔴 | — |
| P6-6 | Specialist agents | Orchestration | 🔴 | — |
| P6-7 | MCP as the contract | Orchestration | 🔴 | — |
| P6-8 | Enterprise RAG | Retrieval | 🔴 | — |
| P6-9 | Permission-aware retrieval | Retrieval | 🔴 | — |
| P6-10 | Identity propagation | Enterprise concerns | 🔴 | — |
| P6-11 | Bounded autonomy | Enterprise concerns | 🔴 | — |
| P6-12 | Securing agents | Enterprise concerns | 🔴 | — |
| P6-13 | Observability for agents | Enterprise concerns | 🔴 | — |
| P6-14 | Two runtimes on AKS | Platform | 🔴 | — |
| P6-15 | Cost and performance | Platform | 🔴 | — |
| P6-16 | Evaluating agents | Platform | 🔴 | — |
| P6-17 | Environment lifecycle from a pipeline | Platform | 🔴 | — |

---

## Sprint plan · 25 Dec 2026 – 29 Jan 2027

Added 25 Dec 2026. This sequences the items above against the time actually available; it does
not change them. **Capacity is about 135 productive hours to 29 Jan** (leave block 25 Dec – 2 Jan,
a Saturday on 9 Jan, the Pongal block 14–17 Jan, a long weekend 23–26 Jan, some evenings). The
backlog above is a ten-week plan, so **the whole of Phases 1–4 does not fit** by the mid-January
review. The sprint therefore targets a **thin vertical slice first** and moves the rest behind it.

**Tier 1 — the slice (must be demonstrable by the review):** one question travels user → gateway →
orchestrator → MCP → service with the user's token intact; two specialist agents working (Catalogue
with RAG, Orders with the HITL gate); the cross-user negative case and the prompt-injection negative
case passing; the whole thing running **locally** (P1-7).
**Tier 2 (after the review):** Cart and Support agents, runaway-loop and schema-rejection negatives,
AKS deployment through the lifecycle pipelines, Prometheus and Grafana on AKS, evals.
**Tier 3:** remaining articles, cost tuning, more corpora.

| When | Items | Done when |
|------|-------|-----------|
| 25 Dec evening | Resolve the open decisions below; resolve **P0-8**; run the three checks that were never run (`dotnet build`, `terragrunt validate`, `helm template`); port inventory from the earlier repo | Checks pass or failures are listed; inventory exists |
| 26 Dec | P1-4 start: Gateway, Catalogue (port, understand each piece before merging); P1-6 orchestrator skeleton with the health endpoints | Gateway and Catalogue build and pass their tests |
| 27 Dec | P1-5 identity: Entra app registration, token validation at the gateway and again in each service; P1-4 Orders | A token is accepted and a bad one refused at both hops |
| 28 Dec | P0-6 Azure AI Search (check the Free tier; create in the dev resource group; delete after tests); P2-1, P2-2 ingestion and embeddings | A query returns ranked passages |
| 29 Dec | P2-3, P2-4 identity-filtered retrieval, product corpus; P3-1 MCP server start | A user cannot retrieve another user's documents |
| 30 Dec | P3-1 MCP typed tools; P3-2, P3-3 supervisor and routing | Supervisor routes to a specialist through MCP |
| 31 Dec | P3-4 Catalogue and Orders agents; P3-5 identity propagation end to end | One end-to-end question with the user's token intact |
| 1 Jan | Light day | — |
| 2 Jan | P3-6 HITL gate on order placement; P3-7 step cap and token budget; P1-7 local run | Order is proposed, not committed, until confirmed; one command runs it locally |
| 3–8 Jan | Office work. Evenings: P4-1 first two negative cases | Two negatives pass with saved output |
| 9 Jan | P5-1 README and getting-started, P5-2 diagrams, P5-6 concept cards (first batch) | Quick start works from a clean clone |
| 14–17 Jan | **Review block.** P4-5 Prometheus and Grafana (local), P4-2 one trace across both runtimes, P1-1 to P1-3 lifecycle pipelines and AKS if cost and time allow, P5-7 evidence | Dashboard and trace screenshots; the review demo is rehearsed |
| 23–26 Jan | Articles (see below), P4-3 first evals, remaining concept cards | Articles published or scheduled |
| 27–29 Jan | Final pass; circulate the work to the CoE and managers on 29 Jan | — |

**Cut order if behind:** Support agent → Cart agent → AKS lifecycle pipelines → Prometheus on AKS
(keep local) → evals → more than two negatives. **Never cut:** the end-to-end token propagation, the
HITL gate, and the cross-user negative case — they are the point of the reference.

**Articles (proposed mapping to Phase 6).** The two required for the CoE are the multi-agent
orchestration piece (P6-5 Supervisor, with P6-6) and the Azure practice piece (P6-3 security
fundamentals together with P6-15 cost and performance). Suggested order: hub article, identity
propagation (P6-10), MCP as the contract (P6-7), permission-aware retrieval (P6-9), supervisor
(P6-5), observability for agents (P6-13), cost and performance (P6-15). Before writing each, search
Medium again: MCP-server-in-C# tutorials and agent-versus-workflow posts are crowded, while
permission-aware retrieval, .NET-and-Python integration over MCP and agent observability on .NET are
thinner. Write the pieces that carry evidence from this repo.

---

## Changed plan

A running log of what moved and why, so future readers see the reasoning rather than just
the current state. Append — don't rewrite history.

- **7 Nov 2026** — Initial plan created. 47 items across seven phases (0–6), all 🔴. Built
  from the locked decisions D1–D10. The plan is expected to change as the build teaches
  things; every material move is logged here with its reason.

- **7 Nov 2026** — **Code moved in from the earlier AntKart platform repo.** P0-4 done, P0-3
  mostly done. What came across, and the decisions taken while moving:

  - **`AK.BuildingBlocks`** — copied, with `Messaging/` (MassTransit, Service Bus, Event Grid,
    integration events, notifications) and `Email/` (ACS) **removed**, along with four package
    references and the gRPC and Cosmos OpenTelemetry sources. This reference has no saga and no
    notification path, so none of it earns its place.
  - **12 Terraform modules**, not 18. Dropped: `cosmosdb`, `servicebus`, `eventgrid`,
    `function-app`, `communication-services` — nothing uses them. Also dropped
    `role-assignments`: it turned out to be a purpose-built composition for the Function App's
    system-assigned identity, and `workload-identity` already grants per-service roles
    generically. Catalogue therefore goes on **PostgreSQL**, not Cosmos — one fewer resource to
    pay for and explain, and the Domain/Application layers port unchanged either way. Reversible:
    bringing `cosmosdb` back is one `cp`.
  - **One environment (`dev`)**, with every resource name composed from a single `project` local
    in `root.hcl` and read back by units through `include.root.locals`. A second environment is a
    copy of the folder with one value changed.
  - **Two values that were hardcoded in the old repo are now never committed**: the budget alert
    email (`AK_ALERT_EMAIL`, fails loudly if unset) and the developer firewall IP (`AK_CLIENT_IP`,
    the rule is simply not created if unset). A real Entra client id was also found hardcoded in
    a BuildingBlocks test constant and replaced with an obviously-fake one.
  - **Helm**: one generic chart for all seven workloads including the Python orchestrator — the
    only contract is the port and the two health paths. Two fixes while moving: the chart now
    hashes its ConfigMaps into a pod annotation, so a config change actually rolls the pods
    instead of showing Synced-but-stale; and the gRPC TCP-probe branch is gone.
  - **Argo CD**: the ApplicationSet only. The old repo's parallel standalone `Application`
    manifests created the same names and silently reverted each other's parameters.
  - **CI/CD**: restructured from one full copy per service (12 files, 14 would have been needed
    here) into **three reusable workflows plus fourteen thin callers**. The CD workflow turned out
    to be runtime-agnostic, so the Python orchestrator uses the same one as the .NET services.
    Validated with `actionlint`, clean.
  - **Gateway Ocelot routes rewritten** for the new services, plus an `/gateway/agent/*` route to
    the orchestrator with a 170s timeout and a 2 req/s limit — an agent run is neither as fast nor
    as cheap as a REST call, and the old 10s timeout would have severed it mid-run.

  **Not verified**: there is no .NET SDK, `terraform`, `terragrunt` or `helm` in the session this
  was done in, so `dotnet build`, `terragrunt validate` and `helm template` have NOT been run.
  Syntax was checked by parsing every HCL and YAML file, cross-checking every unit input against
  its module's declared variables, and cross-checking every `.Values.*` reference in the chart
  against the merged values. `actionlint` passed. **Run the three real checks before trusting any
  of it.**

- **25 Dec 2026** — **Plan reconciled with a longer planning handbook; the locked decisions D1–D10
  were not changed.** Nothing here supersedes a decision. What changed:
  - P0-1 and P0-5 marked done (Foundry resource, chat and embedding deployments and a budget alert
    were created by hand on 24 Dec). P0-7 now says to mirror what exists instead of creating a
    second resource.
  - New items: **P1-7** local run path, **P4-5** Prometheus and Grafana, **P5-6** concept cards,
    **P5-7** evidence and public-readiness.
  - A dated sprint plan with a tiered cut order was added, because the full backlog is larger than
    the time available before the mid-January review.
  - The handbook had assumed a different shape in four places. **The repo's locked shape was kept:**
    LangGraph is the orchestrator (not Microsoft Agent Framework, which stays a comparison for the
    articles, as D2 already says); five .NET services including Users and Gateway (the handbook
    assumed four, with customers in Entra External ID); four specialist agents (the handbook used
    two); and no saga, outbox or MassTransit (the handbook planned them). See *Open questions*.

## Open questions

Raised 25 Dec 2026. These need a decision from the owner; none is assumed.

1. **Customer sign-in.** The handbook's design was customers signing in with an email one-time code
   through Entra External ID, because requiring every shopper to hold a workforce Entra account is
   unrealistic. D3 and D5 assume a Users service and token propagation. Possible reconciliation:
   External ID authenticates and issues the token that propagates; the Users service holds the
   profile. This needs a dated supersession or a clarifying entry in DECISIONS.md.
2. **Sequence of the Users service.** It is the thinnest of the five. Build it last or thin, so the
   slice is not blocked by it?
3. **Spec-driven pilot.** Use spec-first with a rules file for the port (CLAUDE.md is already the
   rules file)? Yes or no.
4. **P0-8.** `docs/_internal/` is tracked, so the `.gitignore` entry does nothing and these files
   are in history. Making the repo private, or moving the files out, should happen before anything
   else is added here. Until then, keep career, salary and personal material out of this folder.
5. **GitHub handle in `infrastructure/environments/dev/root.hcl`** (`github_org`). It is needed for
   OIDC, but CLAUDE.md asks that no personal values be committed in published paths. Read it from an
   environment variable, as the other values are, before the public copy is made.
