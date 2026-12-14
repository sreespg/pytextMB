# pytexMB

Create a journal-style PDF, an editable LaTeX package, and a Word review copy
from one Markdown manuscript.

You write the paper once in Markdown: prose, tables, figure captions, and
citations. pytexMB turns it into:

- a **PDF** typeset with the journal's own LaTeX class,
- the **LaTeX package** behind it (`.tex`, class files, figures), which
  compiles on its own and can be submitted,
- a **Word copy** for co-authors and reviewers who comment in Word.

The PDF and the Word copy are both made from the same generated LaTeX, so
they always agree.


## Install

Into the virtual environment (or conda environment) of any project:

```
pip install git+https://github.com/sreespg/pytextMB.git
```

To pin a version, add a tag: `...pytextMB.git@v1.1.0`. In a
`requirements.txt` or `pyproject.toml` dependency list, write it as
`pytexMB @ git+https://github.com/sreespg/pytextMB.git@v1.1.0`.

pytexMB is pure Python (3.9+, no Python dependencies), but it drives these
programs, which must be on your `PATH`:

- [Pandoc](https://pandoc.org) 3.x
- XeLaTeX (TeX Live or MiKTeX)
- `rsvg-convert` (Debian/Ubuntu: `librsvg2-bin`), for SVG figures

For `applied-energy`, the STIX and Inconsolata fonts give the journal's
exact look (Debian/Ubuntu: `fonts-stix fonts-inconsolata`), and STIX Two
Math sets the equations ([stipub/stixfonts](https://github.com/stipub/stixfonts),
or TeX Live's `stix2-otf`). Without them it uses TeX Gyre Termes, TeX Gyre
Termes Math and Latin Modern Mono, which come with TeX Live, and says so.

### Setting up a machine

```
pytexMB check
```

lists which programs, fonts, and template files pytexMB can find, and what
to do about anything missing:

```
ok  pandoc          pandoc 3.1.3
ok  rsvg-convert    rsvg-convert version 2.58.0
ok  xelatex         XeTeX 3.141592653-2.6-0.999995 (TeX Live 2023/Debian)
ok  applied-energy  ready
--  iet-rpg         needs the Wiley NJD v5 class: run `pytexMB install-files iet-rpg <download.zip or folder>`
```


## Use

The simplest way is a short `build.py` beside the manuscript, naming what
to build:

```python
import pytexMB

pytexMB.run(
    manuscript='paper.md',         # path to the Markdown file
    template='iet-rpg',            # see `pytexMB --list-templates`, or a template folder

    # Optional
    output_dir='build',            # default: build/ beside the manuscript
    word=True,                     # also make the Word copy (default: True)
)
```

That is the whole script. It takes every command and flag the `pytexMB`
command does, with no code of yours:

```
python build.py             # PDF and Word copy, in build/latex/ and build/docx/
python build.py -f          # rebuild even if nothing changed
python build.py pdf         # the PDF only
python build.py clean       # delete build/
python build.py -h          # every command and flag, and the script's settings
```

Relative paths start at the script's folder, so it works from any folder.
A flag wins over the script for that run (`python build.py -t applied-energy`).
`run()` accepts any setting listed under [Settings](#settings). See
[examples/minimal/build.py](examples/minimal/build.py).

### Without a script

Put the journal and the references in the manuscript's YAML header:

```yaml
template: iet-rpg             # optional; default applied-energy
bibliography: refs/library.bib  # optional; see below
```

Then build, with no settings at all:

```
cd ~/papers/review
pytexMB
```

or from Python:

```python
import pytexMB

result = pytexMB.build()             # or pytexMB.build('paper.md')
print(result.pdf, result.docx)
```

pytexMB works out everything else from the manuscript:

- **Manuscript**: `manuscript.md` in this folder or one above it, or else
  the only `.md` file here (a `README.md` is ignored).
- **References**: the header's `bibliography:` (one file or a list, relative
  to the manuscript), else `references.bib` beside it, else the only `.bib`
  file beside it. A manuscript that cites nothing needs none.
- **Figures**: the files its image lines name, in any folder.
- **Journal**: the header's `template:`, else a template folder in the project
  (a folder beside the manuscript with a `template.json`; see
  [Your own template](#your-own-template)), else `applied-energy`.

No folders need to be made: outputs go to `build/` beside the
manuscript.

### A step of your own after the build

A project that makes something more from the outputs, such as supplementary
material, names the command in the header instead of wrapping pytexMB in a
script:

```yaml
after-build: python scripts/build_supplementary.py
```

It runs in the manuscript's folder after every successful build, from the
command line or `pytexMB.build()`. It is told what was built through
environment variables, so it needs no arguments of its own:

| Variable | Value |
| --- | --- |
| `PYTEXMB_MANUSCRIPT` | the manuscript |
| `PYTEXMB_TEMPLATE` | the template name |
| `PYTEXMB_OUTPUT_DIR` | `build/` |
| `PYTEXMB_TEX`, `PYTEXMB_PDF`, `PYTEXMB_DOCX` | each output; empty if not built this time |

A leading `python` runs with the same Python as pytexMB. If the command
fails, the build fails. `--no-after-build` (or
`build(after_build=False)`) skips it.

### Settings

Settings override what pytexMB works out, and are only needed when the
defaults do not fit. They come in two groups. **File settings** say where
things are; **build settings** say what to make. Set them once, then build:

```python
import pytexMB

# Where things are
pytexMB.file_settings(
    input_dir='~/papers/review',     # relative paths below start here
    manuscript='paper.md',
    bibliography='refs/library.bib',
    output_dir='out',                # instead of build/ beside the manuscript
)

# What to make
pytexMB.build_settings(
    template='iet-rpg',              # journal template
    pdf=True,
    word=False,                      # no Word copy
)

result = pytexMB.build()             # builds with both groups
print(result.pdf, result.tex)
```

Any setting from either group can be changed for one call without touching
the stored ones:

```python
pytexMB.build(template='applied-energy', word=True)
```

`pytexMB.file_settings()` and `pytexMB.build_settings()` with no arguments
show the current values, and `pytexMB.reset_settings()` puts both back to
the defaults. A one-line build also works:
`pytexMB.build('paper.md', template='iet-rpg')`.

From the terminal:

```
pytexMB                          # nearest manuscript.md, PDF + Word
pytexMB pdf paper.md -t iet-rpg  # one output, another template
pytexMB -i ~/papers/review -o out
pytexMB --list-templates
pytexMB check                    # what this machine can build
pytexMB --help
```

Try it on the included example:

```
cd examples/minimal
pytexMB
```

Outputs go to `build/` beside the manuscript, named after it:
`build/latex/` holds the LaTeX package (`note.tex`, class files, figures)
and the PDF compiled from it (`note.pdf`), and `build/docx/note.docx` is the
Word copy. With `output_dir='out'` they go to `out/latex/` and `out/docx/`.

### File settings

| Setting | Command line | Default |
| --- | --- | --- |
| `input_dir` | `-i` | the current folder; relative paths start here |
| `manuscript` | first argument | `manuscript.md` in the input folder or above, else the only `.md` there |
| `bibliography` | `-b` | the header's `bibliography:`, else `references.bib` or the only `.bib` beside the manuscript |
| `class_dir` | `--class-dir` | see [Wiley class files](#wiley-class-files-for-iet-rpg) |
| `output_dir` | `-o` | `build/` beside the manuscript |

### Build settings

| Setting | Command line | Default |
| --- | --- | --- |
| `template` | `-t` | the header's `template:`, else a template folder in the project, else `applied-energy`; a name or a template folder |
| `pdf` | `pdf`, `docx`, `tex`, `all` | `True` |
| `word` | (same) | `True` |
| `engine` | `-e` | `xelatex` (or `$PANDOC_PDF_ENGINE`) |
| `strict` | `--strict` | `False`; `True` fails on missing citations or undefined references |
| `force` | `-f` | `False`; `True` rebuilds even if outputs are current |

`input_dir` is fixed when set, so changing folder afterwards does not move
it. Without it, relative paths start from the folder you build in.
`build(formats=['tex'])` picks outputs directly, and
`build(fresh=True)` (`rebuild` on the command line) deletes that template's
outputs first.

Only outputs whose inputs changed are rebuilt. The check uses file contents,
not dates, and covers the manuscript, references, figures, template, the
pytexMB code, and the Pandoc and LaTeX versions. Every failure raises
`pytexMB.BuildError` with a message saying what to fix. Progress goes to the
`pytexMB` logger; call `logging.basicConfig(level=logging.INFO)` to see it.

## Writing the manuscript

The YAML header supplies the front matter:

```yaml
---
title: "Full title"
short-title: "Running head"       # optional
article-type: "Review"            # optional; printed above the title by iet-rpg
template: "iet-rpg"               # optional; the journal (default applied-energy)
bibliography: "refs.bib"          # optional; see Use
author: "Given Surname"
affiliation: "Department, University, Country"   # optional
corresponding-author: "name@example.org"         # optional
abstract: |
  One paragraph.
keywords: [first keyword, second keyword]
---
```

Several authors go in a list, each pointing to an affiliation by its `id`:

```yaml
author:
  - name: First Author
    affiliation: a
    orcid: 0000-0000-0000-0000      # optional
  - name: Second Author
    affiliation: b
    corresponding: true             # optional
    email: second@example.org       # optional
affiliations:
  - id: a
    organization: Department, University
    address: Street 1
    city: City
    postcode: "1234"
    country: Country
  - id: b
    ...
short-authors: "First et al."       # optional; running head, default all names
```

Both journal templates and the Word copy print the list, the affiliations,
and the corresponding author.

The template picks the reference style, so a `csl:` line in the header is
ignored.

- **Headings** are printed as written. Number them yourself (`# 1. Introduction`).
- **Citations** use Pandoc syntax: `[@key]`, `[@a; @b]`.
- **Equations** labelled `\label{eq:name}` inside `$$ ... $$` are numbered.
- **Tables** are pipe tables followed by a caption line with an identifier:
  `Table: Caption. {#tab:name width=full}`. Use `width=half` for one column,
  and optionally `columns=30,70` for relative column widths.
- **Abbreviations**: a table with no caption becomes the framed
  abbreviations glossary. Put it under a `# Abbreviations` heading; the
  heading is folded into the box.
- **Figures** are Markdown images with an identifier and a width:
  `![Caption.](figures/plot.svg){#fig:name width=full}`. Use `width=half`
  for one column; `width` defaults to `full`. pytexMB writes the LaTeX
  figure from this line alone: no layout file or raw LaTeX is needed. The
  path may point into any folder; each figure is copied into the LaTeX
  package's `figures/`, so two figures need different file names. SVG
  figures are converted to PDF for LaTeX and to PNG for Word; PNG and JPEG
  are used as they are; a TikZ `.tex` path in place of the SVG is `\input`
  and scaled to the same width.

`abstract` and `keywords` are optional; the templates leave out what is
missing.

## Wiley class files (for iet-rpg)

Wiley's NJD v5 class is "copyright by Wiley, all rights reserved" and comes
with commercial fonts, so pytexMB cannot include it. Get it from
[Wiley's NJD page](https://authorservices.wiley.com/author-resources/Journal-Authors/Prepare/new-journal-design.html)
or the Overleaf template
[Wiley New Journal Design version 5](https://www.overleaf.com/latex/templates/wiley-new-journal-design-version-5-njd-v5/nrvzqjmwtrdw),
and put these four files in one folder:

    WileyNJDv5.cls  NJDnatbib.sty  NJDapacite.sty  LETTERSP.STY

The easiest way is `pytexMB install-files iet-rpg <the download>`. Builds
look for the files in this order:

1. `class_dir=` / `--class-dir`
2. the `WILEY_NJD_DIR` environment variable
3. `~/.local/share/pytexMB/wiley-njd-v5/` (where `install-files` puts them)

The class also needs the free LaTeX packages `ebgaramond`, `algorithms`, and
`algorithmicx` (Debian/Ubuntu: `texlive-fonts-extra`, `texlive-science`).
It is tested with TeX Live 2023 and XeLaTeX.


## Development

```
git clone https://github.com/sreespg/pytextMB.git
cd pytextMB
python -m venv .venv && . .venv/bin/activate
pip install -e '.[test]'
pytest
```

With `-e`, edits to the source take effect without reinstalling. Tests that
build real PDFs skip themselves when Pandoc, XeLaTeX, or rsvg-convert is
missing. The version is `__version__` in `src/pytexMB/__init__.py`; tag a
release as `v<version>` so it can be pinned. Changes are listed in
[CHANGELOG.md](CHANGELOG.md).

## Licences of bundled files

- Elsevier CAS class files (`templates/applied-energy/cas-*`): LaTeX Project
  Public License, unmodified from the CAS bundle v2.4.
- CSL styles (`*.csl`): Creative Commons BY-SA 3.0, from the Citation Style
  Language project.
