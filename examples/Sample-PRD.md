# Sample PRD — ShelfCredit MVP

This is a complete worked example of a product requirements document (PRD) produced in **Mode D — PRD Architect**. It follows the 32-section structure of the [PRD Template](../templates/PRD-Template.md) and builds on the [Sample Idea Intake](Sample-Idea-Intake.md) and [Sample Product Discovery](Sample-Product-Discovery.md). Use it to see how much detail a build-ready PRD needs, how requirements are written so that a developer or AI coding agent can build and test them, and how unknowns are flagged instead of guessed.

> **Illustrative sample.** ShelfCredit, its founder, users and all research are fictional. Targets are HYPOTHESIS targets, not real benchmarks. Nothing in this document is legal or regulatory advice.

## How to use this file

- Read sections 1–15 to understand the *why* and *who*; read 16–28 for the *what* a builder needs; sections 29–32 cover risks, open questions, handoff and phases.
- Notice the evidence labels and the "Not applicable — reason" entries: a good PRD is honest about what is unknown.
- Review your own PRD against the [PRD Quality Checklist](../tests/PRD-Quality-Checklist.md) and the [PRD Review Guide](../guides/PRD-Review-Guide.md).
- See section 31 and the [Sample AI Build Handoff](Sample-AI-Build-Handoff.md) for how this PRD is turned into a coding-agent brief.

---

## 1. Document control and version

| Field | Value |
|---|---|
| Product | ShelfCredit (fictional) |
| Document | MVP Product Requirements Document |
| Version | v0.9 sample |
| Status | Illustrative sample |
| Author | Amara (founder), drafted with Mode D — PRD Architect |
| Reviewers | Adviser (product); qualified legal counsel (sections 24–25) — not yet engaged |
| Related documents | [Sample Idea Intake](Sample-Idea-Intake.md), [Sample Product Discovery](Sample-Product-Discovery.md), [Sample AI Build Handoff](Sample-AI-Build-Handoff.md) |

## 2. Executive summary

ShelfCredit is a mobile-friendly progressive web app (PWA — a website that can be installed on a phone's home screen and behaves like an app) for owners of small independent shops. It lets them record stock quickly, receive low-stock alerts, see fast and slow movers, and generate a **Stock & Sales Summary** they control. Owners can request a **referral** to a licensed lending partner and share the summary with explicit, revocable consent.

**ShelfCredit does not lend money in the MVP.** All lending decisions belong to the partner. Direct lending is LATER.

## 3. Product overview

| Field | Value |
|---|---|
| One-liner | A mobile-friendly app that helps small independent shops record stock, avoid stock-outs and produce an owner-controlled Stock & Sales Summary for a financing conversation with a licensed lending partner. |
| Product type | Business-to-business software for very small retailers (inventory management plus financing-readiness tools) |
| Platform | Progressive web app for low-end smartphones; offline tolerance is an OPEN DECISION (OQ-01) |
| Geography | An illustrative mid-sized city (fictional; no specific country or regulations assumed) |
| Revenue model | HYPOTHESIS (H-06): free pilot, then a small monthly owner subscription; partner referral fees are an OPEN DECISION pending legal advice (OQ-03) |
| Stage | Pre-build: idea clarified, illustrative discovery complete, concierge pilot (EXP-01) planned |

## 4. Problem statement

Owners of small independent shops (1–10 staff) track stock on paper, spreadsheets or memory. They run out of fast-moving items, over-buy slow items and tie up cash. Without reliable records they struggle to show lenders evidence of their trading, so they cannot easily access working capital to restock. — RESEARCH FINDING (illustrative interviews, Confidence: Medium) and FOUNDER ASSUMPTION.

## 5. Background and context

| Evidence | Label | Confidence |
|---|---|---|
| 7 of 8 owners described a recent staple stock-out (ILLUSTRATIVE — fictional) | RESEARCH FINDING | Medium |
| 5 of 8 abandoned spreadsheets/notebooks because they were slow (ILLUSTRATIVE — fictional) | RESEARCH FINDING | Medium |
| 4 of 8 were asked for records by lenders they could not produce (ILLUSTRATIVE — fictional) | RESEARCH FINDING | Medium |
| One of two lenders interested in referrals (ILLUSTRATIVE — fictional) | RESEARCH FINDING | Low |
| Owners want to choose exactly what is shared (ILLUSTRATIVE — fictional) | RESEARCH FINDING | Medium |
| Legal position of referral model unknown | OPEN DECISION / EXTERNAL DEPENDENCY | — |

## 6. Goals and measurable outcomes

All targets are **HYPOTHESIS targets** for a pilot of 15–25 shops over 8 weeks. They will be revised after the pilot.

| Goal | Metric | HYPOTHESIS target | Linked |
|---|---|---|---|
| G-1 Owners record stock regularly | % of pilot shops recording ≥1 movement in at least 3 of 4 consecutive weeks | ≥60% | H-01 |
| G-2 Fast setup | % of shops with ≥20 products within 7 days of sign-up | ≥80% | H-03 |
| G-3 Alerts lead to action | % of low-stock alerts followed by a stock-in for that product within 7 days | ≥50% | H-02 |
| G-4 Summary is valued | % of active owners generating ≥1 summary within 8 weeks | ≥40% | H-04 |
| G-5 Referral pathway works | Referral requests delivered to the partner during pilot | ≥5, with partner rating most "useful" | H-04, H-05 |
| G-6 Trust | Data shared without valid consent | Zero (absolute requirement, not a hypothesis) | BR-004 |

## 7. Non-goals

- ShelfCredit will not lend money, assess creditworthiness, score shops or make or influence lending decisions.
- It will not process payments or act as a till (point of sale).
- It will not place orders with suppliers.
- It will not provide accounting, tax or audited financial statements.
- It will not collect personal data about the shop's customers.

## 8. Target users and personas

| Role | Who | Persona |
|---|---|---|
| Owner (primary) | Owner of a grocery, general store or hardware/building supplies shop | Grace (grocery), Tunde (hardware) — see [Sample Product Discovery](Sample-Product-Discovery.md) |
| Staff (secondary) | Stock clerk or cashier | Tunde's stock clerk |
| Lending Partner (external) | Licensed lender receiving consented referrals | EXTERNAL DEPENDENCY |
| Platform Admin (internal) | ShelfCredit support person | Amara during pilot |

## 9. Jobs-to-be-done

- JTBD-1: know early when a fast mover is running low.
- JTBD-2: see what sells and what doesn't before buying.
- JTBD-3: show a lender organised records.
- JTBD-4: have staff record movements consistently without seeing costs.

## 10. Value proposition

**For shop owners** — HYPOTHESIS, Confidence: Medium (based on illustrative interviews):
- Record a delivery or sale in seconds on the phone they already own.
- Know before a fast mover runs out, through low-stock alerts at a reorder level they choose.
- See which items tie up cash, so they buy less slow stock.
- Turn everyday records into a clear Stock & Sales Summary they control, and start a financing conversation with a licensed lender without handing over everything.

**For the lending partner** — HYPOTHESIS, Confidence: Low (one interested lender, illustrative):
- Referrals from owners who arrive with organised, dated stock and sales records.
- Explicit, documented owner consent for every summary shared.
- Clear limits: the summary is self-reported and not audited; the partner keeps full control of its own checks and lending decisions.

## 11. Product positioning

**Positioning statement (HYPOTHESIS):** For owners of small independent shops who lose sales to stock-outs and cannot show lenders reliable records, ShelfCredit is a simple phone-based stock tool that turns quick daily recording into low-stock alerts and an owner-controlled financing-readiness summary. Unlike notebooks or spreadsheets, it gives timely alerts and shareable records; unlike a full point-of-sale system, it needs no new hardware or complex setup.

| Alternative | What owners like (HYPOTHESIS) | Where it falls short (HYPOTHESIS) | ShelfCredit's intended difference |
|---|---|---|---|
| Paper notebook / memory | Free, familiar, no device needed | No alerts; hard to total; not credible to lenders | Same speed, plus alerts and a dated summary |
| Spreadsheet on a phone | Flexible, free | Slow to update on a small screen; often abandoned; easy to break | Purpose-built recording in a few taps; fixed rules (no negative stock, reasons for adjustments) |
| Generic point-of-sale (POS) system | Records every sale automatically | Cost, hardware and setup effort; not designed around financing readiness | Lightweight, no hardware; summary and consent-based referral built in |
| Going directly to a lender | No new tool needed | Owner arrives without organised records | Owner arrives with a summary they chose to share |

No specific competitor products are named or described here. Mode C — Market and Competitor Analyst should verify these assumptions using the [Competitor Research Log](../templates/Competitor-Research-Log.md).

## 12. MVP scope

| Feature | Priority | FRs |
|---|---|---|
| Account sign-up, sign-in and shop profile | MUST | FR-001 |
| Product catalogue (add/edit, unit, cost, price, reorder level) | MUST | FR-002 |
| Stock movements: stock-in, sale/stock-out, adjustment with reason | MUST | FR-003, FR-004, FR-005 |
| Low-stock alerts | MUST | FR-006 |
| Dashboard (stock value, fast/slow movers) | MUST | FR-007 |
| Stock & Sales Summary (date range, PDF/share link) | MUST | FR-008, FR-009 |
| Financing referral request with consent | MUST | FR-010 |
| Consent revocation | MUST | FR-011 |
| Audit log | MUST | FR-012 |
| Staff user role with limited permissions | SHOULD | FR-013 |
| CSV product import | SHOULD | FR-014 |
| Barcode scanning | COULD | FR-015 |

## 13. Out-of-scope features

| Item | Priority | Reason |
|---|---|---|
| In-app loans / ShelfCredit lending | LATER | Capital, credit risk and likely licensing; see section 25 |
| Supplier ordering | LATER | Outside core hypothesis |
| POS / till integration | LATER | Complexity; not needed to test H-01–H-05 |
| Multi-branch shops | LATER | Segment S4 deferred |
| Accounting integrations | LATER | Not needed for MVP |
| Billing and subscriptions | LATER | Pricing still a HYPOTHESIS (H-06); pilot is free |
| Full offline mode | OPEN DECISION | OQ-01 |

## 14. User journeys

Detailed journey maps can be built with the [User Journey Template](../templates/User-Journey-Template.md).

**J-01 — First stock setup (Owner).** Grace signs up with her phone number or email → creates shop profile (name, type, currency, timezone) → is guided to add her first products (name, unit, cost, price, reorder level, opening quantity) or import a CSV (SHOULD) → sees "20 products added" progress → lands on the dashboard. *Success:* ≥20 products in first week (G-2).

**J-02 — Record sale/stock-out and receive low-stock alert (Owner or Staff).** Cashier searches "cooking oil" → taps "Sale" → enters quantity 3 → confirms → quantity drops from 8 to 5 → reorder level is 5, so an alert is created → Grace sees the alert badge and, if enabled, a notification → she records a stock-in after restocking. *Failure path:* if the sale exceeds stock on hand, it is blocked and the user is offered an adjustment with reason (BR-001).

**J-03 — Generate and share summary; request referral (Owner only).** Tunde opens "Financing readiness" → chooses a date range → generates a summary (snapshot with "Self-reported data, not audited" notice) → downloads PDF or chooses "Request a referral" → selects the named partner → reads plain-language consent (what is shared, with whom, until when, how to revoke) → confirms → the partner receives a secure, expiring link → Tunde sees status "Delivered" and can revoke at any time.

## 15. User stories

| ID | Story | Priority | FR |
|---|---|---|---|
| US-001 | As an owner, I want to create an account and shop profile so that my records belong to my shop. | MUST | FR-001 |
| US-002 | As an owner, I want to add products with unit, cost, price and reorder level so that I can track them. | MUST | FR-002 |
| US-003 | As an owner or staff member, I want to record a delivery in seconds so that stock stays accurate. | MUST | FR-003 |
| US-004 | As an owner or staff member, I want to record a sale so that quantities update. | MUST | FR-004 |
| US-005 | As an owner, I want to correct stock with a reason so that my records stay honest. | MUST | FR-005 |
| US-006 | As an owner, I want to be alerted when an item is low so that I can restock in time. | MUST | FR-006 |
| US-007 | As an owner, I want to see stock value and fast/slow movers so that I buy wisely. | MUST | FR-007 |
| US-008 | As an owner, I want a summary for a date range so that I can show a lender my trading. | MUST | FR-008 |
| US-009 | As an owner, I want to choose exactly who sees my summary and until when. | MUST | FR-009, FR-011 |
| US-010 | As an owner, I want to request a referral to a licensed lender so that I can start a financing conversation. | MUST | FR-010 |
| US-011 | As an owner, I want staff to record movements without seeing costs or financing. | SHOULD | FR-013 |
| US-012 | As an owner, I want to import my product list from a spreadsheet. | SHOULD | FR-014 |

## 16. Functional requirements

```text
Requirement ID: FR-001
Requirement name: Account sign-up, sign-in and shop profile
Priority: MUST
Actor: Owner
Trigger: New user selects "Create account"
Preconditions: None
Expected behaviour: User registers with a phone number or email (method: OPEN DECISION, OQ-04) and password or one-time code; creates a Shop with name, business type, currency and timezone; becomes that shop's Owner. Returning users sign in and see only their shop's data.
Business rules: BR-007, BR-011
Validation: Login identifier unique across platform; shop name 2–80 characters; currency and timezone required.
Success scenario: Account and shop created; user lands on "Add your first products".
Failure scenario: Identifier already registered — show "An account already exists. Sign in instead?" without revealing other account details.
Acceptance criteria:
  AC-001 Given a new user with a valid unused identifier, When they complete sign-up and shop profile, Then a User with role Owner and a linked Shop are created and an audit entry is recorded.
  AC-002 Given an identifier already in use, When sign-up is submitted, Then no account is created and a neutral message is shown.
Dependencies: Email/SMS provider for verification codes (OPEN DECISION)
```

```text
Requirement ID: FR-002
Requirement name: Add and edit product
Priority: MUST
Actor: Owner
Trigger: Owner taps "Add product" or edits an existing product
Preconditions: Signed in as Owner
Expected behaviour: Owner enters name, unit (e.g., piece, kg, litre, bag, box), cost price, sale price, reorder level and optional opening quantity, SKU and category. Opening quantity creates a stock-in movement labelled "Opening stock". Products can be archived, not deleted, once they have movements.
Business rules: BR-008, BR-009
Validation: Name required, unique per shop (case-insensitive, trimmed); prices >= 0 with two decimal places; reorder level and opening quantity whole or decimal numbers >= 0 depending on unit.
Success scenario: Product appears in catalogue with current quantity.
Failure scenario: Duplicate name — show existing product and offer to open it instead.
Acceptance criteria:
  AC-003 Given valid product details, When the Owner saves, Then the product is listed and any opening quantity appears as an "Opening stock" movement.
  AC-004 Given a product named "Rice 5kg" exists, When the Owner adds " rice 5KG ", Then saving is blocked and the existing product is offered.
Dependencies: FR-001
```

```text
Requirement ID: FR-003
Requirement name: Record stock-in
Priority: MUST
Actor: Owner or Staff
Trigger: User selects a product and taps "Stock in"
Preconditions: Product exists and is not archived
Expected behaviour: User enters quantity received and optional unit cost (defaults to product cost price) and note. A StockMovement of type stock_in is created and current quantity increases.
Business rules: BR-009
Validation: Quantity > 0; unit cost >= 0.
Success scenario: Confirmation shows new quantity within 2 seconds on a normal connection.
Failure scenario: Network failure — entry is kept on screen and retried with the same client reference, never duplicated (NFR-004).
Acceptance criteria:
  AC-005 Given a product with quantity 4, When a stock-in of 10 is recorded, Then quantity becomes 14 and one movement exists with the recorder and timestamp.
Dependencies: FR-002
```

```text
Requirement ID: FR-004
Requirement name: Record sale / stock-out
Priority: MUST
Actor: Owner or Staff
Trigger: User selects a product and taps "Sale"
Preconditions: Product exists and is not archived
Expected behaviour: User enters quantity sold (default 1). A StockMovement of type sale is created with the sale price at that time; quantity decreases. Low-stock check runs (FR-006).
Business rules: BR-001, BR-006, BR-009
Validation: Quantity > 0 and <= current quantity.
Success scenario: Quantity updated; alert raised if threshold reached.
Failure scenario: Quantity exceeds stock on hand — sale blocked with message "Only 2 in stock. Record a stock-in or adjust stock first."
Acceptance criteria:
  AC-006 Given quantity 8 and reorder level 5, When a sale of 3 is recorded, Then quantity becomes 5 and a sale movement is stored with the price at the time.
  AC-007 Given quantity 2, When a sale of 3 is attempted, Then no movement is created, quantity stays 2 and the adjust/stock-in options are shown.
Dependencies: FR-002, FR-006
```

```text
Requirement ID: FR-005
Requirement name: Stock adjustment with reason
Priority: MUST
Actor: Owner (Staff if permitted by FR-013 — default: not permitted)
Trigger: User taps "Adjust stock"
Preconditions: Product exists
Expected behaviour: User enters a positive or negative change (or a counted quantity, from which the change is calculated), selects a reason code and optional note. A StockMovement of type adjustment is created.
Business rules: BR-001, BR-002, BR-009
Validation: Reason code required; note required if reason is "Other"; resulting quantity >= 0.
Success scenario: Quantity updated; audit entry created.
Failure scenario: Missing reason — save blocked with inline error.
Acceptance criteria:
  AC-008 Given an adjustment without a reason code, When saved, Then it is rejected and no movement is created.
  AC-009 Given quantity 10, When the Owner records a counted quantity of 7 with reason "Damaged", Then an adjustment of -3 is stored with the reason and an audit entry exists.
Dependencies: FR-002, FR-012
```

```text
Requirement ID: FR-006
Requirement name: Low-stock alerts
Priority: MUST
Actor: System; received by Owner
Trigger: Any movement leaves a product's quantity <= its reorder level
Preconditions: Product has a reorder level > 0
Expected behaviour: System creates an Alert (in-app list and badge). If an external channel is enabled, a notification is sent (OQ-04). Alert is marked resolved when quantity rises above the reorder level.
Business rules: BR-006
Validation: At most one alert per product per shop-local calendar day.
Success scenario: Owner sees "Cooking oil 1L: 5 left (reorder at 5)".
Failure scenario: External notification fails — in-app alert still shown; failure logged and retried once.
Acceptance criteria:
  AC-010 Given reorder level 5 and quantity 6, When a sale of 1 is recorded, Then one Alert is created for that product.
  AC-011 Given an alert was created today for a product, When another sale lowers its quantity further the same shop-local day, Then no new alert is created.
Dependencies: FR-004, notification provider (OPEN DECISION)
```

```text
Requirement ID: FR-007
Requirement name: Dashboard
Priority: MUST
Actor: Owner (Staff see a reduced view)
Trigger: User opens the app
Preconditions: Signed in
Expected behaviour: Owner sees total stock value at cost, number of low-stock items, top 5 fast movers and top 5 slow movers (by units sold over the last 30 days, shop timezone), and recent movements. Staff see low-stock items and recent movements only.
Business rules: BR-007
Validation: Values calculated from movements; products without sales in period listed as slow movers only if they have stock on hand.
Success scenario: Dashboard loads with correct figures.
Failure scenario: No data yet — show guidance to add products.
Acceptance criteria:
  AC-012 Given known movements, When the Owner opens the dashboard, Then stock value equals the sum of quantity x cost price for active products.
  AC-013 Given a Staff user, When they open the dashboard, Then stock value, cost prices and the financing area are not shown or returned by the server.
Dependencies: FR-003, FR-004, FR-005
```

```text
Requirement ID: FR-008
Requirement name: Generate Stock & Sales Summary
Priority: MUST
Actor: Owner
Trigger: Owner selects "Create summary" and a date range
Preconditions: Shop has at least one movement in range
Expected behaviour: System creates a Summary snapshot: shop name and type, date range, generation date and time, total units and value sold, stock-in totals, closing stock value, top movers, number of adjustments by reason, recording consistency (weeks with entries), and the notice "Self-reported data, not audited. Generated by ShelfCredit on [date]." A PDF can be downloaded.
Business rules: BR-003, BR-005, BR-010
Validation: Start <= end; end not in the future; range <= 12 months; dates interpreted in shop timezone.
Success scenario: Summary appears in "My summaries" and as PDF.
Failure scenario: Invalid range — inline error; no summary created.
Acceptance criteria:
  AC-014 Given valid movements, When a summary is generated, Then its figures do not change if movements are later added, and it displays generation date and the not-audited notice.
  AC-015 Given an end date in the future or a range over 12 months, When generate is tapped, Then no summary is created and the reason is shown.
Dependencies: FR-003 to FR-005
```

```text
Requirement ID: FR-009
Requirement name: Share summary with a named partner (consent and share link)
Priority: MUST
Actor: Owner
Trigger: Owner taps "Share" on a summary
Preconditions: Summary exists; at least one active LendingPartner configured
Expected behaviour: Owner selects a named partner and an expiry (default 14 days — OQ-09; maximum 30 days), reads plain-language consent text and confirms. System creates a ConsentRecord and an unguessable, expiring share link that shows only that summary in read-only form.
Business rules: BR-003, BR-004, BR-005
Validation: Partner and expiry required; consent checkbox must be actively ticked.
Success scenario: Link created; Owner sees who has access and until when.
Failure scenario: Consent not ticked — nothing is shared.
Acceptance criteria:
  AC-016 Given a summary, When the Owner shares it, Then a ConsentRecord stores partner, summary, granted time, expiry and consent text version.
  AC-017 Given a share link whose consent has expired, When it is opened, Then the summary is not shown and the access attempt is logged.
Dependencies: FR-008, FR-012, DE-010
```

```text
Requirement ID: FR-010
Requirement name: Financing referral request
Priority: MUST
Actor: Owner
Trigger: Owner taps "Request a referral"
Preconditions: Summary exists; partner active
Expected behaviour: Owner chooses partner and summary, optionally states purpose and an approximate amount range, and gives consent (as FR-009). A ReferralRequest is created and delivered to the partner's referral channel (MVP: email containing the share link — OQ-05). Screen states clearly: "ShelfCredit does not lend money. [Partner] makes all lending decisions."
Business rules: BR-003, BR-004, BR-012
Validation: Consent required; only one open referral per partner per shop at a time.
Success scenario: Status "Delivered"; Owner receives confirmation.
Failure scenario: Delivery fails — status "Delivery failed, retrying"; retried up to 3 times; Owner informed and can withdraw.
Acceptance criteria:
  AC-018 Given an Owner with a summary, When they submit a referral with consent, Then a ReferralRequest linked to a ConsentRecord is created and a delivery is attempted to the partner channel.
  AC-019 Given the partner channel is unavailable, When delivery fails, Then the request is marked "Delivery failed", retried, and the Owner sees the status without data being sent elsewhere.
Dependencies: FR-009, partner agreement (EXTERNAL DEPENDENCY), legal advice (OQ-02)
```

```text
Requirement ID: FR-011
Requirement name: Revoke consent
Priority: MUST
Actor: Owner
Trigger: Owner taps "Stop sharing" on an active share or referral
Preconditions: Active ConsentRecord
Expected behaviour: Consent status becomes revoked; share link stops working immediately; partner is notified that access was withdrawn (where a channel exists).
Business rules: BR-004
Validation: Confirmation step required.
Success scenario: Share shown as "Revoked on [date]".
Failure scenario: Notification to partner fails — revocation still takes effect.
Acceptance criteria:
  AC-020 Given an active share link, When the Owner revokes consent, Then the next request to the link is denied and the revocation is audit-logged.
Dependencies: FR-009, FR-012
```

```text
Requirement ID: FR-012
Requirement name: Audit log
Priority: MUST
Actor: System; viewed by Owner (own shop) and Platform Admin (with support consent)
Trigger: Sensitive action
Preconditions: None
Expected behaviour: Record an AuditLogEntry for sign-in, adjustments, product price changes, summary generation, share, referral, consent revocation, share-link access, role changes and support access.
Business rules: BR-009, BR-011
Validation: Entries are append-only; no passwords, tokens or full summary contents stored in metadata.
Success scenario: Owner can view a simple activity list.
Failure scenario: Audit write fails — the sensitive action fails too (no unlogged sharing).
Acceptance criteria:
  AC-021 Given any action listed above, When it completes, Then exactly one audit entry exists with actor, action, entity and timestamp.
Dependencies: None
```

```text
Requirement ID: FR-013
Requirement name: Staff role and invitations
Priority: SHOULD
Actor: Owner; Staff
Trigger: Owner invites a staff member
Preconditions: Owner signed in
Expected behaviour: Owner invites by phone/email; staff accept and can record stock-in and sales and view catalogue (names, quantities, sale prices). Owner can disable staff.
Business rules: BR-007
Validation: Invitation expires after 7 days.
Success scenario: Staff record movements attributed to them.
Failure scenario: Disabled staff cannot sign in.
Acceptance criteria:
  AC-022 Given a Staff user, When they request cost prices, stock value, summaries, referrals or the audit log, Then the server refuses with a permission error.
Dependencies: FR-001, FR-012
```

```text
Requirement ID: FR-014
Requirement name: CSV product import
Priority: SHOULD
Actor: Owner
Trigger: Owner uploads a CSV file
Preconditions: Signed in as Owner
Expected behaviour: System validates columns (name, unit, cost price, sale price, reorder level, opening quantity), shows a preview with row errors, and imports only valid rows after confirmation.
Business rules: BR-008
Validation: Max 2,000 rows; duplicate names flagged.
Success scenario: "45 products imported, 3 rows skipped."
Failure scenario: Wrong format — clear message and downloadable example layout.
Acceptance criteria:
  AC-023 Given a CSV with 2 invalid rows, When imported, Then valid rows are created, invalid rows are listed with reasons, and nothing is imported before confirmation.
Dependencies: FR-002
```

```text
Requirement ID: FR-015
Requirement name: Barcode scanning
Priority: COULD
Actor: Owner or Staff
Trigger: User taps scan icon
Preconditions: Device camera permission granted; product has a barcode
Expected behaviour: Camera scan finds the product for a movement.
Business rules: BR-008
Validation: Barcode unique per shop.
Success scenario: Product opened in one step.
Failure scenario: Unknown barcode — offer to search or add.
Acceptance criteria:
  AC-024 Given a product with a barcode, When it is scanned, Then that product's movement screen opens.
Dependencies: FR-002; not in initial build scope
```

## 17. Business rules

| ID | Rule |
|---|---|
| BR-001 | Stock cannot go below zero. A sale greater than stock on hand is blocked; the user must record a stock-in or an adjustment with reason first. |
| BR-002 | Every adjustment requires a reason code: Count correction, Damaged, Expired, Theft or loss, Returned to supplier, Other (note required). |
| BR-003 | Only the Owner can generate, download or share summaries, create referral requests and manage consent. |
| BR-004 | Consent is specific to one partner + one summary + an expiry date; it is revocable at any time and revocation takes effect immediately. No data is shared without an active consent. |
| BR-005 | A summary is a snapshot. It shows generation date and time, date range and the notice "Self-reported data, not audited". It is never recalculated. |
| BR-006 | A low-stock alert triggers when quantity <= reorder level, at most once per product per shop-local day. |
| BR-007 | Staff cannot see cost prices, stock value, summaries, financing or audit log. |
| BR-008 | Product names are unique per shop (case-insensitive, trimmed); SKU and barcode, if given, are unique per shop. |
| BR-009 | Stock movements are never edited or deleted; corrections are new adjustments. |
| BR-010 | Summary date ranges use the shop's timezone, cannot end in the future and cannot exceed 12 months. |
| BR-011 | Platform Admin can view shop data only under an active, time-limited support consent granted by the Owner; every access is logged. |
| BR-012 | ShelfCredit makes no lending decision and must not state or imply loan approval, amounts or terms. |

## 18. Data entities and relationships

| ID | Entity | Key fields | Relationships |
|---|---|---|---|
| DE-001 | Shop | name, business type, currency, timezone | has many Users, Products, Summaries |
| DE-002 | User | name, login identifier, role (Owner/Staff), status | belongs to one Shop (Platform Admin users belong to none) |
| DE-003 | Product | name, unit, cost price, sale price, reorder level, current quantity, SKU, barcode, archived | belongs to Shop; has many StockMovements, Alerts |
| DE-004 | StockMovement | type (stock_in/sale/adjustment), signed quantity, reason code, note, unit cost/price at time, recorded by, occurred at, client reference | belongs to Product and User |
| DE-005 | Alert | product, quantity at trigger, reorder level, shop-local date, status | belongs to Product |
| DE-006 | Summary (Report) | date range, generated at, snapshot data, notice text, PDF reference | belongs to Shop; has many ConsentRecords, ReferralRequests |
| DE-007 | ReferralRequest | partner, summary, consent, purpose, amount range, status, timestamps | belongs to Shop, Summary, LendingPartner, ConsentRecord |
| DE-008 | ConsentRecord | purpose (share_summary/referral/support_access), partner, summary, granted, expires, revoked, consent text version, hashed token | belongs to Shop and Owner |
| DE-009 | AuditLogEntry | actor, role, action, entity type/id, timestamp, minimal metadata | references Shop (optional) and User |
| DE-010 | LendingPartner | name, referral contact, channel, active, consent wording version | configuration entity managed by Platform Admin; has many ReferralRequests |

**Note:** DE-010 was added during PRD writing to name partners consistently; it holds no shop data.

**Initial data setup (paper-to-app):** there is no existing system to migrate from. Owners create their catalogue manually (FR-002, with opening quantities recorded as "Opening stock" movements) or by CSV import (FR-014, SHOULD). During the pilot, the founder may help owners count stock and enter their first 20–40 items, as in the concierge pilot (EXP-01).

## 19. Roles and permissions

| Action | Owner | Staff | Lending Partner | Platform Admin |
|---|---|---|---|---|
| Manage shop profile | Yes | No | No | No |
| Add/edit/archive products | Yes | No | No | No |
| View catalogue (names, quantities, sale prices) | Yes | Yes | No | With support consent |
| View cost prices and stock value | Yes | No | No | With support consent |
| Record stock-in and sales | Yes | Yes | No | No |
| Record adjustments | Yes | No (default) | No | No |
| View alerts | Yes | Yes (low-stock list) | No | No |
| Generate/share summaries, referrals, consent | Yes | No | No | No |
| View shared summary | — | — | Only via active consent link | No |
| Invite/disable staff | Yes | No | No | No |
| View audit log | Own shop | No | No | With support consent |
| Manage lending partner list | No | No | No | Yes |

## 20. Integrations and external dependencies

| Integration | Purpose | Status |
|---|---|---|
| Lending partner | Receive referral and share link | EXTERNAL DEPENDENCY — MVP uses email to the partner's referral contact; no partner API (application programming interface — a way for two systems to talk) in MVP. Build behind a replaceable "referral delivery" interface with a mock for testing. |
| Email/SMS provider | Verification codes, alerts, referral delivery | OPEN DECISION (OQ-04) |
| PDF generation | Summary PDF | RECOMMENDATION: generate on the server with a standard library |
| Payments | — | Not applicable — no billing in the MVP |
| Accounting / POS | — | Not applicable — LATER |

**External dependencies:**

- Signed agreement with at least one licensed lending partner — EXTERNAL DEPENDENCY.
- Legal advice on the referral model — EXTERNAL DEPENDENCY.
- Email/SMS provider account — OPEN DECISION.
- Hosting and domain — OPEN DECISION.

## 21. Notifications and communications

| Event | Recipient | Channel | Priority |
|---|---|---|---|
| Low-stock alert | Owner | In-app (MUST); email/SMS daily digest (OPEN DECISION) | MUST |
| Verification code | User | Email or SMS | MUST |
| Referral delivered / failed | Owner | In-app + email | MUST |
| Referral received | Partner | Email with share link | MUST |
| Consent revoked | Partner | Email | MUST |
| Share expiring in 2 days | Owner | In-app | SHOULD |
| Staff invitation | Staff | Email or SMS | SHOULD |

## 22. UX and interface requirements

- Mobile-first; usable one-handed on a 360 px wide screen.
- Recording a sale or stock-in for a found product: no more than 3 taps plus quantity entry.
- Large touch targets; numeric keypad for quantities.
- Plain language; no finance jargon. Summary and referral screens repeat: "ShelfCredit does not lend money."
- Consent screen shows: what is shared, with whom, until when, how to stop sharing.
- Clear empty states and progress (e.g., "12 of 20 starter products added").
- Every error explains what to do next.

## 23. Non-functional requirements

| ID | Requirement | Status |
|---|---|---|
| NFR-001 | Key screens usable within 3 seconds on a slow mobile connection | HYPOTHESIS target, measure in pilot |
| NFR-002 | Median time to record one movement <= 30 seconds | HYPOTHESIS target (H-01) |
| NFR-003 | Works on current mainstream mobile browsers on low-end Android phones; exact baseline devices | OPEN DECISION |
| NFR-004 | No duplicate or lost movements on poor connections (client reference / idempotency key — a unique ID so a retried request is only saved once) | MUST |
| NFR-005 | Offline recording with later sync | OPEN DECISION (OQ-01) |
| NFR-006 | Accessibility to recognised guidelines such as WCAG 2.1 AA | RECOMMENDATION |
| NFR-007 | Daily backups with a tested restore | RECOMMENDATION |
| NFR-008 | Pilot capacity: 50 shops, 2,000 products per shop | HYPOTHESIS sizing |
| NFR-009 | Availability target | OPEN DECISION (suggest monitoring and alerting from Phase 4) |
| NFR-010 | Currency and date formats per shop; languages | OPEN DECISION (OQ-08) |

## 24. Security and privacy

- **Data minimisation:** no customer personal data; summaries contain aggregates only.
- **Tenant isolation:** every query scoped to the user's shop; enforced on the server.
- **Role checks on the server**, not only hidden in the interface (AC-013, AC-022).
- **Encryption in transit (HTTPS) and at rest** — RECOMMENDATION.
- **Share links:** long random tokens, stored hashed, expiring, revocable, rate-limited.
- **Secrets** (API keys, passwords) kept in environment configuration, never in code.
- **Consent records** kept with consent text version.
- **Audit log** append-only (FR-012).
- **Support access** only with Owner consent (BR-011).
- **Data export/deletion requests and retention periods** — OPEN DECISION (OQ-06), to confirm with counsel.

## 25. Regulatory and compliance considerations

No specific laws or regulations are stated in this PRD. The following must be reviewed by **qualified legal counsel** in the target market before the referral feature goes live — all OPEN DECISION / EXTERNAL DEPENDENCY:

1. Whether introducing shops to lenders requires a licence, registration or authorisation (OQ-02).
2. Whether referral fees may be received and how they must be disclosed (OQ-03).
3. Data protection and privacy obligations for business and personal data, including consent wording and hosting location.
4. Rules on promoting or describing financial products (wording on screens and emails).
5. Validity of electronic consent and record-keeping requirements.

Until advice is received, the referral feature is built but **disabled by configuration** in production.

## 26. Analytics and success metrics

| Event | Measures |
|---|---|
| shop_created, product_added | G-2 |
| stock_movement_recorded (type, duration) | G-1, NFR-002 |
| low_stock_alert_created, alert_viewed | G-3 |
| summary_generated, summary_downloaded | G-4 |
| summary_shared, referral_submitted, referral_delivered | G-5 |
| consent_revoked, share_link_accessed | G-6 |

Analytics must not capture product names, prices or summary contents. Tool choice: OPEN DECISION.

## 27. Edge cases and failure scenarios

| Case | Expected handling |
|---|---|
| Negative stock | Sale blocked (BR-001); adjustment with reason required |
| Duplicate products | Blocked by name rule (BR-008); CSV duplicates flagged |
| Offline entry conflicts | If OQ-01 approves offline: movements synced in occurred-at order; any sale that would go negative is held as "Needs review" for the Owner, never silently applied |
| Retry of same movement | Client reference prevents duplicates (NFR-004) |
| Revoked consent | Link denied immediately; partner notified; referral marked withdrawn |
| Consent expires during viewing | Next request denied |
| Partner unavailable or deactivated | Referral marked "Delivery failed"; retries; Owner informed; deactivated partners hidden from selection |
| Timezone / date range | All ranges and "one alert per day" use shop timezone; summary shows timezone |
| Product price changed | Past movements keep price at time; summary unaffected (snapshot) |
| Archived product with stock | Excluded from alerts; included in stock value until quantity is zero (OPEN DECISION — confirm) |
| Staff disabled mid-session | Next server request refused |

## 28. Acceptance criteria

| FR | Acceptance criteria |
|---|---|
| FR-001 | AC-001, AC-002 |
| FR-002 | AC-003, AC-004 |
| FR-003 | AC-005 |
| FR-004 | AC-006, AC-007 |
| FR-005 | AC-008, AC-009 |
| FR-006 | AC-010, AC-011 |
| FR-007 | AC-012, AC-013 |
| FR-008 | AC-014, AC-015 |
| FR-009 | AC-016, AC-017 |
| FR-010 | AC-018, AC-019 |
| FR-011 | AC-020 |
| FR-012 | AC-021 |
| FR-013 | AC-022 |
| FR-014 | AC-023 |
| FR-015 | AC-024 (not in initial build) |

## 29. Risks and mitigations

| ID | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R-01 | Owners stop recording, data becomes unreliable | Medium | High | Fast recording, weekly nudges, concierge onboarding |
| R-02 | No lending partner agrees | Medium | High | Product still useful for inventory; continue EXP-03 |
| R-03 | Referral model needs a licence or disclosures not yet known | Unknown | High | Legal advice before go-live; feature flag off |
| R-04 | Sensitive data exposed | Low | High | Consent, tokens, server-side checks, audit log |
| R-05 | Self-reported figures inflated or misrepresented | Medium | Medium | Not-audited notice; adjustment history; partner makes own checks |
| R-06 | Poor connectivity makes app unusable | Medium | Medium | Lightweight PWA, retries; OQ-01 |
| R-07 | Owners expect ShelfCredit to lend | Medium | Medium | Clear wording on every financing screen |
| R-08 | Build quality issues with an AI coding agent | Medium | Medium | Phased build, tests per AC, review after each phase |

## 30. Assumptions and open questions

**Key assumptions:** owners have a smartphone with a mainstream browser (FOUNDER ASSUMPTION); one shop per account (FOUNDER ASSUMPTION); pilot is free (RECOMMENDATION).

| ID | Open question | Owner | Needed by |
|---|---|---|---|
| OQ-01 | Is offline recording required for the MVP? | Amara | Before Phase 1 |
| OQ-02 | Does referring shops to lenders require a licence/registration/disclosure? | Legal counsel | Before Phase 3 go-live |
| OQ-03 | May ShelfCredit receive referral fees; how disclosed? | Legal counsel + Amara | Before partner agreement |
| OQ-04 | Sign-in method and email vs SMS provider | Amara | Phase 0 |
| OQ-05 | Partner delivery channel: email link, portal or API? | Partner + Amara | Phase 3 |
| OQ-06 | Retention periods for movements, consent and audit records | Legal counsel | Phase 4 |
| OQ-07 | Pricing after pilot | Amara | After pilot |
| OQ-08 | Languages and currencies at launch | Amara | Phase 0 |
| OQ-09 | Default share link expiry (proposed 14 days) | Amara + partner | Phase 3 |
| OQ-10 | Should the summary show sales value or quantities only? | Amara + partner | Phase 3 |

## 31. Implementation handoff

- **Build scope:** FR-001–FR-012 (MUST); FR-013 and FR-014 (SHOULD) in Phase 4 if approved; FR-015 not in scope.
- **Confirmed decisions:** PWA; ShelfCredit does not lend; consent-based sharing; roles as in section 19; entities DE-001–DE-010.
- **Technology stack:** OPEN DECISION — the coding agent proposes options for approval.
- **Partner integration:** mocked behind an interface; referral feature behind a configuration flag.
- **Testing:** every AC has at least one automated test.
- The full coding-agent brief is the [Sample AI Build Handoff](Sample-AI-Build-Handoff.md). See also [Working with AI Coding Agents](../guides/Working-with-AI-Coding-Agents.md).

## 32. Suggested development phases

| Phase | Scope | Exit criteria |
|---|---|---|
| Phase 0 — Setup | Repo, stack decision, environments, CI (automatic test runs), auth skeleton, data model, audit log foundation | Plan approved; empty app deploys; tests run |
| Phase 1 — Catalogue & stock | FR-001–FR-005, FR-012 | AC-001–AC-009, AC-021 pass |
| Phase 2 — Alerts & dashboard | FR-006, FR-007 | AC-010–AC-013 pass |
| Phase 3 — Summary & referral | FR-008–FR-011 (referral flag off in production) | AC-014–AC-020 pass |
| Phase 4 — Hardening & pilot | FR-013, FR-014 (if approved), NFRs, security review, backups, pilot onboarding | AC-022–AC-023 pass; pilot readiness checklist done |

## Appendix A — Glossary

| Term | Meaning |
|---|---|
| PWA | Progressive web app — website installable on a phone |
| Reorder level | Quantity at which an item should be restocked |
| Stock & Sales Summary | Owner-generated snapshot of self-reported stock and sales data |
| Referral | Passing an owner's consented request to a licensed lending partner |
| Consent | Owner's explicit, specific, expiring, revocable permission to share |

## Appendix B — Change log

| Version | Change |
|---|---|
| v0.9 sample | Illustrative sample created from discovery decisions; section structure aligned with the 32-section PRD Template |

---

*Product Architect v1.0.0 — part of the AI Founder Toolkit.*
