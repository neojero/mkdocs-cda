# Exercice 1 : Installation de Python

> **Niveau** : débutant · **Durée estimée** : 30 à 45 minutes · **Prérequis** : aucun

---

## 1. Objectifs

À la fin de cet exercice, tu sauras :

- installer Python sur **Windows** et sur **Linux** ;
- vérifier la version installée depuis un terminal ;
- lancer l'interpréteur interactif (le *REPL*) et exécuter un premier script ;
- utiliser `pip` pour afficher, installer et désinstaller un paquet.

---

## 2. Rappels de cours

### Qu'est-ce que Python ?

Python est un langage **interprété** : un programme appelé *interpréteur* lit ton fichier `.py` et exécute les instructions. Sans interpréteur installé, aucun programme Python ne peut tourner.

### Le terminal

| Système | Terminal courant |
|---------|------------------|
| Windows | **PowerShell** (ou Invite de commandes `cmd`) |
| Linux | **Terminal** (bash, zsh...) |

### Différence classique entre les deux systèmes

| Action | Windows | Linux |
|--------|---------|-------|
| Lancer Python | `python` (ou `py`) | `python3` |
| Lancer pip | `pip` (ou `py -m pip`) | `pip3` (ou `python3 -m pip`) |

> **Bonne pratique** : préfère toujours `python -m pip ...` (`python3 -m pip ...` sous Linux). Tu es ainsi certain que `pip` correspond bien à l'interpréteur que tu utilises.

### Qu'est-ce que `pip` ?

`pip` est le gestionnaire de paquets de Python. Il télécharge des bibliothèques depuis **PyPI** (Python Package Index, https://pypi.org).

---

## 3. Énoncé

Réalise les étapes dans l'ordre et note les résultats dans un fichier `resultats_ex01.md` (voir partie 4).

### Partie A : Installation

=== "Windows"
    1. Ouvre PowerShell et teste si Python est déjà présent (voir partie B).
    2. Sinon, télécharge l'installateur officiel sur https://www.python.org/downloads/ ou utilise winget.
    3. Lance l'installateur et **coche la case « Add python.exe to PATH »** avant de cliquer sur *Install Now*.

=== "Linux (Debian / Ubuntu)"
    1. Python 3 est souvent déjà installé. Vérifie d'abord (partie B).
    2. Sinon, installe-le avec ton gestionnaire de paquets. Pour Debian/Ubuntu, il te faudra aussi les paquets `python3-pip` et `python3-venv` (utile pour l'exercice 2).
    3. Si tu es sur une autre distribution (Fedora, Arch...), cherche l'équivalent de la commande d'installation.

!!! infos "Pourquoi cocher PATH sous Windows ?"
    Le `PATH` est la liste des dossiers où le système cherche les programmes. Sans cette case, la commande `python` sera « introuvable » dans le terminal. C'est l'erreur n°1 des débutants.

### Partie B : Vérification

1. Affiche la version de Python installée.
2. Affiche la version de `pip`.
3. Affiche le **chemin** de l'exécutable Python utilisé (indice : `where` sous Windows, `which` sous Linux).

### Partie C : Interpréteur interactif (REPL)

1. Lance l'interpréteur interactif depuis le terminal.
2. Tape ces expressions, une par une, et note ce qui s'affiche :
   - `2 + 3 * 4`
   - `"Bonjour" + " " + "Python"`
   - `10 / 3` puis `10 // 3` puis `10 % 3`
   - `print("Hello world")`
3. Quitte l'interpréteur (indice : `exit()` ou `Ctrl+Z` puis Entrée sous Windows, `Ctrl+D` sous Linux).

### Partie D : Premier script

1. Crée un dossier de travail nommé `python_formation` où tu veux.
2. Dans ce dossier, crée un fichier `bonjour.py` contenant un script qui affiche : `Bonjour, je démarre Python !`
3. Exécute-le depuis le terminal, **en étant placé dans son dossier**.

### Partie E : Découverte de `pip`

1. Affiche la liste des paquets déjà installés.
2. Installe le paquet `rich` (une bibliothèque d'affichage coloré).
3. Affiche les informations détaillées sur `rich` (version, auteur...).
4. Dans le REPL, vérifie que l'import fonctionne, puis teste la fonction `print` de `rich` avec un texte.
5. Désinstalle `rich`.

!!! warning "Attention"
    Ici, tu installes globalement. À l'exercice 2, tu apprendras pourquoi c'est généralement une **mauvaise pratique** et comment l'éviter avec `venv`. Ne t'inquiète pas, nous allons voir cela tout de suite après.

---

## 4. Livrable

Crée un fichier `resultats_ex01.md` dans `python_formation` avec ces rubriques à compléter :

```markdown
# Résultats de l'exercice 1

- Système utilisé :
- Version de Python :
- Version de pip :
- Chemin de l'exécutable Python :
- Résultat de `10 / 3`, `10 // 3`, `10 % 3` :
- Sortie de bonjour.py :
- Version de `rich` installée :
- Difficultés rencontrées :
```

---

## 5. Pistes (à ouvrir seulement si tu bloques)

- **Version de Python** : cherche l'option `--version`.
- **Chemin de l'exécutable** : `where python` (Windows), `which python3` (Linux).
- **Lister les paquets** : la sous-commande de pip s'appelle `list`.
- **Installer / désinstaller** : sous-commandes `install` et `uninstall`.
- **Infos sur un paquet** : sous-commande `show`.
- **Message « commande introuvable »** : le `PATH` n'est probablement pas configuré (Windows) ou le paquet n'est pas installé (Linux). Sous Windows, tente `py` à la place de `python`.
- **Sous Linux, erreur `externally-managed-environment`** : normal sur les distributions récentes. Elle protège le Python du système. Note-la dans tes difficultés : l'exercice 2 (`venv`) est la vraie solution.

---

## 6. Bonnes pratiques à retenir

1. **Utilise Python 3** (jamais Python 2, abandonné depuis 2020).
2. Préfère `python -m pip` à `pip` seul.
3. **N'installe pas de paquets dans le Python du système** sans raison : on utilisera un environnement virtuel.
4. **Lis les messages d'erreur** : ils disent presque toujours ce qui ne va pas, et la dernière ligne est la plus utile.
5. Télécharge Python uniquement depuis **python.org** ou le gestionnaire de paquets de ta distribution.

---

## 7. Critères de réussite

- [ ] `python --version` (ou `python3 --version`) affiche une version 3.x
- [ ] `pip` répond et sa version est notée
- [ ] J'ai utilisé le REPL et noté les résultats des opérations
- [ ] `bonjour.py` s'exécute et affiche le bon message
- [ ] J'ai installé, utilisé puis désinstallé `rich`
- [ ] Mon fichier `resultats_ex01.md` est rempli

---

## 8. Pour aller plus loin (facultatif)

- Regarde ce que fait `python -c "print('salut')"`.
- Explore `python -m site` pour voir où Python cherche ses bibliothèques.
- Cherche la différence entre `python -m pip list` et `python -m pip freeze`.

---

*Prochain exercice : **02 · Environnement `venv` et structure de projet**.*
