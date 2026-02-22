# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a LaTeX-based thesis ("tesina") for the Computer Science (LCC) degree at Universidad Nacional de Rosario, Argentina. The thesis topic is **"Automatic generation of vulnerable aggregate analyses for de-anonymization"** - research on how aggregate data can compromise privacy and enable reconstruction of individual information.

Written in Spanish using LaTeX with biblatex for bibliography management.

## Build Commands

```bash
make              # Build thesis PDF (primary command)
make slides       # Build presentation slides
make proposal     # Build thesis proposal
make carta        # Build thesis defense letter
make all          # Build everything

make clean        # Remove build artifacts
make lint         # Run chktex linter
make format       # Auto-format LaTeX files with latexindent
make spell-check  # Spell check documents
make pre-commit   # Setup pre-commit hooks (run once after clone)
```

## Architecture

**Main entry points:**
- `Tesis.tex` - Main thesis document that includes all chapters
- `slides.tex` - Presentation slides
- `Proposal.tex` - Thesis proposal document

**Document structure:**
- `Capitulos/` - All chapter content (chapter1 through chapter8, plus front matter)
- `Imgs/` - Figures and images
- `Tablas/` - Data tables
- `citas.bib` - Bibliography database
- `settings.mem.tex` - Shared LaTeX configuration/preamble

**Build system:**
- Uses `latexmk` with `-shell-escape -pdf` for compilation
- Uses `biber` for bibliography processing
- Pre-commit hooks run formatter and linter automatically

## Workflow

After every change to any `.tex` or `.bib` file, run:

```bash
make clean && make
```

This ensures the PDF is always up to date and catches any LaTeX compilation errors introduced by the change.

## Development Environment

A Dev Container configuration is provided in `.devcontainer/` for VS Code with full TeX Live environment. Alternatively, install locally:
- TeX Live (full distribution)
- latexmk, biber, chktex, latexindent
- Python 3 with Pygments (for minted code highlighting)
- aspell with Spanish dictionary
