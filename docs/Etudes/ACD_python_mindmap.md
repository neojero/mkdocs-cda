# Mindmap de la formation Python pour administrateurs système

---

## 1. Carte mentale (Mermaid)

Le bloc ci-dessous s'affiche comme un schéma dans les éditeurs compatibles Mermaid (GitHub, GitLab, VS Code avec extension, Obsidian, etc.). Sinon, la version texte de la section 2 contient exactement le même contenu.

```mermaid
---
config:
  mindmap:
    colorBy: depth
  themeVariables:
    git0: '#16d6c6'
    cScale1: '#bfdbfe'
    cScaleLabel1: '#172554'
    cScale2: '#bbf7d0'
    cScaleLabel2: '#14532d'
    cScale3: '#fde68a'
    cScaleLabel3: '#451a03'
    cScale4: '#fd8e8a'
    cScaleLabel4: '#301202'
---
mindmap
  root((Python - ACD))
    Le noyau - priorite 1
      Environnement venv et pip
      Syntaxe variables types f-strings
      Conditions if elif else
      Boucles for while range
      Listes et dictionnaires
      Fonctions def return docstring
      Fichiers open et pathlib
      Erreurs try except codes de retour
    Automatisation - priorite 2
      Modules imports pip
      Bibliotheque standard os re json
      argparse et variables d environnement
      subprocess sans shell=True
      logging a la place de print
      JSON et YAML
      API REST avec requests et timeout
    Qualite - priorite 3
      Tests assert et pytest
      Qualite PEP 8 et lint
      Gestion des secrets
      Comprehensions de listes
    A repousser
      Classes et heritage en lecture seule
      Decorateurs generateurs asynchrone
```

![Mindmap](../../asset/mindmap_formation_python_admins_systeme.svg)

---

## 2. Version texte (plan hiérarchique)

- **Python pour administrateurs système**
  - **Le noyau** *(priorité 1)*
    - Environnement : `venv`, `pip`
    - Syntaxe, variables, types, f-strings
    - Conditions : `if` / `elif` / `else`
    - Boucles : `for`, `while`, `range`
    - Listes et dictionnaires (le dictionnaire est le miroir direct de JSON)
    - Fonctions : `def`, `return`, docstring
    - Fichiers : `open`, `pathlib`
    - Erreurs : `try` / `except`, codes de retour
  - **Automatisation** *(priorité 2)*
    - Modules, imports, `pip`
    - Bibliothèque standard : `os`, `re`, `json`, `shutil`, `datetime`
    - `argparse` et variables d'environnement
    - `subprocess` (jamais `shell=True`)
    - `logging` à la place de `print`
    - JSON et YAML
    - API REST avec `requests` (toujours un `timeout`)
  - **Qualité** *(priorité 3)*
    - Tests : `assert`, `pytest`
    - Qualité : PEP 8, lint (`ruff`, `flake8`)
    - Gestion des secrets
    - Compréhensions de listes
  - **À repousser**
    - Classes et héritage (lecture seule)
    - Décorateurs, générateurs, asynchrone

---

## 3. Correspondance avec la progression en 7 étapes

| Branche de la carte | Étape(s) de la progression |
|---------------------|----------------------------|
| Le noyau : environnement, syntaxe, conditions, boucles | Étape 1 |
| Le noyau : listes, dictionnaires, fonctions | Étape 2 |
| Le noyau : fichiers, erreurs ; JSON et YAML | Étape 3 |
| Automatisation : modules, `argparse`, `subprocess`, `logging` | Étape 4 |
| Automatisation : API REST avec `requests` ; secrets | Étape 5 |
| Qualité : tests, lint, Git | Étape 6 |
| Toutes les branches | Étape 7 (mini-projet) |

---
