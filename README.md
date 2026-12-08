# CMPS6730 Project: Are We Cooks Or Cooked Project 
By Tony Tanprasertkut and Martin Rosales

# Contextual ingredient substitution

This project suggests a replacement for one ingredient in a recipe and tests whether looking at the rest of the recipe and its cuisine gives better suggestions than a fixed substitute list. Everything runs in one notebook, `ingredient_substitution_final_run.ipynb`.

The notebook:

1. downloads four public recipe collections and combines them,
2. normalises ingredient names, removes duplicates and splits recipes 70/15/15 into train, validation and test,
3. fits six baseline methods (popularity, two co-occurrence models, two association-rule models, Word2Vec), globally and per cuisine,
4. scores the recipe-blind baselines on known substitution pairs (Hit@k, MRR),
5. ranks substitutes for 60 held-out test cases with the baselines and three context-aware methods,
6. builds blind annotation sheets from those rankings and scores each method from the returned ratings,
7. writes report tables and figures to a `figures` folder.

## Data

| Source | Where it comes from | Recipes kept |
|---|---|---|
| Eight Portions (Allrecipes, Epicurious, Food Network) | `https://eightportions.com/recipes_raw.zip` | 119,082 |
| Food.com | Kaggle `irkaal/foodcom-recipes-and-reviews` | 390,398 |
| Food.com | Kaggle `shuyangli94/food-com-recipes-and-user-interactions` | 120,414 |
| RecipeNLG, sampled to 300,000 | Kaggle `paultimothymooney/recipenlg` | 289,518 |

After cleaning there are 919,412 recipes and 19,187 ingredient names. Cuisine labels come only from Food.com tags and cover 6.2% of recipes; the other sources feed the global models only.

## Methods

Baselines rank candidates for an ingredient without seeing the recipe:

- `popularity`: most frequent ingredients, the same list for every query.
- `cooccurrence_context` / `cooccurrence_direct`: PPMI co-occurrence, compared by profile similarity or directly.
- `assoc_rules_context` / `assoc_rules_direct`: FP-growth pairwise rules (mlxtend), compared by confidence profiles or ranked by lift.
- `word2vec`: skip-gram embeddings over shuffled recipes (gensim), ranked by cosine similarity.

The `context` variants are the defaults because substitutes rarely appear in the same recipe while complements do, so direct co-occurrence finds complements. Each baseline also has a per-cuisine version (`_cuisine`) for the 16 cuisines with at least 300 training recipes.

Context-aware methods re-rank a shared candidate pool built from the Word2Vec and association-rule suggestions:

- `w2v_contextual`: weighted sum of similarity to the replaced ingredient and fit with the rest of the recipe, using both Word2Vec vector tables.
- `lm_only`: log-probability of the candidate after a prompt that gives the cuisine, the ingredients and the ingredient to replace (Qwen2.5-1.5B on GPU, Qwen2.5-0.5B on CPU).
- `lm_rerank`: the language-model score combined with Word2Vec similarity.

All methods share one candidate filter, so their differences come from ranking.

## Running it

The notebook is written for Google Colab.

1. Open it in Colab. It mounts Google Drive and keeps data, fitted models, test cases, predictions and annotation files in `MyDrive/cooks_or_cooked`. Outside Colab it uses a local `data/` folder.
2. The Kaggle datasets are public and usually download without credentials. If a download is refused, add Colab secrets `KAGGLE_USERNAME` and `KAGGLE_KEY`, or a single `KAGGLE_API_TOKEN`.
3. For section 6, switch to a GPU runtime (Runtime > Change runtime type > T4 GPU) if the predictions have to be computed.
4. Run all cells.

Main dependencies: pandas, numpy, scipy, mlxtend, gensim, transformers, torch, openpyxl, scikit-learn, matplotlib, kagglehub. The first cell installs them.

### Cached and frozen files

Cached files are reused on later runs, which keeps re-runs fast:

| File | Rebuilt when |
|---|---|
| `recipes_combined.pkl` | `REBUILD_DATA = True` (also refits the models) |
| `fitted_models.pkl` | `REFIT_MODELS = True` |

These files are frozen so that re-running cannot change what the annotators saw. Delete a file to regenerate it, and delete everything after it in the chain too:

| File | Contents |
|---|---|
| `test_cases.csv` | the 60 test cases |
| `test_predictions.csv` | top 10 suggestions per method and case |
| `annotation/annotation_key.csv`, `to_annotate_A.xlsx`, `to_annotate_B.xlsx` | annotation items and the blank sheets |

Change `MAX_RECIPES`, the normaliser or a model setting only together with the matching rebuild flag.

### Known substitution pairs

Section 5 reads `substitution_pairs.csv` from the data folder, with columns `original, substitute` and optionally `cuisine` (names as in `CUISINE_TAGS`, for example `indian`, `southern_us`). Without the file it falls back to 12 placeholder pairs, which only show that the code runs.

## Annotation

Each annotator gets an identical sheet with the top 3 suggestions of six methods for every test case: 730 items, pooled and shuffled, with no method names. The rating scale and guidelines are on the sheet's Instructions tab (2 = good substitute in this recipe, 1 = acceptable, 0 = does not work).

1. In `cooks_or_cooked/annotation`, annotator A downloads `to_annotate_A.xlsx` and annotator B `to_annotate_B.xlsx`.
2. Fill in the Rating column for every row without discussing ratings with the other annotator.
3. Save as `annotated_A.xlsx` or `annotated_B.xlsx` (a CSV with the same columns also works) in the same folder. Keep the `item_id` values unchanged.
4. Re-run section 7.2. One sheet gives method scores; two sheets also give agreement.

## Outputs

Section 8 writes these to `figures/` in the data folder:

- `dataset_cleaning_steps.csv`, `dataset_by_source.csv`, `dataset_by_cuisine.csv`
- `context_dependence.png` / `.csv`: how much each method's suggestions change across cuisines
- `contrast_examples.csv`: butter, sour cream and vegetable oil replaced in four cuisines each
- `method_agreement.png` / `.csv`: top-3 overlap between methods
- `alpha_sensitivity.png` / `.csv`: effect of the `w2v_contextual` weight
- `summary_table.csv`: pair scores, annotation scores and context dependence per method

Section 7 also writes `annotation/ratings_merged.csv` and `annotation/annotation_results.csv`.

## Current results

From the final run, with annotator A only:

| Method | P@3 | 95% CI | rating@3 |
|---|---|---|---|
| lm_rerank | 0.683 | 0.59 to 0.77 | 1.033 |
| word2vec | 0.656 | 0.57 to 0.74 | 1.039 |
| lm_only | 0.578 | 0.49 to 0.67 | 0.856 |
| w2v_contextual | 0.556 | 0.45 to 0.66 | 0.889 |
| assoc_rules_context | 0.161 | 0.11 to 0.22 | 0.233 |
| word2vec_cuisine | 0.122 | 0.07 to 0.18 | 0.161 |

The top four methods are not clearly separated, and recipe-blind Word2Vec is as good as the best context-aware method. 

The full write-up is in `Ingredient substitution report.docx`.
