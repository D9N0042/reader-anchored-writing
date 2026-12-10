# reader-anchored-writing

Still struggling with claudish? Drowning among literature but the Claude still feed you highly compressed information making you no fxxking idea what does it talk about? Losing your patient and nearly on the edge of swearing to the conversation? Try this Claude Code skill that rewrites Claude's own reports, plans and summaries so that someone without Claude's working context can follow them. Its tests are taken from three studies of how readers process text: Gopen & Swan (1990), McNamara et al. (1996) and Mann & Thompson (1988).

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

The reader asked one question: why do some users get no email? The rewrite is organised around that question and says how the findings connect. The file locations come after the meaning.

## What it fixes

Claude writes with everything it touched in view: file paths, line numbers, search results and sources, in the order it found them. A reader holds something else: their own goals, outline and documents, and not the details. This produces two failures.

- **Wrong spine.** The text follows Claude's work trace, or a generic idea of what matters, instead of the reader's framework. The reader has to reorganise it before they can use it.
- **Labels instead of content.** "The study identifies four dimensions" without saying which four; "the import fails" without saying what the import is for. The label is enough for Claude, because the referent is in its context, but for the reader it is empty. Sometimes Claude does not have the content either, and the label hides that.

## Install

```bash
git clone https://github.com/D9N0042/reader-anchored-writing.git ~/.claude/skills/reader-anchored-writing
```

Claude Code loads it automatically. For other agents that support skills, copy the folder into that agent's skills directory.

## Usage

Tell Claude you didn't understand its last answer ("I don't get it", "this is unclear", 「看不懂」), or run it directly:

```
/reader-anchored-writing
```

Claude also follows the skill when it writes something that will be forwarded to a third party.

If you have set up another way of explaining unclear output, for example a skill that passes the work to a different model, then saying only that you didn't understand makes Claude ask which route you want first.

## How it works

### The model behind it

The skill rests on one assumption. When a reader cannot use Claude's output, the cause is usually not that Claude cannot write clearly. More often Claude does not know who the reader is or what framework they hold. Once a reader supplies that information in a correction, Claude typically rewrites well straight away. The skill makes Claude look for the information before the reader has to give it.

Two ideas from the literature turn this assumption into a working rule.

- **Old and new information** (Gopen & Swan). Readers expect a sentence to open with something they already know and to end on what is new. For this skill, the old information is the reader's own nodes: sections of their outline, chapters of their documentation, the questions they asked. The new information is what Claude found.
- **Nucleus and satellite** (Mann & Thompson). In a coherent text, central claims are supported by subordinate material. Here the reader's node and Claude's conclusion about it form the nucleus. Files, line numbers, page numbers and citations are satellites. A text made only of satellites is incoherent even when every item in it is true.

### The procedure

1. **Identify the reader and the text.** The reader may be the user now, the user returning later, or a third party.
2. **Find the reader's framework.** Claude looks first in documents the reader wrote or works from, then at the goals and questions they have stated, and otherwise at the task they will use the text for. Claude must not invent a structure from the material it read, because that structure is still Claude's own.
3. **Diagnose the text in three passes.**
   - Spine: is each part attached to one of the reader's nodes?
   - Links: does each sentence connect to the one before it?
   - Content: is every claim complete?
4. **Rewrite.** Claude writes connected prose that opens from the reader's nodes, states relations in words, and expands every label. Locations go after the meaning or into an index.
5. **Recheck** the rewrite with the same tests.

The full instructions are in [`SKILL.md`](SKILL.md).

### Where each test comes from

| Test | What it checks | Source |
|---|---|---|
| Satellite test | When the details are deleted, what remains still states the reader's nodes and Claude's conclusions | Mann & Thompson: deleting satellites leaves a synopsis; keeping only satellites leaves an incoherent text |
| Relevance by the reader's criteria | An item is included because it bears on the reader's point. If it is offered as support, its concept is the one the point is about | Added from observed failures; no single source |
| Topic-position test | Sentence openings start from something the reader already has | Gopen & Swan: topic and stress positions |
| Connective test | A connective ("because", "so", "but") fits between adjacent sentences | Gopen & Swan; McNamara et al. |
| Headings without links | Detects structure carried by headings and bullets while the sentences beneath them do not connect | McNamara et al.: the version with clear headings but missing local links did worst on concept sorting |
| Label expansion | Each summarising phrase gives its content: members of a set, instances of an abstraction, parts of a whole, steps of a process | Mann & Thompson: six subtypes of the elaboration relation |
| Why / how / so-what | Cause, means and consequence are stated where the reader needs them | Mann & Thompson: the relation set |
| Background check | Terms, files and citations are explained before they are used | Mann & Thompson: the background relation |
| Unread-source check | A label Claude cannot expand means it must read the source or say it has not | Gopen & Swan: fixing structure exposes gaps in the writer's thinking |
| Rewrite techniques | Full noun phrases in place of ambiguous references, links from unfamiliar to familiar concepts, explicit connectives, one term for one thing | McNamara et al.: the four local-coherence revisions |

[`references/evidence.md`](references/evidence.md) summarises what each study found and how far its results support each test.

### Design decisions

- **The diagnosis is functional, not syntactic.** One early option was to code sentences by grammatical structure (subject, predicate, modifiers). Mann & Thompson report that rhetorical relations have no reliable formal markers, so a missing relation cannot be found from sentence form alone. Each test therefore asks what a sentence is meant to do for the reader.
- **The skill does not aim for "productive gaps".** McNamara et al. found that readers with high background knowledge can learn more from a less coherent text, because filling the gaps forces them to use what they know. That benefit applies to learning. A reader who has delegated the extraction of information to Claude gets only the cost of the gaps. The skill still warns Claude against re-explaining the reader's own framework, since the same study notes that over-explicit text is also a cost.
- **Lists are only for things a reader scans or acts on.** These include steps to perform, a bibliography, and files to download. Reasoning is written as prose, so the relations between its claims are stated rather than implied by layout.

### Related work used as background

Several further lines of research shaped the assumption above, but they were read only through abstracts and secondary sources, so no test rests on them. They are the curse of knowledge (Camerer, Loewenstein & Weber, 1989; Hinds, 1999), the given–new contract (Clark & Haviland, 1977), thematic progression (Daneš, 1974), and recent studies of LLM summaries and explanations that find them fluent but less informative than human ones.

## Status and limitations

- **Testing so far.** The procedure has been checked only by hand, by its author, against a small number of real outputs that readers could not use. In those checks it anticipated most of the readers' corrections. It has not yet been tested in fresh sessions or by independent readers.
- **Relevance needs understanding.** The skill can prompt Claude to ask whether a source bears on the reader's argument. Answering that question well still depends on understanding the argument.
- **Some readers have no framework to find.** When there are no reader documents and no stated goals, the skill falls back on the reader's task, which is a weaker anchor.
- **The evidence is extrapolated.** McNamara et al. studied school students learning science from text. Applying the results to adults reading reports from an AI assistant is an extrapolation. Their finding on headings without links rests on one measure, and the explanation they offer for it is their own speculation.

## Contributing

Feedback, test results and improvements are welcome. Please open an issue or a pull request. Useful contributions include an output Claude produced together with the correction that made it usable, comparisons with and without the skill, and better-grounded tests.

## References

- Gopen, G. D., & Swan, J. A. (1990). The science of scientific writing. *American Scientist*, 78(6), 550–558.
- Mann, W. C., & Thompson, S. A. (1988). Rhetorical structure theory: Toward a functional theory of text organization. *Text*, 8(3), 243–281.
- McNamara, D. S., Kintsch, E., Songer, N. B., & Kintsch, W. (1996). Are good texts always better? Interactions of text coherence, background knowledge, and levels of understanding in learning from text. *Cognition and Instruction*, 14(1), 1–43.

## License

MIT

## 中文说明

这个 skill 改写 Claude 自己写的汇报、计划和摘要，让没有 Claude 工作上下文的人也能看懂。它针对两个问题。一是文字按 Claude 的工作过程组织，而不是按读者自己的框架。二是用标签代替内容，比如只说"四个维度"，不说是哪四个。对 Claude 说「看不懂」，或者输入 `/reader-anchored-writing`，就会触发它。每条检查的理论来源见上面的 How it works，欢迎测试、反馈和改进。
