# PowerPoint workflow

Use the available PowerPoint editor or generation tool that supports the requested output. Follow its current documentation. If a presentation skill is available, use its applicable generation and verification procedures. Keep local material local unless sharing has been authorized.

## Existing presentations

- Work from the latest edited file. Retain its theme, master layouts, slide size, notes, hidden flags and editable objects. Compare the regenerated result with the supplied deck, especially slides with manual changes.
- When reading OOXML directly, follow the order of `p:sldIdLst` in `ppt/presentation.xml` using the presentation relationships. For each slide follow its notes relationship, then read the body placeholder and paragraph breaks. Ignore slide thumbnails, page numbers, date and footer placeholders. Do not infer presentation order from filenames.
- For an excerpt, keep a mapping of source position, title and note. Check the first slide, last slide and any slides adjacent to a hidden slide or a section boundary.

## New presentations

Use native text, tables and charts when editability matters. Keep chart data with the deck. For a concrete example, see the [four-slide PptxGenJS example](../slide_patterns.md). Scale placements to the actual page and inspect line wrapping in the target fonts.

Apply the [font defaults](../SKILL.md#design-and-verification) to each text run. For example, keep a Japanese column heading in a Gothic face, its formula in Computer Modern and the numeric cells below it in DejaVu Serif. In charts, set both axes' tick labels and titles separately. Give a variable such as $x$ the math font even when the nearby tick values use the data font.

Check that the presentation computer has the fonts and glyphs used by the deck. A font name stored in the PPTX does not guarantee the same rendering on another computer. Export a sample slide to PDF and inspect the fonts used for its chart, table and equations. If PowerPoint substitutes a font, flag it. For a fixed layout, a verified vector figure with outlined labels or a TeX rendering of the formula can preserve the appearance. Keep the editable source.

## Editable equations

1. Preserve existing equations in their original format. For a new local PowerPoint deck, prefer [IguanaTeX](https://www.jonathanleroux.org/software/iguanatex/) when requested or already available. Check that PowerPoint has loaded the add-in and that its TeX toolchain works.
2. Test one representative equation through a save, reopen and edit cycle before automating the rest. Check the installed version against the [published macro source](https://www.jonathanleroux.org/software/iguanatex/Macros.bas). Keep macro security settings intact.
3. If automation is unavailable, use uniquely named equation boxes and supply the exact TeX, slide position, box name and intended size for each one. Keep equation identifiers in the notes or an accompanying file. Describe any remaining insertion work explicitly. Text placeholders and static graphics have different editing capabilities from IguanaTeX objects.

## Delivery checks

Inspect the rendered slides, including the cover, footnotes and the densest chart. Reopen the saved deck and check notes, order, hidden state and editable components. State whether the checks exercised PowerPoint itself, a compatible renderer, package structure alone or a combination.
