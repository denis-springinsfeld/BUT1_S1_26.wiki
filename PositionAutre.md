## ■ `display: inline-block`

Les exemples peuvent être testés dans ce document HTML complet :

```html
<!doctype html>
<html lang="fr">
  <head>
    <meta charset="utf-8" />
    <title>Autres mises en page CSS</title>
  </head>
  <body>
    <!-- Copiez ici le style et le contenu de l'exemple. -->
  </body>
</html>
```

Tout élément doté de la règle `display: inline-block` devient hybride. Il est considéré comme un élément un texte de contenu et hérite de toutes les caractéristiques d’un élément `inline` ( se place à côté de l’élément précédent et se positionne verticalement sur la ligne de texte), tout en bénéficiant d’une particularité inhérente aux éléments `block` : celle de pouvoir être dimensionné. Ils se comportent à la fois en `block` et `inline`.

```html
<style>
  .list-item {
    display: inline-block;
    margin: 2em;
    background-color: #ccc;
    border-radius: 5px;
    transition: all 0.3s ease-in-out;
  }

  .list-link {
    display: inline-block;
    padding: 1em 2em;
    text-decoration: none;
    font-family: sans-serif;
    font-weight: bold;
    text-transform: uppercase;
    color: currentcolor;
  }

  .list-item:hover {
    color: #fff;
    background-color: #cc0000;
  }
</style>
<ul class="list">
  <li class="list-item">
    <a href="/" class="list-link">lien</a>
  </li>
  <li class="list-item">
    <a href="/" class="list-link">lien</a>
  </li>
  <li class="list-item">
    <a href="/" class="list-link">lien</a>
  </li>
</ul>
```

**Résultat attendu :** les trois liens restent côte à côte lorsque la largeur
disponible le permet. Chaque lien peut recevoir une taille et des espacements.

### Exercice

Réduisez la largeur de la fenêtre jusqu'à provoquer un retour à la ligne.
Supprimez les espaces entre les éléments `<li>` et expliquez la différence.

## ■ Propriété `columns`

La propriété `columns` est une propriété raccourcie permettant de définir les deux propriétés `column-width` (qui définit la largeur des colonnes) et `column-count` (qui définit le nombre de colonnes).
La propriété `gap` permet de définir la taille des gouttières.

```html
<style>
  .exemple {
    margin: 0;
    padding: 1em;
    height: 90px;
    columns: 3;
    gap: 1em;
    border: 1px solid #ccc;
  }
</style>

<p class="exemple">
  « Mais alors, » pensa Alice, « ne serai-je donc jamais plus vieille que je ne
  le suis maintenant ? D’un côté cela aura ses avantages, ne jamais être une
  vieille femme. Mais alors avoir toujours des leçons à apprendre ! Oh, je
  n’aimerais pas cela du tout. » « Oh ! Alice, petite folle, » se répondit-elle.
  « Comment pourriez-vous apprendre des leçons ici ? Il y a à peine de la place
  pour vous, et il n’y en a pas du tout pour vos livres de leçons. »
</p>
```

**Résultat attendu :** le texte est réparti en trois colonnes séparées par une
gouttière définie par `gap`.

### Exercice

Remplacez `columns: 3` par `column-count: 2`. Prédisez le nombre de colonnes,
puis augmentez `gap` et décrivez l'effet sur la largeur du texte.

## ■ Centrer horizontalement en CSS

- Les éléments de rendu CSS `Inline`
  Nous souhaitons centrer horizontalement un élément de rendu CSS `Inline` (ex. un texte, une image) au sein d’un élément parent de rendu CSS `block` (ex. <div>).

`.parent { text-align: center;}`

- Les éléments de rendu CSS `Block`
  Nous souhaitons centrer horizontalement un élément de rendu CSS `Block`.

Puisque le paragraphe est de rendu block par défaut, il occupe toute la largeur de son parent. Il est par conséquent inutile de tenter de le centrer sans lui attribuer de largeur.

`	p {
        width: 200px;
        margin: 0 auto;
    }`

```html
<style>
  .exemple2 {
    margin: 0;
    padding: 1em;
    width: 12rem;
    height: 12rem;
    border: 1px solid #ccc;
    margin: 0 auto;
    background: #0000cc11;
    text-align: center;
  }
</style>

<p class="exemple2">Centré</p>
```

**Résultat attendu :** le paragraphe de largeur fixe est centré horizontalement
par `margin: 0 auto`, tandis que son texte est centré par `text-align: center`.

### Exercice

Supprimez `margin: 0 auto`, puis remplacez-le par `text-align: center` sur le
parent. Expliquez pourquoi `text-align` ne centre pas directement la boîte block.
