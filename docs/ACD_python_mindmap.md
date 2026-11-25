# Mindmap de la formation Python pour administrateurs système

> Suite du document « bases de Python ». Ce fichier contient la carte mentale (au format Mermaid) et sa version texte.
> Statut : **proposition à valider**.

---

## 1. Carte mentale (Mermaid)

Le bloc ci-dessous s'affiche comme un schéma dans les éditeurs compatibles Mermaid (GitHub, GitLab, VS Code avec extension, Obsidian, etc.). Sinon, la version texte de la section 2 contient exactement le même contenu.

```mermaid
mindmap
  root((Python pour admins systeme))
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

## 3. Comment l'utiliser en formation

| Usage | Suggestion |
|-------|------------|
| **Séance d'ouverture** | Présenter la carte entière : les apprenants voient la destination avant de partir |
| **Fil conducteur** | La reprendre en début de chaque séance en surlignant la branche en cours |
| **Auto-évaluation** | Leur faire colorer chaque thème : « je ne connais pas », « je lis », « j'écris seul » |
| **Positionnement** | La même carte sert de base au test de positionnement du Module 0 |
| **Bilan de fin** | Comparer la carte colorée du début et celle de la fin : la progression devient visible |

---

## 4. Correspondance avec la progression en 7 étapes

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

## 5. Prochaines étapes possibles (à choisir)

- [ ] Détailler l'**étape 1** en séquences pédagogiques.
- [ ] Transformer la carte en **grille d'auto-évaluation** (une ligne par thème, trois niveaux).
- [ ] Construire le **test de positionnement** à partir de la carte.
- [ ] Rédiger les **énoncés d'exercices** pour les étapes 1 à 3.
