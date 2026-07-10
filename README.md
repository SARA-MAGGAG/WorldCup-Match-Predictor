# France - Maroc, Coupe du Monde 2026 : qui passe ?

Pipeline de prédiction de match de football international, construit sur l'historique complet des rencontres (1872-2026), avec **validation empirique par backtesting** plutôt qu'un simple modèle "boîte noire".

## Contexte

Quart de finale de la Coupe du Monde 2026, France vs Maroc (9 juillet 2026, Foxborough, terrain neutre). Ce projet répond à la question : quelles sont les vraies chances de qualification de chaque équipe, et peut-on le mesurer plutôt que de le deviner ?

## Démarche

1. **Rating Elo** — calculé sur ~49 500 matchs internationaux (1872-2026), pondéré par l'enjeu de la compétition et l'écart de buts.
2. **Modèle de Poisson** — force d'attaque/défense de chaque équipe, pondérée par la récence des matchs.
3. **Détection d'un biais** — le Poisson brut ne corrige pas la force des adversaires affrontés ; il donnait initialement le Maroc favori, à l'inverse de l'Elo.
4. **Backtesting walk-forward** — validation sur 352 matchs de Coupe du Monde (2010-2026), sans fuite de données (chaque prédiction n'utilise que l'information disponible avant le match). Score de Brier utilisé pour comparer les modèles et calibrer objectivement leur pondération.
5. **Prédiction finale** — probabilités calibrées, score exact le plus probable, et simulation du format complet à élimination directe (90 min → prolongation → tirs au but).

## Résultats clés

| Modèle | Score de Brier (plus bas = meilleur) |
|---|---|
| Aléatoire (1/3 chacun) | 0.667 |
| Poisson seul | 0.597 |
| **Elo seul** | **0.559** |

- **Prédiction finale calibrée** : France 50,0% / Nul 28,6% / Maroc 21,4%
- **Score le plus probable** : France 1-0
- **Qualification (format complet)** : France ~66% / Maroc ~34%

## Dataset

[International football results from 1872 to 2026](https://www.kaggle.com/datasets/martj42/international-football-results-from-1872-to-2017) (Kaggle, licence CC0). Non inclus dans ce dépôt (voir `.gitignore`) — à télécharger séparément et placer dans un dossier `data/`.

## Utilisation

```bash
pip install -r requirements.txt
jupyter notebook projet-prediction-ma-vs-fr.ipynb
```

Ou directement sur Kaggle : ajouter le dataset ci-dessus via "Add Data", puis exécuter toutes les cellules.

## Pistes d'amélioration

- Modèle Dixon-Coles (corrige la sous-estimation des scores 0-0 et 1-1)
- Classifieur XGBoost avec features enrichies (forme, confrontations directes, joueurs absents)
- Calibration du score de Brier sur un jeu de validation plus large (toutes compétitions, pas seulement Coupe du Monde)

## Auteure

Sara — Master Informatique et Mathématiques pour la Data Science, ENSA Khouribga
