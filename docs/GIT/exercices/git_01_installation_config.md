# Git, exercice 1 : Installation et configuration

> **Niveau** : débutant · **Durée estimée** : 30 à 45 minutes · **Prérequis** : savoir ouvrir un terminal

---

## 1. Objectifs

- Comprendre ce qu'est Git et pourquoi l'utiliser.
- Installer Git sur **Windows** et sur **Linux**.
- Configurer son identité, son éditeur et la branche par défaut.
- Comprendre la gestion des fins de ligne entre Windows et Linux.
- Créer quelques alias.

---

## 2. Rappels de cours

### Git, GitHub, GitLab : trois choses différentes

| Outil | Rôle |
|-------|------|
| **Git** | Logiciel **local** de gestion de versions (fonctionne sans internet) |
| **GitHub / GitLab** | Services en ligne qui **hébergent** des dépôts Git et ajoutent la collaboration (Pull / Merge Requests, issues...) |

### Installation

| Système | Méthode |
|---------|---------|
| Windows | Installateur officiel sur https://git-scm.com (inclut **Git Bash**), ou `winget install --id Git.Git` |
| Debian / Ubuntu | `sudo apt install git` |
| Fedora | `sudo dnf install git` |
| Arch | `sudo pacman -S git` |

### Les trois niveaux de configuration

| Niveau | Option | Portée |
|--------|--------|--------|
| Système | `--system` | tous les utilisateurs de la machine |
| Global | `--global` | tous tes dépôts (le plus courant) |
| Local | `--local` (défaut) | le dépôt courant uniquement |

Le niveau le plus précis l'emporte. Consulter : `git config --list --show-origin`.

### Configuration minimale

```text
git config --global user.name "Prénom Nom"
git config --global user.email "ton@email.fr"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"     # exemple VS Code
```

!!! warning "Important"
    L'email doit correspondre à celui de ton compte **GitHub / GitLab** pour que tes commits te soient attribués.

### Fins de ligne

Windows termine les lignes par `CRLF`, Linux par `LF`. Sans précaution, une équipe mixte voit des fichiers « entièrement modifiés ». Réglage courant : `core.autocrlf true` sous Windows, `core.autocrlf input` sous Linux/macOS. Un fichier `.gitattributes` dans le dépôt est la solution la plus fiable à long terme.

### Alias

```text
git config --global alias.st status
```

---

## 3. Énoncé

1. **Vérifier** : Git est-il déjà installé ? Si oui, quelle version ?
2. **Installer** Git selon ton système (Windows **et** Linux si tu peux : WSL, machine virtuelle ou second poste).
3. **Configurer** nom, email, branche par défaut `main` et éditeur.
4. **Fins de ligne** : règle `autocrlf` de façon adaptée à ton système et explique ton choix en une phrase.
5. **Lire** ta configuration : liste les valeurs et trouve **dans quel fichier** chacune est stockée.
6. **Alias** : crée au moins trois alias (`st`, `co`/`sw`, et un alias `lg` qui affiche un log compact en graphe).
7. **Aide** : trouve comment afficher l'aide de `git commit` dans le terminal, puis dans le navigateur.

### Livrable

Un fichier `resultats_git01.md` avec : système, version de Git, contenu de ta config (sans donnée sensible), alias créés, difficultés rencontrées.

---

## 4. Pistes

- Version : option `--version`.
- Fichier de config global : `~/.gitconfig` (Linux), `C:\Users\<toi>\.gitconfig` (Windows).
- Alias de log : cherche les options `--oneline`, `--graph`, `--decorate`, `--all`.
- Aide : `git help <commande>` ou `git <commande> --help`.
- Windows : si `git` est « introuvable » juste après l'installation, rouvre le terminal.

---

## 5. Bonnes pratiques

1. Configure **nom et email avant ton premier commit**.
2. Utilise le niveau `--global` pour ton identité, `--local` pour une exception (projet pro avec un autre email).
3. Ne stocke **jamais** de mot de passe dans la configuration.
4. Préfère `main` comme nom de branche par défaut (convention actuelle).
5. Lis l'aide : `git help` est très complet.

---

## 6. Critères de réussite

- [ ] `git --version` fonctionne
- [ ] `git config --global --list` affiche nom, email et branche par défaut
- [ ] J'ai trois alias fonctionnels
- [ ] Je sais expliquer la différence Git / GitHub / GitLab
- [ ] Je sais pourquoi les fins de ligne posent problème en équipe mixte

---

## 7. Pour aller plus loin

- Découvre `git config --global pull.rebase` et `push.autoSetupRemote`.
- Découvre `.gitattributes` avec `* text=auto`.

*Prochain exercice : **02 · Les 3 états et premiers commits**.*
