# Experiment log

| Notebook | Kaggle notebook | Version | What it ran | Output used for |
|---|---|---|---|---|
| 01 | CUAD EDA and Dataset | — | Data loading, EDA, dataset build (DATA_SEED = 42) | `results/category_table.csv`, figures |
| 02 | CUAD Clause Classification - Training | v1 | 15 runs, seed 42 (3 encoders × 5 methods); fine-tuned weights saved | Kaggle dataset *CUAD seed 42 fine-tuned models* (used by Notebook 4 for the realistic-ratio check and LIME) |
| 02 | CUAD Clause Classification - Training | v2 | 15 runs, seed 13 | `results/encoder_results_by_seed.csv` |
| 02 | CUAD Clause Classification - Training | v3 | 15 runs, seed 7 | `results/encoder_results_by_seed.csv` |
| 03 | CUAD LLM Comparison | latest | 4 LLMs on the 1,000-clause evaluation subset | `results/llm_vs_encoders_1000_clauses.csv`, `eval_subset.csv` |
| 04 | CUAD Explainability - seed 42 models | v2 | Analysis v3: validation-based model selection, contract-level bootstrap CIs, Holm-corrected tests, TF-IDF baseline, shortcut diagnostic, data checks, realistic negative ratio, LIME | `results/analysis/*.csv` |
| 04 | CUAD Explainability - seed 42 models | v3 | Code fixes (bootstrap p +1 correction, 2xT4 inference cost, TF-IDF threshold tie-break) and threshold tie-break sensitivity on the 15 seed-42 models | `table_significance.csv`, `table_efficiency.csv`, `table_tfidf_baseline.csv`, `table_threshold_tiebreak_sensitivity.csv` |
| 05 | CUAD Sensitivity Checks | v1 | Baseline BCE retrained up to 10 epochs (seed 42, 3 runs, 2.4 h) + validation-selected ensembles of seed-42 models and TF-IDF | `table_bce_10_epochs.csv`, `table_ensembles_seed42.csv`, `table_ensemble_vs_single.csv` |

Fixed settings (Notebook 02): MAX_LEN 256, learning rate 3e-5, batch 16 per GPU, 4 epochs, 10 % warm-up, weight decay 0.01, early-stopping patience 2. Per-class thresholds tuned on the validation split.

Notebook 04 v2 notes: validation selects LEGAL-BERT + class weighting as best overall and RoBERTa + class weighting as best on rare clauses (val rare-F1 0.650 vs 0.632), so the LIME table uses the RoBERTa weighted seed-42 model. Back-translation: 2,607 clauses, mean word-set Jaccard with the original 0.558. Realistic-ratio check: 16,252 extra test sentences, 5.7 % receive a false label.
