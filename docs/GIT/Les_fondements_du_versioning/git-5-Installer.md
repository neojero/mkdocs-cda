# Installer et configurer Git sur Linux, macOS et Windows

**Ce guide installe Git, puis le configure pour un usage quotidien.** Vous terminez avec un Git qui fonctionne, votre identité enregistrée, votre éditeur associé et quelques alias pour taper moins.

**Prérequis** : avoir compris le modèle Git (snapshots, 3 états). Aucun logiciel préalable n'est requis.

## Ce que vous allez apprendre

!!! question "Comment ?"
    - **Installer Git** sur [Linux](/docs/admin-serveurs/linux/), macOS et Windows
    - **Configurer votre identité** (nom et email associés à vos commits)
    - **Choisir votre éditeur** pour les messages de commit
    - **Comprendre les 3 niveaux de configuration** (système, global, local)
    - **Créer des alias** pour les commandes les plus fréquentes

## Installer Git

- Linux (Debian/Ubuntu)
- macOS
- Windows

=== "Linux (Debian/Ubuntu)"
    Sur Debian et Ubuntu, `apt` installe la version que livre votre distribution (Git 2.47.3 sur Debian 13) :

    ```sh
    sudo apt update
    sudo apt install git
    ```

    Sur Ubuntu uniquement, le PPA `git-core/ppa` fournit la dernière version stable de Git :

    ```sh
    sudo add-apt-repository ppa:git-core/ppa
    sudo apt update
    sudo apt install git
    ```

=== "Sur MacOs"
    Sur macOS, Git est souvent préinstallé avec les Xcode Command Line Tools. Vérifiez d'abord s'il est déjà présent :
    ```sh
    brew install git
    ```

    S'il n'est pas installé, macOS vous proposera de l'installer. Vous pouvez aussi l'installer via Homebrew pour avoir la dernière version :
    
    ```sh
    brew install git
    ```

=== "Sur Windows"
    Téléchargez l'installeur depuis le site officiel : git-scm.com/download/win.

    Lancez l'installeur et conservez les options par défaut. L'installation inclut Git Bash, un terminal qui vous permet d'utiliser les mêmes commandes que sur Linux.

    Vous pouvez aussi installer Git via winget (Windows Package Manager) :
    
    ```sh
    winget install --id Git.Git -e --source winget
    ```

    Quelle que soit votre plateforme, vérifiez que Git est correctement installé :

    ```sh
    git --version
    ```

### Vérifier l'installation

Quelle que soit votre plateforme, vérifiez que Git est correctement installé :

```sh title="test de la version"
>> git --version

git version 2.47.3
```

## Comprendre les 3 niveaux de configuration

Git utilise un système de configuration à 3 niveaux, du plus large au plus spécifique. Chaque niveau peut écraser les valeurs du niveau précédent.

| Niveau | Portée | Fichier | Option |
| --- | --- | --- | --- |
| **System** | Tous les utilisateurs de la machine | `/etc/gitconfig` | `--system` |
| **Global** | Votre compte utilisateur | `~/.gitconfig` | `--global` |
| **Local** | Un seul dépôt | `.git/config` | `--local` |

En pratique, vous utiliserez principalement `--global` pour vos paramètres personnels et `--local` pour les exceptions spécifiques à un projet.

### Voir la configuration actuelle

Pour afficher toute votre configuration et savoir **d'où vient chaque valeur** :

```sh title="Afficher la configuration"
>> git config --list --show-origin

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

La première chose à faire après l'installation est de configurer votre **nom** et votre **email**. Git les inscrit dans chaque commit que vous créez, et un commit déjà créé garde l'identité de son époque : changer ces réglages ne corrige que les commits suivants.

1. **Définir votre nom** :

   ```sh title="Définir votre nom"
   git config --global user.name "Votre Nom"
   ```

2. **Définir votre email** :

   ```sh title="Définir votre email"
   git config --global user.email "votre@email.com"
   ```

3. **Vérifier la configuration** :

   ```sh title="Vérification"
   git config user.name
   git config user.email

   Votre Nom
   votre@email.com
   ```

!!! warning "Important"
    `user.name` et `user.email` sont les **deux seuls réglages à poser avant de travailler**. Tout le reste (éditeur, couleurs, alias) est facultatif : si vous manquez de temps, arrêtez-vous là.

## Configurer votre éditeur

Quand Git a besoin que vous écriviez un message (commit, merge, rebase), il ouvre un éditeur de texte. Par défaut, c'est souvent `vi` ou `nano`. Pour utiliser votre éditeur préféré :

- VS Code
- nano
- vim

```sh
git config --global core.editor "code --wait"
```

L'option `--wait` indique à Git d'attendre que vous fermiez l'onglet dans VS Code avant de continuer.

## Configurer la branche par défaut

Depuis Git 2.28, vous pouvez définir le nom de la branche créée par `git init`.

!!! Success "La Branche main"
    La convention moderne est d'utiliser `main`

    ```sh
    git config --global init.defaultBranch main
    ```

!!! warning "Important"
    Sans cette configuration, Git crée une branche nommée `master`. Les deux noms sont fonctionnellement identiques, mais `main` est devenu le standard sur GitHub, GitLab et la plupart des projets récents.

## Créer des alias utiles

Les alias permettent de créer des raccourcis pour les commandes que vous utilisez le plus souvent.

```sh title="alias courants"
git config --global alias.st status
git config --global alias.co switch
git config --global alias.ci commit
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --all --decorate"
```

Avec ces alias, vous pouvez taper :

```sh title="exemple"
git st      # au lieu de git status
git co main # au lieu de git switch main
git lg      # log visuel avec branches
```

Essayez l'alias `lg`, qui dessine l'historique avec ses branches :

```sh
git lg

* 13b51e7 (HEAD -> main) Ajout de la page de contact
* d756a03 Création de la structure du projet
* 4e52753 Initial commit
```

!!! infos "Détails"
    Chaque ligne est un commit : son identifiant abrégé, les noms de branches qui le désignent entre parenthèses, puis son message. Vos identifiants seront différents.

## Configuration SSH (recommandée)

Pour éviter de taper votre mot de passe à chaque `push` et `pull`, configurez une clé SSH. C'est la méthode recommandée pour se connecter à GitHub, GitLab et autres services Git.

1. **Vérifier si une clé existe déjà** :

   ```sh
   ls -la ~/.ssh/id_ed25519.pub
   ```

   Si le fichier existe, vous avez déjà une clé. Passez à l'étape 3.

2. **Générer une nouvelle clé** (si nécessaire) :

   ```sh
   ssh-keygen -t ed25519 -C "votre@email.com"
   ```

   Appuyez sur Entrée pour accepter l'emplacement par défaut. Choisissez une passphrase pour protéger votre clé.

3. **Copier la clé publique** :

   ```sh
   cat ~/.ssh/id_ed25519.pub
   ```

   Copiez la sortie complète et ajoutez-la dans les paramètres SSH de votre service Git (GitHub : Settings → SSH and GPG keys → New SSH key).

4. **Tester la connexion** :

   ```sh
   ssh -T git@github.com

   Hi username! You've successfully authenticated, but GitHub does not provide shell access.
   ```

## Résumé de la configuration recommandée

Voici l'ensemble des commandes de configuration en une seule séquence :

```sh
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

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| `git: command not found` | Git n'est pas installé ou pas dans le PATH | Réinstaller Git. Sur Linux, vérifier avec `which git` |
| Commits avec le mauvais email | `user.email` pas configuré ou mal configuré au bon niveau | `git config --global user.email "bon@email.com"` |
| L'éditeur ne s'ouvre pas au commit | `core.editor` pas configuré ou l'éditeur n'est pas dans le PATH | Vérifier que l'éditeur est accessible en ligne de commande |
| `permission denied (publickey)` au push | Clé SSH pas configurée ou pas ajoutée à la plateforme | Vérifier avec `ssh -T git@github.com` et ajouter la clé |
| Config locale écrase la config globale | Normal : le niveau local a priorité sur global | Utiliser `git config --list --show-origin` pour comprendre d'où vient la valeur |

## À retenir

!!! example "A retenir"
    - **3 niveaux de configuration** : system (machine) → global (utilisateur) → local (dépôt). Le plus spécifique gagne.
    - **Identité obligatoire** : configurez `user.name` et `user.email` avant votre premier commit.
    - **Éditeur recommandé** : configurez `core.editor` pour éviter de vous retrouver coincé dans `vi`.
    - **Branche par défaut** : utilisez `main` avec `init.defaultBranch`.
    - **SSH recommandé** : évite de taper son mot de passe à chaque push/pull.
    - **Alias** : `git lg` (log graphique) et `git st` (status) font gagner du temps au quotidien.
