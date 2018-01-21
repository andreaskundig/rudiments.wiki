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
<- undefined
```
Si on écrit maintenant toto et qu'on appuie de nouveau enter, la console affiche la valeur de la variable toto.
```
>> toto
<- 234
```
On peut utiliser la variable dans une addition:
```
>> toto + 2
<- 236
```
On peut changer la valeur de la variable toto
```
>> toto = 2008
<- undefined
>> toto
<- 2008
```
Jusqu'ici nous avons toujours donné à toto une valeur de nombre. Nous pouvons lui donner d'autres types de valeurs, par exemple une liste de nombre. On appelle ça un _Array_, en français on peut aussi dire _tableau_.
```
>> toto = [2, 5, 9, 4]
<- Array [ 2, 5, 9, 4]
```
On peut accéder aux différents éléments d'un Array par son index, qui est le numéro d'un élément. On commence toujours à compter par zéro.
```
>> toto[0]
<- 2
>> toto[1]
<- 5
>> toto[3]
<- 4
```
Un Array vient avec des fonctions qui sont utiles pour travailler avec. Par exemple la fonction **indexOf** qui permet de savoir l'index d'un élément.
```
>> toto.indexOf(5)
<- 1
```


