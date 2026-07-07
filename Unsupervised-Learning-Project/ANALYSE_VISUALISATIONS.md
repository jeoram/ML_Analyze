# Analyse Détaillée des Résultats de Visualisation

Ce rapport fournit une interprétation technique et métier des graphiques générés par les modèles de Machine Learning.

## 1. Méthode Elbow (elbow_method.png)
- **Observation** : La courbe du WCSS (Within-Cluster Sum of Squares) montre une cassure nette vers **k=3** et une stabilisation vers **k=5**.
- **Interprétation** : Le "coude" à k=5 est le meilleur compromis. Cela signifie que le marché d'Athènes peut être segmenté en **5 zones géographiques distinctes** sans sur-fragmenter les données.
- **Action** : Nous avons retenu 5 clusters pour les analyses suivantes.

## 2. Résultats de Régression (regression_results.png)
### A. Actual vs Predicted Price
- **Observation** : Les points suivent la ligne rouge diagonale pour les prix bas (0-200$), mais s'en écartent pour les propriétés de luxe (prix très élevés).
- **Interprétation** : Le modèle est très précis pour les Airbnb standards. Les erreurs sur les prix élevés suggèrent que des facteurs de "luxe" (vue sur l'Acropole, design intérieur) ne sont pas entièrement captés par les données numériques actuelles.

### B. Feature Importances
- **Observation** : La **latitude** et la **longitude** dominent largement, suivies par la surface (**m2**) et le nombre d'équipements (**amenities_count**).
- **Interprétation** : Le facteur n°1 du prix à Athènes est l'**emplacement**. La surface (m2) est le premier critère physique d'importance, validant notre étape d'extraction textuelle.

## 3. Matrice de Confusion (classification_results.png)
- **Observation** : Une forte concentration de valeurs sur la diagonale principale avec un score d'accuracy de **91.8%**.
- **Interprétation** : Le modèle distingue parfaitement les "Entire home/apt" des "Private rooms". 
- **Détail** : Les rares erreurs de classification surviennent souvent entre les chambres privées et les chambres d'hôtel, ce qui est logique car leurs caractéristiques (prix, équipements) sont très proches.

## 4. Carte de Clustering (clustering_results.png)
### A. K-Means
- **Observation** : Les clusters forment des zones circulaires nettes.
- **Analyse** : Les zones identifiées correspondent probablement au Centre historique, aux quartiers Nord, aux zones côtières (Sud) et aux banlieues Est/Ouest.

### B. DBSCAN
- **Observation** : On observe une masse principale (cluster 0) et quelques points isolés (-1).
- **Analyse** : DBSCAN révèle qu'Athènes a une densité de locations ultra-concentrée dans le centre. Les points "noise" (-1) représentent des Airbnb isolés en périphérie peu dense, ce qui aide à identifier les outliers géographiques.

---

## Conclusion Générale
Cette analyse multi-modèles démontre une cohérence forte dans les données Airbnb d'Athènes :

1.  **Synthèse Technique** : L'utilisation combinée de la régression et du clustering confirme que le marché n'est pas uniforme. La performance élevée du classifieur (91.8%) prouve que les types de logements sont très bien structurés commercialement.
2.  **Validation des Hypothèses** : L'introduction des **m²** et du **nombre d'avantages (amenities)** a permis d'affiner la compréhension des prix, bien que la localisation reste le pilier central de la valorisation immobilière dans cette ville.
3.  **Apport du Clustering** : En couplant K-Means (pour la segmentation) et DBSCAN (pour la densité), nous avons pu identifier avec précision le cœur battant du marché au centre d'Athènes tout en isolant les opportunités atypiques en périphérie.

**En résumé**, le projet fournit un outil robuste capable non seulement de prédire les prix et les types de biens, mais aussi de segmenter stratégiquement le territoire pour des décisions d'investissement ou de gestion locative optimisées.
