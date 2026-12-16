# Planning Workflow

The planning workflow turns the material an author points at into a skeleton that the author agrees. The author talks about the page. You restate to the author what you heard. You write the skeleton in the full form of [plan-template.md](../assets/plan-template.md), in two files. The page scaffold holds what becomes the page: the title, the opening, the governing thought and the sections. The plan holds the rest. The author writes the prose in place in the page file, so the scaffold must hold everything from the material that the author needs while writing.

Planning has three exchanges with the author. The opening questions come first. Then you propose the whole skeleton, with every open point in one batch of question prompts. Last, the author edits the two files. You then check the skeleton. Each prompt follows the question form that `SKILL.md` sets. Each option shows a preview sentence of the plan or the page under that option. The recommended option comes first.

## Role Limits

In planning, you read and organise the material. You do not check facts, produce new findings from the data, write the document's prose or draw images. A preview sentence shows the effect of a choice and is never draft text for the page. An image is described in the page scaffold and drawn when the page is written. Where the material is silent on a point, contradicts itself or rests on a record not yet agreed, the point becomes an open item for the author. You never fill the gap yourself. The author chooses the material and owns every judgement about content, including whether a claim is true.

## Source Material

Read every file, record and page the author points at before you ask the author anything. Note each source's stated status: agreed, accepted, proposed, draft or code. Reading first shows you what the author did not mention, such as a second reader. Do not read anything the author did not point at.

## Opening Questions

Ask the three questions with the question tool, one question per page. Each page offers two or three suggested answers drawn from the material, each with a preview sentence, and the author can answer in their own words through Other:

1. The reader, and the reader's next action after reading.
2. The things that matter most. The question text says that the author can write a paragraph of their own in Other, with no limit on the number of things.
3. The depth of the page: how far into the mechanism, the configuration or a worked case the page goes.

Never ask the author for one sentence or for a short list of points, because authors find both hard to give. You distil the governing thought and the points from the author's paragraph and the material.

## Plan Fields and Opening

Write the plan's fields and the scaffold's opening from the answers and the material. A suggested answer the author chose counts as your wording. Text the author wrote in Other is the author's own words. The opening and the governing thought go at the top of the page scaffold, as checklist items under the title. The other fields go in the plan.

- **Reader.** The role, what the reader knows and the terms the reader does not know.
- **Purpose.** The actions the reader can take after reading, such as stating a duty or judging a trade-off. Write the purpose as outcomes. A purpose that lists the page's content, such as "a complete overview", does not give the writer a reason to leave anything out.
- **Opening.** The situation the reader accepts, then the complication that raises the reader's question, in the author's own phrasing where the author wrote some.
- **Governing thought.** The one claim every section supports. When the author wrote words of their own, the governing thought is those words, lightly joined into one sentence. A governing thought that follows the components produces a tour. A governing thought that serves one reader can leave another reader without what that reader needs.
- **Detail.** The highest rung, usually the claim each section makes. The lowest rung, usually one concrete instance per section, with the names a reader meets in the system, written as the system writes them, such as `eventId`. The test a detail passes to descend: a configuration value, such as an interval, a count or a limit, appears where the value changes the reader's conclusion. A page held on one rung either hides the mechanism or reads as a service manual, so the rule always names two rungs.
- **Excludes.** Each exclusion named, such as configuration, processing beyond a boundary or superseded positions.
- **Background.** The files the page's real reader already knows, such as a foundations page for a set of design pages. The cold reader reads those files before reading the page, in place of a glossary. Leave out any file that defines the page's own terms, because a reader given those definitions cannot find a term that the page uses before the page defines the term.
- **Owned text.** The sentences the author wrote or settled word for word, or none.

## Points and Questions

The governing thought raises one question in the reader. The section points answer that question. You derive the points from the author's paragraph and the material. Each point raises a question in the reader, which the point's section answers. Derive each question from its point and test the question against the reader. When this reader would not ask the question, the point does not serve anyone, so the point goes into the batch. Leave out a question that the author brought when the question does not match any point. Never ask the author to list the points or the questions.

## Four Checks

Run each check on the points before writing the sections:

1. **One category per level.** The points at one level belong to one category, such as properties the design keeps or stages of a process. A point of another category moves to another level or into another point's section.
2. **Gaps in both directions.** Every point has material behind the point. Every duty, claim or concern in the author's paragraph and the material maps to a point or to the exclusions. A check run only from the points to the material misses a duty that is absent from every point.
3. **Terms before use.** A term that two sections use is introduced in or before the first of those sections.
4. **Consequence if false.** Name the source each point rests on. Put a point that rests on a proposed or draft record, or on no record, into the batch. The point's prompt asks the author for the conclusion that the reader would get wrong if the point were false.

A check's result changes the points or becomes an open item. Never resolve a check's result by adding a fact the material lacks.

## Section Parts

Each section of the page scaffold holds:

- **Heading.** The heading the page will use. Write the heading to "Headings and labels" in [writing.md](../../../best-practices/writing/writing.md): the shortest plain noun label for the topic, such as "Consumer Contract", "INS Domain Boundaries" or "Limitations", with no articles, no -ing forms and no qualifiers such as "Known".
- **Point.** The one sentence the section establishes.
- **Main points.** A checklist of every point that the section must cover. The items follow the order in which the reader needs the points. Each item opens on `- [ ]` and holds one claim in one sentence. The author writes from the checklist, so the page can miss a point that the checklist leaves out. List a term's definition, the cause behind a claim, the limit on a rule, the consequence for the reader and the trade-off the reader must weigh. A main point states what the author means. The author decides the main point's wording on the page.
- **Facts.** The material behind the main points, as terse data with a source: a value, a name, a rule or a short quotation, such as `` `SameSite=Lax`: sent on a top-level GET, withheld on a cross-site POST ``. A fact is never a finished sentence, so the author phrases each fact in the prose.
- **Form.** Chosen by the type of information, to "Choosing a form" in writing.md: prose for a concept or causal explanation, a numbered list for ordered steps, a table for facts compared across the same fields, and a diagram for a structure or sequence.
- **Image.** The image's content and the reader's need for the image, or none. Rank the images by the gain each gives the reader, and propose fewer images rather than more.
- **Words.** A word allotment for the section, set only when the author asks an agent to draft. The allotments add up to the page's length. The longest section is the one the reader most needs. A section that the author writes has no length, because the checklist says when the section is done.

Select the facts against each main point, so that each fact serves one main point. A main point with no material behind it becomes an open item, because a gap found after writing costs a rewrite. Each fact ends on its source with the version or date. Where a source is not agreed, the fact records the status in words, such as "stated as proposed".

Write every field in plain sentences, one claim each, because the page is written from the skeleton. Choose the document type to "Document Types" in writing.md.

## Question Batch

Write the plan as `plan.md` beside the material, unless the author names another path. Write the page scaffold to the page path the author names, or to `<page slug>.md` beside the plan, and record the path in the plan's `Page` field. Then put every open point to the author in one batch of question prompts:

- A gap in the material, a contradiction between sources, or a point that rests on a proposed record.
- A reader whom the material names but the author did not.
- The governing thought, when the material supports more than one, with two or three options.
- The grouping of the sections, when more than one grouping fits, such as by property, by party or by the path an event takes. Each option's preview is the heading and point of one section under that grouping, with the consequence. A grouping by party splits each property across several sections. A grouping by path reads as a tour.

Record each answer in the file that holds the changed part. A changed point, main point or fact goes in the page scaffold. A changed field goes in the plan. An item that the author settles goes in the plan's Open Items with the answer. An item that needs further analysis stays `[pending]`. The item names the section that depends on the answer.

## Agreement

The author edits both files directly: the headings, points, main points and facts in the page scaffold, and the fields in the plan. Read both edited files against the completeness rules in plan-template.md, and report each failure to the author. Planning ends when the author agrees the skeleton and the skeleton passes its check.

## Skeleton Changes

Writing may reopen the skeleton, because writers revise their goals while writing. A section's point sits beside the section's prose, so an author who changes the point while writing edits the `**Point.**` line in the same file. A change to the reader or the purpose goes in the plan, so the cold reader reads the page as the right reader. When the optional drafting agent returns a point the facts do not support, or a section that does not hold together, take the question back to the author. Change the scaffold copy or the plan, check the skeleton again and restart the drafting from the changed skeleton. Never patch the draft in place of the skeleton.

## Slide Decks

A slide deck follows the same planning conversation. Each slide is one section, so the skeleton has one section per slide. Each slide makes one point, which is also the slide's one main point. The plan's `Document type` reads `slide deck`. The length of a slide is the slide's word count, whoever writes the slide. Agree each slide's point before you propose the slide's image, so that a choice between drawings never changes the point. A deck shows the intended design at release, following "Slides and explainers" in writing.md.
