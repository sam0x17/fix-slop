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

The same construction can span sentences: "It is not a wrong answer. It is a non-answer." Or it can invent an interlocutor: "'It thinks twice as long' is the obvious reading, and it is wrong." State the relevant distinction and its consequence without attributing a mistake to the reader. Preserve any difference between a missing answer and an incorrect one that affects the analysis.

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

Also watch for whole sentences that designate importance: "It is the leg that answers the actual question", "That is the part that matters", "That's the whole point". Name the question and the result that bears on it, using the available context. Keep a supported priority or ranking; "the only run that finished" conveys a result that "a run finished" loses.

## Delayed or unclear referents

Shapes: "The sixth is not", "There was just one problem", "the one gap that matters", followed later by the row, failure, or finding the reader needs.

The problem: a placeholder postpones the subject or makes the reader recover it from an earlier passage.

Before:
> Five of the six runs share a timeout setting. The sixth does not. That is run F.

After:
> Run F has a different timeout setting from the other five runs.

Use names and values already available in the text. Keep ordinary pronouns and ellipsis when the referent is clear; do not repeat a long identifier in every sentence or invent the missing detail.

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

The same habit appears without bold or bullets: "The diagnosis is a coordination failure" can substitute a category for an account of what happened. State the observation before adding a label the reader needs. A taxonomy, glossary, comparison table, or checklist can use labels as an index; this catalog's headings serve that purpose.

## Bolded topic-sentence paragraphs

Shape: "**The trigger.** Token-2022 added..." repeated for four paragraphs.

The tell: essay scaffolding imported into a comment. One document section heading is structure; a bolded phrase opening every paragraph is decoration.

Rewrite: plain paragraphs, or real headings if the document is long enough to navigate.

## Headings that hide their subject

Shapes: "The one gap that does clear the bar", "What the data actually shows", or a rewrite into an equally vague noun phrase such as "Compatibility implications".

The problem: the heading promises a finding or names a broad topic without helping the reader locate the section's content.

Rewrite: name the concrete topic or supported finding. If the section is about retry limits, use "Retry limits" or "Retries stop after three failures" when that is the documented behavior. Read the heading on its own as a table-of-contents entry.

Keep useful definition headings such as "What 'exhausted' means", question headings in an FAQ, and precise finding headings. Neither a noun phrase nor a full sentence is automatically better.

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

Fragment cadence can supply the same forced rhythm: "Six legs. One GPU, one server build, one sampler, one question set." When the passage establishes a shared experimental setup, "All six runs used the same GPU, server build, sampler, and question set" conveys those conditions directly. Use the document's established term for a run; keep the count and each distinct control. Compact notes, CLI help, chat fragments, and a short sentence carrying a new fact can remain short.

## Mic-drop closers

Shape: final one-sentence paragraph engineered for quotability. "That turns 'change my mind' into 'you don't have to.'"

Rewrite: end on the concrete ask, the number, or the next step. A short factual closer can stay. Cut a line that only restates the preceding finding as a moral, whether it is a separate paragraph or appended with "so".

For "It is the kind of number that looks like evidence and is not", state the actual evidentiary limit from context. If that limit is already explicit, remove the recap; do not invent a methodological objection to replace it.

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

Scope: ordinary technical subjects are exempt ("the parser rejects", "the runtime writes", "the table shows the counts"). The tell is abstractions performing human drama. "The median hides it. The table shows it" needs a named discrepancy; a precise explanation that a median obscures rare delays can be useful. Do not force a human actor into every sentence. For mathematical objects assigned preferences ("the estimator prefers infinite shrinkage"), state the optimization criterion and limiting behavior when that is what the result establishes.

Rewrite: name the person or state the property. "The diff mixes three unrelated changes; split it."

## Repeated or forced metaphors

Shapes: "What batching buys", "What caching buys", "the information purchased by smoothness", "freeze the geometry".

The problem: one conversational device is applied to unrelated results, or the metaphor obscures a concrete relationship. State the effect: "Batching reduces the number of network requests." Keep useful analogies and literal cost, pricing, or budget terminology where those are the subject.

An elaborate metaphor can also replace a direct judgment: "That is information loss wearing the costume of a style fix" becomes "The style edit removes information." Retain the specific loss if the passage identifies it.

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

Do not turn missing evidence into a plausible explanation: "The logs omit the failure, suggesting the service recovered" does not establish recovery. State the limit of the evidence. Distinguish "the draft gives no source" from "no source exists"; the latter requires a search the edit may not include.

## Unsupported certainty and verification labels

Shapes: "plainly safe", "fully verified", "nothing can fail", or a compound such as "byte-identical" used as a verdict without its comparison.

The problem: a quiet, confident tone can overstate evidence just as promotional language can. Removing dramatic framing does not establish the claim that remains.

Before:
> The fix is fully verified. All 46 parser tests pass.

After:
> All 46 parser tests pass.

Name the check and its scope. Keep "byte-identical" when the bytes were compared, "silently" when the absence of a log or notification is established, and universal negatives over a bounded, checked set. Do not replace supported certainty with extra hedges.

## Hedges that change quantity or scope

Shapes: "there are only few" or "only a few" when the intended count is zero; "mostly there is", "generally", or "usually" when the supported claim is "in all cases".

The problem: a vague qualifier changes the claim while sounding cautious. "A few" implies a nonzero count; "mostly" leaves exceptions open. Neither faithfully reports an established zero or universal result.

Rewrite: use "none", "all", "every", or the exact count when the available evidence or stated rule supports it. Preserve the population, time period, and conditions the claim applies to.

Given an inspection of all 12 configured endpoints that found zero using TLS:

Before:
> Only a few of the 12 configured endpoints use TLS.

After:
> None of the 12 configured endpoints use TLS.

Given a requirement that applies to every request:

Before:
> A signature is mostly required.

After:
> Every request requires a signature.

Keep "a few" when there are some, "mostly" when there are exceptions, and uncertainty when the evidence is incomplete. "No failures in the 20 observed runs" does not establish "no failures are possible". If the intended scope or count is unknown, flag the ambiguity instead of mechanically replacing a hedge with an absolute.

## Compressed syntax

Shapes: unfamiliar stacks of nouns, an improvised verb that hides a relationship, a missing "that" that makes a clause hard to parse, or a long insertion separating a subject from its verb.

Before:
> The cache invalidation failure recovery logic runs on startup.

After:
> The code that recovers from failed cache invalidations runs on startup.

Expand the relationship when it saves the reader a second reading. Keep established terms such as "foreign key constraint" and ordinary technical verbs such as "shard". Restore a connector or move a long list after the verb when needed; do not add words to a sentence that already reads clearly.

## Context the reader does not share

Shapes: a README explains what a function replaced without stating what it does; an instruction says "choose the options here" using a location known only from the editing conversation; a reply rebuilds background the other person already supplied before reaching its decision.

For standalone documentation, state current behavior and include the context a newcomer needs. Keep history when the document is a changelog, migration guide, or other account of change. For a reply, lead with the answer or decision and retain the reasoning, qualifications, and references the recipient needs to assess it. Use the visible conversation to judge what is already shared; do not assume an unfamiliar audience knows it.

Removing "now" or "no longer" is not enough. Read the resulting instruction without the previous version or the editing conversation, and check whether its subject, action, and relevant conditions are explicit.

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
