# Espacements

Les exemples peuvent être copiés dans ce document HTML complet :

```html
<!doctype html>
<html lang="fr">
  <head>
    <meta charset="utf-8" />
    <title>Espacements CSS</title>
  </head>
  <body>
    <!-- Copiez ici le style et le contenu de l'exemple. -->
  </body>
</html>
```

## ■ `margin` et `padding`

La propriété `margin` / `padding` raccourcie applique les propriétés dans un ordre particulier : haut, droite, bas et gauche.
Vous pouvez vous en souvenir sans difficulté : **TRouBLe** (Top Right Bottom et Left).

`margin`et `padding` peuvent être définie avec une longueur, un pourcentage ou une valeur `auto`.
Si vous utilisez un pourcentage, la valeur sera calculée en **fonction de la largeur du bloc conteneur de votre élément**.

> **💡 Nous utiliserons uniquement les unités `em` ou `rem`.**

```html
<style>
  .container1 {
    box-sizing: content-box;
    width: 250px;
    background: #3740ff11;
    border: 1px solid blue;
  }

  .my-element1 {
    padding: 1em;
    margin: 20%;
    font-family: sans-serif;
    font-weight: bold;
    border: 1px solid blue;
    background: white;
  }
</style>

<div class="container1">
  <div class="my-element1">
    J'ai une marge margin de 20% de 250px soit 50px.
  </div>
</div>
```

**Résultat attendu :** les quatre valeurs d'une marge ou d'un padding suivent
l'ordre haut, droite, bas, gauche. Dans l'exemple, `margin: 20%` vaut 50 pixels
sur chaque côté, car le conteneur mesure 250 pixels de large.

### Exercice

Remplacez `margin: 20%` par `margin: 10px 20px`. Indiquez la valeur de chaque
côté, puis expliquez pourquoi le pourcentage est calculé à partir de la largeur
du conteneur, y compris pour les marges verticales.

## ■ Fusion des marges

La **fusion des marges** est une des particularités du modèle de boîte qui concerne les marges externes verticales (margin-top et margin-bottom) des éléments de rendu CSS bloc positionnés dans le flux. Lorsque deux ou plusieurs éléments adjacents, qu’ils soient frères ou imbriqués (parent-enfant), leurs **marges verticales** se combinent pour n’en former qu’une : la plus grande des deux.

```html
<style>
  .p1 {
    margin-bottom: 20px;
    font-family: sans-serif;
    border: 1px solid blue;
    background: #fff;
  }

  .p2 {
    margin-top: 30px; /*La marge haute du second paragraphe*/
    font-family: sans-serif;
    border: 1px solid blue;
    background: #fff;
  }
</style>

<p class="p1">La marge inférieure de ce paragraphe fusionne...</p>
<p class="p2">... avec la marge supérieure de celui-ci.</p>
```

```html
<style>
  .div-parent {
    background-color: yellow;
  }

  .p-enfant {
    margin-top: 30px;
    background-color: green;
  }
</style>
<div class="div-parent">
  <p class="p-enfant">la marge haute va se répercuter sur le parent</p>
</div>
```

**Remarque** : Dans certains cas ce phénomène de fusion ne s’applique pas entre le parent et son enfant:
appliquer un `padding` ou un border au parent, utiliser un contexte de formatage `overflow`, positionner les éléments en `absolute` ou `float`.

**Résultat attendu :** les marges verticales adjacentes de 20 et 30 pixels se
fusionnent généralement en une seule marge de 30 pixels. La fusion ne concerne
pas les marges horizontales et ne s'applique pas dans un conteneur flex ou grid.

### Exercice

Ajoutez `padding-top: 1px` au parent, puis retirez-le. Prédisez l'effet sur la
marge du paragraphe et expliquez pourquoi le padding empêche la fusion parent-
enfant.
