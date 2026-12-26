---
name: compile-tex-usmans-macbook-pro
description: Compile LaTeX PDFs with a user-space TinyTeX installation on Apple Silicon macOS, including bibliography processing.
---

# Compile TeX on macOS

Check the installed toolchain and adjust the paths below for the current machine.

For the Cambridge thesis at `$HOME/repos/PhD-Thesis/phd-thesis-template`, also read [compile-thesis](../compile-thesis/SKILL.md) for project-specific entry points, packages, and index/nomenclature steps.

## Environment

The TeX executables are installed but absent from the default shell PATH. Set this in every fresh shell invocation that builds:

```sh
export PATH="$HOME/Library/TinyTeX/bin/universal-darwin:$HOME/Library/Python/3.9/bin:$PATH"
```

Verified executables in the TinyTeX directory: `pdflatex`, `xelatex`, `lualatex`, `latexmk` (4.88), `bibtex`, `biber`, `makeindex`, `latexminted`, and `tlmgr`. `pygmentize` is in the Python 3.9 bin directory. Minted 3 uses `latexminted`; do not assume it directly invokes the standalone `pygmentize` executable.

Homebrew also provides `/opt/homebrew/bin/tectonic`, `pdftotext`, and `pdftoppm`. Preserve the project's established engine; do not switch to Tectonic just because it is on the default PATH. Do not install a second TeX distribution to fix a PATH problem.

## Build

Run from the project root so relative inputs, bibliography files, and graphics resolve. Inspect the root document and existing build configuration to choose the entry point and engine. For an ordinary pdfLaTeX project:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error -file-line-error -outdir=build main.tex
```

Replace `main.tex` and `build` with the actual entry point and output directory. Use `-xelatex` or `-lualatex` instead of `-pdf` when required. For local projects needing external tools, such as this thesis's minted setup, add `-shell-escape`; it is not required for every TeX document.

Let latexmk manage repeat passes and the configured bibliography backend. With manual builds, run the engine once, the required bibliography/index tools, then the engine until references stabilise (usually two further passes). For long builds, use asynchronous execution and poll rather than imposing a short process timeout.

### Separate output directories and manual BibTeX

This machine's BibTeX rejects absolute output paths under `openout_any=p`. Running `bibtex build/main` from the source root can also read stale included `.aux` files from the source tree rather than the new build directory.

Run BibTeX inside the output directory, exposing the source root for bibliography/style lookup:

```sh
tex_project_root="$PWD"
(
  cd build
  BIBINPUTS="$tex_project_root:" BSTINPUTS="$tex_project_root:" bibtex main
)
```

Here `main` is the output job name, including any `-jobname` override. The trailing colons retain default TeX search paths. Preserve any existing custom search paths if the project supplies them. Manual pdflatex builds using `\include{Chapter2/chapter2}` need the corresponding `build/Chapter2` directory before writing auxiliary files.
