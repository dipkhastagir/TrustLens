<div align="center">

# TrustLens

**A diagnosis pipeline that knows when to ask for help**

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Notebook](https://img.shields.io/badge/notebook-executed-orange)
![Topic](https://img.shields.io/badge/topic-trustworthy%20ML-purple)

</div>

TrustLens is a tabular diagnosis pipeline that does more than predict. It reports how far its own answer deserves to be trusted and hands doubtful patients to a clinician. It is built and tested on the Wisconsin Diagnostic Breast Cancer records bundled with scikit learn, so nothing needs to be downloaded.

<p align="center">
  <img src="figures/fig_pipeline.png" alt="TrustLens pipeline" width="95%">
</p>

## What is inside

| Addition | What it does |
|---|---|
| Consensus Feature Ranking | Merges mutual information, ANOVA F, forest importance and L1 logistic weights by mean rank |
| Brier Weighted Calibrated Ensemble | Calibrates five learners and weights each vote by its out of fold Brier score |
| Conformal Referral Gate | Refers a patient to a clinician when the conformal label set is not a single label |
| Cost Aware Decision Threshold | Sets the cut point from the cost of a missed cancer, which gives 1 in 6 instead of 1 in 2 |
| Noise Aware Conformal Calibration | Calibrates the gate on clean and noisy copies so coverage holds up under sensor noise |

## Results

Means over 10 repeated stratified splits with 114 test patients each. Rates are per 1000 patients and cost is 5 per missed cancer plus 1 per false alarm.

| Model | Accuracy (%) | Brier x1000 | ECE x1000 | Missed cancers per 1000 | Cost per 1000 |
|---|---|---|---|---|---|
| Random forest, 30 features | 94 | 40 | 46 | 33 | 189 |
| Equal vote raw, 30 features | 97 | 26 | 37 | 19 | 108 |
| Equal vote raw, ranked features | 97 | 27 | 40 | 21 | 116 |
| Brier weighted calibrated, 30 features | 97 | 28 | 56 | 23 | 125 |
| TrustLens core | 97 | 28 | 54 | 24 | 128 |

Moving the cut point to 1 in 6:

| Threshold rule | Missed cancers per 1000 | False alarms per 1000 | Cost per 1000 |
|---|---|---|---|
| Fixed 0.50 | 24 | 10 | 128 |
| Bayes 1 in 6 | 9 | 57 | 101 |
| Empirical on calibration part | 22 | 11 | 120 |

<p align="center">
  <img src="figures/fig_results.png" alt="TrustLens results" width="95%">
</p>

The honest reading of these tables: most of the accuracy gain over a random forest comes from voting itself, the calibration step did not improve probability quality, and the cost aware cut point gave the clearest practical gain. Noise aware calibration helps coverage under heavy noise but does not reach the target.

## Repository layout

```
TrustLens/
├── notebooks/
│   └── TrustLens_Experiments.ipynb
├── figures/
│   ├── fig_pipeline.png
│   └── fig_results.png
├── results/
│   ├── model_ladder.csv
│   ├── significance_tests.csv
│   ├── cost_threshold.csv
│   ├── conformal_gate.csv
│   ├── conformal_sweep.csv
│   ├── confidence_sweep.csv
│   ├── noise_gate.csv
│   ├── noise_models.csv
│   ├── feature_stability.csv
│   ├── feature_selection_counts.csv
│   ├── top_consensus_features.csv
│   ├── ensemble_members_split0.csv
│   ├── per_split_metrics.csv
│   └── summary.json
├── CITATION.cff
├── LICENSE
├── README.md
└── requirements.txt
```

## Run it

```bash
git clone https://github.com/dipkhastagir/TrustLens.git
cd TrustLens
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebooks/TrustLens_Experiments.ipynb
```

The full run takes a few minutes on one CPU and is deterministic, so every table and figure in this repository is reproduced exactly.

## Authors

Dip Khastagir, Rashna Rahman Richita, Md. Shohan Molla and Mesbah Uddin Bhuiyan  
Department of Computer Science, Faculty of Science and Technology, American International University-Bangladesh

## References

1. W. N. Street, W. H. Wolberg, and O. L. Mangasarian, "Nuclear feature extraction for breast tumor diagnosis," in Proc. IS&T/SPIE Int. Symp. Electronic Imaging: Science and Technology, vol. 1905, San Jose, CA, USA, 1993, pp. 861-870.
2. C. Guo, G. Pleiss, Y. Sun, and K. Q. Weinberger, "On calibration of modern neural networks," in Proc. 34th Int. Conf. Mach. Learn. (ICML), Sydney, NSW, Australia, 2017, pp. 1321-1330.
3. A. N. Angelopoulos and S. Bates, "Conformal prediction: A gentle introduction," Found. Trends Mach. Learn., vol. 16, no. 4, pp. 494-591, 2023.

## License

Released under the MIT License.
