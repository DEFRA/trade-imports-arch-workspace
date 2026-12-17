# Authoring: The Cold Reader Knows the Standard

Hand-over task for a fresh session. Ben agreed the direction on 10 December 2026. Nothing in this plan has started. Read this file, then `git diff` on the three skill files it names, then the run files under Why. Put the two Decisions for Ben to Ben before editing.

## Goal

The cold reader judges every version against the house standard. The reader stays cold on the subject: it has not seen the conversation, the plan, the material or the sources. It is not cold on the standard. It reads `writing.md` and `language.md` before the page, and it flags each breach it finds.

## Why

A reader with no standard judges prose by its own taste. That taste is the writer's taste, because both are language models with the same habits. Joined claims, side notes and "says more" read as normal to the reader.

The INS sessions deck run on 10 December 2026 shows the failure:

- The reader picked 15 of 16 rewrites. At least 12 of the accepted headlines broke "One claim" in `writing.md`.
- The reader flagged some of those sentences as confusing, with three reasons each. It could not name the rule, so the decide step accepted them.
- The writer had read `writing.md` and still broke the rule. Putting the standard in the writer's brief does not hold the line by itself.
- The session's closing pass ran `hedy prose check`, which cannot see claim structure, and skipped the read against the rules.
- The scaffold's opening lines were never a unit, so neither agent read them. Ben found "two identity providers that other teams own sign the users in" in them.

Run files: `analysis/ins-authnz/sessions-presentation/rewrite-ins-sessions-presentation/` (`pairs.md`, `verdicts.json`, `report.md`).

## Builds On

The held redesign on branch `authoring-explain-and-rewrite`, PR #22, uncommitted. That diff already splits `reader-brief.md` into an editor task and a pairs task, and rewrites `explain-and-rewrite.md`. This plan edits those uncommitted files and goes into the same pull request. Ben's requirement of 4 December 2026 stands: every unclear sentence and undefined term carries three reasons.

## Changes

### 1. `assets/reader-brief.md`

- The reader reads `writing.md` and `language.md` in full, after the background files and before the page or the pairs.
- The opening line says what "cold" means: the reader knows the house standard and nothing about the page's subject.
- Both tasks gain a breach flag. Each breach gives the exact words, the rule or row it breaks, and the repair the rule or row gives. A breach flag without all three is incomplete.
- The comprehension flags stay as they are, with the three reasons. Breach flags sit in their own array, so a breach never stands in for a comprehension flag.
- In the pairs task, the standard defines "better". The pick names the rules each version keeps or breaks. A pick that rests on "plainer" or "clearer" by itself is incomplete.
- In a slide deck, every label under "Diagram text" is read against the standard as well as for clarity.

Verdict form: each pair gains `"breaches": [{ "version": "original or rewrite", "words": "...", "rule": "...", "repair": "..." }]`. The editor findings gain the same array with `line` in place of `version`.

### 2. `references/explain-and-rewrite.md`

- **Roles.** The reader sees the background files, `writing.md`, `language.md`, and the page or the pairs. It has not seen the conversation, the plan or the sources.
- **Step 1, units.** The page's opening and a deck's title slide are units. In a deck, the slide's diagram text belongs to the slide's unit.
- **Step 3, checking the verdicts.** Every breach flag needs its words, rule and repair. Send an incomplete flag back to the named reader with SendMessage.
- **Step 4, decide.** A rewrite that holds a breach the reader found does not go in, whatever the reader picked. When both versions hold a breach, the unit goes to the report as unresolved, and the session does not choose between them.
- **Step 4, closing pass.** The closing pass reads every sentence against "One claim" and the rules the prose check cannot see. A clean `hedy prose check` is not a closing pass.
- **Step 5, report.** The report gains a `## Breaches` section: each breach on the page after the run, with its unit, rule and repair. Unresolved units are listed there too.
- **Editor mode.** The reader's breach flags join the session's own breach list in Step 1. The report marks which of the two found each breach.

### 3. `SKILL.md`

- "Rewrite Mode", step 3: the reader judges each changed unit against its original and against the standard.
- "Editing", step 2: the first read also lists breaches.
- "Checks": a clean prose check proves the listed words and six patterns are absent, and nothing more. This sentence is already there. Add that the closing pass is not done until the read against the rules is done.

### 4. Not Changed

- `writing.md` and `language.md`.
- The writer brief, which already gives the writer both files.
- The model split: the reader on one model, the writers on the other.
- `authoring-model.md`, which Ben writes. Ben checks whether its account of the cold reader still holds after this change.

## Order

1. Edit `reader-brief.md`.
2. Edit `explain-and-rewrite.md`.
3. Edit `SKILL.md`.
4. Run `bash .claude/tools/workspace/lint-skills.sh` and `hedy prose check --json` on each changed file.
5. Trial, then report to Ben.

## Trial

Run the new pairs task with a fresh reader on the existing `pairs.md` from the INS sessions run. Compare the result with the old `verdicts.json`.

The trial passes when:

- the reader flags the "One claim" breaches in the rewrite headlines that the old reader passed, such as P01, P02, P08, P09 and P11;
- the comprehension flags stay comparable in number with the old run's 89, so the standard has not crowded out the reading;
- every breach flag names its rule and repair.

Then run the editor task with a fresh reader on the current deck, `trade-imports-documentation/.../INS Auth/ins-sessions-presentation.md`. This tests the session's one-claim pass of 10 December 2026.

## Decisions for Ben

1. **A breach rules out a rewrite.** Recommended. The other option is to count a breach as one reason in the pick, which lets a clearer rewrite with a breach go in.
2. **Editor mode overlap.** Recommended: keep both the session's check and the reader's breach list, and mark which found each breach. The other option is to drop the session's check and rely on the reader.

## Done When

- The three skill files hold the changes above, and the lint and the prose check pass.
- The trial results are in this plan, and Ben has read them.
- Nothing is committed until Ben says so.
