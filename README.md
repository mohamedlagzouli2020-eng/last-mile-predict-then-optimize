# Predict-then-Optimize : Prévision de la Demande & Optimisation de Tournées (Last-Mile Logistics — São Paulo)

Projet de bout en bout combinant **Machine Learning** (prévision de séries temporelles) et **Recherche Opérationnelle** (Capacitated Vehicle Routing Problem — CVRP) sur des données réelles de e-commerce brésilien (**Olist**, ville de São Paulo).

L'objectif : planifier les tournées de livraison du dernier kilomètre à **J-1** à partir de prévisions de demande, et quantifier précisément l'arbitrage entre **distance parcourue** et **taux de service**.

---

## 1. Problématique Métier

En logistique du dernier kilomètre, un responsable de flotte fait face à deux défis couplés :
1. **Incertitude de la demande (Predict) :** Il faut réserver les véhicules la veille sans connaître encore les commandes définitives du lendemain.
2. **Optimisation combinatoire (Optimize) :** Une fois les volumes par quartier estimés, il faut construire les tournées minimisant la distance totale tout en respectant la capacité des véhicules (**25 kg**).

Un pipeline *Predict-then-Optimize* naïf révèle vite une limite critique : **minimiser une métrique ML symétrique (MAE) peut provoquer de lourdes ruptures de capacité sur le terrain.**

---

## 2. Architecture & Méthodologie

1. **Données & Clustering Spatial :**
   - Dataset public **Olist** filtré sur São Paulo.
   - Agrégation des clients en **20 micro-zones** via **K-Means** + 1 dépôt central (Zone 0).
   - Matrice de distances calculée par formule de **Haversine × 1,3** (facteur de détour routier).
2. **Prévision de la Demande (Machine Learning) :**
   - Transformation des séries temporelles quotidiennes par zone en problème tabulaire (*lag_1*, *lag_7*, *moy_7j*, *moy_28j*, variables calendaires).
   - Découpage chronologique strict sans fuite de données (*Train* : 2017-06-29 → 2018-07-15, 7 640 lignes | *Test* : 2018-07-16 → 2018-08-20, 720 lignes / 36 jours).
   - Benchmark : **Naïf (Moyenne 7j)** vs **Random Forest** vs **XGBoost**.
   - **Itération V2 :** Suppression du biais de tendance (retrait de `mois` + prédiction du résidu `y - moy_28j`) et entraînement en **Régression Quantile** (*Pinball Loss* : P65, P75, P80).
3. **Optimisation des Tournées (Recherche Opérationnelle) :**
   - Décomposition en deux temps pour gérer les **livraisons fractionnées** (extraction des navettes directes pleines à 25 kg, puis résolution du CVRP résiduel).
   - Résolution avec **Google OR-Tools** (`PATH_CHEAPEST_ARC` + métaheuristique `GUIDED_LOCAL_SEARCH`), comparée à une heuristique **Baseline (Plus Proche Voisin)**.
4. **Backtest Opérationnel (36 jours) :**
   - Évaluation quotidienne des tournées planifiées face à la demande réelle : distance totale, flotte mobilisée, taux de service volume, poids non couvert et jours en rupture.

---

## 3. Résultats Clés

### A. Performance Machine Learning (Période Test — 36 jours)

| Modèle | MAE (kg/zone/j) | RMSE (kg) | Biais moyen |
|---|---:|---:|---:|
| Naïf (Moyenne 7j) | 4,678 | 7,205 | — |
| Random Forest | 4,251 | **6,988** | — |
| XGBoost V1 (avec `mois`) | **4,185** | 7,108 | -33,2 % |
| XGBoost V2 (sans `mois`, cible résiduelle) | 4,359 | 7,071 | **-18,0 %** |

* **Diagnostic clé :** XGBoost V1 réduit la MAE de **-10,5 %** face au modèle naïf, mais souffre d'un biais de **-33,2 %** (la variable `mois` rabat les volumes de juillet–août 2018 sur ceux plus faibles de 2017). La V2 divise presque ce biais par deux.

### B. Backtest Predict-then-Optimize sur 36 jours (Demande moyenne : 93,08 kg/jour)

| Scénario | Distance tot. (km) | Écart vs Base | Véh. (36j) | Taux service | Non couvert (kg) | Jours rupture | Remplissage réel |
|---|---:|---:|---:|---:|---:|---:|---:|
| **1. Baseline (Plus Proche Voisin - Réel)** | 10 635,0 | 0,0 % | 156 | 100,0 % | 0,0 | 0 / 36 | 85,9 % |
| **2. Oracle (OR-Tools - Réel)** | **7 853,2** | **-26,2 %** | 157 | 100,0 % | 0,0 | 0 / 36 | 85,4 % |
| 3. XGBoost V1 ×1,00 → OR-Tools | 8 210,2 | -22,8 % | 107 | 75,6 % | 816,1 | 27 / 36 | 94,8 % |
| 3. XGBoost V1 ×1,50 → OR-Tools | 9 193,2 | -13,6 % | 158 | 92,9 % | 238,2 | 13 / 36 | 78,8 % |
| 3. XGBoost V1 ×1,75 → OR-Tools | 9 890,0 | -7,0 % | 187 | 96,9 % | 105,0 | 4 / 36 | 69,4 % |
| 4. V2 Corrigé (Moy. ×1,00) → OR-Tools | 8 625,0 | -18,9 % | 132 | 85,2 % | 495,9 | 19 / 36 | 86,5 % |
| **4. V2 Corrigé (Moy. ×1,15) → OR-Tools** | **8 995,6** | **-15,4 %** | **149** | **91,9 %** | **271,2** | **14 / 36** | **82,7 %** |
| **5. V2 Quantile P75 → OR-Tools** | **8 849,1** | **-16,8 %** | **146** | **90,1 %** | **331,1** | **16 / 36** | **82,7 %** |
| **5. V2 Quantile P80 → OR-Tools** | **9 861,7** | **-7,3 %** | **185** | **97,2 %** | **92,2** | **4 / 36** | **70,5 %** |

---

## 4. Enseignements & Recommandations Métier

1. **Gain pur de l'optimisation mathématique :** Sur demande connue, **OR-Tools (Oracle)** économise **2 781,8 km (-26,2 %)** par rapport à l'heuristique du Plus Proche Voisin sur 36 jours.
2. **Paradoxe ML vs Décision :** Bien que XGBoost V2 ait une MAE légèrement moins bonne que V1 (4,359 vs 4,185 kg), il améliore le taux de service sans marge de **+9,6 points** (85,2 % vs 75,6 %) et sauve **320 kg** de colis laissés à quai.
3. **Supériorité de la Régression Quantile sur un multiplicateur uniforme :** **V2 Quantile P80** domine strictement **V1 ×1,75** sur tous les critères : meilleur taux de service (**97,2 %** vs 96,9 %), moins de distance (**9 861,7 km** vs 9 890,0 km) et moins de véhicules (185 vs 187).
4. **Stratégie recommandée :** Déployer une **flotte hybride** — dimensionner la flotte fixe à J-1 avec **V2 Moy. ×1,15** ou **Quantile P75** (-15,4 % à -16,8 % de km, ~83 % de remplissage, 90–92 % de couverture) et absorber les 8–10 % de pics ponctuels via des coursiers flexibles à la demande.

---

## 5. Visualisations

### Backtest V1 : Capacité planifiée vs Demande réelle & Arbitrage Distance/Service
![Backtest V1](download%20(3).png)

### Itération V2 : Correction du biais & Frontière Distance vs Taux de service (Quantiles)
![Arbitrage V1 vs V2](download%20(4).png)

- **Carte interactive des tournées optimisées (Folium) :** [`carte_tournees_sao_paulo.html`](carte_tournees_sao_paulo.html)

---

## 6. Stack Technique

- **Langage :** Python 3
- **Data & ML :** `pandas`, `numpy`, `scikit-learn`, `xgboost`
- **Optimisation :** `ortools` (Google OR-Tools — CVRP + Guided Local Search)
- **Visualisation :** `matplotlib`, `folium`

---

## 7. Pistes d'Amélioration

- Intégrer un **coût fixe par véhicule** (`SetFixedCostOfAllVehicles`) dans OR-Tools pour arbitrer explicitement entre nombre de livreurs et kilomètres.
- Filtrer les micro-prédictions sous un seuil minimal (ex. `< 0,5 kg`) pour éviter les détours vers des zones réellement vides.
- Étendre le modèle au **VRPTW** (fenêtres horaires de livraison) avec temps de trajet routiers réels (OSRM / OpenStreetMap).
