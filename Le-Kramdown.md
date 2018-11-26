Le contenu est dans Siteleaf est écrit dans un langage d'édition: le Markdown. Le site de la DINSIC utilise une variation du Markdown appellé Kramdown C'est donc ce language que vous utiliserez pour éditer vos pages dans siteleaf. Cela étant dit le Kramdown comprend le html.

Le language html ne doit pas être utilisé sauf si ce dont nous avons besoin n'est pas possible autrement.

[La documentation complète du Kramdown est disponiple ici](https://kramdown.gettalong.org/syntax.html)

Néanmoins, pour faciliter la prise en main, rappelons ici les principes de base.

## Les paragraphes
Il suffit d'écrire les lignes à la suite des autres. Pour changer de paragraphe, il suffit de sauter une ligne.

## Les titre

Les titres sont précédé d'un #:

    # Titre de niveau 1
    ## Titre de niveau 2
    ### Titre de niveau 3
    #### Titre de niveau 4

Le titre de niveau 1 ne doit jamais être utilisé car c'est le titre de la page/documents

## Les listes

Pour faire une liste on fait:

    * Rouge
    * Bleu
      * Vert
Cela donne:
* Rouge
* Bleu
  * Vert

Cela marche aussi avec les chiffres

      1. Un
      2. Deux
        3. Deux Un
      4. Trois

  1. Un
  2. Deux
    3. Deux Un
  4. Trois

## Les lignes horizontal

Pour créer un séparateur:
      ***
***

## Les liens
Pour les liens on procède comme cela:

    [Le texte à afficher](http://example.com/)
Qui donne le résultat suivant
[Le texte à afficher](http://example.com/)

## Les images

### image simple
Les images fonctionnent comme les liens à la différence que l'on ajoute devant un point d'exclamation.

    ![Texte alternatif](Lien vers l'image)

L'image aura été téléchargé dans le site par avance

### image lien redimensionné

    [![Texte alternatif](Lien vers l'image){: width="100px" height="100px" }](http://example.com/)

## Les emphases
Pour mettre le texte en avant, on peut l'entourer de 1 ou deux *

    *italique*
    **gras**
donne:

*italique*

**gras**

## Les styles du site

[Ils sont disponible ici](Les-styles-du-site)
