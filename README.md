# Validated TensorRT Optimization of Self-Supervised Power-Converter Anomaly Detectors on Jetson Nano

Standalone Overleaf revision project for *The Journal of Supercomputing* (`jsc_edge_deployment`).

## Included Documents

- `main.tex` / `main.pdf`: Clean revised manuscript (21 pages).
- `main_marked.tex` / `main_marked.pdf`: Revision-highlighted manuscript with all reviewer-driven additions and edits in blue (21 pages).
- `response_to_reviewers.tex` / `response_to_reviewers.pdf` / `response_to_reviewers.md`: Point-by-point response letter to the Editor, Reviewer 1, and Reviewer 2 (5 pages).
- `references.bib`: Complete verified BibTeX bibliography (31 references).
- `figures/`: The 8 vector PDF figures referenced in the manuscript.
- `DATA_CODE_AVAILABILITY.md`: Separation between the open-source code repository and the Git LFS data/artifact archive.

## Compiling in Overleaf

1. Upload the accompanying `.zip` archive via **New Project -> Upload Project** (or link this Git repository directly in Overleaf).
2. Select `pdfLaTeX` (or `XeLaTeX` / `tectonic`) as the compiler.
3. Choose the main document in Overleaf settings:
   - `main.tex` for the clean revised manuscript,
   - `main_marked.tex` for the blue-highlighted diff PDF,
   - `response_to_reviewers.tex` for the formal response letter PDF.

## Companion Repositories

- **Code, benchmarking pipeline, and verification audits:** https://github.com/igmsalinas/fault-converters-code
- **Archived Jetson Nano logs, TensorRT engines, and checkpoints (Git LFS):** https://github.com/igmsalinas/fault-converters-data
