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

# Etat de l'art

Plusieurs applications proposent déjà des visualisations ou tableaux de bords dédiés à la santé mentale à l’échelle mondiale, s’appuyant souvent sur les mêmes sources de données que celles utilisées dans ce projet.

La plateforme Our World in Data (OWID) consacre par exemple une page complète à la santé mentale, avec de nombreux graphiques interactifs sur la prévalence des troubles psychologiques <a href="#ref1">[1]</a>. OWID propose notamment des cartes et séries temporelles de prévalence pour différents troubles psychologiques, ainsi que quelques visualisations qui montrent le lien entre santé mentale et certains facteurs économique comme le PIB par habitant. Ces visualisations constituent une référence pour l’accès aux données et l’analyse descriptive globale.

De son côté, l’initiative Countdown for Global Mental Health 2030 <a href="#ref2">[2]</a>, portée notamment par l’UNICEF, propose un tableau de bord interactif rassemblant un ensemble d’indicateurs liés à la santé mentale, aux politiques publiques et aux ressources disponibles. Cette outil vise principalement un usage politique.

Bien que ces applications fournissent déjà un accès riche et accessible aux données, elles présentent certaines limites au regard de l’objectif spécifique de ce projet :
- Les visualisations sont souvent orientées vers le suivi d’indicateurs ou de politiques de santé publique, plutôt que vers une analyse exploratoire qui combine simultanément plusieurs facteurs socio-économiques.
- Les visualisations sont souvent centrées sur un seul type de contexte à la fois et ne combinent pas toujours plusieurs indicateurs socio-économiques dans un même environnement exploratoire.
- Les approches proposent principalement la description générale plutôt que l’exploration interactive détaillée, notamment pour les corrélations ou la visualisation simultanée de profils multidimensionnels.

Ainsi, le présent projet vise à se distinguer en proposant une plateforme interactive centrée sur l’analyse visuelle exploratoire, permettant à l’utilisateur de naviguer entre plusieurs niveaux de détail : vue mondiale, comparaison régionale, analyse temporelle, profils multidimensionnels et relations potentielles avec différents indicateurs externes. L’objectif n’est pas de remplacer les visualisations existantes, mais de les compléter en offrant une exploration plus ciblée.

# Choix des données

## Données principales

Le projet repose principalement sur le dataset "Mental Health" publié sur Kaggle <a href="#ref3">[3]</a>, qui regroupe un ensemble d'indicateurs épidémiologiques fournis initialement par l'Institute for Health Metrics and Evaluation (IHME). Les données couvrent plus de 200 pays, sur une période allant de 1990 à 2019, et incluent divers troubles psychologiques tels que :
- anxiété
- dépression
- trouble bipolaire
- schizophrénie
- troubles alimentaires

Les différents troubles sont exprimés sous forme de part de la population (en %), sans distinction de genre et selon des valeurs dites "age-standardized". Cette standardisation permet de comparer les pays indépendamment de leur structure démographique.

Selon la source des données, chaque valeur correspond à une estimation annuelle de la proportion de personnes affectées par un trouble donné, diagnostiquées ou non, obtenue à partir d'enquêtes représentatives, de données médicales et de modèles statistiques.

Ce dataset a été retenu comme source principale car il présente plusieurs avantages pour une analyse visuelle globale des troubles psychologiques :
- Une couverture mondiale et temporelle exceptionnelle, avec plus de 200 pays sur près de 30 années.
- Des données standardisées et comparables entre pays.
- Une variété de troubles bien définis.
- Une source initiale (IHME) fiable et reconnue scientifiquement.

## Indice Global : Global Mental Health Index

L'indice global de santé mentale (Global Mental Health Index) est une donnée composite calculée à partir des cinq troubles psychologiques présents dans le dataset principal. L'algorithme implémenté procède en deux étapes :

1. **Normalisation Min-Max** : Chaque trouble psychologique est normalisé individuellement sur l'ensemble des données (tous pays, toutes années confondus) selon la formule :
   ```
   valeur_normalisée = (valeur - min) / (max - min)
   ```
   Cette normalisation transforme toutes les valeurs dans l'intervalle [0, 1], où 0 représente la valeur minimale observée et 1 la valeur maximale.

2. **Agrégation par moyenne arithmétique** : Les cinq valeurs normalisées sont sommées puis divisées par 5 pour obtenir un indice global :
   ```
   global_mental_disorders = (depression_norm + anxiety_norm + bipolar_norm +
                               eating_norm + schizo_norm) / 5
   ```
Cet indice synthétise ces dimensions de santé mentale en une mesure globale, permettant des comparaisons internationales réalistes où chaque trouble contribue également au score (évitant la domination de troubles plus prévalents comme l'anxiété). Il simplifie l'analyse des corrélations avec des facteurs socio-économiques en offrant un point d'ancrage global plutôt que cinq analyses séparées, tout en préservant la possibilité d'examiner chaque trouble individuellement. L'approche par moyenne simple après normalisation privilégie la lisibilité directe : un score élevé indique des valeurs élevées sur l'ensemble des troubles, facilitant l'identification de tendances générales.


## Données complémentaires

### Taux de chômage

La donnée utilisée est le taux de chômage total fourni par l'International Labour Organization (ILO) et diffusé par la World Bank <a href="#ref4">[4]</a>.

Selon la documentation de Databank <a href="#ref5">[5]</a>, ce taux mesure la part de la population active qui est sans emploi mais disponible pour travailler et à la recherche d'un emploi. Il s'exprime en pourcentage de la force de travail totale. 

Les valeurs publiées correspondent à des estimations modélisées par l'ILO afin de permettre la comparaison internationale, notamment en complétant les données nationales manquantes à l'aide de modèles statistiques <a href="#ref6">[6]</a>.

Le taux de chômage est un indicateur socio-économique majeur susceptible d'avoir un lien avec la santé mentale. Le chômage pourrait augmenter la prévalence de troubles psychologiques (anxiété, dépression, etc.). Ainsi en l'intégrant, l'application permet d'explorer des corrélations entre santé mentale et situation de l'emploi pour enrichir l'analyse.

### Indicateur de liberté

La base de données « Human Freedom Index 2024 » (HFI) <a href="#ref7">[7]</a>, publiée par le Cato Institute en collaboration avec le Fraser Institute, propose une mesure globale de la liberté humaine dans le monde. 

Les données couvrent environ 165 juridictions et représentent près de 98 % de la population mondiale. Elle repose sur 86 indicateurs de liberté personnelle et économique, répartis dans des domaines tels que l’état de droit, la sécurité, la liberté de mouvement, la liberté de religion, l’expression, les relations personnelles ou encore la liberté économique. Ces différents indicateurs sont agrégés pour former un score global HFI allant de 0 à 10, où 10 représente le niveau de liberté maximal. 

Le Human Freedom Index fournit un contexte socio-politique de liberté intéressant à croiser avec la santé mentale. Il permet d’explorer si des niveaux de liberté différents sont associés à des tendances observables dans les troubles de santé mentale.

Dans le cadre de ce projet, seul le score aggrégés HFI est utilisé pour des raisons de simplicité, de faisabilité dans le temps et afin de laisser de la place à d’autres indicateurs externes. Toutefois, étant donné que l’indice est composite, il peut cacher des disparités internes. Une piste d’approfondissement consisterait à analyser individuellement les composantes du HFI pour observer leurs dynamiques respectives par rapport aux indicateurs de santé mentale.

### Consommation d'alcool

Le dataset "Total alcohol consumption per capita" publié par Our World in Data <a href="#ref8">[8]</a> fournit des estimations annuelles de la consommation d’alcool pure (en litres) par personne âgée de 15 ans et plus. Les données, disponibles pour un grand nombre de pays et sur plusieurs décennies, permettent de suivre l’évolution globale des niveaux de consommation d’alcool.

Ce dataset est ajouté au projet comme indicateur complémentaire destiné à enrichir l’analyse exploratoire. Il offre une variable supplémentaire permettant de comparer différents pays selon un axe comportemental additionnel et d’examiner comment les habitudes de consommation évoluent en parallèle des indicateurs liés à la santé mentale.

Même si l’unité "litres d’alcool pur par habitant" est difficile à interpréter intuitivement, cela n’a pas d’impact majeur dans le cadre de ce projet, car l’analyse se concentre sur des tendances relatives et des variations entre pays plutôt que sur l’interprétation directe de valeurs absolues.

### Egalité des genres

Le dataset Gender Inequality Index (GII) publié par Our World in Data <a href="#ref9">[9]</a>, fournit des estimations annuelles pour de nombreux pays de l’indice mesurant les inégalités des genres dans trois dimensions : santé reproductive, autonomisation et marché du travail. L’indice varie de 0 (égalité complète) à 1 (inégalités maximales).

Ce dataset est intégré au projet comme variable complémentaire afin d’examiner comment un indicateur de disparité de genre se positionne par rapport aux données de santé mentale dans une analyse exploratoire.

L’indice GII est une mesure agrégée. Il peut donc masquer des variations internes importantes entre composantes, ce qui limite la précision des interprétations. Comme pour le HFI, une piste d’exploration future serait d’étudier ces dimensions séparément afin de déterminer si certaines d’entre elles présentent des tendances plus marquées lorsqu’elles sont confrontées aux indicateurs de santé mentale.

# Représentation

Les visualisations utilisées dans ce projet ont été choisies afin de mettre en évidence différents aspects des données: 
* la distribution géographique
* les variations temporelles
* les comparaisons entre pays
* les relations entre indicateurs socio-économiques et santé mentale. 

Chaque type de graphique a été sélectionné en fonction de la structure des données et de la nature des questions exploratoires.

## Carte choroplèthe

Une carte mondiale interactive est utilisée pour représenter la prévalence d’un trouble donné à une année précise. La couleur constitue le canal visuel principal et permet d’encoder la proportion de population affectée. La carte permet donc d'avoir une vue globale de la distribution géographique des troubles.

Ce choix de représentation est adapté, car :
* Les différences régionales sont facilement perceptibles.
* L’utilisateur peut rapidement identifier les zones les plus affectées.
* La carte tire parti de données standardisées par pays ce qui permet les comparaisons entre pays.

L’utilisation d’un slider temporel facilite l’exploration dynamique de l’évolution des niveaux de prévalence d’année en année. La carte sert ainsi d'introduction visuelle globale des données.

## Bar charts comparatifs

Deux premiers bar charts permettent d’examiner les moyennes de prévalence par continent et par groupe de revenu. La position verticale encode la valeur moyenne de prévalence, tandis que la couleur distingue les différentes catégories, ce qui facilite la lecture comparative.

Ces représentations servent de complément direct à la carte qui se situe au-dessus qui montre la distribution détaillée par pays, alors que les bar charts offrent une vue agrégée. Ceci permet de résumer les tendances générales et comparer plus facilement des ensembles de pays.

Le troisième bar chart met en évidence les pays les plus et les moins affectés, permettant de visualiser les extrêmes globaux pour un trouble donné.

## Séries temporelles

Pour analyser l’évolution des troubles dans le temps pour un (ou deux) pays choisi(s), des line charts sont utilisés. Cette représentation est appropriée pour des données longitudinales car elle permet :
* D'encoder le temps en position sur l'axe x.
* D'encoder le pourcentage de la population affecté sur l'axe y.
* De comparer deux pays sur les même graphes.

Les lignes colorées permettent de suivre simultanément plusieurs pays et facilite la comparaison même lorsque les variations annuelles sont faibles. Cette représentation met ainsi en évidence les tendances globales et les différences entre pays.

## Diagramme radar

Le radar chart permet la comparaison multidimensionnelle des pays. Le radar chart synthétise plusieurs indicateurs socio-économiques et lié à la santé mentale. Cette représentation permet de montrer le profil structurel de chaque pays et les comparer entre pays.

Le radar chart est adapté pour comparer visuellement deux pays, car il montre immédiatement leurs similarités, leurs différences et leurs éventuels déséquilibres entre dimensions.

## Scatter plots de corrélation

Plusieurs scatter plots représentent la relation entre l’indice global des troubles mentaux et différents indicateurs externes (taux de chômage, liberté humaine, consommation d’alcool, inégalités de genre).

Ce type de graphique permet de détecter d’éventuels motifs, tels que des regroupements de pays, des cas atypiques et des tendances générales. Une droite de régression linéaire est superposée afin de visualiser plus clairement la direction et la force de la corrélation.

Bien que ces graphiques puissent être compliqués à interpréter, ils constituent une représentation efficace pour explorer des relations potentielles, sans toutefois impliquer de lien causal.

## Analyse temporelle des corrélations

L'Analyse temporelle des corrélations est présenté sous forme d'un graphique complémentaire qui met en valeur l’évolution dans le temps des coefficients de corrélation entre l’indice global des troubles mentaux et les indicateurs externes.

Ce graphique permet :
* D’observer la stabilité ou la variabilité des relations dans le temps, en mettant en évidence si certains liens se renforcent au fil des années.
* D’identifier des potentiels points de bascules. C’est-à-dire des périodes où la direction ou l’intensité de la corrélation change significativement.
* De comparer plusieurs corrélations sur un même axe normalisé. 

L’utilisation de lignes colorées permet une lecture immédiate et la différenciation des différentes évolutions.

## Matrice de corrélation

La heatmap finale propose une représentation globale des relations entre plusieurs dimensions du jeu de données, notamment :
* Les différents troubles psychologiques (anxiété, dépression, schizophrénie, etc.).
* Les indicateurs socio-économiques externes.

La couleur encode simultanément la direction et la force de la corrélation. 

Cette représentation est utile pour :
* Condenser un grand volume d’information dans un espace compacté.
* Mettre en évidence des motifs structurels, tels que des regroupements de variables fortement liées entre elles. 
* Faciliter une lecture comparative rapide des relations sans exiger d’interprétation graphique complexe.

Elle sert ainsi de synthèse visuelle pour identifier les principales associations entre variables, en complément des analyses corrélatives détaillées réalisées dans les graphiques précédents.

## Synthèse

L’ensemble des représentations forme un dispositif visuel permettant d’explorer les données sous plusieurs angles complémentaires :
* Où les troubles sont les plus présents (carte).
* Comment ils évoluent dans le temps (line charts).
* Quels pays se distinguent (bar charts top/bottom countries, radar chart).
* Quelles relations existent entre les facteurs (partie corrélation).

# Présentation et interaction

L’application repose sur une interface interactive permettant aux utilisateurs d’explorer les données de manière flexible et guidée. La structure générale du tableau de bord a été conçue pour rester lisible tout en proposant un plusieurs possibilités d’analyse. L’approche privilégiée est progressive. L’utilisateur commence par une vue globale, puis peut affiner l’exploration en suivant le "fil rouge" naturellement proposé et en manipulant différents filtres, comparaisons et graphiques.

## Structure générale de l'application

L’interface est organisée en plusieurs sections thématiques, présentées dans un ordre allant du plus général au plus détaillé :

1. Vue mondiale des troubles psychologiques
> * Carte interactive et sélection de troubles / années.
2. Analyse comparative entre régions et groupes socio-économiques
> * Bar charts de moyennes par continent et par niveau de revenu.
> * Mise en avant des pays les plus et les moins affectés.
3. Analyse temporelle détaillée par pays
> * Sélection d’un pays principal et optionnellement d’un pays de comparaison.
> * Affichage des tendances temporelles pour un ou plusieurs troubles.
4. Comparaison multidimensionnelle
> * Radar chart synthétisant divers indicateurs socio-économiques.
5. Étude des corrélations globales
> * Scatter plots par indicateur externe.
> * Évolution temporelle des coefficients de corrélation.
> * Matrice de corrélation.

## Contrôles interactifs

L’application repose sur plusieurs composants interactifs Dash, permettant aux utilisateurs de contrôler entièrement ce qu’ils visualisent.

* Dropdowns (choix unique ou multiple) qui permettent de sélectionner les troubles analysés (excepté pour la section corrélations).
* Sliders temporels qui permettent de choisir l’année affichée sur les différents graphes.
* Dropdowns de sélection de pays dans la partie temporelle (pays principal + pays de comparaison).

## Interactions graphiques

En complément des filtres, les graphiques intègrent les interactions natives de Plotly, notamment :
* **Hover** pour afficher les valeurs exactes (pays, année, pourcentage, score).
* **Zoom** pour examiner des régions spécifiques.
* **Pan** sur les graphiques temporels.
* **Sélection** directe de séries via la légende (clic pour montrer/cacher une ligne).

Ces interactions rendent l’exploration plus intuitive et facilitent l’interprétation sans nécessiter d’explications supplémentaires.

## Avantages

L’interactivité de l'application apporte plusieurs bénéfices comme :
* Flexibilité : l'utilisateur construit sa propre exploration en fonction de ses besoins ou de ses hypothèses.
* Adaptabilité : les mêmes visualisations peuvent illustrer des usages différents selon les réglages. Par exemple, les graphiques temporelles montrent des tendances interne lorsqu'un seul pays est sélectionné et peuvent devenir des outils comparative lorsqu'un deuxième pays est sélectionné.
* Compréhension progressive : les différentes interactions permettent de révéler des motifs qui ne seraient pas visibles dans des visualisations statiques.

# Accessibilité

L’accessibilité est un point important pour la conception de l’application. L’objectif est de permettre à un public large, incluant des utilisateurs peu familiers avec les outils d'analyse de données, d’explorer les données de manière fluide et compréhensible.

Les contrôles interactifs (dropdowns, sliders, sélecteurs, ...) sont limités au strict nécessaire et présentés de manière simple dans l’ensemble de l’application. Les choix proposés restent explicites et les interactions ne nécessitent pas de connaissances techniques avancées. En effet, l’utilisateur peut découvrir progressivement les fonctionnalités simplement en manipulant les éléments visuels.

La structure de l’application a été pensée pour accompagner l’utilisateur étape par étape, comme indiqué dans les sections précédentes. Des titres clairs et des descriptions concises introduisent chaque section afin d’expliquer ce qui est visualisé et dans quel but. Ce guidage textuel permet de réduire la charge cognitive tout en améliorant l'interprétation des graphiques.

Un effort a été apporté au choix des couleurs. Les palettes utilisées ont été sélectionnées pour garantir une bonne lisibilité pour les personnes atteintes de daltonisme. De plus,  les encodages visuels ne reposent jamais uniquement sur la couleur, la forme des marqueurs, la position ou des annotations viennent compléter l’information.

Ainsi, même si l’application s’adresse en priorité à des utilisateurs familiers avec l’analyse de données, les choix de conception permettent d’améliorer l’accessibilité pour un public plus large, tout en garantissant une consultation cohérente.

# Critique des outils utilisés

Si les technologies utilisées nous permettent en grande majorité de répondre aux objectifs de visualisations souhaités, certaines contraintes techniques mènent à des choix sous-optimaux :

**Taille de la carte choroplèthe**

La carte mondiale occupe actuellement une portion relativement modeste de l'interface. Étant l'élément central de la première section et le point d'entrée naturel pour l'exploration géographique, elle mériterait davantage d'espace vertical pour améliorer la lisibilité des petits pays et faciliter l'identification des patterns régionaux. Une carte plus imposante renforcerait son rôle de visualisation principale.

**Hiérarchie visuelle non intentionnelle des graphiques par agrégation**

Les graphiques de moyennes par continent et par groupe de revenu utilisent des thèmes de couleurs pastel. Bien que ce choix réponde à des contraintes d'accessibilité (daltonisme), la palette du graphe de revenus présente une saturation légèrement supérieure, créant un contraste visuel légèrement marqué. Cette différence attire inconsciemment l'attention vers le graphique de droite (revenus) au détriment de celui de gauche (continents), suggérant une hiérarchie d'importance qui n'était pas voulue. Les deux axes d'analyse devraient bénéficier d'un poids visuel équivalent.

**Limitation des sliders pour la perception temporelle**

Les sliders temporels permettent une exploration granulaire année par année, mais fragmentent la perception de l'évolution globale. L'utilisateur doit manipuler activement le contrôle et mémoriser mentalement les changements observés, ce qui complique la détection de tendances à long terme. Contrairement aux graphiques en séries temporelles présents ailleurs dans l'application (qui offrent une vue d'ensemble immédiate), les sliders privilégient la précision ponctuelle au détriment de la vision temporelle. L'ajout d'animations automatiques ou de visualisations complémentaires pourrait pallier cette limitation.

# Limites des données

## Manque de variabilité dans les données

Bien que le dataset principal offre plusieurs indicateurs permettant plusieurs axes d’analyse, il présente une limite importante qui est la faible variabilité des valeurs au fil du temps. En effet, pour la plupart des pays et des troubles, les proportions de population affectée restent relativement stables d’une année à l’autre.

Cette caractéristique constitue en soi une information pertinente du point de vue de la santé publique, mais elle limite l’intérêt de certaines visualisations qui reposent sur des variations temporelles. Par exemple, l’utilisation de boxplots ou même un ridgeline plot (succession de courbes KDE) pour illustrer l’évolution de la distribution des valeurs sur plusieurs années n’a pas produit de résultats concluants. Les graphiques reflétaient principalement cette stabilité qui est déjà visible dans la visualisation présentant la moyenne annuelle de chaque trouble.

Ainsi, la faible variation des données dans le temps limite l’usage de certaines représentations, mais n’empêche pas l’exploration de différences régionales, de comparaisons entre troubles ou de relations avec d’autres facteurs socio-économiques.

## Collecte des données incomplètes

Dans les datasets complémentaires, certains pays ne donnent pas d'indication sur tous les indices socio-économique avancés et par conséquent rendent certaines figures telles que le radar chart incomplètes. Toutefois, même si ceci ne met pas en valeur la visualisation en elle-même, cela reflète tout de même une information essentielle pour les lecteurs, à savoir l'inégalité dans la collecte des données entre les pays.

# Conclusion

Ce projet propose une application interactive permettant d’explorer visuellement l’évolution mondiale des troubles de santé mentale et leurs relations avec plusieurs indicateurs socio-économiques. Grâce à une combinaison de graphiques tels qu'une carte, des séries temporelles, une comparaison multidimensionnelle et des analyses corrélatives, l’outil offre une vue globale et progressive des données.

Comme mentionné, l’objectif de l'application n’est pas de tirer des conclusions causales, mais de fournir un environnement d’exploration permettant d’identifier des tendances, des différences entre pays et des pistes d’analyse.

Enfin, le projet met en évidence certaines limites des données, comme la faible variabilité temporelle ou l’absence de valeurs pour certains pays. Ces éléments constituent pistes d’amélioration pour des futurs travaux, qui pourraient par exemple intégrer d’autres indicateurs ou approfondir certaines dimensions de ceux qui sont proposés.

# Références

<a id="ref1" href="#ref1">[1]</a> Saloni Dattani, Lucas Rodés-Guirao, Hannah Ritchie, and Max Roser (2023) - “Mental Health” Published online at OurWorldinData.org. Retrieved from: 'https://ourworldindata.org/mental-health' [Online Resource]

<a id="ref2" href="#ref2">[2]</a> https://data.unicef.org/resources/countdown-for-global-mental-health-2030-dashboard/

<a id="ref3" href="#ref3">[3]</a> https://www.kaggle.com/datasets/imtkaggleteam/mental-health

<a id="ref4" href="#ref4">[4]</a> https://data.worldbank.org/indicator/SL.UEM.TOTL.ZS

<a id="ref5" href="#ref5">[5]</a> https://databank.worldbank.org/metadataglossary/world-development-indicators/series/SL.UEM.TOTL.ZS

<a id="ref6" href="#ref6">[6]</a> https://ilostat.ilo.org/methods/concepts-and-definitions/ilo-modelled-estimates/

<a id="ref7" href="#ref7">[7]</a> https://www.cato.org/human-freedom-index/2024

<a id="ref8" href="#ref8">[8]</a> https://ourworldindata.org/grapher/total-alcohol-consumption-per-capita-litres-of-pure-alcohol

<a id="ref9" href="#ref9">[9]</a> https://ourworldindata.org/grapher/gender-inequality-index-from-the-human-development-report