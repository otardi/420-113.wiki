# Programmation *bash*
Dans cette section, nous allons voir quels sont les bases de la programmation "shell" avec l'interpréteur de commandes *bash*.

Dans les systèmes linux, on peut créer des programmes pour organiser l'exécution de toutes les commandes qu'on a vues jusqu'ici. Le programme *bash* le plus simple qu'on peut imaginer est un fichier dans lequel on met une série de commandes linux, une par ligne. Les programmes les plus complexes utilisent (comme n'importe quel langage de programmation) des variables, des conditions ("if") et des boucles ("while" ou "for"). D'ailleurs, plusieurs commandes de linux, par exemple *gunzip*, *adduser* et *which* sont en réalité des programmes écrits en *bash*.

Par exemple, voici un programme simple qui supprime tout le contenu d'un répertoire et y crée 2 fichiers:
```sh
echo "Supprimer le contenu"
rm -r /home/info/travail/
echo "Créer les répertoires et les fichiers"
mkdir -p /home/info/travail/projet
touch /home/info/travail/fichier1.txt
echo "allo" > /home/info/travail/fichier2.txt
```

## Lancer un programme 
Il y a deux manières d'exécuter un programme *bash*. 

La première consiste simplement à appeler l'interpréteur en lui passant le fichier du programme en argument:
```sh
info@debian:~$ bash monProgramme.sh
```
La deuxième consiste à ajouter `#!/bin/bash` à la première ligne du fichier puis lui donner les permissions d'exécution avec la commande `chmod`. Ensuite on peut appeler le programme par son nom, comme suit:
```sh
info@debian:~$ ./monProgramme.sh
```
> Pour appeler le programme sans avoir à le précéder de `./`, il suffit de le déplacer dans un des répertoires du *PATH*, par exemple `/usr/local/bin`.


## Variables 
### Affectation
L'opérateur `=` sert à donner une valeur à une variable. Lorsqu'on souhaite lire cette valeur, il faudra préfixer la variable par `$`:
```sh
info@debian:~$ a=10
info@debian:~$ echo $a
10
```
### Concaténation
Toutes les variables sont des chaînes de caractères dans *bash*: il est donc facile de les concaténer ou des les intégrer dans une chaîne de caractères:
```sh
info@debian:~$ a=bonjour
info@debian:~$ b=vous
info@debian:~$ echo $a $b
bonjour vous
info@debian:~$ echo "$a tout le monde"
bonjour tout le monde
```
### Valeurs numériques
Si on souhaite faire des opérations arithmétiques sur des variables numériques, il faut les inclure dans des doubles parenthèses:
```sh
info@debian:~$ a=10
info@debian:~$ b=10
info@debian:~$ echo $a+$b
10+10
info@debian:~$ echo $((a+b))
20
```
### Résultats de commandes
Il est possible de donner le résultat d'une commande comme valeur à une variable. Pour ce faire on doit mettre la commande entre parenthèses comme suit:
```sh
info@debian:~$ liste=$(ls)
info@debian:~$ echo $liste
Bureau cmd.sh Documents exemple.sh Images Modèles Musique Public Téléchargements travail Vidéos
info@debian:~$ liste=$(ls |grep "sh")
info@debian:~$ echo $liste
cmd.sh exemple.sh
```
### Valeurs saisies par l'utilisateur
La commande `read` permet de stocker dans une variable la chaîne de caractères entrée par l'utilisateur. Par exemple:
```sh
info@debian:~$ read a
ceci est une phrase
info@debian:~$ echo $a
ceci est une phrase
```
## Conditions 
Les structures conditionnelles doivent avoir la syntaxe suivante:

**if \[\[ CONDITION \]\]; then**

**EXPRESSION** 

**fi**

Attention, les espaces entre `[[` et `]]` et la condition sont importants!

Il est évidemment possible d'utiliser les instructions `else` ou `elif`.

```sh
#!/bin/bash

echo "Entrez un mot:"
read mot1
echo "Un autre:"
read mot2

if [[ $mot1 = $mot2 ]]; then
        echo "Les deux mots sont identiques"
else
        echo "Les deux mots sont différents"
fi
```

### Opérateurs de comparaison
L'opérateur `=` dans l'exemple précédent permet seulement la comparaison entre deux chaînes de caractères. Lorsqu'on veut vérifier si deux nombres sont égaux, il faut utiliser `-eq`. Le tableau suivant contient la liste des opérateurs de compraison qu'on peut utiliser dans *bash*.

| Opérateur | Vrai si... | 
| --------- | ------- |
| **=** | deux chaînes de caractères sont identiques |
| **!=** | deux chaînes de caractères sont différentes |
| **<** | la première chaîne précède la deuxième dans l'ordre alphabétique |
| **>** | la première chaîne suit la deuxième dans l'ordre alphabétique|
| **-eq** | les deux nombres sont égaux |
| **-ne** | les deux nombres sont différents |
| **-gt** | le premier nombre est supérieur au deuxième |
| **-ge** | le premier nombre est supérieur ou égal au deuxième |
| **-lt** | le premier nombre est inférieur au deuxième |
| **-le** | le premier nombre est inférieur ou égal au deuxième |

> REMARQUE: *bash* est généralement **limité aux nombres entiers**: il ne permet pas de manipuler des nombres décimaux de façon simple. Lorsque vous souhaitez faire une programme qui traite des nombres décimaux, il est préférable d'utiliser un autre langage de programmation!

### Tests
Dans les expressions conditionnelles on peut aussi utiliser des opérateurs qui ne prennent qu'un seul terme (aussi appelés "opérateurs unaires"). Ceux-ci permettent de tester certaines conditions et valeurs de variables. 

Par exemple dans le code suivant, on utilise `-f` pour vérifier si un fichier avec le nom spécifié existe avant de le supprimer (ceci permet d'éviter l'erreur qui surviendra si on tente de supprimer un fichier inexistant).
```sh
#!/bin/bash

fichier=/home/info/document.txt
if [[ -f $fichier ]]; then
        rm $fichier
fi
```
Les opérateurs unaires les plus courants sont les suivants:

| Opérateur | Vrai si la variable... | 
| --------- | ------- |
| -z | est nulle / vide |
| -n | contient une chaîne de caractères |
| -f | désigne un fichier |
| -d | désigne un répertoire |
| -e | désigne un élément qui existe dans le système de fichiers (fichier, répertoire, lien symbolique, stockage, etc.) |

### Opérateurs logiques
Dans toute expression conditionnelle il est possible d'enchaîner plusieurs conditions avec les opérateurs logiques de conjonction (ET logique) et de disjonction (OU logique), et aussi d'inverser la valeur de vérité d'une expression avec l'opérateur de négation (NON logique):

```sh
#!/bin/bash

fichier=/home/info/abc
if [[ ! -f $fichier ]]; then
        echo "Il n'y a pas de fichier nommé $fichier"
fi
```
Dans l'exemple suivant on vérifie si une des deux variables est vide:
```sh
#!/bin/bash

echo "Entrez un mot:"
read mot1
echo "Un autre:"
read mot2

if [[ -z $mot1 || -z $mot2 ]]; then
        echo "Vous avez oublié au moins un mot"
fi
```


<!--
## Boucles
for
while < read line

## Arguments
arguments $@, $1, etc
-->

