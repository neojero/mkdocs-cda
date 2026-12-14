# TP final : Liste de courses (CRUD)

> **Niveau** : intermédiaire · **Durée estimée** : 3 à 4 heures (en plusieurs séances) · **Prérequis** : exercices 1 à 13

---

## 1. Objectifs

Réunir **tous les thèmes** dans un seul programme cohérent :

| Thème | Utilisation dans le TP |
|-------|------------------------|
| Installation / venv / structure | Projet `liste_courses` propre, avec `requirements.txt` |
| Typage | Annotations sur toutes les fonctions |
| Input / affichage | Menu interactif et tableau lisible |
| Strings / regex | Nettoyage et validation des noms et des dates saisies |
| Contrôle | Boucle de menu, choix, filtres |
| Structures de données | Liste de dictionnaires |
| Fonctions | Une fonction par action, une responsabilité chacune |
| Erreurs | Saisies invalides, fichier absent ou corrompu |
| Modules / imports | Code découpé en plusieurs fichiers |
| Dates | Date d'ajout, date limite d'achat |
| Fichiers JSON | Sauvegarde entre deux exécutions |
| Tests | Tests `pytest` sur la logique |

---

## 2. Cahier des charges

### Fonctionnalités

Un menu en boucle :

```text
===== LISTE DE COURSES =====
1. Afficher la liste
2. Ajouter un article
3. Modifier un article
4. Supprimer un article
5. Rechercher un article
6. Marquer comme acheté
0. Quitter
```

### Modèle de données

Chaque article est un dictionnaire :

| Champ | Type | Règle |
|-------|------|-------|
| `id` | `int` | unique, généré automatiquement, jamais réutilisé |
| `nom` | `str` | 2 à 40 caractères, nettoyé, 1re lettre en majuscule |
| `quantite` | `int` | entier ≥ 1 |
| `prix_estime` | `float` | ≥ 0, facultatif (0 par défaut) |
| `date_ajout` | `date` | date du jour automatique |
| `date_limite` | `date` ou `None` | facultative, format `JJ/MM/AAAA`, pas dans le passé |
| `achete` | `bool` | `False` par défaut |

### Règles métier

- **Create** : refuse un nom déjà présent (insensible à la casse) ; propose d'augmenter la quantité à la place.
- **Read** : tableau aligné avec totaux ; option de tri (nom, date limite) ; mise en évidence des articles dont la date limite est dépassée ou proche (< 3 jours).
- **Update** : choisir un article par son `id`, modifier un champ ; Entrée vide = conserver la valeur actuelle.
- **Delete** : demander une **confirmation** (`o/n`).
- **Recherche** : par morceau de nom (insensible à la casse), avec une regex ou `in`.
- **Persistance** : sauvegarde automatique dans `data/courses.json` après chaque modification ; chargement au démarrage.
- **Robustesse** : le programme **ne doit jamais planter**, quelle que soit la saisie (lettres, vide, négatif, date invalide, fichier absent, JSON corrompu).

---

## 3. Structure imposée

```text
liste_courses/
├── .venv/                 (non versionné)
├── data/
│   └── courses.json       (créé par le programme)
├── src/
│   ├── main.py            # point d'entrée et boucle du menu
│   ├── modele.py          # fonctions CRUD pures (aucun input/print)
│   ├── stockage.py        # charger() / sauvegarder() en JSON
│   ├── saisie.py          # saisies sécurisées + validations (regex, dates)
│   └── affichage.py       # tableaux et messages
├── tests/
│   └── test_modele.py     # tests pytest
├── requirements.txt
├── .gitignore
└── README.md
```

> **Principe clé** : `modele.py` ne contient **aucun** `input()` ni `print()`. Il manipule des données et retourne des résultats, ce qui le rend testable. Les entrées/sorties vivent dans `saisie.py` et `affichage.py`.

---

## 4. Plan de travail conseillé (par étapes)

| Étape | Travail | Vérification |
|-------|---------|--------------|
| 1 | Crée l'arborescence, le venv, le README | Le projet se lance |
| 2 | `modele.py` : ajouter / lister / modifier / supprimer **en mémoire** | Tests `pytest` verts |
| 3 | `affichage.py` : tableau et messages | Rendu lisible |
| 4 | `saisie.py` : saisies entières, textes, dates, confirmation | Aucune saisie ne plante |
| 5 | `main.py` : menu qui relie le tout | Le CRUD fonctionne en mémoire |
| 6 | `stockage.py` : sauvegarde / chargement JSON | Les données persistent entre deux lancements |
| 7 | Recherche, tri, alertes de date limite | Cas limites testés |
| 8 | Nettoyage, docstrings, annotations, README final | Critères ci-dessous |

Travaille **une étape à la fois** et ne passe à la suivante que lorsque la précédente est validée.

---

## 5. Pistes (à ouvrir seulement si tu bloques)

- Génère l'`id` avec `max(id existants, default=0) + 1`, ou conserve un compteur dans le fichier JSON.
- Dates en JSON : `isoformat()` à l'écriture, `date.fromisoformat()` à la lecture (`None` reste `None`).
- Pour la validation d'un nom : `re.fullmatch(r"[A-Za-zÀ-ÿ' \-]{2,40}", nom)`.
- Une fonction du modèle qui échoue doit **lever une exception** (`ValueError` ou une exception personnalisée) ; la couche menu l'attrape et affiche un message.
- Évite les variables globales : passe la liste d'articles en paramètre.
- Pour tester l'affichage sans saisie, appelle les fonctions avec des données factices.

---

## 6. Bonnes pratiques attendues

1. Annotations de type et docstrings sur **toutes** les fonctions.
2. Une fonction = une responsabilité.
3. Aucune duplication : factorise les saisies.
4. Messages d'erreur clairs, jamais de traceback visible pour l'utilisateur.
5. Constantes en haut de fichier (`CHEMIN_DONNEES`, `LONGUEUR_NOM_MAX`...).
6. `if __name__ == "__main__":` dans `main.py`.
7. Respecte PEP 8 (`snake_case`, 4 espaces, lignes raisonnables).
8. Commits ou sauvegardes régulières à chaque étape.

---

## 7. Grille d'auto-évaluation

| Critère | Points |
|---------|--------|
| Structure du projet, venv, `requirements.txt`, README | /2 |
| CRUD complet et conforme aux règles métier | /5 |
| Validation des saisies (regex, dates, nombres) | /3 |
| Gestion des erreurs : aucun plantage | /3 |
| Persistance JSON (dont dates) | /3 |
| Qualité du code : fonctions, annotations, docstrings, modules | /2 |
| Tests `pytest` (au moins 8 tests pertinents) | /2 |
| **Total** | **/20** |

---

## 8. Scénario de test manuel

1. Lance sans fichier `courses.json` : le programme démarre avec une liste vide.
2. Ajoute « lait », quantité 2, sans date limite.
3. Ajoute « LAIT » : doublon refusé.
4. Saisis `abc` puis `-3` pour une quantité : redemandé sans plantage.
5. Ajoute un article avec la date limite `31/02/2026` : refus ; puis une date passée : refus ; puis une date valide.
6. Modifie la quantité en laissant les autres champs vides.
7. Supprime un article en répondant `n` puis `o`.
8. Quitte, relance : les données sont toujours là, avec les bonnes dates.
9. Corromps volontairement le JSON : le programme signale le problème sans planter.

---

## 9. Pour aller plus loin

- Catégories d'articles (fruits, produits laitiers...) avec filtre.
- Export de la liste en `.txt` ou `.csv`.
- Remplacer les dictionnaires par une `dataclass`.
- Interface en ligne de commande avec `argparse`.
- Remplacer le JSON par `sqlite3`.

---

*Félicitations : ce TP valide l'ensemble du parcours. Quand tu as terminé (ou si tu bloques), montre-moi ton code et je ferai une revue détaillée.*
