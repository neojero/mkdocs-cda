---
title: "Type hints en Python : annoter et vérifier son code (typing)"
description: "Apprenez les type hints Python : annoter fonctions et variables, typer list/dict, unions X | None, alias, TypedDict et vérifier avec mypy. Guide moderne testé."
url: https://blog.stephane-robert.info/docs/developper/programmation/python/type-hints/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.1.4
author: Stéphane Robert
publish_date: 2026-07-01T00:00:00.000Z
---

Aller au contenu

Développement medium

# Type hints en Python : annoter et vérifier son code (typing)

 

  

Publié le 1 juillet 2026

Glossaire : activé

30 min de lecture

![logo python](../../img.png)

**Un type hint est une annotation qui indique le type attendu d'une variable, d'un paramètre ou d'une valeur de retour.** [Python](/docs/developper/programmation/python/) reste un langage à **typage dynamique** : ces annotations ne sont **pas vérifiées à l'exécution**, mais elles documentent le code, alimentent l'autocomplétion de l'éditeur et permettent à un outil comme **mypy** d'attraper des bugs **avant** de lancer le programme. Ce guide couvre l'**annotation** des fonctions et variables, le typage des **collections** (`list`, `dict`), les **unions** (`X | None`), les **alias**, et la vérification avec **mypy**.

Il s'adresse aux développeurs qui veulent un code plus **sûr** et plus **lisible**, et à celles et ceux qui utilisent des outils modernes comme **Pydantic**, **FastAPI**, les **dataclasses** ou [SQLAlchemy 2.0](/docs/developper/programmation/python/sqlachemy-1/), tous bâtis sur les annotations de type. Les exemples ont été exécutés avec **Python 3.12** et vérifiés avec **mypy**.

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* **Annoter** paramètres, valeurs de retour et variables.
* **Typer** les collections avec `list[int]`, `dict[str, float]`.
* Exprimer une valeur **optionnelle** ou une **union** avec `X | None`.
* Créer des **alias** de type pour clarifier les signatures.
* **Vérifier** votre code avec mypy et comprendre ses limites.

## Qu'est-ce qu'un type hint

Section intitulée « Qu'est-ce qu'un type hint »

Un **type hint** (indice de type) est une **annotation** ajoutée au code pour préciser le type attendu. La syntaxe repose sur deux-points pour les variables et paramètres, et sur `->` pour la valeur de retour d'une fonction.

```
def saluer(nom: str) -> str:
    return f"Bonjour {nom}"

age: int = 30
```

Point essentiel : **Python ignore ces annotations à l'exécution**. Elles ne convertissent ni ne valident les valeurs. Un appel avec un mauvais type **s'exécute quand même**.

```
def double(x: int) -> int:
    return x * 2

double("oups")   # aucune erreur : renvoie 'oupsoups'
```

Les annotations sont donc un **contrat**, pas une contrainte : ce sont des **outils externes** (mypy, l'éditeur) qui les font respecter. C'est ce qui distingue le type hinting d'un vrai typage statique comme en Java.

## Annoter fonctions et variables

Section intitulée « Annoter fonctions et variables »

L'usage le plus courant est d'annoter les **paramètres** et la **valeur de retour** d'une fonction. C'est là que les annotations rendent le plus service : elles décrivent le contrat de la fonction d'un coup d'œil.

```
def moyenne(notes: list[float]) -> float:
    return sum(notes) / len(notes)

def est_majeur(age: int) -> bool:
    return age >= 18
```

Une fonction qui ne renvoie rien s'annote avec **`None`** :

```
def afficher(message: str) -> None:
    print(message)
```

## Typer les collections

Section intitulée « Typer les collections »

Depuis **Python 3.9** (PEP 585), on annote les collections avec les **types natifs** directement suivis de crochets, sans rien importer :

```
notes: list[float] = [12.0, 15.5]
ages: dict[str, int] = {"Alice": 30, "Bob": 25}
coord: tuple[int, int] = (10, 20)
tags: set[str] = {"prod", "web"}
```

Les crochets précisent le **type des éléments** : `list[float]` est une liste de flottants, `dict[str, int]` associe des clés `str` à des valeurs `int`.

## Valeurs optionnelles et unions

Section intitulée « Valeurs optionnelles et unions »

Une valeur qui peut être **absente** (`None`) est très fréquente. Depuis **Python 3.10** (PEP 604), on l'exprime avec l'opérateur **`|`** :

```
def chercher_utilisateur(nom: str) -> str | None:
    # renvoie l'email, ou None si l'utilisateur n'existe pas
    ...
```

Le `|` sert plus largement à décrire une **union** de plusieurs types :

```
def normaliser(valeur: int | str) -> str:
    return str(valeur)
```

## Alias de type

Section intitulée « Alias de type »

Quand un type devient long ou revient souvent, un **alias** clarifie les signatures. Depuis **Python 3.12** (PEP 695), on le déclare avec le mot-clé **`type`** :

```
type Vecteur = list[float]
type Coordonnees = dict[str, tuple[float, float]]

def norme(v: Vecteur) -> float:
    return sum(x * x for x in v) ** 0.5
```

Sur une version antérieure à 3.12, un simple assignement fait aussi l'affaire : `Vecteur = list[float]`.

## Vérifier son code avec mypy

Section intitulée « Vérifier son code avec mypy »

Les annotations ne servent vraiment que si un outil les **contrôle**. **mypy** est le vérificateur de type de référence : il analyse le code **sans l'exécuter** et signale les incompatibilités.

Fenêtre de terminal

```
pip install mypy
mypy mon_projet/
```

Sur un fichier où une variable reçoit le mauvais type, mypy le détecte **avant** l'exécution :

```
def double(x: int) -> int:
    return x * 2

resultat: str = double(21)   # bug : double renvoie un int
```

```
error: Incompatible types in assignment
(expression has type "int", variable has type "str")  [assignment]
```

C'est tout l'intérêt : attraper une classe entière de bugs **avant** qu'ils n'atteignent la production. On intègre mypy en [pre-commit](/docs/outils/qualite-code/pre-commit/) et en **CI/CD** pour qu'il tourne à chaque commit. **pyright** est une alternative rapide, intégrée à [Visual Studio Code](/docs/developper/autres-outils/ide/visual-studio-code/).

## Aller plus loin : TypedDict, Protocol et génériques

Section intitulée « Aller plus loin : TypedDict, Protocol et génériques »

Pour des besoins plus précis, le module `typing` fournit des outils avancés.

Un **`TypedDict`** décrit la **forme** attendue d'un dictionnaire, pratique pour une réponse JSON ou une configuration :

```
from typing import TypedDict

class Utilisateur(TypedDict):
    nom: str
    age: int

u: Utilisateur = {"nom": "Alice", "age": 30}
```

Un **`Protocol`** définit un **typage structurel** : n'importe quel objet possédant les bonnes méthodes est accepté, sans héritage explicite. C'est le *duck typing*, mais vérifié.

```
from typing import Protocol

class Fermable(Protocol):
    def close(self) -> None: ...

def liberer(ressource: Fermable) -> None:
    ressource.close()   # tout objet avec close() convient
```

Enfin, on écrit des **fonctions génériques** avec la syntaxe **PEP 695** (Python 3.12), sans déclarer de `TypeVar` :

```
def premier[T](elements: list[T]) -> T:
    return elements[0]

premier([1, 2, 3])        # mypy sait que le résultat est un int
premier(["a", "b"])       # ... et ici un str
```

## Pourquoi annoter son code

Section intitulée « Pourquoi annoter son code »

Adopter les type hints demande un petit effort, vite rentabilisé :

* **Moins de bugs** : mypy attrape les erreurs de type avant l'exécution.
* **Meilleure autocomplétion** : l'éditeur connaît les types et propose les bonnes méthodes.
* **Documentation vivante** : la signature dit exactement ce que la fonction attend et renvoie.
* **Écosystème moderne** : **Pydantic**, **FastAPI**, les **dataclasses** et [SQLAlchemy 2.0](/docs/developper/programmation/python/sqlachemy-1/) s'appuient sur les annotations pour valider, sérialiser ou générer du code.

Inutile de tout annoter d'un coup : commencez par les **signatures de fonctions** publiques, là où le contrat compte le plus.

## Contrôle de connaissances

Section intitulée « Contrôle de connaissances »

Vérifiez que l'essentiel de ce guide est acquis. Les questions portent uniquement sur ce qui vient d'être expliqué ici.

### Contrôle de connaissances

Validez vos connaissances avec ce quiz interactif

**6** questions

**6** min.

**70%** requis

#### Informations

* Le chronomètre démarre au clic sur *Démarrer*
* Questions à choix multiples, vrai/faux et réponses courtes
* Vous pouvez naviguer entre les questions
* Les résultats détaillés sont affichés à la fin

Démarrer le quiz

Lance le quiz et démarre le chronomètre

## À retenir

Section intitulée « À retenir »

* Un **type hint** annote le type attendu (`x: int`, `-> str`) sans être vérifié à l'exécution.
* La vérification se fait avec un **outil externe** (mypy, pyright), jamais par l'interpréteur.
* Depuis Python 3.9, on type les collections en natif : **`list[int]`**, **`dict[str, float]`**.
* Depuis Python 3.10, une valeur optionnelle s'écrit **`X | None`** (au lieu de `Optional[X]`).
* Le mot-clé **`type`** (3.12) crée des **alias** lisibles.
* **mypy** attrape les erreurs de type avant l'exécution ; on l'intègre en pre-commit et en CI.
* **`TypedDict`** et **`Protocol`** affinent le typage des structures et des interfaces.
* Les annotations sont la **base** de Pydantic, FastAPI, des dataclasses et de SQLAlchemy 2.0.

## FAQ : les type hints en Python

Section intitulée « FAQ : les type hints en Python »

Qu'est-ce que le type hinting en Python ?

Le type hinting consiste à annoter le code avec les types attendus, par exemple def f(x: int) -> str. Ces annotations documentent le code, alimentent l'autocomplétion et permettent à mypy de détecter des erreurs avant l'exécution. Elles n'ont aucun effet sur le programme.

Les annotations de type sont-elles vérifiées à l'exécution en Python ?

Non. Python ignore les annotations au runtime : elles ne convertissent ni ne valident les valeurs. Un code annoté qui reçoit un mauvais type s'exécute quand même. La vérification se fait en amont avec un outil externe comme mypy ou pyright, ou dans l'éditeur, jamais automatiquement à l'exécution.

Comment typer une liste ou un dictionnaire en Python ?

Depuis Python 3.9, on utilise les types natifs entre crochets : list\[int] pour une liste d'entiers, dict\[str, float] pour un dictionnaire de chaînes vers des flottants, tuple\[int, str] ou set\[str]. Avant 3.9, il fallait importer List et Dict depuis le module typing, aujourd'hui inutile.

Comment indiquer qu'une valeur peut être None en Python ?

Depuis Python 3.10, on écrit le type suivi de | None, par exemple str | None pour une valeur qui est soit une chaîne, soit None. Cette syntaxe remplace Optional\[str] du module typing. Le | sert aussi aux unions générales, comme int | str pour une valeur qui accepte deux types.

Comment vérifier les types d'un projet Python avec mypy ?

Installez mypy avec pip, puis lancez mypy sur votre fichier ou dossier. Il analyse les annotations et signale les incompatibilités, par exemple une chaîne passée là où un entier est attendu, sans exécuter le code. On l'intègre ensuite en pre-commit et en CI pour vérifier les types à chaque commit.

À quoi servent TypedDict et Protocol en Python ?

TypedDict décrit la forme attendue d'un dictionnaire, utile pour du JSON ou une config. Protocol définit un typage structurel : tout objet qui possède les bonnes méthodes est accepté, sans héritage. Les deux affinent les annotations pour des structures et des interfaces précises.

## Pour aller plus loin

Section intitulée « Pour aller plus loin »

Les annotations prennent tout leur sens avec les outils qui s'en servent.

* [Analyser son code Python](/docs/developper/programmation/python/linting/) : brancher mypy à côté de [Ruff](/docs/developper/programmation/python/uv/) pour un contrôle qualité complet.
* [SQLAlchemy : modèles typés](/docs/developper/programmation/python/sqlachemy-1/) : un cas concret où les annotations définissent les colonnes.

Soutenez-moi !

---

Powered by [curl.md](https://curl.md)