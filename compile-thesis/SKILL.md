---
name: compile-thesis
description: Build Usman's Cambridge PhD thesis (LaTeX, ~/repos/PhD-Thesis/phd-thesis-template). Use whenever the task involves compiling, rebuilding, or checking the thesis PDF, editing a thesis chapter/appendix and verifying it still builds, or debugging LaTeX errors there. The toolchain is user-space TinyTeX that is NOT on the default PATH, so a bare `pdflatex` will fail.
metadata:
  short-description: Compile the PhD thesis PDF
---

# Compiling the PhD Thesis

- **Repo (and build cwd):** `~/repos/PhD-Thesis/phd-thesis-template/` — this is the git root; `thesis.tex` is the master file, output is `thesis.pdf` in the same dir.
- **Baseline:** 330 pages, ~20 MB, 0 errors. If a build comes out materially shorter, something silently dropped — check the log before celebrating.

## 1. PATH (mandatory, do this first)

There is **no system LaTeX and no sudo** on this machine. TeX Live 2026 is installed user-space via TinyTeX, and the PATH symlink step was never run, so nothing is on the default PATH.

```bash
export PATH="$HOME/Library/TinyTeX/bin/universal-darwin:$HOME/Library/Python/3.9/bin:$PATH"
```

- `~/Library/TinyTeX/bin/universal-darwin/` → `pdflatex`, `bibtex`, `makeindex`, `latexminted`, `tlmgr`
- `~/Library/Python/3.9/bin/` → `pygmentize`

Both dirs are required: the thesis uses `minted`, whose `-shell-escape` hook shells out to `pygmentize`. Shell state does not persist between separate shell tool calls — re-export in each command, or chain everything with `&&` in one invocation.

## 2. Build sequence

Run from `~/repos/PhD-Thesis/phd-thesis-template/`. `-shell-escape` is **not optional** — minted chapters fail without it.

```bash
cd ~/repos/PhD-Thesis/phd-thesis-template && \
export PATH="$HOME/Library/TinyTeX/bin/universal-darwin:$HOME/Library/Python/3.9/bin:$PATH" && \
pdflatex -shell-escape -interaction=nonstopmode thesis && \
bibtex thesis && \
makeindex thesis && \
makeindex thesis.nlo -s nomencl.ist -o thesis.nls && \
pdflatex -shell-escape -interaction=nonstopmode thesis && \
pdflatex -shell-escape -interaction=nonstopmode thesis
```

(`makeindex thesis` builds the index; the `.nlo` step builds the nomenclature.)

The nomenclature step currently accepts 0 entries (no `\nomenclature{}` in the text yet) and writes an empty `thesis.nls` — that is expected, not a failure.

A full pass takes several minutes. Give the shell call a generous timeout (10+ minutes); do not let a default short timeout kill a healthy build midway. Use `-interaction=nonstopmode` so a LaTeX error never leaves the process waiting on interactive input.

**Do not use `compile-thesis.sh` or the `Makefile`.** Both are unmodified upstream template files that do not pass `-shell-escape`, so they die on the minted chapters. Fixing them is item 2 on the remaining-work list in `progress.md` — if you fix them, add `-shell-escape` to every `pdflatex` invocation in both.

### Faster iteration

`thesis.tex` includes chapters with `\include{}`, so `\includeonly{}` works for focused builds (there are commented-out examples around lines 97 and 107). Uncomment/edit one to build a single chapter, then **remove it again** before the final build. `.aux` files from other chapters are retained, so cross-refs still resolve.

## 3. Verify the build

```bash
grep -a "Output written" thesis.log     # page count + size
grep -a "^!" thesis.log                 # hard errors — expect none
grep -a "Reference.*undefined" thesis.log
grep -a "Citation.*undefined" thesis.log
```

**Always `grep -a`.** `thesis.log` contains raw CJK bytes from the Korean/Chinese transcripts, so grep treats it as binary and silently prints nothing but "binary file matches" — this once hid a real macro clash for an entire build cycle.

## 4. Gotchas that cost time before

- **Missing LaTeX package** → `tlmgr install <pkg>` (user-space, no sudo needed). TinyTeX was installed minimal and `scheme-full` was deliberately stopped partway, so unusual packages may genuinely be absent. `tlmgr` writes to `~/Library/TinyTeX`, outside the workspace, and needs network access — expect a sandbox approval prompt.
- **minted** is v3 in TeX Live 2026: needs `-shell-escape` + `latexminted` + pygments. Python and Lean lexers are confirmed available.
- **CJK**: pdflatex can't render CJK natively. Korean/Chinese transcript spots are wrapped in scoped `\begin{CJK}{UTF8}{mj|gbsn}…\end{CJK}` (fonts `cjk-ko`/`arphic` installed). Keep wrappers narrowly scoped — widening them disturbs the thesis's Latin typography.
- **Stray literal Unicode maths** (`∧ ∨ ≠ ∃ ∀ → χ ℤ ℝ ²`) in transcripts is mapped via `newunicodechar`. New transcript content with fresh Unicode symbols needs a matching mapping or the build errors.
- **Self-containment**: Keep all paper assets inside the thesis repository. Verify that the build does not depend on external source directories.
