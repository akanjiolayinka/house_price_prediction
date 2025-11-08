# House Price Prediction

This project contains a Jupyter notebook and supporting files for building a house price prediction model.

## Structure
- `notebooks/house_price_prediction.ipynb` — main notebook
- `requirements.txt` — Python dependencies
- `data/` — datasets (ignored in git)
- `models/` — saved models (ignored in git)
- `visuals/` — figures/outputs (ignored in git)

## Quickstart (Windows PowerShell)
```powershell
# create and/or activate venv
# if venv already exists, just activate
.\env\Scripts\Activate.ps1

# install dependencies
python -m pip install --upgrade pip setuptools wheel
python -m pip install -r requirements.txt

# open the notebook in VS Code and select the venv kernel
```

## Notes
- The venv `env/` is not committed.
- If scikit-learn fails to install on Python 3.12, consider Python 3.10/3.11 or conda.
