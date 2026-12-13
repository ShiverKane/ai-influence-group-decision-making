# Independent Research Audit

**Status:** Preliminary documentary audit — not a full code/data replication audit.  
**Date:** 2026-12-13

## Strengths
1. Separate Model A and Model B1 specifications are documented.
2. Human-only and Human+AI conditions use paired comparisons with common random numbers (CRN).
3. Replicate-level inference is specified, with tasks nested within replicates.
4. Bootstrap uncertainty, paired tests, and Holm adjustment are included.
5. A convergence criterion and interpretation boundaries are documented.

## Risks and limitations
1. SAP V1.2 was finalized after simulation completion. Describe it as a retrospectively documented, subsequently locked analysis plan—not preregistration before simulation.
2. The main design uses one fixed ER network (`N=50`, `p=0.10`, seed `35`). Replicates are not independent network realizations; conclusions are conditional on this network.
3. Parameter values are scenario settings unless verified primary-source evidence supports empirical calibration.
4. AI reliance `R` is modeled; it is not a direct measurement of psychological trust or actual reliance.
5. Convergence/consensus and synthetic accuracy are distinct. Convergence does not imply correctness; synthetic accuracy is not real-world decision quality.
6. RQ5 is supplementary. At `q=0.95`, paired comparisons include 63 replicate clusters because 37/100 replicates had no incorrect recommendations among 20 tasks.
7. The exact V4 source and raw data have not been independently rerun in this documentary audit. Do not claim independent reproduction.
8. Primary papers, equations, parameter mappings, and journal-ranking claims still require source-level verification.
9. Keep sensitivity scenarios separate from the primary parameter grid.
10. Reconcile RQ5 status, sample sizes, terminology, tables, and figures across SAP, analysis report, manuscript, and repository.

## Required checks before release
- [ ] Obtain exact V4 source and original notebook.
- [ ] Verify Model A/B1 equations against executable code.
- [ ] Verify CRN indexing and Human-only invariance.
- [ ] Verify network construction and seed.
- [ ] Verify convergence and non-convergence handling.
- [ ] Verify B1 stability `gA + gP <= 1`; invalid settings should error, not silently clip.
- [ ] Run the full test suite in a clean environment.
- [ ] Regenerate all manuscript tables and figures.
- [ ] Verify bootstrap cluster unit, seed, resample count, CI method, paired tests, and Holm families.
- [ ] Verify row counts, uniqueness, missingness, and SHA-256 checksums.
- [ ] Verify primary literature and parameter provenance.
- [ ] Preserve null/negative findings and bound all claims.

## Conclusion
The documented design and analysis workflow are substantial, but the repository is not yet fully reproducible and this audit is not a complete independent replication. That status requires rerunning the exact source, environment, data, and analysis outputs.
