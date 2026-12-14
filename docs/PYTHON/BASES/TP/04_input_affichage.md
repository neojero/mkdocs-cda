# Exercice 4 : Input et affichage

> **Niveau** : débutant · **Durée estimée** : 30 à 45 minutes · **Prérequis** : exercice 3

---

## 1. Objectifs

- Lire des données au clavier avec `input()`.
- Convertir les saisies (toujours des `str`).
- Maîtriser `print()` : séparateur, fin de ligne, plusieurs valeurs.
- Soigner la présentation de l'affichage.

---

## 2. Rappels de cours

### `input()`

```python
reponse = input("Ton prénom : ")   # reponse est toujours un str
```

!!! warning "Point clé"
    `input()` retourne **toujours** une chaîne, même si l'utilisateur tape `12`. Convertis explicitement (`int(...)`, `float(...)`).

### `print()`

```python
print("a", "b", "c")               # a b c
print("a", "b", sep="-")           # a-b
print("Chargement", end="...")     # pas de saut de ligne
print("Erreur", file=sys.stderr)   # flux d'erreur (nécessite import sys)
```

### Caractères spéciaux

`\n` (saut de ligne), `\t` (tabulation), `\\` (antislash), `\"` (guillemet).

### Nettoyer une saisie

Les méthodes `strip()`, `lower()`, `title()` rendent une saisie plus fiable.

---

## 3. Énoncé

Crée `ex04_input.py`.

### Partie A : Mini-questionnaire

1. Demande le prénom et l'âge de l'utilisateur.
2. Affiche : `Bonjour <Prénom>, dans 10 ans tu auras <âge+10> ans.`
3. Nettoie le prénom (espaces superflus, première lettre en majuscule).

### Partie B : Calculatrice simple

1. Demande deux nombres (décimaux acceptés) et affiche somme, différence, produit et quotient.
2. Présente le résultat sur plusieurs lignes alignées avec `\t` ou `sep`.

### Partie C : Affichage soigné

1. Affiche un petit encadré de largeur fixe contenant un titre, avec des caractères répétés (`"=" * 30`).
2. Affiche trois mots sur la même ligne, séparés par ` | `, avec **un seul** appel à `print`.
3. Affiche « Chargement » puis trois points sur la **même** ligne avec deux appels à `print`.

### Partie D : Observer le piège

1. Saisis `12` et `5` pour deux variables **sans conversion** et affiche leur « somme ». 
2. Que se passe-t-il ?
3. Explique en commentaire.

---

## 4. Pistes

- Pour répéter un caractère, multiplie une chaîne par un entier.
- `end=""` supprime le retour à la ligne.
- Les saisies décimales avec virgule demandent un traitement (voir exercice 3).

---

## 5. Bonnes pratiques

1. **Toujours** un message clair dans `input("...")`.
2. Convertis la saisie **dès réception**.
3. **Ne fais pas confiance à l'utilisateur** : en l'état, une saisie invalide plante le programme (on corrigera à l'exercice 9).
4. **Sépare saisie, calcul et affichage dans ton code.**

---

## 6. Critères de réussite

- [ ] Les trois programmes fonctionnent avec des saisies valides
- [ ] Je sais expliquer pourquoi `"12" + "5"` donne `"125"`
- [ ] J'utilise `sep` et `end`
- [ ] Mon code est lisible et commenté

---

## 7. Pour aller plus loin

- Lis la saisie de plusieurs nombres sur une seule ligne (ex. `3 5 8`).
- Explore le module `getpass` pour une saisie masquée.

*Prochain exercice : **05 · Strings, formatage et regex**.*
