# Editable PowerPoint patterns

Use the [PowerPoint workflow](references/pptx.md) for an existing deck. For a new deck, this four-slide example combines a question, a native chart, a short derivation and a native table. All values come from linear interpolation of $y=x^2$ on the unit interval.

## Choose a layout

| Audience need | Layout and speaker cue |
|---|---|
| Understand the question | Put the question below the title. Give the function and domain, then ask the audience to predict the change. |
| Read a result | Place the chart on the left and a single observation on the right. Keep the axes legible and the explanation clear of the plot. |
| Follow a method | Put the assumptions above the first equation. Explain one algebraic step at a time in the notes. |
| Compare exact values | Align the numbers by column and name the two rows to compare. End with the scope of the conclusion. |

For a longer talk, use a short section heading when the question changes. Put references and optional calculations after the conclusion. For borrowed material, cite the source alongside the exhibit and include a full reference in the deck.

## Working example

Save the block as `interpolation.cjs` in a project with Node.js and PptxGenJS 4.0.1. Run `node interpolation.cjs` in a fresh output directory. The script writes `interpolation.pptx`. Positions are in inches and type sizes are in points.

The example requests DejaVu Serif and Computer Modern by name. It does not embed them. Check the family names that PowerPoint shows on the presentation computer and adjust `data` and `math` to match the installed faces. The fonts embedded in the HTML demo are local to that file.

```javascript
const pptxgen = require("pptxgenjs");
const deck = new pptxgen();
deck.layout = "LAYOUT_WIDE"; // 13 1/3 × 7 1/2 inches
deck.title = "Linear interpolation of a quadratic";
deck.author = "academic-slides";

const ink = "181B20", blue = "21568E", gray = "50565D";
const data = "DejaVu Serif", math = "Computer Modern";
const formula = text => ({ text, options: { fontFace: math } });

function text(slide, value, x, y, w, h, style = {}) {
  slide.addText(value, {
    x, y, w, h, margin: 0, fontFace: "Arial", fontSize: 23,
    color: ink, valign: "middle", ...style
  });
}
function page(title, notes) {
  const slide = deck.addSlide();
  text(slide, title, 0.7, 0.4, 11.9, 0.8, { fontSize: 28, bold: true });
  slide.addNotes(notes);
  return slide;
}

// Question
const intro = deck.addSlide();
text(intro, "Numerical analysis", 0.8, 1, 11.7, 0.5, { color: gray });
text(intro, "Linear interpolation of a quadratic", 0.8, 2, 11.7, 1,
     { fontSize: 39, bold: true });
text(intro, "What happens to the largest gap when we halve the spacing?",
     0.8, 3.5, 11.7, 0.9, { fontSize: 26 });
text(intro, "y = x²,   0 ≤ x ≤ 1", 0.8, 5.2, 11.7, 0.7,
     { fontFace: math, fontSize: 27, color: blue, objectName: "Eq01" });
intro.addNotes("Connect adjacent samples with straight lines. Ask for a prediction.\n" +
               "Eq01   y=x^2,\\quad 0\\le x\\le 1");

// Figure and interpretation
const graph = page("The largest gap occurs at the midpoint",
  "For one interval the line is y = x. The dots show five evaluations. " +
  "The next slide proves where the maximum lies.\nEq02   x-x^2");
const xs = [0, 0.25, 0.5, 0.75, 1];
graph.addChart(deck.ChartType.line, [{
  name: "Vertical gap", labels: xs.map(String), values: xs.map(x => x - x*x)
}], {
  x: 0.6, y: 1.6, w: 7.1, h: 4.8, showLegend: false,
  chartColors: [blue], lineSize: 0, lineDataSymbol: "circle", lineDataSymbolSize: 10,
  catAxisLabelFontFace: data, valAxisLabelFontFace: data,
  catAxisLabelFontSize: 16, valAxisLabelFontSize: 16,
  showCatAxisTitle: true, catAxisTitle: "x", catAxisTitleFontFace: math,
  catAxisTitleFontSize: 19, showValAxisTitle: true, valAxisTitle: "Vertical gap",
  valAxisTitleFontFace: data, valAxisTitleFontSize: 16,
  valAxisMinVal: 0, valAxisMaxVal: 0.3, valAxisMajorUnit: 0.1
});
text(graph, "With one interval, the gap is", 8.1, 2, 4.5, 1);
text(graph, "x − x²", 8.1, 3.15, 4.5, 0.8,
     { fontFace: math, fontSize: 32, color: blue, objectName: "Eq02" });
text(graph, "At the midpoint the gap reaches 0.25.", 8.1, 4.4, 4.5, 1.4);

// Derivation
const proof = page("The peak gap depends on the square of the spacing",
  "L joins the endpoints of the interval. The product peaks when both factors " +
  "equal half the interval width.\nEq03   L(x)-x^2=(x-a)(b-x)\n" +
  "Eq04   (h/2)^2=h^2/4");
text(proof, [
  { text: "On an interval from " }, formula("a"), { text: " to " }, formula("b"),
  { text: ", let " }, formula("L"), { text: " be the line through the two samples." }
],
     0.7, 1.5, 11.9, 1);
text(proof, "L(x) − x² = (x − a)(b − x)", 0.7, 2.6, 11.9, 0.9,
     { fontFace: math, fontSize: 30, objectName: "Eq03" });
text(proof, [
  { text: "The two factors are nonnegative. Their sum is the width " },
  formula("h"), { text: "." }
],
     0.7, 3.75, 11.9, 0.9);
text(proof, "At the midpoint both factors equal half the width. The maximum is",
     0.7, 4.7, 11.9, 0.9);
text(proof, "(h / 2)² = h² / 4", 0.7, 5.75, 11.9, 0.9,
     { fontFace: math, fontSize: 30, color: blue, objectName: "Eq04" });

// Numerical comparison and scope
const result = page("Halving the spacing cuts the peak gap by 75%",
  "Compare two and four intervals. The maximum falls from 0.0625 to 0.015625. " +
  "The coefficient depends on the function. Leave this comparison up for questions.");
text(result, "We divide the unit interval into equal parts.", 0.7, 1.4, 11.9, 0.7);
const rows = [1, 2, 4, 8].map(n => [n, 1/n, 1/(4*n*n)].map(String));
const header = [
  ["Intervals", "n"], ["Spacing", "h"], ["Maximum gap", "h² / 4"]
].map(([label, expression]) => ({
  text: [{ text: label + " " }, formula(expression)],
  options: { fontFace: "Arial", bold: true, color: blue }
}));
result.addTable([header, ...rows], {
  x: 0.7, y: 2.4, w: 11.9, colW: [3.1, 3.5, 5.3], rowH: 0.61,
  fontFace: data, fontSize: 21, color: ink, margin: 0.08,
  align: "right", valign: "middle", autoPage: false,
  border: { type: "solid", pt: 0.6, color: "CCD1D6" }
});
text(result, "The exact coefficient applies to this quadratic. Other curves can differ.",
     0.7, 5.85, 11.9, 0.95, { fontSize: 21 });

deck.writeFile({ fileName: "interpolation.pptx" }).catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

## Finish the equations and inspect the deck

The named objects `Eq01` through `Eq04` are editable text boxes. Each slide’s notes pair the object name with its TeX source. For a typeset formula, use the source in IguanaTeX or insert a native PowerPoint equation with the supported TeX input. Replace the matching box in place, then save, reopen and test editing the equation. Until then, describe the deliverable as editable text.

- Check that the target computer has the requested fonts and all required glyphs. Inspect superscripts, the minus sign and the inequality signs. In the table, verify that the entire formula $h^2/4$ uses your chosen `math` font and the values below it use your `data` font.
- In the chart, five evenly spaced samples support a category axis. Use a numeric scatter axis for unequal spacing. Verify the embedded worksheet and the midpoint value of 0.25.
- Read the table at presentation scale. Going from two to four intervals should change the peak gap from 0.0625 to 0.015625. The data are computed directly from the spacing, independently of the chart samples.
- Confirm that each note follows the right slide. Share speaker notes only when intended.
