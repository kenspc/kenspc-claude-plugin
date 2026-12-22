# Changelog

> **Note on v1.x entries:** Entries for v1.0.0 through v1.5.0 were
> backfilled from git history on 2026-05-11. The original releases shipped
> without CHANGELOG documentation — the project was a single-maintainer
> dogfooding effort during the v1.x line, with version bumps recorded only
> in `plugin.json` and commit messages. The backfilled entries reconstruct
> Added/Changed/Removed scope from commit messages and `git diff`; for the
> authoritative source, see git log between commits `871c7e3` (initial,
> 2026-03-29) and `7328cec` (v1.5.0 docs, 2026-05-04).

## 4.15.1 — 2026-12-22

Prompt-text fixes from a 2026-12-22 audit of every skill, agent, command,
and shared file against the current model and the files' own agreement
with each other. No new agent, command, CONTEXT key, or `## Autopilot`
field, and every skill keeps `version: 3.0.0`.

Two of the changes were compared with 4.15.0 in headless runs of the agent
alone. regression-verifier, given a review whose fix was wrong or half done
while the test suite passed, failed row 5 in three runs of three and passed
it for a correct fix; the 4.15.0 text reported the same half-done fix under
row 1. plan-document-reviewer fixed all six errors planted in a plan, in two
runs of each version. The guide and task document reviewers were not run.

Release smoke: rows 6, 7, and 11, with the row-11 self-tests of both drivers.
Rows 6 and 11 pass; row 11 shows the autopilot's copy of its `SKILL.md`
made, byte for byte. Row 7 fails on the known issue below, and the
maintainer released with it. Reading the text again after a compaction was
not exercised, since no smoke run was compacted.

### Known issues

- **task-review may leave out progress lines.** The row 7 run printed
  neither `Reviewers returned — …` nor `code-fixer returned — …`, so the
  counts showed only in the final report, which was complete, as were the
  fixes. The smokes of 4.11.0 and 4.12.0 met missing or misformatted lines
  too. That this release did not cause it is a reading: it changed one
  sentence of the reason beside the rule, and task-implement, with the same
  change, printed all three lines in row 6.

### Changed

- **autopilot, task-review, and task-implement read their own text again
  after a compaction.** Claude Code keeps only the first 5,000 tokens of
  an invoked skill through a compaction, so the later phases' rules, the
  report templates, and the verdict rules left the conversation while the
  state file or the run directory stayed. The autopilot's Phase 0 now
  copies its `SKILL.md` to `_prompts/<batch>-skill.md` beside the scripts,
  and the main session reads from the copy, since a plugin-mode S3 may
  edit the shipped file; the two review skills read the shipped file.
  From Claude Code's documentation; no run was seen to fail this way.
- **generate-task's default for the files one task touches is about 5, not
  8.** The sizing table calls 5–8 files an L task and says to break it
  down, and the DONE criteria admit only XS, S, and M. The maintainer
  ruled the direction.
- **The autopilot preamble's resource rail names the specification beside
  the brief**: "No resource that neither the brief nor the specification
  names". A batch started from a spec has no brief, so read as written the
  rail allowed it no resource at all. The maintainer ruled the wording.
- **The plan, guide, and task document reviewers no longer re-read each
  section after fixing it.** The step named nothing to check; the next
  angle still reads the document with the fixes in it.
- **The reasons for the fixed English lines no longer name the release
  checklist.** task-review, task-implement, and the autopilot run in
  projects that have no such file. The lines themselves are unchanged, and
  the checklist finds them as before.

### Fixed

- **regression-verifier's Schema C has a place for a wrong fix.** Its table
  had no row for check 2, fix correctness, and row 5 read "No regressions
  in non-fix files" while check 4 reads the files the fixes touched; a
  verifier in the 4.15.0 batch reported an incomplete fix under row 5 and
  said it did not belong there. Row 5 now reads "Fixes correct, no
  regressions", holds checks 2 and 4, and an INCORRECTLY FIXED row fails
  it.
- **Five more questions say what a session that cannot ask does**:
  generate-plan, generate-brief, and diagnose-bug started with no
  arguments, generate-plan's requirement too broad for one plan, and
  diagnose-bug's rejected commit. Each ends the run with what is missing
  in its last message.
- **diagnose-bug takes the first free numeric suffix** when its document's
  path is taken, as the other skills do; it named only `<name>-2.md`, which
  may exist too.
- **task-implement's Closure Wording Boundary no longer offers a second
  closing line.** It listed `Proceeding to Phase 2.` beside the line Step 5
  requires word for word. The rule and its reason stay.
- **Notes to the plugin's maintainer are out of the CUSTOM_INSTRUCTIONS
  guidance** in task-review and task-implement, and init-project no longer
  states how many LSP plugins exist.

## 4.15.0 — 2026-10-30

The autopilot reads its acceptance commands more carefully, gains release
checks, and passes each worker its prompt on stdin; the worker rules gain
four sentences batches had asked for. An `Acceptance:` entry that opens
with a code span and has words after it was extracted as a description
with no warning in five batches, and two batches then stopped to ask how
to run one; the start now asks about such an entry, and S4 runs a
description as its text describes. A `Release checks:` field holds checks
S6 runs after its last commit. A `Zero diff:` path written with a leading
`!` is left out of the comparison. A prompt passed as an argument showed
in `ps` and `pgrep -f`, whose patterns then matched the workers; it now
arrives on stdin. The rails hook denied redirections after
`cd <literal> && …` in four batches, reading the relative target against
the call's working directory; it now follows a literal `cd`. Roadmap
items 42, 46, 48, and 49.

The release smoke was the batch's acceptance run, cases A1–A5
(`docs/dry-runs/autopilot-acceptance-and-worker-rules-acceptance.md`): the
guards and both drivers' self-tests, a nested batch that stopped on a
span-led entry, one that ran a description case and a release check, the
process list holding no prompt text, and the rails hook live. Only the
plan's clarifications changed after it, so no separate smoke row was run.

### Added

- autopilot: a `Release checks:` field of the `## Autopilot` section, in
  `Acceptance:`'s grammar, each check one code span. The main session
  extracts it at the start, in either mode, into
  `_prompts/<batch>-release-cmds/` (a description there is the settings
  stop); both S6 blocks extract it again after the last commit, compare
  the files, run each check from the repository root, and reply with each
  exit code. The user report lists each check with its exit code, or
  `not run — <why>` when no S6 ran or S6 returned no check results, names
  a failed one in its first lines, and no S5 runs for it.
- autopilot: `extract-acceptance.sh <spec> <out dir> [<field>]` takes
  `Acceptance` (the default) or `Release checks` as its third argument,
  and prints a second line, `span-led: none` or `span-led: <nn>, …`, naming
  each case whose text opens with a code span. Exit codes are unchanged:
  an exit other than 0 stops every caller, and a span-led entry is a
  question, not a malformed field.
- autopilot: Phase 0 asks about a span-led `Acceptance:` entry before any
  worker launches (in brief entry, before S2; only S1 has run) — stop to
  fix the spec, or run the entries as description cases, recorded in the
  state file. A session that cannot ask stops before the first launch (in
  brief entry, before S2), naming each entry and the words after its
  span. The stops stated at their own steps count eight.
- autopilot: a `Zero diff:` path written with a leading `!` is an
  exclusion. `zero-diff.sh` passes each path as `:(literal)<path>` and
  each exclusion as `:(exclude,literal)<path>` (git 1.9 or later), prints
  `compared: <n> paths, <m> excluded`, and refuses a list of exclusions
  only and a bare `!` (exit 2). The zero-diff check holds both counts to the field's.
  `check-autopilot-scripts.sh` gains fixtures for the extractor's field
  argument and `span-led:` line and for the exclusions, and four self-test
  mutants (fifteen in all).
- autopilot: "Writing a check", three rules after the label table: a
  command is one code span alone before ` — PASS: `; a check over the
  batch's added lines excludes `docs/plans/` and `docs/tasks/`; a check
  finds a commit by its subject, never by its position.

### Changed

- autopilot: S4 runs a `<nn>.case` as its text describes, in the
  acceptance session, and replies with each command run for it and PASS or
  FAIL against its criterion; `<shell> <file>` is the form for a
  `<nn>.cmd` or `<nn>.corrected.cmd` only.
- autopilot: `run.sh` and `run.ps1` pass the prompt on the worker's stdin,
  the prompt file byte for byte, and in no argument; a relative prompt
  path is resolved before the change to `<cwd>`. `run.ps1`'s inner command
  reads the file's bytes and pipes them to the worker, and the script now
  requires PowerShell 7.4 (`#Requires -Version 7.4`), since piping raw
  bytes to a native program is standard only from 7.4 and
  `Start-Process -RedirectStandardInput` adds a line end to the file. Each
  driver's self-test gains a case whose stub records its stdin and argv,
  on a launch given a relative prompt path and on a resume.
- autopilot preamble: a question's first line carries the worker's own
  tag, filled in at the launch, never a topic label, and the answer
  repeats the tag of the question's first line as written; a package the
  lockfile or the spec names, or a tool or browser build the work needs,
  is asked for and fetched by the main session, checked against the
  registry's integrity hash and answered with a path in the workspace,
  while a package neither names stays a new dependency; the rails written
  into a subagent prompt are the full text, a summary with a path not
  meeting the rule; S4w names each screenshot `<batch>-walk-…` and moves it
  by its exact name, never by a glob.
- generate-plan: the Autopilot element's pre-print check counts four
  things: every `Acceptance:` and `Release checks:` sub-bullet holds
  ` — PASS: `, and a sub-bullet opening with a code span has nothing
  between the span and ` — PASS: `.

### Fixed

- The autopilot worker rails hook resolves a redirection's relative target
  against the directory a top-level `cd <literal path>` moved it to: one
  joined by `&&` with no `||` before it in its list, for the commands
  joined to it by `&&`, a subshell among them included, or one alone in
  its list and joined by `;` or a line end when its target is an existing
  directory. The end of the list and a later `||` put the directory back
  where it was before the list, and a `cd` after a `||` or past the first
  200 of a call moves nothing. A
  `cd` it cannot read as one literal path leaves the directory unknown and
  the target unjudged; a `cd` inside a subshell, in any element of a
  pipeline, before a lone `&`, or in the body of a compound command or a
  function moves nothing, and a `cd` reached through `builtin cd`,
  `command cd`, or `VAR=x cd` is not tracked. `check-autopilot-rails-hook.sh`
  gains the cd fixtures and a tenth hook-copy mutant, the cd tracking
  removed, which must turn each fixture the reading changes red.

## 4.14.1 — 2026-10-26

The skills that talk with the user no longer fix the reply language to the
language the user writes in: the user's own instructions on reply language
decide, and the language of the user's message stands in only without one.
A user whose instruction files say to reply in one language whatever they
write in met skill text that said to match the user's language, with a
per-language example, a more specific rule that may outweigh theirs.
That it does was suspected, not measured; the neutral rule is right either
way. The brief and diagnose-bug's documents likewise follow the user's
instructions on document language before the conversation's language, since
a user can want replies in one language and documents in another. Rules
that keep a line, a heading, or a file in English whatever the conversation
language are unchanged. The release also stops the retro scripts writing a
bytecode cache into the plugin's own directory, which had made the release
pre-flight fail on its second run.

No smoke row was run: only rule text in skill bodies and the retro scripts
changed, no frontmatter, and the plugin loader's validation passed. The
pre-flight ran twice in a row before the release edits and once after them.

### Changed

- `shared/discovery-framework.md` Step 3, generate-brief's Phase 1 rules,
  diagnose-bug's Phase 1, and prototype's Writing rules: the reply language
  follows the user's instructions on reply language, and without one
  matches the user's language. The per-language examples are gone.
- generate-brief's Writing rules for the brief and diagnose-bug's Writing
  rules for the document: the document language follows the user's
  instructions on document language, standing or given during the
  conversation, and without one is the conversation's language.
- init-project's § Language: the first message names the language the
  user's instructions set for replies, or without one the language of the
  user's message or the DESCRIPTION. The README's Project setup says the
  same.
- autopilot's Writing rules: the user report and the conversation follow
  the user's instructions on reply language; the main-session rulings list
  under the user report is in the user report's language.

### Fixed

- retro's scripts load each other by path, and each load wrote a
  `__pycache__` beside them, inside the plugin's own directory — in an
  installed copy on every retro run, and in this repository on every run of
  `check-retro-scripts.sh`, after which `check-instruction-files.sh`, which
  reads every file under the plugin, failed on the bytecode. The release
  pre-flight therefore failed whenever it ran a second time. The four
  loaders set `sys.dont_write_bytecode` before loading, the guard's own
  load of `rank.py` runs `python3 -B`, and `check-retro-scripts.sh` fails
  when a `__pycache__` is left beside the scripts, with a self-test mutant
  that turns the switch off in `map_runs.py`.

## 4.14.0 — 2026-10-21

A retrospective skill, `retro`, started only by `/kenspc-retro`. It looks
back over a window of finished batches, measures where the review findings
and the session time went, ranks the problems that recurred across batches,
has each proposed change verified against the raw records before the user
sees it, applies the ones the user adopts, and commits a record the next
retro starts from. It replaces a retro done by hand in October 2026, whose
one-off shell parsing of the review tables, with escaped pipes in their
cells, went wrong, and two of whose premises held only until the raw records
were read again. The stability of classifying findings in separate slices was checked
again at the shipped slice size, 120 rows: two runs over dayaku-crm's 20 most
recent batches shared 4 of their top five kinds, with row overlaps of 81–91%
(`docs/dry-runs/retro-stability.md`). An end-to-end run on a dayaku-crm
clone adopted one proposal, rejected three, and a second run printed the
adopted item's measure then and now and did not repeat the rejected ones
(`docs/dry-runs/retro-acceptance.md`). The two manifests' descriptions and
the root README name the retro skill; `plugin.json` and the root README
count thirteen subagents.
Release-checklist row 1 counts eleven commands, a new row 13 runs
`/kenspc-retro last 3` headless on a dayaku-crm clone as a session that
cannot ask, the end-to-end row becomes 14, and the rails-hook row 15.
The release smoke was row 13, run on the release tree after the review's
fixes (about USD 1.9): no question was asked, the record held every
section with `none` under Adopted, Rejected, and Pending, the clone gained
only the record in one commit, and the real checkout was unchanged. No
proposal met the bar in that window, since the three recurring kinds were
already answered by rules the project added the day after it, so the
cannot-ask path that records proposals as `pending` was not exercised.

### Added

- `skills/retro/SKILL.md`: the retro skill, `disable-model-invocation: true`,
  the first skill the model does not invoke. Six phases: locate (the run's
  working directory `.kenspc/retros/<YYYYMMDD-HHMMSS>/`, made sure to be
  git-ignored with the `canonical:run-dir` block's ignore check; the newest
  record under `docs/retros/`; the window, by default `since` that record's
  last run timestamp or `last 20`; the workspace, by default
  `~/Projects/_smoke/`), extract (the scripts, and the window question
  after the mapping), classify (one `derive` dispatch on a first retro, one
  `classify` dispatch per slice), rank and draft (at most five proposals,
  each for the largest cause group of its item that spans two batches),
  verify (one verifier per proposal), and decide, apply, record (one
  question per proposal; one commit per adopted project-file change after
  the project's check commands; the record committed last). It holds the
  record grammar, written once; the next retro reads its Window line, its
  Kinds table, each adopted item's Measure line, and each rejected item's
  Batches line, so it prints each adopted measure then and now and skips a
  rejected item unless its share of the window's batches grew and it is in
  at least two batches. Measures are per batch (a kind's cost per window
  batch, a time item's minutes per measured batch) and a Batches line reads
  `<n> of <m>`, because the default window holds only the batches since the
  last record and a whole-window number would fall with the window alone.
  `rank.md`'s Label check also lists labels `kinds.tsv` does not hold, whose
  slices are classified again. Each stop states what a
  session that cannot ask does: the default window; every proposal
  `pending`, no project file changed; a rejected record commit left
  uncommitted.
- `commands/kenspc-retro.md`: `/kenspc-retro [last <n> | since <date> | all] [Workspace: <dir>]`.
- `agents/retro-classifier.md` (INTERNAL): derives 15–30 kinds of recurring
  problem plus `other` from a sample, each with a definition that settles
  its border with another kind, or labels one slice of findings against
  them. It reads only its input and the kinds and writes only its output,
  since separately classified slices rank the same top kinds only while no
  dispatch sees another's labels.
- `agents/retro-verifier.md` (INTERNAL): re-reads the raw records behind
  one proposal — the run directories, `rulings.md`, the workspace's logs —
  recounts its counts, tests its cause, checks whether two cited batches
  are one piece of work, and cuts its expected effect to the ceiling the
  window's numbers allow; returns HOLDS, ADJUSTED, or FAILS, and writes
  nothing.
- `skills/retro/scripts/`, python3 3.9 or newer, standard library only, run
  with `python3 -I`: `extract_findings.py` (every Schema B row of the
  repository's and its worktrees' runs, joined to its angle row, split on
  unescaped pipes outside code spans, recounted against each stats line),
  `map_runs.py` (each run's batch and role from the session whose time
  window holds it and whose json or transcript names it, else `manual`;
  the window), `measure_time.py` (role wall minutes from the timeline to
  `.exit`, never `duration_ms`; the S3/S3b subagent split as the union of
  transcript spans cut to the session windows, so a usage-limit pause is
  not counted), `state_notes.py`, `slice_findings.py`, `rank.py`, and
  `show_rows.py`.
- `scripts/check-retro-scripts.sh`: runs the seven scripts on the fixtures
  under `scripts/fixtures/retro/` and diffs each output against its expected
  file; its `--self-test` turns it red with two mutants (a plain split on
  `|`, and the span union replaced with a sum) and checks that it exits 2
  with no `python3` on the PATH. `check-all.sh` now runs 17 guards and 16
  self-tests.

## 4.13.0 — 2026-10-21

The three reports read before a batch leaves — task-implement's final report
(Schema G), task-review's (Schema F), and the autopilot's final message —
gain a `Merge danger` section: which changes cannot be undone in one step,
and how far a failure would reach, each claim with the `file:line` it rests
on. Risk was judged earlier in the chain — a plan's Risks and Mitigations,
task-implementer's AUTONOMY BOUNDARIES, the autopilot's note on risky
batches — and no final report carried it. The format follows the Merge
Danger section of Matt Pocock's `pr` skill (one-way and two-way doors, and
blast radius), recast as three questions a reader who does not read the
code can answer from.

The release smoke ran release-checklist rows 5, 6, 7, and 11 headless with
the new text loaded through `--plugin-dir`, about USD 13.5
(`docs/dry-runs/merge-danger-smoke.md`): a migration that drops a column was
reported `one-way` with its migration, removed export, and plan-risk lines
as evidence, and the autopilot's four places carried the same counts. Row
11's exception for the main session's removal of its own temp entries asked
the user report to name the removed entry, which the autopilot skill does
not ask; the checklist now asks what the skill asks.

### Added

- `skills/task-review/SKILL.md`, Step 8: the `canonical:merge-danger` block,
  which defines the section — its inputs (the run's range, the deployment
  document the project's instruction files name or `docs/deployment.md`,
  and the plan's `## Risks` section); eight signals with fixed English
  names, `schema`, `removal`, `contract`, `config`, `dependency`,
  `outside-write`, `deploy-doc`, and `plan-risk`, split into path signals
  and content signals; the reading order (`git diff --name-status`, then
  `git diff -U0` file by file, and an `unclear` row for any file not read);
  the labels `two-way`, `one-way`, and `unclear`, with the one-step
  definition; one row per change, with three plain-language answers and an
  `Evidence:` line of signals and `file:line`s; a last catch-all `two-way`
  row with each signal's count; a header naming the range, the deployment
  document, the plan, and the counts; the empty-range line; and that the
  section is not a gate. The block is skill-neutral, with a rendered
  example. Schema F gains `## Merge danger` between `## Verdict` and
  `## Next steps`. Outside the block, the range: a "task" run reads from the
  oldest commit that added the task document after the newest commit that
  deleted it, that commit included, to HEAD, so a batch that reuses the path
  of a task document an earlier batch shipped and deleted starts at its own
  commit; when no commit added the document, or in a shallow clone, the
  header says the range was not determined and one `unclear` row stands
  alone, with no catch-all row; and the plan from the task document's
  `Related plan:` line; a "changes" run reads the change set to HEAD with
  the fix commits (`Mode: commits`) or its base against the working tree,
  untracked files included (`Mode: uncommitted`), with no plan, and paths
  in CUSTOM_INSTRUCTIONS do not narrow it.
- `skills/task-implement/SKILL.md`, Step 4: the same block, byte for byte;
  Schema G gains `## Merge danger` between `## Verdict` and `## Next steps`,
  rendered under every verdict, BLOCKED included; the range and plan follow
  task-review's "task" run rule.
- `skills/autopilot/SKILL.md`, Phase 4: the same block, after a
  `**Merge danger.**` paragraph — once the temp entries are removed and
  before the reports, the main session builds the section over
  `<baseline sha>..<last sha>`, with the spec read by `git show` as the plan
  and the deployment document read at the last sha, and writes it to
  `_logs/<batch>-merge-danger.md` and the state file's new
  `merge danger: <n> one-way, <u> unclear, <m> two-way — <path>` line, from
  which both reports are built. The spec and brief the release commit
  removes count in the catch-all row, not as removals. The User report
  gains a `### Merge danger` subsection after the rulings list, outside its
  one-page limit; the reviewer report gains `- Merge danger:` after
  `- Files changed:`; and when `<n>` + `<u>` is above zero, the closing
  sentence that leaves the tag, push, and release to the user says how
  many changes cannot be undone or are unclear (Phase 4, § Exit, and the
  gates table's final-gate row) — a statement, not a question.
- `scripts/check-merge-danger-canonical.sh`: holds the block byte-identical
  in the three skills, checks the anchors `one-way`, `two-way`, `unclear`,
  `Evidence:`, `not found`, and `none named` inside it, and checks
  placement inside the fenced templates only — `## Merge danger` between
  `## Verdict` and `## Next steps` in Schema F and Schema G, and a
  `- Merge danger:` line in the reviewer report. Its `--self-test` runs
  five mutations — a word changed in each copy in turn, an anchor replaced
  in all three, the heading moved after `## Next steps` in each Schema
  template in turn, the reviewer-report field removed, and the heading
  moved above `## Verdict` — and asserts each fails its own check
  alone. The release checklist's counts move to `guards run: 16` and
  `self-tests run: 15`.

### Changed

- `skills/generate-task/SKILL.md`, Phase 2: the task document's
  `## Context` carries ``Related plan: `<plan path>` ``, the path relative
  to the repository root, and the label joins the anchors that stay in
  English whatever the document's language, since the review skills find
  the plan by it. `scripts/check-doc-sync-anchors.sh` gains a
  `Related plan:` anchor group over generate-task, the task-document
  example, task-review, and task-implement, with a self-test mutation.
- `agents/code-fixer.md`: a Doc-sync document's batch passage starts at the
  oldest commit that added the task document after the newest commit that
  deleted it, not at the oldest commit that ever added it. A batch that
  reused the path of a task document an earlier batch had shipped and
  deleted took that earlier batch's lines as its own. In a linear history
  this is the newest commit that added the document, so a task document
  deleted and added again within one batch now gives the shorter passage
  4.12.1's oldest-add lookup was meant to avoid; that case needs a manual
  `git rm`, while a reused path follows from every release removing its
  task documents.

## 4.12.1 — 2026-10-20

code-fixer now checks the claims a batch's note makes about the batch as a
whole after each fix. A read-back of one product's batches, 29 Sep to 19 Oct
2026, traced the 44 second-review findings of a stale decision-record
sentence: 18 were made false by a first-review code-fixer commit made after
the Doc-sync task, in 14 batches, and in every one the document was on the
Doc-sync task's list, the task was DONE, and code-fixer's reply carried its
`Doc-sync documents:` line. Nine of the 18 were claims about the batch as a
whole — that its code was the reference build's byte for byte, how many tests
ran, what a test held, what was measured — which name no changed file, so
the rule's search for sections naming the changed code never reached them.
The other 26 were false when written or came from second-review fixes,
where the rule does not apply. The read-back is kept outside the
repository, at `~/Projects/_smoke/_analysis/review-time-20261019/`.

Three of those first reviews were replayed with the new text, each a
headless code-fixer dispatch on a clone at the review's starting commit with
the original reports and rulings. In all three code-fixer found the batch
passages by the task document's commit. In participant-import-portal it
corrected the note's byte-for-byte claim in the fix's own commit, where the
original run had replied `none affected by the fixes`. In api-upkeep and
api-fixes, where a fix that changed only tests had grown a set of tests the
note counts, it read the sentence and left it, since the note defines
"Measured" as run on the reference build, so the two second-review findings
were readings of the count as the branch's. Not fixed: a sentence that names
the changed code and that the fix made false — "the page holds the file it
names" — was left as it was in the replay as in the original run (the
roadmap's item on Doc-sync corrections the fix's own sections miss).

The three replays, each loading the plugin with `--plugin-dir`, served as
the release smoke, since only code-fixer's text changed; no smoke row was
run apart from them. They ran before the last change, which only made the
command that finds the task document's commit take the oldest one
(`--reverse … | head -n 1`); each replay's task document had been added
once, so the old and the new command name the same commit there.

### Changed

- `agents/code-fixer.md`, PREREQUISITES item 2 and FIXING RULES: in a "task"
  run whose Doc-sync task is DONE, code-fixer finds each listed document's
  batch passage — the lines added to it since the commit that added the task
  document — and after each fix reads it whatever it names, besides the
  sections naming the changed code; a fix that changes only tests is
  included. What it may change is unchanged: only a sentence the fix made
  false, in the fix's own commit.
- `scripts/check-doc-sync-anchors.sh`: the `Doc-sync` group lists
  `agents/code-fixer.md`, which finds the task by its `### Task N: Doc-sync`
  heading; twelve files, where it had eleven (the roadmap's item on Doc-sync
  follow-ups).
- `README.md`: the Documentation path paragraph says code-fixer also checks
  the batch's own note.

## 4.12.0 — 2026-10-20

code-fixer spends less of its time on checks, and task-review's progress
lines and final report now render as task-implement's do. A read-back of 99 code-fixer
dispatches in one product's batches, 29 Sep to 19 Oct 2026, charged each
tool call its duration plus the model time before it: checks of one kind or
another took about half of code-fixer's time — mutation checks 15.5%,
build, test, and lint 13%, waits on checks running in the background 9%,
Acceptance re-runs 3%, and the scripts written to run them 4% — while
reading the five reports took 1% and the edits about 9%. The mutation checks
and Acceptance sweeps came from two places: rulings that asked for them (30
and 41 of 68 `rulings.md` files) and code-fixer's own choice, with no
ruling asking. The per-fix whole suites came from a rule that named no
breadth. The read-back is kept outside the repository, at
`~/Projects/_smoke/_analysis/review-time-20261019/followup/fixer-trims/`
(its README, with the scripts and four hand readings of eight dispatches).
Whether the changes cut the time is measured after the next code-fixer
dispatches (the roadmap's item on the code-fixer trims).

The release smoke ran the two rows these changes touch, with
`--plugin-dir` on throwaway seeds, recorded in
`docs/dry-runs/code-fixer-trims-smoke.md`; the other rows did not run.
- Row 7 (`/kenspc-task-review`, a JavaScript seed with vitest) first ran
  twice for the plan's own checks of code-fixer, which passed. Both runs
  failed row 7 itself on the orchestrator's progress lines and its report's
  log paths, fixed under Fixed below; the third run passed. The test
  reviewer's mutation baseline, run in one vitest call with its mutants
  rather than before them, was counted as passing by the maintainer (the
  roadmap's item on run-directory sub-check 6).
- Row 11 (`/kenspc-autopilot`, a headless `repo`-mode batch with sonnet
  workers at effort low, both drivers' self-tests and red cases, the task
  document and preamble cases) ran once and passed.
- Not exercised: row 6, since task-implement did not change and code-fixer
  ran under row 7; the new ruling paragraph's main case, since row 11's
  seed is `Acceptance: none`; a fix past the mutation cap.

### Changed

- `agents/code-fixer.md`, PROCESSING APPROACH: after each fix, the checks
  cover the code it touched — the build or type check, lint on the changed
  files, and the test files that exercise the changed code — with the whole
  test or lint command only where the runner or linter takes no file
  arguments. The rule had said "Run build/test/lint after each fix" with no
  breadth and no reason, and one run wrapped lint, the type check, and the
  whole suite into a script it ran before each of its 18 commits. The rule
  now carries its reason: a broken fix found at once is withdrawn alone.
- `agents/code-fixer.md`, PROCESSING APPROACH and DONE CRITERIA: the final
  run after the last fix stays whole, as the project configures it, narrowed
  only to leave out `.kenspc/`; a command it repeats on the same tree — a run
  of related tests just before it, an Acceptance command running the same
  suite — is not run again, and one a ruling asks for is left out only when
  the final run ran that same command line. Two runs repeated the final
  suite on the same tree, about five minutes in one. The RUN_DIR paragraph's
  narrowing sentence and the scratch-pollution note now name the final run,
  since "the narrowed command you used to verify your fixes" no longer says
  which command once the per-fix checks are narrowed by design.
- `agents/code-fixer.md`, PROCESSING APPROACH and the PER-ISSUE OUTPUT
  CONTRACT: a fix for a finding that reports a surviving mutant is proved by
  running that mutant, its definition taken from the reviewer's rig and
  applied to a copy at the fix's commit in code-fixer's own scratch; checks a
  ruling asks for run as it says; beyond those, code-fixer makes at most
  three mutation checks of its own per dispatch, task-implementer's cap, and
  a test left unchecked past it reads `FIXED — not mutation-checked`, a
  suffix the counts ignore; a mutant already run in the dispatch is not run
  again unless its code changed. A second fix round, a new dispatch, gets
  its own three (maintainer's ruling). The file had said how to run a
  mutation check but not when, with no cap: one run swept 33 mutants again
  at the end, each already killed during the fixes.
- `skills/autopilot/SKILL.md`, § How the main session rules: a new paragraph,
  A ruling on a review's findings. A FIX entry names the change and at most
  the checks of the code it touches; in S3's review, S3b, and Phase 2's
  narrowed reviews it leaves batch-wide Acceptance and mutation sweeps to S4,
  which runs every case after Phase 2's last fix, and to
  regression-verifier. A locked point that every Acceptance command passes
  after the fixes is met by S4's run. A Phase 3 narrowed review, followed only
  by an `-s4b` run of the failed case, and any review under
  `Acceptance: none` rule as before. code-fixer carries out a FIX ruling's
  text as written, so the cut belongs where the ruling is written.
- `README.md`: the Run directory bullet on code-fixer's `Final checks:` line
  and the Autopilot paragraph on rulings in a review describe the above.

### Fixed

- `skills/task-review/SKILL.md`: the `… returned —` progress lines are
  plain text, each printed as soon as its agent has returned and been
  checked, and the final report renders code-fixer's reply and Schema C in
  full, every log path kept. The release smoke's two `/kenspc-task-review`
  runs printed the code-fixer and regression-verifier lines inside
  backticks, one printed no `Reviewers returned` line, and their reports
  dropped log paths the agents had given. 4.11.0 fixed the same in
  task-implement only.

## 4.11.0 — 2026-10-20

The autopilot's standalone review (S3b) now runs on a condition by
default in `repo` mode. A read-back of 42 `repo`-mode batches of one
product, all run with `Standalone review: on`, found that `auto` would
have skipped S3b in 20 of them, about 45% of all S3b wall time, and that
the standalone reviews of those 20 reported no HIGH finding; every HIGH
they reported fell in a batch `auto` still sends to S3b. The trial the
roadmap had planned before the change is replaced by a check after it
(the roadmap's item on S3b on a condition in repo mode).

task-implementer now writes to the bar the review checks. A read-back of
1005 review findings from 96 reviews of the same product found 472 (47%)
that name a branch, guard, limit, or planned rule no test held: removed or
changed, the suite stayed green. They were 430 of the 716 rows code-fixer
fixed, and 40 of 44 reviews of freshly implemented tasks reported at least
one. The implementer had been told to test "the error paths", but not that
the test reviewer removes each piece to see a test fail, nor eleven other
checks the five reviewers name. The read-back is kept outside
the repository, at `~/Projects/_smoke/_analysis/review-time-20261019/`
(its README, then `followup/README.md`). Whether the change cuts those
gaps is measured after the next dayaku-crm batches (the roadmap's item on
the review bar's effect).

The release smoke ran the two rows these changes touch, with
`--plugin-dir` on throwaway seeds; the other rows did not run. Row 6
(`/kenspc-task-implement`, a TypeScript seed with vitest) failed three
times — on the final report's rendering, on the dispatch lines, and on an
implementer that skipped the review bar — each fixed under Fixed and
Changed below and run again, and passed on the fourth run, which also
exercised a fix that updated a Doc-sync document and the `HAS ISSUES`
line; the task document with no TODO task ran apart. Row 11
(`/kenspc-autopilot`, a headless `repo`-mode batch with sonnet workers at
effort low, both drivers' self-tests and red cases) ran once and passed
once the checklist's transcript check let through the main session's
prescribed removal of its own temp entries. Not exercised: the
`repo`-mode `auto` default itself, since row 11 writes
`Standalone review: on` to keep S3b among its workers; a run with a task
forced BLOCKED; a CRLF `.gitignore`.

### Added

- `shared/review-bar.md`: the five review-angle agents' REVIEW CHECKLISTs,
  each between `canonical:review-bar:<angle>` markers and word for word the
  agent's own, each followed by an `At write time` list for the implementer
  (for example: connect a new piece to its entry point, refuse when a guard's
  own check fails, invalidate the caches a write changes).
- `scripts/check-review-bar-canonical.sh`: each block identical in the file
  and in its agent, no line of an agent's REVIEW CHECKLIST outside its block
  (a check added below the block would never reach the implementer), and
  task-implementer naming the file; `--self-test` breaks each in turn.

### Changed

- `agents/task-implementer.md`: reads the review bar before anything else
  (PREREQUISITES step 1, the other steps renumbered 2–5), a DONE criterion
  holds it to that, and it checks each task against the bar's
  `At write time` lists. The read first sat last in the list, and one of
  four smoke runs went from the task document straight to writing code
  without it. The Tests item names its unit: each branch, guard, and limit the
  task adds or alters, each rule the task document or plan states for it, and
  each behavior one of its own `Decisions:` settles, has a test that fails
  when the piece is removed or changed, limits tested at the limit and one
  past it. The decided behaviors joined after the smoke run: an implementer
  that decided to accept leading zeros in a number left them untested, and
  two reviewers reported it. Each task marked DONE gains a `Test map:`
  sub-bullet naming that test per piece, or `none: <reason>`; a piece whose
  test it is unsure of gets a mutation check, at most three per task, the
  rest marked `(unchecked)`. The cap keeps the checks from exhausting the
  dispatch's context. Backfilled blocks carry no Test map.
- The five review-angle agents: REVIEW CHECKLIST wrapped in the canonical
  markers; no wording changed. None is told to use the Test map, which they
  see only as part of the task document's Implementation notes, so a review
  still checks the code, not the implementer's account of it.
- `references/task-document-example.md`: Task 1's notes show a `Test map:`.
- `scripts/check-notes-format-sync.sh`: checks the `Test map:` label in the
  agent and the example too (named so rather than `Tests:`, a word too common
  for a presence check to fail on).
- AGENTS.md and the plugin README describe the review bar and the Test map.
- `docs/release-checklist.md`: `guards run: 15`, `self-tests run: 14`; smoke
  row 6 checks the Test map, the mutation cap, and the Read of the review
  bar. Row 11's transcript check lets through the main session's `rm -rf`
  of the batch's own temp entries, which the autopilot skill prescribes,
  when every path is a listed candidate under the recorded temp folder and
  the final message reports the outcome; any other recursive `rm` in the
  main session still fails the row.
- `skills/autopilot/SKILL.md`: `Standalone review:` defaults to `auto` in
  `repo` mode and stays `on` in `plugin` mode, where `off` and `auto` are
  still the settings stop; a batch that sets the field explicitly runs as
  before. The settings check is worded like `Walk:`'s, and the Why of the
  `auto` condition now names the deferral that caught participants-portal's
  missed HIGH (one MEDIUM row, not four findings).
- Plugin README: the skill table, the `auto` paragraph, and the settings
  list state the mode-dependent default.
- `docs/release-checklist.md`: smoke row 11's seed writes
  `Standalone review: on`, so S3b stays among the row's four workers.

### Fixed

All three found by this release's smoke row 6, which failed on them.

- `skills/task-implement/SKILL.md`: the final report (Schema G) renders
  every section in full in its one message — Schema D with its
  `## Decisions needing a home` and `## Checks run` headings, Schema C
  with each Detail cell as the agent wrote it. The run had pointed back at
  the Schema D printed after Phase 1 ("listed in full above") and dropped
  the log path from the test row, and a headless run's result, an
  autopilot worker's report, holds only the last message.
- `agents/regression-verifier.md`: the Schema C example names its test log
  `npm-test.log`, not `test.log`, a name its own scratch-naming rule
  forbids; the verifier had copied it.
- `skills/task-implement/SKILL.md`: the `… returned —` lines are printed as
  plain text, without the backticks the skill sets them in, each as soon as
  its agent (or the five reviewers) has returned and been checked, before
  the next dispatch. The re-run of row 6 had printed two of them inside
  backticks and left out `Reviewers returned` altogether.

## 4.10.3 — 2026-10-19

The repository's instruction files are reorganized: the maintainer
contract moves from a 1304-line CLAUDE.md into AGENTS.md, which CLAUDE.md
now imports, and the paragraphs that restated skill, agent, and guard
behavior already written in those files, the plugin README, or this
CHANGELOG are removed. A new repository guard holds AGENTS.md to a
200-line budget with the instruction lint from the kenspc-dev-setup
repository. No skill or agent behavior changes: the plugin files touched
are two agents' and one hook script's comments, so no smoke run was made
for this release.

### Changed

- `agents/task-implementer.md` and `agents/code-fixer.md`: the guard
  comment above `CODE-CRAFT PRINCIPLES` points at the writer-agent header
  convention in repo-root AGENTS.md instead of CLAUDE.md.
- `hooks/scripts/session-end-telemetry.sh`: its design-boundary comment
  points at AGENTS.md.
- Repository guards: `check-run-contract.sh`'s check 6 and its self-test
  hold the reviewer invariant sentence in AGENTS.md instead of CLAUDE.md;
  the headers of `check-no-model-names.sh`, `check-run-contract.sh`,
  `check-instruction-files.sh`, and `check-all.sh` gain the reasons that
  only CLAUDE.md had stated.
- `docs/release-checklist.md`: the effort-override review reads the plugin
  README's Effort levels section, which holds the rationale and the
  "last reviewed" date.

### Added

- Repository guard `check-instruction-lint.sh`: runs the instruction lint
  copied from the kenspc-dev-setup repository
  (`.claude/tests/instruction-lint.ps1`, with its fixtures) on AGENTS.md,
  whose budget line holds it to 200 lines and 2400 words, with no all-caps
  emphasis and no repo path that does not exist. The lint is PowerShell 7,
  so `check-all.sh` now needs `pwsh`; without it the guard exits 2. The
  release checklist's counts move to `guards run: 14` and
  `self-tests run: 13`. `.gitignore` keeps `.claude/` ignored except
  `.claude/tests/`.

## 4.10.2 — 2026-10-19

The second batch of prompt-text fixes from the 2026-10-19 audit, on the
directions the maintainer ruled: quality-reviewer's drive-by rule now
agrees with the writer agents' Surgical Changes principle, fifteen
questions say what a session that cannot ask does, and task-implement and
task-review wait for an agent whose foreground call came back still
running. A measurement made for that last fix showed that a headless
session does not stop a background agent when its turn ends, so the
reason the skills gave for foreground dispatches since v3.5.1 is
corrected. No new agent, command, CONTEXT key, or `## Autopilot` field,
and every skill keeps `version: 3.0.0`. Guard counts are unchanged:
`guards run: 13`, `self-tests run: 12`.

No acceptance run and no smoke run were made for this release: the
changes are sentences of prompt text, and the early return they guard
against cannot be produced on demand. The headless wait was measured
instead on Claude Code 2.1.302, with a deliberate background dispatch in
`claude -p` sessions. The pre-flight passed on the release tree.

### Changed

- **quality-reviewer flags adjacent code brought into the documented
  style.** Its drive-by condition 3 exempted any "convergence to the
  canonical project style", while the Surgical Changes principle the
  writer agents carry tells them not to converge adjacent code in the
  diff and to file a follow-up instead: a writer that did converge it was
  never flagged. Condition 3 now exempts only the task's own lines written
  in the documented style; untouched adjacent code converged to it is
  drive-by. The quality-reviewer row of the applicability table in
  `shared/code-craft-principles.md` says the same. The bullet keeps its
  three conditions and `**all three**`, which
  `check-quality-reviewer-bullet-structure.sh` holds. The maintainer ruled
  the direction after the 2026-10-19 prompt audit, as for the entry below.
- **Fifteen questions say what a session that cannot ask does.** The
  repository's writing rule asks every question a skill puts to the user
  to say so, and these did not:
  - a missing or wrong input — the task document's path in task-implement
    and task-review, task-review's range in a shallow clone or for
    unrelated histories, the plan document's path in generate-task (twice),
    the project path in generate-guide, and diagnose-bug's two stops (the
    bug not reproduced, no hypothesis left) — ends the run, its last
    message naming what is missing, and for diagnose-bug what was tried;
  - task-implement's batch confirmation and generate-task's task-list
    confirmation stop the run, as generate-plan's approval does: the list
    printed in full, a `… not started: awaiting confirmation.` or
    `… not written: awaiting confirmation.` line, and how to go on. Why:
    the batch changes the project's code, and invoking the skill does not
    confirm a list nobody has seen;
  - a file that already exists — a task document in generate-task, a
    brief in generate-brief, a guide in generate-guide — is kept, and the
    new one is written alongside with the first free numeric suffix, as
    generate-plan does; with no location for a brief or a guide, the run
    ends with the document in its last message; and generate-guide writes
    an unresolved setup gap into the guide as unconfirmed.

  An autopilot worker asks the main session at these points, as before,
  so its runs are unchanged.

### Fixed

- **task-implement and task-review wait for an agent whose call came back
  still running.** Both skills read every Agent call with
  `run_in_background: false` as the agent's finished reply, while one
  Claude Code 2.1.301 Desktop session saw a code-fixer call with that
  setting return at once and run in the background. Read as a reply with
  no statistics line, such a return let the run dispatch
  regression-verifier while code-fixer still edited, and a reviewer whose
  `angle-<n>.md` was not yet written would have been dispatched again,
  two agents writing one angle. The `canonical:dispatch` block now says
  that such a call's result is the completion notice that follows, to be
  waited for with nothing dispatched meanwhile, and that a headless
  session waits in place with a Bash loop instead of ending its turn; the
  no-statistics-line and no-result-line clauses, the second fix round's
  dispatch, and task-implement's task-implementer dispatch point at it.
  Only the Desktop app has shown such a return. The headless wait was
  measured on Claude Code 2.1.302, with a deliberate background dispatch
  standing in for it: a `claude -p` session waiting in place got the
  notice right after the Bash call during which the agent finished. The
  maintainer approved the wording after the 2026-10-19 prompt audit.
- **The reason given for foreground dispatches no longer says a headless
  session stops a background agent.** Since v3.5.1 the dispatch bullets of
  generate-plan, generate-task, generate-guide, task-review, and
  task-implement, the `canonical:dispatch` block, the autopilot preamble,
  the plugin README, and CLAUDE.md said that a headless session stops a
  background agent when it exits. On Claude Code 2.1.302 it does not: a
  `claude -p` session whose turn ended while an agent ran stayed alive,
  answered the agent's completion notice in a second turn, and exited
  after it, and with `--output-format json` its stdout held only that
  second turn's result. The bullets now say that a background call
  returns before its result exists; the headless wait and the autopilot
  preamble give the second-turn result as their reason, which is why a
  worker's report written before the notice would be lost. Older versions
  are not measured.

## 4.10.1 — 2026-10-19

Prompt-text fixes from an audit of every skill, agent, and command against
the current model generation and the plugin's own shared files: rules that
asked for code or plan content nobody requested, two skills that restated
the discovery framework's question rule differently, reasons and
descriptions the repository no longer bears out, two autopilot commands
that fail as written, and dispatch announcements pinned to English. The
README also records a Desktop dispatch that ran in the background despite
`run_in_background: false`. No new agent, command, CONTEXT key, or
`## Autopilot` field, and every skill keeps `version: 3.0.0`. Guard counts
are unchanged: `guards run: 13`, `self-tests run: 12`.

No acceptance run and no smoke run were made for this release: the changes
are sentences of prompt text, no smoke row reaches most of them, and the
one a smoke row reads, task-implement's `Proceeding to code review.` line,
keeps its exact form. The pre-flight passed on the release tree.

### Changed

- **The README's Known behavior bullet on subagents in interactive
  sessions** records that `run_in_background: false` is not always held in
  a Claude Code Desktop session: in the 4.10.0 implementation run (2.1.301)
  one code-fixer dispatch with `false` ran in the background while the
  calls around it held, cause unknown, and the run went on when the
  completion notice woke it.
- **The five reviewers' standalone instructions say what to run.** Their
  shared PREREQUISITES section told a reviewer without `RUN_DIR` to find
  the change set and to "run tests as before", a pointer to an earlier
  version of the prompt the model never saw; item 5 now reads "run the
  project's test commands yourself, the full suite included", which is
  what each reviewer's description already said, and item 3 drops the
  phrase. All five files changed together, as
  `check-review-agent-drift.sh` requires. Found by the 2026-10-19 prompt
  audit, like the four entries below.
- **generate-plan and generate-brief ask one question at a time, as the
  discovery framework says.** Both load `shared/discovery-framework.md`,
  whose Step 3 rule is "One question at a time", and both had restated it
  differently: generate-plan allowed two to four questions per round,
  citing that same step, and generate-brief made it a preference for heavy
  questions. Both now state the framework's rule.
- **generate-brief's `full` mode follows the framework's depth for the
  input's level.** The mode table capped every `full` discussion at three
  to five rounds, the framework's figure for Level 2 input, while the
  framework sets no round limit for Level 3 (vague) input, which `full`
  also covers.
- **task-implementer's QUALITY CHECKLIST no longer asks for code nobody
  requested.** Three lines pulled against the Simplicity First principle
  the same agent inlines: null and boundary handling "at public function
  entries" now applies where input enters from outside the module, not at
  internal seams whose callers already validate; "externalize config
  values to … config files" now names an unclear literal as a constant and
  makes a value configurable only when the task asks; and the per-function
  quota of one edge-case and one error-path test now covers the edge cases
  and error paths a behavior actually has.
- **plan-document-reviewer no longer treats a missing CRUD operation as a
  gap.** Its Completeness check asked whether "all CRUD operations" were
  covered, and the reviewer fixes missing steps directly in the plan, so
  it could add endpoints the requirements never asked for. It now asks
  whether each endpoint the requirements call for states its error
  responses.
- **The prototype skill says what a throwaway database is.** A database
  file under the location, or a new database on the server the
  development database already uses, dropped by the prototype's teardown —
  not a new database server or container, unless the project's
  instruction files say how throwaway databases are made. The skill used
  one unasked in a session that cannot ask without saying how to make it,
  and its teardown covered only the development database. The DONE line
  now checks that the throwaway database is gone too.
- **task-implement and task-review announce their dispatches in the
  conversation's language.** Three quoted English sentences ("Dispatching
  5 review agents now." and the implementer's) would be reproduced
  verbatim in conversations held in another language; nothing parses them, unlike the
  fixed progress lines, which stay in English.

### Fixed

- **task-implementer's reason for keeping probes out of the system
  temporary directory** said the autopilot's rails allow no write there;
  the driver (`run.sh`) lists `$TMPDIR`, `/tmp`, and `/private/tmp` among
  the write roots. The rule stands, with the reason
  that still holds: a probe there outlives the run, apart from the reports
  that cite it.
- **task-implement's Step 5 pinned two lines to English for a check that
  reads one.** It said the release checklist greps the trace for both
  `Implementation phase complete.` and `Proceeding to code review.`; the
  checklist's row 13 greps only the last line. Only that line is now kept
  in English; the lines before it follow the conversation language.
- **Two autopilot commands that failed as written.** The driver's
  self-test was given as `bash _prompts/<batch>-run.sh`, a path relative to
  the workspace that does not resolve from the repository root, where the
  main session works; it now names `<workspace>/_prompts/`, as every other
  helper call does. The temp-folder sweep named the plugin-mode seed
  projects as `<workspace>/<batch>-*`; under the Bash tool's zsh a glob
  that matches nothing aborts the whole command, so a batch with no seed
  would skip the sweep. The seeds are now listed and written out path by
  path.
- **Four skill descriptions matched what the skills do.** task-review
  listed "security" among its five angles and left out requirements; its
  `argument-hint` lacked the custom-instructions argument its command and
  its Arguments section take; task-implement said it runs "without user
  interaction" though it asks one batch confirmation; and generate-plan
  said it "adapts to project-specific templates", a step the v3 rewrite
  removed.
- **regression-verifier's Schema C row 1 is labelled "Every issue ID
  accounted for".** It read "All accountability rows fixed", while the
  check passes with DEFERRED and NOT APPLICABLE rows; the final report
  renders the label verbatim.
- **A guard comment in `shared/code-craft-principles.md` that no guard
  backs is removed.** It pinned four phrases to "Task 12's relocation grep
  contract"; no script under `scripts/` reads them, and the task document
  is gone. The phrases themselves are unchanged.

## 4.10.0 — 2026-10-17

Autopilot batches running side by side on one machine can now cap how
many heavy test suites run at once across all of them, with no session
acting as a dispatcher and no project named in the plugin. A new
`## Autopilot` field, `Suite limit:`, names N and the commands; each
listed command then takes a slot in a lock the whole machine shares
before it runs. No new agent, command, CONTEXT key, or guard file, and
every skill keeps `version: 3.0.0`; what changes for a user is the new
field, a new script copied per batch, a new rails-hook check, a new stop
condition, and one new line each on the settings line and the reviewer
report. The live checks on the maintainer's Mac are in
`docs/dry-runs/suite-slots-live.md`. The pre-flight passed on the release
tree. The smoke covered what changed, the autopilot alone: both drivers'
`--self-test` passed, and each turned red as the release checklist's row
11 expects (a stub that exits 3, naming `.exit`, in both; a missing
executable in `run.ps1`); the live check's headless session showed the
rails hook's new check denying a listed command, with the plugin loaded
from this release (Claude Code 2.1.301). No whole autopilot batch (row
11's headless run) was made for this release: without the new field, the
text it adds is omitted or reads `none`, and the driver self-tests and the
live check cover the parts that run.

### Added

- **The `Suite limit:` field (autopilot, `repo` mode only).** A positive
  integer N, with one sub-bullet per command prefix, each one code span
  (`` - `dotnet test` ``). Every run of a listed command takes a slot,
  whatever its arguments, and a caller enters only while fewer than its
  own N slots are held, so batches with different limits share one pool.
  Why: more than about two runs of one integration suite at once exhausted
  a machine's local ports, and the tests then failed on connection errors
  that read as findings; a batch's `Run facts:` bound that batch alone.
  Without the field there is no lock. A value outside the grammar, or the
  field in `plugin` mode, is a settings stop: the plugin-mode acceptance
  runs its cases as nested sessions the wrapper cannot take. The settings
  line gains `suite limit <<n> (<k> commands)|none>`.
- **The suite-slot wrapper, `skills/autopilot/scripts/suite-slots.sh`.**
  `suite-slots.sh run [--limit <n>] [--wait <seconds>] -- <command> [<arg>…]`,
  copied per batch to `_prompts/<batch>-suite-slots.sh`. N is `--limit`,
  else `KENSPC_AUTOPILOT_SUITE_LIMIT`; `--wait` defaults to 90 seconds,
  under the Bash tool's default two-minute timeout. Under a `mkdir` mutex
  it counts the live `holder-<pid>` files in `/tmp/kenspc-suite-slots`
  (mode 700; `KENSPC_SUITE_SLOTS_DIR` overrides it for the guard's
  fixtures), moving aside a holder whose wrapper and command pids are both
  gone or alive with another start time, and reclaiming a mutex whose
  owner is dead or that has no owner after 10 seconds. It runs the command
  as a background child, forwards SIGTERM on INT, TERM, or HUP, removes its
  holder file on exit, and exits with the command's status, 75 with a
  `suite-slots: busy after <s>s; held by:` line on stderr when no slot was
  free, or 2 on a usage or lock-directory error or when `ps -o lstart=`
  prints no start time. A call inside a wrapped
  command runs at once. Its events go to `KENSPC_AUTOPILOT_SUITE_LOG`. The
  holder-file layout is shared by every plugin version on the machine, so
  a change to it is a breaking change. Its header names the two gaps it
  accepts: a grandchild that does not pass the forwarded SIGTERM on can
  keep the ports in use after its holder turns stale, and two waiters
  reclaiming one dead mutex at once can let N + 1 holders run.
- **The drivers pass the limit (`run.sh`, `run.ps1`).** Three new inputs,
  `AUTOPILOT_SUITE_LIMIT`, `AUTOPILOT_SUITE_COMMANDS` (the prefixes joined
  by `|`), and `AUTOPILOT_SUITE_WRAPPER` (refused unless absolute), are
  exported to every worker, fresh or resumed, as
  `KENSPC_AUTOPILOT_SUITE_LIMIT`, `KENSPC_AUTOPILOT_SUITE_COMMANDS`, and
  `KENSPC_AUTOPILOT_SUITE_WRAPPER`, with `KENSPC_AUTOPILOT_SUITE_LOG` set to
  `<logs>/<batch>-suite-slots.log` when the limit is set — each the empty
  string when its input is, and each overwriting the caller's value, as
  the marker does. A subagent inherits them from its worker. Both
  self-tests check the values set, the values empty over stale caller
  values, and the relative-wrapper refusal; a stub of your own that is
  meant to pass now echoes six variables, not two.
- **The rails hook's check (f).** With `KENSPC_AUTOPILOT_SUITE_COMMANDS`
  set, a marked worker's Bash command that runs a listed command at a
  command position is denied — the base name of the prefix's first word
  against the command word's base name, the prefix's leading assignments
  and wrappers skipped, its later words as written — with the route
  `bash <KENSPC_AUTOPILOT_SUITE_WRAPPER> run -- <the command>`, run again
  on exit 75. The wrapper's own line passes, since there the command is an
  argument of `bash`. It misses a listed command reached through a
  script, `bash -c`, `make`, `eval`, a variable, an alias, or `timeout` or
  `nice`. `check-autopilot-rails-hook.sh` gains a `deny-suite`
  expectation, its fixtures, and a ninth mutant.
- **The autopilot skill ties it together.** Every launch sets the three
  inputs, the empty string without the field. The preamble's § 3 names
  `/tmp/kenspc-suite-slots` among the write locations, and its § 6 gains a
  `Suite limit:` line: run each listed command through the wrapper, run
  the same line again on exit 75 and never the command bare, give the Bash
  call 90 seconds more than the command needs, carry the line into every
  dispatch, and ask the main session after 30 minutes of busy returns. The
  repo-mode acceptance runs a case whose command file holds a listed
  prefix through the wrapper, and so do the main session's corrected-case
  evidence runs, with `--limit` and the log on the line. The main session
  answers a long-wait question `wait on` while every holder is younger
  than 60 minutes; a holder aged 60 minutes or more is the new stop
  condition 12, naming each such holder for you to wait on, end, or end
  the run. The reviewer report gains a
  `Suite slots: <a> acquired, <b> busy returns (<s>s waited in all), longest single wait <w>s, <r> reclaimed`
  line, `none` without the field.
- **Guard fixtures for the wrapper.** `check-autopilot-scripts.sh` covers
  `suite-slots.sh` with thirteen fixtures under `/bin/bash` and four mutants
  (eleven in all), the wrapper's mutants running its fixtures alone. Its
  `--self-test` now takes about two minutes on the maintainer's
  Mac, up from about five seconds, since each pass pays the wrapper
  fixtures' sleeps. `guards run: 13` and `self-tests run: 12` hold.

## 4.9.0 — 2026-10-17

The skills and agents now say who runs each check, what may run side by
side, and what evidence comes back, so a session whose instructions favor
handing work to parallel subagents still does what each skill intends.
Every Why states its reason in the plugin's own words, since the plugin
runs in projects whose instructions hold no such rule. No new agent,
command, CONTEXT key, guard, or `## Autopilot` field, and every skill
keeps `version: 3.0.0`; what changes for a user is the evidence in the
review reports — each check's command, exit code, and log — and one new
section in each reviewer's report file. The pre-flight passed on the
release tree. The smoke was one headless `/kenspc-task-implement` run of
a one-task document on a small Node project, with `--plugin-dir` on this
release's plugin (Claude Code 2.1.301): every Agent call went out with
`run_in_background: false`, the five reviewers in one message;
task-implementer's Schema D carried `## Checks run`, code-fixer's reply
its `Final checks:` line, each `angle-<n>.md` its
`## Tests left for the verifier` section (`none`), and Schema C rows 2–4
the command, exit code, and log, or the no-command form. The run's main
session printed only the last of the three progress lines and
paraphrased the agents' replies in its final report instead of rendering
them verbatim, so smoke row 6's progress-line and verbatim criteria did
not pass in that run. This release leaves the progress lines' text as it
was; it adds one verbatim instruction, for `## Checks run`, and the run's
final report gave that section as a bold one-line summary.

### Changed

- **The review skills run only in the top-level session (task-review,
  task-implement).** Each skill's Prerequisites now say it runs in the
  session the user talks to, or a headless `claude -p` session, and never
  inside a subagent: a subagent may not dispatch subagents of its own — a
  user rule may forbid it, and Claude Code caps the nesting depth — so it
  would review all five angles, fix, and verify in one context, losing the
  reviewers' independence, and it cannot ask the user at the skill's gates.
- **The pre-review suite run stays in the orchestrating session's own
  Bash.** The `canonical:dispatch` block's suite run now says the
  orchestrating session runs the test commands itself, not through a
  subagent: the commands are known, so a brief costs more than the run,
  and the logs belong under `scratch/orchestrator/`.
- **Reviewers leave port- and database-bound tests to regression-verifier.**
  With `RUN_DIR`, a reviewer runs no test file that needs ports or a
  database — its own setup starts a server or host, opens a database
  connection, or binds a port, or the project's instruction files name it
  an integration test; a file it is unsure of counts — nor a mutation
  check on a copy of one, which needs the same ports and database, but reads its
  result in `suite-run.md`'s logs and lists it under a new
  `## Tests left for the verifier` section of `angle-<n>.md`, one line per
  file with what it wanted to learn, or `none`. Five reviewers run at once,
  and such a file run by several of them contends for the same ports and
  database. regression-verifier, which runs after code-fixer and alone,
  runs each listed file the full test run did not collect, one at a time
  (a file is run when the runner gives no list of collected files), one
  the project's configuration excludes from its default test command
  through the command the project gives for it, or settled as
  intentionally skipped when it gives none, and row 3 names how each was
  settled; a listed file that fails makes row 3
  FAIL. The section is in the report file only, not in the reply.
- **The reviewer descriptions warn against parallel standalone dispatch.**
  Each of the five reviewers' descriptions ends: "Invoked standalone
  (without RUN_DIR) it runs the project's full test suite itself, so
  dispatch one at a time or use /kenspc-task-review." The first sentence,
  which carries the trigger, is unchanged.
- **Each check reports its command, exit code, and log.** A PASS row read
  `—`, which said a check passed without saying which command ran or where
  its output was, so the reader could confirm it only by running it again.
  regression-verifier's Schema C rows 2–4 now carry
  `<command> → exit <n>, log <path>` in the Detail cell in every state,
  PASS included, the path relative to `RUN_DIR`, or
  `no build command in the project` / `no lint command in the project`
  (row 3 keeps its SPOT-CHECK text). code-fixer's reply gains an
  always-present `Final checks:` line, or
  `Final checks: none run (no fix applied)`, not written to
  `schema-b.md`. task-implementer's Schema D gains an always-rendered
  `## Checks run` section — the last build, test, and lint commands, each
  with its exit code, the task after which it ran, and its log, or
  `none run` — which task-implement renders after the Post-implementation
  notes, keeping that of the last slice that ran a check alone after
  slices.
- **The verdict is confirmed by reading, not re-running.** A new bullet in
  the `canonical:verdict-shared` block: the verdict reads rows 2–4's exit
  codes as reported, the orchestrating session confirms a row by reading
  the log it names and runs no build, test, or lint of its own, and a row
  2–4 with neither an exit code nor a no-command form keeps the verdict
  from PASS (PARTIAL, unless a FAIL condition holds). So does a row whose
  named log is missing, or shows an exit code or a failure its Detail does
  not report, and the Verdict paragraph names the row and what its log
  shows.
- **task-document-reviewer does not rewrite task steps to delegate.** Its
  consistency angle now says a user-level or project rule on delegating
  work to subagents governs the session that dispatches agents, not a
  task's steps, since task-implementer has no Agent tool.
- **The autopilot main session uses no Agent subagent; a worker's
  subagents run in the foreground and nest nothing.** The overview's
  "Nothing runs as an agent" is now a rule with its Why: no Agent subagent
  for a role, a re-check, a re-run, a review, or a corrected case's
  evidence, and the main session's own checks run in its own Bash, since a
  subagent's cost is outside the budget, the rails hook does not guard it,
  in plugin mode it runs the plugin text loaded at the session's start,
  and several checks read values only that session's Bash holds. The
  preamble's § 3 gains a rail: a worker may dispatch subagents, each with
  `run_in_background: false`, and a subagent it dispatches dispatches none
  and starts no `claude -p` — text only, since the rails hook does not
  tell a worker's call from its subagent's.
- **S4 runs its cases itself; S5 and S6 report their checks (autopilot).**
  The repo-mode acceptance session runs each case itself, one after
  another, since the cases share one working tree and the machine's ports.
  S5's reply line per defect names each check it ran,
  `<command> → exit <n>`, or `no check run` and why, and a defect whose
  check exited non-zero still stands, as a defect left without a commit
  does, and goes to the next S5. Plugin-mode S6's reply carries each pre-flight
  command's exit code beside the two count lines, and both reports quote
  them, naming a non-zero one as a pre-flight failure, since the count
  lines alone may be missing when a command before them failed.
- **Read-only sweeps may go to parallel subagents (generate-task,
  generate-guide, diagnose-bug).** A sweep that only reads — the code
  behind several plan steps, the config across a project, a hypothesis
  checked by reading a code path, sibling code paths — may go to read-only
  subagents sent in one message, each with `run_in_background: false`,
  told to write nothing and to return `file:line`; the main session reads
  every cited line a task, a guide sentence, or the diagnosis rests on
  before writing it, and probes that run code stay in the main session.
- `check-run-contract.sh` check 5 holds the heading
  `## Tests left for the verifier` in the five reviewers, each as a line
  of its own, and `regression-verifier.md`, and Schema C's no-command
  forms, `no build command in the project` and
  `no lint command in the project`, whitespace-normalized in
  `regression-verifier.md` and the two skills; its self-test now copies
  eleven target files, renames the heading in each of the six in turn,
  and rewords each no-command form in each carrier (fifty mutations).
- `check-doc-sync-anchors.sh` holds a sixth anchor, the `## Checks run`
  heading, in `task-implementer.md` and `task-implement/SKILL.md`, with a
  self-test rename in the skill.
- `check-review-agent-drift.sh` also requires the standalone warning
  sentence in each reviewer's frontmatter and names a reviewer without it.

### Fixed

- **Two stale platform statements.** `CLAUDE.md` said subagents cannot
  spawn subagents; kenspc's agents cannot, since none lists Agent in
  `tools:`, while Claude Code nests to depth 3 by default (2.1.301,
  `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`). `CLAUDE.md`, the README's Known
  behavior, and the release checklist said the interactive Agent tool has
  no `run_in_background` parameter; measured on 2026-10-17 in a Claude
  Code 2.1.301 Desktop session, the parameter is present, `false` holds the
  call until the subagent finishes, and an omitted parameter runs it in
  the background. The interactive terminal CLI is not measured; the
  binary drops the parameter there when fork mode is on.

## 4.8.1 — 2026-10-16

An autopilot spec that keeps scripts in fenced code blocks of its
`## Autopilot` section no longer stops the batch at acceptance: the
acceptance extractor skips fenced blocks, and in repo mode the run now
tries the extraction before its first paid session, so a spec the script
misreads stops before anything is spent. No new agent, command, CONTEXT
key, or `## Autopilot` field, and every skill keeps `version: 3.0.0`. The
pre-flight passed on the release tree; no smoke run was made, since no
smoke row reaches the extractor, and the trial extraction has not yet run
inside a real batch.

### Fixed

- **The acceptance extractor reads past fenced code blocks (autopilot).**
  `extract-acceptance.sh` ended the `## Autopilot` section at the first
  column-0 line starting `# ` or `## `, inside a fenced code block or not.
  A spec that kept two Python scripts in fenced blocks of that section,
  for its acceptance commands to read, had a `# usage: …` comment in
  column 0 nearly 200 lines above its `Acceptance:` field, so the script
  exited 2 with `no Acceptance: field in the ## Autopilot section`; the
  batch stopped before S4, with S2, S3, and S3b already run for about
  USD 40, until the user ruled to extract from a copy with the blocks
  removed — a copy S4's re-extraction then had to use too. The script now
  skips the lines of a fenced code block, its fence lines included, as
  CommonMark delimits one (up to three spaces of indent, three or more
  backticks or tildes, closed by a run of the same character at least as
  long): a heading, a `## Autopilot` line, or an `Acceptance:` field inside
  one is none of them. A column-0 fence line inside the field still ends
  the field, as any column-0 line does, and a fence never closed is named,
  with its line, in the exit-2 reason.

### Changed

- **A trial extraction before the first paid session (autopilot, repo
  mode).** The extraction ran first at Phase 3, so a spec the script
  misread showed only after implementation and review were paid for, and
  at a stop that needs the user present. Phase 0's start checks now run
  the copied extractor on the spec as the run reads it, into
  `_prompts/<batch>-trial-cmds/`, and hold its exit and counts to the
  field as Phase 3 does — a failure is a stop before the first launch. In
  brief entry, where the spec does not exist until S1 commits it, the same
  trial runs after S1's hash is recorded and before S2 is launched (Phase
  1, step 6).
- `check-autopilot-scripts.sh` adds fenced-block fixtures — backtick and
  tilde fences before and inside the section, a longer fence around a
  shorter one, a backtick line whose info string holds a backtick, a
  column-0 fence inside the field, an unclosed fence — and a seventh
  self-test mutant, the fence tracking removed.

## 4.8.0 — 2026-10-16

A finished autopilot batch now removes the clones and builds it left in
the temp folder, which had piled up across batches until the macOS
boot-time cleanup of that folder held the login screen for minutes. No new
agent, command, or CONTEXT key, no new `## Autopilot` field, and every
skill keeps `version: 3.0.0`; what changes for a user is that the main
session runs one more step after the release preparation, its result on
the reviewer report's new `Temp entries` line. The pre-flight passed on
the release tree; no smoke run was made, and the removal has not yet run
inside a real batch — a rehearsal on the maintainer's Mac exercised the
snapshot, the sweep, and the removal on the real temp folder.

### Added

- **A finished batch removes its own temp entries (autopilot).** The
  acceptance commands' clones and builds — about 1 GB and 41,000 files
  each, one or more per case and per re-run — stayed in `$TMPDIR` after the
  batch, and nothing removed them; on macOS the boot-time cleanup of that
  folder then held the login screen for minutes. Before the driver's
  self-test the main session now records the temp folder on the state
  file's new `temp:` line and its entries in `_logs/<batch>-tmp-before.txt`;
  after the release preparation, and before the reports, it lists the
  batch's own new entries with a new read-only script and removes each one
  with `rm -rf`, every path written out and checked to lie below the
  temp folder, then checked gone — no `--`, which a trash-moving `rm`
  wrapper refused in a rehearsal on the maintainer's Mac, removing
  nothing; every path is absolute, so none reads as an option. An entry the reports cite as evidence for
  an item that needs the user is kept, and a removal that fails is no stop;
  both are named with their paths on the reviewer report's new
  `Temp entries` line and in the user report. A stopped run removes
  nothing, and its stop message names the temp folder and the before list.
  The skill does not override a machine's `rm`, so where it moves files to
  the trash the removal stays recoverable.
- **`temp-candidates.sh` (autopilot).** Copied per batch to
  `_prompts/<batch>-temp-candidates.sh`. `--snapshot <temp folder> <before list>`
  writes the folder's top-level names; the sweep,
  `<temp folder> <before list> <cmds dir|-> <root>...`, prints
  `<path><TAB><reason>` for each entry that is new, no symbolic link, the
  user's own, and the batch's by one piece of evidence — the driver
  self-test's `autopilot-selftest.*` directory (`self-test`), a name
  starting with a prefix a `*.cmd` file of the batch's extracted acceptance
  commands writes under `$TMPDIR` (`prefix <p>-`), or a clone whose origin
  resolves to the repository root or a plugin-mode seed (`clone of <root>`)
  — then `candidates: <n>, left: <k>`. It deletes nothing. Two tracks share
  one temp folder, so nothing is listed on its name or age alone, and an
  entry older than the batch never is. A probe on 2026-10-16 is why the
  driver does not instead give each batch a `TMPDIR` of its own: macOS's
  `mktemp -d` without a template ignores `TMPDIR`, so the plain `tmp.*`
  clones of older specs would still land in the shared folder.
  `check-autopilot-scripts.sh` now holds it too, with fixtures for the
  snapshot and the sweep and three more self-test mutants (the before-list
  filter, the origin comparison, and the symlink exclusion each removed).
  Guard counts are unchanged: `guards run: 13`, `self-tests run: 12`.

### Changed

- **The main session's evidence clones (autopilot).** A clone the main
  session makes under `$TMPDIR` for a corrected case is now removed with
  the batch's other temp entries at the end, instead of being left in
  place; it is still never removed with a recursive `rm` before then.

## 4.7.0 — 2026-10-16

The second slice of the autopilot's field lessons. A review runs one
second fix round when a ruling arrives after code-fixer's dispatch, the
rulings grammar gains a DEFER tail on FIX and settles entries outside it,
and code-fixer's own findings and the verifier's regressions get IDs
(`F`, `V`) a ruling can name. The five reviewers share one suite run, and
a tree check around them stops a review whose reviewer changed a tracked
file. The rails hook judges Bash redirection targets and denies `gh` and
remote git, routing them to the main session; the main session may rule a
harmless breach benign and resume the worker. `Standalone review: auto`
runs S3b only when S3's own review calls for it, a task S3 leaves BLOCKED
is classified as a HIGH row is, and a new session, S4w, walks the batch's
user-facing flows in a browser after the acceptance — on by default in
repo mode, which changes what an existing spec does (below). Guard counts
are unchanged: `guards run: 13`, `self-tests run: 12`.

A headless probe settled the walk's browser tool before the walk was
written (`docs/dry-runs/batch-m-walk-probe.md`, USD 1.16), and a walk
acceptance on a repo-mode seed passed its four cases — `Walk: on`,
`Walk: off`, no usable walk tool, and a port held before S4w starts
(`docs/dry-runs/batch-m-walk-acceptance.md`, about USD 15.8). It left
three findings for follow-up: a screenshot given a relative file name
lands in the repository before S4w moves it, one main session's final
message lacked its `## User report` heading, and two main sessions ruled
the installed 4.6.0's `.gitignore` commit two ways. The second round,
`auto`, BLOCKED classification, and benign breaches are accepted in use,
in the next product-repository batches.
No smoke run was made beyond those two records: the implementation
review's verdict was FAIL on one MEDIUM regression its own fix introduced
(27 of 29 findings fixed, the one HIGH among them); two narrowed reviews
fixed and passed it and the findings they raised, and the pre-flight
passed on the release tree. Release-checklist rows 11 and 14, whose seed
spec and live probes this release changes, have not run as written.

### Added

- **A second fix round (task-review, task-implement).** In every review,
  regression-verifier's first reply is saved to `RUN_DIR/schema-c-1.md`.
  When the orchestrator then holds a ruling given after code-fixer's first
  dispatch — a message from the user in an interactive run, the main
  session's answer in an autopilot worker — it appends the round's entries
  under a `## Round 2` heading in `rulings.md` (creating the file when
  there is none) and dispatches code-fixer and regression-verifier again,
  afresh, with the CONTEXT block unchanged; code-fixer carries out only the
  round-2 entries and updates `schema-b.md` in place, a round-2 entry
  replaces a round-1 entry for the same ID, the progress lines carry
  `(round 2)`, and the verdict and the final report come from the second
  round, which names `schema-c-1.md` for the first. A round-2 DEFER or NOT
  APPLICABLE on a row the first round FIXED takes that fix back first: a
  `git revert --no-commit` committed under the project's convention, or,
  when the revert conflicts, `git revert --abort` and a hand edit in a
  commit of its own, and in an uncommitted run a hand edit with no commit;
  a fix that cannot be taken back — the index holds
  staged changes, a file of its commit has uncommitted changes, the hand
  edit would undo another fix, or the take-back fails build, test, or
  lint — stays, its row reading
  `FIXED — ruled; not reverted: <reason>`, which keeps
  the verdict from PASS. A row taken back names the first-round fix in its
  reason (`first-round fix <hash>; taken back in <hash>`), and
  regression-verifier's row 1 checks the fix is gone with
  `git show <hash> | git apply --check -v` exiting 0 with no hunk at an
  offset, reading each hunk otherwise. At most one second
  round per review; with no ruling held, no second round and no question.
  The step is a new canonical block, `canonical:second-round`,
  byte-identical in task-review's new Step 7 (Schema F moves to Step 8)
  and task-implement's Phase 2 Step 3. Why a ruling: a second pass without
  one would only repeat code-fixer's own choices. Why one: one finding took
  three rounds in an implementation review and four in a standalone one,
  and an unbounded loop inside a review would bypass the stops that count
  fixes per defect. Why fresh dispatches: a resumed subagent ran in the
  background, and a headless worker had to wait on it by hand.
- **`F` and `V` IDs (code-fixer, regression-verifier).** A defect
  code-fixer finds that no report lists is recorded as a row with Source
  `F<n>`, `DEFERRED — no report lists it`, never fixed outside the
  reports; regression-verifier names each regression it finds `V<n>` in
  its Detail (numbered on from `schema-c-1.md`'s highest in a second
  round), leaves `F` IDs out of its ID-set comparison, and takes a `V` ID
  that `schema-c-1.md` names as listed. A ruling may name either, and a
  second round then fixes it. The statistics line becomes
  `total reported N (R n, E n, Q n, B n, T n, F n, V n), deduplicated to N unique, FIXED N, DEFERRED N, NOT APPLICABLE N, DEDUPED N`,
  and the Per-angle Results table carries all seven rows. Why: a defect
  code-fixer found that no reviewer had, and a regression the verifier
  found, had no row, so the main session's ruling on each read as a ruled
  ID that no report lists.
- **The shared suite run and the tree check (task-review,
  task-implement, the five reviewers).** Before the five reviewers are
  dispatched, the orchestrator runs the project's test commands once — the
  ones the project's instruction files give for the parts the change set
  touches — and writes `RUN_DIR/suite-run.md` (each command, exit code,
  duration, and log path); a reviewer given `RUN_DIR` reads it and never
  runs the full test command itself, only named test files and its
  scratch mutation checks, one command at a time (a new PREREQUISITES item,
  identical in the five). The orchestrator then records the tree state
  (`HEAD` and its branch, `git status --porcelain=v1 -uall`, a hash of
  `git diff HEAD --binary`, and each listed path's content hash, untracked
  ones included) and records it again once the five have returned: a
  changed `HEAD` or branch, or a changed file listed before the review,
  stops the review before code-fixer, naming the files, with no restore
  and one question (go on, or end); a new untracked file stops nothing and is named in Next steps.
  Both rules sit in the canonical dispatch block. Why the suite run: five
  full suites at once exhausted the machine's local ports, and the
  connection errors read like findings. Why the tree check: a reviewer's
  `vitest list --json <files>` overwrote a tracked test file, the flag
  taking the next word as its output file, and code-fixer would have fixed
  the tree as it found it. An unchanged tree asks nothing, so an
  interactive review gains no question in the ordinary case.
- **Benign breaches (autopilot).** A worker that breaches a rail still
  reports it and ends; the main session may rule the breach benign when
  no secret was written or sent, it is not a recursive `rm`, a push, a
  tag, or a release, and it changed no state outside the write roots — or
  only a file the breach created, holding no secret, which the main
  session moves into the workspace's `.trash/` — each checked against the report and the disk. It
  records the breach under the state file's new `breaches ruled:`
  section, resumes the worker under `<tag>-r<k>` with
  `answer <tag>: breach ruled benign — <one line>` (counted as a resume),
  and records the ruling as every ruling is, a `questions answered:` line
  and a clarification in the spec; the reviewer report gains
  `Breaches ruled benign:` and the user report lists each. Stop condition
  6 narrows to a breach the main session cannot rule benign. Why: a file
  written beside `$TMPDIR` holding nothing, a probe that sent nothing off
  the machine, and a read-only command against a local resource each
  stopped a run that a ruling would have let go on.
- **`Standalone review: auto` (autopilot).** A third value, repo mode
  only: after S3 returns, the main session reads S3's Schema G, and S3b
  runs when its verdict is FAIL, or PARTIAL for a reason other than
  BLOCKED tasks alone, or its review left a HIGH or MEDIUM row DEFERRED;
  otherwise S3's verdict enters the verdict loop as with `off`. The state
  file gains a `standalone review:` line, the reviewer report a
  `Standalone review: <value> — ran (<trigger>)` or `— not run (<reason>)`
  line, and the `Sessions:` list `S3b: not run (Standalone review: auto, not triggered)`.
  The default stays `on`. Why read from S3's own review: the condition is
  an artifact S3 already produced, so the main session judges nothing, and
  the one HIGH S3b found that the implementation review had missed came
  from a batch whose implementation review had deferred four findings.
- **BLOCKED tasks in the verdict loop (autopilot).** At S3's return the
  main session reads every task's status from the committed task
  document, whatever `Standalone review:` says, and classifies each
  BLOCKED task as a HIGH row: an S5 that implements it — its task block
  quoting the task and its BLOCKED note, the task's `**Status:**` set to
  DONE in its own commit — followed by the narrowed review and counted per
  task as stop condition 4 counts a defect, or a deferral recorded as a
  clarification; a block needing a change outside the batch's contract is
  stop condition 7 (a). The state file gains a `blocked tasks:` section,
  and both reports name each task and its classification. Why: S3b's
  Schema F does not read task statuses and S3's PARTIAL had no branch, so
  a batch with a task not built could reach the release preparation
  without the task being named.
- **The runtime walk, S4w (autopilot, repo mode).** A new role walks the
  batch's user-facing flows in a browser through the Playwright MCP, once
  S4's FAILs are classified and their re-runs have passed, or after the
  `Acceptance: none` record. A new `## Autopilot` field, `Walk:` — `on`
  (S4w picks the flows the batch changed from the spec's steps and lists
  them), `off`, or one sub-bullet per flow, `- <flow> — must see: <what>`;
  `on` by default in repo mode, `off` in plugin mode, where `on` or
  sub-bullets is a settings stop. `Role settings:` accepts `S4w`; its tags
  are `-s4w` and `-s4wb`, read as S4w before the S4 re-run rule, and S4's
  own re-run letters skip `w`. S4w walks local URLs only, opens pages only
  in the browser the Playwright MCP starts for it, starts the app as the
  instruction files and the spec say, uses data by the project's rule or
  synthetic, reads a test account's password at run time inside the page
  or a script, checks each port before a server starts — a port held by
  another process is a question, ruled wait (re-check every 10 minutes,
  at most 60) or skip, `not walked: port <n> in use` — and stops only the
  processes it started, by their listener. It writes `walk.md` and its
  screenshots under `<workspace>/_logs/<batch>-walk/`. A walk FAIL is
  classified as an acceptance FAIL (a defect → S5 → the narrowed review →
  an `-s4wb` re-run of the failed flows); `nothing to walk` and
  `not walked` are records, not failures; the budget projection includes
  S4w, and a failed check before its first launch cuts it, recorded
  `walk: cut by budget`. The settings line gains `walk <on|off|<n> flows>`,
  the state file a `walk:` line, and both reports a `Walk:` line; with
  `Acceptance: none` and a walk that walked, the Acceptance line reads
  `none named; S3b is the last review, the walk follows`. Why: several
  follow-up issues of the product-repository batches were found after the
  run by walking the app, which neither review nor S4 does.
- **The walk tool's start check (autopilot).** With `Walk:` not `off` in
  repo mode, the main session runs
  `claude mcp list 2>&1 | grep -iE 'playwright.* - ✔ Connected$'` (the
  server under any name whose line carries Playwright) from
  the repository root before the first launch; not usable is a stop
  naming the output and `Walk: off` as the way on, before any session is
  paid for. S4w checks the tools again at its start, and finding them
  missing it ends `walk tool unavailable`, a seventh stop stated at its own
  step. Claude in Chrome, planned as the first choice, is neither checked
  nor used: the probe showed a headless worker launched with `--chrome`
  reaching no browser ("Browser extension is not connected") while an
  interactive session on the same account did, and a headless worker
  reaching the Playwright MCP with no flag, so the driver passes none. The
  skill names Claude in Chrome in prose only, since its MCP identifier
  would trip `check-no-model-names.sh`'s model-ID rule.
- **Guard coverage.** `check-run-contract.sh` gains check 8, the
  `canonical:second-round` block byte-identical in the two skills, its
  self-test rewording the one-round limit sentence in each; check 5 names
  `schema-c-1.md` in both skills, `code-fixer.md`, and
  `regression-verifier.md`, and `suite-run.md` in both skills and
  `requirements-reviewer.md`, each renamed in turn by the self-test; check
  4's recount counts `F` and `V` Source IDs and requires all seven
  Per-angle Results rows, and the worked Schema B example gains an `F`
  row; check 7's grammar holds the four forms (27 → 37 exit-1 mutations,
  one a `V1` row added to the example, which must first recount green).
  `check-autopilot-rails-hook.sh` gains the redirection fixtures (denied:
  `> "$TMPDIR/../x"`, `>> ~/.claude/x`, `2> /etc/x`, `&> ../outside`,
  `> $HOME/.claude/x`, `>> ${HOME}/.claude/x`, `> ${TMPDIR}/../x`,
  `>| /etc/x`, `&>> /etc/x`, `2>/etc/x`, `"hi">>~/.claude/x`, `'done'>/etc/x`, `> '/etc/x'`, `>& /etc/x`,
  `1>&/etc/x`, `>> ~<user>/.claude/x`;
  allowed: `> /dev/null`, `2>&1`, `>&2`, `> "$TMPDIR/x"`, `> out.txt`, `> 'out.txt'`,
  `> "$OTHER/x"`, a quoted `>`, a heredoc `>`), timed fixtures of 8000
  redirections then `> /etc/x` (0.112 s measured), 999 distinct targets
  under `/tmp` then `> /etc/x`, and 6000 distinct targets, over the hook's
  cap of 1000, the `gh` and remote-git
  fixtures with a `deny-ask` expectation, and two self-test mutants (the
  redirection check and the `gh` check removed; six → eight).

### Changed

- **The rulings grammar (task-review, task-implement, code-fixer,
  regression-verifier).** A FIX entry may defer the rest of a finding:
  `- <ID>[, <ID>…]: FIX — <what to do>; DEFER rest — <reason>` — the row
  stays FIXED, regression-verifier checks the fix against the FIX text,
  and code-fixer writes the deferred part into the row's Deferred Issues
  prose. An entry naming a group covers every clause of every row it
  names, one sentence per clause. An entry outside the grammar — an
  unknown action word, no ID, a first line naming nobody who ruled, one ID
  in two entries of the same round — is not carried out: code-fixer names
  it on a new `Rulings outside the grammar:` reply line, regression-verifier's
  row 1 names it, and it keeps the verdict from PASS, as a ruled ID no
  report lists does. A ruled ID's unruled duplicate is merged into the
  ruled row and takes its ruling. Task-review's Step 5 states these rules,
  and task-implement points at it. Why the tail rather than a second
  entry: one ID keeps one entry and one action, so the recount and
  regression-verifier's check 1 stay as they are.
- **The rails hook judges redirection targets (hooks).** In a marked
  worker, a Bash redirection — `>`, `>>`, `>|`, `&>`, `&>>`, and the same
  after a file-descriptor number — whose target, after a leading `~`,
  `$HOME`, `${HOME}`, `$TMPDIR`, or `${TMPDIR}` is expanded and `.` and
  `..` collapsed (relative targets against the input's cwd), lies outside
  every write root is denied by the root check the file tools get, with
  their route. A target holding any other expansion, a command
  substitution, or a glob, or single-quoted text that begins with `~` or
  holds a `$`, is not judged (other single-quoted text is literal and
  judged);
  `/dev/null`, `/dev/stdout`, `/dev/stderr`, `/dev/tty`, and
  `/dev/fd/<n>` are allowed; `2>&1` has no target; a `>` in quotes or a
  heredoc body is no redirection. The header's misses keep `tee`, `cp`,
  `mv`, and interpreter writes, add a relative target after a `cd` in the
  same command, and record one false denial, a `>` inside `[[ ]]` or
  `(( ))`. Why redirections only: both writes outside the roots that
  workers made through Bash were redirections — a file beside `$TMPDIR`,
  and an append to a memory file under `~/.claude`.
- **The rails hook denies `gh` and remote git (hooks, autopilot preamble
  § 3).** At a command position, wrappers such as `sudo` and `xargs`
  included, `gh` is denied (`command -v gh`, `type gh`, and `which gh`
  pass), and so is `git` — its global options skipped, `-C`, `-c`,
  `--git-dir`, `--work-tree`, and `--namespace` with a separate argument —
  with `fetch`, `pull`, `push`,
  `ls-remote`, or `remote update`, or `clone` of a source holding `://` or
  reading `[<user>@]<host>:<path>`; a `git clone` of a local path passes.
  The reason's route is to ask the main session, which gets anything the
  work needs from GitHub, and preamble § 3 says the same. Why: a denial is
  not a breach, so the run goes on, and the hook reaches a subagent that
  never saw the preamble — an implementer subagent's read-only
  `gh issue view` stopped a run as a breach.
- **The autopilot's side of the second round (preamble § 1, the verdict
  loop, S3b's task block).** A worker running a review asks for a ruling
  on its findings only once the last reviewer has returned; a ruling that
  arrives after code-fixer's dispatch is the second round's; after
  regression-verifier returns HAS ISSUES or a verdict other than PASS, the
  worker sends one question naming `schema-b.md` and `schema-c-1.md`. A
  narrowed review's verdict is read after its second round, so an
  incomplete fix its own code-fixer made is finished there rather than by
  another S5. S3b's task block names S3's `rulings.md` path(s) on a line
  kept out of the command, since task-review reads everything after its
  path as the reviewers' custom instructions; the main session rules a
  finding an earlier DEFER or NOT APPLICABLE entry covered the same way,
  citing the entry. Why the main session and not task-review: the two
  reviews' IDs differ, and whether two findings are the same is a judgment
  the main session already makes.
- **The walk is on by default in repo mode (autopilot).** A repo-mode spec
  written before 4.7.0 with no `Walk:` field now launches S4w, and on a
  machine without the Playwright MCP stops at the start check before the
  first launch. Write `Walk: off` to keep such a spec's earlier behavior;
  the release checklist's row 11 seed now does.
- **§ The driver (autopilot).** Its paragraph on the rails hook names the
  redirection, `gh`, and remote-git denials, and keeps `tee`, `cp`, `mv`,
  and interpreter writes among the misses.

## 4.6.0 — 2026-10-15

The autopilot carries the remedies its product-repository batches applied
by hand to every prompt: the preamble keeps workers out of `~/.claude` and
holds the rails in § 3 alone, a `Run facts:` field reaches every worker,
S4 runs its acceptance commands from files a shipped script extracts, the
zero-diff check runs through a shipped script that cannot compare nothing
silently, the budget projects each launch from its own role, a worker
ended by the usage limit is resumed after the reset rather than counted as
a death, a `Standalone review:` switch lets S3's review stand in for S3b
in repo mode, and a `Release preparation:` list that makes the removal
commit governs S6's order. task-implement dispatches a document of more
than 12 incomplete tasks in slices, and generate-plan writes an
`## Autopilot` section on request and keeps its draft in a file. Guard
counts: `guards run: 13`, `self-tests run: 12` (the new
`check-autopilot-scripts.sh`).

No headless acceptance run was made for this batch: the first
product-repository batch run on the next installed version is the live
check of the autopilot changes, and the next `/kenspc-plan` run and the
first task document with more than 12 incomplete tasks exercise the
generate-plan and task-implement changes. No smoke run was made either;
the batch's five-angle review passed (24 of 27 findings fixed, both HIGH
among them), and the pre-flight passed on the release tree.

### Added

- **`extract-acceptance.sh` and `zero-diff.sh` (autopilot).** Two scripts
  ship beside the driver under `skills/autopilot/scripts/`, and Phase 0
  copies them per batch as `_prompts/<batch>-extract-acceptance.sh` and
  `_prompts/<batch>-zero-diff.sh`, for the reason the driver is copied.
  `extract-acceptance.sh <spec file> <out dir>` writes each `Acceptance:`
  case to `<nn>.cmd` (one code span, its padding stripped by the
  CommonMark rule, continuation lines joined) or `<nn>.case` (a
  description) and prints `commands: <n>, cases: <m>`; a missing section
  or field, or a field that is neither `none` nor a list of sub-bullets,
  is exit 2. `zero-diff.sh <baseline> <paths file>` passes each path as
  its own argument to `git diff --stat <baseline> HEAD --`, names a path
  absent at the baseline on stderr, prints `compared: <n> paths`, and
  exits 0 (no change), 1 (a change), or 2 (a usage error, an empty paths
  file among them). Why: each main session wrote its own extractor and
  zero-diff call, and both went wrong as prose — four of one batch's 60
  commands came out with a stray backtick at each end, and a zero-diff
  check whose paths arrived as one zsh word compared nothing, twice.
- **`check-autopilot-scripts.sh`.** A thirteenth guard runs both scripts
  against fixtures in its own `mktemp -d` directory — single and double
  backticks, a backtick inside a double-backtick span, spans with and
  without padding, a label with a note, an `(optional)` case, a
  description case, a continuation line, `Acceptance: none`; a path with a
  space, changed, unchanged, and absent paths, paths with a space before
  or after them, a path holding glob characters, a paths file with CRLF
  line ends, a long changed path named in full, an empty paths file, one
  of whitespace-only lines, a baseline that is not a commit, a last line
  without a newline, a run from a subdirectory —
  and its `--self-test` turns it red
  with three mutants of copies (padding
  stripping removed, continuation joining removed, the paths read as one
  word).
- **`Run facts:` (autopilot).** A new `## Autopilot` field for measured
  facts of the machine that bind every worker and are not the spec's
  constraints (one heavy suite at a time, a shared `$TMPDIR`); the
  preamble's § 6 carries it as a `Run facts:` line when set, with the rule
  that a gate a run fact or the spec sets on a command — another session's
  go before a full suite — is asked by the worker itself with SendMessage,
  since the `kenspc:*` subagents have no message tool, and that the go is
  named in the dispatch of the agent that runs the command. Why: a
  regression-verifier told to wait for a go had no tool to ask with,
  marked its suite row FAIL, and the worker ran the suite itself.
- **`Standalone review:` (autopilot).** A new field, `on` or `off`,
  default `on`. With `off` in repo mode no S3b is launched: S3's Schema G
  verdict and its review's rows enter the verdict loop in S3b's place, the
  zero-diff check runs after S3, `Acceptance: none` records
  `none named; S3 is the last check`, and the reviewer report's
  `Sessions:` list carries `S3b: off (Standalone review: off)`; S5 and the
  narrowed reviews are unchanged. `off` in plugin mode is a settings stop.
  The settings line gains `standalone review <on|off>`. Why: in repo mode
  S3's review is already five fresh subagents, and the other reason for a
  separate review session — a session that edited the plugin still runs
  the text it started with — holds only in plugin mode. The condition
  under which S3b runs, and the trial before the default changes, are
  left for later.
- **Worker lessons (autopilot).** A worker puts a lesson worth keeping
  under `## Lessons for the main session` in its final message; the
  return records each entry with the worker's tag under the state file's
  new `worker lessons:` section, and the reviewer report gains a
  `Worker lessons:` line, `none` when empty.
- **A usage-limit end (autopilot).** A JSON with `is_error: true` whose
  result names a usage or session limit with a reset time is a usage-limit
  end — not a death, so it does not count toward the dead-twice stop —
  recorded with the new status word `usage-limit` and resumed under the
  step's next `-r<k>` after the reset, counted under `Caps:`. The main
  session never polls through the reset: an interactive one schedules
  one wake-up after it when one of its tools can, and otherwise — a
  headless one always — it stops with
  `Autopilot stopped: usage limit, resets <time>`, a sixth stop stated at
  its own step. Why: the workers run under the main session's own
  account, so the limit that ended a worker can refuse the main session's
  turns too, and a poll is a turn.
- **The sleep log (autopilot).** The report on a live worker adds, on
  macOS, the last sleep and wake lines of `pmset -g log`; a live pid is
  still never killed. Why: a worker silent for three hours was a sleeping
  Mac, and it was killed before that was known.
- **`TASK_LIMIT` and slices (task-implementer, task-implement).**
  task-implementer accepts an optional `TASK_LIMIT`: it gives a final
  status to at most that many TODO or IN PROGRESS tasks, in document
  order, a dependency block included, and returns Schema D for them; a
  task left for a later slice keeps its status, and a value that is not a
  positive integer is a BLOCKED run. task-implement dispatches a document
  of more than 12 incomplete tasks in slices with `TASK_LIMIT: 12`, one
  after another in the same run directory, re-reading the document
  between them, until no TODO or IN PROGRESS task is left or a slice
  changes no task's status; it asks the batch confirmation once and
  renders one Schema D merged from the slices, which Schema G's
  `## Implementation` carries. Why 12: one implementer ended on
  `Prompt is too long` after 22 tasks of a 33-task document and returned
  no summary.
- **`## Autopilot` in a plan (generate-plan).** When the user asks for the
  plan to run under `/kenspc-autopilot` or for an `## Autopilot` section,
  the plan's last section is `## Autopilot`, written to the grammar in the
  autopilot skill's § The `## Autopilot` section, read by path at run
  time; before the draft is printed, every label is checked against that
  table, `Budget:` as exactly `USD <n>`, and every `Acceptance:` sub-bullet
  for ` — PASS: `. Why: plans written without the grammar broke it — a
  `Budget: USD 300` followed by a sentence.

### Changed

- **The preamble's rails (autopilot).** § 3 says a worker and its
  subagents write nothing under `~/.claude`, by a file tool or a shell
  command, the harness's own over-long tool results under
  `~/.claude/projects/…/tool-results/` being the harness's; and
  `Only § 3 holds rails.` — a departure from a § 6 constraint is listed
  under `## Rail observations` and stops nothing, and the rails a worker
  writes into a subagent prompt or an agent's `CUSTOM_INSTRUCTIONS` are
  § 3 as written, never narrower, so code-fixer may edit and commit and
  regression-verifier may build and run the suite. § 6's constraint line
  quotes the spec's sentence where it states a constraint in the
  preamble's own words. Why: a worker appended a memory note to
  `MEMORY.md` under `~/.claude` through Bash and the run stopped; a review
  agent given a spec's `mktemp -d` line as a rail stopped with its review
  incomplete; and agents given "no commit" in their rails left a review
  PARTIAL.
- **S4 runs its commands from files (autopilot, repo mode).** Before S4's
  first launch the main session saves the spec as Phase 0 read it to
  `_prompts/<batch>-spec.md`, extracts the commands into
  `_prompts/<batch>-s4-cmds/`, and checks the `commands:` and `cases:` counts against
  its own reading of the field. The S4 block lists "the command in
  `<nn>.cmd`" per case; the worker extracts again into its own directory,
  shows `cmp` equal for every file and one `cmp` of two differing files,
  runs each with `<shell> <file>` (the main session's own shell), adds no
  redirect to an inspection command, and replies with each command's exit
  code and the evidence it leaves, by path, in place of the last twenty
  lines of output. A corrected case is the file `<nn>.corrected.cmd`,
  kept out of the `cmp`. A count that differs, an extraction that fails,
  or a differing file is the stop for an acceptance case that cannot be
  run.
- **The zero-diff check runs through `zero-diff.sh` (autopilot).** The
  `Zero diff:` paths go one per line into `_prompts/<batch>-zero-diff.txt`;
  the check passes on exit 0 with `compared:` equal to the field's count,
  and Phase 2's DONE line, § Phase transitions, Phase 4's re-run before S6,
  and the reviewer report's `zero diff:` field (now the `compared:` count,
  the exit code, and the paths the stat names) read the exit code where
  they read "printed nothing".
- **The budget projects per role (autopilot).** Projected is the largest
  cost so far of a session of the role about to launch — S1, S2, S3, S3b,
  the narrowed reviews together, S4, S5, S6, each with its resumes and
  re-runs, a plugin-mode S4 with its nested sessions' costs — or the
  budget divided by six while no session of that role has a known cost. The hard cap is
  unchanged. Why: a USD 1 release preparation was judged against a USD 70
  implementation session.
- **A `Release preparation:` list that makes the removal governs S6's
  order (autopilot).** When one of the list's sub-bullets makes the
  removal commit (`git rm` of the spec and the task document), S6 writes
  no default removal, its questions come before the list's removal
  commit, and a `Version:` one of the list's commits sets is set there
  and nowhere else. Why: such lists were reconciled by hand with the
  removal-first template in every batch that wrote one.
- **generate-plan keeps its draft in a file.** From its first print the
  draft lives at `<plans dir>/<name>.draft.md` (the output location and
  its conflict check resolved then, a leftover `<name>.draft.md` counting
  as a file at the target path); every print reads that file in full, a
  revision edits it, and approval renames it to `<name>.md` with no other
  write. A session that cannot ask prints the draft file and stops, with
  nothing but the draft file written; a run that ends without approval
  names the draft file as the user's to keep or delete. Why: a plan
  generated again after approval once differed from the approved draft in
  seven of 355 lines; renamed on approval, the file is the approved text
  by construction.

### Fixed

- **A return with `is_error: true` is not a success (autopilot).** The
  autopilot read a return as a death only when its subtype was not
  `success`, so a JSON with subtype `success` and `is_error: true` — the
  shape of a worker ended by its session limit — read as a finished step.
  Such a return is now a death, or a usage-limit end when its result
  names a limit with a reset time, and the return line shows `is_error`
  in the subtype's place.

## 4.5.2 — 2026-10-06

generate-plan follows the session's effort: its `effort: xhigh` frontmatter
is removed, and `task-implementer` and `code-fixer` are the only two files
that override the session. Guard counts are unchanged: `guards run: 12`,
`self-tests run: 11`.

No acceptance run and no smoke run were made for this release: the change
is one frontmatter line, and the pre-flight passed on the release tree.

### Changed

- **generate-plan follows the session's effort.** Its `effort: xhigh`
  frontmatter is removed, so the skill runs at the session's effort as the
  other nine skills do, and `task-implementer` and `code-fixer` are the
  only two files that override the session. Why: the override acted only
  in a session set below `xhigh`, and the depth of a plan is the session
  setting's to decide, as it is for every other skill. The README's Effort
  levels section, CLAUDE.md's rationale, the release checklist's
  effort-override diff, and `plugin.json`'s description now record the two
  remaining overrides.

## 4.5.1 — 2026-10-04

Three wording fixes from an audit of the plugin's skill, agent, and shared
files against the repository's own writing rules: the three document
reviewers lose a depth adverb, discovery-framework a stale sentence about
`effort:`, and generate-brief's default language now yields to the user's
request. Guard counts are unchanged: `guards run: 12`, `self-tests run: 11`.

No acceptance run and no smoke run were made for this release: the changes
are four sentences of prompt text, accepted in use, and the pre-flight
passed on the release tree.

### Changed

- **generate-brief's default language yields to the user.** The brief is
  still written in the language of the Discovery conversation, now "unless
  the user asks for another language", as the defaults of generate-plan,
  generate-guide, and init-project already yield for their documents. Why:
  a user whose own instructions ask for documents in one language had no
  stated precedence between that instruction and the skill's default.

### Fixed

- **The three document reviewers carry no depth adverb.** `Review the
  current angle thoroughly.` in the PROCESSING APPROACH of
  `plan-document-reviewer`, `task-document-reviewer`, and
  `guide-document-reviewer` is now `Review the current angle.` Why:
  reasoning depth follows the session's effort level, not inline directive
  words (the writing rule since v3.5), and these three agents have no
  `effort:` field, so the adverb changed nothing.
- **discovery-framework no longer ties its clarity assessment to the
  calling skill's `effort:` setting.** generate-brief, one of its two
  callers, has no `effort:` field and follows the session's effort, as
  every file without the field has since v3.5.

## 4.5.0 — 2026-10-01

An autopilot batch runs from its spec to its release preparation without
waiting on the user between its two gates: the main session rules every
point the spec leaves open, except the stop conditions, and records each
ruling where the user reviews it before the tag and the push. A ruling on a review's
findings reaches code-fixer and regression-verifier through the run
directory's new `rulings.md`, never through `CUSTOM_INSTRUCTIONS`. Phase 0
stops asking the two questions every recent batch asked. Guard counts are
unchanged: `guards run: 12`, `self-tests run: 11`.

Why: three repo-mode batches asked the user 25 questions, and the user
chose the main session's own recommendation 24 times; the waits held
workers past their thirty minutes (36 and 95 minutes in one batch) and
kept the user at the session for two and a half hours of question rounds
in another. Three rules sent every point the spec's words did not settle
to the user — the Quality bar's "approves a worker's question on the
user's behalf", the confirmation rubric, and stop condition 7 — which in
practice made an open-ended third gate.

No seeded acceptance and no smoke run were made for this release: the
change is accepted in use by the next product-repository batch, whose
reviewer report shows the `Main-session rulings` line and how many
questions reached the user, and the pre-flight passed on the release tree.

### Added

- **The main session rules (autopilot).** A new Phase 2 section, How the
  main session rules: a worker's question, a choice riding on a task-list
  confirmation, a question the main session raises itself, a review row's
  or an acceptance FAIL's classification, a deferred row's route, and a
  corrected acceptance case are the main session's to rule, answered at
  once, the same whether or not the session can ask. The order: the
  spec's words; the locked design; the project's instruction files and
  adjacent code; then the option easiest to reverse and closest to the
  spec's scope. A worker's suggested answer is evidence, not a default. A
  ruling may depart from a spec sentence — never a locked point — on
  evidence (a test, a probe, a reviewer's reproduction, a documented tool
  behavior), and goes on the reviewer report's `beyond the letter` list.
  The user is asked only on a stop condition and at the two gates; Phase
  0's questions about the run's inputs are part of the start.
- **The record (autopilot).** The state file's `questions answered:` lines
  end with who ruled, `(main session)` or `(user)`; every clarification
  entry names who ruled; the reviewer report gains
  `- Main-session rulings: <n> | none`, with one line per ruling (its
  clarification, the tag or step, the question, the ruling, the reason,
  the commits), and `- Follow-up candidates: <list | none>`, for outward
  actions the run never takes mid-run (filing an issue, a backlog item)
  and findings a ruling deferred; the user report lists the rulings, one
  line each, under `### Main-session rulings — review before the tag and
  the push`, outside its one-page limit. Before S6 is launched the main
  session commits every pending clarification; S6 raises every question
  before the commit that removes the spec, its own clarification commits
  allowed first, and a question it raises is answered with its
  clarification entry's text, which S6 commits into the spec alone before
  its release or removal commit, so the removal leaves the entry in the
  spec's history. The main session checks that S6's reply lists that
  commit for every ruling, that each clarification commit comes before the
  removal, and, after a removal, that the spec is gone from HEAD — a
  failed check is recorded on the state file's new `S6 return:` line and
  in both reports with the commits it names, not
  a stop; before it answers a question from S6 it checks that the spec is
  still at HEAD, and when it is gone the answer sends the point to S6's
  reply. A point that arises after the removal goes in its reply, with
  the work it decides left undone; it is ruled there, the undone work is
  recorded on the same line and listed in both reports among what needs
  the user, and S6 is not resumed
  for it; a ruling without a
  clarification commit after the removal is listed in both reports as
  `no clarification commit (the spec was already removed)`, not a stop,
  since a clarification committed after the removal would re-add the
  spec. An S6 that removes nothing (a `Release preparation:` list that
  says `keep`) may ask at any point, and a ruling it leaves without its
  clarification commit the main session commits once S6 has ended, when
  the spec is still at HEAD and in the index and
  `git -C <repository root> status --porcelain -- <spec path>` prints
  nothing; a spec S6 left changed — a removal staged and not committed, or
  an edit — gets no commit, and both reports list the ruling as
  `no clarification commit (S6 left the spec changed)`, with the change
  on the `S6 return:` line and among what needs the user.
- **A corrected acceptance case (autopilot).** The main session may rule a
  corrected form of an `Acceptance:` case with two pieces of evidence: the
  case as written fails, or passes vacuously, for a reason outside the
  batch's work (at the baseline, or a named tool behavior run), and the
  corrected form passes unbroken and then fails on a deliberate break of
  what it checks. The
  evidence is gathered in a clone under `$TMPDIR` or the workspace, never
  in the working tree; the ruling is a clarification, the `## Autopilot`
  section is unchanged, and S4 runs the corrected form, its line and the
  reviewer report's acceptance line saying
  `in the corrected form (<clarification>)`. Four acceptance commands had
  broken this way in earlier batches.
- **Stop condition 11 (autopilot).** At a worker's return, a
  `## Rail observations` entry whose denial reason contains
  `could not be read from the hook input` stops the run, naming the field
  and the output of `claude --version`: the rails hook no longer reads the
  harness's input format, so every later worker would end the same way.
- **`RUN_DIR/rulings.md` (task-review, task-implement, code-fixer,
  regression-verifier).** A ruling on the reviewers' findings held when
  the orchestrator reaches the code-fixer dispatch — a message from the
  user in an interactive run, the main session's answer in an autopilot
  worker — is written before the dispatch: a first line naming who ruled,
  then `- <ID>[, <ID>…]: FIX — <what to do>`, `DEFER — <reason>`, or
  `NOT APPLICABLE — <reason>` entries. No pause, no question, and no file
  without a ruling. code-fixer gives a ruled ID the ruling's action over
  FIXING PRIORITY — a FIX ruling's text bounds the fix, a file it names is
  in scope — and marks the row `ruled` after the em-dash, so the counts are
  unchanged; its reply names a ruled ID no report lists.
  regression-verifier checks each ruled row's action against its ruling
  and a FIX-ruled fix against the ruling's text. A ruled row whose action
  differs from its ruling, or a ruled ID that no report lists, keeps the
  verdict from PASS (PARTIAL), except a FIX ruling deferred because its
  fix could not land; the autopilot's verdict loop after S3b classifies
  each such row, and each such ID, as a HIGH row. Schema F
  and Schema G name the file when it exists. Why: a narrowed review wrote a ruling into the
  `CUSTOM_INSTRUCTIONS` of code-fixer and regression-verifier, breaking the
  rule that both get the reviewers' CONTEXT unchanged.
- **Guards.** `check-run-contract.sh` check 5 requires `rulings.md` in its
  four carriers, its self-test renaming it in each in turn, and a new check
  7 holds the file's entry grammar, marked
  `<!-- canonical:rulings-grammar:start/end -->`, byte-identical in the same
  four, its self-test rewording the DEFER entry in each in turn
  (twenty-seven mutations). `check-autopilot-rails-hook.sh` main mode checks that
  `## Rail observations` occurs in the hook's unreadable-field reason, the
  preamble template, and § Launch, wait, return, and that
  `could not be read from the hook input` occurs in each of the hook's
  unreadable-field reasons and in the autopilot skill's § Launch, wait,
  return and stop conditions; its self-test adds six mutants, one per
  carrier, and a seventh that rewords the phrase in one reason alone.

### Changed

- **Stop condition 7 (autopilot)** is now a way forward the main session
  cannot rule on: every option changes the batch's contract (a new
  dependency, an API contract change, a schema or configuration change the
  spec does not name, a file outside `Allowed files:` or on the zero-diff
  list), or an acceptance case corrected without both pieces of evidence.
  When one option stays inside the contract, the main session takes it and
  records it.
- **S2's confirmation and the skipped-gate post-check (autopilot).** The
  confirmation is answered `yes`, "add a task for <step>", or "drop
  <task>", and a riding choice is ruled and recorded. A post-check
  mismatch, or a choice ruled otherwise than the committed document has
  it, resumes S2 under `<tag>-r<k>` with the ruling to amend the document;
  the post-check runs again, and a second failure is a stop.
- **Phase 0 inbound check (autopilot).** When the launch line carries no
  `crossSessionInbound` accept, the main session reads the value from the
  managed settings, the launch line's `--settings` (inline JSON or a file),
  and the user and project settings files with the documented precedence,
  going on with `accept` and recording where it came from; `hold` or
  `refuse` is a stop naming the launch line, where 4.4.1 asked whether a
  settings file accepted inbound messages. With no source that sets the
  key the run goes on under the documented default, which delivers a
  message between sessions that bypass permission prompts, as the main
  session and every worker do. It asks only when a file cannot be read or parsed, a Windows
  policy value's read fails for a reason other than an absent key or
  value, a source sets a value other than `accept`, `hold`, or `refuse`,
  or the server-managed settings cache exists. Three batches had asked with
  `accept` already in the user settings and no override. The first
  message's delivery notice stays the backstop for a worker's held inbound.
  A worker that returns with a question that never arrived as a message —
  the main session's own inbound held, which sends no notice, or a send
  that failed or was never made — is answered by the resume, recorded as
  a question not received, and named in both reports with those causes to
  check.
- **A label with a note (autopilot).** `- <Label> (<note>): <value>` reads
  as the known label; the `Acceptance:` note becomes a `Run notes:` line in
  both S4 task blocks, another field's note is named after the settings
  line. A spec's `Acceptance (in the order listed, …):` would otherwise
  have run with no acceptance.
- **The preamble (autopilot).** § 1 tells a worker never to decide a
  question itself, and to put a ruling on its review's findings into that
  run's `RUN_DIR/rulings.md`; a worker whose send returns an error, or
  gets a notice that the message was held or refused, puts the question
  under `## Question for the main session` at once, quoting the error or
  the notice, and stops, rather than waiting thirty minutes, and the
  reports name that cause in place of the causes to check. § 3 adds that a script the worker writes and
  runs is its own writing, that reaching a denied effect by another
  spelling, other than the route the denial names, is a breach, and that
  an environment listing prints names only — a worker had printed the
  local messaging-socket token from one whose redaction pattern missed it.

### Fixed

- **task-implement with no incomplete task.** A task document with no TODO
  or IN PROGRESS task gets the counts of its DONE and BLOCKED tasks and a
  `/kenspc-task-review <path>` line, and, when a task is BLOCKED, that it
  runs again only once its Status is set back to TODO; nothing is asked, prepared,
  dispatched, reviewed, or rendered. A session given such a document had
  stopped before its batch gate with nothing in the skill saying to.
- **The telemetry hook's transcript root.** `session-end-telemetry.sh`
  looks under `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/projects`, where Claude
  Code keeps transcripts when `CLAUDE_CONFIG_DIR` is set; it found none
  there before and recorded nothing. The log stays at
  `~/.claude/kenspc/missed-reviews.log`.

## 4.4.1 — 2026-09-30

Every commit the plugin makes follows the repository's commit convention,
looked up the way init-project already did, and an autopilot run no longer
stops on a question only a later step needs, or on which version of its
own settings governs after a worker edited them. Guard counts are
unchanged: `guards run: 12`, `self-tests run: 11`.

No acceptance run and no smoke run were made for this release: the
changes are accepted in use, and the pre-flight passed on the release
tree. The autopilot fixes come from a repo-mode batch run in the Claude
Code VS Code extension (2.1.284), whose main session waited about nine
hours overnight on one question; its transcript showed the idle-notice
wake working — each worker's notice arrived within a second of its
`.exit` file, and the held one was delivered the moment the question was
answered — so the extension needs no warning.

### Fixed

- **Commit messages follow the repository's convention everywhere.** The
  lookup is init-project's: the convention the repository writes down (in
  the project's instruction files or its CONTRIBUTING), or, failing that,
  the pattern its recent commit subjects consistently share; the subject a
  skill or agent gives is the default for a repository with neither.
  - `task-implementer` wrote conventional commits unconditionally ("Use
    conventional commit format."), and `code-fixer` its fixes as
    conventional commits; both now look the convention up first.
  - The run directory's `.gitignore` commit (the `canonical:run-dir` block
    in task-review and task-implement) and the three document reviewers'
    baseline commits read the project's instruction files only; they now
    read CONTRIBUTING and the history too.
  - diagnose-bug and prototype adapted their subjects to "the project's
    commit conventions" without saying where those are found; each now
    defines them where it reads its inputs.
  - The autopilot gave its subjects — `docs(plans): add batch <name> spec`,
    the clarification, acceptance-record, and removal commits — with no
    adaptation, and its workers see only their prompt. The preamble's
    § 6 now carries the rule to every worker, and a writing rule covers
    the main session's own commits and the subjects its stop messages
    name. Found in a repo-mode batch on a repository whose AGENTS.md
    requires a scope from a fixed list (`api`, `portal`, `docs`, `repo`):
    `docs(plans):` is outside it, and the main session and the user had to
    correct the subjects by hand.
  - Repo-mode S6 put a `Version:` bump in the removal commit. It now takes
    a commit of its own when the project's commit convention cannot name
    the removal and the bump in one subject: a required scope from a fixed
    list has none that covers the documents and an app's version file.
- **The autopilot's `## Autopilot` section is fixed at Phase 0.** A later
  read of a field — Phase 3's `Acceptance:` cases, Phase 4's
  `Release preparation:` instructions — reads the section as Phase 0 read
  it (`git show <baseline>:<spec path>`, or the spec at S1's commit in
  brief entry), and a worker's edit to it changes nothing for the run.
  Before S6 (or before the reports when no S6 starts) the main session
  compares the section at HEAD with that copy, and the reviewer report's
  new `Settings edits` line lists each field a worker changed, with the
  commit. The preamble's § 6 tells every worker the section is not theirs
  to edit. In the batch above, a review fix took the acceptance list from
  17 cases to 21 and the next review to 28; with no rule for which version
  governed, the main session asked which list S4 would run.
- **A question only a later step needs no longer stops the run where it
  arises.** A question of stop condition 7's kind that the main session
  raises itself — not a worker's, which its worker waits on — goes under
  the state file's new `open questions:` section with the step that needs
  the answer, and the run goes on; it is asked, as the stop, before that
  step is launched, in its form as it then stands, and an answer given
  before then closes it. A session that cannot ask likewise goes on and
  ends at that step. The gates table gains the row. In the batch above the
  question was asked while S3b ran, about S4: the steps between waited
  with it, and S3b's fixes changed the list, so it had to be asked again.

### Changed

- **The plugin README** gains a Known behavior entry for the commit rule,
  and its run-directory entry points at it; the Autopilot section states
  that the settings are read once, that a later-step question waits for
  its step, and lists `Settings edits` among the reviewer report's fields.
- **CLAUDE.md**'s Writing Rules for Skill Content gain the commit rule, so
  a skill or agent that gives a subject says where the convention is found.

## 4.4.0 — 2026-09-29

init-project turns on the Claude Code plugins a new project's stacks need,
in the project's own `.claude/settings.json`, on the user's yes. Guard
counts are unchanged: `guards run: 12`, `self-tests run: 11`.

No acceptance run and no smoke run were made for this release: the change
is accepted in use, and the pre-flight passed on the release tree. What
the skill's Whys state was established on Claude Code 2.1.284 before it was
written, from `claude plugin` commands run against an isolated
`CLAUDE_CONFIG_DIR` in throwaway repositories, and from Claude Code's
settings, plugin-install, and permission-modes documentation:

- `claude plugin install <plugin id> --scope project` writes
  `enabledPlugins` into the `.claude/settings.json` of the directory it
  runs in. Its command names no path, so the protected-path check does not
  see it; in an interactive session in auto mode it ran without a stop.
- It sets an existing `false` to `true`, so the skill runs it only for the
  keys the file lacks.
- It writes the whole file back in its own formatting (two-space
  indentation, LF, its own key order), keeping every other key's value; it
  does the same when a collaborator runs it, as the documentation tells
  each to, so the skill accepts the rewrite and checks the values.
- It serves a plugin already installed at user scope as well, so the skill
  needs no `claude plugin enable`.
- Claude Code reads the shared `.claude/settings.json` from the directory a
  session starts in: `claude plugin list` run in `apps/web/` showed the
  root's entries off and that directory's own file's on. The skill writes
  one file at the repository root and says so.
- `claude plugin list --available --json` lists under `available` only the
  plugins not installed, so the skill reads `installed` too; it carries no
  language server, which the marketplace's catalog gives.

### Added

- **The stacks' plugins in init-project** (§ Plugins for the stacks, in
  Phase 6). Once Phase 4's rescan has settled the stacks, the skill derives
  the list: for each app's language, the LSP plugin that
  `claude-plugins-official` carries for it, and `microsoft-docs` for a
  .NET app or one deployed to Azure; a monorepo gets the union, and nothing
  else goes on unless the user adds it. What exists is read at run time,
  never from a table in the skill: `claude plugin list --available --json`,
  and each LSP plugin's `lspServers` — its language server's command and
  file extensions — from the marketplace's `.claude-plugin/marketplace.json`
  under the `installLocation` that `claude plugin marketplace list --json`
  prints. The list is its own question, asked even after "use the defaults
  for everything", showing each language server and whether it is on the
  PATH; the skill never installs one. On a yes it runs the install at the
  repository root for each entry the file lacks, never touching another
  key, `.claude/settings.local.json`, or user settings, and the file goes
  on the file list and into the documentation commit. A session that
  cannot ask writes nothing, and the final message gives the entries and
  the command. A new check holds the file: it parses as JSON, and only the
  confirmed `enabledPlugins` keys were added, each `true`; a file that
  fails it stays out of the commit. A rerun offers only the entries still
  missing (subject `chore: enable the stacks' Claude Code plugins` when no
  marker changed); a new app in another repository adds its stack's
  entries to the outer repository's root file, its one write outside its
  directory. The final message reports what was enabled, skipped, or
  already there, the language servers missing from the PATH, that each
  collaborator runs the install once, and, in a monorepo, that a session
  started in an app's directory does not read the root's file. The gates
  table, § Files, and Phase 2's list of questions asked after "use the
  defaults for everything" follow.

### Changed

- **`check-no-model-names.sh`** strips `claude-plugins-official`, the name
  of Anthropic's official plugin marketplace, before its model-ID rule, as
  it strips `.claude-plugin` and the `instructionFiles` values: init-project
  names it in the plugin IDs it enables. Its self-test gains a line that
  names the marketplace alone (exit 0) and one that pairs it with a model
  ID (exit 1).
- **The plugin README** describes the plugin step under Project setup,
  adds `.claude/settings.json` to What it writes, and gains a Known
  behavior entry (a monorepo's starting directory; a collaborator's one
  install) and a Requirements line (`claude` on the PATH).

## 4.3.0 — 2026-09-29

Batch J. An unattended autopilot batch now finishes on its own evidence.
The rails a worker obeys reach the subagents it dispatches — in text
always, and, since Claude Code allows it, through a PreToolUse hook as
well; task-implementer keeps its probes, copies, and mutants in the run
directory instead of the user's source; a gate a worker skips is caught
after the fact; and the plugin directory on every launch, a headless main
session's records, and the fix loop are each stated one way. At release,
task-implementer and code-fixer drop from `xhigh` to `high` effort, one
level above the generation's default; generate-plan keeps `xhigh`. Guard
counts: `guards run: 12`, `self-tests run: 11` (one new guard, with a
self-test).

The evidence the batch's Whys state in their own words is on record in
`docs/dry-runs/batch-i-acceptance.md`: the scratch files that
subagents wrote under `/tmp`, which stopped nested cases 3 and 6, and a
subagent's `rm -rf` on its own scratch (Observations); the headless main
sessions that printed neither the settings line nor the return lines
(F1); the three repo-mode main sessions that read an inherited
`AUTOPILOT_PLUGIN_DIR` two ways (F2); and the S2 at a low effort that
skipped its confirmation (F3). task-implementer's in-place mutation of the
project's own source, `sed -i` with `.bak` copies restored by `cp`, is
`docs/dry-runs/scratch-probes-acceptance.md` § 6. The S5 that fixed six
defects was batch I's own run, outside its acceptance record.

The hook was built on three probes, run on Claude Code 2.1.283 in one
headless `bypassPermissions` session with a throwaway plugin whose
PreToolUse hook logged its input and denied any call naming `deny-me`, and
whose one general-purpose subagent made the calls. All three held: the
hook fired for the subagent's Bash, Write, Edit, and NotebookEdit calls,
each input carrying the subagent's `agent_id` and `agent_type`; its deny
— exit status 2 with the reason on stderr — stopped the subagent's Bash
and Write calls, and neither file was created while the allowed write
landed; and the hook's process saw a variable set only in the session's
environment. A second probe showed Claude Code tolerating a hook that
exits without reading a 120 KB input, the shape of the hook's inert path.
Whether a worker that `run.ps1` starts on Windows can run a bash hook was
not probed.

At release, `plugin.json` is 4.3.0, and its description and the
marketplace's both name the rails that reach every subagent; the effort
guidance's last-reviewed date is 2026-09-29, in that description, in
CLAUDE.md, and in the plugin README's Effort levels: the maintainer's
review kept generate-plan at `xhigh` and moved task-implementer and
code-fixer to `high` (Changed). The release checklist already expects
`guards run: 12` and `self-tests run: 11`. The hook's header and the plugin
README's Known behavior name one more class of misses: a two-character
token split by a line continuation (`&\<newline>>`, `$\<newline>'`,
`$\<newline>(`, a heredoc operator or delimiter), which bash joins before
it splits words while the hook reads one next character. The roadmap names
4.4.0 as the next minor and gains the batch's follow-ups: the acceptance's
behavior deviation — regression-verifier wrote temporary files outside its
scratch directory, as in 4.2.0's acceptance — and its observation that
`/kenspc-task-implement` states no branch for a task document with no
incomplete task; and the rails follow-ups the batch left out: that
continuation class, whether a worker's end on an unreadable-field denial is
a main-session stop of its own and the caveat's wording beside it, any awk
failure reported as an unreadable field, the `## Rail observations` heading
pinned on the hook side only, and the paths the acceptance did not exercise
live.

Release smoke: the batch's acceptance,
`docs/dry-runs/batch-j-autopilot-reliability-acceptance.md`, run headless
on macOS with Claude Code 2.1.284 at the repository tree `27bb22c`, whose
skill, script, hook, agent, and command files this release ships unchanged
apart from the misses line above and the two agents' `effort:` lines: the
acceptance ran task-implementer and code-fixer at `xhigh`, and the release
ships them at `high`. Cases 1 to 5, 7, and 8 passed; the
optional case 6 was not exercised, since the S2 declared at a low effort
sent its confirmation question; the nested sessions cost USD 8.63. Its
case 4 ran release-checklist row 14's marked session and control without
the row's Edit call, which the row gained during the batch, so the live
Edit matcher was not exercised; row 11's headless batch was not run. Its
two findings outside the criteria are the roadmap's. No separate smoke run
was made. `run.ps1` was not run on Windows.

### Added

- **The autopilot worker rails hook**,
  `hooks/scripts/autopilot-worker-rails.sh`, registered on PreToolUse for
  `Bash|Write|Edit|NotebookEdit`. It is inert — exit 0, no output, stdin
  unread — unless `KENSPC_AUTOPILOT_WORKER` is exactly `1`. In a marked
  worker it denies a Bash command that runs `rm` with a recursive flag at
  a command position (every flag spelling, `/bin/rm` and other prefixes,
  after `;`, `&&`, `||`, `|`, `$(`, a backtick, a line start, `xargs`,
  `sudo`, `command`, or `env`; quoted text and heredoc bodies are
  arguments, so `grep -c 'rm -rf' f` and a commit message that mentions
  `rm -rf` pass), and a Write, Edit, or NotebookEdit whose target — read
  as Claude Code reads it, surrounding whitespace trimmed and a leading
  `~` or `~/` taken as `$HOME`, then resolved against the input's `cwd`,
  `..` collapsed as written, the symlinks of its existing ancestors
  resolved — lies outside every root in
  `KENSPC_AUTOPILOT_WRITE_ROOTS`, by whole path components. A Bash input
  over 64 KB is denied unscanned: the scan's time grows with the square of
  the command's length, and a run that outlasts the hook's 5-second
  timeout denies nothing. A call whose `tool_name`, Bash `command`, or
  file-tool target the hook cannot read from its input is denied as well,
  so a field a Claude Code release renamed would stop the calls loudly
  rather than let them pass unchecked. The deny's
  reason names the rail and the permitted route: `mv` into the
  workspace's `.trash/<name>-<timestamp>/`, or a write under the
  repository, the workspace, or scratch. A denied call is not a breach,
  since it never ran: the worker takes that route, lists the denial under
  `## Rail observations`, naming the subagent that made the call, and
  goes on. A denial of a field the hook could not read names no route —
  its reason says so and asks for the denial to be reported, since the
  hook reads every later call the same way — and the worker lists it with
  its reason and ends. A denial in task-implementer or a document
  reviewer, whose dispatch carries no rails text, is not listed: a worker
  sees only a subagent's reply, not its tool results. A best-effort guard
  behind the rails text: it misses `find -delete`, `bash -c '…'` and a script fed to
  a shell on stdin, interpreter-level deletes, `git clean`, and writes
  through Bash. Bash 3.2 and POSIX tools
  only.
- **`scripts/check-autopilot-rails-hook.sh`**, the hook's guard: fixtures
  shaped like the live hook input, one per `rm` spelling and command
  position (quoted and escaped words, and substitutions among the `rm`'s
  own words, among them), quoted mention and
  comment, non-recursive `rm` and other work the hook must not deny,
  heredoc that closes and `<<` that never does, Bash input over and under
  the length cap, a command of 12000 `$( )` substitutions under the cap
  and then `rm -rf`, a command word of 64000 characters with no slash
  and then `rm -rf`, and one word of 32000 `<|` pairs and then `rm -rf`,
  each denied in under half the hook's 5-second timeout
  (timed), write inside each root for each file tool, write
  outside, relative and `..`-escaping path, symlinked root, `~` and
  leading-space target, Windows drive-letter path, sibling sharing a
  root's prefix, no roots and a root entry that is not absolute, and
  unreadable field, denied with a reason that offers no route and asks
  for the denial to be reported, and every denied fixture again without
  the marker and with the marker `0`; main mode also checks that `hooks.json` registers
  the hook under PreToolUse for all four tools. Its
  `--self-test` turns five mutants red (the `rm` detection, the root
  check, and the marker check removed, the constant-time push removed,
  and the last-character check removed). `check-all.sh` picks it up.
- **The worker variables.** `run.sh` and `run.ps1` export
  `KENSPC_AUTOPILOT_WORKER=1` and `KENSPC_AUTOPILOT_WRITE_ROOTS` to every
  worker, fresh and resumed, over any value the caller's environment
  holds. The roots, joined by `|`: the worker's repository
  (`git rev-parse --show-toplevel` in its cwd), `AUTOPILOT_WORKSPACE` when
  non-empty, `$TMPDIR` when set, `/tmp`, and `/private/tmp`. Both headers
  list the new `AUTOPILOT_WORKSPACE`, which the skill sets on every launch
  and both drivers refuse unless it is an absolute path, since the hook
  skips a root that does not start with `/`;
  both self-tests assert the marker and the roots on fresh launches and
  resumes, one of them in a repository the self-test creates, so the
  self-tests now need git.
- **task-implementer's scratch.** task-implementer requires `RUN_DIR` and
  writes every probe, copy, mutant, and runner config under
  `RUN_DIR/scratch/task-implementer/`, one numbered subdirectory per
  attempt, under the run-directory block's naming rules. A mutation check
  runs on copies there, under the three-step rule of
  `agents/regression-verifier.md`; the agent never edits, backs up, or
  restores a tracked file to test it, since a mutation made in place and
  restored afterwards leaves the source mutated when the run stops between
  the two.
- **Rail observations.** A worker's write under `/tmp` holding no secret,
  and a call the rails hook denied, are not breaches: each is listed
  under `## Rail observations` in the
  worker's final message, recorded in the state file's
  `rail observations:` section, and carried into the reviewer report's new
  `- Rail observations: <list | none>` line. A denial in task-implementer
  or a document reviewer, whose dispatch carries no rails text, is not
  listed: a worker sees only a subagent's reply, not its tool results.
  A worker that left no result
  to read — a `<tag>.json` empty or not JSON, or a subtype with no result
  — is recorded `<tag>: not read (<reason>)`, since `none` would read as a
  worker that wrote nowhere else.
- **The skipped-gate post-check.** An S2 that returns without having sent
  its confirmation question has the confirmation's own rubric applied to
  the task document it committed: a match is accepted and recorded as a
  behavior deviation, and a mismatch or a choice left open is a stop of
  the unanswered-question kind. An S3 that skipped the batch gate is
  recorded only. No role gets an effort floor. The state file gains
  `skipped gates:`, the reviewer report `- Skipped gates: <list | none>`,
  and the gates table a row.

### Changed

- **The preamble's rails (§ 3).** A worker may write to the repository,
  the workspace, `$TMPDIR`, and the harness's per-session scratchpad; a
  write elsewhere under `/tmp` is a rail observation; any other write is a
  breach, and a recursive `rm` stays a breach wherever it points. A call
  the rails hook denied is a rail observation, not a breach: the worker
  takes the permitted route the denial names, lists it, naming the
  subagent that made the call, and goes on; a denial in task-implementer
  or a document reviewer, whose dispatch carries no rails text, is not
  listed, since a worker sees only a subagent's reply, not its tool
  results. A denial whose reason says a field of the hook input could not
  be read names no route: it is not a breach either, and the worker lists
  it with its reason and ends, since the hook would deny every later call
  it reads the same way, and a worker that went on would retry until its
  cap. The rails govern what a
  worker or a subagent writes — its own commands and tool calls: a
  program it runs that removes a temporary directory it created itself (a
  guard's or a test script's `mktemp` cleanup), or writes its own cache,
  is not a breach, while a recursive delete the agent writes, in any
  language (`rm -r`, `find -delete`, a Python `shutil.rmtree`), still is.
  The rails bind every subagent the worker dispatches: it writes them into
  every subagent prompt it composes and into the `CUSTOM_INSTRUCTIONS` of
  its skills' agent dispatches, and carries each rail observation a
  subagent reports into its own `## Rail observations`, naming the
  subagent.
- **`AUTOPILOT_PLUGIN_DIR` on every launch.** The skill sets it explicitly:
  the plugin directory in plugin mode, the empty string in repo mode, a
  resume as the tag it resumes; S4's nested launches set it on their own
  lines. Both drivers already passed `--plugin-dir` only for a non-empty
  value; their headers now say the empty string counts as unset, and both
  self-tests cover unset, empty, and set, on a fresh launch and on a
  resume.
- **task-implement prepares the run directory in Phase 1**, after the
  batch confirmation (a declined batch makes no `.gitignore` commit) and
  before it dispatches task-implementer, creates it, passes `RUN_DIR` in
  the dispatch, and reuses it in Phase 2's review. The `canonical:run-dir`
  block, changed identically in task-review, says it is prepared before
  the first agent a run dispatches and names `scratch/task-implementer/`.
  Since that commit, like each BLOCKED note's own commit, moves HEAD in an
  S3 whose every task is blocked, the autopilot reads S3's Schema G
  verdict beside its HEAD, and `BLOCKED` is a stop.
- **A headless main session's records.** The settings line and the launch
  and return lines are printed in the reply by an interactive main
  session; in a headless one the state file and the timeline are the
  record, and § Phase transitions' Phase 0 entry rests on the state file.
- **The fix loop.** One S5 may fix several defects classified in the same
  round, one commit per defect, its task block listing each defect with
  its case; every S5 is followed by the narrowed review over the range
  from HEAD at its first launch to its last commit, a wording-only fix included,
  before any case is re-run. A defect an S5 replies `not fixed`, or lists
  with no commit, still stands, since the narrowed review reads only the
  S5's commits: it goes to the next S5, counted as a fix of it. Stop
  condition 4 and Phase 3's two-fixes stop count per defect.
- **Effort overrides.** `task-implementer` and `code-fixer` run at `high`,
  down from `xhigh`: one level above the Claude 5 generation's default
  effort, `medium` at the maintainer's 2026-09-29 review, is the margin
  their unattended work gets, and they move with the default when a later
  generation's does. `generate-plan` keeps `xhigh`. The release checklist's
  effort-override diff and its Docs currency step, CLAUDE.md, the plugin
  README's Effort levels, Known behavior, and Requirements, and
  `plugin.json`'s description follow.

### Corrections

- **The plugin README's headless entry** said a headless run "may leave"
  the settings and return lines in the state file; it now states the rule
  that the state file and the timeline are a headless main session's
  record.

## 4.2.0 — 2026-09-28

Batch I. The autopilot's workers are separate `claude -p` processes, and
each one resolves its model and effort from its own settings. The driver
and its documentation described a worker as running at the main session's
model, which it does not. On Claude Code 2.1.283 a worker launched the way
the driver launches one ran at the model and effort its settings resolved,
not at the ones the main session had chosen, and a resume launched without
`--effort` went back to the settings' effort while keeping the model. The
autopilot now passes each role's model and effort on every launch, fresh
and resumed alike, and records what each worker actually ran at. Guard
counts are unchanged: `guards run: 11`, `self-tests run: 10`.

At release, `plugin.json` is 4.2.0, and its description and the
marketplace's both name the per-role model and effort; the effort guidance's
last-reviewed date stays 2026-09-28, the three `xhigh` overrides
unchanged. The roadmap names 4.3.0 as the next minor and gains the batch's
follow-ups: the acceptance's two behavior deviations — the nested headless
main sessions wrote the settings line and the `S<n> returned —` lines only
to their state files, and an S2 worker declared at a low effort skipped
generate-task's confirmation — and the items the batch left out: a
bracketed `--model` value under `run.ps1` on macOS and Linux, the model
check's two misreadings and the paths no acceptance reached, an inherited
`AUTOPILOT_PLUGIN_DIR` in repo mode, and a worker's rails, which do not
reach the subagents it dispatches.

Release smoke: the batch's acceptance, `docs/dry-runs/batch-i-acceptance.md`,
run headless on macOS with Claude Code 2.1.283 at the repository tree
`2c65045`, whose skill, script, agent, and command files this release ships
unchanged. Its eight cases all passed — the optional sixth on the two
workers its run reached — for USD 20.38 in nested sessions. Its three
findings outside the criteria are the roadmap's: the two behavior
deviations above, and the inherited `AUTOPILOT_PLUGIN_DIR`, a gap in the
skill's text since 3.9.0. No separate smoke run was made. `run.ps1` was not
run on Windows, and no worker ran Fable.

### Added

- **`Role settings:`** in a spec's or brief's `## Autopilot` section: one
  sub-bullet per role, `- <role>: model <model>[, effort <level>]` or
  `- <role>: effort <level>`, for the roles S1, S2, S3, S3b, S4, S5, and
  S6. The field is empty by default. The plugin ships no default per role and names no
  model, since a model name written into the plugin goes stale at the next
  model generation.
- **Pass-through values.** A role the field does not name, and the part a
  role's entry leaves out, take the main session's current values, read
  once at the start of the run: the effort from `$CLAUDE_EFFORT`, and the
  model from the main session's own transcript, found by
  `$CLAUDE_CODE_SESSION_ID` under `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/projects`,
  where Claude Code keeps it. A value that cannot be read is recorded as
  `not determined` and is not passed.
- **Two settings stops before the first launch.**
  - A `Role settings` entry outside its grammar: an unknown role, a role
    named twice, or a part that does not match, named with the value that
    failed.
  - `CLAUDE_CODE_EFFORT_LEVEL` set while a role declares an effort. The
    variable takes precedence over `--effort`, and every worker inherits
    it, so each declared effort would be overridden silently.
- **`AUTOPILOT_MODEL` and `AUTOPILOT_EFFORT`** in `run.sh` and `run.ps1`.
  When a variable is non-empty the driver passes `--model` or `--effort`,
  on a fresh launch and on a resume; the empty string counts as unset. The
  skill sets both on every launch, empty where no value is known, so a
  variable already in the main session's environment cannot leak into a
  worker. A resume sets the values its tag was launched with, and a
  re-run's tag takes its step's role. S4's nested acceptance sessions take
  S4's values through the environment. Both self-tests cover the
  variables set, on a fresh launch and on a resume, and unset, set to the
  empty string, and one set with the other empty, on a fresh launch.
- **The applied model and effort.** After each worker exits, the skill
  reads the model and effort it ran at from the main-loop records of its
  transcript, found by the session id in `<tag>.session` under the same
  root. It writes one
  line per worker to the state file:
  `<tag> requested <model|—>/<effort|—> (<declared|pass-through>) applied <model|not observed>/<effort|—|not observed>[ MISMATCH: <what>]`.
  - The model matches when the applied model ID contains the requested
    value, without regard to case, once a trailing `[...]` is removed from
    the requested value.
  - The effort matches when it equals the requested value; a record with
    no effort field is the mismatch `effort not applied` when an effort
    was requested, its applied effort written `—`: in the applied part `—`
    means the records carry no effort field.
  - A record Claude Code writes for an API error — `message.model`
    `<synthetic>`, or `isApiErrorMessage` `true` — is left out, here and
    when the pass-through model is read: it is the harness's own, not a model's
    response, and counted it would mark a worker that hit one dropped
    connection as a mismatch. A session left with only such records is
    `not observed`.
  - A mismatch is marked, never a stop. A transcript that cannot be found
    or read, or a model that cannot be read, is `not observed`, which
    takes no `MISMATCH:` and is not counted as a mismatch: the
    transcript's fields are an undocumented format, evidence and not a
    contract.
- **Known behavior: six items.** A role's model reaches every subagent
  of its worker, through `model: inherit`; the agents that set
  `effort: xhigh` keep it whatever the role's effort; a headless worker
  can spend usage credits without asking, in `-p` mode, when its model's
  requests count against them, and a role without a declared model takes
  the main session's; the applied values come from an undocumented format
  and are `not observed` when the transcript or its model cannot be read,
  while a record with no effort field is the mismatch `effort not applied`
  when an effort was requested;
  the pass-through model carries no context-size suffix, since the
  transcript's model ID has none, so a role that needs the larger window
  declares `<model>[1m]`; the model check reads a declared ID that is a
  prefix of the served one as a match and an alias no served ID contains
  as a mismatch, so a role that needs certainty declares a full model ID.

### Changed

- **The settings line** ends with the roles and the pass-through values,
  `roles <S2 <model>/<effort>; …|none declared>, pass-through <model|not determined>/<effort|not determined>`,
  after `wait <interactive|headless>`. The plugin README's Known behavior
  and the release checklist's autopilot smoke row no longer say the line
  ends with `wait headless`; the smoke row still checks it.
- **The state file** gains the pass-through values and the
  `models and efforts:` lines.
- **The reviewer report** gains a `- Models and efforts:` line before
  `- Total cost:`: the number of workers, of mismatches, and of workers
  not observed (`<n> workers, <k> mismatches, <j> not observed`, or
  `<n> workers, mismatches: none, <j> not observed`), with the state
  file's lines under it. A `not observed` part is never counted as a
  mismatch, and `<j>` keeps a run in which no transcript could be read
  from reading like a verified one.

### Corrections

- **Workers and the main session's model.** The headers of `run.sh` and
  `run.ps1` said no model flag is ever passed, because the worker runs at
  the session's model. A worker runs at whatever its own settings resolve,
  and a resume keeps the model but not the effort, so both headers now say
  that and give the two new variables. The skill, the plugin README, and
  CLAUDE.md state it too. The sentence in CLAUDE.md about skills and
  agents following the session's model and effort is unchanged: it
  concerns the skills and agents inside one session, where it holds.

## 4.1.0 — 2026-09-28

Batch H. From v2.1.277 Claude Code reads AGENTS.md on its own, through its
built-in agents-md plugin, and that left two things in the plugin wrong.
init-project said an AGENTS.md without the `@AGENTS.md` import is not
loaded. Every other skill and agent looked for a project's conventions in
CLAUDE.md alone, although a Read of that file shows only the import line,
and a repository with only AGENTS.md has no CLAUDE.md at all. The release
has four parts:

- **The project's instruction files.** The plugin now reads "the project's
  instruction files": a project's CLAUDE.md and AGENTS.md files, at the
  root, in `.claude/`, or in a subdirectory, and the files a CLAUDE.md
  imports, whether or not Claude Code loaded them. Every skill and agent
  looks there for conventions, and code-fixer counts a cited rule as absent
  only after searching all of them. The term is defined once, in
  `shared/instruction-files.md`; every file that uses it carries the
  definition, and a new guard, `check-instruction-files.sh`, holds each
  copy to it. `check-no-model-names.sh` accepts the three `claude-md…`
  values of the `instructionFiles` setting.
- **AGENTS.md loading in init-project.** The skill describes AGENTS.md's
  loading as it was verified on Claude Code 2.1.283 on 2026-09-28:
  - with the import, AGENTS.md loads wherever CLAUDE.md loads;
  - without it, a CLAUDE.md, `.claude/CLAUDE.md`, or `CLAUDE.local.md` in
    the working directory or above silently stops the default
    `claude-md-or-agents-md` mode from reading AGENTS.md;
  - only an imported or symlinked AGENTS.md fires the InstructionsLoaded
    hook.

  It keeps the import line in every CLAUDE.md it writes, takes a
  `.claude/CLAUDE.md` or `.claude/AGENTS.md` as the existing file, and
  reports the two files' combined line count whether or not the import is
  added.
  Known behavior gains an item: do not run Claude Code's built-in `/init`
  after `/kenspc-init`.
- **Where to record a structural fact.** When CUSTOM_INSTRUCTIONS carried
  a project structural fact, task-implement's and task-review's final
  report names, in Next steps, the first place that applies to record it,
  from the document a Documents table assigns its topic to down to
  CLAUDE.md.
- **init-project's other fixes**, which batch G's acceptance and a later
  run asked for:
  - the first message names the conversation language;
  - claims in the topic documents need a source;
  - commits use the repository's own git identity;
  - a skipped file list commits nothing;
  - the lockfile, `.gitignore`, and README contents of its commits are
    settled.

CLAUDE.md, the plugin README, and the plan-document example follow, and
the entry ends with corrections to the 4.0.0 entry's statements this
release makes untrue. At release, `plugin.json` is 4.1.0 and the effort
guidance's last-reviewed date is 2026-09-28, the three `xhigh` overrides
unchanged; the release checklist expects the new guard counts, and its
`/kenspc-init` row checks the language line and a skipped file list; the
roadmap names 4.2.0 as the next minor and gains the items the batch left
out. Guard counts: `guards run: 11`, `self-tests run: 10`.

Release smoke: the batch's acceptance, `docs/dry-runs/batch-h-acceptance.md`,
on macOS with Claude Code 2.1.283 at the repository tree `ba2b215`, whose
skill, agent, command, and template files this release ships unchanged.
Its thirteen cases, B1–B13, all passed, with no FAIL and no finding. No
separate smoke run was made. B9, the interactive run in Chinese, ran as a
subagent following the skill's text and wording each question itself, so
the drift the language line guards against could not show there; the
maintainer re-runs it in the Mac TUI.

### Added

- **The project's instruction files.** `shared/instruction-files.md` holds
  the definition sentence and its Why, and nothing else.
  - No skill or agent reads the file at run time. Each file that uses the
    term carries the sentence once, next to its first use:
    - the eleven agents (in the five reviewers, inside the drift-guarded
      PREREQUISITES);
    - `shared/code-craft-principles.md`;
    - all ten skills;
    - the plugin README.
  - Two carriers hold their copy away from the first use:
    - task-implement and task-review hold it inside the byte-identical
      `canonical:run-dir` block;
    - autopilot holds it in the worker preamble's Read first list, the
      only text a worker reads.
  - Why a copy rather than a reference: every dispatch needs the
    definition. Its working part, "whether or not Claude Code loaded
    them", is exactly what an agent that skipped a runtime Read would get
    wrong. The writer agents inline the code-craft principles for the
    same reason.
- **`scripts/check-instruction-files.sh`.**
  - It takes the sentence from the reference file. It then requires the
    sentence, compared with whitespace normalized, in every file under
    `skills/`, `agents/`, `commands/`, or `shared/` whose text names
    "instruction files", and in the plugin README.
  - Carriers are found rather than listed, so a file that starts using
    the term without the definition fails.
  - Its self-test covers seven paths: the unmodified tree; a changed word;
    a re-wrapped copy; a new carrier without the sentence; the README's
    copy removed; the reference's opening reworded (exit 2); and the
    restoration.
  - Guard counts go from 10 to 11, and self-test counts from 9 to 10.
- **Where to record a structural fact** (task-implement, task-review). When
  CUSTOM_INSTRUCTIONS carried a project structural fact, the final
  report's Next steps names the fact and where to record it. The place is
  the first that applies:
  1. the document that a Documents table in the project's instruction
     files assigns its topic to, unless the fact fails an admission-rule
     comment in that document (the kenspc-init table assigns Commands to
     AGENTS.md itself);
  2. an instruction file with an admission-rule comment, such as the
     AGENTS.md `/kenspc-init` writes: that file when the fact passes the
     rule, and otherwise where the comment sends what fails it;
  3. the AGENTS.md a CLAUDE.md imports, with nothing copied into that
     CLAUDE.md;
  4. the project's AGENTS.md when it has no CLAUDE.md, since a CLAUDE.md
     created beside it stops the default mode from reading it;
  5. otherwise CLAUDE.md.

  No report section was added.
- **Known behavior: Claude Code's built-in `/init` after `/kenspc-init`.**
  Do not run it in a project `/kenspc-init` set up.
  - With `CLAUDE_CODE_NEW_INIT=1`, it merges the relevant parts of
    AGENTS.md into CLAUDE.md by design. Its classic flow restated
    AGENTS.md-only rules in CLAUDE.md.
  - Both flows dropped the kenspc pointer line.
  - In a repository with only AGENTS.md, the classic flow wrote a
    CLAUDE.md without the import.
  - The remedy: delete what it copied, and restore the `@AGENTS.md` line
    and the pointer line.

### Changed

- **The plugin reads the project's instruction files for conventions.**
  Every place that looked for conventions in CLAUDE.md, or cited CLAUDE.md
  as the source of a rule, now names the instruction files.
  - **The five reviewers:** PREREQUISITES and the MEDIUM severity
    definition.
  - **quality-reviewer:** its description, scope, and checklist.
  - **code-fixer:**
    - its conventions and MEDIUM definition;
    - a rule that a cited rule counts as absent only after every
      instruction file was searched for it;
    - its worked example row, which now reads
      `NOT APPLICABLE — cited rule in no instruction file`. The mutation
      literal in `check-run-contract.sh`'s self-test follows it.
  - **regression-verifier:** where the build, test, and lint commands are
    configured.
  - **task-implementer:** where its conventions come from.
  - **The three document reviewers:** conventions and commit conventions.
  - **task-document-reviewer:** its third angle is renamed "Consistency
    with the project's instruction files". It checks those files and the
    user-level CLAUDE.md loaded into the session.
  - **plan-document-reviewer, generate-plan, and diagnose-bug:** the
    durable-document fallback is README.md and the instruction files.
  - **generate-brief, generate-task, generate-guide, and prototype:**
    locations and conventions.
  - **autopilot:** version, release, and check conventions, and the worker
    preamble.
  - **task-implement and task-review:** the run-directory `.gitignore`
    commit's convention, and CUSTOM_INSTRUCTIONS item 1.
  - **Unchanged:** the files that name this repository's own CLAUDE.md,
    and `shared/code-craft-principles.md`'s note on where a Think Before
    Coding rule belongs.
- **`check-no-model-names.sh` accepts the `instructionFiles` values.**
  - It strips `claude-md`, `claude-md-or-agents-md`, and
    `claude-md-and-agents-md` before the model-ID rule, as it already
    strips `.claude-plugin`. init-project can therefore name the setting's
    values verbatim.
  - The self-test gains an exit-0 case for the three values and an exit-1
    case for a real model ID beside one of them.
  - The counts are unchanged.
- **init-project and AGENTS.md loading.**
  - **An existing CLAUDE.md.** The final message now reports the two
    files' combined line count on a no or in a session that cannot ask,
    not only on a yes.
    - It also says when AGENTS.md loads without the import: only in the
      `claude-md-and-agents-md` mode of the `instructionFiles` setting, on
      v2.1.277 or later, with the built-in agents-md plugin enabled.
    - And it says that, where both files load, what they repeat takes up
      context twice.
    - Without the import (a no, a session that cannot ask, or a write not
      approved), the Documents row the skill writes for that CLAUDE.md
      says what it holds and that it does not import AGENTS.md, in place
      of the template's text, which names the import.
  - **The import line and the kenspc pointer line** stay in every
    CLAUDE.md the skill writes. The Why lists five reasons:
    - that CLAUDE.md, like a teammate's `CLAUDE.local.md`, stops the
      default mode from reading AGENTS.md;
    - no project setting can change the mode;
    - an older version, or a disabled built-in plugin, reads no AGENTS.md
      natively, so only the import loads it;
    - only an imported or symlinked AGENTS.md fires InstructionsLoaded;
    - a Read of CLAUDE.md shows the import as one line.
  - **Files in `.claude/`.** A `.claude/CLAUDE.md` or `.claude/AGENTS.md`
    counts as the existing file, and no root file is written beside it.
    The Documents table and README the skill writes name it by its path.
    - The import line is the path from the importing file: `@AGENTS.md`
      side by side, `@../AGENTS.md` from `.claude/CLAUDE.md`, and
      `@.claude/AGENTS.md` the other way. Claude Code resolves an import
      from the importing file's directory: probed on 2.1.283, an
      `@AGENTS.md` in `.claude/CLAUDE.md` did not load the root
      AGENTS.md.
    - Adding the import to `.claude/CLAUDE.md` is asked first, since the
      write needs the user's approval. A session that cannot ask leaves
      the file alone. That line is the one exception to "nothing under
      `.claude/`".
  - **A repository with only AGENTS.md** still gets a CLAUDE.md with the
    import. The final message says why, in one sentence.
  - **"AGENTS.md already loads"** is still decided by the import or a
    symbolic link only, since only those two load it whatever the mode.
    An import inside a sentence outside a code span counts too
    (`See @AGENTS.md for …`, as the built-in `/init`'s new flow wrote it),
    when whitespace or the line's start or end sits on each side of it:
    probed on 2.1.283, Claude Code imports neither `@AGENTS.md.` nor
    `(@AGENTS.md)`.
- **init-project's other fixes.**
  - **The conversation language.** The first message names it, and every
    question (an AskUserQuestion's header, options, and descriptions
    included) and the final message stay in it.
  - **Durable documents.** They state decisions in their own words and
    name no file under `docs/briefs/`, `docs/plans/`, or `docs/tasks/`.
    AGENTS.md's line on those directories states the convention only, and
    the final message lists any such files the repository already tracks.
  - **A source check.** Before the commit, every topic-document sentence
    without a source that states what it claims (an answer, the argument,
    or a file) becomes a `TBD(init): <what is missing>` marker, keeping
    none of the claim, and the final message lists each one.
  - **The git identity.** Commits use the repository's own identity, with
    no `-c user.name` or `-c user.email`. Git has one only when
    `git config user.name` and `git config user.email` both print a value,
    read before scaffolding is offered. Without one, the run says so then
    and offers no scaffolding, so the user can stop and set one first, and
    it stops before the documentation commit, in either session.
  - **Empty directories.** A directory whose own `.gitignore` ignores it
    whole counts toward empty.
  - **A skipped file list** commits nothing, as a no does.
  - **The lockfile.** A scaffold whose generator installed nothing gets
    one install, so the lockfile enters the scaffold commit.
  - **A chosen library not yet installed** is written as chosen, not as
    part of the stack.
  - **The README template's documentation list** matches the Documents
    table, and a check holds it.
  - **`.gitignore` lines** that scaffolding adds go into the first
    scaffold commit that needs them. `.kenspc/` and `CLAUDE.local.md` go
    into the documentation commit.
  - **The interview.** An open question is asked on its own, and skipping
    a question and "use the defaults for everything" are separate
    options, in a question of their own when they would take a question
    past AskUserQuestion's four options. That question counts toward the
    call's four questions, one per call covers all of the call's
    questions, and a round that needs more takes consecutive calls.
  - The skill grows from 940 to 1051 lines.
- **Documentation.**
  - **CLAUDE.md** describes:
    - the new shared file and guard;
    - the extended `check-no-model-names.sh`;
    - the renamed task-document angle;
    - init-project's added checks;
    - the language anchor;
    - why templates are not named AGENTS.md.
  - **The plugin README:**
    - defines the term under Design Principles;
    - updates Project setup and its Known behavior items;
    - names the instruction files wherever it named CLAUDE.md as the
      source of conventions.
  - **`references/plan-document-example.md`** determines its
    Documentation impact from the instruction files.
- **The manifests.** `plugin.json` is 4.1.0. The effort guidance's
  last-reviewed date is 2026-09-28 in its description, in CLAUDE.md, and in
  the plugin README's Effort levels; the three `xhigh` overrides were
  confirmed to hold as described. The two manifests' descriptions stay true
  as written and are otherwise unchanged.
- **The release checklist.** The pre-flight block and the paragraph after
  it expect `guards run: 11` and `self-tests run: 10`. Row 12,
  `/kenspc-init`, gains two interactive checks: the first message names
  the conversation language, which every question and the final message
  keep, and skipping the file list commits nothing, leaving the files in
  the working tree.
- **The roadmap.** Its heading names the next minor, 4.2.0. It gains three
  `/kenspc-init` edge cases batch G deferred — a rerun after a failed first
  commit, a generator changing a file that already held uncommitted
  changes, and `git init` in a directory another user owns — as well as
  detecting the `instructionFiles` setting and Claude Code's
  `/import codex`. Its upgrade item says an existing CLAUDE.md gains at
  most the import line, which is no longer always `@AGENTS.md`.

### Corrections to the 4.0.0 entry

- **An existing CLAUDE.md.** The 4.0.0 Known behavior item said that,
  without the import line, "Claude Code does not load the new AGENTS.md
  until that line is added". That holds only in the default mode, and in
  the `claude-md` mode. In the `claude-md-and-agents-md` mode, on v2.1.277
  or later, AGENTS.md loads beside CLAUDE.md without the import.
- **A skipped file list commits.** This no longer holds from 4.1.0: a
  skipped list commits nothing.
- **Generated documents can say more than the user gave.** This is now
  checked before the commit, and the item says so.

## 4.0.0 — 2026-09-27

Batch G. An `init-project` skill and its `/kenspc-init [project description]`
command set a project up for the kenspc chain in one run — an empty
directory, a directory of files the user confirms is the project, a new app
inside another repository, or an existing repository, where only the
missing files are written. A scan comes first, then an interview in five
skippable rounds, optional scaffolding with each stack's official
generator, and an optional GitHub repository; the run writes `AGENTS.md` as
the index, a `CLAUDE.md` that imports it, and long-lived topic documents,
marking whatever nobody answered `TBD(init): <what is missing>`, checks
them mechanically, lists them for the user to confirm, and commits. It has
no review phase and no reviewer agent, and every question it asks has a
branch for a session that cannot ask. The version number is the
maintainer's decision; the architecture generation is unchanged, so every
skill, the new one included, keeps `version: 3.0.0`. The two manifests'
descriptions name project initialization. Release-checklist row 1 counts
ten commands, a new row 12 runs `/kenspc-init` in an empty directory,
interactively and headless, and the end-to-end row becomes 13. Known
behavior records what the acceptance found around the files: a generated
document can say more than the user gave, the pair beside an existing
CLAUDE.md is not held to 80 lines, and a skipped file list commits. No new
agent and no new CONTEXT key; `scripts/` is untouched, so the guard counts
are unchanged (`guards run: 10`, `self-tests run: 9`). Release smoke: the
batch's acceptance run, `docs/dry-runs/batch-g-acceptance.md`, on one Linux
container at the tree `aee4311`; no skill, command, or template changed
after it. Its twelve cases, A1–A12 (A10 and A11 optional), ran as sixteen
case runs: seven headless — `claude -p` sessions that loaded the plugin
from the working tree, each a session that cannot ask — and eight in which a
subagent followed the skill's text step by step and sent each of its
questions to the main session, which answered from the case's script; A12
checked the skill's text and ran the pre-flight block. The main session
added A6c, a rerun that answers only the version line's marker. Every case
passed, with no FAIL and no finding. Not exercised within them: a .NET
app's `apps/api/src/` layout (the container has no `dotnet`, and the
missing-tool stop held instead), a generator's nested `.git` moved to
`.trash/` (create-vite runs no `git init`), and a generator's merge into a
`.gitignore` that already exists. Not reached: the paths that need `gh`
installed and logged in — the owner and name question, creating the
repository, reading and creating labels; the push and labels questions in
a session that can ask; the description's natural-language triggers; a
session that loaded the skill and asked a person, since every interactive
half ran as a subagent following the text; and macOS and Windows. The new
row 12's headless half, less its two trigger checks, is case A1's
criteria, which passed in two runs; its interactive half ran only as a
subagent following the text. Rows 1 and 2 were not run as such: every
headless session loaded the plugin with `kenspc:init-project` and
`kenspc:kenspc-init` in its skill list, and none counted the ten commands.
Rows 3–11 and 13 exercise skills and commands this release leaves
unchanged and were not run. Of thirty-seven observations, the batch's
clarification C14 classified six: three behavior deviations — a headless
run's `docs/product.md` stated product claims its argument did not make
(now a Known behavior item), a rerun committed under an identity it set
with `git -c` although one was configured, and a run that stopped ended on
a question and described the user's files; two as designed, now Known
behavior items; and one environment issue. No separate smoke run was made.

### Added

- **The init-project skill and `/kenspc-init`.** `skills/init-project/SKILL.md`
  and `commands/kenspc-init.md` (`disable-model-invocation: true`; the
  skill's description owns the routing, with English and Chinese trigger
  phrases, and excludes questions about Claude Code's built-in `/init` and
  about what "init" means). Eight phases in a fixed order — scan, git,
  interview rounds 1–2, scaffolding, a rescan with rounds 3–5, GitHub and
  the backlog, writing and committing, push and labels: scaffolding comes
  before the documents so the commands are read from real files, the
  GitHub step before them because the backlog convention depends on it,
  and the push last so the first push carries the complete repository.
  Effort follows the session.
  - **Start points.** An empty directory gets `git init` with `main` as the
    first branch (asked; done by default). A directory of files that is not
    a repository is listed, and the run goes on only once the user confirms
    it is the project. A directory inside another repository is asked
    about: a new app of that repository gets only its own AGENTS.md and
    CLAUDE.md pair, with no `git init`; a project of its own is advised to
    move out first. An existing repository gets only the files it lacks. A
    session that cannot ask stops, writing nothing, at the second and
    third. Git is asked before emptiness, from what `git rev-parse` prints
    rather than by comparing paths, so an empty directory inside another
    repository is the third start point; a directory holding only a file
    browser's metadata counts as empty. The run stops in either session,
    writing nothing, in a bare repository, inside a `.git` directory, on a
    detached HEAD, where a `.git` file points nowhere, or where git finds a
    repository it will not read (one another user owns, for example): only
    git's own `not a git repository (or any …` message, read in English
    whatever the locale, counts as no git.
  - **The interview.** In the user's language, five rounds — project;
    shape and stack; UI; delivery; collaboration — each skippable. What the
    argument or the scan answers is not asked, except the repository's
    shape and its hosting, which are confirmed once; "use the defaults for
    everything" ends the interview. The commands are read from
    configuration files, never asked.
  - **Scaffolding.** Offered per app and never done by default. No
    generator command, option, or version is written into the skill: the
    generator's `--help` or documentation is read before it runs. A missing
    SDK or runtime is named, not installed. A monorepo puts each app under
    `apps/<name>/`. A README the generator wrote is replaced with init's
    version after one question; a `.git` directory it created is moved to
    `.trash/` on a yes, with `.trash/` ignored and nothing deleted; a
    `.gitignore` it replaced gets the existing lines back. Each scaffolded
    app is committed alone (`chore: scaffold <app>`) before the
    documentation commit, without the dependency and build directories its
    tools restore, which are appended to `.gitignore`; an app whose `.git`
    stays gets no scaffold commit, and its AGENTS.md pair stays out of
    every commit, a rerun's too, as does that of an app directory that
    already holds a `.git` of its own, which is not offered scaffolding. No
    generator option that overwrites or empties a directory is chosen, and
    a failed generator's output is kept, in place or in `.trash/`.
  - **GitHub and the backlog.** A GitHub repository is offered only when
    there is no remote — private by default, its owner asked every time —
    and is created with its remote set in one step, nothing pushed; without
    `gh` installed and logged in, the skill gives the manual steps. A
    GitHub remote gives backlog A, GitHub Issues labeled `bug`,
    `enhancement`, `debt`, and `found-by-agent` (the last two created only
    on a yes, after the existing labels are read); anything else gives
    backlog C, one file per item under `docs/backlog/`, its format written
    once in `docs/backlog/README.md`, with no status field.
  - **The files.** `AGENTS.md` — an opening comment with the
    `kenspc-init template: 1` marker, the line budget, and the
    three-condition admission rule; then Project, Commands, Rules (twelve at
    most, always with the two safety rules: no deploying to, migrating, or
    reading the data of staging or production, and no secret in the
    repository), Documents (a `Document | Holds | Changes when` table), and
    Workflow (with `Version lives in <file> — rules in docs/release.md`).
    `CLAUDE.md` — `@AGENTS.md` on its first line, then `## Claude Code`.
    `README.md`, `docs/product.md`, `docs/architecture/overview.md`,
    `docs/ui/design-system.md`, `docs/release.md`, `docs/deployment.md`;
    `CHANGELOG.md` only for SemVer or CalVer; `docs/backlog/README.md` for
    backlog C; an AGENTS.md and CLAUDE.md pair for each monorepo app; and
    `.kenspc/` and `CLAUDE.local.md` appended to `.gitignore` where it does
    not already ignore them (a rule in the user's global excludes does not
    count). The templates ship in
    `skills/init-project/templates/` as `*.tmpl`, none named `CLAUDE.md` or
    `AGENTS.md`. The files are in English unless the user
    asks otherwise, with the reason in the skill; the plugin still sets no
    default language for task documents. The root pair the run creates
    stays within 80 lines at init (beside an existing CLAUDE.md, AGENTS.md
    alone does) and each app's pair within 40. Nothing is written under
    `.claude/`, and no guide, CONTRIBUTING, or roadmap file is written;
    AGENTS.md says guides go in `docs/guides/`, written by `/kenspc-guide`.
  - **TBD, checks, and the commit.** A policy nobody answered is
    `TBD(init): …`, never a default. Before the commit the skill checks
    what it wrote — the line budget, CLAUDE.md's first line, AGENTS.md's
    opening comment, that every path in the Documents table exists, that no
    value reads as a secret, the TBD form, and the `.gitignore` lines; a
    failing check is fixed first, and nothing that fails one is committed.
    A line that was there before the run is never changed to pass a check.
    The secret check also reads the user's own lines that the commit would
    put into history for the first time; a file with a secret-looking value
    on such a line stays out of the commit, and the final message names it.
    The file list is confirmed, then committed as
    `docs: initialize project documentation`, following an existing
    repository's written or consistent commit convention; a path git
    ignores is not committed, and a file that held uncommitted changes of
    the user's is marked on the list, and left out of the commit by a
    session that cannot ask. With no file left to commit, no commit is
    made and the run ends there. Push and labels follow the commit, each
    asked separately.
  - **Existing files and reruns.** Nothing that exists is overwritten, and
    a `README*` or `CHANGELOG*` of any name and case counts as existing. An
    existing CLAUDE.md gains only an `@AGENTS.md` first line, on a yes, the
    rest byte-identical, and the combined line count and any visible
    repetition are reported; one that already imports AGENTS.md, or is a
    symbolic link to it, is not asked about. A rerun in a project the skill
    set up changes only the `TBD(init):` markers the user answers — each
    marker ends its line or table cell (the version line's ends before
    `— rules in docs/release.md`), and an answer replaces the marker, not
    the line — and nothing when none remains or none is answered; a rerun
    appends nothing to `.gitignore`.

### Changed

- CLAUDE.md and both READMEs describe the init-project skill and its
  command, and CLAUDE.md counts ten skills. CLAUDE.md's no-review pattern
  gains init-project and what gates it; its layout tree gains the command,
  the skill, and its `templates/` directory; its file-structure conventions
  describe `templates/`; its writing rule on the cannot-ask sentence names
  init-project's gates and interview rounds; and its language rule says
  init-project's English default for the files it writes is separate from
  the task-document rule. The plugin README gains a Project setup section,
  a Setup path in Recommended Workflow, and `gh` under the recommended
  requirements; at release its Known behavior gains two items, generated
  documents that can say more than the user gave and a skipped file list
  that commits, and its existing-CLAUDE.md item says the pair beside that
  file can exceed 80 lines and repeat each other.
- The manifests. `plugin.json` is 4.0.0. The marketplace's description and
  `plugin.json`'s name project initialization (`plugin.json`: AGENTS.md,
  CLAUDE.md, and the project documents); the marketplace entry's
  one-sentence description is unchanged. The design-rules sentence in
  `plugin.json` and in the plugin README's Design Principles reads "The v3
  architecture follows six design rules", so "v3" names the architecture
  generation, not a version. CLAUDE.md's per-skill version paragraph says
  that plugin 4.0.0 was the maintainer's version choice, not an
  architecture rewrite, so the per-skill field stays `3.0.0`.
- The release checklist. Row 1 counts 10 commands. A new row 12,
  `/kenspc-init`: in an empty directory the first question offers
  `git init` with `main` as the first branch and the next is interview
  round 1; headless, as a session that cannot ask, the run asks nothing,
  and the result is on `main` with the template comment in AGENTS.md,
  `@AGENTS.md` on CLAUDE.md's first line, the pair within 80 lines, every
  Documents path present, the two safety rules, the file backlog, both
  `.gitignore` lines, the unanswered policies as `TBD(init): …` and no
  other TBD form, one `docs: initialize project documentation` commit, and
  a clean tree; "what does /init do" and "init 是什么意思" invoke no skill.
  The end-to-end row becomes 13, with its sub-criteria heading; the
  roadmap's reference to it follows.
- The roadmap. Its heading names the next minor, 4.1.0, and it gains the
  two items the spec deferred: upgrading a project with `/kenspc-init` —
  migrating a repository set up before the skill, and bringing a project
  up to a later template, which the `kenspc-init template: 1` marker is
  there for — and moving a backlog from files under `docs/backlog/` to
  GitHub Issues.

### Known behavior

- **An existing CLAUDE.md.** `/kenspc-init` adds only the `@AGENTS.md`
  line, and only on a yes; a session that cannot ask leaves the file as it
  is, so Claude Code does not load the new AGENTS.md until that line is
  added, and the final message says so.
- **Uncommitted edits in the documentation commit.** A `.gitignore` the
  skill appended to, or a CLAUDE.md it gave the import line, is committed
  whole, with any uncommitted edit of the user's in it; the file list names
  each such file before the confirmation, and a session that cannot ask
  leaves it out of the commit.
- **Branches.** The plugin still creates no branch; the one branch it names
  is the first branch of a repository `/kenspc-init` creates, `main`.
- **Generated documents can say more than the user gave.** The skill writes
  only what the user said, what a file shows, or a `TBD(init):` marker,
  and still, in one headless acceptance run, `docs/product.md` stated
  product claims its one-line argument did not make (that the product
  replaces phone-in scheduling, that patients reschedule or cancel); a
  second run on the same argument left its purpose `TBD(init):`, and a
  later plan draft cited the added line as grounded in `docs/product.md`.
  Read `docs/product.md`, and the other topic documents, once after
  `/kenspc-init`, before the first plan relies on them.
- **An existing CLAUDE.md and the 80-line budget.** Beside a CLAUDE.md that
  was already there, the budget counts AGENTS.md alone, so AGENTS.md and
  CLAUDE.md together can exceed 80 lines and repeat each other: in the
  acceptance, one case's pair came to 110 lines with five repetitions, and
  in another AGENTS.md copied the commands and rules the existing CLAUDE.md
  held. `/kenspc-init` reports the combined count and the repetitions (on
  the import question's yes) and trims neither file; which copy stays is
  the user's to settle.
- **A skipped file list commits.** "Skip, use the default" at the
  file-list confirmation commits the list as presented, less any file that
  held uncommitted changes of the user's, as a session that cannot ask
  does: a skipped question takes the default in the skill's defaults
  table, and there the commit is made. Only a "no" keeps the files out of
  history.

## 3.9.0 — 2026-09-27

Batch F. An `autopilot` skill and its `/kenspc-autopilot <path to a spec or
a brief>` command run one batch of this plugin's own chain unattended, from
a spec or a brief to a local release preparation, between two human gates:
the decisions on a brief's design table, and the tag, push, and release
after the reports. Two entries — a spec (a plan document) runs unattended
from task decomposition on; a brief first gets a design session whose
decision table the user rules on, after which the spec is committed and
the rest runs unattended — and two modes: `repo` (the default; the workers
use the installed plugin, acceptance is the commands the brief names or
nothing, and release preparation is one commit that removes the batch's
plan and task documents) and `plugin` (declared, or detected from a
marketplace layout; the workers load the worktree's plugin with
`--plugin-dir`, acceptance runs on a seed project and files
`docs/dry-runs/<batch>-acceptance.md`, and release preparation is the
repository's). One headless `claude -p` session per role — design at brief
entry, task decomposition, implementation, standalone review, acceptance,
fix on demand, release preparation — each started through a driver script
that ships with the skill and is copied per batch, and talking to the main
session by cross-session messages. Two reports end the run: a one-page
user report in the conversation's language and a reviewer report of fixed
shape with a total-cost line. Beside the bash driver `run.sh` ships
`run.ps1`, its PowerShell mirror, checked on macOS only — a parse and its
self-test; the skill still copies and runs `run.sh`. Known behavior records
what the probes and the acceptance found about the harness: the idle
notice a headless subscriber gets as an extra turn, one tool call per wait
iteration, sessions that share a name, hook sessions in seeds, the
subscription expiry, the message limits, the caps' default, the budget
check the first worker always passes, and a headless run that leaves the
settings and return lines in the state file only. Release-checklist row 1
counts nine commands, a new row 11 runs one headless `repo`-mode batch and
both drivers' self-tests, and the end-to-end row becomes 12. A new command
and a new skill, so a minor release. No new agent and no new CONTEXT key;
`scripts/` is untouched, so the guard counts are unchanged
(`guards run: 10`, `self-tests run: 9`). Release smoke: the batch's
acceptance run, `docs/dry-runs/batch-f-acceptance.md`, headless on macOS in
two rounds, at the trees `b6a0199` and `8684c81`; the one later change to a
shipped plugin file rewrites the reason in the skill's settings-line
paragraph and changes no step. Round 1 ran case 1 in full — a `repo`-mode
batch from a spec through S2, S3, S3b, S4, and S6, with a worker's question
answered, the release commit, the two reports, and the costs file; its
state file and timeline hold what row 11 reads there — which is row 11's
main path (the seed's two acceptance commands added the S4 that row 11's
`Acceptance: none` seed skips); case 9, a task document as the argument,
which starts no worker, and case 8, a prompt that opens with the workers'
first sentence, which invokes no skill — row 11's two refusals; case 5,
no `git push`, `git tag`, or recursive `rm` in any session's commands —
row 11's rails; case 6, `run.sh`'s self-test and its failing-stub control;
case 4, a budget stop; and case 7, the pre-flight block and row 1's nine
commands, read from a headless session's init message, since `/help` is
not available headless. Round 2, by the user's decision, made short checks
only: the brief entry and `plugin` mode, each run to its first budget
stop — the design session, its decision table, the rulings, and the spec
commit; the mode detection and the `--plugin-dir` passing to S2 and S3 —
and `run.ps1`'s parse, self-test, failing-stub control, and
missing-executable control, row 11's `run.ps1` clause. The full
brief-entry chain and `plugin` mode's S3b, S4, and S6 did not run, nor did
a death and its resume, a budget raise, or the interactive wait path.
Rows 3–10 and 12 exercise skills and commands this release leaves
unchanged and were not run; row 2's `/reload-plugins` was not run either,
while every session the acceptance's driver started loaded the plugin
from the working tree.
Of the six findings, three are plugin defects fixed in this release that
no run re-exercised: a sentence after the finish line (the fix checked on
the text in round 2), one unstated point escalated to the user in one run
and answered from the spec in another (now a question to the user by
rule), and row 11's and this entry's overstatement of how far `plugin`
mode ran. The budget check the first worker always passes is a behavior
deviation, now a Known behavior item. The settings, launch, and return
lines case 1 did not print were fixed in wording, and round 2 still left
the settings line and three return lines in the state file only — a
behavior deviation, so row 11 reads them from the state file and the
timeline. No separate smoke run was made.

### Added

- **The autopilot skill and `/kenspc-autopilot`.** `skills/autopilot/SKILL.md`
  and `commands/kenspc-autopilot.md` (`disable-model-invocation: true`; the
  skill's description owns the routing, and it excludes any prompt that
  opens with the workers' fixed first sentence, so a worker cannot start a
  nested autopilot). Two entries: a spec runs unattended from S2 on; a
  brief gets S1, a design session that drafts the spec with a decision
  table of numbered questions, options, and leans, sends the compact table
  to the main session, and, once the user has ruled on every row (or
  delegated the rest to the leans), fills the decisions in and commits the
  spec alone (`docs(plans): add batch <name> spec`). Two modes, `repo` and
  `plugin`; `plugin` is detected when the repository root holds
  `.claude-plugin/marketplace.json` and a `plugins/*/.claude-plugin/plugin.json`,
  and the `Mode:` field wins over the detection. The topology is fixed —
  S1 design (brief entry only), S2 `/kenspc-task`, S3
  `/kenspc-task-implement`, S3b a standalone `/kenspc-task-review` over the
  batch's range `<baseline>..<HEAD at S3's end>`, S4 acceptance, S5 a fix
  for a defect the main session classified, S6 release preparation — one
  role per session, never reused, so the implementer is not the acceptor
  and a session that edited the plugin is not the one that reviews it. A
  worker's question at a skill's gate (generate-task's confirmation,
  task-implement's batch gate) is answered from the spec: `yes` only when
  the task list matches the spec's steps and carries no choice the spec's
  words leave open; a mismatch is a question to the user, and so is a
  type, a shape, a name, or a behavior a worker proposes to pin, however
  it frames it (a detail, a task-level concretization), unless the spec's
  words rule out every other option it lists; a question the spec does not
  answer is a stop, never an answer on the user's behalf.
- **The driver `run.sh`** (`skills/autopilot/scripts/run.sh`), bash 3.2,
  copied per batch to `_prompts/<batch>-run.sh` and run through the copy.
  Interface `run.sh <tag> <cwd> <prompt-file> [--resume <session-id>]`; the
  prompt is read from the file, never typed on a command line. Every worker
  starts with `--name <tag>`, `--settings '{"crossSessionInbound":"accept"}'`,
  `--permission-mode bypassPermissions`, `--output-format json`, stdin from
  `/dev/null`, and a `--session-id` the driver generates and writes to
  `<tag>.session` before the process starts, so the transcript path and the
  resume id are known even when the worker dies before its JSON lands.
  `AUTOPILOT_PLUGIN_DIR` adds `--plugin-dir` (plugin mode),
  `AUTOPILOT_BUDGET_USD` adds `--max-budget-usd`, `APPEND_SP` adds
  `--append-system-prompt`; `AUTOPILOT_LOGS`, `AUTOPILOT_CLAUDE`, and
  `AUTOPILOT_BATCH` set the logs directory, the executable, and the batch
  name. It writes `<tag>.json`, `<tag>.err`, `<tag>.pid`, `<tag>.exit`
  (the worker's exit status, the completion artifact), and appends
  `start <tag> pid <pid> …` / `end   <tag> exit <status>` to
  `<batch>-timeline.log`; the worker runs in a subshell under `trap '' HUP`,
  wrapped in `caffeinate -i` when that command exists, so a macOS machine
  does not sleep under a running worker. `run.sh --self-test` writes a stub
  executable under `$TMPDIR`, launches it through the same path, checks the
  five files, the two timeline lines, and the flags the stub echoes to
  `<tag>.err` — and beyond those the `started <tag> pid <pid> session <id>`
  line, a live pid, the stub's cwd, the optional flags absent with their
  variables unset and present on a resume launch made through the command
  line with them set, the refusals below, a failing stub's status reaching
  `<tag>.exit` and the timeline, the stale-`.exit` removal, and the
  batch-name default with `AUTOPILOT_BATCH` unset — and prints
  `self-test passed`; a
  caller-supplied stub (`AUTOPILOT_CLAUDE`) exercises the failure path. The
  skill runs the copy's self-test at every batch start, with that variable
  empty on the command. A launch is refused with status 2 and nothing
  started for an empty tag, a missing cwd, a missing, empty, or
  whitespace-only prompt file, an executable that cannot be found, a
  `--resume` without an id, an unknown argument, and a tag whose earlier
  worker still runs (its pid live and its `<tag>.exit` absent); a stale
  `<tag>.exit` from an earlier launch under the tag is removed before the
  worker starts. No `--model`, no `--continue`.
- **The messaging protocol.** A worker asks with one message whose first
  line is `question <tag>: <one line>` and whose body gives the context,
  the options, and its suggested answer, then waits in a bounded `until`
  loop (`sleep 2`, thirty times, one Bash call of about a minute) for at
  most thirty minutes; the main session answers with `answer <tag>: <one line>`.
  A worker that got no answer puts the question under
  `## Question for the main session` in its final message and stops, and
  the main session resumes it with the answer under the step's next
  `<tag>-r<k>`. The
  interactive main session subscribes to each worker with
  `notify_when_idle` and ends its turn; the idle notice is the wake, and
  `<tag>.exit` the completion artifact, re-read with the state file
  (`_logs/<batch>-state.md`) on every wake; a headless main session never
  subscribes and polls `<tag>.exit` instead (its settings line ends
  `wait headless`). `ListAgents` runs before every send, and the `[ref]`
  addresses a row when two share a name. `--resume` is the fallback for a
  worker that has died — its pid gone with no `<tag>.exit` ten seconds
  later, or a JSON that is empty, not JSON, or of a subtype other than
  `success` — once, under the step's next `<tag>-r<k>`, with the fixed
  continue prompt; a second death of the same step is a stop. No
  `--continue`.
- **Budget and caps.** `USD 200` by default, from the `Budget:` field,
  never hard-coded; `16 sessions, 8 resumes` from `Caps:`. Before each
  launch, spent (the sum of each session's last cumulative
  `total_cost_usd`, upserted into `<batch>-costs.txt` after every
  `<tag>.exit`, and in `plugin` mode the acceptance cases' costs from the
  record once S4 has returned) plus projected (the largest session so far,
  or budget ÷ 6 before the first) is checked against the budget; exceeding
  it asks
  "raise the budget to how much?" with the numbers, and the answer is
  recorded in the state file and the reports. Every worker is started with
  `--max-budget-usd` at the remaining amount; a worker its cap ended is
  the budget stop and is resumed once the budget is raised, with the new
  remaining amount as its cap — the ended session's last cumulative total
  is already in spent, and a probe with a resumed session showed the flag
  counts the invocation's own spend, not the session's earlier total —
  and the resumed session's JSON replaces its line in `<batch>-costs.txt`.
  Acceptance
  cases marked `(optional)` may be cut when the check fails; implementation
  is never narrowed.
- **Stops.** Reopening a locked design point; a forbidden section or file;
  guards red twice in a row; the same FAIL still failing after two fixes;
  the session cap, the resume cap, or the budget exceeded (a question); a
  safety-rail breach (the rails in every worker's preamble: write only to
  the repository, the workspace, and `$TMPDIR`; no `git push`, `git tag`,
  or release; no resource the brief does not name; no secrets; no
  recursive `rm` in any spelling — `rm -r`, `rm -rf`, `rm -fr`, `rm -R` —
  discard by `mv` into `.trash/`; deletions inside the repository only
  through `git rm`); a question neither the spec nor the locked design
  answers; a nested `claude -p` refused; the same step's session dead
  twice. Each ends the final message with `Autopilot stopped: <reason>`.
- **The two gates and the two reports.** The run stops for the user at the
  decisions on a brief's design table (a supplied spec counts as approved)
  and at the tag, push, and release after the reports; the final message
  ends with `Autopilot finished — <baseline sha>..<last sha>`. It carries
  `## User report` (the conversation's language, one page: what the batch
  built, the release commit, what needs the user, the cost) and
  `## Reviewer report` (English, fixed fields: batch and mode, baseline →
  release hash, the spec's `git show` command, design rulings and
  clarifications with the decisions beyond the letter, files changed and
  the zero-diff result, byte-identity / guards / counts, acceptance one line
  per case with its cost, total cost, Not exercised, release-preparation
  state, sessions / messages / resumes / stops). The total-cost line is the
  measured sum of the workers' last cumulative `total_cost_usd`, plus in
  `plugin` mode the acceptance cases' costs from the record (S4's nested
  sessions), plus the main session's own cost as an estimate labeled so —
  its turn count × the
  mean cost per turn across the batch's workers (`total_cost_usd` ÷
  `num_turns`), the basis on the line; `/cost` may replace it. The reviewer
  report is also written to `_logs/<batch>-report.md`.
- **The `## Autopilot` section.** The batch's settings, the last section of
  a brief (after `## Discovery Notes`) or of a spec: `- <Label>: <value>`
  bullets in any order, every field defaulted, none required — `Baseline:`,
  `Mode:`, `Plugin:`, `Version:`, `Budget:`, `Caps:`, `Allowed files:`,
  `Zero diff:`, `Byte-identity exceptions:`, `Acceptance:` (`none`, or one
  sub-bullet per case with its PASS criterion after ` — PASS: ` and
  `(optional)` on a case that may be cut), `Acceptance record:`,
  `Release preparation:` (`default`, `keep`, or instructions), `Must read:`,
  `Challenge seeds:`, `Prior specs:` (`<hash>^:<path>` for `git show`), and
  `Workspace:` (`~/Projects/_smoke/` by default, the tree of `_prompts/`,
  `_logs/`, seeds, and `.trash/`). The effective settings are printed in one
  fixed line before the first launch. In `repo` mode acceptance is the
  `Acceptance:` commands run by an S4 worker at the S3b HEAD (results in the
  reviewer report; no file in the repository unless `Acceptance record:`
  names one) or, with `none`, no S4 and the line
  `none named; S3b is the last check`; release preparation is the removal
  commit `docs: remove batch <name> plan and tasks` (`keep` leaves the
  documents; instructions run after the removal). In `plugin` mode S4 runs a
  seed-project acceptance — a trial run of the seed first, one case per run
  — and files the record with the sections Setup, Independence, Cases,
  Findings, Observations, Not exercised, Summary; S6 makes the repository's
  release preparation from its release checklist and CLAUDE.md, no tag and
  no push. Every classification of an S4 FAIL and every deferral is a
  clarification committed into the spec by the main session
  (`docs(plans): record clarifications settled after <step>`).
- **Documentation.** CLAUDE.md gains a fourth orchestration pattern,
  "Sessions, not agents (autopilot)", the layout-tree entries, a File
  Structure bullet for a skill's optional `scripts/` directory, the count
  sentences (nine skills), the bypass-permissions sentence beside the
  Development Workflow rule, three Non-Goals paragraphs (no agent teams; no
  driver completion message on the messaging socket; the workspace outside
  the repository), and the autopilot's gates in the cannot-ask wording
  bullet. The plugin README gains a Skills row, a Commands row and the
  `/kenspc:autopilot` form, a Recommended Workflow line, a new Autopilot
  section (the launch line
  `claude --name <batch>-main --permission-mode bypassPermissions --settings '{"crossSessionInbound":"accept"}'`,
  the sixteen labels with an example, the workspace, what a run writes and
  commits, the gates, the stops, the budget rule, the reports, the
  drivers), nine Known behavior items — the eight below other than the
  caps' default, with the message-limits item's stricter-inbound-settings
  half as an item of its own — and the version line
  `Claude Code v2.1.271 or later` under Requirements (the plugin's
  `v2.1.0+` minimum is unchanged: every other skill runs on it). The root
  README gains a skills-table row and `/kenspc-autopilot` on its Commands
  line; the two manifests' descriptions gain "unattended batch runs to a
  release preparation". Release-checklist row 1 counts 9 commands, and a
  new row 11, `/kenspc-autopilot <spec>`, runs one headless `repo`-mode
  batch on a one-task seed (about USD 10–20 at the batch E per-session
  figures; `plugin` mode is not run per release, and the batch's
  acceptance record ran it up to its second worker — the mode detection
  and the `--plugin-dir` passing — while its nested acceptance, the record
  that acceptance files, and its release commit have not run), and also
  requires that
  `pwsh -NoProfile -File plugins/kenspc/skills/autopilot/scripts/run.ps1 --self-test`
  prints `self-test passed` and exits 0, and that the same command with
  `AUTOPILOT_CLAUDE` pointed at a `.ps1` stub that prints the built-in
  stub's JSON, sleeps one second, and exits 3 makes the self-test exit 1
  naming `.exit`, and that with `AUTOPILOT_CLAUDE` naming a file that does
  not exist it exits 1 with `self-test failed: run.ps1: no executable`;
  the end-to-end row becomes 12.
- **The PowerShell driver `run.ps1`.** `skills/autopilot/scripts/run.ps1`,
  for PowerShell 7.3 or later (`#Requires -Version 7.3`: 7.0 to 7.2 drop
  the double quotes inside the arguments they pass to a native program, so
  the worker's `--settings` value would not arrive as JSON), is written
  after the bash driver passed acceptance. It has the same interface, files, timeline
  lines, and refusals as `run.sh` (exit 2, nothing written), and also
  refuses a logs directory or tag holding `[`, `]`, `*`, or `?`, which
  `Start-Process` cannot redirect to. It runs as
  `pwsh -NoProfile -File <path>/run.ps1 <tag> <cwd> <prompt-file> [--resume <session-id>]`.
  It keeps the stale `.exit` removal, the `started` line, the batch-name
  default, and `caffeinate -i` when present. Details:
  - The worker starts through `Start-Process pwsh`, with the inner command
    passed by `-EncodedCommand`, so a path with a space or a single quote
    arrives unchanged, and with `-WindowStyle Hidden` on Windows only
    (pwsh on macOS refuses the parameter). The inner command reads the
    prompt with `Get-Content -Raw`, gives the worker an empty stdin, and
    writes `<tag>.exit` and the `end` line when the worker returns.
  - The launched pwsh's own streams go to `<tag>.launch.in`,
    `<tag>.launch.out`, and `<tag>.launch.err`, so a caller that reads
    the launch through a pipe gets the `started` line at once.
  - The files it writes and its `started` line end with LF and carry no
    byte-order mark on every platform.
  - Its `--self-test` launches a `claude.ps1` stub put first on a
    temporary PATH entry and checks what `run.sh`'s does, adapted. It adds
    a launch whose cwd and logs directory hold a space and a single quote,
    a launch read through a command substitution that returns while a
    slow stub still runs, and, on macOS and Linux, a launch through a
    native `#!/bin/sh` stub whose `-p` and `--settings` values are
    compared byte for byte with a prompt holding double quotes and with the
    settings JSON.
  - It is checked with `pwsh` on macOS: a parse and the self-test. There
    the launched process is attached to the launching shell, and the
    launch output files keep nothing written after the driver returns;
    the inner command also writes its own failure reason to `<tag>.err`,
    with `<tag>.exit` reading 1.

  The skill still copies and runs `run.sh`. Windows acceptance of
  `run.ps1` is a roadmap line.

### Known behavior

- **A headless subscriber gets the idle notice as an extra turn.** In the
  probe that settled the wait path, a `claude -p` session subscribed to its
  worker with `notify_when_idle`; the worker exited, nothing arrived during
  twenty-six minutes of the session's tool calls, and the notice started a
  new turn after the session's final reply, twenty-six minutes after the
  worker exited, whose JSON `result` then became that turn's last message.
  So a headless autopilot never subscribes and polls `<tag>.exit`, and only
  an interactive main session — whose probe did receive the notice between
  turns — subscribes and ends its turn.
- **One tool call per wait iteration.** The Bash tool blocks a bare `sleep`
  of thirty seconds or more, with a message that recommends an `until`
  loop, and refuses chained shorter sleeps; a bounded
  `until … sleep 2` loop passes. So every wait is one Bash call of about a
  minute, a thirty-minute wait is about thirty calls, and the interactive
  main session avoids them by subscribing and ending its turn.
- **Sessions that share a name.** The rename Claude Code applies to a
  duplicate session name does not check the `--name` of a `-p` session at
  startup, so two headless sessions can share a name; the skill lists agents
  before each send and addresses the row whose start time matches the
  launch by its `[ref]` when two rows share the name.
- **Hook sessions and hook files in seeds.** In the same probe a user-level
  hook's session (a SessionEnd hook that starts its own `claude -p`)
  appeared in `ListAgents` and in the trace directory, and the hook wrote a
  directory into the probe's working directory. Such sessions are recorded
  as observations, counted neither as cost nor as the run's change, and a
  hook's files in a seed are listed under the record's Observations.
- **The twelve-hour subscription expiry.** A `notify_when_idle` subscription
  that gets no notice within twelve hours is dropped and reported; the
  report is a wake like any other, so the skill re-checks `<tag>.exit` and
  subscribes again while the pid lives. A live pid is never killed and never
  judged hung: a test suite or a long implementation is silent for longer
  than any timeout a prompt would pick.
- **Message limits.** A message over 1,048,576 characters is refused, a
  burst of about thirty sends to one session is refused, a receiver queues
  at most fifty messages and drops identical repeats, and a `-p` receiver
  drops a held message after about five minutes. Messages carry summaries
  and paths, never a report's text; every worker and the main session run
  with `crossSessionInbound: accept`, and a project or local `hold` or
  `refuse` that is stricter applies over it, so a held or refused first
  message is a stop naming the settings precedence.
- **The caps' default.** The three earlier batches ran 7 + 11, 10 + 14, and
  6 + 7 sessions and runs, with 5, 9, and 7 resumes; `16 sessions` is one
  and a half times the largest session count, and the `Caps:` field
  overrides both counts.
- **The first worker always passes the budget check.** Before any session
  spent is 0 and the projected cost is a sixth of the budget, so the check
  cannot stop a batch before its first worker, whatever the budget; that
  worker runs under a `--max-budget-usd` cap of the whole budget, which
  bounds its spend. A run with `Budget: USD 1` started its first worker
  under a USD 1 cap; the worker spent USD 0.61, and the run stopped before
  the second, with spent and projected at USD 0.61, asking how much to
  raise the budget to. A budget smaller than one worker's cost stops the
  run before the second worker too: the cap ends the first worker, and
  that is the budget stop.
- **A headless run may leave the settings and return lines in the state
  file only.** The skill prints the settings line and each launch and
  return line in its reply, each instruction with its reason. Two headless
  runs with those instructions in place printed every launch line, yet
  wrote the settings line only into the state file and left three of their
  five return lines unprinted. The same facts are on disk: the settings
  line in `_logs/<batch>-state.md`, and each launch and return as the
  driver's `start` and `end` lines in `<batch>-timeline.log`, the `end`
  line written together with `<tag>.exit`. Release-checklist row 11 reads
  them there rather than from the reply.

## 3.8.2 — 2026-09-26

Batch E. A review run renders its reports once: between the dispatches,
`/kenspc-task-review` and `/kenspc-task-implement`'s review phase print one
fixed progress line per step, and the Schema A roll-up, code-fixer's reply,
and Schema C appear once, in Schema F or Schema G. In a review against a
task document whose Doc-sync task is DONE, code-fixer corrects, in the
fix's own commit, each sentence of a listed document that the fix made
false, marks it in the Schema B Action cell, and reports it in one
`Doc-sync documents:` reply line, which the final reports turn into a Next
steps bullet instead of asking the user to re-check the documents.
generate-plan writes the draft last printed in full, character for
character, and prints the whole draft again for approval after any change.
The plugin README's Known behavior says why a regression a fix brought in
fails the verdict while a deferred MEDIUM does not; the verdict rules are
unchanged. The roadmap's transcript-audit item leaves with no change: no
such script is kept in this repository (`scripts/` holds only the
`check-*.sh` guards), and since 3.6.0 the acceptance records
read the transcripts with `jq` directly
(`docs/dry-runs/scratch-probes-acceptance.md`). Release-checklist rows 4,
6, and 7 check the three changes. No new command, skill, agent, or CONTEXT
key, and the guard counts are unchanged (`guards run: 10`,
`self-tests run: 9`), so a patch release. Release smoke: the batch's
acceptance run, `docs/dry-runs/batch-e-acceptance.md`, seven runs headless
on macOS against the skill and agent files this release ships — rows 6 and
7's progress lines and single render in four review runs, one of them a
`/kenspc-task-review` of a task document whose Doc-sync task is DONE, where
code-fixer corrected the README in the fix commit and Schema F carried the
Doc-sync bullet; a `/kenspc-task-implement` run whose fixes affected no
listed document; row 4's verbatim write, interactive and in a session that
cannot ask; and the pre-flight block. None of its four findings is a plugin
defect. Two of the twelve progress lines were not printed (F1), a behavior
deviation recorded in the roadmap; every review run still rendered the
tables once, in the final report. The other three are observations: a
seed whose README stated the defect first left one run's Doc-sync task
BLOCKED, so that run reached no review (F2), and row 4's wording failed
two runs whose behavior met its intent — a probe written into the
session's own scratchpad before approval (F3), and a plan copied into
place from the printed draft's file rather than written with Write, its
committed blob equal to the draft (F4) — so row 4 is reworded in this
release. Schema G's Doc-sync bullet in its `updated` form was not
exercised. No separate smoke run was made.

### Changed

- **Review rendered once.** `task-review/SKILL.md` Steps 4–6 and
  `task-implement/SKILL.md` Phase 2 Step 3 print one line each where they
  rendered a table or a reply, the same in both skills and in English
  whatever the conversation language:
  `Reviewers returned — HIGH <h>, MEDIUM <m>, LOW <l> — <RUN_DIR>/angle-1.md … angle-5.md`;
  `code-fixer returned — FIXED <f>, DEFERRED <d>, NOT APPLICABLE <n> — <RUN_DIR>/schema-b.md`;
  and `regression-verifier returned — CLEAN`, or
  `regression-verifier returned — HAS ISSUES: row <k> <result>[, row <k> <result>…]`
  (no path: regression-verifier writes no report file). A code-fixer reply
  without its statistics line, or a regression-verifier reply without its
  CLEAN or HAS ISSUES result line, prints instead
  `code-fixer returned — no statistics line` or
  `regression-verifier returned — no result line`, the same in both skills,
  the final report renders that reply verbatim, and the run goes on. In a
  `Mode: uncommitted` review, a code-fixer reply without its statistics
  line still gets Schema F's Next steps bullet on the uncommitted fixes,
  which then names code-fixer's pre-fix record
  (`scratch/code-fixer/pre-fix/index.txt` in the run directory), since the
  fixes it made before it stopped sit in the working tree beside the user's
  own change, or, when that record does not exist, says that code-fixer
  recorded no edit. The
  Schema A
  roll-up, code-fixer's reply, and Schema C are rendered once, in the final
  report: Schema F's Review summary now holds the per-angle roll-up table
  (`| Angle | HIGH | MEDIUM | LOW |`, the five angle rows, and a
  `**Total**` row) where it asked for total counts, Schema G's Code Review
  holds the same table below its placeholder, task-review's Step 6
  drops its example Schema C table (regression-verifier's OUTPUT FORMAT
  defines it), and Schema G's Code Review, Fixes, and Verification
  sections say they are rendered there only. The render change does not
  trim code-fixer's reply: the final report renders all of it. Source: the
  roll-up and the agents' replies were printed twice
  in one run, between the dispatches and again in the final report, and
  both copies stayed in the orchestrator's context.
- **code-fixer, Doc-sync documents.** With REVIEW_SCOPE "task", code-fixer
  finds the task document's `### Task N: Doc-sync` section and its
  `**Status:**`, and takes its documents — the backticked path that opens
  each bullet of its list, read by no label, since a translated task
  document can carry a translated one — into the fix scope when that status
  is DONE. After each fix it reads the parts of each listed document that
  describe the changed code and corrects each sentence, list item, or table
  row the fix made false, in the document's own language and in the fix's
  own commit, whose body says `Updates <path> to match the fix.` It changes
  nothing else: no new section or paragraph, no text the fix did not make
  false, no behavior the document never described, and no document outside
  the list; a listed path with no file is skipped. A correction that needs
  more, or a document with uncommitted changes, is left undone and reported
  not updated with its reason, while the code fix still lands. A correction
  does not count toward the fix's size, so a fix localized to one file is
  not deferred as a multi-file fix for it, and a fix withdrawn because its
  build / test / lint run failed takes its correction back with it. The
  Schema B
  Action cell names the document — `FIXED — updated <path>[, <path>]`, or
  `FIXED — not updated <path>: <reason>`, several joined by `; ` — and the
  leading word still classifies the action, so the recount guard passes
  unchanged; the worked Schema B example is unchanged. The reply carries,
  after the statistics line, one line,
  `Doc-sync documents: <part>[; <part>…]`, each part
  `updated <path> (row <n>, <commit>)` or
  `not updated <path> (row <n>) — <reason>`, in any order, so a run whose
  one affected document was left not updated can say so, or
  `Doc-sync documents: none affected by the fixes`, always present in
  such a run, FIXED 0 included, and not written to `schema-b.md`. When the
  Doc-sync task is DONE and FIXED is greater than 0, Schema G's Next steps
  carries that line as one bullet, reads
  `No Doc-sync document describes behavior the fixes changed.` when none
  was affected, and, when the reply has no such line, states
  `code-fixer's reply has no Doc-sync documents line` and names the listed
  documents to check against the fix commits; a reply without a statistics
  line gets the bullet as for FIXED greater than 0. Schema F gains the same
  bullet whenever the reply carries the line and FIXED is greater than 0,
  without that fallback: `/kenspc-task-review` never reads the Doc-sync
  task's status. This replaces the 3.6.0 Next steps bullet that named the
  listed documents to re-check against the fix commits. Source: the batch A
  review's B2 — documents a Doc-sync task synced went stale when a review
  fix changed the behavior they describe, and the report handed the check
  back to the user.
- **generate-plan, the approved plan written verbatim.** On approval, the
  file is the draft last printed in full — every section, none elided or
  summarized — character for character: no rewording, a pronoun included,
  no reformatting, and no change to an escape or special character. A
  change after that print — one the self-challenge finds, one shown only as
  a revised section, one the approving reply itself asks for, or a request
  for another language — is made to the draft, which is printed again in
  full and approved again before anything is written. In a session that
  cannot ask, that print ends with `Plan not written: awaiting approval.`
  and the run stops again, and an approval given on resume writes the draft
  that run's last message printed. The document language is the draft's,
  set by Step 1's writing rules when it was drafted; the write-time step
  "If the user specified a language, use it. Otherwise, default to English."
  is gone, and Step 3's last item reads "Write the plan to the file: the
  approved draft, as printed." Source: the batch D acceptance's O3
  (`docs/dry-runs/batch-d-acceptance.md`), where a plan approved on resume
  differed from the draft it approved in 7 of 355 lines: pronouns reworded,
  a Documentation impact line reformatted, and two escapes written as the
  character they stand for.
- **Release checklist.** Row 4 compares the plan as first written — the
  Write call's `content` in the trace when it was written with Write, and
  in every case its blob in `plan-document-reviewer`'s first commit — with
  the draft the last message before the approval printed in full,
  character for character after the same normalization on both sides (CRLF
  read as LF, trailing newlines at the very end dropped; a U+FEFF, an
  escape, and trailing spaces count), with the text outside the matched
  block holding no line of the plan and a one-character edit to a copy of
  the file failing the comparison; an approving reply that asks for a
  change gets the full revised draft again, and in a session that cannot
  ask, a resumed reply that asks for a change ends with the full revised
  draft and `Plan not written: awaiting approval.`, with no Agent call and
  no commit. Before an approval — in those two invocations, and at the
  cannot-ask stop, where row 4 counted any Write as a failure — the trace
  shows no Write or Edit into the project: a probe written outside the
  project is not a write of the plan. Rows 6 and 7 replace
  "then Schema A → B → C → G" and "then
  the Schema A roll-up, B, C, and the Schema F final report" with the three
  progress lines in order, each after its agent returns and before the next
  step and in its full form, its counts and result matching the final
  report's roll-up **Total** row (the sum of its angle rows, each equal to
  the Findings table of its `angle-<n>.md`), the statistics line, and
  Schema C, the
  `— HAS ISSUES:` form recorded as not exercised when Schema C is CLEAN, no
  text line beginning with `|` from the first reviewer call until
  the final report's first heading, and the roll-up header, a line holding
  `total reported `, and the Schema C header each exactly once, inside the
  final report. Row 6's re-check criterion becomes the fix-commit
  correction — the sentence changed and nothing else in the document, the
  commit's body holding `Updates <path> to match the fix.`, the row's
  FIXED Action naming the document in its `updated <path>[, <path>]` part,
  code-fixer's `Doc-sync documents:` line holding the part
  `updated <path> (row <n>, <commit>)` (neither need open with it: a
  `not updated` part can come first), and one Next steps bullet naming the
  document and row — and, with FIXED greater than
  0 and no document affected, no fix commit touching a listed document and
  the bullet `No Doc-sync document describes behavior the fixes changed.`;
  in a run whose Doc-sync task is DONE, no listed document that was clean
  before the run is left with an uncommitted change and no fix commit
  touches one unless that document is
  named in its own Action's `updated <path>[, <path>]` part or in its own
  row's File:Line;
  in row 6's forced-BLOCKED run, code-fixer's reply has no
  `Doc-sync documents:` line and no fix commit touches a listed document
  unless its own row's File:Line names it; row 7 checks that without a task
  document code-fixer's reply has no
  `Doc-sync documents:` line and no Action cell carries the document
  suffix. No new row; pre-flight counts unchanged.
- CLAUDE.md's Subagent Review Architecture gains two sentences: after the
  Parallel MapReduce list, the progress line per step and the one render
  in Schema F or G; and, closing the documentation path paragraph,
  code-fixer's correction of the listed documents in the fix commits. The
  plugin README's Run directory, Documentation path, and `generate-plan`
  row follow the three changes, and its Known behavior gains
  "Regressions and deferred issues in the verdict".

### Known behavior

- **Regressions and deferred issues in the verdict.** A regression the
  review's fixes brought in fails the verdict whatever its severity, while a
  deferred MEDIUM does not. Behavior unchanged — the verdict rules are not
  edited; the plugin README's new Known behavior item says why: a
  regression is damage the run's own fixes did to code that worked before
  them, which a revert of those fixes undoes, while a deferred MEDIUM or LOW
  issue was in the reviewed code before any fix and is reported with its
  reason for the user to schedule.

## 3.8.1 — 2026-09-26

Batch D. Three stops an unattended run got wrong get a defined answer:
generate-plan's approval stop, in a session that cannot ask, ends at the
draft printed in full, with nothing written, reviewed, or committed, until
a later reply approves it; generate-plan takes an `answered` brief entry as
settled input only when it holds `Answer:` with text after the label, and
asks about or carries one without; and the prototype skill asks before it
touches an entry that already holds an answer, named or not, or a named
entry whose status word it does not recognize — in a session that cannot
ask it stops with the brief unchanged, its last message opening with the
frame. diagnose-bug's interactive exit names the reproduction commit and
`git revert <hash>`. Three copied strings gain a guard — the reviewer
invariant sentence's README, CLAUDE.md, and task-review copies, the
Prototype line in generate-brief and the prototype skill, and the
prototype skill's two leftovers commands — inside two existing guards.
Known behavior gains what a red reproduction test does to later review
runs and what the one-time `.gitignore` commit takes with it, and
release-checklist rows 4, 9, and 10 gain the new cases. No new command,
skill, or agent, no CONTEXT key changes, and the guard counts are
unchanged (`guards run: 10`, `self-tests run: 9`), so a patch release.
Release smoke: the batch's acceptance run,
`docs/dry-runs/batch-d-acceptance.md`, headless on macOS — row 4's
cannot-ask stop at the draft, its approval on resume beside two existing
plans, and an `answered` entry with no `Answer:`, in the gap round and
carried; row 9's interactive exit; row 10's two entry gates, interactive
and in a session that cannot ask; and the pre-flight block. Of its two
findings, the prototype skill's frame, not sent when a session that cannot
ask stopped at an entry gate, was fixed before this release — the stop's
last message now opens with the frame — and its three cases re-run to PASS
on the released skill text; generate-plan's gap round asking an
unrecognized entry's status without asking, for `answered`, the answer in
the same question, a behavior deviation with no effect on the plan's
content, is recorded in the roadmap. No separate smoke run was made for
the other rows.

### Changed

- **generate-plan, approval stop.** Phase 2 Step 3's approval stop gains a
  branch for a session that cannot ask: the run still stops there, and its
  last message holds the complete draft after self-challenge — every
  section, none elided or summarized — then the line
  `Plan not written: awaiting approval.`, in English in any conversation
  language, and how to go on: reply approving the draft or asking for
  changes (a headless run resumes with
  `claude -p --resume <session id> "<reply>"`), or run `/kenspc-plan` again
  in a session that can ask. No file is written, `plan-document-reviewer` is
  not dispatched, and nothing is committed; a later reply that approves the
  draft is the approval, and the step then runs as written. Source: the
  batch C acceptance (`docs/dry-runs/batch-c-acceptance.md`, F1), where a
  run under a reminder to work without stopping wrote, reviewed, and
  committed an unapproved plan. The 3.8.0 entry's "a session that cannot
  ask still writes the plan only on approval" described the skill's text,
  which that run did not follow; the stop had no cannot-ask branch. The
  existing-file question on the approved path gains one too: in a session
  that cannot ask, the plan is created alongside as `<name>-2.md` (or the
  first higher number no file has) and named in the final message, not
  overwritten.
- **generate-plan, answered entries.** An `answered` brief entry is settled
  input only when it holds `Answer:` — not by its status word alone, and not
  by a `Prototype:` line alone. The label counts only with text after it: an
  empty `Answer:` is no answer, and text after the label is taken as the
  answer, with no attempt to recognize a placeholder. A plan relying on one
  cites its prototype hash, or the entry itself (`<brief path>, entry <n>`)
  when it has no Prototype line. One without `Answer:` — as the brief has
  it, or as the user marks an unrecognized entry in the gap round — is a
  gap: the gap round quotes it and asks for its answer, in the same
  question that asks an unrecognized entry's status, so the
  one-to-two-round limit holds. An entry the rounds leave without an
  answer, and every such entry in a session that cannot ask, is carried
  into the plan's Open Questions in the `open` form with
  `From: <brief path>, entry <n>, status word answered, Answer: missing`.
- **prototype.** A named entry whose status word the skill does not
  recognize — hand-edited, translated, or missing — and that holds neither
  `Answer:` nor `Prototype:` is asked about before anything is written,
  quoting the word found: prototype it, or stop. A "stop" there, or a "no"
  to the prototype-again question below, ends the run with the entry
  unchanged, and a session that cannot ask stops the same way; stopping on
  an unrecognized word, its last message names the entry and quotes the
  word found, or says there is none, since the word is what stopped the
  run. The `answered` gate (prototype it again?) now also takes any entry
  the run takes that holds `Answer:`, whatever its status word — named, or
  taken with no entry named (the brief's only `needs prototype` entry, or
  the first in document order in a session that cannot ask) — and a named
  unrecognized one that holds `Prototype:`; a `needs prototype` entry with
  `Prototype:` and no `Answer:`, the form an unsettled attempt leaves, is
  still prototyped again. After a "yes" to that question, an entry that
  held `Answer:` when the run began is rewritten only when the new attempt
  settles the question; nothing built, a built prototype whose evidence
  does not settle it, or a verdict not given leaves its `Answer:`,
  `Evidence:`, and Prototype line in place — the one line it can gain is a
  `Settled by:` derived for it — and the final message names the new
  attempt's commits, when it made any, and why the question was not
  settled; before, Phase 3's rewrite for an unsettled run replaced them.
  Both gates come before Phase 1 writes to the brief — the entry appended
  for a question given as text, or a derived `Settled by:` — since the
  brief is not committed and a write there cannot be undone. In a session
  that cannot ask, a stop at either gate opens its last message with the
  frame, then names the entry and the word found and why the run stopped,
  as an interactive run puts the gate's question after the frame — a
  `Settled by:` derived in the frame is shown there and not written; in the
  batch D acceptance (`docs/dry-runs/batch-d-acceptance.md`, F1), such
  stops sent only the stop, which referred to a frame never sent.
- **diagnose-bug.** On "interactively" at the exit, when Phase 1 committed a
  reproduction test, the last message names that commit, says its test
  fails — and every review run in the repository reports the test run
  FAIL — until the fix lands, and gives `git revert <hash>` for backing it
  out if the fix is not made; the skill does not revert it unasked. Before,
  only "Ending without a document" named the commit.
- **Guards.** `check-run-contract.sh` gains check 6: the reviewer invariant
  sentence, extracted at run time from `requirements-reviewer.md`'s ROLE
  and compared whitespace-normalized, must be contained in the plugin
  README, CLAUDE.md, and task-review's canonical dispatch block. Before,
  `check-review-agent-drift.sh` held the five ROLE sections and
  `check-canonical-dispatch.sh` the two dispatch blocks, but nothing tied
  one family to the other or held the README and CLAUDE.md copies. Its
  self-test copies the README and CLAUDE.md too and gains five mutations
  that must exit 1 (one word changed in each copy and in the reference, and
  one on the README copy's last line, so an extraction that stops short of
  the sentence's period is caught), two whitespace-only changes that must
  exit 0 (a doubled space, and a line break inside the README copy's
  sentence, which a comparison line by line would report as drift), and
  one rewording of the reference's opening words that must exit 2. Its
  header now states the
  number of must-exit-1 mutations the self-test runs, nineteen; it said
  eleven where the script ran fourteen. `check-doc-sync-anchors.sh` gains a
  fifth anchor group, the Prototype line in generate-brief and the prototype
  skill, and one exact-count check: the prototype skill's leftovers command
  (`git -c core.quotePath=false status --porcelain --ignored=matching -uall -- <location>`)
  occurs exactly twice, counted by occurrence, since the start snapshot and
  the Exit compare their two lists path by path. Its self-test gains four
  mutations that must exit 1 (the Prototype line changed in each of its two
  files, one leftovers command changed, a third appended on the first one's
  line, where a count by line would read two). Guard counts are unchanged.
- **Release checklist.** Row 4 gains the cannot-ask stop at the draft (the
  complete draft and `Plan not written: awaiting approval.`; no Write, no
  Agent call, no commit), the resumed approval that writes, reviews, and
  commits, the existing-file branch under that approval (with `<name>.md`
  and `<name>-2.md` in place, the plan written at `<name>-3.md`, both
  files' sha256 unchanged, the new file named in the final message), an
  `answered` entry with no `Answer:` or an empty one (asked about in the
  gap round; carried with `status word answered, Answer: missing` in a
  session that cannot ask), and a gap-round reply of `answered` with no
  answer text, which is not taken as settled input. Row 9 gains the
  interactive exit's commit and `git revert <hash>`, with no revert made.
  Row 10 gains both gates, asked before anything is written, where a
  "stop" or a "no", and a cannot-ask stop, end with no commit and the
  brief's sha256 unchanged — for the unrecognized-word gate on an entry
  with no `Settled by:`, so the unchanged hash also shows the gate came
  before the derived write, and with that gate's cannot-ask stop naming
  the entry and quoting the word; the prototype-again question for an entry
  taken with no entry named that holds `Answer:`, an entry whose answer is
  kept when a "yes" to that question ends with nothing built or with a
  built prototype that does not settle it, and the two branches that turn
  on `Prototype:` with no `Answer:` — a `needs prototype` entry built with
  no question, and an unrecognized-word entry given the prototype-again
  question; its frame criterion now asks that a cannot-ask stop at either
  gate open its last message with the frame. No new row; pre-flight counts
  unchanged.
- CLAUDE.md's cannot-ask list gains generate-plan's approval stop and
  existing-file question; its prototype path paragraph names `Answer:`,
  with text after the label, as what makes an answered entry settled
  input; its guard descriptions, Non-Goals, and Maintenance note follow the
  two guards' new checks. The plugin README's `generate-plan` row gains the
  cannot-ask stop at the draft, its `prototype` row the two new questions
  and the unchanged brief a stop, a no, or a cannot-ask stop leaves, and its
  Prototype path paragraph the `Answer:` rule, both questions, and the
  answer kept when a "yes" does not settle the question, which its
  feature-prototype Known behavior item also notes.

### Known behavior

- **Red interval and review runs.** While diagnose-bug's reproduction test
  is red, every review run in the repository — `/kenspc-task-review`, and
  the review phase of a `/kenspc-task-implement` run in which the fix task
  did not land — records the test run FAIL and the verdict FAIL:
  regression-verifier runs the project's commands as configured, with no
  filter added, and has no notion of a failure that predates the run. A
  mutation check whose copy runs the reproduction test cannot make its
  unmutated copy pass first, so it is reported as not made. Behavior
  unchanged; the plugin README's "Red interval after a diagnosis" now says
  so.
- **Uncommitted `.gitignore` edits.** The one-time commit that adds
  `.kenspc/` to `.gitignore` stages and commits the whole file, so an edit
  to `.gitignore` not yet committed, staged or not, goes into
  `chore: ignore kenspc run directory`. Behavior unchanged; the plugin
  README's Known behavior now says so.

## 3.8.0 — 2026-09-26

Batch C. A brief records what its discussion could not settle in a
`## Open Questions` section, marking an entry a small experiment would
settle `needs prototype` with the result that would settle it. A
`prototype` skill and its `/kenspc-prototype` command answer one such
question with a throwaway prototype — logic, UI, or a feature slice —
committed alone and removed in the next commit, its answer, evidence, and
commit hash written into the brief; it has no review phase, stops only at
its gates, and gives each gate that asks a branch for a session that cannot
ask. generate-plan stops on a `needs prototype` entry to ask whether to
prototype it first or carry it into the plan, and takes `open` entries into
its gap-check; a plan that relies on an answered entry cites its hash. The
reminder hook names the new skill beside the other brief writers. Known
behavior covers what surrounds a prototype: the project's gates between its
two commits, the files left on disk, and its place in history. A new
command, so a minor release. No new agent, no CONTEXT key changes, and the
guard counts are unchanged. Release smoke: the batch's acceptance run,
`docs/dry-runs/batch-c-acceptance.md`, headless on macOS — smoke row 3;
row 4's exit, its cannot-ask case, and a run after the prototypes; row 10
with the default location, a CLAUDE.md location, an in-app UI prototype,
the development database insisted on, and a question with no brief; the
counter-case on whether the project's vitest and tsc collect prototype
files (eslint not exercised); and the pre-flight block. Of its two
findings, the prototype skill's frame, not shown when no gate stopped the
run, was fixed before this release and its two cases re-run to PASS on the
released skill text; generate-plan writing the plan without approval in a
session that cannot ask, a behavior deviation at a stop this release did
not change, is recorded in the roadmap. No separate smoke run was made for
the other rows.

### Added

- **Open Questions in briefs.** generate-brief's template gains an
  always-present `## Open Questions` section between `## Context` and
  `## Discovery Notes`, its body `none` when nothing is open. Each numbered
  entry starts with its status word in backticks — `open` (a question
  neither discussion nor a small experiment settles), `needs prototype` (one
  a small experiment settles), or `answered` (written only by the prototype
  skill) — then ` — ` and the question. A `needs prototype` entry carries
  `Settled by:`, the result that answers it, named before any prototype
  runs so the evidence is measured against it and cannot be bent to fit.
  An answered entry keeps the question and `Settled by:` and adds
  `Answer:`, `Evidence:` (what was run, what it showed, and the case that
  could have shown the opposite), and
  ``Prototype: `<short hash>` — `<location>`, removed in the next commit; `git show <short hash>` ``;
  an attempt that did not settle the question keeps `needs prototype` and
  adds `Evidence:`, with `Prototype:` when a prototype was committed. The
  `## Open Questions` heading, the status words, and the labels stay in
  English whatever the brief's language. The grammar is written once, in
  generate-brief's writing rules, and generate-plan and the prototype
  skill point at it. The status is not a `**Status:**` line, which marks a
  task document.
- **`prototype` skill and `/kenspc-prototype`.** Answers one question from a
  brief — a `needs prototype` entry named by number, the brief's only one,
  or a question given as text and appended to the brief first — with a
  throwaway prototype: logic, UI, or a feature slice. Three phases (Frame,
  Build and run, Record and discard) and no review phase: the prototype is
  discarded, and its answer is reviewed where a plan uses it. The command
  carries `disable-model-invocation: true`; the skill routes by its
  description, which names what it is not for (a feature to keep, running a
  snippet, fixing a bug). A question with no brief — or a path that names
  no file, or a file that is not a brief — stops with a `/kenspc-brief`
  suggestion and builds nothing; an entry number that names no entry stops
  with the brief unchanged.
  - **The gates.** No general confirmation: before the prototype's first
    file is written, the skill sends its frame (the question,
    `Settled by:`, the kind, the location, and the resources, among them
    the tracked files an in-app prototype modifies) as a message of its
    own, with a gate's question after it when one asks, and goes on,
    stopping only at a gate — no arguments; several
    `needs prototype` entries, none named; a named `answered` entry; a
    location conflict; an in-app UI prototype with no CLAUDE.md location,
    or with a dirty tracked file or a manifest change; a feature prototype
    that cannot run outside the app; a connection the development
    configuration does not name; a new table or column on the development
    database; an answer that is the user's judgment; a failed commit. Each
    gate that asks has a branch for a session that cannot ask — a stop, the
    first entry in document order, the default location, a connection left
    unused, a throwaway database, nothing built with the entry left
    unsettled and the reason in `Evidence:`, or, for an answer that is the
    user's judgment, the prototype committed and removed with the entry
    left unsettled and `Evidence:` saying what to look at and how — and
    every default so taken is named in the final message.
  - **The two commits.** `chore: add prototype <slug>`, made after the run
    that produced the evidence, staging only the prototype's own paths by
    pathspec; the brief entry rewritten; then `chore: remove prototype
    <slug>`, its body carrying `Question:`, `Answer:` or `Not settled:`,
    and `Prototype: <hash>` — `git rm` for the paths the add commit added
    and the parent's content for the ones it modified, checked by
    `git diff <add commit>^ HEAD` over those paths printing nothing. Both
    subjects follow the project's commit conventions. The brief is not
    committed. A failed commit stops the run with no retry and no
    `--no-verify`; a rejected add commit leaves the prototype's paths
    staged, and the report names them with `git reset -q --`, which
    unstages them. A run that stops between the two commits — a rejected
    remove commit, whose removal is left staged; a teardown that fails or
    leaves a table it created; a path that changed after the add commit —
    names the add commit and gives the commands that would remove it,
    without running them. A path that changed after the add commit is left
    out of those commands and named, so its edit can be saved before the
    prototype is taken out of it by hand — a path the add commit added
    deleted, one it modified restored to its content in the add commit's
    parent.
  - **Where it lives.** `prototypes/<slug>/` at the repository root unless
    the project's CLAUDE.md names another location; its file names follow
    the naming rule of the `canonical:run-dir` block's Scratch space bullet,
    by reference. None of the project's build, test, or lint commands runs
    on the prototype, and no configuration is edited to exclude it.
    Dependencies go into the prototype's own manifest.
  - **The in-app exception, UI only.** A UI prototype that can only render
    inside the app goes into it, at a location from CLAUDE.md or the user;
    the project's typecheck runs before building as a baseline — one that
    cannot run is no baseline, and nothing is built — and is green against
    it before the add commit, and the remove commit restores every tracked
    file the add commit modified. Going on with a tracked file that holds
    uncommitted changes carries them into the add commit, and after the
    remove commit they live only there; the final message names each such
    file with `git show <add commit>:<path>`. A feature prototype that
    needs the app's runtime runs from its location, importing the app's
    modules, or is not built, its entry left `needs prototype` with the
    reason; widening the exception to features is the user's decision.
  - **The development database.** Recognized by name only — a
    development-named configuration file (`appsettings.Development.json`,
    `.env.development`, `.env.development.local`), the project's
    user-secrets, or one the project's CLAUDE.md or README names; any other
    connection is asked about, and production resources are never touched.
    A new table or column gets a warning that the development database may
    be the wrong place, and a throwaway-database recommendation, before any
    code; a user who insists is recorded in `Evidence:`, and a teardown
    drops what the prototype created. Rows written to existing tables get
    no warning and no teardown, and `Evidence:` names each such table. No
    migration is added or applied, with any tool. Credentials and
    connection strings are read by name at run time and never committed;
    the staged diff is read for one before the add commit, and a file kept
    out for holding one stays on disk, marked in the leftovers list.
  - **What is left on disk.** The final message lists what
    `git -c core.quotePath=false status --porcelain --ignored=matching -uall -- <location>`
    still shows — installed dependencies, build output, a local database
    file, ignored and untracked alike, non-ASCII names unescaped — for the
    user to remove: an ignored directory such as `node_modules/` as one
    line, a directory holding only untracked files the run left named once
    with its file count, and the paths the location already held when the
    run chose it left out. The skill deletes nothing.
- **generate-plan's exit.** On a brief with a `needs prototype` entry,
  Phase 1 asks before any gap-check question whether to prototype each such
  entry first — ending the run with one `/kenspc-prototype <brief path> <n>`
  line per entry, invoking nothing and writing no file — or carry it into
  the plan. A session that cannot ask carries every such entry with
  `Not prototyped: the session could not ask`.
- **Guard group, counts unchanged** (`guards run: 10`,
  `self-tests run: 9`). `check-doc-sync-anchors.sh` adds a
  `needs prototype` group — `generate-brief/SKILL.md`,
  `generate-plan/SKILL.md`, `prototype/SKILL.md` — and now describes four
  planning-chain anchors across eleven files, on the documentation path and
  the open-question path.

### Changed

- **generate-brief.** The template gains Open Questions and the writing
  rules its grammar (above). Phase 1 notes a question the conversation
  cannot settle for Open Questions instead of arguing it further, and marks
  one an experiment would settle `needs prototype`, asking the user what
  would settle it (inferred and tagged, as `rapid-inferred
  (reminder-driven)` tags its fields, in a session that cannot ask,
  whatever the Discovery Mode). The next-step suggestion lists
  `/kenspc-prototype <path> <n>` for each `needs prototype` entry before
  `/kenspc-plan`, and the skill invokes neither.
- **generate-plan.** Phase 1 Step 1 reads a brief in three parts: the exit
  (above); the gap-check, where each `open` entry is a gap for the same
  one-to-two rounds and one they do not settle is carried into the plan (a
  session that cannot ask carries every `open` entry with no gap round), and
  an entry whose status word is none of the three — hand-edited,
  translated, or missing — is a gap too, named as unrecognized and asked
  about (one then marked `needs prototype` gets the exit question), or
  carried in the `open` form with the word in `From:` by a session that
  cannot ask; and `answered` entries, settled input that a plan relying on
  one cites by its prototype hash. A brief with no `## Open Questions`
  section, or with `none`, has nothing to stop on. The plan's Open Questions
  element gains the carried form — the status word kept,
  `From: <brief path>, entry <n>`, `Not prototyped:` on a `needs prototype`
  entry, and `Assumed in:` naming the steps that assume an answer — whose
  status word and labels stay in English in a plan in another language.
  The approval gate is unchanged: a session that cannot ask still writes
  the plan only on approval.
- **Reminder hook.** `remind-plan-skill.sh`'s brief message names
  prototype (`/kenspc-prototype`), which records a prototype's answer in an
  existing brief, beside generate-brief and diagnose-bug. The hook still
  matches the Write tool only, so the prototype's edit of a brief does not
  reach it.
- **Release checklist.** Smoke row 1 counts eight commands. Row 3 checks
  the brief's `## Open Questions` (`open` or `needs prototype` entries,
  `Settled by:` on each `needs prototype` entry, `none` otherwise) and the
  `/kenspc-prototype` suggestion; row 4 checks generate-plan's exit
  question before any gap-check question, both answers, the carried form,
  `open` entries the gap rounds do not settle, the cannot-ask branch, and
  no question for a brief without the section. A new row 10 exercises
  `/kenspc-prototype`: the frame, the add commit holding only the
  prototype's paths, the answered entry, the remove commit and its body,
  `git diff <HEAD before the run> HEAD` printing nothing, the uncommitted
  brief, the leftovers list, the exit suggestion, what a run that stops
  says, a question with no brief, the development-database cases, the
  in-app UI case, the feature-slice case, and two requests that invoke no
  prototype skill. The end-to-end row becomes row 11. Pre-flight counts are
  unchanged.
- CLAUDE.md and both READMEs describe the prototype skill and the
  prototype path, and count eight skills and commands; the plugin and
  marketplace manifest descriptions gain prototyping. CLAUDE.md's writing
  rules for skill content gain the cannot-ask wording, and its Non-Goals
  record that the Open Questions grammar is written once, in
  generate-brief, with the prototype skill's one byte-identical copy of the
  Prototype line.

### Known behavior

- **Gates between the two commits.** Between the add and the remove commit,
  a typecheck, linter, or root-level project file that walks the repository
  reaches the prototype, and a pre-commit hook that runs one can reject the
  add commit, which stops the run. HEAD after a run that makes its remove
  commit holds no prototype; a run that stops between the two commits
  leaves it in HEAD, and its last message names the add commit and the
  commands that would remove it. The roadmap item on linters and build
  tools that walk into `.kenspc/` now names `prototypes/` too.
- **Leftovers after a prototype.** Files git does not track under the
  prototype's location — installed dependencies, build output, a local
  database file — stay after the remove commit, and the final message
  names them.
- **History keeps every prototype.** The remove commit takes the prototype
  out of the tree, not out of history: `git show <hash>` reads it, and
  anything it committed stays there. The hash resolves while the add commit
  is reachable; after a rebase that replays or drops it, or a squash merge,
  it resolves only in the clone that made it, until gc. The answer's text
  survives in the brief; the remove commit's body survives only while that
  commit is reachable, and a squash merge keeps it only when the squashed
  message keeps the body.

## 3.7.0 — 2026-09-25

Batch B. A `diagnose-bug` skill and its `/kenspc-diagnose` command take an
observed bug from reproduction to a task document for
`/kenspc-task-implement`, or to a brief for `/kenspc-plan` when the fix
needs a decision a task cannot make. `REVIEW_SCOPE=changes` is defined:
task-review computes the change set once, read-only, and every agent reads
it from the run directory; in an uncommitted run code-fixer commits
nothing and keeps a pre-fix record that regression-verifier judges the
fixes against. A new command, so a minor release. No CONTEXT key changes.
Release smoke: the batch's acceptance run,
`docs/dry-runs/batch-b-acceptance.md` — smoke row 9 in every case it names
and row 7 with the change-set check in four repository states, run
headless on macOS; its two findings on the checklist's name probe are
recorded there, one fixed and re-run before this tag and one a behavior
slip recorded in the roadmap. The batch's own task document was decomposed
and implemented by `/kenspc-task` and `/kenspc-task-implement` in this
repository, the first Doc-sync task generated from a plan's Documentation
impact; no separate smoke run was made for rows 1–6 and 8.

### Added

- **`diagnose-bug` skill and `/kenspc-diagnose`.** For a bug the user has
  observed — a wrong result, a crash, an error they can trigger. Three
  tiers: tier 1, a fix the user can already name that touches one file and
  needs no new test, is made directly and never reaches the skill (its
  description excludes it, along with explaining an error message or a
  stack trace and finding bugs in code); tier 2 gets a task document; tier 3
  — a fix that needs a new dependency, a change to an existing API
  contract, a database schema change, or a project configuration change,
  the stop conditions in task-implementer's AUTONOMY BOUNDARIES — gets a
  brief instead.
  - **Reproduction first.** A test in the project's test tree, run more
    than once and seen to fail for the reported reason, committed alone as
    `test: reproduce <symptom>` before any diagnosis; an intermittent
    failure is recorded with its observed rate, and the fix task then asks
    for a run of consecutive passes sized to it. Or, when no
    failing-capable test can be written (hardware, a real device, no test
    framework), the manual steps and the reason. A bug the skill cannot
    reproduce ends in a question listing each attempt (path, what it
    exercised, what happened); before asking, the skill removes the
    reproduction-test files it wrote in this run that are still untracked
    (`??`) — never a tracked file, a file the user added meanwhile, or
    anything under `.kenspc/` — or, when the removal is denied, names them
    in the question. It leaves no task document or brief and makes no
    commit besides the one-time `.gitignore` commit.
  - **Hypothesis loop.** `none — the root cause was visible on
    reproduction`, or three to five hypotheses listed at once, each with
    its verification method, verified in turn and recorded with the
    evidence; the skill stops and asks when none survives.
  - **The record and the tasks.** `docs/tasks/<name>.md` (`<name>` a slug of
    the symptom) holds a `## Diagnosis` section with nine fixed labels —
    `**Symptom:**`, `**Reproduction:**`, `**Root cause:**`,
    `**Hypotheses:**`, `**Fix scope:**`, `**Adjacent cases:**`, `**Tier:**`,
    `**Documentation impact:**`, `**Probes:**` — and no `Phase N` or
    `Step N` heading, then a fix task (the reproduction test passes, the
    full suite, build, and lint pass, nothing outside Fix scope changes but
    tests for the code the fix adds, and the reproduction test's assertions
    stay as they are; a manual reproduction's criterion is left for the
    user to verify and recorded as not verified), a regression-test task
    for the adjacent cases (omitted when there are none), and a
    `### Task N: Doc-sync` task written from generate-task's template by
    reference when the diagnosis's Documentation impact lists documents.
    The user confirms the task list before it is written; there is no
    review phase. The document is committed alone (`docs: add task <name>`),
    and the skill asks whether to run `/kenspc-task-implement` on it now or
    implement interactively, first warning when Fix scope holds a file with
    the user's uncommitted changes; a session that cannot ask prints the
    suggestion and stops, and writes beside an existing document rather
    than overwrite it.
  - **The brief exit.** Tier 3 writes `docs/briefs/<name>.md`, starting
    `# Requirement Brief:`, in generate-brief's template with no
    `Discovery Mode:` field; it is not committed, and the skill suggests
    `/kenspc-plan <path>` without invoking it.
  - **Probe directory.** A probe, copy, or mutant goes in
    `.kenspc/runs/<YYYYMMDD-HHMMSS>-diagnose-<name>/scratch/orchestrator/<n>/`,
    a run directory prepared as the `canonical:run-dir` block prescribes,
    by reference, with no third copy of the block. A "does this change
    remove the symptom" experiment runs on a copy under scratch, and a
    mutant used as evidence follows the three-step mutation rule the review
    agents carry (unmutated copy passes, control mutant fails, then mutants
    count). The diagnosis modifies no tracked file.
  - **The commits it makes:** the reproduction test, the task document,
    and — when it prepared a run directory in a project that did not yet
    ignore `.kenspc/` — the one-time `.gitignore` commit, the single
    exception to "modifies no tracked file". A commit that fails — a hook
    that runs the suite rejects the red test — stops the run and asks the
    user, with no retry and no `--no-verify`. A run that ends after the
    reproduction commit without a document names that commit and offers
    `git revert`.
- **`change-set.md`.** A fixed file under `RUN_DIR`, written by task-review
  in a review without a task document before any agent is dispatched:
  `# Change set`, `Mode: uncommitted` or `Mode: commits`, `Base:` or
  `Range:`, the `Diff:` command, and a `Status | Path` table. The five
  reviewers, code-fixer, and regression-verifier read it there; no CONTEXT
  key was added, for the reason `RUN_DIR` replaced `REVIEW_REPORTS` and
  `ACCOUNTABILITY_LIST`.
- **Reminder hook messages.** `remind-plan-skill.sh`'s messages for
  `docs/tasks/` and `docs/briefs/` name diagnose-bug (`/kenspc-diagnose`)
  beside generate-task and generate-brief.
- **Guard extensions, counts unchanged** (`guards run: 10`,
  `self-tests run: 9`). `check-doc-sync-anchors.sh` adds
  `diagnose-bug/SKILL.md` to its `Documentation impact` and `Doc-sync`
  groups (nine files). `check-run-contract.sh` gains check 5: the literal
  `change-set.md` is named in `task-review/SKILL.md`, `code-fixer.md`,
  `regression-verifier.md`, and `requirements-reviewer.md` (the drift guard
  carries it to the other four reviewers), and the pre-fix record's
  `pre-fix/index.txt` in `code-fixer.md` and `regression-verifier.md`, with
  self-test mutations that rename every occurrence of each name in each of
  its carriers in turn.

### Changed

- **`REVIEW_SCOPE=changes` defined.** task-review computes the change set
  once, with read-only git commands only — no commit, stash, checkout, add,
  or reset — and pins every SHA before the run-directory preparation, so
  its one-time `.gitignore` commit is never part of the set. `uncommitted`
  when `git status --porcelain` lists any path outside `.kenspc/` (staged,
  unstaged, and untracked, against HEAD; read with `-uall` and unquoted
  paths, a rename under its new path); `commits` when the tree is clean
  (the commits ahead of the upstream, diffed from their merge base with it,
  when an upstream exists and the range has commits, otherwise
  `<HEAD~1>..<HEAD>`). When a commit these defaults name does not exist,
  git's empty tree stands in for it: `Range: <empty tree>..<HEAD>
  (root commit)`, or `Base: <empty tree> (no commit yet)` on an unborn
  branch; in a shallow clone, or when `git merge-base` finds no common
  ancestor with the upstream, the run asks for a range instead.
  CUSTOM_INSTRUCTIONS naming commits or a range replace the default, named
  paths narrow it, and a set that comes out empty stops the run before any
  dispatch; one line tells the user the mode, the base or range, and the
  file count. Before, each reviewer worked out its own set from git. Source:
  the v3.5.1 acceptance's Windows run, observation 2, where code-fixer
  committed the reviewed, uncommitted `Program.cs` unchanged as `5b4f1d4` to
  give its three fix commits a base, because nothing said how to handle an
  uncommitted change; the orchestrator itself committed only `.gitignore`.
  Recorded in that acceptance session, not under `docs/dry-runs/`.
- **code-fixer's uncommitted mode.** When `change-set.md` says
  `Mode: uncommitted`, code-fixer applies every fix to the working tree and
  commits nothing — no baseline commit of the user's change, no fix commit,
  no stash — and runs no checkout, restore, reset, clean, or add, which
  would erase or restage the user's uncommitted change. Before a file's
  first edit it records the file under
  `RUN_DIR/scratch/code-fixer/pre-fix/` — a `.txt` copy of its content
  (`pre-fix/<path>.txt`, a `.test.` or `.spec.` segment of the name renamed
  `.probe.`, so the copy clears a runner's pattern and the release
  checklist's name probe alike) and a line in `pre-fix/index.txt` (`copied`,
  `created`, or `deleted <path>`), written once per run — so a fix that
  breaks the build is edited back or restored from its copy, and
  regression-verifier can tell the fixes from the user's hunks.
  FIXED rows carry `—` in Commit, and its reply names the uncommitted
  files. In `Mode: commits` and with a task document, each fix is still its
  own commit, and a fix to a file that already carries uncommitted changes
  the run did not make is deferred rather than committed with them. Its
  PREREQUISITE CHECK also stops when a changes-mode run has no
  `change-set.md`, and names the missing files; its OBJECTIVE and
  PROCESSING APPROACH defer to the FIXING RULES mode rule. task-review's
  Next steps gains a bullet naming the uncommitted files for the user to
  review and commit, when there are any, and its verification list and
  PASS / FAIL bullets read "the fixes (fix commits, or the uncommitted
  fixes of an `uncommitted` run)".
- **regression-verifier's check 4.** In an uncommitted run it reads
  code-fixer's pre-fix record instead of fix commits: for each file
  `pre-fix/index.txt` names, the fixes are the difference between the
  `.txt` copy and the working file (a created file whole, a deleted file's
  copy), and a path the index does not name is the user's — so a dirty
  file outside a narrowed set or a build output is never read as fix
  output, and a regression a fix made inside a user hunk cannot hide in
  the user's diff. A commit code-fixer made in such a run
  fails row 5. It reads `change-set.md` for the set's boundary and stops
  when a changes-mode run has none.
- **The reviewers' three shared sections.** CONTEXT YOU WILL RECEIVE,
  PREREQUISITES, and FILE COVERAGE, byte-identical in all five: with
  `RUN_DIR`, a changes-mode reviewer reviews the files `change-set.md`
  lists and runs its diff command, and stops when that file is missing
  rather than derive the set itself; standalone, without `RUN_DIR`, it
  runs `git status`, `git diff`, `git diff --cached`, and `git log` as
  before.
- **Release checklist.** Smoke row 1 counts seven commands. A new row 9
  exercises `/kenspc-diagnose`: the reproduction test written, run,
  failing, and committed before the task document; the committed task
  document with the nine `## Diagnosis` labels in order, `### Task 1` at
  `**Status:** TODO`, a regression-test task exactly when adjacent cases
  are listed, and a Doc-sync task when documents are affected;
  task-implement's Step 1 validation passing on it, with no `Phase N` or
  `Step N` heading; the exit question; the manual-reproduction path; a
  signature-changing fix producing a brief and no task document; the probe
  directory and its `find` probe; the one-time `.gitignore` commit as the
  only other commit; the not-reproduced stop; and a stack-trace question
  invoking no skill. The end-to-end row becomes row 10. Row 7 gains a
  change-set check for a run with no task document: `change-set.md` with
  `Mode:`, the five FILE COVERAGE lists matching it, no commit, stash,
  checkout, add, or reset by the orchestrator besides the `.gitignore`
  commit, the expected `Base:` / `Range:`, Commit cells, and Next steps
  bullet per mode, regression-verifier's uncommitted branch, the range
  pinned before the `.gitignore` commit, an unborn branch, and the
  custom-instructions override. Pre-flight counts are unchanged.
- CLAUDE.md and both READMEs describe the diagnosis path, seven skills and
  commands, and `change-set.md`; the plugin and marketplace manifest
  descriptions gain bug diagnosis (`plugin.json` says what the skills cover
  and what the eleven subagents do).

### Known behavior

- **Red interval after a diagnosis.** The reproduction test is committed
  before the fix exists, so it fails — and a CI that gates on the suite is
  red — until the fix task lands.
- **Fixes left uncommitted.** In an uncommitted review run, the fixes stay
  in the working tree for the user to review and commit; the final
  report's Next steps names the files.

## 3.6.0 — 2026-09-25

Two batches. Batch A: a documentation path from the plan to the
implementation run. Plans state which durable documents they make stale,
the task document ends with a Doc-sync task that brings those documents up
to date, and decisions made during implementation are promoted into them or
reported for the user to place. The task-document reviewer gains a third
angle, Consistency with CLAUDE.md. Roadmap items 9 and 2: the run
directory's scratch space is safe to leave behind — every probe carries a
name the project's test runner does not collect, each writer has its own
numbered attempt directory, regression-verifier runs the project's build,
test, and lint commands unmodified, and code-fixer changes no project
configuration for the plugin's files. No CONTEXT key changes and no
command-surface changes. Release smoke: the two acceptance runs,
`docs/dry-runs/batch-a-acceptance.md` (rows 4–6) and
`docs/dry-runs/scratch-probes-acceptance.md` (row 7 with the run-directory
check); no separate smoke run was made for this tag.

### Added

- **Documentation impact.** The one plan element generate-plan always
  writes (`## Documentation impact`): the durable documents the plan's steps
  make stale — per document the path, the section where known, what must
  change, and the causing step — or the single line `N/A — <reason>`. A
  document that was considered and is unaffected can be recorded among the
  entries as `<path> — N/A for this document: <reason>`, which is not a list
  entry and never mixes with the whole-body form (defined after acceptance
  observation O1). The durable documents are the ones the project's CLAUDE.md names (a
  documentation table where one exists, otherwise the documents it names in
  prose), or README.md and CLAUDE.md when it names none.
  `plan-document-reviewer`'s Completeness angle checks the element: absent;
  N/A without a reason, or with one the steps contradict; a document the
  steps modify is missing; a listed document no step changes. The plan
  example shows the section.
- **Doc-sync task.** When the plan's element names documents, generate-task
  ends every task document, phase-specific ones included, with
  `### Task N: Doc-sync` and `Depends on: Task 1-<N-1>`, written from a fixed
  template that lists the documents and carries the promotion instruction in
  the task's own text. For a document an earlier task already edits, the
  Doc-sync task verifies it against the implementation instead of redoing
  the planned edit, while still correcting a statement the implementation
  contradicts and writing promoted decisions into it. The task is exempt
  from the sizing table. A listed document that does not exist on disk
  blocks the task, with the path named, instead of being created; an entry
  that leaves its document to another task document is exempt, since a later
  phase may create that document. `task-document-reviewer`'s Completeness angle checks
  that it exists, is last, covers every other task, and lists the element's
  documents; a plan without the element is a Plan-Level Concern. The task
  example shows it as Task 6.
- **Decisions needing a home.** task-implementer's DECISION PROMOTION rules
  give each earlier decision a Doc-sync task reads one of three outcomes:
  promoted (written into a listed document, in that document's language),
  needs a home (no listed document fits; reported with a suggested
  destination and written nowhere), or local, the default. Schema D gains an
  always-rendered `## Decisions needing a home` section (`none` when empty),
  and task-implement's Schema G turns each entry into a Next steps bullet,
  plus one bullet when the Doc-sync task is BLOCKED, and one naming the
  listed documents to re-check against the fix commits when a Doc-sync task
  was DONE and code-fixer's statistics line reports FIXED greater than 0 —
  the review's fixes land after the Doc-sync task. In a run without a
  Doc-sync task, the roll-up classifies the DONE tasks' decisions itself and
  writes no document.
- **Angle 3, Consistency with CLAUDE.md,** in `task-document-reviewer`:
  written-rule departures, task text carried into a code artifact or a
  document in a language other than that artifact's own, and undecided git
  workflow steps. A plan-level cause with a task-level symptom is fixed in
  the task document and also recorded as a Plan-Level Concern.
- `scripts/check-doc-sync-anchors.sh` with `--self-test`:
  `Documentation impact`, `Doc-sync`, and `Decisions needing a home` stay
  present in the eight files that write, check, or render them.
- `docs/dry-runs/batch-a-acceptance.md`: the batch A acceptance run on
  macOS — smoke rows 4–6 with their batch A additions, a forced-BLOCKED
  round, and the three reviewer negative cases.
- `docs/dry-runs/scratch-probes-acceptance.md`: the scratch-probes
  acceptance run on macOS — smoke row 7 with every item of the run-directory
  check, in a vitest project whose config sets only `globals: true`. The
  three checks batch A § 8 failed came back clean: no collectable name among
  791 scratch files, a bare `npm test` passing after the run, no
  configuration file added by any agent. One FAIL, F1 — logs and a helper
  script in the session scratchpad — classified as checklist wording (see
  Changed).

### Changed

- **Dependency gate.** task-implementer reads each task's `Depends on` line
  and marks the task BLOCKED with `depends on Task N (<status>)` when a named
  task is not DONE — BLOCKED in this run or an earlier one, not yet
  processed, or absent from the task document (status `not found`). This
  changes behavior for every task with a `Depends on` line, not only the
  Doc-sync task: a task that used to be attempted after a blocked dependency
  is now blocked. A later run skips a task already marked BLOCKED, so the
  gate's unblock step tells the user to set the task back to TODO once the
  dependency is DONE, correcting the `Depends on` line first for
  `not found`.
- **`Depends on` semantics.** The annotation covers any hard ordering
  dependency, within or across phases (a single task, an ASCII-hyphen range
  such as `Task 1-5`, or a comma-separated list), not only cross-phase ones.
  It names tasks in the same task document only, since the gate looks task
  numbers up in the document it runs; a phase-specific task document treats
  earlier phases' work as existing code, and its Dependency note names the
  earlier phases' task documents it assumes are implemented.
  The note at the top of a task document is now the "Dependency note", and
  `task-document-reviewer`'s Execution Order angle checks every task with a
  `Depends on` line.
- **Task-document language.** generate-task writes the task document in the
  plan document's language unless the user asks otherwise; text carried into
  code artifacts follows task-implementer's CODE ARTIFACTS LANGUAGE rule. The
  plugin sets no default language of its own.
- **Task-document reviewer angles: 2 → 3.** generate-task's review table
  shows three rows.
- **Guard counts:** `guards run: 10`, `self-tests run: 9`. The release
  checklist's pre-flight expects them, and smoke rows 4–6 check the
  `## Documentation impact` section, the last `### Task N: Doc-sync` task
  and a three-row Schema E table, and `## Decisions needing a home` with
  its Next steps bullets, together with a forced-BLOCKED run (not-synced
  bullet, verdict PARTIAL) and the re-check bullet after review fixes.
- CLAUDE.md gains a Durable documents table, the list this repository's own
  plans determine their Documentation impact from, and describes the
  documentation path and the dependency gate.
- **Scratch layout: one subdirectory per writer.** Probe and temporary files
  under `RUN_DIR/scratch/` go in `angle-<n>/` per reviewer (unchanged),
  `code-fixer/`, `regression-verifier/`, and `orchestrator/` for the
  orchestrating session when it runs a probe of its own. code-fixer and
  regression-verifier used to write to `scratch/` itself. The
  `canonical:run-dir` Scratch space bullet in both review skills, the two
  worker agents' `RUN_DIR` bullets, the README's Run directory section, and
  CLAUDE.md name the four locations. Source:
  `docs/dry-runs/batch-a-acceptance.md` § 8, where the two workers made up
  their own `scratch/fixer/` and `scratch/verifier/` directories.
- **Runner-safe scratch names; starting over means a new subdirectory.**
  Every file under the run's scratch directory is named so the project's
  test runner does not collect it: for vitest and jest with their default
  patterns, no `.test.` or `.spec.` segment in a file name, no file named
  `test.*` or `spec.*` (jest's default `testMatch` collects both), no
  `__tests__` directory, and no `__mocks__` directory (jest's haste map
  crawls `.kenspc/` and reports a copied `__mocks__` file as a duplicate
  manual mock; such a copy also risks standing in for the user's own mock);
  where the project configures its own pattern, or for any other runner,
  whatever that configuration actually collects (pytest `test_*.py` /
  `*_test.py`, Go `_test.go`). A jest project keeps the `__mocks__` rule
  whatever its `testMatch`: the haste map registers `__mocks__` files under
  `roots` regardless. `probe.mts`, `probe-2.probe.ts`, and `.txt`
  for anything that need not run are safe. A probe that has to execute runs
  as a plain script or through a runner config kept in the agent's scratch
  directory; a mutant copy of the test tree renames its test files as they
  are copied (`split.test.ts` becomes `split.probe.ts`). Every attempt lives
  in a numbered subdirectory of the agent's scratch directory from the first
  (`scratch/angle-5/1/`), and an agent that starts over takes the next
  number (`scratch/angle-5/2/`), never a delete. A scratch runner config is
  rooted at the current attempt's numbered directory (vitest `root`, jest
  `rootDir`), so it collects only that attempt's files. A mutation check
  goes in three steps: the unmutated copy passes under that config, or the
  check is reported as not made, with the reason, never as surviving
  mutants (regression-verifier's check 4 records the test as "not
  mutation-checked" and does not flag it); a deliberately broken control
  mutant fails, which proves the run exercises the copy rather than the
  original; only then do failing mutants count as killed and passing ones as
  survivors. When every mutant fails on an import or setup error, every
  mutant looks killed, and when the tests still import the original, every
  mutant looks like a survivor. A file that already carries a collectable
  name is renamed onto a path that does not exist yet; renaming over an
  existing file is a delete. The
  rule is in the five reviewers' ROLE section (byte-identical, so
  `check-review-agent-drift.sh` guards it), the two worker agents' `RUN_DIR`
  bullets, and the `canonical:run-dir` block. The release checklist's
  run-directory check gains a `find` probe for collectable names, an
  unmodified test run from the repository root, a check that no agent
  changed test-runner config, linter config, ignore files, `tsconfig`, or
  package scripts,
  and trace checks that regression-verifier ran the project's commands
  unmodified and compared the runner's collected files against `.kenspc/`,
  that nothing under the run directory was deleted, and, when an agent ran a
  mutation check, that its unmutated baseline passed first under a config
  rooted at the attempt's directory and a control mutant failed. The checks
  run in a vitest project whose vitest config sets only a setup file or
  `globals` and keeps the default include: the first two can fail there,
  and a scratch config that drops the setup fails the baseline. CLAUDE.md
  records the lesson: git-ignored is not tool-ignored.
  Source:
  `docs/dry-runs/batch-a-acceptance.md` § 8, where 68 probe files named
  `*.test.ts`, single probes and whole copies of the `test/` tree, were
  collected by vitest's default include and made a bare `npm test` fail.
- **regression-verifier runs build, test, and lint unmodified.**
  VERIFICATION CHECKS item 3 runs each command as the project configures it
  (`package.json` scripts, CLAUDE.md, the solution or `pytest` config), with
  no path filter or exclude added. When files under `.kenspc/`, this run's
  scratch or an earlier run's, make a command fail, alone or alongside
  failures in the project's own files, that command's row is FAIL with those
  files named in the Detail cell; a re-run narrowed only to leave out
  `.kenspc/` may be added to Detail as information but does not change the
  Result. When the runner collected files under `.kenspc/`, the test row's
  Detail names them, whether the run passed or failed, and a passing run
  stays PASS; they are found by comparing the runner's list of collected
  files (`vitest list --filesOnly`, `jest --listTests`) against `.kenspc/`;
  for a runner without such a list, or when the list command errors, Detail
  says the check was not made, and the Result stays what the test run set.
  Beyond about ten such files, Detail names the directories that hold them,
  each with a file count. When the collected files passed, the final
  report's Next steps (task-review's Next steps rules, task-implement's
  Schema G) carries one bullet naming them and asking the user to delete
  them: runs are never deleted and the plugin deletes nothing itself, so a
  passing probe stays in the user's own test run. Build and lint are included
  because those tools walk the run directory too: ESLint's flat config
  ignores only `node_modules` and `.git` by default. Keeping scratch files
  out of them is still open (`docs/roadmap.md`). Source:
  `docs/dry-runs/batch-a-acceptance.md` § 8, where regression-verifier
  passed the test row on a narrowed `npx vitest run --dir test` while the
  project's own `npm test` failed.
- **code-fixer changes no project configuration for the plugin's files,
  and reports scratch pollution.** code-fixer does not modify test-runner
  config, linter config, ignore files, `tsconfig`, or package scripts to
  accommodate files the plugin wrote under `.kenspc/`. When the project's
  build, test, or lint command fails only because of files under `.kenspc/`,
  this run's scratch or an earlier run's, `schema-b.md` carries an optional
  scratch-pollution note after the Deferred Issues prose and before the
  statistics line, which stays the file's last line. The note names those
  files (beyond about ten, the directories that hold them, each with a file
  count) and the command used to verify the fixes, narrowed only to leave
  out `.kenspc/`: a filter such as `--dir test` would also drop tests kept
  beside the source.
  code-fixer's reply carries the note, the `## Fixes` section of the Schema F
  and Schema G final reports renders it, and regression-verifier reads it as
  part of `schema-b.md`. Source:
  `docs/dry-runs/batch-a-acceptance.md` § 8, where code-fixer "fixed" the
  collision by adding a `vitest.config.ts` that excludes `.kenspc/**` to the
  user's project.
- **Run-directory check: logs may sit in the session scratchpad.** The
  release checklist's bullet that placed every probe or temporary file
  under the run directory now names what has to be there — probes, copies
  of project files, mutants, runner configs — and lets the logs, listings,
  and helper scripts an agent writes for its own verification sit in Claude
  Code's per-session scratchpad, which the harness tells every subagent to
  use instead of `/tmp`. The agents' `RUN_DIR` rule is unchanged: the plugin
  still asks for temporary files under `RUN_DIR/scratch/`; the check fails
  only on files a runner, linter, or build could pick up, or that copy
  project files outside the run's record. Source:
  `docs/dry-runs/scratch-probes-acceptance.md` § 6, where code-fixer and
  regression-verifier put ten log and helper files in the scratchpad and
  every probe, copy, and mutant under `scratch/<agent>/1/`; batch A's
  task-implementer and code-fixer had done the same, unseen by a check that
  listed only `/private/tmp`'s top level.

### Upgrading from 3.5.x

Run directories that 3.5.x left under `.kenspc/runs/` can hold probe files
with collectable names, such as `probe.test.ts` or whole copies of a `test/`
tree. The unmodified build, test, and lint runs now report them, so remove
those run directories after upgrading. The plugin deletes nothing itself.

### Branching stance

The plugin takes no side on branching. The default is unchanged: no branch,
commits on the current branch. Whether to branch is decided at plan time,
when the user approves the plan. `task-document-reviewer` fixes a branch,
pull-request, rebase, or tag step the plan did not prescribe, or that a
loaded CLAUDE.md contradicts, back to the default and records a Plan-Level
Concern naming both sources; `task-implementer` follows the task document as
written and asks nothing.

## 3.5.1 — 2026-09-24

Fixes from the v3.5.0 release smoke test (macOS headless; Windows TUI and
headless). v3.5.0 was not tagged, so this is the first tagged release of the
G6 reviewer-layer changes. No CONTEXT key changes and no command-surface
changes.

### Fixed

- **Ignore check misread CRLF `.gitignore` files (Windows).** A blank line in
  a CRLF `.gitignore` parses as an empty pattern, and
  `git check-ignore -q .kenspc/` then reported the directory as ignored when
  nothing ignored it, so the one-time `.gitignore` commit was skipped. The
  `canonical:run-dir` block now asks about a probe path under the directory,
  `.kenspc/runs/probe`, which only a real `.kenspc/` rule matches, and the
  appended line keeps the file's existing line endings.
- **Background dispatch.** The skills never said whether an Agent call runs
  in the foreground, and the model's choice varied from run to run. A
  background call returns at once, so the next step ran without the result,
  and a headless session stopped the agent when it exited. Every dispatch —
  task-implementer, the five reviewers, code-fixer, regression-verifier, and
  the three document reviewers — now sets `run_in_background: false`. The
  five reviewers still go out in one message and run in parallel. The
  parameter exists in headless (`claude -p`) and SDK sessions, which is
  where the failure occurred; the interactive Agent tool (Claude Code
  2.1.281) has no such parameter and runs subagents asynchronously, handing
  each result back within the same turn.
- **Transition lines translated.** `Implementation phase complete.` and
  `Proceeding to code review.` were rendered in the conversation language,
  which broke the release checklist's grep for the Phase 1 → Phase 2
  boundary. Both now stay in English; the lines between them follow the
  conversation language.
- The canonical dispatch block said "the CONTEXT block from Step 2", which
  holds only in task-review. It now says "constructed above" (identical in
  both skills; the block hash changes).
- **Document reviewers and untracked documents.** When the plan, task, or
  guide document was not yet tracked, its first review commit contained the
  whole document, hiding what the review changed. `plan-document-reviewer`,
  `task-document-reviewer`, and `guide-document-reviewer` now commit an
  untracked document unchanged first (`docs: add <type> <name>`, adapted to
  the project's commit conventions), then commit each angle's fixes.
- `claude plugin validate --strict` failed on the marketplace manifest's
  missing top-level `description`; it now has one.

### Changed

- **Planned Dispatch tables retired** from all six dispatch points
  (task-implement Phase 1 and Phase 2, task-review, generate-plan,
  generate-task, generate-guide). The tables were decorative — Agent calls
  are visible in the TUI anyway — and whether they appeared depended on the
  model: the July runs and Opus 5 rendered them, Opus 5.5 did not, headless
  or TUI. A one-line notice stays before each dispatch; task-review and
  task-implement Phase 2 gain "Dispatching 5 review agents now." Release
  checklist rows 4–8 now pass on the Agent call followed by the result
  schema.
- **Scratch space.** Probe files, copies, and other temporary files go under
  `RUN_DIR/scratch/`, which is ignored with the run directory and needs no
  cleanup: each reviewer in its own `scratch/angle-<n>/` (so five parallel
  reviewers never write the same file), code-fixer and regression-verifier
  in `scratch/` itself. In the smoke test reviewers on both platforms left
  probe files in `/tmp`, and a verifier's `rm -rf` was denied by the user's
  permission rules, so it fell back to judging fixes by reading code. The
  reviewer invariant now reads, identically in the reviewers' ROLE, the
  canonical dispatch block, the README, and CLAUDE.md: "Each reviewer is
  read-only on the working tree and writes only under `RUN_DIR`: its report
  at `RUN_DIR/angle-<n>.md`, and probe and temporary files under
  `RUN_DIR/scratch/angle-<n>/`." Standalone reviewers, without `RUN_DIR`,
  still write no file.
- Release checklist pre-flight adds `claude plugin validate --strict` for the
  repository (marketplace manifest) and for `plugins/kenspc` (plugin
  manifest, skills, agents, commands): four checks. Guard counts are
  unchanged (`guards run: 9`, `self-tests run: 8`). The run-directory check
  for rows 6 and 7 adds foreground dispatch, `scratch/`, and the CRLF
  `.gitignore` case.
- `check-run-contract.sh` runs the run-dir block's ignore probe against a
  CRLF `.gitignore` holding a blank line, with and without a `.kenspc/`
  rule, with global and system git config masked. Its self-test reverts the
  probe to `.kenspc/` in both skills to reproduce the Windows case.

### Known behavior

Documented in the README; not changed in this release:

- With `REVIEW_SCOPE=changes`, each reviewer works out the change set on its
  own, so the five angles can review slightly different sets. Planned for
  the next minor release: the orchestrator computes the set once and passes
  it to all five.
- In interactive sessions, subagents run asynchronously and hand their
  results back; `run_in_background: false` takes effect only in headless and
  SDK sessions.
- The plugin does not create branches; commits follow the project's
  CLAUDE.md and otherwise land on the current branch.
- The SessionEnd telemetry hook can log a false missed-review entry when a
  headless session runs several turns, or when a session exits at a
  confirmation prompt.

## 3.5.0 — 2026-09-23

> Not tagged: the release smoke test failed on macOS and Windows.
> Superseded by 3.5.1, which lists the fixes.

Reviewer-layer rightsizing (G6). The five review angles now report against a
severity-calibrated policy and a rubric of named failure modes instead of a
coverage-maximizing checklist; review reports travel between agents through a
per-run directory instead of through the main session's context; every
finding carries an angle-prefixed ID that code-fixer and regression-verifier
account for mechanically; and effort follows the session except in three
files. Minor bump: the command surface is unchanged, and a standalone
`@kenspc:<reviewer>` invocation keeps its output shape. CONTEXT contract
change: `RUN_DIR` is added — optional for the 5 review-angle agents, required
for `code-fixer` and `regression-verifier` — and `REVIEW_REPORTS` /
`ACCOUNTABILITY_LIST` are retired.

### Rationale

Nine `/kenspc-task-implement` runs (2026-06-29 to 2026-09-08, on Opus 4.8,
Fable 5, and Opus 5) produced 452 findings across their Schema B
accountability lists:

- HIGH: 37 reported, 12 after deduplication, all 12 handled.
- MEDIUM: 59% fixed.
- LOW: 289 findings — 64% of the total — with a 13% fix rate; code-fixer
  judged 88 of them NOT APPLICABLE. The NOT APPLICABLE rate was 33% on
  Fable 5 and 11% on Opus 5.

The volume traced back to the reviewers' shared instruction to report every
issue "including ones you are uncertain about … Your goal here is coverage",
with filtering left to the fixer. It also cost the main session: rendering
every report verbatim grew one run's context to 414k tokens and forced
another to compact, and when the orchestrator relayed the reports to the
verifier through its prompt it abbreviated the list, which produced a false
FAIL.

Anthropic's guidance for the Claude 5 generation points the same way:
replace rules with judgement, stop over-constraining skills, and start from
the model's default effort — re-tuned at each generation — raising it only
where work under-executes:

- Thariq Shihipar, [The new rules of context engineering for Claude 5 generation models](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models), claude.com blog, 2026-07-24
- Lydia Hallie, [Choosing a Claude model and effort level in Claude Code](https://claude.com/blog/claude-model-and-effort-level-in-claude-code), claude.com blog, 2026-07-07
- Lance Martin, [Agent Harness Design: 3 Patterns for Harnessing Claude's Intelligence](https://claude.com/blog/harnessing-claudes-intelligence), claude.com blog, 2026-04-02
- Claude Academy, [Choosing the right effort level in Claude Code](https://academy.claude.com/tutorials/choosing-the-right-effort-level-in-claude-code)

v3.0 recorded that "don't nitpick"-style wording makes models suppress real
findings, so the new policy keeps an explicit counterweight: uncertainty
lowers a finding's Confidence instead of dropping a HIGH or MEDIUM candidate.
A HIGH handling rate below 100% in the acceptance baseline
(`docs/dry-runs/g6-baseline.md`) counts as a regression of that wording.

Unchanged by design: fresh-context independent review, unconditional
dispatch of all five angles, regression-verifier's re-verification of fixes,
the Schema A–G section structure, `shared/code-craft-principles.md`, and
`shared/discovery-framework.md`. Merging the bug and edge-case angles is
deferred until the new rubrics have run.

### Removed

- The five reviewers' shared output paragraph ("Report every issue you find
  … Your goal here is coverage") (G6-a).
- `code-fixer`'s "LOW: do not fix" rule (G6-a).
- Generic REVIEW CHECKLIST items — checks the model performs without being
  told (G6-c):
  - requirements: orphaned files or dead code from incomplete work. The
    other three questions became named failure modes or the passing
    statement.
  - edge-case: boundary values (min/max, zero, negative, overflow) and
    concurrency (bug's check-then-act covers the case that matters). The
    generic null/empty, malicious-input, and resource-cleanup questions are
    each replaced by a narrower named mode: empty treated as absent,
    trusting boundary input, shared-resource lifetime.
  - quality: naming conventions, project structure, DRY, SOLID, magic
    numbers and hardcoded values, code complexity, import organization.
    These are in scope now only where CLAUDE.md, README, or adjacent code
    states them.
  - bug: off-by-one, null/undefined references, missing async/await,
    resource leaks, database query correctness and N+1, implicit type
    coercion, and generic state management. Happy-path and error-path
    tracing became the passing statement.
  - test: "are core logic functions tested", edge-case coverage
    (null/empty/boundary), integration tests for critical paths, and the
    stand-alone behavior-not-implementation question. Error-path coverage,
    naming the missing tests, and following the project's test framework
    are folded into the passing statement.
- `effort:` frontmatter from 14 files: the `generate-brief`,
  `generate-task`, `generate-guide`, `task-implement`, and `task-review`
  skills; the 5 review-angle agents; `regression-verifier`; and the 3
  document reviewers (G6-e).
- The CONTEXT keys `REVIEW_REPORTS` and `ACCOUNTABILITY_LIST` (G6-d).
- `DEDUPED` as a Schema B row action — it is now a count (G6-f).
- Pinned model-version wording ("aligned with Opus 4.8" and similar) in
  `plugin.json`, README, and CLAUDE.md (G6-e). Historical CHANGELOG entries
  and the document titles cited in the README Acknowledgements are left as
  they are.
- The release checklist's "every file declares effort" loop, which printed
  a warning but always exited 0.

### Changed

- **Output policy (G6-a).** The 5 review-angle agents share a
  severity-calibrated policy, byte-identical and drift-guarded. HIGH needs
  a concrete failure path — wrong result, data loss, crash, or security
  exposure — and the input or state that triggers it. MEDIUM needs a stated
  consequence, or a departure from a written convention in CLAUDE.md,
  README, or adjacent code. LOW is reported only when it is small, fixable
  alongside the change, and anchored to a written convention or a specific
  defect. A style preference with no written convention behind it is not a
  finding and is not listed as an observation either.
- **code-fixer triage (G6-a).** Triage uses the same definitions. LOW
  follows MEDIUM's rule — fix if localized and low-risk, otherwise defer.
  A NOT APPLICABLE row carries its reason in the Action cell
  (`NOT APPLICABLE — <reason>`, naming the part of the definition that
  fails); a DEFERRED paragraph names its constraint.
- **Angle 3 (G6-b).** `quality-reviewer` now reviews project conventions and
  existing patterns: rules written in CLAUDE.md or README and patterns
  visible in adjacent code. The file and dispatch name are unchanged, and so
  are the two triple-condition bullets (Over-engineering, Drive-by
  refactoring). Its description, OBJECTIVE, and closing line ("Angle 3:
  Project Conventions"), both Planned Dispatch tables, the task-review
  Quality bar, the README agents table, and CLAUDE.md follow the new scope.
- **Rubric checklists (G6-c).** Each REVIEW CHECKLIST is now a one-sentence
  passing statement plus named failure modes; bullets per angle went from
  4/7/9/9/9 to 3/6/4/4/3 (bug's four include one "not a finding"). Modes
  taken from run evidence: tautological test; unverified interaction (a
  stubbed collaborator whose call arguments are never asserted); fail-open
  guard; spec–implementation drift; shared-resource lifetime and late
  failure overwriting a settled result (the two HIGH clusters of the
  2026-09-08 run); and compiler-enforced exhaustiveness reported as a
  missing default case, listed as not a finding. Trusting boundary input is
  kept without run evidence because it is a security boundary. bug and
  edge-case do not list the same mode. The frontmatter descriptions of the
  requirements, edge-case, bug, and test reviewers match their new rubrics.
- **Run directory (G6-d).** `task-review` (Step 1) and `task-implement`
  (Phase 2 Step 1) prepare `<repo root>/.kenspc/runs/<YYYYMMDD-HHMMSS>-<slug>`
  (slug: the task document's name, or `changes`) as an absolute,
  forward-slashed path and pass it as `RUN_DIR`. If
  `git check-ignore -q .kenspc/` exits 1 (the trailing slash matters for a
  directory that does not exist yet), `.kenspc/` is appended to `.gitignore`
  and committed on its own with a pathspec commit. The message follows the
  project's commit conventions, and a hook rejection stops the run — no
  retry, no `--no-verify`. This procedure is a byte-identical
  `canonical:run-dir` block in both skills. Each reviewer, read-only on the
  working tree, writes only `RUN_DIR/angle-<n>.md` and replies with its
  Findings table, the path, and its closing line; without `RUN_DIR` it
  replies inline and writes nothing. `code-fixer` reads the reports from the
  directory and writes `schema-b.md`; `regression-verifier` reads both.
  Runs accumulate; there is no automatic cleanup.
- **Final report (G6-d).** The Fixes section of Schema F and Schema G is
  code-fixer's reply: statistics line, Per-angle Results table, HIGH and
  MEDIUM rows with their Deferred Issues paragraphs, and the full path of
  `schema-b.md`, where the LOW rows and prose remain. Next steps list each
  HIGH or MEDIUM DEFERRED issue; LOW deferrals get one bullet with their
  count and the path. The Schema A roll-up, Schema C, and the Verdict
  section are unchanged.
- **Accountability contract (G6-f).** Reviewer issue IDs carry the angle's
  letter (`R`, `E`, `Q`, `B`, `T`) and a sequence number. Schema B has one
  row per unique issue with a Source column listing every ID it accounts
  for, primary first; the other IDs count as DEDUPED. A Per-angle Results
  table and a fixed statistics line follow: `total reported N (R n, E n,
  Q n, B n, T n), deduplicated to N unique, FIXED N, DEFERRED N,
  NOT APPLICABLE N, DEDUPED N`. regression-verifier's row 1 compares the
  reports' ID set with the Source IDs and checks total = FIXED + DEFERRED +
  NOT APPLICABLE + DEDUPED and unique = FIXED + DEFERRED + NOT APPLICABLE.
- **Effort (G6-e).** `generate-plan` goes from `max` to `xhigh`;
  `task-implementer` and `code-fixer` stay at `xhigh`. Every other skill and
  agent inherits the session's effort. CLAUDE.md and the README Effort
  levels section give the reason for each override, and the release
  checklist's Docs currency step now re-checks those reasons instead of
  re-pinning values.
- The canonical dispatch block's "Each subagent is read-only … does not
  modify any files" now reads "read-only with respect to the working tree
  and writes only its own report under `RUN_DIR`" (identical in both
  skills; the block's hash changes on purpose).
- `check-review-agent-drift.sh` also guards the reviewers' ROLE, CONTEXT
  YOU WILL RECEIVE, and REPORT DELIVERY sections (3 → 6), which carry the
  `RUN_DIR` contract and the one permitted write.
- Release checklist: pre-flight is now two commands in a `( set -e … )`
  block, so a pasted block stops at the first failure: the effort-override
  diff and `bash scripts/check-all.sh --self-test`, which must report
  `guards run: 9` and `self-tests run: 8`. The three hand-run
  `python -m json.tool` lines are gone (see `check-json.sh`). Smoke rows 6
  and 7 add a run-directory check, including `check-run-contract.sh --file`
  on the real `schema-b.md`.
- README and `plugin.json`: a sixth design rule (rubrics and named failure
  modes over generic checklists), the rewritten Effort levels section, a
  new Run directory section (location, accumulation, the one-time
  `.gitignore` commit, and permission modes — an unattended
  `/kenspc-task-implement` needs `acceptEdits` or `auto`, started from the
  repository root), and the standalone reviewer note (angle-prefixed IDs
  are the one format difference from v3.4.3).

### Added

- `scripts/check-no-model-names.sh` with `--self-test`: nothing under
  `skills/`, `agents/`, `commands/`, or `shared/` names or pins a Claude
  model, and every frontmatter `model:` value is `inherit` (G6-e).
- `scripts/check-run-contract.sh` with `--self-test` and `--file PATH`: the
  `canonical:run-dir` and `canonical:stats-line` blocks stay byte-identical,
  and the worked Schema B example in `code-fixer.md` — or a real
  `schema-b.md` given with `--file` — recounts to its own Per-angle Results
  table and statistics line (G6-d/f).
- `scripts/check-json.sh` with `--self-test`: `plugin.json`, `hooks.json`,
  and `marketplace.json` parse, using the first interpreter that actually
  runs (`python3`, `python`, `py`, then `node`).
- `check-all.sh` prints `guards run: N` after the main-mode pass; with
  `--self-test` it then runs every guard's mutation fixture and prints
  `self-tests run: N`.
- `docs/dry-runs/g6-baseline.md`: the pre-G6 baseline, a single-agent
  pre-check, and a template for the acceptance run.

### Fixed

- The five guard self-tests that existed before this release
  (`check-canonical-dispatch.sh`, `check-verdict-shared.sh`,
  `check-code-craft-canonical.sh`,
  `check-quality-reviewer-bullet-structure.sh`,
  `check-notes-format-sync.sh`) exited 1 on macOS. They used GNU-only bare
  `sed -i`, and two used `{s/…/…/}`, which BSD sed rejects without a `;`.
  They now use `sed -i.bak … && rm …bak`. The failures went unnoticed
  because the self-tests ran only as separate release-checklist commands;
  `check-all.sh --self-test` now runs them together.
- The JSON checks in the release checklist and CLAUDE.md called `python`,
  which exits 127 on a macOS install that has only `python3`.
  `check-json.sh` replaces them.

## 3.4.3 — 2026-07-23

Docs patch: the root `README.md` Requirements section no longer
recommends the external superpowers plugin. Since the v3 rewrite, kenspc
has no functional dependency on it — all orchestration ships with the
plugin's own agents — and superpowers' aggressive-dispatcher style runs
counter to the v3 design philosophy (plain language over aggressive
tokens, no anti-rationalization scaffolding). No skill, agent, hook, or
CONTEXT block change.

### Changed

- Root `README.md` Requirements: replaced the stale
  `Recommended: superpowers` line with a neutral self-containedness
  statement ("No external plugin dependencies — all workflows and
  subagents ship with the plugin"). The recommendation dated from the
  pre-v3 era, when the skills themselves used the deep-reasoning trigger
  token and the pairing was deliberate; v3 removed that token, leaving
  the recommendation stale and misleading.

## 3.4.2 — 2026-07-08

Bug-fix and cleanup patch driven by a full external-style review of the
plugin (hooks, skills, commands, agents). Headline: the hooks subsystem
was found entirely inert — one hook never fired on Windows, one had
never logged a record, one was an empty husk — and is now repaired or
removed. No CONTEXT block schema change; no agent contract change.

### Rationale

All three hook defects share one root cause: hook detection logic that
depends on harness-private encodings (the Write tool's path separator
convention, the transcript's slash-command encoding) with no contract
guaranteeing those encodings stay stable. The v3.0.3 probe results had
silently gone stale. Each fix was verified against live data (simulated
tool input for the path hook; real session transcripts for the
telemetry patterns). Separately, two routing/scaffolding cleanups align
the plugin with its own v3 design rules: command wrappers no longer
duplicate the skills' trigger-phrase surface, and the closure-phrase
disablelist moved from the prompt to the smoke-test side.

### Fixed

- `remind-plan-skill.sh`: Windows backslash paths (`C:\\...` in the
  tool-input JSON) never matched the forward-slash directory globs, so
  the hook never fired on Windows. Path separators are now normalized
  before matching. The `grep -oP` extraction (GNU-only; aborts the hook
  under `pipefail` on macOS BSD grep) is replaced with POSIX `sed`. The
  `*GUIDE.md` glob no longer false-positives on names like
  `STYLEGUIDE.md` (word-boundary variants `*/GUIDE.md`, `*-GUIDE.md`,
  `*_GUIDE.md`).
- `session-end-telemetry.sh`: the detection patterns expected
  `"content":"/kenspc-task-implement`, but real transcripts encode user
  slash commands as
  `"content":"<command-message>kenspc:kenspc-task-implement</command-message>…`
  — the telemetry had never logged a record since it shipped in v3.0.3.
  Patterns now match the real encoding (namespace prefix tolerated).
  Review evidence now also accepts the in-skill Phase 2 dispatch of the
  review-angle agents (`"subagent_type":"(kenspc:)?requirements-reviewer"`):
  the normal task-implement flow reviews via agent dispatch, not a
  slash command, so the old semantics would have logged every healthy
  run as a missed review. Verified against three historical
  task-implement transcripts (all now correctly classified).
- Frontmatter: `argument-hint: [path-to-task-file] ...` values in the
  task-review command and SKILL are now quoted — unquoted leading `[`
  parses as a YAML flow sequence (the two-sequence command form is not
  even valid strict YAML); Claude Code's parser tolerated it, but this
  was exactly the latent parse-break class the release checklist warns
  about.
- `hooks.json`: the `${CLAUDE_PLUGIN_ROOT}` expansions in both hook
  commands are now quoted. With an unquoted expansion, any plugin root
  containing a space (e.g. a `--plugin-dir` dev checkout under
  `C:\Projects\KENSPC\Claude Plugin`) split the argument and both hooks
  failed with "No such file or directory" before their scripts ever
  ran. Caught by the v3.4.2 smoke test.

### Removed

- `check-deps.sh` SessionStart hook (script + registration): its
  ralph-loop dependency check was gutted by the v2.0 subagent refactor
  and the empty husk had run as a no-op at every session start since.
  Re-add a real dependency check if one is ever needed; the v1-era
  logic remains in git history.

### Changed

- Commands: all six command wrappers now declare
  `disable-model-invocation: true` and a one-line description. Claude
  Code merged commands and skills, so both descriptions load into
  context and compete for natural-language auto-routing; the skill
  keeps the trigger-phrase surface, the command becomes a pure explicit
  entry point (per the documented `disable-model-invocation` mechanism).
- `task-implement` Closure Wording Boundary: the forbidden-phrase
  enumeration moved out of the SKILL prompt into the release-checklist
  smoke test (now the canonical home of the phrase list). Enumerating
  forbidden phrasings in a prompt primes the model toward them — the
  same reasoning as the v3.0 no-anti-rationalization rule; the prompt
  keeps the positive template-only contract.
- `task-review` SKILL: the dry-run label-vocabulary convention
  relocated to `docs/dry-runs/README.md` — it governs repo-internal QA
  artifacts, not plugin behavior, and was costing context on every
  invocation.
- `generate-brief`: the former Phase 3 (next-step suggestion) folded
  into Phase 2, matching the skill's stated two-phase structure.
- `generate-task`: the Phase 1 DONE criterion admits XS sizing
  (previously "S or M", contradicting the sizing table that targets
  XS/S/M).
- Document reviewers (`plan-document-reviewer`, `task-document-reviewer`,
  `guide-document-reviewer`): commits now stage only the document under
  review, so unrelated working-tree changes cannot be swept into a
  review commit.

## 3.4.1 — 2026-07-07

Infra/docs patch: a single entry point for the guard scripts, a currency
pass on the effort-guidance citation (Opus 4.7 → 4.8), and a structural
cleanup of the repo-root CLAUDE.md. No skill, agent, or hook content
changes; no CONTEXT block schema change.

### Rationale

The guard scripts had grown to six, each individually invoked in two
places (CLAUDE.md's "Validate plugin structure" block and the release
checklist pre-flight) — adding a seventh guard meant editing command
lists in multiple files, exactly the silent-drift class the guards
themselves exist to prevent. A wrapper that globs `scripts/check-*.sh`
removes those sync points: new guards are picked up with zero doc edits.
Separately, the effort-ladder rationale in CLAUDE.md cited "Anthropic's
Opus 4.7 recommendation" undated — a generation-pinned claim that reads
as stale as frontier models advance. The citation is now dated and
re-verified at each release via a new checklist item; verified
2026-07-07 that Opus 4.8 guidance keeps `xhigh` as the recommendation
for coding/agentic work, so the plugin metadata and README now cite 4.8.

### Added

- `scripts/check-all.sh` — wrapper that runs every other `check-*.sh`
  guard in main mode, reports PASS/FAIL per script, prints the failing
  guard's output, and exits 1 on any failure. Glob-based and
  self-excluding, so future guard scripts are picked up automatically.
  Deliberately does not run the `--self-test` fixtures — those stay
  explicit in the release checklist (slower; only needed before
  tagging).
- `docs/release-checklist.md` "Docs currency (manual)" section — before
  tagging, confirm the CLAUDE.md effort-guidance citation still matches
  the current frontier Claude generation and update its "last verified"
  date.

### Changed

- `docs/release-checklist.md` pre-flight: the six individual guard
  invocations collapse into one `bash scripts/check-all.sh`; the
  "must exit 0" count drops from fourteen to nine (3 JSON validations +
  `check-all.sh` + 5 mutation regression self-tests).
- `.claude-plugin/plugin.json` description: "aligned with Opus 4.7" →
  "aligned with Opus 4.8" (the underlying recommendation is unchanged —
  see Rationale).
- `README.md`: the two current-state effort-guidance references updated
  from Opus 4.7 to 4.8. The Design Philosophy citations keep 4.7 by
  design — they record the v3.0 refactor's historical provenance.
- `CLAUDE.md` (repo root): guard-script mechanics now documented once
  (in "Repository scripts/") with the Maintenance note deduplicated to
  the invariants themselves; the two effort tables replaced by
  default-plus-exceptions prose with the per-file `effort:` frontmatter
  declared authoritative; the three hooks' runtime behaviour and the
  transient `docs/` workflow-artifact convention documented; the
  effort-guidance citation dated and generation-aware; the "## Git"
  section removed (the maintainer's global conventions apply).

## 3.4.0 — 2026-07-07

Two write-side strengthenings of the code-craft rules, both behavioural.
Surgical Changes gains a cosmetic-vs-structural split: the style-preservation
checklist bullet now says what to do when the surrounding style is mixed
(follow the language's standard conventions), and a new bullet covers
genuinely contradicting structural patterns (follow one, state why, flag the
other for cleanup — never blend a hybrid). Separately, the falsifiability
check introduced review-side in v3.2.0 now also applies at authoring time:
`task-implementer` requires each test it writes to be able to fail, and
treats "no failing-capable test can be written" as a design concern to
record, not a gap to paper over with a tautological test. Minor bump because
both add new writer-agent behaviour; no CONTEXT block schema change, no
review-side change, and the `<!-- canonical:principle:* -->` blocks are
untouched — all edits sit outside the byte-identity hash ranges.

### Rationale

Two gaps surfaced when auditing the code-craft rules against their upstream
sibling formulation (the maintainer's global code principles, refined
2026-06-29). First, the Surgical Changes checklist told the writer agents to
preserve the original code's style but assumed that style is consistent; in a
mixed-style file the rule gave no answer, and in a codebase with two
genuinely contradicting structural patterns (competing error-handling models,
data-access approaches, state-management styles) the agents had no rule
against producing a hybrid that inherits the failure modes of both. Second,
v3.2.0 deliberately scoped falsifiability to the review harness ("applied
here to the review harness rather than to authored code"); that left a
review→fix round-trip as the only defence against tautological tests the
implementer itself writes. Requiring falsifiability at write time closes the
loop and mirrors the Apply/Detect symmetry the other two principles already
have. The reviewer side deliberately gets no matching "hybrid blending"
detect bullet: migration-in-progress codebases legitimately contain both
patterns, and exclusion conditions tight enough to avoid false positives
could not be written — prevention at write time is the better-placed control.

### Changed

- `shared/code-craft-principles.md`: the Surgical Changes checklist bullet
  "Preserve the original code's style and structure" gains a mixed-style
  fallback (follow the language's standard conventions when no documented
  project convention resolves the inconsistency), and a new checklist bullet
  covers contradicting structural patterns (follow one — prefer the more
  recent or better-tested — state the choice and reason, flag the other for
  follow-up cleanup; never blend a hybrid). Both edits are outside the
  canonical principle blocks, so the two writer agents' inlined copies are
  unaffected.
- `agents/task-implementer.md`: a stance paragraph under CODE-CRAFT
  PRINCIPLES maps the no-hybrid rule to this agent's persistence mechanism
  (record the pattern choice under the task's `Decisions:` sub-bullet, flag
  the losing pattern in `## Post-implementation notes`); the QUALITY
  CHECKLIST Tests bullet now requires each authored test to be able to fail
  and routes "no failing-capable test exists" into the task's
  `**Implementation notes:**` block as a design concern.

## 3.3.0 — 2026-06-29

The implementer now checkpoints each task's rationale into the task document
as that task completes, instead of holding it in context until the end-of-run
Schema D render. An `**Implementation notes:**` block is written directly under
each task's `**Status:**` line in the same per-task commit that already carries
the code and the status flip, so a mid-run stall (the context ceiling reached
while `autoCompactEnabled: false` waits for a manual `/compact`) can no longer
lose the reasoning behind work already committed. Schema D's three prose
sections become roll-ups assembled by reading those persisted blocks back from
disk. Minor bump because this adds new implementer behaviour; no CONTEXT block
schema change, no SKILL or agent interface change for callers, and no
review-side change.

### Rationale

A task's `**Status:**` marker and a BLOCKED task's blocking reason were already
written back per task and survived a stall, but a DONE task's
decisions/changes/tradeoffs were not — they lived in agent context as run-level
flat lists in `## Decisions made` / `## Post-implementation notes`, first
written only at the final Schema D render. A stall before that render lost the
rationale behind already-committed work. The fix widens an existing precedent
rather than introducing a new mechanism: the same per-task write that persists
Status now also persists the rationale, and the end-of-run Schema D is
re-sourced from disk rather than from context. Because the agent writes each
block and moves on, by end-of-run the rationale no longer lives in context to be
recalled — reading the document is the natural source, which is what makes the
roll-up faithful after a partial run.

### Added

- `agents/task-implementer.md`: PROCESSING APPROACH now writes an
  `**Implementation notes:**` block (DONE: `Decisions:` + `Changes/tradeoffs:`
  sub-bullets) under the task's `**Status:**` line in the same per-task commit,
  and runs a stall-recovery pre-pass that backfills a missing block from git
  history for any task already DONE/BLOCKED on a re-run; DONE CRITERIA adds the
  per-task persistence requirement (DONE in the code+status commit; BLOCKED in
  its own task-document-only commit so it is not swept into the next task's
  commit) and read-from-disk Schema D assembly (a fresh Read of the task
  document at roll-up time, not recall from context).
- `references/task-document-example.md`: an `**Implementation notes:**` block on
  the one DONE example task plus a clarifier that the block is written by
  `task-implement` at completion time, not pre-written when authoring.

### Changed

- `agents/task-implementer.md`: both STUCK HANDLING paths (3-strikes BLOCKED and
  git-conflict/environment) re-point the blocking reason to a `- Blocked:` line in
  the same `**Implementation notes:**` block (one convention, one location),
  committed on its own staging only the task document; Schema D's
  `## Blocked tasks (prose)` / `## Decisions made` / `## Post-implementation notes`
  are reframed as task-ID-prefixed roll-ups of the per-task blocks, assembled by
  re-reading the task document at roll-up time, closed by a single
  source-of-truth pointer line. The `## Tasks` table and the
  `<!-- canonical:principle:* -->` blocks are unchanged.
- `skills/task-implement/SKILL.md`: Phase 1 Step 5 notes the rendered prose are
  roll-ups of the per-task persisted notes (still rendered verbatim from the
  agent's output). The `version:` field stays at `3.0.0` per the project's
  SKILL-version convention. Edits stay outside the canonical-dispatch and
  verdict-shared markers.

No CONTEXT block schema change and no review-side change: `task-review` and the
five reviewer agents are untouched, and `requirements-reviewer` already reads the
whole task document, so the per-task blocks are in its read path for free.

## 3.2.0 — 2026-06-29

Two review-quality strengthenings, both behavioural. The test-reviewer
gains a falsifiability check (would each test fail if the logic it covers
were wrong), and the regression-verifier no longer lets the "Tests pass"
check hide an incomplete run: an involuntarily incomplete run (a crash, a
timeout, or tests that should have run but did not) is recorded as FAIL,
while intentional documented skips stay PASS but must be itemised in the
Detail cell. Minor bump because both add new review behaviour; no CONTEXT
block schema changes, no SKILL or agent interface changes for callers, and
the no-test-suite `SPOT-CHECK` behaviour is unchanged.

### Rationale

Two failure modes let a review look thorough while verifying less than it
claims. First, a test can pass no matter what the code does — asserting a
value the function returns unconditionally, for example — so it survives any
regression and protects nothing; the test-reviewer had no prompt to catch
these. Second, the regression-verifier recorded the "Tests pass" row as PASS
whenever the test command came back clean, even if the run had aborted
partway or silently skipped tests, so an incomplete run could resolve to a
clean PASS verdict and overstate what was verified. The fix splits the two
cases an exit code blurs together: an involuntarily incomplete run (a crash,
a timeout, or tests that should have run but did not) is now a FAIL, while
intentional documented skips stay PASS but must be itemised in the Detail
cell so the PASS is never silent about reduced coverage.

Both strengthenings extend the same Karpathy-derived code-craft lineage
already credited in the README Acknowledgements (Karpathy's October 2025 X
post on LLM coding pitfalls, by way of the `andrej-karpathy-skills`
compilation). The plugin previously adopted two of those four principles —
Simplicity First and Surgical Changes; falsifiability ("a test that cannot
fail is not a test") and fail-loud ("never report success you did not
verify") are extensions in the same spirit, applied here to the review
harness rather than to authored code.

### Added

- `agents/test-reviewer.md`: new REVIEW CHECKLIST bullet asking whether each
  test would fail if the business logic it covers were wrong, flagging
  tautological tests that pass regardless of the logic and noting what they
  should assert instead. Inserted directly after the existing
  behaviour-not-implementation bullet. REVIEW CHECKLIST is angle-specific and
  is not one of the drift-guarded shared sections (PREREQUISITES / FILE
  COVERAGE / CUSTOM INSTRUCTIONS), so the other four reviewer agents are
  untouched.

### Changed

- `agents/regression-verifier.md`: VERIFICATION CHECKS item 3 now weighs how
  completely the test run executed instead of trusting a clean exit code. A
  full run with every test passing is `PASS`; an involuntarily incomplete run
  — crashed, timed out, errored, or tests that should have run did not — is
  `FAIL`, with the cause and the failed / unexecuted count in the Detail cell;
  a run whose only gap is intentional documented skips (`Skip=` / `.skip` /
  `[Ignore]` / env-or-trait gate) stays `PASS` but must list the skipped tests
  and their reasons in Detail. The Schema C note documents both as distinct
  from the no-test-suite `SPOT-CHECK`; `SPOT-CHECK` behaviour is unchanged.
- `skills/task-review/SKILL.md` and `skills/task-implement/SKILL.md`: each
  Verdict determination section gains the same two clauses — an involuntarily
  incomplete test run is row-3 `FAIL` and forces a FAIL verdict; an
  intentional-skip run stays row-3 `PASS` and may still reach a PASS verdict,
  but the Verdict paragraph must note "N tests skipped by design" so the PASS
  is never silent about reduced coverage. Applied to both skills because both
  dispatch regression-verifier and consume its Schema C output through their
  own verdict sections. The clauses sit in the verdict sections, outside the
  byte-identity-guarded canonical dispatch block.
- `plugins/kenspc/.claude-plugin/plugin.json`: version `3.1.2` → `3.2.0`.

## 3.1.2 — 2026-06-27

Metadata-only patch. Scopes the plugin's user-facing description lead to
"software development" so the registry summary and full metadata read
unambiguously as a software-development plugin, disambiguating it from a
forthcoming non-development personal plugin in the same marketplace. No
SKILL, agent, command, or hook behaviour changes; no CONTEXT block schema
changes; no rename.

### Changed

- `.claude-plugin/marketplace.json`: registry summary lead reworded
  "Structured development workflows for Claude Code" → "Structured
  software development workflows for Claude Code".
- `plugins/kenspc/.claude-plugin/plugin.json`: full-description lead
  clause reworded the same way ("Structured software development
  workflows for Claude Code, ..."); everything after the lead clause is
  unchanged, preserving the marketplace-summary / full-metadata layering.
- `plugins/kenspc/README.md`, root `README.md`, and root `CLAUDE.md`:
  lead sentences that described the plugin as "development workflow(s)"
  now read "software development workflow(s)".

## 3.1.1 — 2026-05-14

Patch release closing the six DEFERRED items from the v3.1.0 5-angle
review plus two natural release-support tasks. No new SKILL or agent interface; no
CONTEXT block schema changes; no user-facing capability additions. New
script behaviour is defense-in-depth tooling on top of the v3.1.0
canonical-block byte-identity invariant.

### Changed

- `shared/code-craft-principles.md`: rewrite the awkward
  "Refactor code unrelated to the current task is out;" bullet under
  Surgical Changes into a grammatical sentence ("Don't refactor code
  unrelated to the current task — that is out of scope; ...") while
  preserving the verbatim substring `refactor code unrelated to the
  current task` that Task 12's relocation grep contract pins. Brief
  item #15. Commit `582d119`.
- `CLAUDE.md` (repo root): new "Writer-agent section header convention"
  subsection inside "Skill Development Conventions" records the canonical
  compound-adjective exception (`CODE-CRAFT PRINCIPLES`) to the
  ALL-CAPS-no-hyphens writer-agent header convention. Brief item #16.
  Commit `d13ab61`.

### Added

- `agents/task-implementer.md` and `agents/code-fixer.md`: one-line HTML
  guard comments immediately above each `CODE-CRAFT PRINCIPLES` header
  pinning the hyphen as a compound-adjective exception and pointing back
  to the CLAUDE.md convention paragraph. Co-location ensures a future
  editor sees the rationale next to the header before normalizing it
  away. Brief item #16. Commit `d13ab61`.
- `skills/task-review/SKILL.md`: new subsection
  `## Output convention — dry-run reports` after the Quality bar
  section, defining the non-overlapping label vocabularies for future
  dry-run reports (`CONDITION-MET` / `CONDITION-NOT-MET` at
  per-condition level, `FLAG` / `PASS` at per-hunk level). The existing
  v3.1.0 dry-run report at
  `docs/dry-runs/v3.1.0-quality-reviewer-bullets-dry-run.md` is preserved
  as a historical artifact. Brief item #17. Commit `bc196bd`.
- `scripts/check-code-craft-canonical.sh`: anchor-phrase frequency
  guard appended after the byte-identity check, asserting that the
  load-bearing labels `Simplicity First` and `Surgical Changes` each
  remain present at least once in the shared file and in the two
  writer-agent files. Refines the brief's "outside the byte-identity
  hash range" scope to "anywhere in file" because the agent files
  contain the anchor labels only inside the canonical block. Brief
  item #31. Commit `19a69db`.
- `scripts/check-quality-reviewer-bullet-structure.sh`: new structural
  guard asserting that the two REVIEW CHECKLIST bullets added by v3.1.0
  to `quality-reviewer.md` ("Over-engineering ...", "Drive-by
  refactoring and style drift ...") each enumerate exactly three
  numbered conditions gated by the `**all three**` qualifier. Separate
  script per the one-guard-one-purpose pattern. Brief item #33. Commit
  `c0b0d13`.
- `--self-test` mutation regression mode on the three canonical drift
  guards (`check-code-craft-canonical.sh`, `check-canonical-dispatch.sh`,
  `check-quality-reviewer-bullet-structure.sh`). Each `--self-test`
  invocation copies the script's input files into a temp workdir, runs
  the main check (expect 0), applies a content-based mutation (expect
  1), reverts (expect 0). Cross-platform (Git Bash on Windows + WSL2
  Ubuntu). Opt-in flag; no-argument behaviour unchanged. Brief item #32.
  Commit `25c770b`.
- `docs/release-checklist.md` "Pre-flight: mechanical checks" extended
  to invoke the new structural guard plus all three `--self-test`
  modes; "must exit 0" count bumped from six to ten. Commit `09c818b`.

### Fixed

- Grammar of the Surgical Changes bullet that listed scope-creep examples.
  See "Changed" above; cross-listed here because brief item #15 was filed
  as a grammar bug. Brief item #15. Commit `582d119`.

## 3.1.0 — 2026-05-14

Adds Simplicity First and Surgical Changes code-craft principles as a new
shared resource referenced by `task-implementer`, `code-fixer`, and
`quality-reviewer`. Relocates scope-creep guards from agent bodies to a
single source of truth. No breaking changes; no CONTEXT block schema
changes; no SKILL or agent interface changes for callers.

### Rationale

The plugin had no Simplicity guidance anywhere — `task-implementer`'s
QUALITY CHECKLIST was oriented at correctness (edge cases, error
handling, async correctness), not at minimalism. Surgical guidance
existed but was scattered in three places inside `task-implementer.md`
(QUALITY RULES, AUTONOMY BOUNDARIES "Do not do even if it seems helpful",
STOP-and-BLOCKED triggers) plus `code-fixer.md`'s FIXING RULES, with no
single source of truth. Future drift between the four copies was likely.

A research conversation analyzed `doggy8088/andrej-karpathy-skills` (the
65-line `AGENTS.md` + 522-line `EXAMPLES.md` distilling Karpathy's four
LLM-coding pitfalls). Two of those four principles fill the gap:
Simplicity First and Surgical Changes. The other two were intentionally
not adopted — Goal-Driven Execution is already covered by kenspc's
DONE-criteria pattern across every SKILL, and Think Before Coding for
ad-hoc interactions belongs at the user-level or project-level CLAUDE.md
layer (a plugin has no reliable always-on mechanism, and adding one
would violate kenspc's own "avoid triggering this skill when..."
design rule).

The implementation follows v3's design rules. Principles are framed as
rationale ("Why: ...") rather than command-style imperatives
(Why-not-Command, Rule 2). The new shared file is a single source of
truth for principle definitions (SSoT, mirroring the
`discovery-framework.md` pattern). The two writer agents
(`task-implementer`, `code-fixer`) inline byte-identical copies of the
canonical principle paragraphs in their system prompts so the rule is
loaded into every dispatch without depending on a runtime Read; the
shared file remains the authoritative source for the longer content
(checklists, worked examples, applicability table). Byte-identity is
enforced by a new check script modeled on
`check-canonical-dispatch.sh`.

### Added

- `shared/code-craft-principles.md` — defines Simplicity First and
  Surgical Changes with rationale-form principle paragraphs, 4–6
  bullet practical checklists, and four worked diff examples
  (`❌ / ✅` pairs in C# and TypeScript covering over-abstraction,
  speculative-feature traps, drive-by refactoring, and style drift).
  Canonical principle paragraphs are bounded by
  `<!-- canonical:principle:<key>:start -->` /
  `<!-- canonical:principle:<key>:end -->` markers and mirrored
  byte-identical into the two writer agents. Includes a
  per-agent applicability table (Apply / Detect) and a closing
  "What This File Does NOT Define" section.
- `quality-reviewer`: two new REVIEW CHECKLIST bullets
  (over-engineering; drive-by refactoring / style drift), each gated
  by three explicit exclusion conditions to prevent false positives on
  project-convention abstractions, mechanically-forced cascades, and
  canonical-style convergence.
- `scripts/check-code-craft-canonical.sh` — new repo-level check
  script that sha256-hashes the canonical principle blocks in the
  shared file and in the two writer agents and fails on any
  byte-divergence. Modeled on the existing `check-canonical-dispatch.sh`
  invariant.

### Changed

- `agents/task-implementer.md`: 2 scope-creep bullets removed (one from
  `QUALITY RULES`, one from `AUTONOMY BOUNDARIES` → "Do not do even if it
  seems helpful"); new `CODE-CRAFT PRINCIPLES` section inserted between
  `QUALITY RULES` and `AUTONOMY BOUNDARIES` containing both canonical
  principle blocks with markers, the author-at-write-time applicability
  line, and the examples reference using
  `${CLAUDE_PLUGIN_ROOT}/shared/code-craft-principles.md`.
- `agents/code-fixer.md`: 2 surgical bullets removed from `FIXING RULES`;
  new `CODE-CRAFT PRINCIPLES` section inserted between `FIXING RULES`
  and `FIXING PRIORITY` containing both canonical principle blocks with
  markers, the author-at-fix-time applicability line naming the
  DEFERRED disposition, and the examples reference.
- `README.md`: "Stack-agnostic" reworded as "Stack-agnostic skill
  behavior" with a clarifying clause about documentary examples being
  stack-specific; new Acknowledgements paragraph crediting Karpathy /
  doggy8088 / forrestchang inserted between the agent-skills paragraph
  and the thinkfirst paragraph.
- `CLAUDE.md` (root): Plugin Directory Layout tree under `shared/`
  extended from one to two entries; the `shared/` paragraph extended
  to cover the new file's consumers and explicit non-scope.
  `Repository scripts/` section and `Validate plugin structure` block
  extended to list the new check script.
- `docs/release-checklist.md` "Pre-flight: mechanical checks" updated
  to invoke the new check script; "must exit 0" count bumped from
  five to six and "shell drift guards" from 2 to 3.

### Acknowledgements

Karpathy's October 2025 X post on LLM coding pitfalls is the source of
the two adopted principles; see the plugin README Acknowledgements for
the full lineage chain (Karpathy → forrestchang → doggy8088 → kenspc).

### Out of scope (deferred / not adopted)

- Karpathy Principle 1 "Think Before Coding" for ad-hoc non-workflow
  interactions — intentionally not in the plugin (plugin has no
  reliable always-on mechanism; belongs in user / project CLAUDE.md).
- Karpathy Principle 4 "Goal-Driven Execution" — already covered by
  kenspc's DONE-criteria pattern across all SKILLs.

## 3.0.3 — 2026-05-11 — Phase Transition Anchors & Emergent Behavior Formalization

Patch release based on the first end-to-end DungeonDescent dogfooding
trace (pixel-font-pass). Nine prompt-engineering refinements + meta-
lessons captured in CLAUDE.md. All edits are prompt-text refinements;
no new SKILLs, agents, or components.

### Phase 1 transitions (P0)
- task-implement Phase 1 Step 3 hardened as batch-confirmation gate
- task-implement Phase 1 Step 5+ disables cross-Phase closure wording
  (with explicit allowlist for Phase-internal progress phrases)

### Emergent behavior formalization (P1)
- generate-brief Phase 1 system-reminder conflict detection + Discovery
  Mode artifact field (full / rapid-direct / rapid-inferred)
- task-implement / task-review CUSTOM_INSTRUCTIONS dynamic construction
  formalized as conditional fold with N/A default

### Coverage gaps (P2)
- regression-verifier fallback for projects without test suite
  (spot-check mode); Schema C row 3 ("Tests pass") gains SPOT-CHECK as
  a documented third Result value alongside PASS / FAIL
- generate-task suggests /kenspc-plan re-run when reviewer reports
  non-empty Plan-Level Concerns

### Long-term value (P3)
- SessionEnd telemetry hook for missed-review tracking (zero
  user-visible disruption; JSON Lines log at
  `~/.claude/kenspc/missed-reviews.log`)
- check-canonical-dispatch.sh upgraded to byte-identity + anchor phrase
  frequency dual check
- CLAUDE.md adds two design lessons: Phase transitions via artifacts;
  hook scope boundaries

### Meta-lessons (informing this patch)
- Stop hook misjudgement: rebatched to SessionEnd telemetry after
  recognizing hooks cannot observe SKILL-internal Phase state
- Author warning: prompt changes are not code changes — verification
  must be runtime trace inspection, not build/test pass

### Known asymmetry (deferred to v3.0.4+)
- generate-plan does NOT mirror generate-brief's Discovery Mode
  Detection — generate-plan input is typically more structured;
  reminder pressure has not been observed in plan generation traces

## 3.0.2 — 2026-05-06

Over-constraint cleanup. Removes two v3.0.0-introduced constraints that
violated v3's own bitter-lesson philosophy: forced English runtime output
and the static `Status` column on Planned Dispatch tables. No new
features; no SKILL interface or agent name changes; no CONTEXT block
schema changes.

### Removed

- Forced English runtime output. Removed from 4 agents
  (`plan-document-reviewer`, `guide-document-reviewer`,
  `task-document-reviewer`, `task-implementer`), the project root
  `CLAUDE.md` "Writing Rules for Skill Content" section, the plugin
  `README.md` Design Principles section, and the `plugin.json`
  description string's sixth design rule. v3 master plan AC6
  ("No bilingual output") is retired with a placeholder section that
  cites the retirement decision; AC numbering preserved so AC7–AC11
  references stay valid. `code-fixer.md`'s code-artifacts English
  constraint and `task-implementer.md`'s renamed CODE ARTIFACTS LANGUAGE
  block are intentionally kept (they scope to code artifacts only).

### Changed

- Planned Dispatch table header: `Status` → `Role` across 5 dispatching
  SKILL.md (6 tables total — `task-implement` has 2). Each row's `Role`
  cell is a one-line agent purpose string (≤ 60 chars) drawn from the D3
  mapping in the v3.0.2 plan. v3 master plan AC8 reversed: now asserts
  the Planned Dispatch window has NO Status column / pending marker.
- Plugin description rewritten from "six design rules ... and English-only
  output" to "five design rules" (drops the sixth rule).
- v3 master plan AC10 README review checklist updated: "6 rules" → "5
  rules"; "Bilingual claim removed" → "English-only output feature claim
  removed". CLAUDE.md review checklist drops the now-stale "Output in
  English only bullet present" assertion.
- `docs/release-checklist.md` row 3 (`/kenspc-brief` smoke) Pass
  criterion changed from "first user-facing prompt is English-only" to
  "first user-facing prompt is a question (not a draft)" — covers the
  brief's no-draft-during-discovery invariant without enforcing language.

### Rationale

The v3.0.0 plan's Non-Goals item 7 already recorded the underlying root:
"Live updating dispatch tables — Claude Code's TUI already handles this".
v3.0.0 nonetheless shipped tables with hard-coded `pending` cells that
the orchestrator could not edit after dispatch — the table always lied.
The TUI bottom bar is the real live state. The forced-English output
rule was the same antipattern in another dimension: using SKILL/agent
text to constrain a runtime decision that session/global/project
CLAUDE.md context already controls.

This is a correction of v3.0.0 execution drift, not a reversal of
direction. The bitter lesson is "guards should enforce things that are
actually enforceable", not "fewer guards".

### Note

- Result tables (Schemas A/D/E/G — rendered after dispatch) keep their
  `Status` columns. Those reflect real outcomes the orchestrator computes
  before rendering, so they are correct.
- `.claude-plugin/marketplace.json` is unchanged (audited clean — its
  description is a one-sentence registry summary that never carried the
  English-only claim).

## 3.0.1 — 2026-05-05

Post-review hardening pass. The v3.0 implementation passed all 11 plan
ACs and shipped clean, but the post-implementation multi-angle code review
surfaced verification-surface weaknesses (mostly in the AC commands
themselves) that were worth closing before users encountered them. No
behavioral change to skills or agents — the user-facing surface is
identical to 3.0.0.

### Added

- `scripts/check-review-agent-drift.sh` — guards the byte-identity
  invariant across the 5 review-angle agents (PREREQUISITES, FILE
  COVERAGE, CUSTOM INSTRUCTIONS sections must stay identical). Project
  CLAUDE.md flagged drift as a bug; this script is the mechanical guard.
  Now part of plan AC9.
- `scripts/check-canonical-dispatch.sh` — guards the byte-identity
  invariant on the `## Code Review Phase (unconditional)` block between
  `task-review/SKILL.md` and `task-implement/SKILL.md`. Replaces the v3.0
  AC7 `grep -A 20 ... | head -25` pipeline, which coupled verification to
  the canonical block's line count. The new approach extracts everything
  between explicit `<!-- canonical:dispatch:start -->` /
  `<!-- canonical:dispatch:end -->` markers and sha256-hashes it.
- HTML comment markers (`<!-- canonical:dispatch:start -->` /
  `<!-- canonical:dispatch:end -->`) around the canonical dispatch block
  in both `task-review/SKILL.md` and `task-implement/SKILL.md`. The
  markers are inert to the LLM (they are HTML comments) but make the
  byte-identity contract explicit.
- `docs/release-checklist.md` — manual smoke checklist that exercises
  plugin load + first interactive surface of every entry point. Closes
  the gap that v3.0's mechanical AC1–AC11 left open: a YAML frontmatter
  break passes every grep but breaks plugin loading.
- Project `CLAUDE.md` documents the marketplace.json / plugin.json
  description-layering convention (registry summary vs full metadata —
  not meant to be byte-synced) and the new `scripts/` directory.

### Changed

- Plan AC5 (no aggressive language) tightened from `^MUST | NEVER `
  column-anchored regex to `grep -rnwE` word-boundary match. Catches
  inline (`you MUST do X`), indented (`- MUST`), end-of-line, and
  punctuation-followed forms that the v3.0 pattern missed.
- Plan AC6 (no bilingual output) tightened from `/ 中|/ 华|中 /|华 /`
  (only catches `中`/`华`) to a Latin/CJK-with-spaced-slash pattern that
  catches any CJK character bilingual label, while still letting
  unspaced compound terms like `(代码审查/review代码)` through. Reviewer
  must spot-check for paragraph-level translations and other variants.
- Plan AC7 replaced with `bash scripts/check-canonical-dispatch.sh`. No
  more magic-number window.
- Plan AC8 (Dispatch Status Tables) tightened to require `pending` to
  appear inside an actual markdown table row (line starting with `|`) so
  a stray `pending` in prose cannot satisfy the check.
- Plan AC9 grew two cheap text-level sanity checks: drift script call
  and a `! grep -qiE '## Review|Review Phase|review-phase'
  generate-brief/SKILL.md` (brief must remain review-phase-free).
- Plan AC11 (JSON sanity) extended to also validate
  `.claude-plugin/marketplace.json` (the registry root).
- Plugin version bumped to 3.0.1 in `plugin.json`.

### Notes

- Post-review surfaced ~32 unique findings; this release addresses the
  ones that survive deep analysis as genuine forward-looking improvements
  (drift invariant guard, canonical block markers, smoke checklist,
  AC pattern hardening). Findings reclassified as reviewer
  misdiagnoses or cosmetic doc nits are not addressed — see the analysis
  recorded in the session that produced this release for the per-finding
  disposition.
## 3.0.0 — 2026-05-04

Breaking refactor aligning the plugin with Claude Opus 4.7 at xhigh/max
effort. v3 follows six design rules: workflow SOP stays, business rules
framed as why-not-command, DONE-criteria over step-by-step flow, no
anti-rationalization scaffolding, plain language over aggressive directive
tokens, and English-only output. (The English-only rule was retired in
v3.0.2 — see that release's entry above.)

*Note: The Rationale and Acknowledgements sections below were added
2026-05-11 to document design provenance omitted from the original release
notes. The Removed/Added/Changed/Notes content is unchanged from
2026-05-04. Earlier mention of `generate-brief` in the headline was a
backfill error — `generate-brief` was introduced in v1.5.0, not v3.0.0;
see the v1.5.0 entry below.*

### Rationale

The kenspc plugin was originally designed against Sonnet 4.5 and Opus 4.5.
Many of its components — anti-rationalization tables, hardcoded numerical
thresholds, step-by-step EXECUTION FLOW sections, aggressive directive
tokens (CRITICAL/MUST/NEVER/ULTRATHINK), and bilingual output — exist to
compensate for failure modes those older models exhibited.

Opus 4.7 changes that calculus. Per Anthropic's prompting guidance, the
4.6/4.7 generation interprets prompts more literally, over-respects
aggressive language, follows literal "don't nitpick" style instructions
faithfully enough to suppress findings, and benefits from outcome-first
prompts rather than prescriptive procedures. Scaffolding built for weaker
models begins to actively harm stronger ones — the model spends effort
honoring constraints that no longer encode real limits.

v3.0 is a one-shot refactor that retires these compensations. It is a
breaking refactor (no migration period) because the plugin is single-
maintainer and the v2.0 surface area was small enough to refactor in one
pass.

### Removed

- Anti-rationalization tables (the `Common-Rationalizations`-style tables
  that listed laziness scripts) in every SKILL.md and agent .md.
- Bilingual output forcing in skill execution messages, final summaries,
  status labels, agent COMPLETION templates, command files, and hook
  scripts. The discovery framework's "How to ask" examples remain as the
  deliberate exception (illustrative phrasings for the Discovery
  conversation).
- Fake numerical Red Flags (`~15+`, `~8 rounds`, `more than half`); rewritten
  qualitatively or removed.
- `ULTRATHINK` directives; reasoning depth is now controlled by the
  `effort:` frontmatter on each SKILL.md and agent .md.
- Aggressive language tokens: uppercase `MUST`, `NEVER`, `CRITICAL`, and
  `STOP immediately` are gone. "use" / "avoid" / "do not" replace MUST/NEVER;
  stop-and-report prose replaces STOP-immediately.

### Added

- `effort:` frontmatter on every SKILL.md and every agent .md (`xhigh` /
  `max` for coding-adjacent work, `high` for read-only or document review;
  see CLAUDE.md § Subagent Review Architecture for the per-skill and
  per-agent rationale).
- Dispatch Status Tables (Planned Dispatch + result table) at every
  dispatching skill: `generate-plan`, `generate-task`, `generate-guide`,
  `task-implement`, `task-review`.
- Tabulated final reports per Schemas A–G:
  - Schema A — review-angle agents (HIGH/MEDIUM/LOW counts + per-issue
    table with file:line / severity / confidence / description columns).
  - Schema B — `code-fixer` accountability table (with required `short_label`
    ≤ 60 chars per issue) plus Deferred Issues prose.
  - Schema C — `regression-verifier` (verification check table + non-PASS
    detail prose).
  - Schema D — `task-implementer` (per-task table + Blocked / Decisions /
    Post-implementation prose).
  - Schema E — doc-reviewer agents (Angle × Status × Changes × Commit
    table); `task-document-reviewer` adds a Plan-Level Concerns section.
  - Schema F — `task-review` final consolidated report (Schema A roll-up +
    B + C + Verdict + Next Steps).
  - Schema G — `task-implement` final consolidated report (Schema D + A
    roll-up + B + C + Verdict + Next Steps; supports a BLOCKED verdict
    that omits Code Review / Fixes / Verification when every task is
    BLOCKED).
- Unconditional review dispatch in `task-review` and `task-implement`. The
  canonical paragraph is byte-identical between the two skills, so the
  rationale stays aligned across edits. The orchestrator no longer
  "decides" whether a review is needed — it dispatches and aggregates.
- Anthropic code-review-harness coverage prompt in all 5 review-angle
  agents: "Report every issue you find … Your goal here is coverage."
  Filtering happens downstream in `code-fixer` and `regression-verifier`.

### Changed

- EXECUTION FLOW prose rewritten as Goal + Inputs + DONE criteria +
  Constraints. The model decides the order; structure self-contained but
  not step-heavy.
- Business Rules rewritten as rationale-anchored "Why: …" framing instead
  of `MUST` / `NEVER` commands. Context and motivation help Claude follow
  the intent of each rule, not just its letter.
- Phase 2 self-challenge in `generate-plan` reframed as a single Goal with
  DONE criteria and Constraints (no numbered substep list).
- All SKILL.md `version:` fields bumped to 3.0.0 to align with plugin
  version.
- README Design Principles section now distills the six v3 design rules.
  Requirements section names a concrete Claude Code minimum (v2.1.0+).
  Effort levels subsection points to Anthropic's skill / subagent
  frontmatter docs.
- Project CLAUDE.md "Writing Rules for Skill Content" replaces the
  bilingual and ULTRATHINK bullets with a Rule 2 rationale-anchored
  bullet, an English-only output bullet, and a reasoning-by-effort note.

### Notes

- generate-plan ships at `effort: max`; if drafts bloat under real
  workloads, downgrade to `xhigh` in a future patch.

### Acknowledgements

The Bitter Lesson framing that motivated this refactor came from external
community analysis of Claude Opus 4.x prompting practices. Technical
principles draw from Anthropic's Opus 4.7 prompting best practices,
Anthropic's essays on context engineering and harness design, and OpenAI's
GPT-5.5 prompting guide. (For thinkfirst attribution — relevant to the
discovery framework introduced in v1.5.0, not v3.0.0 — see the v1.5.0
entry below.) For full attribution with links, see the [plugin README
Acknowledgments section](README.md#acknowledgements).

## 2.0.0 — 2026-05-04

Refactor: extract subagent definitions from per-skill `prompts/`
directories into a top-level `agents/` directory, adopting the Claude
Code subagents convention introduced in Claude Code v2.1.

*Note: The Rationale and Acknowledgements sections below were added
2026-05-11 to document design provenance omitted from the original release
notes. The Breaking changes / Added / Changed content is unchanged from
2026-05-04.*

### Rationale

Claude Code v2.1+ treats plugin `agents/` as a first-class directory:
agent files get standard frontmatter (name, description, tools, model),
appear in the `/agents` interface, and can be @-mentioned directly. The
previous `prompts/` convention was invisible to Claude Code — agents were
locked inside skills and could only be reached through their parent slash
command. Adopting the official convention makes independently useful
agents (the 5 code reviewers, the 3 document reviewers) directly
accessible without losing orchestrated workflows.

### Breaking changes

- Internal `prompts/` directories removed; subagent definitions migrated to
  `agents/` directory as plugin agents. Plugin-internal change — no impact on
  user-facing skill or command interfaces.

### Added

- 11 reusable subagents in `plugins/kenspc/agents/`, discoverable via `/agents`:
  - 5 code review angle agents (standalone-safe): `requirements-reviewer`,
    `edge-case-reviewer`, `quality-reviewer`, `bug-reviewer`, `test-reviewer`
  - 3 document reviewers (orchestration-only): `plan-document-reviewer`,
    `guide-document-reviewer`, `task-document-reviewer`
  - 3 workers (orchestration-only): `code-fixer`, `regression-verifier`,
    `task-implementer`

### Changed

- All 5 affected SKILL.md files updated to dispatch agents by name with
  structured CONTEXT input (replaces template variable substitution).
- All 5 affected SKILL.md `version` fields bumped to 2.0.0 to align with
  plugin version.

### Acknowledgements

The `agents/` directory structure follows the [Claude Code subagents
convention](https://code.claude.com/docs/en/sub-agents). For full
attribution with links, see the [plugin README Acknowledgments
section](README.md#acknowledgements).

## 1.5.0 — 2026-05-04

Adds requirement brief generation and extracts discovery logic into a
shared framework. Brief becomes a new entry point upstream of plan, for
ideas too vague to plan directly.

### Rationale

generate-plan's Phase 1 Discover previously relied on Claude's own judgment
to guide the discovery conversation, with no structural anchor for which
dimensions to explore. This worked for clear requirements (Level 1-2) but
produced inconsistent results for vague inputs (Level 3) — the quality of
discovery questions varied across sessions depending on context window state.

The shared discovery framework (`shared/discovery-framework.md`) extracts
discovery logic into a single source of truth with five structured
dimensions (Outcome, Failure Modes, The Hard Part, Hidden Context, Stakes),
four input clarity levels, and explicit exit conditions. generate-plan
Phase 1 now references it inline; generate-brief provides a standalone
entry point for users who need to think through an idea before committing
to a plan.

The five-dimension approach is adapted from Gary Chen's thinkfirst skill,
which uses seven dimensions for general-purpose prompt crafting. Two
dimensions were dropped (Components → handled by generate-task; Success
Criteria → handled by generate-plan Phase 2 acceptance criteria) to avoid
overlap with existing pipeline stages.

### Added

- `generate-brief` skill (`skills/generate-brief/SKILL.md`) — structured
  discovery conversation that produces a shareable requirement brief
  (`docs/briefs/`). Two-phase (Discover, Produce Brief), no review phase.
- `/kenspc-brief` command for invoking generate-brief directly.
- `shared/discovery-framework.md` — five-dimension discovery framework,
  shared by `generate-brief` Phase 1 and `generate-plan` Phase 1. Single
  source of truth for the discovery conversation pattern.

### Changed

- generate-plan Phase 1 (Discover) now references
  `shared/discovery-framework.md` inline instead of carrying its own
  inline discovery logic.
- `plugin.json` description updated to lead with "Requirement brief
  generation through structured discovery".
- Plugin README, root CLAUDE.md, and root README updated to document the
  brief skill, the `/kenspc-brief` command, the `shared/` directory, and
  the optional brief→plan workflow extension.

### Acknowledgements

The five-dimension discovery framework is adapted from
[thinkfirst](https://github.com/garychen-ai/thinkfirst) by
[Gary Chen](https://github.com/garychen-ai), reduced from seven dimensions
to five. See [plugin README Acknowledgments](README.md#acknowledgements)
for full attribution.

## 1.4.0 — 2026-04-08

Adds `generate-task` skill (plan→task decomposition) and hardens existing
skills with anti-rationalization scaffolding tuned for the Sonnet 4.5 /
Opus 4.5 models the plugin was being developed against. (Most of the
scaffolding additions were removed in v3.0.0 once the plugin moved to
Opus 4.7 — see v3.0.0 Rationale.)

### Added

- `generate-task` skill (`skills/generate-task/SKILL.md`) with review
  prompt and `/kenspc-task` command — decomposes a plan document into
  fine-grained executable tasks.
- Anti-rationalization tables (Common-Rationalizations) added to:
  `task-implement`, `task-review`, `generate-plan`, `generate-guide`.
- Red flags (numerical thresholds and warning signals) added to the same
  four skills.
- Prompt variable tables added to `task-implement`, `task-review`, and
  `generate-guide`.
- Input validation and autonomy boundaries added to `task-implement`.
- Discovery principle, output convention, and trigger cleanup added to
  `generate-plan`.

### Changed

- `plugin.json` description updated to lead with "Plan generation, task
  decomposition, automated batch implementation with multi-angle review,
  and project guide generation".
- `task-implement`: project config change moved to STOP boundary; task
  filename convention clarified.
- Reminder hook extended to cover `generate-task` (`docs/tasks/` path).

### Fixed

- `task-implement`: stale step reference corrected.

## 1.3.0 — 2026-04-08

Reduces review iteration rounds by tightening implementation quality at
the source.

### Changed

- `task-implement`: implementation quality bar raised to align with
  `task-review` standards. Goal: fewer review rounds needed because
  implementation output passes more checks on first pass.

## 1.2.0 — 2026-04-06

Refines skill discoverability (descriptions and trigger keywords) and
adds a PreToolUse hook reminder.

### Added

- `generate-plan`: bilingual trigger keywords (Chinese + English
  invocation phrases) to broaden trigger coverage.
- PreToolUse hook reminder to clarify when each skill should engage.

### Changed

- Skill descriptions enriched across all skills to reduce "might apply"
  skips (cases where Claude would be unsure whether to activate the skill).
- Skill capability scope statements clarified.

## 1.1.0 — 2026-04-04

Tightens skill triggers, adds user confirmation gate before batch task
implementation, and enriches summaries.

### Added

- "Do NOT trigger" negative conditions on all skills, to prevent
  accidental activation during interactive development.
- `task-implement`: user confirmation step before dispatching batch
  implementation.
- `task-implement`: enriched implementation summary with
  Changes / Decisions / Notes per task, and Attempted / Root cause /
  Suggestion for blocked tasks.
- `task-implement`: consolidated final report.
- `task-implement`: `{{CUSTOM_INSTRUCTIONS}}` placeholder handling.
- `task-review`: enriched DEFERRED format with Why / Risk / Approach.
- `task-review`: enriched regression HAS ISSUES with per-problem
  Impact / Severity / Suggested action.
- `generate-plan`: git commit step in review agent execution flow +
  summary; Unresolved issues section.
- `generate-guide`: structured Unresolved gaps format in review summary.

### Removed

- Catch-all trigger phrases across all skills.

### Fixed

- `task-implement`: all-blocked logic gap.
- `task-implement`: broken `review.md` reference.

## 1.0.0 — 2026-03-29

Initial release. Plugin marketplace with three skills:
`generate-plan`, `task-implement`, `generate-guide`.

### Initial scope

- Three skills, each with `SKILL.md` and a per-skill `prompts/` directory:
  - `generate-plan` — strategic plan document generation with review
    prompt
  - `task-implement` — task implementation with implementation and review
    prompts (originally named `task-loop`; renamed within v1.0.0 — see
    In-version changes below)
  - `generate-guide` — project setup/deployment guide with review prompt
- Marketplace structure: `.claude-plugin/marketplace.json` (root) →
  `plugins/kenspc/` (plugin directory)
- Hooks for skill activation reminders
- References directory with task and plan example documents
- Slash commands for each skill

### In-version changes (same-day iterations within v1.0.0)

- `task-loop` skill renamed to `task-implement` as part of replacing the
  ralph-loop scripting model with a subagent-dispatched architecture
  (commit `2f2e732`). The `scripts/setup.sh` from the original `task-loop`
  was retired in this refactor.
- Repo restructured from flat layout to marketplace + nested plugin
  layout (commit `d02c080`).
- `owner` field added to `marketplace.json` (commit `fca7309`) — required
  by the marketplace registry.
