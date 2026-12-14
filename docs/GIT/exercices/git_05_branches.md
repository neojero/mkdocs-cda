# Git, exercice 5 : Les branches

> **Niveau** : intermédiaire · **Durée estimée** : 60 minutes · **Prérequis** : exercices 2 à 4

---

## 1. Objectifs

- Comprendre ce qu'est une branche (un simple pointeur).
- Créer, changer, renommer et supprimer des branches.
- Fusionner (`merge`) et distinguer fast-forward et merge commit.
- Visualiser l'historique en graphe.

---

## 2. Rappels de cours

### Une branche = un pointeur mobile

Une branche pointe vers un commit. `HEAD` indique la branche (ou le commit) sur laquelle tu travailles. Créer une branche est **instantané et gratuit**.

```text
          feature
             ▼
A ── B ── C ── D
          ▲
         main
```

### Commandes

| Commande | Rôle |
|----------|------|
| `git branch` | liste les branches (`-a` : avec les distantes, `-vv` : détails) |
| `git branch <nom>` | crée |
| `git switch <nom>` | change de branche |
| `git switch -c <nom>` | crée **et** change |
| `git branch -m <ancien> <nouveau>` | renomme |
| `git branch -d <nom>` | supprime (`-D` force) |
| `git merge <nom>` | fusionne `<nom>` dans la branche **courante** |
| `git log --oneline --graph --all` | graphe |

### Deux types de fusion

- **Fast-forward** : la branche cible n'a pas bougé, Git avance simplement son pointeur. Pas de nouveau commit.
- **Merge commit** : les deux branches ont divergé, Git crée un commit de fusion à deux parents. Option `--no-ff` pour forcer un merge commit.

### Convention de nommage

`feature/ajout-recherche`, `fix/division-zero`, `docs/readme`. Pas d'espaces ni d'accents.

### Changer de branche avec des modifications en cours

Git refuse si elles entrent en conflit avec la branche cible. Solution : commiter d'abord, ou utiliser `stash` (exercice 10).

---

## 3. Énoncé

Dans `git_ex05`, crée un projet avec 3 commits sur `main`.

### Partie A : Manipuler

1. Liste tes branches. Sur laquelle es-tu ?
2. Crée une branche `feature/tri` et bascule dessus (en une commande, puis refais-le en deux commandes sur une autre branche pour comparer).
3. Fais 2 commits sur `feature/tri`, puis reviens sur `main` et constate que les fichiers ont changé.

### Partie B : Fast-forward

Fusionne `feature/tri` dans `main`. Observe `log --graph` : y a-t-il un commit de fusion ? Pourquoi ?

### Partie C : Merge commit

1. Crée `feature/recherche` depuis `main`, fais-y un commit.
2. Reviens sur `main`, fais un commit **sur un autre fichier**.
3. Fusionne `feature/recherche`. Que se passe-t-il cette fois ? Compare le graphe avec la partie B.
4. Refais l'expérience en forçant un merge commit même quand le fast-forward serait possible.

### Partie D : Plusieurs branches parallèles

Crée trois branches en parallèle, chacune avec ses commits, fusionne-les dans `main` l'une après l'autre. Dessine à la main le graphe attendu **avant** de l'afficher, puis compare.

### Partie E : Ménage

1. Supprime les branches déjà fusionnées.
2. Tente de supprimer une branche **non fusionnée** : que dit Git ? Que fait l'option de force ?
3. Renomme une branche.
4. Liste les branches déjà fusionnées dans `main`.

### Partie F : HEAD détaché

Place-toi directement sur un ancien commit (par son hash), observe le message de Git, fais un commit, puis retrouve-toi **sans perdre** ce commit.

---

## 4. Pistes

- Pour voir où pointe chaque branche : `git log --oneline --graph --decorate --all`.
- Fusion forcée : option `--no-ff`.
- Branches déjà fusionnées : `git branch --merged`.
- HEAD détaché : `git switch --detach <hash>`, et pour sauvegarder : crée une branche à cet endroit.

---

## 5. Bonnes pratiques

1. **Une branche par tâche** (fonctionnalité, correction).
2. Garde `main` toujours dans un état fonctionnel.
3. Branches **courtes** : plus elles vivent longtemps, plus les conflits sont probables.
4. Supprime les branches fusionnées.
5. Nomme explicitement : `feature/…`, `fix/…`.

---

## 6. Critères de réussite

- [ ] Je sais expliquer qu'une branche est un pointeur
- [ ] Je distingue fast-forward et merge commit, et je sais en provoquer un de chaque
- [ ] Mon graphe correspond à celui que j'avais dessiné
- [ ] Je sais sortir proprement d'un HEAD détaché

---

## 7. Pour aller plus loin

- Découvre `git merge --squash`.
- Explore les stratégies de branches : GitHub Flow, Git Flow, trunk-based.

*Prochain exercice : **06 · Dépôt distant : GitHub / GitLab**.*
