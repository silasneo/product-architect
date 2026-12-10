# Sample AI Build Handoff — ShelfCredit MVP

This is a worked example of **Mode E — AI Build Handoff**. It converts the [Sample PRD](Sample-PRD.md) for ShelfCredit into an implementation brief that a founder can paste into an AI coding agent such as Claude Code, Codex, GitHub Copilot or Cursor. Use it as a model for your own handoff: it shows how to give an agent enough context to build well while keeping it on a short leash — inspect first, plan first, build in phases, test everything and stay inside the approved scope.

> **Illustrative sample.** ShelfCredit and all details are fictional. Stack suggestions are RECOMMENDATIONS to be confirmed, not endorsements.

## How to use this file

1. Read the "Before you paste" checklist below.
2. Copy the **main prompt** (the large block in section 2) into your coding agent at the start of a new session, in the folder that holds your code repository.
3. Do **not** let the agent write code until it has reported on the repository and you have approved its written plan.
4. After each phase, review the work, run the app yourself, then paste the matching **follow-up prompt** from section 3.
5. For more on supervising agents, read [Working with AI Coding Agents](../guides/Working-with-AI-Coding-Agents.md).

### Before you paste

- [ ] The PRD has been reviewed (see the [PRD Review Guide](../guides/PRD-Review-Guide.md) and [PRD Quality Checklist](../tests/PRD-Quality-Checklist.md)).
- [ ] You know which FRs are approved for this build: here FR-001–FR-012, with FR-013 and FR-014 conditional.
- [ ] Open decisions that block early phases (OQ-01 offline, OQ-04 sign-in method and provider, OQ-08 languages) have an answer or a stated temporary default.
- [ ] You have somewhere safe to store secrets (API keys, passwords) — never in the chat or the code.
- [ ] The Sample PRD file is in the repository (for example in a `docs` folder) so the agent can read it.

---

## 1. What Mode E did

Mode E read the PRD and:

- kept only approved scope, listed by requirement ID;
- separated **confirmed decisions** from **RECOMMENDATIONS** and **OPEN DECISIONS**;
- turned data entities into field lists;
- mapped every acceptance criterion (AC) to at least one required test;
- added explicit working rules for the agent (inspect, plan, wait, phase, test, no scope creep, no secrets, ask don't guess);
- wrote one follow-up prompt per development phase.

---

## 2. Main prompt (copy and paste)

~~~text
You are acting as a senior full-stack engineer building the MVP of "ShelfCredit", a mobile-friendly progressive web app (PWA) for small independent shops. The full product requirements are in the PRD (docs/Sample-PRD.md, version v0.9). This brief summarises what you are approved to build. If this brief and the PRD disagree, stop and ask me.

=====================================================================
WORKING RULES — FOLLOW THESE EXACTLY
=====================================================================
1. INSPECT FIRST. Before changing anything, inspect the existing repository: folder structure, languages, frameworks, dependencies, existing tests, configuration, scripts and any docs. Report your findings to me in a short written summary. Do not create, edit or delete any file during inspection.
2. PLAN, THEN WAIT. After the inspection, write an implementation plan covering: proposed stack (if not already present), architecture, data model, folder structure, phase-by-phase task list, test approach and risks. Then STOP and wait for my explicit approval. Do not write code until I reply "Plan approved".
3. BUILD IN PHASES. Deliver one phase at a time (Phase 0 to Phase 4 below). At the end of each phase, STOP, summarise what you built, list files changed, show test results, explain how I can try it, and wait for my review.
4. TEST EVERYTHING. Write automated tests for every acceptance criterion listed in this brief and run them. Report pass/fail honestly. Never delete or weaken a test to make it pass.
5. NO SCOPE CREEP. Do not add features, screens, libraries or integrations outside the approved scope. If you think something is missing, propose it as a question — do not build it.
6. NO SECRETS IN CODE. Never hard-code secrets, API keys, passwords or tokens. Use environment variables and provide an example environment file with placeholder values only. Never commit real credentials.
7. ASK, DON'T GUESS. Keep a running list of ASSUMPTIONS and QUESTIONS. When something is unclear, ask me rather than guessing. Mark any assumption you must make temporarily as "ASSUMPTION — please confirm".
8. Explain technical terms briefly in plain language; I am a non-technical founder.

=====================================================================
PRODUCT CONTEXT
=====================================================================
- Users: owners of small independent shops (grocery, general store, hardware/building supplies) with 1–10 staff, using low-end Android smartphones, often on weak mobile connections.
- Problem: they run out of fast-moving stock, over-buy slow stock and cannot show lenders reliable records.
- Product: quick stock recording, low-stock alerts, a simple dashboard, an owner-controlled "Stock & Sales Summary", and a consent-based referral request to a licensed lending partner.
- CRITICAL: ShelfCredit does NOT lend money. It must never show or imply loan approval, amounts, rates or terms. All lending decisions belong to the partner.

=====================================================================
APPROVED SCOPE (by PRD requirement ID)
=====================================================================
MUST (approved):
- FR-001 Account sign-up, sign-in and shop profile
- FR-002 Add and edit product
- FR-003 Record stock-in
- FR-004 Record sale / stock-out
- FR-005 Stock adjustment with reason
- FR-006 Low-stock alerts
- FR-007 Dashboard
- FR-008 Generate Stock & Sales Summary (with PDF)
- FR-009 Share summary with a named partner (consent + expiring link)
- FR-010 Financing referral request
- FR-011 Revoke consent
- FR-012 Audit log
SHOULD (build in Phase 4 ONLY if I confirm at that point):
- FR-013 Staff role and invitations (but design the permission model for Owner and Staff from Phase 0)
- FR-014 CSV product import

OUT OF SCOPE — do not build:
- FR-015 Barcode scanning (COULD, not approved)
- Any lending, credit scoring or loan calculation
- Payments, billing, subscriptions
- Supplier ordering, POS/till integration, multi-branch, accounting integrations
- Full offline mode with sync (OPEN DECISION OQ-01 — design so it could be added later; do not build it)
- A real partner API integration

=====================================================================
DECISIONS
=====================================================================
CONFIRMED:
- Mobile-first PWA; usable at 360 px screen width.
- Roles: Owner, Staff, Lending Partner (external, link-only access), Platform Admin.
- Entities DE-001 to DE-010 as listed below.
- Partner delivery is an EXTERNAL DEPENDENCY: implement behind a "ReferralDelivery" interface with (a) a mock implementation used in development and tests and (b) an email implementation. The referral feature must be controlled by a configuration flag, OFF by default in production.
- Server-side enforcement of all permissions and shop (tenant) isolation.

RECOMMENDATIONS (propose and confirm with me — do not assume):
- Stack options, choose one and justify in your plan, or use what the repository already has:
  Option A: TypeScript full-stack web framework + PostgreSQL + an ORM with migrations.
  Option B: Python web framework + PostgreSQL + server-rendered pages with light JavaScript.
  Option C: a managed backend service (hosted database + auth) with a lightweight front end.
- Server-side PDF generation with a standard library.
- HTTPS everywhere; encryption at rest via the hosting provider.

OPEN DECISIONS (ask me; use the stated temporary default only if I say so):
- OQ-04 Sign-in method (email/phone + password or one-time code) and email/SMS provider. Temporary default: email + password, with notifications sent through a mock provider.
- OQ-08 Languages and currencies. Temporary default: English, one currency per shop.
- OQ-09 Default share-link expiry. Temporary default: 14 days, maximum 30.
- OQ-10 Summary shows sales value or quantities only. Temporary default: both.
- Hosting, analytics tool, availability target.

=====================================================================
ARCHITECTURE CONSIDERATIONS
=====================================================================
- Keep it simple: one web application + one relational database. No microservices.
- Stock quantity is derived from StockMovement records; you may cache current_quantity on Product but it must be updated in the same database transaction as the movement.
- Movements are append-only (never updated or deleted).
- Every write request from the client carries a client_reference (idempotency key — a unique ID so a retried request is saved only once).
- Times stored in UTC; shop timezone used for date ranges and "one alert per day".
- Summaries store a frozen JSON snapshot; never recalculate.
- Share tokens: long random values; store only a hash; check expiry and revocation on every request.
- Background jobs (notification retries, referral delivery retries) via a simple job queue or scheduled task — propose an approach.

COMPONENTS
- Auth & session; Shop profile; Product catalogue; Stock movements; Alerts; Dashboard; Summaries & PDF; Sharing & consent; Referrals (+ ReferralDelivery interface); Audit log; Platform Admin (partner list, support access); Notifications (behind an interface with a mock).

=====================================================================
USER ROLES AND PERMISSIONS
=====================================================================
- Owner: everything for their own shop.
- Staff: view catalogue (name, unit, quantity, sale price), record stock-in and sales, view low-stock list. Cannot see cost prices, stock value, summaries, financing, audit log; cannot adjust stock.
- Lending Partner: no account; can only open a summary through an active, unexpired, unrevoked share link.
- Platform Admin: manage LendingPartner list; access shop data only under an active support_access ConsentRecord granted by the Owner; every access audit-logged.

=====================================================================
USER FLOWS
=====================================================================
- J-01 First stock setup: sign up -> shop profile -> add products (progress "x of 20") -> dashboard.
- J-02 Record sale and low-stock alert: search product -> Sale -> quantity -> confirm -> alert if quantity <= reorder level. Sale above stock on hand is blocked with options to stock-in or adjust.
- J-03 Summary and referral: Financing readiness -> date range -> generate -> download PDF or Request a referral -> select partner -> consent screen (what, who, until when, how to revoke) -> confirm -> status shown -> revoke any time.

=====================================================================
DATA MODEL (fields per entity)
=====================================================================
DE-001 Shop: id, name, business_type (grocery | general | hardware | other), currency_code, timezone, created_at, updated_at.
DE-002 User: id, shop_id (null for Platform Admin), name, login_identifier (unique), credential reference (hashed password or auth provider id), role (owner | staff | platform_admin), status (active | invited | disabled), last_login_at, created_at.
DE-003 Product: id, shop_id, name, name_normalised (unique per shop), unit, cost_price, sale_price, reorder_level, current_quantity, sku (optional, unique per shop), barcode (optional, unused in MVP), category (optional), is_archived, created_at, updated_at.
DE-004 StockMovement: id, shop_id, product_id, type (stock_in | sale | adjustment), signed_quantity, reason_code (required for adjustment: count_correction | damaged | expired | theft_or_loss | returned_to_supplier | other), note, unit_cost_at_time, unit_price_at_time, recorded_by_user_id, occurred_at, recorded_at, client_reference (unique per shop).
DE-005 Alert: id, shop_id, product_id, type (low_stock), quantity_at_trigger, reorder_level_at_trigger, alert_local_date, status (new | seen | resolved), created_at. Unique (product_id, alert_local_date).
DE-006 Summary: id, shop_id, generated_by_user_id, date_from, date_to, timezone, generated_at, snapshot_json, notice_text, pdf_reference.
DE-007 ReferralRequest: id, shop_id, summary_id, partner_id, consent_id, purpose (optional), amount_range (optional, self-declared), status (submitted | delivery_failed | delivered | withdrawn), attempt_count, submitted_at, delivered_at, created_by_user_id.
DE-008 ConsentRecord: id, shop_id, owner_user_id, purpose (share_summary | referral | support_access), partner_id (null for support_access), summary_id (null for support_access), consent_text_version, granted_at, expires_at, revoked_at, token_hash, status (active | expired | revoked).
DE-009 AuditLogEntry: id, shop_id (nullable), actor_user_id (nullable for partner link access), actor_role, action, entity_type, entity_id, created_at, metadata_json (no secrets, tokens or summary contents).
DE-010 LendingPartner: id, name, referral_contact_email, channel (email | mock), is_active, consent_wording_version, created_at.

=====================================================================
API AND INTEGRATION REQUIREMENTS
=====================================================================
- Design a small internal API (the way the front end talks to the server) grouped by component; list endpoints in your plan.
- All endpoints require authentication except sign-up, sign-in and the share-link viewer.
- ReferralDelivery interface: deliver(referral) -> delivered | failed(reason). Mock implementation records calls for tests. Retry failed deliveries up to 3 times.
- Notification interface: send(recipient, template, data). Mock provider by default.
- No external partner API. No real provider credentials in code.

=====================================================================
UI/UX EXPECTATIONS
=====================================================================
- Mobile-first, large touch targets, numeric keypad for quantities.
- Sale or stock-in for a found product in no more than 3 taps plus quantity.
- Plain language; every error says what to do next.
- Every financing screen shows: "ShelfCredit does not lend money. [Partner name] makes all lending decisions."
- Summary and PDF show generation date/time, date range, timezone and "Self-reported data, not audited."
- Lightweight pages suitable for weak connections; keep entered data on screen if a request fails.

=====================================================================
BUSINESS LOGIC AND VALIDATION
=====================================================================
- BR-001 No negative stock: sale above stock on hand is rejected.
- BR-002 Adjustments require a reason code; note required for "other".
- BR-003 Only Owner can generate/share summaries, create referrals, manage consent.
- BR-004 Consent = one partner + one summary + expiry; revocable; revocation immediate.
- BR-005 Summary is a snapshot with notice; never recalculated.
- BR-006 Alert when quantity <= reorder level, max one per product per shop-local day.
- BR-007 Staff cannot see cost, value, summaries, financing, audit log.
- BR-008 Product name unique per shop (case-insensitive, trimmed); SKU unique if present.
- BR-009 Movements immutable.
- BR-010 Summary range: start <= end, end not in future, max 12 months, shop timezone.
- BR-011 Platform Admin access only with support consent; logged.
- BR-012 No lending decisions or loan terms anywhere in the product.
- Prices >= 0 with 2 decimals; quantities > 0 for movements; shop name 2–80 characters; CSV max 2,000 rows.

=====================================================================
SECURITY
=====================================================================
- Server-side role and tenant checks on every request; tests must prove Staff and other shops are refused.
- Hash passwords with a modern algorithm; secure, HTTP-only session cookies or equivalent.
- Rate-limit sign-in and share-link access.
- Store share tokens hashed; deny expired/revoked links; log every access.
- Secrets only in environment variables; provide an example env file with placeholders.
- Do not log personal data, prices or summary contents in application logs or analytics.
- Audit log is append-only; if the audit write fails, the sensitive action fails.

=====================================================================
TESTING — each AC needs at least one automated test
=====================================================================
AC-001 sign-up creates Owner + Shop + audit entry | AC-002 duplicate identifier rejected neutrally
AC-003 product saved with opening stock movement | AC-004 duplicate name (case/space-insensitive) blocked
AC-005 stock-in increases quantity, one movement | AC-006 sale decreases quantity, price stored
AC-007 sale above stock rejected, nothing written | AC-008 adjustment without reason rejected
AC-009 counted quantity creates correct signed adjustment + audit | AC-010 alert created at threshold
AC-011 no second alert same shop-local day | AC-012 stock value = sum(quantity x cost)
AC-013 Staff cannot receive value/cost/financing data from server | AC-014 summary snapshot unchanged after new movements; notice shown
AC-015 invalid date ranges rejected | AC-016 consent record stores partner, summary, expiry, text version
AC-017 expired link denied and logged | AC-018 referral creates request + consent + delivery attempt (mock)
AC-019 delivery failure -> status, retries, Owner informed | AC-020 revoked link denied immediately + audit
AC-021 one audit entry per sensitive action | AC-022 Staff refused for restricted actions (Phase 4, if approved)
AC-023 CSV preview, row errors, confirm-before-import (Phase 4, if approved)
Also test: tenant isolation (Shop A cannot read Shop B), idempotent retries (same client_reference saved once), timezone boundaries for alerts and summaries.
Report a table: AC ID -> test name -> pass/fail.

=====================================================================
IMPLEMENTATION SEQUENCE
=====================================================================
Phase 0 — Setup: stack confirmation, project skeleton, environment config, database and migrations for DE-001 to DE-010, auth skeleton, role/tenant guard, audit log foundation, test runner and CI (automatic test runs). STOP for review.
Phase 1 — Catalogue & stock: FR-001 to FR-005, FR-012. Tests AC-001 to AC-009, AC-021. STOP.
Phase 2 — Alerts & dashboard: FR-006, FR-007. Tests AC-010 to AC-013. STOP.
Phase 3 — Summary & referral: FR-008 to FR-011, ReferralDelivery mock + email, feature flag OFF by default. Tests AC-014 to AC-020. STOP.
Phase 4 — Hardening & pilot: FR-013, FR-014 only if I confirm; NFR checks (page weight, retries), security review, backups guidance, deployment notes. Tests AC-022, AC-023 if built. STOP.

=====================================================================
YOUR FIRST RESPONSE
=====================================================================
Do only this now:
1. Inspect the repository and report findings (no changes).
2. List your ASSUMPTIONS and QUESTIONS.
3. Then wait. I will ask for the written plan next.
~~~

---

## 3. Follow-up prompts by phase

Paste these one at a time, only after you have reviewed the previous step.

**After the inspection report — request the plan**

~~~text
Thanks. Now write the implementation plan described in Working Rule 2: recommended stack option with reasons, architecture, data model, endpoint list, folder structure, Phase 0–4 task lists, test approach mapped to AC IDs, risks, and your updated ASSUMPTIONS and QUESTIONS. Do not write any code. Wait for "Plan approved".
~~~

**Phase 0 — Setup**

~~~text
Plan approved, with these answers to your questions: [paste answers]. Start Phase 0 only: project skeleton, environment config with an example env file (placeholders only), migrations for DE-001 to DE-010, auth skeleton, role and tenant guard, audit log foundation, test runner and CI. Show me how to run the app and the tests locally. Then STOP and report files changed, test results and open questions.
~~~

**Phase 1 — Catalogue & stock**

~~~text
Phase 0 reviewed. Start Phase 1: FR-001 to FR-005 and FR-012. Write and run tests for AC-001 to AC-009 and AC-021, plus tenant isolation and idempotent retry tests. Do not start alerts or dashboard. STOP when done and give me the AC -> test -> result table and steps to try sign-up, adding a product and recording a sale on my phone.
~~~

**Phase 2 — Alerts & dashboard**

~~~text
Phase 1 reviewed. Start Phase 2: FR-006 and FR-007. Notifications go through the mock provider only. Write and run tests for AC-010 to AC-013, including the shop-timezone day boundary. STOP and report.
~~~

**Phase 3 — Summary & referral**

~~~text
Phase 2 reviewed. Start Phase 3: FR-008 to FR-011. Implement the ReferralDelivery interface with mock and email implementations; the referral feature flag must be OFF by default in production. Use the exact wording "ShelfCredit does not lend money" and "Self-reported data, not audited". Write and run tests for AC-014 to AC-020. STOP and report, including a sample PDF generated from test data.
~~~

**Phase 4 — Hardening & pilot**

~~~text
Phase 3 reviewed. Start Phase 4. [Choose: "Build FR-013 and FR-014" OR "Skip FR-013 and FR-014".] Then: check page weight and behaviour on a slow connection, review security (permissions, rate limits, token handling, secrets), document backup and restore steps, and write deployment notes. Run the full test suite. STOP and give me a pilot-readiness summary listing anything still open (including OQ-02 legal advice before the referral flag is turned on).
~~~

**If the agent goes off-track**

~~~text
Stop. That change is outside the approved scope / skips a review step. Revert it, explain what happened, and return to the current phase. Remember: no new features without my approval, and ask rather than guess.
~~~

---

## 4. Review checklist after each phase

- Did the agent stop and wait as instructed?
- Does every AC in the phase have a passing test, and did you see the test output?
- Did any new feature, screen or library appear that you did not approve?
- Are there any secrets, passwords or keys in the code? (There should be none.)
- Can you try the new feature yourself on a phone?
- Has the assumptions-and-questions list been updated and answered?

If an answer is "no", use the off-track prompt above before moving on. Record scope changes in the [Sample PRD](Sample-PRD.md) first, then update the handoff — the PRD stays the source of truth.

## 5. Related files

- Where this started: [Sample Idea Intake](Sample-Idea-Intake.md)
- The evidence behind the scope: [Sample Product Discovery](Sample-Product-Discovery.md)
- The source PRD: [Sample PRD](Sample-PRD.md) and the blank [PRD Template](../templates/PRD-Template.md)
- How the modes work: [SKILL.md](../SKILL.md)

---

*Product Architect v1.0.0 — part of the AI Founder Toolkit.*
