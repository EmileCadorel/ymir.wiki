# Boucles

 Ymir propose deux types de boucles :
 * Les boucles While
 * Les boucles For

# While

 While boucle jusqu'à ce que la condition soit fausse.

```D
let i = 0;
while i < 101 {
  if i % 2 == 0
     println ('Pair');
  else 
     println ('Impair');
}

```
# For

 La boucle for itère sur un type itérable.
 Les types itérables sont :
  - string
  - array!T

```D
for it in [1, 2, 3, 4, 5]
  print (it);

//'12345'
```




