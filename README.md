# Rare Clause Classification in Legal Contracts (CUAD)

MSc Data Science & AI research project — Liverpool John Moores University (via upGrad).

This project tests how class-imbalance handling changes transformer performance on **rare legal clause types** in the CUAD dataset. It also compares fine-tuned encoders with large language models (GPT and Gemini) used through prompting.

## Research questions
1. To what extent does legal-domain pre-training (LEGAL-BERT) outperform general-purpose transformers (BERT and RoBERTa) for clause classification on CUAD when all models are fine-tuned under identical experimental conditions?
2. How much can class-imbalance techniques (inverse-frequency class weighting, focal loss, oversampling and back-translation augmentation) improve per-class F1 on rare clause types?
3. How do GPT and Gemini models perform on the same task in zero-shot and few-shot settings, and how does their accuracy compare against fine-tuned encoders once operating cost per thousand clauses is taken into account?
4. Which clause categories remain hardest after these interventions, and what do the models' errors reveal about difficult clauses?
5. Does the ranking of models remain stable across random seeds?

## Workflow

```mermaid
flowchart TD
    A[CUAD v1 dataset<br/>510 contracts, 41 categories] --> B[Notebook 1: preprocessing + EDA<br/>clause-level data, 38 labels, 408/102 split]
    B --> C[Notebook 2: encoder fine-tuning<br/>3 models x 5 methods x 3 seeds]
    B --> D[Notebook 3: LLM comparison<br/>GPT-4.1, GPT-4.1-mini, Gemini 3.5 Flash, Gemini 3.1 Flash-Lite<br/>zero-shot and few-shot]
    C --> E[Evaluation<br/>macro-F1, rare-class F1, cost, speed]
    D --> E
    E --> F[Notebook 4: results analysis<br/>mean ± sd over seeds, error analysis, LIME]
```

## Repository structure

| Folder / file | Contents |
|---|---|
| `notebooks/01_CUAD_EDA_and_Dataset.ipynb` | Loads CUAD, builds the clause-level multi-label dataset (positive clauses + sampled "no clause" sentences), train/validation/test split, exploratory analysis and figures |
| `notebooks/02_Train_Encoders_Imbalance.ipynb` | Fine-tunes BERT-base, RoBERTa-base and LEGAL-BERT-base with 5 imbalance strategies and 3 random seeds; per-class thresholds tuned on validation |
| `notebooks/03_LLM_Comparison.ipynb` | Prompts GPT and Gemini models on the same 1,000-clause stratified test subset; records F1, cost and latency |
| `notebooks/04_Results_Analysis.ipynb` | Combines all runs: tables, mean ± standard deviation, significance tests, per-class error analysis, LIME explanations |
| `notebooks/05_Sensitivity_Checks.ipynb` | Sensitivity checks: baseline BCE retrained for up to 10 epochs (seed 42) and validation-selected ensembles of the saved seed-42 models + TF-IDF |
| `results/` | Result tables (CSV) |
| `figures/` | EDA figures from Notebook 1. The Chapter 5 figures (Figures 5.1–5.5: model comparison, imbalance strategies, per-category F1, rare-category heatmap, LIME) are written by Notebook 4 to `figures/` in its Kaggle output |
| `docs/` | Experiment log (Kaggle version → what it ran), LLM setup (models, prices) and the exact LLM prompts |

## Setup used
- **Data:** CUAD v1 (Hendrycks et al., 2021). Official split: 408 training / 102 test contracts; 10% of training contracts held out for validation (`DATA_SEED = 42`). Categories with fewer than 51 contracts are counted as *rare*, and those with 204 or more as *frequent*.
- **Encoders:** `bert-base-uncased`, `roberta-base`, `nlpaueb/legal-bert-base-uncased`. Max length 256, learning rate 3e-5, batch size 16, 4 epochs, 10% warm-up, early stopping on validation macro-F1 (patience 2).
- **Imbalance methods:** plain BCE (baseline); class-weighted BCE (square-root inverse frequency, capped at 30); focal loss (γ = 2); oversampling of rare classes to 150 examples; back-translation (English → German/French → English with MarianMT).
- **Compute:** Kaggle free GPU (2 × NVIDIA T4), about 20 minutes per training run.
- **LLMs:** OpenAI GPT-4.1 and GPT-4.1-mini; Google Gemini 3.5 Flash and Gemini 3.1 Flash-Lite. Temperature 0, JSON output, 10 clauses per request.

## How to run
1. Upload a notebook to Kaggle and turn on **GPU T4 ×2** and **Internet**.
2. Run notebooks 1 → 2 → 3 → 4. Notebook 2 skips runs that are already finished, so it can be run one seed at a time by attaching the previous version's output as input.
3. For Notebook 3, add `OPENAI_API_KEY` and `GEMINI_API_KEY` as Kaggle Secrets. Never put keys in the code.

## Results so far
All 45 encoder runs are complete (3 models × 5 methods × seeds 42, 13 and 7).

Test macro-F1 / rare-category macro-F1, mean ± sd over 3 seeds (`results/encoder_results_mean_sd_3_seeds.csv`):

| Method | BERT | RoBERTa | LEGAL-BERT |
|---|---|---|---|
| Baseline BCE | 0.323 ± 0.064 / 0.016 | 0.472 ± 0.003 / 0.008 | 0.494 ± 0.028 / 0.035 |
| Class weighting | 0.656 ± 0.018 / 0.497 | 0.678 ± 0.004 / 0.541 | **0.705 ± 0.011 / 0.597** |
| Focal loss | 0.613 ± 0.027 / 0.310 | 0.671 ± 0.006 / 0.451 | 0.698 ± 0.014 / 0.519 |
| Oversampling | 0.445 ± 0.045 / 0.187 | 0.622 ± 0.016 / 0.428 | 0.650 ± 0.022 / 0.472 |
| Back-translation | 0.483 ± 0.052 / 0.123 | 0.636 ± 0.020 / 0.373 | 0.637 ± 0.010 / 0.383 |

| TF-IDF + logistic regression (classical baseline, single run) | 0.656 / 0.531 | | |

Per-seed numbers are in `results/encoder_results_by_seed.csv`. The LLM comparison on the same 1,000-clause subset is in `results/llm_vs_encoders_1000_clauses.csv`. Gemini 3.1 Flash-Lite zero-shot latency is not reported: its timing was distorted by API retries/back-off.

Note on threshold tuning: per-category thresholds were chosen on validation with the first-best value on a 0.05–0.95 grid (ties resolve to the lowest threshold). This rule was identical for all 45 runs, so comparisons are like-for-like; its effect was checked on the 15 seed-42 models (`results/analysis/table_threshold_tiebreak_sensitivity.csv`): with a middle-of-ties rule, macro-F1 changes by -0.019 to +0.007 (mean -0.004) and the top configurations (LEGAL-BERT + class weighting, then focal loss) are unchanged.

Sensitivity checks (Notebook 5, seed 42):
- **Longer training of the baseline loss** (`table_bce_10_epochs.csv`): with up to 10 epochs instead of 4, plain BCE improves a lot (LEGAL-BERT macro-F1 0.462 → 0.696, rare-F1 0.000 → 0.503; RoBERTa rare 0.009 → 0.413; BERT rare 0.038 → 0.240). Class weighting with only 4 epochs still gives higher rare-F1 for every model (0.637 / 0.512 / 0.486). So the 4-epoch baselines were under-trained, and part of the imbalance-method gain is faster learning of rare classes; class weighting still leads on rare clauses. (Class weighting itself was not retrained for 10 epochs.)
- **Ensembles** (`table_ensembles_seed42.csv`): the combination chosen on validation (LEGAL-BERT weighted + LEGAL-BERT focal + TF-IDF) reaches test macro-F1 0.725 vs 0.714 for the best single model, but the gain is not significant (+0.011, 95% CI [-0.013, 0.037], p = 0.39) and rare-F1 is lower (0.607 vs 0.637).

Notebook 4 (`results/analysis/`):
- Model selection uses validation scores only: LEGAL-BERT + class weighting is best overall, RoBERTa + class weighting is best on rare clauses (`table_validation_ranking.csv`).
- Contract-level bootstrap 95% confidence intervals for every configuration (`table_bootstrap_ci.csv`) and 9 paired comparisons with Holm correction (`table_significance.csv`). All macro-F1 differences are significant except class weighting vs focal loss for LEGAL-BERT; most rare-F1 differences between encoders are not significant after correction.
- Realistic setting: on every sentence of the test contracts (10.7 negatives per clause) macro-F1 drops from 0.714 to 0.586 and macro precision from 0.715 to 0.512 (`table_realistic_negative_ratio.csv`).
- Shortcut diagnostic: length/punctuation alone separates clause from no-clause sentences with AUC 0.763 (`table_shortcut_diagnostic.csv`).
- LIME explanations for rare clauses (`table_lime_rare_roberta_weighted_s42.csv`), error analysis, data-quality checks and efficiency/cost.

## Reference
Hendrycks, D., Burns, C., Chen, A. and Ball, S. (2021) *CUAD: An Expert-Annotated NLP Dataset for Legal Contract Review*. NeurIPS Datasets and Benchmarks Track.
