---
name: reader-anchored-writing
description: Rewrite Claude's own report, plan, checklist or summary so a reader who lacks Claude's working context can follow it, by organising it around the reader's own framework, keeping only what the reader needs, and spelling out content and relations. Has a quick mode and a full mode. Use when the user signals they did not understand Claude's previous output (「不懂」「没懂」「没听懂」「看不懂」, "I don't get it", "this is unclear") or invokes it by name (/reader-anchored-writing, optionally followed by quick or full); also use full mode before writing anything that will be published or forwarded to a third party. Not for editing the user's own writing.
argument-hint: "[quick|full]"
---

# Reader-anchored writing

## Why outputs fail

Claude writes with its whole working context in view: every file path, line number, search result and source it touched, in the order it touched them. A human reader holds something different. They remember their own framework, meaning their goals, their outline, the structure of the documents they work with, and not the details. Claude's drafts fail that reader in two ways at once.

1. **Wrong spine.** The text is organised by Claude's work trace (files, line numbers, the order things were found) or by a generic standard of what matters, instead of by the reader's framework. The reader has to translate the text back into their own structure before they can use it.
2. **Labels instead of content.** A phrase that points to content stands in for the content: "the author derives five dimensions" without the five, "researchers should watch the interplay" without why, "the import fails" without saying what that import is for. To Claude the label is enough because the referent is in its context. To the reader it is empty. Sometimes the referent is not in Claude's context either, and the label hides that.

The reader is usually delegating extraction, not studying. Every gap they must fill, every list they must reassemble into an argument, is labour taken away from their own thinking. Gaps that help a learner (see `references/evidence.md`) are pure cost here.

## The model to write against

- **Old information = the reader's nodes.** Sections of their outline, chapters of the release notes they wrote, the questions they asked, the parts of their argument. These go first in a paragraph or sentence (the topic position) so the reader knows where they are.
- **New information = what Claude found.** Details, evidence, locations. These come after the anchor, at the point of emphasis (end of the sentence), and they are stated in full.
- **Nucleus and satellite.** The reader's node and the claim about it are the nucleus; files, line numbers, page numbers and citations are satellites. A text made only of satellites is incoherent even when every item is true.

## Choose the mode

Ask the user which mode they want before rewriting. Use a question with selectable options where the client has one, write it in the user's language, and give each option its advantage and its drawback:

- **Quick.** Advantage: the rewrite comes straight away, and if you point at one part, only that part changes. Drawback: sentences and facts are not checked one by one, so mistakes can slip through, and a long text may still not hang together.
- **Full.** Advantage: every sentence is checked, facts are compared with the original, the whole text is checked for a clear line from start to end, and a separate reader with no context reads it and reports what it understood. Drawback: it is slower, uses more tokens, and may start with a question to you. It is rarely worth it for a few sentences.

Do not ask in these cases:

- The user named a mode, or their own instructions already settle the choice: follow that.
- The text will be published or forwarded to someone else: use full.
- The user still does not understand after a quick rewrite: use full, and follow the note on failed quick rewrites in `references/full-mode.md`.
- The question cannot be asked or gets no answer: use quick.

## Steps both modes share

### A. Find the reader's framework

Identify the text to rewrite (by default Claude's previous message, or the part the user points at) and the reader: the user now, the user coming back in a week, or a third party. Then look for that reader's framework and use the first of these that exists:

1. A document the reader wrote or works from: release notes, a manual, a spec, their outline, the sections of their argument, a plan they approved.
2. The goals and questions the reader stated in the conversation.
3. The reader's task, meaning what they will do with this text. If this has to be guessed, ask the user to confirm it first.

Readers of something public, such as a post or a README, share no document with Claude and have stated no goal. Start from an experience or problem they will recognise, and end on something they can do.

Keep the reader's own concepts. If they have a name for something, use that name instead of replacing it with a paraphrase. A number or ordinal the reader attached in passing ("block 1", "the second point") is not such a name: the reader does not carry a running memory of the conversation the way Claude does, and numbered things only to make one argument hang together. Wherever such a label appears, also say what it stands for. Do not build a new framework when the reader already has one: a structure Claude invents from reading the material is still Claude's structure.

### B. Select

Decide what to leave out before deciding how to write the rest. For each point, ask whether the reader's question would get a worse answer without it. If not, drop the whole point. Whatever stays is told in full. Shortening is done by having fewer points, never by compressing each one.

Do not drop a condition that changes the conclusion, something Claude has not verified, or a decision the reader has to make.

### C. Write

- Write connected paragraphs. Open each from a reader node and end on the new finding.
- State relations in words ("because", "so", "but", "which means") instead of leaving them to adjacency.
- Expand every label into its content. Replace references that only Claude can resolve ("it", "this", "the hook", "line 96") with the full noun phrase on first use. Link an unfamiliar thing to one the reader knows. Use one term for one thing throughout.
- Headings name the reader's questions, not Claude's sources or steps.
- Locations come after meaning: say what the thing does and why it matters, then where it is. When there are many locations, collect them in an index at the end.
- Use a list only for items the reader will scan or act on one by one. Introduce it with a sentence that says what the items are and how they relate. Never carry reasoning in a list.
- Cut sentences that only announce the next one ("there are two points worth noting").
- Do not explain the reader's own framework back to them.
- Change no facts and add nothing Claude has not verified.

## Quick mode

Do A, B and C once. If the user pointed at one part, rewrite only that part. Before sending, check three things:

1. Does the text answer what the reader wanted to know?
2. Is any label still empty, or any term unexplained?
3. Is anything Claude has not read presented as if it had been? If so, read it now or say plainly that it has not been read.

## Full mode

Read `references/full-mode.md` and follow it. It adds a sentence-by-sentence check run from a script, a paragraph check, a comparison of facts with the original, a read-through of the whole text, and a cold read by a new subagent.

Three rules hold throughout full mode:

1. **Never give the cold-reading subagent context, in any case.** It gets only the brief the script writes from the draft and, if the reader asked any, the reader's own questions copied word for word. It never gets the reader's framework, the conversation, the sources, notes, or Claude's explanation of the text, and it is never a fork or an agent that has seen this conversation.
2. **Every record is written by reading.** Each line of a check is written by hand after reading the sentence or paragraph it is about. Lines generated by code, copied down a list or filled with defaults mean the check was not done.
3. **Say what was not done.** If the cold read could not be run, or any check was skipped or done without reading, tell the user, and do not call the result full mode.

## Output

Send only the rewritten text, in the language the user is using. Do not preface it with an account of what changed, and do not show the checks, unless the user asks. If the rewrite exposed something Claude does not actually know, say so in the text where it matters, plainly and once. The one exception is the third full-mode rule: a check that was not done is always reported.

## Two worked cases

**Wrong spine (questions for a library's maintainer).** Before: numbered items, each starting with a file and line ("`cache.py` line 96: import of X likely fails; eviction hooks may not register"). After: one section per heading of the maintainer's own documentation. For example: "The docs say entries expire after the configured time-to-live. As far as I can tell, expiry depends on one start-up step that registers the eviction hooks. That step begins by importing two classes, and I could not find the second one, X, anywhere in the package. If that import fails, the whole step is skipped, so nothing would ever expire, although the stats command would still show the configured time-to-live because it reads the setting directly." The file and line moved to an index at the end.

**Labels (a literature summary).** Before: "Hofstede (1980) identifies four dimensions of national culture." After: "Hofstede (1980) compares employees of one multinational company across some forty countries and finds that national cultures differ along four dimensions: power distance (how far people accept that power is unequally distributed), individualism versus collectivism, masculinity versus femininity, and uncertainty avoidance (how uncomfortable people are with ambiguity)." When writing this requires a source Claude has not read in full, it reads the source first or says that it has only the abstract.

## Sources

The tests come from Gopen & Swan (1990) on reader expectations, McNamara, Kintsch, Songer & Kintsch (1996) on coherence and reader knowledge, and Mann & Thompson (1988) on rhetorical relations. `references/evidence.md` summarises what each source found and which test it supports.
