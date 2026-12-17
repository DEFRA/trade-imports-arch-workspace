# authoring skill — audit and improvement plan

Audited 7 December 2026 against the redesigned skill (author writes from the skeleton; editor mode default; agent drafting and rewrite mode optional). The 4 December audit is replaced, and no finding is carried over. The empty sections of `authoring-model.md` are out of scope.

## TL;DR

The shape fits: prose-canonical, no walker, no dispatcher needed for the author-facing flow. The biggest gap is a contradiction between the plan-required rule and the "page without a plan" path, which leaves the writer brief and the editor mode with no defined behaviour on an unplanned page. Second, the skill's deterministic run mechanics (run folder, baseline, JSON validation of the reader's three reasons, pairs assembly) are done by LLM prose, and `hedy plan check` is cited as existing when it does not. Third, the routing between Editing and Line Editing overlaps. Hygiene, allowlist and dependencies are clean.

## Findings by pattern

### 1. State as canonical JSON

Clean in shape. `findings.json` and `verdicts.json` are JSON and are queried (each flag needs three reasons, each pair gets a decision). The plan, units, records, pairs and report are narratives read end to end, so markdown is right. No A2 or A6.

### 2. Scripts call other scripts

Gap, moderate. There is no `tools/authoring/` and no dispatcher, and none is needed for the one-step flows. But the editor and rewrite modes carry 3+ deterministic steps that SKILL.md and `explain-and-rewrite.md` leave to the LLM:

- Create the numbered run folder, `wc -w`, copy `baseline.md` (`explain-and-rewrite.md:19-30`, `:38`, `:89`).
- Split a page into units and make identical units distinct (`:91-99`).
- Build `pairs.md` from the records (`:122-138`).
- Check the reader's JSON for three non-empty reasons per flag (`:42`, `:142`).
- Check a plan against `plan-template.md` completeness (`SKILL.md:41`, `planning.md:82`).

Resolved (Ben, 8 December 2026): no hedy command. These steps are bookkeeping, not a hard deterministic problem of the kind `hedy prose check` solves, so they stay as reading. The references to `hedy plan check` are removed from `plan-template.md` and `planning.md`.

### 3. Pre-baked context

Clean. `units.md` and its fact list are read by every writer and by the session, so the bake is read more than once (no A7).

### 4. Bash call hygiene

Clean. No `&&`, `;`, `|` chains, `cd`, `find -exec`, `$VAR` or absolute workspace paths in any file. Commands appear as `hedy prose check --json <file>`, `hedy diagram check`, `wc -w`, all root-relative or on PATH.

### 5. Hygiene block placement

Gap, small. Both fan-out briefs spawn `general-purpose` agents (`explain-and-rewrite.md:13`) and carry a partial inline copy instead of the one-line pointer to `agent-skills.md` → "Bash call hygiene":

- `assets/writer-brief.md:7` inlines "one command per Bash call, never `&&` or `||`".
- `assets/reader-brief.md:12` inlines the same.

Replace each with the pointer plus the one local fact (the guard denies `&&` and `||` even in quoted code). The drafting agent (`SKILL.md:68`) gets neither: its brief names five paths and tells it to read only "The Drafting Brief" and listed sections, so the hygiene line at `SKILL.md:11` is never read. Add the pointer to the Drafting Brief at `SKILL.md:75`. The drafting spawn also states no `subagent_type` or model (`SKILL.md:68`), while the editor and rewrite spawns do (`explain-and-rewrite.md:13`).

### 6. Idempotent + atomic helpers

No helpers exist. The gate that stands in for one is brittle: "every flag needs three non-empty reasons" is checked by the session reading JSON (`explain-and-rewrite.md:42`, `:142`), and the reader's own brief says a flag without all three is incomplete (`reader-brief.md:14`). This is the A13 shape (a required field nothing validates). Resolved with §2: the session checks the reasons by reading. Also unvalidated: that a quoted `sentence` in a flag exists on the page, and that line numbers match (the reader supplies both).

### 7. Walker UX

N/A: the editor report is read by the author, who edits the page directly. A walker would be A1.

### 8. Allowlist coverage

Clean. `.claude/settings.json:32-33` holds the blanket `Bash(.claude/tools/*)` and `Bash(bash .claude/tools/*)`. The skill owns no `tools/authoring/` scripts.

### 9. Dependencies

Clean by the workspace convention. `check-deps.sh` reports 3 skills with declarations, all resolving; authoring declares none. It invokes `hedy prose check` and `hedy diagram check`, and `hedy` is the workspace CLI that `make install` puts on PATH, as for mermaid-check. `lint-skills.sh` reports clean. If the author wants hedy treated as a declared dependency, that is a workspace-wide change, not an authoring defect.

### Other defects (outside the nine patterns)

1. **Plan-required rule contradicts the unplanned-page path.** `SKILL.md:32` says always read the plan before drafting or editing, and `SKILL.md:41` says editing stops on any missing part. `explain-and-rewrite.md:15-17` allows a run with no plan, taking background and owned text from the request. The routing row at `SKILL.md:17` sends "a page the author has written" to Editing with no plan mentioned. Worse, `writer-brief.md:13` makes the plan a required read (`<plan path>`), with no variant for none, while `explain-and-rewrite.md:17` says writers then check against the page's own cited sources. Pick one: say in SKILL.md that Editing and Rewrite need no plan, and give `writer-brief.md` and `reader-brief.md` a no-plan variant.
2. **Routing overlap.** `SKILL.md:17` (Editing: "edit my page", "read my draft") and `SKILL.md:22` (Line Editing: "an existing page whose wording needs improving", "line edit this page") overlap on "edit my page". Line editing needs a line-edit plan and changes the page, and Editing changes nothing, so a wrong route is costly. Add a disambiguating sentence, or ask the author in one question when the request is only "edit".
3. **Editor mode skips the hand-over.** `SKILL.md:59-61` ends Editing at "hand the report to the author and stop", and `explain-and-rewrite.md:73` says the same. The hand-over template (`SKILL.md:151, :156`) has an `Editing:` line, and only the rewrite mode is told to follow its report with the hand-over (`explain-and-rewrite.md:192`). Say whether Editing emits the hand-over.
4. **Reader-model rule fits only the rewrite and alternatives paths.** `explain-and-rewrite.md:13` requires the reader on a model other than the writers' because a reader prefers its own model's prose. In the editor mode a human wrote the page, so no writer exists unless alternatives are requested. The case that matters is a page an agent drafted (`SKILL.md:63-72`): the drafting agent's model is unset, so the reader's model cannot be guaranteed different. Set the drafting model explicitly, or state the reader must differ from the drafting model.
5. **Reread has no defined input.** `explain-and-rewrite.md:81` starts a reader on "the paragraphs the author changed" and `reader-brief.md:20` has a `<changed paragraphs>` placeholder, but nothing says how the session finds the changes (a diff against `baseline.md` is the obvious source). Say so. A reread also writes into the same run folder, while a later run gets a new numbered folder (`:21`), so `baseline.md` goes stale across rereads.
6. **Drafting Brief omits the prose check.** `SKILL.md:42` runs `hedy prose check` "after the closing pass", but the brief's steps 4 to 6 (`:80-82`) never name the command. The drafting agent reads "Checks", so it may infer it. State it in step 5.
7. **Hardcoded reader model choice.** `explain-and-rewrite.md:13` limits the author's choice to `opus` or `fable`, which will go stale as models change.

### 10. Prose hygiene (trim diff)

`SKILL.md`:

- `:3` description is about 1,900 characters and lists every mode twice (prose and trigger phrases). Cut the mode explanations ("giving alternatives, reread...") to trigger phrases plus one routing sentence.
- `:57-61` Editing and `:102-114` Rewrite Mode restate the steps and the rationale that `explain-and-rewrite.md` holds in full. Collapse each to two lines and the link. `:104` is mostly rationale ("A paragraph rewritten from its explained message reads better...").
- `:7-9` intro restates the plan-then-write flow twice and points to `authoring-model.md` for the rest. Keep the first paragraph.
- `:68` and `:75` both enumerate what the drafting agent reads; keep the one in the brief.

`references/explain-and-rewrite.md`: `:3` and the Roles section (`:7-13`) repeat SKILL.md `:104-112`. `:85` repeats the report description given at `:154-156`.

`assets/writer-brief.md`: rules 1 to 6 (`:60-65`) repeat `explain-and-rewrite.md:111-116` nearly word for word. Keep the rules in the brief (the writers read only the brief) and replace the list in `explain-and-rewrite.md` with a pointer, or the reverse. Two copies will drift.

`references/planning.md`: tight. `:5` repeats `SKILL.md`'s question form; keep as a pointer.

## Open questions

1. The rewrite rules appear twice, in `writer-brief.md` (Records Task, Rules) and in `explain-and-rewrite.md` (Rewrite Mode, Step 2). Keep the copy in the brief, which the writers read, and point to it from the reference?
2. `explain-and-rewrite.md` names the reader's models as `opus` or `fable`. Keep the names, or write "two different models" so the rule survives a model change?

## Anti-pattern citations

- §6 unvalidated reasons in the reader's JSON: A13 (a required field nothing validates).
- §5 briefs re-inlining hygiene: no catalogue entry for "re-inlined hygiene block" (the rule is in `patterns.md` §5). Proposed A15: worker brief carries a partial copy of the hygiene rules instead of the pointer, so the copies drift from `agent-skills.md`.
- §2 and "Other defects" 1: no catalogue entry. Proposed A16: a rule stated as universal ("always read the plan, stop on any missing part") with a documented exception path in a reference file, so the two disagree and the briefs implement only one.
- No A1 to A12 or A14 applies.
