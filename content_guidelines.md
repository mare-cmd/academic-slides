# From a research question to a talk

## Start with the decision the audience should be able to make

Read the abstract, figures and conclusion together. Write a working answer in one sentence. Then identify the one observation or algebraic step that most directly supports it. If there is no such evidence, frame the talk around a question, a method or the next experiment.

For a short technical talk, try this sequence.

| Slide | What the audience needs | Example from the interpolation demo |
| --- | --- | --- |
| Question | A choice, prediction or unresolved discrepancy | How much does halving the sample spacing help? |
| Method | Assumptions and the quantity being compared | Join adjacent samples of a parabola with straight lines. |
| Evidence | A visible link between the input and the outcome | Change the spacing and watch the gap shrink. |
| Comparison | Values that let the audience check the claim | Compare the maximum errors for two and four intervals. |
| Conclusion | The answer and its range of validity | On this parabola the maximum gap falls to one quarter. |

An audience already familiar with the method may need the result first. For a thesis defense, spend more time on why the baseline is appropriate and which alternative explanations the data rule out. Place derivations and sensitivity checks that are only needed for questions in an appendix.

## Make claims easy to audit

- Use a question for open work and a sentence for an established result. Read the headings in order. If the conclusion needs a fact that never appears, add the evidence or narrow the claim.
- Keep the comparison fair. Match units, observation windows, initial conditions and normalization across panels. Explain any deliberate difference beside the plot.
- A rate needs a denominator. An average needs its population and, when relevant, uncertainty. Name the baseline and distinguish a relative change from a change in percentage points.
- For a proposed method, separate the design objective from measured performance. For simulations, state the model and tested range. A single successful run illustrates behavior within that setting.
- Use enough precision to resolve the comparison. If a displayed number rounds to zero, give the bound or use scientific notation.

## Work with figures and equations

Prefer a plot for a trend and a table for a lookup. For repeated comparisons, keep colors and line styles consistent. Align time axes and label changed scales. Reserve space for units, a readable legend and a concise source. Avoid repeating a slide heading above the same graph.

Introduce symbols before asking the audience to interpret an equation. Show the relevant transition and explain its significance. For the demo, the error on an interval is a product of two distances to its ends. At the midpoint each is half the width. This gives a geometric reason for the square in the final formula.

When an interactive control changes a figure, select a useful default for printing and give the audience a way to check the numerical result. For a static alternative, show the two settings side by side.

## Preserve attribution

Put the source next to borrowed data, a figure or a quotation. Give enough information to locate it, such as author, year and figure number. For a redrawn figure, identify what was replotted or transformed. Put full citations in the references. Never invent a citation to fill a layout.

Keep a private mapping from each result to its input or calculation when the work requires reproducibility. A public deck should include only paths, links and data cleared for that audience.

## Rehearse and revise

Read a draft aloud against the time available. Protect the main result and its scope. If time runs short, move optional background and algebra to backup slides before shrinking the type. Use a short pause or a prediction question before an interactive reveal.

Speaker notes can explain why an assumption matters, identify the feature to point at, or cue the next change in the plot. Preserve the presenter's own wording when requested. End the main sequence with a substantive answer that will still be visible during questions.
