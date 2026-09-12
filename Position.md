# Positionnement : propriété `position:`

Les exemples peuvent être copiés dans un document complet construit sur ce
modèle :

```html
<!doctype html>
<html lang="fr">
  <head>
    <meta charset="utf-8" />
    <title>Exemple de positionnement</title>
  </head>
  <body>
    <!-- Collez ici le style et le HTML de l'exemple. -->
  </body>
</html>
```

## ■ Positionnement relatif

> `position: relative`

Ce positionnement correspond à un simple décalage.

Un élément **positionné relativement** se place par rapport à sa position classique dans le flux, puis est éventuellement décalé si au moins une des propriétés `top`, `right`, `bottom` ou `left` est renseigné. Ces propriétés ne servent pas à indiquer un emplacement, mais un **décalage par rapport à la position initiale**.

Un **élément relatif demeure dans le flux** et continue à interagir avec les autres éléments voisins. L’espace laissé par un élément décalé en relatif ne peut pas être occupé par d’autres éléments, car il est toujours censé l’occuper.

Un élément positionné relativement est dit **positionné**, il devient **référent dans le flux**, même si aucune propriété `top`, `left`, `bottom` ou `right` ne lui sont appliquées.

```html
<style>
  .p1,
  .p2 {
    padding: 1em;
    margin: 1em 0;
    font-family: sans-serif;
    border: 1px solid blue;
    background: #fff;
  }

  .p2 {
    position: relative;
    top: 50px;
    left: 50px;
    background: #ff000011;
  }
</style>

<p class="p1">Boîte dans le flux</p>
<p class="p2">Boîte positionnée en relatif</p>
<p class="p1">Boîte dans le flux</p>
```

**Résultat attendu :** la deuxième boîte est décalée de 50 pixels vers le bas
et vers la droite, mais son espace d'origine reste réservé dans le flux.

### Exercice

Prédisez la position des trois paragraphes. Remplacez `top: 50px` par
`bottom: 20px`, puis expliquez pourquoi la boîte se déplace sans que les deux
autres paragraphes changent de place.

## ■ Positionnement absolu - Sortir du flux

> `position : absolute`

L’élément est retiré du flux :

- il se retrouve sur un plan, placé au-dessus du niveau du flux, tel un calque.
- les éléments restants se réorganisent entre eux, dans le flux, sans tenir compte de l’élément positionné en absolu hors du plan d’affichage.

On dit des éléments héritant de la propriété `position` qu’ils sont **positionnés**.
Aux éléments positionnés peuvent s‘appliquer les quatre propriétés `top`, `right`, `bottom` et `left`.
Ou la propriété `inset` propriété raccourcie qui permet de définir les quatre propriétés `top`, `right`, `bottom` et `left` en une seule fois.

```html
<style>
  .container {
    position: relative;
    height: 300px;
    margin: 4em;
    border: solid 1px blue;
    overflow: auto;
  }

  .abs1,
  .abs2 {
    position: absolute;
    margin: 0;
    padding: 1em;
    font-family: sans-serif;
    border: 1px solid blue;
    background: #fff;
  }

  .abs1 {
    top: 0;
    left: 0;
  }

  .abs2 {
    bottom: 0;
    left: 0;
    background: #ff000011;
  }
</style>

<div class="container">
  <p class="abs1">Boîte 1 en absolu</p>
  <p class="abs2">Boîte 2 en absolu</p>
</div>
<p class="abs1">Boîte1 en absolu</p>
```

**Résultat attendu :** les deux boîtes du conteneur se placent dans ses coins
supérieur gauche et inférieur gauche. Le dernier paragraphe se référence à la
zone de mise en page initiale, car il n'a pas d'ancêtre positionné.

### Exercice

Prédisez la position du dernier paragraphe. Placez-le dans un conteneur avec
`position: relative`, puis expliquez ce qui change lorsque vous appliquez
`top: 20px` à ce paragraphe.

Dans chacun des cas quel est l’élément référent ?

### Remarque :

**Un élément positionné en absolu se place généralement par rapport au bloc
conteneur établi par son premier ancêtre pertinent**, souvent un ancêtre dont
la propriété `position` vaut `relative`, `absolute` ou `fixed`. Si aucun ancêtre
ne fournit ce bloc conteneur, la référence est la zone de mise en page initiale.

Il devient aisé d'indiquer une **référence** à un bloc absolu : on applique
souvent `position: relative` à l'élément conteneur, sans le retirer du flux.

### Mode de rendu particulier

Le positionnement `absolu` ne répond pas seulement à un mode de placement caractéristique, mais se double également de certaines spécificités de rendu :

- **Sa boîte devient dimensionnable**, quel que soit son type de rendu initial. Cela signifie qu'un élément qui était `inline` dans le flux peut bénéficier des propriétés `width`, `height`, `min-width` et `max-width`.

- Si aucune largeur n'est imposée, sa largeur est déterminée par les propriétés de positionnement et par son contenu ; elle n'est donc pas toujours égale à la largeur du référent.

- Les marges externes des éléments positionnés en absolu ou de leurs enfants **ne sont pas sujettes au phénomène de fusion des marges** évoqué précédemment.

## ■ Positionnement fixé

> `position : fixed`

Un élément est fixé lorsqu’il bénéficie de la déclaration `position: fixed`.

Puisqu’on lui applique une propriété position, l’élément est dit «positionné» ( il sert donc de référent aux éléments positionnés en absolu).

- Un bloc fixé **sort du flux** et se place sur un autre plan, laissant les éléments en flux se réorganiser entre eux.

- La boîte d’un élément fixé devient **dimensionnable**.
- Un élément fixé demeure ancré à l’écran même lorsque l’utilisateur fait défiler le contenu à l’aide des ascenseurs (scrollbar).
- L’élément fixé est toujours positionné par rapport à la partie visible de la fenêtre du navigateur.

```html
<style>
  .fixed {
    position: fixed;
    top: 0;
    margin: 0;
    padding: 1em;
    font-family: sans-serif;
    border: 1px solid blue;
    background: #fff;
  }
</style>

<div class="container">
  <p class="fixed">Boîte en fixed</p>
</div>
```

**Résultat attendu :** la boîte reste fixée en haut de la fenêtre pendant le
défilement et ne réserve aucune place dans le flux.

### Exercice

Ajoutez `right: 0` et `left: auto`, puis prédisez le nouveau positionnement.
Supprimez ensuite `position: fixed` et expliquez pourquoi la boîte reprend une
place normale dans le document.

## ■ Position sticky (élément positionné en adhérence)

> `position: sticky`

Le positionnement dit « sticky » conserve sa place dans le flux. L'élément se
déplace avec le document jusqu'à atteindre le seuil défini par `top`, `right`,
`bottom` ou `left`. Il reste alors visible dans les limites de son conteneur,
sans devenir un élément `fixed` indépendant.

```html
<style>
  .container2 {
    position: relative;
    height: 500px;
  }
  .boite {
    display: inline-block;
    width: 100px;
    height: 100px;
    margin: 1em;
    padding: 1em;
    font-family: sans-serif;
    border: 1px solid blue;
    background: #fff;
  }

  .sticky {
    position: sticky;
    top: 0;
    background: #ff000011;
  }
</style>

<div class="container">
  <div class="container2">
    <p class="boite">Boîte1</p>
    <p class="boite sticky">Boîte sticky</p>
    <p class="boite">Boîte1</p>
  </div>
</div>
```

**Résultat attendu :** la boîte sticky atteint le haut de la fenêtre pendant le
défilement, puis s'arrête lorsque le conteneur prend fin.

### Exercice

Remplacez `top: 0` par `top: 40px`. Prédisez la nouvelle distance avec le haut
de la fenêtre, puis expliquez pourquoi la boîte quitte la zone visible lorsque
son conteneur se termine.

## Synthèse des modes de positionnement

| Mode       | Dans le flux ? | Référence principale                | Usage courant                                  |
| ---------- | -------------- | ----------------------------------- | ---------------------------------------------- |
| `static`   | Oui            | Flux normal                         | Comportement par défaut                        |
| `relative` | Oui            | Position initiale                   | Décalage léger et conteneur d'un enfant absolu |
| `absolute` | Non            | Bloc conteneur d'un ancêtre         | Badge, icône ou élément superposé              |
| `fixed`    | Non            | Viewport, sauf contexte particulier | Élément toujours visible à l'écran             |
| `sticky`   | Oui            | Flux puis seuil de défilement       | Titre restant visible dans un conteneur        |
| `float`    | Partiellement  | Bord du conteneur                   | Texte autour d'une image                       |

### Exercice de synthèse

Associez chaque besoin au mode le plus adapté : une pastille dans l'angle d'une
carte, un titre qui reste visible dans une longue liste, un bouton toujours
accessible à l'écran et une image autour de laquelle le texte s'écoule.
Justifiez chaque choix en indiquant si l'élément doit conserver sa place dans le
flux.
