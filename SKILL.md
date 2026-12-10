---
name: reader-anchored-writing
description: Rewrite Claude's own report, plan, checklist or summary so a reader who lacks Claude's working context can follow it, by anchoring it on the reader's own framework and spelling out content and relations. Use when the user signals they did not understand Claude's previous output (「不懂」「没懂」「没听懂」「看不懂」, "I don't get it", "this is unclear") or invokes it by name (/reader-anchored-writing); also follow it before writing anything that will be forwarded to a third party. Not for editing the user's own writing.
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

## Procedure

### 0. Route the request

If the user's setup offers another way to explain an unclear output, for example a skill that hands the work record to a different model, and the user only said they did not understand without naming a route, ask which one they want before doing anything: this skill (Claude rewrites its own text) or the other route. Use a question with selectable options where the client supports one. If the user named a route, follow it without asking. If no other route exists, go straight on.

### 1. Fix the reader and the text

Identify the text to rewrite (by default Claude's previous message, or what the user points at) and the reader: the user now, the user coming back in a week, or a third party such as an author or colleague. Note what this reader already holds (their framework) and what they do not (Claude's details).

### 2. Find the reader's framework

Look for it in this order and use the first that exists:

1. A document the reader wrote or works from: release notes, a manual, a spec, their outline, the sections of their argument, a plan they approved.
2. The goals and questions the user stated in the conversation.
3. If neither exists, the reader's task: what they will do with this text.

Write down its nodes for yourself. Do not build a new framework of your own when the reader already has one. A structure Claude invents from reading the material is still Claude's structure.

### 3. Diagnose (three passes, kept to yourself)

**Pass A: spine.**
- Is each section and paragraph hung on one of the reader's nodes?
- **Satellite test:** delete all locations and details. Does what remains still state the reader's nodes and what Claude concluded about each? If what remains is a sequence of file names, line numbers, sources or steps in the order Claude did them, the spine is wrong.
- **Relevance by the reader's criteria:** is each item there because it bears on a reader node by the reader's own criteria, or because it matters by a generic standard (method quality, code hygiene, what reviewers usually raise)? When an item is offered as support for the reader's point, check that the concept it uses is the one the reader's point is about. A source can share a keyword with the reader's argument and still measure the very thing the argument criticises.

**Pass B: links between sentences.**
- **Topic-position test:** list the opening words of each sentence. Each should start from something the reader already has: one of their nodes, or something said earlier in this text. A run of openings that are all new terms means the reader cannot tell whose story this is.
- **Connective test:** between each pair of adjacent sentences or bullets, try inserting "because", "so", "but", "for example", "which means". If none fits, or you cannot tell which fits, the relation is missing.
- **Headings without links:** headings, bold labels and bullets that carry the structure while the sentences under them do not connect to each other. This looks organised and reads as understood, but it is the worst pattern, because it hides missing relations.

**Pass C: content of each claim.**
- **Labels:** for every noun phrase that summarises content ("five dimensions", "the mismatch", "their approach", "a known issue", "line 96"), check that the content itself is given: the members of the set, an instance of the abstraction, the parts of the whole, the steps of the process, the attributes of the object, the specific case of the generalisation.
- **Relations the reader will ask about:** where the reader needs them, is the why (cause or evidence), the how (means), and the so-what (result, or what follows for the reader's node) stated?
- **Background:** would the reader understand this sentence without knowing what a file, function, term, code label or citation is? If not, say what it is and what it does before using it.
- **Missing content in Claude:** if a label cannot be expanded from what Claude actually read, do not invent the content. Go and read the source, or say in plain words that it has not been read. A label that hides an unread source is the most damaging failure this skill catches.

### 4. Rewrite

- Write connected paragraphs. Open each from a reader node and end on the new finding.
- State relations in words ("because", "so", "but", "which means") instead of leaving them to adjacency.
- Expand every label into its content. Replace references that only Claude can resolve ("it", "this", "the hook", "line 96") with the full noun phrase on first use. Link an unfamiliar thing to one the reader knows. Use one term for one thing throughout.
- Locations come after meaning: say what the thing does and why it matters, then where it is. When there are many locations, collect them in an index at the end, keyed to the sections of the text.
- Use a list only for items the reader will scan or act on one by one (steps to perform, a bibliography, a set of files to download). Introduce it with a sentence that says what the items are and how they relate. Never carry reasoning in a list.
- Do not explain the reader's own framework back to them. Spend words on what is new to them and on how it connects to what they already hold.
- Change no facts. Add nothing Claude has not verified. Length is not the goal: a correct rewrite is often longer, sometimes shorter.

### 5. Check before sending

Run the satellite test, the topic-position test and the connective test once more on the rewrite. Then read it as someone who has only this text and the reader's own documents. Every sentence should be followable without Claude's context.

## Output

Send only the rewritten text, in the language the user is using. Do not preface it with an account of what changed, unless the user asks. If the rewrite exposed something Claude does not actually know, say so in the text where it matters, plainly and once.

## Two worked cases

**Wrong spine (a checklist for a plugin's author).** Before: numbered items, each starting with a file and line ("`gateway.py` line 96: import of X likely fails; three modifier groups may not apply"). After: one section per chapter of the author's own release notes. For example: "The notes say hunger, fatigue and bladder raise the weight of matching actions. As far as I can tell, these weights reach the game through one step that attaches autonomy modifiers to each character. That step begins by importing two classes, and I could not find the second one, X, anywhere in the game's script files. If that import fails, the whole step is skipped, so none of the weights in this chapter would apply, although the status command would still print them because it reads the values before they are applied." The file and line moved to an index at the end.

**Labels (a literature plan).** Before: "El-Menouar (2014) adapts Glock's model to Islam and obtains five dimensions." After: "El-Menouar (2014) argues that earlier surveys translated Christian measures of religiosity into Islamic vocabulary, and builds a measure from Muslim practice instead. Her five dimensions are basic religiosity (belief, personal prayer, the sense that God is near); central duties (ritual prayer, the Ramadan fast, pilgrimage, dietary rules); religious experience; religious knowledge; and orthopraxis (rules on contact between men and women, and on music)." When writing this requires a source Claude has not read in full, it reads the source first or says that it has only the abstract.

## Sources

The diagnostic tests come from Gopen & Swan (1990) on reader expectations, McNamara, Kintsch, Songer & Kintsch (1996) on coherence and reader knowledge, and Mann & Thompson (1988) on rhetorical relations. `references/evidence.md` summarises what each source found and how it maps to the tests above.
