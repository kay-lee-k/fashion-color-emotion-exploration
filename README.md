# Fashion Color-Emotion Classification (Early Exploration)

An early-stage exploration of linking clothing color to emotional/aesthetic keywords (e.g. "warmth," "neutral," "sophisticated") — dominant-color extraction from product images, a color→emotion classifier, and a prototype Flask API for serving predictions.

This is an earlier, exploratory precursor to the more complete [color-sentiment-fashion-ai](../color-sentiment-fashion-ai) project (CLIP embeddings, conformal prediction, SHAP interpretability, written paper). This repo captures the initial approach — plain color extraction + a data-dictionary-driven color/emotion mapping — before that project moved to CLIP-based multi-modal features.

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
