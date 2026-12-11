# CS 746 — Exploratory, Statistical, and Machine-Learning Analysis of DNS-over-HTTPS Traffic

This repository investigates observable network-flow differences between selected benign Cloudflare DNS-over-HTTPS (DoH) traffic and malicious DNSCat2 tunneling traffic. The research begins with exploratory data analysis, statistical inference, and robustness checks, then evaluates two benign-only novelty-detection methods and two supervised classification methods. The findings apply to these two selected collection scenarios, not to all encrypted DNS traffic.

## Research questions

1. Which packet-volume, packet-size, ratio, connection-duration, and timing features differ between the selected benign and malicious flows?
2. Which differences remain meaningful after multiple-testing correction, effect-size analysis, deduplication, and balanced subsampling?
3. How do benign-only anomaly detection (Isolation Forest and LOF) and supervised classification (Logistic Regression and Random Forest) compare on a held-out, row-level test split?

## Dataset

**Source:** CIRA-CIC-DoHBrw-2020, Canadian Institute for Cybersecurity, University of New Brunswick.

| CSV file | Scenario | Rows |
| --- | --- | ---: |
| `normal_doh_traffic_cloudflare_server (1).csv` | Benign Cloudflare DoH | 2,350 |
| `dnscat2_data_4 (1).csv` | Malicious DNSCat2 traffic | 10,298 |
| **Total** | | **12,648** |

The exploratory audit reported no missing values, 57 exact duplicate rows, and one constant numeric field (`mindelay`), leaving **15 variable numeric predictors**. The machine-learning notebooks remove exact duplicate flow records *before* splitting, resulting in 12,591 rows. Both `traffic_class` (target label) and `is_doh` (source label) are explicitly excluded from model predictors.

**Data provenance and limits:** The CSVs already contain extracted flow features. This project does not claim to independently reconstruct these features from raw PCAP files. Feature scaling and physical units have not been independently verified. The two scenarios may differ in collection conditions as well as maliciousness; class proportions do not represent real network prevalence. Verify the dataset's redistribution terms before making its files public.

## Notebooks — run in this order

| Notebook | Purpose |
| --- | --- |
| `01_Data_Exploration_Final.ipynb` | Class distribution, feature audit, descriptive statistics, histograms, boxplots, correlations, scatterplots, and interpretive notes. Completed exploration with interpretation of the principal figures. |
| `02_Statistical_Analysis_Final.ipynb` | Two-sided Mann–Whitney U, Cliff's delta, Benjamini–Hochberg FDR correction, effect-size ranking, CSV export, and additional consistency checks. Includes a feature-redundancy diagnostic. |
| `03_Robustness_Analysis_Final.ipynb` | Duplicate-removal sensitivity, 20 class-balanced subsamples, and Spearman feature redundancy. |
| `04_Unsupervised_Anomaly_Detection_Final.ipynb` | Isolation Forest and LOF (`novelty=True`) trained on benign flows; evaluation on held-out benign and malicious flows with thresholds based on benign validation scores. |
| `05_Supervised_Classification_Final.ipynb` | Logistic Regression and Random Forest; held-out evaluation, ROC/PR plots, confusion-matrix counts, feature importances, and cross-model results export. |

**Final files:** All five notebooks listed above are the corrected, executed submission versions. Earlier Draft, Finaldraft, and uncorrected modeling duplicates are not required for reproduction.

## Environment setup (macOS / VS Code)

Open VS Code in the folder containing the notebooks and the two CSV files. Select the Python interpreter in `.venv/bin/python` as the Jupyter kernel.

```bash
# Create the virtual environment ONLY if one does not already exist:
python3 -m venv .venv

# Use the project interpreter explicitly to avoid accidentally using Anaconda:
./.venv/bin/python -m pip install -r requirements.txt

# Verify the installed imports:
./.venv/bin/python -c "import numpy, pandas, scipy, statsmodels, sklearn, matplotlib, seaborn; print('Ready')"
```

The Python environment used for the project was Python 3.15 on macOS; the notebooks require compatible builds of the packages listed in `requirements.txt`. A different supported Python version may also work, but package availability can vary.

## Reproducing experiments

1. Keep the input CSVs at the project root with their **exact original names**.
2. Select the `.venv` Jupyter kernel, then **Run All** and save the notebooks in the order shown above.
3. The first three notebooks analyze the full dataset and its sensitivity variants. The last two remove exact duplicate flow records before stratified **60/20/20 train/validation/test** partitioning with random seed 42.
4. Isolation Forest and LOF train only on benign training records; their thresholds use the 95th percentile of benign validation anomaly scores. Logistic Regression and Random Forest train on labeled training records. Model preprocessing is fitted to training data only.
5. Inspect the outputs in `results/` and ensure the figures and tables match the submitted final report.

## Selected statistical findings

Across the 15 varying numerical features, 14 met the Benjamini–Hochberg FDR-adjusted significance threshold in the original comparison. Cliff's delta described the strength and direction of rank-based differences. The significance decision for `num_pkts_ration` changed after removing the 57 duplicates. The 20 balanced-subsample checks supported the stability of most differences. Strongly correlated feature pairs suggest redundant information.

## Selected corrected model findings

| Model | Precision | Recall | F1-score |
| --- | ---: | ---: | ---: |
| Isolation Forest | 0.9908 | 0.8335 | 0.9054 |
| LOF (novelty) | 0.8821 | 0.0835 | 0.1525 |
| Logistic Regression | 1.0000 | 0.9990 | 0.9995 |
| Random Forest | 1.0000 | 1.0000 | 1.0000 |

These figures reflect the *corrected* saved test-run outputs and should be verified against newly generated CSVs if the notebooks are rerun. The nearly perfect supervised scores **must not** be interpreted as proven performance on new capture environments: the evaluation uses a random **row-level split** of two distinct collection scenarios. Relationships among flows, feature redundancy, and dataset-specific artifacts could inflate apparent generalization. Supervised and benign-only approaches also have different training information, so comparison should acknowledge this difference.

## Generated files

The notebooks write CSV summaries and visualizations in `results/`, including:

- `statistical_feature_comparison.csv`
- `robustness_baseline.csv`, `robustness_dedup_comparison.csv`, `robustness_balanced_sampling.csv`, `robustness_feature_correlations.csv`
- `unsupervised_model_metrics.csv`, `unsupervised_test_predictions.csv`, `unsupervised_roc_pr.png`
- `supervised_model_metrics.csv`, `supervised_test_predictions.csv`, `supervised_roc_pr.png`, `supervised_rf_feature_importances.csv`, `supervised_rf_importances.png`
- `all_model_comparison.csv` (generated when Notebook 04 has already produced its metrics)

## Reproducibility, limitations, and submission

- Notebook inputs are selected, pre-extracted flow features; neither payload inspection nor a deployable detector is claimed.
- Splitting takes place at the **row** level, not by capture/host/session. Independent-capture validation is not provided.
- ROC-AUC, PR-AUC, precision, recall, F1, and confusion-matrix counts describe this fixed experiment only; model thresholds matter.
- Do **not** commit `.venv/`, `.venv-pcap/`, caches, credentials, or unnecessary duplicate notebooks.
- Source code, figures, dataset attribution, results, and this documentation support reproducibility. Follow the course's AI-use disclosure and academic-integrity policy in the report.

**Repository:** https://github.com/Yoelsahle/CS746_DoH_Traffic_Analysis

**Dataset citation:** Canadian Institute for Cybersecurity, University of New Brunswick, *CIRA-CIC-DoHBrw-2020* (2020). See the final report for additional methodological citations.
