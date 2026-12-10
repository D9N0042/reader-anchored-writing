# Dry run on the two original failures

**Method.** The diagnostic procedure in `SKILL.md` was applied by hand to the two texts that prompted the skill, and the result was compared with the corrections their reader actually made. The skill's author ran it in the same session the skill was written in; no fresh session was used. The result shows whether the rules cover these failures. It does not show that Claude applies them unprompted.

## Case 1: question list for a game mod's author

**The text.** Six numbered items, each opening with "Location: <file>, line <n>", then "Observation" and "Question". The topics were code-level: where a class comes from, whether a scoring hook installs, the scope of a toggle command, keyword matching, the scope of a cancellation routine, the Python version in a log.

**The reader's corrections.**
1. The text assumed the reader would know which file a line belongs to and what a file does from its name. Fragmented bullets force the reader to rebuild the logic.
2. The rewrite still followed a structure Claude had built from the code. The author's own mental model was already written down in the release notes and command manual, so the questions should follow those.

**What the procedure flags.**
- **Step 2 (find the reader's framework)** points to the release notes and manual, which is correction 2. A structure invented from reading the code is explicitly excluded.
- **Satellite test:** with files and line numbers removed, what remains are code-level topic labels that match no chapter of the release notes. The spine is wrong.
- **Topic-position test:** every item opens with a file location the author does not have in mind.
- **Background check:** names of internal classes and attributes appear without saying what they are or do. This is correction 1.

**Result:** both corrections anticipated.

## Case 2: literature plan for a critical book review

**The text.** A plan listing sources for each section of a critique, one line per source.

**The reader's eight inline comments, and whether the procedure flags each one:**

| Draft line (paraphrased) | Reader's comment | Flagged by |
|---|---|---|
| Her adaptation yields five dimensions of religiosity | "What are the five dimensions? Don't say half of it." | Label expansion (set without members) |
| They turn to everyday religiosity outside organised settings | "What is it?" | Label expansion (abstraction without instance) |
| Researchers should watch the movement between the two uses of the category | "Why?" | Why / how / so-what (cause missing) |
| Folk belief is often not counted as "religion" | "So? What do they advise?" | Why / how / so-what (result missing) |
| Some second-generation believers seek a "pure" religion stripped of culture | "How?" | Why / how / so-what (means missing) |
| Religion is a field of practical reasoning for believers | "What else? This is like saying a tomato is a vegetable." | Label expansion (abstraction without argument) |
| Study A: the religiosity gap closes slowly because of origin and blocked acculturation | Check whether the study's religiosity concept is the one the critique attacks before calling it relevant | Not flagged by the first draft; relevance check added |
| Study B: religiosity rises among migrants and falls among natives | Same as above | Not flagged by the first draft; relevance check added |

**Result:** six of eight anticipated by the first draft. The two relevance comments led to the added check ("Relevance by the reader's criteria" in `SKILL.md`). It prompts Claude to compare a study's concept with the reader's point, but making that judgement correctly still requires understanding the reader's argument.

An earlier draft of the same plan had used in-book evidence and method critiques as support for a critique that was about the book's paradigm. That is the same kind of relevance failure, and it is only partly covered.
