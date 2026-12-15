# Les grands principes de l'algorithmie et de la programmation

---

## Les fondations

### Qu'est-ce qu'un algorithme ?

Une **suite finie et ordonnée d'instructions** non ambiguës qui résout un problème. Exemple du quotidien : une recette de cuisine.

Un bon algorithme est :

- **Correct** : il donne le bon résultat.
- **Fini** : il se termine toujours.
- **Précis** : chaque étape est sans ambiguïté.
- **Efficace** : il n'utilise pas plus de temps/mémoire que nécessaire.

### Les briques de base (communes à tous les langages)

| Brique | Rôle | Exemple (pseudo-code) |
| ------ | ---- | --------------------- |
| **Variable** | Stocker une donnée | `age ← 25` |
| **Type de données** | Nature de la donnée (entier, texte, booléen…) | `nom : texte` |
| **Opérateurs** | Calculer, comparer, combiner | `+`, `==`, `ET`, `OU` |
| **Condition** | Choisir un chemin | `SI age ≥ 18 ALORS …` |
| **Boucle** | Répéter | `POUR i DE 1 À 10 …` |
| **Fonction** | Regrouper et réutiliser une logique | `calculerTotal(prix, quantite)` |

### Les 3 structures de contrôle

Tout programme se construit avec :

1. **La séquence** : instructions exécutées l'une après l'autre.
2. **La sélection** : `si / sinon` (choix).
3. **L'itération** : `pour / tant que` (répétition).

### Méthode pour résoudre un problème

1. **Comprendre** l'énoncé (entrées, sorties, contraintes).
2. **Décomposer** en sous-problèmes plus simples.
3. **Écrire** l'algorithme en pseudo-code.
4. **Tester** à la main sur des exemples (cas normaux, cas limites).
5. **Coder**, puis **vérifier**.

**Bonne pratique :** ne jamais coder avant d'avoir compris et esquissé la solution sur papier.

## Structurer et mesurer

### Les structures de données

Choisir la bonne structure simplifie souvent l'algorithme.

| Structure | Idée | Usage typique |
| --------- | ---- | ------------- |
| **Tableau / liste** | Éléments ordonnés, accès par position | Suites de valeurs |
| **Dictionnaire (table de hachage)** | Association clé → valeur | Recherche rapide par clé |
| **Pile (stack)** | Dernier entré, premier sorti | Annuler une action |
| **File (queue)** | Premier entré, premier sorti | File d'attente |
| **Ensemble (set)** | Éléments uniques | Éliminer les doublons |
| **Arbre / graphe** | Relations hiérarchiques / réseau | Arborescences, cartes, réseaux |

### Les grandes familles d'algorithmes

- **Recherche** : séquentielle, dichotomique (sur données triées).
- **Tri** : tri par insertion, fusion, rapide…
- **Récursivité** : une fonction qui s'appelle elle-même (toujours avec un **cas d'arrêt**).
- **Diviser pour régner** : découper le problème, résoudre, recombiner.
- **Algorithmes gloutons** : choisir le meilleur choix local à chaque étape.
- **Programmation dynamique** : mémoriser les sous-résultats pour ne pas les recalculer.
- **Parcours de graphes** : en largeur (BFS), en profondeur (DFS).

### La complexité (mesurer l'efficacité)

On évalue comment le temps (ou la mémoire) **croît avec la taille des données** `n`, via la notation **O (grand O)**.

| Complexité | Nom | Exemple |
| ---------- | --- | ------- |
| O(1) | Constante | Accès à un élément d'un tableau |
| O(log n) | Logarithmique | Recherche dichotomique |
| O(n) | Linéaire | Parcourir une liste |
| O(n log n) | Quasi-linéaire | Tris efficaces (fusion) |
| O(n²) | Quadratique | Deux boucles imbriquées |
| O(2ⁿ) | Exponentielle | Énumérer tous les sous-ensembles |

**À retenir :** pour de petites données, tout va vite. Pour de grandes données, la complexité fait toute la différence.

## Programmer proprement

### Principes de conception

- **DRY** (*Don't Repeat Yourself*) : ne duplique pas la logique.
- **KISS** (*Keep It Simple, Stupid*) : la solution la plus simple qui fonctionne.
- **YAGNI** (*You Aren't Gonna Need It*) : ne code pas ce dont tu n'as pas besoin maintenant.
- **Séparation des responsabilités** : une fonction = une tâche claire.
- **Abstraction et modularité** : cacher les détails, assembler des modules indépendants.
- **Encapsulation** : protéger les données internes d'un objet ou module.

### Les paradigmes de programmation

- **Impératif / procédural** : suite d'instructions et de procédures.
- **Orienté objet (POO)** : objets = données + comportements (classes, héritage, polymorphisme).
- **Fonctionnel** : fonctions pures, pas d'effets de bord, données immuables.
- **Déclaratif** : on décrit *quoi* obtenir, pas *comment* (ex. SQL).

Beaucoup de langages modernes (Python, JavaScript…) en mélangent plusieurs.

### Qualité du code : bonnes pratiques

- **Nommer clairement** variables et fonctions (`prixTotal`, pas `x`).
- **Fonctions courtes** et ciblées.
- **Commenter le pourquoi**, pas le comment (le code doit se lire seul).
- **Gérer les erreurs** et les cas limites (liste vide, valeur nulle, division par zéro).
- **Tester** : tests unitaires pour vérifier chaque brique.
- **Versionner** avec Git : historique, retour arrière, collaboration.
- **Relire et refactoriser** : améliorer le code sans changer son comportement.
- **Déboguer méthodiquement** : reproduire, isoler, comprendre, corriger.

### Les bons réflexes d'état d'esprit

1. *Make it work* → *make it right* → *make it fast* (dans cet ordre).
2. **Ne pas optimiser trop tôt** : mesurer avant d'optimiser.
3. **Apprendre en pratiquant** : petits exercices réguliers plutôt que longues sessions rares.
4. **Lire du code** des autres autant que d'en écrire.

## Sécurité

![failles et attaques](../asset/1796344105370.gif)

## Feuille de route de progression suggérée

| Étape | Objectif | Activité conseillée |
| ----- | -------- | ------------------- |
| 1 | Maîtriser variables, conditions, boucles | Petits exercices en pseudo-code |
| 2 | Maîtriser les fonctions et tableaux | Recherche du max, tri simple |
| 3 | Structures de données et récursivité | Piles, files, factorielle, Fibonacci |
| 4 | Complexité et algorithmes classiques | Comparer deux tris, dichotomie |
| 5 | Conception et qualité | Petit projet complet avec tests et Git |

## Glossaire express

- **Pseudo-code** : langage informel pour décrire un algorithme, indépendant d'un langage.
- **Cas limite** : situation extrême (vide, zéro, très grand) qui révèle les bugs.
- **Effet de bord** : modification de quelque chose en dehors de la fonction.
- **Refactorisation** : réorganiser le code pour le rendre plus clair sans changer son résultat.
- **Immuable** : qui ne peut plus être modifié après création.
