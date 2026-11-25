---
title: Installer et configurer Git sur Linux, macOS et Windows
description: Installer Git sur Linux, macOS ou Windows, puis configurer son identité, son éditeur, sa branche par défaut et ses premiers alias, pas à pas pour débuter.
url: https://www.stephane-robert.info/docs/developper/version/git/installer-configurer-git/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.3.5
author: Stéphane Robert
publish_date: 2026-03-28T00:00:00.000Z
---

Aller au contenu

# Installer et configurer Git sur Linux, macOS et Windows

* 35 min
* Quiz · 10 questions

Par [Stéphane Robert](/docs/equipe/) mis à jour le 15 novembre 2026

Glossaire : activé désactivé

Améliorer cette page

Que voulez-vous signaler ?

* [**Erreur dans la page** Une commande fausse, une explication inexacte](https://github.com/stephrobert/blog-roadmap/issues/new?template=page-error.yml\&title=%5BPage%5D+Installer+et+configurer+Git+sur+Linux%2C+macOS+et+Windows\&page-title=Installer+et+configurer+Git+sur+Linux%2C+macOS+et+Windows\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Finstaller-configurer-git%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Finstaller-configurer-git\&locale=fr)
* [**Contenu obsolète** Une version dépassée, un comportement qui a changé](https://github.com/stephrobert/blog-roadmap/issues/new?template=outdated-content.yml\&title=%5BObsol%C3%A8te%5D+Installer+et+configurer+Git+sur+Linux%2C+macOS+et+Windows\&page-title=Installer+et+configurer+Git+sur+Linux%2C+macOS+et+Windows\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Finstaller-configurer-git%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Finstaller-configurer-git\&locale=fr)
* [**Lien cassé** Un lien qui ne répond plus](https://github.com/stephrobert/blog-roadmap/issues/new?template=broken-link.yml\&title=%5BLien%5D+Installer+et+configurer+Git+sur+Linux%2C+macOS+et+Windows\&page-title=Installer+et+configurer+Git+sur+Linux%2C+macOS+et+Windows\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Finstaller-configurer-git%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Finstaller-configurer-git\&locale=fr)
* [**Amélioration** Le contenu est juste, la forme peut être meilleure](https://github.com/stephrobert/blog-roadmap/issues/new?template=improvement.yml\&title=%5BAm%C3%A9lioration%5D+Installer+et+configurer+Git+sur+Linux%2C+macOS+et+Windows\&page-title=Installer+et+configurer+Git+sur+Linux%2C+macOS+et+Windows\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fversion%2Fgit%2Finstaller-configurer-git%2F\&page-id=docs%2Fdevelopper%2Fversion%2Fgit%2Finstaller-configurer-git\&locale=fr)

L’issue s’ouvre déjà remplie avec le titre et l’adresse de cette page.

**Ce guide installe [Git](/docs/developper/version/git/), puis le configure pour un usage quotidien.** Vous terminez avec un Git qui fonctionne, votre identité enregistrée, votre éditeur associé et quelques alias pour taper moins.

**Prérequis** : avoir compris [le modèle Git](/docs/developper/version/git/modele-git-snapshots/) (snapshots, 3 états). Aucun logiciel préalable n'est requis.

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* **Installer Git** sur [Linux](/docs/admin-serveurs/linux/), macOS et Windows
* **Configurer votre identité** (nom et email associés à vos commits)
* **Choisir votre éditeur** pour les messages de commit
* **Comprendre les 3 niveaux de configuration** (système, global, local)
* **Créer des alias** pour les commandes les plus fréquentes

## Installer Git

Section intitulée « Installer Git »

* Linux (Debian/Ubuntu)
* Linux (Fedora/RHEL)
* macOS
* Windows

Sur Debian et Ubuntu, `apt` installe la version que livre votre distribution (Git 2.47.3 sur Debian 13) :

Fenêtre de terminal

```
sudo apt update
sudo apt install git
```

Sur Ubuntu uniquement, le PPA `git-core/ppa` fournit la dernière version stable de Git :

Fenêtre de terminal

```
sudo add-apt-repository ppa:git-core/ppa
sudo apt update
sudo apt install git
```

### Vérifier l'installation

Section intitulée « Vérifier l'installation »

Quelle que soit votre plateforme, vérifiez que Git est correctement installé :

Fenêtre de terminal

```
git --version
```

Sortie attendue :

```
git version 2.47.3
```

## Comprendre les 3 niveaux de configuration

Section intitulée « Comprendre les 3 niveaux de configuration »

Git utilise un système de configuration à 3 niveaux, du plus large au plus spécifique. Chaque niveau peut écraser les valeurs du niveau précédent.

| Niveau | Portée | Fichier | Option |
| --- | --- | --- | --- |
| **System** | Tous les utilisateurs de la machine | `/etc/gitconfig` | `--system` |
| **Global** | Votre compte utilisateur | `~/.gitconfig` | `--global` |
| **Local** | Un seul dépôt | `.git/config` | `--local` |

En pratique, vous utiliserez principalement `--global` pour vos paramètres personnels et `--local` pour les exceptions spécifiques à un projet.

### Voir la configuration actuelle

Section intitulée « Voir la configuration actuelle »

Pour afficher toute votre configuration et savoir **d'où vient chaque valeur** :

Fenêtre de terminal

```
git config --list --show-origin
```

Sortie attendue (exemple) :

```
file:/home/bob/.gitconfig       user.name=Stéphane ROBERT
file:/home/bob/.gitconfig       user.email=stephane@example.com
file:/home/bob/.gitconfig       core.editor=code --wait
file:/home/bob/.gitconfig       init.defaultbranch=main
file:.git/config                core.repositoryformatversion=0
file:.git/config                core.filemode=true
file:.git/config                core.bare=false
file:.git/config                core.logallrefupdates=true
```

L'option `--show-origin` indique le fichier source de chaque paramètre. C'est indispensable pour déboguer les conflits de configuration.

## Configurer votre identité

Section intitulée « Configurer votre identité »

La première chose à faire après l'installation est de configurer votre **nom** et votre **email**. Git les inscrit dans chaque commit que vous créez, et un commit déjà créé garde l'identité de son époque : changer ces réglages ne corrige que les commits suivants.

1. **Définir votre nom** :

   Fenêtre de terminal

   ```
   git config --global user.name "Votre Nom"
   ```

2. **Définir votre email** :

   Fenêtre de terminal

   ```
   git config --global user.email "votre@email.com"
   ```

3. **Vérifier la configuration** :

   Fenêtre de terminal

   ```
   git config user.name
   git config user.email
   ```

   Sortie attendue :

   ```
   Votre Nom
   votre@email.com
   ```

`user.name` et `user.email` sont les **deux seuls réglages à poser avant de travailler**. Tout le reste (éditeur, couleurs, alias) est facultatif : si vous manquez de temps, arrêtez-vous là.

## Configurer votre éditeur

Section intitulée « Configurer votre éditeur »

Quand Git a besoin que vous écriviez un message (commit, merge, rebase), il ouvre un éditeur de texte. Par défaut, c'est souvent `vi` ou `nano`. Pour utiliser votre éditeur préféré :

* VS Code
* nano
* vim

Fenêtre de terminal

```
git config --global core.editor "code --wait"
```

L'option `--wait` indique à Git d'attendre que vous fermiez l'onglet dans [VS Code](/docs/developper/autres-outils/ide/visual-studio-code/) avant de continuer.

Vérifiez la valeur enregistrée :

Fenêtre de terminal

```
git config --global core.editor
```

Sortie attendue :

```
code --wait
```

## Configurer la branche par défaut

Section intitulée « Configurer la branche par défaut »

Depuis Git 2.28, vous pouvez définir le nom de la branche créée par `git init`. La convention moderne est d'utiliser `main` :

Fenêtre de terminal

```
git config --global init.defaultBranch main
```

Sans cette configuration, Git crée une branche nommée `master`. Les deux noms sont fonctionnellement identiques, mais `main` est devenu le standard sur GitHub, GitLab et la plupart des projets récents.

## Créer des alias utiles

Section intitulée « Créer des alias utiles »

Les alias permettent de créer des raccourcis pour les commandes que vous utilisez le plus souvent. Voici cinq alias courants (la leçon [alias Git](/docs/developper/version/git/alias-productivite/) en propose d'autres) :

Fenêtre de terminal

```
git config --global alias.st status
git config --global alias.co switch
git config --global alias.ci commit
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --all --decorate"
```

Avec ces alias, vous pouvez taper :

Fenêtre de terminal

```
git st      # au lieu de git status
git co main # au lieu de git switch main
git lg      # log visuel avec branches
```

Essayez l'alias `lg`, qui dessine l'historique avec ses branches :

Fenêtre de terminal

```
git lg
```

Sortie attendue (dans un dépôt de trois commits, ici celui de la leçon [consulter l'historique](/docs/developper/version/git/consulter-historique/)) :

```
* 13b51e7 (HEAD -> main) Ajout de la page de contact
* d756a03 Création de la structure du projet
* 4e52753 Initial commit
```

Chaque ligne est un commit : son identifiant abrégé, les noms de branches qui le désignent entre parenthèses, puis son message. Vos identifiants seront différents.

## Configuration SSH (recommandée)

Section intitulée « Configuration SSH (recommandée) »

Pour éviter de taper votre mot de passe à chaque `push` et `pull`, configurez une [clé SSH](/docs/admin-serveurs/linux/exploiter/ssh/cle-ssh/). C'est la méthode recommandée pour se connecter à GitHub, GitLab et autres services Git.

1. **Vérifier si une clé existe déjà** :

   Fenêtre de terminal

   ```
   ls -la ~/.ssh/id_ed25519.pub
   ```

   Si le fichier existe, vous avez déjà une clé. Passez à l'étape 3.

2. **Générer une nouvelle clé** (si nécessaire) :

   Fenêtre de terminal

   ```
   ssh-keygen -t ed25519 -C "votre@email.com"
   ```

   Appuyez sur Entrée pour accepter l'emplacement par défaut. Choisissez une passphrase pour protéger votre clé.

3. **Copier la clé publique** :

   Fenêtre de terminal

   ```
   cat ~/.ssh/id_ed25519.pub
   ```

   Copiez la sortie complète et ajoutez-la dans les paramètres SSH de votre service Git (GitHub : Settings → SSH and GPG keys → New SSH key).

4. **Tester la connexion** :

   Fenêtre de terminal

   ```
   ssh -T git@github.com
   ```

   Sortie attendue :

   ```
   Hi username! You've successfully authenticated, but GitHub does not provide shell access.
   ```

## Résumé de la configuration recommandée

Section intitulée « Résumé de la configuration recommandée »

Voici l'ensemble des commandes de configuration en une seule séquence :

Fenêtre de terminal

```
# Identité
git config --global user.name "Votre Nom"
git config --global user.email "votre@email.com"

# Éditeur
git config --global core.editor "code --wait"

# Branche par défaut
git config --global init.defaultBranch main

# Alias utiles
git config --global alias.st status
git config --global alias.co switch
git config --global alias.ci commit
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --all --decorate"
```

## Dépannage : problèmes courants

Section intitulée « Dépannage : problèmes courants »

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| `git: command not found` | Git n'est pas installé ou pas dans le PATH | Réinstaller Git. Sur Linux, vérifier avec `which git` |
| Commits avec le mauvais email | `user.email` pas configuré ou mal configuré au bon niveau | `git config --global user.email "bon@email.com"` |
| L'éditeur ne s'ouvre pas au commit | `core.editor` pas configuré ou l'éditeur n'est pas dans le PATH | Vérifier que l'éditeur est accessible en ligne de commande |
| `permission denied (publickey)` au push | Clé SSH pas configurée ou pas ajoutée à la plateforme | Vérifier avec `ssh -T git@github.com` et ajouter la clé |
| Config locale écrase la config globale | Normal : le niveau local a priorité sur global | Utiliser `git config --list --show-origin` pour comprendre d'où vient la valeur |

## À retenir

Section intitulée « À retenir »

* **3 niveaux de configuration** : system (machine) → global (utilisateur) → local (dépôt). Le plus spécifique gagne.
* **Identité obligatoire** : configurez `user.name` et `user.email` avant votre premier commit.
* **Éditeur recommandé** : configurez `core.editor` pour éviter de vous retrouver coincé dans `vi`.
* **Branche par défaut** : utilisez `main` avec `init.defaultBranch`.
* **SSH recommandé** : évite de taper son mot de passe à chaque push/pull.
* **Alias** : `git lg` (log graphique) et `git st` (status) font gagner du temps au quotidien.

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