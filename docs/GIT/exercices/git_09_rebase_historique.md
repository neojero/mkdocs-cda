# Git, exercice 9 : Rebase et historique propre

> **Niveau** : intermédiaire à avancé · **Durée estimée** : 60 à 90 minutes · **Prérequis** : exercices 4, 5 et 7

---

## 1. Objectifs

- Comprendre `rebase` par opposition à `merge`.
- Mettre une branche à jour avec `rebase`.
- Nettoyer ses commits avec `rebase -i`.
- Connaître la **règle d'or** et savoir en sortir en cas de problème.

---

## 2. Rappels de cours

### Merge ou rebase ?

```text
Avant :           A ── B ── C        (main)
                       \
                        D ── E       (feature)

Merge  : crée un commit de fusion M  → historique fidèle, avec des « losanges »
Rebase : rejoue D et E au-dessus de C → historique linéaire
                A ── B ── C ── D' ── E'
```

Le rebase **réécrit** les commits (D' et E' ont de nouveaux hashs).

### La règle d'or

> **Ne rebase jamais des commits que d'autres ont déjà récupérés** (branche partagée). Rebase uniquement **tes** commits locaux ou ta propre branche de travail.

### Commandes

| Commande | Rôle |
|----------|------|
| `git rebase main` | rejoue la branche courante sur `main` |
| `git rebase --continue` | après résolution d'un conflit |
| `git rebase --abort` | annule tout |
| `git rebase -i HEAD~4` | réécrit interactivement les 4 derniers commits |
| `git pull --rebase` | `fetch` + rebase au lieu de merge |
| `git push --force-with-lease` | pousse une branche réécrite, plus sûr que `--force` |

### Actions de `rebase -i`

| Action | Effet |
|--------|-------|
| `pick` | garder tel quel |
| `reword` | changer le message |
| `squash` | fusionner avec le commit précédent (messages combinés) |
| `fixup` | fusionner en jetant le message |
| `drop` | supprimer le commit |
| ordre des lignes | réordonner les commits |

### Merge ou rebase : que choisir ?

| Besoin | Choix |
|--------|-------|
| Mettre à jour ma branche perso depuis `main` | rebase (ou merge, selon les règles de l'équipe) |
| Intégrer une branche terminée dans `main` | merge ou squash and merge |
| Nettoyer mes commits avant la PR | `rebase -i` |
| Branche partagée | **merge uniquement** |

---

## 3. Énoncé

Travaille dans un dépôt d'entraînement (idéalement poussé sur GitHub pour les parties E et F).

### Partie A : Comparer

1. Crée la situation du schéma : `main` avance de 2 commits pendant qu'une branche `feature` a 2 commits.
2. **Copie** l'état (crée une branche de sauvegarde). Mets à jour la première avec `merge`, la seconde avec `rebase`. Compare les graphes.

### Partie B : Rebase avec conflit

Refais la situation avec une modification des **mêmes lignes**. Résous le conflit **pendant** le rebase, continue, puis note en quoi la procédure diffère d'un merge. Teste aussi l'abandon.

### Partie C : Nettoyer avec `rebase -i`

Crée une branche avec 6 commits « sales » (`wip`, `oups`, `typo`, `fix fix`, `ajout fonction`, `retire print`). Réécris l'historique pour obtenir **2 ou 3 commits propres** : regroupe, renomme, supprime, réordonne.

### Partie D : Commits de correction automatiques

Découvre `git commit --fixup <hash>` et `rebase -i --autosquash` : corrige un ancien commit sans ouvrir manuellement l'éditeur pour chaque ligne.

### Partie E : Pousser une branche réécrite

1. Pousse ta branche **avant** le rebase, puis rebase-la et tente un `push` normal : lis le rejet.
2. Pousse avec l'option sûre. Explique la différence avec `--force`.

### Partie F : La règle d'or en pratique (avec ton second clone)

Mets en scène l'accident : le clone B a récupéré ta branche, tu la rebases et la repousses, B fait `pull`. Observe le désordre (commits dupliqués ?) et décris comment l'éviter.

### Partie G : Filet de sécurité

Rate volontairement un rebase interactif, puis retrouve l'état d'avant avec `reflog`.

---

## 4. Pistes

- Avant un rebase risqué : `git branch sauvegarde`.
- Dans l'éditeur de `rebase -i`, les commits sont listés du **plus ancien au plus récent** (inverse de `log`).
- En cas de conflit pendant un rebase : les rôles « ours / theirs » sont **inversés** par rapport à un merge.
- Si tu es perdu : `git rebase --abort`.

---

## 5. Bonnes pratiques

1. Rebase **avant** de partager, merge **après**.
2. Sauvegarde ta branche avant toute réécriture.
3. Préfère `--force-with-lease` à `--force`.
4. Un historique propre aide la revue et le diagnostic (`bisect`), mais ne le polis pas au point de perdre l'information utile.
5. Respecte la **convention de ton équipe** : certaines interdisent le rebase.

---

## 6. Critères de réussite

- [ ] Je sais dessiner l'effet d'un merge et d'un rebase
- [ ] J'ai transformé 6 commits sales en 2 ou 3 propres
- [ ] Je sais énoncer et justifier la règle d'or
- [ ] Je sais utiliser `--force-with-lease` et expliquer pourquoi
- [ ] Je sais me sauver d'un rebase raté (`abort` ou `reflog`)

---

## 7. Pour aller plus loin

- Découvre `git rebase --onto`.
- Active `pull.rebase` par défaut et mesure l'effet sur ton historique.

*Prochain exercice : **10 · Outils du quotidien : stash, tag, cherry-pick**.*
