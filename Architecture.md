# Architecture

## Files

```text
WineQuality-Classifier-Python/
├── data/WineQT.csv          dataset (11 physicochemical features, quality, Id)
├── src/
│   ├── config.py            paths and RANDOM_STATE = 42
│   ├── experiment.py        loading, pipelines, CV, ensemble, CSV/LaTeX export
│   └── wykresy.py           Plotly figures and HTML export
├── run_experiment.py        command-line entry point
├── streamlit_app.py         four-tab web app
├── results/                 committed results: CSV, TeX, PNG, wykresy/*.html, library versions
├── docs/                    pipeline diagram, dashboard screenshot, presentation and its generator
├── start.sh, start.bat
└── .tools/docker/           Dockerfile and compose file
```

## Main functions (`src/experiment.py`)

| Function | What it does |
| --- | --- |
| `wczytaj_pelna_ramke` | Reads the CSV and raises an error if any value is missing |
| `podziel_na_cechy_i_etykiete` | Uses every column except `quality` and `Id` as features; `quality` is the label |
| `utworz_pipeline_z_minmax` | `Pipeline([("preprocess", ColumnTransformer([("num", MinMaxScaler(), cols)])), ("clf", model)])` |
| `definicja_modeli_bazowych` | The nine variants (see below) |
| `uruchom_walidacje` | `cross_validate` for each pipeline and for the `VotingClassifier`, with one shared `StratifiedKFold(5, shuffle=True, random_state=42)` |
| `zapisz_latex` | Writes the two tables with `DataFrame.to_latex` |
| `uruchom_pelny_eksperyment` | Runs everything and calls `wykresy.py` for the HTML charts |

## Models

| Family | Variants |
| --- | --- |
| DecisionTree | `max_depth` 5 / 15 / 25 with `min_samples_leaf` 2 / 5 / 10 |
| kNN | `n_neighbors` 5 / 11 / 21 with `weights` uniform / distance / uniform |
| RandomForest | `n_estimators` 50 / 100 / 200 with `max_depth` 10 / 15 / 20 |
| Ensemble | `VotingClassifier(voting="hard")` over all nine pipelines |

![Mean and maximum metrics aggregated per model family: DecisionTree, kNN and RandomForest](https://raw.githubusercontent.com/dawidolko/WineQuality-Classifier-Python/main/results/img_agregaty.png)

## Data flow

```mermaid
flowchart LR
    CSV[data/WineQT.csv] --> L[load + missing-value check]
    L --> XY[features without Id / quality label]
    XY --> P[9 Pipelines: MinMaxScaler + classifier]
    P --> CV[StratifiedKFold 5x, seed 42]
    P --> V[VotingClassifier hard]
    V --> CV
    CV --> T[results/*.csv + *.tex]
    CV --> H[results/wykresy/*.html]
    T & H --> S[streamlit_app.py]
```

![Pipeline diagram: data loading and validation, feature/label split, MinMax scaling inside a Pipeline, stratified 5-fold cross-validation of nine variants plus the voting ensemble, and export of CSV, LaTeX and HTML artifacts](https://raw.githubusercontent.com/dawidolko/WineQuality-Classifier-Python/main/docs/diagrams/pipeline.svg)
