---
title: Obtenir de l'aide dans Git
description: "Trouver l'aide Git sans quitter le terminal : pages de manuel, aide abrégée -h, guides intégrés, options courantes à connaître et ressources communautaires."
url: https://www.stephane-robert.info/docs/developper/version/git/obtenir-aide-git/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.3.5
author: Stéphane Robert
publish_date: 2026-03-28T00:00:00.000Z
---

Aller au contenu

# Obtenir de l'aide dans Git

* 20 min
* Quiz · 10 questions

Par [Stéphane Robert](/docs/equipe/) mis à jour le 1 octobre 2026

Glossaire : activé désactivé

Améliorer cette page

Que voulez-vous signaler ?

* [**Erreur dans la page** Une commande fausse, une explication inexacte](https://github.com/stephrobert/blog-roadmap/issues/new?template=page-error.yml\&title=%5BPage%5D+Obtenir+de+l%27aide+dans+Git\&page-title=Obtenir+de+l%27aide+dans+Git\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fobtenir-aide-git%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fobtenir-aide-git\&locale=fr)
* [**Contenu obsolète** Une version dépassée, un comportement qui a changé](https://github.com/stephrobert/blog-roadmap/issues/new?template=outdated-content.yml\&title=%5BObsol%C3%A8te%5D+Obtenir+de+l%27aide+dans+Git\&page-title=Obtenir+de+l%27aide+dans+Git\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fobtenir-aide-git%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fobtenir-aide-git\&locale=fr)
* [**Lien cassé** Un lien qui ne répond plus](https://github.com/stephrobert/blog-roadmap/issues/new?template=broken-link.yml\&title=%5BLien%5D+Obtenir+de+l%27aide+dans+Git\&page-title=Obtenir+de+l%27aide+dans+Git\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fobtenir-aide-git%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fobtenir-aide-git\&locale=fr)
* [**Amélioration** Le contenu est juste, la forme peut être meilleure](https://github.com/stephrobert/blog-roadmap/issues/new?template=improvement.yml\&title=%5BAm%C3%A9lioration%5D+Obtenir+de+l%27aide+dans+Git\&page-title=Obtenir+de+l%27aide+dans+Git\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fobtenir-aide-git%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fobtenir-aide-git\&locale=fr)

L’issue s’ouvre déjà remplie avec le titre et l’adresse de cette page.

**[Git](/docs/developper/version/git/) intègre un système d'aide complet directement dans votre terminal.** Trois commandes couvrent tous les cas : `git help` pour la documentation détaillée, `git <commande> -h` pour un résumé rapide, et `git help -g` pour les guides thématiques. Ce guide vous montre comment les utiliser efficacement.

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* **Utiliser `git help`** pour accéder à la documentation officielle
* **Distinguer les 3 niveaux d'aide** : résumé, manuel complet, guide thématique
* **Rechercher efficacement** dans une page de manuel Git
* **Explorer les guides thématiques** intégrés avec `git help -g`

## Les 3 niveaux d'aide

Section intitulée « Les 3 niveaux d'aide »

| Besoin | Commande | Résultat |
| --- | --- | --- |
| Résumé rapide (options) | `git commit -h` | Synopsis + options courtes |
| Documentation complète | `git help commit` | Page de manuel complète |
| Documentation dans le navigateur | `git help --web commit` | Ouvre la doc dans Firefox/Chrome |

### Résumé rapide avec `-h`

Section intitulée « Résumé rapide avec -h »

Pour un rappel des options sans quitter votre workflow :

Fenêtre de terminal

```
git commit -h
```

Sortie attendue (extrait) :

```
usage: git commit [-a | --interactive | --patch] [-s] [-v] ...
    -q, --quiet           suppress summary after successful commit
    -v, --verbose         show diff in commit message template
    ...
```

C'est la commande la plus rapide. Elle affiche les options directement dans le terminal, sans ouvrir de pager.

### Documentation complète avec `git help`

Section intitulée « Documentation complète avec git help »

Fenêtre de terminal

```
git help commit
```

Cette commande ouvre la **page de manuel** (man page) de `git commit`. C'est la même chose que `man git-commit`. La documentation est exhaustive : chaque option, chaque comportement, des exemples.

Appuyez sur `q` pour quitter le pager.

### Documentation dans le navigateur

Section intitulée « Documentation dans le navigateur »

Fenêtre de terminal

```
git help --web commit
```

Ouvre la documentation sur [git-scm.com](https://git-scm.com/docs) dans votre navigateur. Le format est plus lisible que les pages de manuel, avec une table des matières et des liens internes.

## Lister toutes les commandes

Section intitulée « Lister toutes les commandes »

Pour voir toutes les commandes Git disponibles :

Fenêtre de terminal

```
git help -a
```

Git les organise en catégories : commandes principales, commandes auxiliaires, commandes de bas niveau (plumbing). Vous n'aurez besoin au quotidien que d'une dizaine de commandes principales.

## Guides thématiques intégrés

Section intitulée « Guides thématiques intégrés »

Git inclut des guides sur des sujets transversaux :

Fenêtre de terminal

```
git help -g
```

Sortie attendue (extrait) :

```
The Git concept guides are:
   attributes          Defining attributes per path
   cli                 Git command-line interface and conventions
   core-tutorial       A Git core tutorial for developers
   everyday            A useful minimum set of commands for Everyday Git
   glossary            A Git Glossary
   revisions           Specifying revisions and ranges for Git
   tutorial            A tutorial introduction to Git
   workflows           An overview of recommended workflows with Git
```

Pour lire un guide :

Fenêtre de terminal

```
git help everyday    # Les commandes du quotidien
git help revisions   # La syntaxe HEAD~2, main..feature, etc.
git help workflows   # Les workflows recommandés
```

## Ressources externes

Section intitulée « Ressources externes »

| Ressource | URL | Usage |
| --- | --- | --- |
| Pro Git Book | <https://git-scm.com/book/fr/v2> | Guide complet gratuit (en français) |
| Documentation officielle | <https://git-scm.com/docs> | Référence de chaque commande |
| Learn Git Branching | <https://learngitbranching.js.org/> | Exercices visuels interactifs |
| Git Flight Rules | <https://github.com/k88hudson/git-flight-rules> | "Que faire quand...", recettes de survie |

## Dépannage : problèmes courants

Section intitulée « Dépannage : problèmes courants »

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| `git help` affiche une erreur "no manual entry" | Man pages non installées | Installez le paquet `git-man` (Debian/Ubuntu) ou `git-doc` |
| `--web` n'ouvre pas le navigateur | Variable `BROWSER` non définie | `git config --global web.browser firefox` |
| La doc est en anglais | Normal, la traduction officielle est partielle | Le Pro Git Book est disponible en français |

## À retenir

Section intitulée « À retenir »

* **`git <commande> -h`** pour un résumé rapide des options
* **`git help <commande>`** pour la documentation complète
* **`git help -g`** pour les guides thématiques intégrés
* **`git help everyday`** est le meilleur point de départ pour les commandes essentielles
* **Pro Git Book** (gratuit, en français) est la référence externe la plus complète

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