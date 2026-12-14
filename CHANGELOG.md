# Changelog

## 1.3.0

- **Output layout changed.** Outputs no longer go to `build/<template>/`.
  `build/latex/` holds the LaTeX package and the PDF compiled in it
  (`build/latex/<name>.pdf`), and `build/docx/` holds the Word copy
  (`build/docx/<name>.docx`). `BuildResult.pdf` and `.docx` point there.

- A project's own template folder is used by default. With no `template:` in
  the header and no `-t`, pytexMB uses the folder beside the manuscript (or
  its only subfolder) that holds `template.json`, and falls back to
  `applied-energy` only if there is none. Several such folders is an error
  that asks for `template:`.
- A relative template folder (`template: omae2027`) is found beside the
  manuscript first, then in the current folder.

## 1.2.6

- Figures take an optional `scale`, as in `{#fig:name width=full scale=0.9}`,
  to shrink a figure within its full or half column slot instead of filling
  it. Scale must be in (0, 1].

## 1.2.5

- `iet-rpg` draws `\circlelefthalfblack` (◐, a half-filled circle for
  coverage tables). `applied-energy` gets it from unicode-math; `iet-rpg`
  has no Unicode math font, so the command was undefined and the build
  stopped.

## 1.2.4

- `applied-energy` sets equations in STIX Two Math. It asked for the STIX
  1.x STIX Math font, which has no OpenType math script, so unicode-math
  fell back to Latin Modern Math without saying so. Without STIX Two Math
  the template now uses TeX Gyre Termes Math and warns.

## 1.2.3

- The Word copy numbers equations. Each labelled equation carries its
  number, `(1)`, after it, as in the PDF, and `Eq. (\ref{eq:name})` in the
  text reads `Eq. (1)` instead of `Eq. ([eq:name])`.

## 1.2.2

- A long Abbreviations glossary no longer runs off the first page of the
  `applied-energy` PDF: it stays below the abstract when it fits and
  otherwise floats to the top of a column, as in `iet-rpg`, in the text
  font.
- Glossary abbreviations keep their natural width, so `CGA–LSTM` or
  `GraphSAGE` no longer wrap or overrun; the definitions take the rest of
  the line. The glossary is a `tabularx`, which every built-in template
  now loads.

## 1.2.1

- Reading the header no longer prints Pandoc warnings about equations it
  cannot show as plain text (`\hat{\mathbf{s}}`, `aligned` blocks with
  `\label`). Only the header was being read; the outputs are unchanged.

## 1.2.0

- An author list in the header: each author's `name`, `affiliation` (an
  `id` from the `affiliations:` list), and optionally `orcid`,
  `corresponding: true` and `email`; `short-authors:` sets the running head.
  `applied-energy`, `iet-rpg` and the Word copy print the authors,
  affiliations and corresponding author. A single `author:` string still
  works.
- `applied-energy` ships the CAS e-mail and URL icons, so `\ead` compiles.
- References keep their link: Elsevier Vancouver prints the URL of any
  entry that has one, and the IET style adds the DOI (or URL) to journal
  papers, software, theses and proceedings.

## 1.1.0

- `pytexMB.run(manuscript=..., template=..., ...)`: a whole build script in
  one call. The script takes the same commands and flags as `pytexMB`
  (`python build.py -f`, `pdf`, `clean`, `-h`), and its relative paths start
  at its own folder.
- Works out the inputs from the manuscript, so no settings are needed:
  `manuscript.md` or the only `.md` file in the folder; the header's
  `bibliography:` (one file or a list), else `references.bib` or the only
  `.bib` beside the manuscript, and none at all when nothing is cited; the
  header's `template:` for the journal; figures from the image lines, in any
  folder.
- `pytexMB.build()` and `pytexMB.clean()` find the manuscript themselves.
- `pytexMB check` / `pytexMB.check()`: which programs, fonts, and template
  files this machine has.
- `pytexMB install-files TEMPLATE SOURCE` / `pytexMB.install_files()`:
  install the Wiley or UiA files from the downloaded `.zip` or folder.
- `applied-energy` falls back to TeX Gyre Termes and Latin Modern Mono, with
  a warning, when STIX or Inconsolata is not installed.
- PNG and JPEG figures reach the Word copy.
- `after-build:` in the header runs a project's own step (supplementary
  material, say) after each build, told the outputs through `PYTEXMB_*`
  environment variables; `--no-after-build` skips it.
- The command line no longer overrides `build_settings()` with its own
  defaults: `force`, `strict`, `pdf` and `word` change only when a flag or
  command says so.
- Flags may come anywhere: `pytexMB pdf -f paper.md` works.
- Removed: the `figures` setting and `--figures` option; figure paths come
  from the Markdown.
- A pytest suite (`pip install -e '.[test]'`, then `pytest`).

## 1.0.0

- First release: journal PDF, LaTeX package, and Word copy from Markdown,
  for `applied-energy`, `iet-rpg`, and `uia-phd`.
