# logistic-regression

Examen final Data Science & IA : la régression logistique, appliquée à la prédiction d'achat sur un site e-commerce.

| Fichier | Contenu |
|---|---|
| `rapport.pdf` | le rapport |
| `rapport.tex` | source LaTeX du rapport |
| `regression_logistique.ipynb` | le notebook, version NumPy comprise |
| `data/online_shoppers_intention.csv` | les données |
| `figures/` | figures produites par le notebook |

## Exécution

```bash
pip install -r requirements.txt
jupyter notebook regression_logistique.ipynb
```

Durée : moins d'une minute.

## Compiler le rapport

```bash
latexmk -pdf rapport.tex
```

Sur Overleaf : importer `rapport.tex` et le dossier `figures/`.

## Données

*Online Shoppers Purchasing Intention Dataset*, UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/468 (CC BY 4.0). Sakar et al., 2019, doi:10.1007/s00521-018-3523-0.
