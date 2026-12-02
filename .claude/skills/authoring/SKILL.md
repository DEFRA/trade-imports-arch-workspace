---
name: authoring
description: 'Plan a new technical page or slide deck with the author from the material the author points at, hand the drafting to a fresh agent that writes only from the agreed plan, then rewrite every paragraph of the draft from what the paragraph is trying to say (explain and rewrite); run explain and rewrite again on any page on request; line edit an existing page against a line-edit plan; or write a short artefact (a pull request body, a ticket or a commit message), all to the house writing standard. Puts every open point to the author as a question in one batch, and hands over the word counts and open questions. Triggers: "/authoring", "plan a page", "plan a deck", "help me plan this document", "write this page from the plan", "draft the document from my plan", "explain and rewrite this", "rewrite this section", "rewrite every paragraph", "line edit this page", "write the pull request body", "write the ticket", "write the commit message". NOT for choosing the material, synthesising analysis, review findings or scores, creating the pull request, commit or Jira issue itself (pr, commit, jira), or Mermaid syntax (mermaid-check). Distinct from /init, which scaffolds CLAUDE.md.'
---

# Authoring
authoring plans a new page or slide deck with the author, hands the drafting to a fresh agent that writes from the agreed plan, rewrites every paragraph of the draft from what the paragraph is trying to say, line edits a page that has a plan, and writes short artefacts, applying the team's standard the same way every time. The plan is the only source of content for drafting. A point the plan does not support goes to the author as a question and is never filled by you or the drafting agent. authoring does not choose the material or synthesise analysis: the author owns every judgement about content. The rewrite checks that each claim it keeps says what the claim's source says, and sends any other claim to the author.

**Bash call hygiene:** one command per Bash call, and paths relative to the workspace root, such as `.claude/tools/...`. Full rules: [agent-skills.md](../../best-practices/skills/agent-skills.md).

## Routing

| Request | Path |
| --- | --- |
| A new page or slide deck with no agreed plan | Planning a Document, then Writing a Document |
| A new document with a full plan the author agrees | Writing a Document |
| A draft or page the author asks to have explained and rewritten | Explain and Rewrite |
| An existing page whose wording needs improving | Line Editing a Document |
| A pull request body, a ticket or a commit message | Writing a Short Artefact |

An existing page that needs sections added, removed or reordered needs a structural edit, which is planning: the page and its material go through Planning a Document, and the page then follows the writing path. A plan the author wrote by hand from [plan-template.md](assets/plan-template.md) goes to Writing a Document once the plan passes its check.

## Read List

- Always read [writing.md](../../best-practices/writing/writing.md) in full before writing a word.
- Always read [language.md](references/language.md) with `writing.md`: the words, phrases and patterns ruled out, each with its repair.
- Read [planning.md](references/planning.md) when planning a page or deck, before reading the material.
- Always read the plan before drafting or editing: its form, reader, purpose, document type, opening, governing thought, detail rule, exclusions, questions, sections with their delivery lines, and open items.
- Read [line-editing.md](references/line-editing.md) only when line editing, after reading the page and its plan.
- Read [plan-template.md](assets/plan-template.md) when a plan is written or proposed, and when checking a plan.

The material stays with the planning conversation. The drafting agent reads the plan, `writing.md`, `language.md` and the drafting sections of this file, and holds no analysis corpus, no neighbouring page and no summary of the conversation.

## Checks

- The plan is checked by reading the plan against [plan-template.md](assets/plan-template.md) before drafting or editing. Drafting or editing stops on any missing part, which goes to the author.
- `hedy prose check --json <file>` checks a draft against the word tables of `language.md` and six patterns, and a short artefact goes through `hedy prose check --json --stdin --label <artefact>`. The check runs after the closing pass, and a failing run is a failing pass. Reword each banned and pattern finding with the repair the finding gives, then run the check again. Keep the word of an examine finding where the sense is literal, and reword the sentence otherwise.
- The closing pass applies every rule in `writing.md` and every row in `language.md` by reading, including the rules the check cannot see, such as headings in title case and FAQ voice. A clean check proves only that the listed words and the six patterns are absent.

## Planning a Document

Follow [planning.md](references/planning.md). The planning conversation reads the material the author points at, agrees the plan with the author through question prompts with previews, and writes the plan beside the material. Planning ends when the author agrees the plan and the plan passes its check. A slide deck follows the same conversation, with one section per slide and one point per slide.

## Writing a Document

1. **Start.** Read the plan against `plan-template.md`, and draft only from a complete plan, as the template's completeness rules define. On any missing part, stop.
2. **Hand the drafting to a fresh agent.** Start the drafting agent with the Agent tool and give the agent a name with the tool's `name` parameter, so that stage 3 can send the author's answers to that agent. The brief gives five paths: the plan, `writing.md`, `language.md`, this `SKILL.md` and the path for the draft. The brief tells the agent to read the plan, `writing.md` and `language.md` in full, to read only "The Drafting Brief" and the sections that brief names from `SKILL.md`, and to read no other file except through the mermaid-check skill. The brief carries no material, no summary of the planning conversation and no fact of your own, because drafting writes only from the plan.
3. **Questions.** The agent returns the draft with its open points. Put every open point to the author in one batch, in the question form, and record each answer in the plan's Open Items. Send the answers to the named agent with SendMessage, so the agent replaces each placeholder from the plan and runs the closing pass again. An answer that changes a section's point reopens the plan: return to Planning a Document, then start a fresh drafting agent from the changed plan.
4. **Rewrite.** Once the draft has no placeholder left, run Explain and Rewrite on the whole draft yourself, without prompting the author. This stage is mandatory, because a draft written from plan items reads as items joined into sentences. You run it, not the drafting agent, because you hold the sources the plan's items name.
5. **Hand over.** Write the hand-over report from the word counts before and after the rewrite, the units the rewrite dropped, and any open point.

## The Drafting Brief

You draft one document from its plan. Read the plan, `writing.md` and `language.md` in full. From `SKILL.md`, read only this section and the sections listed here: "Checks", "The Reverse Outline", "The Question Form", "The Closing Pass" and "Resolving a Standard Breach". Read no other file except through the mermaid-check skill. Write the draft to the path the brief gives.

1. **Draft each section.** Write the introduction from the plan's `Opening` and `Governing thought`: the situation, then the complication, then the governing thought. Each section makes its point from its own items and nothing else, in the form the plan chose, at the plan's detail rule, and leaving out what `Excludes` names. Write each section to its delivery lines, roughly one paragraph for each line. Each paragraph opens on the claim the rest of the paragraph supports. Write to the tone of voice, the plan's document type and the plan's forms in `writing.md`. Where the items do not support a point, put a bracketed placeholder in the draft and add the point to the questions. Never invent a fact.
2. **Draw each image.** Draw each image the plan describes as a Mermaid diagram, from the section's items and the image's stated purpose. Straight after drawing each diagram, check it with `hedy diagram check --json --stdin --label <name>`, and once the draft is written, check the draft with `hedy diagram check <draft path> --json`. Fix every line the check names before the next step, because a diagram that has not been checked is not finished. The mermaid-check skill holds the authoring rules for diagrams, and that skill is the one procedure you load beyond the files this brief names.
3. **Check each paragraph.** Run the reverse outline on every paragraph.
4. **Closing pass.** Run the closing-pass checklist on the whole document.
5. **Read against the standard.** Read the whole draft once against the word, heading and punctuation rules in `writing.md` and every row in `language.md`, and reword each sentence that breaks one.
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

State the paragraph's point in one sentence. Then name each sentence's job against that point: claim, mechanism, evidence, condition, consequence or join. A sentence with no job is a removal candidate. When drafting, remove the whole sentence. When line editing, remove a sentence with no job that carries no claim, and send a sentence with no job that carries a claim to the author as a question. Never rewrite the paragraph shorter during the reverse outline, because a condensation makes you the author of wording the page never had. Explain and Rewrite is the one step that rewrites a whole paragraph. Sentence length on its own is never the defect.

## Explain and Rewrite

Explain and Rewrite rewrites a document one paragraph at a time, from what each paragraph is trying to tell its reader. It runs on every first draft at the Rewrite stage of Writing a Document, without prompting the author. It also runs on any page or section whenever the author asks, as often as the author asks. A paragraph rewritten from its explained message reads better than one built from plan items, and explaining the message exposes claims that do not hold. It does not run on a page the author wrote unless the author asks, because a line edit keeps the author's wording.

Before you start, read the plan when one exists, the sources its items name, and any material the author points at. Then take each paragraph in order, including each table and each image's alt text:

1. **Explain.** Write what the paragraph is trying to tell the reader, in plain words, as you would explain it to the author. Work from the paragraph and its section's point, not from the paragraph's wording.
2. **Check the claims.** List the claims the paragraph makes: every quantity, condition, modal, exception and relation. Check each claim against its source. A claim that its source does not support is dropped, or goes to the author as a question with a bracketed placeholder. Never reword an unsupported claim into one that sounds supported.
3. **Drop.** Remove each detail the reader does not need for the section's point, and record each removal with a one-line reason. Keep every claim that is the only item behind one of the plan's delivery lines.
4. **Rewrite.** Write the paragraph from the explanation, to the tone, paragraph and sentence rules of `writing.md`. Begin where the previous paragraph left the reader. Do not add a claim that the explanation and its sources do not hold.
5. **Read against the standard.** Read the rewrite against every row in `language.md` and the sentence rules in `writing.md`. An explanation written in conversational English carries figurative verbs and compressed phrases into the rewrite, such as `reaches` for has access to, so reword each one into the mechanism it stands for.

When every paragraph is done, run the closing pass on the whole document, then `hedy prose check`, and count the words before and after.

When the author asked for the rewrite, reply with each paragraph's explanation, the units dropped with their reasons, any question, and the word counts. At the Rewrite stage of Writing a Document, the hand-over report carries the units dropped and the word counts.

## The Question Form

Each open point becomes one question: a point the plan leaves open, a point the items do not support, a guess, a dropped claim, a reference or condition scope the text does not settle. Each question carries:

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

When reading finds a word, heading, punctuation mark or pattern that `writing.md` or `language.md` rules out, reword the sentence that holds the breach with the repair the rule or the row gives. Never delete a fragment to clear a breach. Read again until a pass finds nothing new. A breach in an author's heading is reworded too, and every renamed heading goes in the hand-over report.

## The Hand-Over Report

Count the words of each file before your first edit, or zero for a new file, and again at the end. `wc -w` gives both counts.

```
authoring complete: <writing | line edit | short artefact>.

Files: <path>: <words before> to <words after> words
Renamed headings: <old> to <new>, or none
Additions and removals: <each added or removed unit with its reason>, on a line edit
Rewrite: <words before the rewrite> to <words after>, dropped: <each dropped unit with its reason>, after Explain and Rewrite
Open questions: <each question still open>, or none
Checks: plan read against the template <pass>, closing pass against writing.md and language.md <pass>, hedy prose check <passed | n banned, m examine, k pattern>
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
