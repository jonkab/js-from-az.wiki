# Les variables et types de valeurs

## Les types de valeurs

Tout d'abord, il faut savoir qu'en JavaScript il y a plusieurs types de "valeurs" qui peuvent être contenu dans les variables 

Les voici :
* Les primitives
* Les objets

## Il y a 7 primitives :
* string (chaîne de caractère)
* number (nombre)
* bigint (pour les très grand nombre)
* boolean (vrai ou faux)
* undefined (non defini)
* null (nul)
* symbol (symbole)

### Code exemple :
```javascript
// 1. string (chaîne de caractère)
const str = "Hello, world!";
const str2 = 'JavaScript is awesome!';
const str3 = `Template literals are cool!`;

// 2. number (nombre)
const num = 42;
const num2 = 3.14;
const num3 = -7;

// 3. bigint (pour les très grands nombres)
const bigInt = 9007199254740991n;
const bigInt2 = 1234567890123456789012345678901234567890n;

// 4. boolean (vrai ou faux)
const bool = true;
const bool2 = false;

// 5. undefined (non défini)
let und;
console.log(und); // undefined

// 6. null (nul)
const nul = null;

// 7. symbol (symbole)
const sym = Symbol('description');
const sym2 = Symbol('another description');

```

## Les types d'objets :

En JavaScript, il existe plusieurs types d'objets et les plus connues sont les objets "standards".
Ils sont des collections de paires clé/valeur et peuvent être créés en utilisant des accolades `{}`

### Pour le reste, voici la liste :

* **Objets standards** : Ce sont des objets créés en utilisant des accolades `{}` ou la fonction `Object`.
  ```javascript
  const obj = {};
  const obj2 = new Object();
  ```

* **Tableaux (Arrays)** : Un type d'objet utilisé pour stocker des listes ordonnées de valeurs.
  ```javascript
  const arr = [1, 2, 3];
  const arr2 = new Array(1, 2, 3);
  ```

* **Fonctions (Functions)** : Les fonctions en JavaScript sont également des objets. Elles peuvent être créées de plusieurs manières.
  ```javascript
  function func() {}
  const func2 = function() {};
  const func3 = () => {};
  ```

* **Dates** : Utilisé pour manipuler les dates et les heures.
  ```javascript
  const date = new Date();
  ```

* **Expressions régulières (RegExp)** : Utilisé pour les correspondances de motifs dans les chaînes de caractères.
  ```javascript
  const regex = /ab+c/;
  const regex2 = new RegExp('ab+c');
  ```

* **Erreurs (Error)** : Représente une erreur.
  ```javascript
  const error = new Error('Something went wrong');
  ```

* **Objets natifs (Native Objects)** : Comme `Math`, `JSON`, `Reflect`, etc.
  ```javascript
  const randomNum = Math.random();
  const jsonObj = JSON.parse('{"name": "John"}');
  ```

* **Objets définis par l'utilisateur** : Vous pouvez créer vos propres types d'objets en utilisant des fonctions constructeurs ou des classes.
  ```javascript
  function Person(name) {
    this.name = name;
  }

  const john = new Person('John');

  class Animal {
    constructor(type) {
      this.type = type;
    }
  }

  const dog = new Animal('Dog');
  ```

Les objets en JavaScript sont très flexibles et peuvent contenir des propriétés et des méthodes, ce qui en fait un outil puissant pour la programmation.

## Les variables

Il existe 3 mots clés pour créer des variables :
* let
* const
* var (celui-ci et maintenant déprécié depuis la sortie de ES6)

## `let`

Les variables `let` sont modifiable.

On peut donc y assigner une valeur et la modifier si besoin.

`let` peut être déclarée qu'une seule fois, donc on ne peut pas créer une `let` qui a 2 fois le même nom.

Une `let` ne peut pas être appelé avant d'être déclaré.

**On peut aussi la créer sans lui assigner de valeur.**

### Code exemple :
```javascript
let age;// créé sans valeur

age = 12;// assignation de la valeur
console.log(age); // 12

age = 13;// modification de la variable
console.log(age); // 13
```

## `const`

Les variables `const` elle sont non modifiable.

Une `const` ne peut pas être appelé avant d'être déclaré comme pour `let`.

**On est obligé d'y assigner une valeur et on ne peut pas la modifier.**

## `const` VS `let``

La règle est assez simple, si la variable n'a pas vocation à être modifié on utilise `const`. Sinon, on utilise `let`.

## Et `var` dans tout ça ?

Effectivement, il est aussi possible de déclarer des variables avec `var` au lieu de `let`.

Mais var est maintenant **obsolète** et ne devrait plus être utilisée.

En informatique, les choses bougent vite ! Certaines choses sont considérées comme obsolète quand elles sont remplacées par une autre chose.

On rencontre souvent la traduction anglaise, **deprecated**, pour parler des choses obsolètes.

Malheureusement, ils ne peuvent pas juste "supprimer" `var` car beaucoup de programmes utilisent toujours ce type de données, ils disent que c'est obsolète pour dire "c'est toujours disponible, mais on ne doit plus l'utiliser".

`var` a les mêmes caractéristiques que `let`, mais il y a une différence importante :

`var` est **globale** alors que `let` est **locale**.
`var` peut-être déclarée plusieurs fois, alors que `let` et `cont` peuvent être déclarée qu'une seule fois
`var` peut-être utilisée avant d'être déclarée, alors que `let` et `const` non

