# Analyse de l'E-Commerce Brésilien — Dataset Olist

**Travaux Pratiques** — Module Analyse et Traitement de Données  
Université Kofi Annan de Guinée | L3 / M1 MIAGE & Génie Logiciel | 2025-2026  
Formateur : Almamy Camara

---

## Contexte

Olist est une marketplace brésilienne connectant des petits marchands à de grands canaux de vente en ligne. Ce projet analyse environ **100 000 commandes** passées entre 2016 et 2018 afin d'identifier des leviers d'optimisation : délais de livraison, satisfaction client, et performance par catégorie de produits.

---

## Structure du projet

```
olist_analysis/
├── data/
│   ├── raw/                          ← Fichiers CSV originaux Kaggle (non modifiés)
│   │   ├── olist_orders_dataset.csv
│   │   ├── olist_order_items_dataset.csv
│   │   ├── olist_order_payments_dataset.csv
│   │   ├── olist_order_reviews_dataset.csv
│   │   ├── olist_products_dataset.csv
│   │   ├── olist_customers_dataset.csv
│   │   ├── olist_sellers_dataset.csv
│   │   └── product_category_name_translation.csv
│   └── processed/                    ← Données nettoyées exportées en fin de TP
│       ├── df_analytique.csv         ← DataFrame principal fusionné (toutes tables)
│       ├── orders_clean.csv
│       ├── items_clean.csv
│       └── products_clean.csv
├── notebooks/
│   └── tp_olist_analyse.ipynb        ← Notebook principal (renommer avec NOM_PRENOM)
├── visuals/                          ← Graphiques exportés (.png, 150 dpi)
│   ├── q4_boxplot_price.png
│   ├── q8_ca_mensuel.png
│   ├── q9_top_categories.png
│   ├── q10_delai_par_etat.png
│   └── q11_satisfaction_delai.png
├── Devoir_Olist_ECommerce_L3_GL_MIAGE.pdf
└── README.md
```

---

## Dataset

Source : [Kaggle — Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

| Fichier | Contenu | Lignes | Colonnes |
|---|---|---|---|
| `olist_orders_dataset.csv` | Commandes (statut, dates d'achat et livraison) | 99 441 | 8 |
| `olist_order_items_dataset.csv` | Articles commandés (prix, frais de port, vendeur) | 112 650 | 7 |
| `olist_order_payments_dataset.csv` | Paiements (type, versements, montant) | 103 886 | 5 |
| `olist_order_reviews_dataset.csv` | Avis clients (note 1–5, commentaire) | 104 719 | 7 |
| `olist_products_dataset.csv` | Produits (catégorie, poids, dimensions) | 32 951 | 9 |
| `olist_customers_dataset.csv` | Clients (ville, état brésilien) | 99 441 | 5 |
| `olist_sellers_dataset.csv` | Vendeurs (ville, état) | 3 095 | 4 |
| `product_category_name_translation.csv` | Traduction catégories PT → EN | 70 | 2 |

---

## Contenu du notebook

Le notebook couvre 3 parties pour un total de **20 points** :

### Partie 1 — Chargement & Exploration (4 pts)
- Chargement des 8 fichiers CSV avec Pandas
- Affichage des dimensions et des 5 premières lignes de chaque DataFrame
- Analyse des types de colonnes (dates en `object` → conversion nécessaire)
- Rapport de valeurs manquantes par colonne et interprétation métier
- Statistiques descriptives sur les prix + boxplot

### Partie 2 — Nettoyage, Feature Engineering & Fusion (4 pts)
- Suppression des colonnes sans valeur analytique
- Conversion des colonnes de dates en `datetime64`
- Calcul des délais : `delivery_days` (durée réelle) et `delay_days` (retard vs estimation)
- Fusion des 8 tables en un DataFrame analytique unique (`df`) en 5 étapes
- Traitement des NaN résiduels après fusion
- Export des données nettoyées dans `data/processed/`

### Partie 3 — Analyse Descriptive & Agrégations (6 pts)
- Évolution mensuelle du chiffre d'affaires (lineplot CA + nb commandes)
- Top 10 catégories de produits par CA et par volume (barplot horizontal)
- Délai moyen de livraison par état brésilien — 5 plus lents vs 5 plus rapides
- Corrélation entre délai de livraison et satisfaction client (note moyenne par tranche)

---

## Résultats clés

- **Médiane de livraison** : ~12 jours, avec environ 8% des commandes livrées en retard
- **Pic de CA** : novembre 2017 (Black Friday brésilien)
- **Catégorie dominante** : `health_beauty` en CA, `bed_bath_table` en volume
- **États les plus lents** : Nordeste/Nord (AM, RR, AP) — éloignés des entrepôts de São Paulo
- **Satisfaction** : corrélation inverse forte — livraison ≤ 7j → note ~4.2 | livraison >21j → note ~2.7

---

## Environnement

| Outil | Version recommandée |
|---|---|
| Python | 3.10+ |
| Pandas | 1.5+ |
| NumPy | 1.23+ |
| Matplotlib | 3.6+ |
| Seaborn | 0.12+ |
| Jupyter / VSCode + Anaconda | — |

Pour exécuter le notebook : `Kernel → Restart & Run All`
