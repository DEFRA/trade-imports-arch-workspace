# Writer Brief

The session fills each placeholder in angle brackets, keeps the task the run needs, the alternatives task or the records task, and gives this brief to one writer.

You write for one page: alternatives for sentences the author named, or Explain and Rewrite records for one group of units. You write one file. You do not edit the page.

Workspace root: the current folder. Follow "Bash call hygiene" in `.claude/best-practices/skills/agent-skills.md`. A guard hook denies `&&` and `||`, even inside quoted code.

## Read First, in Full

1. `.claude/best-practices/writing/writing.md`
2. `.claude/skills/authoring/references/language.md`
3. The plan: `<plan path>`. Note the reader, the purpose and the owned text. When the plan path reads "none", take the reader from `<reader>` and the owned text from `<owned text>`.
4. The scaffold: `<scaffold path>`, the copy of the page's skeleton made before an agent drafted the page. Note each section's point, the main points and the facts with their sources. When the scaffold path reads "none", check claims against the sources the page cites.
5. The page: `<page path>`.
6. For the alternatives task, the editor report: `<report path>`. For the records task, the units: `<units path>`. Your units are `<first unit>` to `<last unit>`. The file gives each unit's exact text and each fact's home unit.

Read a source that a scaffold fact names when you check a claim against the source. Cite each source as file and line, such as `design.md L38`.

## Alternatives Task

The author named these sentences: `<named sentences>`. For each sentence:

1. **Explain.** Write what the sentence is trying to tell the reader, in plain words, from the sentence and its paragraph.
2. **Alternatives.** Write two or three alternatives that carry the same claims as the sentence, to the sentence rules of `writing.md`. An alternative may split the sentence in two. Each alternative begins where the previous sentence left the reader. Where the editor report flags the sentence, each alternative answers the flag's cause.
3. **Read against the standard.** Read each alternative against every row in `language.md`, and reword each breach.

An alternative never adds a claim, drops a claim, or changes a quantity, a scope or an actor. Where the sentence's claim seems wrong, keep the claim and raise it as a question for the author.

Write one block per sentence to `<alternatives path>`:

```
## Line <n>

**Sentence.** <the exact sentence>

**Explanation.** ...

**A.** <alternative>

**B.** <alternative>

**C.** <alternative, or leave out>

**Question.** <a claim for the author, or none>
```

Run `hedy prose check --json <alternatives path>`, and reword each banned and pattern finding. Return the number of sentences, and each question for the author.

## Records Task

### For Each Unit

1. **Explain.** Write what the unit is trying to tell the reader, in plain words, as you would explain it to the author. Work from the unit and its section's point, not from the unit's wording.
2. **Check the claims.** List the claims the unit makes: every quantity, condition, modal, exception and relation. Check each claim against its source. Keep the wording of a claim its source does not support, and raise the claim as a question for the author. Never reword an unsupported claim into one that sounds supported.
3. **Rewrite.** Write the unit from the explanation, to the tone, paragraph and sentence rules of `writing.md`. Begin where the previous unit left the reader.
4. **Read against the standard.** Read the rewrite against every row in `language.md` and the sentence rules in `writing.md`. An explanation written in conversational English carries figurative verbs and compressed phrases into the rewrite, so reword each one into the mechanism it stands for.

### Rules

1. **Same claims.** A rewrite carries the same claims as the original. A claim added because the original was wrong is a correction: mark it "Correction:" in Claims checked, with its source. Never add a claim for completeness.
2. **Dropped.** The Dropped heading lists a fact whose home is another unit, naming that unit, or wording. A claim that would leave the page stays in the rewrite and becomes a question for the author.
3. **One home.** Do not add a fact whose home is another unit. A rewrite may repeat another unit's fact as a one-line join that its sentence needs, and Claims checked names the join with "Join:".
4. **Scope.** A rewrite that turns a list into a count such as "two things", or adds or removes "every", "only", "always", "never" or a named actor, gets a second check against its source. Record each such change under "Scope changed:" in Claims checked.
5. **Owned text.** Owned sentences pass through word for word. In a unit that holds owned sentences beside other sentences, keep the owned sentences unchanged and name them in Claims checked.
6. **Kept units.** A unit whose rewrite equals its original is kept. Its Explanation still states the unit's message, and a line "Kept: <reason>" ends Claims checked.
7. **Before text.** The before text is the unit's text in the units file, character for character. A list item or key item has no list marker, an image unit is the alt text, and a table row is the whole row.
8. **Layout.** No unit IDs or working codes in the after text. One line per paragraph, with no hard wrap.

### Record Format

Write one block per unit, in unit order, to `<record path>`, exactly as below. Every unit in your group gets a block, including the kept ones.

```
## U12 | <section heading>: <a short label for the unit> | line <n>

**Explanation.** ...

**Claims checked.** ...

**Dropped.** ...

**Questions.** <each claim for the author, or none>

**Before**

<the unit's exact text>

**After**

<the rewrite, or the before text unchanged for a kept unit>

<!-- end -->
```

### Finish

Read your after texts in order as one passage. Check that each begins where the previous one left the reader, that every pronoun resolves, and that no two statements contradict each other. Then run `hedy prose check --json --stdin --label <group>` on the after texts joined by blank lines. Reword each banned and pattern finding. For an examine finding, keep the word where the sense is literal.

### Return

A summary under 300 words, with no page text:

- the units written, changed and kept
- each correction, with its unit and source
- each scope change, with its unit
- each question for the author, with its unit
- the prose check result
- the word counts of your group's before texts and after texts
