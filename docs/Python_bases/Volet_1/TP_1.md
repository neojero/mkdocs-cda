# TP1

## Gestion d'une Liste de Courses

Cet exercice réunit toutes les notions précédentes dans un seul programme : création, `append`, `remove`, `index`, parcours avec `enumerate()` et découpage en **fonctions**.

Écrivez votre version avant de lire la solution, l'intérêt de l'exercice tient à cette tentative.

### Énoncé

Cet exercice vous guide pas à pas dans la création d’un programme Python qui permet de gérer une **liste de courses**. Vous allez apprendre à utiliser les opérations de base sur les listes, les boucles, les conditions et les fonctions pour créer une petite application en ligne de commande.

!!! success "**Objectif**"
    Créer un programme Python interactif permettant d’ajouter, de supprimer, de modifier et de visualiser les articles d'une liste de courses.

#### Étape 1 : Initialiser la Liste

Le programme doit pouvoir démarrer à vide ou avec plusieurs articles saisis d'un coup, séparés par des virgules.

1. Créez une liste vide nommée `liste_courses` pour stocker les articles.
2. Demandez à l’utilisateur s’il souhaite commencer avec une liste d’articles. S’il répond "oui", invitez-le à entrer des articles séparés par des virgules. Utilisez la méthode appropriée pour ajouter ces articles à `liste_courses`.
3. Affichez la liste initiale des articles, qu’ils aient été ajoutés ou non.

#### Étape 2 : Ajouter un Article

L'ajout se fait toujours à la fin de la liste, et l'utilisateur doit voir le résultat sans avoir à redemander l'affichage.

1. Demandez à l’utilisateur de saisir un article à ajouter à la liste.
2. Ajoutez cet article à la liste `liste_courses`.
3. Affichez un message confirmant que l’article a bien été ajouté et montrez la liste mise à jour.

#### Étape 3 : Supprimer un Article

Un article demandé mais absent de la liste est un cas normal d'utilisation, pas une erreur qui doit interrompre le programme.

1. Demandez à l’utilisateur quel article il souhaite retirer de la liste.
2. Vérifiez que cet article est bien présent dans `liste_courses`. Si c’est le cas, supprimez-le. Sinon, affichez un message indiquant que l'article n’est pas dans la liste.
3. Affichez la liste mise à jour après chaque suppression.

#### Étape 4 : Modifier un Article

Modifier signifie remplacer une valeur à la position qu'elle occupe déjà : l'ordre de la liste ne doit pas changer.

1. Demandez à l’utilisateur quel article il souhaite modifier.
2. Vérifiez que cet article est bien présent dans `liste_courses`. S’il est présent, demandez à l’utilisateur de saisir la nouvelle valeur pour cet article et mettez la liste à jour.
3. Affichez la liste actualisée après chaque modification.

#### Étape 5 : Afficher la Liste

L'affichage s'adresse à un humain : la numérotation commence donc à 1, alors que les index Python commencent à 0.

1. Ajoutez une option pour permettre à l’utilisateur d’afficher la liste complète de ses courses.
2. Formatez l’affichage pour que chaque article soit précédé de son numéro (ex. "1. Pain", "2. Lait", etc.).

#### Étape 6 : Le menu

Le menu transforme les actions précédentes en programme utilisable : il se réaffiche après chaque opération et ne s'arrête que sur demande explicite.

> **6.1 Ajoutez un menu principal qui affiche les options suivantes :**

- `1 : Afficher la liste des courses`
- `2 : Ajouter un article`
- `3 : Supprimer un article`
- `4 : Modifier un article`
- `5 : Quitter`

> **6.2 Faites en sorte que le programme répète ce menu après chaque action, jusqu’à ce que l’utilisateur choisisse de quitter.**

#### Étape 7 : Gérer les Erreurs d’Entrée

Tout ce qui vient de `input()` est imprévisible. Un article inconnu ou un choix de menu invalide doit produire un message, jamais l'arrêt brutal du programme.

> **7.1 Assurez-vous que votre programme peut gérer les erreurs d’entrée courantes :**

- Si l’utilisateur essaie de supprimer ou de modifier un article qui n’est pas dans la liste, affichez un message d’erreur.
- Si l’utilisateur entre une option de menu invalide, affichez un message d'erreur et affichez de nouveau le menu.

#### Étape 8 [bonus] : Rendre le Code Plus Lisible avec des Fonctions

> **8.1 Regrouper chaque action dans une fonction rend le menu lisible et permet de corriger une opération sans toucher au reste du programme.**

1. Créez des fonctions pour chaque action (par exemple : `afficher_liste()`, `ajouter_article()`, `supprimer_article()`, etc.).
2. Modifiez votre programme pour qu’il utilise ces fonctions, ce qui le rendra plus lisible et organisé.

!!! success "Félicittions"
    Cet exercice vous a permis d'explorer les différentes scructures de Python, ainsi que la structures de données : les listes.