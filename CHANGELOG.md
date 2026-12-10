# Changelog

All notable changes to **Product Architect** (AI Founder Toolkit) are recorded in this file.

The format is based on the common "Keep a Changelog" convention, and the project uses semantic versioning (MAJOR.MINOR.PATCH): MAJOR for changes that alter how the skill or templates must be used, MINOR for new capabilities or files, PATCH for fixes and clarifications.

## How to use this file

- Maintainers: add a new entry at the top for every release, listing what was **Added**, **Changed**, **Fixed** or **Removed**.
- Users: check the version at the top of `SKILL.md` and compare it with the latest entry here to see whether you have the newest instructions.

---

## [1.0.0] — Initial public release candidate

**Status:** Initial public release candidate.

**Validation status:** This release has been reviewed internally for structure, completeness and internal link integrity. It has **not** yet been validated through external user testing or founder studies. No claims are made about outcomes for users. Feedback from real use is invited (see the README).

### Added — AI skill

- `SKILL.md` — a portable AI skill for Claude, Claude Code, ChatGPT, Codex, GitHub Copilot, Cursor and other capable assistants, defining Product Architect's role, principles, integrity rules and interaction protocol.
- Six operating modes:
  - **Mode A — Idea Clarifier**: structures a rough idea into concept, problem, target user, solution, value proposition, alternatives, differentiation, business model, assumptions, risks and next steps.
  - **Mode B — Product Discovery Strategist**: segments, personas, jobs-to-be-done, pain points, workflows, interview questions, willingness-to-pay hypotheses, validation experiments and evidence confidence.
  - **Mode C — Market and Competitor Analyst**: direct and indirect competitors, substitutes, gaps, verified pricing only and positioning, with explicit rules for research with and without web access.
  - **Mode D — PRD Architect**: 32-section PRD structure with requirement IDs, priorities and Given/When/Then acceptance criteria.
  - **Mode E — AI Build Handoff**: phased implementation briefs for AI coding agents, separating confirmed decisions from recommendations.
  - **Mode F — PRD Reviewer**: structured review with readiness levels and prioritised, severity-tagged improvements.
- Evidence labels: CONFIRMED FACT, FOUNDER ASSUMPTION, RESEARCH FINDING, HYPOTHESIS, RECOMMENDATION, OPEN DECISION, EXTERNAL DEPENDENCY.
- Priority levels: MUST, SHOULD, COULD, LATER.
- Standard requirement structure and ID conventions (FR, BR, NFR, US, AC, DE, J, H, EXP, R, OQ).

### Added — Guides

- Quick Start Guide, Product Discovery Guide, PRD Review Guide and Working with AI Coding Agents.

### Added — Templates

- Idea Intake Brief, Product Discovery Workbook, PRD Template, Competitor Research Log, Product Validation Checklist, User Journey Template and Feature Prioritization Matrix.

### Added — Examples

- A complete worked example for the fictional product **ShelfCredit**: Sample Idea Intake, Sample Product Discovery, Sample PRD and Sample AI Build Handoff. All research and interview results are labelled illustrative.

### Added — Tests

- Quality Test Cases covering at least twelve behavioural scenarios for the skill.
- PRD Quality Checklist for founders and for Mode F reviews.

### Added — Project files

- README with setup, usage, copy-and-use prompts, ecosystem overview, contribution guidance and disclaimers.
- `LICENSE` — MIT License, Copyright (c) 2026 Silas Okwoche.

### Changed — licensing decision

- Product Architect is released under the MIT License. The earlier `LICENSE.md` placeholder ("licence not yet selected") has been replaced by the `LICENSE` file. The README now has a Licence section explaining that the MIT License does not cover the AI Founder Toolkit brand, trademarks or logos, or the separately distributed paid products (Fundraising Copilot and AI Builder Copilot).

### Known limitations

- Behaviour varies between AI assistants and model versions; run the Quality Test Cases with your assistant.
- Competitor research quality depends on whether the assistant has web access.
- Guidance is general and not tailored to any specific jurisdiction's laws or regulations.

---

*Product Architect v1.0.0 — part of the AI Founder Toolkit.*
