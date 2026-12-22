---
name: generate-brief
description: >
  Structured discovery conversation that produces a requirement brief
  (需求摘要). Use when the idea is too vague to plan directly, when you need
  to think through an idea before committing, or when you need a shareable
  document before planning. Not for creating plans — use generate-plan instead.
  Trigger on: "help me think through this", "brief this idea", "I have a rough
  idea", "我想理清楚思路", "先讨论一下", "写个需求摘要", "帮我想想",
  "brain dump", or invokes /kenspc-brief directly.
version: 3.0.0
argument-hint: <rough idea or topic>
---

# Generate Requirement Brief

Run a structured discovery conversation around a rough idea, then produce a
shareable requirement brief. Two phases: Discover, Produce Brief. No review
phase — the brief is a discovery artifact, not a verifiable spec. Review
happens downstream when generate-plan turns the brief into a plan.

## Trigger Phrases

Use this skill when the user explicitly asks to **think through an idea** or
**produce a requirement brief**, using phrases like: "help me think through
this", "brief this idea", "I have a rough idea", "let's discuss before planning",
"brain dump", "write a requirement brief", "我想理清楚思路", "先讨论一下",
"写个需求摘要", "帮我想想", "理一理这个需求",
or invokes `/kenspc-brief` directly.

Avoid triggering this skill when the user:

- Asks to create a plan → use generate-plan instead.
- Asks to break down tasks → use generate-task instead.
- Asks casually "how should we approach this?" / "我想想怎么做" — just discuss
  directly without invoking a skill.
- Gives clear, structured requirements (acceptance criteria, scope already
  defined) → use generate-plan directly; a brief would be redundant.
- Asks for a quick opinion on architecture or design choices.

## Quality bar

A useful brief surfaces the user's true goal, the failure modes they would
not articulate without prompting, and the hard part where most judgment is
needed. A transcription of what the user said is not a brief.

## Prerequisites

None. The skill works with no project context (pure idea) or with a project
directory (uses the project's instruction files and config to inform Hidden
Context). The project's instruction files are its CLAUDE.md and AGENTS.md
files — at the root, in `.claude/`, or in a subdirectory — and the files a
CLAUDE.md imports with `@`, whether or not Claude Code loaded them in this
session.

## Arguments

$ARGUMENTS format: ROUGH_IDEA

- ROUGH_IDEA: free-text description of the idea, problem, or topic to think
  through. Can be a single sentence ("我想加个通知系统"), a paragraph, or
  even a single noun phrase ("notification system").

If no arguments are provided, ask the user what idea they want to think through.
In a session that cannot ask (a system reminder to work without stopping), the
run ends: its last message says the idea is missing.

## Phase 1: Discover

### Discovery Mode Detection

Read system-reminders at session start. If any reminder text contains
directives like "work without stopping" / "skip clarifying questions" /
"proceed without checking", interactive Discovery cannot run. Three modes
apply, distinguished by both input clarity and reminder pressure:

| Mode | Trigger | Behavior |
|---|---|---|
| `full` | Default; no reminder conflict; Level 2+ input | Normal discussion at the framework's depth for the input's level (Level 2: 3-5 rounds; Level 3: no round limit) |
| `rapid-direct` | Level 1 input clarity per discovery-framework.md, regardless of reminder | Compress to 1-2 rounds; brief states `Discovery Mode: rapid-direct` |
| `rapid-inferred (reminder-driven)` | Reminder forces no-question mode AND input is Level 2+ (would normally need discussion) | Skip discussion; brief states `Discovery Mode: rapid-inferred (reminder-driven)`; all non-direct-from-ROUGH_IDEA fields tagged `[Inferred from project context: ...]` or `[Inferred from prior session: ...]` |

Key distinction: `rapid-direct` is a legitimate fast-track of
Level 1 input, not a degraded output. `rapid-inferred (reminder-driven)`
is a degraded output and should be visually distinguishable in the brief.

In all modes, brief output includes a `Discovery Mode:` field in the
Discovery Notes section. This is the artifact-level contract — closure
phrasing alone is insufficient; the field's presence is the anchor.

**Goal**: understand the user's true need through structured conversation.

**Inputs**: ROUGH_IDEA from $ARGUMENTS, optional project context (the
project's instruction files, config files), the discovery framework at
`${CLAUDE_PLUGIN_ROOT}/shared/discovery-framework.md`.

**DONE when** either:
- The user explicitly signals readiness ("OK", "够了", "let's write the brief",
  "可以了", "go ahead", "write it"); or
- Outcome, Failure Modes, and The Hard Part are sufficiently clear and no
  remaining dimension has an obvious gap. Proactively suggest moving forward,
  but the user can always continue.

**Constraints**:
- No drafts, outlines, or templates during Discovery — drafts anchor the
  conversation prematurely.
- Read project context (the project's instruction files, README.md, config
  files, directory listing) silently before asking questions when in a
  project directory.
- Read `${CLAUDE_PLUGIN_ROOT}/shared/discovery-framework.md` and use its five
  dimensions, four input clarity levels, conversation rules, and exit
  conditions as the structural guide.
- Follow the user's instructions on reply language; without one, match the
  user's language. Why: a user who has said which language to reply in has
  already decided; the language they write in stands in only when they have
  not.
- One question at a time; build on what the user said.
- When the user is uncertain, recommend an option with brief pros/cons rather
  than just laying choices out.
- Apply the framework's Level 4 handling for too-broad scope: stop, suggest
  decomposition, ask which module to brief first.
- A question the conversation cannot settle is noted for Open Questions and
  not argued further. One an experiment would settle is marked
  `needs prototype`, with what would settle it asked of the user. In a
  session that cannot ask (a system reminder to work without stopping),
  whatever the Discovery Mode, what would settle it is inferred and tagged
  as `rapid-inferred (reminder-driven)` tags every inferred field. Why:
  rounds spent on a question talk cannot settle are taken from the
  dimensions it can, and the entry keeps the question in front of the plan
  instead of losing it in the transcript; `rapid-direct` still asks its one
  or two rounds under such a reminder, and this question would wait there
  for an answer nobody gives.

## Phase 2: Produce Brief

**Goal**: write the requirement brief at the right path with the right
structure, then point the user to the next step.

**Inputs**: Discovery transcript and decisions from Phase 1; project's
documentation conventions (the project's instruction files or `docs/briefs/`
default).

**DONE when**:
- The brief is saved at the chosen path and reflects what was actually
  discussed (no invented dimensions).
- The user is told the path and shown the next-step suggestion
  (`/kenspc-plan [path]`, preceded by `/kenspc-prototype <path> <n>` for
  each `needs prototype` entry — see Next-step suggestion).

**Output path resolution** (priority order):
1. A brief or documentation directory the project's instruction files specify.
2. `docs/briefs/` (create if missing).
3. Ask the user where to save and what to name the file. In a session that
   cannot ask (a system reminder to work without stopping), the run ends
   with the brief in its last message, naming why neither location could
   be used.

**Filename**: kebab-case derived from the brief's title. Examples:
"users miss assignments" → `assignment-notifications.md`,
"new pricing tier for SMB" → `smb-pricing-tier.md`. The `-brief` suffix is
optional; drop it unless the directory contains other document types that
could collide.

**Conflict check**: if a file already exists at the target path, ask the
user: overwrite, create alongside (with a suffix), or cancel. In a session
that cannot ask (a system reminder to work without stopping), create the
file alongside with the first numeric suffix for which no file exists
(`<name>-2.md`, then `<name>-3.md`, …) and say so in the final message.

### Brief template

Skip sections that genuinely don't apply, but add a brief note explaining
why (e.g., "Hidden Context: none — open-source project, no organizational
factors"). Open Questions is the exception: it is always present, with the
body `none` when nothing is open.

```markdown
# Requirement Brief: [Title]

## Outcome
[One sentence describing the true goal — not the task. What changes for users
or the team if this succeeds?]

## Scope
**In scope:** [What this work covers]
**Out of scope:** [What this work explicitly does not cover]
**Deferred:** [Things considered but pushed to a later iteration]

## Failure Modes
[What result would make the user say "no, that's wrong" even if technically
working. These become scope boundaries and risk items downstream.]

## The Hard Part
[Where the most judgment is needed + the preferred approach and why. If
multiple candidates were discussed, briefly note the rejected options and
why.]

## Constraints
[Technical (stack, performance, integrations), organizational (team capacity,
review processes), timeline (deadlines, dependencies on other work).]

## Context
[Hidden knowledge surfaced during Discovery: prior decisions, organizational
norms, historical attempts, team preferences. Skip if everything was already
in project files.]

## Open Questions
[Questions the discussion could not settle, numbered; `none` when nothing
is open. Each entry starts with its status:

1. `open` — <a question neither discussion nor a small experiment settles:
   a decision someone else makes, information nobody present has>
2. `needs prototype` — <a question a small experiment settles faster or
   more reliably than more discussion: feasibility, performance, how a
   library or an API behaves, how a UI reads>
   - Settled by: <the result that answers it — a measurement against a
     threshold, a behavior that does or does not occur, a rendering the
     user judges>]

## Discovery Notes
Discovery Mode: <full | rapid-direct | rapid-inferred (reminder-driven)>

[Key trade-off discussions and decisions from the conversation. Bullet form is
fine. This is the audit trail of *why* the brief looks the way it does. The
`Discovery Mode:` field above is the artifact-level contract aligned with the
Phase 1 Discovery Mode Detection sub-section — closure phrasing alone is
insufficient; the field's presence is the anchor.]
```

### Writing rules for the brief

- **Why**: the brief is the input to downstream planning. Specificity now
  prevents the plan from solving the wrong problem.
- Default language: follow the user's instructions on document language,
  standing or given during Discovery; without one, the language of the
  Discovery conversation. Why: a user can want replies in one language and
  documents in another, and a standing rule on document language is the
  same choice as asking for one here, made in advance.
- Be specific and concrete. "Improve performance" is not an Outcome; "API
  p95 under 200ms during checkout" is.
- Do not invent dimensions not actually discussed. If Stakes was inferred
  rather than asked, write what was inferred (e.g., "Inferred from context:
  internal tool, low blast radius if delayed").
- Do not include implementation steps or task lists — those belong in plans
  and task documents.
- Code blocks must specify the language.
- Open Questions is always present; its body is `none` when nothing is
  open. Why: a reader — and generate-plan — can then tell "nothing open"
  from "not considered".
- The `## Open Questions` heading, the status words `` `open` ``,
  `` `needs prototype` ``, and `` `answered` ``, and the labels
  `Settled by:`, `Answer:`, `Evidence:`, and `Prototype:`, stay exactly as
  written, in English, whatever the brief's language. Each entry starts
  with its status word in backticks, followed by ` — ` and the question;
  the labels are sub-bullets, in that order. Why: generate-plan finds the
  section by its heading and an unresolved entry by its status word, and
  the prototype skill rewrites that word when it settles the question; a
  translated heading or word breaks the chain without an error.
- `needs prototype` only for a question an experiment settles; a decision
  that belongs to a person is `open`. Why: an experiment cannot make a
  decision someone has to make, and generate-plan stops on every
  `needs prototype` entry.
- Every `needs prototype` entry has `Settled by:`, naming a result, not the
  steps to build the prototype. Why: the prototype's evidence is measured
  against it, and written before the prototype runs it cannot be bent to
  fit the result.
- generate-brief writes only `open` and `needs prototype`. The
  `/kenspc-prototype` skill rewrites an entry it settles, keeping the
  question and `Settled by:`:

  ```markdown
  3. `answered` — <question>
     - Settled by: <unchanged>
     - Answer: <the conclusion>
     - Evidence: <what was run, what it showed, and the case that could
       have shown the opposite>
     - Prototype: `<short hash>` — `<location>`, removed in the next commit; `git show <short hash>`
  ```

  An attempt that did not settle the question keeps `` `needs prototype` ``
  and adds `Evidence:` — with `Prototype:` when a prototype was committed —
  and no `Answer:`.

### Next-step suggestion

After writing the brief, tell the user the path the brief was saved to and
the next-step suggestion: "To create a plan from this brief:
`/kenspc-plan [path]`".

When the brief's Open Questions hold a `needs prototype` entry, the
suggestion names `/kenspc-prototype <path> <n>` for each such entry first —
`<path>` the brief's path, `<n>` the entry's number — and says that
`/kenspc-plan` will ask about them otherwise. Why: the suggestion is how the
user learns the next command, and generate-plan would raise the entry one
run later anyway.

**Constraint**: do not auto-trigger generate-plan, and do not invoke the
prototype skill either. The user decides whether to plan now, prototype a
question first, share the brief for discussion, or set it aside — the brief
is a discovery artifact, not a planning trigger.
