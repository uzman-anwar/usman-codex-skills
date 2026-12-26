---
name: plotting-for-usman
description: Create or revise research figures for Usman using his preferred visual style and presentation conventions.
---

I’d make it a short skill containing these rules:

- **Match the document.** Read the surrounding text. Use your exact model names, terminology, and scientific concepts.
- **Keep figure text minimal.** Title, axis labels, ticks, and a necessary legend. Put explanations, methods, and caveats in surrounding prose.
- **Use a restrained, green-led palette.** Pale sage `#C4D9CB` for bases, teal `#008B78` for the focal result, navy `#2E4780` for teachers, violet `#8064C4` for another comparison. Keep identities consistent across figures.
- **Use clean typography.** Inter, falling back to DejaVu Sans. Short, left-aligned semibold titles; regular labels. Size everything for the final displayed figure.
- **Prefer straightforward comparisons.** Grouped bars for discrete results; lines for training trajectories. Put related outcomes side by side.
- **Show teachers as dotted horizontal references when appropriate.** Use teacher bars when values vary across categories and that makes comparison clearer.
- **Emphasize changes when that answers the question.** Use a pale base segment and a colored change segment; represent decreases explicitly. Sort categories by effect size when the question concerns which changed most.
- **Keep the canvas clean.** White background, light horizontal gridlines, unboxed legends, no decorative effects. Start bar axes at zero.
- **Preserve quantitative meaning.** Make units and comparison baselines clear. Preserve measured uncertainty and explain it outside the image.
- **Reuse and inspect.** Generate from saved results using existing plotting code. Export PNG plus SVG/PDF, then inspect at the actual article width for readability and clipping.

I’d distinguish your explicit preferences from general production practices, and keep project-specific model names, benchmarks, and fixed bar counts out of the skill.
