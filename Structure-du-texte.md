[DISCUSSION GÉNÉRALE](https://github.com/larmarange/analyse-R/issues/45)

# Nouvelle proposition de structure

Il s'agit d'organiser le site en trois grandes entrées thématiques (Manipuler / Analyser / Approfondir) afin de faciliter la recherche d'un chapitre précis.

Les entrées seront organisées en sous-section dans une perspective du type Débutant / Intermédiaire / Avancé.

1. **Manipuler**
    - Prise en main (tout ce qu'il faut pour installer R, charger des données et les appeler)
    - Manipulations de données (intermédiaire, i.e. tris, sous-populations, fusions, dates...)
    - Manipulations de données (avancé, i.e. aggrégation, restructuration, SQL, scrapping...)
2. **Analyser**
    - Statistiques introductives (stats et graphs uni- et bivariés)
    - Statistiques intermédiaires (modélisées, e.g. tests, régressions, analyses factorielles, clustering...)
    - Statistiques avancées (hyper-modélisées, e.g. analyse de survie, de séquences...)
3. **Approfondir**
    - Programmation (syntaxe, Git, shiny, scrapping...)
    - Graphiques (ggplot2 avancé, lattice avancé, graphiques complexes...)
    - Divers (astuces, exemples d'analyses...)

La page d'accueil comportera un onglet **Débuter avec R et RStudio* qui proposera un plan de cours pour les personnes découvrant **R**, à savoir :

1. Manipuler > Prise en main
2. Analyser > Statistiques introductives
3. Manipuler > Manipulations de données (intermédiaire)
4. Analyser > Statistiques intermédiares
5. Manipuler > Manipulations de données (avancé)
6. Analyser > Statistiques avancées
7. Approfondir

Note : les préfixes des noms de fichiers sont indiquer entre crochets

## Manipuler [manipuler_]

### Prise en main [manipuler_pem_]

- __Présentation et Philosophie__
    - Extrait du chapitre actuel _Présentation et Installation_
- __Installation de R et Rstudio__
    - Extrait du chapitre actuel _Présentation et Installation_
- __Extensions__
    - Extrait du chapitre actuel _Présentation et Installation_
- __Premier contact__
- __Premier travail avec les données__
- __Organiser ses fichiers__
- __Import/Export de données__
- __Variables__
    - Extrait du chapitre actuel _Manipulation de données_
    - Introduction des facteurs, puis des données labellisées (différences de structures)
- __Indexation__
    - Extrait du chapitre actuel _Présentation et Installation_
    - Indexation directe, par nom, par condition
    - R Base only
- __Recodages de variables__
    - Extrait du chapitre actuel _Présentation et Installation_
    - R Base only + interfaces interactives de questionr
- __Exporter des graphiques__
- __Où trouver de l'aide ?__

### Manipulation de données (intermédiaire) [manipuler_inter_]

> Une fois les chapitres introductifs à dplyr et data.table (reprenant ce qui a été vu dans *prise en main*), les chapitres suivant de cette section présenteront à la fois comment faire avec R Base, dplyr et data.table, successivement.

- __Introduction à dplyr__
- __Introduction à data.table__
- __Doublons et valeurs uniques__
- __Tris__
    - Extrait du chapitre actuel _Présentation et Installation_
    - R Base + dplyr + data.table
- __Sous-populations__
    - Extrait du chapitre actuel _Présentation et Installation_
    - R Base + dplyr + data.table
- __Fusion de tables__
    - Extrait du chapitre actuel _Présentation et Installation_
    - R Base + dplyr + data.table
- __Gestion des dates__
    - R Base et lubridate
    - les différents formats de dates
    - intervalles, périodes, durées
    - calculs sur les dates

### Manipulations de données (avancé) [manipuler_avance_]

- __Aggrégation__
    - summarise, by...
    - min, max, mean, first, last...
- __Fonctions à fenêtre__
    - lead, lag
    - ranking
    - cumulative functions
    - rolling functions (RcppRoll) 
- __Remodeler ses données__
    - tidy data
    - reshape2, tidyr
- __Manipuler du texte__
    - stringin stringr
    - readxml?
- __Bases de données SQL__
- __Collecter des données sur le web__
  - scraping HTML/XML avec XPath : rvest (XML en backend)
  - fichiers JSON


## Analyser [analyser_] 

### Statistiques introductives [analyser_intro_]

> On utilisera à la fois des données de types micro (e.g. hdv2009) et macro (e.g. rp99), en précisant à chaque fois que c'est nécessaires les différences entre facteurs et données labellisées.
>
> On ne présentera pas ici les avantages d'utiliser dplyr ou data.table. Normalement, toutes les fonctions présentées seront compatibles à la fois avec les data.frame, les tbl_df et les data.table. Si certaines fonctions de R base n'était pas compatible, il faudra faire un encadré.
>
>Ne rien inclure qui suppose une connaissance des distributions théoriques, laisser ça pour les deux premiers chapitres de stats. intermédiaires.


- __Statistiques univariées__
  - auteur(s) : fb, jl
  - données : questionr::hdv2003 (individus)
  - classe : data.frame
  - contenu : distributions (histogrammes, proportions), one-tailed tests
- __Graphiques univariés__ (avec R base)
  - auteur(s) : fb, jl
  - données : questionr::rp99 (communes)
  - classe : data.frame
  - contenu : distributions (kernel density, ecdf), export via R et via RStudio
- __Statistiques bivariées__
  - auteur(s) : fb, jl
  - données : questionr::hdv2003
  - classe : data.frame
  - contenu : corrélation, tableaux croisés
- __Graphiques bivariés__ (avec R base + ggplot2) : [discussion](https://github.com/larmarange/analyse-R/issues/13)
  - auteur(s) : fb
  - données : debt (pays-années)
  - classe : data_frame (mais en fait pas nécessaire)
  - contenu : démo de ggplot2 avec geom_point, geom_line, geom_smooth, aes, scale, facet
- __Graphiques de données libellées__ (avec ggplot2)
  - auteur(s) : 
  - données : 
  - classe : 
  - contenu : graphiques de mesures nominales/ordinales
- __Données pondérées__ (avec survey) ([discussion](https://github.com/larmarange/analyse-R/issues/46))
  - auteur(s) : jl
  - données : questionr::hdv2003
  - classe : survey
  - contenu : attention, ne pas présenter ici les plans d'échantillonnage complexe
- __Graphiques d'objets pondérés__ (avec survey + ggplot2)
  - auteur(s) : 
  - données : 
  - classe : 
  - contenu : geom_pointrange

### Statistiques intermédiaires [analyser_inter_]

> Utiliser broom et survey partout où c'est possible. 

- __Comparaison de moyennes__
  - auteur(s) : 
  - données : 
  - classe : 
  - contenu : tests paramétriques
- __Comparaison de proportions__
  - auteur(s) : 
  - données : 
  - classe : 
  - contenu : tests non paramétriques (khi-deux, odds ratios)
- __Régression linéaire__ (avec lm + broom)
  - auteur(s) : 
  - données : 
  - classe : lm, survey
  - contenu : régressions simples et multiples, lm + broom, diagnostics
- __Régression logistique__
  - auteur(s) : 
  - données : 
  - classe : glm, survey
  - contenu : glm + broom, puis svyglm
- __Analyse en composante prinicipale (ACP)__
  - auteur(s) : 
  - données : 
  - classe : ade4 et FactoMineR
  - contenu : analyse de correspondances, composantes principales
- __Analyse des correspondances multiples (ACM)__
  - auteur(s) : 
  - données : 
  - classe : ade4 et FactoMineR
  - contenu : variables supplémentaires
- __Classification ascendante hiérarchique (CAH)__
  - auteur(s) : jl
  - données : hdv2003
  - classe : hclust, agnes, cluster, ade4 et FactoMineR
  - contenu : variables supplémentaires


### Statistiques avancées [analyser_avance_]

- __Modèles linéaires à effets mixtes__
    - lmer
- __Modèles GEE__
    - [discussion](https://github.com/larmarange/analyse-R/issues/30)
- __Analyse de survie__
    - survival
    - kaplan meier, cox
- __Analyse de séquences__
    - TraMineR
- __Séries temporelles__
    - [discussion](https://github.com/larmarange/analyse-R/issues/39)
- __Analyse de réseaux__
    - [discussion](https://github.com/larmarange/analyse-R/issues/18)
    - à découper en plusieurs chapitres ? création d'un objets réseau / visualiation / mesures, indicateurs / modélisation
- __Analyse spatiale__
    - contenu encore un peu flou
    - autocorréalation spatiale
    - interpolation spatiale par exemple

## Approfondir [approfondir_]

### Programmation [approfondir_code_] 

- __Formules (la notation "équation")__
- __Structures conditionnelles__
    - conditions : if/else
    - boucles : for/while
    - messages : print, cat
    - contrôle : stopifnot, message/warning/error
- __Expressions régulières__
    - grepl, gsub, str_count, str_match, str_extract, str_extract_al
- __Écrire ses propres fonctions__
- __Shiny et les interfaces interactives__
    - ex. l'appli "Prénoms" de Baptiste Coulmont ?
- __RStudio et Git__
    - GitHub et GitLab (le second offrant gratuitement des rep privés)
- __Développer un package__
    - présentation de base avec roxygen et dvpt sous RStudio
    - renvoyer vers d'autres ressources pour aller plus loin

### Graphiques [approfondir_graph_]

- __ggplot2 et la grammaire des graphiques__
    - [discussion](https://github.com/larmarange/analyse-R/issues/13)
    - présentation des différents éléments d'un graphique
    - les esthétiques
    - les géométries
    - les coordonnées
    - les échelles
    - les facettes
    - la légende
- __Étendre ggplot2__
    - ggfortigy
    - ggally
    - ggdendro
    - ggtern
- __lattice : graphiques et formules__
- __Diagrammes__
    - [discussion](https://github.com/larmarange/analyse-R/issues/16)
    - diagramme, graphviz, diagrammeR
- __Représenter des flux__
    - [discussion](https://github.com/larmarange/analyse-R/issues/32)
    - diagrammes de Sankey riverplot, rchart, d3js
    - visualisation circulaire avec circlize et arcdiagram
- __Réseaux dynamiques__
    - avec Gephi + Sigma.js
    - avec R + .gif (animation)
    - avec d3 ou ndtv
    - voir comment articuler avec les chapitres d'analyse (qui peuvent contenir les graphs non dynamiques)
- __ggvis et les graphiques interactifs__
- __htmlwidjets et la puissance de javascript__
- __Cartes__
    - [discussion](https://github.com/larmarange/analyse-R/issues/14)
    - à découper en plusieurs chapitres
    - à articuler avec analyse spatiale

### Divers [approfondir_divers_]

Cela peut être des astuces ou des exemples de code.

- __Calculer un âge sous R__



# Ancienne proposition

1. __Prise en main__ : tout ce qu'il faut pour installer R et charger des données
2. __Analyse__ : trois parties
  - introductives (non modélisée, avec une partie stat. et une partie viz. à chaque fois)
  - intermédiaires (modélisée)
  - avancée (hyper-modélisée)
3. __Extras__ : astuces, syntaxes, graphiques, interactif, etc.

## Prise en main : 

- Installation
- …
- Où trouver de l'aide

> À la fin de de cette section, le lecteur sait :  
> - installer R  
> - y importer des données  
> - les reformater a minima avant analyse  
> - chercher de l'aide

## Analyse 

### Partie 1. Statistiques introductives

> _Principes_ (à discuter) :  
> P1. mix de données micro et macro, principalement non libellées et non pondérées (sauf sur la fin)  
> P2. utiliser la classe data_frame pour rentabiliser l'apprentissage de dplyr ? quel bénéfice réel à ce stade ? [Discussion](https://github.com/larmarange/analyse-R/issues/24) 
> P3. ne rien inclure qui suppose une connaissance des distributions théoriques, laisser ça pour les deux premiers chapitres de stats. intermédiaires

- __Statistiques univariées__
  - auteur(s) : fb, jl
  - données : questionr::hdv2003 (individus)
  - classe : data.frame
  - contenu : distributions (histogrammes, proportions), one-tailed tests
- __Graphiques univariés__ (avec R base)
  - auteur(s) : fb, jl
  - données : questionr::rp99 (communes)
  - classe : data.frame
  - contenu : distributions (kernel density, ecdf), export via R et via RStudio
- __Statistiques bivariées__
  - auteur(s) : fb, jl
  - données : questionr::hdv2003
  - classe : data.frame
  - contenu : corrélation, tableaux croisés
- __Graphiques bivariés__ (avec R base + ggplot2) : [discussion](https://github.com/larmarange/analyse-R/issues/13)
  - auteur(s) : fb
  - données : debt (pays-années)
  - classe : data_frame (mais en fait pas nécessaire)
  - contenu : démo de ggplot2 avec geom_point, geom_line, geom_smooth, aes, scale, facet
- __Graphiques de données libellées__ (avec ggplot2)
  - auteur(s) : 
  - données : 
  - classe : 
  - contenu : graphiques de mesures nominales/ordinales
- __Données pondérées__ (avec survey) ([discussion](https://github.com/larmarange/analyse-R/issues/46))
  - auteur(s) : jl
  - données : questionr::hdv2003
  - classe : survey
  - contenu :
- __Graphiques d'objets pondérés__ (avec survey + ggplot2)
  - auteur(s) : 
  - données : 
  - classe : 
  - contenu : geom_pointrange

### Partie 2. Statistiques intermédiaires

> _Principes_ (à discuter) :  
> P1. faire des "paires" de chapitres  
> P2. utiliser broom et survey partout où c'est possible

- __Comparaisons 1. Moyennes__
  - auteur(s) : 
  - données : 
  - classe : 
  - contenu : tests paramétriques
- __Comparaisons 2. Proportions__
  - auteur(s) : 
  - données : 
  - classe : 
  - contenu : tests non paramétriques (khi-deux, odds ratios)
- __Régression 1. linéaire simple et multiple__ (avec lm + broom)
  - auteur(s) : 
  - données : 
  - classe : lm, survey
  - contenu : lm + broom, diagnostics
- __Régression 2. logistique__ (avec glm + broom, puis svyglm)
  - auteur(s) : 
  - données : 
  - classe : glm, survey
  - contenu : glm + broom, svyglm
- __Clustering 1. CA, PCA__
  - auteur(s) : 
  - données : 
  - classe : 
  - contenu : analyse de correspondances, composantes principales
- __Clustering 2. MCA__
  - auteur(s) : 
  - données : 
  - classe : 
  - contenu : variables supplémentaires

### Partie 3. Statistiques avancées

- modèles mixtes : lmer
- modèles GEE : [discussion](https://github.com/larmarange/analyse-R/issues/30)
- survie
- séquences
- séries temporelles : [discussion](https://github.com/larmarange/analyse-R/issues/39)

2 chapitres __cartographie__ : [discussion](https://github.com/larmarange/analyse-R/issues/14)

- carto simple
- carto/modèles (carto/réseaux ?)

2 chapitres __réseaux__ :

- réseaux statiques (one-mode et two-mode)
- réseaux/modèles
- réseaux dynamiques : cf. extras

# Extras

### Astuces

- calcul de l'âge
- conversion de dates : [discussion](https://github.com/larmarange/analyse-R/issues/25)

### Syntaxe

- __programmation de base__/control flow : [discussion](https://github.com/larmarange/analyse-R/issues/33)
  - conditions : if/else
  - boucles : for/while
  - messages : print, cat
  - contrôle : stopifnot, message/warning/error
- __notation “équation”__
  - y ~ x
  - y ~ x + z
  - y ~ 1 | z
- __transposition lignes/colonnes__
  - avec `reshape2` (à privilégier, inclus dans ggplot2, facile d'emploi)
  - avec `tidyr` (plus rapide, plus avancé)
- __expressions régulières__ : [discussion](https://github.com/larmarange/analyse-R/issues/37)
  - grepl
  - gsub
  - str_count, str_match
  - str_extract, str_extract_all
- __récupération de données Web__ : [discussion](https://github.com/larmarange/analyse-R/issues/38)
  - scraping HTML/XML avec XPath : rvest (XML en backend)
  - fichiers JSON
- __data.table__ : [discussion](https://github.com/larmarange/analyse-R/issues/6)

### Graphiques

- __diagrammes__ : [discussion](https://github.com/larmarange/analyse-R/issues/16)
- __extensions ggplot2__
  - `ggfortify`
  - `GGally`
- __réseaux dynamiques__
  - avec Gephi + Sigma.js
  - avec R + .gif (animation)
  - avec d3 ou ndtv
- __graphiques interactifs__
  - ggvis
- __interfaces interactives__
  - Shiny : ex. l'appli "Prénoms" de Baptiste Coulmont ?