---
title: Merge et résolution de conflits
description: "Fusionner des branches Git : fast-forward, merge à trois voies, lecture des marqueurs de conflit et résolution pas à pas, pour fusionner en confiance."
url: https://www.stephane-robert.info/docs/developper/version/git/merge-et-conflits/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.3.5
author: Stéphane Robert
publish_date: 2026-03-28T00:00:00.000Z
---

Aller au contenu

# Merge et résolution de conflits

* 30 min
* Quiz · 10 questions

Par [Stéphane Robert](/docs/equipe/) mis à jour le 1 octobre 2026

Glossaire : activé désactivé

Améliorer cette page

Que voulez-vous signaler ?

* [**Erreur dans la page** Une commande fausse, une explication inexacte](https://github.com/stephrobert/blog-roadmap/issues/new?template=page-error.yml\&title=%5BPage%5D+Merge+et+r%C3%A9solution+de+conflits\&page-title=Merge+et+r%C3%A9solution+de+conflits\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fmerge-et-conflits%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fmerge-et-conflits\&locale=fr)
* [**Contenu obsolète** Une version dépassée, un comportement qui a changé](https://github.com/stephrobert/blog-roadmap/issues/new?template=outdated-content.yml\&title=%5BObsol%C3%A8te%5D+Merge+et+r%C3%A9solution+de+conflits\&page-title=Merge+et+r%C3%A9solution+de+conflits\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fmerge-et-conflits%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fmerge-et-conflits\&locale=fr)
* [**Lien cassé** Un lien qui ne répond plus](https://github.com/stephrobert/blog-roadmap/issues/new?template=broken-link.yml\&title=%5BLien%5D+Merge+et+r%C3%A9solution+de+conflits\&page-title=Merge+et+r%C3%A9solution+de+conflits\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fmerge-et-conflits%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fmerge-et-conflits\&locale=fr)
* [**Amélioration** Le contenu est juste, la forme peut être meilleure](https://github.com/stephrobert/blog-roadmap/issues/new?template=improvement.yml\&title=%5BAm%C3%A9lioration%5D+Merge+et+r%C3%A9solution+de+conflits\&page-title=Merge+et+r%C3%A9solution+de+conflits\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Fmerge-et-conflits%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Fmerge-et-conflits\&locale=fr)

L’issue s’ouvre déjà remplie avec le titre et l’adresse de cette page.

**`git merge` intègre le travail d'une branche dans une autre.** Deux cas : soit [Git](/docs/developper/version/git/) avance simplement le pointeur ([fast-forward](/docs/developper/version/git/vocabulaire-git/#fast-forward)), soit il crée un commit de fusion (3-way merge). Ce guide explique les deux mécanismes et vous montre comment résoudre les conflits quand ils surviennent.

**Prérequis** : [Les branches Git en bref](/docs/developper/version/git/branches-en-bref/).

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* **Distinguer fast-forward et merge à 3 sources** et choisir selon le contexte
* **Résoudre un conflit de merge** manuellement étape par étape
* **Utiliser `--no-ff`** pour conserver un historique de branche explicite
* **Annuler un merge** en cours avec `--abort`

## Fast-forward : le cas simple

Section intitulée « Fast-forward : le cas simple »

Quand la branche cible n'a **aucun nouveau commit** depuis la création de la branche source, Git se contente d'avancer le pointeur. C'est un **fast-forward** :

```
Avant :
           main
            ↓
C1 ← C2 ← C3 ← C4 ← C5
                        ↑
                  feature ← HEAD

Après git switch main && git merge feature :
                        main ← HEAD
                         ↓
C1 ← C2 ← C3 ← C4 ← C5
                        ↑
                      feature
```

Pas de commit supplémentaire. Le pointeur `main` avance directement vers `C5`.

Fenêtre de terminal

```
git switch main
git merge feature
```

Le message Git indique `Fast-forward` pour confirmer ce mode.

### Forcer un commit de merge avec `--no-ff`

Section intitulée « Forcer un commit de merge avec --no-ff »

Même en cas de fast-forward possible, vous pouvez forcer un commit de fusion pour garder une trace explicite dans l'historique :

Fenêtre de terminal

```
git merge --no-ff feature
```

```
           main ← HEAD
            ↓
C1 ← C2 ← C3 ← C4 ← C5 ← M1
                  \         /
                   C4 ← C5
                    ↑
                  feature
```

## 3-way merge : quand les branches divergent

Section intitulée « 3-way merge : quand les branches divergent »

Quand les deux branches ont des commits que l'autre n'a pas, Git fait un **3-way merge** : il compare trois versions (l'ancêtre commun, votre branche, l'autre branche) et crée un **commit de fusion** :

```
Avant :
           C4 ← C5  (main)
          /
C1 ← C2 ← C3
          \
           C6 ← C7  (feature)

Après git switch main && git merge feature :
           C4 ← C5 ← M1  (main ← HEAD)
          /          /
C1 ← C2 ← C3       /
          \        /
           C6 ← C7  (feature)
```

Le commit `M1` a **deux parents** (`C5` et `C7`). Git ouvre votre éditeur pour le message de commit (par défaut : `Merge branch 'feature' into main`).

## Quand un conflit survient

Section intitulée « Quand un conflit survient »

Un conflit se produit quand **les deux branches modifient les mêmes lignes du même fichier**. Git ne peut pas deviner quelle version garder.

### Exemple concret

Section intitulée « Exemple concret »

Imaginons que `main` et `feature` ont chacune modifié la ligne 5 de `config.yaml` :

Fenêtre de terminal

```
git switch main
git merge feature
# Auto-merging config.yaml
# CONFLICT (content): Merge conflict in config.yaml
# Automatic merge failed; fix conflicts and then commit the result.
```

## Résoudre un conflit

Section intitulée « Résoudre un conflit »

1. **Identifiez les fichiers en conflit** :

   Fenêtre de terminal

   ```
   git status
   ```

   Les fichiers en conflit apparaissent sous `Unmerged paths`.

2. **Ouvrez le fichier** et repérez les marqueurs de conflit :

   ```
   port: 8080
   <<<<<<< HEAD
   timeout: 30
   =======
   timeout: 60
   >>>>>>> feature
   debug: false
   ```

   * `<<<<<<< HEAD` : version de votre branche actuelle (`main`)
   * `=======` : séparateur
   * `>>>>>>> feature` : version de la branche mergée

3. **Choisissez la bonne version** (ou combinez les deux). Supprimez tous les marqueurs :

   ```
   port: 8080
   timeout: 60
   debug: false
   ```

4. **Marquez le conflit comme résolu** :

   Fenêtre de terminal

   ```
   git add config.yaml
   ```

5. **Finalisez le merge** :

   Fenêtre de terminal

   ```
   git commit
   ```

   Git propose un message par défaut. Vous pouvez le modifier pour documenter la résolution.

## Annuler un merge en cours

Section intitulée « Annuler un merge en cours »

Si le conflit est trop complexe ou que vous n'êtes pas prêt à le résoudre :

Fenêtre de terminal

```
git merge --abort
```

La commande **tente** de reconstruire l'état d'avant le `git merge`, et c'est le mot exact qu'emploie la documentation Git. Elle y parvient dans l'écrasante majorité des cas, mais elle ne le garantit pas : « if there were uncommitted worktree changes present when the merge started, `git merge --abort` will in some cases be unable to reconstruct these changes ».

## Utiliser un outil de merge visuel

Section intitulée « Utiliser un outil de merge visuel »

Pour les conflits complexes, un outil graphique facilite la résolution :

Fenêtre de terminal

```
git mergetool
```

Git lance l'outil configuré (par défaut `vimdiff`). Pour en configurer un autre :

Fenêtre de terminal

```
# VS Code
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'

# Meld (Linux)
git config --global merge.tool meld
```

## Stratégies de merge

Section intitulée « Stratégies de merge »

Git utilise des **stratégies** pour fusionner automatiquement. En pratique, vous n'avez presque jamais besoin de les choisir manuellement :

| Stratégie | Quand Git l'utilise | Description |
| --- | --- | --- |
| `ort` | Par défaut (Git ≥ 2.34) | Remplace `recursive`, plus rapide, même résultat |
| `recursive` | Par défaut (Git < 2.34) | Merge récursif 3-way classique |
| `octopus` | Merge de 3+ branches | Fusionne plusieurs branches d'un coup |
| `ours` | Garder uniquement notre version | Ignore les modifications de l'autre branche |

Pour forcer une stratégie (rare) :

Fenêtre de terminal

```
git merge -s ours feature
```

## Bonnes pratiques

Section intitulée « Bonnes pratiques »

1. **Mergez souvent** : plus les branches divergent, plus les conflits sont complexes
2. **Tirez `main` avant de merger** : `git switch main && git pull` avant `git merge feature`
3. **Utilisez `--no-ff`** en équipe pour garder un historique lisible
4. **Testez après le merge** : un merge sans conflit ne garantit pas que le code fonctionne

## Dépannage : problèmes courants

Section intitulée « Dépannage : problèmes courants »

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| `CONFLICT (content)` | Mêmes lignes modifiées | Éditez le fichier, supprimez les marqueurs, `git add` |
| `Already up to date` | Rien à fusionner | La branche est déjà intégrée dans HEAD |
| `Not possible to fast-forward, aborting` | `git pull` avec `--ff-only` | Utilisez `git pull --rebase` ou `git merge` |
| Merge crée des doublons | Historique déjà partagé | Vérifiez avec `git log --oneline --graph` avant le merge |

## À retenir

Section intitulée « À retenir »

* **Fast-forward** : Git avance le pointeur, pas de commit de merge
* **3-way merge** : Git crée un commit avec deux parents
* **`--no-ff`** force un commit de merge même quand le fast-forward est possible
* Les **marqueurs de conflit** (`<<<<<<<`, `=======`, `>>>>>>>`) délimitent les versions en conflit
* **`git merge --abort`** tente de reconstruire l'état d'avant le merge, sans le garantir quand le merge a démarré avec du travail non commité. **Commitez ou remisez avant de merger**, c'est la parade recommandée par la documentation Git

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