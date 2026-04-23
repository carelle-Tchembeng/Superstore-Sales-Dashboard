# Superstore Sales Dashboard 📊

> Tableau de bord interactif Excel pour le suivi et l'analyse des performances des ventes

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?logo=microsoft-excel&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Data_Analysis-KPI_Dashboard-blue)
![Rows](https://img.shields.io/badge/Données-9_994_lignes-orange)

---

## Contexte métier

Une entreprise souhaite suivre ses performances commerciales par région et par catégorie de produits afin d'identifier les zones à améliorer et d'optimiser ses décisions stratégiques.

---

## Objectifs du projet

- Nettoyer et organiser un jeu de données brut de **9 994 transactions**
- Construire des indicateurs clés de performance (KPI) exploitables
- Créer un tableau de bord interactif permettant une navigation intuitive par segment, région et catégorie
- Produire des graphiques dynamiques pour visualiser les tendances

---

## Fonctionnalités

### Nettoyage et préparation des données
- Standardisation des formats de dates et de devises
- Détection et traitement des valeurs aberrantes
- Structuration des données en table exploitable (feuille **Données**)

### Formules Excel utilisées
| Formule | Usage |
|---|---|
| `SOMME` / `SOMME.SI` | Agrégation des ventes par critère |
| `MOYENNE` | Calcul des marges moyennes |
| `RECHERCHEV` | Liaison entre tables de données |
| `INDEX` / `EQUIV` | Recherches dynamiques multi-critères |

### Tableaux croisés dynamiques (TCD)
- TCD principal sur les ventes et profits par région (feuille **TCD**)
- Détails par région : **Central**, **West**, et autres (feuilles **Détails1**, **Détails2**, **Détails3**)
- Segments interactifs pour filtrer par catégorie, région et période

### KPI suivis (feuille KPI)
- Chiffre d'affaires total
- Profit total et marge nette
- Performance par région (East, West, Central, South)
- Performance par catégorie (Furniture, Office Supplies, Technology)

### Tableau de bord interactif (feuille Dashboard)
- Vue synthétique avec les principaux indicateurs
- Graphiques dynamiques liés aux TCD
- Segments (slicers) pour une navigation sans formule

---

## Structure du fichier

```
Superstore_Dashboard.xlsx
├── Données       ← Données brutes nettoyées (9 994 lignes × 21 colonnes)
├── KPI           ← Indicateurs clés calculés
├── TCD           ← Tableau croisé dynamique principal
├── Détails1      ← Détail des ventes — Région Central
├── Détails2      ← Détail des ventes — Région West
├── Détails3      ← Détail des ventes — autres régions
└── Dashboard     ← Tableau de bord interactif final
```

---

## Colonnes principales du jeu de données

| Colonne | Description |
|---|---|
| Order ID | Identifiant unique de la commande |
| Order Date | Date de commande |
| Region | Région géographique (East, West, Central, South) |
| Segment | Segment client (Consumer, Corporate, Home Office) |
| Category | Catégorie produit (Furniture, Office Supplies, Technology) |
| Sub-Category | Sous-catégorie (17 valeurs) |
| Sales | Chiffre d'affaires (USD) |
| Quantity | Quantité commandée |
| Discount | Remise appliquée |
| Profit | Bénéfice net (USD) |

---

## Compétences démontrées

- Analyse de données avec Excel (niveau intermédiaire-avancé)
- Maîtrise des tableaux croisés dynamiques et segments
- Construction de KPI métier orientés décision
- Conception d'un tableau de bord lisible et interactif
- Gestion d'un dataset réel de grande taille (≈ 10 000 lignes)

---

## Aperçu des données

- **Période couverte :** 2014 – 2017
- **Nombre de commandes :** 9 994
- **Régions analysées :** East, West, Central, South
- **Catégories produits :** Furniture, Office Supplies, Technology
- **Pays :** États-Unis

---


## 📊 Aperçu du dashboard de paiements internationaux

![Dashboard Excel](assets/dashboard_preview.png)

🔗 **Version interactive du dashboard** :
👉 https://docs.google.com/spreadsheets/d/1SybTofpH_uyK9Jwa4Z33Tbwg1V7Qw-Zh/edit?gid=900655446#gid=900655446

## Auteur

Projet réalisé dans le cadre d'une démarche d'analyse de données business avec Excel.

## Source des données
Dataset public Superstore — disponible sur [Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
