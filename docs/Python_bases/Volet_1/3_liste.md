# Listes : créer, parcourir, trier

**Une liste en Python est une collection ordonnée et modifiable d'éléments, créée avec des crochets : `courses = ["pain", "lait", "oeufs"]`.**

Elle stocke plusieurs valeurs dans une seule variable, de n'importe quel type (nombres, chaînes, objets, voire d'autres listes), et vous pouvez à tout moment **ajouter**, **supprimer** ou **modifier** ses éléments. **C'est la structure de données la plus utilisée en Python.**

## Ce que vous allez apprendre

!!! question "Comment ?"
    - **Créer une liste** vide, pré-remplie ou générée avec `range()`
    - **Accéder aux éléments** par index, index négatif et slicing
    - **Ajouter et supprimer** avec `append`, `insert`, `extend`, `remove`, `pop`, `del`
    - **Parcourir** une liste avec `for`, `enumerate()` et `while`
    - **Trouver, compter et trier** avec `index`, `count`, `sort` et `sorted`
    - **Transformer** une liste avec les compréhensions et gérer les listes imbriquées

## Pourquoi utiliser les listes ?

Les **listes** sont idéales pour stocker des séquences d'éléments liés entre eux, comme des informations de suivi pour un projet, une **liste** de courses, ou encore des données de capteurs dans une application IoT.

En Python, les listes sont simples à manipuler et intuitives, ce qui en fait un choix privilégié pour les développeurs de tous niveaux.

## Créer et initialiser une liste

La création d’une liste en Python est très simple. Les listes se définissent en entourant les éléments par des **crochets `[]`**. Ces éléments peuvent être de tout type : entiers, chaînes de caractères, booléens, voire d'autres listes, rendant les listes Python très flexibles.

<div class="grid cards" markdown>

- **`Créer une liste vide`** : Pour créer une liste sans élément, utilisez simplement des crochets vides `[]`.
- **`Créer une liste avec des valeurs initiales`** : Vous pouvez également initialiser une liste avec des valeurs prédéfinies.
- **`Créer une liste avec des éléments de types différents`** : Une liste en **Python** peut contenir des éléments de types variés, ce qui permet d'imbriquer des données de différents types dans une même collection.
- **`Générer avec` `range()`** : Si vous avez besoin d'une séquence de nombres, vous pouvez utiliser la fonction `range()`, souvent en combinaison avec `list()`.

</div>

=== "liste vide"

    ```py title="liste vide" linenums="1" hl_lines="1"
    ma_liste = [] # (1)!
    ```

    1. Cela initialise une liste vide, prête à être remplie. Une liste vide peut être utile dans de nombreux contextes, par exemple lorsque l’on souhaite collecter des éléments au fur et à mesure dans une boucle.

=== "Avec des valeurs initiales"

    ```py title="valeurs initiales" linenums="1" hl_lines="1"
    ma_liste = [10, 20, 30, 40, 50] # (1)!
    ```

    1. Dans cet exemple, `ma_liste` contient cinq éléments de type entier. Cette méthode est idéale pour les cas où vous connaissez déjà les éléments à ajouter.

=== "Avec des éléments différents"

    ```py title="éléments différents" linenums="1" hl_lines="1"
    ma_liste = [1, "texte", True, 3.14] # (1)!
    ```

    1. Ici, la liste contient un entier, une chaîne de caractères, un booléen et un nombre à virgule flottante. Cette flexibilité permet de regrouper des données diverses dans une seule variable.

=== "Liste avec `range()`"

    ```py title="avec range()" linenums="1" hl_lines="1"
    ma_liste = list(range(10)) # (1)!
    ```

    1. La fonction `range()` génère une séquence de nombres de 0 à 9 que `list()` convertit en liste. 

## Accéder aux éléments d’une liste

Une fois qu'une liste est créée, vous devez savoir comment accéder à ses éléments pour les utiliser ou les modifier. Les listes Python utilisent l'**indexation** pour accéder à chaque élément.

- Les listes sont des séquences **indexées** en Python, ce qui signifie que chaque élément possède une position dans la liste, appelée **index**. L’indexation commence à `0`, donc le premier élément d’une liste est situé à l’index `0`, le deuxième à l’index `1` et ainsi de suite.
- Python permet aussi d’accéder aux éléments d’une liste en utilisant des **indices négatifs**, ce qui est particulièrement utile pour accéder aux éléments depuis la fin de la liste. L'index `-1` correspond au dernier élément, `-2` à l'avant-dernier et ainsi de suite.
  
=== "Indexation de base"

    ```py title="base" linenums="1" hl_lines="2 3"
    ma_liste = [10, 20, 30, 40, 50]
    print(ma_liste[0])  # Affiche 10
    print(ma_liste[2])  # Affiche 30
    ```

=== "Utilisation de l'indexation négative"

    ```py title="Négative" linenums="1" hl_lines="2 3"
    ma_liste = [10, 20, 30, 40, 50]
    print(ma_liste[-1])  # Affiche 50
    print(ma_liste[-2])  # Affiche 40
    ```

### Extraire une sous-liste avec le slicing

Le [**slicing**](7_slicing.md) permet de sélectionner une partie de la liste (une sous-liste) (voir cours dédié). Cette technique est particulièrement utile pour obtenir une série d'éléments situés à des indices consécutifs.

!!! note "Note"
    un cours est dédié au slicing est disponible pour vous permettre d'appronfondir cette notion de Python.

=== "Slicing"

    ```py title="Slicing de base" linenums="1"
    sous_liste = ma_liste[1:4]
    print(sous_liste)  # Affiche [20, 30, 40]
    ```

=== "Utilisation du pas"

    ```py title="Slicing avec pas" linenums="1"
    sous_liste = ma_liste[0:5:2]
    print(sous_liste)  # (1)!
    ```

    1. En ajoutant un troisième argument au slicing, vous pouvez spécifier un **pas** pour sauter des éléments. Avec le slicing `ma_liste[0:5:2]`, on sélectionne les éléments de la liste en sautant un élément sur deux.

## Ajouter et supprimer des éléments

Python offre différentes méthodes pour **ajouter** ou **supprimer** des éléments d’une liste, rendant la modification de listes très flexible.

### Ajouter un élément avec `append()`

La méthode `append()` ajoute un **élément à la fin** de la liste :

```py linenums="1"
ma_liste.append(60)
print(ma_liste)  # Affiche [10, 20, 30, 40, 50, 60]
```

### Insérer un élément à une position spécifique avec `insert()`

Pour insérer un élément à une position précise, utilisez `insert(index, élément)` :

```py linenums="1"
ma_liste.insert(1, 15)
print(ma_liste)  # Affiche [10, 15, 20, 30, 40, 50, 60]
```

### Ajouter plusieurs éléments avec `extend()`

Pour ajouter plusieurs éléments en une fois, `extend()` est idéal :

```py linenums="1"
ma_liste.extend([70, 80])
print(ma_liste)  # Affiche [10, 15, 20, 30, 40, 50, 60, 70, 80]
```

### Supprimer un élément avec `remove()`

La méthode `remove()` supprime la **première occurrence** d'un élément :

```py linenums="1"
ma_liste.remove(15)
print(ma_liste)  # Affiche [10, 20, 30, 40, 50, 60, 70, 80]
```

### Supprimer un élément avec `pop()`

`pop()` supprime un élément à une **position donnée** et le retourne. Si aucun index n'est précisé, il retire et retourne le dernier élément :

```py linenums="1"
dernier_element = ma_liste.pop()
print(dernier_element)  # Affiche 80
print(ma_liste)         # Affiche [10, 20, 30, 40, 50, 60, 70]
```

### Supprimer un élément avec `del`

L’instruction `del` permet de supprimer un élément par son index, ou même un groupe d'éléments avec le slicing :

```py linenums="1"
del ma_liste[0]
print(ma_liste)  # Affiche [20, 30, 40, 50, 60, 70]

del ma_liste[1:3]
print(ma_liste)  # Affiche [20, 50, 60, 70]
```

## Modifier les éléments d’une liste

Les listes en Python sont **modifiables** (ou mutables), ce qui signifie que vous pouvez changer la valeur des éléments existants.

### Modifier un élément spécifique

Pour modifier un élément, accédez à sa position avec son index et assignez-lui une nouvelle valeur :

```py linenums="1"
ma_liste[1] = 45
print(ma_liste)  # Affiche [20, 45, 60, 70]
```

### Modifier plusieurs éléments avec le slicing

Vous pouvez utiliser le slicing pour modifier plusieurs éléments à la fois :

```py linenums="1"
ma_liste[1:3] = [35, 55]
print(ma_liste)  # Affiche [20, 35, 55, 70]
```

### Ajouter ou supprimer des éléments avec le slicing

Le slicing permet également d’ajouter ou de supprimer des éléments en une opération :

```py linenums="1"
ma_liste[2:2] = [40, 50] # (1)!
print(ma_liste)  # Affiche [20, 35, 40, 50, 55, 70]
```

1. Ici, `40` et `50` sont insérés à l’index `2`.

## Fonctions intégrées utiles pour les listes

Python propose de nombreuses **fonctions intégrées** pour manipuler les listes de manière efficace. Ces fonctions permettent d’obtenir des informations sur une liste ou d’effectuer des opérations courantes comme le comptage, le tri ou l'inversion des éléments.

### Longueur de la liste avec `len()`

La fonction `len()` est utilisée pour obtenir le **nombre d'éléments** présents dans une liste, ce qui peut être pratique dans des boucles ou pour vérifier si une liste est vide :

```py linenums="1"
ma_liste = [10, 20, 30, 40, 50] # (1)!
print(len(ma_liste))  # Affiche 5
```

1. Ici, `len(ma_liste)` renvoie `5` car la liste contient cinq éléments.

### Trouver la position d'un élément avec `index()`

La méthode `index()` permet de **trouver la première position** d'un élément spécifique dans une liste. Si l'élément n'est pas trouvé, Python génère une erreur `ValueError` :

```py linenums="1"
position = ma_liste.index(30) # (1)!
print(position)  # Affiche 2
```

1. `index()` renvoie `2` car l'élément `30` se trouve à l’index `2` dans la liste.

### Vérifier la présence d'un élément avec `in`

Vous pouvez utiliser l'opérateur **`in`** pour vérifier si un élément existe dans une liste. Cela renvoie `True` si l'élément est trouvé et `False` sinon :

```py linenums="1"
print(20 in ma_liste)  # Affiche True
print(60 in ma_liste)  # Affiche False
```

### Compter les occurrences d'un élément avec `count()`

La méthode `count()` permet de **compter le nombre d'occurrences** d'un élément spécifique dans la liste. Cela peut être utile pour analyser des données ou trouver les doublons :

```py linenums="1"
ma_liste = [10, 20, 20, 30, 20] # (1)!
print(ma_liste.count(20))  # Affiche 3
```

1. `count()` retourne `3` car le nombre `20` apparaît trois fois dans la liste `ma_liste`.

### Trier une liste avec `sort()`

La méthode `sort()` trie les éléments d'une liste dans **l'ordre croissant** par défaut, mais elle peut également trier en ordre décroissant en utilisant l’argument `reverse=True` :

```py linenums="1"
ma_liste = [30, 10, 20, 50, 40]
ma_liste.sort()
print(ma_liste)  # Affiche [10, 20, 30, 40, 50]

ma_liste.sort(reverse=True)
print(ma_liste)  # Affiche [50, 40, 30, 20, 10]
```

!!! warning "Attention"
    Le tri est fait en place, ce qui signifie que la liste d'origine est modifiée. Si vous souhaitez conserver la liste initiale, utilisez la fonction `sorted()` pour créer une nouvelle liste triée.

### Inverser une liste avec `reverse()`

La méthode `reverse()` permet d’**inverser l'ordre des éléments** dans une liste. Contrairement à `sort()`, cette méthode ne trie pas mais retourne simplement les éléments dans l'ordre opposé :

```py linenums="1"
ma_liste.reverse()
print(ma_liste)  # Affiche [10, 20, 30, 40, 50] dans l’ordre inverse
```

## Boucles et itérations sur une liste

Parcourir les éléments d’une liste est une opération fréquente en Python, notamment pour appliquer des opérations à chaque élément. Cette section vous montre comment utiliser les boucles pour **itérer** sur les éléments d’une liste.

### Parcourir une liste avec une boucle `for`

La manière la plus simple et la plus courante de parcourir une liste est d’utiliser une boucle `for`. Elle vous permet d’accéder à chaque élément de la liste :

```py linenums="1"
ma_liste = [10, 20, 30, 40, 50]
for element in ma_liste:
    print(element) # (1)!
```

1. chaque élément de `ma_liste` est affiché un par un. C’est la méthode privilégiée pour des opérations simples.

### Utiliser `enumerate()` pour obtenir les index et les éléments

Parfois, vous avez besoin de l’**index** de chaque élément en plus de sa valeur. Dans ce cas, utilisez la fonction `enumerate()` qui vous permet de récupérer à la fois l'index et l'élément :

```py linenums="1"
for index, element in enumerate(ma_liste):
    print(f"Index {index} : {element}")
```

!!! note "Note"
    `enumerate()` renvoie des couples `index, valeur` pour chaque élément de la liste, ce qui est pratique dans les cas où la position de l’élément est importante pour le traitement.

### Parcourir une liste avec une boucle `while`

Une autre méthode pour parcourir une liste est d’utiliser une boucle `while`. Elle peut être utile si vous voulez parcourir la liste jusqu’à ce qu’une condition spécifique soit remplie :

```py linenums="1"
index = 0
while index < len(ma_liste):
    print(ma_liste[index])
    index += 1 # (1)!
```

1. Nous utilisons un **compteur** `index` pour accéder aux éléments de `ma_liste` jusqu'à ce que tous les éléments aient été parcourus.

## Listes imbriquées (listes de listes)

Les **listes imbriquées** sont des listes qui contiennent d'autres listes comme éléments. Elles permettent de créer des structures de données plus complexes, comme des matrices ou des tableaux multidimensionnels.

### Créer une liste imbriquée

Pour créer une liste imbriquée, il suffit d'inclure des sous-listes au sein d'une liste principale :

```py linenums="1"
ma_liste = [[1, 2, 3], [4, 5, 6], [7, 8, 9]] # (1)!
```

1. Ici, `ma_liste` est une liste de trois sous-listes, chacune contenant trois éléments.

### Accéder aux éléments d'une liste imbriquée

Pour accéder aux éléments d'une liste imbriquée, vous utiliserez deux niveaux d'indexation. Le premier index sélectionne la sous-liste, le second sélectionne l'élément dans cette sous-liste.

```py linenums="1"
print(ma_liste[0])      # (1)! 
print(ma_liste[0][1])   # (2)!
```

1. `ma_liste[0]` renvoie la première sous-liste `[1, 2, 3]`
2. `ma_liste[0][1]` renvoie le deuxième élément de cette sous-liste, soit `2`.

### Parcourir une liste imbriquée avec des boucles

Pour parcourir tous les éléments d'une liste imbriquée, utilisez des **boucles imbriquées** : une première boucle pour parcourir les sous-listes et une seconde pour parcourir les éléments de chaque sous-liste.

```py linenums="1"
for sous_liste in ma_liste:
    for element in sous_liste:
        print(element)    # (1)! 
```

1. Chaque `sous_liste` est parcourue dans la boucle externe et chaque `element` dans la boucle interne.

### Utiliser des compréhensions de liste avec des listes imbriquées

Les **compréhensions de liste** peuvent être imbriquées pour manipuler des listes imbriquées de manière concise.

Par exemple, pour aplatir une liste imbriquée en une liste simple, on peut s'y prendre de maniere basique ou par les **compréhensions de liste**. Dans cet exemple, chaque `element` est extrait de chaque `sous_liste` pour créer une liste aplanie, `aplatie`.

=== "Basique"

    ```py title="Basique" linenums="1"
    aplatie = []

    for sous_liste in ma_liste_imbriquee:
        for element in sous_liste:
            aplatie.append(element)

    # Explication :
    #    On initialise une liste vide aplatie.
    #    On parcourt chaque sous_liste de ma_liste_imbriquee.
    #    On ajoute chaque element à aplatie avec .append().
    ```

=== "compréhensions de liste"

    ```py linenums="1" hl_lines="2"
    ma_liste_imbriquee = [[1, 2, 3], [4, 5], [6, 7, 8]]
    aplatie = [element for sous_liste in ma_liste_imbriquee for element in sous_liste]
    print(aplatie)  # Affiche [1, 2, 3, 4, 5, 6, 7, 8]
    ```

## Les compréhensions de liste

Les **compréhensions de liste** permettent de créer de nouvelles listes de manière concise et lisible. Elles sont particulièrement utiles pour effectuer des transformations ou des filtrages rapides.

### Syntaxe de base des compréhensions de liste

La syntaxe de base d'une compréhension de liste consiste en une **expression** suivie d'une boucle `for`.

Par exemple, pour créer une liste des carrés des éléments d’une liste existante :

```py linenums="1" hl_lines="2"
ma_liste = [1, 2, 3, 4, 5]
carres = [x ** 2 for x in ma_liste]
print(carres)  # Affiche [1, 4, 9, 16, 25]
```

### Utiliser des conditions dans les compréhensions de liste

Les compréhensions de liste peuvent inclure des **conditions** pour filtrer les éléments :

```py linenums="1" hl_lines="1"
pairs = [x for x in ma_liste if x % 2 == 0] # (1)!
print(pairs)  # Affiche [2, 4]
```

1. Ici, seuls les éléments pairs de `ma_liste` sont inclus dans la nouvelle liste `pairs`.

### Compréhensions de liste imbriquées

Les compréhensions de liste imbriquées permettent de manipuler les listes imbriquées de manière concise.

Par exemple, pour obtenir les carrés des éléments d’une liste imbriquée :

```py linenums="1"
ma_liste_imbriquee = [[1, 2], [3, 4]]
carres = [[x ** 2 for x in sous_liste] for sous_liste in ma_liste_imbriquee]
print(carres)  # Affiche [[1, 4], [9, 16]]
```

!!! success "Résultat"
    Chaque sous-liste est parcourue pour calculer les carrés des éléments.

## Méthodes avancées sur les listes

Enfin, Python propose des méthodes avancées pour copier, fusionner et transformer les listes de manière efficace, notamment avec `map()` et `filter()`.

<div class="grid cards" markdown>

- **`Copier une liste`** : Pour créer une copie d’une liste, vous pouvez utiliser `copy()` ou le slicing `[:]`
- **`Fusionner des listes`** : Pour fusionner deux listes, utilisez l'opérateur `+` ou la méthode `extend()`. La différence est importante : `+` construit une **nouvelle liste** et laisse les deux originales intactes, alors que `extend()` modifie la liste sur laquelle vous l'appelez.
- **`map()`** : applique une fonction à chaque élément d’une liste
- **`filter()`** : sélectionne les éléments répondant à une condition
  
</div>

=== "Copier une liste"

    ```py linenums="1"
    ma_liste = [1, 2, 3]
    copie = ma_liste.copy()
    ```

=== "Fusionner des listes"

    ```py linenums="1"
    fusion = liste1 + liste2
    ```

=== "Utiliser `map()` et `filter()`"

    ```py title="Tant que" linenums="1" hl_lines="2 4"
    ma_liste = [1, 2, 3]
    carres = list(map(lambda x: x ** 2, ma_liste))
    pairs = list(filter(lambda x: x % 2 == 0, ma_liste))
    ```

## Bonnes pratiques pour travailler avec les listes

Travailler avec des listes en Python de manière efficace implique de suivre certaines **bonnes pratiques** pour garantir un code optimisé, lisible et évitant les erreurs courantes. Ces pratiques vous aident à écrire un code plus sûr et plus performant.

### Privilégiez les compréhensions de liste pour les opérations simples

Les compréhensions de liste sont non seulement plus concises, mais souvent plus rapides que les boucles traditionnelles pour créer ou transformer des listes. Par exemple, pour obtenir une liste de carrés :

```py linenums="1"
carres = [x ** 2 for x in range(10)]
```

!!! note "Note"
    Cette syntaxe est plus claire et plus efficace que de créer une liste avec une boucle `for`.

### Évitez de modifier une liste pendant son parcours

La modification d'une liste pendant son parcours peut causer des comportements inattendus, en particulier lors de la suppression d'éléments. Si vous avez besoin de transformer une liste, il est souvent préférable de créer une nouvelle liste plutôt que de modifier la liste d'origine :

```py linenums="1"
# Mauvaise pratique
for element in ma_liste:
    if element < 10:
        ma_liste.remove(element)

# Bonne pratique : utiliser une compréhension de liste pour filtrer
nouvelle_liste = [element for element in ma_liste if element >= 10]
```

### Utilisez les copies de liste pour préserver l'intégrité de la liste d'origine

Si vous devez conserver la liste d’origine intacte tout en la modifiant temporairement, créez une copie à l'aide de `copy()` ou du slicing `[:]` :

```py linenums="1"
ma_liste = [1, 2, 3]
copie = ma_liste[:]  # Ou bien ma_liste.copy()
copie.append(4)
print(ma_liste)  # Affiche [1, 2, 3]
print(copie)     # Affiche [1, 2, 3, 4]
```

!!! note "Note" 
    Cette pratique est particulièrement importante lorsque vous passez des listes à des fonctions, car Python passe les listes par référence, ce qui peut entraîner des modifications inattendues de la liste originale.

### Attention aux listes imbriquées et aux copies profondes

Si vous travaillez avec des listes imbriquées, il est important de savoir que `copy()` ou le slicing `[:]` ne créent qu’une **copie peu profonde** (shallow copy). Cela signifie que les sous-listes ne sont pas copiées indépendamment. Pour créer une **copie profonde** (deep copy) d’une liste imbriquée, utilisez le module `copy` et sa fonction `deepcopy()` :

```py linenums="1"
import copy

ma_liste_imbriquee = [[1, 2], [3, 4]]
copie_profonde = copy.deepcopy(ma_liste_imbriquee)
copie_profonde[0][0] = 9
print(ma_liste_imbriquee)  # Affiche [[1, 2], [3, 4]]
print(copie_profonde)      # Affiche [[9, 2], [3, 4]]
```

!!! note "Note"
    La copie profonde crée des duplicatas de toutes les sous-listes, préservant ainsi la liste d’origine.

### Optimisez les opérations coûteuses

Certaines opérations comme le tri (`sort()`) ou l’inversion (`reverse()`) modifient la liste en place. Si vous souhaitez obtenir une version triée ou inversée sans modifier la liste d'origine, utilisez les fonctions `sorted()` et `reversed()` :

```py linenums="1"
ma_liste = [3, 1, 4, 2]
tri_inverse = sorted(ma_liste, reverse=True)
print(ma_liste)       # Affiche [3, 1, 4, 2]
print(tri_inverse)    # Affiche [4, 3, 2, 1]
```

!!! note "Note"
    En utilisant `sorted()` et `reversed()`, vous pouvez obtenir une nouvelle version triée ou inversée sans toucher à la liste originale.

### Limitez les conversions entre listes et autres types de données

Python vous permet de convertir des listes en d'autres types, comme des tuples ou des ensembles, mais chaque conversion utilise des ressources. Limitez les conversions inutiles et assurez-vous que la conversion est vraiment nécessaire pour optimiser les performances de votre code :

```py linenums="1"
ma_liste = [1, 2, 2, 3]
ensemble = set(ma_liste)  # Conversion pour supprimer les doublons
print(ensemble)  # Affiche {1, 2, 3}
```

!!! note "Note"
    la conversion est justifiée pour supprimer les doublons, mais une conversion inutile peut ralentir le programme.

### Utilisez `join()` pour assembler des listes de chaînes de caractères

Si vous travaillez avec des listes de chaînes de caractères que vous devez assembler, `join()` est beaucoup plus performant que de faire des concaténations successives. Par exemple :

```py linenums="1"
mots = ["Python", "est", "génial"]
phrase = " ".join(mots)
print(phrase)  # Affiche "Python est génial"
```

!!! success "Avec ces bonnes pratiques"
    Vous pourrez manipuler les listes en Python de manière optimale. Les listes sont un outil puissant et en suivant ces conseils, vous réduirez les risques d’erreurs tout en maximisant les performances de votre code. Les listes permettent une gestion flexible des données, et ces règles couvrent l'essentiel de ce qu'il faut savoir pour les manipuler sans mauvaise surprise.

## À retenir

!!! example "A retenir"
    - **Création avec des crochets** : `[]` pour une liste vide, `[1, 2, 3]` avec des valeurs, `list(range(10))` pour une séquence.
    - **Accès par index** à partir de **0** ; `-1` est le dernier élément ; le **slicing** `[1:4]` extrait une sous-liste.
    - **Ajouter/supprimer** : `append`, `insert`, `extend` ; `remove`, `pop`, `del`.
    - **Parcourir** avec `for element in ma_liste` ; `enumerate()` donne l'index et la valeur.
    - **`sort()` trie en place**, `sorted()` renvoie une nouvelle liste triée sans modifier l'originale.
    - **Compréhension de liste** : `[x**2 for x in ma_liste]` remplace une boucle par une expression concise.
    - **Copie** : `[:]` ou `copy()` font une copie superficielle ; `copy.deepcopy()` pour les listes imbriquées.

## Exercices pratiques

### 1er TP de mise en pratique

- [X] La création de scripts Python avec un shebang.
- [X] L'utilisation de commentaires pour documenter le code.
- [X] La manipulation de variables et de types de données (les listes).
- [X] L'utilisation d'opérations mathématiques et logiques de base.

Veuillez réaliser le TP dont l'ennoncé se trouve [ici](TP_1.md)
