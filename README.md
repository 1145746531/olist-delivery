# Predicting Late Deliveries at Purchase Time (Olist)

DATASCI 507 final project, Fall 2026, University of Michigan.
Report: [`final_report.pdf`](final_report.pdf).

## Data

*Brazilian E-Commerce Public Dataset by Olist* (Kaggle `olistbr/brazilian-ecommerce`, CC BY-NC-SA 4.0),
read from the Hugging Face mirror `bulutttt/olist-raw-data` at revision `5acf1f37d7197d4979e714721a1ec13a7c3da728`.
The data is not in this repository; notebook 01 downloads it to `data/raw/`.

## Environment

Python 3.12.

```bash
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -r requirements.txt
.venv/bin/python -m ipykernel install --user --name olist-delivery
```

## Run order

Run the notebooks from the `notebooks/` folder, in this order, with the `olist-delivery` kernel.

| Step | Notebook | What it does | Writes |
|---|---|---|---|
| 1 | `01_data.ipynb` | Downloads the CSV files, writes them into SQLite, builds one row per delivered order with SQL, adds the label `late` | `data/processed/olist.sqlite`, `results/data.json` |
| 2 | `02_eda.ipynb` | Late rate by month and by state; review stars of late and on-time orders | `results/eda.json`, Fig. 1, Fig. 2 |
| 3 | `03_model.ipynb` | Time split; baselines, logistic regression and MLP in PyTorch; validation, then the test set once | `results/model.json`, Fig. 3 |
| 4 | `04_hf.ipynb` | Hugging Face sentiment model on 300 + 300 review texts | `results/sentiment.json` |

Figures are saved in `figures/`.
