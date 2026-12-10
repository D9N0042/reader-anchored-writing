# reader-anchored-writing

A Claude Code skill that rewrites Claude's own reports, plans, checklists and summaries so that a reader without Claude's working context can follow them.

This README explains what the skill does, and also how it was built: the failures it came from, the hypothesis about why they happen, the research it draws on, how that research became concrete tests, how it has been tested so far, and where it is still weak. The aim is to let others check the reasoning, reuse the parts that hold, and replace the parts that don't.

## The problem

When Claude explains its work, it writes with everything it touched in view: file paths, line numbers, search results, sources, in the order it found them. A human reader holds something else. They remember their own framework, meaning their goals, their outline, the documents they work from, and not the details. The result fails them in two ways.

- **Wrong spine.** The text follows Claude's work trace, or a generic standard of what matters, instead of the reader's framework. The reader has to translate it back into their own structure before they can use it.
- **Labels instead of content.** "The author derives five dimensions" without the five; "the import fails" without what that import is for. The label is enough for Claude, because the referent is in its context. For the reader it is empty. Sometimes Claude does not have the content either, and the label hides that.

Most readers in this situation are delegating extraction, not studying. Every gap they must fill and every list they must reassemble into an argument is work taken away from their own thinking.

## What the skill does

When the user says they did not understand an output, or invokes the skill by name, Claude:

1. Identifies the reader and finds the reader's own framework: their documents, their outline, their questions.
2. Diagnoses the text in three passes:
   - **Spine:** does each part hang on a node of the reader's framework, and is each item relevant by the reader's own criteria?
   - **Links between sentences:** does each sentence start from something the reader already has, and is the relation between adjacent sentences stated?
   - **Content of each claim:** is every summarising label expanded, and does the reader get the why, the how and the so-what where they need them?
3. Rewrites in connected prose anchored on the reader's nodes, moves locations (files, lines, pages) after the meaning or into an index, and reads or flags any source it has not actually read.

The full procedure is in `SKILL.md`.

## Methodology

### 1. Where it started: two failures with the same shape

The skill came out of two unrelated Claude Code sessions in which Claude produced text its user could not use.

In the first, Claude reviewed a third-party game mod and wrote a list of questions for its author. Each item began with a file and line number, followed by a compressed note on what might be wrong. The user pointed out that a reader coming back later, or someone who never saw the session, would not know which file a line belonged to or what a file did from its name. Claude rewrote it as prose, but organised the prose around a structure it had built from reading the code. The user then pointed out that the author's own way of thinking about the mod was already written down in the release notes and the command manual. The third version followed the chapters of the release notes, and the file locations moved to an index at the end.

In the second, Claude drafted a plan for filling a critical book review with literature. Each entry was a one-line label. The user's inline comments asked, sentence by sentence, "what are the five dimensions?", "what is it?", "why?", "how?", "so what do they advise?". Two further comments said that before a study can count as support, Claude has to check whether the concept it measures is the very one the review criticises.

In both sessions Claude wrote clearly as soon as it was corrected. That is the key observation: the problem was not an inability to write clearly. Something the corrections supplied was missing.

### 2. Hypothesis: what was missing, and why corrections work

The corrections supplied three things Claude did not have by default: who the reader is, where the reader's framework lives, and what counts as a complete statement for that reader.

The user's account of why this gap exists is the working hypothesis behind the skill. People remember their own understanding, the nodes of their framework, and rebuild details from those nodes when needed. They are strong on structure and weak on specifics. Claude is the reverse. It holds every detail verbatim, but it organises by the order and shape of its own work rather than by the reader's structure, and it can lose track of the reader's goal. How much a reader "knows" depends on the situation: a reader who has read a whole book knows its argument but not every page, and a user who asked Claude to inspect code knows what they want from the code but not where anything is.

This explains why corrections work. Once the reader's identity and framework are in the conversation, Claude anchors on them. The skill tries to make Claude find them before the user has to supply them.

This is an inference from Claude's outputs. It is not an observation of the model's internals.

### 3. Looking for existing theory

Before building anything, we searched for research on why expert writing fails non-expert readers and on how text structure carries meaning. Candidates included:

- the curse of knowledge: Camerer, Loewenstein & Weber (1989); Hinds (1999); Pinker (2014);
- the given–new contract (Clark & Haviland, 1977) and thematic progression (Daneš, 1974);
- small studies on bullet points versus prose;
- recent work on LLM explanations and summaries, which reports that model summaries are rated fluent but less informative than human ones, and that explanations without an assigned audience drift toward a default level.

These shaped the hypothesis, but they were read only through abstracts and secondary summaries, so none of them is used as the basis of a test.

Three sources were chosen and read in full, because together they cover the three levels where the failures occurred:

- **Gopen & Swan (1990)**, sentence and paragraph level. Readers expect old, linking information at the start of a sentence and new, emphasised information at the end. When writers put new information everywhere, readers cannot tell whose story is being told and must build the logical links themselves.
- **McNamara, Kintsch, Songer & Kintsch (1996)**, coherence and reader knowledge. Low-knowledge readers understand best with fully coherent text. High-knowledge readers can gain from gaps, but only for learning, because filling the gaps forces them to use what they know. A text with strong headings but missing links between sentences did worst on one measure for both groups, and the authors suggest it may create a false sense of understanding.
- **Mann & Thompson (1988)**, relations between parts of a text. Text coherence rests on relations such as evidence, elaboration, background and cause, defined by their effect on the reader. These relations have no reliable formal markers.

That last finding settled one design question. We had considered coding sentences by grammatical structure (subject, predicate, modifiers). Because relations cannot be detected from form, the diagnosis has to be a functional judgement: what is this sentence meant to do for the reader, and does it do it?

### 4. From theory to tests

| Test in `SKILL.md` | What it checks | Source |
|---|---|---|
| Find the reader's framework first | The spine comes from the reader's documents or goals, not from a structure Claude invents | The two failure cases; McNamara et al. on situation models |
| Satellite test | Delete details; what remains should still state the reader's nodes and the conclusions about them | Mann & Thompson's nucleus and satellite deletion |
| Relevance by the reader's criteria | Items are there because they bear on the reader's point, and the concept they use is the one the point is about | Second failure case (added after the dry run) |
| Topic-position test | Sentence openings start from what the reader already has | Gopen & Swan |
| Connective test | A connective can be placed between adjacent sentences | Gopen & Swan; McNamara et al. |
| Headings without links | Structure carried by headings and bullets while sentences don't connect | McNamara et al. (low local, high global coherence) |
| Label expansion | Every summarising phrase gives its content: members of a set, instances of an abstraction, and so on | Mann & Thompson's six elaboration subtypes |
| Why / how / so-what | Cause, means and result are stated where the reader needs them | Mann & Thompson's relation set; second failure case |
| Background check | Terms, files and code labels are explained before use | Mann & Thompson's Background relation |
| Unread-source check | A label Claude cannot expand means it must read the source or say it hasn't | Gopen & Swan: fixing structure exposes gaps in thought |
| Rewrite techniques | Full noun phrases for ambiguous references, links from unfamiliar to familiar, explicit connectives, one term per thing | McNamara et al.'s four local-coherence revisions |

`references/evidence.md` gives the details of each source.

### 5. How it has been tested so far

The only test so far is a dry run. The diagnostic procedure was applied by hand to the two original failing texts, and the result was compared with the user's actual corrections. `evaluation/dry-run.md` has the details.

- **First case (question list for the mod author):** both corrections would have been anticipated. Finding the reader's framework points straight to the release notes, and all three passes flag the file-and-line structure.
- **Second case (literature plan):** six of the eight inline comments would have been anticipated by the label-expansion and why/how/so-what checks. The other two were about relevance, namely whether a study's concept falls under the critique. The first draft did not cover them, so the relevance check was added. It prompts the check, but deciding whether evidence is technical or paradigm-level still depends on understanding the reader's argument.

This is weak evidence. There were two cases, the person who wrote the skill ran the test, and nothing was run in a fresh session to see whether Claude follows the procedure unprompted.

### 6. Known limits

- The skill can tell Claude to check relevance by the reader's criteria, but it cannot supply an understanding of the reader's argument.
- Finding the reader's framework depends on there being one to find. With no documents and no stated goals, the skill falls back on the reader's task, which is a weaker anchor.
- McNamara et al. studied school students learning science from text. Applying their findings to adults reading reports from an AI assistant is an extrapolation.
- The headings-without-links finding is the authors' own speculation, based on one measure.

### 7. How to test and improve it

A stronger evaluation would follow the same logic as the dry run, at a larger scale and without the author in the loop:

1. Collect pairs of an output a reader could not use and the reader's correction of it, from real sessions.
2. Hide the correction and run only the diagnosis. Count how many corrections the diagnosis anticipates, and which pass anticipates each one.
3. Run the full rewrite and ask the original reader whether it now works for them, without telling them which version is which.
4. Remove one pass at a time to see which tests carry the effect.
5. Run new tasks with and without the skill installed, to check whether Claude applies it before anyone complains.

Issues and pull requests are welcome, especially new failure cases with the correction that fixed them, results from any of the steps above, and better-grounded tests.

### 8. Open questions for linguists and LLM researchers

The skill is a practical patch. Behind it are questions that would need proper research to answer, and anyone is welcome to take them up.

- **Is the work-trace spine measurable?** If Claude organises reports by the order of its own work, the order of sections in an output should correlate with the order of the tool calls or sources that produced them. Measuring that correlation, and testing whether it predicts reader complaints, would turn the main hypothesis into something testable.
- **Can missing relations be detected automatically?** Discourse parsers based on Rhetorical Structure Theory exist. Do model-written reports contain fewer explicit relations, or more relation gaps, than the same reports after a human reader corrects them?
- **What is a "label without content", formally?** A summarising noun phrase whose elaboration never appears ("five dimensions" with no members) is close to Mann & Thompson's elaboration relation with the satellite missing. Can such phrases be detected, and does their density predict comprehension better than existing information-density measures for summaries?
- **Do unexpandable labels signal unread sources?** In one of the original cases, the label hid that the model had not read the source. If that holds more generally, label detection could serve as a cheap check for claims a model cannot back up.
- **Does the reverse-cohesion effect hold for delegation?** McNamara et al. found that gaps help knowledgeable readers learn. Adults who use an assistant to extract information are not trying to learn from the text. An experiment comparing high- and low-knowledge readers in a delegation task would show whether gaps are ever worth their cost there.
- **Do headings without links create an illusion of understanding?** Model output tends towards strong headings and bullets with few connectives, which is close to the version of the text that did worst in McNamara et al.'s concept-sorting measure. Comparing readers' confidence with their actual comprehension of such reports would test the authors' speculation in a new setting.
- **Can a model find the reader's framework on its own?** The corrections in the original cases worked because they told the model where the reader's framework lived. How reliably can a model locate it from the documents and conversation alone, and what does it fall back on when it cannot?

## Install

Copy this folder into your Claude Code skills directory:

```bash
git clone https://github.com/D9N0042/reader-anchored-writing.git ~/.claude/skills/reader-anchored-writing
```

Claude Code loads it automatically. Trigger it by saying you didn't understand the previous answer (for example "I don't get it", 「看不懂」), or by typing `/reader-anchored-writing`.

If you already have another way of getting unclear output explained (for example a skill that hands the work to a different model), the skill asks which route you want whenever you only say you didn't understand.

## References

- Camerer, C., Loewenstein, G., & Weber, M. (1989). The curse of knowledge in economic settings: An experimental analysis. *Journal of Political Economy*, 97(5), 1232–1254. (Background only; not read in full.)
- Clark, H. H., & Haviland, S. E. (1977). Comprehension and the given–new contract. In R. O. Freedle (Ed.), *Discourse production and comprehension*. Ablex. (Background only; not read in full.)
- Gopen, G. D., & Swan, J. A. (1990). The science of scientific writing. *American Scientist*, 78(6), 550–558.
- Hinds, P. J. (1999). The curse of expertise: The effects of expertise and debiasing methods on prediction of novice performance. *Journal of Experimental Psychology: Applied*, 5(2), 205–221. (Background only; not read in full.)
- Mann, W. C., & Thompson, S. A. (1988). Rhetorical structure theory: Toward a functional theory of text organization. *Text*, 8(3), 243–281.
- McNamara, D. S., Kintsch, E., Songer, N. B., & Kintsch, W. (1996). Are good texts always better? Interactions of text coherence, background knowledge, and levels of understanding in learning from text. *Cognition and Instruction*, 14(1), 1–43.
- Pinker, S. (2014). *The sense of style*. Viking. (Background only; not read in full.)

## 中文说明

这个 skill 用来改写 Claude 自己写的汇报、计划、清单和摘要，让没有 Claude 工作上下文的读者也能看懂。它针对两个问题：一是按 Claude 自己的工作过程组织文字，而不是按读者的框架；二是用标签代替内容，比如只说"五个维度"，不说是哪五个。你说「不懂」「看不懂」，或者输入 `/reader-anchored-writing`，就会触发它。

上面的 Methodology 一节完整交代了它是怎么做出来的：起源于哪两次失败，对原因的假设，用了哪三篇研究、怎样变成具体的检查，目前只做过一次小规模试跑，还有哪些局限，以及别人可以怎样测试和改进它。
