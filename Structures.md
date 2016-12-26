#Structure 

Les Structures permettent de créer de nouveaux types. Leurs instances sont allouées dynamiquement et récupérées par le garbage collector.

On les définis avec la syntaxe :
```D
struct (i : int) A;
struct (f : float, tab : array!int) B;

```

Et on les instancie:

```D
let a = A (10), b = B (.1, []);
let b2 = b; // b2 est une reference vers b, aucune recopie n'est faite.

```
L'accès au paramètre se fait avec l'opérateur '.'

```D
print (a.i);
print (b.f);
print (b.s); // Erreur, la structure B(float) n'a pas d'attribut 's'
b.tab += [10];
```

