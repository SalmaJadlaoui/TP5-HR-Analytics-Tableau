# Activité Pratique N°5 — HR Analytics Dashboard

**Projet de Data Analytics et de Data Visualization réalisé avec Tableau Public**

| Informations | Détails |
|---|---|
| Auteur | Salma Jadlaoui |
| Formation | Master 1 — Ingénierie Informatique, spécialité Big Data et Cloud Computing (II-BDCC) |
| Établissement | ENSET Mohammedia — Université Hassan II de Casablanca |
| Outil principal | Tableau Public |
| Activité | TP N°5 — Data Analytics avec Tableau Public |

## 1. Présentation du projet

Ce projet consiste à concevoir un tableau de bord interactif de gestion des ressources humaines (*HR Analytics*) à partir du jeu de données fourni dans le cadre de l'activité pratique.

L'objectif est de transformer les données RH en indicateurs et visualisations permettant d'explorer la structure de l'effectif, la répartition des employés, les caractéristiques démographiques et l'évolution des recrutements.

**[Consulter le tableau de bord interactif sur Tableau Public](https://public.tableau.com/app/profile/salma.jadlaoui/viz/HR_Analytics_Final_Submission/TrendsGeography)**

Le lien ouvre directement la vue « Trends & Geography ». Les boutons de navigation du classeur permettent de passer d'un tableau de bord à l'autre.

## 2. Aperçu des tableaux de bord

### 2.1 HR Analytics | Workforce Overview

Cette première page présente une vue synthétique de l'effectif à travers :

- les indicateurs clés : effectif total, employés actifs et nombre de départements ;
- la répartition des employés par département, sous forme de diagramme à barres horizontales ;
- la distribution des âges, sous forme d'histogramme ;
- un filtre permettant d'explorer les données selon le genre.

![HR Analytics — Workforce Overview](screenshots/01-workforce-overview.png)

### 2.2 HR Analytics | Trends & Geography

La seconde page complète l'analyse par une dimension géographique et temporelle :

- la répartition des employés par ville, représentée par une carte arborescente (*treemap*) ;
- la distribution géographique des employés par État, représentée par une carte ;
- l'évolution annuelle des recrutements à partir de la date d'embauche ;
- un filtre de genre et un bouton de navigation vers le premier tableau de bord.

![HR Analytics — Trends & Geography](screenshots/02-trends-geography.png)

### 2.3 Captures complémentaires

Les captures suivantes illustrent des exemples de filtrage et de sélection dans les visualisations.

**Filtre Gender :**

![Exemple du filtre Gender](screenshots/03-gender-filter.png)

**Sélection par département :**

![Exemple de sélection par département](screenshots/04-cross-filter-department.png)

**Sélection géographique par État :**

![Exemple de sélection par État](screenshots/05-cross-filter-state.png)

## 3. Indicateurs clés

Les valeurs relevées dans la version publiée du tableau de bord sont les suivantes :

| Indicateur | Valeur |
|---|---:|
| Effectif total (*Employee No*) | **22 211** |
| Employés actifs (*Active Employees*) | **19 987** |
| Nombre de départements (*Department Count*) | **13** |

Le taux d'employés actifs correspondant aux deux premiers indicateurs est d'environ **90,0 %**.

Calcul : 19 987 / 22 211 × 100.

## 4. Visualisations réalisées

| Visualisation | Analyse présentée |
|---|---|
| KPI — Employee No | Effectif total |
| KPI — Active Employees | Nombre d'employés actifs |
| KPI — Department Count | Nombre de départements distincts |
| Bar Chart — Employees by Department | Comparaison des effectifs entre départements |
| Histogram — Age Distribution | Distribution des employés par tranches d'âge |
| Treemap — Employees by City | Répartition de l'effectif par ville |
| Map — Employees by State | Répartition géographique par État |
| Line Chart — Hiring Trend | Évolution annuelle des recrutements |

## 5. Interactivité

Le classeur comporte deux tableaux de bord reliés par des boutons de navigation. Le filtre **Gender** permet de sélectionner une catégorie et d'explorer les données selon ce critère.

Les captures complémentaires de ce dépôt présentent également des exemples de sélection par département et par État. Le fonctionnement des actions de filtrage croisé peut être vérifié directement dans la version publiée sur Tableau Public.

## 6. Contrôles de cohérence

À partir des valeurs relevées dans les visualisations, les trois répartitions suivantes concordent avec l'effectif global :

- répartition par département : **22 211** ;
- distribution par tranches d'âge : **22 211** ;
- répartition annuelle des recrutements : **22 211**.

Cette vérification constitue un contrôle de cohérence des effectifs affichés dans ces vues.

## 7. Structure du dépôt

```text
TP5_HR_Analytics/
│
├── README.md
├── .gitignore
│
├── workbook/
│   └── HR_Analytics_Final_Submission.twbx
│
├── screenshots/
│   ├── 01-workforce-overview.png
│   ├── 02-trends-geography.png
│   ├── 03-gender-filter.png
│   ├── 04-cross-filter-department.png
│   └── 05-cross-filter-state.png
│
└── docs/
    └── HR_Analytics_Report.pdf
```

Le fichier `.twbx` est un classeur Tableau empaqueté. Il peut contenir le classeur ainsi que les sources de données locales et les ressources nécessaires à son ouverture. Sa diffusion doit être précédée d'une vérification des conditions de partage des données qu'il contient.

## 8. Ouvrir le projet

Pour consulter le classeur sur un ordinateur :

1. Télécharger le fichier `HR_Analytics_Final_Submission.twbx` depuis le dossier `workbook/` de ce dépôt.
2. Ouvrir Tableau Public Desktop.
3. Sélectionner **File → Open**.
4. Choisir le fichier `.twbx` téléchargé.

La version en ligne est également accessible à partir du lien Tableau Public présenté dans la section 1.

## 9. Rapport PDF

Le rapport PDF associé au projet est disponible ici :

**[Consulter le rapport HR Analytics (PDF)](docs/HR_Analytics_Report.pdf)**

## 10. Outils utilisés

- **Tableau Public** — préparation des vues, création des visualisations et conception des tableaux de bord interactifs.
- **Visual Studio Code** — rédaction et organisation des fichiers du projet.
- **Git et GitHub** — suivi des versions et partage du travail.

## 11. Source des données et confidentialité

Le jeu de données RH est celui fourni pour l'activité pédagogique. Le fichier source brut n'est pas ajouté séparément à ce dépôt.

Le classeur empaqueté peut toutefois contenir une copie des données utilisées. Avant toute publication du fichier `.twbx`, il convient donc de vérifier que le jeu de données est fictif, anonymisé ou explicitement autorisé à être partagé publiquement.

## 12. Références

- [Tableau Public — Tableau de bord interactif](https://public.tableau.com/app/profile/salma.jadlaoui/viz/HR_Analytics_Final_Submission/TrendsGeography)
- [Documentation officielle Tableau — Types de fichiers et dossiers](https://help.tableau.com/current/pro/desktop/en-us/environ_filesandfolders.htm)
- [Documentation officielle Tableau — Enregistrement du travail et classeurs empaquetés](https://help.tableau.com/current/pro/desktop/en-us/save_savework.htm)
- [Documentation GitHub — About README files](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)

---

*Projet réalisé dans le cadre de l’Activité Pratique N°5 — Data Analytics avec Tableau Public.*
