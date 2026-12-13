# AI Influence in Group Decision-Making

English-language research repository scaffold for *AI Influence in Group Decision-Making: The Roles of AI Reliability, Human Self-Confidence, and AI Reliance*.

**Status:** Starter archive only. The original V4 source code, raw data, and executable analysis are not included or represented as independently reproduced.

## Scope
AI is modeled as a shared recommendation source; humans retain opinion updating and final decision authority. The study compares Human-only and Human+AI conditions using network-constrained Hegselmann–Krause bounded-confidence opinion dynamics.

## Structure
- `docs/audit/`: preliminary documentary audit.
- `docs/protocol/`: protocol snapshot and parameter provenance template.
- `docs/literature/`: literature matrix.
- `docs/progress/`: decision log.
- `docs/reporting/`: reporting and release checklists.
- `src/`, `notebooks/`, `configs/`, `tests/`: verified implementation goes here.
- `data/`: raw, processed, and sample data, subject to sharing restrictions.
- `results/`: reproducible tables, figures, statistical reports, validation logs.
- `paper/`: manuscript drafts, final manuscript, references.

## Reproducibility
Before calling this repository reproducible, add the exact V4 source/notebooks, pinned environment, configuration files, data dictionary, approved datasets, output-generation scripts, and test logs. Regenerate every reported table and figure from a clean environment.

## Interpretation limits
Modeled reliance is not measured psychological trust. Convergence is not correctness. Synthetic accuracy is not real-world decision quality. The documented main experiment uses one fixed ER network, so conclusions are conditional on that network. Treat scenario coefficients as assumptions unless verified primary-source evidence supports empirical calibration.

See `docs/audit/INDEPENDENT_RESEARCH_AUDIT.md` before release.
