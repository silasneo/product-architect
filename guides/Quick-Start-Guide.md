# Quick-Start Guide

Product Architect helps you turn a startup idea into a clear product blueprint that you, a developer or an AI coding agent can build from. It works inside the AI assistant you already use: you load one instruction file ([SKILL.md](../SKILL.md)), and the assistant becomes a structured product partner that asks the right questions, separates facts from guesses, and produces practical documents such as a discovery summary, a PRD (Product Requirements Document — a written description of what the product must do and why) and a build handoff for AI coding tools. Use this guide on your first day with the toolkit, or whenever you want a reminder of the recommended path from idea to build-ready plan.

## How to use this file

- Read sections 1–4 once to get set up (about 15 minutes).
- Keep section 6, "The recommended path", open while you work — it tells you which mode and template to use at each step.
- Copy the example prompts in section 9 straight into your assistant and replace the bracketed parts.
- If something goes wrong, jump to section 10, "Troubleshooting and FAQ".

---

## 1. What Product Architect is (and is not)

Product Architect is a **thinking and documentation system**, not a piece of software you install. It contains:

| Part | What it is | Where it lives |
|---|---|---|
| Skill file | The instructions that turn your AI assistant into a product partner with six working modes | [SKILL.md](../SKILL.md) |
| Guides | How-to documents like this one | `guides/` |
| Templates | Fill-in documents for each stage of product design | `templates/` |
| Examples | A fully worked fictional product, from idea to build handoff | `examples/` |
| Tests | Checklists to check the quality of your outputs | `tests/` |

What it will do:

- Ask structured questions so you clarify your idea before spending money on building.
- Label every important statement with an evidence label, so you can see what is known and what is assumed.
- Keep your first version (your MVP — Minimum Viable Product, the smallest coherent product that tests your core business idea and delivers real value) small and focused.
- Produce documents detailed enough that a developer or AI coding agent does not have to guess.

What it will not do:

- Replace talking to real customers. The assistant cannot know what your customers think; only they can tell you.
- Invent market statistics, competitor details, legal requirements or validation results. If it does not know, it should say so and mark the point as something to check.
- Give legal, financial or regulatory advice. For those, speak to a qualified professional.

## 2. What you need

You need only two things:

1. **An AI assistant.** Any capable chat assistant or coding agent works — for example Claude, ChatGPT, Claude Code, Codex, GitHub Copilot or Cursor. A paid plan is not required to start, but assistants with larger "context windows" (the amount of text they can remember in one conversation) handle long PRDs more comfortably.
2. **A place to save files.** A folder on your computer, a cloud drive, or a note-taking tool that supports Markdown (a simple text format that uses symbols like `#` for headings and `-` for bullet points). All Product Architect files are Markdown, so they open in any text editor.

Helpful but optional: a spreadsheet for tracking interviews, and a calendar for booking customer conversations.

## 3. Setup: loading SKILL.md into your assistant

The core step is the same everywhere: **give the assistant the full contents of [SKILL.md](../SKILL.md) as instructions, then start working.** AI products change their menus often, so the steps below describe what to look for rather than exact button names.

### Claude (chat)

- **Quick option:** open a new chat, paste the whole of SKILL.md, then add: "Please follow these instructions for this conversation. Start in Mode A." 
- **Persistent option:** if your plan supports Projects, create a project for your product and look for an option to add project instructions or project knowledge. Paste SKILL.md into the instructions, or upload it as a knowledge file. Upload your completed templates there too, so every new chat in that project can see them.

### ChatGPT

- **Quick option:** paste SKILL.md into a new chat with the same opening line as above.
- **Persistent option:** look for an option to create a custom assistant (such as a Custom GPT) or a project with its own instructions. Paste SKILL.md into the instructions field, or upload it as a knowledge file, and add your templates as files.

### Coding agents: Claude Code, Codex, GitHub Copilot, Cursor

These tools work inside a folder or code repository (a project folder tracked by version control) on your computer or in the cloud.

1. Copy the whole `product-architect` folder into your project — for example into a `docs/` folder.
2. In the agent's chat, say: "Read `docs/product-architect/SKILL.md` and follow it as your instructions for this session. Start in Mode A."
3. If the tool supports a standing instructions file or project rules, you can reference SKILL.md there so you do not have to repeat the request. Look for an instructions, rules or custom-instructions option in your tool's settings or documentation.

### Check that it worked

Ask: "Which mode are you in, and what will you ask me first?" A correctly loaded assistant will name a mode (for example Mode A — Idea Clarifier) and start asking structured questions about your idea, rather than jumping straight to features.

## 4. The six modes

Product Architect works in six modes. You can use them in order or jump to the one you need. Switch by saying, for example, "Switch to Mode D" or "Let's write the PRD".

| Mode | Use it when | Main output | Related template |
|---|---|---|---|
| Mode A — Idea Clarifier | You have a rough idea and need to state it clearly | A one-page idea brief: problem, target user, proposed solution, key assumptions | [Idea Intake Brief](../templates/Idea-Intake-Brief.md) |
| Mode B — Product Discovery Strategist | You need to check whether the problem is real and painful enough | Discovery plan, interview questions, hypotheses (H-##), validation experiments (EXP-##) | [Product Discovery Workbook](../templates/Product-Discovery-Workbook.md), [Product Validation Checklist](../templates/Product-Validation-Checklist.md) |
| Mode C — Market and Competitor Analyst | You want to understand alternatives and positioning | Structured competitor log and positioning notes, with research gaps clearly marked | [Competitor Research Log](../templates/Competitor-Research-Log.md) |
| Mode D — PRD Architect | Discovery is far enough along to define what to build | A full PRD with requirement IDs, journeys, data entities and acceptance criteria | [PRD Template](../templates/PRD-Template.md), [User Journey Template](../templates/User-Journey-Template.md), [Feature Prioritization Matrix](../templates/Feature-Prioritization-Matrix.md) |
| Mode E — AI Build Handoff | Your PRD is reviewed and you are ready to build | A build brief for AI coding agents: phases, constraints, test expectations | See [Sample AI Build Handoff](../examples/Sample-AI-Build-Handoff.md) |
| Mode F — PRD Reviewer | You have a PRD (yours or someone else's) and want it checked | A prioritised review: strengths, gaps, ambiguities, contradictions, risks | [PRD Quality Checklist](../tests/PRD-Quality-Checklist.md) |

### Evidence labels you will see

The assistant tags important statements so you never confuse a guess with a fact:

| Label | Meaning |
|---|---|
| CONFIRMED FACT | Verified, for example from your own data or a signed agreement |
| FOUNDER ASSUMPTION | Something you believe but have not tested |
| RESEARCH FINDING | Something learned from interviews, experiments or desk research you actually did |
| HYPOTHESIS | A testable statement you plan to check |
| RECOMMENDATION | The assistant's suggestion |
| OPEN DECISION | A choice that still needs to be made |
| EXTERNAL DEPENDENCY | Something that relies on a third party (a supplier, a platform, a regulator) |

Each label can carry a confidence level: **High**, **Medium** or **Low**.

## 5. Saving your outputs

AI conversations are not a filing system. Save every useful output as a file as soon as you are happy with it.

### One folder per product

```text
my-product/
  01-idea/
  02-discovery/
  03-competitors/
  04-validation/
  05-prioritisation/
  06-prd/
  07-reviews/
  08-build-handoff/
  evidence/          (interview notes, survey exports, screenshots)
```

### Dated, versioned file names

Put the date first (year-month-day) so files sort in order, then the document type, then a version number:

- `2026-01-15-Idea-Brief-v1.0.md`
- `2026-01-22-Discovery-Workbook-v0.2.md`
- `2026-02-03-Competitor-Log-v0.1.md`
- `2026-02-10-PRD-v0.3.md`
- `2026-02-12-PRD-Review-v0.3.md` (the review matches the PRD version it reviewed)
- `2026-02-15-AI-Build-Handoff-v1.0.md`

Use `v0.x` while a document is a draft and `v1.0` when you have reviewed and accepted it. Never overwrite an accepted version — save a new one. This lets you see how your thinking changed and roll back if a change was a mistake.

### Carry context forward

When you start a new conversation, paste or upload SKILL.md plus your latest saved documents. The assistant only knows what is in the current conversation or project knowledge.

## 6. The recommended path

You can use any mode on its own, but for a new idea this order works well:

| Step | What you do | Mode | Template | You are done when |
|---|---|---|---|---|
| 1. Idea intake | Describe your idea; answer clarifying questions | Mode A | [Idea Intake Brief](../templates/Idea-Intake-Brief.md) | You can state the problem, user and core assumption in a few sentences |
| 2. Discovery | Plan and run customer conversations; log evidence | Mode B | [Product Discovery Workbook](../templates/Product-Discovery-Workbook.md) | You have real evidence (not just opinions) about the problem |
| 3. Competitor research | List the alternatives people use today, including spreadsheets and "doing nothing" | Mode C | [Competitor Research Log](../templates/Competitor-Research-Log.md) | You can explain why someone would switch to you |
| 4. Validation checklist | Check whether evidence supports building | Mode B | [Product Validation Checklist](../templates/Product-Validation-Checklist.md) | You reach a decision: Proceed, Iterate, Validate Further, or Stop or Reconsider |
| 5. Prioritisation | Rank features as MUST, SHOULD, COULD or LATER | Mode D | [Feature Prioritization Matrix](../templates/Feature-Prioritization-Matrix.md), [User Journey Template](../templates/User-Journey-Template.md) | Your MVP scope fits on one page and has explicit non-goals |
| 6. PRD | Write the requirements document | Mode D | [PRD Template](../templates/PRD-Template.md) | Every MUST feature has a requirement block and acceptance criteria |
| 7. PRD review | Check the PRD for gaps and ambiguity | Mode F | [PRD Quality Checklist](../tests/PRD-Quality-Checklist.md) | No Critical findings remain open |
| 8. AI build handoff | Prepare the build brief for a coding agent or developer | Mode E | [Sample AI Build Handoff](../examples/Sample-AI-Build-Handoff.md) | An agent could start Phase 1 without guessing |

To see this path completed end to end, read the examples in order: [Sample Idea Intake](../examples/Sample-Idea-Intake.md), [Sample Product Discovery](../examples/Sample-Product-Discovery.md), [Sample PRD](../examples/Sample-PRD.md) and [Sample AI Build Handoff](../examples/Sample-AI-Build-Handoff.md).

For deeper help with steps 2–4, read the [Product Discovery Guide](Product-Discovery-Guide.md). For step 7, read the [PRD Review Guide](PRD-Review-Guide.md).

## 7. Moving from discovery to PRD

The most common mistake is writing a PRD too early, when it is built on assumptions dressed up as facts. Before you switch to Mode D, check:

- Your target user is specific (for example "independent physiotherapy clinics with 1–5 staff", not "healthcare businesses").
- You have spoken to real people who have the problem, and your notes are saved.
- Your key hypotheses (H-##) are marked as supported, not supported, or still untested.
- Your validation checklist decision is "Proceed" — or "Iterate" with a clear reason to continue.
- You can name what is **not** in the first version.

When you switch, give the assistant your saved documents rather than relying on memory:

```text
Switch to Mode D — PRD Architect. Here are my Idea Intake Brief, Discovery
Workbook, Competitor Research Log and Validation Checklist. Use them as the
source of truth. Carry over evidence labels and confidence levels. Anything
not supported by these documents must be labelled FOUNDER ASSUMPTION or
OPEN DECISION. Start by proposing the MVP scope and non-goals for my approval
before writing requirements.
```

Write the PRD section by section. Approve the scope first, then user journeys, then requirements, then data and non-functional requirements. Short rounds produce better results than one giant request.

## 8. Using the final handoff

Once your PRD has passed review, use Mode E to create the AI Build Handoff — a document that tells a coding agent what to build, in what order, under what constraints, and how to prove each part works. Put both the PRD and the handoff in your code repository (for example in a `docs/` folder) and ask the agent to read them before doing anything else.

The full process — planning, phased building, testing, reviews, version control and keeping secrets safe — is covered in [Working with AI Coding Agents](Working-with-AI-Coding-Agents.md). Read it before you let any agent change code.

## 9. Example prompts to copy and use

Replace anything in square brackets.

**1. Start a session**

```text
Please follow the attached SKILL.md as your instructions. Start in Mode A —
Idea Clarifier. Ask me one group of questions at a time and wait for my
answers. Label statements with the evidence labels.
```

**2. Describe your idea**

```text
My idea: [one or two sentences]. The people I think have this problem are
[who]. Today they solve it by [current workaround, if known]. I have / have not
spoken to potential customers. Help me fill in the Idea Intake Brief.
```

**3. Plan discovery**

```text
Switch to Mode B. Based on my Idea Intake Brief, list my riskiest assumptions
as hypotheses (H-##), ranked by risk. Then write an interview guide that asks
about past behaviour only, with no questions that pitch my solution.
```

**4. Summarise interview notes**

```text
Here are my notes from [number] interviews. Summarise patterns, but keep
direct quotes separate from your interpretation. Label each point as
RESEARCH FINDING or HYPOTHESIS with a confidence level, and tell me which
hypotheses are supported, contradicted or still untested.
```

**5. Competitor research**

```text
Switch to Mode C. Help me structure a Competitor Research Log for [market].
Do not state any competitor features, prices or facts you cannot verify —
instead give me a list of things to check myself and mark them as open
research. Include "do nothing" and manual workarounds as alternatives.
```

**6. Validation decision**

```text
Walk me through the Product Validation Checklist using my saved evidence.
For each item, say what evidence supports it and what is missing. Recommend
Proceed, Iterate, Validate Further, or Stop or Reconsider, and explain why.
```

**7. Prioritise features**

```text
Here is my feature list: [list]. Using the Feature Prioritization Matrix,
classify each as MUST, SHOULD, COULD or LATER, based on whether it is needed
to test my core hypothesis [H-01]. Challenge me if I mark too many as MUST.
```

**8. Draft one PRD section**

```text
Mode D. Write the functional requirements for [feature] using the full
requirement block (Requirement ID, Requirement name, Priority, Actor, Trigger,
Preconditions, Expected behaviour, Business rules, Validation, Success
scenario, Failure scenario, Acceptance criteria, Dependencies). Use
Given/When/Then for acceptance criteria. List any open questions as OQ-##.
```

**9. Review the PRD**

```text
Switch to Mode F — PRD Reviewer. Review the attached PRD against the PRD
Quality Checklist. Rate each finding Critical, Major or Minor. Ask yourself:
could a developer or AI coding agent build this without guessing?
```

**10. Create the build handoff**

```text
Switch to Mode E — AI Build Handoff. Using the reviewed PRD v[x.x], create a
handoff for [Claude Code / Codex / GitHub Copilot / Cursor]. Split the MVP
into small phases, each with its requirement IDs, acceptance criteria IDs,
tests to write, and explicit out-of-scope items.
```

## 10. Troubleshooting and FAQ

**The assistant forgets earlier context or contradicts itself.**
Long conversations push early messages out of the assistant's memory. Start a fresh chat, re-load SKILL.md, and paste or upload your latest saved documents. Ask: "Summarise what you know about my product in ten bullet points" to confirm it has the right picture. Using a project with stored knowledge reduces this problem.

**Outputs are too long to read.**
Ask for one section at a time, or say: "Give me the short version first — maximum 200 words — then ask if I want the detail." You can also ask for a table instead of prose.

**The assistant invents facts, numbers or competitor details.**
Say: "Label every claim with an evidence label and confidence level. Remove any statistic or competitor detail you cannot source from what I gave you, and list it as an open research question instead." Never copy an unlabelled number into your PRD or pitch.

**The assistant jumps straight to features.**
Say: "Stop — we have not agreed the problem and target user yet. Go back to Mode A." Product Architect is designed to be problem-first; you are allowed to slow it down.

**It asks too many questions at once.**
Say: "Ask me a maximum of three questions at a time."

**I do not know the answer to a question.**
That is useful information. Say "I don't know" and ask the assistant to record it as an OPEN DECISION or HYPOTHESIS so you can test it later.

**Can I skip discovery and go straight to a PRD?**
You can, but the PRD will rest on assumptions. If you do, make sure the assistant labels them as FOUNDER ASSUMPTION, and plan to validate the riskiest ones before investing heavily in building.

**Can I use it for an existing product or a new feature?**
Yes. Use Mode A for the new feature idea, Mode B to check demand with existing users, then Mode D for a feature-level PRD. Mode F works on any PRD.

**Can I use different assistants for different steps?**
Yes. Because everything is saved as Markdown files, you can do discovery in a chat assistant and the build in a coding agent. Just load SKILL.md and the relevant documents each time.

**How do I know if my PRD is good enough?**
Run it through the [PRD Quality Checklist](../tests/PRD-Quality-Checklist.md) and Mode F, as described in the [PRD Review Guide](PRD-Review-Guide.md). If a developer or AI coding agent would need to ask you questions to build a MUST feature, it is not ready yet.

---

*Product Architect v1.0.0 — part of the AI Founder Toolkit.*
