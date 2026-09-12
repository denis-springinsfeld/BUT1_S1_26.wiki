# Élément flottant

Pour tester les exemples, utilisez un document HTML complet :

```html
<!doctype html>
<html lang="fr">
  <head>
    <meta charset="utf-8" />
    <title>Éléments flottants</title>
  </head>
  <body>
    <!-- Copiez ici le style et le contenu de l'exemple. -->
  </body>
</html>
```

> `float: right` ou `left`

Un élément flottant est **ôté du flux** et placé à l’extrême gauche (`float: left`) ou droite (`float: right`) de son conteneur, tout en demeurant sur sa hauteur de ligne initiale dans le flux.
**Cet élément n’est extrait que partiellement du flux courant** : les éléments précédant le bloc flottant ne sont pas affectés. Tous les éléments suivants se réorganisent dans le flux comme dans le cas du positionnement absolu, sauf leur contenu qui, lui, s’écoule autour du flottant en épousant sa forme.

Un élément flottant adopte par défaut la largeur qu’occupe son contenu.

## Propriété `clear`

La propriété clear indique si un élément peut être situé à côté d'éléments flottants qui le précèdent ou s'il doit être déplacé vers le bas pour être en dessous de ces éléments.

Utilisez la propriété `clear` sur le second paragraphe pour modifier le flottement de l'exemple précédant.

## Débordement

Si les deux paragraphes sont flottant, le parent n'occupera physiquement aucune surface à l'écran, ou encore que les objets flottants vont "dépasser" de leur conteneur.

```html
<style>
  .cards1 {
    padding: 0.5em;
    background-color: rgba(194, 221, 214, 0.5);
    color: rgba(0, 0, 0, 0.6);
  }

  .cards__text1 {
    float: left;
    width: 45%;
  }

  .cards__text2 {
    float: right;
    width: 45%;
  }
</style>

<div class="cards1">
  <p class="cards__text1">
    La propriété float indique qu'un élément doit être retiré du flux normal et
  </p>
  <p class="cards__text2">
    La propriété float indique qu'un élément doit être retiré du flux normal
  </p>
</div>
```

**Résultat attendu :** les deux paragraphes flottants se placent de part et
d'autre du conteneur. Sans mécanisme de nettoyage, le parent peut ne pas
englober leur hauteur.

### Exercice

Ajoutez un troisième paragraphe après les deux floats. Prédisez sa position,
puis appliquez `clear: both` et expliquez la différence.

Méthode css pour éviter les débordements :

Clearfix

`	.clear::after{
		content:"\0020";
		clear:both;
		display:block;
		visibility:hidden;
		height:0;
		font-size:0;
	}`

Création d’un nouveau contexte de formatage de bloc avec une valeur de la propriété overflow: auto (ou différente de visible), ou en utilisant une valeur récente de display: flow-root sur le bloc englobant.

```html
<style>
  .cards {
    background-color: rgba(194, 221, 214, 0.5);
    padding: 1em;
    color: rgba(0, 0, 0, 0.6);
    overflow: auto;
    /* display: flow-root; */
  }

  .cards::after {
    /* content:"";
    display: block;
    width:0;
    height:0;
    clear: both; */
  }

  .cards__img {
    float: left;
    margin-right: 1rem;
  }
</style>

<div class="cards">
  <!-- <img src="http://unsplash.it/200/200" alt="" class="cards__img"> -->
  <img src="https://picsum.photos/200/200/?random" alt="" class="cards__img" />
  <p class="cards__text">
    La propriété float indique qu'un élément doit être retiré du flux normal et
    doit être placé sur le côté droit ou sur le côté gauche de son conteneur. Le
    texte et les autres éléments en ligne (inline) entoureront alors l'élément
    flottant.
  </p>
</div>
```

**Résultat attendu :** le texte s'écoule autour de l'image flottante et le
conteneur englobe ses enfants grâce à `overflow: auto` ou `display: flow-root`.

### Exercice

Remplacez `float: left` par `float: right`, puis remplacez `overflow: auto` par
`display: flow-root`. Décrivez les deux changements séparément.
