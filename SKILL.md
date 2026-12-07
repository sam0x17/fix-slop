---
name: fix-slop
description: Strip LLM writing tells from technical prose (PR comments, reviews, design docs, commit messages, chat replies). Use when drafting or editing anything a human will read as your own writing.
metadata:
  trigger: Drafting or editing technical prose; "make this not look AI-generated"; reviewing text before posting to GitHub, Slack, or a mailing list
  sources: stop-slop (Hardik Pandya, MIT), slop-forensics (Sam Paech), jola.dev, session-observed Opus/Fable tics, tautologer shortcut-hint example, user-supplied scholarly-paper-revision excerpt and tic table, declauding v0.13.0 (Oskar Austegard, MIT), humanizer v4.0.0 (Siqi Chen, MIT)
---

# Fix Slop

Remove LLM tells from technical prose while keeping the properties technical writing needs. This is calibrated for PR comments, code reviews, design docs, SIMD/RFC discussions, commit messages, and chat. It is not an essay-style guide.

Read enough surrounding text to understand the passage before editing. Stay within the requested scope and preserve the author's purpose, audience, voice, and useful structure. Keep technical distinctions, assumptions, qualifications, attribution, and informative examples. Do not replace precise terminology with simpler but inaccurate words or strengthen a claim while removing a hedge.

Use supplied writing samples to guide the voice within the user's stated constraints. Keep the author's judgments, uncertainty, and deliberate rhythm; do not invent personal reactions to make a draft sound human. Specificity must come from the draft, supplied context, or sources actually checked for the task. A missing detail is a gap to identify, not permission to supply a plausible name, number, mechanism, or citation.

These patterns guide editing; they do not establish AI authorship. Word-frequency findings concern populations in particular datasets, not the provenance of an individual passage. The hard bans below are house style for editable prose. Preserve verbatim quotations, code, identifiers, and mathematical notation; apply construction advice where it improves the text.

## What technical prose is allowed to do

These are fine. Do not "fix" them:

- Passive voice, when the actor is obvious or irrelevant ("the account is written at the epoch boundary").
- Adverbs that carry information ("atomically", "lazily", "twice").
- Lists and tables that carry data. Structure is suspect only when it decorates instead of informs.
- Domain jargon: footgun, hot path, blast radius, plumbing, shim, happy path. These are how engineers talk.
- Hedges on genuinely uncertain claims ("probably", "as far as I can tell"), when you state what would settle the question.
- First person, short sentences, fragments in chat contexts.
- Ordinary descriptions with inanimate subjects: "the table shows the failure counts", "the function expects an integer". Rewrite vague or theatrical agency, not technical subjects as a class.

## Hard bans

Apply within the scope above. See [references/phrases.md](references/phrases.md) for the full list and [references/greps.txt](references/greps.txt) for searchable flags; matches still need context.

1. **Em dashes.** Do not use them in editable prose. Use a comma, a period, parentheses, or a colon. For ranges and arrows use `-` and `->`.
2. **Unicode arrows and symbols in prose.** Use `->`, `=>`, `~`, `x` for ordinary prose uses of `→`, `⇒`, `≈`, `×`. Preserve mathematical notation, including inline expressions.
3. **Sycophancy openers.** "You're absolutely right", "Great question", "Excellent point", "Good catch!" as a reflex. If the person is right, show it by acting on the correction, or state specifically what they got right.
4. **The negation-contrast.** "That's not X, it's Y." / "This isn't just X. It's Y." / "less about X than Y" / "The real X is Y". State Y. Delete X when it adds no information; if it supplies a necessary distinction, keep that distinction in its own sentence.
5. **Fake candor framing.** "Let me be straight with you", "I'll be honest", "honest take", "to be frank". Everything you write is presumed honest; announcing it implies the rest wasn't.
6. **Praise inflation for generated artifacts.** "This is an unusually disciplined implementation", "remarkably clean", "impressively thorough". Describe what the artifact does and where it fails. Praise adjectives about AI output are noise at best.
7. **Load-bearing metaphor kit.** "load-bearing", "seam"/"seams", "scaffolding" (non-literal), "the connective tissue", "north star", "gold mine". Replace these stock metaphors with the actual relationship. Keep other metaphors only when they explain something; avoid reusing one across unrelated results.
8. **Mic-drop closers.** The punchy one-line paragraph ender designed to be quoted. End on the fact or the ask instead.

## Constructions to rewrite

Judgment required. Full catalog with before/after pairs in [references/constructions.md](references/constructions.md).

- Throat-clearing: "It's worth noting that", "Importantly,", "Interestingly,", "Here's the thing". Delete the phrase; keep the sentence.
- Meta-narration: "Let me walk through", "I'll now explain". Just walk through it.
- Tricolon padding: three parallel items where two (or one) carry the content. Cut to the ones that matter.
- Engineered symmetry: counted headings, manufactured lesson counts, and mirror sentences that make different mechanisms sound equivalent. Let the content determine the list and preserve qualifications in comparisons.
- Labels before observations ("**Value:** ...", "The diagnosis is a coordination failure") when the label replaces an explanation or repeats it. State the observation. Keep labels that readers use to scan, compare, or identify a defined category.
- Delayed subjects: "The sixth is not", "the one gap that matters". Name the row, result, or condition from context; keep pronouns and ellipsis when their referents are already clear.
- Coy or abstract headings: "The one gap that clears the bar", "Compatibility implications". Name the section's topic or finding so the heading works in a table of contents.
- Intensity hedges: "genuinely", "honestly", "frankly", "quite", "really". Delete; the sentence keeps its meaning.
- Vague amplifiers: "significantly", "dramatically", "massively" with no number attached. Give the number or drop the claim.
- Coinage tics: "X-adjacent", "Y-shaped", "Z-flavored". Name the actual relationship.
- Anthropomorphized rhetoric: "the numbers tell a story", "this code wants to be a library". Fine in speech, slop in writing. (Ordinary technical subjects are exempt: "the function returns", "the parser rejects".)
- Invented objections: "That is not an omission", "not every conceivable case". State the reason or actual scope; address real objections when the reader needs the answer.
- Slogan headings and moralized precision: "Structure beats tuning", "honest validation". Name the finding or the property that makes the validation useful.
- Empty connections and vague authority: "highlighting its potential", "studies have shown". State the supported connection or cite an available verified source; do not invent evidence.
- User instructions phrased as descriptions of keys or buttons: "Enter opens it", "the Retry button runs the job again". Say what to do: "Enter to open", "Click Retry to run the job again". Keep ordinary descriptions of system behavior. See [the examples and scope](references/constructions.md#user-instructions-phrased-as-behavior-descriptions).
- Summary pivots: "So:", "In short,", "Bottom line:", "The upshot:". Cut redundant restatements; retain summaries that help the reader navigate a long argument.
- Both-sides reflex: a "That said," / "To be fair," appended to every judgment. Keep one only when the counterpoint changes what the reader should do.
- Compressed syntax: unfamiliar noun stacks, missing connectors, and long asides between subject and verb. Expand them when that makes the relationship easier to read; fewer words are not always clearer.
- Unsupported certainty: "provably safe", "nothing can fail", "fully verified" without the proof, scope, or check. State what the evidence establishes. Keep precise verification terms when the check supports them.
- Unsupported hedging: "only a few" when the count is zero, or "mostly" when the claim covers every case. Preserve the supported quantity and scope; do not imply exceptions merely to sound cautious. Keep real uncertainty and limits on what was checked. See [hedges that change quantity or scope](references/constructions.md#hedges-that-change-quantity-or-scope).

## Model-specific tics

Curated lists in [references/phrases.md](references/phrases.md), split by family:

- **Opus-era tics**: "You're absolutely right!", "Perfect!", "Certainly!", completion summaries studded with checkmarks, "production-ready", "battle-tested", "This should now work correctly".
- **Fable-era tics**: "load-bearing", "honest take", negation-contrast chains, "on the merits", "directionally right", "the calculus", "cuts the other way", "advocacy-adjacent"-style coinages, bold-topic-sentence paragraphs, "Say the word and I'll...".
- **Cross-model lexical slop** (from slop-forensics essay data): "delve", "crucial role", "pivotal role", "extends beyond", "leverage" (verb), "seamless", "robust", "actionable", "underscores" (verb), "testament to", "landscape" (abstract), "streamline", "foster", "empower".

## The pass

1. Context pass: identify what the intended reader needs to learn or do. If the point is unclear, identify the missing claim; sentence edits alone will not supply it. Restructure only within the requested scope. For replies, use the visible conversation to avoid repeating agreed background. For standalone documentation, check that the text makes sense without knowing the previous version.
2. Search pass: resolve [references/greps.txt](references/greps.txt) relative to this skill directory, then run `rg -n -i -f /absolute/path/to/fix-slop/references/greps.txt draft.md`. For text already in the conversation, inspect it directly. Fix each hit or consciously keep it; the patterns flag candidates for review. A clean scan does not replace reading.
3. Construction pass: read the relevant catalog entries and inspect each paragraph for padding, staged objections, unsupported connections, or lost qualifications. Include titles, headings, opening sentences, and closers. A paragraph may need no edits.
4. Repetition pass for longer drafts: look across paragraphs for repeated metaphors, sentence openings, fragment runs, question-and-answer staging, roadmaps, caveats, and recaps. Cut duplication that adds no context or navigation value; do not mechanically vary established terminology or impose uniform sentence lengths.
5. Read-aloud and meaning pass: rewrite press-release cadence and awkward compression, then compare claims with the original. Check names, numbers, quotations, citations, link targets, negations, rankings, scope, simultaneity, and conditions attached to hedges. "The largest" and "one of the largest" make different claims. Preserve confidence where the evidence supports it.
6. Done when: no applicable hard-ban hits remain, kept flags have a reason, and the edit preserves the substance and voice. Report contradictions or unsupported inferences encountered during the edit instead of silently choosing a factual correction. A style pass does not require new evidence for every uncited factual statement.

## What this skill does not do

It does not shorten for its own sake, add informality, inject personality, or soften supported claims. The goal is clear, precise prose in the author's register. If the input is already clean, say so and change nothing.
