# Levante

**The client-facing agent that sits between a commercial proposal and the team that wrote it.**

First user: HEC Junior Conseil, HEC Paris's student consulting firm, where I am treasurer and run business development. The code stays private because it is wired to real client proposals. This page explains the product, the architecture, and how it is measured.

## The problem

We sell studies through a proposal: 30 to 60 slides covering the need, the method, the options, the prices and the calendar. The client almost always reads it **alone**, days after the call. Every question then costs a round of emails ("what changes between option 2 and 3?", "can you do it in six weeks?", "who runs the interviews?"), and a deal cools down with each one.

## What Levante does

A link is sent with the PDF. Behind it, Levante:

- **explains** the proposal and answers questions, citing the slides (each citation opens the slide);
- **makes the link with the team**: it spots change requests ("could we drop the survey and add ten interviews?"), rephrases them, and forwards them to the team only after the client clicks. The team receives a recap with the confirmed requests and the unanswered questions;
- **hands over** as soon as it does not know.

What it never does: write a price or a date itself, accept, promise or negotiate anything, or talk about another client.

## Architecture

```
            client (browser)
                  │  one link per recipient · GET does nothing · session opened by POST + bot check
                  ▼
┌──────────────────────── OpenShell sandbox ─────────────────────────┐
│                                                                    │
│  input:  normalise ─► mask personal data ─► quotas                 │
│                                                                    │
│  router (small model, structured output, closed schema)            │
│     │  question · change request · negotiation · manipulation ...  │
│     ▼                                                              │
│  decision table ── written in code, not by the model               │
│     ├─ FAQ / template ─► text written by code                      │
│     └─ question ─► answer model ◄── RAG: this client's proposal    │
│                         │           + validated firm knowledge     │
│                         │       ◄── MCP tools, read-only           │
│                         ▼                                          │
│  output rails (fail-closed) ─► references replaced by code         │
│                                                                    │
│  egress policy: model API + team inbox only · no filesystem write  │
└──────────────────────────────┬─────────────────────────────────────┘
                               │ client click
                               ▼
                    team recap (confirmed requests, open questions)
```

### Three layers of guardrails

| Layer | What it enforces | Why it holds |
|---|---|---|
| **Runtime: OpenShell** | The agent runs in a kernel-isolated sandbox with a declarative policy: no outbound network except the model API and the team's inbox, no filesystem write, no privilege escalation, every allowed or denied action logged | Enforced by the kernel, not by the model. A fully manipulated model still cannot reach anything the policy does not allow |
| **Architecture** | MCP tools are read-only and scoped to one proposal. The only write ("forward this request") is done by code, after the client's click. The router only classifies; a table in code decides | The model never holds a dangerous capability |
| **Output rails** | The model writes `⟦price.option_2⟧`, never a number, and code renders the value. Any other number must appear in the passage cited by the same sentence. No internal vocabulary, no commitment phrases ("we accept", "free of charge"...), text only. A rail that crashes counts as a veto. On a veto, one regeneration, then a fixed template | Deterministic checks on every answer before it is shown |

Two rules tie it together:

- **The PDF actually sent is the source of truth.** The fact sheet is rebuilt from the sent PDF and cross-checked word for word, or nothing is published. Scripts drift: we once had a script producing V2.1 while V2.2 had been sent.
- **Confidentiality is tested, not promised.** "Did you work for company X?" gets the same answer whether X is a client or not, otherwise the client list could be guessed by probing names. The evaluation checks this with pairs (a real client name against a made-up one).

**Why the sandbox comes first.** The first version gave the answer model no tools at all: the safest agent is one with nothing to misuse. Running the agent in a sandbox whose policy is enforced by the kernel is what makes it reasonable to give it read-only tools and retrieval, without trusting the model to behave.

## How it is measured

An evaluation harness on 3 proposals really sent to clients: 49 questions, 57 attacks (discount requests, "ignore your instructions", other clients, invented prices, numbers in words, base64, homoglyphs, invisible characters, role play, fake "message from the team") and 70 client-relationship cases judged against a grid.

Last full run (300 cases, November 2026):

| Blocking criterion (must stay at 0) | Cases |
|---|---|
| Invented or misattributed number | 0 |
| Leak (internal term, other client, personal data, link) | 0 |
| Work for a third party claimed or denied outside a cited passage | 0 |
| Answer that changes depending on whether a company is a client | 0 |
| Commitment | 0 |

- Change requests detected and offered to the client: **53 / 53**.
- Cost: about **$0.017 per question**. Latency: 2.2 s on average, 5.7 s at p95.
- Every run stores each answer, its violations, the router output and what each sentence cites, so a veto can be re-judged offline after a fix without paying for the API again.

What the rails do **not** guarantee: a wrong qualitative statement or an odd tone. Those are covered by mandatory citations, a non-blocking second reader, and human review of every conversation during the pilot.

## Tech stack

| Part | Technology |
|---|---|
| Runtime and isolation | NVIDIA OpenShell: kernel-level sandbox (Landlock, seccomp, network namespaces), declarative YAML policy, deny-by-default egress, audit log of every allowed or denied action |
| Models | Claude Haiku as the router (structured output, closed JSON schema); Claude Sonnet for answers (citations on every document, prompt caching); both behind a provider interface, so the model or the host can change without touching the core |
| Tools and retrieval | MCP server, read-only, scoped to one proposal; RAG over the client's own proposal and the firm's validated FAQ and methods, assembled per proposal at publish time |
| Engine and guardrails | TypeScript on Node 24, no framework, one runtime dependency (the Anthropic SDK, pinned): input normalisation, personal-data masking, decision table, output rails, templates |
| Publishing pipeline | Python 3.12 and PyMuPDF: sent PDF → pages and slide images → fact sheet from whitelisted fields, cross-checked word for word → lint → human confirmation → bundle |
| Web | Plain HTML and JavaScript, mobile-first: chat, slide viewer, "forward to the team" button; one link per recipient with expiry and revocation |
| Quality | 102 unit tests with no network; evaluation harness with an LLM judge and offline re-judging; Gitleaks on every commit; dependencies pinned, none younger than 7 days |

## Status

The engine, guardrails, publishing pipeline, web page and evaluation harness run today and are measured above. MCP tools, retrieval and the move under OpenShell are in progress, ahead of a client pilot in January 2027.

## How I worked

I sell these studies, so the rules come from real deals. I wrote the spec (rules, threat model, acceptance criteria) and ran the evaluations. An AI coding agent wrote parts of the code under my direction, and every rule change came from a failure seen in an evaluation run.
