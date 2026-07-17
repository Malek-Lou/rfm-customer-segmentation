# RFM Customer Segmentation — Telecom Subscriber Base

## Overview

This project segments telecom subscribers using the **RFM (Recency, Frequency, Monetary)** methodology, then cross-validates those segments against **K-Means clustering** on a richer feature set. The goal is to identify which subscriber groups are most valuable and which are most at risk of churning, so retention and upsell efforts can be targeted.

The dataset resembles a prepaid/postpaid mobile subscriber base (values in TND — Tunisian Dinar), with fields covering recharge behavior, data/voice/SMS consumption, complaints, roaming, and payment method, alongside a churn flag used only for validation (never as a clustering input).

## Dataset

Synthetic subscriber-level data generated for educational purposes — no real customer information. Key fields include:
- `recence_jours`, `frequence_recharges_3mois`, `montant_moyen_tnd` — RFM inputs
- `conso_data_go`, `conso_voix_min`, `conso_sms` — usage behavior
- `nb_reclamations_12mois`, `type_ligne`, `roaming_actif`, `paiement_electronique` — enrichment features
- `Churn` — held out from clustering, used afterward to validate segment quality

## Technologies

Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · Jupyter Notebook

## Project Structure

```
segmentation/
│
├── Data/
│   └── Data3.csv
├── notebook/
│   └── rfm_customer_segmentation.ipynb
├── .gitignore
├── README.md
├── requirements.txt
└── LICENSE
```

## Methodology

1. Data cleaning (duplicates, missing values, derived revenue estimate)
2. Exploratory data analysis (distributions, correlations)
3. RFM scoring via quintile ranks, mapped to 8 named business segments
4. K-Means clustering — a simple 2-feature version and an enriched 9-feature version, with K chosen by silhouette score (cross-checked against elbow and Davies-Bouldin)
5. Per-sample silhouette inspection to catch weak/overlapping clusters
6. Cross-validation of K-Means clusters against RFM segments (crosstab + heatmap)
7. PCA projection for 2D interpretation of the enriched clustering
8. Business synthesis: churn rate and revenue contribution per segment, with retention/upsell recommendations

## Results

- RFM produces 8 business-named segments (e.g. *Clients Premium Fidèles*, *Clients à Risque de Résiliation*), ranked by total revenue contribution.
- The enriched K-Means clustering is compared against these segments to check whether usage-behavior data confirms or refines the RFM view.
- Churn rate is computed per segment/cluster — see the notebook's final synthesis section for which groups warrant retention focus vs. upsell vs. deprioritization.

## Author

Malek Louati
