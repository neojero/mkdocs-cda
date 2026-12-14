# Exercice 5 : Strings, formatage et expressions régulières

> **Niveau** : débutant à intermédiaire · **Durée estimée** : 60 minutes · **Prérequis** : exercices 3 et 4

---

## 1. Objectifs

- Manipuler les chaînes : indexation, slicing, méthodes courantes.
- Formater avec les **f-strings** (alignement, nombres, pourcentages).
- Rechercher, valider et extraire avec le module `re`.

---

## 2. Rappels de cours

### Indexation et slicing

```python
s = "Python"
s[0]      # 'P'
s[-1]     # 'n'
s[1:4]    # 'yth'
s[::-1]   # 'nohtyP'
```

Les chaînes sont **immuables** : on ne modifie pas, on crée une nouvelle chaîne.

### Méthodes utiles

`lower() upper() title() strip() split() join() replace() startswith() endswith() find() count() isdigit()`

### f-strings

```python
nom, prix = "Pomme", 2.5
f"{nom:>10}"        # aligné à droite sur 10
f"{prix:.2f} €"     # 2 décimales
f"{0.256:.1%}"      # 25.6%
f"{1234567:,}"      # 1,234,567
f"{nom=}"           # affiche nom='Pomme' (debug)
```

### Regex : syntaxe de base

| Motif | Signification |
|-------|---------------|
| `.` | n'importe quel caractère |
| `\d` `\w` `\s` | chiffre, caractère de mot, espace |
| `+` `*` `?` | 1 ou plus, 0 ou plus, 0 ou 1 |
| `{n,m}` | entre n et m répétitions |
| `^` `$` | début, fin de chaîne |
| `[abc]` `[^abc]` | un caractère parmi / hors de |
| `( )` | groupe de capture |
| `\|` | ou |

### Module `re`

```python
import re
re.search(r"\d+", "abc 123")      # cherche n'importe où
re.fullmatch(r"\d{5}", "75001")   # toute la chaîne doit correspondre
re.findall(r"\d+", "a1 b22 c333") # liste de toutes les occurrences
re.sub(r"\s+", " ", "a   b")      # remplacement
m = re.search(r"(\w+)@(\w+)", "x@y"); m.group(1)
```

!!! tip "Toujours utiliser des chaînes brutes"
    `r"..."`** pour les motifs, afin d'éviter les problèmes d'antislash.

---

## 3. Énoncé

Crée `ex05_strings_regex.py`.

### Partie A : Manipulation

Avec `texte = "  Python est un langage SIMPLE et puissant  "` :

1. Supprime les espaces en trop et mets le résultat en minuscules.
2. Compte les mots.
3. Remplace `simple` par `lisible`.
4. Affiche le texte à l'envers.
5. Reconstruis une phrase en joignant les mots avec ` - `.

### Partie B : Formatage

Pour la liste `[("Pommes", 3, 1.2), ("Lait", 1, 0.95), ("Pain", 2, 1.1)]`, affiche un tableau aligné avec colonnes `Article`, `Qté`, `Prix`, `Total` (2 décimales) et une ligne de total général.

### Partie C : Regex

Écris des motifs pour :

1. Valider un **code postal français** (5 chiffres).
2. Valider un **email** simple (`nom@domaine.ext`).
3. Extraire tous les **nombres** de `"3 pommes, 12 oranges et 150 g de sucre"`.
4. Valider une **date** au format `JJ/MM/AAAA` (forme seulement, pas la validité réelle).
5. Extraire jour, mois et année de `"Rendez-vous le 25/12/2026"` avec des **groupes**.
6. Remplacer toute suite d'espaces multiples par un seul espace.

Teste chaque motif avec au moins **2 cas valides et 2 invalides**.

---

## 4. Pistes

- Pour valider une chaîne entière, `fullmatch` est plus sûr que `search`.
- Pour la largeur de colonne dans une f-string : `{valeur:<10}` (gauche), `{valeur:^10}` (centre).
- Un groupe nommé s'écrit `(?P<jour>\d{2})`.
- Teste tes motifs sur https://regex101.com (mode Python).

---

## 5. Bonnes pratiques

1. Préfère les **f-strings** à `%` et `.format()`.
2. Compile les regex réutilisées avec `re.compile`.
3. Une regex d'email parfaite n'existe pas : vise un motif **raisonnable**.
4. Reste lisible : `re.VERBOSE` permet de commenter un motif complexe.
5. Valide la **forme** avec une regex, la **validité réelle** (ex. 31/02) avec `datetime` (exercice 11).

---

## 6. Critères de réussite

- [ ] Toutes les manipulations de la partie A fonctionnent
- [ ] Mon tableau est correctement aligné
- [ ] Mes 6 motifs passent leurs 4 tests chacun
- [ ] Je sais distinguer `search`, `match`, `fullmatch`

---

## 7. Pour aller plus loin

- Explore `re.finditer` et `re.IGNORECASE`.
- Cherche la différence entre quantificateurs gourmands (`.*`) et paresseux (`.*?`).

*Prochain exercice : **06 · Structures de contrôle**.*
