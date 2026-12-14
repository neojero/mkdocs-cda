# Exercice 7 : Structures de données

> **Niveau** : débutant à intermédiaire · **Durée estimée** : 60 minutes · **Prérequis** : exercice 6

---

## 1. Objectifs

- Choisir entre `list`, `tuple`, `dict` et `set`.
- Ajouter, modifier, supprimer, parcourir, trier.
- Utiliser les compréhensions.
- Comprendre mutable / immuable et copie.

---

## 2. Rappels de cours

| Type | Syntaxe | Ordonné | Modifiable | Particularité |
|------|---------|---------|------------|---------------|
| `list` | `[1, 2]` | oui | oui | doublons possibles |
| `tuple` | `(1, 2)` | oui | non | données fixes |
| `dict` | `{"a": 1}` | oui (insertion) | oui | clé → valeur |
| `set` | `{1, 2}` | non | oui | sans doublons |

### Listes

```python
l = [3, 1, 2]
l.append(4); l.insert(0, 9); l.remove(1); l.pop()
sorted(l); l.sort(reverse=True); len(l)
l[1:3]
```

### Dictionnaires

```python
d = {"nom": "Léa", "age": 30}
d["ville"] = "Amiens"
d.get("tel", "inconnu")        # valeur par défaut, pas d'erreur
for cle, valeur in d.items(): ...
del d["age"]
```

### Ensembles

```python
a, b = {1, 2, 3}, {2, 3, 4}
a | b    # union
a & b    # intersection
a - b    # différence
```

### Compréhensions

```python
carres = [n**2 for n in range(10) if n % 2 == 0]
longueurs = {mot: len(mot) for mot in ["a", "bb"]}
```

### Copie : le piège

```python
a = [1, 2]; b = a          # même objet !
c = a.copy()               # vraie copie (superficielle)
```

---

## 3. Énoncé

Crée `ex07_donnees.py`.

### Partie A : Listes

1. Crée une liste de 8 nombres. Affiche min, max, somme, moyenne.
2. Trie-la en ordre décroissant **sans modifier l'originale**.
3. Supprime les doublons en conservant l'ordre d'apparition.
4. Génère avec une compréhension la liste des carrés des nombres pairs de 1 à 20.

### Partie B : Tuples

Stocke un point `(x, y)` et dépaquette-le dans deux variables. Écris la permutation de deux variables en une ligne.

### Partie C : Dictionnaires

À partir de `"le chat et le chien et le rat"` :

1. Compte la fréquence de chaque mot dans un dictionnaire (sans `Counter` d'abord, puis avec).
2. Affiche les mots triés par fréquence décroissante.

### Partie D : Ensembles

Soient deux listes d'invités `["Ana", "Bob", "Cli"]` et `["Bob", "Dan", "Eve"]` : affiche ceux présents aux deux, à au moins une, et uniquement à la première.

### Partie E : Structure imbriquée

Modélise 3 articles de courses sous forme de **liste de dictionnaires** (`nom`, `quantite`, `prix`). Calcule le total, affiche le plus cher, et filtre ceux dont la quantité est > 1.

### Partie F : Le piège de la copie

Montre par un exemple que `b = a` ne copie pas une liste, puis corrige-le.

---

## 4. Pistes

- Pour dédoublonner en gardant l'ordre : un `set` auxiliaire ou `dict.fromkeys`.
- Tri d'un dict par valeur : `sorted(d.items(), key=lambda x: x[1], reverse=True)`.
- `from collections import Counter`.
- Copie profonde : module `copy`, fonction `deepcopy`.

---

## 5. Bonnes pratiques

1. Utilise `dict.get()` plutôt qu'un accès direct pour les clés optionnelles.
2. N'utilise **jamais** une liste vide en valeur par défaut d'un paramètre de fonction (voir exercice 8).
3. Préfère les compréhensions, mais reste lisible.
4. Ne modifie pas une liste pendant que tu la parcours.
5. Choisis la structure selon l'usage : recherche rapide → `dict` / `set`.

---

## 6. Critères de réussite

- [ ] Je sais dire quand utiliser chaque structure
- [ ] Mes compréhensions donnent le bon résultat
- [ ] Je comprends la différence entre référence et copie
- [ ] Ma liste de dictionnaires est exploitée correctement

---

## 7. Pour aller plus loin

- Découvre `defaultdict`, `namedtuple` et `dataclass`.
- Compare le temps de recherche dans une liste et dans un set (`timeit`).

*Prochain exercice : **08 · Fonctions**.*
