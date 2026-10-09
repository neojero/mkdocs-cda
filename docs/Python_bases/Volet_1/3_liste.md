---
title: "Listes Python : créer, parcourir, trier (append, index)"
description: Créer une liste Python, y accéder par index, la parcourir, ajouter avec append, trier et utiliser les compréhensions de liste. Exemples testés et FAQ.
url: https://blog.stephane-robert.info/docs/developper/programmation/python/liste/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.1.4
author: Stéphane Robert
publish_date: 2024-11-03T00:00:00.000Z
---

Aller au contenu

Développement medium

# Listes Python : créer, parcourir, trier (append, index)

 

  

Mis à jour le 1 juillet 2026 Publié le 3 novembre 2024

Glossaire : activé

70 min de lecture

![logo python](../../img.png)

**Une liste en [Python](/docs/developper/programmation/python/) est une collection ordonnée et modifiable d'éléments, créée avec des crochets : `courses = ["pain", "lait", "oeufs"]`.** Elle stocke plusieurs valeurs dans une seule variable, de n'importe quel type (nombres, chaînes, objets, voire d'autres listes), et vous pouvez à tout moment **ajouter**, **supprimer** ou **modifier** ses éléments. C'est la structure de données la plus utilisée en Python.

Ce guide, pour développeurs **débutants et intermédiaires**, couvre la création, l'accès par index, le parcours, les méthodes essentielles (`append`, `sort`, `index`) et les compréhensions de liste.

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* **Créer une liste** vide, pré-remplie ou générée avec `range()`
* **Accéder aux éléments** par index, index négatif et slicing
* **Ajouter et supprimer** avec `append`, `insert`, `extend`, `remove`, `pop`, `del`
* **Parcourir** une liste avec `for`, `enumerate()` et `while`
* **Trouver, compter et trier** avec `index`, `count`, `sort` et `sorted`
* **Transformer** une liste avec les compréhensions et gérer les listes imbriquées

## Pourquoi utiliser les listes ?

Section intitulée « Pourquoi utiliser les listes ? »

Les **listes** sont idéales pour stocker des séquences d'éléments liés entre eux, comme des informations de suivi pour un projet, une **liste** de courses, ou encore des données de capteurs dans une application IoT. En Python, les listes sont simples à manipuler et intuitives, ce qui en fait un choix privilégié pour les développeurs de tous niveaux.

## Créer et initialiser une liste

Section intitulée « Créer et initialiser une liste »

La création d’une liste en Python est très simple. Les listes se définissent en entourant les éléments par des **crochets `[]`**. Ces éléments peuvent être de tout type : entiers, chaînes de caractères, booléens, voire d'autres listes, rendant les listes Python très flexibles.

### Créer une liste vide

Section intitulée « Créer une liste vide »

Pour créer une liste sans élément, utilisez simplement des crochets vides `[]` :

```
ma_liste = []
```

Cela initialise une liste vide, prête à être remplie. Une liste vide peut être utile dans de nombreux contextes, par exemple lorsque l’on souhaite collecter des éléments au fur et à mesure dans une boucle.

### Créer une liste avec des valeurs initiales

Section intitulée « Créer une liste avec des valeurs initiales »

Vous pouvez également initialiser une liste avec des valeurs prédéfinies :

```
ma_liste = [10, 20, 30, 40, 50]
```

Dans cet exemple, `ma_liste` contient cinq éléments de type entier. Cette méthode est idéale pour les cas où vous connaissez déjà les éléments à ajouter.

### Créer une liste avec des éléments de types différents

Section intitulée « Créer une liste avec des éléments de types différents »

Une liste en **Python** peut contenir des éléments de types variés, ce qui permet d'imbriquer des données de différents types dans une même collection :

```
ma_liste = [1, "texte", True, 3.14]
```

Ici, la liste contient un entier, une chaîne de caractères, un booléen et un nombre à virgule flottante. Cette flexibilité permet de regrouper des données diverses dans une seule variable.

### Générer automatiquement des valeurs avec `range()`

Section intitulée « Générer automatiquement des valeurs avec range() »

Si vous avez besoin d'une séquence de nombres, vous pouvez utiliser la fonction `range()`, souvent en combinaison avec `list()`. Par exemple, pour créer une liste de nombres de 0 à 9 :

```
ma_liste = list(range(10))
```

La fonction `range()` génère une séquence de nombres que `list()` convertit en liste.

## Accéder aux éléments d’une liste

Section intitulée « Accéder aux éléments d’une liste »

Une fois qu'une liste est créée, vous devez savoir comment accéder à ses éléments pour les utiliser ou les modifier. Les listes Python utilisent l'**indexation** pour accéder à chaque élément.

### Indexation de base

Section intitulée « Indexation de base »

Les listes sont des séquences **indexées** en Python, ce qui signifie que chaque élément possède une position dans la liste, appelée **index**. L’indexation commence à `0`, donc le premier élément d’une liste est situé à l’index `0`, le deuxième à l’index `1` et ainsi de suite.

```
ma_liste = [10, 20, 30, 40, 50]
print(ma_liste[0])  # Affiche 10
print(ma_liste[2])  # Affiche 30
```

### Utilisation de l'indexation négative

Section intitulée « Utilisation de l'indexation négative »

Python permet aussi d’accéder aux éléments d’une liste en utilisant des **indices négatifs**, ce qui est particulièrement utile pour accéder aux éléments depuis la fin de la liste. L'index `-1` correspond au dernier élément, `-2` à l'avant-dernier et ainsi de suite.

```
print(ma_liste[-1])  # Affiche 50
print(ma_liste[-2])  # Affiche 40
```

### Extraire une sous-liste avec le slicing

Section intitulée « Extraire une sous-liste avec le slicing »

Le **slicing** permet de sélectionner une partie de la liste (une sous-liste). Cette technique est particulièrement utile pour obtenir une série d'éléments situés à des indices consécutifs.

```
sous_liste = ma_liste[1:4]
print(sous_liste)  # Affiche [20, 30, 40]
```

### Utilisation du pas (step) dans le slicing

Section intitulée « Utilisation du pas (step) dans le slicing »

En ajoutant un troisième argument au slicing, vous pouvez spécifier un **pas** pour sauter des éléments.

```
sous_liste = ma_liste[0:5:2]
print(sous_liste)  # Affiche [10, 30, 50]
```

Avec le slicing `ma_liste[0:5:2]`, on sélectionne les éléments de la liste en sautant un élément sur deux.

## Ajouter et supprimer des éléments

Section intitulée « Ajouter et supprimer des éléments »

Python offre différentes méthodes pour **ajouter** ou **supprimer** des éléments d’une liste, rendant la modification de listes très flexible.

### Ajouter un élément avec `append()`

Section intitulée « Ajouter un élément avec append() »

La méthode `append()` ajoute un **élément à la fin** de la liste :

```
ma_liste.append(60)
print(ma_liste)  # Affiche [10, 20, 30, 40, 50, 60]
```

### Insérer un élément à une position spécifique avec `insert()`

Section intitulée « Insérer un élément à une position spécifique avec insert() »

Pour insérer un élément à une position précise, utilisez `insert(index, élément)` :

```
ma_liste.insert(1, 15)
print(ma_liste)  # Affiche [10, 15, 20, 30, 40, 50, 60]
```

### Ajouter plusieurs éléments avec `extend()`

Section intitulée « Ajouter plusieurs éléments avec extend() »

Pour ajouter plusieurs éléments en une fois, `extend()` est idéal :

```
ma_liste.extend([70, 80])
print(ma_liste)  # Affiche [10, 15, 20, 30, 40, 50, 60, 70, 80]
```

### Supprimer un élément avec `remove()`

Section intitulée « Supprimer un élément avec remove() »

La méthode `remove()` supprime la **première occurrence** d'un élément :

```
ma_liste.remove(15)
print(ma_liste)  # Affiche [10, 20, 30, 40, 50, 60, 70, 80]
```

### Supprimer un élément avec `pop()`

Section intitulée « Supprimer un élément avec pop() »

`pop()` supprime un élément à une **position donnée** et le retourne. Si aucun index n'est précisé, il retire et retourne le dernier élément :

```
dernier_element = ma_liste.pop()
print(dernier_element)  # Affiche 80
print(ma_liste)         # Affiche [10, 20, 30, 40, 50, 60, 70]
```

### Supprimer un élément avec `del`

Section intitulée « Supprimer un élément avec del »

L’instruction `del` permet de supprimer un élément par son index, ou même un groupe d'éléments avec le slicing :

```
del ma_liste[0]
print(ma_liste)  # Affiche [20, 30, 40, 50, 60, 70]

del ma_liste[1:3]
print(ma_liste)  # Affiche [20, 50, 60, 70]
```

## Modifier les éléments d’une liste

Section intitulée « Modifier les éléments d’une liste »

Les listes en Python sont **modifiables** (ou mutables), ce qui signifie que vous pouvez changer la valeur des éléments existants.

### Modifier un élément spécifique

Section intitulée « Modifier un élément spécifique »

Pour modifier un élément, accédez à sa position avec son index et assignez-lui une nouvelle valeur :

```
ma_liste[1] = 45
print(ma_liste)  # Affiche [20, 45, 60, 70]
```

### Modifier plusieurs éléments avec le slicing

Section intitulée « Modifier plusieurs éléments avec le slicing »

Vous pouvez utiliser le slicing pour modifier plusieurs éléments à la fois :

```
ma_liste[1:3] = [35, 55]
print(ma_liste)  # Affiche [20, 35, 55, 70]
```

### Ajouter ou supprimer des éléments avec le slicing

Section intitulée « Ajouter ou supprimer des éléments avec le slicing »

Le slicing permet également d’ajouter ou de supprimer des éléments en une opération :

```
ma_liste[2:2] = [40, 50]
print(ma_liste)  # Affiche [20, 35, 40, 50, 55, 70]
```

Ici, `40` et `50` sont insérés à l’index `2`.

## Fonctions intégrées utiles pour les listes

Section intitulée « Fonctions intégrées utiles pour les listes »

Python propose de nombreuses **fonctions intégrées** pour manipuler les listes de manière efficace. Ces fonctions permettent d’obtenir des informations sur une liste ou d’effectuer des opérations courantes comme le comptage, le tri ou l'inversion des éléments.

### Longueur de la liste avec `len()`

Section intitulée « Longueur de la liste avec len() »

La fonction `len()` est utilisée pour obtenir le **nombre d'éléments** présents dans une liste, ce qui peut être pratique dans des boucles ou pour vérifier si une liste est vide :

```
ma_liste = [10, 20, 30, 40, 50]
print(len(ma_liste))  # Affiche 5
```

Ici, `len(ma_liste)` renvoie `5` car la liste contient cinq éléments.

### Trouver la position d'un élément avec `index()`

Section intitulée « Trouver la position d'un élément avec index() »

La méthode `index()` permet de **trouver la première position** d'un élément spécifique dans une liste. Si l'élément n'est pas trouvé, Python génère une erreur `ValueError` :

```
position = ma_liste.index(30)
print(position)  # Affiche 2
```

Dans cet exemple, `index()` renvoie `2` car l'élément `30` se trouve à l’index `2` dans la liste.

### Vérifier la présence d'un élément avec `in`

Section intitulée « Vérifier la présence d'un élément avec in »

Vous pouvez utiliser l'opérateur **`in`** pour vérifier si un élément existe dans une liste. Cela renvoie `True` si l'élément est trouvé et `False` sinon :

```
print(20 in ma_liste)  # Affiche True
print(60 in ma_liste)  # Affiche False
```

### Compter les occurrences d'un élément avec `count()`

Section intitulée « Compter les occurrences d'un élément avec count() »

La méthode `count()` permet de **compter le nombre d'occurrences** d'un élément spécifique dans la liste. Cela peut être utile pour analyser des données ou trouver les doublons :

```
ma_liste = [10, 20, 20, 30, 20]
print(ma_liste.count(20))  # Affiche 3
```

Dans cet exemple, `count()` retourne `3` car le nombre `20` apparaît trois fois dans la liste `ma_liste`.

### Trier une liste avec `sort()`

Section intitulée « Trier une liste avec sort() »

La méthode `sort()` trie les éléments d'une liste dans **l'ordre croissant** par défaut, mais elle peut également trier en ordre décroissant en utilisant l’argument `reverse=True` :

```
ma_liste = [30, 10, 20, 50, 40]
ma_liste.sort()
print(ma_liste)  # Affiche [10, 20, 30, 40, 50]

ma_liste.sort(reverse=True)
print(ma_liste)  # Affiche [50, 40, 30, 20, 10]
```

Le tri est fait en place, ce qui signifie que la liste d'origine est modifiée. Si vous souhaitez conserver la liste initiale, utilisez la fonction `sorted()` pour créer une nouvelle liste triée.

### Inverser une liste avec `reverse()`

Section intitulée « Inverser une liste avec reverse() »

La méthode `reverse()` permet d’**inverser l'ordre des éléments** dans une liste. Contrairement à `sort()`, cette méthode ne trie pas mais retourne simplement les éléments dans l'ordre opposé :

```
ma_liste.reverse()
print(ma_liste)  # Affiche [10, 20, 30, 40, 50] dans l’ordre inverse
```

## Boucles et itérations sur une liste

Section intitulée « Boucles et itérations sur une liste »

Parcourir les éléments d’une liste est une opération fréquente en Python, notamment pour appliquer des opérations à chaque élément. Cette section vous montre comment utiliser les boucles pour **itérer** sur les éléments d’une liste.

### Parcourir une liste avec une boucle `for`

Section intitulée « Parcourir une liste avec une boucle for »

La manière la plus simple et la plus courante de parcourir une liste est d’utiliser une boucle `for`. Elle vous permet d’accéder à chaque élément de la liste :

```
ma_liste = [10, 20, 30, 40, 50]
for element in ma_liste:
    print(element)
```

Dans cet exemple, chaque élément de `ma_liste` est affiché un par un. C’est la méthode privilégiée pour des opérations simples.

### Utiliser `enumerate()` pour obtenir les index et les éléments

Section intitulée « Utiliser enumerate() pour obtenir les index et les éléments »

Parfois, vous avez besoin de l’**index** de chaque élément en plus de sa valeur. Dans ce cas, utilisez la fonction `enumerate()` qui vous permet de récupérer à la fois l'index et l'élément :

```
for index, element in enumerate(ma_liste):
    print(f"Index {index} : {element}")
```

`enumerate()` renvoie des couples `index, valeur` pour chaque élément de la liste, ce qui est pratique dans les cas où la position de l’élément est importante pour le traitement.

### Parcourir une liste avec une boucle `while`

Section intitulée « Parcourir une liste avec une boucle while »

Une autre méthode pour parcourir une liste est d’utiliser une boucle `while`. Elle peut être utile si vous voulez parcourir la liste jusqu’à ce qu’une condition spécifique soit remplie :

```
index = 0
while index < len(ma_liste):
    print(ma_liste[index])
    index += 1
```

Ici, nous utilisons un **compteur** `index` pour accéder aux éléments de `ma_liste` jusqu'à ce que tous les éléments aient été parcourus.

## Listes imbriquées (listes de listes)

Section intitulée « Listes imbriquées (listes de listes) »

Les **listes imbriquées** sont des listes qui contiennent d'autres listes comme éléments. Elles permettent de créer des structures de données plus complexes, comme des matrices ou des tableaux multidimensionnels.

### Créer une liste imbriquée

Section intitulée « Créer une liste imbriquée »

Pour créer une liste imbriquée, il suffit d'inclure des sous-listes au sein d'une liste principale :

```
ma_liste = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
```

Ici, `ma_liste` est une liste de trois sous-listes, chacune contenant trois éléments.

### Accéder aux éléments d'une liste imbriquée

Section intitulée « Accéder aux éléments d'une liste imbriquée »

Pour accéder aux éléments d'une liste imbriquée, vous utiliserez deux niveaux d'indexation. Le premier index sélectionne la sous-liste, le second sélectionne l'élément dans cette sous-liste.

```
print(ma_liste[0])      # Affiche [1, 2, 3]
print(ma_liste[0][1])   # Affiche 2
```

Dans cet exemple, `ma_liste[0]` renvoie la première sous-liste `[1, 2, 3]`, et `ma_liste[0][1]` renvoie le deuxième élément de cette sous-liste, soit `2`.

### Parcourir une liste imbriquée avec des boucles

Section intitulée « Parcourir une liste imbriquée avec des boucles »

Pour parcourir tous les éléments d'une liste imbriquée, utilisez des **boucles imbriquées** : une première boucle pour parcourir les sous-listes et une seconde pour parcourir les éléments de chaque sous-liste.

```
for sous_liste in ma_liste:
    for element in sous_liste:
        print(element)
```

Chaque `sous_liste` est parcourue dans la boucle externe et chaque `element` dans la boucle interne.

### Utiliser des compréhensions de liste avec des listes imbriquées

Section intitulée « Utiliser des compréhensions de liste avec des listes imbriquées »

Les **compréhensions de liste** peuvent être imbriquées pour manipuler des listes imbriquées de manière concise. Par exemple, pour aplatir une liste imbriquée en une liste simple :

```
ma_liste_imbriquee = [[1, 2, 3], [4, 5], [6, 7, 8]]
aplatie = [element for sous_liste in ma_liste_imbriquee for element in sous_liste]
print(aplatie)  # Affiche [1, 2, 3, 4, 5, 6, 7, 8]
```

Dans cet exemple, chaque `element` est extrait de chaque `sous_liste` pour créer une liste aplanie, `aplatie`.

## Les compréhensions de liste

Section intitulée « Les compréhensions de liste »

Les **compréhensions de liste** permettent de créer de nouvelles listes de manière concise et lisible. Elles sont particulièrement utiles pour effectuer des transformations ou des filtrages rapides.

### Syntaxe de base des compréhensions de liste

Section intitulée « Syntaxe de base des compréhensions de liste »

La syntaxe de base d'une compréhension de liste consiste en une **expression** suivie d'une boucle `for`. Par exemple, pour créer une liste des carrés des éléments d’une liste existante :

```
ma_liste = [1, 2, 3, 4, 5]
carres = [x ** 2 for x in ma_liste]
print(carres)  # Affiche [1, 4, 9, 16, 25]
```

### Utiliser des conditions dans les compréhensions de liste

Section intitulée « Utiliser des conditions dans les compréhensions de liste »

Les compréhensions de liste peuvent inclure des **conditions** pour filtrer les éléments :

```
pairs = [x for x in ma_liste if x % 2 == 0]
print(pairs)  # Affiche [2, 4]
```

Ici, seuls les éléments pairs de `ma_liste` sont inclus dans la nouvelle liste `pairs`.

### Compréhensions de liste imbriquées

Section intitulée « Compréhensions de liste imbriquées »

Les compréhensions de liste imbriquées permettent de manipuler les listes imbriquées de manière concise. Par exemple, pour obtenir les carrés des éléments d’une liste imbriquée :

```
ma_liste_imbriquee = [[1, 2], [3, 4]]
carres = [[x ** 2 for x in sous_liste] for sous_liste in ma_liste_imbriquee]
print(carres)  # Affiche [[1, 4], [9, 16]]
```

Chaque sous-liste est parcourue pour calculer les carrés des éléments.

## Méthodes avancées sur les listes

Section intitulée « Méthodes avancées sur les listes »

Enfin, Python propose des méthodes avancées pour copier, fusionner et transformer les listes de manière efficace, notamment avec `map()` et `filter()`.

### Copier une liste

Section intitulée « Copier une liste »

Pour créer une copie d’une liste, vous pouvez utiliser `copy()` ou le slicing `[:]`. Cela évite de modifier la liste d’origine par inadvertance :

```
ma_liste = [1, 2, 3]
copie = ma_liste.copy()
```

### Fusionner des listes

Section intitulée « Fusionner des listes »

Pour fusionner deux listes, utilisez l'opérateur `+` ou la méthode `extend()`. La différence est importante : `+` construit une **nouvelle liste** et laisse les deux originales intactes, alors que `extend()` modifie la liste sur laquelle vous l'appelez.

```
fusion = liste1 + liste2
```

### Utiliser `map()` et `filter()`

Section intitulée « Utiliser map() et filter() »

`map()` applique une fonction à chaque élément d’une liste, tandis que `filter()` sélectionne les éléments répondant à une condition :

```
ma_liste = [1, 2, 3]
carres = list(map(lambda x: x ** 2, ma_liste))
pairs = list(filter(lambda x: x % 2 == 0, ma_liste))
```

## Exercice : Gestion d'une Liste de Courses

Section intitulée « Exercice : Gestion d'une Liste de Courses »

Cet exercice réunit toutes les notions précédentes dans un seul programme : création, `append`, `remove`, `index`, parcours avec `enumerate()` et découpage en **fonctions**. Le premier onglet contient l'énoncé à traiter seul, le second une correction complète, étape par étape. Écrivez votre version avant de lire la solution, l'intérêt de l'exercice tient à cette tentative.

* Enoncé
* Réponse

### Énoncé

Section intitulée « Énoncé »

Cet exercice vous guide pas à pas dans la création d’un programme Python qui permet de gérer une **liste de courses**. Vous allez apprendre à utiliser les opérations de base sur les listes, les boucles, les conditions et les fonctions pour créer une petite application en ligne de commande.

**Objectif** : Créer un programme Python interactif permettant d’ajouter, de supprimer, de modifier et de visualiser les articles d'une liste de courses.

#### Étape 1 : Initialiser la Liste

Section intitulée « Étape 1 : Initialiser la Liste »

Le programme doit pouvoir démarrer à vide ou avec plusieurs articles saisis d'un coup, séparés par des virgules.

1. Créez une liste vide nommée `liste_courses` pour stocker les articles.
2. Demandez à l’utilisateur s’il souhaite commencer avec une liste d’articles. S’il répond "oui", invitez-le à entrer des articles séparés par des virgules. Utilisez la méthode appropriée pour ajouter ces articles à `liste_courses`.
3. Affichez la liste initiale des articles, qu’ils aient été ajoutés ou non.

#### Étape 2 : Ajouter un Article

Section intitulée « Étape 2 : Ajouter un Article »

L'ajout se fait toujours à la fin de la liste, et l'utilisateur doit voir le résultat sans avoir à redemander l'affichage.

1. Demandez à l’utilisateur de saisir un article à ajouter à la liste.
2. Ajoutez cet article à la liste `liste_courses`.
3. Affichez un message confirmant que l’article a bien été ajouté et montrez la liste mise à jour.

#### Étape 3 : Supprimer un Article

Section intitulée « Étape 3 : Supprimer un Article »

Un article demandé mais absent de la liste est un cas normal d'utilisation, pas une erreur qui doit interrompre le programme.

1. Demandez à l’utilisateur quel article il souhaite retirer de la liste.
2. Vérifiez que cet article est bien présent dans `liste_courses`. Si c’est le cas, supprimez-le. Sinon, affichez un message indiquant que l'article n’est pas dans la liste.
3. Affichez la liste mise à jour après chaque suppression.

#### Étape 4 : Modifier un Article

Section intitulée « Étape 4 : Modifier un Article »

Modifier signifie remplacer une valeur à la position qu'elle occupe déjà : l'ordre de la liste ne doit pas changer.

1. Demandez à l’utilisateur quel article il souhaite modifier.
2. Vérifiez que cet article est bien présent dans `liste_courses`. S’il est présent, demandez à l’utilisateur de saisir la nouvelle valeur pour cet article et mettez la liste à jour.
3. Affichez la liste actualisée après chaque modification.

#### Étape 5 : Afficher la Liste

Section intitulée « Étape 5 : Afficher la Liste »

L'affichage s'adresse à un humain : la numérotation commence donc à 1, alors que les index Python commencent à 0.

1. Ajoutez une option pour permettre à l’utilisateur d’afficher la liste complète de ses courses.
2. Formatez l’affichage pour que chaque article soit précédé de son numéro (ex. "1. Pain", "2. Lait", etc.).

Section intitulée « Étape 6 : Menu Interactif »

Le menu transforme les actions précédentes en programme utilisable : il se réaffiche après chaque opération et ne s'arrête que sur demande explicite.

1. Ajoutez un menu principal qui affiche les options suivantes :

   * "1 : Afficher la liste des courses"
   * "2 : Ajouter un article"
   * "3 : Supprimer un article"
   * "4 : Modifier un article"
   * "5 : Quitter"

2. Faites en sorte que le programme répète ce menu après chaque action, jusqu’à ce que l’utilisateur choisisse de quitter.

#### Étape 7 : Gérer les Erreurs d’Entrée

Section intitulée « Étape 7 : Gérer les Erreurs d’Entrée »

Tout ce qui vient de `input()` est imprévisible. Un article inconnu ou un choix de menu invalide doit produire un message, jamais l'arrêt brutal du programme.

1. Assurez-vous que votre programme peut gérer les erreurs d’entrée courantes :

   * Si l’utilisateur essaie de supprimer ou de modifier un article qui n’est pas dans la liste, affichez un message d’erreur.
   * Si l’utilisateur entre une option de menu invalide, affichez un message d'erreur et affichez de nouveau le menu.

#### Étape 8 : Rendre le Code Plus Lisible avec des Fonctions

Section intitulée « Étape 8 : Rendre le Code Plus Lisible avec des Fonctions »

Regrouper chaque action dans une **fonction** rend le menu lisible et permet de corriger une opération sans toucher au reste du programme.

1. Créez des fonctions pour chaque action (par exemple : `afficher_liste()`, `ajouter_article()`, `supprimer_article()`, etc.).
2. Modifiez votre programme pour qu’il utilise ces fonctions, ce qui le rendra plus lisible et organisé.

## Bonnes pratiques pour travailler avec les listes

Section intitulée « Bonnes pratiques pour travailler avec les listes »

Travailler avec des listes en Python de manière efficace implique de suivre certaines **bonnes pratiques** pour garantir un code optimisé, lisible et évitant les erreurs courantes. Ces pratiques vous aident à écrire un code plus sûr et plus performant.

### Privilégiez les compréhensions de liste pour les opérations simples

Section intitulée « Privilégiez les compréhensions de liste pour les opérations simples »

Les compréhensions de liste sont non seulement plus concises, mais souvent plus rapides que les boucles traditionnelles pour créer ou transformer des listes. Par exemple, pour obtenir une liste de carrés :

```
carres = [x ** 2 for x in range(10)]
```

Cette syntaxe est plus claire et plus efficace que de créer une liste avec une boucle `for`.

### Évitez de modifier une liste pendant son parcours

Section intitulée « Évitez de modifier une liste pendant son parcours »

La modification d'une liste pendant son parcours peut causer des comportements inattendus, en particulier lors de la suppression d'éléments. Si vous avez besoin de transformer une liste, il est souvent préférable de créer une nouvelle liste plutôt que de modifier la liste d'origine :

```
# Mauvaise pratique
for element in ma_liste:
    if element < 10:
        ma_liste.remove(element)

# Bonne pratique : utiliser une compréhension de liste pour filtrer
nouvelle_liste = [element for element in ma_liste if element >= 10]
```

### Utilisez les copies de liste pour préserver l'intégrité de la liste d'origine

Section intitulée « Utilisez les copies de liste pour préserver l'intégrité de la liste d'origine »

Si vous devez conserver la liste d’origine intacte tout en la modifiant temporairement, créez une copie à l'aide de `copy()` ou du slicing `[:]` :

```
ma_liste = [1, 2, 3]
copie = ma_liste[:]  # Ou bien ma_liste.copy()
copie.append(4)
print(ma_liste)  # Affiche [1, 2, 3]
print(copie)     # Affiche [1, 2, 3, 4]
```

Cette pratique est particulièrement importante lorsque vous passez des listes à des fonctions, car Python passe les listes par référence, ce qui peut entraîner des modifications inattendues de la liste originale.

### Attention aux listes imbriquées et aux copies profondes

Section intitulée « Attention aux listes imbriquées et aux copies profondes »

Si vous travaillez avec des listes imbriquées, il est important de savoir que `copy()` ou le slicing `[:]` ne créent qu’une **copie peu profonde** (shallow copy). Cela signifie que les sous-listes ne sont pas copiées indépendamment. Pour créer une **copie profonde** (deep copy) d’une liste imbriquée, utilisez le module `copy` et sa fonction `deepcopy()` :

```
import copy

ma_liste_imbriquee = [[1, 2], [3, 4]]
copie_profonde = copy.deepcopy(ma_liste_imbriquee)
copie_profonde[0][0] = 9
print(ma_liste_imbriquee)  # Affiche [[1, 2], [3, 4]]
print(copie_profonde)      # Affiche [[9, 2], [3, 4]]
```

La copie profonde crée des duplicatas de toutes les sous-listes, préservant ainsi la liste d’origine.

### Optimisez les opérations coûteuses

Section intitulée « Optimisez les opérations coûteuses »

Certaines opérations comme le tri (`sort()`) ou l’inversion (`reverse()`) modifient la liste en place. Si vous souhaitez obtenir une version triée ou inversée sans modifier la liste d'origine, utilisez les fonctions `sorted()` et `reversed()` :

```
ma_liste = [3, 1, 4, 2]
tri_inverse = sorted(ma_liste, reverse=True)
print(ma_liste)       # Affiche [3, 1, 4, 2]
print(tri_inverse)    # Affiche [4, 3, 2, 1]
```

En utilisant `sorted()` et `reversed()`, vous pouvez obtenir une nouvelle version triée ou inversée sans toucher à la liste originale.

### Limitez les conversions entre listes et autres types de données

Section intitulée « Limitez les conversions entre listes et autres types de données »

Python vous permet de convertir des listes en d'autres types, comme des tuples ou des ensembles, mais chaque conversion utilise des ressources. Limitez les conversions inutiles et assurez-vous que la conversion est vraiment nécessaire pour optimiser les performances de votre code :

```
ma_liste = [1, 2, 2, 3]
ensemble = set(ma_liste)  # Conversion pour supprimer les doublons
print(ensemble)  # Affiche {1, 2, 3}
```

Dans cet exemple, la conversion est justifiée pour supprimer les doublons, mais une conversion inutile peut ralentir le programme.

### Utilisez `join()` pour assembler des listes de chaînes de caractères

Section intitulée « Utilisez join() pour assembler des listes de chaînes de caractères »

Si vous travaillez avec des listes de chaînes de caractères que vous devez assembler, `join()` est beaucoup plus performant que de faire des concaténations successives. Par exemple :

```
mots = ["Python", "est", "génial"]
phrase = " ".join(mots)
print(phrase)  # Affiche "Python est génial"
```

En appliquant ces bonnes pratiques, vous pourrez manipuler les listes en Python de manière optimale. Les listes sont un outil puissant et en suivant ces conseils, vous réduirez les risques d’erreurs tout en maximisant les performances de votre code. Les listes permettent une gestion flexible des données, et ces règles couvrent l'essentiel de ce qu'il faut savoir pour les manipuler sans mauvaise surprise.

## Contrôle de connaissances

Section intitulée « Contrôle de connaissances »

Vérifiez que l'essentiel de ce guide est acquis. Les questions portent uniquement sur ce qui vient d'être expliqué ici.

### Contrôle de connaissances

Validez vos connaissances avec ce quiz interactif

**6** questions

**6** min.

**70%** requis

#### Informations

* Le chronomètre démarre au clic sur *Démarrer*
* Questions à choix multiples, vrai/faux et réponses courtes
* Vous pouvez naviguer entre les questions
* Les résultats détaillés sont affichés à la fin

Démarrer le quiz

Lance le quiz et démarre le chronomètre

## À retenir

Section intitulée « À retenir »

* **Création avec des crochets** : `[]` pour une liste vide, `[1, 2, 3]` avec des valeurs, `list(range(10))` pour une séquence.
* **Accès par index** à partir de **0** ; `-1` est le dernier élément ; le **slicing** `[1:4]` extrait une sous-liste.
* **Ajouter/supprimer** : `append`, `insert`, `extend` ; `remove`, `pop`, `del`.
* **Parcourir** avec `for element in ma_liste` ; `enumerate()` donne l'index et la valeur.
* **`sort()` trie en place**, `sorted()` renvoie une nouvelle liste triée sans modifier l'originale.
* **Compréhension de liste** : `[x**2 for x in ma_liste]` remplace une boucle par une expression concise.
* **Copie** : `[:]` ou `copy()` font une copie superficielle ; `copy.deepcopy()` pour les listes imbriquées.

## FAQ : questions fréquentes

Section intitulée « FAQ : questions fréquentes »

Les réponses courtes ci-dessous couvrent les questions les plus recherchées sur les **listes Python**. Chaque exemple est autonome et testé sur **Python 3.12**.

Comment créer une liste en Python ?

Entourez les éléments de crochets : ma\_liste = \[10, 20, 30]. Une liste vide s'écrit \[]. Les éléments peuvent être de types différents. Pour une séquence de nombres, utilisez list(range(10)) qui crée la liste des entiers de 0 à 9.

Comment parcourir une liste en Python ?

La façon la plus simple est la boucle for : for element in ma\_liste. Pour obtenir en même temps l'index et la valeur, utilisez enumerate() : for i, element in enumerate(ma\_liste). Une boucle while avec un compteur reste possible mais moins lisible.

Comment ajouter un élément à une liste en Python ?

append() ajoute un élément à la fin : ma\_liste.append(60). insert(index, valeur) l'insère à une position précise. extend(\[a, b]) ajoute plusieurs éléments d'un coup. Ne confondez pas append (un élément) et extend (plusieurs).

Comment trouver l'index d'un élément dans une liste ?

La méthode index() renvoie la position de la première occurrence : ma\_liste.index(30). Si l'élément est absent, Python lève une ValueError. Pour tester la présence sans erreur, utilisez d'abord l'opérateur in, par exemple if 30 in ma\_liste.

Quelle différence entre sort() et sorted() en Python ?

sort() est une méthode qui trie la liste en place et renvoie None : elle modifie l'originale. sorted() est une fonction qui renvoie une nouvelle liste triée sans toucher à l'originale. Ajoutez reverse=True pour un tri décroissant dans les deux cas.

Comment créer une liste de listes (liste imbriquée) en Python ?

Placez des sous-listes dans une liste : matrice = \[\[1, 2], \[3, 4]]. On accède à un élément avec deux index : matrice\[0]\[1]. Pour aplatir une liste imbriquée en liste simple, utilisez une compréhension : \[x for sous in matrice for x in sous].

## Pour aller plus loin

Section intitulée « Pour aller plus loin »

* [Slicing Python](/docs/developper/programmation/python/slicing/) : maîtriser la notation start:stop:step pour découper vos listes.
* [Dictionnaires Python](/docs/developper/programmation/python/dictionnaire/) : passer de l'accès par position à l'accès par clé nommée.
* [Fonctions Python](/docs/developper/programmation/python/fonctions/) : passer et retourner des listes depuis vos fonctions.

Soutenez-moi !

---

Powered by [curl.md](https://curl.md)