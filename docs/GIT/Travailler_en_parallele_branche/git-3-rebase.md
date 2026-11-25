---
title: "Git rebase : réécrire proprement l'historique"
description: "Comprendre git rebase : rejouer ses commits sur une autre base, quand le préférer au merge, et pourquoi ne jamais rebaser un historique déjà partagé."
url: https://www.stephane-robert.info/docs/developper/version/git/rebase-fondamental/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.3.5
author: Stéphane Robert
publish_date: 2026-03-28T00:00:00.000Z
---

Aller au contenu

# Git rebase : réécrire proprement l'historique

* 30 min
* Quiz · 10 questions

Par [Stéphane Robert](/docs/equipe/) mis à jour le 1 octobre 2026

Glossaire : activé désactivé

Améliorer cette page

Que voulez-vous signaler ?

* [**Erreur dans la page** Une commande fausse, une explication inexacte](https://github.com/stephrobert/blog-roadmap/issues/new?template=page-error.yml\&title=%5BPage%5D+Git+rebase+%3A+r%C3%A9%C3%A9crire+proprement+l%27historique\&page-title=Git+rebase+%3A+r%C3%A9%C3%A9crire+proprement+l%27historique\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Frebase-fondamental%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Frebase-fondamental\&locale=fr)
* [**Contenu obsolète** Une version dépassée, un comportement qui a changé](https://github.com/stephrobert/blog-roadmap/issues/new?template=outdated-content.yml\&title=%5BObsol%C3%A8te%5D+Git+rebase+%3A+r%C3%A9%C3%A9crire+proprement+l%27historique\&page-title=Git+rebase+%3A+r%C3%A9%C3%A9crire+proprement+l%27historique\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Frebase-fondamental%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Frebase-fondamental\&locale=fr)
* [**Lien cassé** Un lien qui ne répond plus](https://github.com/stephrobert/blog-roadmap/issues/new?template=broken-link.yml\&title=%5BLien%5D+Git+rebase+%3A+r%C3%A9%C3%A9crire+proprement+l%27historique\&page-title=Git+rebase+%3A+r%C3%A9%C3%A9crire+proprement+l%27historique\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Frebase-fondamental%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Frebase-fondamental\&locale=fr)
* [**Amélioration** Le contenu est juste, la forme peut être meilleure](https://github.com/stephrobert/blog-roadmap/issues/new?template=improvement.yml\&title=%5BAm%C3%A9lioration%5D+Git+rebase+%3A+r%C3%A9%C3%A9crire+proprement+l%27historique\&page-title=Git+rebase+%3A+r%C3%A9%C3%A9crire+proprement+l%27historique\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Frebase-fondamental%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Frebase-fondamental\&locale=fr)

L’issue s’ouvre déjà remplie avec le titre et l’adresse de cette page.

**`git rebase` rejoue vos commits sur une nouvelle base pour obtenir un historique linéaire.** Au lieu de créer un commit de fusion comme `git merge`, le rebase réécrit l'historique comme si vous aviez commencé votre travail depuis le dernier commit de la branche cible. Ce guide couvre le rebase interactif, la **règle d'or** à ne jamais enfreindre et le `rebase --onto` pour les déplacements avancés.

**Prérequis** : [Merge et résolution de conflits](/docs/developper/version/git/merge-et-conflits/).

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* **Comprendre le mécanisme du rebase** et pourquoi les hashes changent
* **Comparer merge et rebase** pour choisir la bonne stratégie
* **Appliquer la règle d'or** : ne jamais rebaser une branche partagée
* **Utiliser `rebase -i`** pour nettoyer un historique avant de pousser
* **Transporter une branche** avec `rebase --onto`

## Le principe du rebase

Section intitulée « Le principe du rebase »

Imaginons deux branches divergentes :

```
Avant rebase :
           C4 ← C5  (main)
          /
C1 ← C2 ← C3
          \
           C6 ← C7  (feature ← HEAD)
```

Un `git merge main` depuis `feature` créerait un commit de fusion. Un `git rebase main` fait autre chose :

1. [Git](/docs/developper/version/git/) identifie les commits propres à `feature` (`C6`, `C7`)
2. Git les « détache » temporairement
3. Git avance `feature` sur le bout de `main` (`C5`)
4. Git **rejoue** `C6` et `C7` un par un, créant de nouveaux commits (`C6'`, `C7'`)

```
Après git rebase main (depuis feature) :
                        C6' ← C7'  (feature ← HEAD)
                       /
C1 ← C2 ← C3 ← C4 ← C5  (main)
```

L'historique est maintenant **linéaire**. Les commits `C6'` et `C7'` sont de **nouveaux commits** (hash différent) mais avec le même contenu que `C6` et `C7`.

## Rebase en pratique

Section intitulée « Rebase en pratique »

Fenêtre de terminal

```
# 1. Basculez sur votre branche feature
git switch feature

# 2. Rebasez sur main
git rebase main

# 3. Retournez sur main et faites un fast-forward
git switch main
git merge feature  # Fast-forward garanti
```

Après le rebase, le merge depuis `main` est toujours un [fast-forward](/docs/developper/version/git/vocabulaire-git/#fast-forward) puisque `feature` est « devant » `main` dans le graphe linéaire.

## Résoudre les conflits pendant un rebase

Section intitulée « Résoudre les conflits pendant un rebase »

Le rebase rejoue les commits un par un. Un conflit peut survenir à chaque étape :

Fenêtre de terminal

```
# Git s'arrête et affiche :
# CONFLICT (content): Merge conflict in fichier.txt
# ...
# hint: Resolve all conflicts manually, mark them as resolved with
# hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
```

1. **Éditez le fichier** et résolvez le conflit (mêmes marqueurs que dans un merge)

2. **Marquez le fichier résolu** :

   Fenêtre de terminal

   ```
   git add fichier.txt
   ```

3. **Continuez le rebase** :

   Fenêtre de terminal

   ```
   git rebase --continue
   ```

4. Si le conflit suivant apparaît, répétez les étapes 1 à 3.

Vous pouvez aussi **abandonner** le rebase en cours :

Fenêtre de terminal

```
git rebase --abort
```

Le dépôt revient à l'état d'avant le rebase. Cette garantie tient à une condition que Git impose lui-même : il **refuse de démarrer un rebase** tant que le répertoire de travail porte des modifications non commitées, et affiche `cannot rebase: You have unstaged changes`. Rien de ce que vous n'avez pas commité ne peut donc entrer dans l'opération, ni en sortir abîmé.

## La règle d'or du rebase

Section intitulée « La règle d'or du rebase »

### Ce qui se passe concrètement si vous rebasez de l'historique pushé

Section intitulée « Ce qui se passe concrètement si vous rebasez de l'historique pushé »

Imaginez que vous poussez `C6` et `C7` sur `origin/feature`. Un collègue les récupère (`git fetch`). Vous rebasez ensuite, puis vous poussez en force `C6'` et `C7'` (mêmes contenus, **nouveaux hashes**).

Votre collègue se retrouve avec :

```
Son historique local :
  ... ← C6 ← C7  (sa branche, basée sur les anciens commits)

Ce qu'affiche origin/feature après votre force-push :
  ... ← C6' ← C7'  (nouveaux hashes)
```

Git voit **deux histoires divergentes**. La réconciliation est complexe et génère des commits dupliqués dans l'historique final.

La règle est simple :

| Situation | Action |
| --- | --- |
| Branche locale, jamais poussée | Rebase sans souci |
| Branche poussée, mais vous êtes le seul à travailler dessus | Rebase possible (puis `git push --force-with-lease`) |
| Branche partagée avec d'autres | **Merge uniquement** |

## `git pull --rebase`

Section intitulée « git pull --rebase »

Par défaut, `git pull` fait un fetch + merge. Avec `--rebase`, il fait un fetch + rebase : vos commits locaux sont rejoués sur les commits distants.

Fenêtre de terminal

```
git pull --rebase origin main
```

Pour en faire le comportement par défaut :

Fenêtre de terminal

```
git config --global pull.rebase true
```

C'est la configuration recommandée pour garder un historique propre quand vous travaillez seul sur une branche.

## `git rebase --onto` : changer la base

Section intitulée « git rebase --onto : changer la base »

`--onto` permet de déplacer une chaîne de commits d'une base vers une autre. C'est utile quand vous avez branché depuis la mauvaise branche :

```
Avant :
                  C8 ← C9  (ma-feature ← HEAD)
                 /
           C6 ← C7  (develop)
          /
C1 ← C2 ← C3 ← C4 ← C5  (main)
```

Vous voulez que `ma-feature` parte de `main` au lieu de `develop` :

Fenêtre de terminal

```
git rebase --onto main develop ma-feature
```

```
Après :
                        C8' ← C9'  (ma-feature ← HEAD)
                       /
C1 ← C2 ← C3 ← C4 ← C5  (main)
          \
           C6 ← C7  (develop)
```

La syntaxe : `git rebase --onto <nouvelle-base> <ancienne-base> <branche>`.

## Merge vs rebase : quand utiliser quoi ?

Section intitulée « Merge vs rebase : quand utiliser quoi ? »

| Critère | Merge | Rebase |
| --- | --- | --- |
| Historique | Non-linéaire (losanges) | Linéaire |
| Traçabilité | Commit de merge explicite | Pas de commit de merge |
| Sécurité | Pas de réécriture | Réécrit les hash |
| Conflits | Une seule résolution | Résolution commit par commit |
| Travail partagé | Toujours sûr | Dangereux si poussé |

**Recommandation pragmatique** :

* **Rebase** pour mettre à jour votre branche locale avec les derniers changements de `main`
* **Merge** (avec `--no-ff`) pour intégrer une branche terminée dans `main`

Cette approche donne un historique propre avec des points de merge explicites marquant chaque fonctionnalité.

## Dépannage : problèmes courants

Section intitulée « Dépannage : problèmes courants »

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| Conflit sur chaque commit pendant le rebase | Divergence importante entre branches | Envisagez un merge plutôt qu'un rebase |
| `fatal: It seems that there is already a rebase-merge directory` | Rebase précédent non terminé | `git rebase --abort` pour nettoyer |
| Commits dupliqués après push | Rebase de commits déjà poussés | `git reflog` pour retrouver l'état, évitez à l'avenir |
| `! [rejected] (non-fast-forward)` après rebase | Le remote a les anciens commits | `git push --force-with-lease` (si branche perso) |

## À retenir

Section intitulée « À retenir »

* **Rebase** rejoue vos commits sur une nouvelle base → historique linéaire
* **Merge** crée un commit de fusion → préserve l'historique tel quel
* **Règle d'or** : ne jamais rebaser des commits déjà partagés
* `git pull --rebase` garde un historique propre au quotidien
* `git rebase --onto` déplace une chaîne de commits vers une autre base
* En cas de doute, **privilégiez le merge** : il est toujours sûr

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

## FAQ : git rebase

Section intitulée « FAQ : git rebase »

Comment reprendre un git rebase après avoir résolu un conflit ?

Comment faire un rebase interactif avec git rebase -i ?

Comment annuler un git rebase ?

Quelle est la différence entre git merge et git rebase ?

À quoi sert git pull --rebase ?

Quelle est la règle d'or du rebase ?

---

Powered by [curl.md](https://curl.md)