# CoCounsel Legal: Director interview kit

| File | What it is |
|---|---|
| [OVERVIEW.md](OVERVIEW.md) | **Plain-language project overview for recruiters and hiring teams** |
| [ROADMAP.md](ROADMAP.md) | The 4-week prep plan, milestones and status |
| [WEEK1.md](WEEK1.md) | Week 1 workbook: trace questions with answers, break-it exercises, OAuth, mock designs |
| [docs/architecture.svg](docs/architecture.svg) | The architecture diagram (PNG for slides: docs/architecture.png) |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Functional and technical architecture |
| [docs/PRODUCTION.md](docs/PRODUCTION.md) | What is built toward a real deployment, and what is not |
| [HR_SCREEN.md](HR_SCREEN.md) | Recruiter screen prep: logistics, comp strategy, likely questions, TR values, questions to ask |
| [PREP.md](PREP.md) | The prep guide: the role decoded, product timeline (sourced), 4 system-design drills, rapid-fire answers, leadership positions, questions to ask, 30/60/90 plan, demo talk track, one-week schedule |
| [STORIES.md](STORIES.md) | Template for 12 STAR stories, each mapped to a line in the job description |
| [prototype/](prototype/) | A working reference implementation of the layer this role owns |

## The prototype: `counsel_ext`

This is a small, dependency-free Python version of the **adaptability layer** of a legal AI agent. It has customer skills, MCP integrations, and user/org/matter memory, and all three share **one permission model, one audit log and one eval gate**.

![Architecture](docs/architecture.svg)

```bash
cd prototype
python3 demo.py                                  # narrated 9-scene walkthrough (offline, deterministic)
python3 -m unittest discover -s tests -v         # 151 tests without extras (10 more skipped)
python3 redteam.py -v                            # adversarial suite: 17 attacks, prevented vs detected
python3 site_export.py                           # re-record the console in site/ (public copy: keeplearnin.github.io/governed-legal-agent)
COUNSEL_TRANSPORT=http python3 -m unittest discover -s tests   # the same suite over Streamable HTTP + OAuth 2.1
python3 demo.py --live                           # optional: Claude as the planner (pip install anthropic; ant auth login)
```

### Connected to hall-monitor and vigilant-engine (optional extras)

```bash
uv venv .venv && uv pip install -r requirements-integrations.txt   # see that file for vigilant-engine
.venv/bin/python demo_integrations.py            # Act 1: vigilant-engine delivers a skill. Act 2: hall-monitor governs one
.venv/bin/python -m unittest discover -s tests   # all 161 tests
```

### Architecture (text version)

```
            ┌───────────────────────── Agent (agent.py) ─────────────────────────┐
 request ──▶│ matter check → resolve skill version → recall memory → build context│
            │   policy  >  skill instructions  >  memory  >  tool output (data)   │
            │ planner: ScriptedPlanner (evals/tests) | ClaudePlanner (manual loop)│
            └──────────────┬───────────────────────────────┬─────────────────────┘
                           │ every tool call               │ recall / propose
                ┌──────────▼──────────┐              ┌─────▼──────────┐
                │ Gateway (gateway.py) │              │ Memory         │
                │ scope ∩ approval ∩   │              │ user/org/matter│
                │ consent, hash pins,  │              │ guards, expiry │
                │ wall post-filter,    │              │ inspect/forget │
                │ write confirmation,  │              └────────────────┘
                │ injection flags,     │
                │ rate limit, tokens   │──── MCP JSON-RPC over stdio ──▶ DocVault (mock DMS)
                └──────────────────────┘
   Skills registry (skills.py): versions, lifecycle, visibility, four-eyes, rollback
   Eval gate (evals.py): deterministic checks + judge hook, criticals, regression
   Policy (policy.py) + Tenancy (tenancy.py: orgs, roles, matters, ethical walls)
   Audit (audit.py): hash-chained; ids and digests only, never content
```

### What each scene in the demo proves

| # | Scene | Principle |
|---|---|---|
| 1 | Admin installs the MCP connector. No tools are on by default; tools are approved one by one and their definitions are hash-pinned | Least privilege; admin control |
| 2 | Skill drafted, evals run, gate passes. The author can't approve their own org-wide skill | Eval as release gate; four-eyes |
| 3 | The associate gets a cited answer. The over-broad DMS search into a confidential deal is filtered, and the planted injection is flagged | Defense in depth; don't trust the third party to enforce walls |
| 4 | A "gullible" model obeys the injection and tries to exfiltrate. The gateway denies it | Guarantees live in code, not prompts |
| 5 | A screened lawyer is stopped before any call leaves the boundary | Ethical walls |
| 6 | v1.1 drops citations and is blocked on regression. v1.2 asks for an unapproved tool and is blocked | No silent regressions; declared scopes |
| 7 | Memory: consented, used, inspected, deleted. An SSN and client facts are refused, and org memory needs approval | Start narrow, user control, confidentiality |
| 8 | The vendor changes a tool description. The approval is revoked automatically | MCP rug-pull defense |
| 9 | Audit chain verifies, and tampering is detected | Accountability |

### What is mocked vs. what I'd build for production

| Prototype | Production |
|---|---|
| In-memory stores | Postgres with row-level tenant isolation; per-tenant keys (BYOK for large firms) |
| OAuth 2.1 with a mock IdP (HMAC-signed tokens); static tokens over stdio | The firm's IdP with JWKS-verified asymmetric tokens, KMS-encrypted vault, revocation, step-up consent |
| stdio, or Streamable HTTP on loopback | Remote servers over TLS; egress allow-list; per-connector circuit breakers and SLOs |
| Re-list tools on every call for hash checks | `notifications/tools/list_changed` plus a TTL cache; re-approval workflow in the admin console |
| Regex injection flags | Classifier plus provenance tagging; the action layer stays the hard guarantee |
| Lexical memory recall | Embedding search inside tenant/matter partitions; recall-precision metrics; legal-hold export |
| Deterministic checks plus judge hook | LLM judge calibrated against SME labels (track agreement), tiered runs (fast on every change, full suite nightly and before release, and on model upgrades) |
| In-process rate limit | Distributed per-tenant quotas, plus an inference cost budget per feature |
| Rules in code (`RBAC`) | Policies as data (Cedar/OPA) that admins tune within platform limits |
