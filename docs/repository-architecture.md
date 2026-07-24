# Aaroh — GitHub Repository Architecture
### The Source of Truth for How Aaroh Is Built

**Owner:** Gaurav Singh, Head of Product, Aaroh
**Status:** Draft v1.0 — for internal ratification before first public commit
**Companion documents:** *The Constitution of Aaroh — Foundational Edition v1.0*, *Aaroh Engineering Handbook (21 docs)*, *LC-1 Design QA Report*

---

## 1. Repository Philosophy

A repository is not a folder of code. It is the physical shape of how a team thinks. Before Aaroh writes a single line of application code, the repository itself has to encode the same discipline the product promises its users: clarity, evidence, restraint, and care.

Four beliefs shape every decision in this document:

1. **The repo mirrors the Constitution, not the org chart.** Aaroh already has a constitutional definition of health and a hard product invariant — *Understand → Explain → Recommend → Support, never diagnose, never guarantee outcomes.* The repository structure exists to protect that invariant in code, not just in prose. `docs/constitution/` is not a legacy folder to migrate away from — it is the root every other folder answers to.
2. **Documentation is not overhead — it is the product's nervous system.** Aaroh sits close to health. Every undocumented decision is a future liability, a future onboarding cost, or a future regulatory question. Docs are written *before* or *alongside* code, never after.
3. **Regulatory caution is a first-class citizen of the repo, not an afterthought.** Chapters 5 and 7 of the Constitution (commercial principles, clinical/regulatory boundaries) are explicitly marked pending legal review. The repository structure must make it *impossible* to accidentally ship regulated claims, pricing, or clinical guidance without that review having happened — through folder isolation, labels, CODEOWNERS, and PR gates, not just good intentions.
4. **Built for a team of one that will become a team of twenty.** Today, Gaurav owns Product, Design, Engineering direction, AI, and Research. The structure below is deliberately over-specified for a solo founder — every folder has an "owner" role assigned even though one person may currently fill five of those roles. This is intentional: it lets the repo scale without a rewrite the day the second hire joins.

The test for whether something belongs in this repo: *if a new team member, an investor, or a regulator opened this folder cold, would they understand what it's for, who's accountable for it, and what "done" looks like?* If not, it doesn't ship.

---

## 2. Repository Architecture Diagram

```mermaid
flowchart TB
    subgraph Foundation["🏛️ Foundation Layer — governs everything below"]
        CONST["docs/constitution/\nMission · Definition of Health · Product Philosophy"]
    end

    subgraph Think["🧭 Think Layer"]
        PRODUCT["docs/product/\nPRDs · Personas · Decision Log"]
        RESEARCH["docs/research/\nYoga Therapy · Behavioral Science · Competitive"]
        DESIGN["docs/design/\nDesign System · QA Reports"]
        AI["docs/ai/\nModel Cards · Prompt Library · Safety"]
    end

    subgraph Build["🛠️ Build Layer"]
        APPS["apps/\nweb · mobile · admin"]
        SERVICES["services/\nauth · health-engine · ai-orchestrator · payments"]
        DB["database/\npostgres · mongodb · migrations"]
        PKG["packages/\nshared libraries"]
    end

    subgraph Operate["⚙️ Operate Layer"]
        INFRA["infrastructure/\nterraform · docker · k8s"]
        TEST["testing/\ne2e · playwright · qa"]
        SEC["docs/security-privacy/\nthreat models · privacy reviews"]
    end

    subgraph Guard["⚖️ Guard Layer — gates external circulation"]
        LEGAL["docs/legal/\nCh.5 & Ch.7 review · ToS · Privacy Policy"]
    end

    subgraph Reach["📣 Reach Layer"]
        MKT["docs/marketing/\nlaunch · content · brand"]
        ASSETS["design-assets/\nbrand · icons · illustrations"]
    end

    CONST --> PRODUCT & RESEARCH & DESIGN & AI
    PRODUCT --> APPS & SERVICES
    AI --> SERVICES
    DESIGN --> APPS & ASSETS
    SERVICES --> DB
    APPS & SERVICES --> INFRA & TEST & SEC
    SEC --> LEGAL
    LEGAL -.gates.-> MKT
    LEGAL -.gates.-> SERVICES
```

**Reading the diagram:** the Constitution sits at the root and nothing overrides it. The Guard Layer (Legal) is drawn deliberately as a *gate*, not a pipeline stage — it has veto power over the Reach layer (marketing, public launch) and over any commercial code path in Services, echoing the existing rule that pricing and managed-care-network features stay sealed as stubs until Chapters 5 and 7 clear formal review.

---

## 3. Complete Folder Tree

```
aaroh/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── ROADMAP.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── SECURITY.md
├── .github/
│   ├── CODEOWNERS
│   ├── FUNDING.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.yml
│   │   ├── feature_request.yml
│   │   ├── clinical_content_review.yml
│   │   ├── design_qa.yml
│   │   ├── documentation.yml
│   │   └── config.yml
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/
│       ├── ci.yml
│       ├── lint.yml
│       ├── test.yml
│       ├── security-scan.yml
│       ├── docs-build.yml
│       ├── cd-staging.yml
│       └── cd-production.yml
│
├── docs/
│   ├── constitution/
│   │   ├── 00-north-star.md
│   │   ├── 01-mission-vision-principles.md
│   │   ├── 02-definition-of-health.md
│   │   ├── 03-product-philosophy.md          # Understand→Explain→Recommend→Support
│   │   ├── 04-user-trust-principles.md
│   │   ├── 05-clinical-regulatory-boundaries.md   ⚠️ LEGAL REVIEW REQUIRED
│   │   ├── 06-privacy-by-design.md
│   │   ├── 07-commercial-principles.md            ⚠️ LEGAL REVIEW REQUIRED
│   │   └── CHANGE_HISTORY.md
│   │
│   ├── product/
│   │   ├── prd/
│   │   │   └── PRD-<feature-slug>.md
│   │   ├── personas/
│   │   ├── journeys/
│   │   ├── decision-log/
│   │   │   └── ADR-<n>-<slug>.md              # product-level decision records
│   │   ├── metrics/
│   │   │   ├── north-star-metric.md            # e.g. Healing Score engagement
│   │   │   └── healing-score-formula.md         # sleep 35% / stress trend 40% / streak 25%
│   │   └── backlog/
│   │       ├── product-backlog.md
│   │       └── engineering-backlog.md
│   │
│   ├── research/
│   │   ├── yoga-therapy/
│   │   │   └── kumbhaka-breathing-interventions.md
│   │   ├── behavioral-science/
│   │   ├── competitive-analysis/
│   │   └── user-research/
│   │
│   ├── design/
│   │   ├── design-system/
│   │   │   ├── color-palette.md                 # bone / forest-green / gold
│   │   │   ├── typography.md                    # Source Serif 4 + Geist
│   │   │   └── components.md
│   │   ├── qa-reports/
│   │   │   └── LC-1-design-qa-report.md          # 37 screens, 304 interactive elements
│   │   └── prototypes/
│   │       └── lc-1/
│   │
│   ├── engineering/
│   │   ├── handbook/                             # existing 21-document handbook
│   │   ├── architecture/
│   │   │   ├── system-architecture.md
│   │   │   └── data-flow-diagrams.md
│   │   ├── api-reference/
│   │   └── adr/                                  # technical Architecture Decision Records
│   │
│   ├── ai/
│   │   ├── model-cards/
│   │   ├── prompt-library/
│   │   ├── safety/
│   │   │   ├── safety-trigger-thresholds.md
│   │   │   └── crisis-escalation-protocol.md      # Tele MANAS 1-800-891-4416 etc.
│   │   └── evaluation/
│   │
│   ├── security-privacy/
│   │   ├── threat-model.md
│   │   ├── data-classification.md
│   │   └── privacy-impact-assessments/
│   │
│   ├── legal/                                     ⚠️ ACCESS-RESTRICTED
│   │   ├── ch5-ch7-citation-pass-tracker.md
│   │   ├── terms-of-service.md
│   │   ├── privacy-policy.md
│   │   └── practitioner-agreements/
│   │
│   ├── marketing/
│   │   ├── brand-guidelines.md
│   │   ├── launch-plan.md
│   │   └── content-calendar.md
│   │
│   └── operations/
│       ├── onboarding.md
│       ├── vendor-list.md                         # e.g. Razorpay
│       └── incident-response.md
│
├── apps/
│   ├── web/                                       # Aaroh website (currently Lovable-hosted)
│   ├── mobile/
│   └── admin/                                     # internal ops console
│
├── services/
│   ├── api-gateway/
│   ├── auth-service/
│   ├── health-engine/                             # Healing Score, Wellness Map
│   ├── ai-orchestrator/                            # Understand→Explain→Recommend→Support loop
│   ├── practitioner-service/                       # practitioner directory
│   ├── content-service/                            # 48-action content library
│   ├── notification-service/
│   └── payments-service/                           🔒 stub-only until Ch.7 clears
│
├── packages/
│   ├── ui-components/
│   ├── shared-types/
│   └── config/
│
├── database/
│   ├── postgres/
│   │   └── migrations/
│   ├── mongodb/
│   │   └── schemas/
│   └── seed-data/
│
├── infrastructure/
│   ├── terraform/
│   ├── docker/
│   ├── kubernetes/
│   └── ci-cd/
│
├── design-assets/
│   ├── brand/
│   ├── figma-exports/
│   ├── icons/
│   └── illustrations/
│
├── content/
│   ├── wellness-content-library/                   # 48-action library
│   ├── practitioner-directory/                     # 8 consented practitioners
│   └── crisis-resources/                           # verified India helplines
│
├── testing/
│   ├── unit/
│   ├── e2e/
│   ├── playwright/                                 # LC-1 screen verification suite
│   └── qa-reports/
│
├── scripts/
└── tools/
```

---

## 4. Explanation of Every Folder

| Folder | Why It Exists | Owner | When Used |
|---|---|---|---|
| `docs/constitution/` | The non-negotiable root — mission, definition of health, product philosophy. Every other document must trace back here. | Head of Product (Gaurav) | Day 0, and re-read before every major product decision |
| `docs/product/` | Where "what are we building and why" lives — PRDs, personas, journeys, the decision log | PM / Head of Product | Continuous, start of every feature |
| `docs/research/` | Evidence base for Aaroh's differentiator (yoga therapy, behavioral science) so recommendations stay evidence-informed, not invented | Research Lead | Before any new wellness feature or content claim |
| `docs/design/` | Design system source of truth and QA evidence (screens, interaction counts) | Design Lead | Every UI change references this |
| `docs/engineering/` | Technical architecture, API contracts, the existing 21-doc Engineering Handbook | Engineering Lead | Onboarding new engineers, every architecture change |
| `docs/ai/` | How the AI orchestrator behaves, its guardrails, its escalation logic | AI/ML Lead | Every prompt or model change, every safety review |
| `docs/security-privacy/` | Threat models and privacy-by-design evidence, separate from legal so engineering can move without waiting on lawyers for non-regulatory security work | Security Lead | Every service touching PII or health data |
| `docs/legal/` | Isolated, access-restricted home for anything requiring a licensed reviewer before it becomes real — Chapters 5 & 7, ToS, practitioner agreements | Legal Counsel (external, until hired) | Gates commercial launch and public circulation |
| `docs/marketing/` | Brand voice, launch sequencing, content calendar — kept separate from product docs so messaging changes don't require product sign-off and vice versa | Marketing Lead | Pre-launch and ongoing |
| `docs/operations/` | The boring-but-critical stuff: onboarding, vendor list (Razorpay etc.), incident response | Operations | New hires, incidents |
| `apps/` | The actual user-facing surfaces: web, mobile, internal admin console | Engineering | Sprint-level, continuous |
| `services/` | Backend microservices — each isolated so `payments-service` can stay a stub while `health-engine` ships | Engineering | Continuous |
| `packages/` | Shared code (UI components, types, config) to prevent drift between web and mobile | Engineering | Continuous |
| `database/` | Schema and migration history for Postgres (relational, transactional) and MongoDB (flexible content/health-log data) | Engineering | Every schema change |
| `infrastructure/` | Everything needed to deploy and run Aaroh — IaC, containers, CI/CD | DevOps | Deployment, scaling events |
| `design-assets/` | Raw brand and visual assets exported from Figma, separate from `docs/design/` which holds *decisions about* those assets | Design | Every visual refresh |
| `content/` | The actual wellness content library, practitioner directory, and crisis resources — content, not code | Content / Clinical Advisor | Every content update, safety review |
| `testing/` | All test suites, including the Playwright suite that verified the LC-1 prototype's 37 screens | QA / Engineering | Every PR |
| `.github/` | Templates and automation that enforce the process this document describes | Engineering + PM | Every issue, PR, and CI run |
| `scripts/` `tools/` | One-off and recurring developer tooling | Engineering | As needed |

---

## 5. Explanation of Every Document (Key Files)

Rather than list all ~120 files individually, here is the standard for what each *type* of document must contain, with the highest-leverage examples named explicitly.

| Document | Must Contain |
|---|---|
| `docs/constitution/00-north-star.md` | The single sentence that every roadmap decision is measured against — the existing constitutional bridge between Chapter 2 and all product decisions |
| `docs/constitution/03-product-philosophy.md` | The Understand → Explain → Recommend → Support loop, explicitly stated as a hard invariant with examples of what crosses the line into diagnosis |
| `docs/product/prd/PRD-<slug>.md` | Purpose, Background, Goals, Scope, Assumptions, Decisions, References, Future Improvements, Change History (the standard block, applied to a single feature) |
| `docs/product/decision-log/ADR-<n>.md` | Context, decision, alternatives considered, consequences — one file per irreversible or costly decision |
| `docs/ai/safety/safety-trigger-thresholds.md` | Exact conditions under which the AI orchestrator must stop recommending and escalate to a human or crisis resource |
| `docs/ai/safety/crisis-escalation-protocol.md` | The verified helpline list (e.g. Tele MANAS) and the exact UX/API flow that surfaces it |
| `docs/legal/ch5-ch7-citation-pass-tracker.md` | A living checklist of every clinical or commercial claim in the Constitution and its current citation/review status — this file is the single source of truth for "is it safe to make this claim publicly yet" |
| `docs/security-privacy/threat-model.md` | STRIDE-style breakdown per service, updated every time a new service touches health data |
| `README.md` (root) | What Aaroh is, current build status (LC-1 frozen, backend pre-alpha), how to get access, and a clear "this is not a diagnostic tool" disclaimer |
| `CONTRIBUTING.md` | How to propose a change, and — critically for Aaroh — how proposed content changes route through `docs/legal/` and `docs/ai/safety/` before merge |
| `SECURITY.md` | Responsible disclosure process for vulnerabilities, separate from clinical-safety reporting |

---

## 6. Recommended GitHub Labels

**Type:** `type:feature` · `type:bug` · `type:docs` · `type:research` · `type:refactor` · `type:chore` · `type:design`

**Priority:** `P0-blocker` · `P1-high` · `P2-medium` · `P3-low`

**Area:** `area:product` · `area:design` · `area:frontend` · `area:backend` · `area:ai-orchestrator` · `area:health-engine` · `area:infra` · `area:content` · `area:marketing`

**Status:** `status:needs-triage` · `status:in-progress` · `status:blocked` · `status:needs-review` · `status:ready-to-merge`

**Governance (Aaroh-specific — these are the important ones):**
- `regulatory-review-required` — touches Chapter 5 or 7 territory; cannot merge without `docs/legal/` sign-off
- `clinical-content` — touches wellness content, practitioner claims, or the content library; requires clinical advisor review
- `constitutional-alignment-check` — auto-applied when a PR touches `docs/constitution/`
- `breaking-change`
- `good-first-issue`

---

## 7. Recommended GitHub Projects Boards

1. **Aaroh Roadmap** — quarterly, product-level view; columns: Now / Next / Later / Shipped
2. **Engineering Sprint Board** — two-week sprints; columns: Backlog / In Progress / Code Review / QA / Done
3. **Design & Content QA** — tracks screen-by-screen and content-item-by-content-item review status (modeled on the existing LC-1 Design QA Report)
4. **AI Safety & Evaluation** — every prompt/model change and its safety test results
5. **Regulatory & Legal Review** — single board tracking every item in the Ch.5/Ch.7 citation pass, with a visible "blocked / cleared" state
6. **Bug Triage** — rolling, severity-sorted

---

## 8. Recommended Milestones

| Milestone | Status | Description |
|---|---|---|
| M0 — Constitutional Foundation | ✅ Done | 12-source-file, ~156k-word Constitution compiled |
| M1 — LC-1 Prototype Freeze | ✅ Done | 37 screens, 304 interactive elements, Playwright-verified |
| M2 — Engineering Handbook Complete | ✅ Done | 21-document handbook covering React/FastAPI/MongoDB+Postgres stack |
| M3 — Ch.5 & Ch.7 Legal Citation Pass | 🔲 Pending | Formal regulatory/legal review of clinical and commercial claims |
| M4 — Backend Foundation | 🔲 Not started | Auth service, health-engine skeleton, database provisioning |
| M5 — AI Orchestrator v1 | 🔲 Not started | Understand→Explain→Recommend→Support loop implemented with safety triggers live |
| M6 — Closed Beta (non-commercial) | 🔲 Not started | Real users, checkout and managed-care network still stubbed |
| M7 — Commercial Unlock | 🔲 Gated on M3 | Razorpay integration and practitioner network go live |
| M8 — Public Launch | 🔲 Gated on M7 | Repository (or relevant public-facing parts) made public |

---

## 9. Branch Strategy

Trunk-based development, adapted for a small/solo team scaling up:

- `main` — always deployable; protected; requires PR + passing CI
- `staging` — mirrors what's on the staging environment
- `feature/<slug>` — short-lived, branched from `main`
- `fix/<slug>` — bug fixes
- `docs/<slug>` — documentation-only changes (still require review if touching `docs/constitution/` or `docs/legal/`)
- `release/<version>` — cut only at milestone boundaries, used to stabilize before tagging

No long-lived `develop` branch — with a small team, an extra permanent branch adds merge overhead without adding safety. Reintroduce `develop` only once the engineering team exceeds ~6 concurrent contributors.

---

## 10. Versioning Strategy

- **Application code:** Semantic Versioning (`MAJOR.MINOR.PATCH`). Pre-launch, everything ships as `0.x.y`. `1.0.0` is reserved for public launch (M8).
- **Constitutional and legal documents:** Independent versioning, already established (`Foundational Edition v1.0`). Bump `MAJOR` only on a change that alters a hard invariant (e.g., the diagnose/never-diagnose line); `MINOR` for new chapters; `PATCH` for citation/wording fixes.
- **API:** Versioned in the URL path (`/v1/...`), with deprecation notices carried for at least one full minor cycle.
- **CHANGELOG.md:** Follows the [Keep a Changelog](https://keepachangelog.com) format — `Added / Changed / Deprecated / Removed / Fixed / Security` sections per release.

---

## 11. Documentation Standards

Every substantive markdown document uses this block, exactly as already practiced in the Constitution and case-study work:

```
## Purpose
## Background
## Goals
## Scope
## Assumptions
## Decisions
## References
## Future Improvements
## Change History
```

Additional Aaroh-specific rule, carried over from the 90-Day Challenge discipline: **any unverified figure, statistic, or claim must be labeled `ASSUMPTION — VALIDATION REQUIRED`**, with primary-source citations only. No exceptions inside `docs/research/`, `docs/ai/`, or `content/`.

---

## 12. Repository Naming Conventions

- Root repository: `aaroh` — lowercase, no suffix. Avoid `aaroh-app` or `aaroh-monorepo`; the name should read the same way the product name does.
- Companion repos (if split later): `aaroh-<domain>`, e.g. `aaroh-mobile`, `aaroh-infra` — only split out of the monorepo once a domain has its own release cadence.
- Keep `product-management-case-studies` (the 90-Day Challenge repo) fully separate — it is Gaurav's personal case-study portfolio, not part of Aaroh's product surface, and should not be cross-linked from the Aaroh README.

## 13. File Naming Conventions

- Markdown docs: `kebab-case.md` (`healing-score-formula.md`, not `HealingScoreFormula.md`)
- Numbered sequence files (constitution, ADRs): zero-padded prefix — `00-`, `01-`, `02-…` for guaranteed sort order
- PRDs: `PRD-<feature-slug>.md`
- ADRs: `ADR-<n>-<slug>.md`
- Components (code): `PascalCase.tsx`
- Services/utilities (code): `camelCase.ts`
- No spaces, no uppercase directory names, ever.

## 14. Markdown Writing Conventions

- One `#` H1 per file, matching the document title
- Use `##` for the standard Purpose/Background/… block headers, `###` for sub-sections
- Tables over bullet lists whenever comparing more than two attributes
- Every claim that isn't the author's own product decision gets a citation or an `ASSUMPTION — VALIDATION REQUIRED` tag
- Mermaid for diagrams (renders natively on GitHub); avoid embedding raster screenshots of diagrams that can instead be code
- Write in plain, declarative sentences — the Constitution's tone (clear, evidence-informed, unhurried) is the house style for all docs, not just constitutional ones

## 15. Git Commit Conventions

[Conventional Commits](https://www.conventionalcommits.org), scoped to the repo's folders:

```
feat(health-engine): add sleep-consistency component to Healing Score
fix(ai-orchestrator): correct crisis-trigger threshold off-by-one
docs(constitution): add citation for Ch.5 clinical boundary claim
security(auth-service): rotate token signing keys
chore(infra): bump terraform provider version
```

`BREAKING CHANGE:` footer required for anything altering an API contract or a constitutional invariant.

## 16. Pull Request Conventions

Every PR template includes:
- **Summary** — what changed and why
- **Type of change** — feature / fix / docs / refactor / security
- **Constitutional alignment check** — "Does this change respect Understand→Explain→Recommend→Support and never-diagnose?" (Yes/No/N/A)
- **Regulatory flag** — "Does this touch pricing, clinical claims, or the practitioner network (Ch.5/Ch.7 territory)?" If yes, `regulatory-review-required` label auto-requested and `docs/legal/` owner added as required reviewer
- **Testing** — what was run, screenshots for UI changes
- **Screenshots/recordings** for any `apps/` or `design-assets/` change

## 17. Issue Conventions

- Every issue starts from a template (bug / feature / clinical content review / design QA / documentation)
- Bug reports require: expected vs. actual behavior, repro steps, environment
- Clinical content review issues require: the specific claim, the source, and which practitioner/advisor should review it
- All issues get exactly one `type:`, one `area:`, and one `status:` label before leaving triage

## 18. Final Recommendations

1. **Keep the repository private through M3.** Given that Chapters 5 and 7 explicitly require a formal legal/regulatory citation pass before external circulation, the safest default is a private repo (or at minimum, a private `docs/legal/` and `docs/constitution/05-…` / `07-…` submodule) until that pass is complete. Public visibility is a Reach-layer decision, gated the same way commercial features are.
2. **Populate `docs/` before `services/`.** The existing assets — the Constitution, the 21-doc Engineering Handbook, the LC-1 QA Report — map directly onto `docs/constitution/`, `docs/engineering/handbook/`, and `docs/design/qa-reports/`. Migrating those in first gives the repo real substance on day one without writing a line of application code, exactly as this brief intended.
3. **Stand up `docs/legal/ch5-ch7-citation-pass-tracker.md` immediately**, even before a lawyer is engaged. A visible, versioned checklist of every claim needing review turns "pending legal review" from a vague status into a trackable, PR-gateable artifact.
4. **Assign CODEOWNERS early, even to one person.** `docs/legal/` and `docs/constitution/` should require Gaurav's explicit review on every PR from day one — this is cheap now and becomes essential the moment a second contributor joins.
5. **Don't build `payments-service` beyond a stub interface** until M3 clears — build the interface contract now (so `health-engine` and `apps/` can integrate against it), but keep the Razorpay implementation behind a feature flag that defaults off.
6. **Treat `content/wellness-content-library/` and `content/practitioner-directory/` as living, versioned data**, not static docs — every entry needs the same citation discipline as `docs/research/`, since this content is what users will actually act on.
7. **Revisit this document itself at M4** (Backend Foundation) — a repo architecture written before any backend code exists will need at least one honest revision once real services expose real seams.

---

*This document itself follows the standard: see Change History below.*

## Change History

| Version | Date | Change |
|---|---|---|
| v1.0 | 2026-07-24 | Initial repository architecture drafted, prior to any application code |
