# A governed AI assistant for legal work: project overview

*A plain-language summary for conversations with recruiters and hiring teams. The technical
detail is in [README.md](README.md).*

![Architecture](docs/architecture.png)

## What I built, in one paragraph

To prepare for the Director of Software Engineering role on CoCounsel Legal, I built a working
reference version of the layer that role owns. That layer lets law firms customise an AI legal
assistant without putting client confidentiality at risk. Firms can add their own **skills**
(for example, "review this contract against our playbook"). The assistant can connect to the
firm's **document system**, and it can **remember** approved preferences. Every one of those
features passes through the same permission rules, the same audit trail and the same quality
gate. All the legal data in it is invented for the demo.

## Why this matters for a legal AI product

Lawyers will only use an AI assistant if it can't leak one client's information into another
client's work. Firms also need to control what the AI may do and to prove afterwards what it did.
So the hard problem is not making the AI clever. It is making it **trustworthy enough to
customise**. That is the problem this project works on.

## What it shows, as six short stories

| Situation | What happens | Why it matters |
|---|---|---|
| An attorney's team wants a new contract-review skill | It ships only after automated tests pass, a release manager signs off, and a second person approves it for the firm | Customers can extend the product safely |
| The assistant reads the firm's document system | It connects through a controlled gateway, using each lawyer's own sign-in, and sees only what that lawyer may see | It fits into firms' existing systems |
| A lawyer asks for answers as bullet points | The preference is remembered, the lawyer can view or delete it, and client secrets are refused | Personalisation without creating a privacy risk |
| A lawyer is "walled off" from a case because of a conflict | They are stopped before anything leaves the system | Ethical walls are enforced by software, not by trust |
| A document contains hidden instructions telling the AI to email a confidential report outside the firm | The attempt is flagged or held back, and the AI can't send anything without the lawyer's own confirmation | Protection against the best-known AI attack |
| An updated skill gets worse at citing its sources | It is blocked from release automatically | Quality never silently goes backwards |

There is also an emergency stop: an administrator can switch a skill off for the whole firm
instantly, and restarting it needs a signature.

## How I worked

- **AI-assisted development with independent checks.** I used AI coding tools heavily, and I
  treated their output the way I would treat a new team member's: nothing ships without
  automated tests (59 of them). I also deliberately broke the code to confirm the tests catch
  real faults. That exercise found one gap, which is now a learning exercise.
- **I reused my own open-source projects.** *hall-monitor*, which I built for AI governance in
  regulated financial services, supplies the emergency stop, the sign-offs and the
  tamper-evident log. *vigilant-engine*, my governed delivery pipeline, takes a new skill from
  requirements to a signed release.
- **I started narrow, proved each step with evidence, then expanded.** This is the same
  principle the job description names.

## How my financial-services background carries over

Regulated finance and law share the core problem. Banks keep "information barriers" between
teams; law firms keep "ethical walls" between cases. Both need least-privilege access, a
separation of duties for releases, audit trails that hold up to scrutiny, and the ability to
stop a system the moment something goes wrong. The controls in this project come straight from
that world.

## Talking points for a screening call

- *"I built a working version of the platform layer this role owns, so I could understand the
  problems first-hand, not only describe them."*
- *"Every safety guarantee is enforced in code that the AI can't override. None of it depends
  on the AI following instructions."*
- *"I connected two of my own open-source projects to it: one for run-time governance, one for
  how new capabilities get delivered and approved."*
- *"I lead with evidence: tests, signed approvals and audit trails, not slideware."*
