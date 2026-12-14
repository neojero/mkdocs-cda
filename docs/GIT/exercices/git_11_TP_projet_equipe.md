# Git, TP final : Projet d'équipe simulé

> **Niveau** : intermédiaire · **Durée estimée** : 3 à 4 heures · **Prérequis** : exercices 1 à 10

---

## 1. Objectifs

Vivre un **cycle de développement complet en équipe** en réunissant tous les thèmes Git :

| Thème | Mise en pratique |
|-------|------------------|
| Configuration | identité propre à chaque « développeur » |
| 3 états, commits | commits atomiques, messages clairs |
| `.gitignore` | aucun secret ni `.venv` dans le dépôt |
| Annuler / corriger | `revert`, `amend`, `reflog` en situation réelle |
| Branches | une branche par tâche |
| GitHub / GitLab | dépôt distant, issues, protection de `main` |
| Conflits | résolution en situation parallèle |
| Collaboration | PR / MR, revue, modes de fusion |
| Rebase | historique propre avant PR |
| Tag / release | version publiée en fin de projet |

---

## 2. Scénario

Votre équipe (de **1 à 4 personnes**) fait évoluer l'application **liste de courses** (TP Python). Une version **v0.1.0** minimaliste existe. Vous devez livrer la **v1.0.0** avec 4 évolutions, en respectant un workflow professionnel.

**Mode solo** : joue chaque rôle à tour de rôle avec plusieurs clones (`dev-alice/`, `dev-bob/`, ...) et une configuration d'identité **locale** différente par clone.

### Rôles (à tourner)

| Rôle | Responsabilité |
|------|----------------|
| Mainteneur | protège `main`, relit, fusionne, publie les releases |
| Développeur | prend une issue, travaille sur sa branche, ouvre la PR |
| Relecteur | commente, demande des changements, approuve |

---

## 3. Cahier des charges

### Phase 0 : Mise en place

1. Dépôt GitHub `equipe-liste-courses` (privé ou public), avec `README.md`, `.gitignore`, `CONTRIBUTING.md`, licence.
2. Protection de `main` : PR obligatoire, 1 approbation minimum.
3. Tag `v0.1.0` sur l'état initial.
4. Labels (`feature`, `bug`, `docs`, `urgent`), milestone `v1.0.0`.

### Phase 1 : Backlog d'issues

Créez au minimum ces issues, avec description et critères d'acceptation :

| # | Type | Intitulé |
|---|------|----------|
| 1 | feature | Recherche d'un article par nom |
| 2 | feature | Tri de la liste (nom, date limite) |
| 3 | bug | Le total est faux quand le prix est vide |
| 4 | feature | Export de la liste en `.csv` |
| 5 | docs | README : installation et exemples |

### Phase 2 : Développement parallèle

- Chaque issue est traitée sur **sa propre branche** (`feature/…`, `fix/…`, `docs/…`), par des personnes différentes en parallèle.
- **Au moins 2 branches doivent toucher la même zone du code** pour créer un conflit réel.
- Commits **atomiques**, messages à l'impératif (convention libre mais écrite dans `CONTRIBUTING.md`).

### Phase 3 : Pull Requests et revue

- Chaque PR : titre, description, lien `Closes #n`, instructions de test.
- Chaque PR reçoit au moins **une revue** avec une remarque exploitable.
- **Modes de fusion variés** et justifiés (squash pour une branche « sale », merge pour une branche propre...).
- Avant sa PR, une personne nettoie ses commits avec `rebase -i`.

### Phase 4 : Incidents à gérer

Les trois incidents suivants doivent se produire **réellement** et être traités :

1. **Conflit** entre deux PR : le second résout en mettant à jour sa branche.
2. **Régression sur `main`** : une PR fusionnée casse l'application. Le mainteneur **annule proprement** sans réécrire l'historique partagé.
3. **Secret commité par erreur** (fausse clé dans un `.env`) : retire-le du suivi, ajoute la règle d'ignore, documente la procédure de **révocation** de la clé et pourquoi supprimer le fichier ne suffit pas.

### Phase 5 : Livraison

1. Une branche `release/1.0` ou une PR de préparation : mise à jour de la version, du README.
2. Tag annoté `v1.0.0` et **Release** publiée avec des notes de version.
3. **Correctif urgent** `v1.0.1` : un bug trouvé après la release est corrigé sur `main` puis rapporté sur la version publiée (tag `v1.0.1`).

---

## 4. Livrables

- Le dépôt en ligne, avec issues, PR, tags et release.
- `RAPPORT.md` à la racine, avec :
  - le graphe de l'historique (`log --graph` en texte),
  - une analyse de **chaque incident** (cause, détection, commandes employées, prévention),
  - un tableau des PR : numéro, auteur, relecteur, mode de fusion, justification,
  - un bilan personnel : 3 acquis, 3 difficultés, 3 bonnes pratiques à garder.

---

## 5. Pistes (à ouvrir seulement si tu bloques)

- Pour créer un conflit réel : deux branches qui modifient la même fonction ou la même ligne de menu.
- Annuler une PR fusionnée : l'option « Revert » du site ou `git revert` (en cas de merge commit, regarde l'option `-m 1`).
- Secret commité : `git rm --cached`, `.gitignore`, **révocation immédiate**, puis (avancé) outils de purge de l'historique comme `git filter-repo`.
- Mode solo : `git config --local user.name` et `user.email` dans chaque clone.
- Correctif sur une version publiée : branche créée **depuis le tag** puis `cherry-pick` du correctif.

---

## 6. Bonnes pratiques attendues

1. `main` jamais cassée, jamais poussée directement.
2. PR petites, commits atomiques, messages clairs.
3. Revues respectueuses, précises, actionnables.
4. Pas de réécriture d'historique partagé.
5. Aucun secret dans le dépôt.
6. Tout est tracé : issues, PR, tags, notes de version.
7. `CONTRIBUTING.md` respecté par tous.

---

## 7. Grille d'auto-évaluation

| Critère | Points |
|---------|--------|
| Mise en place (README, `.gitignore`, `CONTRIBUTING`, protection de `main`) | /3 |
| Issues et branches (convention, une branche par tâche) | /3 |
| Qualité des commits et des PR | /4 |
| Revues de code | /3 |
| Gestion des 3 incidents (conflit, régression, secret) | /4 |
| Release, tags et correctif `v1.0.1` | /2 |
| Rapport `RAPPORT.md` | /1 |
| **Total** | **/20** |

---

## 8. Pour aller plus loin

- Ajoute une **GitHub Action** / un pipeline GitLab CI qui lance `pytest` sur chaque PR et bloque la fusion en cas d'échec.
- Ajoute un fichier `CODEOWNERS`.
- Explore `git bisect` pour retrouver automatiquement le commit de la régression.
- Teste la contribution inter-équipes via fork.

---

*Quand tu as terminé (ou si tu bloques), montre-moi ton dépôt, ton `RAPPORT.md` ou tes commandes, et je ferai une revue détaillée comme le ferait un relecteur.*
