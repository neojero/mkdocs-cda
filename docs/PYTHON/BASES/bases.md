# Apprendre Python

---

![logo python](../../asset//img.png)

## Par où commencer pour apprendre Python ?

Apprendre Python efficacement suit une **progression** : on assimile d'abord la syntaxe et les types de base, puis on structure son code, et enfin on l'organise en projets réutilisables.

## Histoire du langage Python

Python a été créé en **1989** par **Guido van Rossum**, avec l'idée de concevoir un langage **simple** et **flexible**, inspiré par ABC.

<div class="grid cards" markdown>

- **1991** : **Python (0.9.0)** : **fonctions**, **classes** et **modules**, des piliers du langage.
- **1994** : **Python 1.0** : fonctionnalités clés comme la **gestion des exceptions** et des modules plus robustes.
- **2000** : **Python 2.0** : **gestion automatique de la mémoire** et les **compréhensions de listes**, ce qui améliore la flexibilité et la lisibilité du code.
- **2020** : **Python 2.7** atteint sa **fin de vie**, consacrant Python 3 comme la version standard.
- **2023** : **Python 3.12** offrant de meilleures **performances** et de nouvelles fonctionnalités pour continuer à faire évoluer le langage.

</div>

Aujourd'hui, **Python** est largement utilisé dans des domaines variés comme le **développement Web**, l'**intelligence artificielle** et la **science des données**, grâce à sa **simplicité** et à une **communauté très active**.

Cette popularité tient à quelques caractéristiques : une **syntaxe lisible**, un **typage dynamique**, une immense **bibliothèque standard** et un écosystème de paquets tiers couvrant presque tous les besoins.

## Premier Contact avec le Langage Python

Lorsque vous entrez pour la première fois en contact avec **Python**, ce qui se démarque immédiatement est sa **simplicité** et sa **lisibilité**. **Python** est conçu pour être facile à comprendre, même pour les débutants, avec une syntaxe intuitive qui favorise la clarté du code.

### Syntaxe Claire et Lisibilité

Contrairement à d'autres langages qui utilisent des accolades ou des symboles complexes pour délimiter les blocs de code, **Python** repose sur une **indentation** stricte. Cela signifie que la structure du programme est définie par des espaces ou des tabulations, ce qui rend le code plus lisible et encourage de bonnes pratiques de programmation.

```py title="exemple" linenums="1"

if 5 > 3:
    print("5 est plus grand que 3")
```

### Exécution Interactive

Un autre aspect agréable du premier contact avec **Python** est la possibilité d'interagir avec l'interpréteur en temps réel. Vous pouvez entrer des commandes et voir instantanément les résultats, ce qui facilite l'apprentissage et l'expérimentation.

```py title="exemple" linenums="1"

>>> print("Bonjour, Python!")
Bonjour, Python!
```

!!! note "note"
    Cette interaction directe permet de tester des idées et de comprendre rapidement les concepts de base.

### Variables et Typage Dynamique

En **Python**, les variables sont créées dès qu'une valeur leur est assignée, et vous n'avez pas besoin de spécifier leur type. Cela permet de se concentrer sur l'algorithme plutôt que sur la gestion des types de données.

```py title="exemple" linenums="1"

x = 10
nom = "Python"
print(x, nom)
```

!!! tip "Tip"
    Ce typage dynamique simplifie les premières étapes en programmation, tout en rendant le code plus naturel à écrire.

## Installation de Python

Avant de commencer à programmer en Python, vous devez installer Python sur votre système. L'installation de Python dépend du système d'exploitation que vous utilisez. Voici comment installer Python sur Linux, Windows et macOS.

=== "Sur Windows"
    Sur Windows, il vous est possible d'utiliser [Winget](https://learn.microsoft.com/fr-fr/windows/package-manager/winget/) depuis un Powershell afin d'installer l'interpréteur Python.

    ```sh linenums="1"
    winget install python
    ```

    !!! note "Note"
        Cette commande téléchargera et installera Python sur votre système.
        Vous pouvez également télécharger l'installateur depuis le site de [Python](https://www.python.org/downloads/windows/).

=== "Sur Debian/Ubuntu"

    ```sh linenums="1"
    sudo apt update
    sudo apt install python3
    ```

=== "Sur MacOs"
    Téléchargez l'installeur officiel (fichier .pkg) depuis la page python.org/downloads/macos (par exemple python-3.15.2-macos11.pkg).

    !!! warning "Attention"
        Avant de l'ouvrir, vérifiez sa signature dans le terminal, en remplaçant le nom par celui de votre fichier :

    ```sh linenums="1"
    pkgutil --check-signature python-installeur.pkg
    ```

    !!! note "Note"
        La réponse doit citer la Python Software Foundation comme signataire. Si ce n'est pas le cas, ne l'ouvrez pas et retéléchargez-le.

    !!! note "Note"
        Si Homebrew (un gestionnaire de paquets pour macOS) est déjà installé sur votre machine, brew install python convient aussi : cette formule par défaut (Python 3.15 en octobre 2026) installe la commande python3. Évitez pour débuter les formules versionnées comme python@3.14, qui n'installent que python3.14.

### Vérification de l'installation

1. Ouvrez un terminal et entrez la commande suivante pour vérifier que Python est correctement installé :

```py title="Vérification de l'installation" linenums="1"
python --version
Python 3.12.1
```

!!! note "Note"
    Vous devriez voir la version de Python que vous avez installée s'afficher.

## Écrire votre premier programme Python

Maintenant que **Python** est installé, créons et exécutons votre tout premier programme Python, traditionnellement appelé "Hello, World!".

1. Ouvrez un éditeur de texte de votre choix, tel que Notepad (Windows), Visual Studio Code, Sublime Text, ou même l'éditeur de texte intégré à votre système.

2. Dans l'éditeur de texte, saisissez le code suivant :

```py title="1er script" linenums="1"
print("Hello, World!")
```

!!! success "Success"
    Ce code utilise la fonction `print()` pour afficher le texte "Hello, World!" à l'écran.

1. Enregistrez le fichier avec une extension `.py`. Par exemple, vous pouvez l'enregistrer sous le nom `hello.py`.

2. Ouvrez un terminal, naviguez jusqu'au répertoire où vous avez enregistré le fichier `hello.py`, puis exécutez le programme en entrant la commande suivante :

```py title="exécution" linenums="1"
python hello.py
```

!!! success "Success"
    Le fichier que vous venez de créer contient un programme écrit en **Python**, qui s'exécute directement dans le terminal pour afficher "Hello, World!".

## Variables et Types de Données

Les variables sont un élément essentiel de la programmation. Elles permettent de stocker et de manipuler des données. En **Python**, les variables sont très flexibles, car vous n'avez pas besoin de déclarer explicitement leur type. Dans ce chapitre, nous allons explorer la déclaration de variables et les types de données de base en **Python**.

### Déclaration de Variables

En **Python**, la déclaration d'une variable est simple. Vous pouvez utiliser un nom de variable significatif et Python déterminera automatiquement le type de données en fonction de la valeur que vous lui attribuez. Voici un exemple :

```py title="exemple" linenums="1"

nom = "Alice"  # Une variable de type chaîne de caractères (str)
age = 30       # Une variable de type entier (int)
taille = 1.75  # Une variable de type flottant (float)
est_majeur = True  # Une variable de type booléen (bool)
```

- Les noms de variables sont sensibles à la casse (par exemple, `nom` et `Nom` sont considérés comme deux variables distinctes).
- Vous pouvez utiliser des lettres, des chiffres et des caractères de soulignement `_` dans les noms de variable, mais ils ne doivent pas commencer par un chiffre.
- Les noms de variable doivent être choisis de manière significative pour faciliter la compréhension du code.

### Types de Données de Base

Python offre plusieurs types de données de base que vous utiliserez fréquemment. Voici les principaux :

- **Entier (int)** : Utilisé pour stocker des nombres entiers, positifs ou négatifs.
- **Flottant (float)** : Utilisé pour stocker des nombres décimaux (avec une virgule flottante).
- **Chaîne de caractères (str)** : Utilisé pour stocker du texte, entouré de guillemets simples (`'`) ou doubles (`"`).
- **Booléen (bool)** : Utilisé pour représenter des valeurs de vérité (True ou False).

```py title="exemple" linenums="1"

entier = 42
flottant = 3.14
chaine = "Bonjour, Python !"
est_vrai = True
```

### Conversion entre Types de Données

Vous pouvez convertir des variables d'un type à un autre en utilisant des fonctions de conversion.

```py title="exemple" linenums="1"

nombre_texte = "123"  # Une chaîne de caractères
nombre_entier = int(nombre_texte)  # Convertit en entier
nombre_flottant = float(nombre_texte)  # Convertit en flottant

# Vous pouvez également convertir des nombres en chaînes de caractères
age = 30
age_texte = str(age)
```

Assurez-vous de comprendre les types de données, car ils sont fondamentaux pour la manipulation des données en Python.

## Utilisation de Commentaires

Les commentaires sont un moyen d'ajouter des explications dans votre code Python. Ils sont ignorés lors de l'exécution du programme. Utilisez le symbole `#` pour commencer un commentaire.

```py title="exemple" linenums="1"

# Ceci est un commentaire
nom = "Alice"  # Ceci est également un commentaire
```

!!! warning
    Les commentaires sont utiles pour expliquer votre code aux autres programmeurs (ou à vous-même) et pour rendre le code plus lisible. Mais attention à commenter utile !!

## Opérations de Base

En Python, vous pouvez effectuer un large éventail d'opérations sur les variables pour manipuler des données et effectuer des calculs. Dans cette section, nous allons explorer les opérations de base telles que les opérations mathématiques, la manipulation de chaînes de caractères et les opérations logiques.

### Opérations Mathématiques

Python prend en charge les opérations mathématiques courantes que vous attendez d'un langage de programmation. Voici quelques exemples :

- **Addition** (`+`) : Utilisée pour ajouter deux nombres.
- **Soustraction** (`-`) : Utilisée pour soustraire un nombre d'un autre.
- **Multiplication** (`*`) : Utilisée pour multiplier deux nombres.
- **Division** (`/`) : Utilisée pour diviser un nombre par un autre.
- **Modulo** (`%`) : Utilisée pour obtenir le reste de la division de deux nombres.

```py title="exemple" linenums="1"

a = 10
b = 3

addition = a + b  # 13
soustraction = a - b  # 7
multiplication = a * b  # 30
division = a / b  # 3.333... (flottant)
modulo = a % b  # 1
```

### Manipulation de Chaînes de Caractères

Python offre de nombreuses opérations pour manipuler des chaînes de caractères (texte). Voici quelques-unes des opérations de base :

- **Concaténation** : Combinez deux chaînes de caractères en les ajoutant ensemble.
- **Longueur** : Obtenez la longueur d'une chaîne de caractères en utilisant la fonction `len()`.
- **Indexation** : Accédez à des caractères spécifiques dans une chaîne en utilisant des indices (attention : l'index commence à 0).
- **Découpage** : Obtenez une sous-chaîne en spécifiant une plage d'indices.

```py title="exemple" linenums="1"

chaine1 = "Bonjour"
chaine2 = "Python"

concatenation = chaine1 + ", " + chaine2  # "Bonjour, Python"
longueur = len(chaine1)  # 7
premier_caractere = chaine1[0]  # "B"
sous_chaine = chaine2[0:3]  # "Pyt"
```

### Opérations Logiques

Les opérations logiques sont couramment utilisées pour prendre des décisions dans les structures de contrôle conditionnelles. Les opérations logiques de base sont :

- **Et logique (`and`)** : Vrai seulement si les deux conditions sont vraies.
- **Ou logique (`or`)** : Vrai si au moins l'une des conditions est vraie.
- **Non logique (`not`)** : Inverse la valeur logique d'une condition.

```py title="exemple" linenums="1"

vrai = True
faux = False

resultat_et = vrai and faux  # Faux
resultat_ou = vrai or faux  # Vrai
resultat_non = not vrai  # Faux
```

### Priorités des Opérations

Lorsque vous effectuez plusieurs opérations dans une expression, Python suit un ordre de priorité standard. Cependant, vous pouvez utiliser des parenthèses pour spécifier l'ordre d'évaluation.

```py title="exemple" linenums="1"

resultat = 5 + 2 * 3  # 11 (la multiplication a une priorité plus élevée)
resultat_parentheses = (5 + 2) * 3  # 21 (les parenthèses changent l'ordre)
```

## Bonnes Pratiques pour l'écriture de scripts Python

Lorsque vous créez des **scripts Python** destinés à être exécutés directement depuis un terminal, il est important de respecter certaines conventions pour assurer une bonne organisation et lisibilité de votre code.

### Le Shebang (`#!/usr/bin/env python3`)

Le **shebang** est une ligne spéciale qui doit se trouver en première position dans votre fichier Python. Il indique au système quel interpréteur utiliser pour exécuter le script, permettant ainsi de le lancer directement depuis le terminal sans avoir à invoquer explicitement l'interpréteur **Python**.

```py title="exemple" linenums="1"
#!/usr/bin/env python3
```

Dans cet exemple, **`/usr/bin/env`** est une commande qui localise l'interpréteur Python 3 sur le système, quel que soit son emplacement exact, garantissant ainsi que le script fonctionne sur différentes configurations. Si votre fichier est enregistré sous le nom **`mon_script.py`**, vous pouvez exécuter directement ce script après lui avoir donné les **permissions d'exécution** (voir plus bas).

### Structure d'un en-tête de script

Le shebang est une ligne spéciale qui doit se trouver en première position dans votre fichier Python.

Il indique au système quel interpréteur utiliser pour exécuter le script, permettant ainsi de le lancer directement depuis le terminal sans avoir à invoquer explicitement l'interpréteur Python.

!!! warning "Attention"
    Nul besoin sous Windows mais il peut être bon de conserver cette pratique afin de conserver une rétrocompatibilité vers un système différent (Linux etc….) Un bon script Python commence généralement par un en-tête qui donne des informations sur l'auteur, la date et une description générale du script. Cela aide à la compréhension et à la maintenance du code à long terme. Cet en-tête est placé immédiatement après le shebang et contient des commentaires sur le but et le contexte du script.

```py title="exemple" linenums="1"
#!/usr/bin/env python3
# Auteur : John Doe
# Date : 2026-09-30
# Description : Ce script lit un fichier, gère les exceptions et affiche un message de bienvenue.
```

Cet en-tête est placé immédiatement après le shebang et contient des **commentaires** sur le but et le contexte du script. Il est particulièrement utile dans les grands projets ou dans les environnements collaboratifs où plusieurs développeurs travaillent ensemble.

### Les commentaires dans le code

Les **commentaires** en Python commencent par le symbole **`#`** et permettent de documenter le code. Ils sont essentiels pour expliquer la logique ou les décisions de conception, rendant le code plus facile à comprendre et à maintenir.

1. **Commentaires en ligne** : Ils expliquent des portions spécifiques de code.

   ```py title="exemple" linenums="1"
   # Calculer la somme de deux nombres
   somme = 5 + 3
   ```

2. **Commentaires de bloc** : Utilisés pour expliquer des sections plus longues ou plus complexes.

   ```py title="exemple" linenums="1"
   # Cette fonction prend un nom en entrée et retourne
   # une chaîne de caractères qui inclut ce nom dans une salutation.
   def dire_bonjour(nom):
       return f"Bonjour, {nom} !"
   ```

### Rendre le script exécutable

Une fois votre script Python écrit avec un **shebang** en tête, vous pouvez le rendre exécutable sur un système de type UNIX (Linux, macOS). Cela signifie que vous pouvez l'exécuter comme n'importe quel autre programme, sans avoir à spécifier **python3** avant le nom du fichier.

1. **Ajouter le shebang** (comme mentionné ci-dessus).

2. **Exécuter le script directement** depuis le terminal :

Cela permet d'exécuter le script sans avoir à appeler explicitement Python.

```py title="exemple" linenums="1"
python3 mon_script.py
```

## Plus d'infos

- **Site officiel** : [Python.org](https://www.python.org/)
