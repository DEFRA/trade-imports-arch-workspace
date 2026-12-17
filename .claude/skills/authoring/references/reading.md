# Reading a Page

The read runs once the author says the page is written. You check the page, a cold reader reads the page, and you write one report. The read changes nothing on the page, and the author decides every change. The read asks the author nothing while it runs.

## Roles

- **You**, the session running the skill, run the check, prepare the reader's files, start the reader and write the report.
- **The cold reader** is one agent started with [reader-brief.md](../assets/reader-brief.md). The reader knows the house standard and what the background files say. The reader has not seen the conversation, the plan's other fields, the material or the sources.
- **A writer** is one agent started with [writer-brief.md](../assets/writer-brief.md), when the author asks for alternatives. A writer never edits the page.

Start the reader and a writer with the Agent tool, `subagent_type: general-purpose`, and pass the model with the tool's `model` parameter. The author chooses the reader's model. When the author has not chosen, the reader runs on `fable`. A writer runs on a different model from the reader, because a reader prefers the prose of its own model.

## Page Without a Plan

A read on a page with no plan takes the reader and the background files from the request. When the request names neither, the read takes the reader from the page's own opening and does not use background files. A page with no plan has no questions, so the question test and the skim test do not run. Say so in the report.

## Run Folder

Write the run's files to one folder beside the plan, or beside the page when the page has no plan: `edit-<page slug>/`. A later read of the same page writes a new folder, numbered `-2` and upwards, so that every report keeps its own baseline.

- `baseline.md`: the page as it stood before the read
- `questions.md`: the reader the plan names, and the plan's questions, without their section names
- `skim.md`: the page's headings, each followed by the first sentence under the heading
- `findings.json`: the reader's answer, and `findings-<n>.json` for each reread
- `alternatives-<n>.md`: the alternatives of request `<n>`
- `report.md`: the report

## Step 1: Check

Search the page for skeleton lines: checklist items, `Facts:` lists, and paragraphs that open on `**Point.**`, `**Form.**`, `**Image.**` or `**Words.**`. A page that holds one is not written, and a reader would read the scaffold as prose. List each leftover line with its line number, hand the list to the author, and stop. Ticks on the checklist are optional, so an unticked item is a leftover line and nothing more.

Count the page's words with `wc -w`, and copy the page to `baseline.md`. Run `hedy prose check --json` on the page, and `hedy diagram check --json` on the page when the page holds a diagram. Keep both results for the report. Do not fix a finding.

Write `questions.md` and `skim.md`. In `questions.md`, copy the plan's `Reader` line and each question from the plan's `## Questions`, and leave out each `Section:` name, because the name tells the reader where to look. In `skim.md`, copy the title, every heading, and the first sentence under each heading, in page order. Copy the words exactly.

## Step 2: Cold Read

Start the reader with `reader-brief.md` and the paths of the plan's `Background` files, `questions.md`, `skim.md`, the page and `findings.json`. Give the agent a name with the tool's `name` parameter. The reader works in this order:

1. **Standard.** The reader reads `writing.md`, then the background files.
2. **Skim test.** The reader reads `skim.md` and answers each question from the skim alone. A page that states its point first, and each section's point first, answers most questions here.
3. **Question test.** The reader reads the whole page once, in order, and answers each question from the page, with the line that holds the answer.
4. **Clarity.** The reader flags each sentence it could not follow and each term used before the page defines the term, with three reasons each. The reader names cut candidates.
5. **Breaches.** The reader lists each breach of `writing.md` it finds, with the words, the rule and the repair the rule gives.

Check the findings once the reader returns. Every unclear sentence and every undefined term needs three non-empty reasons: what the reader understood on first reading, the question it left, and the word, phrase or ordering that caused the difficulty. Every breach needs its words, its rule and its repair. Send each incomplete flag back to the named reader with SendMessage, naming the flag and the missing part.

## Step 3: Report

Write `report.md` in this form. The order puts the findings that change the page's structure first. A long list of small findings tires the author, so each list below "Questions" opens with the three findings that most affect the questions, and the rest follow under "More".

```
# Read Report: <page title>

Page: <path>
Reader: <model>, as <the plan's reader>.
Words: <count>.
Questions: <n>. Not answered from the skim: <n>. Not answered from the page: <n>.
Confusing: <n>. Undefined terms: <n>. Breaches: <n>. Cut candidates: <n>.
hedy prose check: <passed | n banned, m examine, k pattern>. hedy diagram check: <passed | n failing | no diagrams>.

## Questions

| Question | From the Skim | From the Page | Line |
| --- | --- | --- | --- |
| <question> | <the reader's answer, or "not answered"> | <the reader's answer, or "not answered"> | <n> |

For each question the page did not answer, or answered in a section other than the one the plan names: <the question, and where the reader looked>.

## Confusing

- Line <n>, "<sentence>". Understood: <...>. Question: <...>. Cause: <...>.

## Undefined Terms

- Line <n>, "<term>". Understood: <...>. Question: <...>. Cause: <...>.

## Breaches

- Line <n>, "<the words>". Rule: <the rule or the row>. Repair: <the repair>. Found by: <hedy | the reader>.

## Cut Candidates

- Line <n>, "<sentence>". Reason: <why the reader could lose the sentence without losing a claim>.
```

The reader does not judge whether an answer is true. The author reads each answer against what the author meant. An answer that differs from the author's meaning is a finding about the page, because the reader had the page and nothing else.

Hand the report to the author with the hand-over report in `SKILL.md`, and stop.

## Alternatives on Request

When the author names sentences and asks for alternatives, start one writer with `writer-brief.md`, the plan, the page, the report and the named sentences. The writer gives two or three alternatives for each sentence, with the same claims, in `alternatives-<n>.md`. Apply an alternative only when the author names the alternative to apply, with the Edit tool and the original sentence as the old string.

## Reread on Request

When the author asks for a second read, find the paragraphs the author changed by comparing the page with `baseline.md`, with `git diff --no-index`. Write `skim.md` again from the changed page. Start a fresh reader with the same brief, the page and the changed paragraphs, and write `findings-<n>.json`. Then copy the page to `baseline.md` again, so the next reread compares against this read. The reader answers every question again, and reports clarity and breaches on the changed paragraphs. Add the result to the report under a heading `## Reread <n>`.
