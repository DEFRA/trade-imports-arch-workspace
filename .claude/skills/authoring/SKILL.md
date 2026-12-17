---
name: authoring
description: 'Plan a technical page or slide deck with the author in five steps: brief, skeleton, draft, read and gate. The skill asks, proposes the skeleton, draws figures from sourced facts, and has a cold reader read the page the author writes, reporting without changing the page. It also gives alternatives for sentences the author names, and writes a pull request body, ticket or commit message. Triggers: "/authoring", "plan a page", "plan a deck", "give me a skeleton", "help me plan this document", "read my page", "read my draft", "edit my page", "cold read this page", "give me alternatives for this sentence", "check my page before I publish", "write the pull request body", "write the ticket", "write the commit message". NOT for writing, rewriting or line editing the prose of a page, choosing the material, synthesising analysis, review findings or scores, creating the pull request, commit or Jira issue itself (pr, jira), or Mermaid syntax (mermaid-check). Distinct from /init, which scaffolds CLAUDE.md.'
---

# Authoring
authoring works on the model that an AI is a better editor than author. The author writes every sentence of the page. You ask, propose, draw figures from sourced facts, and report. You never write or change the prose of a page.

A page goes through five steps: brief, skeleton, draft, read and gate. The questions that the page's reader brings run through every step. The questions set the structure, select the facts, decide the figures and become the test of the written page. `hedy` runs every check that must give the same answer twice, and you do the work that needs judgement. [authoring-model.md](../../best-practices/writing/authoring-model.md) explains the model.

**Bash call hygiene:** one command per Bash call, and paths relative to the workspace root, such as `.claude/tools/...`. Full rules: [agent-skills.md](../../best-practices/skills/agent-skills.md).

## Routing

| Request | Path |
| --- | --- |
| A new page or slide deck | Brief, then Skeleton |
| A page the author has written, or asks to have read or edited | Read |
| Alternatives for sentences the author names | Alternatives on Request |
| A page the author is about to publish | Gate |
| A pull request body, a ticket or a commit message | Writing a Short Artefact |

A request to draft, rewrite or line edit a page is outside the skill, because the author writes the page. Say so, and offer a read, or alternatives for the sentences the author names. An existing page that needs sections added, removed or reordered goes through Brief and Skeleton, and the author then writes the changed sections.

## Read List

- Read [planning.md](references/planning.md) before the brief and the skeleton, before reading the material.
- Read [plan-template.md](assets/plan-template.md) when a plan or a skeleton is written, proposed or checked.
- Read [reading.md](references/reading.md) before a read or a request for alternatives. It names the two briefs it uses, [reader-brief.md](assets/reader-brief.md) and [writer-brief.md](assets/writer-brief.md).
- Read the plan before a read, when the page has one.
- Read [writing.md](../../best-practices/writing/writing.md) in full before writing a short artefact, and before judging a breach the reader reports.
- [language.md](references/language.md) is the list that `hedy prose check` applies. Do not read the file in full. Open the file to look up the repair for a finding, or to add a row.

The material stays with the planning conversation. The cold reader and a writer receive the files their briefs name and nothing else.

## Brief

Follow [planning.md](references/planning.md). Read every file, record and page the author points at. Read a Confluence page through the confluence-read skill and a Jira ticket through the jira skill. Ask the four opening questions. Then write the plan's fields, the opening and the governing thought, and derive the questions the reader brings.

The brief is agreed when the author accepts the reader, the purpose, the document type, the governing thought and the questions. Each later step works from the questions, so do not start the skeleton on questions the author has not seen.

## Skeleton

Follow [planning.md](references/planning.md). Write the page scaffold in the full form of [plan-template.md](assets/plan-template.md): each section's heading, point, form, image, main points and facts. Each fact ends on its source, and states the source's status where the source is not agreed. Where the material supports more than one grouping of the sections, put two or three groupings to the author in the batch of questions.

Draw each image that the scaffold names once the author agrees the section's point. Draw from the section's facts and from nothing else. Follow the mermaid-check skill: check each Mermaid diagram with `hedy diagram check`, and draw a sequence diagram in the house style with `hedy diagram sequence`. Put the diagram, or the link to its file, under the section's `**Image.**` paragraph. A diagram that has not been checked is not finished.

Put every open point to the author in one batch, in the question form. Then read the plan and the page scaffold against the completeness rules of `plan-template.md`, and report each missing part. The skeleton is agreed when the author accepts the skeleton and the skeleton passes that check.

## Draft

The author writes the prose in the page file, under each section's point, main points and facts. The author may tick each main point, and ticking is optional. Once the prose covers every point, the author deletes the skeleton's lines.

You do not write the page's prose. When the author asks a question while writing, answer from the scaffold, the plan and their sources, and name the main point or the fact that holds the answer. When a section's point changes while the author writes, the author edits the `**Point.**` line in the same file. When the author says the page is written, run the read.

## Read

Follow [reading.md](references/reading.md):

1. **Check.** A page that still holds a skeleton line is not written: list each leftover line, and stop. Otherwise run `hedy prose check` and `hedy diagram check`, and keep the results.
2. **Cold read.** One cold reader answers the plan's questions from the page's headings and opening sentences, then from the whole page. The reader then flags each sentence it could not follow, each undefined term, each breach of `writing.md` and each cut candidate.
3. **Report.** Hand the read report to the author with the hand-over report, and stop.

The read changes nothing on the page. The author decides every change, and asks for a reread or for alternatives as the author sees fit.

## Gate

Run the gate when the author is about to publish a page, and after the author copies edits made on Confluence back into the page file.

1. Run `hedy prose check --json <page>`. Report each banned and pattern finding with its line and the repair the finding gives. Report an examine finding only where the word's sense is figurative.
2. Run `hedy diagram check <page> --json` when the page holds a diagram, and report each failing diagram with its line.
3. Change nothing on the page. Apply a repair only when the author names the finding to repair.
4. Publish through the confluence-publish skill, and only when the author asks to publish that page.

A clean gate proves that the listed words and the six patterns are absent and that each diagram parses. A clean gate proves nothing more. The read is the step that tests whether the page answers its reader.

## Alternatives on Request

Follow "Alternatives on Request" in [reading.md](references/reading.md). A writer gives two or three alternatives for each sentence the author names, with the same claims. Apply an alternative only when the author names the alternative to apply.

## Writing a Short Artefact

1. **Start.** Settle the artefact's purpose and points in the short-artefact form of `plan-template.md`. When the purpose or a point is missing, ask the author.
2. **Draft.** Write the content of the artefact's type, as "Artefact Content" sets out below.
3. **Check.** Read the artefact against `writing.md`, and reword each sentence that breaks a rule. Then run `hedy prose check --json --stdin --label <artefact>` on the text. Reword each banned and pattern finding with the repair the finding gives, and run the check again. Keep the word of an examine finding where the sense is literal. `create-pr.sh` refuses a pull request title or body that holds AI attribution or fails the check, and the `commit-msg` hook refuses such a commit message.

## The Question Form

Each open point becomes one question: a point the material leaves open, a point the facts do not support, a contradiction between sources, a claim whose standing the author has not given, or a choice between structures. Each question carries:

1. The open point in one or two sentences, with the section the point affects.
2. Two to four options, each with a preview sentence that shows the plan or the skeleton under that option.
3. The recommendation first, labelled "(Recommended)", with its reason in one sentence, or a statement that the evidence does not favour an option.

Collect every question and put the questions to the author in one batch, never one at a time. Ask a question only where the answer changes the plan or the skeleton. The question tool takes a few questions per call, so send the calls one after another with no other work between them. Record each answer in the plan's Open Items.

## The Hand-Over Report

```
authoring complete: <brief | skeleton | read | alternatives | gate | short artefact>.

Files: <path>: <words> words
Read: <n> questions, <n> not answered from the skim, <n> not answered from the page, <n> confusing, <n> undefined terms, <n> breaches, <n> cut candidates, report: <path to report.md>
Open questions: <each question still open>, or none
Checks: skeleton read against the template <pass>, hedy prose check <passed | n banned, m examine, k pattern>, hedy diagram check <passed | n failing | no diagrams>
The page's prose is unchanged. Nothing committed.
```

When the report names more than one file, end with a map by intent: one line per task, in the form "To <task>, read <file>, <part>".

## Artefact Content

**Pull request body.** A reviewer reads the body without having seen the branch or the conversation. The title follows the commit subject rules below. The body has three sections under these headings:

- **Change:** the change made, led by the outcome.
- **Reason:** the problem or need, with a link to the ticket when one exists.
- **Verification:** the commands run and their results, including any failure or skipped step.

The pr skill creates the pull request through `create-pr.sh` with `--body-file`.

**Ticket.** A team reads the ticket to do the work. The summary is specific and under 80 characters. The description states why the work is needed, what outcome it must reach with its scope and acceptance criteria as observable outcomes, and the constraints, and never how to do the work. Exact identifiers and interface labels stay as written. Draft the ticket in markdown for the author to approve, and the jira skill writes the ticket in Jira wiki markup.

**Commit message.** The history reads the message. The subject reads `<type>(<scope>): <Imperative summary>`, with a conventional type such as `feat`, `fix`, `docs` or `refactor`, at most 50 characters, capitalised, in the imperative and with no full stop. A body is added only when the subject cannot carry the meaning. The body explains why and leaves the what to the diff, wrapped at 72 columns.

No pull request body, ticket or commit message carries AI attribution or emojis.
