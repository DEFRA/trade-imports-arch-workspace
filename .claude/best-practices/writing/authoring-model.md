# Authoring Model

- [ ] Opening: an AI can draft a technical page from a plan.
- [ ] Opening: the drafts read as plan items joined into sentences, and an AI reader prefers them, so the time saved on writing goes into rewriting.
- [ ] Governing thought: the author writes the page, and the AI plans the page with the author and reads the page as its first reader.

## Roles

**Point.** The author writes every sentence, and the AI asks, proposes, draws and reports.

**Form.** prose

**Image.** none

- [ ] The author owns every judgement about content: what the page claims, what the page leaves out, and whether each claim is true.
- [ ] The AI works in three roles: thought partner at the brief, structural adviser at the skeleton, and first reader at the read.
- [ ] The AI draws figures and tables from sourced facts, because a figure built from sourced facts can be checked and a paragraph cannot.
- [ ] The AI writes prose in two cases: alternatives for a sentence the author names, and short artefacts such as a commit message.
- [ ] `hedy` runs every check that must give the same answer twice.
- [ ] Nothing on the page changes without the author's decision.

Facts:

- Rieseberg's roles for a model: thought partner, structural adviser, editor in a fresh session [source: Felix Rieseberg, "The slop machine is a great editor", felixrieseberg.com, read 7 December 2026]
- The skill never writes or changes the prose of a page [source: `.claude/skills/authoring/SKILL.md`, opening paragraph, 16 December 2026]
- Alternatives: two or three per named sentence, same claims [source: `assets/writer-brief.md`, Alternatives Task]

## Evidence

**Point.** The team's own runs show that an AI changes claims when it rewrites, and that an AI reader prefers AI prose.

**Form.** prose, with one table of the run results

**Image.** none

- [ ] Drafting is where a writer works out what they think, and a model draft skips that work.
- [ ] A third to a half of the rewrites in the October runs changed a claim.
- [ ] A reader on the writer's own model picked the rewrite almost every time, and a reader on another model did the same.
- [ ] Two identical review runs agreed on 62% of their fixes, so one AI judgement of clarity is not repeatable.
- [ ] The author's own edits to AI pages were mostly claims, cuts and voice, which are the things only the author holds.

Facts:

- "A third to a half of reviewer rewrites change a claim" [source: `analysis/editorial-efficiency/experiments/results.md`, Quality Findings 4, 15 October 2026; the folder is not in version control, so the page states the figure and does not link the file]
- Two identical runs share 62% of their fixes on three pages [source: the same file, Noise Band]
- Reader picked the rewrite in 53 of 57 pairs over three runs, and reported a substance difference in 19 [source: `verdicts.json` of the three rewrite runs, December 2026; stated as counted on 16 December 2026]
- Author's Confluence edits, about 56 coded: claim 18, voice 15, cut 13, term 6, structure 4 [source: docs repo commits `9e11eaa`, `d444dd0`, `681d831`, `5d5a702`; a hand count, and `5d5a702` was counted in part]

## Flow

**Point.** A page goes through five steps, and the reader's questions run through all five.

**Form.** a diagram, with prose beside it and a numbered key under the image

**Image.** The five steps in order, with the author, the AI and `hedy` shown against the steps each one leads, because the reader needs to see at a glance which steps are theirs.

- [ ] Brief: the author talks the page through, and the AI plays it back. The author agrees the reader, the purpose, the governing thought and the questions the reader brings.
- [ ] Skeleton: the AI proposes each section's heading, point, main points and facts with their sources and standing, and draws the figures.
- [ ] Draft: the author writes the prose in the page file.
- [ ] Read: a cold reader on a fresh agent answers the questions from the headings and opening sentences, then from the whole page, and flags what it could not follow.
- [ ] Gate: `hedy prose check` and `hedy diagram check` run before the page is published.
- [ ] The read report puts the questions the page did not answer first.
- [ ] The author revises, and asks for a reread or for alternatives as the author sees fit.
- [ ] Edits made on Confluence come back into the page file, and the gate runs again.

Facts:

- The five steps and what each produces [source: `SKILL.md`, Brief to Gate]
- Four opening questions: the reader, what matters most, the depth, the standing of the main claims [source: `references/planning.md`, Opening Questions]
- Skim test and question test, in that order [source: `references/reading.md`, Step 2]
- Run folder: `edit-<page slug>/` beside the plan, with `baseline.md`, `questions.md`, `skim.md`, `findings.json`, `report.md` [source: `reading.md`, Run Folder]

## Limits

**Point.** The AI checks how the page reads, and the author remains responsible for whether the page is right.

**Form.** bullets

**Image.** none

- [ ] The AI does not check facts at any step.
- [ ] The cold reader reports its answers and does not judge whether an answer is true.
- [ ] A clean gate proves that the listed words and six patterns are absent and that each diagram parses, and nothing more.
- [ ] The skeleton holds what the material holds, so a gap in the material is a gap in the skeleton unless the author fills the gap.
- [ ] The model costs the author's time, because the author writes the page.

Facts:

- "Do not judge whether an answer is true." [source: `assets/reader-brief.md`, Question Test]
- "A clean gate proves nothing more." [source: `SKILL.md`, Gate]
- Planning never fills a gap it finds; the gap becomes an open item [source: `planning.md`, Role Limits]

## File Map

**Point.** Each file serves one step, so the reader can go from a step to its rule.

**Form.** table

**Image.** none

- [ ] `writing.md` is the standard, and `writing-on-a-page.md` is the copy an author reads before writing.
- [ ] `language.md` is the list `hedy prose check` applies, and nobody reads the list in full.
- [ ] `planning.md` and `plan-template.md` serve the brief and the skeleton.
- [ ] `reading.md`, `reader-brief.md` and `writer-brief.md` serve the read and the alternatives.
- [ ] `SKILL.md` routes each request and holds the gate and the short artefacts.

Facts:

- Paths: `.claude/best-practices/writing/` for the standard and this page; `.claude/skills/authoring/` for the skill, with `references/` and `assets/` [source: the workspace tree, 16 December 2026]
- `hedy prose check` reads `language.md` from a fixed path [source: `hedy/src/commands/prose/language-file.js`, line 5]
