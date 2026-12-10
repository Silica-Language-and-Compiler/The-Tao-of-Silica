# The Tao of Silica and Silicon Visions

LaTeX source for two companion books, built on the `memoir` class with
LuaLaTeX and sharing one house style (`taosilica.sty`):

- ***The Tao of Silica: Building a Society of Actors*** (`main.tex`): the ideas
  and principles behind Silica, and how it came to be.
- ***Silicon Visions*** (`silicon-visions.tex`): possible futures for Silica,
  Project BEES and Silica extensions across every kind of machine, from boards
  and watches to phones, PCs, servers and routers. In progress.

Each book's research notes and interviews live in its own folder under `data/`.

## Build

    latexmk                      # builds both: build/main.pdf, build/silicon-visions.pdf
    latexmk main.tex             # The Tao of Silica only
    latexmk silicon-visions.tex  # Silicon Visions only
    latexmk -pvc silicon-visions.tex  # rebuilds automatically on every save
    latexmk -c                   # removes intermediate files

## Releasing a PDF

GitHub Actions builds both books and attaches both PDFs to a release whenever a
tag is pushed (`.github/workflows/release-pdf.yml`). Tags starting `draft-`
become pre-releases; `v*` tags become full releases.

    git tag draft-2026-11-20
    git push origin draft-2026-11-20

The PDFs are not committed to the repository; they live on the release page.

## Layout

### Shared

| Path | Contents |
|---|---|
| `taosilica.sty` | House style for both books: page size, fonts, colours, chapter style, cover, sidebars, asides |
| `frontmatter/titlepage.tex`, `copyright.tex`, `acknowledgments.tex` | Title, copyright and acknowledgments pages; they read each book's title macros, so both books use them |
| `templates/showcase.tex` | Sample of every book element (chart, diagram, sidebox, aside, footnotes); not included in either book |
| `figures/` | TikZ diagrams and pgfplots charts (`\input` into figures) |
| `data/sample.csv` | CSV data for the sample chart |
| `images/` | Cover art and other images |

### *The Tao of Silica*

| Path | Contents |
|---|---|
| `main.tex` | Book metadata (title, subtitle, author) and chapter order |
| `frontmatter/preface.tex` | Preface |
| `chapters/ch01.tex` – `ch12.tex` | Part I (1 Why? and Why Not?, 2 How We Got Here), Part II (3–12, the ten principles) |
| `images/cover.jpg` | Cover image |
| `data/tao-of-silica/research/` | Cited research notes drawn from the Silica, SwErl, BEAM_SEMP, BEES and Unsafe Impedance sources, plus `chapter-map.md` |
| `data/tao-of-silica/interviews/` | Interview transcripts (`sessions/`), `progress.md` and `style.md` |
| `.claude/skills/ghostwriter/` | The interview skill for this book (`/ghostwriter`) |

### *Silicon Visions*

| Path | Contents |
|---|---|
| `silicon-visions.tex` | Book metadata and chapter order |
| `visions/frontmatter/preface.tex` | Preface |
| `visions/chapters/ch01.tex` – `ch12.tex` | Part I (1–2, roots that reach forward), Part II (3–8, what Silica could accomplish, across every kind of machine), Part III (9–12, what Silica could be) |
| `images/silicon-visions-cover.jpg` | Cover image (a solid colour stands in until it exists) |
| `data/silicon-visions/research/` | Research notes on the Silica roadmap, BEES and to-silica, extensions and Organism, plus `chapter-map.md` |
| `data/silicon-visions/interviews/` | Interview transcripts (`sessions/`), `progress.md` and `style.md` |
| `.claude/skills/visions/` | The interview skill for this book (`/visions`) |

## Writing commands

| Element | Command |
|---|---|
| Footnote | `\footnote{...}` |
| Margin aside | `\aside{...}` |
| Boxed sidebar | `\begin{sidebox}[Optional title] ... \end{sidebox}` |
| Footnote inside a sidebox, at page bottom | `\boxfootnote{...}` |
| Chart or table wider than the text | `\begin{wide} ... \end{wide}` |

## Interviews

In Claude Code, run `/ghostwriter` for *The Tao of Silica* (or `/ghostwriter 7`,
`/ghostwriter history`, `/ghostwriter status`), and `/visions` for *Silicon
Visions* (or `/visions 5`, `/visions phones`, `/visions status`). The
interviewer asks one source-grounded question at a time, records answers
verbatim in that book's `data/<book>/interviews/sessions/`, and with your
approval works them into the chapters.

**Quotation rule (both books):** the author is never quoted in chapter body
text. Body text paraphrases; short quotes go only in footnotes; full statements
stay in `data/<book>/interviews/`.

**Silicon Visions** is a vision, not a set of specifics. It is offered, not
decreed: nothing in it binds the Silica steering committee, new compilers or
forks. Every claim about the future says whether it is built, planned, or
imagined.

Markers in the chapter sources: `% TODO-INTERVIEW:` (a gap to fill by interview)
and `% TODO-VERIFY:` (a fact or agent-recorded statement to confirm).

## Covers

Put a portrait 2:3 image (at least 1800 x 2700 px) at `images/cover.jpg` (*The
Tao of Silica*) or `images/silicon-visions-cover.jpg` (*Silicon Visions*).
Until then a solid colour stands in for it.
