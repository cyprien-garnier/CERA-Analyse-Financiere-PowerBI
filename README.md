# CERA-Analyse-Financiere-PowerBI
Analyse financière et territoriale de la Caisse d'Épargne Rhône-Alpes (2022-2025) – Power BI, DAX et Power Query.

# Caisse d'Épargne Rhône-Alpes
## Analyse de la performance financière et de l'implantation territoriale (2022-2025)

**Auteur : Cyprien Garnier | Projet personnel – Décembre 2026**

Power BI · Power Query · DAX · Business Intelligence · Contrôle de gestion

[Consulter le rapport PDF](Cyprien_Garnier_CERA_Analyse_2022-2025.pdf) | [Télécharger le rapport Power BI](Cyprien_Garnier_CERA_Analyse_2022-2025.pbix)

![Synthèse stratégique](captures/Synthèe%20stratégique.png)

## 1. Contexte et objectifs

Ce projet personnel a été réalisé dans le cadre de ma démarche de candidature à un poste d'Analyste contrôle de gestion – Data Analyst.

L'objectif est de construire un outil décisionnel permettant de :

- Suivre les performances financières de la Caisse d'Épargne Rhône-Alpes.
- Analyser sa rentabilité et son efficacité opérationnelle.
- Étudier l'évolution du marché bancaire local.
- Comparer l'implantation du réseau au poids économique des territoires.
- Contrôler et documenter la qualité des données exploitées.

## 2. Le projet en chiffres

| Indicateur | Volume |
|---|---:|
| Sources de données | 3 |
| Années analysées | 4 |
| Mois de données de marché | 48 |
| Indicateurs financiers | 17 |
| Implantations recensées | 282 |
| Mesures DAX | 59 |
| Tables du modèle | 9 |
| Pages du rapport | 4 |

## 3. Sources de données

L'analyse repose exclusivement sur des données publiques.

- [CERA – Rapport annuel 2023](https://www.img.caisse-epargne.fr/app/uploads/sites/18/2024/05/17135130/20240517-rapport-annuel-2023.pdf)
- [CERA – Rapport annuel 2025](https://echanges.dila.gouv.fr/OPENDATA/AMF/237/2026/05/FC237628918_20260515.pdf)
- [Banque de France – Webstat CFTDC](https://webstat.banque-france.fr/fr/catalogue/cftdc/)
- [Groupe BPCE – Annuaire des agences](https://www.data.gouv.fr/datasets/agences-caisse-depargne)

## 4. Méthodologie et compétences techniques

### Power Query

- Nettoyage et transformation de plusieurs sources.
- Contrôle des doublons et des valeurs manquantes.
- Harmonisation des types de données et des unités monétaires.
- Dépivotage et consolidation des données financières.
- Vérification de la couverture temporelle.

### Modélisation

- Construction d'un modèle en étoile.
- Création d'une table calendrier et d'une dimension géographique.
- Relations entre tables de faits et dimensions.
- Organisation des mesures par domaine d'analyse.

![Modèle de données](captures/Modèle_données.png)

### DAX

Création de 59 mesures mobilisant notamment :

- CALCULATE
- DIVIDE
- SAMEPERIODLASTYEAR
- REMOVEFILTERS
- DISTINCTCOUNT
- SELECTEDVALUE
- SWITCH
- Variables VAR / RETURN

Calcul des variations annuelles, des encours de fin de période, des ratios financiers et des indices de représentation territoriale.

## 5. Présentation du rapport

### Page 1 – Synthèse stratégique

Vue d'ensemble des principaux indicateurs financiers et commerciaux, de leur évolution annuelle et de l'implantation du réseau.

### Page 2 – Performance financière

Analyse du produit net bancaire, des charges d'exploitation, de la marge nette, du coût du risque et de la formation du résultat.

![Performance financière](captures/Performance_financière.png)

### Page 3 – Marché et implantation territoriale

Analyse mensuelle des encours bancaires et comparaison du poids des marchés départementaux avec la présence du réseau CERA.

![Analyse territoriale](captures/Analyse_territoriale.png)

### Page 4 – Qualité et fiabilité des données

Documentation des sources, des traitements, des limites méthodologiques et contrôle de cohérence entre les coefficients d'exploitation publiés et calculés.

![Qualité des données](captures/Qualité_données.png)

## 6. Principaux enseignements

### Performance financière en 2025

- Produit net bancaire : 759 M€, en hausse de 8,21 %.
- Résultat net part du groupe : 181 M€, en hausse de 16,62 %.
- Coefficient d'exploitation : 59,92 %, en amélioration de 3,32 points.
- Coût du risque : 71,1 M€, en hausse de 22,59 %.

L'exercice 2025 présente une amélioration de la rentabilité et de l'efficacité opérationnelle. La progression du coût du risque constitue néanmoins un point de vigilance.

### Implantation territoriale

Le Rhône et l'Isère concentrent une part importante des implantations recensées.

La Haute-Savoie présente une représentation relative du réseau inférieure à son poids dans les encours de crédits et de dépôts du marché étudié. Ce constat constitue une piste d'analyse à approfondir avec des données internes.

## 7. Limites méthodologiques

- Données financières annuelles et données de marché mensuelles.
- Absence d'historique du réseau d'agences.
- Différences possibles de périmètre et de date entre l'annuaire BPCE et les chiffres institutionnels de la CERA.
- Inclusion de la Loire dans les six départements étudiés, malgré son caractère extérieur au périmètre territorial principal.
- Les indices de représentation territoriale ne constituent pas des parts de marché commerciales.
- Absence d'accès aux données internes de l'établissement.

## 8. Conclusion

Ce projet illustre ma capacité à gérer un processus complet d'analyse de données, depuis la collecte des sources jusqu'à la restitution des résultats, en intégrant les enjeux de qualité, de fiabilité et d'interprétation métier.

Il s'inscrit dans ma démarche de reconversion professionnelle vers les métiers de la Data et du contrôle de gestion.

---

**Cyprien Garnier – Data Analyst**

Projet personnel indépendant réalisé à partir de données publiques.
Ce rapport n'est pas une publication officielle de la Caisse d'Épargne Rhône-Alpes.
