# Fraud Detection Project

## Struktura projektu

- `data/raw/`: surowy plik `creditcard.csv` (pobrany z Kaggle; nie umieszczaj w repo, dodaj do `.gitignore`).
- `data/processed/`: pliki `.npy` (`X_train.npy`, `y_train.npy`, ...), oraz `scaler.pkl` (generowane automatycznie w Colabie lub lokalnie).
- `models/`: wytrenowane modele (`.pkl` i `.h5`).
- `src/`: wszystkie skrypty .py (preprocessing, trenowanie, ewaluacja).
- `reports/`
  - `figures/`: wykresy histogramów i porównawcze ROC/PR.
  - `tables/`: pliki CSV z wynikami `results_*.csv` i metrykami `metrics_*.csv`.
- `notebooks/`: notatniki `.ipynb` (opcjonalnie, jeśli pracujesz w Colabie).
- `requirements.txt`: lista bibliotek.
- `README.md`: instrukcja uruchomienia.

## Uruchomienie w Google Colab

1. Sklonuj repozytorium do swojego Google Drive:
   ```bash
   !git clone https://github.com/<TwojUser>/<TwojeRepo>.git "/content/drive/MyDrive/Colab Notebooks/fraud_detection_project"
