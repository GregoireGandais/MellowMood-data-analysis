# 🍵 MellowMood — Analyse des performances financières des succursales

Projet data réalisé en équipe (3 personnes) dans le cadre de la formation **DataBird**. Objectif : évaluer la performance financière des succursales de MellowMood pour accompagner sa stratégie d'expansion aux États-Unis.

## 📌 Contexte

MellowMood est une entreprise fictive (cas d'école) spécialisée dans les cafés et thés premium issus de filières éthiques, avec une clientèle B2B (bars, restaurants, hôtels) aux États-Unis. En forte croissance, l'entreprise souhaite poursuivre son expansion en ouvrant de nouvelles succursales.

**Problématique :** évaluer les performances financières des succursales existantes afin d'accompagner l'ouverture de nouveaux points de vente.

## 🗂️ Données

Deux jeux de données financières et opérationnelles (~33 850 lignes chacun), avec un taux de valeurs manquantes significatif (4 à 5 %) :
- `df_mm_stores_details` : informations magasins (état, région, produit, marché...)
- `df_mm_financial_details` : indicateurs financiers (ventes, coûts, marge, profit...)

## 🧹 Méthodologie

1. **Nettoyage** : imputation des valeurs manquantes par correspondance croisée entre colonnes (ex. déduire un `State` manquant via le `StoreId`), recalcul comptable des valeurs financières manquantes (ex. `Expected Profit` = `Expected Sales` − `Expected COGS`), gestion des doublons, normalisation des formats (dates, arrondis).
2. **Jointure** des deux tables sur `ReportId` pour obtenir un dataset unique exploitable.
3. **Analyse exploratoire (EDA)** en Python (pandas, matplotlib, seaborn, plotly), répartie en 3 axes complémentaires.
4. **Restitution** via un dashboard Power BI interactif et une présentation de synthèse.

## 📊 Axes d'analyse

Le projet a été mené en équipe, chaque membre approfondissant un axe :

- **Axe géographique** — performance par régions et types de produits
- **Axe produits & prévisions** — écarts entre ventes réelles et attendues, analyse des marges par catégorie, gestion des stocks
- **Axe performance par magasin** *(mon axe)* — chiffre d'affaires et profit moyen par magasin, écart réalisé vs. budget, stabilité de la performance (coefficient de variation), saisonnalité trimestrielle

## 🔑 Principaux résultats

- La région **West** (et en particulier la **Californie**) est le principal moteur de croissance, avec le meilleur ratio CA/rentabilité
- Le **café** domine largement les ventes, mais les produits les plus vendus ne sont pas toujours les plus rentables (ex. Decaf Espresso : meilleure marge / Decaf Irish Cream : marge négative)
- Les prévisions budgétaires de MellowMood sont **systématiquement surestimées de ~39 %** par rapport au réalisé
- Le **Large Market** représente à lui seul 48,5 % du chiffre d'affaires total
- Seuls 6 magasins sur 15 figurent à la fois dans le top CA et le top Profit, soulignant l'importance de croiser ces deux indicateurs avant toute décision d'expansion

## 🛠️ Outils utilisés

- **Python** (pandas, numpy, matplotlib, seaborn, plotly) — nettoyage et exploration des données
- **Power BI** — dashboard interactif (KPI, filtres dynamiques, visualisations par région/produit/magasin)
- **Google Colab** — environnement de travail collaboratif

## 📁 Contenu du dépôt

| Fichier | Description |
|---|---|
| `MellowMood_Final.ipynb` | Notebook complet : nettoyage, jointure, EDA et visualisations |
| `Projet_final_-_MellowMood.pbix` | Dashboard Power BI |
| `Mellow_Mood_Présentation.pptx` | Support de présentation des résultats et recommandations |

## 🚀 Recommandations stratégiques issues de l'analyse

- Prioriser la Californie pour les nouvelles ouvertures, en ciblant les Large Markets
- Revoir le modèle budgétaire à la baisse (35-40 %) pour coller à la réalité du terrain
- Analyser systématiquement CA et profit conjointement avant toute décision d'ouverture
- Revoir le mix produit (valoriser les références à forte marge, réévaluer celles à marge négative)
