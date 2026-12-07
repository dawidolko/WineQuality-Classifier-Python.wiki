# Getting Started

## Prerequisites

- Python 3.10 or newer, with `venv` and `pip`
- Or Docker

The dataset is committed (`data/WineQT.csv`), so no download is needed.

## Clone

```bash
git clone https://github.com/dawidolko/WineQuality-Classifier-Python.git
cd WineQuality-Classifier-Python
```

## One command

```bash
chmod +x start.sh
./start.sh          # Linux / macOS
```

```bat
start.bat           :: Windows, uses the py launcher
```

Both scripts create `.venv/`, install `requirements.txt`, run `python run_experiment.py` and then `streamlit run streamlit_app.py` (http://localhost:8501).

## Manual steps

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

python run_experiment.py          # 5-fold CV of 9 models + ensemble, writes results/
streamlit run streamlit_app.py    # four-tab app
```

`run_experiment.py` prints the per-model table, the family aggregates and the ensemble row, and writes:

- `results/wyniki_szczegolowe.csv` and `.tex` (per model: mean and standard deviation of both metrics)
- `results/wyniki_agregaty_rodzin.csv` and `.tex` (per family: mean and max)
- `results/wersje_bibliotek.txt`
- `results/wykresy/01_rozkald_jakosci.html` to `04_agregaty_rodzin.html`

## Docker

```bash
docker compose -f .tools/docker/docker-compose.yml up --build
```

See [[Deployment]].

## Presentation

`docs/build_pptx.py` regenerates `docs/Wine_Quality_Prezentacja.pptx`. It needs `python-pptx`, which is not in `requirements.txt`.

There are no tests or lint configuration in the repository.
