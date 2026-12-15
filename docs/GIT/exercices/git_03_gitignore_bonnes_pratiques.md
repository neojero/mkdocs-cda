# Git, exercice 3 : `.gitignore` et bonnes pratiques de commit

> **Niveau** : débutant · **Durée estimée** : 45 minutes · **Prérequis** : exercice 2

---

## 1. Objectifs

- Exclure les fichiers inutiles ou sensibles avec `.gitignore`.
- Rédiger des messages de commit clairs.
- Faire des commits atomiques.
- Savoir ce qui ne doit **jamais** être versionné.

---

## 2. Rappels de cours

### Que ne pas versionner ?

| Catégorie | Exemples |
|-----------|----------|
| Environnements et dépendances | `.venv/`, `node_modules/` |
| Fichiers générés | `__pycache__/`, `*.pyc`, `dist/`, `build/` |
| Fichiers de l'éditeur ou de l'OS | `.vscode/`, `.idea/`, `.DS_Store`, `Thumbs.db` |
| **Secrets** | `.env`, clés API, mots de passe, clés privées |
| Données lourdes ou locales | bases locales, journaux, gros binaires |

!!! warning "Danger"
    Un secret commité reste dans l'historique **même après suppression**. Il faut alors le considérer comme **compromis** et le révoquer.

### Syntaxe de `.gitignore`

```text
.venv/            # un dossier
*.log             # un motif
!important.log    # exception (le « ! » inverse)
/config.local     # seulement à la racine
data/*.json       # fichiers JSON dans data/
```

- `.gitignore` n'agit que sur les fichiers **non suivis**. Un fichier déjà commité reste suivi : il faut le retirer de l'index (`git rm --cached`).
- Un `.gitignore` global personnel (éditeur, OS) : `core.excludesFile`.
- Pour garder un dossier vide dans Git : y mettre un fichier `.gitkeep`.

### Un bon message de commit

```text title="Format conseillé"
Verbe à l'impératif, court (≈ 50 caractères)

Corps optionnel : pourquoi ce changement, pas seulement quoi.
```

!!! success "Exemples"
    - `Ajoute la validation du code postal`
    - `Corrige le calcul du total TTC`.
    - `feat: ajoute la recherche d'article`
    - `fix: corrige la division par zéro`
    - `docs: met à jour le README`

!!! failure "Mauvais exemples"
    - `modif`
    - `fix`
    - `ça marche`
    - `wip`

## 3. Énoncé

Travaille dans un dépôt neuf `git_ex03` (ou copie ton projet `liste_courses`).

### Partie A : Repérer le problème

1. Crée un faux projet : `main.py`, un dossier `.venv/` (avec un fichier dedans), un dossier `__pycache__/`, un fichier `.env` contenant `API_KEY=secret123`, et un `debug.log`.
2. Lis `git status` : quels fichiers y apparaissent et lesquels ne devraient **pas** être là ?

### Partie B : `.gitignore`

1. Écris un `.gitignore` adapté à un projet Python.
2. Vérifie que `status` ne montre plus que les bons fichiers.
3. Trouve la commande qui t'explique **pourquoi** un fichier donné est ignoré (quelle règle).
4. Ajoute une règle d'exception (ex. ignorer tous les `.log` sauf `important.log`) et teste-la.

### Partie C : Rattraper une erreur

1. Commite `debug.log` **par erreur**.
2. Ajoute `*.log` au `.gitignore` : le fichier reste-t-il suivi ? Pourquoi ?
3. Retire-le du suivi **sans le supprimer** du disque, puis commite.

### Partie D : Messages de commit

Réécris ces mauvais messages en messages clairs, selon le format présenté : `modif` · `fix` · `ça marche enfin` · `update stuff`. Invente le contexte réaliste de chacun.

### Partie E : Atomicité

Modifie en une seule fois : une fonction de calcul, une faute dans le README, et ajoute un nouveau fichier de test. Fais **3 commits distincts** avec des messages pertinents.

### Partie F : Fichier d'exemple

Crée `.env.example` (versionné, sans valeurs secrètes) pour documenter les variables attendues.

---

## 4. Pistes

- Explication d'une règle : `git check-ignore -v <fichier>`.
- Retirer du suivi : `git rm --cached <fichier>`.
- Modèles prêts à l'emploi : https://github.com/github/gitignore (fichier `Python.gitignore`).
- Pour tester un `.gitignore`, `git status --ignored` liste aussi les fichiers ignorés.

---

## 5. Bonnes pratiques

1. Crée le `.gitignore` **dès le premier commit**.
2. **Jamais de secrets** dans un dépôt : utilise des variables d'environnement ou un `.env` ignoré.
3. Versionne `requirements.txt`, pas `.venv`.
4. Un message de commit répond à « que fait ce commit ? » à l'impératif.
5. Évite les commits fourre-tout (« modifications diverses »).

---

## 6. Critères de réussite

- [ ] Mon `.gitignore` exclut `.venv/`, `__pycache__/`, `.env`, `*.log`
- [ ] Je sais pourquoi ajouter un fichier au `.gitignore` ne le retire pas du suivi
- [ ] Mes 3 commits de la partie E sont atomiques et bien nommés
- [ ] Je sais ce qu'il faut faire si un secret est commité

---

## 7. Pour aller plus loin

- Découvre `git clean` (supprimer les fichiers non suivis) : à utiliser avec prudence, essaie d'abord `-n` (simulation).
- Explore les outils de détection de secrets (`gitleaks`).

*Prochain exercice : **04 · Annuler et corriger**.*
