# Formater une chaîne : f-strings, format et %

---

**En Python, la façon moderne de formater une chaîne est la f-string : on préfixe la chaîne par `f` et on insère variables et expressions entre accolades**, comme `f"Bonjour {nom}"`.

## Ce que vous allez apprendre

!!! question "Comment ?"
    - Écrire une **f-string** avec variables, expressions et appels de fonction.
    - **Formater des nombres** : décimales (`.2f`), milliers, pourcentages, alignement.
    - **Formater des dates** avec le module `datetime`.
    - **Déboguer** rapidement avec la syntaxe `f"{variable=}"`.
    - Quand préférer **`.format()`** ou **`%`**, et à quoi servent les **t-strings**.

## Présentation des f-strings

Les f-strings, ou **formatted string literals**, ont été introduites avec Python 3.6 pour simplifier la façon dont on formate des chaînes de caractères. La syntaxe est simple : il suffit de préfixer la chaîne par un `f` (ou un `F`), puis d’insérer les variables ou les expressions à l’intérieur d’accolades `{}`. Cela permet d'intégrer directement des valeurs dans une chaîne, sans avoir à recourir à des méthodes comme `.format()` ou à l’opérateur `%`. 

### Syntaxe de base des f-strings

La structure d’une f-string est très intuitive. Vous pouvez intégrer des variables et des expressions à l’intérieur des accolades `{}`. Par exemple :

```py linenums="1"
nom = "Alice"
age = 25
message = f"Je m'appelle {nom} et j'ai {age} ans"
print(message)
```

!!! note "Note" 
    La variable `nom` et la variable `age` sont directement insérées dans la chaîne de caractères. Inutile d’utiliser une méthode externe ou d’écrire du code additionnel pour formater cette chaîne.

### Expressions dans les f-strings

L’un des avantages des f-strings est qu’on peut y insérer non seulement des variables, mais aussi des expressions. Par exemple, vous pouvez effectuer des opérations mathématiques directement dans la chaîne de caractères :

```py linenums="1"
largeur = 5
hauteur = 10
message = f"L'aire du rectangle est {largeur * hauteur}"
print(message)
```

!!! note "Note" 
    L’expression `{largeur * hauteur}` est évaluée et son résultat est inséré directement dans la chaîne. Cela rend le code plus fluide et évite de devoir créer des variables intermédiaires juste pour afficher une valeur calculée.

### Appels de fonctions dans les f-strings

En plus des expressions simples, vous pouvez aussi appeler des fonctions à l’intérieur des accolades d’une f-string. Par exemple, vous pouvez formater du texte en appelant la méthode `.upper()` pour mettre une chaîne en majuscules :

```py linenums="1"
nom = "Alice"
message = f"Bonjour {nom.upper()}"
print(message)
```

!!! note "Note" 
    Le résultat de `nom.upper()` est directement inséré dans la chaîne, transformant le nom en majuscules. Cela montre la flexibilité des f-strings, qui peuvent évaluer n’importe quelle expression Python.

### Déboguer avec la syntaxe `=`

Depuis **Python 3.8**, ajouter un signe **`=`** après une expression dans une f-string affiche à la fois le **nom** et sa **valeur**. C'est un raccourci de débogage bien plus pratique qu'un `print` manuel :

```py linenums="1"
prix = 123.456
print(f"{prix=}")         # prix=123.456
print(f"{prix=:.2f}")     # prix=123.46
```

Cette forme **self-documenting** évite de répéter le nom de la variable, et elle respecte le format demandé après les deux-points. Deux **conversions** complètent l'affichage : **`!r`** applique `repr()` (utile pour voir les guillemets d'une chaîne) et **`!s`** force `str()`.

```py linenums="1"
nom = "Alice"
print(f"{nom!r}")         # 'Alice'
```

### Mélanger des types dans une f-string

Les f-strings gèrent automatiquement les conversions de type. Si vous avez un entier ou un float dans votre variable, vous n’avez pas besoin de le convertir en chaîne de caractères avant de l'insérer.

```py linenums="1"
age = 25
message = f"J'ai {age} ans"
print(message)
```

!!! info "Info"
    Vous n'avez pas besoin d'utiliser `str(age)` pour convertir l’entier en chaîne, car Python s’en occupe automatiquement à l’intérieur de la f-string. Cela rend le code plus compact et facile à lire.

### Formatage de valeurs numériques avec les f-strings

Les f-strings ne se limitent pas à l'insertion simple de variables dans des chaînes de caractères. Elles permettent également de **formater des valeurs numériques** de manière précise, ce qui est extrêmement utile lorsque vous manipulez des nombres avec des exigences spécifiques, comme le nombre de décimales, l'alignement des valeurs ou encore l'ajout de symboles comme les pourcentages ou les zéros.

#### Arrondir des nombres à un certain nombre de décimales

Lorsque vous travaillez avec des **nombres à virgule flottante** (les floats), il est souvent nécessaire de contrôler le nombre de décimales affichées. Grâce aux f-strings, vous pouvez facilement le faire en ajoutant un format spécifique après les deux points `:` à l'intérieur des accolades.

Par exemple, pour afficher un nombre avec **deux chiffres après la virgule**, vous utiliseriez la syntaxe suivante :

```py linenums="1"
pi = 3.14159
message = f"Le nombre pi arrondi à deux décimales est {pi:.2f}"
print(message)
```

!!! info "Info"
    `:.2f` indique que vous souhaitez formater la valeur de `pi` avec deux chiffres après la virgule. 

!!! success "Résultat"
    ```py linenums="1"
    Le nombre pi arrondi à deux décimales est 3.14
    ```

!!! note "Note" 
    Cette méthode est particulièrement pratique pour les rapports financiers ou scientifiques, où il est essentiel de **contrôler la précision** des nombres affichés.

#### Ajouter des séparateurs de milliers

Il est également possible d’insérer automatiquement des **séparateurs de milliers** pour rendre les grands nombres plus lisibles. Cela se fait simplement en ajoutant une virgule dans le format de l’accolade.

```py linenums="1"
nombre = 1234567890
message = f"Le nombre avec des séparateurs de milliers est {nombre:,}"
print(message)
```

Le résultat affichera le nombre avec des **espaces** ou des **virgules** selon la configuration locale, comme ceci :

!!! success "Résultat"
    ```py linenums="1"
    Le nombre avec des séparateurs de milliers est 1,234,567,890
    ```

!!! note "Note"
    Cela est utile pour afficher des **sommes d'argent** ou des **statistiques** où la lisibilité des nombres est indispensable.

#### Formatage des nombres avec des zéros de remplissage

Si vous devez afficher un nombre en garantissant un certain nombre de chiffres, vous pouvez utiliser les **zéros de remplissage**. Cela est souvent utilisé dans des cas où l'alignement est important, par exemple dans les numéros de série ou les identifiants. Voici un exemple simple où vous souhaitez afficher un entier sur **4 chiffres**, en complétant avec des zéros à gauche si nécessaire :

```py linenums="1"
numero = 42
message = f"Le numéro avec zéros de remplissage est {numero:04}"
print(message)
```

!!! success "Résultat"
    ```py linenums="1"
    Le numéro avec zéros de remplissage est 0042
    ```

!!! note "Note" 
    Cela garantit que le nombre aura toujours **au moins quatre chiffres**, même si la valeur est plus petite.

#### Formatage des pourcentages

Les f-strings permettent également de formater des valeurs sous forme de **pourcentages**. Cela est particulièrement utile dans les rapports où vous devez exprimer des ratios ou des proportions. Vous pouvez ajouter le symbole `%` dans le format après les deux points `:` pour indiquer que la valeur doit être multipliée par 100 et suivie du symbole pourcentage.

Par exemple, pour afficher une proportion sous forme de pourcentage avec **une seule décimale** :

```py linenums="1"
proportion = 0.756
message = f"Le pourcentage est {proportion:.1%}"
print(message)
```

!!! success "Résultat"
    ```py linenums="1"
    Le pourcentage est 75.6%
    ```

!!! note "Note"
    Cela permet de convertir directement des fractions en pourcentages tout en contrôlant le nombre de **chiffres significatifs**.

#### Alignement et largeur minimale

Les f-strings offrent également des options pour **aligner les valeurs** dans une chaîne de caractères. C’est utile lorsque vous voulez générer des tableaux ou des rapports où les nombres doivent être **bien alignés**. Vous pouvez spécifier une **largeur minimale** pour les valeurs et les aligner à gauche (`<`), à droite (`>`) ou au centre (`^`).

Par exemple, si vous souhaitez aligner plusieurs nombres à droite dans une colonne de 10 caractères :

```py linenums="1"
for i in range(1, 6):
    message = f"Le nombre est : {i:>10}"
    print(message)
```

!!! success "Rsultat"
    ```py linenums="1"
    Le nombre est :          1
    Le nombre est :          2
    Le nombre est :          3
    Le nombre est :          4
    Le nombre est :          5
    ```

!!! note "Note" 
    Cela garantit que tous les nombres seront **alignés à droite** dans un espace de 10 caractères, ce qui est utile pour générer des rapports lisibles et bien structurés.

## Avantages des f-strings

Les f-strings sont rapidement devenues l'outil préféré des développeurs en Python pour le formatage des chaînes de caractères. Elles offrent plusieurs avantages par rapport aux méthodes plus anciennes, comme l’opérateur `%` ou la méthode `.format()`. 

### Syntaxe compacte et simple

L'un des principaux atouts des f-strings est leur **simplicité**. Au lieu d'utiliser des structures complexes ou de devoir appeler des méthodes externes, vous pouvez simplement insérer des variables ou des expressions à l'intérieur des accolades `{}`. Cela réduit considérablement le nombre de lignes de code et améliore la lisibilité.

```py linenums="1" title="Exemple"
nom = "Alice"
age = 25
message = f"Je m'appelle {nom} et j'ai {age} ans"
```

Cette syntaxe concise réduit les risques d’erreurs et permet une écriture plus rapide.

### Lisibilité accrue

Les f-strings rendent le lien entre les variables et leur place dans la chaîne clair et direct. Contrairement à `.format()` ou `%`, elles permettent d'insérer des expressions directement dans la chaîne, ce qui simplifie la compréhension du code.

### Performance améliorée

Les f-strings sont évaluées au moment de la compilation, ce qui les rend légèrement plus performantes que `.format()` ou `%`. Cela est particulièrement utile dans des boucles ou des traitements à grande échelle.

### Prise en charge des types complexes

Les f-strings gèrent automatiquement les conversions de types, qu'il s'agisse d’un entier, d’un float ou même d’un objet plus complexe. Par exemple :

```py linenums="1"
age = 25
pi = 3.14159
message = f"J'ai {age} ans et pi vaut {pi:.2f}"
```

### Flexibilité et dynamisme

Les f-strings permettent d'insérer des expressions dynamiques ou des appels de fonctions directement dans les accolades, offrant une grande flexibilité pour manipuler les données en temps réel.

## Limites des f-strings

Bien que les f-strings en Python soient un outil puissant et flexible pour formater les chaînes de caractères, elles ont aussi certaines **limites**. Les connaître évite des erreurs et indique dans quels cas une autre méthode de formatage est plus adaptée. Bonne nouvelle : plusieurs de ces limites ont été levées par la suite, et les **t-strings** de Python 3.14 répondent aux plus gênantes.

### Pas d'évaluation différée

Les f-strings sont **évaluées au moment de la compilation**, ce qui signifie qu'elles ne peuvent pas être modifiées après leur création. Contrairement à d’autres méthodes de formatage, comme les templates ou les chaînes de substitution classiques, vous ne pouvez pas retarder l’évaluation des valeurs à insérer dans une f-string.

Voici un exemple qui ne fonctionne pas :

```py linenums="1"
nom = "Alice"
# Ceci provoque une erreur, car f"..." est évalué directement à la création
template = f"Bonjour {nom}"
nom = "Bob"
print(template)
```

Le résultat sera toujours `Bonjour Alice`, même si `nom` a été modifié après la création de la f-string. L’évaluation est immédiate et vous ne pouvez pas la retarder, contrairement à l’opérateur `%` ou à `.format()`, qui évaluent au moment où vous les appelez.

### Incompatibilité avec certaines bibliothèques

Certains environnements ou bibliothèques ne permettent pas l’utilisation directe des f-strings, surtout dans des contextes où des chaînes de formatage doivent être générées dynamiquement. Par exemple, certaines bibliothèques de **traduction** ou de **localisation** nécessitent des chaînes de format spécifiques avec des clés ou des variables, ce qui peut poser problème avec les f-strings.

Prenons un exemple avec une chaîne traduite :

```py linenums="1"
# Imaginons une bibliothèque de traduction où les variables sont définies dans les chaînes
message = f"Hello, {nom}"
```

Dans ce cas, vous ne pouvez pas utiliser directement des f-strings car la variable doit être remplacée plus tard, après que la traduction a été générée. Les f-strings ne permettent pas de conserver un "gabarit" de chaîne pour une évaluation ultérieure.

### Impossible de contenir des accolades non échappées

Les f-strings utilisent les **accolades `{}`** pour insérer des expressions ou des variables dans une chaîne. Cela signifie que si vous voulez afficher des accolades littérales dans une f-string, vous devez les **échapper** en doublant les accolades. Cela peut être source de confusion, surtout si vous travaillez avec des langages de programmation ou des formats de données qui utilisent aussi les accolades, comme le **JSON** ou d’autres formats de configuration.

Par exemple :

```py linenums="1"
# Si je veux afficher des accolades, je dois les doubler
message = f"Voici une accolade {{}}"
print(message)
```

!!! success "Résultat"
    ```py linenums="1"
    Voici une accolade {}
    ```

!!! note "Note" 
    Si vous ne doublez pas les accolades, Python tentera d’évaluer ce qui se trouve à l’intérieur, ce qui provoquera une erreur si ce n’est pas une expression valide.

### Pas de formatage avancé des chaînes multilignes

Les f-strings fonctionnent très bien pour formater des chaînes **simples**, mais dès que vous essayez de manipuler des **chaînes multilignes** ou des blocs de texte complexes, elles peuvent devenir peu pratiques. Vous pouvez toujours utiliser des triples guillemets pour gérer plusieurs lignes, mais les f-strings ne gèrent pas nativement des blocs complexes avec indentation.

Par exemple, si vous essayez d'insérer des variables dans un texte multilignes :

```py linenums="1"
nom = "Alice"
message = f"""
Bonjour {nom},
Bienvenue dans notre programme. Nous espérons que vous apprécierez votre expérience.
"""
print(message)
```

!!! note "Note" 
    Ce code fonctionne, mais si vous devez manipuler des blocs de texte plus complexes, d’autres méthodes comme `.format()` ou l’utilisation d’un système de **template** peuvent être plus adaptées pour un meilleur contrôle de l’affichage.

### Compatibilité avec les versions de Python antérieures à 3.6

Les f-strings ne sont disponibles qu'à partir de **Python 3.6**. Si vous devez écrire du code compatible avec des versions plus anciennes de Python, vous ne pourrez pas utiliser cette fonctionnalité. Dans ce cas, vous devriez revenir aux anciennes méthodes comme `.format()` ou l'opérateur `%`.

Par exemple, ce code ne fonctionnera pas sous **Python 2.7** :

```py linenums="1"
nom = "Alice"
message = f"Bonjour {nom}"
```

Pour assurer la compatibilité, vous devriez écrire :

```py linenums="1"
message = "Bonjour {}".format(nom)
```

C'est un point important à considérer si vous devez maintenir du code qui doit tourner sur des environnements Python plus anciens.

### Pas de mise en forme conditionnelle sophistiquée

Les f-strings ne permettent pas de gérer des **formatages conditionnels complexes** directement dans les accolades. Bien que vous puissiez écrire des conditions simples dans les f-strings (comme montré précédemment), des scénarios plus avancés nécessitent une préparation plus poussée en dehors de la chaîne.

Par exemple, si vous voulez changer dynamiquement le format en fonction d’une condition :

```py linenums="1"
condition = True
message = f"Valeur: {10:.2f}" if condition else f"Valeur: {10}"
```

Ce type de condition fonctionne, mais dès que les règles de formatage deviennent plus complexes, il vaut mieux gérer cela en dehors de la f-string pour ne pas compliquer la lecture du code.

## Ce que les versions récentes ont changé

Le formatage de chaînes a continué d'évoluer après Python 3.6. Deux évolutions valent d'être connues.

### PEP 701 : des f-strings plus souples (Python 3.12)

Jusqu'à Python 3.11, les f-strings imposaient plusieurs **restrictions** : impossible de réutiliser à l'intérieur le **même type de guillemets** que ceux qui délimitent la chaîne, ni d'y placer un **antislash**. **Python 3.12** (PEP 701) a **levé** ces limites. On peut désormais écrire sans jongler avec les guillemets :

```py linenums="1"
data = {"ville": "Lyon"}
print(f"Ville : {data["ville"]}")   # valide depuis 3.12
```

Auparavant, il fallait alterner guillemets simples et doubles. Sur du code destiné à des versions plus anciennes, gardez l'ancienne prudence.

### t-strings : le formatage différé et sûr (Python 3.14)

La principale limite des f-strings est qu'elles produisent **immédiatement** une chaîne : impossible de traiter les valeurs avant qu'elles ne soient fusionnées dans le texte. C'est précisément ce que résolvent les **t-strings** (template strings), introduites par la **PEP 750** en **Python 3.14**.

Une t-string se préfixe par **`t`** et produit non pas une `str`, mais un objet **`Template`** :

```py linenums="1"
from string.templatelib import Interpolation

nom = "Alice"
template = t"Bonjour {nom}"
type(template)          # string.templatelib.Template
```

L'intérêt : on accède **séparément** aux **parties statiques** et aux **interpolations**, pour appliquer un traitement adapté avant le rendu. C'est la base d'un **échappement contextuel sûr**, par exemple pour neutraliser une injection **HTML** ou **SQL** :

```py linenums="1"
from html import escape
from string.templatelib import Interpolation

def rendre_html(template):
    parties = []
    for element in template:
        if isinstance(element, Interpolation):
            parties.append(escape(str(element.value)))   # valeur échappée
        else:
            parties.append(element)                       # texte statique
    return "".join(parties)

saisie = '<script>alert("xss")</script>'
print(rendre_html(t"<p>{saisie}</p>"))
# <p>&lt;script&gt;alert(&quot;xss&quot;)&lt;/script&gt;</p>
```

## À retenir

!!! example "A retenir"
    - La f-string (`f"..."`, Python 3.6+) est la méthode moderne : on insère variables et expressions entre **accolades**.
    - Le **format** se place après les deux-points : **`:.2f`** (décimales), **`:,`** (milliers), **`:.1%`** (pourcentage), **`:>10`** (alignement).
    - On formate un objet **`datetime`** directement dans la f-string avec les codes `%d/%m/%Y %H:%M`.
    - **`f"{x=}"`** (Python 3.8) affiche nom et valeur : un raccourci de **débogage** précieux.
    - **`.format()`** garde son intérêt quand le **gabarit** précède les valeurs ; **`%`** est l'ancienne méthode, à éviter sur du code neuf.
    - **Python 3.12** (PEP 701) a **assoupli** les f-strings ; **Python 3.14** ajoute les **t-strings** pour un formatage **différé** et **sûr**.
    - Les f-strings sont évaluées **immédiatement** : elles ne conviennent pas à un gabarit réutilisé ou à l'i18n, où l'on passe aux t-strings.
