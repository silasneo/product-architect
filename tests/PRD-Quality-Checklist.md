# PRD Quality Checklist

This checklist helps you decide whether a product requirements document (PRD — the written blueprint that describes what a product must do, for whom and why) is ready to hand to a developer or an AI coding agent. Every item is a yes/no question you can answer by reading the PRD. Founders can use it to self-check before building, reviewers can use it to give structured feedback, and Product Architect's Mode F — PRD Reviewer uses it as its review standard. It works with any PRD, but it maps most closely to the [PRD Template](../templates/PRD-Template.md).

## How to use this file

1. **Read the whole PRD once** before ticking anything, so you understand the product as a whole.
2. **Answer each question Yes or No.** Tick the box only if the answer is clearly Yes. If you are unsure, the answer is No — a builder will be unsure too.
3. **Mark not-applicable items as N/A** only when the PRD itself says "Not applicable — <reason>" and the reason makes sense. Unexplained gaps count as No.
4. **Note a severity for every No:** Critical, Major or Minor (see the scoring section).
5. **Count your results** per section in the score table and find your readiness level.
6. **Fix and re-check.** Start with Critical items. The [PRD Review Guide](../guides/PRD-Review-Guide.md) explains how to fix common problems, and the [Sample PRD](../examples/Sample-PRD.md) shows what a strong answer looks like.

> Tip: Items marked **[C]** are usually Critical if missing. You can adjust severity for your product, but write down why.

---

## 1. Clarity

- [ ] **[C]** Can someone new to the project explain the product in one or two sentences after reading the summary?
- [ ] Is the PRD written in plain language, with technical terms explained the first time they appear?
- [ ] Does it state the PRD version, date, owner and status (draft, in review, approved)?
- [ ] Is each term used consistently (e.g., "client" does not switch to "customer" and "user" for the same person)?
- [ ] Is there a glossary or inline explanation for product-specific words?
- [ ] Are vague words ("fast", "easy", "secure", "intuitive", "etc.") either removed or defined in measurable terms?
- [ ] Is it free of contradictions between sections (e.g., a feature that is LATER in scope but MUST in requirements)?

## 2. Problem definition

- [ ] **[C]** Is the core problem stated in terms of the user's situation, not in terms of the solution?
- [ ] Does it explain who has the problem, when it happens and what it costs them (time, money, stress, risk)?
- [ ] Does it describe how users deal with the problem today (current workarounds or alternatives)?
- [ ] **[C]** Is the core business hypothesis written down (e.g., H-01: "[User] will [behaviour] because [reason]")?
- [ ] Is the evidence for the problem stated, with its source and size (e.g., "6 interviews, founder-run")?
- [ ] Is it clear why this problem is worth solving now?

## 3. Users

- [ ] **[C]** Is the primary target user specific enough to find and talk to (not "everyone" or "businesses")?
- [ ] Are secondary users or other roles (admins, staff, buyers versus end users) identified?
- [ ] Is it clear who pays and who uses, where they differ?
- [ ] Are the users' main goals and frustrations described?
- [ ] Are user journeys (J-##) included for the most important tasks, from start to finish?
- [ ] Are user stories (US-###) written as "As a [user], I want [action] so that [outcome]"?
- [ ] Are accessibility needs (for example, screen-reader use or low vision) considered or marked as an open question?

## 4. MVP

- [ ] **[C]** Is the MVP (minimum viable product — the smallest coherent product that tests the core hypothesis and delivers real value) clearly defined?
- [ ] Does the MVP directly test the core business hypothesis?
- [ ] Is there an explicit **out of scope** list?
- [ ] Is the MVP small enough to build and launch in the founder's stated time and budget?
- [ ] Does the MVP still deliver real value to the user on its own, rather than being a half-finished demo?
- [ ] Is there a clear statement of what would count as success or failure for the MVP?

## 5. Requirements

- [ ] **[C]** Does every functional requirement have a unique ID (FR-###)?
- [ ] **[C]** Does every requirement have exactly one priority: MUST, SHOULD, COULD or LATER?
- [ ] Are MUST requirements limited to what is essential for the core product?
- [ ] Do key requirements use the full requirement block with all fields: Requirement ID, Requirement name, Priority, Actor, Trigger, Preconditions, Expected behaviour, Business rules, Validation, Success scenario, Failure scenario, Acceptance criteria, Dependencies?
- [ ] Does each requirement describe *what* the system must do, not *how* to code it?
- [ ] Is each requirement testable — could two people agree whether it has been met?
- [ ] Can every requirement be traced to a user need, journey or story?
- [ ] Are non-functional requirements (NFR-### — qualities such as speed, reliability and availability) stated with measurable targets?

## 6. Business rules

- [ ] Are business rules recorded separately with IDs (BR-###)?
- [ ] Is each rule precise enough to implement without guessing (e.g., "Deposits are refundable if cancelled 24 hours or more before the appointment")?
- [ ] Are pricing, limits, permissions and time-based rules (deadlines, expiry, cut-offs) stated?
- [ ] Is it clear which role can do what (a permissions summary or table)?
- [ ] Are rules that depend on law, tax or contracts marked OPEN DECISION or EXTERNAL DEPENDENCY rather than stated as fact?

## 7. UX (user experience)

- [ ] Are the main screens or steps listed for each MVP journey?
- [ ] Are empty states described (what users see before they have any data)?
- [ ] Are error messages and confirmation messages described in user-friendly language?
- [ ] Is it clear which platforms are in scope (web, mobile web, iOS, Android) and which are not?
- [ ] Is onboarding (the first-time experience) described?
- [ ] Are notifications (email, SMS, push) listed with when they are sent and to whom?

## 8. Data

- [ ] Are the main data entities (DE-###) listed, with their key fields?
- [ ] Are relationships between entities described (e.g., "one Groomer has many Clients")?
- [ ] Is it clear which data is required, optional, and who can see or edit it?
- [ ] Is data retention addressed (how long data is kept and when it is deleted)?
- [ ] Are imports, exports or migrations from existing tools addressed or marked out of scope?
- [ ] Are any third-party data sources identified as EXTERNAL DEPENDENCY?

## 9. Security and privacy

- [ ] **[C]** Is it clear what personal or sensitive data the product collects and why each item is needed?
- [ ] Is authentication (how users prove who they are) described, including password reset?
- [ ] Is authorisation (what each role may access) described?
- [ ] Is data minimisation considered (collecting only what is necessary)?
- [ ] Are user rights addressed, such as viewing, exporting or deleting their own data?
- [ ] If payments are involved, does the PRD rely on an established payment provider rather than storing card details directly, and mark it as an EXTERNAL DEPENDENCY?
- [ ] Are security expectations expressed as requirements a builder can verify (e.g., "All pages served over an encrypted connection")?

## 10. Edge cases

- [ ] Does each MUST requirement have at least one failure scenario?
- [ ] Are invalid inputs covered (empty fields, wrong formats, duplicates, extreme values)?
- [ ] Are concurrency conflicts covered (two people editing or booking the same thing at once)?
- [ ] Are cancellations, refunds, undo and deletion covered where relevant?
- [ ] Are outages of external services covered (e.g., what happens if SMS or payments fail)?
- [ ] Are changes in membership or roles covered (a user leaves, is removed or changes role)?
- [ ] Are time-related cases covered (time zones, daylight saving, deadlines passing)?

## 11. Acceptance criteria

- [ ] **[C]** Does every MUST requirement have acceptance criteria (AC-### or inline)?
- [ ] Are acceptance criteria written as Given / When / Then where appropriate?
- [ ] Does each criterion describe an observable result, not an internal implementation detail?
- [ ] Do criteria cover both success and failure paths?
- [ ] Could a tester, or an AI coding agent, write a test directly from each criterion?

## 12. Metrics

- [ ] **[C]** Is there at least one success metric tied directly to the core problem and hypothesis?
- [ ] Is every metric measurable, with a target and a time frame (e.g., "40% of groomers who sign up take a deposit within 14 days")?
- [ ] Are targets labelled honestly as HYPOTHESIS or FOUNDER ASSUMPTION when not based on data?
- [ ] Is it clear how each metric will be tracked (which event or data)?
- [ ] Is there a defined decision point (what you will do if the target is missed or hit)?
- [ ] Are vanity metrics (e.g., "lots of downloads") avoided or paired with a behaviour metric?

## 13. Dependencies

- [ ] Are all third-party services (payments, email, SMS, maps, AI models, app stores) listed as EXTERNAL DEPENDENCY?
- [ ] For each dependency, is the impact of it failing or changing considered?
- [ ] Are dependencies between requirements recorded in the Dependencies field?
- [ ] Are open questions (OQ-##) listed with an owner and a "needed by" point?
- [ ] Are risks (R-##) listed with likelihood, impact and a mitigation?
- [ ] Are assumptions about technical feasibility marked HYPOTHESIS until tested?

## 14. Implementation readiness

- [ ] **[C]** Could a developer or AI coding agent start building the MUST scope without needing to ask basic questions?
- [ ] Is the build order or milestone plan clear (what to build first)?
- [ ] Are all OPEN DECISION items that block MUST requirements resolved, or explicitly deferred with a safe default?
- [ ] Are technology choices either confirmed by the founder or clearly labelled RECOMMENDATION?
- [ ] Is there a "definition of done" for the MVP?
- [ ] Is the PRD ready to convert into an AI build handoff (see the [Sample AI Build Handoff](../examples/Sample-AI-Build-Handoff.md))?

---

## Evidence-labelling checks

Product Architect separates what is known from what is believed. A builder should never mistake a guess for a fact.

- [ ] **[C]** Are important claims labelled with one of: CONFIRMED FACT, FOUNDER ASSUMPTION, RESEARCH FINDING, HYPOTHESIS, RECOMMENDATION, OPEN DECISION, EXTERNAL DEPENDENCY?
- [ ] Do labels appear in capitals and use the exact wording above?
- [ ] Is a confidence level (High / Medium / Low) given for assumptions, hypotheses and research findings?
- [ ] Is every RESEARCH FINDING traceable to a real source the founder has (interview notes, survey, documented test)?
- [ ] Is the PRD free of invented customer interviews, market statistics, competitor features, regulatory requirements, technical feasibility claims or validation results?
- [ ] Are small or informal studies described honestly (sample size and who ran them)?
- [ ] Are FOUNDER ASSUMPTION items that drive MUST requirements either confirmed or paired with a validation experiment (EXP-##)?
- [ ] Are sections that do not apply marked "Not applicable — <reason>" instead of filled with generic content?

## Regulatory caution

Some products touch areas such as health data, financial services and payments, children's data, employment, insurance, housing or legal advice. These areas are often regulated, and rules vary by country.

- [ ] Does the PRD state whether the product handles any sensitive or potentially regulated area?
- [ ] **[C]** If it does, is compliance recorded as OPEN DECISION and/or EXTERNAL DEPENDENCY, rather than as a list of specific laws stated as fact?
- [ ] Is there an explicit RECOMMENDATION to obtain qualified legal, regulatory or data-protection advice before launch?
- [ ] Is it clear which countries or regions the MVP will operate in?
- [ ] Are features that depend on regulatory answers marked as blocked or deferred (LATER) until advice is received?
- [ ] Does the MVP avoid handling sensitive data unnecessarily (for example, testing demand before storing real records)?

> Guidance: This checklist cannot tell you which regulations apply. A Yes here means the PRD handles the uncertainty responsibly — not that the product is compliant.

---

## Scoring

### Severity guidance

| Severity | Meaning | Examples |
|---|---|---|
| **Critical** | The builder cannot proceed correctly, or the product may mislead users or create legal, safety or financial risk. | No defined MVP; no target user; MUST requirements without acceptance criteria; invented facts or regulations; sensitive data with no privacy section. |
| **Major** | Building can start, but rework, confusion or wasted effort is likely. | Missing failure scenarios; untestable metrics; unclear permissions; external dependencies not listed; too many MUST items. |
| **Minor** | Polish or clarity issues that will not block a competent builder. | Inconsistent terms; missing glossary; small formatting gaps; missing version date. |

### Score table

Count Yes answers in each section. Exclude N/A items from the "Applicable" column.

| Section | Applicable items | Yes | No | Critical Nos | Major Nos | Minor Nos |
|---|---|---|---|---|---|---|
| 1. Clarity | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 2. Problem definition | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 3. Users | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 4. MVP | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 5. Requirements | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 6. Business rules | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 7. UX | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 8. Data | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 9. Security and privacy | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 10. Edge cases | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 11. Acceptance criteria | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 12. Metrics | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 13. Dependencies | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 14. Implementation readiness | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Evidence-labelling checks | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Regulatory caution | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| **Total** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |

**Overall score:** Yes ÷ Applicable items = [ ]%

### Readiness levels

Use the **lowest** level whose conditions apply. Severity counts matter more than the percentage — one Critical issue outweighs a high score.

| Readiness level | Conditions | What to do next |
|---|---|---|
| **Ready for build** | 0 Critical, 0–2 Major, overall score 90% or higher. | Prepare the AI build handoff (Mode E — AI Build Handoff). |
| **Ready with minor fixes** | 0 Critical, 3–5 Major, overall score 75% or higher. | Fix Major items first; building low-risk MUST requirements can start in parallel. |
| **Needs revision** | 1–2 Critical, or 6 or more Major, or overall score 50–74%. | Return to Mode D — PRD Architect to fix gaps, then re-check. |
| **Not ready** | 3 or more Critical, or overall score below 50%, or any invented facts or regulations. | Go back to Mode A — Idea Clarifier or Mode B — Product Discovery Strategist to clarify the problem, user and MVP before rewriting. |

### Top issues to fix

List the most important findings, Critical first.

| # | Section | Issue | Severity | Suggested fix | Owner | Status |
|---|---|---|---|---|---|---|
| 1 | [Section] | [Describe the gap] | [Critical / Major / Minor] | [Fix] | [Name] | [Open / Fixed] |
| 2 | [Section] | [Describe the gap] | [Severity] | [Fix] | [Name] | [Status] |
| 3 | [Section] | [Describe the gap] | [Severity] | [Fix] | [Name] | [Status] |

---

## Sign-off

Complete this block when the PRD reaches "Ready for build" or "Ready with minor fixes".

```text
Product name:            [Write here]
PRD version and date:    [Write here]
Reviewed by:             [Name and role]
Review method:           [Self-review / Peer review / Mode F — PRD Reviewer / Combination]
Readiness level:         [Ready for build / Ready with minor fixes / Needs revision / Not ready]
Overall score:           [Yes ÷ Applicable = ___%]
Critical issues open:    [Number — must be 0 to sign off]
Major issues open:       [Number and IDs]
Open decisions accepted: [OQ-## IDs deferred with agreed safe defaults]
Qualified advice needed: [Yes / No / Not applicable — reason]
Approved for build by:   [Founder name]
Date:                    [Write here]
Next review trigger:     [e.g., after first user test, or any scope change]
```

---

*Product Architect v1.0.0 — part of the AI Founder Toolkit.*
