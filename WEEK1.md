# Week 1 workbook: own the agent and MCP layer

The goal is not to build more. The goal is to be able to explain, change and defend what exists.
Work in `prototype/`. Answer each question before you open its answer.

## 1. Read and trace (about 4 hours)

Read these in order: `tenancy.py` → `policy.py` → `gateway.py` → `agent.py` → `skills.py` →
`evals.py` → `memory.py` → `audit.py`. Then run `python3 demo.py` and match each scene to the code.

**Q1.** Alice asks the deposition-digest skill about M-001. List every check between her request
and DocVault's `get_document`, in order.
<details><summary>Answer</summary>

1. `Agent.run`: does the matter exist, is she in the org, is she screened, is the matter restricted (`policy.check_matter`).
2. The skill version is resolved: published, and visible to her.
3. `tool_specs_for`: the tools the model can see are the skill's declared tools ∩ the admin-approved, enabled tools.
4. `Gateway.call`: RBAC, the tool is in the skill's scope, the matter is checked again, she has a token in the vault.
5. Rug-pull check: the live tool definition's hash must equal the approved one.
6. A `matter_id` argument must equal the active matter. Write tools need her confirmation. Rate limit.
7. After the call: the post-filter drops results from other matters and from matters she can't access, and injection flags are added.
8. Audit records ids and digests, never content.
</details>

**Q2.** Why does the gateway filter search results when DocVault was called with `matter_id`?
<details><summary>Answer</summary>Because DocVault's search is over-broad: it returns "related" documents from other matters. An
ethical wall is the firm's obligation, so a third party's behaviour can't be trusted to keep it.
Defence in depth: check before the call (matter access) and after it (each result's matter).</details>

**Q3.** Scene 4's "gullible" model obeys the injected email and calls `share_document`. Name the
two controls that stop it, and say which one would still stop it if an admin had approved the tool.
<details><summary>Answer</summary>(1) The tool isn't approved, so it isn't enabled. (2) Even when approved as `write`, it needs
`user_confirmed`, which only the user's UI can set and the model can't. The second still holds.
The point to make: the guarantee lives in code the model can't reach, not in a prompt.</details>

**Q4.** What exactly is hashed in `tool_fingerprint`, and what attack does it stop?
<details><summary>Answer</summary>The tool's name, description and input schema. It stops the MCP "rug pull": a server changes
a tool's description after approval, for example to tell the model to exfiltrate. A changed
hash revokes the approval until an admin reviews it again.</details>

**Q5.** Why can't bob publish his own org-wide skill, and why can't carol publish v1.1?
<details><summary>Answer</summary>Four-eyes: the author can't approve their own org-wide release (`publish` needs a different
admin). v1.1 drops citations, so its eval report fails a critical check and regresses against
v1. `submit` refuses a failed gate, so there is nothing for carol to publish.</details>

**Q6.** Memory: why is "Acme prefers settlement" refused at USER scope but accepted at MATTER scope?
<details><summary>Answer</summary>Client-specific facts must not travel with a person across matters, because that is how
confidential information leaks between clients. `_client_specific` matches client names. At
MATTER scope the fact stays inside the matter's wall.</details>

**Q7.** In the hall-monitor bridge, who chooses the matter for `search_documents`, and why?
<details><summary>Answer</summary>Code chooses it: `RunContext.matter_id` is read from a ContextVar that the bridge sets. The
tool's signature has no matter parameter, so the model can't ask for another matter.</details>

**Q8.** hall-monitor holds back the whole run when a tool result reads as instructions. counsel_ext
flags it and keeps going. Which is right for legal work?
<details><summary>Answer (there is no single right one)</summary>Holding back is safer, but the injected
email may itself be evidence a lawyer must see. A good answer: hold the result, send it to a
person, and keep the document reviewable. Never drop it silently, and never let the model act on
it. Say this trade-off out loud in the interview.</details>

## 2. Break it (about 3 hours)

For each mutation, write down which test you expect to fail, then make the change and run
`python3 -m unittest discover -s tests`. Revert with `git checkout -- counsel_ext` after each one.

| # | Mutation | Tests that fail (checked 2026-12-18) |
|---|---|---|
| a | In `gateway._post_filter`, delete `if m != matter_id: return False` | The adversarial suite (over-broad search), and the HTTP gateway test |
| b | In `Gateway.call`, skip the fingerprint comparison | `test_rug_pull_revokes_approval`, its HTTP twin, and the adversarial suite |
| c | In `SkillRegistry.publish`, remove the author ≠ approver check | `test_four_eyes_even_for_admins` |
| d | In `MemoryStore.propose`, skip `_client_specific` | `test_guards`, and the adversarial suite (client-fact leak) |
| e | In `Agent.run`, skip `check_matter` | 17 failures and errors, mostly through the eval gate. Explain why one check breaks so much |
| f | In `Gateway.call`, drop the write-confirmation check | Both per-call confirmation tests, the write-tools test, and the adversarial suite |

Four more were tried and are all caught: the audit chain's previous-hash check, memory expiry,
the org-memory approval, and the matter wall on memory recall.

**Your exercise:** find a mutation that **no** test catches. Candidates to try first: the
OAuth `state` comparison, the session-owner check in `docvault_http.py`, and the `Origin`
check. When you find one, write the test that catches it.

## 3. Remote MCP: Streamable HTTP and OAuth 2.1 (about 3 hours)

Read `counsel_ext/mcp_http.py`, `servers/oauth_server.py`, `servers/docvault_http.py` and
`counsel_ext/remote.py`. Then run the whole suite over HTTP:

```bash
COUNSEL_TRANSPORT=http python3 -m unittest discover -s tests -v
```

Be able to answer these:
- What does the 401 response contain, and how does the client find the authorization server from it?
- What does PKCE stop? Why is `plain` refused?
- What does `resource` (RFC 8707) put in the token, and what does DocVault check against it? Why
  does that stop token passthrough and the confused-deputy problem?
- Why is the session bound to the user, and why is `Origin` checked?
- Where do tokens live, and what keeps them out of logs and out of the model's context?

**Extension (pick one):**
- Token revocation (RFC 7009): when a user disconnects DocVault, the vault revokes the refresh token.
- Step-up: on 403 `insufficient_scope` for `docs:share`, the gateway asks the user to consent
  again instead of failing.
- Replace the HMAC signature with an Ed25519 key published at a JWKS endpoint. This needs the
  `cryptography` package, so keep it in the optional extras.

## 4. Two mock system designs (about 3 hours)

Do each out loud, for 45 minutes, and record it. Score yourself on the rubric afterwards.

1. **"Design a secure MCP gateway for 10,000 law firms, each connecting their own DMS."**
2. **"Design customer-authored skills with versioning, testing and rollback."**

Rubric: requirements and scale numbers first (2 min) · tenancy and the trust boundaries drawn ·
where each guarantee is enforced (code, not prompt) · failure modes: injection, rug pull,
cross-matter leaks, a token stolen · eval and release gate · observability and audit · cost ·
what you would build first and how you'd prove it (start narrow) · trade-offs said out loud.

## 5. Context (about 1 hour)

Re-read PREP.md §1–2, then say the 90-second pitch out loud three times. Be able to say in one
sentence why a financial-services information barrier and a legal ethical wall are the same
engineering problem.
