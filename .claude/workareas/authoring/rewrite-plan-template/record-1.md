# Record: plan-template, U01 to U18

## U01 | Plan Template: the two files of a skeleton | line 3

**Explanation.** A new document's skeleton is split between the page file and the plan, and no part is in both. The page file holds the parts that turn into the page. The plan holds the planning facts around the page. The planning conversation produces both files, though an author can write them by hand, and the author writes the prose into the page file.

**Claims checked.** Two files, each part in one: planning.md L3 ("in two files. The page scaffold holds what becomes the page ... The plan holds the rest"). Page file contents: planning.md L27 and L55 to L60. Plan contents: planning.md L27 to L36, L78. Prose in place in the page file: SKILL.md L51, planning.md L3. Planning conversation produces both: planning.md L3. Written by hand: SKILL.md L25. The named defect is fixed: the `and` join of two main clauses in the first sentence is split, "lives in" is replaced by "is divided between", and the last sentence's `and` join is split. The prose sentence moves to the end, so that the files' origin comes before the writing.

**Dropped.** The figurative "lives in" and "has one home" (wording).

**Questions.** none

**Before**

The skeleton of a new document lives in two files, and each part of the skeleton has one home. The page file holds what becomes the page: the title, the opening, the governing thought, and each section's heading, point, checklist of main points and facts. The author writes the prose in place, in the page file. The plan holds the rest: the reader, the purpose, the detail rule, the exclusions, the background files, the owned text, the questions and the open items. Both files come out of the planning conversation in [planning.md](../references/planning.md), and an author may also write both by hand.

**After**

The skeleton of a new document is divided between two files. Each part of the skeleton is written in exactly one of the files. The page file holds what becomes the page: the title, the opening, the governing thought, and each section's heading, point, checklist of main points and facts. The plan holds the rest: the reader, the purpose, the detail rule, the exclusions, the background files, the owned text, the questions and the open items. The planning conversation in [planning.md](../references/planning.md) produces both files. An author may also write both files by hand. The author writes the prose in place, in the page file.

<!-- end -->

## U02 | Plan Template: the three forms | line 5

**Explanation.** The template has a form for each kind of work: a new document, a line edit and a short artefact. Whatever is written to a form copies that form's labels and headings exactly, and the completeness rules are checked by reading, not by a script.

**Claims checked.** Forms and their uses: SKILL.md L22 and L23, L86, L94. Checked by reading: SKILL.md L41 ("The skeleton is checked by reading the plan and the page scaffold against plan-template.md"). Scope changed: "Both files" becomes "A plan or page scaffold", which covers the single plan of the line-edit and short-artefact forms as well as the two files of the full form. This fixes the named defect, since the labels rule applies to every form's code block below. The first sentence is a list under one verb, so it stays.

**Dropped.** "Both files" (wording).

**Questions.** none

**Before**

The full form serves a new document or slide deck, the line-edit form an existing page, and the short-artefact form a pull request body, ticket or commit message. Both files keep the labels and headings below exactly. The completeness rules below are checked by reading.

**After**

The full form serves a new document or slide deck, the line-edit form an existing page, and the short-artefact form a pull request body, ticket or commit message. A plan or page scaffold keeps the labels and headings of its form exactly as shown below. The completeness rules below are checked by reading.

<!-- end -->

## U03 | Layout Rules: the form line | line 9

**Explanation.** The first line of a plan says which of the three forms the plan follows, in one of three fixed strings.

**Claims checked.** The three strings match the code blocks at template lines 30, 77 and 98. Kept: the sentence states one rule plainly.

**Dropped.** none

**Questions.** none

**Before**

The plan's line 1 names the form: `Form: full`, `Form: line edit` or `Form: short artefact`.

**After**

The plan's line 1 names the form: `Form: full`, `Form: line edit` or `Form: short artefact`.

<!-- end -->

## U04 | Layout Rules: plan fields | line 10

**Explanation.** Each plan field is written on one line as a label and a value.

**Claims checked.** Matches the code blocks at template lines 30 to 38. Kept: the sentence states one rule plainly.

**Dropped.** none

**Questions.** none

**Before**

A plan field is one line: `Label: value`.

**After**

A plan field is one line: `Label: value`.

<!-- end -->

## U05 | Layout Rules: questions | line 11

**Explanation.** Each question is a numbered list item that also names a section. The question is the one the reader asks on reading a section's point, and the named section is the one that answers the question.

**Claims checked.** Format: template line 41. Questions raised by points: planning.md L40 ("Each point raises a question in the reader, which the point's section answers"). The third sentence now names `Section:`, because "The heading" could read as any heading on the page. The claim is unchanged.

**Dropped.** none

**Questions.** none

**Before**

A question is a list item `- Q<n>: <question> Section: <heading>`, numbered from 1. The question is the one a section's point raises in the reader. The heading names the page section that answers the question.

**After**

A question is a list item `- Q<n>: <question> Section: <heading>`, numbered from 1. Each question is one that a section's point raises in the reader. `Section:` gives the heading of the page section that answers the question.

<!-- end -->

## U06 | Layout Rules: open items | line 12

**Explanation.** An open item is a list item with an indented answer line, which holds the author's answer or a pending marker.

**Claims checked.** Format: template lines 44 and 45. Pending items: planning.md L78. Kept: the sentence states one rule plainly.

**Dropped.** none

**Questions.** none

**Before**

An open item is `- Open: <point>`, followed by an indented `Answer: <answer>` or `Answer: [pending]`.

**After**

An open item is `- Open: <point>`, followed by an indented `Answer: <answer>` or `Answer: [pending]`.

<!-- end -->

## U06a | Layout Rules: the detail field | line 13

**Explanation.** The `Detail` field states the highest level of detail, the lowest level, and the test that decides when a detail belongs at the lower level.

**Claims checked.** planning.md L33 ("the rule always names two rungs"), template line 35. "both rungs" becomes the two rungs by name, as the code block at template line 35 names them, so a reader who has not met the term sees which two. Not a scope change: the two rungs are the same.

**Dropped.** none

**Questions.** none

**Before**

`Detail` names both rungs and the test a detail passes to descend.

**After**

`Detail` names the highest rung, the lowest rung and the test a detail passes to descend.

<!-- end -->

## U06b | Layout Rules: none as a value | line 14

**Explanation.** Three fields may hold `none`, and `none` fills the field for the completeness check.

**Claims checked.** Template lines 36 to 38, planning.md L36. Kept: the sentence states one rule plainly.

**Dropped.** none

**Questions.** none

**Before**

In `Excludes`, `Background` and `Owned text`, `none` counts as a value.

**After**

In `Excludes`, `Background` and `Owned text`, `none` counts as a value.

<!-- end -->

## U07 | Layout Rules: opening and governing thought | line 15

**Explanation.** The opening and the governing thought sit at the top of the page scaffold, as labelled checklist items under the title.

**Claims checked.** planning.md L27 ("The opening and the governing thought go at the top of the page scaffold, as checklist items under the title"), template lines 53 to 55. Kept: the sentence states one rule plainly.

**Dropped.** none

**Questions.** none

**Before**

In the page scaffold, the opening and the governing thought are checklist items under the title, each labelled `Opening:` or `Governing thought:`.

**After**

In the page scaffold, the opening and the governing thought are checklist items under the title, each labelled `Opening:` or `Governing thought:`.

<!-- end -->

## U08 | Layout Rules: section layout | line 16

**Explanation.** Each section of the scaffold starts with its final level-2 heading. The three bold paragraphs follow, then the main points, then the facts.

**Claims checked.** Heading: planning.md L57 ("The heading the page will use"). Order: template lines 57 to 69. "A section is a level-2 heading with the heading" repeated "heading" and called the whole section a heading, so the first sentence now says the section starts with the heading. The claim is unchanged.

**Dropped.** none

**Questions.** none

**Before**

A section is a level-2 heading with the heading the page will use. Under the heading come the `**Point.**`, `**Form.**` and `**Image.**` paragraphs, then the main points, then the facts.

**After**

A section starts with a level-2 heading whose text is the heading the page will use. Under the heading come the `**Point.**`, `**Form.**` and `**Image.**` paragraphs, then the main points, then the facts.

<!-- end -->

## U09 | Layout Rules: main points | line 17

**Explanation.** A main point is one claim the reader has to understand from the page, written as an unticked checklist item. The checklist lists all of a section's points in reading order, however many there are. The author ticks each point once the prose covers the point, and a slide carries one main point, which is its point.

**Claims checked.** Checklist of every point, in the reader's order: planning.md L59. Ticking: SKILL.md L51. No limit on the count, one main point per slide: no source in the three skill files, and the claims stay as written. The named defect is fixed: "a thing the reader must come away with" becomes "a claim that the reader must understand after reading the page". "its point" becomes "the slide's point", because "its" could refer to the main point.

**Dropped.** The idiom "come away with" (wording).

**Questions.** none

**Before**

A main point is a checklist item, written `- [ ] <one claim in one sentence>`: a thing the reader must come away with. The checklist holds every point the section must cover, in the order the reader needs them, with no limit on the count. The author ticks each point once the prose covers the point. A slide has one main point, its point.

**After**

A main point is a claim that the reader must understand after reading the page, written as a checklist item: `- [ ] <one claim in one sentence>`. The checklist holds every point the section must cover, in the order the reader needs them, with no limit on the count. The author ticks each point once the prose covers the point. A slide has one main point, which is the slide's point.

<!-- end -->

## U10 | Layout Rules: facts | line 18

**Explanation.** A fact is a short line of data with its source, under the section's `Facts:` list. Each fact backs a main point, the author turns the fact into prose, and a section without facts says so.

**Claims checked.** Terse data with a source and version or date: planning.md L60 and L65. Supports a main point: planning.md L65. Author phrases the fact: planning.md L60. `Facts: none`: template line 21 (U13). The 46-word first sentence is split at the list item, so the format and its example sit in a sentence of their own.

**Dropped.** none

**Questions.** none

**Before**

A fact is a list item under `Facts:`, written as terse data and ending on `[source: <reference, with version or date>]`, such as `` `SameSite=Lax`: the browser sends the cookie on a top-level GET, and withholds it on a cross-site POST [source: MDN, SameSite, read 7 December 2026] ``. A fact supports a main point. The author phrases the fact in the prose. A section with no facts reads `Facts: none`.

**After**

A fact is a list item under `Facts:`. The item holds terse data and ends on `[source: <reference, with version or date>]`, such as `` `SameSite=Lax`: the browser sends the cookie on a top-level GET, and withholds it on a cross-site POST [source: MDN, SameSite, read 7 December 2026] ``. A fact supports a main point. The author phrases the fact in the prose. A section with no facts reads `Facts: none`.

<!-- end -->

## U11 | Layout Rules: word allotments | line 19

**Explanation.** A section the author writes carries no length target, because the ticked checklist tells the author when the section is finished. A section an agent drafts gets a `**Words.**` paragraph with its word allotment, or a word count for a slide.

**Claims checked.** planning.md L63 ("A section the author writes has no length, because the checklist says when the section is done"). SKILL.md L67 (allotment in every section for an agent draft). "A section has no length when the author writes" read as if the section had no length at all, so the rewrite says "no length target" and names the section the author writes. The claim is unchanged.

**Dropped.** none

**Questions.** none

**Before**

A section has no length when the author writes, because the checklist says when the section is done. When an agent drafts, each section also has a `**Words.**` paragraph with the section's word allotment, or a slide's word count.

**After**

A section that the author writes has no length target, because the checklist shows when the section is done. When an agent drafts the page, each section also has a `**Words.**` paragraph with the section's word allotment, or a slide's word count.

<!-- end -->

## U12 | Layout Rules: deleting the skeleton | line 20

**Explanation.** The skeleton's lines are the checklist items, the facts lists and the bold paragraphs. The author removes them once the prose covers every point, and a page that keeps any of them is not finished.

**Claims checked.** Skeleton lines: explain-and-rewrite.md L38 (checklist items, `Facts:` lists, paragraphs opening on `**Point.**`, `**Form.**`, `**Image.**` or `**Words.**`). Deletion: SKILL.md L51 ("Once every point is ticked, the author deletes the skeleton's lines"). Not written: SKILL.md L57. The named defect is fixed: the `and` join of two main clauses is split. "them" becomes "these lines" and "one" becomes "a skeleton line".

**Dropped.** none

**Questions.** none

**Before**

The skeleton's lines are the checklist items, the `Facts:` lists and the bold-labelled paragraphs. The author deletes them once the prose covers every point, and a page that still holds one is not written.

**After**

The skeleton's lines are the checklist items, the `Facts:` lists and the bold-labelled paragraphs. The author deletes these lines once the prose covers every point. A page that still holds a skeleton line is not written.

<!-- end -->

## U13 | Layout Rules: a complete full plan | line 21

**Explanation.** A full plan is complete when the plan's fields are filled, each question points at a section, the scaffold has its title, opening and governing thought, and each section has its point, form, image, at least one main point and its facts. An agent draft also needs a word allotment in every section.

**Claims checked.** Checked by reading: SKILL.md L41. Allotment for an agent draft: SKILL.md L67, planning.md L63. Join: the word allotment repeats U11's fact, as Fact Homes allows. The 50-word sentence is split into the plan's conditions, the scaffold's top, and each section's parts. The conditions are the same set. "has" becomes "must hold" in the second to fourth sentences, because each is a condition of completeness. "its words" becomes "its word allotment", the name U11 gives the paragraph.

**Dropped.** none

**Questions.** none

**Before**

A full plan is complete when every plan field holds a value, every question names a section on the page, and the page scaffold has the title, the opening, the governing thought, and in every section a point, a form, an image or none, at least one main point and facts or `Facts: none`. For an agent draft, every section also has its words.

**After**

A full plan is complete when every plan field holds a value and every question names a section on the page. The page scaffold must also hold the title, the opening and the governing thought. Each section in the scaffold must hold a point, a form, an image or `none`, at least one main point, and facts or `Facts: none`. For an agent draft, every section must also hold its word allotment.

<!-- end -->

## U14 | Layout Rules: a complete line-edit plan | line 22

**Explanation.** A line-edit plan is complete when its fields are filled, each section has a point and an answers line, and every question is answered by some section. Main points, facts, images and word allotments are parts of the full form, and a line-edit plan does not use them.

**Claims checked.** Line-edit form: template lines 77 to 92, SKILL.md L86. Scope changed: "some section's `Answers` names every question" reads as one section naming all questions. The line-edit code block gives each section its own `Answers` line, so the rewrite states that each question appears in at least one section's `Answers` line. See the question. Scope changed: "belong to the full form only" becomes "The full form is the one form that holds", which keeps the restriction to the full form without the examine word `only`. "lengths" becomes "word allotments", the name U11 gives the same thing.

**Dropped.** none

**Questions.** "some section's `Answers` names every question" can mean one section that names all the questions, or each question named by some section. The rewrite takes the second reading, from the line-edit code block. Confirm the second reading.

**Before**

A line-edit plan is complete when every field holds a value, every section has `Point` and `Answers`, and some section's `Answers` names every question. Main points, facts, images and lengths belong to the full form only.

**After**

A line-edit plan is complete when every field holds a value and every section has a `Point` line and an `Answers` line. Each question must also appear in the `Answers` line of at least one section. The full form is the one form that holds main points, facts, images and word allotments.

<!-- end -->

## U15 | Layout Rules: a short-artefact plan | line 23

**Explanation.** A short-artefact plan needs a purpose and at least one point. No completeness check runs on a file for this form, and the skill asks the author for whatever is missing.

**Claims checked.** SKILL.md L94 ("When the purpose or a point is missing, ask the author. No file check runs"). Kept: each sentence states one claim plainly.

**Dropped.** none

**Questions.** none

**Before**

A short-artefact plan holds a `Purpose` and at least one point. No file check runs. The skill asks the author for anything missing.

**After**

A short-artefact plan holds a `Purpose` and at least one point. No file check runs. The skill asks the author for anything missing.

<!-- end -->

## U16 | Line-Edit Form: proposing the plan | line 74

**Explanation.** For a line edit, the skill drafts the plan from the existing page, takes every point from the page, and starts editing after the author agrees the plan.

**Claims checked.** SKILL.md L86 ("propose a line-edit plan in the line-edit form from the page itself, adding no point the page lacks. Edit only after the author agrees the plan"). The named defect is fixed: "adding no point the page lacks" becomes "Every point in the plan is a point that the page already makes". The sentence's three claims become three sentences.

**Dropped.** none

**Questions.** none

**Before**

The skill proposes this plan from the page, adding no point the page lacks, and edits once the author agrees the plan.

**After**

The skill proposes this plan from the page. Every point in the plan is a point that the page already makes. The skill edits the page once the author agrees the plan.

<!-- end -->

## U17 | Worked Full Skeleton: the invented system | line 107

**Explanation.** The example system is made up, and the plan for its page follows.

**Claims checked.** Kept: the sentence states one claim, and "The plan:" introduces the code block.

**Dropped.** none

**Questions.** none

**Before**

The system below is invented. The plan:

**After**

The system below is invented. The plan:

<!-- end -->

## U18 | Worked Full Skeleton: the scaffold label | line 133

**Explanation.** The block that follows is the page scaffold, and the label gives the page file's path.

**Claims checked.** The path matches the plan's `Page` field at template line 111. Kept: the label introduces the code block.

**Dropped.** none

**Questions.** none

**Before**

The page scaffold, `docs/consumer/duplicate-events.md`:

**After**

The page scaffold, `docs/consumer/duplicate-events.md`:

<!-- end -->
