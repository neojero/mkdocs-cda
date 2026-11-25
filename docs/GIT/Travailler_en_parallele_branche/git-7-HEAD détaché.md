---
title: "HEAD détaché : naviguer sans branche"
description: "Le mode HEAD détaché de Git : pourquoi il survient après un checkout de commit ou de tag, ce qu'on peut y faire, et comment en sortir sans perdre son travail."
url: https://www.stephane-robert.info/docs/developper/version/git/detached-head/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.3.5
author: Stéphane Robert
publish_date: 2026-03-28T00:00:00.000Z
---

Aller au contenu

# HEAD détaché : naviguer sans branche

* 30 min
* Quiz · 10 questions

Par [Stéphane Robert](/docs/equipe/) mis à jour le 1 octobre 2026

Glossaire : activé désactivé

Améliorer cette page

Que voulez-vous signaler ?

* [**Erreur dans la page** Une commande fausse, une explication inexacte](https://github.com/stephrobert/blog-roadmap/issues/new?template=page-error.yml\&title=%5BPage%5D+HEAD+d%C3%A9tach%C3%A9+%3A+naviguer+sans+branche\&page-title=HEAD+d%C3%A9tach%C3%A9+%3A+naviguer+sans+branche\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fdetached-head%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fdetached-head\&locale=fr)
* [**Contenu obsolète** Une version dépassée, un comportement qui a changé](https://github.com/stephrobert/blog-roadmap/issues/new?template=outdated-content.yml\&title=%5BObsol%C3%A8te%5D+HEAD+d%C3%A9tach%C3%A9+%3A+naviguer+sans+branche\&page-title=HEAD+d%C3%A9tach%C3%A9+%3A+naviguer+sans+branche\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fdetached-head%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fdetached-head\&locale=fr)
* [**Lien cassé** Un lien qui ne répond plus](https://github.com/stephrobert/blog-roadmap/issues/new?template=broken-link.yml\&title=%5BLien%5D+HEAD+d%C3%A9tach%C3%A9+%3A+naviguer+sans+branche\&page-title=HEAD+d%C3%A9tach%C3%A9+%3A+naviguer+sans+branche\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fdetached-head%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fdetached-head\&locale=fr)
* [**Amélioration** Le contenu est juste, la forme peut être meilleure](https://github.com/stephrobert/blog-roadmap/issues/new?template=improvement.yml\&title=%5BAm%C3%A9lioration%5D+HEAD+d%C3%A9tach%C3%A9+%3A+naviguer+sans+branche\&page-title=HEAD+d%C3%A9tach%C3%A9+%3A+naviguer+sans+branche\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fdetached-head%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fdetached-head\&locale=fr)

L’issue s’ouvre déjà remplie avec le titre et l’adresse de cette page.

**Un HEAD détaché signifie que vous n'êtes plus sur une branche.** [Git](/docs/developper/version/git/) vous a positionné directement sur un commit. Tout commit que vous créez dans cet état risque d'être perdu si vous basculez sur une branche sans précaution. Ce guide explique pourquoi ça arrive et comment en sortir.

**Prérequis** : [Les branches en bref](/docs/developper/version/git/branches-en-bref/).

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* **Comprendre l'état HEAD détaché** et ce qu'il signifie concrètement
* **Savoir quand et pourquoi** vous vous retrouvez en HEAD détaché
* **Récupérer des commits** réalisés en HEAD détaché avant qu'ils disparaissent
* **Revenir sur une branche** proprement après une exploration

## Qu'est-ce que HEAD ?

Section intitulée « Qu'est-ce que HEAD ? »

En temps normal, HEAD pointe vers une **branche**, qui elle-même pointe vers un commit :

```
Mode normal :
HEAD → main → C5
```

Quand vous faites un commit, la branche avance et HEAD suit.

En mode **détaché**, HEAD pointe directement vers un **commit**, sans passer par une branche :

```
Mode détaché :
HEAD → C3    (main reste sur C5)
```

Vous voyez le code de `C3`, mais aucun nom de branche n'est associé à votre position.

## Quand ça arrive

Section intitulée « Quand ça arrive »

Plusieurs situations provoquent un HEAD détaché :

| Commande | Raison |
| --- | --- |
| `git checkout abc1234` | Vous consultez un ancien commit |
| `git checkout v2.0.0` | Vous consultez un tag |
| `git rebase` (en cours) | Git rejoue les commits un par un |
| `git bisect` | Git navigue dans l'historique pour trouver un bug |

Git vous avertit clairement :

```
Note: switching to 'abc1234'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.
```

## Explorer en mode détaché (sans risque)

Section intitulée « Explorer en mode détaché (sans risque) »

Le HEAD détaché est **parfait pour explorer** l'historique :

Fenêtre de terminal

```
# Consulter un ancien commit
git checkout abc1234

# Observer le code, exécuter les tests...
cat config.yaml
make test

# Revenir sur votre branche
git switch main
```

Tant que vous ne faites **pas de commit**, rien n'est perdu. Vous repartez simplement sur votre branche.

## Le danger : commiter en mode détaché

Section intitulée « Le danger : commiter en mode détaché »

Si vous créez des commits en HEAD détaché, ils ne sont rattachés à **aucune branche** :

```
           main
            ↓
C1 ← C2 ← C3 ← C4 ← C5

     HEAD → C6 ← C7  (orphelins !)
            ↑
         (branché depuis C2)
```

Si vous faites `git switch main`, les commits `C6` et `C7` deviennent **orphelins** : ils existent encore dans le dépôt mais aucune branche ne pointe vers eux. Au bout d'un certain temps, le garbage collector de Git les supprimera.

## Sortir du HEAD détaché

Section intitulée « Sortir du HEAD détaché »

### Cas 1 : vous n'avez pas fait de commit

Section intitulée « Cas 1 : vous n'avez pas fait de commit »

Retournez simplement sur votre branche :

Fenêtre de terminal

```
git switch main
```

### Cas 2 : vous avez fait des commits à conserver

Section intitulée « Cas 2 : vous avez fait des commits à conserver »

1. **Créez une branche** sur votre position actuelle :

   Fenêtre de terminal

   ```
   git switch -c ma-decouverte
   ```

   Les commits sont maintenant rattachés à `ma-decouverte`. Plus aucun risque de perte.

2. **Vérifiez** que la branche contient vos commits :

   Fenêtre de terminal

   ```
   git log --oneline -5
   git status
   # Doit afficher "On branch ma-decouverte"
   ```

3. **Mergez ou rebasez** cette branche si nécessaire :

   Fenêtre de terminal

   ```
   git switch main
   git merge ma-decouverte
   ```

### Cas 3 : vous avez déjà quitté le HEAD détaché (commits orphelins)

Section intitulée « Cas 3 : vous avez déjà quitté le HEAD détaché (commits orphelins) »

Si vous avez basculé sur `main` sans créer de branche, les commits semblent perdus. Le **reflog** les retrouve :

1. **Consultez le reflog** :

   Fenêtre de terminal

   ```
   git reflog
   ```

   ```
   abc1234 HEAD@{0}: checkout: moving from abc1234 to main
   def5678 HEAD@{1}: commit: Mon travail en détaché
   ghi9012 HEAD@{2}: commit: Premier commit détaché
   ```

2. **Créez une branche** sur le dernier commit orphelin :

   Fenêtre de terminal

   ```
   git switch -c recuperation def5678
   ```

3. **Vérifiez** que tout est là :

   Fenêtre de terminal

   ```
   git log --oneline -5
   ```

## Éviter le HEAD détaché par accident

Section intitulée « Éviter le HEAD détaché par accident »

| Au lieu de... | Faites... |
| --- | --- |
| `git checkout abc1234` | `git log abc1234 --oneline -5` (consulter sans détacher) |
| `git checkout v2.0.0` | `git switch -c explore-v2 v2.0.0` (créer une branche directement) |
| Rien (après un bisect) | `git bisect reset` pour revenir à la branche |

## Dépannage : problèmes courants

Section intitulée « Dépannage : problèmes courants »

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| `HEAD detached at abc1234` | Checkout sur un commit ou tag | `git switch main` ou `git switch -c ma-branche` |
| Commits disparus après switch | Commits orphelins | `git reflog` pour retrouver le hash, puis `git switch -c nom hash` |
| `git push` échoue en détaché | Pas de branche de tracking | Créez d'abord une branche avec `git switch -c` |
| Detached HEAD pendant rebase | Comportement normal de rebase | `git rebase --continue` ou `--abort` |

## À retenir

Section intitulée « À retenir »

* **HEAD détaché** = HEAD pointe directement sur un commit, sans branche
* C'est **normal et utile** pour explorer l'historique ou tester du code ancien
* **Danger** : les commits créés en mode détaché deviennent orphelins si vous changez de branche
* **`git switch -c ma-branche`** crée une branche sur le commit actuel (la sortie sûre)
* **`git reflog`** retrouve les commits orphelins pendant 30 jours (90 jours ne vaut que pour les entrées encore accessibles)
* **`git switch main`** revient en mode normal sans risque (si pas de commit détaché)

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