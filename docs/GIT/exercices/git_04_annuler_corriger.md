# Git, exercice 4 : Annuler et corriger

> **Niveau** : débutant à intermédiaire · **Durée estimée** : 60 minutes · **Prérequis** : exercices 2 et 3

---

## 1. Objectifs

- Annuler des modifications à chaque étape (travail, index, commit).
- Distinguer `restore`, `reset` (3 modes) et `revert`.
- Corriger le dernier commit avec `--amend`.
- Utiliser `reflog` pour retrouver un commit « perdu ».

---

## 2. Rappels de cours

### Quelle commande, selon la situation ?

| Situation | Commande |
|-----------|----------|
| Annuler des modifs **non indexées** d'un fichier | `git restore <fichier>` |
| **Désindexer** un fichier (garder les modifs) | `git restore --staged <fichier>` |
| Corriger le **dernier commit** (message ou contenu) | `git commit --amend` |
| Défaire un commit **local**, garder les modifs | `git reset --soft` / `--mixed HEAD~1` |
| Défaire un commit **local** et **jeter** les modifs | `git reset --hard HEAD~1` (destructeur) |
| Annuler un commit **déjà partagé** | `git revert <commit>` |
| Retrouver un état passé | `git reflog` |

### Les trois modes de `reset`

| Mode | Déplace `HEAD` | Index | Fichiers |
|------|----------------|-------|----------|
| `--soft` | oui | conservé | conservés |
| `--mixed` (défaut) | oui | **réinitialisé** | conservés |
| `--hard` | oui | réinitialisé | **réinitialisés (perdus)** |

### `reset` ou `revert` ?

- `reset` **réécrit l'historique** : acceptable en local, **dangereux** sur une branche déjà poussée.
- `revert` crée un **nouveau commit** qui annule un précédent : sûr pour l'historique partagé.

### Notation utile

`HEAD` = commit courant · `HEAD~1` = son parent · `HEAD~3` = trois commits avant.

### Le filet de sécurité : `reflog`

`git reflog` journalise tous les déplacements de `HEAD`, même après un `reset --hard`. Un commit « perdu » reste récupérable pendant plusieurs semaines tant qu'il n'est pas nettoyé.

---

## 3. Énoncé

Prépare un dépôt `git_ex04` avec au moins 5 commits sur un fichier `liste.txt` (un élément ajouté par commit).

### Partie A : Annuler dans le répertoire de travail

1. Modifie `liste.txt` sans indexer, puis annule cette modification.
2. Modifie, **indexe**, puis retire le fichier de l'index sans perdre le changement.

### Partie B : Corriger le dernier commit

1. Fais un commit avec une **faute** dans le message, corrige-la.
2. Fais un commit en **oubliant un fichier**, ajoute-le au même commit.

### Partie C : Les trois `reset`

Pour **chacun** des trois modes : fais un commit supplémentaire, puis annule-le avec ce mode. Après chaque essai, note l'état de l'historique, de l'index et du fichier. Complète toi-même le tableau du cours avec tes observations.

### Partie D : `revert`

1. Choisis un commit **au milieu** de l'historique et annule-le avec `revert`.
2. Observe l'historique : qu'est-ce qui diffère d'un `reset` ?

### Partie E : Sauvetage avec `reflog`

1. Fais volontairement un `reset --hard` de 2 commits en arrière.
2. Constate que ces commits ont disparu du `log`.
3. Retrouve-les avec `reflog` et ramène ta branche à l'état d'avant.

### Partie F : Réflexion

Écris en 5 lignes : dans quels cas utiliser `reset`, dans quels cas `revert` ? Quel est le risque à réécrire un historique partagé ?

---

## 4. Pistes

- Les commandes `restore` et `switch` existent depuis Git 2.23 (avant, on utilisait `checkout` pour tout).
- Après un `revert`, Git peut ouvrir l'éditeur pour le message : enregistre et ferme.
- `reflog` affiche des entrées `HEAD@{n}` : tu peux faire un `reset` vers l'une d'elles.
- Pour effacer un fichier non suivi : `git clean`, **avec `-n` d'abord**.

---

## 5. Bonnes pratiques

1. **Avant une opération risquée**, vérifie `git status` et crée une branche de sauvegarde.
2. Ne réécris **jamais** un historique déjà poussé sur une branche partagée.
3. `reset --hard` détruit le travail non commité : relis deux fois.
4. `--amend` modifie le commit (nouveau hash) : à limiter aux commits non poussés.
5. En cas de panique : ne fais rien de plus, consulte `reflog`.

---

## 6. Critères de réussite

- [ ] Je choisis la bonne commande selon la situation
- [ ] Je sais expliquer `--soft`, `--mixed` et `--hard`
- [ ] J'ai récupéré un commit perdu grâce à `reflog`
- [ ] Je sais pourquoi `revert` est plus sûr sur un historique partagé

---

## 7. Pour aller plus loin

- Découvre `git restore --source=<commit> <fichier>` pour récupérer un fichier d'un ancien commit.
- Explore `git bisect` pour trouver le commit qui a introduit un bug.

*Prochain exercice : **05 · Les branches**.*
