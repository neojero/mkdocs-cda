# Git, exercice 7 : Les conflits

> **Niveau** : intermédiaire · **Durée estimée** : 60 à 90 minutes · **Prérequis** : exercices 5 et 6

---

## 1. Objectifs

- Comprendre **pourquoi** un conflit survient (et pourquoi ce n'est pas une erreur).
- Lire les marqueurs de conflit.
- Résoudre un conflit à la main puis avec un outil.
- Abandonner une fusion proprement.
- Réduire le risque de conflits.

---

## 2. Rappels de cours

### Quand y a-t-il un conflit ?

Quand deux branches modifient **les mêmes lignes** d'un même fichier (ou qu'une branche supprime un fichier que l'autre modifie). Git ne sait pas choisir : il te le demande.

### Anatomie d'un conflit

```text
<<<<<<< HEAD
version de la branche courante
=======
version de la branche fusionnée
>>>>>>> feature/autre
```

- Au-dessus de `=======` : ta branche (**HEAD**, « ours »).
- En dessous : la branche entrante (« theirs »).
- Tu dois produire le **résultat final voulu** : garder l'une, l'autre, ou combiner les deux, et **supprimer les marqueurs**.

### Procédure de résolution

1. `git status` : liste les fichiers *both modified* / *unmerged*.
2. Ouvre chaque fichier, décide du contenu final, supprime `<<<<<<<`, `=======`, `>>>>>>>`.
3. Teste que le projet fonctionne.
4. `git add <fichier>` pour marquer comme résolu.
5. `git commit` (ou `git merge --continue`) pour conclure.

### Abandonner

`git merge --abort` ramène l'état d'avant la fusion. Équivalent pour un rebase : `git rebase --abort`.

### Outils

- Éditeurs : VS Code propose « Accept Current / Incoming / Both » et un éditeur à 3 volets.
- En ligne de commande : `git mergetool`.
- `git diff` pendant un conflit affiche un diff combiné.

### Types de conflits

| Type | Exemple |
|------|---------|
| Contenu | même ligne modifiée différemment |
| Suppression / modification | A supprime un fichier, B le modifie |
| Renommage | A renomme un fichier, B le modifie |
| Binaire | image modifiée des deux côtés (choix d'une version entière) |

---

## 3. Énoncé

### Partie A : Conflit de contenu local

1. Dans `git_ex07`, crée `courses.txt` avec 5 lignes et commite sur `main`.
2. Crée `feature/a` : modifie la **ligne 3** (version A), commit.
3. Reviens sur `main` (depuis le même point de départ, crée `feature/b`) : modifie la **même ligne 3** (version B), commit.
4. Fusionne `feature/a` dans `main`, puis `feature/b` dans `main` : un conflit doit apparaître.
5. Résous-le en **combinant** les deux versions, conclus la fusion et vérifie le graphe.

### Partie B : Abandon

Recrée la même situation, déclenche le conflit, puis **abandonne** et vérifie que tout est revenu à l'état initial.

### Partie C : Plusieurs fichiers

Provoque un conflit dans **deux fichiers à la fois** et résous-les un à un, en validant avec `status` entre chaque.

### Partie D : Suppression contre modification

Une branche supprime un fichier, l'autre le modifie. Lis le message de Git et résous-le (garder le fichier modifié, puis variante : le supprimer).

### Partie E : Choisir un côté en bloc

Pour un fichier en conflit, trouve comment prendre **intégralement** la version de ta branche, puis intégralement celle de l'autre branche.

### Partie F : Conflit à distance (avec ton second clone)

Avec les deux clones de l'exercice 6 :
1. Modifie la même ligne dans chacun, pousse le premier.
2. Dans le second, `pull` : conflit.
3. Résous, commite, pousse.

### Partie G : Prévention (réflexion)

Écris 5 pratiques qui réduisent les conflits (indice : taille des commits, durée des branches, fréquence de `pull`, organisation des fichiers, communication).

---

## 4. Pistes

- Pendant un conflit, `git status` t'indique les fichiers et les commandes possibles.
- Prendre un côté entier : `git checkout --ours <fichier>` / `--theirs <fichier>` (ou `git restore --ours/--theirs`), puis `git add`.
- Conclure : `git commit` sans message ouvre un message de fusion prérempli.
- Ne laisse **jamais** des marqueurs dans le code : cherche `<<<<<<<` dans tout le projet avant de conclure.

---

## 5. Bonnes pratiques

1. **Reste calme** : un conflit est un fonctionnement normal.
2. Fais des **pull fréquents** et des branches courtes.
3. **Teste** après résolution : un conflit mal résolu produit un bug silencieux.
4. En cas de doute sur une ligne, **parle à l'auteur** de l'autre modification.
5. Ne reformate pas des fichiers entiers dans un commit fonctionnel (source de conflits inutiles).

---

## 6. Critères de réussite

- [ ] Je lis sans hésiter les marqueurs de conflit
- [ ] J'ai résolu 4 types de conflits (contenu, multi-fichiers, suppression, distant)
- [ ] Je sais abandonner une fusion
- [ ] Je teste toujours avant de conclure

---

## 7. Pour aller plus loin

- Active `merge.conflictStyle zdiff3` pour afficher aussi la version d'origine.
- Découvre `git rerere` (mémoriser les résolutions).

*Prochain exercice : **08 · Collaboration en équipe (Pull / Merge Requests)**.*
