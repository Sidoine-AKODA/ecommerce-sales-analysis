# E-commerce Sales Insights

> Analyse de 30 000 commandes e-commerce avec Python, tableau de bord Power BI et modèle de machine learning pour prédire les commandes à forte valeur.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange)
![Status](https://img.shields.io/badge/Statut-En%20cours-lightgrey)

---

## 1. Contexte et objectif

Ce projet est mon **premier projet de Data Science**. Il simule le travail d'un analyste de données dans une boutique en ligne : comprendre ce qui se vend, à qui, comment, puis aider à prendre de meilleures décisions.

**Questions auxquelles le projet répond :**
1. Quelles sont les tendances de ventes et de rentabilité dans le temps ?
2. Quelles catégories de produits, régions ou canaux rapportent le plus ?
3. Quels facteurs influencent la valeur d'une commande (remises, livraison, paiement, retours...) ?
4. Peut-on **prédire** à l'avance si une commande sera à forte valeur ?

---

## 2. Données

| Élément | Détail |
|---|---|
| Nom | E-commerce Orders Dataset 2026 |
| Source | [Kaggle](https://www.kaggle.com/datasets/mmumairkhattak/e-commerce-orders-dataset-2026-scra) |
| Taille | 30 000 commandes, 41 variables |
| Contenu | Clients, produits, prix, paiements, livraison, retours, rentabilité |
| Licence | MIT |
| Cible de classification | `High_Value_Order` (commande appartenant au segment le plus rentable) |

> **Note :** les données sont "inspirées de transactions réelles" selon leur auteur. Les conclusions de ce projet sont donc à voir comme un exercice d'apprentissage, pas comme des résultats applicables à un vrai magasin.

Le dictionnaire des 41 variables est dans `data/raw/data_dictionary.csv`.

---

## 3. Outils utilisés

| Étape | Outils |
|---|---|
| Nettoyage et analyse | Python, Pandas, NumPy |
| Visualisations Python | Matplotlib, Seaborn |
| Tableau de bord | Power BI Desktop |
| Machine learning | Scikit-learn |
| Environnement | PyCharm, Jupyter Notebook, venv |

---

## 4. Structure du projet

```
ecommerce-sales-insights/
├── data/
│   ├── raw/                     # Données brutes (jamais modifiées)
│   └── processed/               # Données nettoyées
├── notebooks/
│   ├── figures/                 # Graphiques exportés
│   ├── 01_exploration_nettoyage.ipynb
│   ├── 02_analyse_eda.ipynb
│   └── 03_modele_ml.ipynb
├── powerbi/
│   └── dashboard_ventes.pbix
├── reports/
│   └── conclusion.md
├── requirements.txt
└── README.md
```

**Flux des données :**

```
raw/ → nettoyage (notebook 01) → processed/ ─┬→ analyse (notebook 02)
                                              ├→ dashboard Power BI
                                              └→ modèle ML (notebook 03)
```

---

## 5. Méthodologie

### Étape 1 : exploration et nettoyage (`01_exploration_nettoyage.ipynb`)
- Découverte du dataset : dimensions, types de colonnes, dictionnaire des données
- Contrôle qualité : valeurs manquantes, doublons, valeurs aberrantes
- Conversion des types (dates, catégories)
- Export du fichier nettoyé dans `data/processed/`

### Étape 2 : analyse exploratoire (`02_analyse_eda.ipynb`)
- Statistiques descriptives
- Évolution des ventes et du profit dans le temps
- Comparaisons par catégorie, région, canal, mode de paiement
- Étude des corrélations entre variables
- Analyse des retours et de leur impact sur la rentabilité

### Étape 3 : tableau de bord Power BI (`powerbi/`)
- Indicateurs clés (KPI) : chiffre d'affaires, profit, nombre de commandes, panier moyen, taux de retour
- Graphiques d'évolution et de répartition
- Filtres interactifs (période, catégorie, région...)

### Étape 4 : modèle de machine learning (`03_modele_ml.ipynb`)
- **Problème :** classification binaire, prédire `High_Value_Order`
- Séparation entraînement / test
- Préparation des variables (encodage des catégories, mise à l'échelle si nécessaire)
- Modèles comparés : régression logistique, arbre de décision, random forest
- Évaluation : accuracy, précision, rappel, F1-score, matrice de confusion
- Analyse de l'importance des variables

### Étape 5 : conclusion (`reports/conclusion.md`)
- Synthèse des résultats
- Recommandations
- Limites et pistes d'amélioration

---

## 6. Résultats

> *Cette section sera complétée à la fin du projet avec les vrais chiffres, sans rien inventer.*

### Insights principaux
- [À compléter après l'analyse]
- [À compléter après l'analyse]
- [À compléter après l'analyse]

### Tableau de bord
![Dashboard](notebooks/figures/dashboard_apercu.png)

### Performance du modèle

| Modèle | Accuracy | Précision | Rappel | F1-score |
|---|---|---|---|---|
| Régression logistique | [à compléter] | [à compléter] | [à compléter] | [à compléter] |
| Arbre de décision | [à compléter] | [à compléter] | [à compléter] | [à compléter] |
| Random forest | [à compléter] | [à compléter] | [à compléter] | [à compléter] |

**Variables les plus influentes :** [à compléter]

---

## 7. Recommandations

[À compléter à partir des résultats de l'analyse.]

---

## 8. Limites

- Dataset de 30 000 lignes, d'origine simulée ou inspirée du réel : les résultats ne se généralisent pas à une vraie entreprise.
- Modèles de base, sans optimisation poussée des hyperparamètres.
- Pas de données externes (saisonnalité, concurrence, marketing).

## 9. Pistes d'amélioration
- Tester d'autres modèles (gradient boosting, XGBoost)
- Optimiser les hyperparamètres (validation croisée, grid search)
- Ajouter la prédiction des retours de commandes
- Segmenter les clients (RFM, clustering)
- Déployer une petite application de démonstration (Streamlit)

---

## 10. Installation et utilisation

```bash
# 1. Cloner le dépôt
git clone https://github.com/<votre-nom-utilisateur>/ecommerce-sales-insights.git
cd ecommerce-sales-insights

# 2. Créer et activer l'environnement virtuel
python -m venv .venv
.env\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux

# 3. Installer les dépendances
pip install -r requirements.txt

# 4. Télécharger le dataset depuis Kaggle
#    et placer les fichiers CSV dans data/raw/

# 5. Lancer Jupyter et exécuter les notebooks dans l'ordre 01 → 02 → 03
jupyter notebook
```

Pour le tableau de bord, ouvrir `powerbi/dashboard_ventes.pbix` avec **Power BI Desktop** (Windows).

---

## 11. Ce que j'ai appris
- Nettoyer et préparer un jeu de données de A à Z
- Mener une analyse exploratoire et interpréter les résultats
- Construire un tableau de bord Power BI
- Entraîner, évaluer et comparer des modèles de machine learning
- Organiser un projet de manière professionnelle et reproductible

---

## 12. Auteur

**[Votre nom]**
[Votre ville / pays] · [LinkedIn] · [GitHub] · [Email]

---

## 13. Remerciements
Dataset : *E-commerce Orders Dataset 2026* (Kaggle, licence MIT).