# Exercice 8 : Fonctions

> **Niveau** : intermédiaire · **Durée estimée** : 60 minutes · **Prérequis** : exercices 3 à 7

---

## 1. Objectifs

- Définir et appeler une fonction avec `def`.
- Utiliser paramètres positionnels, nommés, par défaut, `*args` et `**kwargs`.
- Distinguer `return` et `print`.
- Documenter avec une docstring et annoter les types.
- Comprendre la portée des variables.

---

## 2. Rappels de cours

### Définition

```python
def saluer(nom: str, politesse: str = "Bonjour") -> str:
    """Retourne une salutation personnalisée."""
    return f"{politesse} {nom}"

saluer("Léa")
saluer(politesse="Salut", nom="Bob")   # arguments nommés
```

### `return` ou `print` ?

- `print` **affiche** (effet visible, valeur perdue).
- `return` **renvoie** une valeur réutilisable. Sans `return`, la fonction renvoie `None`.
- On peut retourner plusieurs valeurs (un tuple) : `return a, b`.

### `*args` et `**kwargs`

```python
def somme(*nombres):        # tuple de positionnels
    return sum(nombres)

def afficher(**infos):      # dict de nommés
    for k, v in infos.items(): print(k, v)
```

### Portée (LEGB)

Local → Englobant → Global → Built-in. Une variable créée dans une fonction est **locale**. Évite le mot-clé `global`.

### Piège : paramètre mutable par défaut

```python
def ajouter(x, liste=[]):      # MAUVAIS : la liste est partagée entre appels
    liste.append(x); return liste
```

Solution classique : `liste=None` puis `if liste is None: liste = []`.

### Fonctions lambda

`carre = lambda x: x * x` : pour de petites fonctions anonymes (tris, filtres).

---

## 3. Énoncé

Crée `ex08_fonctions.py`. Chaque fonction a **annotations + docstring** et ne fait **ni `input` ni `print`** (sauf indication) : tu les testeras en dehors.

1. `est_pair(n)` → `bool`.
2. `calculer_ttc(prix_ht, taux=0.20)` → `float` arrondi à 2 décimales.
3. `min_max(nombres)` → retourne un tuple `(min, max)` d'une liste.
4. `moyenne(*nombres)` → moyenne d'un nombre variable d'arguments (que faire si aucun ?).
5. `nettoyer_nom(nom)` → supprime les espaces et met en forme « Prénom ».
6. `compter_voyelles(texte)` → nombre de voyelles.
7. `afficher_fiche(**infos)` → affiche chaque information sur une ligne (celle-ci peut utiliser `print`).
8. **Piège** : écris volontairement une fonction avec une liste par défaut mutable, appelle-la deux fois, constate le problème puis corrige-la.
9. **Tri** : trie une liste de tuples `("Pomme", 3)` par quantité avec `sorted` et un `lambda` comme clé.
10. **Boîte à outils** : écris `saisir_entier(message, minimum, maximum)` qui redemande tant que la saisie n'est pas un entier dans l'intervalle (utilise provisoirement un test `isdigit`, tu l'amélioreras à l'exercice 9).

Termine par un petit bloc de tests dans `if __name__ == "__main__":`.

---

## 4. Pistes

- Une fonction doit faire **une seule chose**.
- Pour `moyenne` sans argument : lève une exception ou retourne `None` ? Choisis et documente.
- Tri : `sorted(liste, key=lambda t: t[1])`.
- Teste avec `assert est_pair(4) is True`.

---

## 5. Bonnes pratiques

1. Nom de fonction : verbe en `snake_case` (`calculer_total`).
2. Une fonction courte (moins de 20 lignes) et à une seule responsabilité.
3. Sépare **calcul** et **affichage** : la fonction qui calcule retourne, celle qui affiche affiche.
4. Documente avec une docstring : but, paramètres, retour.
5. Évite les effets de bord (modifier une variable globale).

---

## 6. Critères de réussite

- [ ] Toutes les fonctions sont annotées et documentées
- [ ] Je sais expliquer `return` vs `print`
- [ ] J'ai reproduit puis corrigé le piège du paramètre mutable
- [ ] Les `assert` de test passent

---

## 7. Pour aller plus loin

- Découvre les fonctions récursives (factorielle) et leur limite.
- Cherche à quoi servent les décorateurs.

*Prochain exercice : **09 · Gestion des erreurs**.*
