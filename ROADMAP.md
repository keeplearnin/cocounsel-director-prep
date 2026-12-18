# Prep roadmap: CoCounsel Legal, Director of Software Engineering

Last updated 2026-12-18 (functional and technical roadmaps added). HR screen is Monday
2026-12-21. Revisit this plan after that call: the recruiter may say what the next rounds test,
and the weeks below should follow that.

## Where things stand

The original plan had four weeks of about 14 hours each: architecture and MCP, then skills, memory
and security, then evals and AI-native engineering, then executive readiness. Most of the build
work is now done, so the remaining time goes to the part only you can do: **owning it**. In an
interview you must be able to explain every design choice, change the code live, and defend the
trade-offs.

| Milestone | Week it was planned for | Status |
|---|---|---|
| M0. Kit, plus the `counsel_ext` prototype: skills, MCP gateway, memory, ethical walls, eval gate, audit | 1–3 | **Done** 2026-12-18 |
| M1. hall-monitor governs skills at run time; vigilant-engine delivers a new skill (contract review) | 3 | **Done** 2026-12-18 |
| M2. Remote MCP: Streamable HTTP and OAuth 2.1 (PKCE, resource indicators, audience-bound tokens, scope checks, no token passthrough) | 1 | **Built** 2026-12-18 (see below) |
| Code review of M0–M2: 9 issues found and fixed, each with a regression test ([docs/REVIEW.md](docs/REVIEW.md)) | — | **Done** 2026-12-18 |
| M4. Trajectory evals and an adversarial suite (17 attacks, OWASP LLM Top 10) | 3 | **Built** 2026-12-18. The live-model run is still open: it costs money and needs your OK |
| Showcase: interactive console, claim-level citation checks, and a break-it challenge that runs the real code in the browser | — | **Live** 2026-12-18: keeplearnin.github.io/governed-legal-agent |
| Portfolio contract review: plan approval, batches, review queue with escalation, budgets, walls re-checked per batch, restart-safe checkpoints; code review fixed 7 issues (REVIEW.md 12–18) | — | **Live** 2026-12-18: keeplearnin.github.io/governed-legal-agent/#workflow |
| Production foundation: confirm-only writes, per-firm kill switch, sealed and versioned checkpoints, identity sync that removes leavers, CI on every transport; the follow-up review fixed 8 issues (REVIEW.md 26–33) | — | **Done** 2026-12-18 |
| M3. Threat model of the whole agent, with each threat mapped to a control and a test | 2 | Next. Start from the adversarial suite's table and REVIEW.md |
| M5. Interview portfolio: 12 stories, mocks, 30/60/90, org design, investment case | 4 | Yours; starts now |

## Product roadmap: functional

What a lawyer or a firm admin can do. "Built" runs today in the prototype and the live console;
everything after it is the plan you would defend in an interview, in the order you would ship it.

| Horizon | Capability | Who it is for | Why this order |
|---|---|---|---|
| **Built** | Cited answers over the firm's document system, with a leak stopped and every check shown | Associates | The core trust promise: nothing crosses a matter |
| **Built** | Firm-authored skills: draft, test, eval gate, four-eyes publish, rollback | Knowledge lawyers, innovation teams | Extensibility without a release from us |
| **Built** | Memory of approved preferences, scoped to user, matter or firm, with inspect and forget | Every user | Personalisation that never carries client facts |
| **Built** | Portfolio contract review: plan approval, batches, review queue, escalation, budget, report | Transactional teams | The first long-running workflow; people decide every deviation |
| **Built** | Break-it challenge and recorded console | Buyers, security reviewers | Trust earned by letting people attack it |
| **Next (0–3 months)** | **Firm playbooks as data.** Each firm writes its own positions and fallback language, versioned and eval-gated like a skill | Knowledge lawyers | Today's 4 rules are code; every firm's playbook differs |
| **Next** | **Suggested redlines.** Propose fallback clause text for each deviation; writing back to the document system needs the lawyer's confirmation of that exact edit | Transactional teams | Turns findings into work product; reuses the write-confirmation gate |
| **Next** | **Review queue across matters.** Assignment, due dates, notifications, a partner view of open high-risk items | Supervising partners | Escalation exists per run; partners need one queue |
| **Next** | **Admin console.** Connector and tool approvals, budgets per practice group, audit search and export | Firm IT, risk, GC | Everything is enforced already; admins need to see and tune it |
| **Later (3–9 months)** | Due diligence over a data room: hundreds of contracts, issue lists by category, a disclosure-schedule draft | M&A teams | The same workflow engine at 10x the volume |
| **Later** | More connectors: the major document systems, email, research databases, each behind the same gateway | Every firm | Breadth after the gateway's guarantees are proven on one |
| **Later** | Litigation chronology: dated facts from depositions and emails, each claim checked against its source | Litigators | The claim check, applied to a new work product |
| **Later** | Skill sharing between firms, signed and provenance-checked | The ecosystem | Only once signing and review are routine inside one firm |

## Technical roadmap

What has to change for the prototype's guarantees to hold in production, and in what order. Each
row names the shortcut it replaces; most are already marked "in production" in the code itself.

| Horizon | Work | Replaces today's | Risk it removes |
|---|---|---|---|
| **Next (0–3 months)** | **A real model behind the same gates.** Claude as planner, then the eval suite run on the scripted and the live planner side by side | `ScriptedPlanner` | Proves the controls hold when the model is the variable. Costs money: ask first |
| **Next** | **Durable workflow execution.** Runs on a durable executor with idempotent steps, in a database with compare-and-swap | Sealed, versioned checkpoint files; the revision check is not atomic across processes | Two workers advancing one run |
| **Next** | **Real identity and document systems.** The sync runs against a firm's IdP and matter database, with a threshold on removals; the kill switch and directory move to a store every gateway node reads | `apply_identity` on fixture data; firm records and stops held in one process | A partial export removing real users; a stop that reaches only one node |
| **Next** | **Shared rate limits and budgets.** Per user, firm and practice group, priced from real token usage | In-memory counters and a token estimate | Limits that reset on restart or differ per node |
| **Next** | **Tool-definition pins by notification.** `tools/list_changed` plus a TTL | Listing tools on every call | A round trip per call |
| **Next** | **Model-based injection detection** alongside the regex | Regex heuristics | The known `obfuscated-injection` detection gap (prevention already holds) |
| **Next** | **Entailment check for claims** on top of the lexical check | Word-overlap claim check | A paraphrase that keeps the words and flips the meaning |
| **Later (3–9 months)** | Policy as data (Cedar or OPA), tunable by firm admins within platform limits | Rules in `policy.py` | Every policy change needs a deploy |
| **Later** | Audit to WORM storage with the head hash anchored outside the platform | In-memory hash chain | Tampering by someone with database access |
| **Later** | Token vault in a KMS; customer-managed keys per firm | In-memory `TokenVault` | Credential exposure; customers who require their own keys |
| **Later** | Tracing: every gateway check as a span; SLOs on latency and refusal rates | The trace in `AgentResult` | Debugging at scale; spotting a broken connector early |
| **Later** | Data residency and per-region tenancy | One in-memory directory | Firms that may not move data across borders |
| **Later** | Signed skills and verified builds through vigilant-engine | Provenance recorded in the changelog | A tampered skill reaching production |
| **Later** | Nightly evals on each firm's golden set, gated per firm | Evals at release time only | Silent drift when the model or a connector changes |

## How the six flagship scenarios map to the code

| Scenario from your plan | Where it runs | What it proves |
|---|---|---|
| An attorney creates a contract review skill | `demo_integrations.py`, Act 1 | Customer extensibility, delivered through two gates |
| The agent connects to a document system through MCP | `demo.py` scene 1; M2 over HTTP | Integration architecture |
| The agent remembers approved user preferences | `demo.py` scene 7 | Memory management |
| The agent is denied access to another legal matter | `demo.py` scenes 3 and 5; Act 2 step 7 | Enterprise security |
| A malicious document tries to override instructions | `demo.py` scenes 3 and 4; Act 2 step 6 | Agent governance |
| A new skill version fails evaluation and can't ship | `demo.py` scene 6; Act 2 step 5 | Release quality |

## Week 1 (this weekend, about 14 hours): agent architecture and MCP

The goal is to **own** M0 and M2. Work through [WEEK1.md](WEEK1.md) in order:

1. Read and trace (4h). Answer the trace questions without looking at the key.
2. Break it (3h). Make the six mutations and predict which test fails before you run them. Then
   find a mutation no test catches, and write the test.
3. Remote MCP (3h). Read the M2 OAuth flow end to end, then make one extension yourself.
4. Two mock system designs (3h). Use the prompts and rubric in WEEK1.md, out loud, 45 minutes
   each, recorded.
5. Market and company context (1h). Re-read PREP.md §1–2 and say the 90-second pitch out loud.

**Done means:** you can draw the architecture from memory, explain why each guarantee lives in
code and not in a prompt, and make a small change live while explaining it.

## Week 2: skills, memory and security

- **M3, the threat model.** Use STRIDE plus the OWASP Top 10 for LLM applications. Each threat
  gets a row: threat, the control that stops it, the test that proves it, and what is still
  open. Start from `gateway.py`, `memory.py` and the hall-monitor bridge.
- Drill PREP.md designs 1–3 (skills platform, MCP gateway, memory) until each fits in 40 minutes.
- Write 6 of the 12 stories in STORIES.md (multi-tenant platform, security incident, regulated
  release, build vs buy, a hard people call, a turnaround).

## Week 3: evaluation and AI-native engineering

- **M4 is built** (trajectory evals; 17 attacks). Own it: explain each attack's control, and
  why `obfuscated-injection` is detected late but still prevented. The live run with Claude as the
  planner is still open; it costs money, so ask first.
- Own the portfolio review (`workflow.py`): walk the state machine, and explain the 7 review
  findings in REVIEW.md 12–18 as a story about long-running agents.
- Write a one-page engineering operating model: how teams use coding agents with independent
  verification. vigilant-engine is your evidence: the spec is the contract, verification runs on
  the exact commit, and the release approver took no part in the run.
- Practise the demo talk track (PREP.md §8) until it takes 12 minutes.

## Week 4: executive readiness

- Write the remaining 6 stories, and run two mock interviews (technical and executive).
- 30/60/90 plan (PREP.md §7): start narrow, prove each step with evidence, expand.
- Org design: three teams under managers (skills platform, integrations and MCP, memory and
  personalization), plus a shared eval and governance capability. Headcount and investment
  asks for each.
- A résumé pass and a 2-minute executive introduction.

## The interview question bank

| Question | Where the answer starts |
|---|---|
| Design a multi-tenant custom skills platform for 10,000 law firms | PREP.md design 1; `skills.py` |
| Build a secure MCP gateway for enterprise customers | PREP.md design 2; `gateway.py`; M2 |
| Design user and org memory without leaking across legal matters | PREP.md design 3; `memory.py` |
| Skill versioning, backward compatibility and rollback | `skills.py`; the hall-monitor re-approval on prompt change |
| Design a long-running agent workflow with people in the loop | `workflow.py`; REVIEW.md 12–18; the #workflow tab |
| What would you build next, and in what order? | The functional and technical roadmaps above |
| Scale an agent platform while controlling inference cost | PREP.md rapid-fire; hall-monitor's effort and economy tier per agent |
