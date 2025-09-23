# ML for Enterprise Network Anomaly Detection (UNSW-NB15)

This repository contains the project from the master’s thesis **“Investigating the Effectiveness of Supervised Machine Learning Algorithms for Detecting Cybersecurity Anomalies in Enterprise Network Traffic.”** It benchmarks multiple supervised models on the UNSW-NB15 dataset and adds explainability with SHAP and LIME.

## Highlights
- **Algorithms:** Random Forest, Multi-Layer Perceptron (MLP), XGBoost, plus a soft-voting **Ensemble**.
- **Explainability:** SHAP (global + local attributions) and LIME (local surrogate explanations).
- **Feature selection:** RFE used to reduce from 49 to **30** relevant features.
- **Best performance:** The Ensemble achieved the highest overall accuracy and weighted F1.
- **Dataset:** UNSW-NB15 (modern enterprise traffic with multiple attack categories).

## Results (test set)
| Model        | Accuracy | Weighted F1 | Notes |
|--------------|---------:|------------:|------|
| Random Forest| 0.7945   | 0.7736      | Strong on Generic/Exploits |
| MLP          | 0.7873   | 0.7660      | Solid baseline; weaker on rare classes |
| XGBoost      | 0.8058   | 0.7842      | Best single model |
| **Ensemble** | **0.8557** | **0.8370** | **Best overall** |

> Minority classes (e.g., Backdoors, Worms) remain challenging due to dataset imbalance.

## Repository structure
.
├─ data/
├─ notebooks/
├─ src/
│  ├─ preprocess.py
│  ├─ features.py
│  ├─ train_rf.py
│  ├─ train_mlp.py
│  ├─ train_xgb.py
│  ├─ train_ensemble.py
│  ├─ evaluate.py
│  └─ explainability.py
├─ reports/
│  ├─ figures/
│  └─ metrics/
├─ requirements.txt
└─ README.md

## Getting started
1. python -m venv .venv
   # Windows: .venv\Scripts\activate
   # macOS/Linux: source .venv/bin/activate
2. pip install -r requirements.txt
3. Place UNSW-NB15 CSVs under data/ (or update paths).
4. python src/train_rf.py
   python src/train_mlp.py
   python src/train_xgb.py
   python src/train_ensemble.py
5. python src/evaluate.py
   python src/explainability.py

## Requirements
pandas
numpy
scikit-learn
xgboost
shap
lime
matplotlib

## Notes
- RFE reduced to 30 features.
- SHAP = global importance; LIME = local explanations.
- Consider SMOTE/ADASYN for rare classes.

## Citation
Omondi Aldo Micha (2025). *Investigating the Effectiveness of Supervised Machine Learning Algorithms for Detecting Cybersecurity Anomalies in Enterprise Network Traffic*. Master’s Thesis, Berlin, Germany.
