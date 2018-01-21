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
Avec ce genre d'instructions, on peut controler ce qui est affiché, ce qui va nous permettre d'afficher un jeu

## Définition d'un niveau du jeu

Le livre définit à quoi ressemblera un niveau du jeu de cette manière:
```
var simpleLevelPlan = [
  "                      ",
  "                      ",
  "  x              = x  ",
  "  x         o o    x  ",
  "  x @      xxxxx   x  ",
  "  xxxxx            x  ",
  "      x!!!!!!!!!!!!x  ",
  "      xxxxxxxxxxxxxx  ",
  "                      "
];
```
Ici les **x** représentent le sol et les murs, les **o** des pièces de monnaies, les **!** de la lave, le **@** le joueur. Cette définition est du code javascript. Pour mieux le comprendre, on peut expérimenter dans la console javascript (Ctrl+Shift+K)

En écrivant ceci dans la console, puis en appuyant enter, on définit une variable qui s'appelle toto et qui a la valeur 234.
```
>> var toto = 234
```
Si on écrit maintenant toto et qu'on appuie de nouveau enter, la console affiche la valeur de la variable toto.
```
>> toto
<- 234
```



