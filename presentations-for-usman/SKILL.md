---
name: presentations-for-usman
description: Apply Usman's presentation preferences when planning, designing, editing, or reviewing talks, slide decks, and individual slides. Covers narrative, typography, quantitative titles, figures, and alignment across presentation formats.
---

# Presentations for Usman

Use [the shared style guide](../style-for-usman/SKILL.md) for general design principles. Apply the more specific guidance here to slides. Preserve the existing format when editing a deck. Choose the tool and aspect ratio to suit the presentation.

## Preserve Usman's narration

Treat Usman's narration, suggested text, and approved copy as the starting text for the slides. Preserve his argument, sequence, emphasis, examples, and wording. This applies throughout the deck, including rough dictation. Fix obvious transcription slips and punctuation lightly. Keep approved copy verbatim unless he asks for edits.

When asked for design variations, vary the design and keep the copy fixed. If the text feels crowded, change the layout or split the slide first. If a rewrite, omission, or move to speaker notes would help, show it separately as a proposal and keep the original until Usman chooses. Approval of a layout does not imply approval of new wording.

Before showing the slides, compare them with the source narration. Check for dropped points, added claims, and places where a generic summary has displaced his phrasing.

## Comparing slide designs

When exploring alternatives, show 4–6 versions of the same slide in one image, labeled A–D or A–F outside the slides. Keep the wording, data, and scale fixed. Vary one design choice at a time where possible. Use a 2×2 or 3×2 layout and check legibility at viewing size. Shortlist larger sets instead of showing nine or more at once. Carry the preferred elements into the next round.

## Argument

- Read the sequence as a talk. Identify what each slide adds and why it follows the previous one. Use a recap only when it helps the audience make a conceptual transition.
- Cut repeated claims, redundant captions, and takeaway boxes that paraphrase the evidence. Keep enough setup to interpret each result.
- Keep equations when they communicate the idea precisely. Explain the intuition and split substantial results across slides before cutting technical substance.

## Plain title slides

Use [M5, the approved example](references/plain-title-m5.png), as the default for plain title slides. Center the title and byline together as a group near the middle of a white slide. Keep the byline close to the title, with generous space above and below the group.

Use Avenir Next Medium when available, with a charcoal title and a gray byline just under half the title size. Break the title at a natural phrase boundary. Keep the title upright and uniform in size. Omit accents, rules, graphics, and extra text unless requested.

## Opening with an example

When a short example can demonstrate the central idea, consider [D, the overeager agent opening](references/overeager-agent-opening.png). Keep the title and presenter on the left. Use the contrasting right panel for a brief exchange. Start with a plausible request, let the response escalate, and save the highlight for the final line. Here the agent volunteers to give the very talk the audience is attending.

Use humor when it helps the audience understand the topic. Make clear when an exchange is fictional and keep it distinct from observed evidence.

## Structural color and inline emphasis

Use color for visual structure. Titles, section headings, bullet markers, and shaded section backgrounds can carry color even when all body text is neutral. For contrasting sections, a preferred treatment is deep teal (#006D6F) on pale mint (#E6F2EF) and cardinal red (#8C1515) on blush (#F7E5E1). Keep the wording and layout clear without relying on color alone.

**Default to monochromatic inline text.** Within a sentence or heading, introduce color or highlighting selectively when it helps the audience:

- Identify the central quantitative finding.
- Distinguish between closely related concepts or contrasting conditions.
- Locate the specific part of a figure, equation, or quotation being discussed.

Avoid highlighting text merely because it is important, concludes a thought, or advances the narrative. Many slides should have no inline highlighting.

## Typography consistency (mandatory)

- Set a single fixed heading size for all content slides, including the appendix. Never resize headings slide by slide. Title slides may use a separate, larger size.
- Define fixed sizes for body text, section headings, captions, and footnotes. Use the same size for each role throughout the deck.
- Let long headings wrap naturally onto two lines at the standard size. Adjust the layout first. If rewording is needed, follow the narration guidance above. Never shrink a heading to fit.
- Before delivery, verify sizes programmatically across the deck by text role, including every heading run. Check the source or render calls when the export contains rasterized text. Inspect the rendered slides for overflow.

## Headings

- Use a large, direct heading. For a quantitative result, state the magnitude when informative. A headline can give the ratio while the figure shows the underlying rates.
- **Always use one font size throughout each slide heading.** Every line, word, number, and emphasized span must use the deck's content heading size. Disable per-line auto-fit.
- Keep slide headings upright. Never italicize them. When emphasis is warranted, use color, bold weight, or a full-height background highlight on the specific phrase or magnitude.
- For heading highlights, prefer cardinal red (#8C1515) on blush (#F7E5E1), then white on cardinal red, then charcoal (#282724) on warm yellow (#FFE699). Never use a low marker or partial-height highlight behind the bottom of the letters.

## Figures and layout

- Always frame screenshots with a prominent solid black border on all four sides. Keep it clearly visible at presentation size. For a paper screenshot, include the title, authors, and their affiliations in the crop. Check that every affiliation is legible and no text is clipped.

- For symmetric comparisons, center the heading over the figure. Center each prominent number over its own chart. Halfway between left and center is a close second, with flush left the last choice.
- For parallel labels, prefer regular-weight text with a full-height highlight on just the distinguishing words. Match each highlight to its chart series, such as cardinal on blush and dark gray on light gray. Keep the shared wording plain. For example, highlight “With” and “Without” and retain “an overeagerness flag” in both labels.
- A shared figure heading also works if each group label makes sense on its own. Use “Flagged for overeagerness” and “No overeagerness flag”. Avoid standalone “With” and “Without”, especially when the outcome is also a flag.
- Start with a Stanford-inspired palette of white, warm charcoal (#282724), cardinal red (#8C1515), and neutral gray (#626361). Reserve the strongest contrast for the central result.
- Give the main figure a subtly bounded, warm gray background (#F6F5F2). Put labels close to their evidence. For simple proportion comparisons, consider paired waffle charts with prominent percentages and identical grids.
- **Avoid forced early line breaks.** Let prose wrap naturally across the full available width. Do not manually terminate lines for aesthetic balance or to group related phrases. Reserve explicit line breaks for intentional paragraph boundaries.
- Use spare space to enlarge the main figure, equation, or text. Balance the outer margins and check for unused space at the bottom.
- Align parallel elements precisely, match heights for paired boxes, and keep unchanged content stationary across reveals. Align citations with the page number when present.

## References and provenance

Include references that are meaningful to the audience, such as an author and publication year. Never clutter slides with internal identifiers, transcript IDs, file paths, repository names, hashes, or other implementation-specific provenance unless these are themselves relevant to the discussion.

## Review

Inspect every rendered slide at presentation size for clipping, spacing, legibility, and emphasis. Check adjacent slides for unintended shifts and read the titles in sequence to catch gaps and repetition.
