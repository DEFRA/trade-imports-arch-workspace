# Authoring Model

- [ ] Opening: an AI can draft a technical page from a plan.
- [ ] Opening: the drafts read as plan items joined into sentences, so the time saved on writing goes into rewriting.
- [ ] Governing thought: the author writes the page, with the AI as planner and editor.

## Roles

**Point.** The AI proposes the skeleton and edits the author's prose, but does not write the page.

**Form.** prose

**Image.** none

- [ ] The author owns every judgement about content: what the page claims, what it leaves out, and whether each claim is true.
- [ ] The author writes every sentence of the page.
- [ ] The AI works in three roles: thought partner, structural adviser and first reader.
- [ ] As thought partner, the AI reads the material the author points at, asks three opening questions and plays the author's answers back.
- [ ] As structural adviser, the AI proposes the skeleton: the page's headings, each section's point, a checklist of the points to cover, and the facts behind them with their sources.
- [ ] The AI never fills a gap in the material, and puts every gap, contradiction and unsourced point to the author as a question.
- [ ] As first reader, a fresh agent that has not seen the conversation reads the page as the page's real reader would.
- [ ] The AI checks the page against the house standard and lists each breach with its repair, without fixing the breach.
- [ ] The AI writes prose in one case: two or three alternatives for a sentence the author names.
- [ ] The author picks an alternative, rewrites the sentence, or keeps the sentence.
- [ ] Nothing on the page changes without the author's decision.

Facts:

- Rieseberg's roles for a model: thought partner, structural adviser, editor in a fresh session [source: Felix Rieseberg, "The slop machine is a great editor", felixrieseberg.com, read 7 December 2026]
- Rieseberg: "models seem to be much better editors than authors" [source: the same article]
- Planning reads and organises; does not check facts, produce findings, write prose or draw images [source: `.claude/skills/authoring/references/planning.md`, Role Limits]
- Opening questions: the reader and the reader's next action; what matters most, as a paragraph; the depth [source: `planning.md`, Opening Questions]
- Alternatives: two or three per named sentence, same claims [source: `assets/writer-brief.md`, Alternatives Task]

## Evidence From Agent Drafts

**Point.** Drafts that an agent wrote from the plan read as items joined into sentences, so the skill gives the prose to the author.

**Form.** prose

**Image.** none

- [ ] Drafting is where a writer works out what they think.
- [ ] A model draft skips that work.
- [ ] Models learn from human ratings, which favour familiar, agreeable text, because no test can score a paragraph as a test suite scores code.
- [ ] Model prose therefore drifts towards the generic.
- [ ] The team saw the same on its own pages: agent drafts written from a plan read as plan items joined into sentences.
- [ ] The first fix rewrote every paragraph from its meaning, with a cold reader judging each rewrite.
- [ ] The rewrites read better.
- [ ] The AI was still the author, now twice over.
- [ ] A reader on the writer's own model prefers the writer's prose almost every time, so the reader always runs on another model.
- [ ] The cost of the model moves to the author, whose time now goes into writing.
- [ ] The skeleton keeps that cost down, because structure, points and facts are settled before the first sentence.
- [ ] Agent drafting stays available for an author who wants a first draft, followed by the rewrite mode.

Facts:

- Rieseberg on the draft: "I recommend against giving this part to the model." [source: the article]
- Rieseberg's cause: "There's no code-like test suite for a good paragraph, so models learn from how humans rate text." [source: the article]
- "a draft written from plan items reads as items joined into sentences" [source: `SKILL.md`, An Agent Drafts, step 4]
- Reader and writers on different models, because a reader of the writer's own model prefers the writer's prose [source: `references/explain-and-rewrite.md`, Roles]

## Flow

**Point.** The author holds every step that decides the page's content or wording.

**Form.** a diagram, with prose beside it and a numbered key under the image

**Image.** The steps in two lanes, AUTHOR and AI, with the optional agent draft as a dashed path, because the reader needs to see at a glance which steps are theirs.

- [ ] The AI reads the material the author points at, and nothing else.
- [ ] The AI asks the three opening questions, then proposes the whole skeleton in two files.
- [ ] The page file holds the title, the opening, and each section's heading, point, checklist and facts.
- [ ] `plan.md` holds the reader, the purpose, the background files, the owned text, the questions and the open items.
- [ ] Each part of the skeleton has one home, so the two files cannot drift apart.
- [ ] The AI puts every open point to the author in one batch of questions: gaps, contradictions, points resting on proposed records, and a choice of governing thought or grouping where the material allows more than one.
- [ ] The author edits both files directly.
- [ ] The skill then checks the skeleton for missing parts.
- [ ] The author writes the prose in place, under each section's point and checklist.
- [ ] The author ticks each point once the prose covers the point.
- [ ] The skeleton gives facts as data, so the skeleton's wording does not carry over into the page.
- [ ] The author phrases every fact.
- [ ] The author's prose has no word limit.
- [ ] The checklist says when a section is done.
- [ ] A section's point sits beside its prose, so an author who changes the point while writing edits the point in the same file.
- [ ] Once every point is ticked, the author deletes the skeleton's lines.
- [ ] The editor does not run on a page that still holds a skeleton line, and lists the unticked points instead.
- [ ] When the author says the page is written, the AI checks the page with `hedy prose check` and by reading against `writing.md` and `language.md`.
- [ ] A cold reader on another model then reads the whole page as the plan's reader, after the plan's background files.
- [ ] For each sentence or term the reader cannot follow, the reader gives three reasons: what it understood, the question left, and the word or ordering that caused the difficulty.
- [ ] The reader also names cut candidates: sentences the page could lose without losing a claim.
- [ ] One editor report holds the breaches, the confusing sentences, the undefined terms and the cut candidates.
- [ ] The page is unchanged after the editor run.
- [ ] The author revises, asks for alternatives where the author wants them, and asks for a reread of the changed paragraphs.
- [ ] The loop runs as often as the author asks.
- [ ] The page is ready when the author says so.
- [ ] The optional path: an agent drafts from a copy of the skeleton, then the rewrite mode rewrites every paragraph with the cold reader judging each pair.

![The authoring flow in two lanes. The AI proposes the skeleton and asks the gap questions. The author edits the skeleton and writes the prose. The AI checks the prose and a cold reader reads the page. The author revises, asking for alternatives or a reread. An agent can draft the page instead, as a dashed optional path.](diagrams/authoring-flow.svg)

- [ ] Numbered key under the image: one line per step, 1 to 8.

Facts:

- Page scaffold section: heading, point, form, image, main points as a checklist, facts with sources [source: `assets/plan-template.md`, Full Form]
- Plan fields: form, page path, reader, purpose, document type, detail, excludes, background, owned text; then questions and open items [source: `plan-template.md`, Full Form]
- Skeleton lines: checklist items, `Facts:` lists, bold-labelled paragraphs; the author deletes them once every point is ticked [source: `plan-template.md`, Layout Rules]
- `hedy prose check`: the listed words and six patterns [source: `references/language.md`, opening paragraph]
- Editor run folder: `edit-<page slug>/` beside the plan, with `baseline.md`, `findings.json`, `report.md` [source: `references/explain-and-rewrite.md`, Run Folder]
- Reread: changed paragraphs found by comparing the page with `baseline.md` [source: `explain-and-rewrite.md`, Reread on Request]
- Agent draft: the session copies the scaffold to `scaffold.md` first, because the draft replaces the scaffold [source: `SKILL.md`, An Agent Drafts, step 1]

## Limits

**Point.** The AI checks how the page reads, and the author remains responsible for whether the page is right.

**Form.** bullets

**Image.** none

- [ ] The AI does not check facts at any step.
- [ ] The cold reader judges clarity and nothing else, and does not judge whether a claim is true.
- [ ] The cold reader knows what the background files tell it, so a term the background defines passes unflagged.
- [ ] `hedy prose check` finds the listed words and six patterns.
- [ ] A clean check proves nothing more.
- [ ] Every other rule of the standard is applied by reading, which can miss a breach.
- [ ] The skeleton holds what the material holds, so a gap in the material is a gap in the skeleton unless the author fills the gap.
- [ ] An alternative keeps the sentence's claims, so an alternative cannot fix a wrong claim.

Facts:

- Reader: "Judge clarity and nothing else. Do not judge whether a claim is true." [source: `assets/reader-brief.md`, Editor Task]
- "A clean check proves only that the listed words and the six patterns are absent." [source: `SKILL.md`, Checks]
- Planning never fills a gap it finds; the gap becomes an open item [source: `planning.md`, Role Limits]

## File Map

**Point.** Each file in the skill serves one step, so the reader can go from a step to its rule.

**Form.** table

**Image.** none

- [ ] `writing.md` and `language.md` bind every step, for the author and the AI alike.
- [ ] `hedy prose check` reads its word lists from `language.md`, so a new row takes effect on the next check.
- [ ] `planning.md` holds the opening questions, the skeleton and the batch of questions.
- [ ] `plan-template.md` holds the form of the page scaffold and the plan, and the rules for a complete skeleton.
- [ ] The page file holds the scaffold until the author's prose replaces the scaffold.
- [ ] `plan.md` holds the parts of one page's skeleton that are not page content, written beside the page's material.
- [ ] `explain-and-rewrite.md` holds the editor mode, the rewrite mode, the run folder and the report forms.
- [ ] `reader-brief.md` briefs the cold reader, for a whole-page read or for judging pairs.
- [ ] `writer-brief.md` briefs the agent that gives alternatives, and the writers of the rewrite mode.
- [ ] `SKILL.md` routes each request, and holds the drafting brief for the optional agent draft and the hand-over report.
- [ ] `line-editing.md` serves a different path, the line edit of an existing page, and is not part of this flow.

Facts:

- Paths: `.claude/best-practices/writing/writing.md`; `.claude/skills/authoring/` for the skill's files, with `references/` and `assets/` [source: the workspace tree]
