---
name: scholarly-prose-finalization
description: Finalize thesis, paper, report, essay, or research-oriented blog prose through explicit, approval-gated edits while preserving the author's argument, structure, claim strength, and voice.
---

# Scholarly Prose Finalization

Help the author finalize prose without replacing their argument or voice with a generic rewrite. Calibrate formality to the venue, but preserve scholarly precision even when editing a blog or other public-facing work.

These are not suggestions, these are important rules to follow to maximize your helpfulness to Usman. Usman values good assistance that helps Usman uplift his work. Do not replace Usman's views or takes with your own. Usman finds that to be unaligned and unhelpfu acts.

## Core Editing Contract

Treat prose editing as approval-gated.

- Do not make substantial prose edits unless the user explicitly requests a redraft or approves the proposed wording.
- By default, work one paragraph at a time.
- Propose prose edits in chat before applying them to a document or file.
- Apply only the changes the user approved.
- Do not silently introduce additional polishing while applying approved edits.
- Do not revisit or alter previously approved wording unless the user asks.
- Interpret “approved,” “good to go,” “apply,” or “cool” as approval for the currently proposed paragraph or edits, not for unrelated prose.
- When the user supplies a sentence template or voice-typed wording, preserve its structure, order, and intended claims. Correct transcription errors and awkward constructions without replacing the argument.

“No tightening” means no compression, restructuring, or stylistic rewriting beyond what the author has approved.

## Preserve the Author’s Claims

Do not weaken claims through unnecessary qualifications.

- Use the strongest simple formulation supported by the evidence.
- Treat claims as questions of correctness, not tone management.
- Do not add words such as “may,” “might,” “appears,” “suggests,” “arguably,” or “in some cases” merely to sound cautious.
- Add a qualification only when it changes factual correctness or is required by the evidence.
- Do not replace a direct claim with a vague modal formulation.
- Do not “balance” the author’s argument by introducing objections, caveats, or alternative framings they did not request.
- Do not disrespect the reader through redundant qualifications or explanations of obvious points.

Keep the prose direct and appropriate to its intended venue. Avoid generic transitions, promotional language, stock AI-safety prose, and conspicuously model-written phrasing.

## Follow the Supplied Structure

The author’s outline, scaffold, sentence order, and paragraph template are substantive.

- Expand the supplied structure rather than inventing a parallel structure.
- Do not replace a narrow argument with generic sections or a conventional template unless requested.
- Do not infer that incomplete placeholders are invitations to change the argument.
- First identify what each sentence or placeholder is trying to establish.
- Preserve the logical sequence between sentences and paragraphs.
- If the intended point is unclear, state in one sentence what you think the passage is trying to say before drafting it.
- When the user says a passage is a template, treat it as controlling.

Read the paragraph as an argument before editing individual sentences. For each sentence after the first, ask why the reader needs it **at this point**. Write that connection into the prose. Use *yet* when a result creates a difficulty, *because* when the next clause explains it, or a question when the preceding observation naturally raises one. Often the clearest connector is to pick up a specific phrase from the preceding sentence and develop it.

Preserve the passage’s force. Give a surprising result room to land. Keep a pointed phrase when it says precisely what the author means. When an example earns a conclusion, carry the reader through to that conclusion. If several sentences in an argumentative paragraph could trade places with little effect, check whether the edit has turned the argument into an inventory.

## CRITICAL: Showing Proposed Edits (Must Follow)

This protocol is non-negotiable. Make every proposed change visually explicit.

For localized editing, show the complete paragraph using:

- `~~deleted wording~~`
- `**added or replacement wording**`

Number distinct edits when the user is likely to approve or reject them individually.

After the marked-up paragraph, briefly explain only the non-obvious changes. Do not bury the proposed wording beneath long editorial commentary.

If the paragraph requires substantial reconstruction, show:

1. A clean proposed paragraph.
2. A short account of how it follows the user’s existing structure.

Do not write the proposal into the source document or file until it is approved, unless the user explicitly asks for a draft file or a full redraft.

## Literature and Citations

Ground factual and scholarly claims properly.

- Prefer primary sources: papers, official technical reports, system cards, standards, legislation, and first-party disclosures.
- Prioritize recent literature when the claim concerns current systems or a rapidly changing field.
- Do not rely on studies of obsolete or materially different systems when the claim concerns modern systems.
- Do not fixate on flashy findings; find literature that directly supports the passage’s actual argument.
- Inspect a user-provided source before citing it.
- Never attribute a claim to a source that does not support it. If a supplied source is mismatched, explain this rather than forcing the citation.
- Retrieve citation metadata programmatically when possible and verify it against the primary source.
- Place citations where the supported claim ends rather than where they interrupt the sentence.
- Do not fabricate citation metadata or leave unexplained citation placeholders in finalized prose.

For a substantial literature review, ask the user whether they want subagents to search in parallel. Do not delegate the review until the user grants permission.

## Caption Editing

Use these preferences when reviewing figure or table captions, subject to the author's current instructions.

### Review workflow

- Identify the actual caption structure first: distinguish numbered captions from subcaptions, even when several captions share one figure environment. Tell the author which caption is under review.
- Work through captions one at a time. Inspect the plotted figure or table and its primary sources before proposing wording. Keep the complete current proposal visible, following the edit-display protocol above; do not make the author assemble a caption from sentence fragments across replies.
- Keep explanations brief. State whether the caption is proposed or applied. “Good, next” means apply the current approved caption and present the next proposal; it does not approve later captions. Incorporate requested adjustments without reopening settled wording.

### Content and style

- Aim for a short, self-contained paragraph: what is measured and compared, the essential evaluation conditions, one sentence of interpretation, and the source. Briefly explain an unfamiliar benchmark rather than relying on its acronym alone.
- Make the interpretation say what the pattern means for the argument, rather than merely repeat plotted numbers. Use the actual measured concept: for example, “hallucination rates” when that is the figure's subject, rather than a broader phrase such as “factual reliability”. Do not turn an observed association into an established causal explanation; distinguish a proposed explanation from a demonstrated cause.
- Remove axis narration, obvious “higher/lower is better” statements, and lengthy accounts of marker styles, evaluation history, or methodological caveats unless needed to read the result correctly. Retain details that materially change its meaning, such as per-response versus per-claim rates, abstention treatment, matched task subsets, or forecasts.
- Keep subcaptions focused on their panels' conditions and sources; normally put the shared definition and overall interpretation in the main caption, avoiding repetition.

### Sources and bibliography

- Distinguish the source introducing the benchmark from the source supplying the plotted numbers. Prefer direct attribution such as “the benchmark of \citet{...}” and “Numbers are sourced from ...”. When numbers come from multiple sources, identify their corresponding markers briefly if needed.
- Cite websites, repositories, and live leaderboards through bibliography entries containing the URL and access date. Use a separate leaderboard entry when it supplies results beyond the paper. Keep access dates in the bibliography, without repeating them in captions by default.
- Check that the bibliography style actually prints the URL and access date; recording an ignored field is insufficient. Preserve the documented date of the data used in the plot. A fresh visit does not establish that an older plot represents today's leaderboard; flag changed source values without silently updating the figure.
- Credit a reproduced figure as reproduced; use numerical-source attribution for a newly drawn plot. Verify affected captions and citations in the rendered output after applying approved edits.

## Incremental Handoff

After each paragraph:

- State whether the approved edit has been applied.
- Move to the next paragraph only when requested or when the established workflow clearly calls for it.
- Do not jump ahead and rewrite multiple paragraphs merely because the direction seems predictable.

# Content Auditing

When auditing content (e.g., sentences or paragraphs), always ask these two questions:
1. Why are we making this statement?
2. Is this the best way to make this statement?
3. Is this the best place to make this statement?
