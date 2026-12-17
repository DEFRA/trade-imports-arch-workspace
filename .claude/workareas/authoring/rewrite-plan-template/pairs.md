# Pairs: plan-template.md

Reader: the AI agent session that runs the authoring skill and writes or checks a skeleton, and the colleague who maintains the skill or writes a skeleton by hand. The reader knows the house writing standard. The page is an instruction for an AI agent. The page shows each form as a code block after the rules, which the pairs do not include.

## P01 | Plan Template

**Original**

The skeleton of a new document lives in two files, and each part of the skeleton has one home. The page file holds what becomes the page: the title, the opening, the governing thought, and each section's heading, point, checklist of main points and facts. The author writes the prose in place, in the page file. The plan holds the rest: the reader, the purpose, the detail rule, the exclusions, the background files, the owned text, the questions and the open items. Both files come out of the planning conversation in [planning.md](../references/planning.md), and an author may also write both by hand.

**Rewrite**

The skeleton of a new document is divided between two files. Each part of the skeleton is written in exactly one of the files. The page file holds what becomes the page: the title, the opening, the governing thought, and each section's heading, point, checklist of main points and facts. The plan holds the rest: the reader, the purpose, the detail rule, the exclusions, the background files, the owned text, the questions and the open items. The planning conversation in [planning.md](../references/planning.md) produces both files. An author may also write both files by hand. The author writes the prose in place, in the page file.

## P02 | Plan Template

**Context.** The page's first paragraph says that a new document's skeleton is split between a page file and a plan.

Facts already established: the page file holds the title, opening, governing thought and sections; the plan holds the rest.

**Original**

The full form serves a new document or slide deck, the line-edit form an existing page, and the short-artefact form a pull request body, ticket or commit message. Both files keep the labels and headings below exactly. The completeness rules below are checked by reading.

**Rewrite**

The full form serves a new document or slide deck, the line-edit form an existing page, and the short-artefact form a pull request body, ticket or commit message. A plan or page scaffold keeps the labels and headings of its form exactly as shown below. The completeness rules below are checked by reading.

## P03 | Layout Rules

Facts already established: a question is a list item with a `Section:` heading; an open item has an indented answer.

**Original**

`Detail` names both rungs and the test a detail passes to descend.

**Rewrite**

`Detail` names the highest rung, the lowest rung and the test a detail passes to descend.

## P04 | Layout Rules

Facts already established: the plan's line 1 names the form; a plan field is one line.

**Original**

A question is a list item `- Q<n>: <question> Section: <heading>`, numbered from 1. The question is the one a section's point raises in the reader. The heading names the page section that answers the question.

**Rewrite**

A question is a list item `- Q<n>: <question> Section: <heading>`, numbered from 1. Each question is one that a section's point raises in the reader. `Section:` gives the heading of the page section that answers the question.

## P05 | Layout Rules

Facts already established: the opening and governing thought are checklist items under the title.

**Original**

A section is a level-2 heading with the heading the page will use. Under the heading come the `**Point.**`, `**Form.**` and `**Image.**` paragraphs, then the main points, then the facts.

**Rewrite**

A section starts with a level-2 heading whose text is the heading the page will use. Under the heading come the `**Point.**`, `**Form.**` and `**Image.**` paragraphs, then the main points, then the facts.

## P06 | Layout Rules

Facts already established: a section's heading is followed by the Point, Form and Image paragraphs, then the main points, then the facts.

**Original**

A main point is a checklist item, written `- [ ] <one claim in one sentence>`: a thing the reader must come away with. The checklist holds every point the section must cover, in the order the reader needs them, with no limit on the count. The author ticks each point once the prose covers the point. A slide has one main point, its point.

**Rewrite**

A main point is a claim that the reader must understand after reading the page, written as a checklist item: `- [ ] <one claim in one sentence>`. The checklist holds every point the section must cover, in the order the reader needs them, with no limit on the count. The author ticks each point once the prose covers the point. A slide has one main point, which is the slide's point.

## P07 | Layout Rules

Facts already established: a main point is a checklist item; the author ticks each point once the prose covers it.

**Original**

A fact is a list item under `Facts:`, written as terse data and ending on `[source: <reference, with version or date>]`, such as `` `SameSite=Lax`: the browser sends the cookie on a top-level GET, and withholds it on a cross-site POST [source: MDN, SameSite, read 7 December 2026] ``. A fact supports a main point. The author phrases the fact in the prose. A section with no facts reads `Facts: none`.

**Rewrite**

A fact is a list item under `Facts:`. The item holds terse data and ends on `[source: <reference, with version or date>]`, such as `` `SameSite=Lax`: the browser sends the cookie on a top-level GET, and withholds it on a cross-site POST [source: MDN, SameSite, read 7 December 2026] ``. A fact supports a main point. The author phrases the fact in the prose. A section with no facts reads `Facts: none`.

## P08 | Layout Rules

Facts already established: the checklist holds every point the section must cover, with no limit on the count; the author ticks each point once the prose covers it.

**Original**

A section has no length when the author writes, because the checklist says when the section is done. When an agent drafts, each section also has a `**Words.**` paragraph with the section's word allotment, or a slide's word count.

**Rewrite**

A section that the author writes has no length target, because the checklist shows when the section is done. When an agent drafts the page, each section also has a `**Words.**` paragraph with the section's word allotment, or a slide's word count.

## P09 | Layout Rules

Facts already established: checklist items, `Facts:` lists and the Point, Form, Image and Words paragraphs make up a section of the scaffold; the author writes the prose in place.

**Original**

The skeleton's lines are the checklist items, the `Facts:` lists and the bold-labelled paragraphs. The author deletes them once the prose covers every point, and a page that still holds one is not written.

**Rewrite**

The skeleton's lines are the checklist items, the `Facts:` lists and the bold-labelled paragraphs. The author deletes these lines once the prose covers every point. A page that still holds a skeleton line is not written.

## P10 | Layout Rules

Facts already established: the plan's fields; questions name a section; the scaffold's opening, governing thought and section parts; a Words paragraph exists for an agent draft; `none` counts as a value in Excludes, Background and Owned text.

**Original**

A full plan is complete when every plan field holds a value, every question names a section on the page, and the page scaffold has the title, the opening, the governing thought, and in every section a point, a form, an image or none, at least one main point and facts or `Facts: none`. For an agent draft, every section also has its words.

**Rewrite**

A full plan is complete when every plan field holds a value and every question names a section on the page. The page scaffold must also hold the title, the opening and the governing thought. Each section in the scaffold must hold a point, a form, an image or `none`, at least one main point, and facts or `Facts: none`. For an agent draft, every section must also hold its word allotment.

## P11 | Layout Rules

Facts already established: the line-edit form serves an existing page; the full form's completeness rule.

**Original**

A line-edit plan is complete when every field holds a value, every section has `Point` and `Answers`, and some section's `Answers` names every question. Main points, facts, images and lengths belong to the full form only.

**Rewrite**

A line-edit plan is complete when every field holds a value and every section has a `Point` line and an `Answers` line. Each question must also appear in the `Answers` line of at least one section. The full form is the one form that holds main points, facts, images and word allotments.

## P12 | Line-Edit Form

Facts already established: the line-edit form serves an existing page.

**Original**

The skill proposes this plan from the page, adding no point the page lacks, and edits once the author agrees the plan.

**Rewrite**

The skill proposes this plan from the page. Every point in the plan is a point that the page already makes. The skill edits the page once the author agrees the plan.
