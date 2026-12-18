<div align="center">

**🌐 English** · [Português](README.pt.md) · [Español](README.es.md)

<img src="assets/banner-en.svg" alt="Agents in Muse AI — Matheus Mello" width="100%">

*Agent skills I designed and run in production with Muse: reusable playbooks that turn recurring, error-prone workflows into gated, auditable automations — the agent prepares everything, and I keep control of every consequential step.*

<a href="https://www.linkedin.com/in/matheusmello00/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:m.mello00@outlook.com"><img src="https://img.shields.io/badge/Email-Say%20hello-6D1A36?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Email"></a>
<a href="https://wa.me/351920102358"><img src="https://img.shields.io/badge/WhatsApp-Chat-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>

<img src="https://img.shields.io/github/stars/matheusmello00/Agents-in-muse-ai?label=Stars&style=flat-square&color=6B7B3A" alt="Stars">

</div>

---

## 🧭 Start with the automation you need

These skills power real automations in my daily life: a professional-network build on LinkedIn, job applications with tailored CVs, and price monitoring for purchases. They were born from real failures — invalid profile links, a message sent with invented wording, a "deal" that turned out not to be buyable — and each one encodes the fix as a permanent rule.

| Skill | What it does | App |
| --- | --- | --- |
| [`gated_network_outreach`](skills/gated_network_outreach/SKILL.md) | Recurring professional-network outreach with verified links, preview-before-send, and standing batch authorizations | LinkedIn |
| [`linkedin_network_growth`](skills/linkedin_network_growth/SKILL.md) | Grow your LinkedIn network: acceptance sweeps with evidence-based classification, mandatory preview, revalidation at send time | LinkedIn |
| [`job_application_tailored_cv`](skills/job_application_tailored_cv/SKILL.md) | Job applications by email: recruiter+ATS evaluation, honest CV tailoring, two approval gates before sending | E-mail |
| [`price_stock_buyability_gate`](skills/price_stock_buyability_gate/SKILL.md) | Price/stock verification gate: buyability, stock scope, exact variant, and true total before calling anything a deal | Muse |

Each skill folder contains a `SKILL.md` (the playbook the agent follows) and a `skill.yaml` (metadata: name, title, description, category).

## 🧱 Design principles

Every skill in this repository follows the same principles:

1. **Human gates on consequential actions.** Nothing is sent, applied to, or bought without my recorded approval of the exact content.
2. **A register is the state machine.** Every person, application, or product has one explicit state, moved only when the defining action actually happened, with evidence and a timestamp.
3. **Verify, then persist.** A fact checked but not saved counts as unverified. Final URLs, prices, and classifications are stored with their source and check time.
4. **Literal execution.** Approved templates are sent character-for-character, with only the substitutions the script names. Ambiguous cases are flagged, never decided silently.
5. **Stop cleanly.** Platform limits, warnings, or login blocks stop the run immediately and produce an exact partial report — never a workaround.
6. **Send once, confirm visibly.** Uncertain outcomes are reconciled against the conversation/register before any resend, so nobody ever receives a duplicate.

## 🛠️ The skills in detail

### 1. Gated Network Outreach

Runs recurring outreach sweeps on professional networks (LinkedIn) without ever sending the wrong message to the wrong person.

**Workflow**

1. **Verify and save every link** — open the profile, confirm displayed name/role, copy the final address-bar URL after redirects, reopen it to confirm the same person, and save it with source and timestamp. Unopened search-result hrefs and guessed slugs are never used.
2. **Register as state machine** — one row per person (`candidate → verified → awaiting approval → approved → sent / blocked`). Absence of a sent marker never means "sendable".
3. **Preview before send** — scheduled sweeps verify, compose the exact messages from the approved script, and report examples for approval. Invite batches may run under a *standing recorded authorization* naming criteria, batch size, and note policy.
4. **Send exactly once** — compare against the script character-for-character, count pendings before/after, stop immediately on any platform limit, and report sent / awaiting / blocked separately.

```mermaid
flowchart TD
    A[Find candidate] --> B[Open profile and verify name + role]
    B --> C[Copy final URL, reopen to confirm]
    C --> D[Save to register with evidence]
    D --> E{Standing batch authorization covers this person?}
    E -->|Yes, invite batch| F[Send invite during verification visit]
    E -->|No, message send| G[Compose literal message, add to awaiting-approval list]
    G --> H[Preview with examples]
    H --> I{Recorded approval?}
    I -->|Yes| J[Revalidate and send once]
    I -->|No| K[Leave untouched for next run]
    F --> L[Update register + report counts]
    J --> L
```

### 2. LinkedIn Network Growth — Acceptances and Thank-Yous

Grow your LinkedIn network in a controlled way, for any target market or region: detect who accepted an invitation, classify them from their opened profile, and send the approved thank-you message — only after a mandatory preview. You define the audience (recruiters, peers in your field, consultancies, people in your target city); the skill enforces the gates.

**Workflow**

1. **Verify acceptances** — confirm 1st-degree connections against the register; open each new profile and save final URL, headline, role, company, and verification time. People outside the register are flagged, never messaged automatically.
2. **Classify from the opened profile only** — Recruiter (clear recruiting role), Peer (product/agility/delivery), or Ambiguous (consultancy management, unclear HR, compound names). No opened profile means no classification and no language assigned.
3. **Mandatory preview** — compose each message character-for-character from the approved script (only the first-name substitution), show examples, the full recipient list with classification evidence, and flag ambiguous cases.
4. **Send with revalidation** — after recorded approval, reopen each profile and re-check classification against the displayed headline; divergences are held, not sent. Compose with Shift+Enter line breaks, compare against the template, send once, confirm visibly.
5. **Register, sync, report** — update states, sync the dashboard, and report exactly what was sent, held, or left awaiting approval. Monthly: withdraw invites pending over 4 weeks.

```mermaid
flowchart TD
    A[Sweep: check invitations] --> B{Accepted and in register?}
    B -->|No| C[Flag for user decision, send nothing]
    B -->|Yes| D[Open profile, save evidence]
    D --> E{Profile opened?}
    E -->|No| F[Ambiguous on hold, no language]
    E -->|Yes| G[Classify: Recruiter / Peer / Ambiguous]
    G --> H[Compose literal message from script]
    H --> I[Preview: examples + evidence + flags]
    I --> J{Recorded approval?}
    J -->|No| K[Awaiting-approval list carries to next run]
    J -->|Yes| L[Reopen profile, revalidate classification]
    L --> M{Classification still matches?}
    M -->|No| N[Hold person, report divergence]
    M -->|Yes| O[Send once, confirm in conversation]
    O --> P[Update register, sync dashboard, report]
```

### 3. Job Application by Email with a Tailored CV

Job applications by email with a two-gate approval workflow: the agent evaluates and tailors, I approve the CV, then approve the exact email, and only then does anything get sent.

**Workflow**

1. **Read the vacancy** — extract company, role, requirements, language, deadline, and the application email. Never guess requirements or recipients; if no email is shown, ask.
2. **Evaluate as recruiter + ATS** — knockout filters first (eligibility, language, experience, mandatory certifications), then a 100-point score with a requirement→evidence table and gaps classified as fatal / bridgeable / cosmetic. Below 50 or a failed knockout stops the flow.
3. **Tailor honestly** — adapt the right base CV using only real evidence; mirror vacancy terms with truthful synonyms; never invent metrics, tools, or dates. Generate an ATS-safe PDF (single column, standard headings, ≤2 pages) and run a text-extraction test.
4. **Gate 1 — CV approval** — present the PDF with before/after scores, changes, gaps, and risks. The approved PDF is uploaded to your cloud storage (e.g. Google Drive) and verified by listing.
5. **Gate 2 — email approval** — draft a short email (~120 words) with the vacancy title in the subject, 2–3 evidence points, and signature links as full URLs. Show the complete email; any change after approval requires re-approval.
6. **Send and register** — duplicate check first, send via your email provider only after Gate 2, register the send, sync the applications dashboard, and confirm honestly (send confirmation proves dispatch, not delivery).

```mermaid
flowchart TD
    A[Vacancy: photo, text, or link] --> B[Read in full, extract requirements + email]
    B --> C[Recruiter + ATS evaluation]
    C --> D{Knockout failed or score < 50?}
    D -->|Yes| E[Stop and report]
    D -->|No| F[Tailor CV with real evidence only]
    F --> G[Generate PDF + ATS extraction test]
    G --> H[Gate 1: user approves CV]
    H --> I[Upload approved PDF to cloud storage, verify]
    I --> J[Draft email ~120 words]
    J --> K[Gate 2: user approves exact email]
    K --> L[Duplicate check, then send by email]
    L --> M[Register send + sync dashboard + confirm]
```

### 4. Price and Stock Buyability Gate

A verification gate for shopping research and price watches: a stated price or "in stock" label is a lead, not a deal, until every check passes in the same pass.

**Workflow**

1. **Verify buyability** — confirm a live purchase path (add to cart, buy online, reserve, named in-store route). A "notify me" button means *not buyable online*.
2. **State stock scope exactly** — online, delivery, and each named physical store are reported separately; stock at one store is never generalized.
3. **Confirm the exact variant** — model, condition, pack contents, and market requirements (OS included, keyboard layout, compatibility) against every deciding requirement.
4. **Compute the true total** — price plus any required item not in the box (charger, adapter) and shipping/fees; compare against the budget showing both headline and true total.
5. **Present verified vs. unconfirmed separately** — "verified deal" language only when buyability, stock scope, price, variant, and true total were all confirmed together, with the check timestamp. Anything missing a gate item is labeled a lead with the concrete next step. Later corrections are sent promptly, naming the earlier claim.

```mermaid
flowchart TD
    A[Price or stock lead] --> B{Live purchase path?}
    B -->|No| C[Lead only: not buyable online]
    B -->|Yes| D[State exact stock scope]
    D --> E{Exact variant + market requirements confirmed?}
    E -->|No| F[Unconfirmed: name the missing check]
    E -->|Yes| G[Compute true total incl. missing items]
    G --> H{True total within budget?}
    H -->|No| I[Report true total, not a deal]
    H -->|Yes| J[Verified deal: price, scope, total, check time]
```

## 🔌 Works with

[Muse](https://muse.ai), Meta's personal AI agent. Each skill runs with the connections its workflow needs — for example your email provider for job applications, or your signed-in LinkedIn session in the Muse browser for network growth. The skills are plain Markdown playbooks: no API key or external service is needed to read them.

## 📦 Use these skills in your own Muse

Each skill is a self-contained folder (`SKILL.md` + `skill.yaml`). Installing one takes a couple of minutes:

1. **Clone this repository**
   ```bash
   git clone https://github.com/matheusmello00/Agents-in-muse-ai.git
   ```
2. **Add the skill folder to your Muse.** Either copy the folder into your Muse custom-skills directory (`~/workspace/custom-skills/<skill-name>/`), or simply send your Muse the link to the skill's `SKILL.md` and ask: *"Save this as a custom skill for me."* Muse will store it and load it whenever a matching task starts.
3. **Create your own working files.** The skills reference a register (one row per person/application/product, with explicit states) and, where relevant, an approved message script. Ask your Muse to create both from the skill's description, with your audience, your templates, and your approval rules.
4. **Connect what the skill needs** — for example your email provider for job applications, or your signed-in LinkedIn session in the Muse browser for network growth.
5. **Run it with the gates on.** Start with a small pilot batch, review the preview, approve explicitly, and only then let it send. Scheduled runs (daily sweeps, weekly batches, price watches) reference the same skill, so every run follows the same gates and the register carries state between runs.

The patterns — link verification, preview-before-send, two-gate approvals, buyability checks — transfer to any agent automation that touches other people or money. Adapt the audience, templates, and thresholds to your context; keep the gates.

## 👤 Author

Built by [Matheus Mello](https://github.com/matheusmello00) — Senior Product Manager & Agile Coach, 19+ years across product, agile transformation, and IT delivery (payments, AI adoption, large-scale agile governance).

- LinkedIn: [linkedin.com/in/matheusmello00](https://www.linkedin.com/in/matheusmello00)
- Portfolio: [matheusmello.lovable.app](https://matheusmello.lovable.app)
- GitHub: [@matheusmello00](https://github.com/matheusmello00)
