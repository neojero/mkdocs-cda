# TP2

## Exercice

Dans cet exercice, vous allez construire pas à pas un programme en Python pour gérer les informations des étudiants d'une classe en utilisant des **tuples**. L'objectif est de pratiquer la manipulation des **tuples** en tant que structures de données immuables et d'apprendre comment organiser des informations lorsque celles-ci ne sont pas censées être modifiées après leur création.

### Scénario

Vous êtes responsable de la gestion des informations des étudiants d'une classe. Chaque étudiant possède des informations immuables telles que son **nom**, son **prénom**, son **âge** et sa **note finale**.

Vous allez suivre chaque étape pour construire votre programme en utilisant des **tuples** pour chaque étudiant et un **dictionnaire** pour stocker tous les étudiants.

### Étapes de l'exercice

Traitez les huit étapes dans l'ordre : chacune réutilise la structure construite par la précédente. L'étape 6 est la plus instructive, car elle vous confronte à l'**immuabilité** : modifier une note impose de reconstruire le tuple entier.

> **1. Créer un tuple pour un étudiant**

- Créez un tuple pour un étudiant contenant les informations suivantes : nom, prénom, âge et note finale. Remplissez-le avec un exemple de votre choix.

> **2. Créer une liste d'étudiants sous forme de dictionnaire**

- Créez un dictionnaire vide appelé `classe` pour stocker les informations de plusieurs étudiants.
- Ajoutez le tuple de l’étudiant que vous avez créé dans la première étape en lui assignant un identifiant unique (comme "Etudiant1").

> **3. Ajouter plusieurs étudiants à la classe**

- Créez au moins deux autres tuples pour représenter d'autres étudiants avec les mêmes informations (nom, prénom, âge, note finale).
- Ajoutez-les au dictionnaire `classe` en utilisant des identifiants uniques (comme "Etudiant2", "Etudiant3", etc.).

> **4. Afficher les informations de tous les étudiants**

- Parcourez le dictionnaire `classe` pour afficher les informations de chaque étudiant. Utilisez une boucle `for` pour afficher chaque étudiant sous la forme :

```py
Etudiant1:
    Nom : [nom]
    Prénom : [prénom]
    Âge : [âge]
    Note finale : [note finale]
```

> **5. Rechercher un étudiant par nom**

- Demandez à l'utilisateur de saisir le nom d'un étudiant.
- Parcourez `classe` pour vérifier si un étudiant avec ce nom existe.
- Si l'étudiant est trouvé, affichez toutes ses informations. Sinon, affichez un message indiquant que l'étudiant n'a pas été trouvé.

> **6. Mettre à jour la note d'un étudiant**

- Demandez à l'utilisateur de saisir l'identifiant d'un étudiant (par exemple, "Etudiant1").
- Puis demandez-lui de saisir une nouvelle note.
- Mettez à jour la note finale en recréant le tuple correspondant pour l'étudiant dans le dictionnaire `classe`.

> **7. Supprimer un étudiant de la classe**

- Demandez à l'utilisateur de saisir l'identifiant d'un étudiant à supprimer (par exemple, "Etudiant2").
- Supprimez l'étudiant correspondant du dictionnaire `classe`.

> **8. Afficher les étudiants ayant une note supérieure à une valeur donnée**

- Demandez à l'utilisateur de saisir une note minimale.
- Parcourez `classe` et affichez les informations de tous les étudiants ayant une note finale supérieure ou égale à cette valeur.

!!! success "Félicitations"
    Cet exercice vous a permis d'explorer la manipulation des **tuples** et leur utilisation pour stocker des informations immuables. En créant et gérant une classe d'étudiants avec des tuples, vous avez appris à organiser et traiter des données sans modifier leur structure initiale.
