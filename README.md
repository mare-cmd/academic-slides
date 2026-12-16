# Academic Slides

**English** · [日本語](README.ja.md)

Academic Slides works with both **[Codex](#install-in-codex)** and **[Claude Code](#install-in-claude-code)**. Use the same skill to prepare a research talk, seminar or thesis defense as an editable PowerPoint deck or a single HTML file with speaker notes, a timer and a separate audience window.

**[Try the live demo](https://mare-cmd.github.io/academic-slides/)** · [Jump to the interactive plot](https://mare-cmd.github.io/academic-slides/#3) · [日本語デモ](https://mare-cmd.github.io/academic-slides/ja.html)

[![Presenter view with an interactive graph, the next slide, speaker notes, a timer and a clickable overview of five slides](assets/presenter-en.png)](https://mare-cmd.github.io/academic-slides/#3)

## Try it in a browser

What happens to the error when you halve the spacing between samples? Explore a five-slide talk about linear interpolation. The demo runs in your browser without Codex or Claude Code.

1. On [slide 3](https://mare-cmd.github.io/academic-slides/#3), drag the slider from two intervals to four. The maximum error drops from 0.0625 to 0.015625.
2. Go to slide 4 and select a different interval count in the table. Go back one slide to see the graph update.
3. Press **P**. Pick a thumbnail, then select **Open audience view**. Allow pop-ups for this page. On an extended desktop, move the new window to the projector and press **F** there. Keep the notes, clock and next slide on your own screen.

Use **←** and **→** to navigate, **1–9** to jump in presenter view and **P** to return to the regular view. To try the offline version, download [the English HTML file](https://raw.githubusercontent.com/mare-cmd/academic-slides/main/docs/index.html) or [the Japanese HTML file](https://raw.githubusercontent.com/mare-cmd/academic-slides/main/docs/ja.html) and open it locally.

> **Sharing a presentation**
>
> Anyone with the HTML file can read its notes in the source. For a handout, print the regular view to PDF with browser headers and footers off, then inspect the exported pages.

## Install in Codex

Clone the repository into your [user skills directory](https://learn.chatgpt.com/docs/build-skills). The repository root contains [SKILL.md](SKILL.md). If a skill named `academic-slides` is already installed, keep one active copy to avoid duplicate entries.

```sh
git clone https://github.com/mare-cmd/academic-slides.git "$HOME/.agents/skills/academic-slides"
```

If the skill does not appear, restart Codex. Enter one of these prompts in Codex and attach the source material.

**HTML talk**

```text
$academic-slides Turn the attached report into a seven-minute HTML talk.
Keep the figures offline, add a cue for each slide, and put the full
derivation in a backup slide. Flag any claim the report cannot support.
```

**PowerPoint revision**

```text
$academic-slides Revise the attached PowerPoint for a thesis defense.
Preserve the master, existing notes and manually edited figures.
Use IguanaTeX for new equations if available. Otherwise give me the
TeX source and mark each insertion point.
```

## Install in Claude Code

To use the skill across your local projects, run this command in a terminal. It puts [SKILL.md](SKILL.md) and the templates together in your [Claude Code personal skills directory](https://code.claude.com/docs/en/skills#choose-where-skills-load).

```sh
git clone https://github.com/mare-cmd/academic-slides.git "$HOME/.claude/skills/academic-slides"
```

For a single project, run the command from the project root with `.claude/skills/academic-slides` as the destination instead.

Open Claude Code in the folder containing your source files. Check `/skills` for `academic-slides`. If it is missing, run `/reload-skills`. Enter either example at the Claude Code prompt, replacing the file names with your own.

**HTML talk**

```text
/academic-slides Turn report.md into a seven-minute seminar talk in talk.html.
Embed the figures for offline use and add speaker notes to each slide.
```

**PowerPoint revision**

```text
/academic-slides Revise draft.pptx for a thesis defense and save it as defense.pptx.
Preserve the master, speaker notes and manually edited figures.
Use IguanaTeX for new equations if available. Otherwise provide the TeX and insertion points.
```

## Choose an output

| Output | What you can edit | Requirements |
| --- | --- | --- |
| [HTML](references/html.md) | Slides, notes and interactive figures in one file | A modern browser. The demos need no server, external scripts or build step. |
| [PowerPoint](references/pptx.md) | Native text, charts and tables where supported | A compatible PowerPoint authoring tool. [IguanaTeX](https://www.jonathanleroux.org/software/iguanatex/) and a working TeX setup are optional for editable TeX equations. |

The skill provides instructions and templates. It does not install PowerPoint or add-ins. For a worked example, follow the [four-slide PptxGenJS example](slide_patterns.md). The [content guide](content_guidelines.md) covers evidence, comparisons, citations and timing.

## Fonts

**You can freely change any of the fonts.** You can also change just one part of the deck by asking Codex or Claude Code, for example, “Use Yu Gothic only for Japanese headings.” Follow any font requirements from your template or venue.

PowerPoint and HTML share the same [typography defaults](SKILL.md#design-and-verification). Japanese headings and prose use a Gothic sans-serif. Latin letters and digits in figures and numeric table values use **DejaVu Serif**. Formulas use **Computer Modern** throughout, including the digits and symbols in a table heading such as $h^2/4$.

To edit the [HTML example](docs/index.html) directly, change the CSS variables `--sans` for prose and headings, `--data` for chart labels and table values, and `--math` for formulas. In the [PowerPoint example](slide_patterns.md), edit `fontFace` for prose and headings, `data` for chart labels and table values, and `math` for formulas.

The HTML examples embed subsets of both serif fonts. For PowerPoint, check the fonts on the presentation computer and inspect the rendered equations.

## Credits and license

Academic Slides builds on [Gabberflast’s academic-pptx-skill](https://github.com/Gabberflast/academic-pptx-skill/tree/9f2b703ffe8d1449851617665ab1ffb3516d54ac). This independent adaptation adds instructions for Codex and Claude Code, standalone HTML with presenter tools, English and Japanese examples, and an IguanaTeX handoff. The original reference PDF remains available from the upstream project.

The [MIT license](LICENSE) retains the original copyright notice. The embedded fonts have separate terms in the `font-licenses` section of each HTML file. Keep those notices when reusing the templates.
