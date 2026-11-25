---
title: "Cherry-pick : récupérer un commit précis"
description: "Appliquer un commit précis sur une autre branche avec git cherry-pick : backports, hotfixes et gestion des conflits, avec les pièges des commits dupliqués."
url: https://www.stephane-robert.info/docs/developper/version/git/cherry-pick/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.3.5
author: Stéphane Robert
publish_date: 2026-03-28T00:00:00.000Z
---

Aller au contenu

# Cherry-pick : récupérer un commit précis

* 30 min
* Quiz · 10 questions

Par [Stéphane Robert](/docs/equipe/) mis à jour le 1 octobre 2026

Glossaire : activé désactivé

Améliorer cette page

Que voulez-vous signaler ?

* [**Erreur dans la page** Une commande fausse, une explication inexacte](https://github.com/stephrobert/blog-roadmap/issues/new?template=page-error.yml\&title=%5BPage%5D+Cherry-pick+%3A+r%C3%A9cup%C3%A9rer+un+commit+pr%C3%A9cis\&page-title=Cherry-pick+%3A+r%C3%A9cup%C3%A9rer+un+commit+pr%C3%A9cis\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fcherry-pick%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fcherry-pick\&locale=fr)
* [**Contenu obsolète** Une version dépassée, un comportement qui a changé](https://github.com/stephrobert/blog-roadmap/issues/new?template=outdated-content.yml\&title=%5BObsol%C3%A8te%5D+Cherry-pick+%3A+r%C3%A9cup%C3%A9rer+un+commit+pr%C3%A9cis\&page-title=Cherry-pick+%3A+r%C3%A9cup%C3%A9rer+un+commit+pr%C3%A9cis\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fcherry-pick%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fcherry-pick\&locale=fr)
* [**Lien cassé** Un lien qui ne répond plus](https://github.com/stephrobert/blog-roadmap/issues/new?template=broken-link.yml\&title=%5BLien%5D+Cherry-pick+%3A+r%C3%A9cup%C3%A9rer+un+commit+pr%C3%A9cis\&page-title=Cherry-pick+%3A+r%C3%A9cup%C3%A9rer+un+commit+pr%C3%A9cis\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fcherry-pick%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fcherry-pick\&locale=fr)
* [**Amélioration** Le contenu est juste, la forme peut être meilleure](https://github.com/stephrobert/blog-roadmap/issues/new?template=improvement.yml\&title=%5BAm%C3%A9lioration%5D+Cherry-pick+%3A+r%C3%A9cup%C3%A9rer+un+commit+pr%C3%A9cis\&page-title=Cherry-pick+%3A+r%C3%A9cup%C3%A9rer+un+commit+pr%C3%A9cis\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fcherry-pick%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fcherry-pick\&locale=fr)

L’issue s’ouvre déjà remplie avec le titre et l’adresse de cette page.

**`git cherry-pick` copie un commit précis sur votre branche actuelle.** Au lieu de fusionner toute une branche, vous sélectionnez uniquement les commits dont vous avez besoin. C'est l'outil de prédilection pour les backports de correctifs et les hotfixes ciblés.

**Prérequis** : [Les branches en bref](/docs/developper/version/git/branches-en-bref/) et [Merge et conflits](/docs/developper/version/git/merge-et-conflits/).

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* **Comprendre le mécanisme** du cherry-pick et pourquoi les hashes changent
* **Appliquer un ou plusieurs commits** d'une branche vers une autre
* **Résoudre les conflits** qui surviennent lors d'un cherry-pick
* **Utiliser les options clés** : `-n`, `-x`, `--continue`, `--abort`

## Le principe

Section intitulée « Le principe »

Imaginons que `feature` contient un correctif (commit `C6`) dont vous avez besoin sur `main`, mais la feature n'est pas encore terminée :

```
Avant cherry-pick :
           C4 ← C5  (main ← HEAD)
          /
C1 ← C2 ← C3
          \
           C6 ← C7  (feature)

Après git cherry-pick C6 :
           C4 ← C5 ← C6'  (main ← HEAD)
          /
C1 ← C2 ← C3
          \
           C6 ← C7  (feature)
```

`C6'` est un **nouveau commit** avec un hash différent mais le même contenu que `C6`. Le commit original reste intact sur `feature`.

## Cherry-pick en pratique

Section intitulée « Cherry-pick en pratique »

1. **Identifiez le hash du commit** à récupérer :

   Fenêtre de terminal

   ```
   git log feature --oneline
   ```

   ```
   b3d7f2a (feature) Ajouter la validation email
   a1c4e5f Corriger le timeout API    ← celui-ci
   ```

2. **Basculez** sur la branche cible :

   Fenêtre de terminal

   ```
   git switch main
   ```

3. **Cherry-pickez** le commit :

   Fenêtre de terminal

   ```
   git cherry-pick a1c4e5f
   ```

   [Git](/docs/developper/version/git/) applique les modifications et crée un nouveau commit sur `main`.

4. **Vérifiez** le résultat :

   Fenêtre de terminal

   ```
   git log --oneline -3
   ```

## Cherry-pick de plusieurs commits

Section intitulée « Cherry-pick de plusieurs commits »

### Commits consécutifs (plage)

Section intitulée « Commits consécutifs (plage) »

Fenêtre de terminal

```
# Du commit A (exclu) au commit D (inclus)
git cherry-pick A..D

# Ou du commit A (inclus) au commit D (inclus)
git cherry-pick A^..D
```

### Commits non consécutifs

Section intitulée « Commits non consécutifs »

Fenêtre de terminal

```
git cherry-pick a1c4e5f b3d7f2a e8f9a0b
```

Git les applique dans l'ordre donné, un par un.

## Options utiles

Section intitulée « Options utiles »

| Option | Effet |
| --- | --- |
| `--no-commit` (`-n`) | Applique les modifications sans commiter (staging) |
| `--edit` (`-e`) | Ouvre l'éditeur pour modifier le message |
| `-x` | Ajoute `(cherry picked from commit ...)` au message |
| `--signoff` (`-s`) | Ajoute votre `Signed-off-by` au message |

### `--no-commit` : combiner plusieurs cherry-picks

Section intitulée « --no-commit : combiner plusieurs cherry-picks »

`--no-commit` applique les modifications dans le staging sans créer de commit. Utile pour combiner plusieurs cherry-picks en un seul commit :

Fenêtre de terminal

```
git cherry-pick --no-commit a1c4e5f
git cherry-pick --no-commit b3d7f2a
git commit -m "Backport: timeout API + validation email"
```

### `-x` : traçabilité

Section intitulée « -x : traçabilité »

L'option `-x` ajoute automatiquement la référence du commit source dans le message :

```
Corriger le timeout API

(cherry picked from commit a1c4e5f7d8b9c0e1f2a3b4c5d6e7f8a9b0c1d2e3)
```

## Résoudre un conflit en cherry-pick

Section intitulée « Résoudre un conflit en cherry-pick »

Si le cherry-pick entre en conflit, Git s'arrête (comme pour un merge) :

1. **Éditez les fichiers en conflit**, mêmes marqueurs `<<<<<<<`, `=======`, `>>>>>>>` qu'un merge

2. **Marquez comme résolu** :

   Fenêtre de terminal

   ```
   git add fichier-en-conflit.txt
   ```

3. **Continuez** le cherry-pick :

   Fenêtre de terminal

   ```
   git cherry-pick --continue
   ```

Pour **abandonner** le cherry-pick :

Fenêtre de terminal

```
git cherry-pick --abort
```

## Cas d'usage : le backport

Section intitulée « Cas d'usage : le backport »

Le scénario le plus fréquent est le **backport** : appliquer un correctif de `main` vers une branche de release antérieure.

Fenêtre de terminal

```
# Correctif mergé sur main
git switch release/2.x
git cherry-pick -x abc1234
git push
```

Le correctif est maintenant sur la release 2.x sans intégrer toutes les nouveautés de `main`.

## Cherry-pick vs merge vs rebase

Section intitulée « Cherry-pick vs merge vs rebase »

| Critère | Cherry-pick | Merge | Rebase |
| --- | --- | --- | --- |
| Granularité | 1 commit précis | Branche entière | Branche entière |
| Crée un nouveau commit | Oui (nouveau hash) | Oui (commit de merge) | Oui (hash réécrits) |
| Historique | Commit dupliqué | Préservé avec losange | Linéaire |
| Cas d'usage | Backport, hotfix | Intégration standard | Mise à jour de branche |

**Quand choisir ?**

| Situation | Commande recommandée |
| --- | :---: |
| Intégrer une branche feature complète | `git merge` |
| Mettre à jour votre branche sur `main` | `git rebase` |
| Backporter un correctif vers une ancienne branche | `git cherry-pick` |
| Appliquer un hotfix de `main` sur `release/1.x` | `git cherry-pick` |
| Récupérer un seul commit depuis une branche parallèle | `git cherry-pick` |

## Dépannage : problèmes courants

Section intitulée « Dépannage : problèmes courants »

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| `CONFLICT` pendant le cherry-pick | Même zone modifiée sur la branche cible | Résolvez comme un merge, puis `--continue` |
| `empty commit` (rien à appliquer) | Le changement existe déjà sur la branche | Vérifiez avec `git log`, utilisez `--allow-empty` si voulu |
| `bad revision` | Hash de commit incorrect | Vérifiez le hash avec `git log branche --oneline` |
| Historique pollué de doublons | Cherry-pick + merge ensuite | Utilisez `-x` pour tracer, préférez merge quand possible |

## À retenir

Section intitulée « À retenir »

* **`git cherry-pick <hash>`** copie un commit sur la branche courante
* Le commit créé a un **hash différent** mais le même contenu
* **`-x`** ajoute une référence au commit source (traçabilité)
* **`--no-commit`** applique sans commiter (pour combiner)
* **Cas d'usage principal** : backporter un correctif sans merger toute la branche
* En cas de conflit : résoudre → `git add` → `git cherry-pick --continue`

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

## FAQ : git cherry-pick

Section intitulée « FAQ : git cherry-pick »

Comment cherry-pick un commit précis sur une autre branche ?

Comment faire un cherry-pick sans créer de commit ?

Comment cherry-pick plusieurs commits à la fois ?

Comment annuler ou abandonner un cherry-pick ?

Comment résoudre un conflit pendant un cherry-pick ?

Quelle différence entre cherry-pick, merge et rebase ?

---

Powered by [curl.md](https://curl.md)