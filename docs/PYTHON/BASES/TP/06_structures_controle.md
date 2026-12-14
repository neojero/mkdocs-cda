# Exercice 6 : Structures de contrôle

> **Niveau** : débutant · **Durée estimée** : 45 à 60 minutes · **Prérequis** : exercices 3 à 5

---

## 1. Objectifs

- Écrire des conditions : `if / elif / else`.
- Utiliser les boucles `for` et `while`.
- Contrôler une boucle avec `break`, `continue` et `else`.
- Utiliser `range`, `enumerate` et l'opérateur `in`.

---

## 2. Rappels de cours

### Conditions

```python
if note >= 16:
    mention = "TB"
elif note >= 12:
    mention = "B"
else:
    mention = "passable"
```

L'**indentation** (4 espaces) délimite les blocs. Opérateur ternaire : `x = "pair" if n % 2 == 0 else "impair"`.

### Boucle `for`

```python
for i in range(5):              # 0 à 4
    ...
for i in range(2, 10, 2):       # 2, 4, 6, 8
    ...
for idx, valeur in enumerate(["a", "b"], start=1):
    ...
```

### Boucle `while`

```python
while condition:
    ...
```

Attention aux **boucles infinies** : la condition doit pouvoir devenir fausse.

### `break`, `continue`, `else`

- `break` : sort de la boucle.
- `continue` : passe à l'itération suivante.
- `else` d'une boucle : s'exécute si la boucle se termine **sans** `break`.

### `match` (Python 3.10+)

```python
match commande:
    case "a": ...
    case "b": ...
    case _: ...
```

---

## 3. Énoncé

Crée `ex06_controle.py` (une fonction ou un bloc par question).

1. **Mention** : à partir d'une note saisie (0 à 20), affiche la mention (< 10 : échec, 10-11 : passable, 12-13 : assez bien, 14-15 : bien, ≥ 16 : très bien). Gère aussi une note hors de l'intervalle.
2. **Année bissextile** : détermine si une année saisie est bissextile (divisible par 4, sauf les siècles non divisibles par 400).
3. **Table de multiplication** : affiche la table d'un nombre saisi de 1 à 10.
4. **Somme** : calcule la somme des entiers de 1 à N avec une boucle, puis vérifie avec la formule `N(N+1)/2`.
5. **FizzBuzz** de 1 à 30 : « Fizz » si multiple de 3, « Buzz » si multiple de 5, « FizzBuzz » si les deux, sinon le nombre.
6. **Nombre premier** : teste si un nombre est premier avec une boucle et le `else` de boucle.
7. **Devine le nombre** : l'ordinateur choisit un nombre entre 1 et 50 (`random.randint`), l'utilisateur a 6 essais, avec indications « plus grand / plus petit ».
8. **Menu** : boucle `while True` affichant un menu (1. Dire bonjour, 2. Dire au revoir, 0. Quitter) et réagissant au choix, avec `match` ou `if/elif`.

---

## 4. Pistes

- Bissextile : combine `and`, `or` et `%`.
- Premier : il suffit de tester jusqu'à la racine carrée du nombre.
- Devine le nombre : un compteur d'essais et un `break` à la bonne réponse.
- Menu : c'est le squelette du TP final, soigne-le.

---

## 5. Bonnes pratiques

1. Évite d'imbriquer plus de 3 niveaux : sors tôt avec `continue` ou `return`.
2. Préfère `for` à `while` quand le nombre d'itérations est connu.
3. N'écris pas `if x == True` : écris `if x`.
4. Utilise `enumerate` plutôt qu'un compteur manuel.
5. Une boucle `while True` doit avoir une sortie claire.

---

## 6. Critères de réussite

- [ ] Les 8 programmes fonctionnent avec des cas limites (note 0, 20, 10, année 1900 et 2000)
- [ ] Aucune boucle infinie involontaire
- [ ] Je sais utiliser le `else` d'une boucle
- [ ] Mon menu boucle jusqu'à « Quitter »

---

## 7. Pour aller plus loin

- Ajoute une saisie invalide (lettre) dans le menu et observe : c'est l'objet de l'exercice 9.
- Optimise la détection des nombres premiers.

*Prochain exercice : **07 · Structures de données**.*
