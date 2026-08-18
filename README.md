# Fashion Color-Emotion Classification

Research code from a government-funded SME technology development project (Korean Ministry of SMEs and Startups, 중소벤처기업부) building a generative-AI "virtual showroom" system for automated fashion lookbook generation, in collaboration with a multi-brand fashion e-commerce company. This repo covers the color-analysis component: linking clothing color to emotional/aesthetic keywords (e.g. "warmth," "neutral," "sophisticated") — dominant-color extraction from product images, a color→emotion classifier, and a prototype API for serving predictions. The production version of this feature was implemented in TensorFlow.js; this repo holds the Python-side research and modeling work behind it.

This research is being written up as *"Color Extraction and Clustering Methods for Sentiment Analysis of Fashion Items: Comparing Machine Learning Methodologies"* (Y. Kim, J. Lee — manuscript in preparation), which benchmarks 8 color-extraction/clustering methodology combinations (2 libraries × 4 ML algorithms) by Silhouette Coefficient, then trains a feed-forward neural net on the resulting color features against brand merchandisers' emotion-keyword scores (evaluated by MAE, MSE, RMSE, Pearson correlation).

This is an earlier, exploratory precursor to the more complete [color-sentiment-fashion-ai](../color-sentiment-fashion-ai) project (CLIP embeddings, conformal prediction, SHAP interpretability), which develops the same research direction further with multi-modal features.

## Notebooks

- **`dataset.ipynb`** — extracts dominant colors per product image (`ColorThief`) and bins them against a custom emotional-keyword color dictionary.
- **`colorextract.ipynb`** — standalone top-N dominant color extractor per image.
- **`freq.ipynb`** — trains a logistic regression color→emotion classifier using `datadictionary.xlsx` as the color/emotion mapping ground truth, with train/test split and a confusion matrix.
- **`nlp.ipynb`** — TF-IDF + KMeans clustering over emotion/style keywords (e.g. "sophisticated") to group related terms.
- **`new.ipynb`** — a small Flask API prototype serving a KNN color→keyword classifier.

## Data

- `basis/` — the color-emotion mapping tables (`color-emotion*.xlsx`, `basis.xlsx`) and extracted-color outputs (`image_emotions*.csv`, `output_colors.csv`).
- `datadictionary.xlsx`, `train.csv`, `test.csv` — the color/emotion label dictionary and its train/test split.
- `TOP/`, `BOTTOM/`, `OUTER/`, `DRESS/`, `test/` — the raw product image dataset, organized by garment category. Excluded from git via `.gitignore` (large; not core to showcasing the approach).

## Requirements

```
pandas
numpy
scikit-learn
matplotlib
seaborn
Pillow
colorthief
flask
openpyxl
```
