# Full mode

Full mode uses the shared steps in `SKILL.md` (find the framework, select, write) and adds checks that leave a record, so that no sentence is skipped. The order matters: a text with the wrong spine cannot be repaired one sentence at a time, so structure is settled first and sentences are checked afterwards.

Work in a temporary folder, not in the user's project. The record is for Claude; do not show it unless the user asks. Below, `<skill>` is this skill's base directory.

The checks apply only to Claude's own text. They are not for judging something the user wrote.

## 1. Settle the framework

Follow step A in `SKILL.md`, then write the reader's questions down as a short numbered list (Q1, Q2, ...). Later steps refer to these numbers. If you cannot tell what the reader wants to know, ask before going on.

**After a failed quick rewrite:** the likely cause is that Claude misread what the reader wanted, and polishing will not fix that. Set the quick version aside, ask the reader what they want to know, and start again from the original text.

## 2. Select

Save the original text as `original.md` and list its sentences:

```bash
python3 <skill>/scripts/sentences.py list original.md
```

Each sentence is printed with an id. Write one line per id to `select.txt`, saying whether it stays and why:

```
3f2c1 | keep | Q1
a90e4 | drop | history of how it was found; does not change the answer to Q1
```

Then confirm that none was missed:

```bash
python3 <skill>/scripts/sentences.py check original.md select.txt --pass select
```

Apply step B in `SKILL.md`. Look out for the work trace in its less obvious forms: which options were considered and abandoned, how sources were chosen, what Claude did first. These usually go.

When there is no original because the text is being written for the first time, skip the script and select among the points you intend to make.

## 3. Draft

Plan before writing: one line per paragraph, giving the question it answers and the answer. Read only those lines, in order. Each should follow from the one before, and the last should settle what the first opened. Fix the plan until they do, then write `draft.md`.

## 4. Check each sentence

List the draft's sentences with the same `list` command. Read each one together with the sentence before it, and write one line per id to `sentences.txt` with four answers:

```
id | question | link | unclear | facts
8bc07 | Q1 | start | - | same
04e9d | Q1 | result | "the mismatch" | same
```

Only mark problems at this stage. Do not rewrite yet: many faults belong to two or three sentences together, and sentences fixed one at a time read badly when joined.

- **question:** which of the reader's questions this sentence serves, or `none`.
- **link:** how it relates to the sentence before it. Use one of `start`, `cause`, `result`, `contrast`, `condition`, `example`, `detail`, `background`, `sequence`, `restatement`, `none`; use `n/a` for headings, code, tables and the items of a list that is only meant to be scanned. A list that carries reasoning gets `none`.
  - *Topic-position test:* the sentence should open from something the reader already has. If it opens on a new term, the link is usually `none`.
  - *Connective test:* try "because", "so", "but", "for example", "which means" between the two. If none fits, or you cannot tell which fits, the link is `none`.
  - `restatement` means it repeats what was just said, and is flagged as something to cut.
- **unclear:** anything the reader cannot unpack, or `-`.
  - *Label expansion:* a summarising phrase must give its content: the members of the set, an instance of the abstraction, the parts of the whole, the steps of the process, the attributes of the object, the specific case of the generalisation.
  - *Why, how, so-what:* the cause, means or consequence is missing where the reader needs it.
  - *Background check:* a file, function, term or citation is used before it is explained.
  - *Unread-source check:* a label Claude cannot unpack means the source has not been read. Read it, or say so.
- **facts:** `same` if it agrees with the original and with what Claude actually read, `n/a` if it makes no factual claim, otherwise what changed. Compare who or what it applies to, how large, how certain, and under what conditions. Dropping a condition that changes the conclusion counts as a change.

```bash
python3 <skill>/scripts/sentences.py check draft.md sentences.txt --pass sentence
```

The script reports sentences that were missed and groups the flagged ones by paragraph.

## 5. Rewrite and check each paragraph

Rewrite each flagged paragraph as a whole: merge, split, reorder or drop sentences. Do not add a connective only to pass the test. If the relation is not really there, the sentence is in the wrong place or something is missing.

Then list the paragraphs of the new draft and write one line per id to `paragraphs.txt`:

```bash
python3 <skill>/scripts/sentences.py list draft.md --paragraphs
```

```
id | main point | question | follows
5d1b3 | emails are lost after one failed send | Q1 | start
77ab0 | switching the queue mode fixes it | Q2 | result of paragraph 1
```

- **main point:** the one thing the paragraph says, or `several` if it says more than one.
- **question:** which of the reader's questions it answers, or `none`.
- **follows:** how it follows from the paragraph before it, `start` for the first, or `none`.

```bash
python3 <skill>/scripts/sentences.py check draft.md paragraphs.txt --pass paragraph
```

## 6. Read the whole text

Read it as someone who has only this text and their own documents.

- **Satellite test:** ignore every location, source name and detail. What remains should still state the reader's questions and the answers. If it is a list of sources or of things Claude did, the spine is wrong.
- **Through-line:** read the headings and the first sentence of each paragraph. Each should follow from the last, and the ending should answer what the opening raised.
- **Relevance by the reader's criteria:** each item is there because it bears on the reader's question, not because it matters by a generic standard. When a source is offered as support, check that the concept it uses is the one the reader's point is about; a source can share a keyword with an argument and still measure the very thing the argument criticises.
- **Headings without links:** headings and bullets must not be carrying a structure that the sentences beneath them do not state.

If steps 5 or 6 changed the text, run the sentence check again on the new draft with the same `sentences.txt`. Unchanged sentences keep their ids, so the script asks only for the ones that are new or follow something new; add lines for those. Stop after two rounds. If something still cannot be resolved and it affects what the reader would conclude, say so in the text.
