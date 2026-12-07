# Explain and Rewrite

Explain and Rewrite rewrites a document one unit at a time from what each unit is trying to tell its reader, and one cold reader judges each rewrite against the original. The run is compulsory once on every page and slide deck draft, at the Rewrite stage of Writing a Document, and it runs without prompting the author. It also runs on a whole page or on selected paragraphs whenever the author asks. Explain and Rewrite does not run on a line edit or a short artefact.

The run asks the author nothing. It ends in one report that names each paragraph altered and why, each paragraph the reader found confusing, and each place where a rewrite changed a fact, a quantity or a scope. The author checks the facts, and the report shows where to look.

## Roles

- **You**, the session running the skill, build the fact list, start the writers and the reader, apply the accepted rewrites and write the report.
- **Writers** are agents started with [writer-brief.md](../assets/writer-brief.md). Each writer writes the records for one group of sections and does not edit the page.
- **The cold reader** is one agent started with [reader-brief.md](../assets/reader-brief.md). The reader sees the background files and the pairs, and has not seen the conversation, the plan or the sources.

The reader and the writers run on different models, because a reader of the writer's own model prefers the rewrite almost every time. The author chooses the reader's model, `opus` or `fable`, and the writers run on the other model. When the author has not chosen, the reader runs on `fable` and the writers on `opus`. Start each writer and the reader with the Agent tool, `subagent_type: general-purpose`, and pass the model with the tool's `model` parameter.

## Page Without a Plan

A run that the author asks for on a page with no plan takes the background files and the owned text from the request. When the request names neither, the run uses none for both and says so in the report. The writers then check claims against the sources the page itself cites.

## Run Folder

Write the run's files to one folder beside the plan, or beside the page when the page has no plan: `rewrite-<page slug>/`. A later run on the same page writes a new folder, `rewrite-<page slug>-2/` and upwards, so that every report keeps its own baseline.

- `baseline.md`: the draft as it stood before the run
- `units.md`: the units and the fact list
- `record-<n>.md`: the records of writer `<n>`
- `pairs.md`: the pairs the reader judges
- `verdicts.json`: the reader's answer
- `report.md`: the report

## Step 1: Units and Fact List

Count the draft's words with `wc -w`, run `hedy prose check --json` on the draft, and copy the draft to `baseline.md`.

Split the draft into units, in page order. Each of these is one unit:

- a paragraph
- a list item, with a nested item as a unit of its own
- a table body row
- the alt text of an image
- an item of a numbered key under an image

Headings, code blocks, front matter and HTML comments are not units. In a slide deck, each slide's text, with its image's alt text, is one unit. Number the units `U01` upwards. The writers' before texts must each match the page exactly once, so make two units with identical text distinct before the writers start.

List each unit's facts, and give each fact one home: the first unit whose section needs the fact to make its point. Mark the sentences that the plan's `Owned text` names. Write `units.md` with one block per unit: the unit's ID, its section heading, its line number on the page, its exact text, and each of its facts with the fact's home unit.

Build the fact list yourself, because one view of the whole page gives each fact one home across sections. On a run over selected paragraphs, the units are the selected paragraphs, and the fact list still covers the whole page, so that a rewrite does not repeat a fact homed elsewhere.

## Step 2: Rewrite

Group the units by whole sections, about 40 units to a group, and start one writer per group in parallel. The brief gives each writer the paths of the plan, the page, `units.md` and the writer's record file, and the IDs of the writer's units.

Each writer explains each unit, checks its claims against their sources and rewrites the unit, under these rules:

1. **Same claims.** A rewrite carries the same claims as the original. A claim added because the original was wrong is a correction, which cites its source. A claim is never added for completeness.
2. **Dropped.** The record's Dropped heading lists a fact whose home is another unit, or wording. A claim that would leave the page stays in the rewrite, and the record raises the claim as a question for the author.
3. **One home.** A rewrite does not add a fact whose home is another unit. The exception is a join: a one-line clause that the sentence needs to make sense, which the record names.
4. **Scope.** A rewrite that turns a list into a count such as "two things", or adds or removes "every", "only", "always", "never" or a named actor, is checked against its source, and the record lists the change under "Scope changed".
5. **Owned text.** Owned sentences pass through word for word. A unit that holds owned sentences beside other sentences keeps the owned sentences unchanged, and the record names them.
6. **Kept units.** A unit whose rewrite equals its original is kept, with the reason, and the reader does not see the unit.

Each writer runs `hedy prose check` on its group's rewrites before returning. Read each writer's summary, not the records, until you build the pairs.

## Step 3: Cold Reader

Write `pairs.md`. Open the file with the reader the plan names: the role and what the reader knows. Then write one pair for each changed unit, in page order:

```
## P01 | <section heading>

**Context.** <the section's first paragraph, when the pair's unit is not that paragraph>

Facts already established: <the facts homed in earlier units of the same section, one line each>

**Original**

<the unit's text on the page>

**Rewrite**

<the writer's rewrite>
```

The context lists facts and never defines a term that the page has not defined, because a context that defines a term hides the page's gap from the reader.

Start the reader with `reader-brief.md`, the paths of the plan's `Background` files, `pairs.md` and `verdicts.json`, and give the agent a name with the tool's `name` parameter. Check the verdicts once the reader returns. Every unclear sentence and every undefined term needs three non-empty reasons: what the reader understood on first reading, the question it left, and the word, phrase or ordering that caused the difficulty. Send each flag that lacks a reason back to the named reader with SendMessage, naming the pair and the missing reason.

## Step 4: Decide and Apply

Decide each pair from the reader's verdict and the writer's record:

1. **Accepted.** The reader picks the rewrite and does not call the pair close.
2. **Defect fixed.** The rewrite goes in whatever the reader picked when the rewrite corrects a fact the record cites, fixes a named breach of `writing.md` or `language.md`, or fixes a sentence or term that the reader flagged in the original with a cause. Name the defect in the report.
3. **Kept.** Every other pair keeps the original. A pair where the reader reports a substance difference that the record does not mark as a correction also keeps the original, because the rewrite changed a fact without a source.

Apply each accepted rewrite with the Edit tool, with the before text as the old string. Edit refuses a before text that does not match the page exactly once. When Edit refuses a unit, keep the original and list the unit in the report. Then run the closing pass on the whole page, run `hedy prose check --json` on the page, and count the words.

## Step 5: Report

Write `report.md` in this form. A table lists every pair the reader judged. Units the writers kept unchanged appear as a count.

```
# Explain and Rewrite Report: <page title>

Page: <path>
Reader: <model>. Writers: <model>.
Words: <before> to <after>.
Units: <n>. Unchanged by the writers: <n>. Pairs judged: <n>. Altered: <n>. Kept: <n>. Confusing: <n>.

## Altered

| Unit | Section | Reason |
| --- | --- | --- |
| U12 | <heading> | <the unit's explanation in one line>. Reader: <the reader's reason>. <Defect or correction, when one applies> |

## Kept

| Unit | Section | Reason |
| --- | --- | --- |
| U14 | <heading> | <reader picked the original, close call, substance difference without a source, or before text not found> |

## Confusing

Each sentence or term the reader flagged in the version now on the page:

- U20, "<sentence or term>". Understood: <...>. Question: <...>. Cause: <...>.

## Facts to Check

- Each correction, with its unit and source.
- Each scope change, with its unit.
- Each substance difference the reader noted, with its unit.
- Each question a writer raised, with its unit.
```

Follow the report with the hand-over report in `SKILL.md`.
