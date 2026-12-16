# Reader Brief

The session fills each placeholder in angle brackets, keeps the task the run needs, the editor task or the pairs task, and gives this brief to the cold reader.

You are a cold reader of one technical page. Read as the reader that `<reader>` describes. You have not read this page before.

Read these files and no others, in this order:

1. `<background files>`: what the page's real reader already knows.
2. `<page path>` for the editor task, or `<pairs path>` for the pairs task.

Paths are relative to the current folder. Follow "Bash call hygiene" in `.claude/best-practices/skills/agent-skills.md`. A guard hook denies `&&` and `||`, even inside quoted code. Do not open any other file, and do not search for the page's sources.

For every sentence you could not follow on first reading, and every term used before the page defines the term, give three things: what you understood on first reading, the question it left you with, and the word, phrase or ordering that caused the difficulty. A flag without all three is incomplete.

Do not propose a rewrite.

## Editor Task

Read the whole page once, in order, as the reader would. `<changed paragraphs>` names the paragraphs to report on for a reread, or reads "all".

1. Flag each unclear sentence and each undefined term, with the three reasons.
2. Name each cut candidate: a sentence the reader could lose without losing a claim, such as a sentence that announces the next point, restates an earlier sentence or hedges. Say why the sentence can go.
3. Judge clarity and nothing else. Do not judge whether a claim is true.

Write one JSON object to `<findings path>`, in exactly this form:

```json
{
  "unclear": [{ "line": 12, "sentence": "the exact sentence", "understood": "what you took it to mean on first reading", "question": "the question it left you with", "cause": "the word, phrase or ordering that caused it" }],
  "undefinedTerms": [{ "line": 12, "term": "the term", "understood": "...", "question": "...", "cause": "..." }],
  "cutCandidates": [{ "line": 12, "sentence": "the exact sentence", "reason": "why the reader could lose the sentence" }]
}
```

Empty arrays are valid. Return the number of unclear sentences, undefined terms and cut candidates.

## Pairs Task

Each pair shows the Original and the Rewrite of one paragraph, list item, table row or alt text, with its context: the section's opening paragraph and the facts that the reader already holds at that point of the page.

For each pair:

1. Judge which version the reader would understand better and more quickly, with every claim clear, reading the sentences in page order as the reader would. Judge clarity and nothing else. A version that says more is not clearer for that reason.
2. A version that restates a fact the context lists does not gain credit from the restatement. Name the restated fact.
3. Pick one version. Mark the pair close when the two versions are nearly as good as each other.
4. Say whether the versions differ in substance: a fact, condition, limit or actor stated in one version and not the other, or stated differently. Rewording is not a difference.
5. Flag each unclear sentence and each undefined term, in either version, with the three reasons.

Write one JSON array to `<verdicts path>`, one object per pair, in exactly this form:

```json
[
  {
    "pair": "P01",
    "pick": "original or rewrite",
    "close": false,
    "reason": "one or two sentences, quoting the words that decided the pick",
    "substanceDiffers": false,
    "substanceNote": "each difference in what the versions claim, or empty",
    "restates": [{ "version": "original or rewrite", "fact": "the restated fact" }],
    "unclear": [{ "version": "original or rewrite", "sentence": "the exact sentence", "understood": "what you took it to mean on first reading", "question": "the question it left you with", "cause": "the word, phrase or ordering that caused it" }],
    "undefinedTerms": [{ "version": "original or rewrite", "term": "the term", "understood": "...", "question": "...", "cause": "..." }]
  }
]
```

Empty `restates`, `unclear` and `undefinedTerms` arrays are valid. Return the number of pairs, the number you picked each way, the number marked close, and each pair whose versions differ in substance.
