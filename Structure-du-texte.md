1. __Prise en main__ : tout ce qu'il faut pour installer R, importer des données, les reformater avant analyse, et savoir trouver de l'aide : la base pour être capable de faire n'importe quoi sur un dataset par la suite
2. __Analyse__ : deux parties, non modélisée (univariée, bivariée, avec une partie statistique et une partie visualisation à chaque fois) et modélisée
3. __Avancé__ : tout le reste, avec des astuces, des cas d'étude

## Prise en main

- Installation
- …
- Où trouver de l'aide

## Analyse 

### Partie 1. Statistiques introductives

> _Principes_ : données micro et macro ; non pondérées, puis pondérées ; utilisant la classe data_frame pour rentabiliser l'apprentissage de dplyr ; __suggestion__ : ne rien inclure qui suppose une connaissance des distributions théoriques (donc pas de t-test, pas de test du khi-deux), et garder tout ça pour deux chapitres "tests paramétriques" et "tests non paramétriques"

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
  - classe : data_frame
  - contenu : démo de ggplot2 avec geom_point, geom_line, geom_smooth, aes, scale, facet
- __Données pondérées__ (avec survey)
  - auteur(s) : jl
  - données : questionr::hdv2003
  - classe : survey
  - contenu :
- __Graphiques d'objets pondérés__ (avec survey + ggplot2)
  - auteur(s) : 
  - données : 
  - classe : 
  - contenu :

### Partie 2. Statistiques intermédiaires

- __Régression 1. linéaire simple et multiple__ (avec lm + broom)
- __Régression 2. logistique__ (avec glm + broom, puis svyglm)
- __Clustering 1. CA, PCA__
- __Clustering 2. MCA__

### Partie 3. Statistiques avancées

- modèles mixtes : lmer
- modèles GEE : [discussion](https://github.com/larmarange/analyse-R/issues/30)
- survie
- séquences
- séries temporelles : [discussion](https://github.com/larmarange/analyse-R/issues/39)
- 2 chapitres : carto + carto/modèles ou alors carto/réseaux ? [discussion](https://github.com/larmarange/analyse-R/issues/14)
- 2 chapitres : réseaux + réseaux dynamiques ou alors réseaux/carto ?

# Extras

### Astuces

- calcul de l'âge
- conversion de dates : [discussion](https://github.com/larmarange/analyse-R/issues/25)

### Syntaxe

- programmation de base/control flow : if/else, for/while, stopifnot/message/warning/error… : [discussion](https://github.com/larmarange/analyse-R/issues/33)
- notation “équation”
- utiliser `reshape2` et `tidyr`
- expressions régulières : [discussion](https://github.com/larmarange/analyse-R/issues/37)
- récupération de données Web (i.e. scraping HTML/XML avec XPath + fichiers JSON) : [discussion](https://github.com/larmarange/analyse-R/issues/38)
- data.table : [discussion](https://github.com/larmarange/analyse-R/issues/6)

### Graphiques

- diagrammes : [discussion](https://github.com/larmarange/analyse-R/issues/16)
- exemples d'extensions `ggplot2` : `ggfortify` (avec exemples), `GGally`
- graphiques interactifs
- Shiny : ex. l'appli "Prénoms" de Baptiste Coulmont ?