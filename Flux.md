# Rendu par défaut et flux courant

Les exemples de cette page utilisent cette structure HTML complète :

```html
<!doctype html>
<html lang="fr">
  <head>
    <meta charset="utf-8" />
    <title>Flux CSS</title>
  </head>
  <body>
    <!-- Copiez ici le style et le contenu de l'exemple. -->
  </body>
</html>
```

## ■ Rendu CSS des éléments : contexte de formatage

Tous les éléments d’une page web sont définis par la norme HTML en termes d’imbrications tolérées, mais ils le sont également dans leurs spécifications CSS au travers de la propriété `display`...
Rendu par défaut des éléments :

> • `block	<div>, <p>, <ul>`
> Les éléments de rendu CSS `display: block` commencent sur une nouvelle ligne et se placent l’un en dessous de l’autre par défaut. Un élément de type bloc occupe automatiquement, toute la largeur disponible dans son conteneur et peut être dimensionné à l’aide de propriétés telle que `with`, `height`, `min-width`, etc.

> • `inline	<a>, <em>, <span>`
> Les éléments de rendu CSS `display: inline` se placent toujours l’un à côté de l’autre afin de rester dans le texte sans interrompre le flux. Par défaut, il n’est pas possible de les positionner dans la page, ni de leur donner une dimension : leur taille va être déterminée par le texte ou l’élément qu’ils contiennent.

> • `none	<head>`
> L’élément est complètement retiré du flux, il n’est pas restitué par les agents utilisateurs.

> • `list-item	<li>`
> Les éléments de rendu CSS `display: list-item` ont un rendu de type block mais peuvent bénéficier des propriétés CSS liées aux puces (list-style...)

> • `inline-block	<input>, <select>`
> Les éléments de rendu CSS `display: inline-block` conservent les mêmes caractéristiques que les inline, mais peuvent être dimensionnés.

**Remarque** : chaque élément a un type `display` par défaut. Cependant, vous pouvez toujours les écraser.
Exemple : rendre inline les éléments `li` pour faire des menus horizontaux.

## ■ Le flux

L’ordre dans lequel apparaissent les balises dans le code HTML est celui dans lequel les boîtes sont affichées et s’empilent dans le document. Ce schéma de positionnement par défaut se nomme le **flux courant**.

Les règles de positionnement dans le flux courant, chaque élément:
• suit l'ordre du document HTML (la première balise du code HTML sera la première à se placer sur la page)
• est situé sur le même plan que les autres éléments dans le flux;
• se place le plus haut possible et le plus à gauche possible au sein de son parent;
• est dépendant de l’élément frère précédent : deux éléments de type **block** s’empilent verticalement l’un sous l’autre, deux éléments de type en **inline** se suivent sur la même ligne s’ils en ont la place.
• les marges internes (`padding`) et externes (`margin`) permettent d’espacer et de positionner chaque élément par rapport aux autres tout en restant dans le flux.

**Remarque** : `position: static` est le comportement normal (par défaut), les éléments sont alors **non positionnés**.

**Résultat attendu :** les blocs s'empilent et les éléments inline partagent une
ligne tant qu'il reste de la place. `display: none` ne produit aucune boîte.

### Exercice

Remplacez `display: block` par `display: inline` sur deux paragraphes, puis
remplacez `display: inline` par `display: inline-block` sur deux liens. Prédisez
les différences de retour à la ligne et de dimensionnement.
