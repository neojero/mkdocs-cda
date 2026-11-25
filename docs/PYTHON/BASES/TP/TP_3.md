# TP3

## Exercice pratique : gestion de contacts

- Énoncé

Créez un programme de gestion de contacts avec les fonctionnalités suivantes :

1. **Créer** un dictionnaire de contacts (nom → infos)
2. **Ajouter** un nouveau contact avec email et téléphone
3. **Rechercher** un contact par nom
4. **Modifier** le téléphone d'un contact
5. **Supprimer** un contact
6. **Lister** tous les contacts

**Structure attendue** :

```py
contacts = {
    "John": {"email": "john.doe@foupoudav.net", "tel": "0612345678"},
    "Bob": {"email": "bob.lemaire@orange.fr", "tel": "0698765432"}
}
```

## Dépannage des erreurs courantes

Voici les trois erreurs que tout développeur Python rencontre avec les dictionnaires. Comprendre leur cause permet de les éviter systématiquement.

### KeyError : clé inexistante

C'est l'erreur la plus fréquente. Elle survient quand vous essayez d'accéder à une clé qui n'existe pas avec la syntaxe `dict[clé]`.

**Quand ça arrive** : typiquement avec des données externes (réponse API, fichier JSON) où certains champs peuvent être absents.

```py
d = {"nom": "John"}

# Erreur - la clé "age" n'existe pas
# print(d["age"])  # KeyError: 'age'

# Solution 1 : get() avec valeur par défaut
print(d.get("age"))           # None (pas d'erreur)
print(d.get("age", 0))        # 0 (valeur par défaut)

# Solution 2 : vérifier l'existence avant d'accéder
if "age" in d:
    print(d["age"])
else:
    print("Âge non renseigné")
```

**Règle** : utilisez `get()` par défaut, réservez `[]` aux cas où l'absence de clé est une erreur de logique que vous voulez détecter.

### TypeError : clé non hashable

Une clé doit être **hashable**, donc immuable. Utiliser une **liste** ou un **dictionnaire** comme clé déclenche une `TypeError` : remplacez-les par un **tuple**.

```py
# Les listes ne peuvent pas être des clés
# d = {[1, 2]: "valeur"}  # TypeError: unhashable type: 'list'

# Utilisez un tuple
d = {(1, 2): "valeur"}
```

### Modification pendant le parcours

Modifier la **taille** d'un dictionnaire pendant qu'on le parcourt lève une **`RuntimeError`**. La parade est simple : parcourez une **copie** des clés avec `list(d.keys())`.

```py
d = {"a": 1, "b": 2, "c": 3}

# RuntimeError possible
# for k in d:
#     del d[k]

# Parcourez une copie
for k in list(d.keys()):
    del d[k]
```

## Checklist

Section intitulée « Checklist »

Utilisez cette checklist pour valider votre maîtrise des dictionnaires. Cochez chaque point une fois que vous êtes capable de le faire **sans consulter la documentation**. Si un point vous bloque, revenez à la section correspondante du guide.

### Bases

Ces compétences sont indispensables pour tout travail avec les dictionnaires :

- [ ] Créer un dictionnaire avec `{}` ou `dict()`
- [ ] Accéder aux valeurs avec `[]` et `get()`
- [ ] Vérifier l'existence d'une clé avec `in`
- [ ] Ajouter et modifier des éléments

### Opérations

Ces opérations reviennent constamment dans le code du quotidien :

- [ ] Supprimer avec `pop()`, `del`, `clear()`
- [ ] Parcourir avec `keys()`, `values()`, `items()`
- [ ] Fusionner avec `update()` ou `|`

### Avancé

Ces techniques vous permettent d'écrire du code plus élégant et de gérer des données complexes :

- [ ] Utiliser les compréhensions de dictionnaire
- [ ] Gérer les structures imbriquées
- [ ] Accès sécurisé aux données imbriquées