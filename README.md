# Product Architect

**Turn your startup idea into a build-ready product blueprint.**

*The free AI product strategist for founders who want to turn ideas into build-ready products.*

Part of the **AI Founder Toolkit** · Version 1.0.0

---

## Introduction

Most product ideas do not fail because the founder could not write code. They fail because the product was built for an unclear user, to solve an unproven problem, with a scope that kept growing and requirements nobody could test.

**Product Architect** is a free, ready-to-use kit that pairs a portable AI skill with practical templates, guides and worked examples. Load the skill into the AI assistant you already use — Claude, ChatGPT, Codex, GitHub Copilot, Cursor or another capable assistant — and it becomes a structured product partner that helps you:

> **Turn your startup idea into a clear product blueprint that you or an AI coding agent can build from.**

You do not need a background in software engineering, product management or technical architecture. Product Architect explains its questions, labels what is known versus assumed, and builds your documents step by step.

## Who it is for

- **Non-technical founders** who have an idea but are not sure how to specify it for developers or AI coding agents.
- **First-time entrepreneurs** who want a structured path from idea to a buildable plan.
- **Solo founders** who need a thinking partner for product strategy, scope and requirements.
- **Early-stage startup teams** who want a shared, consistent way to write and review product specifications.

## What it helps you do

| From | To |
|---|---|
| A rough, unstructured idea | A clear problem statement, target user and value proposition |
| Guesses about customers | A discovery plan, interview questions, a hypothesis register and an evidence log |
| "We have no competitors" | An honest map of competitors, substitutes and positioning options |
| A long wish-list of features | A disciplined MVP with MUST / SHOULD / COULD / LATER priorities |
| Vague feature descriptions | User journeys, requirements with IDs, business rules and testable acceptance criteria |
| A document only you understand | A professional Product Requirements Document (PRD) |
| "Can AI build this for me?" | A phased, reviewable implementation brief for AI coding agents |

Throughout, Product Architect separates **CONFIRMED FACT**, **FOUNDER ASSUMPTION**, **RESEARCH FINDING**, **HYPOTHESIS**, **RECOMMENDATION**, **OPEN DECISION** and **EXTERNAL DEPENDENCY** — so you always know what you actually know.

## The six operating modes

| Mode | Name | What it does |
|---|---|---|
| **A** | Idea Clarifier | Turns a rough idea into a structured concept: problem, target user, solution, value proposition, alternatives, differentiation, business model, assumptions and risks. |
| **B** | Product Discovery Strategist | Plans how to learn from real users: segments, personas, jobs-to-be-done, pain points, interview questions, willingness-to-pay hypotheses and validation experiments. |
| **C** | Market and Competitor Analyst | Maps direct and indirect competitors, substitutes and gaps, and proposes positioning — with citations when web research is available, and clearly labelled hypotheses when it is not. |
| **D** | PRD Architect | Writes a professional Product Requirements Document with requirement IDs, priorities, business rules, data, roles, edge cases and Given/When/Then acceptance criteria. |
| **E** | AI Build Handoff | Converts an approved PRD into a phased implementation brief for AI coding agents, separating confirmed technical decisions from recommendations. |
| **F** | PRD Reviewer | Reviews an existing spec for clarity, completeness, consistency, MVP discipline, testability, security and implementation readiness, with prioritised fixes. |

You can use any mode on its own or follow them in sequence. Switch at any time by saying, for example, *"Switch to Mode C."*

## Package contents

```text
product-architect/
├── README.md                     This overview
├── SKILL.md                      The AI skill — load this into your assistant
├── CHANGELOG.md                  Version history
├── LICENSE                       MIT License
├── guides/
│   ├── Quick-Start-Guide.md              Setup, the six modes and example prompts
│   ├── Product-Discovery-Guide.md        Interviews, evidence and demand testing
│   ├── PRD-Review-Guide.md               What good PRDs look like and how to review them
│   └── Working-with-AI-Coding-Agents.md  Building from your PRD with coding agents
├── templates/
│   ├── Idea-Intake-Brief.md              Capture and structure your idea
│   ├── Product-Discovery-Workbook.md     Plan and record customer discovery
│   ├── PRD-Template.md                   Full 32-section PRD template
│   ├── Competitor-Research-Log.md        Record competitors with sources and dates
│   ├── Product-Validation-Checklist.md   Decide: Proceed, Iterate, Validate Further or Stop
│   ├── User-Journey-Template.md          Map steps, decisions and error states
│   └── Feature-Prioritization-Matrix.md  Score features and decide the MVP
├── examples/
│   ├── Sample-Idea-Intake.md             Rough idea to structured brief
│   ├── Sample-Product-Discovery.md       Personas, hypotheses and illustrative findings
│   ├── Sample-PRD.md                     A complete sample PRD
│   └── Sample-AI-Build-Handoff.md        The sample PRD turned into a coding-agent brief
└── tests/
    ├── Quality-Test-Cases.md             Scenarios to check the skill behaves correctly
    └── PRD-Quality-Checklist.md          Checklist for reviewing any PRD
```

Quick links:

- Skill: [SKILL.md](SKILL.md)
- Guides: [Quick Start](guides/Quick-Start-Guide.md) · [Product Discovery](guides/Product-Discovery-Guide.md) · [PRD Review](guides/PRD-Review-Guide.md) · [Working with AI Coding Agents](guides/Working-with-AI-Coding-Agents.md)
- Templates: [Idea Intake Brief](templates/Idea-Intake-Brief.md) · [Product Discovery Workbook](templates/Product-Discovery-Workbook.md) · [PRD Template](templates/PRD-Template.md) · [Competitor Research Log](templates/Competitor-Research-Log.md) · [Product Validation Checklist](templates/Product-Validation-Checklist.md) · [User Journey Template](templates/User-Journey-Template.md) · [Feature Prioritization Matrix](templates/Feature-Prioritization-Matrix.md)
- Examples: [Sample Idea Intake](examples/Sample-Idea-Intake.md) · [Sample Product Discovery](examples/Sample-Product-Discovery.md) · [Sample PRD](examples/Sample-PRD.md) · [Sample AI Build Handoff](examples/Sample-AI-Build-Handoff.md)
- Tests: [Quality Test Cases](tests/Quality-Test-Cases.md) · [PRD Quality Checklist](tests/PRD-Quality-Checklist.md)

The examples follow one fictional product, **ShelfCredit** — a platform that helps small shops manage inventory and prepare to access working capital. All research and interview results in the examples are **illustrative and fictional**.

## Setup and usage

### 1. Get the files

Download the ZIP and extract it, or clone/download this repository. Keep the folder structure intact so the links between files work.

### 2. Load the skill into your AI assistant

| Assistant type | How to load Product Architect |
|---|---|
| Chat assistants (for example Claude or ChatGPT) | Open a new conversation and paste the full contents of `SKILL.md`, or add it to a project's instructions or knowledge so it applies to every chat in that project. |
| Coding agents and AI editors (for example Claude Code, Codex, GitHub Copilot or Cursor) | Put the `product-architect` folder in your workspace and ask the agent: *"Read product-architect/SKILL.md and act as Product Architect."* |
| Other capable assistants | Paste `SKILL.md` as the first message or as custom instructions. |

Menu names change between versions of each tool; look for options such as *instructions*, *project knowledge* or *custom instructions*. The [Quick Start Guide](guides/Quick-Start-Guide.md) has more detail.

### 3. Start a session

Say *"Let's start"* and share your idea, an existing document or your goal. Product Architect will suggest the right mode.

### 4. Save your outputs

Create a folder for your product and save each output as a dated Markdown file, for example `2026-01-15-Idea-Intake.md` or `PRD-v0.3.md`. Fill in the matching template as you go.

### 5. Recommended path

1. **Mode A** → [Idea Intake Brief](templates/Idea-Intake-Brief.md)
2. **Mode B** → [Product Discovery Workbook](templates/Product-Discovery-Workbook.md) (and real customer conversations)
3. **Mode C** → [Competitor Research Log](templates/Competitor-Research-Log.md)
4. Decide with the [Product Validation Checklist](templates/Product-Validation-Checklist.md)
5. Scope the MVP with the [Feature Prioritization Matrix](templates/Feature-Prioritization-Matrix.md) and [User Journey Template](templates/User-Journey-Template.md)
6. **Mode D** → [PRD Template](templates/PRD-Template.md)
7. **Mode F** → review against the [PRD Quality Checklist](tests/PRD-Quality-Checklist.md)
8. **Mode E** → implementation brief for your coding agent; see [Working with AI Coding Agents](guides/Working-with-AI-Coding-Agents.md)

## Copy-and-use prompts

Load `SKILL.md` first, then try these.

**1. Clarify a rough idea (Mode A)**

```text
Mode A. Here is my rough idea: [describe your idea in a few sentences].
Help me turn it into a clear Idea Intake Brief. Ask me one question at a time
and label anything I haven't confirmed as an assumption.
```

**2. Plan customer discovery (Mode B)**

```text
Mode B. My target users are [who]. The problem I believe they have is [problem].
Create a discovery plan: personas marked as hypotheses, jobs-to-be-done, 10 non-leading
interview questions about past behaviour, and 3 cheap validation experiments with
success criteria I should set before running them.
```

**3. Analyse my research notes (Mode B)**

```text
Mode B. Below are my notes from [number] customer interviews. Separate direct quotes
from interpretation, identify recurring pain points with evidence and confidence levels,
note any bias or gaps, and recommend Proceed, Iterate, Validate Further or Stop/Reconsider.

[paste notes]
```

**4. Map competitors without inventing anything (Mode C)**

```text
Mode C. Map the alternatives for [product] for [target user]. If you cannot browse the
web, tell me, list categories of alternatives as hypotheses, and give me a research
checklist and search queries. Use the Competitor Research Log format.
```

**5. Prioritise my feature list (Mode D)**

```text
Here is my feature list: [list]. Using the Feature Prioritization Matrix, score each
feature, assign MUST / SHOULD / COULD / LATER, and challenge any MUST that is not needed
to test my core hypothesis: [hypothesis].
```

**6. Write the PRD (Mode D)**

```text
Mode D. Using everything we've agreed so far, draft the PRD. Confirm the outline first,
then write it section by section. Use requirement IDs, the full requirement structure for
MUST items, Given/When/Then acceptance criteria, and mark irrelevant sections as not applicable.
```

**7. Review an existing spec (Mode F)**

```text
Mode F. Review the PRD below. Give an overall readiness level, strengths, gaps, ambiguities
(quoted, with suggested rewrites), contradictions, risks and prioritised improvements
tagged Critical, Major or Minor.

[paste PRD]
```

**8. Create a coding-agent handoff (Mode E)**

```text
Mode E. The PRD v1.0 below is approved. Create an implementation brief for an AI coding
agent. Separate confirmed technical decisions from recommendations, require the agent to
inspect the codebase and propose a plan before coding, and split the work into reviewable
phases with tests mapped to acceptance criteria.

[paste PRD]
```

## The AI Founder Toolkit

Product Architect is the first stage of the **AI Founder Toolkit**, which follows the founder journey:

### DESIGN → FUND → BUILD

| Stage | Product | Availability | What it helps with |
|---|---|---|---|
| **DESIGN** | **Product Architect** | **Free** | Turning ideas into validated concepts, MVP specifications, PRDs and AI build handoffs. |
| **FUND** | **Fundraising Copilot** | Premium | Preparing grant, accelerator, incubator and investor applications, reusable company profiles and founder bios. |
| **BUILD** | **AI Builder Copilot** | Premium (in development) | Turning product specifications into working software using AI coding agents. |

The premium kits are distributed as downloadable ZIP packages through the Nestuge storefront. Purchase links will be published by the maintainer; none are included here yet.

## Contributing and feedback

Product Architect improves through real founder use. Helpful contributions include:

- **Issues** — report unclear instructions, broken links, typos, or cases where the skill behaved poorly. Include the mode, the assistant you used, your prompt and what you expected.
- **Test results** — run scenarios from [Quality Test Cases](tests/Quality-Test-Cases.md) and share Pass / Partial / Fail results with the assistant name and date.
- **Suggestions** — propose improvements to templates, guides or examples, explaining the founder problem the change solves.
- **Pull requests** — keep changes focused, preserve the folder structure, check internal links, and never include real customer data, secrets or confidential information.

Unless you state otherwise, contributions you submit are accepted under the same MIT License as the rest of Product Architect (see [LICENSE](LICENSE)).

## Disclaimers

- **Not professional advice.** Product Architect is an organisational and thinking aid. It does not provide legal, financial, regulatory, security, medical or investment advice. Consult qualified professionals where relevant.
- **AI output must be reviewed.** AI assistants can make mistakes or state things confidently that are wrong. Review all outputs before relying on them or sharing them.
- **No guarantee of outcomes.** Using this kit does not guarantee product–market fit, funding, revenue or successful delivery.
- **Evidence is your responsibility.** The skill is designed not to invent evidence, but you remain responsible for verifying facts, research and claims.
- **Protect sensitive information.** Do not paste passwords, API keys, private keys, bank details or unnecessary personal data into AI tools.
- **Illustrative examples.** The ShelfCredit examples are fictional. Any resemblance to real businesses or people is unintended.
- **Licence scope.** The MIT License covers the Product Architect materials only. See the Licence section below.

## Licence

Product Architect is released under the **MIT License**. Copyright (c) 2026 Silas Okwoche, creator of the AI Founder Toolkit brand. See [LICENSE](LICENSE) for the full text.

You may use, copy, modify, merge, publish, distribute, sublicense and sell copies of Product Architect, provided the copyright notice and permission notice in `LICENSE` are included in all copies or substantial portions. This applies to the downloadable ZIP package too, which includes the `LICENSE` file.

**What the MIT License does not cover:**

- the **AI Founder Toolkit** name and brand, or any trademarks or logos associated with it;
- the separately distributed paid products, **Fundraising Copilot** and **AI Builder Copilot**, which are not part of this repository and are not licensed under MIT.

Your own outputs — the idea briefs, discovery notes, PRDs and handoffs you create with this kit — are yours.

---

*Product Architect v1.0.0 — part of the AI Founder Toolkit.*
