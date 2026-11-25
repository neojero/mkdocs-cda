---
title: Gestion des branches Git
description: "Organiser ses branches Git : conventions de nommage, branches fusionnées ou abandonnées à repérer, nettoyage local et distant pour garder un dépôt lisible."
url: https://www.stephane-robert.info/docs/developper/version/git/gestion-branches/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.3.5
author: Stéphane Robert
publish_date: 2026-03-28T00:00:00.000Z
---

Aller au contenu

# Gestion des branches Git

* 30 min
* Quiz · 10 questions

Par [Stéphane Robert](/docs/equipe/) mis à jour le 1 octobre 2026

Glossaire : activé désactivé

Améliorer cette page

Que voulez-vous signaler ?

* [**Erreur dans la page** Une commande fausse, une explication inexacte](https://github.com/stephrobert/blog-roadmap/issues/new?template=page-error.yml\&title=%5BPage%5D+Gestion+des+branches+Git\&page-title=Gestion+des+branches+Git\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fgestion-branches%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fgestion-branches\&locale=fr)
* [**Contenu obsolète** Une version dépassée, un comportement qui a changé](https://github.com/stephrobert/blog-roadmap/issues/new?template=outdated-content.yml\&title=%5BObsol%C3%A8te%5D+Gestion+des+branches+Git\&page-title=Gestion+des+branches+Git\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fgestion-branches%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fgestion-branches\&locale=fr)
* [**Lien cassé** Un lien qui ne répond plus](https://github.com/stephrobert/blog-roadmap/issues/new?template=broken-link.yml\&title=%5BLien%5D+Gestion+des+branches+Git\&page-title=Gestion+des+branches+Git\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fgestion-branches%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fgestion-branches\&locale=fr)
* [**Amélioration** Le contenu est juste, la forme peut être meilleure](https://github.com/stephrobert/blog-roadmap/issues/new?template=improvement.yml\&title=%5BAm%C3%A9lioration%5D+Gestion+des+branches+Git\&page-title=Gestion+des+branches+Git\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fgestion-branches%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fgestion-branches\&locale=fr)

L’issue s’ouvre déjà remplie avec le titre et l’adresse de cette page.

**Les branches s'accumulent vite dans un projet actif.** Sans convention de nommage ni nettoyage régulier, le dépôt devient illisible. Ce guide donne les commandes pour inspecter vos branches, une convention de nommage éprouvée, et un workflow de nettoyage.

**Prérequis** : [Les branches Git en bref](/docs/developper/version/git/branches-en-bref/) et [Merge et résolution de conflits](/docs/developper/version/git/merge-et-conflits/).

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* **Lister et trier vos branches** par date, auteur ou état de fusion
* **Appliquer des conventions de nommage** pour les branches de feature et fix
* **Identifier et supprimer** les branches obsolètes après fusion
* **Gérer les branches** locales et distantes de façon cohérente

## Inspecter vos branches

Section intitulée « Inspecter vos branches »

### Lister avec détails

Section intitulée « Lister avec détails »

Fenêtre de terminal

```
# Branches locales avec dernier commit
git branch -v
```

Sortie :

```
  feature/auth   a1b2c3d Ajouter l'authentification JWT
  fix/header     e4f5g6h Corriger le z-index du header
* main           i7j8k9l Merge pull request #42
```

L'astérisque `*` indique la branche courante.

### Filtrer par état de fusion

Section intitulée « Filtrer par état de fusion »

Fenêtre de terminal

```
# Branches déjà fusionnées dans HEAD (supprimables)
git branch --merged

# Branches non encore fusionnées (travail en cours)
git branch --no-merged
```

### Trier par date

Section intitulée « Trier par date »

Fenêtre de terminal

```
# Branches triées par dernier commit (les plus récentes en premier)
git branch --sort=-committerdate --format='%(committerdate:relative) %(refname:short)'
```

Sortie :

```
2 hours ago feature/auth
3 days ago fix/header
1 week ago main
```

## Conventions de nommage

Section intitulée « Conventions de nommage »

Une branche bien nommée renseigne instantanément sur son contenu. La convention la plus répandue utilise un **préfixe/description** :

| Préfixe | Usage | Exemple |
| --- | --- | --- |
| `feature/` | Nouvelle fonctionnalité | `feature/user-profile` |
| `fix/` | Correction de bug | `fix/login-redirect` |
| `hotfix/` | Correction urgente en production | `hotfix/security-patch` |
| `chore/` | Tâche technique (deps, CI, docs) | `chore/update-eslint` |
| `refactor/` | Refactoring sans changement fonctionnel | `refactor/auth-module` |
| `release/` | Préparation d'une release | `release/2.1.0` |

### Règles de nommage

Section intitulée « Règles de nommage »

* **Minuscules** avec des tirets : `feature/user-profile` (pas `Feature/UserProfile`)
* **Court et descriptif** : 2 à 4 mots après le préfixe
* **Pas d'espaces** ni de caractères spéciaux (sauf `/` et `-`)
* **Référence au ticket** si applicable : `fix/JIRA-123-login-error`

## Renommer une branche

Section intitulée « Renommer une branche »

Fenêtre de terminal

```
# Renommer la branche courante
git branch -m nouveau-nom

# Renommer une branche spécifique
git branch -m ancien-nom nouveau-nom
```

Si la branche est déjà poussée, mettez à jour le remote :

Fenêtre de terminal

```
git push origin -u nouveau-nom
git push origin --delete ancien-nom
```

## Nettoyer les branches obsolètes

Section intitulée « Nettoyer les branches obsolètes »

### Supprimer les branches locales fusionnées

Section intitulée « Supprimer les branches locales fusionnées »

1. **Vérifiez les branches fusionnées** :

   Fenêtre de terminal

   ```
   git branch --merged main
   ```

2. **Supprimez-les** (sauf `main` et `develop`) :

   Fenêtre de terminal

   ```
   git branch --merged main | grep -vE '^\*|main|develop' | xargs -r git branch -d
   ```

   Cette commande :

   * Liste les branches fusionnées dans `main`
   * Exclut la branche courante (`*`), `main` et `develop`
   * Supprime chacune avec `-d` (refus si non fusionnée)

### Supprimer les branches distantes obsolètes

Section intitulée « Supprimer les branches distantes obsolètes »

Quand une branche a été supprimée sur le remote (après merge d'une PR), votre référence locale `origin/feature/...` persiste. Pour nettoyer :

Fenêtre de terminal

```
# Voir les branches distantes périmées
git remote prune origin --dry-run

# Nettoyer effectivement
git remote prune origin
```

Ou en une seule commande à chaque fetch :

Fenêtre de terminal

```
git fetch --prune
```

Pour en faire le comportement par défaut :

Fenêtre de terminal

```
git config --global fetch.prune true
```

## Workflow de nettoyage complet

Section intitulée « Workflow de nettoyage complet »

Voici un résumé des commandes à exécuter régulièrement :

Fenêtre de terminal

```
# 1. Mettre à jour et nettoyer les refs distantes
git fetch --prune

# 2. Lister les branches locales fusionnées
git branch --merged main

# 3. Supprimer les branches fusionnées (sauf main/develop)
git branch --merged main | grep -vE '^\*|main|develop' | xargs -r git branch -d

# 4. Vérifier les branches restantes non fusionnées
git branch --no-merged main -v
```

## Dépannage : problèmes courants

Section intitulée « Dépannage : problèmes courants »

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| `error: branch 'x' is not fully merged` | Branche non mergée, `-d` refuse | Vérifiez avec `git log main..x`, utilisez `-D` si le travail est abandonné |
| Des branches `origin/...` obsolètes persistent | Remote non nettoyé | `git fetch --prune` |
| `cannot rename the current branch` | Vous êtes sur la branche à renommer | C'est normal, `-m nouveau-nom` fonctionne depuis la branche courante |
| La branche renommée n'est pas mise à jour sur le remote | Renommage local uniquement | Poussez le nouveau nom et supprimez l'ancien sur le remote |

## À retenir

Section intitulée « À retenir »

* **`git branch -v`** affiche les branches avec leur dernier commit
* **`--merged`** et **`--no-merged`** identifient les branches à nettoyer
* Utilisez une convention **préfixe/description** : `feature/`, `fix/`, `hotfix/`, `chore/`
* **`git fetch --prune`** nettoie les références distantes supprimées
* Nettoyez vos branches **régulièrement** pour garder un dépôt lisible

## Contrôle de connaissances

Section intitulée « Contrôle de connaissances »

Vérifiez que l'essentiel de ce guide est acquis. Les questions portent uniquement sur ce qui vient d'être expliqué ici.

### Contrôle de connaissances

Validez vos connaissances avec ce quiz interactif

**10** questions

**6** min.

**70%** requis

#### Informations

* Le chronomètre démarre au clic sur *Démarrer*
* Questions à choix multiples, vrai/faux et réponses courtes
* Vous pouvez naviguer entre les questions
* Les résultats détaillés sont affichés à la fin

Démarrer le quiz

Lance le quiz et démarre le chronomètre

---

Powered by [curl.md](https://curl.md)