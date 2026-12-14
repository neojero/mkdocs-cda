# Git, exercice 6 : Dépôt distant avec GitHub (équivalents GitLab)

> **Niveau** : intermédiaire · **Durée estimée** : 60 à 90 minutes · **Prérequis** : exercices 1 à 5

---

## 1. Objectifs

- Créer un compte et un dépôt distant.
- S'authentifier de façon sûre (SSH ou token).
- Maîtriser `remote`, `push`, `fetch`, `pull`, `clone`.
- Comprendre la différence entre branche locale et branche de suivi distante.

---

## 2. Rappels de cours

### Vocabulaire GitHub ↔ GitLab

| GitHub | GitLab |
|--------|--------|
| Repository | Project |
| Pull Request (PR) | Merge Request (MR) |
| Organization | Group |
| Actions | CI/CD Pipelines |
| Issues | Issues |
| Fork | Fork |

### Authentification : pas de mot de passe

Les mots de passe de compte ne fonctionnent plus pour les opérations Git. Deux méthodes :

| Méthode | Principe | Quand |
|---------|----------|-------|
| **SSH** | paire de clés : privée (reste chez toi) + publique (déposée sur le site) | recommandée au quotidien |
| **HTTPS + token** | jeton d'accès personnel (PAT) stocké par un gestionnaire d'identifiants | simple, ou si SSH est bloqué |

Générer une clé SSH (Windows PowerShell **et** Linux) : `ssh-keygen -t ed25519 -C "ton@email.fr"`. Ne partage **jamais** le fichier privé (sans `.pub`). Test : `ssh -T git@github.com` (ou `git@gitlab.com`).
Sous Windows, **Git Credential Manager** (inclus avec Git for Windows) gère l'authentification HTTPS.

### Notions clés

- **`origin`** : nom conventionnel du dépôt distant principal.
- **Branche de suivi** : `origin/main` est la copie locale de l'état distant, mise à jour par `fetch`.
- **`fetch`** télécharge sans rien modifier de ton travail. **`pull`** = `fetch` + intégration (merge ou rebase).

### Commandes

| Commande | Rôle |
|----------|------|
| `git clone <url>` | copie un dépôt distant |
| `git remote -v` | liste les distants |
| `git remote add origin <url>` | associe un distant |
| `git push -u origin main` | pousse et mémorise le suivi |
| `git fetch` | récupère sans fusionner |
| `git pull` | récupère et intègre |
| `git branch -vv` | montre le suivi et l'avance/retard |

---

## 3. Énoncé

### Partie A : Compte et clé

1. Crée (ou vérifie) ton compte GitHub. Active si possible la double authentification.
2. Génère une clé SSH, ajoute la clé **publique** à ton compte et teste la connexion.
   *Variante : crée un token d'accès personnel à permissions minimales et configure le gestionnaire d'identifiants.*

### Partie B : Pousser un projet local

1. Crée un dépôt **vide** sur GitHub nommé `liste-courses` (sans README initial).
2. Associe-le à ton projet local `liste_courses` et pousse la branche `main`.
3. Vérifie sur le site : fichiers, historique, absence de `.venv` et de `.env`.

### Partie C : Cloner

1. Clone ton dépôt dans un **autre dossier** (ce sera ton « deuxième développeur »).
2. Fais un commit dans le clone, pousse-le.
3. Dans le dossier d'origine, observe `status` : sait-il qu'il est en retard ? Fais un `fetch`, puis regarde `status` et `branch -vv`, et enfin intègre les changements.

### Partie D : Distinguer fetch et pull

Reproduis la situation de C, mais cette fois : après `fetch`, compare `main` et `origin/main` (log, diff) **avant** d'intégrer. Explique en 3 lignes l'intérêt de cette séquence.

### Partie E : Pousser une branche

Crée `feature/readme`, pousse-la avec suivi, vérifie-la sur le site, puis supprime-la **localement et à distance** après fusion.

### Partie F : Cas d'erreur

Provoque un `push` rejeté (*non-fast-forward*) : commit dans le clone et poussé, commit dans l'original sans `pull`, puis `push`. Lis le message et résous **sans** `--force`.

### Partie G : README sur le site

Rédige un `README.md` soigné (titre, description, installation avec venv, utilisation, structure) et affiche-le sur la page du dépôt.

---

## 4. Pistes

- Avec un dépôt vide, GitHub affiche lui-même les commandes d'association.
- Si `push` demande un identifiant en boucle : problème d'authentification, vérifie l'URL du remote (SSH `git@...` ou HTTPS).
- URL SSH : `git@github.com:ton-compte/liste-courses.git`.
- Suppression distante : `git push origin --delete <branche>`.
- Le `push` rejeté se résout par `pull` (ou `fetch` puis `merge`), puis `push`.

---

## 5. Bonnes pratiques

1. **Jamais** de `push --force` sur une branche partagée (préfère `--force-with-lease` si indispensable, sur ta propre branche).
2. Fais un `pull` **avant** de commencer à travailler.
3. Clé privée et tokens : jamais dans un dépôt, ni dans un message, ni en capture d'écran.
4. Tokens à permissions et durée **minimales**.
5. Dépôt privé par défaut tant que tu n'as pas relu ce qu'il contient.

---

## 6. Critères de réussite

- [ ] `ssh -T git@github.com` (ou HTTPS + token) fonctionne
- [ ] Mon projet est en ligne **sans** secret ni `.venv`
- [ ] Je sais expliquer `origin`, `origin/main`, `fetch`, `pull`
- [ ] J'ai résolu un `push` rejeté sans `--force`
- [ ] Mon README s'affiche sur la page du dépôt

---

## 7. Pour aller plus loin

- Teste la même chose sur GitLab (créer un *project*, associer un second remote nommé `gitlab`).
- Découvre `git remote set-url` et `git push` vers plusieurs remotes.

*Prochain exercice : **07 · Les conflits**.*
