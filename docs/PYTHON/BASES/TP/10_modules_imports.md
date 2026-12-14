# Exercice 10 : Modules et imports

> **Niveau** : intermédiaire · **Durée estimée** : 45 minutes · **Prérequis** : exercices 2 et 8

---

## 1. Objectifs

- Utiliser les modules de la bibliothèque standard.
- Maîtriser `import`, `from ... import`, `as`.
- Découper un programme en **plusieurs fichiers**.
- Comprendre les paquets (`__init__.py`) et `__name__`.

---

## 2. Rappels de cours

### Formes d'import

```python
import math                      # math.sqrt(4)
from math import sqrt            # sqrt(4)
import datetime as dt            # alias
from math import *               # À ÉVITER
```

### Un module = un fichier `.py`

Si `outils.py` contient des fonctions, un autre fichier du même dossier fait `import outils` ou `from outils import ma_fonction`.

### Paquet

Un dossier contenant des modules (et traditionnellement un `__init__.py`) :

```text
projet/
├── main.py
└── courses/
    ├── __init__.py
    ├── modele.py
    └── affichage.py
```

```python
from courses.modele import ajouter_article
```

### `__name__`

Dans un module importé, `__name__` vaut le nom du module. Dans le fichier lancé, il vaut `"__main__"`. D'où le bloc de l'exercice 2.

### Modules standard utiles

`math`, `random`, `datetime`, `json`, `pathlib`, `re`, `os`, `sys`, `collections`, `statistics`.

### Ordre conseillé des imports (PEP 8)

1. bibliothèque standard, 2. paquets tiers, 3. modules locaux : un bloc chacun, séparés par une ligne vide.

---

## 3. Énoncé

### Partie A : Bibliothèque standard

Dans `ex10_stdlib.py`, utilise :
1. `random` : tire 5 nombres entre 1 et 100 et choisis un élément au hasard dans une liste.
2. `math` : calcule la racine carrée de 144, `pi` arrondi à 3 décimales, et le plafond de 4.2.
3. `statistics` : moyenne et médiane d'une liste.
4. `sys` : affiche la version de Python utilisée.

### Partie B : Mes propres modules

Crée cette structure dans un dossier `ex10_projet/` :

```text
ex10_projet/
├── main.py
└── utils/
    ├── __init__.py
    ├── maths_utils.py     # fonctions : moyenne, est_pair
    └── texte_utils.py     # fonctions : nettoyer_nom, compter_voyelles
```

1. Réutilise des fonctions écrites à l'exercice 8.
2. Dans `main.py`, importe-les de **trois façons différentes** (module entier, fonction précise, alias) et appelle-les.
3. Ajoute dans `maths_utils.py` un bloc `if __name__ == "__main__":` avec un auto-test. Constate qu'il ne s'exécute pas lors de l'import mais s'exécute si tu lances le fichier directement.

### Partie C : Erreurs classiques

Provoque volontairement `ModuleNotFoundError` et `ImportError` (nom de fonction inexistant), puis corrige. Crée aussi un fichier nommé `random.py` dans un dossier et observe le problème de **masquage** : explique en commentaire.

---

## 4. Pistes

- Lance `main.py` depuis le dossier `ex10_projet/`.
- `help(math)` ou la documentation officielle listent le contenu d'un module.
- Évite les **imports circulaires** (A importe B qui importe A).

---

## 5. Bonnes pratiques

1. Imports en **début de fichier**.
2. Jamais `from x import *`.
3. Ne nomme pas tes fichiers comme un module standard (`random.py`, `json.py`...).
4. Un module = une responsabilité cohérente.
5. Utilise des imports explicites et lisibles.

---

## 6. Critères de réussite

- [ ] J'utilise `random`, `math`, `statistics` et `sys`
- [ ] Mon mini-paquet `utils` s'importe correctement
- [ ] Je comprends l'effet de `__name__`
- [ ] Je sais expliquer le masquage par un fichier nommé comme un module standard

---

## 7. Pour aller plus loin

- Découvre `importlib` et `sys.path`.
- Explore `pathlib` et `os` (réutilisés à l'exercice 12).

*Prochain exercice : **11 · Dates et manipulation**.*
