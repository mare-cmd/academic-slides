# Standalone HTML workflow

Copy [docs/index.html](../docs/index.html) for English or [docs/ja.html](../docs/ja.html) for Japanese. Each is a complete HTML file. Edit a copy in the output directory. The two templates share the same slide structure and controls.

## Replace the sample

1. Update the document title, language and the slides directly inside `main#deck`. Use one top-level `section` per slide. Add a short `data-label` for the thumbnail strip and a unique heading ID. Keep the `nav` and presenter template.
2. Put speaker notes inside their slide as plain text in `template.speaker-note`. Preserve line breaks. Use `data-source` for an optional presenter-only locator. Put audience-facing credits on the slide.
3. Remove the demonstration's sections, the `script#example-content` block and the `a#language` link when creating an unrelated deck. Keep `script#presentation-runtime`. Use `style#slide-style` for slide CSS so previews inherit it. Check every ID after reordering.
4. Embed figures and fonts needed for offline use. Keep the font notices. The embedded math fonts cover a subset of glyphs. For complex notation, include a verified local vector rendering and keep the TeX source. Escape supplied text, including notes, before inserting it into HTML.

```html
<section data-label="Model" aria-labelledby="model-title">
  <h2 id="model-title">Adjacent samples define one straight segment</h2>
  <p class="lead">The endpoints determine its slope and intercept.</p>
  <template class="speaker-note">Point to the two endpoints first.</template>
</section>
```

## Apply the [font defaults](../SKILL.md#design-and-verification)

Mark numeric values with `.num`. On an all-numeric table body, put it on `tbody`. Keep prose in the surrounding font. Wrap the **whole formula** in `.math` or `.equation` so digits, operators and indices share the math font. Use `var` for variables. For example, a column can use these cells in its header and data rows.

```html
<th scope="col">Maximum error <span class="math" data-tex="h^2/4"><var>h</var><sup>2</sup> / 4</span></th>
<td class="num">0.0625</td>
```

In an inline SVG, `.chart` supplies the font for labels and ticks. Use `.variable` for an isolated variable and `.math` for an expression on a `text` or `tspan` element. Check the rendered fonts in the browser and the printed PDF when adding new symbols. The embedded subsets have limited coverage.

## Interactive figures

For a slider, add a unique `data-sync` key to an `input[type=range]`. Read the numeric state from the `slides:render` event's `detail` object. Register the listener before the runtime initializes. Set `data-watch` to the space-separated keys used by a slide so its preview updates too. A button with `data-set` and `data-value` can change the same control. The demo uses the key `level` and displays the interval count as two raised to that level.

Only expose values appropriate for the audience. The message channel carries slide indices and synchronized numbers. The file itself contains speaker notes, which anyone with the HTML can read. Use a verified PDF or remove the notes before sharing a copy that must keep them private.

## Test the result

- Open the saved file offline. Navigate with arrows, Space, Page Up/Down, Home/End, swipe or a fragment such as `#3`.
- Press **P**, select a thumbnail, then open the audience window. Test synchronized slide changes and controls, notes, next-slide preview, timer, the last slide and reopening the window. Number keys 1–9 jump to the first nine slides in presenter view.
- On an extended desktop, move the audience window to the other screen and press **F** there. A mirrored desktop shows the same view on both screens. Pop-ups must be allowed for the audience window.
- From the regular view, print to PDF with browser headers and footers off. Confirm one page per slide and check that the notes, controls and browser chrome are absent. Verify each chart at the selected values.
