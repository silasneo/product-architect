# Feature Prioritization Matrix

This matrix helps you decide which features belong in your MVP (minimum viable product — the smallest coherent product that tests your core business hypothesis and delivers real value) and which should wait. Most founders start with far more features than they can build well; this template gives you a structured, transparent way to compare features on user value, business value, complexity and risk, then make — and explain — clear priority decisions. Use it after discovery, before or while defining the MVP scope in your PRD, and whenever new feature ideas threaten to expand the scope.

## How to use this file

1. **Work with Mode D — PRD Architect** (say "Switch to Mode D" or "Help me prioritise features"). If you are unsure whether a feature solves a real problem, go back to **Mode B — Product Discovery Strategist** first.
2. **Write down your core hypothesis** at the top. Every priority decision is judged against it.
3. **List every candidate feature**, including ideas from users, co-founders and competitors. Listing a feature is not committing to it.
4. **Score each feature** using the scoring guidance. Score quickly, then discuss outliers.
5. **Assign a priority and MVP decision**, and write a one-line rationale for each.
6. **Challenge every MUST** using the questions below.
7. **Transfer the results** to the MVP scope (Section 12) and Out-of-scope features (Section 13) of the [PRD Template](PRD-Template.md).

---

## Document control

| Field | Value |
|---|---|
| Product name | [Working name] |
| Version | [0.1] |
| Date | [YYYY-MM-DD] |
| Owner | [Your name and role] |
| Status | [Draft / In review / Approved] |
| Scored by | [Names — scoring with at least two people reduces bias] |

---

## Core hypothesis

**The MVP exists to test:** [e.g., "Small salon owners will pay monthly for a tool that automatically refills cancelled slots."]

| Label | Confidence |
|---|---|
| [HYPOTHESIS] | [High / Medium / Low] |

---

## Prioritisation matrix

| Feature | User problem addressed | User value (1–5) | Business value (1–5) | Complexity (1–5) | Risk (1–5) | Priority | MVP decision | Rationale |
|---|---|---|---|---|---|---|---|---|
| [Feature name] | [Pain point or job it solves — link to evidence ID] | [1–5] | [1–5] | [1–5] | [1–5] | [MUST / SHOULD / COULD / LATER] | [In MVP / Not in MVP / Needs validation] | [One sentence] |
| [Write here] | [Write here] | [1–5] | [1–5] | [1–5] | [1–5] | [Write here] | [Write here] | [Write here] |
| [Write here] | [Write here] | [1–5] | [1–5] | [1–5] | [1–5] | [Write here] | [Write here] | [Write here] |
| [Write here] | [Write here] | [1–5] | [1–5] | [1–5] | [1–5] | [Write here] | [Write here] | [Write here] |
| [Write here] | [Write here] | [1–5] | [1–5] | [1–5] | [1–5] | [Write here] | [Write here] | [Write here] |

> Guidance: If you cannot name the user problem a feature addresses, that is a strong sign it should be LATER or removed.

---

## Scoring guidance

### User value (1–5) — how much does this help the target user?

| Score | Meaning |
|---|---|
| 1 | Barely noticeable; nice to have for a few users |
| 2 | Minor convenience |
| 3 | Clearly useful for many users |
| 4 | Solves a significant, frequent pain |
| 5 | Solves the core problem; users would not use the product without it |

Base scores on evidence from your [Product Discovery Workbook](Product-Discovery-Workbook.md) where possible. If a score is a guess, note "(assumption)" in the rationale.

### Business value (1–5) — how much does this help the business succeed?

| Score | Meaning |
|---|---|
| 1 | No clear effect on revenue, retention, learning or growth |
| 3 | Moderate effect, e.g., improves retention or reduces support effort |
| 5 | Directly enables revenue, or is essential to test the core hypothesis |

### Complexity (1–5) — how hard is this to build? (explained for non-technical founders)

Complexity means the time, skill and number of moving parts needed to build and maintain the feature — not how complicated it looks on screen.

| Score | Meaning | Typical signs |
|---|---|---|
| 1 | Very simple | Static content, a simple form, a basic list |
| 2 | Simple | Standard features most tools or frameworks provide (sign-in, basic search, editing a record) |
| 3 | Moderate | Several screens working together, roles and permissions, sending emails or messages |
| 4 | Complex | Payments, calendar syncing, real-time updates, integrating with an API (a way for two software systems to talk to each other) you do not control |
| 5 | Very complex | Custom AI or algorithms, offline syncing, handling sensitive regulated data, large-scale data processing |

> Tip: If you are not technical, ask a developer or your AI assistant for a RECOMMENDATION on complexity — and treat it as an estimate, not a fact. Hidden complexity often lives in edge cases, integrations and data migration.

### Risk (1–5) — how likely is this feature to cause problems?

Consider technical uncertainty, legal or privacy exposure, dependence on third parties, and uncertainty about whether users want it.

| Score | Meaning |
|---|---|
| 1 | Well understood, low stakes |
| 3 | Some unknowns; manageable with care |
| 5 | Major unknowns, external dependencies or legal exposure (mark related items OPEN DECISION or EXTERNAL DEPENDENCY) |

---

## Simple formula option

If you want a single number to help sort the list, use:

**Priority score = (User value + Business value) − ((Complexity + Risk) ÷ 2)**

- The highest possible score is 9 (5 + 5 − 1); the lowest is −3 (1 + 1 − 5).
- Higher scores suggest strong candidates for the MVP; low or negative scores suggest LATER.
- Sort by score, then apply judgement using the guardrails below.

> Guidance: Some teams prefer a ratio such as value ÷ effort. Any formula is fine as long as everyone uses the same one and understands it is only a sorting aid.

---

## Guardrails: scores support judgement, they do not replace it

- **The core hypothesis wins.** A feature with a modest score may still be a MUST if the MVP cannot test the hypothesis without it — for example, taking payment when the hypothesis is about willingness to pay.
- **Do not game the numbers.** If you find yourself adjusting scores to get the answer you wanted, stop and discuss the real reason openly.
- **Watch for "table stakes".** Some features (sign-in, password reset, basic privacy controls) are not exciting but are expected. Include the simplest acceptable version.
- **Low complexity is not a reason to include.** Ten "easy" features still add up to a slow, cluttered MVP.
- **Evidence beats enthusiasm.** A feature one loud user requested is not automatically high value. Check whether it appeared across several interviews.
- **Prefer manual over automated at first.** Many features can be done manually by the founder for early users (a "concierge" approach) before being built.
- **Revisit after learning.** Re-score after each discovery cycle or pilot.

---

## Challenging every MUST

Ask these questions for every feature marked MUST. If the honest answer to the first question is "yes", downgrade it.

1. **Would the product still test the core hypothesis without this?**
2. Could we deliver this manually, with an existing tool, or with a simpler version for the first users?
3. What evidence shows users need this from day one? (List evidence IDs.)
4. What happens if we launch without it — do users fail to get value, or are they just slightly inconvenienced?
5. Does this add a new integration, role, or type of sensitive data? If so, is that cost worth it now?

> Tip: A healthy MVP usually has a small number of MUSTs that together form one complete, end-to-end user journey. If more than half your features are MUST, your scope is probably too large.

---

## MVP decision definitions

| Decision | Meaning |
|---|---|
| **In MVP** | Will be built for the first release. Usually MUST priority. |
| **Not in MVP** | Deliberately excluded from the first release (SHOULD, COULD or LATER). Record it in the PRD's Out-of-scope section. |
| **Needs validation** | We do not yet have enough evidence to decide. Create an experiment (EXP-##) in the [Product Discovery Workbook](Product-Discovery-Workbook.md). |

---

## Illustrative example — a generic appointment booking app

> **Illustrative only.** The scores and decisions below are invented to demonstrate how to use the matrix. They are not research findings and should not be reused as evidence for any real product.

**Core hypothesis (illustrative):** Small independent service businesses will pay monthly for online booking with automatic reminders because it reduces no-shows.

| Feature | User problem addressed | User value | Business value | Complexity | Risk | Score | Priority | MVP decision | Rationale |
|---|---|---|---|---|---|---|---|---|---|
| Client self-booking page | Owners waste time taking bookings by phone | 5 | 5 | 3 | 2 | 7.5 | MUST | In MVP | Core of the hypothesis; without it there is no product. |
| Automatic SMS reminders | No-shows cost owners income | 5 | 5 | 3 | 3 | 7 | MUST | In MVP | Directly tests the "reduces no-shows" claim. |
| Owner calendar view | Owners need to see the day's bookings | 4 | 4 | 2 | 1 | 6.5 | MUST | In MVP | Owners cannot run the day without it; simple version only. |
| Online deposit payments | No-shows; owners want commitment | 4 | 4 | 4 | 4 | 4 | SHOULD | Needs validation | Valuable, but adds a payment integration; test demand first. |
| Waitlist auto-fill | Cancelled slots stay empty | 4 | 3 | 4 | 3 | 3.5 | COULD | Not in MVP | Promising; owner can fill slots manually from a list initially. |
| Two-way calendar sync | Owners double-book across tools | 3 | 2 | 5 | 4 | 0.5 | LATER | Not in MVP | High complexity; few users mentioned it (assumption). |
| Loyalty points | Encourage repeat visits | 2 | 2 | 3 | 2 | 1.5 | LATER | Not in MVP | Does not help test the core hypothesis. |

**What the example shows:** Three MUSTs form one complete journey (client books → reminder sent → owner sees booking). Deposits scored reasonably well but carry integration risk, so they move to "Needs validation" rather than being built on assumption.

---

## Next steps

- Copy MUST / In MVP features into Section 12 (MVP scope) of the [PRD Template](PRD-Template.md) and the rest into Section 13 (Out-of-scope features).
- Turn "Needs validation" items into experiments in the [Product Discovery Workbook](Product-Discovery-Workbook.md).
- Map the MVP's core journey with the [User Journey Template](User-Journey-Template.md).
- Check your overall readiness with the [Product Validation Checklist](Product-Validation-Checklist.md).

---
*Product Architect v1.0.0 — part of the AI Founder Toolkit.*
