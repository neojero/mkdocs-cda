---
level: Python_bases/BASES+
---

# Correction Exercice sur les fichiers

## Étape 1 : Lecture simple d'un fichier sans fonction

Nous commençons par écrire un programme très simple qui lit un fichier nommé utilisateurs.txt et affiche son contenu.

Voici un fichier exemple utilisateurs.txt :

```sh
Alice,30,Paris
Bob,25,Lyon
Claire,28,Marseille
```

Commençons par écrire un programme qui ouvre puis lit le fichier, affiche chaque ligne dans une boucle et finit par fermer le fichier :

### Lecture du fichier utilisateurs.txt

```py linenums="1"
fichier = open('utilisateurs.txt', 'r')
lignes = fichier.readlines()
```

### Afficher chaque utilisateur

```py linenums="1"
for ligne in lignes:
    print(ligne.strip())  # .strip() pour enlever les espaces et retours à la ligne

fichier.close()
```

!!! note "Explication"
    - open() : Ouvre le fichier en mode lecture ('r').
    - readlines() : Lit toutes les lignes du fichier et les stocke dans une liste.
    - strip() : Supprime les espaces inutiles et les sauts de ligne à la fin de chaque ligne.

!!! note "Sortie attendue"
    ```sh
    Alice,30,Paris
    Bob,25,Lyon
    Claire,28,Marseille
    ```

## Étape 2 : Ajout de la gestion des exceptions

Nous allons maintenant gérer les erreurs courantes qui peuvent survenir lors de la lecture du fichier, comme un fichier qui n'existe pas. Si le fichier utilisateurs.txt n'est pas trouvé, une erreur FileNotFoundError est levée.

### Gestion des erreurs lors de la lecture du fichier

```py linenums="1"
try:
    fichier = open('utilisateurs.txt', 'r')
    lignes = fichier.readlines()

    # Afficher chaque utilisateur
    for ligne in lignes:
        print(ligne.strip())

    fichier.close()

except FileNotFoundError:
    print("Erreur : Le fichier 'utilisateurs.txt' n'a pas été trouvé.")
```

!!! note "Explication"
    - Bloc try : Le code susceptible de lever une exception est placé dans ce bloc.
    - FileNotFoundError : Si le fichier n'existe pas, cette exception est levée et le programme affiche un message d'erreur au lieu de planter.

    - Cas de fichier manquant, si le fichier utilisateurs.txt n'existe pas, le programme affiche :
        - Erreur : Le fichier 'utilisateurs.txt' n'a pas été trouvé.

## Étape 3 : Ajouter une vérification du format des lignes

Maintenant, nous allons ajouter une gestion des erreurs au cas où une ligne dans le fichier serait mal formatée. Par exemple, si une ligne ne contient pas trois éléments (nom, âge, ville), nous afficherons un message d’erreur spécifique pour cette ligne.

### Gestion des erreurs lors de la lecture du fichier et du format des lignes

```py linenums="1"
try:
    fichier = open('utilisateurs.txt', 'r')
    lignes = fichier.readlines()

    # Traitement de chaque ligne utilisateur
    for ligne in lignes:
        try:
            nom, age, ville = ligne.strip().split(',')
            print(f"Nom: {nom}, Âge: {age}, Ville: {ville}")
        except ValueError:
            print(f"Erreur de format : '{ligne.strip()}' ne contient pas les informations attendues.")

    fichier.close()

except FileNotFoundError:
    print("Erreur : Le fichier 'utilisateurs.txt' n'a pas été trouvé.")
```

!!! note "Explication"
    - Bloc try dans un try : Le premier bloc try gère les erreurs liées à l'ouverture du fichier, tandis que le second gère les erreurs liées au format des lignes.
    - ValueError : Si une ligne ne peut pas être divisée en trois éléments par split(','), une exception ValueError est levée.

## Étape 4 : Refactorisation avec des fonctions

Maintenant que notre code fonctionne correctement, nous allons l'organiser en fonctions pour le rendre plus lisible, modulaire et maintenable. Cela nous permet aussi de réutiliser des parties de code et de séparer les responsabilités dans notre programme.

```py linenums="1"
#!/usr/bin/env python3
# Auteur : John Doe
# Date : 24-11-2026
# Description : Ce programme lit un fichier texte contenant des informations
#               sur des utilisateurs, les traite et les affiche. Il gère les erreurs
#               liées à l'absence du fichier et aux lignes mal formatées.

# Fonction pour lire le fichier
def lire_fichier(nom_fichier):
    try:
        with open(nom_fichier, 'r') as fichier:
            return fichier.readlines()  # Lire toutes les lignes du fichier
    except FileNotFoundError:
        print(f"Erreur : Le fichier '{nom_fichier}' n'a pas été trouvé.")
        return None

# Fonction pour traiter les lignes du fichier
def traiter_lignes(lignes):
    for ligne in lignes:
        try:
            nom, age, ville = ligne.strip().split(',')
            afficher_utilisateur(nom, age, ville)
        except ValueError:
            print(f"Erreur de format : '{ligne.strip()}' ne contient pas les informations attendues.")

# Fonction pour afficher les informations d'un utilisateur
def afficher_utilisateur(nom, age, ville):
    print(f"Nom: {nom}, Âge: {age}, Ville: {ville}")

# Fonction principale pour exécuter le programme
def programme_principal():
    nom_fichier = 'utilisateurs.txt'
    lignes = lire_fichier(nom_fichier)

    if lignes:
        traiter_lignes(lignes)

# Exécution du programme
if __name__ == '__main__':
    programme_principal()
```

!!! note "Explication"
    - lire_fichier() : Ouvre le fichier et retourne les lignes. Si le fichier est manquant, un message d'erreur est affiché.
    - traiter_lignes() : Traite chaque ligne en la découpant et en vérifiant si elle respecte le bon format (nom, âge, ville).
    - afficher_utilisateur() : Affiche les informations d’un utilisateur sous forme formatée.
    - programme_principal() : Fonction principale qui orchestre la lecture et le traitement des données.
