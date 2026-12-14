# Exercice 3 : Typage et manipulation de types

> **Niveau** : débutant · **Durée estimée** : 45 minutes · **Prérequis** : exercices 1 et 2

---

## 1. Objectifs

- Connaître les types de base : `int`, `float`, `str`, `bool`, `NoneType`.
- Identifier un type avec `type()` et `isinstance()`.
- Convertir un type en un autre (*casting*) et comprendre les erreurs possibles.
- Utiliser les opérateurs arithmétiques, de comparaison et logiques.
- Écrire des **type hints** (annotations de type).

---

## 2. Rappels de cours

### Typage dynamique

Python est **dynamiquement typé** : le type appartient à la valeur, pas à la variable.

```python
x = 5        # int
x = "cinq"   # str : permis, mais déconseillé
```

### Types de base

| Type | Exemple | Remarque |
|------|---------|----------|
| `int` | `42` | entiers de taille illimitée |
| `float` | `3.14` | attention aux arrondis (`0.1 + 0.2`) |
| `str` | `"texte"` | immuable |
| `bool` | `True`, `False` | sous-type de `int` |
| `NoneType` | `None` | absence de valeur |

### Conversions

```python
int("12")      # 12
float("3.5")   # 3.5
str(10)        # "10"
bool(0)        # False
```

Une conversion impossible lève une exception (`ValueError`), traitée à l'exercice 9.

### Opérateurs

- Arithmétiques : `+ - * / // % **`
- Comparaison : `== != < > <= >=`
- Logiques : `and or not`
- Identité : `is`, `is not` (à réserver à `None`)

### Valeurs « falsy »

`0`, `0.0`, `""`, `None`, `[]`, `{}`, `()` sont évalués à `False` dans un test.

### Type hints

```python
age: int = 30
nom: str = "Léa"
def double(n: int) -> int:
    return n * 2
```

Les annotations **ne sont pas vérifiées à l'exécution** : elles documentent et aident l'éditeur ou des outils comme `mypy`.

---

## 3. Énoncé

Crée `ex03_typage.py` (dans un dossier d'exercices) et réalise :

### Partie A : Observer

1. Crée une variable de chaque type de base et affiche pour chacune sa valeur et son type.
2. Affiche le résultat de `0.1 + 0.2`. Que remarques-tu ? Trouve comment comparer correctement deux flottants.
3. Affiche `type(True)` et `isinstance(True, int)`. Explique le résultat dans un commentaire.

### Partie B : Convertir

1. Convertis la chaîne `"42"` en entier puis ajoute 8.
2. Convertis `"3,5"` en flottant (piège : la virgule). Trouve une solution.
3. Convertis `3.9` en entier. Est-ce arrondi ou tronqué ? Vérifie avec `-3.9` aussi.
4. Affiche `bool("")`, `bool("0")`, `bool(0)`, `bool([])`.

### Partie C : Opérateurs

Avec `a = 17` et `b = 5`, affiche : la division, la division entière, le reste, la puissance `a ** b`, puis un test `a > b and b > 10`.

### Partie D : Type hints

1. Écris trois variables annotées (`int`, `str`, `float`).
2. Écris une fonction `calculer_ttc` qui prend un prix HT (`float`) et un taux (`float`) et retourne le prix TTC, avec annotations complètes.

---

## 4. Pistes

- **Flottants** : cherche `math.isclose` ou le module `decimal`.
- **Virgule** : une méthode de `str` permet de remplacer un caractère.
- **Tronqué ou arrondi** : compare `int(...)` à `round(...)`.
- **`True` et `int`** : `bool` hérite de `int`.

---

## 5. Bonnes pratiques

1. Ne compare **jamais deux flottants avec `==`** quand ils proviennent de calculs.
2. Utilise `is None` plutôt que `== None`.
3. Annote les signatures de fonctions : c'est la documentation la plus utile.
4. Évite de réutiliser un même nom de variable pour des types différents.
5. Nomme tes variables en `snake_case` (PEP 8).

---

## 6. Critères de réussite

- [ ] Je sais lire et justifier le résultat de `0.1 + 0.2`
- [ ] Je distingue conversion, arrondi et troncature
- [ ] Je sais lister les valeurs « falsy »
- [ ] Ma fonction `calculer_ttc` est annotée et fonctionne

---

## 7. Pour aller plus loin

- Teste `mypy` (`pip install mypy`) sur ton fichier avec une mauvaise annotation.
- Cherche la différence entre `/` et `//` sur des nombres négatifs.

*Prochain exercice : **04 · Input et affichage**.*
