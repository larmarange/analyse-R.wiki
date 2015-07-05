## Structure générale ([discussion](https://github.com/larmarange/analyse-R/issues/45))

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
- __Données libellées__ (importées via haven)
  - auteur(s) : 
  - données : 
  - classe : 
  - contenu : exemples de factor, relevel, etc.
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