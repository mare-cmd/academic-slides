---
name: academic-slides
description: Create or revise research talks, seminar slides and thesis defenses as editable PowerPoint decks or standalone HTML with speaker notes, an audience window and print layouts. Use for academic slide outlines, figures, equations, bilingual talks and presentation QA. 研究発表・ゼミ・学位審査のスライドを作成・改訂する．
license: MIT. The embedded fonts in the HTML examples have separate notices.
---

# Academic Slides

Work in the requested language. Preserve a supplied template, slide size, terminology and manual edits. For a revision, inspect the current deliverable and compare it with the regeneration source before replacing any part of it.

## Choose the deliverable

- For an outline or critique, work from the existing argument and [content guide](content_guidelines.md). A small edit can stay local to the slide.
- For an editable presentation, follow the [PowerPoint workflow](references/pptx.md). It covers existing notes, native objects, IguanaTeX and the TeX handoff.
- For a browser presentation, follow the [HTML workflow](references/html.md). Copy the [English template](docs/index.html) or [Japanese template](docs/ja.html) to the requested output directory. Both work offline.
- For both formats, use the same slide order, evidence, figure labels and notes. Check both renders separately.

If the format is open, use the context. Choose PPTX for collaborative editing in PowerPoint and HTML for interactive plots or browser-based talks. Clarify only choices that would materially change the result.

## Build the talk

1. Identify the audience, speaking time, main question and the strongest answer supported by the supplied material. Check what has been measured, simulated, proposed or left uncertain.
2. Give each result slide a claim and an exhibit that supports it. Keep related panels together when comparing them is the point. Use the [content guide](content_guidelines.md) to handle timing, citations and scope.
3. Check units, signs, dates, denominators, rounding and source locations against the inputs. Keep gaps explicit. Never turn template numbers into research results.
4. Keep notes with their slides. For an excerpt, map the original slide order, including covers and hidden slides. Distinguish imported notes from newly written remarks.

## Design and verification

Use a white 16:9 canvas, near-black type and one blue accent by default. Reserve a second color for a meaningful distinction. Mark comparisons with labels, line styles or symbols as well as color. A graph on the left and the inference on the right is a useful starting point.

Users can freely change any font, including for a single element. Apply their choices only where requested and respect supplied templates and venue requirements. Use the following defaults for unspecified roles across PowerPoint, HTML and new figures.

- Use a readable Gothic (sans-serif) face for Japanese headings and body text. Use a readable sans-serif for other prose.
- Use `DejaVu Serif` for Latin letters and digits in figures and charts, including tick labels and legends, and for numeric table values.
- Use `Computer Modern` for entire mathematical expressions, including variables, digits, operators and indices. This takes precedence inside figures, charts and tables. For example, use it for the entire column formula $h^2/4$ and use DejaVu Serif for the value 0.0625 below it.
- In Matplotlib, set `font.family="DejaVu Serif"` and `mathtext.fontset="cm"`. Mark formulas with `$...$` and select a Japanese Gothic font for Japanese labels.

Start around 24–28 pt for titles, 20 pt for body text, 16–18 pt for axes and 12–14 pt for citations. Verify the rendered fonts and glyphs at presentation size.

Open the saved result. Check every page for clipping, overlap, incorrect glyphs, illegible legends and unwanted example content. Verify the format-specific behavior in the appropriate reference. Report the outputs, checks performed and any remaining manual steps or untested environments.
