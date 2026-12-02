# Fonctions Python : définir, paramètres et return (def)

---

**Une fonction Python est un bloc de code nommé et réutilisable, défini avec le mot-clé `def`, qui prend éventuellement des paramètres et renvoie un résultat avec `return`.** Elle vous permet de donner un nom à une série d'actions et de les réutiliser au lieu de répéter le même code. Imaginez expliquer comment préparer un café : au lieu de redonner toute la procédure, vous dites simplement « prépare un café ».

## Ce que vous allez apprendre

!!! question "Comment ?"
    - **Définir une fonction** avec `def` et l'appeler
    - **Passer des informations** via des paramètres, avec ou sans valeur par défaut
    - **Récupérer un résultat** avec `return` (et comprendre `None`)
    - **Accepter un nombre variable d'arguments** avec `*args` et `**kwargs`
    - **Écrire des fonctions courtes** avec `lambda` et les annoter de types
    - **Appliquer les bonnes pratiques** : docstrings, pas d'effet de bord, pas de défaut mutable

## Qu'est-ce qu'une fonction ?

Pensez à une fonction comme à une **machine** : vous lui donnez quelque chose en **entrée**, elle fait son travail, et vous récupérez un **résultat en sortie**. Parfois, elle peut juste faire une **action** sans rien vous rendre.

En Python, une fonction ressemble à ceci :

```py linenums="1"
def nom_de_la_fonction():
    # Ce que fait la fonction
    print("Hello !")
```

Le mot `def` dit à Python : "Je vais créer une **nouvelle fonction**". Après, vous choisissez un **nom** (ici `nom_de_la_fonction`), puis vous mettez des **parenthèses** `()`.

```py title="Une fonction qui dit bonjour" linenums="1"
def dire_bonjour():
    print("Bonjour ! Comment allez-vous ?")
```

Pour utiliser cette fonction (on dit **l'appeler**), écrivez simplement :

```py linenums="1"
dire_bonjour()  # Affiche "Bonjour ! Comment allez-vous ?"
```

Vous venez de créer votre **première fonction** et de l'**exécuter**.

## Donner des informations à vos fonctions

Souvent, vos fonctions ont besoin d'**informations** pour travailler. C'est comme quand vous demandez à quelqu'un de vous préparer un sandwich : vous devez préciser quel type de **pain** et quelle **garniture** vous voulez.

!!! info "Info"
    En programmation, ces informations s'appellent des **paramètres** (quand vous définissez la fonction) et des **arguments** (quand vous l'utilisez).

### Fonction avec un paramètre

```py linenums="1"
def dire_bonjour_a(nom):
    print(f"Bonjour, {nom} !")

# Utilisation
dire_bonjour_a("Alice")  # Affiche "Bonjour, Alice !"
dire_bonjour_a("Bob")    # Affiche "Bonjour, Bob !"
```

Ici, `nom` est le **paramètre** (la "case vide" dans votre fonction), et "Alice" ou "Bob" sont les **arguments** (les **valeurs** que vous donnez).

### Paramètres avec valeurs par défaut

Parfois, vous voulez que votre fonction fonctionne même si on ne lui donne pas toutes les **informations**. C'est comme avoir une recette avec des **ingrédients optionnels** :

```py linenums="1"
def dire_bonjour_a(nom="cher ami"):
    print(f"Bonjour, {nom} !")

dire_bonjour_a("Marie")  # Affiche "Bonjour, Marie !"
dire_bonjour_a()         # Affiche "Bonjour, cher ami !"
```

Si vous ne précisez pas de nom, la fonction utilise "cher ami" comme **valeur par défaut**.

## Récupérer un résultat de vos fonctions

Jusqu'à présent, nos fonctions ne font qu'afficher du texte. Mais souvent, vous voulez qu'elles vous **rendent** un **résultat** que vous pouvez utiliser ailleurs. C'est comme utiliser une **calculatrice** : vous appuyez sur des boutons et elle vous donne un résultat.

Le mot magique pour cela est `return` :

```py linenums="1"
def additionner(a, b):
    resultat = a + b
    return resultat

# Utilisation
ma_somme = additionner(5, 3)
print(ma_somme)  # Affiche 8

# Ou directement
print(additionner(10, 7))  # Affiche 17
```

!!! important "Important" 
    Si votre fonction n'a pas de `return`, elle renvoie automatiquement `None` (c'est comme si elle ne rendait rien).

## Exemple pratique : créer une calculatrice simple

Maintenant que vous connaissez les **bases**, créons quelques **fonctions utiles** :

```py linenums="1"
def calculer_aire_rectangle(longueur, largeur):
    """Calcule l'aire d'un rectangle"""
    aire = longueur * largeur
    return aire

def est_nombre_pair(nombre):
    """Vérifie si un nombre est pair"""
    if nombre % 2 == 0:
        return True
    else:
        return False

# Utilisation
print(calculer_aire_rectangle(5, 3))  # Affiche 15
print(est_nombre_pair(4))              # Affiche True
print(est_nombre_pair(7))              # Affiche False
```

Ces fonctions sont **utiles** car vous pouvez les **réutiliser** partout dans votre programme sans **réécrire le code**.

## Variable locale ou globale

En Python, une variable peut être locale ou globale selon l’endroit où elle est déclarée et utilisée

### Variable globale

Une variable globale est déclarée en dehors d’une fonction. Elle peut être lue depuis une fonction.

```py linenums="1"
x = 10  # Variable globale

def afficher():
    print(x)

afficher()  # Affiche 10
print(x)    # Affiche 10
```

!!! note "Note"
    Ici, x est globale : elle est accessible dans la fonction afficher() et en dehors.

### Variable locale

Une variable locale est déclarée à l’intérieur d’une fonction. Elle est utilisable uniquement dans cette fonction.

```py linenums="1"
def afficher():
    x = 20  # Variable locale
    print(x)

afficher()  # Affiche 20
print(x)    # Erreur : x n'est pas définie ici
```

!!! note "Note"
    Ici, x existe seulement à l’intérieur de afficher().

### Modifier une variable globale avec `global`

Si vous voulez modifier une variable globale à l’intérieur d’une fonction, utilisez le mot-clé `global`.

```py linenums="1"
x = 10

def modifier():
    global x
    x = 30

modifier()
print(x)  # Affiche 30
```

!!! note "Note"
    Sans global, l'affectation x = 30 créerait une variable locale au lieu de modifier la variable globale.

## Concepts avancés (optionnels pour débuter)

Les sections suivantes couvrent des concepts plus avancés. Vous pouvez les explorer une fois que vous maîtrisez les bases ci-dessus.

### Les fonctions imbriquées

En **Python**, il est possible de définir une **fonction** à l'intérieur d'une autre. Cela peut être utile pour encapsuler une logique spécifique ou créer des **closures**.

> Les fonctions imbriquées sont particulièrement utiles quand vous avez besoin de **créer des fonctions spécialisées** qui n'existent que dans un contexte précis. Elles permettent d'**organiser le code** en gardant des fonctions auxiliaires proches de la fonction principale qui les utilise.

Un cas typique est la **création de fonctions personnalisées** selon des paramètres, comme construire différents types de calculatrices ou de validateurs. Elles sont également essentielles pour implémenter des **décorateurs personnalisés** et créer des **closures** qui mémorisent des valeurs de leur environnement parent.

```py title="Exemple de fonction imbriquée" linenums="1"
def operation(arithmetique):
    def addition(a, b):
        return a + b
    def soustraction(a, b):
        return a - b
    if arithmetique == "addition":
        return addition
    else:
        return soustraction

fonction_calc = operation("addition")
print(fonction_calc(10, 5))  # Affiche 15
```

### Les fonctions courtes (lambda) - Version simplifiée

Parfois, vous avez besoin d'une fonction très simple pour une tâche rapide. Au lieu d'écrire une fonction complète, vous pouvez utiliser ce qu'on appelle une **lambda** :

```py linenums="1"
# Au lieu d'écrire :
def multiplier(x, y):
    return x * y

# Vous pouvez écrire :
multiplier = lambda x, y: x * y

print(multiplier(4, 5))  # Affiche 20
```

!!! tip "Quand utiliser lambda ?"
    Pour des fonctions très simples d'une seule ligne. C'est comme utiliser une calculatrice de poche au lieu d'installer un logiciel complet.

> Les fonctions lambda sont idéales pour les **opérations de transformation rapides** sur des collections de données, notamment avec les fonctions `map()`, `filter()` et `sorted()`. Elles permettent d'éviter de créer des fonctions nommées pour des **calculs ponctuels et simples**.

Elles sont particulièrement appréciées dans le **traitement de données** (tri personnalisé, filtrage, transformations mathématiques) et dans la **programmation fonctionnelle**. 

!!! note "Note"
    Les lambdas excellent aussi comme **fonctions de rappel** (callbacks) dans les interfaces graphiques ou les API qui attendent une fonction simple en paramètre.

!!! tip "Conseil pour débuter"
    Ne vous préoccupez pas trop des lambdas au début. Les fonctions normales avec `def` sont plus claires et suffisantes.

### Les arguments variables (\*args et \*\*kwargs)

Pour créer des **fonctions** acceptant un nombre variable d'arguments, on utilise `*args` pour les arguments positionnels (selon leur ordre) et `**kwargs` pour les arguments nommés (par le nom du paramètre).

> Les arguments variables sont essentiels pour créer des **fonctions flexibles** qui peuvent traiter un nombre indéterminé de paramètres.

<div class="grid cards" markdown>

- **`*args`** est parfait pour des fonctions comme `somme()`, `maximum()`, ou `concatener()` où vous ne savez pas à l'avance combien de valeurs vous allez recevoir.
- **`**kwargs`** est indispensable pour créer des **fonctions de configuration** où vous voulez accepter des options nommées variées, ou pour **transmettre des paramètres** à d'autres fonctions.
  
</div>

> Ces mécanismes sont couramment utilisés dans les **frameworks web**, les **APIs**, et pour créer des **wrappers** autour de fonctions existantes.

=== "Exemple avec `*args`"
    ```py linenums="1"
    def somme(*nombres):
        total = 0
        for nombre in nombres:
            total += nombre
        return total
    print(somme(1, 2, 3, 4))  # Affiche 10
    ```

=== "Exemple avec `**kwargs`"
    ```py linenums="1"
    def afficher_infos(**infos):
        for cle, valeur in infos.items():
            print(f"{cle} : {valeur}")
    afficher_infos(nom="Alice", age=30, ville="Paris")
    # Affiche :
    # nom : Alice
    # age : 30
    # ville : Paris
    ```

### Les annotations de type

Depuis **Python 3.5**, il est possible d'ajouter des **annotations de type** aux paramètres et au type de retour des fonctions. Cela améliore la lisibilité du code et facilite la maintenance.

```py title="Exemple d'annotations de type" linenums="1"
def saluer(nom: str) -> None:
    print(f"Bonjour, {nom} !")
```

Ces annotations sont informatives et n'affectent pas l'exécution du programme.

### Les fonctions récursives

Une **fonction récursive** est une fonction qui s'appelle elle-même. C'est utile pour résoudre des problèmes pouvant être décomposés en sous-problèmes similaires.

!!! note "Note"
    La récursivité est naturelle pour traiter des **structures hiérarchiques** comme les arbres de fichiers, les menus imbriqués, ou les structures de données arborescentes. Elle excelle dans la résolution de **problèmes mathématiques** (factorielles, suites de Fibonacci, calculs combinatoires) et les **algorithmes de tri** (tri rapide, tri fusion).

Les fonctions récursives sont également utiles pour **parcourir des structures complexes** dont la profondeur n'est pas connue à l'avance, comme analyser du JSON imbriqué ou naviguer dans des répertoires avec des sous-dossiers. Cependant, attention aux **performances** et aux **limites de récursion** pour de grandes données.

```py title="Exemple de fonction récursive pour calculer la factorielle" linenums="1"
def factorielle(n):
    if n == 0:
        return 1
    else:
        return n * factorielle(n - 1)

print(factorielle(5))  # Affiche 120
```

## Bonnes pratiques pour écrire des fonctions en Python

Pour écrire des **fonctions** efficaces et maintenables en **Python**, il est important de suivre certaines bonnes pratiques. Ces principes améliorent la lisibilité du code, facilitent la collaboration entre développeurs et réduisent les risques d'erreurs.

### Nommer les fonctions de manière claire et descriptive

Les noms de fonctions doivent refléter précisément leur rôle. Un nom clair permet de comprendre rapidement ce que fait la fonction sans avoir à lire son code interne.

**Exemple :**

```py linenums="1"
def calculer_moyenne(notes):
    return sum(notes) / len(notes)
```

### Garder les fonctions courtes et spécifiques

Une fonction doit accomplir **une seule tâche ou fonctionnalité spécifique**. Cela facilite la compréhension, le test et la maintenance du code.

Au lieu de créer une fonction qui effectue plusieurs opérations, il est préférable de la diviser en fonctions plus petites.

```py title="Exemple" linenums="1"
def lire_donnees(fichier):
    # Code pour lire les données
    pass

def analyser_donnees(donnees):
    # Code pour analyser les données
    pass

def afficher_resultats(resultats):
    # Code pour afficher les résultats
    pass
```

### Utiliser les docstrings pour documenter les fonctions

Les **docstrings** sont des chaînes de caractères placées immédiatement après la définition d'une fonction pour la documenter. Elles permettent d'expliquer le rôle de la fonction, ses **paramètres**, ses valeurs de retour et d'autres informations utiles. En **Python**, les docstrings sont accessibles via l'attribut `__doc__` de la fonction ou avec la fonction `help()`.

```py title="Exemple de docstring" linenums="1" hl_lines="2-8"
def additionner(a, b):
    """
    Additionne deux nombres et renvoie le résultat.

    :param a: Le premier nombre à additionner.
    :param b: Le second nombre à additionner.
    :return: La somme de a et b.
    """
    return a + b
```

Dans cet exemple, la docstring explique ce que fait la fonction `additionner`, décrit les **paramètres** `a` et `b` et indique ce que la fonction **retourne**. Cette documentation est précieuse pour les autres développeurs ou pour soi-même lors de la maintenance du code.

Pour consulter la docstring, il est possible d'utiliser `help()` :

```py linenums="1"
help(additionner)
```

!!! success "Résultat"
    ```py linenums="1"
    Help on function additionner in module __main__:

    additionner(a, b)
        Additionne deux nombres et renvoie le résultat.

        :param a: Le premier nombre à additionner.
        :param b: Le second nombre à additionner.
        :return: La somme de a et b.
    ```

!!! tip "Bonnes pratiques pour les docstrings"
    - Commencer par une phrase courte résumant le rôle de la fonction.
    - Décrire les **paramètres** et les valeurs de retour de manière claire.
    - Utiliser un style cohérent, comme le format reStructuredText ou Google Docstrings.
    - Éviter les informations redondantes ou évidentes.
    - Mettre à jour la docstring si la fonction est modifiée.
    - Les docstrings peuvent également être utilisées par des outils de génération de documentation automatique, ce qui facilite la création de documents complets sur le code.

### Éviter les effets de bord

Une fonction doit idéalement être pure, c'est-à-dire qu'elle ne modifie pas l'état du programme en dehors de son scope et ne dépend pas de variables externes. Cela rend la fonction plus prévisible et facilite le débogage.

Éviter de modifier des variables globales à l'intérieur d'une fonction.

```py title="Exemple" linenums="1"
# Moins recommandé
compteur = 0

def incrementer_compteur():
    global compteur
    compteur += 1

# Mieux
def incrementer(compteur):
    return compteur + 1
```

### Utiliser les annotations de type

Les **annotations de type** améliorent la lisibilité du code et aident à détecter les erreurs potentielles. Elles indiquent les types attendus pour les paramètres et la valeur de retour.

```py title="Exemple" linenums="1"
def saluer(nom: str) -> None:
    print(f"Bonjour, {nom} !")
```

### Gérer les exceptions de manière appropriée

Il est important de prévoir et de gérer les erreurs potentielles au sein des fonctions pour éviter les plantages inattendus.

```py title="Exemple" linenums="1"
def diviser(a, b):
    """
    Divise a par b et gère la division par zéro.
    """
    try:
        return a / b
    except ZeroDivisionError:
        print("Erreur : division par zéro.")
        return None
```

### Éviter les arguments par défaut mutables

Utiliser des objets mutables comme valeurs par défaut peut entraîner des comportements inattendus.

!!! bug "Exemple problématique"
    ```py linenums="1"
    def ajouter_element(element, liste=[]):
        liste.append(element)
        return liste
    ```

    À chaque appel sans spécifier la liste, l'élément sera ajouté à la même liste, ce qui peut causer des bugs.

!!! success "Solution"
    ```py linenums="1"
    def ajouter_element(element, liste=None):
        if liste is None:
            liste = []
        liste.append(element)
        return liste
    ```

### Respecter les conventions de style

Suivre les conventions de style, comme celles définies dans [PEP 8](https://www.python.org/dev/peps/pep-0008/), rend le code plus cohérent et facile à lire.

!!! tip "Exemples de conventions"
    - Utiliser des noms de fonctions en minuscules avec des underscores : `calculer_moyenne`
    - Indenter le code avec quatre espaces
    - Limiter la longueur des lignes à 79 caractères
  
## À retenir

!!! example "A retenir"
    - **`def nom(parametres):`** définit une fonction ; on l'**appelle** avec `nom(arguments)`.
    - **Paramètre** = la variable dans la définition ; **argument** = la valeur passée à l'appel.
    - **`return`** renvoie un résultat ; sans `return`, la fonction renvoie **`None`**.
    - **Valeurs par défaut** rendent un paramètre optionnel, mais **jamais de défaut mutable** (`liste=[]`) : utilisez `None`.
    - **`*args`** capture des arguments positionnels, **`**kwargs`** des arguments nommés.
    - **`lambda`** crée une fonction courte d'une ligne, pratique avec `map()`, `filter()`, `sorted()`.
    - **Bonnes pratiques** : un nom clair, une seule responsabilité, une **docstring**, pas d'effet de bord.