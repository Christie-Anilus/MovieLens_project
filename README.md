#  Phase 4 Project – MovieLens Recommender System

## Objectif du projet
Ce projet a pour but de construire un système de recommandation de films en utilisant le dataset **MovieLens Small (100k ratings)**.  
L’objectif est de comparer une approche simple (baseline) avec un modèle avancé de factorisation matricielle (SVD), afin d’évaluer leur capacité à prédire les préférences des utilisateurs.

---

## Jeu de données
- Source : [MovieLens Small Dataset](https://grouplens.org/datasets/movielens/)  
- Taille : **100 000 notes**, attribuées par **600 utilisateurs** sur environ **9 700 films**  
- Fichiers utilisés :
  - `movies.csv` → contient les titres et genres des films  
  - `ratings.csv` → contient les notes attribuées par les utilisateurs

Chaque enregistrement du fichier `ratings.csv` correspond à une note (entre 0,5 et 5) donnée par un utilisateur à un film.

---

## Méthodologie
1. **Exploration des données**  
   - Nombre d’utilisateurs et de films uniques  
   - Distribution des notes attribuées  
   - Genres de films les plus fréquents  
   - Films les plus populaires (plus grand nombre de notes)  

2. **Baseline**  
   - Prédiction simple basée sur la **moyenne globale** des notes  

3. **Modèle avancé**  
   - Application de la **Singular Value Decomposition (SVD)**  
   - Réduction de la matrice utilisateur-film pour capturer les préférences latentes  

4. **Évaluation**  
   - Comparaison **Baseline vs SVD**  
   - Métriques utilisées : **RMSE (Root Mean Squared Error)** et **MAE (Mean Absolute Error)**  

---

## Résultats

- Baseline : RMSE = 1.020 | MAE = 0.820  
- SVD : RMSE = 0.890 | MAE = 0.710
- Le modèle avancé (SVD) obtient de meilleures performances que la baseline, confirmant l’intérêt de la factorisation matricielle.
- Les genres dominants sont **drame, comédie et action**, confirmant leur popularité dans les notations  
- Les films emblématiques, massivement notés, jouent un rôle central dans les préférences des utilisateurs  

---

## Conclusions
- Le modèle avancé (SVD) dépasse largement la baseline, montrant l’intérêt de la factorisation matricielle dans les systèmes de recommandation.  
- Les préférences des utilisateurs ne se limitent pas à un seul genre : les **films multi-genres** sont particulièrement représentatifs.  
- Des améliorations futures pourraient inclure l’utilisation d’un dataset plus large (MovieLens 20M), l’ajout des **tags** ou l’intégration de techniques de **deep learning**.  

