# Ajout de vidéos externes

## Iframe responsive

    <div class="conteneur-iframe seize-neuvieme">
    <iframe> sans les propriétés width et height déterminées par le conteneur parent... </iframe>
    </div>

Ajouter la classe `seize-neuvieme` pour les vidéos en 16:9 et `quatre-tiers` pour les vidéos en 4:3

## Iframe et gestion des cookies

Pour que la vidéo soit affichée en fonction de l’acceptation ou non des cookies par l’utilisateur on doit remplacer l'iframe par le code suivant en remplaçant l’ID de la vidéo :

**Pour les vidéos Dailymotion**

    <div class="conteneur-iframe seize-neuvieme">
    <div class="dailymotion_player" width="100%" height="100%" videoID="ID_DE_LA_VIDEO" theme="light" rel="0" controls="1" showinfo="1" autoplay="0"></div>
    </div>

**Pour les vidéos Youtube**

    <div class="conteneur-iframe seize-neuvieme">
    <div class="youtube_player" width="100%" height="100%" videoID="ID_DE_LA_VIDEO" theme="light" rel="0" controls="1" showinfo="1" autoplay="0"></div>
    </div>