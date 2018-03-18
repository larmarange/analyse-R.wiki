> À discuter dans [ce fil](https://github.com/larmarange/analyse-R/issues/41).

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

## Code

Pour tout ce qui concerne le style du code R, on peut se fixer comme objectif de suivre le guide de Hadley Wickham : http://adv-r.had.co.nz/Style.html

## Titres

A l'intérieur d'un chapitre, on utilisera des titres de niveau 2 ou inférieur,
le niveau `h1` étant réservé pour le titre de chapitre.

Ne pas inclure de numérotation, et n'utiliser que du texte simple (pas de markup pour les fonctions, packages, etc.), pour ne pas interférer avec la table des matières.

## Typographie

La fonction 'smart punctuation' est limitée pour le français : il importera donc d'insérer en caractères UTF-8 les __guillemets français__ ainsi que les __espaces insécables__ avant les ponctuations.

## Noms de logiciels

Le nom sera indiqué en **gras**.

Exemple :

    **Word** a planté

# Mots étrangers

Le mot sera indiqué en _italique_.

Exemple :

    un mot en _English_

## Packages R

Le nom sera indiqué en gras, dans une balise strong avec une classe CSS égale à `"package"` ou `"pkg"`.

Exemples :

    <strong class="pkg">questionr</strong>

## Fonctions R

Le nom sera indiqué dans une balise `<code>` ou l'équivalent Markdown (_backticks_).

Le package dont est issu cette fonction sera précisé dans un attribut "data-pkg". Exemples :  

    `freq`{data-pkg="questionr"}

Un lien vers la page de documentation sur rdocumentation.org sera généré automatiquement, dans le cas
présent vers http://www.rdocumentation.org/packages/questionr/functions/freq

Le cas échéant (pour une méthode par exemple ou si plusieurs fonctions sont dcoumentées sur une même page), 
on précisera dans un attribut "data-rdoc" le nom utilisé sur http://www.rdocumentation.org 
(après `/functions/` dans l'URL de la page de doc).

Ainsi pour la méthode `kde` des objets **prevR**, documentée sur http://www.rdocumentation.org/packages/prevR/functions/kde-prevR-method on fera :
    
    méthode `kde`{data-pkg="prevR" data-rdoc="kde-prevR-method"}

Pour la fonction `tail` de l'extension **utils** qui est documentée sur la même page que `head` :

    la fonction `tail`{data-pkg="utils" data-rdoc="head"}

## Objets, variables, arguments

Balise `<code>` ou équivalent Markdown (_backticks_).

Exemples :  

    l'argument `showWarnings` permet de ...

    l'objet `hdv2003` contient ...

    la variable <var>diplome</var> mesure...

## Valeurs manquantes

    `NA`

## Autres balises HTML

Une saisie clavier sera mentionnée avec `<kbd>` :

    Appuyez sur <kbd>CTRL</kbd> et <kbd>Enter</kbd>

Le titre d'un ouvrage / document avec `<cite>` :

    Voir <cite>Introduction à R</cite> de Julien

Une courte citation dans le texte avec `<q>`.

Une longue citation avec `<blockquote>` ou les chevrons markdown. On précisera la source dans `<footer>` :

    > L'âge est une des caractéristiques fondamentales de la structure des populations.
    > On l'exprime généralement en années, ou en années et mois, voire en mois et jours.
    >
    > <footer>Source : [<cite>Demopædia</cite> (322)](http://fr-ii.demopaedia.org/wiki/32#322)</footer>

## Encadrés

Les encadrés sont précisés avec une balise `<div>` et la classe CSS appropriée. Les différentes classes disponibles sont :

- note (bleu)
- important (rouge)

## Figures

Elles doivent être présentées au sein de balises `<figure>`.

Le titre de la figure est précisé avec une balise `<figcaption>` situé sous la figure.

La numérotation est automatique.

## Concepts

Sont indiqués avec `<dfn>` ... `</dfn>`. Permettent de produire un index des concepts.

On peut contrôler l'entrée d'index avec

    <dfn data-index="package">packages</dfn>

Pour saisir une entrée secondaire, on utilisera un <em> vide

    <dfn data-index="entrée secondaire"></dfn>

On utilisera `<dfn lang="en">`... `</dfn>` pour spécifier une entrée en anglais.