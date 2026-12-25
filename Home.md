# Wine Quality Classification

![Wine Quality Classification: a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/WineQuality-Classifier-Python/images/banner.jpg)

A machine learning study on the [Wine Quality](https://www.kaggle.com/datasets/yasserh/wine-quality-dataset) dataset (`data/WineQT.csv`, 1,143 rows). The target is the `quality` score (classes 3 to 8, heavily imbalanced toward 5 and 6).

Nine classifier variants (Decision Tree, k-NN and Random Forest, three hyperparameter settings each) and a hard majority-voting ensemble over all nine are compared with stratified 5-fold cross-validation. Scaling happens inside each scikit-learn `Pipeline`, so the scaler never sees the test fold. Results are exported to CSV, LaTeX and interactive Plotly HTML, and a Streamlit app walks through the study.

There is no hosted demo. The Streamlit app runs locally on port 8501.

## Results in the repository

From [`results/wyniki_szczegolowe.csv`](https://github.com/dawidolko/WineQuality-Classifier-Python/blob/main/results/wyniki_szczegolowe.csv) (mean over 5 folds, generated with scikit-learn 1.9.0, NumPy 2.5.2 and pandas 2.3.3 according to [`results/wersje_bibliotek.txt`](https://github.com/dawidolko/WineQuality-Classifier-Python/blob/main/results/wersje_bibliotek.txt)):

| Model | Accuracy | Balanced accuracy |
| --- | --- | --- |
| `rf_200` (best single model) | 0.671 | 0.353 |
| `rf_100` | 0.660 | 0.346 |
| `majority_voting_9` (ensemble) | 0.660 | 0.328 |
| `knn_k11` | 0.639 | 0.342 |
| `dt_gleb_15` | 0.596 | 0.308 |

Per-family means and maxima are in [`results/wyniki_agregaty_rodzin.csv`](https://github.com/dawidolko/WineQuality-Classifier-Python/blob/main/results/wyniki_agregaty_rodzin.csv); both tables also exist as `.tex`. Balanced accuracy averages recall over the six classes, so it sits well below accuracy on this imbalanced target (see [[FAQ]]).

![Cross-validated accuracy and balanced accuracy for each of the nine classifier variants and the voting ensemble](https://raw.githubusercontent.com/dawidolko/WineQuality-Classifier-Python/main/results/img_modele.png)

## Features

- Nine variants: `dt_gleb_5/15/25`, `knn_k5/k11/k21`, `rf_50/100/200`
- `VotingClassifier(voting="hard")` over the nine pipelines, scored on the same folds
- `MinMaxScaler` in a `ColumnTransformer` inside every `Pipeline`
- One seed (`RANDOM_STATE = 42`) for every estimator and for `StratifiedKFold(shuffle=True)`
- The run stops if the data has missing values
- Metrics: `accuracy` and `balanced_accuracy`
- Export to CSV, LaTeX (`DataFrame.to_latex`) and Plotly HTML in `results/wykresy/`; library versions recorded per run
- Streamlit app with four tabs: project description, requirements and methodology, dataset (EDA), classification results

![The Streamlit dashboard showing the project description tab with the study goal, comparison scope and a glossary of terms](https://raw.githubusercontent.com/dawidolko/WineQuality-Classifier-Python/main/docs/screenshots/dashboard.webp)

## Tech stack

From [`requirements.txt`](https://github.com/dawidolko/WineQuality-Classifier-Python/blob/main/requirements.txt): NumPy (>=1.24,<3), pandas (>=2.0,<3), scikit-learn (>=1.3,<2), Streamlit (>=1.28,<2), Plotly (>=5.18,<6). Python 3.10+ per the README; the Docker image uses Python 3.12.

Code identifiers, result file names and the presentation in `docs/` are in Polish.

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
