# 🗺️ Guide & Feuille de Route du Projet
## E-commerce Sales Insights

Ce document détaille l'ensemble des **5 grandes phases** du projet, leur objectif précis, les étapes détaillées à suivre et ce qu'il faut accomplir à chaque niveau.

---

## 📌 Vue d'ensemble du flux de travail

```
data/raw/ (données brutes)
    │
    ▼
[Phase 1] Exploration & Nettoyage (notebooks/01_exploration_nettoyage.ipynb)
    │
    ▼
data/processed/commandes_nettoyees.csv (données propres)
    ├──────────────────────────┬──────────────────────────┐
    ▼                          ▼                          ▼
[Phase 2] EDA             [Phase 3] Power BI         [Phase 4] Machine Learning
(notebooks/02_analyse)   (powerbi/dashboard)        (notebooks/03_modele_ml)
    │                          │                          │
    ▼                          │                          ▼
notebooks/figures/*.png        │                     Métriques & Modèle
    └──────────────────────────┴──────────────────────────┘
                               │
                               ▼
[Phase 5] Rapport Final & Recommandations (reports/conclusion.md)
```

---

## 🧭 Détail des étapes par phase

### 🟦 Phase 1 : Exploration & Nettoyage des Données
**Fichier :** `notebooks/01_exploration_nettoyage.ipynb`  
**Objectif :** Prendre en main les données brutes, comprendre chaque variable, auditer la qualité, nettoyer et exporter un dataset propre et fiable.

- [ ] **Étape 1.1 - Environnement & Imports :** Charger `pandas`, `numpy`, `matplotlib`, `seaborn`, définir les chemins.
- [ ] **Étape 1.2 - Chargement des données :** Lire `data/raw/ecommerce_orders_dataset.csv` (attention au séparateur `;`) et `data_dictionary.csv`.
- [ ] **Étape 1.3 - Inspection de la structure :** Analyser les dimensions (30 000 x 41), les types de colonnes (numériques, textuelles).
- [ ] **Étape 1.4 - Contrôle qualité (Data Quality) :** Détecter les valeurs manquantes (`isnull()`) et les doublons (`Order_ID`).
- [ ] **Étape 1.5 - Cohérence métier :** Vérifier que la formule mathématique du montant total est respectée et que le statut `Returned` correspond aux commandes retournées.
- [ ] **Étape 1.6 - Exploration statistique univariée :** Observer la distribution de la variable cible `High_Value_Order` (25%), les montants, les catégories et les pays.
- [ ] **Étape 1.7 - Nettoyage et typage :** Convertir `Order_Date` au format `datetime`, encoder les indicateurs binaires (Yes/No $\rightarrow$ 1/0).
- [ ] **Étape 1.8 - Export :** Sauvegarder le jeu de données propre dans `data/processed/commandes_nettoyees.csv`.

---

### 🟨 Phase 2 : Analyse Exploratoire Approfondie (EDA)
**Fichier :** `notebooks/02_analyse_eda.ipynb`  
**Objectif :** Répondre aux questions business, identifier les facteurs clés de performance et générer les graphiques d'analyse.

- [ ] **Étape 2.1 - Tendances temporelles :** Évolution des ventes, du chiffre d'affaires et de la rentabilité par an, trimestre et mois (2023-2026).
- [ ] **Étape 2.2 - Performance des catégories & sous-catégories :** Identifier les produits les plus rentables vs les produits à faible marge.
- [ ] **Étape 2.3 - Géographie & Logistique :** Performances par pays, régions d'entrepôt, corrélation entre délai de livraison (`Delivery_Days`) et note client (`Review_Rating`).
- [ ] **Étape 2.4 - Stratégie tarifaire & Remises :** Impact des remises (`Discount_Percent`) et des coupons sur la marge nette.
- [ ] **Étape 2.5 - Analyse approfondie des retours :** Quels produits/catégories/clients ont le taux de retour le plus élevé ?
- [ ] **Étape 2.6 - Export des visuels :** Enregistrer les graphiques clés au format PNG dans `notebooks/figures/`.

---

### 🟧 Phase 3 : Tableau de Bord Décisionnel
**Fichier :** `powerbi/dashboard_ventes.pbix`  
**Objectif :** Créer un outil interactif et visuel pour permettre aux décideurs d'explorer les indicateurs clés.

- [ ] **Étape 3.1 - Importation des données :** Charger `data/processed/commandes_nettoyees.csv` dans Power BI Desktop.
- [ ] **Étape 3.2 - Modélisation & Mesures DAX :**
  - Chiffre d'Affaires total : `SUM(Order_Amount)`
  - Marge totale & Taux de marge moyen : `SUM(Profit_Amount)`, `AVERAGE(Profit_Margin_Percent)`
  - Nombre de commandes & Panier moyen
  - Taux de retour : `% de commandes avec Returned = "Yes"`
- [ ] **Étape 3.3 - Création des visuels :**
  - Cartes d'indicateurs clés (KPI cards en haut de page)
  - Courbe d'évolution temporelle (CA et profit par mois)
  - Graphique à barres par catégorie de produit
  - Carte géographique du monde par pays
- [ ] **Étape 3.4 - Interactivité :** Segmenteurs (slicers) par date, catégorie, région et statut client.

---

### 🟩 Phase 4 : Machine Learning (Modélisation Prédictive)
**Fichier :** `notebooks/03_modele_ml.ipynb`  
**Objectif :** Entraîner et comparer des modèles pour prédire à l'avance si une commande sera à forte valeur (`High_Value_Order`).

- [ ] **Étape 4.1 - Cadrage du problème :** Problème de classification binaire supervisée (Cible : `High_Value_Order`).
- [ ] **Étape 4.2 - Sélection des variables :**
  - Élimination des fuites de données (*data leakage*, ex: `Order_Amount`, `Profit_Amount`)
  - Choix des variables disponibles au moment de la commande (client, produit, panier, remise, livraison).
- [ ] **Étape 4.3 - Prétraitement :**
  - Encodage des catégories (One-Hot Encoding)
  - Mise à l'échelle des variables numériques (StandardScaler)
  - Découpage Train (80%) / Test (20%).
- [ ] **Étape 4.4 - Entraînement des modèles :**
  - Modèle 1 : Régression Logistique (baseline)
  - Modèle 2 : Arbre de Décision
  - Modèle 3 : Random Forest
- [ ] **Étape 4.5 - Évaluation & Comparaison :**
  - Accuracy, Précision, Rappel, F1-Score
  - Matrice de confusion et courbe ROC-AUC
- [ ] **Étape 4.6 - Importance des variables :** Identifier les variables qui pèsent le plus dans la prédiction.

---

### 🟪 Phase 5 : Rapport de Synthèse & Recommandations
**Fichier :** `reports/conclusion.md`  
**Objectif :** Restituer les enseignements clés et proposer des recommandations stratégiques concrètes pour l'entreprise.

- [ ] **Étape 5.1 - Synthèse business :** Chiffres clés, canaux les plus porteurs, périodes à fort volume.
- [ ] **Étape 5.2 - Recommandations :** Actions concrètes sur les prix, la gestion des stocks, la logistique et la fidélisation.
- [ ] **Étape 5.3 - Limites & Prochaines étapes :** Améliorations possibles des modèles et de l'infrastructure de données.

