---
name: authoring
description: 'Propose the skeleton of a technical page or slide deck from the author''s material, for the author to write the prose from; then edit the author''s page with a standard check and a cold reader, reporting without changing the page. Optionally draft the page with an agent and rewrite it; line edit an existing page; or write a pull request body, ticket or commit message. Triggers: "/authoring", "plan a page", "plan a deck", "give me a skeleton", "help me plan this document", "edit my page", "read my draft", "cold read this page", "give me alternatives for this sentence", "draft the document from my plan", "explain and rewrite this", "rewrite every paragraph", "line edit this page", "write the pull request body", "write the ticket", "write the commit message". NOT for choosing the material, synthesising analysis, review findings or scores, creating the pull request, commit or Jira issue itself (pr, commit, jira), or Mermaid syntax (mermaid-check). Distinct from /init, which scaffolds CLAUDE.md.'
---

# Authoring
authoring works on the model that an AI is a better editor than author. The author writes the page. The skill plans with the author and edits what the author writes. Planning proposes the skeleton: the page's headings, each section's point, a checklist of its main points and the facts behind them with their sources. The skeleton's sections go in the page file, and the reader, purpose and questions go in the plan beside the page. The author edits the skeleton, then writes the prose in place in the page file. The skill then checks the page against the team's standard and has a cold reader read the page, and reports what it finds without changing the page. The author decides every change. [authoring-model.md](../../best-practices/writing/authoring-model.md) explains the model and shows the flow.

An agent can draft the page instead, on the author's request. The skeleton is then the only source of content for the draft. The rewrite mode follows the draft. A point the plan does not support goes to the author as a question and is never filled by you or an agent. authoring does not choose the material or synthesise analysis: the author owns every judgement about content.

**Bash call hygiene:** one command per Bash call, and paths relative to the workspace root, such as `.claude/tools/...`. Full rules: [agent-skills.md](../../best-practices/skills/agent-skills.md).

## Routing

| Request | Path |
| --- | --- |
| A new page or slide deck with no agreed plan | Planning a Document, then The Author Writes |
| A page the author has written, or asks to have read | Editing |
| Alternatives for sentences the author names | Editing, Alternatives on Request |
| A new document with a full plan, where the author asks an agent to draft | An Agent Drafts |
| A draft, a page or selected paragraphs the author asks to have rewritten | Rewrite Mode |
| An existing page the author asks to have line edited, with the skill changing the wording | Line Editing a Document |
| A pull request body, a ticket or a commit message | Writing a Short Artefact |

A request to "edit" or "read" a page goes to Editing, which changes nothing. Line Editing changes the page, so it runs only when the author asks for a line edit or asks the skill to change the wording. An existing page that needs sections added, removed or reordered needs a structural edit, which is planning: the page and its material go through Planning a Document, and the page then follows the writing path. A skeleton the author wrote by hand from [plan-template.md](assets/plan-template.md) goes to The Author Writes once the skeleton passes its check.

## Read List

- Always read [writing.md](../../best-practices/writing/writing.md) in full before writing a word.
- Always read [language.md](references/language.md) with `writing.md`: the words, phrases and patterns ruled out, each with its repair.
- Read [planning.md](references/planning.md) when planning a page or deck, before reading the material.
- Read the plan before drafting, editing or line editing, when the page has one: its form, page path, reader, purpose, document type, detail rule, exclusions, background files, owned text, questions and open items. Before drafting, also read the page scaffold: the opening, the governing thought, and each section's point, main points and facts.
- Read [explain-and-rewrite.md](references/explain-and-rewrite.md) before editing a page or running the rewrite mode. It names the two briefs it uses, [writer-brief.md](assets/writer-brief.md) and [reader-brief.md](assets/reader-brief.md).
- Read [line-editing.md](references/line-editing.md) only when line editing, after reading the page and its plan.
- Read [plan-template.md](assets/plan-template.md) when a plan is written or proposed, and when checking a plan.

The material stays with the planning conversation. The optional drafting agent reads the plan, the scaffold copy, `writing.md`, `language.md` and the drafting sections of this file, and holds no analysis corpus, no neighbouring page and no summary of the conversation.

## Checks

- The skeleton is checked by reading the plan and the page scaffold against [plan-template.md](assets/plan-template.md) before an agent drafts, and the line-edit plan before a line edit. Either stops on any missing part, which goes to the author. Editing and the rewrite mode run on a page with no plan, as "Page Without a Plan" in `explain-and-rewrite.md` sets out.
- `hedy prose check --json <file>` checks a draft against the word tables of `language.md` and six patterns, and a short artefact goes through `hedy prose check --json --stdin --label <artefact>`. The check runs after the closing pass, and a failing run is a failing pass. Reword each banned and pattern finding with the repair the finding gives, then run the check again. Keep the word of an examine finding where the sense is literal, and reword the sentence otherwise.
- The closing pass applies every rule in `writing.md` and every row in `language.md` by reading, including the rules the check cannot see, such as headings in title case and FAQ voice. A clean check proves only that the listed words and the six patterns are absent.

## Planning a Document

Follow [planning.md](references/planning.md). The planning conversation reads the material the author points at and asks the three opening questions. It then proposes the whole skeleton, as the page scaffold and the plan, and puts every open point to the author in one batch. The author edits both files. Planning ends when the author agrees the skeleton and the skeleton passes its check. A slide deck follows the same conversation, with one section per slide and one point per slide.

## The Author Writes

The author writes the prose in place in the page file, under each section's point and checklist, and ticks each main point once the prose covers the point. Once every point is ticked, the author deletes the skeleton's lines. You do not write the page's prose. When the author asks a question while writing, answer from the scaffold, the plan and their sources, and point to the main point or fact that holds the answer. When the author says the page is written, run Editing.

## Editing

Follow the editor mode in [explain-and-rewrite.md](references/explain-and-rewrite.md):

1. **Check.** A page that still holds a skeleton line is not written: list each unticked point and each leftover line, and stop. Otherwise list each breach of `writing.md` and `language.md` with its repair, and fix none.
2. **First read.** One cold reader reads the whole page, and gives its reasons for each confusing sentence and names each cut candidate.
3. **Report.** Hand the editor report to the author with the hand-over report, and stop.

The author decides every change. Alternatives and rereads run on the author's request.

## An Agent Drafts

The author may ask an agent to draft the page from the skeleton instead of writing the page.

1. **Start.** Read the plan and the page scaffold against `plan-template.md`, and draft only from a complete skeleton with a word allotment in every section, as the template's completeness rules define. On any missing part, stop. Copy the page scaffold to `scaffold.md` beside the plan, because the draft replaces the scaffold in the page file and the rewrite mode checks claims against the scaffold's sources.
2. **Hand the drafting to a fresh agent.** Start the drafting agent with the Agent tool, `subagent_type: general-purpose`, on the writers' model in `explain-and-rewrite.md`, so that the cold reader runs on another model. Give the agent a name with the tool's `name` parameter, so that stage 3 can send the author's answers to that agent. The brief gives six paths: the plan, `scaffold.md`, `writing.md`, `language.md`, this `SKILL.md` and the page path for the draft. The brief tells the agent to read the plan, `scaffold.md`, `writing.md` and `language.md` in full, to read only "The Drafting Brief" and the sections that brief names from `SKILL.md`, and to read no other file except through the mermaid-check skill. The brief carries no material, no summary of the planning conversation and no fact of your own, because drafting writes only from the skeleton.
3. **Questions.** The agent returns the draft with its open points. Put every open point to the author in one batch, in the question form, and record each answer in the plan's Open Items. Send the answers to the named agent with SendMessage, so the agent replaces each placeholder from the plan and runs the closing pass again. An answer that changes a section's point reopens the skeleton: return to Planning a Document, then start a fresh drafting agent from the changed skeleton.
4. **Rewrite.** Once the draft has no placeholder left, run the rewrite mode on the whole draft, without prompting the author, because a draft written from plan items reads as items joined into sentences. You run it, not the drafting agent, because you hold the plan and its sources, and you start the writers and the cold reader.
5. **Hand over.** Write the hand-over report from the word counts before and after the rewrite, the rewrite report, and any open point.

## The Drafting Brief

You draft one document from its skeleton: the plan and the page scaffold in `scaffold.md`. Read both, `writing.md` and `language.md` in full. From `SKILL.md`, read only this section and the sections listed here: "Checks", "The Reverse Outline", "The Question Form", "The Closing Pass" and "Resolving a Standard Breach". Read no other file except through the mermaid-check skill. Write the draft to the page path the brief gives, replacing the scaffold, so that no skeleton line remains. Follow "Bash call hygiene" in `.claude/best-practices/skills/agent-skills.md`: a guard hook denies `&&` and `||`, even inside quoted code.

1. **Draft each section.** Write the introduction from the scaffold's opening and governing thought: the situation, then the complication, then the governing thought. Each section makes its point from its own main points and facts and nothing else, in the form the scaffold chose, within the section's words, at the plan's detail rule, and leaving out what `Excludes` names. Write each main point as a claim the section's paragraphs make, with the facts that support the claim, phrased as prose. Each paragraph opens on the claim the rest of the paragraph supports. Write to the tone of voice, the plan's document type and the plan's forms in `writing.md`. Where the facts do not support a point, put a bracketed placeholder in the draft and add the point to the questions. Never invent a fact.
2. **Draw each image.** Draw each image the scaffold describes as a Mermaid diagram, from the section's facts and the image's stated purpose. Straight after drawing each diagram, check it with `hedy diagram check --json --stdin --label <name>`, and once the draft is written, check the draft with `hedy diagram check <draft path> --json`. Fix every line the check names before the next step, because a diagram that has not been checked is not finished. The mermaid-check skill holds the authoring rules for diagrams, and that skill is the one procedure you load beyond the files this brief names.
3. **Check each paragraph.** Run the reverse outline on every paragraph.
4. **Closing pass.** Run the closing-pass checklist on the whole document.
5. **Read against the standard.** Read the whole draft once against the word, heading and punctuation rules in `writing.md` and every row in `language.md`, and reword each sentence that breaks one. Then run `hedy prose check --json <draft path>`, and reword each banned and pattern finding.
6. **Return.** Return the draft's path, its word count and every open point in the question form. Ask the author nothing, because the session that started you puts the questions.

## Line Editing a Document

1. **Read.** Read the page, then propose a line-edit plan in the line-edit form from the page itself, adding no point the page lacks. Edit only after the author agrees the plan and the plan reads complete against `plan-template.md`. Read `writing.md` and `language.md`, then `line-editing.md`.
2. **Find defects.** Run the tests in `line-editing.md` and the reverse outline on every paragraph and sentence. List each defect before you change anything.
3. **Edit.** Change only paragraphs with a found defect, using the repair rules in `line-editing.md`. Improve how each point is said and change no claim. A sentence with no job that carries a claim goes to the author as a question. Stop when a pass finds nothing new. Edit the file in place and commit nothing, so the author reads the line edit as a diff.
4. **Questions.** Put every question to the author in one batch, in the question form. Record each answer in the plan's Open Items, then replace the placeholder with the answer.
5. **Closing pass and hand over.** Run the closing pass on the whole page, then read the whole page once against the word, heading and punctuation rules in `writing.md` and every row in `language.md`, and reword each sentence that breaks one. Write the hand-over report, which lists each addition and each removal with its reason.

## Writing a Short Artefact

1. **Start.** Settle the artefact's purpose and points in the short-artefact form. When the purpose or a point is missing, ask the author. No file check runs.
2. **Draft.** Write the content of the artefact's type, as "Artefact Content" sets out below.
3. **Check.** The artefact meets the same standard as a page: read the artefact against `writing.md` and `language.md` and reword each sentence that breaks a rule or holds a listed word. Then run the check that "Checks" names on the text. `create-pr.sh` refuses a pull request title or body that holds AI attribution or fails the check, and the `commit-msg` hook refuses such a commit message.

## The Reverse Outline

State the paragraph's point in one sentence. Then name each sentence's job against that point: claim, mechanism, evidence, condition, consequence or join. A sentence with no job is a removal candidate. When drafting, remove the whole sentence. When line editing, remove a sentence with no job that carries no claim, and send a sentence with no job that carries a claim to the author as a question. Never rewrite the paragraph shorter during the reverse outline, because a condensation makes you the author of wording the page never had. The rewrite mode is the one step that rewrites a whole paragraph. Sentence length on its own is never the defect.

## Rewrite Mode

The rewrite mode, also called explain and rewrite, rewrites a document one paragraph at a time, from what each paragraph is trying to tell its reader. One cold reader judges each rewrite against the original. It runs once on a page the drafting agent wrote, at the Rewrite step of An Agent Drafts, without prompting the author. It also runs on a whole page or on selected paragraphs whenever the author asks, and never on a line edit or a short artefact.

Follow the rewrite mode in [explain-and-rewrite.md](references/explain-and-rewrite.md), which holds the five steps:

1. **Units and fact list.** You split the page into units and give each fact one home.
2. **Rewrite.** Writers explain each unit and rewrite it with the same claims, on the model the reader does not use.
3. **Cold reader.** One reader judges each changed unit against its original, and gives three reasons for every sentence or term it could not follow.
4. **Decide and apply.** A rewrite goes in when the reader picks it and does not call the pair close, or when it fixes a named defect.
5. **Report.** One report names each paragraph altered and why, each paragraph kept, each paragraph the reader found confusing, and each fact, quantity or scope a rewrite changed, for the author to check.

The run asks the author nothing and ends with the report. A paragraph the reader found confusing stays in the report. The author decides whether to run the rewrite mode again on that paragraph, to rewrite the paragraph themselves, or to change the plan.

## The Question Form

Each open point becomes one question: a point the plan leaves open, a point the facts do not support, a guess, a dropped claim, a reference or condition scope the text does not settle. Each question carries:

1. The open point in one or two sentences, with its place in the draft.
2. Two to four options, each with a preview sentence showing how the draft reads under that option.
3. The recommendation first, labelled "(Recommended)", or a statement that the evidence favours no option.

While a question is open, the draft carries a bracketed placeholder at the point, such as `[open: retention period for event IDs]`. Collect every question and put the questions to the author in one batch at the questions stage, never one at a time while drafting. The question tool takes a few questions per call, so send the calls one after another with no other work between them.

## The Closing Pass

Read the whole document as one text, then check each item:

1. The page answers each of the plan's questions, and the sections support the governing thought.
2. The opening states the page's point.
3. Each section joins to the section before, with no repetition between sections.
4. Every pronoun still resolves after any removal.
5. No removed unit stranded a transition.
6. A fact repeated on the page has one home.
7. A table or diagram and the prose beside the table or diagram keep distinct jobs.
8. The page reads in one voice.
9. No two statements on the page contradict each other. Two statements that cannot both hold go to the author as one question quoting both statements, and the drafting agent never resolves the pair by choosing one.

Repair each failure as one local edit, then run the reverse outline on the changed paragraph.

## Resolving a Standard Breach

When reading finds a word, heading, punctuation mark or pattern that `writing.md` or `language.md` rules out, reword the sentence that holds the breach with the repair the rule or the row gives. Never delete a fragment to clear a breach. Read again until a pass finds nothing new. A breach in an author's heading is reworded too, and every renamed heading goes in the hand-over report. On a page the author wrote, list each breach in the editor report with its repair instead, and change nothing.

## The Hand-Over Report

Count the words of each file before your first edit, or zero for a new file, and again at the end. `wc -w` gives both counts.

```
authoring complete: <skeleton | editing | agent draft | rewrite mode | line edit | short artefact>.

Files: <path>: <words before> to <words after> words
Renamed headings: <old> to <new>, or none
Additions and removals: <each added or removed unit with its reason>, on a line edit
Editing: <words>, <n> breaches, <n> confusing, <n> undefined terms, <n> cut candidates, report: <path to report.md>
Rewrite mode: <words before> to <words after>, <n> pairs judged, <n> altered, <n> kept, <n> confusing, <n> facts to check, report: <path to report.md>
Open questions: <each question still open>, or none
Checks: skeleton read against the template <pass>, closing pass against writing.md and language.md <pass>, hedy prose check <passed | n banned, m examine, k pattern>
Nothing committed.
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
