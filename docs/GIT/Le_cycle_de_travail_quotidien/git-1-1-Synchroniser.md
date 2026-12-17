# Synchroniser avec un dépôt distant : git push et git pull

**Ce guide vous apprend à envoyer votre travail et à récupérer les nouveautés.**

**Prérequis** : chapitre 1, et un dépôt personnel sur GitHub ou GitLab, créé **avec un README**, puis cloné sur votre machine.

## Ce que vous allez apprendre

!!! question "Comment ?"
    - Enregistrer une modification avec `git add` et `git commit`
    - Envoyer vos commits avec `git push`
    - Récupérer les nouveautés avec `git pull`
    - Réagir à un `push` refusé

## Comprendre le trajet

![Pull-Push](../../asset//synchroniser.png)

En local, dans l'**index** est la zone de préparation : vous y choisissez ce qui entrera dans le prochain commit. `origin` est le nom que `git clone` donne au dépôt distant.

```sh
git remote -v
```

## Envoyer son travail

Depuis le dossier cloné :

```sh
echo "Ma première note" > notes.txt
git status
git add notes.txt
git commit -m "Ajoute une première note"
git push
```

`git status` affiche `notes.txt` comme fichier non suivi. Après le commit, la modification est enregistrée **seulement sur votre machine**. C'est `git push` qui l'envoie.

!!! info "Nouvelle branche ou dépôt créé avec git init"
    Au premier envoi d'une nouvelle branche, utilisez `git push -u origin <branche>`. Après `git init`, reliez d'abord le dépôt distant, qui doit être vide : `git remote add origin <url>`.

## Récupérer les nouveautés

```sh
git pull
```

`git pull` fait deux choses : `git fetch` (télécharger) puis l'intégration dans votre branche. Pour regarder avant d'intégrer :

```sh
git fetch
git log HEAD..origin/main --oneline
```

## Quand le push est refusé

Un message `! [rejected]` indique le plus souvent que le dépôt distant contient des commits que vous n'avez pas.

```sh
git config pull.rebase false   # intégrer par fusion, dans ce dépôt
git pull
git push
```

Git peut ouvrir votre éditeur pour le message de fusion : enregistrez, puis fermez.

!!! warning "En cas de conflit"
    1. Ouvrez les fichiers signalés et choisissez le contenu à garder.
    2. Supprimez les marqueurs `<<<<<<<`, `=======` et `>>>>>>>`.
    3. Lancez `git add <fichier>`, `git commit`, puis `git push`.

## Bonnes pratiques

- Faites `git pull` avant de commencer à travailler.
- Faites des petits commits avec un message clair.
- Relisez `git status` avant chaque commit.
- Évitez `git push --force` : il peut effacer le travail des autres.

## À retenir

!!! example "À retenir"
    - `add` prépare, `commit` enregistre en local, `push` envoie
    - `pull` télécharge et intègre
    - Un `push` refusé se règle généralement par un `pull`, sans forcer
