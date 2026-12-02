# Structures de contrôle

---

**Les structures de contrôle** décident du déroulement d'un programme Python (conditions `if`/`elif`/`else`, boucles `for`/`while`), Ce sont les briques qui font passer d'un script linéaire à un programme capable de prendre des décisions, de répéter des actions et d'organiser des données.

## Instructions Conditionnelles

Les **instructions conditionnelles** permettent à votre programme de **prendre des décisions** en fonction de certaines conditions. En Python, nous utilisons principalement `if`, `elif` et `else`. Ces structures sont **fondamentales** car elles permettent à votre programme d'**adapter son comportement** selon les circonstances.

<div class="grid cards" markdown>

- **`if`** : L'instruction exécute un **bloc de code** uniquement si une **condition est vraie**. C'est comme dire "si cette condition est remplie, alors fais cela".
- **`if-else`** : L'instruction permet d'exécuter un **bloc de code alternatif** si la **condition est fausse**. C'est l'équivalent de "sinon, fais cela".
- **`elif`** : L'instruction (else if) permet de **tester plusieurs conditions** en séquence. C'est très utile quand vous avez plus de **deux cas possibles**.
- Vous pouvez **combiner plusieurs conditions** avec les **opérateurs logiques** `and`, `or` et `not`. Cela rend vos programmes plus sophistiqués et capables de gérer des **situations plus complexes**.

</div>

=== "if"

    ```py title="Simple condition" linenums="1" hl_lines="3"
    age = 18

    if age >= 18:
        print("Vous êtes majeur") # (1)!
    ```

    1. Dans cet exemple, le programme vérifie si la **variable** `age` est **supérieure ou égale à 18**. Si c'est le cas (ce qui est vrai ici), il **affiche le message** "Vous êtes majeur". Si `age` était inférieur à 18, rien ne se passerait et le programme continuerait avec les instructions suivantes.

=== "if-else"

    ```py title="Si-Sinon" linenums="1" hl_lines="5"
    age = 16

    if age >= 18:
        print("Vous êtes majeur")
    else:
        print("Vous êtes mineur") # (1)!
    ```

    1. Ici, comme `age` vaut 16 (qui est inférieur à 18), la **condition** `age >= 18` est **fausse**. Le programme exécute donc le bloc `else` et affiche "Vous êtes mineur". Cette structure garantit qu'**une des deux actions** sera toujours exécutée.

=== "if-elif-else"

    ```py title="Si-Alors Si-Sinon" linenums="1" hl_lines="5 7 9"
    note = 85

    if note >= 90:
        print("Excellent")
    elif note >= 80:
        print("Très bien")
    elif note >= 70:
        print("Bien")
    elif note >= 60:
        print("Passable")
    else:
        print("Insuffisant") # (1)!
    ```

    1. Le programme **évalue les conditions dans l'ordre**. Avec une note de 85, la première condition (note >= 90) est fausse, mais la deuxième (note >= 80) est **vraie**, donc il affiche "Très bien" et ignore les conditions suivantes. Cette structure permet de créer un **système de classification** précis.

=== "Conditions Complexes"

    ```py title="Conditions complexes" linenums="1" hl_lines="4 6"
    age = 25
    permis = True

    if age >= 18 and permis:
        print("Vous pouvez conduire")
    elif age >= 18 and not permis:
        print("Vous devez passer le permis")
    else:
        print("Vous êtes trop jeune pour conduire") # (1)!
    ```

    1. Dans cet exemple, l'opérateur `and` exige que les **deux conditions soient vraies** simultanément. L'opérateur `not` **inverse** une **condition booléenne**. Ces opérateurs permettent de créer une **logique métier** précise qui reflète les règles du monde réel.

## Boucles

Les **boucles** permettent de **répéter des blocs de code** plusieurs fois sans avoir à les réécrire. Python propose deux types de boucles principales : `for` et `while`. C'est un **concept fondamental** qui vous évite de copier-coller du code et rend vos programmes plus **efficaces**.

<div class="grid cards" markdown>

- **`for`** : La boucle est utilisée pour **itérer sur une séquence** (comme une liste, un tuple, une chaîne de caractères, etc.). Elle est particulièrement pratique quand vous savez **combien de fois** vous voulez répéter une action.
- **`range()`** : La fonction **génère une séquence de nombres**. Cette flexibilité vous permet d'adapter la boucle à vos besoins précis.
- **`while`** : La boucle `while` **répète un bloc de code** tant qu'une **condition reste vraie**. Elle est idéale quand vous ne savez pas à l'avance **combien d'itérations** seront nécessaires.

</div>

=== "Boucle for avec `range()`"

    ```py title="Range()" linenums="1" hl_lines="2 6 10"                               
    # Afficher les nombres de 0 à 4 
    for i in range(5): 
        print(i)

    # Afficher les nombres de 1 à 5
    for i in range(1, 6):
        print(i)

    # Afficher les nombres pairs de 0 à 10   
    for i in range(0, 11, 2):                   
        print(i)                # (1)!
    ```

    1. `range(5)` produit 0, 1, 2, 3, 4. `range(1, 6)` produit 1, 2, 3, 4, 5 (le **dernier nombre est exclu**). `range(0, 11, 2)` produit 0, 2, 4, 6, 8, 10 (le troisième paramètre est le **pas**). Cette flexibilité vous permet d'adapter la boucle à vos besoins précis.

=== "Boucle for avec une chaîne de caractères"

    ```py title="Parcours d'un String" linenums="1" hl_lines="2"
    mot = "Python"
    for lettre in mot:
        print(lettre)           # (1)!
    ```

    1. Cette boucle **parcourt chaque caractère** de la chaîne "Python" et l'affiche séparément. C'est très pratique pour analyser ou **traiter du texte** caractère par caractère.

=== "La boucle `while`"

    ```py title="Tant que" linenums="1" hl_lines="2 4"
    compteur = 0
    while compteur < 5:
        print(f"Compteur : {compteur}") # (1)!
        compteur += 1   
    ```

    1. Cette boucle affiche la valeur du compteur et l'**incrémente** à **chaque itération**. Elle s'arrête quand `compteur` atteint 5. Il est crucial d'inclure une instruction qui modifie la condition (ici `compteur += 1`) pour éviter une **boucle infinie**.

### Instructions de contrôle des boucles

Python offre **trois instructions spéciales** pour contrôler le comportement des boucles : `break`, `continue`, et `pass`. Ces instructions vous donnent un **contrôle précis** sur l'exécution de vos boucles.

<div class="grid cards" markdown>

- **`break`** : L'instruction `break` permet de **sortir immédiatement de la boucle**, même si la **condition** n'est pas encore fausse.
- **`continue`** : L'instruction `continue` permet de **passer à l'itération suivante** en ignorant le **reste du code** dans la boucle courante.
- **`pass`** : L'instruction qui ne fait rien. Elle sert de placeholder lorsqu'une instruction est nécessaire syntaxiquement, mais que tu ne veux pas encore écrire de code.

</div>

=== "`break`"

    ```py
    for i in range(10):
        if i == 5:
            break
        print(i)   # (1)!
    ```

    1. Cette boucle devrait normalement afficher les nombres de 0 à 9, mais `break` l'**interrompt** dès que `i` égale 5. C'est utile pour **arrêter une recherche** dès qu'on trouve ce qu'on cherche.

=== "`continue`"

    ```py
    for i in range(10):
        if i % 2 == 0:  # Si le nombre est pair
            continue
        print(i)        # (1)!
    ```

    1. Cette boucle ignore les **nombres pairs** (grâce à `continue`) et n'affiche que les **nombres impairs**. L'opérateur `%` calcule le **reste de la division** : si un nombre divisé par 2 donne un reste de 0, il est pair.

=== "`pass`"

    ```py
    x = 10

    if x > 5:
        pass
    else:
        print("x est petit") # (1)!
    ```

    1. Si x > 5, Python ne fait rien et continue l'exécution.

## À retenir

!!! example "A retenir"
    - **`if` / `elif` / `else`** exécutent un bloc selon des conditions, évaluées dans l'ordre.
    - **`and`, `or`, `not`** combinent plusieurs conditions booléennes.
    - **`for`** itère sur une séquence ; **`while`** répète tant qu'une condition est vraie (attention à la boucle infinie).
    - **`break`** sort de la boucle, **`continue`** passe à l'itération suivante, **`pass`** ne fait rien.
