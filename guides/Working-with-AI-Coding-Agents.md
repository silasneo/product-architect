# Working with AI Coding Agents

AI coding agents — tools such as Claude Code, Codex, GitHub Copilot and Cursor — can read the files in your project, propose plans, write and edit code, and (depending on how they are set up and what permissions you give them) run commands and tests. Used well, they let a small team or a non-technical founder build a working product from a clear PRD. Used carelessly, they can quietly add features you did not ask for, break things that used to work, or introduce security problems. This guide explains a safe, step-by-step way to build from your reviewed PRD and the handoff produced by Mode E — AI Build Handoff in [SKILL.md](../SKILL.md). Use it when you are ready to start building, and keep it open throughout the build.

## How to use this file

- Read sections 1–3 before you give an agent any instructions.
- Follow sections 4–8 in order for each build phase, copying the prompts in the fenced text blocks.
- Read sections 9–11 (version control, secrets, human oversight) before anything is put online.
- Use section 12 when something goes wrong.
- See [Sample AI Build Handoff](../examples/Sample-AI-Build-Handoff.md) for a complete example of the document an agent should receive.

---

## 1. What AI coding agents can and cannot do

Capabilities vary by tool, version, plan and configuration, and they change often, so check your tool's own documentation. In general:

| Agents can usually | Agents cannot be relied on to |
|---|---|
| Read the files in your project folder or repository (a project folder whose history is tracked by version control) | Know your business, customers or intentions beyond what you write down |
| Propose a plan and explain code in plain language | Notice when a requirement is missing — they tend to fill gaps with guesses |
| Create and edit files | Guarantee that code is secure, correct or legally compliant |
| Run commands and tests, if you allow it | Stay within scope without being reminded |
| Work in an editor chat, a terminal, or as a background agent that opens a proposed change for you to review | Take responsibility for what is deployed — you do |

The common tools at a glance (described generically, as details change):

- **Claude Code** — works with your project from a terminal or supported editors; can read, edit and run commands with your approval.
- **Codex** — a coding agent that can work on a repository locally or in a cloud environment and propose changes.
- **GitHub Copilot** — offers chat and code suggestions inside your editor, and a coding agent that can work on a task and propose changes as a pull request (a proposed set of changes that you review before accepting).
- **Cursor** — an AI-focused code editor with chat and agent features that can edit multiple files.

The process in this guide works with any of them.

## 2. Before you start: prepare your inputs

You need:

1. **A reviewed PRD** (v1.0) that has passed the [PRD Review Guide](PRD-Review-Guide.md) with no Critical findings.
2. **An AI Build Handoff** created with Mode E — phases, requirement IDs per phase, acceptance criteria, constraints, non-goals and test expectations.
3. **A code repository** with version control (see section 9). Many agents require one, and it is your safety net.
4. **A place to run the product** locally (on your computer) or in a cloud development environment. The agent can help you set this up.

## 3. Giving the agent context

Agents work best when the important documents are files in the project, not just pasted into chat.

Put them in a `docs/` folder at the top of your repository:

```text
my-product/
  docs/
    PRD-v1.0.md
    AI-Build-Handoff-v1.0.md
    product-architect/        (optional: the toolkit, including SKILL.md)
    CHANGE-LOG.md             (you will create this; see section 8)
  src/                        (code — created by the agent)
  tests/                      (automated tests)
```

Then tell the agent to read them first. Many tools also support a standing instructions file or project rules; if yours does, add a line there pointing to `docs/PRD-v1.0.md` and `docs/AI-Build-Handoff-v1.0.md` so every session starts with that context.

**Kickoff prompt**

```text
Before doing anything else, read docs/PRD-v1.0.md and
docs/AI-Build-Handoff-v1.0.md in full. These are the source of truth for this
project. Do not write or change any code yet.

Then reply with:
1. A summary of the product and MVP scope in under 150 words.
2. The non-goals, listed exactly as written.
3. The build phases and the requirement IDs in each.
4. Any requirement you find ambiguous or contradictory, with its ID.
5. Any questions you need answered before planning.
```

If the summary is wrong, correct it now — every later step builds on this understanding.

## 4. Inspect the existing codebase first

If the project already contains code (even a starter template), ask the agent to look before it touches anything. This prevents it from duplicating features or breaking existing ones.

**Inspect prompt**

```text
Inspect the existing codebase. Do not change any files.
Tell me in plain language:
- What the project currently does and how it is organised.
- Which languages, frameworks and libraries it uses (only list what is
  actually in the project files — do not guess).
- How to install, run and test it, and whether the tests currently pass.
- Anything that already overlaps with requirements in the PRD.
- Risks or problems you notice (for example missing tests or outdated
  dependencies).
```

For a brand-new project, ask instead for a recommendation of technology choices with reasons and trade-offs, and decide before any code is written. Record the decision in the PRD or handoff.

## 5. Require a written plan, then approve it

Never let an agent start a large change without a plan you have read. A plan is cheap to change; code is not.

**Plan prompt**

```text
Create a written implementation plan for Phase [N] only, as defined in
docs/AI-Build-Handoff-v1.0.md. Do not write code yet.

For each step include:
- The requirement IDs (FR/BR/NFR) and acceptance criteria IDs (AC) covered.
- The files you expect to create or change.
- Any new library or service you want to add, with the reason. Only suggest
  libraries you can confirm exist and are actively used; mark anything you are
  unsure about.
- How the step will be tested.

Also list:
- Anything in this phase you consider out of scope or deferred.
- Assumptions you are making (label them FOUNDER ASSUMPTION or OPEN DECISION
  if they need my input).
Save the plan as docs/plans/phase-[N]-plan.md and wait for my approval.
```

Read the plan. Check that every requirement for the phase is covered, nothing outside the phase has crept in, and any new external service is something you are willing to depend on (and pay for, if relevant). Reply with "Approved" or with changes.

## 6. Build in phases and small slices

Build one phase at a time, matching the phases in your PRD and handoff. Within a phase, work in small slices — one requirement or a small group of related requirements — so each change is easy to review and easy to undo.

**Implement prompt**

```text
Implement Phase [N], step [X] of the approved plan in
docs/plans/phase-[N]-plan.md, covering [FR-###, FR-###] only.

Rules:
- Do not implement anything outside these requirement IDs.
- Do not change unrelated files. If you believe another change is needed,
  stop and ask me.
- Follow existing code style and structure.
- Write or update automated tests for each acceptance criterion
  ([AC-###, AC-###]).
- Run the tests and report the results honestly, including failures.

When finished, give me a plain-language summary: what changed, which files,
which acceptance criteria are covered, and anything I should check manually.
```

After each slice: review (section 7), test (section 7), commit (section 9), then move to the next slice. Do not start Phase N+1 until Phase N is working, tested and committed.

## 7. Reviews and testing

### Reviewing changes

You do not need to be a programmer to review usefully. A "diff" is the list of lines added and removed by a change; most tools show it in colour. Look for:

- Files changed that have nothing to do with the requested requirement.
- New libraries or services you did not approve.
- Anything that looks like a password, key or secret written into the code.
- Deleted tests or deleted features.

**Review prompt**

```text
Explain the changes you just made as if I am not a developer:
1. Each file changed and why.
2. Which requirement and acceptance criterion IDs each change supports.
3. Anything you changed that was not strictly required, and why.
4. Any new dependency (library or service) added.
5. Risks: what could break, what is not yet tested, and any security or
   privacy concerns.
```

For important phases, ask a **second reviewer** — a different agent, a fresh session of the same agent, or a human developer — to review the change against the PRD. A fresh reviewer has not "talked itself into" the solution.

```text
You are reviewing a change made by another developer. Read
docs/PRD-v1.0.md and the changes in [branch or files]. Do not edit anything.
Report: requirements not met, acceptance criteria not tested, bugs, security
issues (including exposed secrets), and anything outside scope. Rate each
finding Critical, Major or Minor.
```

### Testing

Automated tests are small programs that check the product behaves as required. Tie them to your acceptance criteria so you can see exactly which requirements are proven.

**Write tests prompt**

```text
Write automated tests for the acceptance criteria in Phase [N]:
[AC-###, AC-###, ...]. Name or label each test with its AC ID.
Cover both the success scenario and the failure scenario for each
requirement. Do not change application code to make tests pass unless a
test reveals a genuine bug — if so, explain the bug first.
Run all tests (not only the new ones) and show me the results.
```

Also do **manual checks** yourself: click through each user journey (J-##) as a real user would, on the devices you support, including mistakes such as wrong passwords, empty forms and double-clicking buttons. Write down anything odd and give it to the agent with the relevant requirement ID.

Keep a simple trace table:

| Requirement | Acceptance criteria | Automated test | Manual check | Status |
|---|---|---|---|---|
| FR-012 | AC-031, AC-032 | Yes — passing | Done [date] | Complete |

## 8. Managing scope

Agents are eager to help, which often means adding "helpful" extras. Every extra is code you must test, secure and maintain.

- **Point back to the documents.** "Is this in the MVP scope in docs/PRD-v1.0.md? If not, remove it."
- **Refuse unrequested features**, even good ones. Note them for later instead.
- **Respect non-goals.** If the agent proposes something on the non-goals list, the answer is no for this version.
- **Log change requests.** When you or the agent spot something new, record it in `docs/CHANGE-LOG.md` with a date, description, reason and priority (MUST, SHOULD, COULD or LATER). Only MUST items should interrupt the current phase — and only after you update the PRD and its version number.

```text
Add this to docs/CHANGE-LOG.md as a change request, do not implement it:
[description]. Suggested priority: [LATER]. Reason: [why it came up].
```

## 9. Version control basics (Git, explained simply)

**Git** is a tool that records the history of your project's files. Services such as GitHub store that history online so it is backed up and shareable. You do not need to master Git; you need four ideas:

| Idea | Plain-language meaning | Why it matters with agents |
|---|---|---|
| **Commit** | A saved snapshot of all files, with a short message describing what changed | Commit after every working slice, so you can always return to a known-good point |
| **Branch** | A separate line of work, so experiments do not affect the main version | Ask the agent to work on a branch per phase (for example `phase-2-booking`) |
| **Merge / pull request** | Bringing a branch's changes into the main version, usually after review | Review the diff before merging |
| **Rollback / revert** | Going back to an earlier commit | Your undo button when an agent breaks something |

Useful prompts:

```text
Create a new branch called phase-[N]-[short-name] for this work.
```

```text
Commit the current changes with a clear message that lists the requirement
IDs covered. Show me the message before committing.
```

```text
The last change broke [describe]. Show me the recent commits and explain how
to revert to the last working one. Do not revert until I confirm.
```

Golden rule: **never let an agent work for a long time without commits.** Small, frequent commits make mistakes cheap.

## 10. Security and secrets

A **secret** is anything that grants access: API keys (an API is a way for two software systems to talk to each other; an API key is its password), database passwords, payment-provider keys, tokens.

- **Never paste secrets into an AI chat.** Treat chat history as something that could be seen by others.
- **Use environment variables** — settings stored outside your code that the program reads when it runs. Locally, these often live in a file called `.env`.
- **Never commit `.env` to version control.** Make sure it is listed in `.gitignore` (the file that tells Git what to ignore). Commit a `.env.example` with placeholder names only, such as `PAYMENT_API_KEY=your-key-here`.
- **If a secret is exposed**, assume it is compromised: revoke it with the provider and create a new one. Deleting it from the code is not enough, because it remains in the history.
- **Ask for a security pass** before each release.

```text
Check the whole project for security problems: hard-coded secrets, keys or
passwords; .env files tracked by Git; missing input validation; users being
able to see or change other users' data; and dependencies with known issues
(only report what you can actually verify). List findings by severity and
do not change anything until I approve.
```

## 11. Human oversight: you remain responsible

An AI agent is a powerful assistant, not an accountable team member. You are responsible for what you release.

- **Review before deploying.** Nothing goes live without you (or someone you trust) having reviewed the changes and run the tests and manual checks.
- **Keep a human in the loop for risky actions**: deleting data, changing payment logic, changing permissions, or running commands on live systems. Configure your tool to ask before running commands if it supports that.
- **Legal and compliance checks need qualified people.** Privacy, data protection, accessibility, consumer law, health, finance and industry rules depend on where you operate and what you do. An agent can help you prepare questions, but it cannot give you a reliable legal answer. Mark these items as OPEN DECISION or EXTERNAL DEPENDENCY in your PRD until a qualified person has advised.
- **Keep the documents current.** If what you built differs from the PRD, update the PRD so the next phase — and the next person — starts from the truth.

## 12. Common failure modes and remedies

| Failure mode | What it looks like | Remedy |
|---|---|---|
| **Hallucinated libraries or functions** | Code refers to a package or feature that does not exist; installation or running fails | Ask the agent to confirm each dependency exists and is listed in the project's dependency file; prefer well-known, actively maintained libraries; run the install and tests |
| **Silent scope changes** | New screens, settings or features you did not request appear in the diff | Point to the approved plan and non-goals; ask the agent to remove unrequested changes; tighten prompts to name exact requirement IDs |
| **Skipped or weakened tests** | "All tests pass" but fewer tests exist, or tests were edited to always pass | Ask for the full test list with AC IDs; run the tests yourself; forbid changing tests without explanation |
| **Broken existing features** | Something that worked yesterday now fails | Run the full test suite after every slice; revert to the last good commit; ask the agent to find the cause before re-attempting |
| **Overconfident reports** | The agent says it is "done" but a journey fails when you try it | Always do manual checks against journeys; ask "What did you not test?" |
| **Lost context in long sessions** | The agent forgets earlier decisions or contradicts the PRD | Start a new session per phase; re-run the kickoff prompt; keep decisions in docs, not in chat |
| **Large, tangled changes** | Dozens of files changed at once, impossible to review | Reject and revert; ask for smaller slices, one requirement group at a time |

**Fix prompt**

```text
There is a problem: [describe what you did, what you expected, what
happened, and any error message — remove any secrets first].
Related requirement: [FR-###], acceptance criterion: [AC-###].
First explain the likely cause and propose a fix. Do not change any code
until I approve. Keep the fix limited to this problem, add a test that would
have caught it, and run all tests afterwards.
```

## 13. Build-phase checklist

For every phase:

- [ ] Agent re-read the PRD and handoff (kickoff prompt) in a fresh session.
- [ ] Existing code inspected; no changes made during inspection.
- [ ] Written plan saved and approved.
- [ ] Work done on a branch, in small slices, each committed.
- [ ] Every acceptance criterion in the phase has a test labelled with its AC ID.
- [ ] Full test suite run and passing; manual journey checks done.
- [ ] Diff reviewed; changes explained; second review for important phases.
- [ ] No secrets in code or chat; `.env` not committed.
- [ ] Out-of-scope ideas logged in `docs/CHANGE-LOG.md`, not built.
- [ ] PRD updated (new version) if anything changed.

When every phase in the handoff is complete and checked, you have built your MVP from a blueprint — and you have the documents, tests and history to keep improving it with confidence.

---

*Product Architect v1.0.0 — part of the AI Founder Toolkit.*
