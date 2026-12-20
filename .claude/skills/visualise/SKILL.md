---
name: visualise
description: Build an interactive visual explainer page for a concept, machine, process or piece of code (e.g. "/visualise how a jet engine works"). Use when the user asks to visualise, illustrate or explain something visually.
---

# /visualise

Make an interactive explainer of the topic given in the arguments: `$ARGUMENTS`

1. **Understand the topic.** If it names something in this repository (a module, a pipeline, an algorithm), read the relevant code first and visualise how *that* works. Otherwise treat it as a general concept. Fix obvious typos (e.g. "jer engine" → "jet engine").
2. **Language.** Write the page in the language the user wrote in.
3. **Build one self-contained HTML page** that shows the mechanism working:
   - a large animated diagram (SVG) of the subject, labelled in place, filling most of the first screen;
   - controls beside it (play/pause, a slider for the main variable, presets);
   - clickable parts or steps, each with a short explanation and one key figure;
   - below: the sequence as numbered steps, and key numbers as simple bars;
   - mark approximate or sample values as such; check every fact.
   - Works at 400px wide, in light and dark mode, and respects `prefers-reduced-motion`.
4. **Check it** with Playwright (no console errors, no horizontal scroll at 400px), fixing anything broken once.
5. **Deliver.** Save it in the repo as `<topic>.html`, create an artifact from it with the claude-artifacts tools if they are available, and give the user the link with a short summary of what the page shows.
