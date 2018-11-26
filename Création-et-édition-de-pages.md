## Le lien vers la page (permalink)

* Si c'est une page qui n'a pas de section particulière comme la page contact ou mentions légales le permalink doit être de la forme suivante (ne pas oublier le '/' à la fin) : 
  > site-dinsic.siteleaf.net/nom-de-la-page/

  et non comme ceci :

  > site-dinsic.siteleaf.net/nom-de-ma-page.html

* si la page elle est dans la catégorie publication le permalink doit être : 

  > site-dinsic.siteleaf.net/publication/nom-de-la-page/


## Le contenu principal

Le contenu principal est un espace d'édition libre avec un language: [le kramdown](Le-Kramdown). C'est à cet endroit que se trouve le contenu principal de la page ou du document.


## Les metadata

Les metadata sont une liste de champs configurable perméttant de personnaliser une page, par exemple en choisissant l'image mise en avant et son texte alternatif. Ils sont **lié** avec la brique de mise en page. Pour en rajouter, l'intervention d'un développeur est nécessaire.
[La documentation officiel pour les metadata](https://learn.siteleaf.com/content/metadata/)

### Principaux

* `chapeau-text` : texte chapeau
* `une` :  
  * `image` : image de la page
  * `alternative-textuel` : balise 'alt'
* `file` : fichier joint (pdf etc...)
* `filename` : nom du fichier joint
* `une-ou-diaporama` :  
  * `image` : image de l'actu
    
    `legende` : apparait juste en dessous de l'image

    `alternative-textuelle` : balise 'alt'

### layouts spécifiques 

#### liste-detaillee

* `list-items`
  * `order : 1`

    `title`

    `content-text`
  * `order : 2`

    `title` 

    `content-text`

#### actualites

* `is_une` : true/false détermine si l'actualité apparait sur la page d'accueil
* `auteur` : auteur de l'actu

#### evenement

* `event_start_date` : Date de début de l'évenement. Si l'evénement n'a qu'une date, seul ce champ date doit être rempli
* `event_end_date` : Remplir uniquement si l'évenement est sur plusieurs jours
* `lieu` : Nom du lieu
* `adresse`: Adresse complète, numéro, rue, code postal et ville (utlilisé pour la géolocalisation)
* `afficher_la_carte` : true/false Afficher ou non la carte du lieu
* `acces`
  * `type` : 'Métro'
    
    `lignes` : 
      * `nom` : 'ligne 6'
      * `nom` : 'ligne 1'  
  * `type` : 'RER'
    
    `lignes` : 
      * `nom` : 'ligne A'
* `champs_informations`
  * `intitule` : 'Modalités'

    `contenu` : 'Inscription'

    `lien` : (optionnel)
  * `intitule` 

    `contenu` 

    `lien`
* `auteur` 

#### communique

* `contact-presse`
  * `name` 
 
    `tel` 
      * `0101010101`
    
        `0606060606`

    `email`


## Les options

Les options sont situé à droite de l'écran. Elles permettent de choisir la catégorie et les tags à appliqué aux contenus. C'est aussi à cet endroit que l'on choisit la date de publication du document.