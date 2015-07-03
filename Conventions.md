> À discuter. J'ai notamment modifié (raccourci) les balises servant à indexer les fonctions et les packages, et j'ai passé les noms de variables en `code` plutôt qu'en italiques.

> JL: pour la classe package on peut raccourcir en "pkg". Pour les fonctions, il me semble qu'on peut encore gagner une lettre avec `data-pkg`.

- [Code](#code)
- [Titres](#titres)
- [Typographie](#typographie)
- [Noms de logiciels](#nom-de-logiciel)
- [Mots étrangers](#mot-étranger)
- [Packages R](#packages-r)
- [Fonctions R](#fonctions-r)
- [Objets, variables, arguments](#objets-variables-arguments)
- [Valeurs manquantes](#valeurs-manquantes)
- [Encadrés](#encadrés)
- [Figures](#figures)
- [Concepts](#concepts)

# Code

Pour tout ce qui concerne le style du code R, on peut se fixer comme objectif de suivre le guide de Hadley Wickham : http://adv-r.had.co.nz/Style.html

# Titres

A l'intérieur d'un chapitre, on utilisera des titres de niveau 2 ou inférieur,
le niveau `h1` étant réservé pour le titre de chapitre.

Ne pas inclure de numérotation.

# Typographie

La fonction 'smart punctuation' est limitée pour le français : il importera donc d'insérer en caractères UTF-8 les __guillemets français__ ainsi que les __espaces insécables__ avant les ponctuations.

# Noms de logiciels

Le nom sera indiqué en **gras**.

Exemple :

    **Word** a planté

# Mots étrangers

Le mot sera indiqué en _italiques_.

Exemple :

    le _package_

# Packages R

Le nom sera indiqué en gras, dans une balise strong avec une classe CSS égale à `"package"` ou `"pkg"`.

Exemples :

    <strong class="pkg">questionr</strong>

# Fonctions R

Le nom sera indiqué dans une balise `<code>` ou l'équivalent Markdown (_backticks_).

Le package dont est issu cette fonction sera précisé dans un attribut "data-pkg". Le cas échéant (pour une méthode par exemple), on précisera dans un attribut "data-rdoc" le nom utilisé sur http://www.rdocumentation.org

Exemples :  

    _package_ `freq`{data-pkg="questionr"}
    
    méthode `summary`{data-pkg="prevR" data-rdoc="summary-prevR-method"}

    classe `prevR`{data-pkg="prevR" data-rdoc="prevR-class"}

# Objets, variables, arguments

Balise `<code>` ou équivalent Markdown (_backticks_).

Exemples :  

    l'argument `showWarnings` permet de ...

    l'objet `hdv2003` contient ...

    la variable `diplome` mesure...

# Valeurs manquantes

`NA`

# Encadrés

Les encadrés sont précisés avec une balise `<div>` et la classe CSS appropriée. Les différentes classes disponibles sont :

- info
- note
- astuce
- important
- attention

# Figures

Elles doivent être présentées au sein de balises `<figure>`.

Le titre de la figure est précisé avec une balise `<figcaption>` situé sous la figure.

La numérotation est automatique.

# Concepts

Sont indiqués avec `<dfn>` ... `</dfn>`. Permettent de produire un index des concepts.

On peut contrôler l'entrée d'index avec

    <dfn data-index="package">packages</dfn>

Pour saisir une entrée secondaire, on utilisera un <em> vide

    <dfn data-index="entrée secondaire"></dfn>

On utilisera `<dfn lang="en">`... `</dfn>` pour spécifier une entrée en anglais.
