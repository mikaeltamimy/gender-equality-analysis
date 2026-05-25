# ⚖️ Égalité des Genres dans le Monde du Travail — KNIME

![KNIME](https://img.shields.io/badge/KNIME-FFD500?style=for-the-badge&logo=knime&logoColor=black)
![Data Analysis](https://img.shields.io/badge/Data%20Analysis-764ba2?style=for-the-badge)
![ETL](https://img.shields.io/badge/ETL%20Pipeline-667eea?style=for-the-badge)
![Data Viz](https://img.shields.io/badge/Data%20Visualization-f093fb?style=for-the-badge)

> Étude des inégalités hommes-femmes dans le secteur professionnel : traitement, transformation et visualisation des données RH via un workflow KNIME.

-----

## 🎯 Objectif

Analyser les **inégalités de genre** au sein d’une entreprise en explorant les données RH : salaires, promotions, ancienneté, satisfaction et type de contrat, selon le sexe et le service.

-----

## 📦 Données analysées

|Variable                   |Description                                                |
|---------------------------|-----------------------------------------------------------|
|`Sexe`                     |H / F (131 hommes, 125 femmes)                             |
|`Salaire base mensuel`     |De 1 060 € à 9 999 € (moyenne : 5 327 €)                   |
|`Ancienneté_an`            |Ancienneté en années                                       |
|`Service`                  |Consultant, Commercial, RH, Compta/Finances, Marketing, R&D|
|`Contrat`                  |CDI (240) / CDD (16)                                       |
|`Durée hebdo`              |Temps de travail hebdomadaire                              |
|`Promotion`                |Indicateur de promotion                                    |
|`Augmentation`             |Indicateur d’augmentation                                  |
|`Niveau de satisfaction`   |Score de satisfaction au travail                           |
|`%variable_moyen`          |Part variable du salaire                                   |
|`Work_accident`            |Accident de travail                                        |
|`Age`                      |Âge de l’employé                                           |
|`Distance domicile/Travail`|En km                                                      |

-----

## 🔄 Pipeline KNIME

```
Import CSV → Nettoyage → Transformation → Agrégation → Visualisation → Export
```

### 1. 🧹 Prétraitement

- Nettoyage et standardisation des données RH
- Gestion des valeurs manquantes et des types de données
- Filtrage et segmentation par sexe et service

### 2. ⚙️ Transformation

- Calcul des indicateurs d’inégalité par service et par genre
- Agrégation des salaires, promotions et augmentations
- Création de variables comparatives H/F

### 3. 📊 Visualisation

- Comparaison des salaires moyens H/F par service
- Analyse des taux de promotion et d’augmentation selon le genre
- Distribution de la satisfaction au travail
- Répartition des contrats (CDI/CDD) par sexe

-----

## 🔍 Indicateurs clés analysés

|Indicateur             |Description                                 |
|-----------------------|--------------------------------------------|
|**Écart salarial**     |Comparaison salaire moyen H vs F par service|
|**Taux de promotion**  |Proportion H/F promus sur la période        |
|**Taux d’augmentation**|Proportion H/F augmentés                    |
|**Satisfaction**       |Niveau moyen de satisfaction H vs F         |
|**Type de contrat**    |Répartition CDI/CDD selon le genre          |

-----

## 🛠️ Stack technique

|Outil      |Usage                                                        |
|-----------|-------------------------------------------------------------|
|`KNIME`    |Workflow ETL complet (import, nettoyage, transformation, viz)|
|Nodes KNIME|File Reader, GroupBy, Joiner, Statistics, Bar Chart, Box Plot|

-----

## 📁 Structure du projet

```
gender-equality-analysis/
│
├── mikael_tamimy_indicateur_egalite_homme_femme.knwf   # Workflow KNIME
├── Projet7_copie.csv                                    # Données RH (256 employés)
└── README.md
```

-----

## 👤 Auteur

**Mikaël Tamimy** — Data Analyst
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mika%C3%ABl%20Tamimy-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/mikael-tamimy-56b144182)
