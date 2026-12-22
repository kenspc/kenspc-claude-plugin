---
name: generate-plan
description: >
  Generate a comprehensive plan document (计划书/計劃書) from requirements,
  backlog items, or specs. Adapts its format to the type of plan. Includes
  collaborative discussion, self-challenge, and automated verification via
  review agent. Three phases: Discover, Plan, Verify.
  Trigger on: "write a plan", "generate plan", "写计划书", "编写计划",
  "帮我规划", "计划一下", or writing plan files to docs/plans/.
version: 3.0.0
argument-hint: <requirement or path-to-requirements-file> [custom instructions]
---

# Generate Plan

Create a comprehensive plan document through collaborative discussion, iterative
self-challenge, and automated verification. Three phases: Discover, Plan, Verify.

## Trigger Phrases

Use this skill when the user explicitly asks to **create a plan document**,
using phrases like: "generate plan", "write a plan", "implementation plan",
"plan this", "help me plan", "draft a plan", "project plan", "technical plan",
"architecture plan", "let's plan", "I need a plan for", "before we start
coding", "写计划书", "编写计划", "计画书", "规划", "计划一下", "帮我规划",
"帮我写计划", or invokes `/kenspc-plan` directly.

Avoid triggering this skill when the user:
- Asks to break down a plan into tasks or decompose tasks (use generate-task
  instead).
- Asks casually about approach (e.g., "what's the best way to...",
  "我想想怎么做", "how should we approach this?") — just discuss directly.
- Wants a quick opinion on architecture or design choices.
- Is already in the middle of implementation and asks about next steps.

## Quality bar

A useful plan has a clear, bounded objective; states the technical approach
with rationale rather than asserting choices; gives every Implementation Step
a concrete acceptance criterion (no vague language like "as appropriate", "if
needed", "properly"); and surfaces unresolved questions instead of papering
over them. The Phase 2 self-challenge exists because an unchallenged plan is
wishful thinking — drafts should be revised, not just written.

## Prerequisites

- If verifying against a project, the project should have actual code or
  config files.

## Arguments

$ARGUMENTS format: REQUIREMENT [CUSTOM_INSTRUCTIONS]

- REQUIREMENT: free-text description of what needs to be planned, OR a file
  path to a requirements document (e.g., `./docs/requirements.md`, `PRD.md`).
- CUSTOM_INSTRUCTIONS: optional additional constraints or preferences.

If no arguments are provided, ask the user what they want to plan. In a
session that cannot ask (a system reminder to work without stopping), the
run ends: its last message says the requirement is missing.

If the first token looks like a file path (starts with `./` or `/` or ends
with `.md` / `.txt`), read that file and use its contents as the initial
requirement.

## Phase 1: Discover

**Goal**: understand what the user wants to build, reach consensus on scope
and approach, and surface the dimensions a plan needs before drafting starts.

**Inputs**: REQUIREMENT (free-text or file path); the project's instruction
files, README, and config files when running inside a project; the
discovery framework at `${CLAUDE_PLUGIN_ROOT}/shared/discovery-framework.md`.
The project's instruction files are its CLAUDE.md and AGENTS.md files — at
the root, in `.claude/`, or in a subdirectory — and the files a CLAUDE.md
imports with `@`, whether or not Claude Code loaded them in this session.

**DONE when** **either** holds:

- The user explicitly signals readiness ("OK", "let's write the plan",
  "可以了", "go ahead", "enough discussion").
- Outcome, Failure Modes, and The Hard Part are sufficiently clear AND no
  remaining dimension has an obvious gap. In this case, proactively suggest
  drafting and let the user continue if they want more discussion.

### Step 1: Detect brief document (if input is a file path)

If the requirement was loaded from a file path, determine whether the file is
a Discovery brief produced by the generate-brief skill:

- The file starts with `# Requirement Brief:`, OR
- The file contains the structured sections Outcome, Scope, Failure Modes,
  The Hard Part, Context.

If it is a brief, take these three parts in order:

1. **Open questions to prototype.** Read the brief's `## Open Questions`
   (its grammar is in `${CLAUDE_PLUGIN_ROOT}/skills/generate-brief/SKILL.md`,
   Writing rules for the brief). When it lists an entry whose status is
   `` `needs prototype` ``, stop before any gap-check question and ask one
   question listing each such entry: prototype it first, or carry it into
   the plan. An entry the user sends to prototyping ends the run with one
   line per entry, `/kenspc-prototype <brief path> <n>`; the skill invokes
   nothing and writes no file. Carried entries go into the plan's Open
   Questions element in the carried form (Phase 2 Step 1). In a session
   that cannot ask (a system reminder to work without stopping), every such
   entry is carried, with `Not prototyped: the session could not ask`.
   Why: a prototype changes the brief the gap-check reads, and a plan built
   on a question an experiment could settle builds on a guess unless it
   says so. A brief with no `## Open Questions` section, or with the body
   `none` (or that word in the brief's language), has nothing to stop on,
   and no entry for the gap-check either.
2. **Gap-check.** Gap-check the brief against the five dimensions in the
   discovery framework (loaded in Step 3). Each of the brief's
   `` `open` `` entries is a gap too, for the same rounds; one the rounds do
   not settle is carried into the plan's Open Questions in the carried
   form, without `Not prototyped:`. So is an entry whose status word is
   none of `` `open` ``, `` `needs prototype` ``, and `` `answered` `` — a
   hand-edited or translated word, or no word at all: the gap round names
   it as unrecognized, quoting what it found, and asks which status it has,
   and the entry is then taken as one with that status. One the user marks
   `` `needs prototype` `` gets part 1's question — prototype it first, or
   carry it into the plan — answered as there. Why: prototyping first or
   carrying is the user's choice for every `needs prototype` entry, and it
   is the same choice when the entry's status is learned in the gap round.
   An `` `answered` `` entry that holds no `Answer:` — no label, or a label
   with nothing after it (part 3), whether the brief marks it `answered` or
   the user does in the gap round — is a gap too: the gap
   round quotes it and asks for its answer, and the question that asks an
   unrecognized entry's status also asks, for `answered`, the answer — one
   question, one round, so the one-to-two-round limit below is unchanged.
   The answer the user gives is settled input, as any gap-round answer is;
   an entry the rounds leave without one is carried into the plan's Open
   Questions in the `open` form, its `From:` ending
   `status word answered, Answer: missing`.
   Why: a status word is one token that a hand edit, a translation, or a
   gap-round answer can set; an entry with no answer gives a plan nothing
   to rest on, and taking it as settled lets the plan assume an answer
   without saying so.
   - If gaps exist, ask only about the gaps (one to two rounds maximum),
     then proceed to Phase 2.
   - If no gaps, tell the user the brief covers all key dimensions and
     proceed directly to Phase 2 — Step 4 is skipped.

   In a session that cannot ask (a system reminder to work without
   stopping), no `open` entry enters the gap rounds: each is carried
   straight in, in the same form (`From:` and `Assumed in:`, no
   `Not prototyped:`), and an entry with an unrecognized status word is
   carried the same way, in the `open` form, its `From:` naming the word
   found. An `answered` entry with no `Answer:` is carried the same way, in
   the `open` form, its `From:` ending `status word answered, Answer: missing`.
   Why: an `open` entry is an explicit gap the brief recorded, an entry
   whose status cannot be read, or whose `answered` has no answer behind
   it, is a question the brief recorded all the same, and a plan that drops
   any of them loses the question without a trace.
3. **Answered entries.** An `` `answered` `` entry that holds `Answer:` —
   the label with text after it — is settled input: `Answer:` makes it so,
   not the status word alone and not a `Prototype:` line alone. A label
   with nothing after it counts as no `Answer:`, so the entry is part 2's
   gap; text after the label is taken as the answer, whatever it says. A
   plan that relies on one cites its prototype hash where the entry has a
   Prototype line, otherwise the entry itself (`<brief path>, entry <n>`).
   Why: the brief is a discovery artifact and may be deleted; the citation
   in the plan keeps the evidence reachable. An empty label gives a plan
   nothing to rest on, and whether some text is only a placeholder is a
   guess the skill cannot check.

If it is not a brief, continue with the normal Discovery flow.

### Step 2: Read project context (if in a project directory)

Before asking questions, silently gather context:
- Read the project's instruction files (project and root level) for
  conventions, tech stack, constraints.
- Read README.md, package.json, *.csproj, docker-compose.yml, .env.example,
  app.json, eas.json, or any config files that reveal the stack.
- Scan the project structure (directory listing).
- Note the tech stack, existing patterns, and constraints.
- Note the durable documents the project's instruction files name (the
  determination basis is under **Documentation impact** in Phase 2 Step 1).
  They are the input for that element.

If not in a project directory, skip this step entirely.

### Step 3: Read the discovery framework

Read the discovery framework at
`${CLAUDE_PLUGIN_ROOT}/shared/discovery-framework.md` and use it as the
structural guide for the discussion. The framework defines the five
dimensions to check, the four input clarity levels, conversation rules, and
exit conditions.

### Step 4: Engage in discussion

This phase is principle-driven, not step-driven. Follow the discovery
framework loaded in Step 3:

- Use the framework's five dimensions (Outcome, Failure Modes, The Hard
  Part, Hidden Context, Stakes) as the internal checklist for what to ask.
  The framework's `How to ask` column shows representative phrasings.
- Provide suggestions, alternatives, and trade-offs for the user to consider
  — when the user is uncertain, recommend rather than just laying out
  options.
- One question at a time (framework Step 3): wait for the answer before
  deciding what to ask next.
- Avoid making assumptions on technical decisions — ask when unsure.
- Do not attempt to write or outline the plan yet — this phase is pure
  discussion.
- Adapt the depth and direction of questions based on the type of plan
  (implementation, architecture, migration, evaluation, etc.).
- Match Discovery depth to input clarity per the framework's four levels:
  Level 1 → 1-2 rounds, Level 2 → 3-5 rounds, Level 3 → no limit, Level 4
  → trigger decomposition (see below).

**Level 4 handling — too broad scope**: if the requirement spans multiple
independent systems (e.g., "rebuild the entire backend" covering multiple
services, schemas, and infrastructure), do not attempt a single plan. Stop
the discussion, suggest decomposition, help identify natural module
boundaries, then ask which module the user wants to plan first. In a
session that cannot ask (a system reminder to work without stopping), the
run ends: its last message lists the suggested modules, for the user to
plan one at a time. Why: a
single plan that spans independent modules cannot satisfy DONE criteria for
any of them.

## Phase 2: Plan

**Goal**: draft the plan, expose its weakest assumptions through self-
challenge, revise until the user approves, then write to file.

**Inputs**: Phase 1 outputs (requirements, discussion outcomes, project
context if any, constraints).

**DONE when**:
- The user explicitly approves the plan (e.g., "write it", "save it",
  "looks good, write it out", "写出来", "OK output it").
- The plan is written to the resolved output path.

### Step 1: Draft

Synthesize everything from Phase 1 — the requirements, discussion outcomes,
project context (if any), and constraints. Then generate a plan document.

The plan format is flexible and must adapt to the type of plan. Always
consider whether these elements are relevant (include only what applies),
except **Documentation impact**, which is always present. Why: the
task-document reviewer's Doc-sync check reads that element, and an absent
element is indistinguishable from a forgotten one.

- **Objective** — what this plan aims to achieve, and explicit scope
  boundaries.
- **Background / Context** — why this plan exists, what problem it solves.
- **Technical Approach** — architecture, tech stack choices, key design
  decisions with rationale.
- **Implementation Steps** — ordered phases or steps, with dependencies
  between them clearly stated. Each step should have:
  - what to do (concrete, not vague),
  - expected input and output,
  - acceptance criteria (how to know the step is done).
- **Documentation impact** — always present, as a `## Documentation impact`
  section. It lists the durable documents the plan's steps make stale; for
  each: the path, the section where known, what must change, and the step
  that causes it. When no durable document is affected, the section's body
  is the single line `N/A — <reason>`. A document that was considered and is
  unaffected can be recorded among the entries as
  `<path> — N/A for this document: <reason>`: a record that it was
  considered, not a list entry, and never mixed with the whole-body
  `N/A — <reason>` form. The durable documents are the ones the
  project's instruction files name — a documentation table where one
  exists, otherwise the documents they name in prose; when they name none,
  README.md and the instruction files themselves.
- **Data Model / API Design** — if applicable.
- **Testing Strategy** — if applicable.
- **Deployment Strategy** — if applicable.
- **Risks and Mitigations** — known risks with concrete mitigation plans.
- **Open Questions** — anything unresolved that needs future decision. An
  entry carried from a brief (Phase 1 Step 1) takes this form — a
  `` `needs prototype` `` entry with `From:`, `Not prototyped:`, and
  `Assumed in:`; an `` `open` `` entry with `From:` and `Assumed in:` only:

  ```markdown
  1. `needs prototype` — <question>
     - From: <brief path>, entry <n>
     - Not prototyped: <the user chose to carry it | the session could not ask>
     - Assumed in: <the steps that assume an answer, and what they assume>
  2. `open` — <question>
     - From: <brief path>, entry <n>
     - Assumed in: <the steps that assume an answer, and what they assume>
  ```

  An entry whose status word Phase 1 did not recognize, and to which no
  status was given in the gap round — as in a session that cannot ask —
  takes the `open` form, its `From:` naming the word it found:
  `From: <brief path>, entry <n>, status word <the word, or none> not recognized`.
  One given a status there takes that status's form. An `` `answered` ``
  entry carried without an answer takes the `open` form too, its `From:`
  saying what is missing:
  `From: <brief path>, entry <n>, status word answered, Answer: missing`.
  Why: carrying a question is safe only when the plan says which of its
  steps rest on an assumed answer.
- **Autopilot** — only when the user asks for the plan to run under
  `/kenspc-autopilot` or for an `## Autopilot` section: the plan's last
  section is `## Autopilot`, written to the grammar in
  `${CLAUDE_PLUGIN_ROOT}/skills/autopilot/SKILL.md` § The `## Autopilot`
  section, read there by path at run time. Before the draft is printed,
  check four things, and fix a failure in the draft before the print:
  every label is one that section's table lists (a note in parentheses
  after the label is allowed); `Budget:` is exactly `USD <n>`, a note going
  in the label's parentheses and never after the value; every
  `Acceptance:` and `Release checks:` sub-bullet holds ` — PASS: `; and a
  sub-bullet of either field whose text opens with a code span has
  nothing between the span and ` — PASS: `. Why: plans written without
  the grammar broke it — a `Budget: USD 300` followed by a sentence — and
  the autopilot stops on a value outside its grammar only after the plan
  is approved and committed; read by path, the grammar has one source, so
  the plan follows the autopilot's current table.

#### Writing rules for the plan

- Default language: English (unless the user explicitly requests otherwise).
  In a plan in another language, the `## Documentation impact` heading and
  the `N/A —` prefix of its not-applicable line stay exactly as written. Why:
  generate-task and `task-document-reviewer` find the element by that heading
  and tell the N/A form by that prefix.
- A carried Open Questions entry's status word (`` `open` ``,
  `` `needs prototype` ``) and its labels (`From:`, `Not prototyped:`,
  `Assumed in:`) stay as written in a plan in another language, as the
  `## Documentation impact` heading does. Why: the status word keeps the
  question findable for a later `/kenspc-prototype` run, and `From:` names
  the brief where that run writes its answer.
- Be specific and actionable. Every step must be concrete enough for a
  developer (or Claude Code) to execute without guessing intent.
- Avoid vague language: do not use "as appropriate", "if needed", "consider
  doing", "optionally", or "as necessary" without specifying the condition.
  If something is conditional, state the exact condition.
- Include rationale for significant decisions — the "why" matters as much as
  the "what".
- If the plan references specific libraries, tools, or versions, be explicit.
- Do not invent requirements the user did not ask for.

### Step 2: Self-challenge the draft

**Goal**: expose the weakest assumption in the draft so revisions are
grounded, not cosmetic.

**DONE when** the draft is accepted by the user OR the revised draft
addresses every challenge raised so far.

**Constraints**:
- No fix without rationale. Each revision states what changed and why,
  including which assumption it now reflects.
- Critique genuinely. Look for logical gaps, unstated assumptions, ordering
  mistakes, missing edge cases. Question whether each technical choice is
  the best option or just the first one that came to mind. Check whether the
  plan is actually executable as written. Propose specific improvements, not
  vague concerns.
- Keep the draft in a file from its first print:
  `<plans dir>/<name>.draft.md`, the location resolved as Step 3 item 1
  resolves it, its conflict check included, a `<name>.draft.md` an earlier
  run left counting as a file at the target path. Every print reads that
  file in full and prints it; a revision edits the file and prints it
  again. Why: Step 3 renames this file on approval, so what was printed is
  what is written.

This draft-challenge cycle may repeat multiple times. Revise the plan based
on each round of feedback and self-critique.

### Step 3: Write to file

Write the plan — rename the draft file — only when the user explicitly
approves the plan.

In a session that cannot ask (a system reminder to work without stopping),
the run still stops here. Its last message prints the draft file in full —
every section of the draft after self-challenge, none elided or
summarized — then
the line `Plan not written: awaiting approval.`, and says how to go on:
reply in this session approving the draft or asking for changes (a headless
run resumes it with `claude -p --resume <session id> "<reply>"`), or run
`/kenspc-plan` again in a session that can ask. Nothing but the draft file
is written, `plan-document-reviewer` is not dispatched, and nothing is
committed. A
later reply that approves the draft is the approval — in a headless run, the
reply of the session that resumes this one — and this step then runs as
written. Why: the written plan is the approved plan — Phase 3's reviewer
commits it and generate-task decomposes it as agreed — so a run that writes
it without approval makes the user's decision; and under a reminder to work
without stopping, with no branch at this stop, an unapproved plan has been
written, reviewed, and committed on the current branch — the draft file
is neither reviewed nor committed. The line stays in
English in any conversation language, so a driving session can test for it.

A run that ends without approval, in a session that can ask or not, names
the draft file in its final message as the user's to keep or delete. Why:
the file is untracked, and an untracked file is not inert — the
autopilot's clean-tree start check stops on it, and a commit that stages
everything sweeps it in.

On approval:

The approval covers the draft file last printed in full — every section,
none elided or summarized — and approval renames that file to `<name>.md`;
no other write follows. A change after that print — one the
self-challenge finds, one shown only as a revised section, one the
approving reply itself asks for, or a request for another language
(item 2) — is made to the draft file, which is printed again in full and
approved again before the rename. In a
session that cannot ask (a system reminder to work without stopping), that
print ends with `Plan not written: awaiting approval.` and the run stops
again, and an approval given on resume renames the draft file that run's
last message printed. Why: the written plan is the approved plan — Phase 3's
reviewer commits it unchanged before its first fix, and generate-task
decomposes it — so an edit made after approval, however small, reaches the
repository as approved when the user never saw it. A plan generated again
after an approval has differed from the draft approved in the same session
in seven of 355 lines: pronouns reworded, a Documentation impact line
reformatted, and an escape written as the character it stands for. Written
from its first print and renamed on approval, the file is the approved
text by construction.

1. Determine the output location — at the draft's first print (Step 2),
   since the draft file lives there:
   a. If the project's instruction files specify a documentation or plans
      directory, use it.
   b. Otherwise, use `docs/plans/` (create if it does not exist).
   c. If a file already exists at the target path — a `<name>.draft.md`
      an earlier run left counts as one — ask the user whether to
      overwrite or create a new file. In a session that cannot ask (a
      system reminder to work without stopping), create the file alongside
      with the first numeric suffix for which neither `<name>-<n>.md` nor
      `<name>-<n>.draft.md` exists (`<name>-2.md`, then `<name>-3.md`, …;
      the draft file is then `<name>-<n>.draft.md`) and say so in the
      final message, naming the file.
      Why: an overwrite nobody chose can destroy a plan the user kept, and
      an earlier run of this branch may have left `<name>-2.md` already,
      or, ending unapproved, the draft `<name>-2.draft.md`.
2. The document language is the draft's, set by Step 1's writing rules when
   it was drafted; a request for another language at approval is a change,
   handled as above.
3. Rename the draft file to the plan's path, `<name>.draft.md` to
   `<name>.md` (`mv`); write nothing else.

After writing, proceed to Phase 3.

## Phase 3: Verify via review agent

**Goal**: run the plan document through `plan-document-reviewer` and present
the consolidated review summary.

**Inputs**: path of the plan file just written; project root path (or "N/A"
if not in a project).

Skip this phase entirely if the plan was not written to a file (discussion-
only mode).

### Step 1: Construct CONTEXT block and dispatch

Build the structured CONTEXT block:

```
CONTEXT
- PLAN_PATH: <actual path of the plan file that was just written>
- PROJECT_PATH: <project root path, or "N/A" if not in a project>
```

Tell the user: "Plan written to [path]. Dispatching review agent now."

Then dispatch a subagent using the Agent tool:
- Agent name: `plan-document-reviewer`
- description: "Review plan document"
- prompt: the CONTEXT block above
- run_in_background: false — the next step reads this agent's result in the
  same turn. A background call returns at once, before its result exists.

The subagent executes the entire review (all four angles, in order) within
its own context and returns the summary. No state file is written by the
orchestrator.

### Step 2: Render the result table (Schema E) and present the summary

When the subagent returns, render the result table verbatim from the agent's
output — Schema E:

| Angle | Status     | Changes       | Commit  |
|-------|------------|---------------|---------|
| 1     | PASSED     | —             | —       |
| 2     | FIXED (n)  | section X, Y  | def5678 |
| 3     | NOTED      | open question | ghi9012 |
| 4     | PASSED     | —             | —       |

Below the table, present:
- The Changes prose (per FIXED / NOTED row: what changed, why, commit hash).
- Any unresolved issues that could not be fixed.
- Any concerns noted in Open Questions.
