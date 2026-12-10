# User Journey Template

A user journey describes, step by step, how a specific person moves through your product to achieve a specific goal — what they do, how the product responds, where decisions happen and where things can go wrong. Mapping journeys reveals missing requirements, confusing steps and error cases long before anything is built, and gives developers and AI coding agents a clear picture of how features connect. Use this template after discovery, while writing the PRD (Section 14 — User journeys), and whenever you design or change a key flow.

## How to use this file

1. **Work with Mode D — PRD Architect.** Say "Switch to Mode D" or "Let's map the booking journey" to your AI assistant. If you are still testing whether the flow makes sense to users, **Mode B — Product Discovery Strategist** can help you turn the journey into a prototype test.
2. **One journey, one persona, one goal.** If you find yourself writing "or" in the goal, split it into two journeys.
3. **Start with the happy path** (everything goes right), then add decision points, errors and alternative paths.
4. **Link every step to requirements.** If a step has no FR (functional requirement) behind it, either a requirement is missing or the step is unnecessary.
5. **Copy the template block** for each journey and give it an ID (J-01, J-02, …).

> Guidance: For an MVP, 3–6 core journeys are usually enough. Map the journey that tests your core hypothesis first.

---

## Document control

| Field | Value |
|---|---|
| Product name | [Working name] |
| Version | [0.1] |
| Date | [YYYY-MM-DD] |
| Owner | [Your name and role] |
| Status | [Draft / In review / Approved] |
| Related PRD version | [e.g., PRD v0.4] |

---

## Journey template

### Journey overview

| Field | Value |
|---|---|
| Journey ID | [J-##] |
| Journey name | [Short verb phrase, e.g., "Client books an appointment"] |
| Persona | [Which persona — link to your Discovery Workbook persona card] |
| Goal | [What the user wants to achieve, in their words] |
| Entry point | [Where the journey starts: a link, notification, home screen, search result, email] |
| Preconditions | [What must already be true, e.g., "User has an account", "Business has published slots"] |
| Priority | [MUST / SHOULD / COULD / LATER] |
| Evidence label | [e.g., RESEARCH FINDING if based on observed behaviour; HYPOTHESIS if designed from scratch] |
| Confidence | [High / Medium / Low] |

> Guidance — goal: Weak: "Use the app." Strong: "Book a haircut for this Saturday morning without phoning the salon."

### Steps

| Step # | User action | System response | Decision point | Error states | Notes |
|---|---|---|---|---|---|
| 1 | [What the user does] | [What the product shows or does] | [Any choice the user or system makes — or "None"] | [What can go wrong and what the user sees] | [Linked FR, open questions] |
| 2 | [Write here] | [Write here] | [Write here] | [Write here] | [Write here] |
| 3 | [Write here] | [Write here] | [Write here] | [Write here] | [Write here] |
| 4 | [Write here] | [Write here] | [Write here] | [Write here] | [Write here] |
| 5 | [Write here] | [Write here] | [Write here] | [Write here] | [Write here] |

> Guidance: Write system responses as observable results ("Shows a list of available times for the selected date"), not technical internals ("Queries the database"). Every error state should say what the user sees and what they can do next.

### Emotions and confidence per step (optional)

| Step # | User feeling (e.g., confident / unsure / frustrated / relieved) | Why | Design opportunity |
|---|---|---|---|
| [1] | [Write here] | [Write here] | [Write here] |
| [Write here] | [Write here] | [Write here] | [Write here] |

> Tip: Use real interview evidence for emotions where you have it. Moments of uncertainty ("Did my booking go through?") are often where users abandon a product.

### Exit point

**Where and how the journey ends:** [e.g., Confirmation screen shown and confirmation message received]

### Success outcome

**What has changed for the user and the business when the journey succeeds:** [Write here]

**How we will measure it:** [e.g., Event "booking_confirmed" tracked; completion rate from step 1]

### Friction points

| Step # | Friction (effort, confusion, delay, risk) | Severity (High / Medium / Low) | Idea to reduce it | Label |
|---|---|---|---|---|
| [Write here] | [Write here] | [Write here] | [Write here] | [HYPOTHESIS / RESEARCH FINDING] |

### Failure and alternative paths

| ID | Branches from step | Situation | What happens | Where it ends |
|---|---|---|---|---|
| [J-##-A1] | [Step #] | [e.g., User abandons halfway] | [Write here] | [Write here] |
| [J-##-A2] | [Step #] | [e.g., Payment fails] | [Write here] | [Write here] |
| [J-##-A3] | [Step #] | [e.g., User is not eligible] | [Write here] | [Write here] |

### Linked requirements

| Type | IDs |
|---|---|
| Functional requirements | [FR-###, FR-###] |
| Business rules | [BR-###] |
| User stories | [US-###] |
| Data entities | [DE-###] |
| Non-functional requirements | [NFR-###] |
| Open questions | [OQ-##] |

---

## Worked mini-example: resetting a forgotten password

> This is a generic illustration to show the level of detail expected. Adapt it to your own product; do not copy requirement IDs or rules without checking they fit.

### Journey overview

| Field | Value |
|---|---|
| Journey ID | J-05 |
| Journey name | Registered user resets a forgotten password |
| Persona | Returning user |
| Goal | Get back into my account quickly without contacting support |
| Entry point | "Forgot password?" link on the sign-in screen |
| Preconditions | User has a registered account with a verified email address |
| Priority | MUST |
| Evidence label | RECOMMENDATION |
| Confidence | High |

### Steps

| Step # | User action | System response | Decision point | Error states | Notes |
|---|---|---|---|---|---|
| 1 | Selects "Forgot password?" | Shows a form asking for email address | None | — | FR-010 |
| 2 | Enters email and submits | Shows "If an account exists for this email, we've sent a reset link." Sends link if account exists | Does an account exist? (Message is the same either way) | Invalid email format → inline error | FR-010; BR-010 (same message to avoid revealing which emails are registered) |
| 3 | Opens email and selects reset link | Opens "Choose a new password" screen | Is the link valid and unexpired? | Expired or used link → "This link has expired" with option to request a new one | FR-011; BR-011 (link expiry time — OPEN DECISION) |
| 4 | Enters and confirms new password | Validates and saves password; signs out other sessions | Does password meet rules? | Too weak or mismatched → inline error explaining the rule | FR-012; NFR on password rules |
| 5 | — | Shows "Password updated" and signs the user in (or returns to sign-in — OPEN DECISION) | None | — | FR-012 |

**Exit point:** User is signed in (or on the sign-in screen) with a new password.

**Success outcome:** User regains access without support; event "password_reset_completed" is tracked.

**Friction points:** Reset email may land in spam (Step 3) — add "Check your spam folder" hint. HYPOTHESIS, Medium confidence.

**Failure and alternative paths:** J-05-A1 — no email received after several minutes: user can request a new link; after repeated attempts, show a support contact option.

**Linked requirements:** FR-010, FR-011, FR-012; BR-010, BR-011; OQ-03 (link expiry time).

---

## Tips for better journeys

- **Name journeys from the user's point of view** ("Client books an appointment"), not the system's ("Booking module").
- **Keep steps at a consistent level of detail.** One meaningful user action per row.
- **Include the "nothing happens" moments** — waiting for an email, a payment confirmation or an approval are steps too.
- **Design the unhappy paths deliberately.** Empty states, errors and cancellations are where many products feel broken.
- **Check permissions.** If different roles see different things at a step, note it and confirm against the Roles and permissions section of the [PRD Template](PRD-Template.md).
- **Test journeys with real users** using a simple prototype or paper sketch before building. Record findings in the [Product Discovery Workbook](Product-Discovery-Workbook.md).
- **Watch for orphan steps.** A step with no linked FR is a warning sign — add the requirement or remove the step.
- **Give AI coding agents journeys, not just feature lists.** Journeys show how features fit together, which reduces mistakes. See [Working with AI Coding Agents](../guides/Working-with-AI-Coding-Agents.md).

---
*Product Architect v1.0.0 — part of the AI Founder Toolkit.*
