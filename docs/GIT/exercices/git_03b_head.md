# Git, exercice complémentaire : HEAD, comprendre où l'on se trouve

> **Niveau** : débutant à intermédiaire · **Durée estimée** : 60 minutes · **Prérequis** : exercices 1 à 3 (idéalement avant l'exercice 4)

---

## 1. Objectifs

- Comprendre ce qu'est `HEAD` et comment il est stocké.
- Distinguer `HEAD`, une **branche** et un **commit**.
- Se déplacer et comparer avec les références relatives (`HEAD~n`, `HEAD^`, `@`).
- Comprendre le **HEAD détaché** et en sortir sans rien perdre.
- Voir comment `commit`, `switch`, `merge` et `reset` déplacent (ou non) `HEAD`.
- Connaître les références voisines : `ORIG_HEAD`, `MERGE_HEAD`, `HEAD@{n}`.

---

## 2. Rappels de cours

### HEAD : « tu es ici »

`HEAD` indique **le commit sur lequel tu travailles**, et sert de **parent** au prochain commit. Dans la plupart des cas, il ne pointe pas directement vers un commit mais vers une **branche**, qui elle pointe vers un commit :

!!! success "Head sur la branche principale"
    ![Git - Head branche main](../../asset/Git%20with%20D3-1.png)

!!! success "HEAD sur la branche test"
    ![Git - Head sur branche](../../asset/Explain%20Git%20with%20D3-2.png)

Le fichier `.git/HEAD` contient alors quelque chose comme `ref: refs/heads/main`.

### Trois entités à ne pas confondre

| Entité | Nature | Bouge quand... |
|--------|--------|----------------|
| **Commit** | instantané immuable, identifié par un hash | jamais (il est figé) |
| **Branche** | pointeur vers un commit | tu commites sur elle, ou tu la déplaces (`reset`) |
| **HEAD** | pointeur vers une branche (ou vers un commit) | tu changes de branche ou de commit |

### Références relatives

![Référence relatives](../../asset/mermaid-diagram-2026-12-15-073034.png)

| Notation | Désigne |
|----------|---------|
| `HEAD` ou `@` | E |
| `HEAD~1` ou `HEAD^` | D (le parent) |
| `HEAD~3` | B |
| `HEAD^^` | C (parent du parent, équivalent à `HEAD~2`) |

!!! warning "Attention"
    Pour un **commit de fusion** (deux parents) : `HEAD^1` est le parent côté branche courante, `HEAD^2` le parent côté branche fusionnée. Ne confonds pas `~` (remonter en ligne droite) et `^` (choisir un parent).

### HEAD détaché (*detached HEAD*)

Si tu te places directement sur un **commit** (et non sur une branche), `HEAD` pointe vers ce commit :

![HEAD détaché](../../asset/detached-head.svg)

Un **HEAD détaché** survient ***lorsque HEAD pointe directement vers un commit plutôt que vers une branche***. Normalement, HEAD référence un nom de branche (comme main), et cette branche pointe vers le dernier commit — de sorte que committer fait avancer la branche avec vous. Dans un état de HEAD détaché, cette chaîne est rompue : HEAD est positionné sur un commit spécifique sans qu'aucune branche ne transporte vos nouveaux commits.

### Références voisines

| Référence | Signification |
|-----------|---------------|
| `ORIG_HEAD` | ancienne position de HEAD avant une opération risquée (`reset`, `merge`, `rebase`) |
| `MERGE_HEAD` | commit en cours de fusion, pendant un `merge` |
| `HEAD@{n}` | position de HEAD il y a n déplacements (journal `reflog`) |

### Commandes d'exploration

| Commande | Rôle |
|----------|------|
| `git rev-parse HEAD` | hash complet du commit pointé par HEAD |
| `git symbolic-ref HEAD` | branche vers laquelle pointe HEAD (erreur si détaché) |
| `git show HEAD` | détail du commit courant |
| `git diff HEAD` | différence entre le travail (index compris) et HEAD |
| `git log --oneline --decorate` | affiche `HEAD -> main` et la place des branches |

---

## 3. Énoncé

Dans un dossier neuf `git_exHEAD`, crée un dépôt avec **5 commits** sur `main` (un fichier `histoire.txt`, une ligne ajoutée par commit, messages `C1` à `C5`).

### Partie A : Ce qu'est HEAD

1. Affiche le contenu du fichier `.git/HEAD` (`cat` sous Linux, `type` sous Windows). Que contient-il ?
2. Ouvre le fichier de la branche `main` dans `.git/refs/heads/` : que contient-il ? Compare avec `git rev-parse HEAD`.
3. Complète en une phrase : « HEAD pointe vers ..., qui pointe vers ... ».
4. Affiche `git log --oneline --decorate` et repère la mention `HEAD -> main`.

### Partie B : Références relatives

1. Affiche le message du commit `C3` **sans taper son hash**, uniquement avec une référence relative depuis HEAD.
2. Montre que `HEAD~2` et `HEAD^^` désignent le même commit.
3. Crée une branche `exp` sur `C3`, fais-y un commit `X1`, puis fusionne `exp` dans `main` avec un commit de fusion. Quels commits sont désignés par `HEAD^1` et `HEAD^2` ? Que donne `HEAD~1` ? Explique la différence entre `~` et `^`.

### Partie C : Comparer avec HEAD

1. Modifie `histoire.txt` sans indexer : que montrent `git diff` et `git diff HEAD` ?
2. Indexe la modification : même question, puis ajoute `--staged`. Explique ce que `git diff HEAD` compare exactement.
3. Affiche les différences entre l'avant-dernier et le dernier commit, puis la liste des commits des 3 derniers.

### Partie D : HEAD qui bouge

À chaque étape, note (ou dessine) où pointent `HEAD`, `main` et `exp` :

1. après un nouveau commit sur `main` ;
2. après `git switch exp` ;
3. après un commit sur `exp` ;
4. après un retour sur `main` suivi d'un `merge` de `exp` (fast-forward si possible, sinon merge commit).

Vérifie chaque dessin avec `git log --oneline --graph --decorate --all`.

### Partie E : HEAD détaché

1. Place-toi sur le commit `C2` **par son hash**. Lis attentivement le message d'avertissement de Git. Que dit `git symbolic-ref HEAD` ? Que dit `git status` ?
2. Fais un commit `D1` dans cet état. Dessine l'état de HEAD, des branches et de `D1`.
3. Reviens sur `main` **sans** avoir sauvegardé : `D1` apparaît-il dans `git log --all` ? Retrouve-le avec `reflog`.
4. Refais l'opération, mais cette fois **sauvegarde `D1`** dans une branche avant de quitter.
5. Trouve la commande qui te ramène à la branche précédente en une seule commande, sans la nommer.

### Partie F : HEAD et `reset`

1. Sur `main`, fais un commit `C6`, relève le hash de HEAD.
2. Fais un `reset --hard HEAD~1`. Où pointent HEAD **et** `main` ? Le commit `C6` existe-t-il encore (indice : `reflog`, `ORIG_HEAD`) ?
3. Ramène `main` sur `C6` à l'aide de `ORIG_HEAD`, puis par `reflog`.
4. Compare : `git switch` et `git reset` modifient-ils le **même** pointeur ? Complète : « `switch` déplace ... ; `reset` déplace ... (et ... avec lui). »

### Partie G : Références spéciales

1. Déclenche une fusion qui provoque un conflit, et affiche `MERGE_HEAD` (`git rev-parse MERGE_HEAD`). Annule la fusion.
2. Affiche le `reflog` et utilise `HEAD@{2}` dans un `git show` pour inspecter un état ancien.

### Partie H : Schémas à la main (sans exécuter)

Pars de `main` avec `A ── B ── C` et `HEAD` sur `main`. Dessine HEAD, `main` et `feature` après chacune de ces séquences, **puis vérifie dans un dépôt de test** :

1. `git switch -c feature` puis commit `D` puis `git switch main`.
2. `git switch --detach HEAD~1` puis commit `E`.
3. `git switch main` puis `git reset --hard HEAD~1`.

---

## 4. Pistes (à ouvrir seulement si tu bloques)

- `.git/HEAD` : un fichier texte d'une ligne ; `.git/refs/heads/main` : le hash du commit pointé par `main`.
- Afficher un commit par référence : `git show HEAD~2`.
- Pour comparer deux commits : `git diff <A> <B>` ; pour un intervalle de log : `git log A..B`.
- Détacher HEAD : `git switch --detach <hash>` (ou `git checkout <hash>`).
- Sauvegarder un commit orphelin : `git switch -c <nouvelle-branche>` en étant encore sur ce commit.
- Revenir à la branche précédente : `git switch -`.
- `ORIG_HEAD` n'existe qu'après certaines commandes (`reset`, `merge`, `rebase`) et n'est conservé qu'une fois.
- Un `reset` ne **supprime** pas un commit : il déplace la branche, et le commit reste accessible via `reflog`.

---

## 5. Bonnes pratiques

1. **Lis `git status`** : il indique la branche courante ou « HEAD detached at ... ».
2. N'aie pas peur du HEAD détaché : c'est une fonctionnalité (explorer un ancien état, tester). Évite seulement d'y **commiter sans sauvegarder**.
3. Utilise `git log --oneline --graph --decorate --all` comme tableau de bord habituel.
4. Avant une opération risquée, note `git rev-parse HEAD` ou crée une branche de sauvegarde.
5. En cas de doute après un déplacement inattendu : `git reflog` raconte tout ce qu'a fait HEAD.

---

## 6. Critères de réussite

- [ ] Je sais dire ce que contient `.git/HEAD` et pourquoi
- [ ] Je distingue HEAD, branche et commit
- [ ] J'utilise `HEAD~n`, `HEAD^` et `HEAD^2` sans me tromper
- [ ] Je sais provoquer un HEAD détaché, y commiter, et sauver ce travail
- [ ] Je sais expliquer la différence entre `switch` et `reset` en termes de pointeurs
- [ ] Mes schémas de la partie H correspondent à ce que Git affiche

---

## 7. Pour aller plus loin

- Découvre `git worktree` : plusieurs `HEAD` pour un même dépôt, dans des dossiers différents.
- Explore les autres références de `.git/refs/` (tags, branches distantes) et `FETCH_HEAD`.
- Cherche à quoi sert `git branch -f` (déplacer une branche sans la quitter).

---

*Cet exercice complète le parcours : il éclaire le **HEAD détaché** de l'exercice 5, les références relatives de l'exercice 4 (`HEAD~1`) et le `reflog`.*
