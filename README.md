# CORA-SC: Uncertainty-Aware Multi-Agent Supply-Chain Risk and Counterfactual Digital Twin

CORA-SC is a research-oriented, end-to-end pipeline for predicting supply-chain disruption risk, quantifying uncertainty, evaluating robustness under distribution shift, and simulating counterfactual shipping-mode decisions with a stochastic digital twin.

The project combines predictive modeling, causal-structure-informed feature analysis, uncertainty estimation, multi-agent planning, and an explicit evidence-audit layer. It is designed to distinguish **predictive performance**, **observational associations**, and **counterfactual simulation** rather than treating them as interchangeable claims.

## What it does

- Builds disruption-risk prediction models from operational order, logistics, customer, product, and contextual features.
- Evaluates discrimination, calibration, uncertainty, robustness, and evidence ablations.
- Constructs a stochastic, causal-structure-constrained digital twin for shipping-mode interventions.
- Uses Monte Carlo residual propagation so that counterfactual actions produce outcome distributions, not only point estimates.
- Compares planner actions across cost, service level, sustainability proxy, inventory exposure, and residual-risk objectives.
- Includes adaptive autonomy, specialist–coordinator evaluation, scenario replanning, and uncertainty-to-action mechanisms.
- Produces publication-style figures, tables, artifact indexes, and a final reviewer-facing audit.

## Important scope and limitations

- The digital twin is a **model-based counterfactual simulator**, not an identified estimate of real intervention effects.
- The datasets do not contain observed intervention outcomes, so real-world causal claims are intentionally blocked.
- The freight/cost target may be a transparent synthetic proxy; if so, results must not be described as real freight savings.
- The “sustainability” measure is an operational transport-intensity proxy, not a physical emissions estimate.
- Multi-agent regret and autonomy results are conditional on the declared synthetic ground-truth generator and assumed cost/harm parameters.
- Cross-domain DataCo-to-Olist transfer is not demonstrated by the current evidence.


## Repository structure

The main notebook is:

```text
cora-sc-single-notebook-update.ipynb
```

It is organized into sequential research stages:

1. **Data audit and feature engineering**
   - Dataset schema contracts
   - Cross-domain feature alignment
   - Temporal-history and leakage audits
   - Olist review, geospatial, payment, and logistics-network context checks

2. **Model training**
   - Primary disruption-risk models
   - Predictive-evidence ablations
   - Calibration and uncertainty evaluation
   - Robustness and stress tests

3. **Digital twin**
   - Delay and cost-proxy outcome models
   - Mode-specific historical context
   - Residual-based Monte Carlo simulation
   - Counterfactual action generation

4. **Multi-agent planning**
   - Planner action selection
   - Regret and oracle-agreement diagnostics
   - Adaptive autonomy
   - Specialist–coordinator agreement
   - Scenario replanning

5. **Evaluation and validation**
   - OOD generalization
   - Rolling-origin evaluation
   - Bootstrap confidence intervals
   - Sensitivity analyses
   - Causal-refutation diagnostics

6. **Publication artifacts**
   - 28 generated figures
   - Tables and JSON summaries
   - Artifact index
   - Reviewer audit notes

## Key outputs

The notebook generates artifacts under a configurable artifact root, including:

```text
corascartifacts/
├── 01_data_audit/
├── 02_model_training/
├── 03_evaluation_figures/
├── 04_validation_suite/
├── 06_olist_external_validation/
├── 07_reviewer_audit/
└── 08_final_hardening/
```

Important outputs include:

- Prediction-performance tables
- Calibration and interval-coverage diagnostics
- Counterfactual action-outcome distributions
- Pareto analyses for cost, service, and sustainability proxy
- Planner-regret and oracle-agreement reports
- OOD and rolling-origin validation results
- Cost-proxy and objective-weight sensitivity reports
- A final evidence and scientific-readiness audit

## Digital twin actions

The twin supports shipping-mode interventions such as:

```text
do_nothing
switch_to_mode_first_class
switch_to_mode_same_day
switch_to_mode_second_class
switch_to_mode_standard_class
```

For each action, it estimates distributions for:

- Predicted shipping delay
- Cost proxy
- Service level
- Inventory exposure
- Sustainability proxy
- Residual risk
- Outcome uncertainty

The twin preserves a consistent promised lead time under a shipping-mode switch and uses reproducible, event-specific random seeds for Monte Carlo simulation.

## Methods used

- `pandas` and `NumPy` for data processing
- `scikit-learn` for pipelines, preprocessing, gradient boosting, random forests, and metrics
- `HistGradientBoostingClassifier` / `HistGradientBoostingRegressor`
- `RandomForestRegressor`
- Monte Carlo residual simulation
- Bootstrap confidence intervals
- Rolling-origin evaluation
- Calibration, Brier score, log loss, AUROC, AUPRC, and ECE diagnostics
- Doubly robust / AIPW-style observational sensitivity analysis
- Multi-agent planning and autonomy diagnostics

## Requirements

Core dependencies:

```text
python>=3.9
pandas
numpy
scikit-learn
scipy
matplotlib
joblib
```

Install them with:

```bash
pip install pandas numpy scikit-learn scipy matplotlib joblib
```

## How to run

1. Place the required DataCo and Olist input datasets in the configured data directories.
2. Run the notebook cells in order, from the data-audit stage through the final hardening stage.
3. Inspect the generated artifact directories for tables, figures, JSON summaries, and audit reports.
4. Review `FINALREVIEWERNOTE.md` and the claim-evidence matrix before interpreting or publishing results.

The final audit is intentionally **fail-closed**: missing artifacts are marked as unavailable rather than treated as successful validation.

## Research interpretation

The project separates several levels of evidence:

| Claim type | What the project supports |
|---|---|
| Predictive performance | Held-out ranking, calibration, uncertainty, and robustness diagnostics |
| Observational association | Feature importance, ablations, and within-domain associations |
| Counterfactual simulation | Stochastic digital-twin outcomes under declared assumptions |
| Real causal effects | Not established without observed interventions or a credible quasi-experiment |
| Cross-domain transfer | Not demonstrated by the current evidence |


## License

```text
MIT License
```

## Citation

If you use or build on this work, please cite the repository and clearly distinguish predictive, simulation, and causal claims.

```bibtex
@software{cora_sc,
  title  = {CORA-SC: Uncertainty-Aware Multi-Agent Supply-Chain Risk and Counterfactual Digital Twin},
  author = {Md Rocky Dewan},
  year   = {2026},
  url    = {(https://github.com/Rocky-Dewan/CORA-SC-Uncertainty-Aware-Multi-Agent-Supply-Chain-Risk-and-Counterfactual-Digital-Twin)}
}
```
