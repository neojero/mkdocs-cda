# Exercice - Enoncé

L'objectif de ce programme est de **lire un fichier texte** contenant des informations sur des utilisateurs, **traiter ces informations** et les **afficher de manière formatée**. Le programme est conçu pour gérer les erreurs courantes, comme l'absence du fichier ou un mauvais formatage des données dans le fichier.

**Ce que doit contenir le programme :**

1. **Une fonction pour lire le fichier** : Le programme lit un fichier texte contenant des informations utilisateur. Le fichier contient plusieurs lignes, chaque ligne ayant le format : `nom,age,ville`.

2. **Une fonction pour traiter les lignes** : Le programme doit analyser chaque ligne, en extraire les informations et les traiter.

3. **Une fonction pour afficher les informations** : Le programme doit afficher les informations extraites (nom, âge, ville) de manière lisible.

4. **Gestion des erreurs** :

   - Gérer les erreurs lorsque le fichier est absent (afficher un message approprié).
   - Gérer les erreurs lorsque certaines lignes sont mal formatées (afficher un message indiquant la ligne problématique).

5. **Une fonction principale** : C'est le point d'entrée du programme qui gère l'exécution des différentes étapes.

**Fonctionnement du programme :**

1. **Lecture du fichier texte** :

   - Le programme commence par lire un fichier texte contenant des informations d'utilisateurs.

   - Le fichier à lire s'appelle `utilisateurs.txt` et doit être placé dans le même répertoire que le programme.

   - Chaque ligne du fichier doit être formatée comme ceci : `nom,âge,ville`. Par exemple :

    ```sh
    Alice,30,Paris
    Bob,25,Lyon
    ```

2. **Gestion des erreurs lors de la lecture** :

   - Si le fichier n'existe pas, le programme affiche un message d'erreur : `Erreur : Le fichier 'utilisateurs.txt' n'a pas été trouvé.`
   - Si le fichier est trouvé, il lit toutes les lignes et les renvoie pour être traitées.

3. **Traitement des lignes** :

   - Le programme analyse chaque ligne lue à partir du fichier.
   - Il s'attend à ce que chaque ligne soit correctement formatée avec trois éléments séparés par des virgules : `nom, âge, ville`.
   - Si une ligne n'est pas correctement formatée, le programme affiche un message d'erreur spécifique à cette ligne : `Erreur de format : 'ligne' ne contient pas les informations attendues.`

4. **Affichage des informations** :
   - Pour chaque ligne correctement formatée, le programme affiche les informations de l'utilisateur de manière claire : `Nom: Alice, Âge: 30, Ville: Paris`

5. **Exécution du programme** :
   - Lorsque le programme est lancé, il exécute la fonction principale, qui lit le fichier, traite les lignes et affiche les résultats.