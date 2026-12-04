# Prédiction du prix des logements en Californie

Projet de machine learning (régression supervisée) réalisé avec Python et scikit-learn.

## Objectif
Prédire le prix médian des logements d'un quartier californien à partir de 8 variables : revenu médian, âge des logements, nombre de pièces, position géographique, etc.

## Données
California Housing (recensement américain de 1990, 20 640 quartiers), chargé avec `sklearn.datasets.fetch_california_housing`.

![Carte des prix](images/carte_prix.png)

## Démarche
1. Exploration : statistiques, valeurs plafonnées, valeurs aberrantes, corrélations, visualisations
2. Modèle de référence (prédiction de la moyenne)
3. Régression linéaire et interprétation des coefficients
4. Standardisation et pipeline
5. Régression polynomiale (degrés 2 et 3) et mise en évidence du sur-apprentissage

## Résultats (jeu de test)
| Modèle | MAE | R² |
|---|---|---|
| Baseline | 0,906 | 0,00 |
| Régression linéaire | 0,533 | 0,576 |
| Polynomiale degré 2 | 0,467 | 0,646 |
| Polynomiale degré 3 | 0,531 | -17,93 |

## Ce que j'ai appris
- Comparer un modèle à une baseline pour juger s'il est utile
- Lire la MAE et le R²
- Reconnaître le sur-apprentissage en comparant les scores d'entraînement et de test

## En cours
Validation croisée, forêt aléatoire, sauvegarde du modèle.

## Lancer le projet
pip install -r requirements.txt
puis ouvrir notebooks/01_prix_logements.ipynb

## Auteur
Nogotien SOUMAHORO – étudiante ingénieure IA & Data, JUNIA ISEN