# Git, exercice 2 : Les 3 états et premiers commits

> **Niveau** : débutant · **Durée estimée** : 60 minutes · **Prérequis** : exercice 1

---

## 1. Objectifs

- Comprendre les **3 zones** de Git : répertoire de travail, index (staging area), dépôt.
- Maîtriser le cycle `modifier → add → commit`.
- Lire `git status`, `git diff` et `git log`.
- Comprendre ce qu'est un commit et son identifiant.

---

## 2. Rappels de cours

### Le modèle à 3 états

```text
 Répertoire de travail      Index (staging)         Dépôt local (.git)
 ┌────────────────────┐     ┌────────────────┐     ┌──────────────────┐
 │ fichiers que tu    │ add │ ce qui sera    │ com │ historique       │
 │ édites             │ ──▶ │ dans le        │ ──▶ │ des commits      │
 │ (modifié)          │     │ prochain commit│ mit │ (validé)         │
 └────────────────────┘     └────────────────┘     └──────────────────┘
```

Un fichier peut être : **non suivi** (*untracked*), **modifié**, **indexé** (*staged*), **validé** (*committed*).

### Commandes essentielles

| Commande | Rôle |
|----------|------|
| `git init` | crée un dépôt (dossier caché `.git`) |
| `git status` | état des fichiers (`-s` pour la version courte) |
| `git add <fichier>` / `git add .` | place dans l'index |
| `git commit -m "message"` | enregistre l'index dans l'historique |
| `git diff` | modifications **non indexées** |
| `git diff --staged` | modifications **indexées** |
| `git log` | historique (`--oneline`, `--graph`) |
| `git show <commit>` | détail d'un commit |
| `git rm`, `git mv` | supprimer / renommer en le signalant à Git |

### Anatomie d'un commit

Un commit contient : un **instantané** du projet, un auteur, une date, un message, et un lien vers son **parent**. Il est identifié par un hash (ex. `a1b2c3d`).

### Pourquoi l'index ?

Il permet de **choisir** ce qui entre dans un commit (par exemple 2 fichiers modifiés sur 5) pour des commits cohérents. `git add -p` permet même de choisir **morceau par morceau**.

---

## 3. Énoncé

Dans un dossier `git_ex02`, **ne copie pas de commandes toutes faites** : cherche, essaie, observe.

### Partie A : Premier dépôt

1. Initialise un dépôt. Repère le dossier `.git` (et à quoi il sert).
2. Crée `README.md` avec un titre. Lis `git status` : dans quel état est le fichier ?
3. Indexe-le, relis `git status`, puis fais un premier commit.

### Partie B : Observer les 3 états

1. Crée `notes.txt` avec 3 lignes et `app.py` avec une ligne.
2. Indexe **uniquement** `notes.txt`. Relis `git status` : trouve quel fichier est dans quelle zone.
3. Modifie `notes.txt` **après** l'avoir indexé. Que dit `git status` ? Compare `git diff` et `git diff --staged` et explique la différence.
4. Commit seulement `notes.txt` (avec le contenu indexé), puis traite `app.py` dans un 2e commit.

### Partie C : Historique

1. Fais 3 modifications successives du même fichier, **un commit chacune**.
2. Affiche l'historique complet, puis compact (une ligne par commit).
3. Affiche le détail du dernier commit, puis celui d'un commit plus ancien.
4. Retrouve **qui** a modifié **quelle ligne** d'un fichier et dans quel commit (`blame`).

### Partie D : Supprimer et renommer

Renomme `app.py` en `main.py` avec Git, supprime `notes.txt`, et regarde ce que Git affiche dans `status` avant le commit.

### Partie E : Commit partiel

Modifie **deux endroits éloignés** d'un même fichier et fais **deux commits distincts**, un par modification.

---

## 4. Pistes

- Dossier caché : `ls -a` (Linux), `dir /a` (Windows) ou `Get-ChildItem -Force` (PowerShell).
- Fichier modifié après indexation : il apparaît **deux fois** dans `status`.
- `git log` propose `--oneline`, `--stat`, `-p`.
- Commit partiel : `git add -p` (réponds `y`, `n`, `s` pour découper).
- Si l'éditeur s'ouvre et te bloque (vim) : `:q!` pour quitter sans enregistrer, ou configure ton éditeur (exercice 1).

---

## 5. Bonnes pratiques

1. **Un commit = un changement logique** (commits atomiques).
2. Lis **toujours** `git status` avant un commit.
3. Utilise `git diff --staged` pour relire ce que tu vas valider.
4. Commit souvent, par petites étapes.
5. Ne commite jamais du code qui ne fonctionne pas dans une branche partagée.

---

## 6. Critères de réussite

- [ ] Je sais dessiner les 3 zones et situer chaque commande
- [ ] Je sais expliquer `git diff` vs `git diff --staged`
- [ ] J'ai réalisé un commit partiel avec `add -p`
- [ ] Mon historique contient au moins 6 commits lisibles

---

## 7. Pour aller plus loin

- Explore le contenu de `.git/` (`HEAD`, `objects/`).
- Cherche ce que fait `git commit -a` et pourquoi il est à utiliser avec prudence.

*Prochain exercice : **03 · `.gitignore` et bonnes pratiques de commit**.*
