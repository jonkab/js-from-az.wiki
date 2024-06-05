# Expression
Une **expression** est une unité de code qui produit une valeur.

## Exemple 1 :

```javascript
console.log('Hello');
```

`console.log('Hello')` est une expression car il produit une valeur, ici il affiche 'Hello'.

## Exemple 2 : Addition

```javascript
let sum = 5 + 10;
```

Seulement la partie `5 + 10` est une expression car elle produit la valeur 15.
Alors que l'assignation de l'opération à la variable `sum` est un statement. 

## Exemple 3 : Appel de fonction

```javascript
let result = Math.max(3, 7);
```

`Math.max(3, 7);` est une expression car elle produit la valeur 7 en appelant la fonction `Math.max`


# Statement
Un **statement** est une instruction complète qui effectue une action.

## Exemple 1 : Instruction de condition "if"

```javascript
//Ici le bloc de condition if est un statement (une instruction) qui a pour objectif d'effectuer une action.
if(true) {//true est une expression puisqu'il produit la valeur true
  
  console.log("Moi je suis une expression car je produis cette phrase qui s'affichera dans la console");
}
```

Explication: Le bloc `if(true) { ... }` est un statement car il effectue une action conditionnelle.


## Exemple 2 : Boucle for

```javascript
for(let i = 0; i < 5; i++) {
  console.log(i);
}
```

Explication: Le bloc `for(let i = 0; i < 5; i++) { ... }` est un statement car il effectue l'action de répétition d'un bloc de code pour une condition donnée.
