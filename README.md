# reader-anchored-writing

A Claude Code skill that rewrites Claude's own reports, plans, checklists and summaries so that a reader without Claude's working context can follow them.

## The problem

When Claude explains its work, it writes with everything it touched in view: file paths, line numbers, search results, sources, in the order it found them. A human reader holds something else. They remember their own framework, meaning their goals, their outline, the documents they work from, and not the details. The result fails them in two ways:

- **Wrong spine.** The text follows Claude's work trace or a generic standard of what matters, not the reader's framework, so the reader has to translate it back before using it.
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

The tests come from three studies, all read in full: Gopen & Swan (1990) on reader expectations, McNamara, Kintsch, Songer & Kintsch (1996) on text coherence and reader knowledge, and Mann & Thompson (1988) on rhetorical relations. `references/evidence.md` says what each found and which test it supports.

## Install

Copy this folder into your Claude Code skills directory:

```bash
git clone https://github.com/D9N0042/reader-anchored-writing.git ~/.claude/skills/reader-anchored-writing
```

Claude Code loads it automatically. Trigger it by saying you didn't understand the previous answer (for example "I don't get it", 「看不懂」), or by typing `/reader-anchored-writing`.

If you already have another way of getting unclear output explained (for example a skill that hands the work to a different model), the skill asks which route you want whenever you only say you didn't understand.

## 中文说明

这个 skill 用来改写 Claude 自己写的汇报、计划、清单和摘要，让没有 Claude 工作上下文的读者也能看懂。它针对两个问题：一是按 Claude 自己的工作过程组织文字，而不是按读者的框架；二是用标签代替内容，比如只说"五个维度"，不说是哪五个。你说「不懂」「看不懂」，或者输入 `/reader-anchored-writing`，就会触发它。
