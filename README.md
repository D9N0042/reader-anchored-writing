# reader-anchored-writing

English | [简体中文](README.zh-CN.md)

Still struggling with claudish? Drowning among literature but the Claude still feed you highly compressed information making you no fxxking idea what does it talk about? Losing your patient and nearly on the edge of swearing to the conversation? Try this Claude Code skill—it rewrites Claude's own reports, plans, and summaries so anyone without Claude's working context can follow them. Its checks draw on three studies of how readers process text: Gopen & Swan (1990), McNamara et al. (1996), and Mann & Thompson (1988).

**Before:**

> Findings:
> - `mailer.py` L42: retries disabled when `QUEUE_MODE=sync`
> - `settings/prod.py` L118: `QUEUE_MODE=sync`
> - `templates/reset.html`: no plain-text fallback
> - Bounce log: ~3% soft bounces

**After:**

> Some users never receive the password-reset email because the app gives up after the first failed send. Our mail provider sometimes refuses a message for a moment, which happens to about 3% of messages according to the bounce log. A failed send is normally retried, but production runs the mail queue in "sync" mode, and in that mode the code turns retries off. So every temporary refusal becomes a lost email. Switching production to the background queue would bring retries back. Separately, the email has no plain-text version, so a few mail clients show it blank; that explains a few complaints but not most of them.
>
> *Locations: retry switch in `mailer.py`, line 42; production setting in `settings/prod.py`, line 118; template in `templates/reset.html`.*

The reader had one question: why aren't some users getting the email? The rewrite follows that question from start to finish, spells out how the findings connect, and moves file locations to the end.

## What it fixes

When Claude writes a report, everything it just touched sits in front of it: file paths, line numbers, search results, and sources, all in the order it happened to find them. A reader holds something else in mind: their own goals, outline, and working documents—not those raw details. That mismatch causes two failures:

- **Wrong spine.** The text follows Claude's search trail—or a generic checklist of what usually matters—instead of the reader's framework, forcing the reader to reorganise everything before they can use it.
- **Labels instead of content.** Claude writes "the study identifies four dimensions" without naming the four, or "the import fails" without saying what the import is for. To Claude, the label feels complete because the referent sits in its context; to the reader, it is empty. Sometimes Claude hasn't read the content either, and the label hides that gap.

## Install

```bash
git clone https://github.com/D9N0042/reader-anchored-writing.git ~/.claude/skills/reader-anchored-writing
```

Claude Code loads it automatically. For other agents that support skills, copy the folder into that agent's skills directory.

## Usage

Tell Claude you didn't understand its last answer ("I don't get it", "this is unclear", 「看不懂」), or invoke it directly:

```
/reader-anchored-writing
```

## Quick mode and full mode

Before rewriting, Claude asks which mode you want:

| | Advantages | Drawbacks | Best for |
|---|---|---|---|
| **Quick** | Immediate rewrite. Point at one section you don't follow and only that part changes. | Skips sentence-by-sentence checks and fact comparison; errors can slip through, and longer pieces may still lack flow. | Clearing up an answer mid-conversation |
| **Full** | Checks every sentence, verifies facts against the source, and reviews the whole piece for a clear through-line. | Slower, uses more tokens, and may open with a clarifying question. | Longer reports, and anything you plan to publish, forward, or act on |

To skip the prompt, specify the mode directly:

```
/reader-anchored-writing quick
/reader-anchored-writing full
```

Claude switches straight to full mode without asking when writing something meant to be published or forwarded, or when a quick rewrite still leaves you lost. In that second case, it first asks what you wanted to know, since the likely cause is that it misread your goal from the start.

Full mode runs a small Python script and requires Python 3.8 or newer; quick mode needs nothing extra.

## How it works

### The model behind it

The skill starts from a simple premise: when Claude's output is hard to follow, the issue is rarely that Claude can't write clearly. More often, it doesn't know who is reading or what framework they have in mind. Supply that context in a follow-up correction and Claude usually writes well right away—so this skill makes it look for that context before you have to step in.

Two ideas from the literature turn that premise into concrete rules:

- **Old information before new** (Gopen & Swan). Readers expect a sentence to open with something familiar and end on what is new. Here, old information means the reader's own nodes—sections of an outline, chapters of documentation, or questions asked—while new information is what Claude found.
- **Nucleus and satellite** (Mann & Thompson). Coherent writing pairs central claims with supporting detail. The reader's node and Claude's conclusion about it form the nucleus; file paths, line numbers, page numbers, and citations are satellites. A text built only out of satellites reads like disconnected fragments even when every line is true.

### The procedure

**Both modes** share three steps:

1. **Find the reader's framework.** Claude checks documents the reader wrote or works from first, then the goals and questions they stated, and otherwise the task the text needs to serve—confirming with you if it has to guess. It must not invent a structure from the sources it read, because that is still Claude's structure.
2. **Select.** Drop whole points that don't serve the reader's question, and tell whatever stays in full. Text gets shorter by covering fewer points, not by compressing each one.
3. **Write.** Produce connected prose that opens from the reader's nodes, states links between sentences in plain words, and expands every label. Locations follow the meaning or move to an index at the end.

**Quick mode** then runs three final checks before sending: whether the text answers what the reader wanted to know, whether any label is still empty, and whether anything unread is presented as if it had been read.

**Full mode** adds five steps:

4. **Check each sentence.** A script splits the draft into individual sentences. For each one, Claude logs which reader question it answers, how it links to the previous sentence, anything unclear, and whether its facts match the source. The script blocks completion until every sentence has an entry.
5. **Rewrite by paragraph.** Issues flagged in step 4 are fixed at the paragraph level, because many faults span multiple sentences and patching sentences in isolation produces choppy prose.
6. **Read the whole piece.** Claude checks that each section follows naturally from the last and that the ending answers what the opening raised.
7. **Recheck edits.** The script asks again only about newly written sentences and the sentences immediately following them.
8. **Cold read.** A new subagent receives only the draft and, if you asked any, your own questions word for word—never your framework or any of Claude's context. It reports the framework it sees, restates each paragraph, explains for every experiment, concept or dataset the text names what it is, how it was done and what it is for, and lists where it did not understand. Claude fixes each point and has a new subagent read again, at most twice.

Full instructions are in [`SKILL.md`](SKILL.md), full-mode details in [`references/full-mode.md`](references/full-mode.md), and the splitting script in [`scripts/sentences.py`](scripts/sentences.py).

### Where each test comes from

| Test | What it checks | Source |
|---|---|---|
| Satellite test | With details stripped away, what remains still states the reader's nodes and Claude's conclusions | Mann & Thompson: deleting satellites leaves a synopsis; keeping only satellites leaves an incoherent text |
| Relevance by the reader's criteria | An item stays because it serves the reader's point; if offered as support, it uses the exact concept the point is about | Observed failure cases (no single paper) |
| Through-line | Each part follows from the one before, and the ending answers the opening | Observed failure cases (no single paper) |
| Fact comparison | The rewrite preserves who or what a claim applies to, its size, its certainty, and its conditions | Observed failure cases (no single paper) |
| Topic-position test | Sentence openings start from something the reader already has | Gopen & Swan: topic and stress positions |
| Connective test | A connective ("because", "so", "but") fits cleanly between adjacent sentences | Gopen & Swan; McNamara et al. |
| Headings without links | Catches structure held up by headings and bullets while the sentences beneath them don't connect | McNamara et al.: the version with clear headings but missing local links scored worst on concept sorting |
| Label expansion | Every summarising phrase gives its content: members of a set, instances of an abstraction, parts of a whole, steps of a process | Mann & Thompson: six subtypes of the elaboration relation |
| Why / how / so-what | Cause, means, and consequence are stated wherever the reader needs them | Mann & Thompson: the relation set |
| Background check | Terms, files, and citations are explained before use | Mann & Thompson: the background relation |
| Unread-source check | A label Claude cannot expand means it must read the source or state that it has not | Gopen & Swan: fixing structure exposes gaps in the writer's knowledge |
| Rewrite techniques | Full noun phrases instead of vague references, links from unfamiliar to familiar concepts, explicit connectives, one term per concept | McNamara et al.: the four local-coherence revisions |

[`references/evidence.md`](references/evidence.md) summarises what each study found and how each test maps to it.

### Design decisions

- **Functional, not syntactic.** An early option was tagging sentences by grammar (subject, predicate, modifiers). Because Mann & Thompson note that rhetorical relations carry no reliable formal markers, syntax alone cannot catch missing logic. Each test therefore asks what a sentence actually does for the reader.
- **No "productive gaps".** McNamara et al. found that high-knowledge readers sometimes learn more from less coherent text because filling gaps forces active recall. That effect applies to studying; a reader delegating extraction to Claude gets only the cost of those gaps. At the same time, the study notes that over-explaining familiar ground adds its own cost, so the skill tells Claude not to re-explain the reader's own framework back to them.
- **Structure before sentences.** Sentence-level checks cannot fix the wrong spine: every sentence can pass on its own while the piece still answers the wrong question. Full mode therefore settles the framework and selection before checking any sentence.
- **The script enforces coverage; Claude judges quality.** The script splits the draft and ensures every sentence is reviewed, while Claude judges whether each review is sound—for the same reason that missing relations cannot be detected from surface form.
- **Lists are for scanning or action.** Use lists only for steps to follow, bibliographies, or files to download. Reasoning belongs in connected prose so links between claims are stated rather than implied by layout.

### Related work used as background

Alongside the three core studies, several other lines of research informed the starting premise (consulted via abstracts and secondary sources only, and not used as the direct basis for any check): the curse of knowledge (Camerer, Loewenstein & Weber, 1989; Hinds, 1999), the given–new contract (Clark & Haviland, 1977), thematic progression (Daneš, 1974), and recent studies finding that LLM summaries and explanations read fluently while carrying less information than human ones.

## Status and limitations

- **Current testing.** Validated manually by the author against a small set of real outputs, alongside automated tests for the splitting script (`python3 tests/test_sentences.py`). Not yet tested in fresh sessions or by independent readers.
- **Self-review scope.** Full mode guarantees every sentence is reviewed; the accuracy of each judgement still depends on Claude. The cold read is the one check done by a reader without Claude's context; facts are still checked only by Claude, because the cold reader has no sources.
- **Relevance depends on comprehension.** The skill prompts Claude to check whether a source supports the reader's point; how accurately it judges that depends on how well it understands the argument.
- **Fallback when no framework exists.** Without reader documents or stated goals, the skill anchors on the reader's downstream task, which gives a looser structure than an explicit outline.
- **Scope of the empirical evidence.** McNamara et al. studied school students reading science texts, so applying those findings to adults reading AI reports is cross-domain extrapolation. Their result on headings without links comes from a single measure, and the paper flags its proposed explanation as author speculation.

## Contributing

Issues and pull requests are welcome. Especially useful contributions include an unreadable Claude output paired with the follow-up correction that fixed it, side-by-side comparisons with and without the skill, and stronger empirical checks.

## References

- Gopen, G. D., & Swan, J. A. (1990). The science of scientific writing. *American Scientist*, 78(6), 550–558.
- Mann, W. C., & Thompson, S. A. (1988). Rhetorical structure theory: Toward a functional theory of text organization. *Text*, 8(3), 243–281.
- McNamara, D. S., Kintsch, E., Songer, N. B., & Kintsch, W. (1996). Are good texts always better? Interactions of text coherence, background knowledge, and levels of understanding in learning from text. *Cognition and Instruction*, 14(1), 1–43.

## License

MIT
