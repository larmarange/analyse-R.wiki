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

- _Présentation et Philosophie_
    - Extrait du chapitre actuel _Présentation et Installation_
- _Installation de R et Rstudio_
    - Extrait du chapitre actuel _Présentation et Installation_
- _Extensions_
    - Extrait du chapitre actuel _Présentation et Installation_
- _Premier contact_
- _Premier travail avec les données_
- _Organiser ses fichiers_
- _Import/Export de données_
- _Variables_
    - Extrait du chapitre actuel _Manipulation de données_
    - Introduction des facteurs, puis des données labellisées (différences de structures)
- _Indexation_
    - Extrait du chapitre actuel _Présentation et Installation_
    - Indexation directe, par nom, par condition
    - R Base only
- _Recodages de variables_
    - Extrait du chapitre actuel _Présentation et Installation_
    - R Base only + interfaces interactives de questionr
- _Exporter des graphiques_
- _Où trouver de l'aide ?_

### Manipulation de données (intermédiaire) [manipuler_inter_]

Une fois les chapitres introductifs à dplyr et data.table (reprenant ce qui a été vu dans *prise en main*), les chapitres suivant de cette section présenteront à la fois 

- _Introduction à dplyr_
- _Introduction à data.table_
- _Doublons et valeurs uniques_
- _Tris_
    - Extrait du chapitre actuel _Présentation et Installation_
    - R Base + dplyr + data.table
- _Sous-populations_
    - Extrait du chapitre actuel _Présentation et Installation_
    - R Base + dplyr + data.table
- _Fusion de tables_
    - Extrait du chapitre actuel _Présentation et Installation_
    - R Base + dplyr + data.table
- _Gestion des dates_
    - R Base et lubridate
    - les différents formats de dates
    - intervalles, périodes, durées
    - calculs sur les dates

### Manipulations de données (avancé) [manipuler_avance_]

- _Aggrégation_
    - summarise, by...
    - min, max, mean, first, last...
- _Fonctions à fenêtre_
    - lead, lag
    - ranking
    - cumulative functions
    - rolling functions (RcppRoll) 
- _Remodeler ses données_
    - tidy data
    - reshape2, tidyr
- _Manipuler du texte_
    - stringin stringr
    - readxml?
- _Bases de données SQL_
- _Collecter des données sur le web_
  - scraping HTML/XML avec XPath : rvest (XML en backend)
  - fichiers JSON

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