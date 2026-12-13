# Research Protocol Summary

## Study
AI Influence in Group Decision-Making: The Roles of AI Reliability, Human Self-Confidence, and AI Reliance.

AI is a shared recommendation source; humans retain opinion updating and final decision authority. Compare Human-only and Human+AI using network-constrained Hegselmann–Krause bounded-confidence dynamics.

## Documented design snapshot
- One fixed Erdős–Rényi network: `N=50`, edge probability `0.10`, seed `35`.
- 100 replicates; 20 tasks per replicate; 25 opinion-update rounds.
- `lambda=0.35`; human private-signal accuracy `0.70`.
- `q ∈ {0.60, 0.80, 0.95}`.
- `C ∈ {0.25, 0.50, 0.75}`.
- Model A `beta_C ∈ {-2, 0, +2}`; `beta0=0`, `beta_q=2`, `beta_qC=0`, `q0=0.8`, `C0=0.5`.
- `epsilon ∈ {0.05,0.10,0.15,0.20,0.25,0.30,0.50,1.00}`.

## Model A
`R(q,C) = sigmoid[beta0 + beta_q(q-q0) + beta_C(C-C0) + beta_qC(q-q0)(C-C0)]`

`x_i(t+1) = x_i(t) + lambda [R(a_k-x_i(t)) + (1-R)(p_i(t)-x_i(t))]`

## Model B1
`P0 ∈ {0.25,0.50,0.75}`; primary `alpha_A=alpha_P=1.0`; sensitivity values `0.50` and `1.25` remain separate.

`gA=lambda*alpha_A*R`; `gP=lambda*alpha_P*P0`

`x_i(t+1)=(1-gA-gP)x_i(t)+gA*a_k+gP*p_i(t)`

Human-only baseline:
`x_i^H(t+1)=x_i^H(t)+lambda*alpha_P*P0*(p_i^H(t)-x_i^H(t))`

Stability: `gA+gP<=1`; invalid configurations should raise an error, not be clipped.

## Pairing and convergence
CRN pairs Human-only and Human+AI using streams for target, human signals, initial opinions, and AI noise indexed by replicate/task. Verify exact implementation against V4 source.

Convergence: maximum one-step opinion change `<0.01` for three consecutive updates within 25 rounds. Non-converged convergence-round values remain NaN.

## Experiment scale
864 conditions (216 Model A + 648 Model B1); 100 replicates × 20 tasks; 1,728,000 task-condition records and 86,400 replicate-level records. These are project-reported counts and require regeneration from archived code before being called independently verified.

## Analysis
RQ1–RQ4 are primary; RQ5 is supplementary. At `q=0.95`, RQ5 paired comparison has 63 replicate clusters; 37 replicates had no incorrect AI recommendation in their 20 tasks. Use replicate as inference/cluster unit. Document bootstrap settings, paired tests, and Holm families.

## Timing
SAP V1.2 was finalized after simulation completion. Call it a retrospectively documented, subsequently locked analysis plan, not prospective preregistration.
