# Constructions

Each entry describes a pattern, the problem it can cause, and a rewrite from a technical context. These are editorial cues, not authorship tests. Keep useful distinctions, accurate parallelism, established terminology, and repetition that serves the reader.

## The negation-contrast

Shapes: "That's not X, it's Y." / "This isn't just X. It's Y." / "X isn't the problem. Y is." / "less about X than Y" / "The real X is Y." / "That's worse than X: it's Y."

The problem: the writer invents a wrong position (X) purely to knock it down, adding length without information. Repetition makes ordinary explanations sound like a succession of rebuttals.

Rewrite: state Y. If X is a position someone actually holds, attribute it and address it as its own point.

Before:
> That's worse than an error: there's no signal to fall back to raw decoding, and "no extensions" is itself a meaningful (wrong) answer.

After:
> The response gives no signal to fall back to raw decoding, and "no extensions" is itself a wrong answer a consumer will act on.

Related shapes: an imaginary misconception followed by a reveal ("Retries are often treated as a reliability fix. That description is incomplete"), an unprompted defense ("That is not an omission"), or a theatrical limit ("This does not cover every conceivable failure"). State the reason or actual boundary: "The analysis covers crash failures; Byzantine failures are outside its scope." Keep corrections to documented misconceptions and answers to objections the reader needs addressed.

## Praise inflation

Shape: an evaluative adjective stack in front of a thing being reviewed, usually AI-generated. "This is an unusually disciplined implementation of the pattern."

The problem: review language that grades instead of describing what the code does, where it breaks, and what to change. Claims that a result is groundbreaking or transformative need the actual contribution and evidence.

Rewrite: replace the grade with the observation that motivated it.

Before:
> This is an unusually clean migration; the new parser is impressively thorough.

After:
> The migration touches only the parsing layer, and the new parser covers all three instruction variants including the multisig path.

## Throat-clearing

Shapes: "It's worth noting that", "Importantly,", "Interestingly,", "One thing that matters before the numbers:".

Rewrite: delete the opener. If the sentence stops mattering without the opener, delete the sentence.

## Meta-narration

Shapes: "Let me walk through the layers.", "I'll now trace the call path.", "Let's dig into why."

Rewrite: perform the action. The reader sees you tracing the call path by reading a traced call path.

## Bold-label bullets

Shape:

> - **Value:** fixes the parsing bug.
> - **Risk:** none, display-layer only.

The tell: form borrowed from a template when two sentences of prose carry it better. Keep the form only where a reader genuinely scans for the label (checklists, structured review templates, tables of options).

Rewrite:

> Fixes the parsing bug. Risk is minimal: display layer only.

## Bolded topic-sentence paragraphs

Shape: "**The trigger.** Token-2022 added..." repeated for four paragraphs.

The tell: essay scaffolding imported into a comment. One document section heading is structure; a bolded phrase opening every paragraph is decoration.

Rewrite: plain paragraphs, or real headings if the document is long enough to navigate.

## Tricolon padding

Shape: "wallets, explorers, and indexers", "no consensus, runtime, or SVM surface", three parallel clauses closing a paragraph.

The problem: rhythm filling in for content. Keep the items that carry distinct information, regardless of their number.

## Engineered symmetry and counting

Shapes: "One filter, two notations", "Four facts stand out", or mirrored sentences that make different mechanisms sound equivalent.

The problem: headings and summaries fitted to a memorable count, or claims made too categorical to preserve parallel wording. Numbered procedures, real comparisons, and lists of distinct findings are useful; the count itself is not a fault.

Before:
> The cache guarantees fast reads, and the queue guarantees reliable writes.

After, when these are the supported claims:
> Cache hits avoid a database read. The queue retries failed writes until the retry limit is reached.

Rewrite from the actual evidence; do not invent mechanisms or guarantees to fill the parallel slots.

## Mic-drop closers

Shape: final one-sentence paragraph engineered for quotability. "That turns 'change my mind' into 'you don't have to.'"

Rewrite: end on the concrete ask, the number, or the next step. If the last sentence would work as a conference-talk slide, replace it.

## Slogans and moralized precision

Shapes: headings such as "Structure beats tuning" or "An Operational Playbook"; approving labels such as "honest constants" and "honest validation"; a specific result followed by a general admonition such as "More computation is not always better".

The problem: branding or a lesson replaces the finding. Name the procedure, observed result, or relevant property. Keep established technical terms when used in their defined sense, such as "honest" sample splitting in causal inference.

Before:
> Honest validation matters. The validation split must exclude records used for tuning.

After:
> The validation split must exclude records used for tuning.

## Summary pivots

Shape: "So:", "Bottom line:", "The upshot:" introducing a restatement of the previous two paragraphs.

Rewrite: cut the restatement. In long documents, a real "Summary" heading at the top beats a disguised one at the bottom.

## Repeated roadmaps, caveats, and recaps

Shapes: a chapter opening promises the same material the previous chapter's ending just advertised; a caveat appears twice nearby; a box repeats the preceding paragraph's advice.

The problem: the reader repeatedly encounters the same content without an added explanation, consequence, or useful reference.

Rewrite: keep the material where the reader needs it. Retain a recap, warning, or self-contained box when it serves navigation or a distinct reading path. Preserve a limitation alongside a claim that might otherwise be read too broadly.

## Rhetorical questions

Shape: "So what does this mean for validators?" followed by the answer.

Rewrite: the answer, as a sentence about validators.

Across a document, also watch for repeated "Here the question changes", "What the bound says", "Why it holds", and tour-guide transitions such as "Back to finance". Use headings that identify the topic and transitions that explain the connection. Keep questions that organize a real inquiry and tutorial headings that help the intended audience.

## Both-sides reflex

Shape: every judgment followed by "That said, ..." or "To be fair, ...".

Rewrite: keep counterpoints that change the claim's interpretation or the reader's decision. Remove ritual balancing that adds no relevant qualification.

## Anthropomorphized rhetoric

Shape: "the numbers tell a story", "the diff wants to be three commits", "this API is begging for misuse".

Scope: ordinary technical subjects are exempt ("the parser rejects", "the runtime writes"). The tell is abstractions performing human drama. For mathematical objects assigned preferences ("the estimator prefers infinite shrinkage"), state the optimization criterion and limiting behavior when that is what the result establishes.

Rewrite: name the person or state the property. "The diff mixes three unrelated changes; split it."

## Repeated or forced metaphors

Shapes: "What batching buys", "What caching buys", "the information purchased by smoothness", "freeze the geometry".

The problem: one conversational device is applied to unrelated results, or the metaphor obscures a concrete relationship. State the effect: "Batching reduces the number of network requests." Keep useful analogies and literal cost, pricing, or budget terminology where those are the subject.

## Empty explanatory endings

Shape: a sentence ends with "highlighting the importance of..." or "underscoring its potential..." without explaining a connection.

Before:
> The benchmark showed fewer allocations, highlighting the importance of buffer reuse.

After:
> The benchmark showed fewer allocations with buffer reuse.

Rewrite: remove the approving tail or supply the causal connection when the evidence supports it. Do not turn an observed association into a causal claim.

## Vague attribution

Shapes: "Experts agree", "studies have shown", "widely regarded as" without an identifiable source supporting the claim.

Rewrite: name an available verified source and the claim it supports. Otherwise qualify or remove the unsupported assertion, or flag the missing source when the claim is material. Preserve attribution and disagreements; do not invent a citation or turn an attributed claim into an unqualified fact. A prose edit does not by itself require a literature search.

## User instructions phrased as behavior descriptions

Shape: shortcut hints or instructions that make a key, button, or control the subject: "Enter opens it", "Esc returns to it", "Ctrl+C twice quits".

The tell: the reader needs an action, but the text describes what the control does.

Rewrite: use an imperative in prose or a compact "control to action" phrase in shortcut hints. Preserve modifiers such as "twice" and any context needed to identify the target.

Before:
> Enter opens it, Esc returns to it, Ctrl+C twice quits.

After:
> Enter to open, Esc to return, Ctrl+C twice to quit.

Before:
> The Retry button runs the failed job again.

After:
> Click Retry to run the failed job again.

Scope: apply this when telling the reader how to act. Inanimate subjects are normal in descriptions of behavior: "the parser rejects malformed input", "the cache expires after five minutes", "Ctrl+C sends SIGINT". Keep those. Treat this as an editing preference; it does not establish whether an author used an LLM.

## Coinage tics

Shape: "-adjacent", "-shaped", "-flavored" suffixed onto abstractions ("a consensus-shaped problem", "advocacy-adjacent").

Rewrite: state the actual relationship. "borderline advocacy", "a problem for consensus".

## Offer-reflex endings

Shape: closing every message with "Want me to also...?", "Say the word and I'll...", "Happy to draft that if useful."

Scope: chat only; a real offer at a real decision point is fine. The tell is the reflex, one per message regardless of content.
