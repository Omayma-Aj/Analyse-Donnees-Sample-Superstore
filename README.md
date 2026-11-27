# 📊 Analyse des ventes – Sample Superstore

Mini-projet **Data Analyst** réalisé avec **Python (Pandas)** dans le cadre du module *Data Analytics*,
filière **IDIA 2** – École Supérieure de Technologie d'Oujda, Université Mohammed Premier (2026/2027).

---

## 🎯 Objectif du projet

Analyser les ventes d'une chaîne de magasins américaine (jeu de données **Sample Superstore**) pour répondre à des questions concrètes :

- Quelles catégories et sous-catégories rapportent le plus, et lesquelles font perdre de l'argent ?
- Quelles régions et quels segments de clients sont les plus rentables ?
- Quel est l'effet des **remises** sur le profit ?
- Comment les ventes évoluent-elles selon les **mois**, les **saisons** et les **années** ?

---

## 📁 Structure du dépôt

```
├── code_projet.ipynb        # Notebook Jupyter : tout le code de l'analyse
├── data/
│   └── Sample_Superstore.csv  # Jeu de données utilisé
├── figures/                 # Graphiques générés automatiquement par le notebook
│   ├── fig1_categories.png
│   ├── fig2_sous_categories.png
│   ├── fig3_regions.png
│   ├── fig4_remises.png
│   └── fig5_saisonnalite.png
├── requirements.txt         # Bibliothèques Python nécessaires
└── README.md                # Documentation du projet (ce fichier)
```

---

## 🗂️ Le jeu de données

| Information | Valeur |
|---|---|
| Fichier | `data/Sample_Superstore.csv` (encodage `latin1`) |
| Taille | 9 994 lignes × 19 colonnes |
| Période | janvier 2014 → décembre 2017 |
| Colonnes principales | `Order Date`, `Ship Mode`, `Segment`, `Region`, `State`, `Category`, `Sub-Category`, `Sales`, `Quantity`, `Discount`, `Profit` |

---

## ⚙️ Installation et exécution

1. **Cloner le dépôt**
   ```bash
   git clone https://github.com/<votre-nom-utilisateur>/<nom-du-depot>.git
   cd <nom-du-depot>
   ```

2. **Installer les bibliothèques**
   ```bash
   pip install -r requirements.txt
   ```

3. **Lancer le notebook**
   ```bash
   jupyter notebook code_projet.ipynb
   ```
   Puis exécuter toutes les cellules (*Run All*). Les graphiques sont enregistrés automatiquement dans le dossier `figures/`.

---

## 🔍 Étapes de l'analyse

### 1. Chargement et exploration
Lecture du fichier CSV avec Pandas, affichage des premières lignes (`head()`), des dimensions et des types de colonnes (`info()`).

### 2. Nettoyage des données
- Vérification des valeurs manquantes : **aucune**.
- Détection des doublons (en ignorant la colonne `Row ID`, qui n'est qu'un compteur) : **1 doublon supprimé** → 9 993 lignes.
- Conversion de `Order Date` et `Ship Date` en dates (format américain `MM/DD/YYYY`).

### 3. Création de nouvelles variables
- `Year` et `Month` extraits de la date de commande.
- `Saison` (Hiver, Printemps, Été, Automne) calculée à partir du mois.

### 4. Analyse descriptive
Une fonction `resume(col)` regroupe les données selon une colonne et calcule les ventes, le profit, la quantité, la remise moyenne et la marge (%). Elle est appliquée aux catégories, sous-catégories, segments et régions.

### 5. Analyses complémentaires
Effet des tranches de remise sur le profit, États les plus déficitaires, saisonnalité mensuelle et évolution annuelle.

---

## 📈 Résultats principaux

**Chiffres globaux**

| Indicateur | Valeur |
|---|---|
| Chiffre d'affaires | 2 296 919 $ |
| Profit total | 286 409 $ |
| Marge globale | 12,5 % |

**Par catégorie**

| Catégorie | Ventes ($) | Profit ($) | Marge |
|---|---:|---:|---:|
| Technology | 836 154 | 145 455 | 17,4 % |
| Office Supplies | 719 047 | 122 491 | 17,0 % |
| Furniture | 741 718 | 18 463 | **2,5 %** |

![Ventes et profit par catégorie](figures/fig1_categories.png)

- **Furniture** vend presque autant que les autres catégories mais rapporte très peu.
- Trois sous-catégories sont **déficitaires** : *Tables* (−17 725 $), *Bookcases* (−3 473 $) et *Supplies* (−1 189 $).

![Profit par sous-catégorie](figures/fig2_sous_categories.png)

**Par région** : la région **West** est la plus rentable (marge 14,9 %), alors que **Central** a la marge la plus faible (7,9 %) et la remise moyenne la plus élevée (24 %).

![Ventes, profit et remises par région](figures/fig3_regions.png)

**Effet des remises** : sans remise, la marge est de 29,5 %. Dès que la remise dépasse 20 %, le profit devient **négatif**, et au-delà de 40 % la marge tombe à −77 %. Les États les plus déficitaires (Texas, Ohio, Pennsylvania, Illinois) ont tous une remise moyenne supérieure à 30 %.

![Profit selon la tranche de remise](figures/fig4_remises.png)

**Saisonnalité** : les ventes sont nettement plus fortes en fin d'année (septembre, novembre, décembre). Le chiffre d'affaires augmente chaque année, de 484 k$ en 2014 à 733 k$ en 2017.

![Saisonnalité des ventes](figures/fig5_saisonnalite.png)

---

## 💡 Conclusion et recommandations

- **Limiter les remises à 20 % maximum** : au-delà, chaque vente fait perdre de l'argent.
- **Revoir la stratégie de prix des meubles**, en particulier les *Tables* et les *Bookcases*.
- **Réduire les remises dans la région Central** et dans les États déficitaires.
- **Préparer les stocks et les campagnes pour la fin d'année**, période où se concentrent les ventes.

---

## 🛠️ Technologies utilisées

- **Python 3**
- **Pandas** et **NumPy** : manipulation et calcul sur les données
- **Matplotlib** et **Seaborn** : visualisation
- **Jupyter Notebook**
- **Git / GitHub** : versionnement et partage du code

---

## 👩‍💻 Auteures

- **Omayma Abdeljebbar**
- **Merieme Belabbas**

Encadrant : **M. Taha-Amine Miri**

Filière IDIA 2 – EST Oujda, Université Mohammed Premier – 2026/2027
