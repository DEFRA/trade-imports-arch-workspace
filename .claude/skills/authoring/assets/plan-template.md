# Plan Template

The skeleton of a new document is divided between two files. Each part of the skeleton is written in exactly one of the files. The page file holds what becomes the page: the title, the opening, the governing thought, and each section's heading, point, checklist of main points and facts. The plan holds the rest: the reader, the purpose, the detail rule, the exclusions, the background files, the owned text, the questions and the open items. The planning conversation in [planning.md](../references/planning.md) produces both files. An author may also write both files by hand. The author writes the prose in place, in the page file.

The full form serves a new document or slide deck, the line-edit form an existing page, and the short-artefact form a pull request body, ticket or commit message. Both files keep the labels and headings below exactly. The completeness rules below are checked by reading.

## Layout Rules

- The plan's line 1 names the form: `Form: full`, `Form: line edit` or `Form: short artefact`.
- A plan field is one line: `Label: value`.
- A question is a list item `- Q<n>: <question> Section: <heading>`, numbered from 1. Each question is one that a section's point raises in the reader. `Section:` gives the heading of the page section that answers the question.
- An open item is `- Open: <point>`, followed by an indented `Answer: <answer>` or `Answer: [pending]`.
- `Detail` names both rungs and the test a detail passes to descend.
- In `Excludes`, `Background` and `Owned text`, `none` counts as a value.
- In the page scaffold, the opening and the governing thought are checklist items under the title, each labelled `Opening:` or `Governing thought:`.
- A section starts with a level-2 heading whose text is the heading the page will use. Under the heading come the `**Point.**`, `**Form.**` and `**Image.**` paragraphs, then the main points, then the facts.
- A main point is a claim that the reader must understand after reading the page, written as a checklist item: `- [ ] <one claim in one sentence>`. The checklist holds every point the section must cover, in the order the reader needs them, with no limit on the count. The author ticks each point once the prose covers the point. A slide has one main point, which is the slide's point.
- A fact is a list item under `Facts:`, written as terse data and ending on `[source: <reference, with version or date>]`, such as `` `SameSite=Lax`: the browser sends the cookie on a top-level GET, and withholds it on a cross-site POST [source: MDN, SameSite, read 7 December 2026] ``. A fact supports a main point. The author phrases the fact in the prose. A section with no facts reads `Facts: none`.
- A section that the author writes has no length target, because the checklist shows when the section is done. When an agent drafts the page, each section also has a `**Words.**` paragraph with the section's word allotment, or a slide's word count.
- The skeleton's lines are the checklist items, the `Facts:` lists and the bold-labelled paragraphs. The author deletes these lines once the prose covers every point. A page that still holds a skeleton line is not written.
- A full plan is complete when every plan field holds a value, every question names a section on the page, and the page scaffold has the title, the opening, the governing thought, and in every section a point, a form, an image or none, at least one main point and facts or `Facts: none`. For an agent draft, every section also has its words.
- A line-edit plan is complete when every field holds a value, every section has `Point` and `Answers`, and some section's `Answers` names every question. Main points, facts, images and lengths belong to the full form only.
- A short-artefact plan holds a `Purpose` and at least one point. No file check runs. The skill asks the author for anything missing.

## Full Form

The plan:

```
Form: full
Page: <path of the page file, which holds the scaffold>
Reader: <role, what the reader knows, what needs introducing>
Purpose: <what the reader can do after reading>
Document type: <such as explanation, how-to, decision record or slide deck>
Detail: <the highest rung, the lowest rung, and the test a detail passes to descend>
Excludes: <what the document leaves out, or none>
Background: <the files the reader already knows, which the cold reader reads first, or none>
Owned text: <the sentences the author owns word for word, or none>

## Questions
- Q1: <the question a section's point raises in the reader> Section: <heading>

## Open Items
- Open: <a point the material leaves undecided>
  Answer: <the author's answer, or [pending]>
```

The page scaffold:

```
# <document title>

- [ ] Opening: <the situation the reader accepts>
- [ ] Opening: <the complication that raises the reader's question>
- [ ] Governing thought: <the one claim the sections support>

## <heading>

**Point.** <the one sentence the section establishes>

**Form.** <prose, numbered list, bullets, table or diagram>

**Image.** <what the image shows and why the reader needs the image, or none>

- [ ] <one claim the reader must come away with>

Facts:

- <terse data that supports a main point> [source: <reference>]
```

## Line-Edit Form

The skill proposes this plan from the page. Every point in the plan is a point that the page already makes. The skill edits the page once the author agrees the plan.

```
Form: line edit
Page: <path of the page>
Reader: <role, what the reader knows>
Purpose: <what the reader can do after reading>
Document type: <the page's type>

## Questions
- Q1: <a question the page answers>

## Section: <the page's heading>
Point: <the section's point, taken from the page>
Answers: Q1

## Open Items
- Open: <a question the edit raises>
  Answer: <the author's answer, or [pending]>
```

## Short-Artefact Form

```
Form: short artefact
Artefact: <pull request body, ticket or commit message>
Purpose: <what its reader must know or do>
Points:
- <one point the artefact makes>
```

## Worked Full Skeleton

The system below is invented. The plan:

```
Form: full
Page: docs/consumer/duplicate-events.md
Reader: An engineer who will change the consumer and knows message queues and SQL transactions, and not the consumer's handler.
Purpose: The reader can explain why a redelivered event does not repeat its work, and judge whether a proposed change breaks that property.
Document type: explanation
Detail: The highest rung is each section's property. The lowest rung is one order event delivered twice, with names as the code writes them. A setting appears where changing the setting breaks the property, and nowhere else.
Excludes: The broker's configuration beyond the redelivery timeout. The business rules that apply an order.
Background: docs/messaging/README.md, which describes the broker and the event envelope for every consumer.
Owned text: The governing thought, word for word.

## Questions
- Q1: When does the broker deliver one event twice? Section: Redelivery
- Q2: How does the consumer recognise a duplicate? Section: Duplicate Check
- Q3: What happens when the database is unavailable? Section: Failure Cases
- Q4: Which changes would let a duplicate repeat its work? Section: Rules for Changes

## Open Items
- Open: the retention period for stored event IDs
  Answer: 14 days (author, 3 November 2026)
- Open: the attempt limit before a failing event is parked
  Answer: [pending]
```

The page scaffold, `docs/consumer/duplicate-events.md`:

```
# Duplicate Event Handling in the Order Consumer

- [ ] Opening: The broker delivers every event at least once.
- [ ] Opening: A redelivered event repeats its work unless the consumer recognises the event.
- [ ] Governing thought: The consumer records each event ID in the same transaction as the event's result, so a redelivered event is acknowledged without repeating the work.

## Redelivery

**Point.** The broker delivers every event at least once, and again after 30 seconds without an acknowledgement.

**Form.** prose

**Image.** A timeline of one order event delivered twice across the broker, consumer and database, because the reader needs to see the overlap.

- [ ] The broker guarantees delivery at least once, not exactly once.
- [ ] The broker redelivers an event that the consumer has not acknowledged within the timeout.
- [ ] A redelivery carries the same event ID as the first delivery.
- [ ] A commit slower than the timeout lets two deliveries of one event run at once.
- [ ] The consumer therefore cannot treat a delivery as proof that the event is new.

Facts:

- `visibilityTimeout`: 30 seconds [source: config/queue.yaml]
- A commit slower than the timeout overlaps the redelivery [source: design review record, 12 March 2026]

## Duplicate Check

**Point.** The consumer stores the event ID and the result in one transaction, and acknowledges a duplicate without processing the duplicate.

**Form.** numbered list

**Image.** none

- [ ] The consumer handles each event in five steps, in one database transaction.
- [ ] The insert of the event ID comes before the result is applied.
- [ ] A unique key on the event ID makes the second insert fail.
- [ ] On that failure, the handler acknowledges the event without applying the result.
- [ ] Two deliveries running at once cannot both commit, because the unique key serialises them.

Facts:

- Steps: begin, insert the ID, apply the result, commit, acknowledge [source: src/consumer/handler.ts, handle()]
- `processed_events.event_id` is unique: a duplicate insert fails, and the handler acknowledges without applying [source: migrations/004_processed_events.sql]

## Failure Cases

**Point.** Every failure leaves the event unacknowledged, so the broker redelivers the event.

**Form.** table

**Image.** none

- [ ] A failed transaction leaves no acknowledgement, so the broker redelivers the event.
- [ ] A database outage delays events but does not lose them.
- [ ] A malformed event fails on every delivery.
- [ ] The attempt limit parks a malformed event.
- [ ] An operator must act on a parked event.

Facts:

- Database unavailable: the transaction fails, no acknowledgement [source: src/consumer/handler.ts, error branch]
- Malformed event: fails every delivery until the attempt limit parks the event [source: src/consumer/handler.ts, parse()]

## Rules for Changes

**Point.** A change keeps the insert and the result in one transaction, and acknowledges after the commit.

**Form.** bullets

**Image.** none

- [ ] One transaction holds the insert and the result.
- [ ] The acknowledgement follows the commit.
- [ ] An acknowledgement before the commit loses the event on a crash.

Facts:

- Transaction and acknowledgement order [source: src/consumer/handler.ts, handle()]
- Loss on a crash after an early acknowledgement [source: design review record, 12 March 2026]
```
