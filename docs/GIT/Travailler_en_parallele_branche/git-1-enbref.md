---
title: Les branches Git en bref
description: "Ce qu'est une branche Git et pourquoi elle coûte si peu : la créer, basculer dessus, la supprimer, et comprendre le pointeur HEAD qui suit votre travail."
url: https://www.stephane-robert.info/docs/developper/version/git/branches-en-bref/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.3.5
author: Stéphane Robert
publish_date: 2026-03-28T00:00:00.000Z
---

Aller au contenu

# Les branches Git en bref

* 30 min
* Quiz · 10 questions

Par [Stéphane Robert](/docs/equipe/) mis à jour le 1 octobre 2026

Glossaire : activé désactivé

Améliorer cette page

Que voulez-vous signaler ?

* [**Erreur dans la page** Une commande fausse, une explication inexacte](https://github.com/stephrobert/blog-roadmap/issues/new?template=page-error.yml\&title=%5BPage%5D+Les+branches+Git+en+bref\&page-title=Les+branches+Git+en+bref\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fbranches-en-bref%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fbranches-en-bref\&locale=fr)
* [**Contenu obsolète** Une version dépassée, un comportement qui a changé](https://github.com/stephrobert/blog-roadmap/issues/new?template=outdated-content.yml\&title=%5BObsol%C3%A8te%5D+Les+branches+Git+en+bref\&page-title=Les+branches+Git+en+bref\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fbranches-en-bref%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fbranches-en-bref\&locale=fr)
* [**Lien cassé** Un lien qui ne répond plus](https://github.com/stephrobert/blog-roadmap/issues/new?template=broken-link.yml\&title=%5BLien%5D+Les+branches+Git+en+bref\&page-title=Les+branches+Git+en+bref\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fbranches-en-bref%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fbranches-en-bref\&locale=fr)
* [**Amélioration** Le contenu est juste, la forme peut être meilleure](https://github.com/stephrobert/blog-roadmap/issues/new?template=improvement.yml\&title=%5BAm%C3%A9lioration%5D+Les+branches+Git+en+bref\&page-title=Les+branches+Git+en+bref\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fbranches-en-bref%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fbranches-en-bref\&locale=fr)

L’issue s’ouvre déjà remplie avec le titre et l’adresse de cette page.

**Une branche [Git](/docs/developper/version/git/) est un simple pointeur mobile vers un commit.** Créer une branche ne copie rien : Git crée juste un fichier de 41 octets en SHA-1, le format par défaut aujourd'hui, contenant le hash du commit. C'est cette légèreté qui rend le branchement Git quasi instantané et encourage à créer des branches pour chaque fonctionnalité, correction ou expérimentation. Ce guide vous apprend à créer, basculer, fusionner et supprimer tes branches, avec les commandes essentielles et les pièges classiques à éviter.

**Prérequis** : [Enregistrer des modifications](/docs/developper/version/git/enregistrer-modifications/) et [Consulter l'historique](/docs/developper/version/git/consulter-historique/).

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* **Comprendre qu'une branche est un pointeur** léger vers un commit
* **Créer, lister, renommer et supprimer** des branches locales
* **Basculer entre branches** avec `git switch` (et `checkout`)
* **Comprendre le rôle de `HEAD`** dans la navigation entre branches

## Qu'est-ce qu'une branche ?

Section intitulée « Qu'est-ce qu'une branche ? »

Imaginez une **ligne de Post-it** sur un mur. Chaque Post-it est un commit. La branche `main` est simplement une étiquette collée sur le dernier Post-it de la série. Quand vous faites un nouveau commit, l'étiquette se déplace sur le nouveau Post-it.

En termes techniques :

* Un **commit** contient un snapshot du projet, un message, et un pointeur vers son (ou ses) parent(s).
* Une **branche** est un pointeur mobile vers un commit.
* **HEAD** est un pointeur spécial qui indique sur quelle branche vous travaillez actuellement.

```
          main
           ↓
C1 ← C2 ← C3
           ↑
          HEAD
```

Dans ce schéma, `main` pointe vers le commit `C3`, et `HEAD` pointe vers `main`. Vous êtes donc « sur la branche main ».

## Créer une branche

Section intitulée « Créer une branche »

1. **Créez une branche** avec `git branch` :

   Fenêtre de terminal

   ```
   git branch feature/login
   ```

   Cela crée un nouveau pointeur `feature/login` sur le commit actuel. Vous n'avez **pas basculé** dessus, HEAD pointe toujours sur `main` :

   ```
             main ← HEAD
              ↓
   C1 ← C2 ← C3
              ↑
        feature/login
   ```

2. **Basculez sur la nouvelle branche** :

   Fenêtre de terminal

   ```
   git switch feature/login
   ```

   HEAD pointe maintenant vers `feature/login` :

   ```
              main
              ↓
   C1 ← C2 ← C3
              ↑
        feature/login ← HEAD
   ```

3. **Vérifiez** quelle branche est active :

   Fenêtre de terminal

   ```
   git branch
   ```

   La branche courante est marquée d'un astérisque `*` :

   ```
     main
   * feature/login
   ```

### Raccourci : créer et basculer en une commande

Section intitulée « Raccourci : créer et basculer en une commande »

Fenêtre de terminal

```
git switch -c feature/login
```

Avec `git checkout` (syntaxe historique) :

Fenêtre de terminal

```
git checkout -b feature/login
```

## Travailler sur une branche

Section intitulée « Travailler sur une branche »

Quand vous faites un commit sur `feature/login`, seul ce pointeur avance. `main` reste en place :

```
           main
            ↓
C1 ← C2 ← C3 ← C4
                  ↑
           feature/login ← HEAD
```

Si un collègue pousse un commit sur `main` pendant ce temps :

```
           C4 ← C5  (main)
          /
C1 ← C2 ← C3
          \
           C6 ← C7  (feature/login ← HEAD)
```

Les deux lignes de développement évoluent indépendamment. C'est tout l'intérêt des branches : **isoler le travail**.

## Lister les branches

Section intitulée « Lister les branches »

| Commande | Description |
| --- | --- |
| `git branch` | Branches locales |
| `git branch -a` | Branches locales + distantes |
| `git branch -v` | Branches avec dernier commit |
| `git branch --merged` | Branches déjà fusionnées dans HEAD |
| `git branch --no-merged` | Branches non encore fusionnées |

## Basculer entre les branches

Section intitulée « Basculer entre les branches »

Fenêtre de terminal

```
# Revenir sur main
git switch main

# Revenir à la branche précédente (comme cd -)
git switch -
```

## Supprimer une branche

Section intitulée « Supprimer une branche »

Une fois la branche fusionnée, supprimez-la pour garder un dépôt propre :

Fenêtre de terminal

```
# Supprimer une branche fusionnée
git branch -d feature/login
```

Si la branche n'a **pas été fusionnée**, Git refuse la suppression pour éviter une perte de données. Pour forcer :

Fenêtre de terminal

```
git branch -D feature/login
```

## Renommer une branche

Section intitulée « Renommer une branche »

Fenêtre de terminal

```
# Renommer la branche courante
git branch -m nouveau-nom

# Renommer une branche spécifique
git branch -m ancien-nom nouveau-nom
```

## HEAD : le pointeur spécial

Section intitulée « HEAD : le pointeur spécial »

HEAD est la réponse à la question **« où suis-je ? »** dans Git :

* **Normalement**, HEAD pointe vers une branche (ex. `main`), qui elle-même pointe vers un commit.
* Si vous faites `git checkout <hash-commit>` directement, HEAD pointe vers un commit sans passer par une branche : c'est le mode **HEAD détaché** (detached HEAD).

Pour vérifier où pointe HEAD :

Fenêtre de terminal

```
git log --oneline -1
# ou
cat .git/HEAD
```

La première commande montre le commit, la seconde la référence symbolique (ex. `ref: refs/heads/main`).

## Dépannage : problèmes courants

Section intitulée « Dépannage : problèmes courants »

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| `error: Your local changes would be overwritten` | Modifications non commitées | `git stash` ou `git commit` avant de switcher |
| `error: branch 'x' is not fully merged` | Suppression d'une branche non fusionnée | Vérifiez avec `git log main..x`, puis `-D` si voulu |
| `fatal: A branch named 'x' already exists` | Branche déjà créée | `git switch x` pour basculer dessus |
| `HEAD detached at abc1234` | Checkout sur un commit/tag | `git switch -c ma-branche` pour créer une branche |

## À retenir

Section intitulée « À retenir »

* Une **branche** = un pointeur vers un commit, 41 octets sur le disque avec le format de hash par défaut (quasi gratuit en ressources)
* **HEAD** indique votre position actuelle dans le graphe de commits
* `git switch -c nom` crée et bascule sur une branche en une commande
* `git branch -d` supprime une branche fusionnée, `-D` force la suppression
* Créez des branches **souvent** : une branche par fonctionnalité, correction ou expérimentation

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