# Git, exercice 10 : Outils du quotidien (stash, tag, cherry-pick)

> **Niveau** : intermédiaire · **Durée estimée** : 60 minutes · **Prérequis** : exercices 4, 5 et 6

---

## 1. Objectifs

- Mettre du travail de côté avec `stash`.
- Marquer des versions avec les **tags** et comprendre le versionnage sémantique.
- Récupérer un commit précis avec `cherry-pick`.
- Publier une *release* sur GitHub (GitLab : *Release*).

---

## 2. Rappels de cours

### `stash` : la pile de travail en attente

Utile quand tu dois changer de contexte **sans commiter** un travail inachevé.

| Commande | Effet |
|----------|-------|
| `git stash` | met de côté les modifications suivies |
| `git stash -u` | inclut aussi les fichiers non suivis |
| `git stash push -m "message"` | avec un nom |
| `git stash list` | liste la pile |
| `git stash show -p` | contenu d'un stash |
| `git stash pop` | restaure **et** supprime de la pile |
| `git stash apply` | restaure **sans** supprimer |
| `git stash drop` / `clear` | supprime un / tous les stashs |

### Tags : des étiquettes sur des commits

| Type | Commande | Usage |
|------|----------|-------|
| Léger | `git tag v1.0.0` | simple repère |
| **Annoté** | `git tag -a v1.0.0 -m "Première version"` | recommandé pour les versions (auteur, date, message) |

- Les tags ne sont **pas poussés** automatiquement : `git push origin v1.0.0` ou `git push --tags`.
- Supprimer : `git tag -d v1.0.0` (local) et `git push origin --delete v1.0.0` (distant).

### Versionnage sémantique (SemVer)

`MAJEUR.MINEUR.CORRECTIF`, par exemple `2.4.1` :
- **MAJEUR** : changement incompatible
- **MINEUR** : nouvelle fonctionnalité compatible
- **CORRECTIF** : correction de bug compatible

### `cherry-pick` : copier un commit

`git cherry-pick <hash>` rejoue **un** commit sur la branche courante (nouveau hash). Cas typique : appliquer un correctif de bug sur une branche de maintenance. Il peut provoquer des conflits, résolus comme d'habitude (`--continue` / `--abort`).

---

## 3. Énoncé

### Partie A : `stash`

1. Modifie un fichier **sans commiter**, puis tente de changer de branche vers une branche qui modifie ce même fichier : que se passe-t-il ?
2. Mets ton travail de côté, change de branche, fais une correction urgente (un commit), reviens et restaure ton travail.
3. Crée **3 stashs** avec des messages différents, liste-les, inspecte-en un, applique le second **sans** le supprimer, puis nettoie.
4. Teste `stash` avec un fichier **non suivi** : a-t-il été mis de côté par défaut ?

### Partie B : Tags

1. Crée un tag léger et un tag **annoté**, compare ce que `git show` affiche pour chacun.
2. Place un tag sur un **ancien** commit (par son hash).
3. Liste les tags avec un filtre (`v1.*`).
4. Pousse un seul tag, puis tous les autres, et vérifie sur le site.
5. Supprime un tag local **et** distant.

### Partie C : Release

Sur GitHub, crée une *Release* à partir de ton tag `v1.0.0` avec des notes de version (nouveautés, corrections). Utilise la génération automatique de notes si disponible.

### Partie D : SemVer (réflexion)

Quelle version suivante pour : un bug de calcul corrigé · une nouvelle fonction de recherche ajoutée · un format de fichier JSON modifié de façon incompatible ? Justifie.

### Partie E : `cherry-pick`

1. Sur une branche `maintenance`, ramène **uniquement** un commit de correction présent sur `main` (pas les autres).
2. Compare les hashs et explique pourquoi ils diffèrent.
3. Provoque un conflit de cherry-pick et résous-le.
4. Cherche comment récupérer **plusieurs** commits consécutifs d'un coup.

### Partie F : Quel outil ?

Pour chaque situation, choisis `stash`, `tag`, `cherry-pick`, `branch` ou `revert`, et justifie en une ligne :
1. Je dois répondre à une urgence mais mon travail est inachevé.
2. Je veux repérer la version livrée aux clients.
3. Un correctif fait sur `main` doit aussi aller sur `v1-maintenance`.
4. Je veux annuler un commit déjà publié.
5. Je veux tester une idée risquée.

---

## 4. Pistes

- `stash pop` peut créer un conflit si le fichier a changé entre-temps.
- Pour voir ce qu'on stashe sans le faire : `git stash show -p`.
- `git describe --tags` donne la version la plus proche d'un commit.
- Plusieurs commits : cherche la syntaxe d'intervalle `A..B` avec `cherry-pick`.

---

## 5. Bonnes pratiques

1. Donne **toujours un message** à tes stashs.
2. Ne laisse pas dormir des stashs : ils s'oublient. Préfère une branche pour un travail qui dure.
3. Utilise des tags **annotés** pour les versions publiées, et ne les déplace jamais une fois partagés.
4. `cherry-pick` avec modération : il duplique des commits et complique l'historique.
5. Préfixe les tags (`v1.2.0`) de façon cohérente.

---

## 6. Critères de réussite

- [ ] Je sais mettre de côté, restaurer et nettoyer des stashs
- [ ] J'ai un tag annoté poussé et une release publiée
- [ ] Je sais choisir un numéro de version selon SemVer
- [ ] J'ai réussi un cherry-pick, avec et sans conflit

---

## 7. Pour aller plus loin

- Découvre `git worktree` (plusieurs dossiers de travail pour un même dépôt).
- Explore `git bisect` pour traquer un bug dans l'historique.

*Prochaine étape : **11 · TP final : projet d'équipe simulé**.*
