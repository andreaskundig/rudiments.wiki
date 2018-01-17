## Ecrire un jeu

Nous sautons les pieds joints dans le [chapitre 15](http://eloquentjavascript.net/15_game.html) du livre eloquent javascript: écrire un jeu.

## Un premier aperçu de html
Le jeu va tourner dans sur une page html. Voilà à quoi ressemble le html:
```
<html><head></head>
  <body>
    <span style="color:red; font-size:20em">bonjour</span> au revoir
  </body>
</html>
```
Ouverte par un navigateur, cette page s'affiche [ainsi](https://rawgit.com/andreaskundig/rudiments/fd992e83a/page.html)

## Modifier la page dans la console html
modifier la couleur de bonjour avec du javascript, dans la console:
```
document.getElementsByTagName('span')[0].style.color = 'green'
```
