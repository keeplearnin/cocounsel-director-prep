# Director, Software Engineering — CoCounsel Legal: Interview Prep

> Goal: walk in as the person who has *already thought hard about their exact problem* — and has a working prototype to prove it (`prototype/`, see [README](README.md)).

---

## 1. Decode the role in one sentence

**You own the "adaptability layer" of CoCounsel Legal:** customer skills, MCP / third-party integrations, and user + org memory — plus the security model and eval gates that make all three safe enough for privileged legal data.

Everything in the JD maps to five nouns. Learn to say them in this order:

| Pillar | What they need | The hard problem underneath |
|---|---|---|
| **Skills** | Customers author, test, version, share, retire skills | Instruction fidelity + versioning + "who can publish to the whole firm?" |
| **Integrations (MCP)** | Connect DMS (iManage etc.), CRM, billing… safely at scale | Delegated auth, least privilege, tool poisoning, ethical walls across systems |
| **Memory** | User + org memory; "start narrow, prove with evidence, expand" | Confidentiality leakage across matters/clients; user control; retention |
| **Trust** | Least-privilege, audit, admin controls, security/privacy incidents | Confused-deputy, prompt injection via documents, privilege waiver risk |
| **Evals** | Evaluation as a release gate with Science + SMEs | Turning lawyer judgment into repeatable, gating checks |

Plus the leadership wrapper: multiple teams, managers-of-managers, budget (people + cloud + **inference**), DORA, on-call, and **≥30% hands-on with AI coding agents**.

## 2. What you should know about the product (verified Dec 2026)

- **Aug 2025** — CoCounsel Legal launched with **Deep Research** (agentic research grounded in Westlaw / Practical Law; plan → execute → report, plan is reviewable) and **guided workflows** (e.g. complaint drafting, deposition review). ([TR press release](https://www.thomsonreuters.com/en/press-releases/2025/august/thomson-reuters-launches-cocounsel-legal-transforming-legal-work-with-agentic-ai-and-deep-research), [LawNext](https://www.lawnext.com/2025/08/thomson-reuters-launches-cocounsel-legal))
- **Mar 2026** — "Rebuilding for the agent era": shift **from routing to fixed skills → an agent that plans per request**, picks tools, retrieves authoritative content. Eval moved from per-skill success rates to **end-to-end task completion** (they cite ~76% on hundreds of real legal tasks, SME-reviewed; self-reported). Says "model agnostic." CTO Joel Hron is the named voice. Roadmap: third-party integrations, firm-level customization, matter-based workspaces. ([TR post](https://www.thomsonreuters.com/en-us/posts/innovation/rebuilding-for-the-agent-era-the-next-generation-of-cocounsel-legal/))
- **Jun 2026** — Early access; **CoCounsel Legal reachable from inside Claude via MCP**. ([TR post](https://www.thomsonreuters.com/en-us/posts/innovation/the-next-generation-of-cocounsel-legal-is-here-and-early-access-starts-now/))
- **Aug 2026** — Next-gen CoCounsel Legal **GA** as a fully agentic product. ([TR press release](https://www.thomsonreuters.com/en/press-releases/2026/august/thomson-reuters-launches-next-generation-of-cocounsel-legal-the-ai-ecosystem-built-for-legal-professionals)) Renewed **iManage** partnership with **planned MCP integration** (iManage's MCP into CoCounsel, HighQ, Noetica) — "build on the permissions firms already have." ([TR post](https://www.thomsonreuters.com/en-us/posts/innovation/making-legal-ai-work-with-the-systems-firms-already-trust/))
- Monthly release notes exist (Jun / Aug / Sep 2026) — **skim the last three before the interview** ([Aug 2026 releases](https://www.thomsonreuters.com/en-us/posts/innovation/cocounsel-legal-august-2026-releases/)).
- Unverified: one search summary claimed it's built on Anthropic's Claude Agent SDK; TR's own post says "model agnostic." **Don't assert a vendor — ask.**
- Context: TR acquired Casetext (original CoCounsel) in 2023. >1M CoCounsel users (TR claim).

**So what?** They moved from *skills-as-product* to *agent-that-plans*. Your org makes that agent **adaptable to each firm** without breaking trust. "Customer skills" now means *instructions + tool scopes + evals that the planning agent loads*, not hard-coded workflows. Say this out loud — it shows you read the architecture shift.

## 3. Your 90-second pitch (fill in the brackets)

> "I've spent [N] years building platforms other people extend — most recently [platform], where [customers/teams] built [X] on top of it. For the last [2–3] years I've been hands-on with LLM agents: [tool use / memory / retrieval thing you built], and I learned where they fail — [one sharp failure: e.g. tool outputs hijacking instructions, memory leaking across tenants]. I lead [N] teams through [M] managers, we own what we run with [SLOs/on-call], and I build with coding agents daily — [one concrete norm you set, e.g. 'agent PRs need a human-written test plan']. For this role, I'd start by making skills, MCP connectors and memory one coherent extension model with a single permission + audit spine, and making evals the gate for all of it. I actually built a small version of that to think it through — happy to show it."

## 4. Story bank — prepare 12, one per row

Use STAR + **a number** + **what you'd do differently**. Each maps to a JD line they will probe.

| # | Prompt they'll use | Story you need | JD line |
|---|---|---|---|
| 1 | "Tell me about building through managers." | Grew an org; hired/developed a manager; what you delegated | Lead multiple teams, leadership layer |
| 2 | "A hard performance/calibration call." | Underperformer or mis-leveled senior; how you decided, outcome | Performance, calibration |
| 3 | "An agent feature that failed in production." | LLM failure mode you hit + the fix (eval, guardrail, design change) | Practical sense of where agents fail |
| 4 | "A platform customers extended." | Plugin/skills/workflow system; versioning & breaking changes | Platforms customers configure |
| 5 | "A third-party integration that went wrong." | Auth / rate limit / data mismatch / partner outage | Integrations, MCP |
| 6 | "Hardest security issue you owned." | Third-party access to customer data; how you worked with Security | Security issues, customer data |
| 7 | "How do you know AI output is good enough to ship?" | Evals in CI / release gate, SMEs, a time the gate stopped a bad release | Eval as release gate |
| 8 | "How does your team use coding agents?" | Concrete norms, what you measured, what went wrong | AI-native engineering |
| 9 | "Strategy under ambiguity." | Set direction with little info; re-planned on evidence | Strategic planning |
| 10 | "Build vs buy." | Real decision with cost numbers; would you reverse it? | Build/buy/partner |
| 11 | "A major incident." | You in the escalation path; postmortem; systemic fix | On-call, SLOs, incidents |
| 12 | "Convince an exec of a trade-off." | Speed vs quality/security; how you framed it in business terms | Stakeholder comms |

Write them in [STORIES.md](STORIES.md) (template there). Rehearse each out loud in ≤2 minutes.

## 5. System-design drills (expect at least one of these)

For each: **clarify → requirements (incl. non-functional: confidentiality!) → API/data model → trust model → failure modes → evals → rollout → metrics.** The prototype implements a slice of all four — reference it.

### 5.1 Design customer-authored skills

- **A skill = versioned bundle**: instructions, declared tool scopes, input schema, eval suite, owner, visibility (private → group → org). Immutable versions, semver.
- **Lifecycle**: draft → in review → published → deprecated → retired. Rollback = re-pin previous published version (instant, no rebuild).
- **Publishing to the org** requires: eval gate pass + **four-eyes** (approver ≠ author) + skill author role. Private skills: lighter gate (author self-tests in a test chat).
- **Least privilege by declaration**: a skill can only use tools it declares ∩ tools the org enabled ∩ tools the user has consented to. Publish blocks if it requests tools the org hasn't enabled.
- **Instruction precedence**: platform policy > org admin policy > skill > user request > retrieved content/tool output (data, never instructions).
- **Non-engineer authoring** (preferred qual): test chat with fixtures, side-by-side diff of outputs between versions, "convert this chat into an eval case" button.
- **Failure modes**: skill instructions conflicting with platform policy; prompt bloat across many skills (context budget → load skill bodies on demand, index by description); silent regressions when the base model changes (re-run all published skills' evals on model upgrade — **model upgrades are releases too**).
- **Metrics**: skills created/published, weekly active skills, eval pass rate, rollback count, % runs using a custom skill, time-to-first-published-skill per firm.

### 5.2 Design MCP / third-party integrations at enterprise scale

- **Gateway pattern**: the agent never talks to a connector directly. All calls go through an integration gateway that does authZ, scope checks, token injection, rate limits, result filtering, audit.
- **Auth**: per-user delegated OAuth (MCP spec uses OAuth 2.1; tokens are audience-bound to the MCP server). **Never pass through the user's CoCounsel token to a third party** (the spec forbids token passthrough). Tokens in a vault (KMS), never in model context.
- **Admin controls**: org admin installs connector, approves *individual tools* (read tools on, write tools off by default), sets which groups can use it.
- **Tool poisoning / rug-pull**: pin a hash of each tool's name+description+schema at approval time; if the server changes it, block and require re-approval. Treat tool descriptions as untrusted text.
- **Prompt injection via tool output**: wrap tool results as untrusted data, scan for instruction-like content, never let tool output trigger a write tool without user confirmation.
- **Ethical walls across systems**: don't rely only on the DMS to enforce them — post-filter every result against TR's own matter/wall model (defense in depth). Prefer to inherit the source system's ACLs (iManage) **and** apply your own.
- **Write actions**: require explicit human confirmation, idempotency keys, show a diff/preview.
- **Scale/reliability**: per-connector circuit breakers, timeouts, retries with backoff, per-tenant rate limits; connectors are an SLO dependency — degrade gracefully ("DMS unavailable, answering from Westlaw only").
- **Build/buy/partner**: build the gateway + policy (core trust IP); partner for connectors (iManage builds its MCP server); buy for commodity (secrets/KMS, observability).
- **Failure stories to have ready**: confused-deputy (agent uses a firm-wide service account to read docs the user can't), over-broad scopes, partner API changes breaking schemas.

### 5.3 Design user + org memory ("start narrow, prove with evidence, expand")

- **Phase 1 — user preferences only** (format, tone, jurisdiction defaults). Explicit save ("remember that…") + suggested saves the user confirms. No client facts.
- **Phase 2 — org knowledge**: firm style guides, playbooks, "how we do X." Writes require admin approval.
- **Phase 3 — matter-scoped memory**: facts about a matter live *inside* the matter boundary and inherit its ethical walls. **Never promote matter facts to user/org scope.**
- **Every item has provenance** (where it came from), scope, owner, retention/expiry, status.
- **User control**: "what do you remember about me?" (inspect), edit, delete, pause. **Admin control**: enable/disable per scope, retention policy, purge, export for legal hold/eDiscovery.
- **Guardrails on write**: block PII/secrets; block privileged/client-confidential content outside matter scope.
- **Evidence to expand**: recall precision (did a recalled memory get used?), correction rate (user edits/deletes), task success with vs without memory (A/B), zero cross-matter leakage incidents (red-team eval).
- **Why legal is different**: a memory leak across clients isn't a bug, it's potentially a **conflict-of-interest / confidentiality breach** and could jeopardize privilege. That's why narrow-first is correct, not timid.

### 5.4 Make evaluation a release gate

- **Eval suite per skill** + **platform suite** for agent behavior (tool selection, refusal correctness, injection resistance, wall enforcement).
- **Check types**: deterministic (must cite, must call tool X, never call write tool, max tool calls, format), LLM-as-judge with rubric (calibrated against SME labels — track judge/SME agreement), SME spot review for high-stakes skills.
- **Gate = thresholds + zero critical failures + no regression vs current version** beyond tolerance.
- **What triggers the gate**: skill version publish, prompt/policy change, model upgrade, connector schema change.
- **SME loop**: lawyers label a gold set; disagreements become new cases; failures in production become regression cases ("every incident becomes an eval").
- **Cost**: evals cost inference — tier them (fast deterministic on every change, full judge run nightly / pre-release).

## 6. Technical rapid-fire — have a crisp answer

- **MCP basics**: JSON-RPC 2.0; primitives = tools, resources, prompts; transports = stdio and Streamable HTTP; capability negotiation in `initialize`; authorization via OAuth 2.1 for HTTP servers.
- **MCP security risks**: tool poisoning, rug-pull, confused deputy, token passthrough, over-broad scopes, prompt injection via results, data exfiltration through write tools (e.g. "email this").
- **Where agents fail**: tool selection errors, compounding errors in long loops, instruction drift as context grows, over-trusting retrieved text, hallucinated citations, ignoring negative instructions, cost/latency blowups, non-determinism breaking tests.
- **Multi-tenancy**: tenant id on every row/key, row-level security, per-tenant encryption keys (BYOK for big firms), noisy-neighbor limits, tenant-scoped caches (prompt caches too!).
- **Legal-specific**: ethical walls / information barriers, conflicts, privilege & work product, client data residency, legal hold, outside counsel guidelines restricting AI use, audit trails for bar/regulator inquiries, zero data retention with model vendors.
- **Context management**: load skill bodies lazily, summarize/compact long histories, keep tool outputs out of context once used, cache stable prefixes.
- **Observability for agents**: trace per run (plan, each tool call, latency, tokens, cost, decision reasons), redact content in logs, sample for review.
- **DORA**: deploy frequency, lead time, change failure rate, time to restore — plus for AI: eval pass rate trend, cost per successful task, escaped-defect rate.

## 7. Leadership questions — your positions

- **AI-native norms you'd set**: (1) agents write code, humans own it — author is accountable; (2) every agent PR has tests and a human-readable test plan; (3) reviewers review intent + tests, not just diff; (4) security-sensitive paths (auth, permissions, data access) get human-authored design + mandatory second reviewer; (5) measure: change failure rate and review time before/after, not lines of code.
- **Org shape**: one team per pillar (Skills platform, Integrations/Gateway, Memory) + a shared **Trust & Evals** capability (or embed with Science). Shared primitives: identity/policy, audit, eval harness. Avoid each team building its own permission model.
- **Hiring**: seniors who've shipped LLM features *and* operated services; screen with a take-home that includes verifying agent-written code.
- **Budget**: inference is a variable cost per customer action — track **cost per successful task**, set per-feature budgets, choose model tier per step, cache aggressively; evals are part of the cost envelope.
- **Funding by checkpoints**: 6-week bets with a pre-declared success metric; kill or expand on evidence (mirrors "start narrow, prove, expand").
- **Partners**: Agent Core owns the loop; you own extension points. Make the contract explicit (skill format, tool interface, memory API, policy hooks) so you don't fork the agent.

## 8. Questions to ask them (pick 5)

1. Where does the boundary sit between Agent Core and this team — who owns the planner vs. skill loading vs. tool execution?
2. How are skills represented in the planning agent today — prompt fragments, tools, sub-agents?
3. What's the current state of the iManage MCP integration, and who owns enforcing ethical walls when data crosses systems?
4. What does the eval pipeline gate today? What's an example of a release it blocked?
5. Is memory live for any customers, and what evidence would justify org-level memory?
6. What's the inference cost model — per-seat pricing vs. per-task cost — and who owns the envelope?
7. How large is the org on day one, how many managers, and what's the hiring plan for 2027?
8. What would make this hire a clear success at 12 months?
9. How do beta customers (firms / legal departments) give feedback — is there a design partner program?
10. How do your teams use coding agents today, and what's not working?

## 9. 30 / 60 / 90 (say it if asked "what would you do first?")

- **30 days — learn & map**: 1:1s with every engineer + peers (Agent Core, Science, Security, Platform, Product). Ride along on 3+ customer calls. Read last 5 incident postmortems. Map the trust model end-to-end: who can do what, where it's enforced, where it's audited. Ship one small change yourself with coding agents.
- **60 days — unify the spine**: one policy + audit model across skills, connectors, memory. Eval gate wired for skill publish. Agree the Agent Core ↔ extensions contract. Fix the top reliability risk.
- **90 days — prove & plan**: memory Phase 1 with explicit metrics; first two production MCP connectors behind the gateway with admin tool approval; 2027 plan with headcount, inference budget, and checkpoint-based funding.

## 10. Demo the prototype (if there's a "show us something" moment)

Run `python3 demo.py` from `prototype/`. Talk track (≈5 minutes):

1. "A fictional firm installs a DMS **MCP connector** — note the admin approves **tools individually**, and I **pin a hash** of each tool's definition."
2. "A partner authors a **skill**; it can't publish to the firm until the **eval gate** passes *and* someone else approves."
3. "An associate runs it — the answer is **cited**, and a planted **prompt injection** in a document is caught and quarantined."
4. "A screened lawyer hits the **ethical wall** — denied before any call leaves our boundary, and results are post-filtered anyway."
5. "Version 1.1 drops the citation rule — the gate **blocks the release** on regression."
6. "**Memory**: user preference saved with consent, used, inspected, deleted; an SSN is refused; org memory needs admin approval."
7. "The connector changes a tool description overnight — **rug-pull blocked**."
8. "Everything is in a **hash-chained audit log**; tampering is detected."

Then: "Here's what's *not* production-ready and how I'd harden it" — real OAuth, KMS, durable storage, semantic recall, LLM-judge calibration, distributed rate limits. Saying this unprompted signals judgment.

## 11. Prep schedule (one week)

| Day | Do |
|---|---|
| 1 | Read §1–2; skim TR's last 3 release posts; write the 90s pitch |
| 2 | Draft all 12 stories in STORIES.md |
| 3 | Run the prototype; read `gateway.py` + `skills.py`; be able to explain every check |
| 4 | Whiteboard 5.1 and 5.2 out loud, timed (35 min each) |
| 5 | Whiteboard 5.3 and 5.4; rehearse rapid-fire §6 |
| 6 | Mock interview: leadership stories; record yourself |
| 7 | Rest; final pass on questions to ask (§8) |
