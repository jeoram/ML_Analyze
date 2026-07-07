# Rapport de Projet : Analyse Prédictive Airbnb Athens

## 1. Introduction
Ce projet vise à analyser le marché Airbnb à Athènes en utilisant des techniques avancées de Machine Learning. L'objectif est de comprendre les facteurs qui influencent les prix, de classer les types de logements et d'identifier des zones géographiques homogènes.

## 2. Le Jeu de Données
Le dataset utilisé est `listings.csv`, contenant plus de 9 500 annonces.
- **Variables Clés** : Latitude, Longitude, Prix, Type de chambre, Capacité d'accueil, Nombre de lits/chambres, Équipements (Amenities).
- **Ingénierie des Données** :
    - **Extraction m²** : La surface a été extraite textuellement depuis les descriptions.
    - **Score de Confort** : Calculé en fonction du nombre d'équipements proposés.
    - **Nettoyage** : Conversion des prix et imputation des valeurs manquantes.

## 3. Méthodologies et Modèles

### A. Régression (Prédiction du Prix)
- **Modèle** : Random Forest Regressor.
- **Objectif** : Prédire le prix par nuit.
- **Insights** : La localisation (latitude/longitude) et la surface (m²) sont les prédicteurs les plus forts.

### B. Classification (Type de Logement)
- **Modèle** : Random Forest Classifier.
- **Objectif** : Identifier automatiquement si un logement est un appartement entier ou une chambre privée.
- **Performance** : ~92% de précision.

### C. Apprentissage Non-Supervisé (Clustering)
- **Algorithmes** : K-Means et DBSCAN.
- **Méthode Elbow** : Utilisée pour trouver le nombre optimal de clusters (K=5).
- **Utilité** : Segmentation du marché par zones de densité et caractéristiques géographiques.

## 4. Visualisations
Toutes les analyses sont supportées par des graphiques générés dans le dossier `/visualizations/` :
- `elbow_method.png` : Détermination du nombre de clusters.
- `regression_results.png` : Analyse des erreurs et importance des caractéristiques.
- `classification_results.png` : Matrice de confusion du modèle.
- `clustering_results.png` : Cartographie des zones Airbnb.

## 5. Comment utiliser ce projet
1. **Analyse de données** : Exécutez `python ml_advanced_viz.py`.
2. **Consultation des résultats** : Ouvrez le dossier `visualizations` pour voir les graphiques.
3. **Prédictions** : Utilisez la fonction `establish_predictions` dans le script pour tester de nouvelles données.

---
*Projet réalisé par Antigravity AI Assistant - 2026*
