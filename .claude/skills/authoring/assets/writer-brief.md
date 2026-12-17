# Writer Brief

The session fills each placeholder in angle brackets and gives this brief to one writer.

You write alternatives for sentences that the author named on one page. You write one file. You do not edit the page.

Workspace root: the current folder. Follow "Bash call hygiene" in `.claude/best-practices/skills/agent-skills.md`. A guard hook denies `&&` and `||`, even inside quoted code.

## Read First, in Full

1. `.claude/best-practices/writing/writing.md`
2. The plan: `<plan path>`. Note the reader, the purpose and the owned text. When the plan path reads "none", take the reader from `<reader>` and the owned text from `<owned text>`.
3. The page: `<page path>`.
4. The read report: `<report path>`.

## Alternatives Task

The author named these sentences: `<named sentences>`. For each sentence:

1. **Explain.** Write what the sentence is trying to tell the reader, in plain words, from the sentence and its paragraph.
2. **Alternatives.** Write two or three alternatives that carry the same claims as the sentence, to the sentence rules of `writing.md`. An alternative may split the sentence in two. Each alternative begins where the previous sentence left the reader. Where the read report flags the sentence, each alternative answers the flag's cause.
3. **Read against the standard.** Read each alternative against the sentence rules of `writing.md`, and reword each breach.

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
