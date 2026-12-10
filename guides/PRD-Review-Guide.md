# PRD Review Guide

A PRD (Product Requirements Document) is the written agreement about what your product must do, for whom, and why. Reviewing it carefully before anyone builds is one of the cheapest ways to avoid expensive mistakes: a gap found in a document costs minutes to fix, while the same gap found in working software can cost days or weeks. This guide explains what a good PRD looks like, the most common mistakes (with weak and improved examples), how to check completeness, clarity and development readiness, and how to run a structured review with Mode F — PRD Reviewer in [SKILL.md](../SKILL.md). Use it whenever you have a draft PRD — your own, a co-founder's, or one produced by an AI assistant.

## How to use this file

- Read sections 1–3 once to understand what "good" looks like.
- When you have a draft, follow the step-by-step process in section 7, using the [PRD Quality Checklist](../tests/PRD-Quality-Checklist.md) alongside it.
- Use the severity scale and output format in section 8 to record findings consistently.
- Compare your PRD with the [Sample PRD](../examples/Sample-PRD.md) and the structure of the [PRD Template](../templates/PRD-Template.md).

---

## 1. What a PRD is — and what it isn't

| A PRD is | A PRD is not |
|---|---|
| A description of the problem, the users, and what the product must do | A technical design (database diagrams, code structure) — although it can note constraints |
| A record of scope: what is in the MVP and what is deliberately left out | A wish list of every feature you might ever build |
| Testable requirements with IDs that developers and AI coding agents can trace | A marketing document or pitch deck |
| A place where facts, assumptions and open decisions are labelled | Proof that the market wants your product |
| A living document with versions | A contract that can never change |

The PRD answers **what** and **why**. Developers and AI coding agents decide most of the **how**, within the constraints you set.

## 2. What makes a good PRD

A good Product Architect PRD has these qualities:

1. **Problem-first.** It opens with the problem, the target user and the evidence, before any features.
2. **Clear scope and non-goals.** It states what the MVP includes and, just as importantly, what it does not.
3. **Testable requirements.** Each requirement describes observable behaviour that someone can check.
4. **Requirement IDs.** Every item has an ID — FR-### for functional requirements, BR-### for business rules, NFR-### for non-functional requirements (speed, security, accessibility), US-### for user stories, AC-### for acceptance criteria, DE-### for data entities, J-## for journeys, R-## for risks, OQ-## for open questions. IDs make it possible to link tests and code back to requirements.
5. **Business rules written down.** Rules such as "a booking cannot be cancelled less than 24 hours before the appointment" are stated explicitly, not left for the developer to guess.
6. **Edge cases and failure paths.** It describes what happens when things go wrong — invalid input, lost connection, payment declined, duplicate submissions.
7. **Evidence labelled.** Claims carry labels (CONFIRMED FACT, FOUNDER ASSUMPTION, RESEARCH FINDING, HYPOTHESIS, RECOMMENDATION, OPEN DECISION, EXTERNAL DEPENDENCY) and confidence levels.
8. **Decisions separated from open questions.** Settled choices are recorded as decisions; unsettled ones are listed as OQ-## with an owner and a deadline.

A well-formed requirement uses the standard block:

```text
Requirement ID: FR-012
Requirement name: Cancel a booking
Priority: MUST
Actor: Client (logged in)
Trigger: Client selects "Cancel" on an upcoming booking
Preconditions: Booking exists, belongs to the client, and status is "Confirmed"
Expected behaviour: System asks for confirmation, then sets status to
  "Cancelled", frees the time slot, and emails the client and the clinic.
Business rules: BR-004 — cancellations less than 24 hours before the start
  time are not allowed online; the client is shown the clinic phone number.
Validation: Booking start time is compared with the current time in the
  clinic's time zone.
Success scenario: Booking cancelled; slot available to others within
  one minute; both emails sent.
Failure scenario: If within 24 hours, cancellation is blocked with message
  "Please call the clinic to cancel within 24 hours." If email sending fails,
  the cancellation still completes and the failure is logged for retry.
Acceptance criteria:
  AC-031 Given a confirmed booking 48 hours away, When the client cancels and
  confirms, Then the status becomes "Cancelled" and the slot is bookable.
  AC-032 Given a confirmed booking 3 hours away, When the client selects
  "Cancel", Then cancellation is blocked and the clinic phone number is shown.
Dependencies: FR-008 (View my bookings), email service (EXTERNAL DEPENDENCY)
```

## 3. Common mistakes, with weak and improved examples

| Mistake | Weak example | Improved example |
|---|---|---|
| **Solution-first** | "We will build an AI chatbot for clinics." | "Clinic receptionists spend significant time on phone bookings (RESEARCH FINDING, Medium: 5 of 7 interviews). The MVP lets clients book and cancel online so routine calls are reduced." |
| **Vague verbs** ("fast", "easy", "user-friendly", "seamless") | "Search must be fast and easy." | "NFR-003: Search results appear within 2 seconds for up to 10,000 records under normal load. A first-time user can find a practitioner by name in 3 steps or fewer." |
| **Missing failure paths** | "The user pays and receives a confirmation." | "If payment is declined, the booking is not created, the slot is released, and the user sees 'Payment declined — please try another card.' No confirmation email is sent." |
| **Scope creep** | MVP list includes booking, payments, loyalty points, reviews, multi-language, mobile apps and analytics dashboards. | "MVP: booking, cancellation, reminders (MUST). Payments (SHOULD). Loyalty points, reviews, multi-language (LATER) — see Non-goals." |
| **No non-goals** | No section stating what is excluded. | "Non-goals for v1: native mobile apps; insurance billing; multi-clinic chains; practitioner payroll." |
| **Assumptions mixed with facts** | "Clinics will pay €50 per month." | "Clinics will pay €50 per month (HYPOTHESIS H-03, Low — not yet tested; see EXP-02)." |
| **Undefined roles and permissions** | "Users can edit bookings." | "Role table: Client can view and cancel own bookings; Receptionist can create, edit and cancel any booking at their clinic; Admin can manage practitioners and opening hours. Clients cannot see other clients' data." |
| **Untestable acceptance criteria** | "AC: The booking flow works well." | "AC-020 Given an available slot, When a logged-in client selects it and confirms, Then a booking with status 'Confirmed' is created and a confirmation email is sent within 5 minutes." |
| **Missing data definitions** | "Store client details." | "DE-002 Client: full name (required, max 100 characters), email (required, unique, valid format), phone (optional), marketing consent (yes/no, default no), created date." |
| **Hidden decisions** | Requirement silently assumes card payments only. | "OQ-04: Accept card only, or also bank transfer? Owner: founder. Decide by [date]. Until decided, FR-015 covers card only." |

## 4. Completeness review: section walkthrough

Go through the PRD section by section (following the structure of the [PRD Template](../templates/PRD-Template.md)) and ask:

| Section | Ask |
|---|---|
| Overview and problem | Is the problem described without describing the solution? Is evidence labelled? |
| Target users and personas | Are user groups specific? Is it clear who the MVP is *not* for? |
| Goals and success metrics | Are success measures defined, with how they will be measured? Are targets labelled as HYPOTHESIS where untested? |
| Scope and non-goals | Is MVP scope explicit? Are non-goals listed? Does every MUST link to the core hypothesis? |
| User journeys (J-##) | Does each main journey have a start, steps, an end, and an "unhappy path"? |
| User stories (US-##) | Does each story name a role, a need and a benefit, and link to requirements? |
| Functional requirements (FR-###) | Does each MUST requirement have the full requirement block and acceptance criteria? |
| Business rules (BR-###) | Are rules about limits, timing, money, eligibility and status changes written down? |
| Roles and permissions | Is there a table of who can do what? |
| Data entities (DE-###) | Are key data items defined with required fields, formats and relationships? |
| Non-functional requirements (NFR-###) | Are speed, security, privacy, accessibility, availability and supported devices covered — or marked "Not applicable — <reason>"? |
| Integrations and external dependencies | Are third-party services named as EXTERNAL DEPENDENCY, with what happens if they fail? |
| Risks (R-##) | Are key product, technical, legal and adoption risks listed with mitigations? |
| Open questions (OQ-##) | Does each have an owner and a deadline? Do any block MUST requirements? |
| Release phases | Is the MVP split into buildable phases? |

Empty sections are acceptable only when marked "Not applicable — <reason>". A missing section with no explanation is a finding.

## 5. Clarity review: hunting for ambiguity

Ambiguity is anything two careful readers could interpret differently. AI coding agents are especially likely to fill gaps silently with their own guesses, so ambiguity matters even more when an agent will build from your PRD.

### Words to search for

Search your PRD for these and replace each with something measurable or specific:

- fast, quick, responsive, real-time
- easy, simple, intuitive, user-friendly, seamless
- secure, robust, scalable, reliable
- etc., and so on, and more, various, some, many
- should (when you mean MUST), may, might, ideally
- appropriate, relevant, as needed, where possible
- handle, manage, support, process (without saying how)

### Terminology consistency

- Keep a glossary. If a "booking" is also called an "appointment", "session" and "reservation" in different places, a builder may create three different things.
- Use the same name for each role everywhere ("Receptionist", not sometimes "Staff" and sometimes "Admin").
- Make sure status names (for example "Confirmed", "Cancelled", "Completed") are listed once and used exactly.

### Contradiction checks

- Does any requirement conflict with a business rule or non-goal?
- Do priorities match? (A MUST that depends on a LATER feature is a contradiction.)
- Do numbers match across sections (limits, time windows, prices)?

## 6. Development readiness: could someone build this without guessing?

The final question for any PRD: **could an AI coding agent or a developer build the MUST features without needing to ask you questions?** Use this checklist:

- [ ] Every MUST feature has a requirement block with all fields filled or marked not applicable.
- [ ] Every MUST requirement has at least one success and one failure acceptance criterion.
- [ ] Roles and permissions are defined in a table.
- [ ] Key data entities and their required fields are defined.
- [ ] Business rules are explicit, including limits and time windows.
- [ ] External services are named, with behaviour when they are unavailable.
- [ ] Non-goals are listed so the builder knows what *not* to build.
- [ ] No OPEN DECISION or OQ-## blocks a MUST requirement — or the blocker is clearly flagged.
- [ ] Error messages or error behaviour are described for the main failure paths.
- [ ] Platform is stated (for example "responsive web app for mobile and desktop browsers").
- [ ] The MVP is split into phases that can be built and tested one at a time.
- [ ] Terminology is consistent and a glossary exists.

If any MUST box is unticked, the PRD is not ready for Mode E — AI Build Handoff.

## 7. Step-by-step review process

1. **Freeze a version.** Save the PRD with a version number (for example `2026-02-10-PRD-v0.3.md`) so findings refer to a fixed document.
2. **Read it once as a newcomer.** Without notes, read the whole PRD and jot down anything confusing. Your first impression is valuable.
3. **Run the completeness review** (section 4).
4. **Run the clarity review** (section 5): search for vague words, check terms and contradictions.
5. **Run the development readiness checklist** (section 6).
6. **Run Mode F** for an independent review (prompt below). Ideally do this in a fresh conversation so the assistant reviews the document, not the discussion that produced it.
7. **Work through the [PRD Quality Checklist](../tests/PRD-Quality-Checklist.md)** to catch anything missed.
8. **Merge and prioritise findings** using the severity scale in section 8.
9. **Fix Critical findings first**, then Major. Record decisions on Minor ones (fix now, or log for later).
10. **Save a new version** (for example v0.4) and note what changed at the top of the document.
11. **Re-review** if you fixed any Critical findings. Repeat until no Critical findings remain.

If possible, also ask a person — a potential user, an advisor, or a developer — to read the PRD. Human reviewers catch different things from AI reviewers.

### Using Mode F

Mode F — PRD Reviewer is designed to critique a PRD, not rewrite it. Paste or upload the PRD and use a prompt like this:

```text
Please follow SKILL.md. Switch to Mode F — PRD Reviewer.
Review the attached PRD v0.3 for [product name]. Use the PRD Quality
Checklist. Do not rewrite the PRD.

Give me:
1. Overall assessment (ready / nearly ready / not ready for build) and why.
2. Strengths.
3. Gaps (missing sections, requirements, failure paths, data definitions).
4. Ambiguities (quote the exact wording and suggest a testable alternative).
5. Contradictions (cite requirement IDs).
6. Risks (product, technical, privacy/legal to check with a professional).
7. Prioritised improvements, each rated Critical, Major or Minor, with the
   requirement ID or section it affects.

Test every MUST requirement against this question: could a developer or AI
coding agent build it without guessing? Do not invent facts about my market
or users; if evidence is missing, say so.
```

Useful follow-up prompts:

```text
For the Critical findings only, draft the improved wording for me to approve.
Keep the original requirement IDs.
```

```text
List every vague word in the PRD (fast, easy, user-friendly, etc.) with its
location and a measurable replacement.
```

## 8. Severity scale and review output format

### Severity scale

| Severity | Meaning | Example | Action |
|---|---|---|---|
| **Critical** | The product cannot be built correctly, or would be built wrongly, without fixing this | No acceptance criteria for a MUST feature; contradictory business rules; undefined permissions for personal data | Must fix before build handoff |
| **Major** | Significant risk of rework, confusion or a poor user experience | Missing failure path; vague NFR; open question with no owner | Fix before build, or explicitly accept the risk |
| **Minor** | Polish or consistency issue that will not mislead a builder | Inconsistent capitalisation; missing glossary entry for an obvious term | Fix when convenient |

### Review output format

Record each review in a consistent format and save it next to the PRD version it reviewed:

```text
PRD Review — [Product name] — PRD v0.3 — Reviewed [date] by [name / Mode F]

1. Overall assessment
   Not ready for build. Core scope is clear, but two MUST requirements lack
   failure paths and roles are undefined.

2. Strengths
   - Problem statement is evidence-led (RESEARCH FINDING, Medium).
   - Non-goals are explicit.

3. Gaps
   - [Critical] FR-012: no failure scenario for payment decline.
   - [Major] DE-003 Booking: status values not defined.

4. Ambiguities
   - [Major] NFR-002 "The app should be fast" -> suggest "Pages load within
     3 seconds on a typical mobile connection".

5. Contradictions
   - [Critical] BR-004 allows cancellation up to 24h before; FR-012
     success scenario allows cancellation at any time.

6. Risks
   - [Major] R-02 Client health notes may be sensitive personal data —
     check data-protection obligations with a qualified advisor.

7. Prioritised improvements
   1. [Critical] Resolve BR-004 vs FR-012.
   2. [Critical] Add failure scenarios to FR-012 and FR-015.
   3. [Major] Add roles and permissions table.
   4. [Minor] Add glossary entries for "slot" and "session".

Decision: Revise to v0.4 and re-review.
```

## 9. After the review

When no Critical findings remain and Major findings are fixed or consciously accepted, mark the PRD as v1.0 and move to Mode E — AI Build Handoff. Then read [Working with AI Coding Agents](Working-with-AI-Coding-Agents.md) before any code is written. Keep reviewing: whenever scope changes during the build, update the PRD, give it a new version number, and re-check the affected requirements.

---

*Product Architect v1.0.0 — part of the AI Founder Toolkit.*
