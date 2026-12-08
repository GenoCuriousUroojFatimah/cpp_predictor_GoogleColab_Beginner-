# CPP Predictor: a simple cell-penetrating peptide classifier

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/cpp-predictor/blob/main/notebooks/01_cpp_predictor.ipynb)

A beginner-level machine learning project that predicts whether a peptide can
penetrate cells, using only its amino acid composition.

This is **module 1** of a larger project on tumour-targeted delivery of drugs to
intracellular targets. The long-term idea is a peptide that enters cells, but only
becomes active near tumours (for example, when it is released by tumour-associated
MMP enzymes). This first module is the "get inside the cell" part, and it also
serves as a baseline for learning and testing the workflow.

## Why this project

Many cancer drugs target membrane proteins, and cells often become resistant to them.
Intracellular targets are an alternative, but many drugs cannot cross the cell
membrane. Cell-penetrating peptides (CPPs) are one way to carry cargo inside cells.
A fast computational filter for CPPs can help shortlist candidates before any
lab work.

## Data

- **Source:** MLCPP 2.0, Layer 1 datasets (training and independent sets).
  Download page: https://balalab-skku.org/mlcpp2/download/
- **Training set:** 1,142 peptides (573 non-CPP, 569 CPP)
- **Independent test set:** 2,341 peptides (157 CPP, 2,184 non-CPP)
- **Citation:** TODO: add the MLCPP 2.0 paper citation exactly as the authors request.

Data checks performed:
- No duplicate sequences within either set.
- No non-standard amino acid letters.
- 4 peptides were present in both the training and test sets (all labelled CPP in both).
  They were **removed from the training set**, so the independent test set is unchanged.

## Method

- **Features:** the fraction of each of the 20 amino acids in the peptide (20 features).
- **Models:** Logistic Regression (simple baseline) and Random Forest (300 trees).
- **Evaluation:** only on the independent test set, which was never used for training.
- **Stability:** Random Forest was repeated with 5 different random seeds.
- **Similarity check:** for each test peptide, I measured its highest similarity to any
  training peptide (shared 3-letter fragments, 0 = nothing shared, 1 = identical).
  I then re-scored the model on test peptides with similarity below 0.25
  (2,225 peptides, 45 of them CPPs).
- **Extra test:** adding dipeptide composition (420 features in total) to see if
  amino acid order helps.

## Results (independent test set)

| Model | AUC | MCC |
|---|---|---|
| Logistic Regression | 0.887 | 0.502 |
| Random Forest (seed 42) | 0.935 | 0.546 |
| Random Forest (mean of 5 seeds) | 0.936 ± 0.001 | 0.557 ± 0.006 |
| Random Forest + dipeptide features (mean of 5 seeds) | 0.934 ± 0.001 | 0.542 ± 0.006 |

Random Forest (seed 42, 0.5 cutoff): precision 0.411, recall 0.834.

**Low-similarity test peptides** (similarity to training < 0.25):

| Model | AUC |
|---|---|
| Random Forest (seed 42) | 0.822 |
| Random Forest, AAC only (mean of 5 seeds) | 0.828 ± 0.003 |
| Random Forest + dipeptide (mean of 5 seeds) | 0.805 ± 0.004 |

![ROC curve](results/roc_curve.png)

### How to read these results

- **AUC** is 0.5 for random guessing and 1.0 for perfect separation.
- **MCC** is 0 for chance-level performance and 1 for perfect. It is more informative
  than accuracy here because the test set is unbalanced.
- Only about 7% of the test peptides are CPPs, so a model that always answers
  "not CPP" scores 93.3% accuracy while being useless. Accuracy is therefore not
  used as a main metric.
- The model finds most real CPPs (recall about 0.83), but only about 4 in 10 of its
  CPP calls are correct (precision about 0.41). It is better suited as a screening
  filter, followed by a check of a shortlist, than as a final decision.
- Performance drops from AUC about 0.94 on the full test set to about 0.82 on peptides
  that look unlike the training data. The second number is the more realistic
  expectation for genuinely new peptides.
- Dipeptide features did not improve performance. The differences are small, and the
  ± values show only variation between random seeds, not uncertainty from the small
  test set.

## Limitations

- **No wet-lab validation.** Predictions are hypotheses, not confirmed results.
- **Crude similarity measure.** Shared 3-letter fragments are a rough measure for very
  short peptides, so the low-similarity analysis is a sanity check, not an exact answer.
- **Small subgroup.** The low-similarity subset has only about 45 CPPs, so its scores
  are noisy.
- **Uncertain negatives.** Public CPP datasets may contain negatives that were not
  experimentally tested for uptake.
- **Features ignore order.** The main model only uses composition, not sequence order
  or structure.
- **Not compared with published results yet.** TODO: add MLCPP 2.0's published scores
  on the same independent set and compare directly.

## Repository structure

```
cpp-predictor/
├── README.md
├── requirements.txt
├── notebooks/
│   └── 01_cpp_predictor.ipynb
├── data/
│   ├── Layer1_training.txt
│   └── Layer1_Independent.txt
└── results/
    ├── roc_curve.png
    └── results.csv
```

## How to run

1. Open `notebooks/01_cpp_predictor.ipynb` in Google Colab (button at the top).
2. Put the two data files in `/content/drive/MyDrive/cpp-predictor/data/` on your
   Google Drive (or change the `base` path in the notebook), then run all cells.
3. Training takes a few seconds on a CPU, so no GPU is needed.

## Next steps

1. Module 2: predict whether a short linker sequence can be cleaved by tumour-associated
   MMP enzymes.
2. Combine both modules to rank designs of tumour-activated cell-penetrating peptides.

## License

MIT
