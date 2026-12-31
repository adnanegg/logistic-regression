# logistic-regression

Examen final Data Science & IA : la régression logistique, appliquée à la prédiction d'achat sur un site e-commerce.

| Fichier | Contenu |
|---|---|
| `rapport.pdf` | le rapport |
| `rapport.tex` | source LaTeX du rapport |
| `presentation.pdf`, `presentation.tex` | diapos de la soutenance (Beamer) |
| `presentation.pptx` | les mêmes diapos en PowerPoint, notes de l'orateur comprises |
| `notes_orateur.pdf`, `notes_orateur.tex` | texte de l'oral et questions probables, à imprimer |
| `regression_logistique.ipynb` | le notebook, version NumPy comprise |
| `data/online_shoppers_intention.csv` | les données |
| `figures/` | figures produites par le notebook |

## Exécution

```bash
pip install -r requirements.txt
jupyter notebook regression_logistique.ipynb
```

Durée : moins d'une minute.

## Compiler le rapport et les diapos

```bash
latexmk -pdf rapport.tex presentation.tex
latexmk -pdf notes_orateur.tex   # après presentation.tex : utilise presentation.pdf
```

Sur Overleaf : importer les fichiers `.tex` et le dossier `figures/`.

Pour afficher les notes de l'orateur dans les diapos, décommenter `\setbeameroption{show notes}` au début de `presentation.tex`.

## Données

*Online Shoppers Purchasing Intention Dataset*, UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/468 (CC BY 4.0). Sakar et al., 2019, doi:10.1007/s00521-018-3523-0.
