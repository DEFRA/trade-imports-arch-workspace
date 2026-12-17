# Units: .claude/skills/authoring/assets/plan-template.md

Reader: the AI agent session that runs the authoring skill and writes or checks a skeleton, and the colleague who maintains the skill or writes a skeleton by hand. The reader has read `SKILL.md`, `writing.md` and `language.md`. The file is an instruction for an AI agent.

Owned text: none.

Not units: the code blocks, which show the forms and the worked example, and the two labels that introduce code blocks, "The plan:" (line 27) and "The page scaffold:" (line 48).

## Fact Homes

- The page file holds the title, the opening, the governing thought and the sections; the plan holds the rest: U01. U07 and U08 hold the layout of the opening and of a section.
- The author writes the prose in place, in the page file: U01. U09 holds the ticking.
- The completeness rules are checked by reading: U02.
- A word allotment exists only for an agent draft: U11. U13 restates the allotment as a completeness condition, which it needs.
- The author deletes the skeleton's lines once the prose covers every point: U12.

## U01 | Plan Template | line 3

The skeleton of a new document lives in two files, and each part of the skeleton has one home. The page file holds what becomes the page: the title, the opening, the governing thought, and each section's heading, point, checklist of main points and facts. The author writes the prose in place, in the page file. The plan holds the rest: the reader, the purpose, the detail rule, the exclusions, the background files, the owned text, the questions and the open items. Both files come out of the planning conversation in [planning.md](../references/planning.md), and an author may also write both by hand.

## U02 | Plan Template | line 5

The full form serves a new document or slide deck, the line-edit form an existing page, and the short-artefact form a pull request body, ticket or commit message. Both files keep the labels and headings below exactly. The completeness rules below are checked by reading.

## U03 | Layout Rules | line 9

The plan's line 1 names the form: `Form: full`, `Form: line edit` or `Form: short artefact`.

## U04 | Layout Rules | line 10

A plan field is one line: `Label: value`.

## U05 | Layout Rules | line 11

A question is a list item `- Q<n>: <question> Section: <heading>`, numbered from 1. The question is the one a section's point raises in the reader. The heading names the page section that answers the question.

## U06 | Layout Rules | line 12

An open item is `- Open: <point>`, followed by an indented `Answer: <answer>` or `Answer: [pending]`.

## U06a | Layout Rules | line 13

`Detail` names both rungs and the test a detail passes to descend.

## U06b | Layout Rules | line 14

In `Excludes`, `Background` and `Owned text`, `none` counts as a value.

## U07 | Layout Rules | line 15

In the page scaffold, the opening and the governing thought are checklist items under the title, each labelled `Opening:` or `Governing thought:`.

## U08 | Layout Rules | line 16

A section is a level-2 heading with the heading the page will use. Under the heading come the `**Point.**`, `**Form.**` and `**Image.**` paragraphs, then the main points, then the facts.

## U09 | Layout Rules | line 17

A main point is a checklist item, written `- [ ] <one claim in one sentence>`: a thing the reader must come away with. The checklist holds every point the section must cover, in the order the reader needs them, with no limit on the count. The author ticks each point once the prose covers the point. A slide has one main point, its point.

## U10 | Layout Rules | line 18

A fact is a list item under `Facts:`, written as terse data and ending on `[source: <reference, with version or date>]`, such as `` `SameSite=Lax`: the browser sends the cookie on a top-level GET, and withholds it on a cross-site POST [source: MDN, SameSite, read 7 December 2026] ``. A fact supports a main point. The author phrases the fact in the prose. A section with no facts reads `Facts: none`.

## U11 | Layout Rules | line 19

A section has no length when the author writes, because the checklist says when the section is done. When an agent drafts, each section also has a `**Words.**` paragraph with the section's word allotment, or a slide's word count.

## U12 | Layout Rules | line 20

The skeleton's lines are the checklist items, the `Facts:` lists and the bold-labelled paragraphs. The author deletes them once the prose covers every point, and a page that still holds one is not written.

## U13 | Layout Rules | line 21

A full plan is complete when every plan field holds a value, every question names a section on the page, and the page scaffold has the title, the opening, the governing thought, and in every section a point, a form, an image or none, at least one main point and facts or `Facts: none`. For an agent draft, every section also has its words.

## U14 | Layout Rules | line 22

A line-edit plan is complete when every field holds a value, every section has `Point` and `Answers`, and some section's `Answers` names every question. Main points, facts, images and lengths belong to the full form only.

## U15 | Layout Rules | line 23

A short-artefact plan holds a `Purpose` and at least one point. No file check runs. The skill asks the author for anything missing.

## U16 | Line-Edit Form | line 74

The skill proposes this plan from the page, adding no point the page lacks, and edits once the author agrees the plan.

## U17 | Worked Full Skeleton | line 107

The system below is invented. The plan:

## U18 | Worked Full Skeleton | line 133

The page scaffold, `docs/consumer/duplicate-events.md`:
