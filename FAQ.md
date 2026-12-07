# FAQ

### Why is balanced accuracy so much lower than accuracy?

The classes are very uneven: in `data/WineQT.csv` there are 483 wines with quality 5 and 462 with quality 6, but only 6 with quality 3 and 16 with quality 8. Accuracy rewards predicting the common classes; balanced accuracy averages recall over all six classes, so missing the rare ones pulls it down.

### Does running the experiment change the committed results?

Yes. `run_experiment.py` overwrites the CSV, TeX and HTML files in `results/`. With newer or older library versions the numbers can differ slightly; `results/wersje_bibliotek.txt` records the versions of the last run.

### The PNG charts in `results/` are not regenerated. Why?

The code only writes Plotly HTML (`results/wykresy/*.html`). The `img_*.png` files are committed static images used by the README and by `docs/build_pptx.py`; the README's claim that `run_experiment.py` produces them does not match the code.

### Is the `Id` column used as a feature?

No. `podziel_na_cechy_i_etykiete` drops both `quality` and `Id` from the feature set.

### The HTML charts are blank offline.

They are written with `include_plotlyjs="cdn"`, so the browser loads Plotly from a CDN. Open them with an internet connection.

### `docs/build_pptx.py` fails with an import error.

It imports `pptx`. Install `python-pptx` separately; it is not listed in `requirements.txt`.

### Why are file and function names in Polish?

It is a university project; identifiers such as `wczytaj_pelna_ramke` (load full frame) and result files such as `wyniki_szczegolowe` (detailed results) are Polish, while comments and the README are in English.
