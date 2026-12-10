# Sample Idea Intake — ShelfCredit

This is a worked example of **Mode A — Idea Clarifier** in action. It shows how a rough, one-paragraph startup idea becomes a structured Idea Intake Brief through a short series of clarifying questions. Use it to see what "good" looks like before you fill in your own [Idea Intake Brief](../templates/Idea-Intake-Brief.md), or to show a co-founder or adviser how the process works.

> **Everything in this example is fictional.** ShelfCredit, Amara, the shops and every detail below are invented for demonstration. Nothing here is real research, real market data or legal advice.

## How to use this file

1. Read Amara's original idea first and notice what is missing or vague.
2. Read the transcript to see how the AI asks **one question at a time** and pushes gently from features back to the problem.
3. Compare the completed brief with the [Idea Intake Brief template](../templates/Idea-Intake-Brief.md). Every claim carries an evidence label (CONFIRMED FACT, FOUNDER ASSUMPTION, HYPOTHESIS and so on).
4. Follow the same example through the [Sample Product Discovery](Sample-Product-Discovery.md), the [Sample PRD](Sample-PRD.md) and the [Sample AI Build Handoff](Sample-AI-Build-Handoff.md).

---

## 1. The founder's original idea (verbatim)

Amara is a solo, non-technical founder. She spent several years as a retail operations manager before deciding to build something of her own. This is exactly what she typed into the AI:

> "I want an app that helps small shops with stock and loans. Basically shops near me are always running out of the stuff people actually buy, like bread and phone credit and cement, and then they have loads of things nobody wants sitting on the shelf. And when they want to borrow money to restock the bank says no because they have no records, it's all in a notebook or in the owner's head. So the app would track their stock and then give them loans based on the data. Maybe also connect to suppliers and do the till. I used to manage stock for a chain so I know this stuff. Not sure where to start, I'm not technical."

**What the AI noticed (not shown to Amara as criticism):** there are at least four products in this paragraph — inventory tracking, lending, supplier ordering and a till (point of sale). The problem is real-sounding but the users, the first use case and the business model are unclear. "Give them loans" is a very large decision with legal, financial and trust implications.

---

## 2. Clarifying conversation (illustrative transcript)

The AI was asked: *"Use Mode A — Idea Clarifier on my idea."* It asked one question at a time. The transcript below is shortened.

**AI:** Thanks, Amara — there's a clear problem in here. Let's start with people rather than features. Who is the *one* type of shop you picture first when you imagine someone using this?

**Amara:** Small independent shops. A neighbourhood grocery, the general store next to the pharmacy, the hardware and building supplies place. One owner, maybe one to ten staff.

**AI:** Helpful. How do those owners track stock today?

**Amara:** Paper notebooks, some use a spreadsheet on their phone, a lot just remember. The owner walks the shelves in the morning.

**AI:** When that goes wrong, what actually happens? Can you describe a recent, specific example rather than a general one?

**Amara:** A grocery owner I know ran out of cooking oil on a Saturday and lost customers to the shop across the road. Same month she'd bought too many tins of something that didn't sell, so her cash was stuck on the shelf. That's what I mean.

**AI:** So two linked problems: running out of fast-moving stock, and cash tied up in slow stock. Where does borrowing come in?

**Amara:** When they want to restock big, they need cash. Lenders ask for records. They don't have any they can show.

**AI:** You mentioned the app would "give them loans". Do you mean ShelfCredit would lend its own money, or help the shop get a loan from someone else?

**Amara:** I hadn't thought about it. I suppose us lending?

**AI:** That's an important fork. Lending your own money usually means holding capital, managing repayment risk and — in most places — meeting licensing or regulatory requirements. I can't tell you what those are for your market; that needs a qualified lawyer. An alternative is to help the owner become *ready* for finance — clean records and a clear summary — and pass them to a licensed lending partner who makes all lending decisions. Which feels closer to what you can test first?

**Amara:** The second one. I can't lend money. But I want the shop owner to get the money.

**AI:** That works. One more: is there anything in your message — suppliers, the till — that you'd be happy to leave out of the first version?

**Amara:** Suppliers and the till can wait. Stock is the starting point.

**AI:** Last one for now: what would convince *you*, in two months, that this is worth building further?

**Amara:** If shops actually use it every week, and if at least one lender says the summary helps.

---

## 3. How "give loans" became "financing readiness + referral"

| Original idea | Refined MVP direction | Why |
|---|---|---|
| ShelfCredit lends money based on stock data | ShelfCredit produces a **Stock & Sales Summary** and lets the owner **request a referral** to a licensed lending partner | Lending requires capital, credit-risk expertise and likely licensing (OPEN DECISION — needs legal advice). A solo non-technical founder cannot test that cheaply. The referral model tests the same core belief — that better records unlock finance — with far less risk. |
| Lending decision made by ShelfCredit | All lending decisions belong to the partner | Keeps ShelfCredit out of credit decisions in the MVP and makes responsibilities clear to owners. |
| Data automatically used for credit | Owner chooses what to share, with whom, for how long | Trust and privacy: financial records are sensitive. Explicit, revocable consent is a RECOMMENDATION from day one. |
| Suppliers, till, loans all in v1 | Inventory + summary + referral only | MVP focus: the smallest coherent product that tests the core hypothesis and still helps owners on its own. |

Direct lending is recorded as **LATER**, not rejected. It can be revisited once there is real usage data, partner feedback and legal advice.

---

## 4. Completed Idea Intake Brief

> Uses the same section names and order as the [Idea Intake Brief template](../templates/Idea-Intake-Brief.md).

### Document control

| Field | Value |
|---|---|
| Product name | ShelfCredit (fictional) |
| Version | 0.2 (after the Mode A session) |
| Date | Illustrative example — undated |
| Owner | Amara, founder |
| Status | In review |
| Contributors | None (drafted with Mode A — Idea Clarifier) |

### 1. Product name (working)

**Working name:** ShelfCredit. Descriptive enough for now; no time spent on branding or domains.

### 2. One-line description

**My one-liner:** For owners of small independent shops who run out of fast-moving stock and cannot show lenders reliable records, ShelfCredit is a mobile-friendly stock app that gives low-stock alerts and an owner-controlled Stock & Sales Summary they can use to start a financing conversation with a licensed lending partner.

### 3. Problem

**The problem in plain words:** Small shop owners run out of the items customers buy most and over-buy items that sit on the shelf, which ties up cash. Because their records live on paper, in spreadsheets or in their heads, they struggle to show lenders reliable figures when they need money to restock.

**Who experiences it, and when:** Owners of neighbourhood groceries, general stores and hardware/building supplies shops — typically when restocking, at weekends and before busy seasons.

**What it costs them today:** lost sales to nearby shops, cash stuck in slow stock, and loan requests that stall for lack of records.

**How you know this problem exists:** one second-hand example from the founder (a grocery owner's cooking-oil stock-out and slow tinned goods) plus her experience in chain retail.

| Evidence label | Confidence |
|---|---|
| FOUNDER ASSUMPTION (single anecdote, second-hand) | Low |

### 4. Target users

| User type | Description | Primary or secondary? | Evidence label | Confidence |
|---|---|---|---|---|
| Shop owner | Owns a neighbourhood grocery, general store or hardware/building supplies shop; 1–10 staff; tracks stock on paper, spreadsheet or memory | Primary | FOUNDER ASSUMPTION | Low |
| Shop staff | Stock clerk or cashier who records deliveries and sales | Secondary | FOUNDER ASSUMPTION | Low |
| Lending partner | A licensed lender that receives referrals and makes its own lending decisions | External (not a user of the main app) | EXTERNAL DEPENDENCY | Low |

**Who is the person who pays?** The shop owner, if anyone (HYPOTHESIS). Partner referral fees are an OPEN DECISION.

**Who is explicitly NOT a target user (for now)?** Multi-branch retailers, supermarkets, online-only sellers, and shops that already run a full point-of-sale system.

### 5. Proposed solution

**What the product does:** ShelfCredit lets owners and staff record deliveries, sales and stock adjustments on a phone in a few taps. It warns the owner when an item reaches a reorder level they set and shows a simple dashboard of stock value and fast and slow movers. For any date range, the owner can generate a Stock & Sales Summary marked "self-reported data, not audited". If they choose, they can request a referral to a named, licensed lending partner and share that summary with explicit, revocable consent. ShelfCredit does not lend money.

**The core action a user takes:** record a stock movement (stock-in or sale) quickly.

**What the user gets as a result:** fewer stock-outs, less cash tied up in slow stock, and organised records to show a lender.

**Initial MVP shape:** progressive web app (a website that behaves like an app and can be added to a phone's home screen) for low-end smartphones — RECOMMENDATION. Whether it must work offline is an OPEN DECISION.

**Deliberately out of the MVP (LATER):** ShelfCredit lending its own money, supplier ordering, till/point-of-sale integration, multiple branches, accounting integrations.

### 6. Why now

**What has changed that makes this possible or necessary now?**

| Reason | Evidence label | Confidence |
|---|---|---|
| Most target owners already carry a smartphone, so no new hardware is needed | FOUNDER ASSUMPTION | Medium |
| Lenders the founder knows of ask small shops for records they cannot produce | FOUNDER ASSUMPTION | Low |
| Web apps can now be installed on a phone without an app store, lowering the barrier for low-end devices | HYPOTHESIS (to confirm during build planning) | Medium |

No market statistics are claimed; these are beliefs to test.

### 7. Existing alternatives

| Alternative | Type | What users like about it | What frustrates them | Evidence label |
|---|---|---|---|---|
| Paper notebook and memory | Status quo | Free, familiar | No warnings; hard to total; not credible to lenders | FOUNDER ASSUMPTION |
| Spreadsheet on a phone | Substitute | Flexible, free | Slow to update; easy to abandon | FOUNDER ASSUMPTION |
| Existing inventory or point-of-sale apps | Direct / indirect competitors | Not yet researched | Not yet researched | OPEN DECISION — research in Mode C with the [Competitor Research Log](../templates/Competitor-Research-Log.md) |

No competitor claims are made here.

### 8. Differentiation

**Why would a user choose ShelfCredit over their current alternative?** It is as quick as a notebook but adds low-stock warnings and turns everyday records into a summary the owner controls — HYPOTHESIS.

**What would make switching worth the effort?** Recording must take seconds, and the owner must see a benefit (an avoided stock-out, a clearer buying decision) within the first weeks — HYPOTHESIS.

**For lending partners:** better-prepared applicants with organised, consented records — HYPOTHESIS, Confidence: Low (no partner has been spoken to yet).

### 9. Revenue model

**How will the product make money?** Subscription (owner), possibly with a referral fee from partners.

**Who pays, how much, and how often?** Owners, a small monthly fee after a free pilot — amount not yet set.

| Statement | Evidence label | Confidence |
|---|---|---|
| Owners will pay a small monthly fee for inventory features | HYPOTHESIS (becomes H-06) | Low |
| Partners may pay a referral fee | OPEN DECISION — legality and disclosure need qualified legal advice | Low |
| A free pilot period helps recruit early shops | RECOMMENDATION | Medium |

### 10. Geography

**Where will you launch first?** An illustrative mid-sized city (kept generic in this example).

**Languages and currencies needed at launch:** not yet decided — OPEN DECISION.

**Location-specific factors you are unsure about:** whether referring shops to lenders needs a licence, registration or disclosures, and what data protection rules apply — OPEN DECISION, to be checked with a qualified lawyer. No specific laws are assumed.

### 11. Stage

- [x] **Idea** — concept defined; no structured user conversations yet.
- [ ] Researching
- [ ] Prototype
- [ ] Pilot
- [ ] Live

**What evidence supports this stage?** Only the founder's own experience and one anecdote.

### 12. Constraints

| Constraint | Details | Evidence label | Confidence |
|---|---|---|---|
| Budget | Not yet stated | OPEN DECISION | — |
| Time | Not yet stated | OPEN DECISION | — |
| Skills | Solo, non-technical founder with retail operations experience; build will rely on an AI coding agent or a freelance developer | CONFIRMED FACT | High |
| Regulatory unknowns | Financial data and lender referrals — rules not yet checked | OPEN DECISION | Low |
| Other | Users have low-end smartphones and possibly unreliable connectivity | FOUNDER ASSUMPTION | Medium |

### 13. Assumptions

Riskiest first. The H-IDs carry into the hypotheses register in the [Sample Product Discovery](Sample-Product-Discovery.md).

| ID | Assumption | Label | Confidence | How to test |
|---|---|---|---|---|
| H-05 | At least one licensed lender will accept referrals with a summary | HYPOTHESIS / EXTERNAL DEPENDENCY | Low | Conversations with 3–5 lenders |
| H-01 | Owners will record stock on a phone at least weekly if it takes under 30 seconds | HYPOTHESIS | Low | Concierge pilot |
| H-04 | A Stock & Sales Summary helps start a financing conversation | HYPOTHESIS | Low | Mock-up test with owners and lenders |
| H-02 | Low-stock alerts help owners avoid stock-outs | HYPOTHESIS | Low | Concierge pilot |
| H-06 | Owners will pay a small monthly fee | HYPOTHESIS | Low | Pricing questions, waitlist |
| H-03 | Owners can set up their 20+ most important items within the first week, with light help | HYPOTHESIS | Medium | Concierge pilot |
| — | Small shop owners regularly run out of fast-moving items | FOUNDER ASSUMPTION | Low | Owner interviews |
| — | The founder's chain-store experience transfers to small shops | FOUNDER ASSUMPTION | Medium | Owner interviews |

### 14. Open questions

| ID | Question | Why it matters | Who can answer | Status |
|---|---|---|---|---|
| OQ-01 | Does the MVP need to work offline, or is "tolerates a weak connection" enough? | Changes build effort significantly | Founder, after interviews | Open — carried into the PRD as OQ-01 |
| OQ-02 | Does referring shops to lenders require a licence, registration or disclosure in the target market? | Could block the referral feature | Qualified lawyer | Open — carried into the PRD as OQ-02 |
| OQ-03 | May ShelfCredit receive referral fees, and how must they be disclosed? | Affects the revenue model | Qualified lawyer | Open — carried into the PRD as OQ-03 |
| — | Which lending partners could be approached first, and what would they need to see? | Referral needs a partner | Founder, lenders | Converted into experiment EXP-03 |
| — | Should staff have their own logins in the first version? | Affects roles and scope | Owners in interviews | Resolved in discovery as SHOULD |

### 15. Desired outcome from this session

- [x] A clear one-line description I can test with users
- [x] A ranked list of my riskiest assumptions
- [x] An interview plan for product discovery (next, in Mode B)
- [ ] A first view of competitors and alternatives
- [ ] A draft MVP scope
- [ ] A draft PRD

**Deadline or event driving this work:** none stated.

### Key risks (added by Mode A)

- Owners stop recording after the first week, so the data becomes unreliable.
- No lending partner agrees to receive referrals.
- Legal or licensing requirements for referrals are unknown — must not be guessed.
- Sensitive financial data could be shared without clear consent.
- Owners may expect ShelfCredit itself to provide loans and lose trust when it does not.

### Completion check

- [x] The problem is described without mentioning the solution.
- [x] The target user is specific enough to find 10 of them this month.
- [x] Every key statement has an evidence label and confidence level.
- [x] The top three riskiest assumptions are clear (H-05, H-01, H-04).
- [x] Unknown legal or regulatory points are marked OPEN DECISION, not guessed.

### Next steps

1. Switch to **Mode B — Product Discovery Strategist** and interview 6–10 shop owners using non-leading questions (see the [Product Discovery Guide](../guides/Product-Discovery-Guide.md)).
2. Run **Mode C — Market and Competitor Analyst** to log existing inventory tools in the [Competitor Research Log](../templates/Competitor-Research-Log.md).
3. Speak to 3–5 licensed lenders about whether a summary and referral would be useful.
4. Book an initial consultation with a qualified lawyer on the referral model before any partner agreement.
5. Only then move to **Mode D — PRD Architect**.

The continuation of this example is the [Sample Product Discovery](Sample-Product-Discovery.md).

---

*Product Architect v1.0.0 — part of the AI Founder Toolkit.*
