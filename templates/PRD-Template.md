# PRD Template

A PRD (product requirements document) is the single source of truth for what you are building, for whom, why, and how you will know it works. This template turns your discovery work into a detailed, build-ready specification that a developer, an agency or an AI coding agent (such as Claude Code, Codex, GitHub Copilot or Cursor) can implement with minimal guesswork. Use it once you have a reasonably clear problem, target user and MVP (minimum viable product — the smallest coherent product that tests your core business hypothesis and delivers real value), ideally after completing the [Product Discovery Workbook](Product-Discovery-Workbook.md).

## How to use this file

1. **Work with Mode D — PRD Architect.** Say "Switch to Mode D" or "Let's write the PRD". Share your Idea Intake Brief, discovery evidence and prioritised feature list so the AI assistant builds on real inputs.
2. **Fill sections in order, but don't stall.** Sections 2–13 define the *why* and *what*; sections 14–28 define the detailed *how it behaves*; sections 29–32 prepare for building. If you are stuck, mark the item OPEN DECISION and move on.
3. **Every section must be filled or explicitly excluded.** If a section does not apply, write "Not applicable — <reason>". Never delete a section silently and never invent content to fill it.
4. **Label facts and assumptions.** Use evidence labels (CONFIRMED FACT, FOUNDER ASSUMPTION, RESEARCH FINDING, HYPOTHESIS, RECOMMENDATION, OPEN DECISION, EXTERNAL DEPENDENCY) and confidence (High / Medium / Low) wherever you state something as true.
5. **Use IDs consistently.** FR-### functional requirements, BR-### business rules, NFR-### non-functional requirements, US-### user stories, AC-### acceptance criteria, DE-### data entities, J-## user journeys, R-## risks, OQ-## open questions.
6. **Review before building.** Switch to **Mode F — PRD Reviewer** and use the [PRD Review Guide](../guides/PRD-Review-Guide.md) and [PRD Quality Checklist](../tests/PRD-Quality-Checklist.md). Then use **Mode E — AI Build Handoff**.

> Guidance: For a completed example, see the [Sample PRD](../examples/Sample-PRD.md). A first full draft typically takes several working sessions — that is normal.

---

## 1. Document control and version

| Field | Value |
|---|---|
| Product name | [Working name] |
| Document | Product Requirements Document (PRD) |
| Version | [0.1] |
| Date | [YYYY-MM-DD] |
| Owner | [Name, role] |
| Status | [Draft / In review / Approved] |
| Reviewers | [Names and roles] |
| Approved by | [Name, date — or "Not yet approved"] |
| Related documents | [e.g., Idea Intake Brief v0.3, Discovery Workbook v0.2] |

> Guidance: Increase the version number each time you make a meaningful change and record it in the Change log at the end of this document.

---

## 2. Executive summary

[Write 5–8 sentences: the user, the problem, the solution, the MVP scope, the main success measure and the current status.]

> Guidance: Write this section last, even though it appears first. A busy reader (investor, developer, AI agent) should understand the whole product from this paragraph alone.

---

## 3. Product overview

| Field | Value |
|---|---|
| One-line description | For [user] who [problem], [product] is a [category] that [key benefit]. |
| Product type | [e.g., Web app, mobile app, browser extension, internal tool, API service] |
| Platforms at launch | [e.g., Mobile web and desktop browser] |
| Launch geography and languages | [Write here] |
| Revenue model | [Write here] |
| Current stage | [Idea / Researching / Prototype / Pilot / Live] |

---

## 4. Problem statement

**Problem:** [Describe the problem without mentioning your solution.]

**Who has it:** [Write here]

**Impact today:** [Time, money, risk, frustration]

**Evidence:**

| Evidence | Label | Confidence | Source |
|---|---|---|---|
| [e.g., 7 of 10 interviewees rebook cancellations manually every week] | [RESEARCH FINDING] | [Medium] | [Discovery Workbook EV-03] |
| [Write here] | [Write here] | [Write here] | [Write here] |

> Weak: "Scheduling is broken." Strong: "Owners of small salons lose income from same-day cancellations because rebooking clients by phone is slow, and they cannot do it while serving other clients."

---

## 5. Background and context

[What led to this product? Relevant discovery findings, existing alternatives, market or behaviour shifts (labelled), and any previous attempts.]

> Guidance: Never invent market statistics. If you cite a number, include its source in the Evidence column or label it HYPOTHESIS. Summarise competitors from the [Competitor Research Log](Competitor-Research-Log.md).

---

## 6. Goals and measurable outcomes

| ID | Goal | Metric | Target | Timeframe | Label | Confidence |
|---|---|---|---|---|---|---|
| G-01 | [e.g., Reduce empty slots from cancellations] | [Share of cancelled slots refilled] | [e.g., [X]% — set a baseline first] | [First 3 months after launch] | [HYPOTHESIS] | [Low] |
| G-02 | [Write here] | [Write here] | [Write here] | [Write here] | [Write here] | [Write here] |

> Guidance: A goal without a metric is a wish. If you do not have a baseline yet, write "Baseline to be measured in first 4 weeks" rather than inventing a target.

---

## 7. Non-goals

What this product will deliberately **not** try to achieve (in this version):

- [e.g., We will not replace full salon management or accounting software.]
- [Write here]
- [Write here]

> Guidance: Non-goals prevent scope creep and stop an AI coding agent from "helpfully" adding things you did not ask for.

---

## 8. Target users and personas

| Persona | Description | Primary / secondary | Key needs | Evidence label | Confidence |
|---|---|---|---|---|---|
| [Write here] | [Write here] | [Primary] | [Write here] | [Write here] | [Write here] |
| [Write here] | [Write here] | [Secondary] | [Write here] | [Write here] | [Write here] |

> Guidance: Copy persona cards from your Discovery Workbook rather than rewriting them from memory.

---

## 9. Jobs-to-be-done

| ID | Job statement (When [situation], I want to [motivation], so I can [outcome].) | Persona | Label |
|---|---|---|---|
| JTBD-01 | [Write here] | [Write here] | [Write here] |
| JTBD-02 | [Write here] | [Write here] | [Write here] |

---

## 10. Value proposition

**For the user:** [What they gain or avoid]

**For the buyer (if different):** [Write here]

**Compared with their current alternative:** [Why this is meaningfully better — faster, cheaper, simpler, safer]

---

## 11. Product positioning

| Field | Value |
|---|---|
| Category | [How users would describe what this is] |
| Main alternatives | [Including status quo] |
| Key differentiator | [One clear reason to choose this] |
| Proof we can offer | [Evidence label + source, or "None yet — HYPOTHESIS"] |
| Positioning statement | [For [user] who [need], [product] is a [category] that [benefit]. Unlike [alternative], it [differentiator].] |

---

## 12. MVP scope

**Core hypothesis this MVP tests:** [e.g., Small salon owners will pay monthly for automatic slot refilling because it recovers lost income.]

**MVP includes (all MUST priority):**

| Capability | Linked requirements | Why it is essential to test the hypothesis |
|---|---|---|
| [e.g., Client self-booking] | [FR-001, FR-002] | [Write here] |
| [Write here] | [Write here] | [Write here] |

> Guidance: Ask of each item: "Would the product still test the core hypothesis without this?" If yes, it is not a MUST. Use the [Feature Prioritization Matrix](Feature-Prioritization-Matrix.md) to decide.

---

## 13. Out-of-scope features

| Feature | Priority (SHOULD / COULD / LATER) | Reason deferred | Revisit when |
|---|---|---|---|
| [e.g., Loyalty points] | [LATER] | [Does not test core hypothesis] | [After 50 paying customers] |
| [Write here] | [Write here] | [Write here] | [Write here] |

---

## 14. User journeys

| ID | Journey name | Persona | Goal | Entry point | Linked FRs |
|---|---|---|---|---|---|
| J-01 | [e.g., Client books an appointment] | [Write here] | [Write here] | [Write here] | [FR-001, FR-002] |
| J-02 | [Write here] | [Write here] | [Write here] | [Write here] | [Write here] |

> Guidance: Map each journey in detail with the [User Journey Template](User-Journey-Template.md), then summarise it here. Every MVP journey must link to at least one FR.

---

## 15. User stories

Format: **As a** [persona], **I want to** [action], **so that** [benefit].

| ID | User story | Priority | Linked FR | Linked journey |
|---|---|---|---|---|
| US-001 | As a [persona], I want to [action], so that [benefit]. | [MUST] | [FR-001] | [J-01] |
| US-002 | [Write here] | [Write here] | [Write here] | [Write here] |

---

## 16. Functional requirements

Functional requirements describe what the product must do. Each requirement uses the block below. Copy it for every FR.

```text
Requirement ID: FR-[###]
Requirement name: [Short, specific name]
Priority: [MUST / SHOULD / COULD / LATER]
Actor: [Who triggers or uses it]
Trigger: [What starts this behaviour]
Preconditions: [What must already be true]
Expected behaviour: [What the system does, step by step]
Business rules: [BR-### references]
Validation: [Input checks and limits]
Success scenario: [What happens when it works]
Failure scenario: [What happens when it fails and what the user sees]
Acceptance criteria: [Given / When / Then statements]
Dependencies: [Other FRs, DEs, integrations, EXTERNAL DEPENDENCY items]
```

### Example (illustrative — a generic booking product)

```text
Requirement ID: FR-001
Requirement name: Client books an available appointment slot
Priority: MUST
Actor: Client (not logged in)
Trigger: Client selects a service and a time slot on the public booking page
Preconditions: The business has published at least one service and one available slot
Expected behaviour:
  1. System shows available slots for the selected service and date.
  2. Client selects a slot and enters name, mobile number and email.
  3. System holds the slot for 5 minutes while the client confirms.
  4. On confirmation, system creates a Booking (DE-003), marks the slot as taken,
     and sends a confirmation message (see Section 21).
Business rules: BR-001 (no double booking), BR-002 (minimum notice period)
Validation:
  - Name: required, 1–100 characters.
  - Mobile number: required, valid format for the launch country.
  - Email: optional, valid email format if provided.
Success scenario: Booking is created, slot shows as unavailable to others,
  client sees a confirmation screen and receives a confirmation message.
Failure scenario: If the slot is taken before confirmation, the client sees
  "This time was just booked — please choose another" and the slot list refreshes.
  No booking is created.
Acceptance criteria:
  AC-001 Given a slot is available, When the client completes all required fields
         and confirms, Then a booking is created and the slot is no longer shown
         as available.
  AC-002 Given a slot was booked by another client during the hold period,
         When this client confirms, Then no booking is created and an
         explanatory message is shown.
  AC-003 Given the mobile number is invalid, When the client confirms,
         Then the form shows an inline error and no booking is created.
Dependencies: DE-002 (Slot), DE-003 (Booking), messaging provider (EXTERNAL DEPENDENCY)
```

### Your requirements

```text
Requirement ID: FR-001
Requirement name: [Write here]
Priority: [Write here]
Actor: [Write here]
Trigger: [Write here]
Preconditions: [Write here]
Expected behaviour: [Write here]
Business rules: [Write here]
Validation: [Write here]
Success scenario: [Write here]
Failure scenario: [Write here]
Acceptance criteria: [Given / When / Then]
Dependencies: [Write here]
```

> Guidance: Good requirements are specific, testable and unambiguous. Weak: "Users can book easily." Strong: the example above. Avoid words like "fast", "simple", "intuitive" or "secure" unless you define exactly what they mean.

---

## 17. Business rules

Business rules are the policies the product must enforce, regardless of screen or feature.

| ID | Rule | Applies to (FR / DE) | Source | Label |
|---|---|---|---|---|
| BR-001 | [e.g., A slot can have at most one confirmed booking.] | [FR-001, DE-002] | [Founder decision] | [CONFIRMED FACT] |
| BR-002 | [e.g., Bookings require at least [X] hours' notice.] | [FR-001] | [To confirm with users] | [OPEN DECISION] |
| BR-003 | [Write here] | [Write here] | [Write here] | [Write here] |

---

## 18. Data entities and relationships

A data entity is a type of information the product stores (for example, a user, a booking or an invoice).

| ID | Entity | Key fields | Relationships | Ownership (who can create / edit) | Retention (how long kept) |
|---|---|---|---|---|---|
| DE-001 | [e.g., Business] | [Name, address, time zone, owner user] | [Has many Services, Slots] | [Business owner] | [While account active + [period] — OPEN DECISION] |
| DE-002 | [e.g., Slot] | [Start time, end time, status] | [Belongs to Business; has zero or one Booking] | [Business owner] | [Write here] |
| DE-003 | [e.g., Booking] | [Client name, contact, slot, status, created at] | [Belongs to Slot] | [Client creates; owner edits] | [Write here] |
| DE-004 | [Write here] | [Write here] | [Write here] | [Write here] | [Write here] |

> Guidance: Mark fields that contain personal data. Retention periods may be affected by law — if unsure, mark them OPEN DECISION and seek qualified advice.

---

## 19. Roles and permissions

| Action | [Role 1, e.g., Visitor] | [Role 2, e.g., Client] | [Role 3, e.g., Staff] | [Role 4, e.g., Owner / Admin] |
|---|---|---|---|---|
| [View public booking page] | Yes | Yes | Yes | Yes |
| [Create booking] | Yes | Yes | Yes | Yes |
| [Cancel any booking] | No | Own only | Yes | Yes |
| [Edit services and prices] | No | No | No | Yes |
| [View reports] | No | No | [OPEN DECISION] | Yes |
| [Write here] | [Write here] | [Write here] | [Write here] | [Write here] |

---

## 20. Integrations and external dependencies

An integration connects your product to another service, often through an API (a way for two software systems to talk to each other).

| Integration | Purpose | Required for MVP? | Data exchanged | Fallback if unavailable | Label |
|---|---|---|---|---|---|
| [e.g., Payment provider] | [Take deposits] | [Yes / No] | [Amount, status — no card data stored by us] | [Write here] | [EXTERNAL DEPENDENCY] |
| [e.g., Email / SMS provider] | [Confirmations, reminders] | [Write here] | [Write here] | [Write here] | [EXTERNAL DEPENDENCY] |

> Guidance: Do not assume a specific provider's features, pricing or limits. Mark them for verification.

---

## 21. Notifications and communications

| Event | Recipient | Channel (email / SMS / in-app / push) | Timing | Content summary | Opt-out possible? | Linked FR |
|---|---|---|---|---|---|---|
| [Booking confirmed] | [Client] | [SMS] | [Immediately] | [Date, time, address, cancel link] | [N/A — transactional] | [FR-001] |
| [Write here] | [Write here] | [Write here] | [Write here] | [Write here] | [Write here] | [Write here] |

---

## 22. UX and interface requirements

- **Key screens:** [List the main screens and their purpose]
- **Design principles:** [e.g., Book in under 3 taps from the landing page]
- **Devices and screen sizes:** [Write here]
- **Branding and tone:** [Write here]
- **Empty, loading and error states:** [How each key screen behaves when there is no data, while loading, and on error]
- **Existing designs or wireframes:** [Location, or "None yet"]

> Guidance: You do not need finished designs. Clear descriptions of what each screen must show and do are enough for a first build.

---

## 23. Non-functional requirements

Non-functional requirements describe *how well* the product must work. Every NFR must be measurable or marked OPEN DECISION.

| ID | Category | Requirement | Measure / target | Label |
|---|---|---|---|---|
| NFR-001 | Performance | [Booking page loads quickly on mobile] | [e.g., Under [X] seconds on a typical 4G connection] | [OPEN DECISION] |
| NFR-002 | Availability | [Service is available to clients] | [e.g., [X]% monthly uptime] | [Write here] |
| NFR-003 | Accessibility | [Usable by people with disabilities] | [e.g., Meets a recognised accessibility standard level — confirm which] | [Write here] |
| NFR-004 | Scalability | [Supports expected growth] | [e.g., [X] businesses and [Y] bookings per day without degradation] | [Write here] |
| NFR-005 | Reliability / backup | [Data can be recovered] | [e.g., Daily backups, restore tested] | [Write here] |
| NFR-006 | Browser / device support | [Write here] | [Write here] | [Write here] |
| NFR-007 | Localisation | [Write here] | [Write here] | [Write here] |

> Weak: "The app must be fast." Strong: "The booking page must display available slots within 2 seconds for 95% of requests." If you cannot set a number yet, write OPEN DECISION — do not guess.

---

## 24. Security and privacy

| Topic | Requirement | Label |
|---|---|---|
| Authentication (how users prove who they are) | [e.g., Email and password with reset; or magic link] | [Write here] |
| Authorisation (what each user may do) | [See Section 19] | [Write here] |
| Personal data collected | [List fields and why each is needed] | [Write here] |
| Data minimisation | [Do not collect data you do not need] | [RECOMMENDATION] |
| Encryption | [In transit and at rest — confirm with your developer] | [Write here] |
| Payment data | [e.g., Handled only by the payment provider; never stored by us] | [Write here] |
| User data rights (access, deletion, export) | [Write here] | [OPEN DECISION] |
| Audit / activity logs | [Write here] | [Write here] |

---

## 25. Regulatory and compliance considerations

> **Warning:** Do not invent regulations. This section records questions and known obligations only. Neither you nor an AI assistant should assume which laws apply. Anything uncertain must be marked OPEN DECISION and checked with a qualified legal, regulatory or compliance adviser before launch.

| Area | Why it might apply | What we know | Label | Action / owner |
|---|---|---|---|---|
| [e.g., Personal data protection in launch country] | [We store client names and phone numbers] | [Not yet checked] | [OPEN DECISION] | [Seek qualified advice — owner, date] |
| [e.g., Consent for marketing messages] | [We send reminders] | [Write here] | [Write here] | [Write here] |
| [e.g., Industry-specific rules (health, finance, children, etc.)] | [Write here] | [Write here] | [Write here] | [Write here] |

If no regulatory concerns have been identified, write: "Not applicable — <reason>, reviewed by <name> on <date>."

---

## 26. Analytics and success metrics

| Metric | Definition (exactly how it is calculated) | Linked goal | Event(s) to track | Target | Label |
|---|---|---|---|---|---|
| [e.g., Activation rate] | [Businesses that publish ≥1 slot within 7 days of sign-up ÷ all sign-ups] | [G-01] | [business_signed_up, slot_published] | [Write here] | [HYPOTHESIS] |
| [Write here] | [Write here] | [Write here] | [Write here] | [Write here] | [Write here] |

**North-star metric (the single measure that best reflects value delivered):** [Write here]

---

## 27. Edge cases and failure scenarios

| ID | Scenario | Expected behaviour | Linked FR |
|---|---|---|---|
| EC-01 | [e.g., Two clients try to book the same slot at the same moment] | [Only one succeeds; the other sees a clear message] | [FR-001] |
| EC-02 | [e.g., Messaging provider is down] | [Booking still succeeds; message is retried; owner can see failed messages] | [Write here] |
| EC-03 | [e.g., User changes time zone or travels] | [Write here] | [Write here] |
| EC-04 | [e.g., Payment succeeds but booking fails to save] | [Write here] | [Write here] |

> Tip: Think about duplicates, timing, missing data, very large inputs, lost connections, cancelled payments and deleted accounts.

---

## 28. Acceptance criteria

Product-level acceptance criteria define when the MVP as a whole is ready to release.

| ID | Criterion (Given / When / Then where appropriate) | Linked FR / NFR | Verified by |
|---|---|---|---|
| AC-[###] | [e.g., All MUST FRs pass their acceptance criteria in a test environment] | [All MUST FRs] | [Owner / tester] |
| AC-[###] | Given [context], When [action], Then [result]. | [Write here] | [Write here] |
| AC-[###] | [e.g., No open critical defects] | [Write here] | [Write here] |

---

## 29. Risks and mitigations

| ID | Risk | Type (user / business / technical / legal / operational) | Likelihood (H/M/L) | Impact (H/M/L) | Mitigation | Owner |
|---|---|---|---|---|---|---|
| R-01 | [e.g., Clients ignore SMS reminders] | [User] | [Medium] | [High] | [Test message wording in pilot] | [Write here] |
| R-02 | [Write here] | [Write here] | [Write here] | [Write here] | [Write here] | [Write here] |

---

## 30. Assumptions and open questions

### Assumptions

| ID | Assumption | Label | Confidence | How / when it will be validated |
|---|---|---|---|---|
| H-[##] | [Write here] | [FOUNDER ASSUMPTION / HYPOTHESIS] | [Write here] | [Write here] |

### Open questions

| ID | Question | Impact if unresolved | Owner | Due date | Status |
|---|---|---|---|---|---|
| OQ-01 | [Write here] | [Blocks FR-### / affects scope] | [Write here] | [Write here] | [Open / Resolved] |

---

## 31. Implementation handoff

| Field | Value |
|---|---|
| Who will build it | [Founder with AI coding agent / freelancer / agency / in-house team] |
| Preferred technology (if any) | [e.g., "No preference — RECOMMENDATION requested", or named stack] |
| Hosting and environments | [e.g., Test and production — OPEN DECISION] |
| Accounts and access needed | [Domains, provider accounts, repositories] |
| Build order | [See Section 32] |
| Definition of done | [e.g., Acceptance criteria pass, deployed to test, owner sign-off] |
| Known OPEN DECISION items the builder must not guess | [List OQ IDs] |
| Instructions for AI coding agents | [e.g., "Implement only the FRs listed; ask before adding features; flag any requirement you find ambiguous."] |

> Guidance: Use **Mode E — AI Build Handoff** to turn this PRD into step-by-step build prompts. See [Working with AI Coding Agents](../guides/Working-with-AI-Coding-Agents.md) and the [Sample AI Build Handoff](../examples/Sample-AI-Build-Handoff.md).

---

## 32. Suggested development phases

| Phase | Goal | Included FRs / NFRs | Exit criteria |
|---|---|---|---|
| Phase 0 — Setup | [Project, environments, accounts] | [Write here] | [Write here] |
| Phase 1 — Core flow | [The single journey that tests the hypothesis end to end] | [e.g., FR-001 to FR-004] | [J-01 works in test environment] |
| Phase 2 — Supporting features | [Write here] | [Write here] | [Write here] |
| Phase 3 — Hardening and launch | [Security, NFRs, analytics, edge cases] | [Write here] | [All MVP acceptance criteria pass] |

> Tip: Build the thinnest end-to-end version of the core journey first, then add depth. This gives you something testable early.

---

## Glossary

| Term | Meaning in this document |
|---|---|
| [e.g., Slot] | [A bookable period of time offered by a business] |
| [Write here] | [Write here] |

> Guidance: Define every product-specific or technical term once. AI coding agents use the glossary to avoid misinterpreting your words.

---

## Change log

| Version | Date | Author | Summary of changes |
|---|---|---|---|
| [0.1] | [YYYY-MM-DD] | [Name] | [First draft] |
| [Write here] | [Write here] | [Write here] | [Write here] |

---
*Product Architect v1.0.0 — part of the AI Founder Toolkit.*
