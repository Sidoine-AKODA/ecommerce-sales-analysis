# E-commerce Sales Insights

> Analyse exploratoire de 30 000 commandes e-commerce avec Python (Pandas, Matplotlib, Seaborn) et tableau de bord interactif Power BI.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Status](https://img.shields.io/badge/Statut-En%20cours-lightgrey)

---

## 1. Contexte et objectif

Ce projet est un **projet de Data Analyse**. Il simule le travail d'un analyste de données dans une boutique en ligne : comprendre ce qui se vend, à qui, par quel canal, et aider à prendre de meilleures décisions commerciales et logistiques.

**Questions auxquelles le projet répond :**
1. Quelles sont les tendances de ventes et de rentabilité dans le temps (`2023`–`2026`) ?
2. Quelles catégories de produits, marques, pays ou canaux d'acquisition rapportent le plus ?
3. Quel est l'impact des remises, des coupons et des délais de livraison sur la marge et la satisfaction client ?
4. Quels facteurs expliquent les retours de commandes et quel est leur coût financier ?

---

## 2. Données

| Élément | Détail |
|---|---|
| Nom | E-commerce Orders Dataset 2026 |
| Source | [Kaggle](https://www.kaggle.com/datasets/mmumairkhattak/e-commerce-orders-dataset-2026-scra) |
| Taille | 30 000 commandes, 41 variables (42 après nettoyage avec `Gross_Amount`) |
| Contenu | Clients, produits, prix, paiements, livraison, retours, rentabilité |
| Licence | MIT |

> **Note :** les données sont « inspirées de transactions réelles » selon leur auteur. Les conclusions de ce projet sont donc à voir comme un exercice d'apprentissage, pas comme des résultats applicables à un vrai magasin.

Le dictionnaire des 41 variables brutes est dans `data/raw/data_dictionary.csv`.

---

## 3. Outils utilisés

| Étape | Outils |
|---|---|
| Exploration et nettoyage | Python, Pandas, NumPy |
| Analyse et visualisations | Matplotlib, Seaborn |
| Tableau de bord | Power BI Desktop |
| Environnement | Jupyter Notebook, venv |

---

## 4. Structure du projet

```
new-taf/
├── data/
│   ├── raw/                     # Données brutes (jamais modifiées)
│   └── processed/               # Données nettoyées (commandes_nettoyees.csv)
├── notebooks/
│   ├── figures/                 # Graphiques exportés (.png)
│   ├── 01_exploration.ipynb     # Découverte et audit qualité
│   ├── nettoyage.ipynb          # Nettoyage et export vers data/processed/
│   └── 02_analyse_eda.ipynb     # Analyse exploratoire (EDA) et visuels
├── powerbi/
│   └── dashboard_ventes.pbix    # Tableau de bord interactif (à venir)
├── reports/
│   └── conclusion.md            # Synthèse et recommandations (à venir)
├── .gitignore
├── requirements.txt
└── README.md
```

**Flux des données :**

```
data/raw/ → 01_exploration.ipynb → nettoyage.ipynb → data/processed/commandes_nettoyees.csv
                                                                 │
                                        ┌────────────────────────┴────────────────────────┐
                                        ▼                                                 ▼
                            02_analyse_eda.ipynb                               tableau de bord Power BI
                            (+ figures/*.png)                                  & rapport (conclusion.md)
```

---

## 5. Méthodologie

### Étape 1 : exploration (`notebooks/01_exploration.ipynb`)
- Découverte du dataset : dimensions (`30 000 × 41`), types de colonnes, dictionnaire des données
- Contrôle qualité : vérification des valeurs manquantes (`0`), doublons (`0`) et cohérence métier (`Order_Amount`, `Returned`)
- Statistiques descriptives univariées

### Étape 2 : nettoyage (`notebooks/nettoyage.ipynb`)
- Nettoyage des espaces superflus dans les colonnes texte
- Conversion de `Order_Date` au format `datetime` et contrôle de cohérence temporelle
- Création de `Gross_Amount` (`Unit_Price × Quantity`)
- Export du fichier propre dans `data/processed/commandes_nettoyees.csv`

### Étape 3 : analyse exploratoire (`notebooks/02_analyse_eda.ipynb`)
- Indicateurs clés (KPIs) : chiffre d'affaires, profit, panier moyen, marge moyenne, taux de retour, note client
- Tendances mensuelles et saisonnalité (`2023`–`2026`, `Season`, `Holiday_Season`)
- Comparaisons par catégorie, sous-catégorie, marque, pays, segment client et canal d'acquisition
- Impact des remises et des délais de livraison sur la marge et les notes clients
- Analyse approfondie des retours et matrice de corrélation
- Export des graphiques dans `notebooks/figures/`

### Étape 4 : tableau de bord Power BI (`powerbi/`)
- Indicateurs clés (KPI) : chiffre d'affaires, profit, nombre de commandes, panier moyen, taux de retour
- Graphiques d'évolution, de répartition et carte géographique
- Filtres interactifs (période, catégorie, région, segment client...)

### Étape 5 : conclusion (`reports/conclusion.md`)
- Synthèse des résultats chiffrés
- Recommandations business
- Limites et pistes d'amélioration

---

## 6. Résultats

> *Cette section sera complétée après l'exécution complète de l'EDA et la création du dashboard Power BI.*

### Insights principaux
- [À compléter après exécution de `02_analyse_eda.ipynb`]
- [À compléter après exécution de `02_analyse_eda.ipynb`]
- [À compléter après exécution de `02_analyse_eda.ipynb`]

### Tableau de bord
![Dashboard](notebooks/figures/dashboard_apercu.png)

---

## 7. Recommandations

[À compléter à partir des résultats de l'analyse.]

---

## 8. Limites

- Dataset de 30 000 lignes, d'origine simulée ou inspirée du réel : les résultats ne se généralisent pas à une vraie entreprise.
- Pas de données externes (concurrence, coûts marketing réels, stocks).

## 9. Pistes d'amélioration
- Ajouter une segmentation client (analyse RFM)
- Construire une application interactive de reporting (Streamlit)
- Enrichir le projet plus tard avec des modèles prédictifs (risque de retour, prévision des ventes)

---

## 10. Installation et utilisation

```bash
# 1. Cloner le dépôt
git clone https://github.com/<votre-nom-utilisateur>/ecommerce-sales-insights.git
cd ecommerce-sales-insights

# 2. Créer et activer l'environnement virtuel
python -m venv .env
.env\Scripts\activate          # Windows
# source .env/bin/activate     # macOS / Linux

# 3. Installer les dépendances
pip install -r requirements.txt

# 4. Télécharger le dataset depuis Kaggle
#    et placer les fichiers CSV dans data/raw/

# 5. Lancer Jupyter et exécuter les notebooks dans l'ordre :
#    01_exploration.ipynb → nettoyage.ipynb → 02_analyse_eda.ipynb
jupyter notebook
```

Pour le tableau de bord, ouvrir `powerbi/dashboard_ventes.pbix` avec **Power BI Desktop** (Windows).

---

## 11. Ce que j'ai appris
- Explorer, auditer et nettoyer un jeu de données de A à Z
- Mener une analyse exploratoire (EDA) et créer des visualisations claires avec Python
- Construire un tableau de bord interactif dans Power BI
- Formuler des recommandations business à partir de données
- Structurer un projet de Data Analyse de manière propre et reproductible

---

## 12. Auteur

**[Votre nom]**
[Votre ville / pays] · [LinkedIn] · [GitHub] · [Email]

---

## 13. Remerciements
Dataset : *E-commerce Orders Dataset 2026* (Kaggle, licence MIT).
