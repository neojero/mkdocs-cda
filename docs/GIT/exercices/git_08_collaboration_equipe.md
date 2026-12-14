# Git, exercice 8 : Collaboration en équipe

> **Niveau** : intermédiaire · **Durée estimée** : 90 minutes · **Prérequis** : exercices 5 à 7

---

## 1. Objectifs

- Appliquer un **workflow par branches de fonctionnalité**.
- Utiliser Pull Requests (GitHub) / Merge Requests (GitLab).
- Pratiquer la revue de code.
- Protéger la branche principale.
- Contribuer à un dépôt via un **fork**.

---

## 2. Rappels de cours

### GitHub Flow (simple et très répandu)

```text
1. main est toujours déployable
2. Je crée une branche depuis main        (feature/xxx)
3. Je commite, je pousse la branche
4. J'ouvre une Pull Request
5. L'équipe relit, commente, valide
6. Je fusionne dans main, je supprime la branche
7. Tout le monde met à jour son main local
```

### Contenu d'une bonne PR / MR

- Un **titre** clair, une **description** (quoi, pourquoi, comment tester).
- Un périmètre **petit** (lisible en 15 minutes).
- Lien avec une **issue** (`Closes #12` ferme l'issue à la fusion).

### Modes de fusion proposés par le site

| Mode | Effet | Usage |
|------|-------|-------|
| Merge commit | conserve tout, ajoute un commit de fusion | historique fidèle |
| Squash and merge | regroupe la branche en **un** commit | historique linéaire et propre |
| Rebase and merge | rejoue les commits sans commit de fusion | historique linéaire détaillé |

### Protection de branche

Réglages du dépôt : interdire le push direct sur `main`, exiger une PR, au moins une **approbation**, des vérifications automatiques. (GitLab : *Protected branches* et règles d'approbation des MR.)

### Fork

Un **fork** est une copie de dépôt sur ton compte. Principe pour contribuer à un projet dont tu n'as pas les droits d'écriture : fork → clone de **ton** fork → branche → push → PR vers le dépôt d'origine (`upstream`). Garde ton fork à jour avec `git remote add upstream <url>` puis `fetch` / `merge`.

### Autres fonctions de collaboration

Issues (suivi des tâches et bugs), labels, milestones, assignations, `CODEOWNERS`, `CONTRIBUTING.md`, modèles de PR.

---

## 3. Énoncé

**Mode équipe** : avec 1 ou 2 binômes (invite-les comme collaborateurs sur ton dépôt).
**Mode solo** : simule les autres rôles avec ton second clone (exercice 6) et, si possible, un second compte.

### Partie A : Préparer le dépôt

1. Dans ton dépôt `liste-courses`, crée un `CONTRIBUTING.md` (règles de branches et de commits) et un modèle de PR si le site le permet.
2. Active la **protection de `main`** : PR obligatoire, au moins une approbation.
3. Crée **3 issues** : une fonctionnalité, un bug, une amélioration de doc, avec des labels.

### Partie B : Cycle complet

Pour **chaque** issue :
1. Branche dédiée, nommée selon la convention.
2. 2 ou 3 commits atomiques.
3. Push, ouverture d'une PR avec description et lien vers l'issue.
4. Revue par une autre personne : au moins un commentaire constructif et une demande de modification.
5. Correction de la branche, puis approbation et fusion avec un **mode de fusion différent pour chaque PR** (merge, squash, rebase).
6. Suppression de la branche, mise à jour locale de `main`.
7. Compare les trois historiques obtenus.

### Partie C : Travail parallèle et conflit

Deux personnes (ou deux clones) modifient la même zone en parallèle sur deux branches. Le second à fusionner doit mettre sa branche à jour depuis `main`, résoudre le conflit, puis fusionner.

### Partie D : Fork et contribution

1. Fork un dépôt d'entraînement (celui d'un binôme, ou un dépôt public prévu pour s'exercer).
2. Corrige une faute dans son README via une PR.
3. Synchronise ensuite ton fork avec le dépôt d'origine.

### Partie E : Revue de code

Relis une PR en grille : lisibilité, nommage, tests, cas limites, sécurité (secrets), taille. Rédige 3 commentaires **bienveillants et précis** (formule suggérée : observation, raison, proposition).

### Partie F : Charte d'équipe

Rédige une page (dans `CONTRIBUTING.md`) : convention de branches, de commits, règles de revue, délai de réponse, définition de « terminé ».

---

## 4. Pistes

- `Closes #n`, `Fixes #n` dans la description ferment automatiquement l'issue.
- Mettre sa branche à jour : `git fetch`, puis `git merge origin/main` (ou rebase, voir exercice 9).
- Suggestions de modification : GitHub propose des *suggested changes* dans la revue.
- GitLab : *Merge Requests* ; options « Squash commits » et « Delete source branch » à cocher.

---

## 5. Bonnes pratiques

1. **Petites** PR, fréquentes.
2. Relis **ta propre PR** avant de demander une revue.
3. Critique le **code**, jamais la personne.
4. Réponds à chaque commentaire (corrige, ou explique pourquoi pas).
5. Ne pousse jamais directement sur `main` dans une équipe.
6. Communique : une issue ou un commentaire vaut mieux qu'un malentendu.

---

## 6. Critères de réussite

- [ ] `main` est protégée
- [ ] J'ai mené 3 PR complètes avec revue et un mode de fusion différent chacune
- [ ] J'ai résolu un conflit issu du travail parallèle
- [ ] J'ai contribué via un fork
- [ ] Mon `CONTRIBUTING.md` est clair

---

## 7. Pour aller plus loin

- Découvre GitHub Actions / GitLab CI pour lancer `pytest` automatiquement sur chaque PR.
- Explore `CODEOWNERS` et les PR en brouillon (*draft*).

*Prochain exercice : **09 · Rebase et historique propre**.*
