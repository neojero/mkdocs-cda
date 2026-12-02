# Lire et écrire un fichier en Python (open, with, modes)

---

La **gestion des fichiers** est une compétence essentielle en Python. Elle permet de lire, écrire et manipuler des données stockées sur le disque : fichiers texte, **CSV**, **JSON** ou binaires. Ce guide, pour développeurs débutants et intermédiaires, couvre l'ouverture avec `open()`, la méthode moderne `with`, les **modes** d'accès, la gestion des **exceptions** et les bonnes pratiques (encodage, `pathlib`).

## Ce que vous allez apprendre

!!! question "Comment ?"
    - **Ouvrir et fermer** un fichier proprement avec `open()` et le bloc `with`
    - **Lire** un fichier en entier, ligne par ligne ou dans une liste
    - **Écrire et ajouter** du contenu avec les modes `w` et `a`
    - **Choisir le bon mode** d'ouverture (`r`, `w`, `a`, `+`, `b`)
    - **Manipuler CSV et JSON** avec les modules dédiés
    - **Gérer les exceptions** (`FileNotFoundError`, `PermissionError`) et l'encodage UTF-8

## Pourquoi gérer les fichiers en Python

Les fichiers sont un moyen courant de stocker et d'échanger des données. En **Python**, la **gestion des fichiers** permet de :

- **Lire** des données depuis des fichiers pour les traiter ou les analyser.
- **Écrire** des données dans des fichiers pour les sauvegarder ou les partager.
- **Manipuler** différents types de fichiers, tels que les fichiers texte, CSV, JSON, etc.
- **Automatiser** des tâches liées au traitement de données, comme la génération de rapports ou la transformation de données.

Comprendre comment **interagir avec les fichiers** permet de développer des **applications** plus complètes, capables de **persister** leurs données.

## Ouvrir et fermer des fichiers

Pour travailler avec un fichier en **Python**, il faut d'abord l'**ouvrir** en utilisant la fonction intégrée `open()`. Cette fonction retourne un **objet fichier** qui peut être utilisé pour lire ou écrire dans le fichier. Une fois les opérations terminées, il est important de **fermer** le fichier en appelant la méthode `close()` pour **libérer les ressources**.

=== "Syntaxe de base"
    ```py linenums="1"
    fichier = open('chemin/vers/fichier.txt', mode)
    # Opérations sur le fichier
    fichier.close()
    ```

!!! info "Information"
    Le paramètre `mode` spécifie le mode d'ouverture du fichier, comme lecture ou écriture.

=== "En lecture"
    ```py linenums="1"
    fichier = open('donnees.txt', 'r')
    # Lecture du fichier
    fichier.close()
    ```

=== "En écriture"
    ```py linenums="1"
    fichier = open('resultats.txt', 'w')
    # Écriture dans le fichier
    fichier.close()
    ```

!!! warning "Attention"
    Il est essentiel de fermer le fichier après utilisation pour éviter les **fuites de ressources** et les problèmes de **corruption de données**.

## Lire des fichiers

Une fois le fchier ouvert en **mode lecture**, plusieurs méthodes permettent de lire son contenu : `read()`, `readline()`, `readlines()` ou l'**itération** directe.

=== "Lire tout le contenu"
    La méthode `read()` lit **tout le contenu** du fichier et le retourne sous forme de **chaîne de caractères**.
    ```py linenums="1" title="Exemple"
    fichier = open('donnees.txt', 'r')
    contenu = fichier.read()
    print(contenu)
    fichier.close()
    ```

=== "Lire ligne par ligne"
    La méthode `readline()` lit une **seule ligne** à la fois, pratique pour un traitement **incrémental**.
    ```py linenums="1" title="Exemple"
    fichier = open('donnees.txt', 'r')
    ligne = fichier.readline()
    while ligne:
        print(ligne.strip())
        ligne = fichier.readline()
    fichier.close()
    ```

=== "Lire toutes les lignes"
    La méthode `readlines()` retourne une **liste** contenant **toutes les lignes** du fichier, chargée entièrement en **mémoire**.
    ```py linenums="1" title="Exemple"
    fichier = open('donnees.txt', 'r')
    lignes = fichier.readlines()
    for ligne in lignes:
        print(ligne.strip())
    fichier.close()
    ```

=== "Itérer sur le fichier"
    Il est également possible d'itérer directement sur l'objet fichier.
    ```py linenums="1" title="Exemple"
    fichier = open('donnees.txt', 'r')
    for ligne in fichier:
        print(ligne.strip())
    fichier.close()
    ```

    Cette méthode est **efficace** pour les **fichiers volumineux** car elle lit une ligne à la fois, sans tout charger en **mémoire**.

## Écrire dans des fichiers

Pour écrire dans un fichier, il faut l'ouvrir en **mode écriture** (`'w'`), **ajout** (`'a'`) ou **lecture-écriture** (`'r+'`).

=== "Écrire du texte"
    La méthode `write()` permet d'écrire une **chaîne de caractères** dans le fichier, sans **saut de ligne** automatique.
    ```py linenums="1" title="Exemple"
    fichier = open('resultats.txt', 'w')
    fichier.write('Ceci est un test.\n')
    fichier.write('Écriture dans un fichier en Python.\n')
    fichier.close()
    ```

=== "Écrire plusieurs lignes"
    Il est possible d'écrire une **liste de lignes** en une fois avec la méthode `writelines()`.
    ```py linenums="1" title="Exemple"
    lignes = ['Ligne 1\n', 'Ligne 2\n', 'Ligne 3\n']
    fichier = open('resultats.txt', 'w')
    fichier.writelines(lignes)
    fichier.close()
    ```

=== "Ajouter du contenu à un fichier existant"
    En ouvrant le fichier en **mode ajout** (`'a'`), le nouveau contenu est ajouté à la **fin du fichier** sans **effacer le contenu existant**.
    ```py linenums="1" title="Exemple"
    fichier = open('resultats.txt', 'a')
    fichier.write('Nouvelle ligne ajoutée.\n')
    fichier.close()
    ```

## Modes d'ouverture des fichiers

Le paramètre `mode` de la fonction `open()` détermine comment le fichier est ouvert : **lecture**, **écriture**, **ajout** ou **binaire**.

- `'r'` : Lecture seule. Le fichier doit exister.
- `'w'` : Écriture seule. Crée un nouveau fichier ou écrase le fichier existant.
- `'a'` : Ajout. Écrit à la fin du fichier s'il existe, sinon le crée.
- `'r+'` : Lecture et écriture. Le fichier doit exister.
- `'w+'` : Lecture et écriture. Crée un nouveau fichier ou écrase le fichier existant.
- `'a+'` : Lecture et ajout. Lit et ajoute à la fin du fichier.

On peut ajouter `'b'` pour le **mode binaire** (par exemple, `'rb'` pour lire une **image** ou tout **fichier non texte**).

```py linenums="1" title="Exemple"
fichier = open('image.png', 'rb')
contenu = fichier.read()
fichier.close()
```

## Utiliser le bloc 'with'

L'utilisation du mot-clé `with` permet de gérer automatiquement l'ouverture et la **fermeture du fichier**, même en cas d'**exception**. Cela rend le code plus **sûr** et plus **lisible**.

```py linenums="1" title="Syntaxe"
with open('chemin/vers/fichier.txt', mode) as fichier:
    ...  # Opérations sur le fichier
```

Le fichier est automatiquement fermé à la fin du bloc `with`.

```py linenums="1" title="Exemple"
with open('donnees.txt', 'r') as fichier:
    for ligne in fichier:
        print(ligne.strip())
```

## Travailler avec différents formats de fichiers

### Fichiers CSV

Les fichiers **CSV** (Comma-Separated Values) sont couramment utilisés pour stocker des **données tabulaires**, comme un export de **tableur**.

=== "Lecture d'un fichier CSV"

    ```py linenums="1" title="Exemple"
    import csv

    with open('donnees.csv', 'r') as fichier_csv:
        lecteur = csv.reader(fichier_csv)
        for ligne in lecteur:
            print(ligne)
    ```

=== "Écriture dans un fichier CSV"

    ```py linenums="1" title="Exemple"
    import csv

    donnees = [['Nom', 'Age'], ['Alice', '30'], ['Bob', '25']]

    with open('resultats.csv', 'w', newline='') as fichier_csv:
        ecrivain = csv.writer(fichier_csv)
        ecrivain.writerows(donnees)
    ```

### Fichiers JSON

Les fichiers **JSON** (JavaScript Object Notation) sont utilisés pour stocker des **données structurées** de manière **hiérarchique**, idéales pour les échanges d'API.

=== "Lecture d'un fichier JSON"
    ```py linenums="1" title="Exemple"
    import json

    with open('donnees.json', 'r') as fichier_json:
        donnees = json.load(fichier_json)
        print(donnees)
    ```

=== "Écriture dans un fichier JSON"
    ```py linenums="1" title="Exemple"
    import json

    donnees = {'nom': 'Alice', 'age': 30, 'ville': 'Paris'}

    with open('resultats.json', 'w') as fichier_json:
        json.dump(donnees, fichier_json)
    ```

## Les exceptions liées aux fichiers

Lors de la **gestion des fichiers**, plusieurs **exceptions** peuvent survenir, comme `FileNotFoundError`, `PermissionError` ou `IOError`. Il est important de gérer ces exceptions pour rendre le programme plus **robuste** et éviter un **plantage**.

```py linenums="1" title="Exemple de gestion d'exception"
try:
    with open('inexistant.txt', 'r') as fichier:
        contenu = fichier.read()
except FileNotFoundError:
    print("Erreur : le fichier n'a pas été trouvé.")
except PermissionError:
    print("Erreur : permissions insuffisantes pour ouvrir le fichier.")
except Exception as e:
    print(f"Erreur inattendue : {e}")
```

## Bonnes pratiques pour la gestion des fichiers

- **Utiliser le bloc `with`** pour assurer la fermeture automatique des fichiers.
- **Gérer les exceptions** pour informer l'utilisateur en cas d'erreur.
- **Spécifier le bon encodage** lors de l'ouverture des fichiers texte (par défaut `'utf-8'`).

```py linenums="1" title="Exemple avec encodage"
with open('donnees.txt', 'r', encoding='utf-8') as fichier:
    contenu = fichier.read()
```

!!! note "Note"
    **Éviter d'utiliser des chemins de fichiers en dur**. Utiliser le module `os` ou `pathlib` pour construire des chemins indépendants du système d'exploitation.

    ```py linenums="1" title="Exemple avec pathlib"
    from pathlib import Path

    chemin = Path('dossier') / 'fichier.txt'
    with open(chemin, 'r') as fichier:
        contenu = fichier.read()
    ```

!!! warning "Attention"
    **Ne pas oublier de fermer les fichiers** si le bloc `with` n'est pas utilisé.

## À retenir

!!! example "A retenir"
    - **`with open(chemin, mode, encoding='utf-8') as f:`** est la façon moderne d'ouvrir un fichier : il se ferme tout seul.
    - **Modes** : `'r'` lecture, `'w'` écriture (écrase), `'a'` ajout, `'b'` binaire, `'+'` lecture-écriture.
    - **Lire** : `read()` tout le contenu, `readlines()` une liste de lignes, ou **itérer** sur le fichier (le plus économe en mémoire).
    - **Toujours préciser `encoding='utf-8'`** pour éviter les `UnicodeDecodeError` selon la plateforme.
    - **CSV et JSON** ont leurs modules dédiés (`csv`, `json`) plutôt qu'un parsing manuel.
    - **Gérer les exceptions** `FileNotFoundError` et `PermissionError`, et construire les chemins avec **`pathlib`**.
