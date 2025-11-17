# Introduction

La santé mentale représente un enjeu mondial majeur et un élément essentiel du bien-être individuel comme collectif. Une mauvaise santé mentale affecte non seulement la qualité de vie des personnes, mais également leurs relations avec leur entourage (famille, amis, collègues, etc.). Selon Saloni Dattani et. al. <a href="#ref1">[1]</a>, les troubles psychologiques constituent un phénomène courant touchant des centaines de millions de personnes chaque année. Par exemple, ils estiment qu'une femme sur trois et un homme sur cinq souffriront d'un épisode dépressif majeur au cours de leur vie.

Comprendre les dynamiques des troubles psychologiques est complexe, car les tendances varient selon les régions, les périodes et les catégories de troubles. A cela s'ajoute également la dépendance aux facteurs socio-économiques, démographiques ou géopolitiques. Dans ce contexte, les outils de visualisation interactive offrent un moyen efficace d'explorer des données multidimensionnelles et révéler des motifs qui seraient difficiles à percevoir.

Ce projet s'inscrit dans le cadre du cours de Visualisation de l'Information et vise à développer une application interactive avec le framework Dash, permettant d'explorer l'évolution mondiale de divers troubles de santé mentale.

# Intention et public cible

Afin d'enrichir l'analyse et de contextualiser les tendances observées, plusieurs sources de données complémentaires sont intégrées afin de représenter des facteurs potentiellement associés à la santé mentale. L'application propose une carte mondiale interactive avec des graphiques comparatifs et corrélatifs permettant d'explorer les relations possibles entre ces facteurs et les indicateurs de santé mentale.

L'objectif de cette démarche n'est pas de produire des conclusions causales, mais de proposer un outil d'exploration permettant d'identifier des motifs récurrents ou des pistes d'analyse possibles. Les tendances mises en évidence par les visualisations sont destinées à servir de point de départ à des analyses plus approfondies par les utilisateurs ou les experts du domaine.

Étant donné la sensibilité du domaine, il est essentiel que les utilisateurs ne tirent pas de conclusions en se basant uniquement sur les différents représentations proposées. Les visualisations ont pour but d'orienter l'exploration, il revient donc à chacun de compléter l'analyse en approfondissant les données mises en évidence.

L'application s'adresse principalement aux organisations actives dans le domaine de la santé, telles que l'Organisation mondiale de la santé (OMS), ainsi qu'aux experts et analystes spécialisés dans le domaine de la santé mentale. 

Bien que l'application ait été pensée pour rester simple et lisible, une certaine familiarité avec l'analyse de données constitue un atout pour interpréter pleinement les visualisations proposées.

# Choix des données

## Données principales

Le projet repose principalement sur le dataset "Mental Health" publié sur Kaggle <a href="#ref2">[2]</a>, qui regroupe un ensemble d'indicateurs épidémiologiques fournis initialement par l'Institute for Health Metrics and Evaluation (IHME). Les données couvrent plus de 200 pays, sur une période allant de 1990 à 2019, et incluent divers troubles psychologiques tels que :
- anxiété
- dépression
- trouble bipolaire
- schizophrénie
- troubles alimentaires

Les différents troubles sont exprimés sous forme de part de la population (en %), sans distinction de genre et selon des valeurs dites "age-standardized". Cette standardisation permet de comparer les pays indépendamment de leur structure démographique.

Selon la source des données, chaque valeur correspond à une estimation annuelle de la proportion de personnes affectées par un trouble donné, diagnostiquées ou non, obtenue à partir d'enquêtes représentatives, de données médicales et de modèles statistiques.

## Données complémentaires

### Taux de chômage

La donnée utilisée est le taux de chômage total fourni par l'International Labour Organization (ILO) et diffusé par la World Bank <a href="#ref3">[3]</a>.

Selon la documentation de Databank <a href="#ref4">[4]</a>, ce taux mesure la part de la population active qui est sans emploi mais disponible pour travailler et à la recherche d'un emploi. Il s'exprime en pourcentage de la force de travail totale. 

Les valeurs publiées correspondent à des estimations modélisées par l'ILO afin de permettre la comparaison internationale, notamment en complétant les données nationales manquantes à l'aide de modèles statistiques <a href="#ref5">[5]</a>.

Le taux de chômage est un indicateur socio-économique majeur susceptible d'avoir un lien avec la santé mentale. Le chômage pourrait augmenter la prévalence de troubles psychologiques (anxiété, dépression, etc.). Ainsi en l'intégrant, l'application permet d'explorer des corrélations entre santé mentale et situation de l'emploi pour enrichir l'analyse.

### Indicateur de liberté

# Représentation

# Présentation et interaction

# Critique des outils utilisés

# Limites des données

# Conclusion

# Références

<a id="ref1" href="#ref1">[1]</a> Saloni Dattani, Lucas Rodés-Guirao, Hannah Ritchie, and Max Roser (2023) - “Mental Health” Published online at OurWorldinData.org. Retrieved from: 'https://ourworldindata.org/mental-health' [Online Resource]

<a id="ref2" href="#ref2">[2]</a> https://www.kaggle.com/datasets/imtkaggleteam/mental-health

<a id="ref3" href="#ref3">[3]</a> https://data.worldbank.org/indicator/SL.UEM.TOTL.ZS

<a id="ref4" href="#ref4">[4]</a> https://databank.worldbank.org/metadataglossary/world-development-indicators/series/SL.UEM.TOTL.ZS

<a id="ref5" href="#ref5">[5]</a> https://ilostat.ilo.org/methods/concepts-and-definitions/ilo-modelled-estimates/