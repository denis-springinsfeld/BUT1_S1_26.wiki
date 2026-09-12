## ■ Propriété `box-sizing`

Les extraits peuvent être testés dans ce document HTML complet :

```html
<!doctype html>
<html lang="fr">
  <head>
    <meta charset="utf-8" />
    <title>Dimensions CSS</title>
    <style>
      /* Copiez ici le CSS de l'exemple. */
    </style>
  </head>
  <body>
    <!-- Copiez ici le HTML de l'exemple. -->
  </body>
</html>
```

```html
<style>
  .monExemple {
    width: 100px;
    padding: 10px;
    margin: 5px;
    border: 1px solid #000;
    background: red;
  }
</style>

<p class="monExemple"></p>
```

Calcul dela largeur de la boîte de paragraphe - surface visuelle par défaut :

    (width: 100px) + 2x(padding: 10px) + 2x(border: 1px) = 100px + 20px +2px = 122px

Vous pouvez vérifiez votre résultat à l’aide de l'inspecteur.

La propriété `box-sizing` peut être utilisée afin d'ajuster ce comportement :

- `content-box `est la valeur par défaut et correspond au comportement par défaut décrit précédemment. Si on définit un élément avec une largeur de 100 pixels, la boîte de contenu de cet élément mesurera 100 pixels de large et la largeur de la bordure et/ou du remplissage sera alors ajoutée pour constituer la largeur finalement affichée.

```html
<style>
  .monExemple2 {
    box-sizing: border-box;
    width: 100px;
    padding: 10px;
    margin: 5px;
    border: 1px solid #000;
    background: red;
  }
</style>
<p class="monExemple2"></p>
```

**Résultat attendu :** avec `content-box`, la largeur totale est de 122 pixels ;
avec `border-box`, la largeur totale reste de 100 pixels, bordure comprise.

### Exercice

Calculez la largeur totale avec 20 pixels de padding et 3 pixels de bordure.
Changez ensuite `box-sizing` et vérifiez le calcul dans l'inspecteur.

- `border-box` indique au navigateur de prendre en compte la bordure et le remplissage dans la valeur définie pour la largeur et la hauteur. Autrement dit, si on définit un élément avec une largeur de 100 pixels, ces 100 pixels incluront la bordure et le remplissage éventuellement ajoutés et c'est le contenu de la boîte qui sera compressé pour absorber cette largeur supplémentaire. Cela permet généralement de simplifier le dimensionnement des éléments.

[mdn box-sizing](https://developer.mozilla.org/fr/docs/Web/CSS/box-sizing)

## ■ width: 100% vs auto

Cette propriété permet de définir **la largeur de la boîte de contenu d'un élément**.
Par défaut sa valeur est `auto`, c'est à dire que la largeur est automatiquement calculée (en référence à son contenu).
En utilisant des **% c’est la taille du parent qui est pris en compte**.

## ■ height: 100% vs auto

Cette propriété permet de définir **la hauteur de la boîte de contenu d'un élément**. Par défaut sa valeur est `auto`, c'est à dire que la hauteur est automatiquement calculée (en référence à son contenu).
En utilisant des **% c’est la taille du parent qui est pris en compte**.

**Attention** : Le pourcentage est calculé par rapport à la hauteur de la boîte générée par le bloc contenant. Si la hauteur du bloc contenant n'est pas _explicitement spécifiée_ (c'est-à-dire qu'elle dépend de la hauteur de son contenu), ou si cet élément est _positionné en absolu_, la valeur du pourcentage est traitée comme `auto`.

**Résultat attendu :** `height: 100%` ne remplit le parent que si la hauteur du
parent est elle-même résolue ; sinon, la hauteur revient généralement à `auto`.

### Exercice

Créez un parent de `height: 300px` et un enfant de `height: 50%`. Prédisez la
hauteur de l'enfant, puis supprimez la hauteur du parent et expliquez le résultat.

## ■ Minima et maxima

`min-width`, `max-width`, `min-height` et `max-height` se contentent de définir une valeur minimale ou maximale, quel que soit le contenu présent. Cette propriété améliorera la gestion des petites fenêtres.

Les fonction CSS `min()`, `max()` et `clamp()` permettent de ramener (d'écrêter) une valeur entre deux bornes inférieure ou/et supérieure.

## ■ Débordement

Lorsque le contenu est trop long/large pour la boîte dans laquelle il se trouve, on parle de débordement.
La propriété `overflow` définit comment gérer le dépassement du contenu d'un élément dans son bloc.
[overflow mdn](https://developer.mozilla.org/fr/docs/Web/CSS/overflow)

```html
<style>
  .ex1 {
    /* extrinsèque width */
    width: 120px;
    height: 50px;

    padding: 0.5em;

    font-family: sans-serif;
    font-size: 1rem;
    line-height: 1;
    border: 1px solid;
  }
</style>
<p class="ex1">
  Voici un texte trop long pour la taille de son parent, celui-ci déborde
</p>
```

**Résultat attendu :** le texte dépasse la boîte, car sa hauteur et sa largeur
ne suffisent pas à contenir le contenu.

### Exercice

Ajoutez successivement `overflow: hidden`, `overflow: auto` et `overflow: scroll`.
Décrivez ce qui change visuellement et indiquez quelle valeur permet de faire
défiler le contenu.

## ■ Dimensionnement intrinsèque

Les boîtes ont un comportement différent en fonction de la valeur de leur propriété `display`, de leurs dimensions définies et du contenu enfant. Ce contenu peut être d’autres boîtes (générées par des éléments enfants) ou du contenu textuel brut. Dans tous les cas, ce contenu affectera la taille de la boîte par défaut.

Vous pouvez contrôler cela en utilisant le **dimensionnement intrinsèque**, en utilisant les mots-clé `min-content` et `max-content` (`fit-content`).

```html
<style>
  .ex3 {
    /* extrinsèque width */
    width: 320px;
    padding: 0.5em;

    font-family: sans-serif;
    text-transform: uppercase;
    font-size: 5rem;
    font-weight: 700;
    line-height: 1;
    border: 5px solid;
  }
</style>
<p class="ex3">CSS is Awesome</p>
```

```html
<style>
  .ex4 {
    /* intrinsèque width */
    width: min-content;
    /* width: max-content; */
    padding: 0.5em;

    font-family: sans-serif;
    text-transform: uppercase;
    font-size: 5rem;
    font-weight: 700;
    line-height: 1;
    border: 5px solid;
  }
</style>
<p class="ex4">CSS is Awesome</p>
```

```html
<style>
  .ex5 {
    /* intrinsèque width */
    width: max-content;
    padding: 0.5em;

    font-family: sans-serif;
    text-transform: uppercase;
    font-size: 5rem;
    font-weight: 700;
    line-height: 1;
    border: 5px solid;
  }
</style>
<p class="ex5">CSS is Awesome</p>
```

**Résultat attendu :** `min-content` force les retours à la ligne les plus
contraints, tandis que `max-content` conserve la largeur nécessaire au contenu
sur une seule ligne lorsque c'est possible.

### Exercice

Remplacez `max-content` par `fit-content(20rem)`. Prédisez la largeur maximale,
puis vérifiez le comportement lorsque le texte devient plus long.

## ■ Unités de mesure

Voici quelques unités de mesure CSS :

### Unités relatives à la taille de la police - `font-size``

| Unités  |                                                                                                                                      |
| :------ | :----------------------------------------------------------------------------------------------------------------------------------- |
| **rem** | unité relative à la taille de la police de l'**élément racine** (la valeur par défaut est **16px**).                                 |
| **em**  | unité relative à **la taille de la valeur de la propriété `font-size`` de son parent** .                                             |
| **ch**  | unité relative à la **taille moyenne des caractères** d'un glyphe étroit dans la police de l'élément (représenté par le glyphe "0"). |

### Unités relatives à la taille de la fenêtre

| Unités |                                                      |
| :----- | :--------------------------------------------------- |
| **vw** | unité relative à **1% de la largeur de la fenêtre**. |
| **vh** | unité relative à **1% de la hauteur de la fenêtre**. |

⚠️ Il existe d'autres unités qui traitent de types particuliers de valeurs (à suivre).
