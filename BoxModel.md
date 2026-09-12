# Modèle de boîte : Anatomie

## Exemple HTML complet

Pour tester les exemples de cette page, utilisez cette structure complète et
placez le style dans `<head>` et le contenu dans `<body>` :

```html
<!doctype html>
<html lang="fr">
  <head>
    <meta charset="utf-8" />
    <title>Modèle de boîte</title>
    <style>
      /* Copiez ici le CSS de l'exemple. */
    </style>
  </head>
  <body>
    <!-- Copiez ici le HTML de l'exemple. -->
  </body>
</html>
```

![](assets/boxModel.png)

Selon les spécifications du W3C, tout élément structuré par une balise HTML se représente sous forme d’une «boîte» rectangulaire définie par diverses composantes :

- la **zone de contenu**, représenté par la largeur et une hauteur (`width` et `height`);
- une **marge interne** à la boîte (`padding`);
- un espace réservé à la **bordure** de la boîte (`border`);
- une dernière composante représente la **marge externe** (`margin`) et se situe hors de la boîte.

Elle affecte le positionnement de l’élément puisqu’elle pousse sa boîte ou ses soeurs environnantes.

> Toutes ces composantes doivent être prises en considération.

En CSS, les éléments peuvent être divisés en quelques catégories de rendu CSS.
Deux d'entre elles sont les éléments de niveau `block` et de niveau `inline`.

---

## ■ Éléments de niveau Block

Un élément `block` est inclu dans une boîte ayant entre autre les caractéristiques suivantes :

> [!NOTE]
>
> - la boîte occupe sa propre nouvelle "ligne" dans l'affichage de la page. Elle créé un retour à la ligne faisant passer les éléments suivants à la ligne suivante.
> - si aucune largeur n'est définie, la boîte prendra toute la largeur de son élément parent.
> - elle peut avoir des propriétés `margin` et des `padding`.
> - si aucune hauteur n'est définie, elle prendra la hauteur de ses éléments enfants (en supposant qu'il n'y a pas de "float" ou de positionnement sur des éléments environnants).
> - elle ignore la propriété `vertical-align`.

Exemples d'éléments block : `p`, `div`, `form`, `header`, `nav`, `ul`, `li`, et `h1`...

---

## ■ Éléments de niveau Inline

Un élément `inline` génère une boîte ayant entre autre les caractéristiques suivantes :

> [!NOTE]
>
> - cette boîte s'inscrit dans le flux du texte et donc ne 'saute' pas à la ligne comme le ferait un élément block.
> - il ignore les propriétés `width` et `height`.
> - elle accepte la propriété `white-space`.
> - le padding, les marges et bordures verticale (top bottom) seront appliquées mais ne provoqueront pas de déplacement des éléments alentours.
> - le padding, les marges et les bordures horizontales (left, right) seront appliquées et provoqueront le déplacement des éléments alentours.
> - s'il a une propriété `float`, il devient automatiquement un élément de niveau block, et prend toutes ses caractéristiques.
> - il accepte la propriété `vertical-align`.

Exemples d'éléments `inline` : `a`, `span`, `b`, `em`, `i`, `cite`, `mark`,`code`...

### remarque

Les éléments `block` sont **structurels** alors que les éléments `inline` sont **relatifs au texte**.
D'une manière générale, vous pouvez inclure n'importe quel élément `block` à l'intérieur d'un autre élément `block`. Vous pouvez également inclure n'importe quel élément `inline` dans un élément `block` et n'importe quel élément `inline` dans un autre élément `inline`. Attention, il est impossible d’inclure un élément `block` à l'intérieur d'un élément `inline`, à une exception près : l'élément `a` peut envelopper n'importe quel type de contenu, `block` comme `inline` ou les deux.

Vous pouvez changer tout élément `block` en `inline` et vice-versa, en utilisant la propriété CSS `display`.

**Résultat attendu :** les éléments de type bloc commencent sur une nouvelle
ligne, tandis que les éléments inline restent dans la ligne de texte. La taille
et le comportement observés dépendent aussi du contexte de formatage parent.

### Exercice

Prédisez le résultat de `width: 200px` sur un élément `span`, puis appliquez
`display: inline-block` et expliquez la différence. Vérifiez aussi l'effet de
`padding` sur la taille visible.

## ■ Les éléments remplacés

les **éléments remplacés** sont des éléments dont l'apparence et les dimensions de base sont définies par une ressource extérieure, par exemple des images, des plugins, des éléments d'un formulaire... Ils ne sont ni blocks, ni inline, on pourrait les considérer comme plus proches d'inline, mais avec une structure proche de block...

Quelques exemples d'éléments remplacés : `img`, `object`, `input`, `select`.

## ■ Inline-Block

Avec `inline-block`, l'élément génère une boîte block qui est mise en forme comme s'il s'agissait d'une boîte inline.

**Résultat attendu :** plusieurs éléments `inline-block` peuvent rester sur la
même ligne et accepter `width`, `height`, `padding` et `margin`.

### Exercice

Ajoutez un espace ou un retour à la ligne entre deux éléments inline-block.
Observez l'écart produit, puis supprimez cet espace et expliquez son origine.

Voici quelques cas où `inline-block` serait utile :

> [!NOTE]
>
> - pour placer plusieurs éléments de type block sur la même ligne horizontale sans les flotter.
> - pour permettre à un élément de type inline d'avoir une hauteur et une largeur tout en conservant
> - sa nature inline.
> - pour permettre à un élément inline d'avoir des marges.
> - mais attention aux white-space.

---
