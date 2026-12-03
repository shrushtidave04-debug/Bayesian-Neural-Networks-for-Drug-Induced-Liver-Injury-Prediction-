# Bayesian Neural Networks for Drug-Induced Liver Injury (DILI) Prediction

## Overview
Drug-Induced Liver Injury (DILI) is a major cause of drug attrition and clinical safety risk. Because DILI severity naturally spans ordered clinical risk levels, standard deterministic classifiers often overlook both ordinal structure and predictive uncertainty.

This project develops and evaluates **Ordinal** and **Multiclass Bayesian Neural Networks (BNNs)** to predict DILI severity while systematically investigating the impact of different prior distributions on predictive performance, calibration, and model complexity.

## Key Objectives
* **Ordinal vs. Multiclass Formulation:** Evaluate whether explicitly modeling ordered severity levels (Ordinal BNN) improves classification over standard categorical classification (Multiclass BNN).
* **Prior Sensitivity Analysis:** Compare three distinct weight priors—**Normal**, **Student-t**, and **Regularized Horseshoe**—to assess shrinkage behavior, robustness, and generalization.
* **Rigorous Probabilistic Evaluation:** Benchmark models across discriminative accuracy, proper scoring rules, and Bayesian information criteria.

## Methodology
* **Model Architectures:**
  * Ordinal Bayesian Neural Network
  * Multiclass Bayesian Neural Network
* **Prior Distributions Evaluated:**
  * **Normal Prior:** Standard Gaussian baseline
  * **Student-t Prior:** Heavy-tailed prior for improved robustness
  * **Regularized Horseshoe Prior:** Sparsity-inducing shrinkage prior
* **Evaluation Metrics:**
  * **Balanced Accuracy:** Accounts for class distribution across severity levels
  * **Brier Score:** Evaluates probability calibration and prediction accuracy
  * **WAIC (Widely Applicable Information Criterion):** Assesses out-of-sample predictive fit penalized for effective model complexity

## Key Findings
* **Ordinal Advantage:** The **Ordinal BNN** consistently outperformed the Multiclass BNN across reported comparisons by leveraging the natural ordering of DILI severity classes.
* **Optimal Prior Selection:** Among the tested priors, the **Student-t prior** delivered the strongest overall performance across Balanced Accuracy, WAIC, and Brier Score metrics.

## Repository Contents
* `BNN_sem3_grp6-compressed.pdf` — Project presentation slides summarizing methodology, experiments, and visual results.
* `SEM3_Report_Group6 (2).pdf` — Detailed technical report covering statistical formulation, prior comparisons, and evaluation findings.
* `BNN research paper org.pdf` — Reference literature and foundational research paper.
* `A Bayesian neural network for toxicity prediction...` — Supporting research documentation on Bayesian modeling for toxicity prediction.
* `run_log.txt` — Execution and training logs from model experiments.

## Author
**Shrushti Rahul Dave**  
M.Sc. in Statistics and Data Science | SVKM's NMIMS, Mumbai  
[GitHub Profile](https://github.com/shrushtidave04-debug)
