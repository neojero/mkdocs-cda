---
title: "JSON en Python : lire, écrire et manipuler (json.dump, load)"
description: "Manipulez le JSON en Python avec le module json : lire et écrire un fichier, json.dump vs dumps, gérer l'UTF-8, interroger une API et filtrer avec JMESPath."
url: https://blog.stephane-robert.info/docs/developper/programmation/python/json/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.1.4
author: Stéphane Robert
publish_date: 2024-10-28T00:00:00.000Z
---

Aller au contenu

Développement medium

# JSON en Python : lire, écrire et manipuler (json.dump, load)

 

  

Mis à jour le 1 juillet 2026 Publié le 28 octobre 2024

Glossaire : activé

70 min de lecture

![logo python](../../img.png)

Le module standard **`json`** de Python lit et écrit le format **JSON** ([JavaScript Object Notation](/docs/developper/autres-langages/json/)), l'un des plus utilisés pour échanger des données entre un serveur et un client, notamment via les **API**. Ce guide couvre tout le cycle : **convertir** un dictionnaire en JSON, **lire et écrire** un fichier, gérer l'**encodage UTF-8**, distinguer **`json.dump`** de **`json.dumps`**, exploiter une **réponse d'API** et filtrer des données imbriquées avec **JMESPath**.

Il s'adresse aux débutants comme aux personnes qui automatisent des tâches et manipulent des **configurations** ou des données d'**API**. Le format **JSON** correspond directement aux **dictionnaires** et **listes** [Python](/docs/developper/programmation/python/), ce qui rend sa manipulation immédiate. Tous les exemples ont été exécutés avec **Python 3.12**.

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* **Convertir** un dictionnaire ou une liste Python en JSON avec `json.dumps`.
* **Lire et écrire** un fichier JSON proprement, en UTF-8 et avec accents.
* Distinguer **`json.dump`/`json.dumps`** et **`json.load`/`json.loads`**.
* **Exploiter** la réponse JSON d'une API et la sauvegarder.
* **Interroger et filtrer** des données imbriquées avec **JMESPath**.
* **Charger du JSON non fiable** sans risque de sécurité.

## Créer des données JSON dans un programme Python

Section intitulée « Créer des données JSON dans un programme Python »

Avant de manipuler des fichiers JSON ou d'interroger une API, il peut être utile de savoir comment créer des données au format **JSON** directement dans un programme **Python**. Le module standard **json** de Python permet de transformer facilement des structures de données Python (dictionnaires, listes, etc.) en texte formaté en JSON, ce qui peut ensuite être utilisé pour stocker des informations ou les envoyer vers d'autres systèmes.

### Créer une structure de données JSON en Python

Section intitulée « Créer une structure de données JSON en Python »

La première étape consiste à créer une structure de données Python que vous souhaitez convertir en **JSON**. En général, vous utilisez des dictionnaires (`dict`) et des listes (`list`), car ces structures correspondent directement aux objets et tableaux JSON.

**Exemple :**

```
# Création d'un dictionnaire Python contenant des données
donnees = {
    "nom": "Stéphane ROBERT",
    "age": 29,
    "adresse": {
        "rue": "456 avenue des Champs",
        "ville": "Lyon",
        "code_postal": "69001"
    },
    "hobbies": ["photographie", "voyage", "musique"]
}

# Affichage du dictionnaire
print(donnees)
```

Ici, `donnees` est une structure de données **Python** qui contient plusieurs types de données : chaînes de caractères, nombres, dictionnaires imbriqués, et listes. Elle représente les informations d'un utilisateur, ce qui est idéal pour une conversion en JSON.

### Convertir les données en JSON avec `json.dumps`

Section intitulée « Convertir les données en JSON avec json.dumps »

Pour transformer cette structure de données en une chaîne JSON, vous utilisez la fonction `json.dumps` du module **json**. Cette fonction prend un objet Python et le convertit en une **chaîne de caractères** formatée en JSON, sans l’écrire dans un fichier.

```
import json

donnees = {
    "nom": "Stéphane ROBERT",
    "age": 29,
    "adresse": {
        "rue": "456 avenue des Champs",
        "ville": "Lyon",
        "code_postal": "69001"
    },
    "hobbies": ["photographie", "voyage", "musique"]
}

# Conversion en chaîne JSON
donnees_json = json.dumps(donnees, indent=4)

# Affichage de la chaîne JSON
print(donnees_json)
```

Dans cet exemple, `indent=4` ajoute une indentation de 4 espaces pour rendre le JSON plus lisible. Cette chaîne **JSON** peut maintenant être affichée, enregistrée dans un fichier ou envoyée dans une requête réseau.

### Enregistrer les données JSON dans un fichier

Section intitulée « Enregistrer les données JSON dans un fichier »

Pour créer un fichier contenant ces données au format **JSON**, vous utilisez la fonction `json.dump`, qui écrit directement l’objet Python dans un fichier ouvert en mode écriture. Cela permet de sauvegarder les données pour une utilisation ultérieure ou pour les partager avec d'autres systèmes.

```
# Enregistrement des données JSON dans un fichier
with open('donnees_utilisateur.json', 'w') as fichier:
    json.dump(donnees, fichier, indent=4)
```

Ce code crée un fichier `donnees_utilisateur.json` contenant les informations de l'utilisateur "Stéphane ROBERT" dans un format **JSON** propre et lisible. Le paramètre `indent=4` est également utilisé ici pour organiser les données en lignes bien espacées, facilitant leur lecture.

## Encodage des fichiers JSON en Python

Section intitulée « Encodage des fichiers JSON en Python »

Lors de la manipulation de fichiers **JSON**, il est essentiel de prêter attention à l’encodage, notamment pour garantir la bonne gestion des caractères spéciaux (accents, symboles, etc.). En **Python**, l'encodage UTF-8 est souvent privilégié, car il permet de représenter une large gamme de caractères internationaux, ce qui est particulièrement utile pour des langues comme le français.

Par défaut, les fonctions de lecture et d’écriture de fichiers en **Python** utilisent l'encodage du système, qui peut varier d'une machine à l'autre. Pour garantir une compatibilité maximale, il est recommandé d’utiliser explicitement **UTF-8** lors de l’ouverture de fichiers JSON. Cela s’applique à la fois à `json.load` et `json.dump` pour lire et écrire les fichiers.

### Lire un fichier JSON avec encodage UTF-8

Section intitulée « Lire un fichier JSON avec encodage UTF-8 »

Pour lire un fichier **JSON** en utilisant l'encodage **UTF-8**, vous spécifiez cet encodage lorsque vous ouvrez le fichier en mode lecture (`'r'`). Voici un exemple :

```
import json

# Lecture d'un fichier JSON avec encodage UTF-8
with open('donnees_utilisateur.json', 'r', encoding='utf-8') as fichier:
    donnees = json.load(fichier)

# Afficher les données pour vérifier le contenu
print(donnees)
```

En ajoutant `encoding='utf-8'`, vous vous assurez que Python décode correctement tous les caractères spéciaux ou accentués présents dans le fichier **JSON**. Cela est particulièrement utile pour éviter les erreurs liées aux caractères non-ASCII.

### Écrire un fichier JSON avec encodage UTF-8

Section intitulée « Écrire un fichier JSON avec encodage UTF-8 »

De la même manière, lors de la création d’un fichier **JSON** avec des données contenant des caractères spéciaux, vous utilisez l'encodage UTF-8 pour garantir que tous les caractères seront correctement représentés. Voici comment faire :

```
donnees = {
    "nom": "Stéphane ROBERT",
    "age": 29,
    "adresse": {
        "rue": "456 avenue des Champs",
        "ville": "Lyon",
        "code_postal": "69001"
    }
}

# Écriture des données dans un fichier JSON avec encodage UTF-8
with open('donnees_utilisateur.json', 'w', encoding='utf-8') as fichier:
    json.dump(donnees, fichier, indent=4, ensure_ascii=False)
```

L’argument `ensure_ascii=False` est ici essentiel : il indique à Python de ne pas transformer les caractères non-ASCII en séquences Unicode, ce qui permet d’obtenir un fichier JSON plus lisible, avec des caractères accentués et autres symboles spéciaux.

Voici une comparaison pour illustrer la différence avec et sans `ensure_ascii` :

* **Avec `ensure_ascii=True` (par défaut)** :

  ```
  {"nom": "St\u00e9phane ROBERT", "age": 29}
  ```

* **Avec `ensure_ascii=False`** :

  ```
  {"nom": "Stéphane ROBERT", "age": 29}
  ```

La deuxième version est bien plus lisible, surtout si le fichier doit être relu ou édité manuellement.

## Différences entre `json.dump` et `json.dumps`, `json.load` et `json.loads`

Section intitulée « Différences entre json.dump et json.dumps, json.load et json.loads »

En **Python**, le module **json** propose plusieurs fonctions pour manipuler les données **JSON** : `json.dump` et `json.dumps` pour écrire des données au format JSON, ainsi que `json.load` et `json.loads` pour les lire. Bien que leurs noms soient similaires, il existe des différences importantes dans leur utilisation. Voici un tour d'horizon pour bien comprendre quand et comment les utiliser.

### Écriture des données : `json.dump` vs `json.dumps`

Section intitulée « Écriture des données : json.dump vs json.dumps »

Les fonctions `json.dump` et `json.dumps` servent toutes deux à convertir des objets **Python** en **JSON**, mais elles ont des utilisations différentes en fonction de la destination de la sortie (fichier ou chaîne de caractères).

#### `json.dump`

Section intitulée « json.dump »

La fonction `json.dump` est utilisée pour écrire un objet **Python** (comme un dictionnaire ou une liste) directement dans un **fichier** au format JSON. Elle prend un objet Python et un fichier ouvert en mode écriture (`'w'`) et elle se charge de l'encodage en JSON puis de l'enregistrement dans ce fichier.

**Exemple :**

```
import json

# Création d'un dictionnaire Python
donnees = {
    "nom": "Stéphane ROBERT",
    "age": 29,
    "adresse": {
        "rue": "456 avenue des Champs",
        "ville": "Lyon",
        "code_postal": "69001"
    }
}

# Écriture des données dans un fichier JSON
with open('donnees_utilisateur.json', 'w', encoding='utf-8') as fichier:
    json.dump(donnees, fichier, indent=4, ensure_ascii=False)
```

Avec `json.dump`, le fichier `donnees_utilisateur.json` contiendra les données du dictionnaire `donnees` en format JSON, avec une indentation de 4 espaces pour améliorer la lisibilité.

#### `json.dumps`

Section intitulée « json.dumps »

La fonction `json.dumps` (avec un "s" pour "string") est utilisée pour convertir un objet **Python** en **chaîne de caractères** au format JSON, sans écrire directement dans un fichier. Cela peut être utile pour manipuler des données JSON en mémoire, les transmettre à une API ou les afficher.

**Exemple :**

```
import json

# Création d'un dictionnaire Python
donnees = {
    "nom": "Stéphane ROBERT",
    "age": 29,
    "adresse": {
        "rue": "456 avenue des Champs",
        "ville": "Lyon",
        "code_postal": "69001"
    }
}

# Conversion en chaîne JSON
donnees_json = json.dumps(donnees, indent=4, ensure_ascii=False)
print(donnees_json)
```

Dans cet exemple, `donnees_json` est une **chaîne de caractères** contenant les données JSON, ce qui peut être pratique pour les afficher ou les utiliser dans une communication réseau.

**Résumé :**

* `json.dump` : Écrit un objet Python directement dans un fichier JSON.
* `json.dumps` : Convertit un objet Python en chaîne JSON sans écriture dans un fichier.

### Lecture des données : `json.load` vs `json.loads`

Section intitulée « Lecture des données : json.load vs json.loads »

De même, `json.load` et `json.loads` permettent toutes deux de lire des données **JSON** et de les convertir en objet **Python**, mais avec une différence d’usage liée à la source de ces données (fichier ou chaîne de caractères).

#### `json.load`

Section intitulée « json.load »

La fonction `json.load` est utilisée pour lire et décoder des données **JSON** directement depuis un **fichier**. Elle prend en entrée un fichier ouvert en mode lecture (`'r'`), lit les données JSON, puis retourne un objet Python (dictionnaire, liste, etc.) qui correspond au contenu JSON.

Exemple :

```
import json

# Lecture d'un fichier JSON
with open('donnees_utilisateur.json', 'r', encoding='utf-8') as fichier:
    donnees = json.load(fichier)

print(donnees)
```

Dans cet exemple, `donnees` est un dictionnaire Python contenant les données du fichier `donnees_utilisateur.json`.

#### `json.loads`

Section intitulée « json.loads »

La fonction `json.loads` (avec un "s" pour "string") est utilisée pour convertir une **chaîne de caractères** JSON en objet Python. Elle est pratique pour traiter des données JSON reçues en tant que texte, par exemple depuis une API.

**Exemple :**

```
import json

# Chaîne JSON
texte_json = '''
{
    "nom": "Stéphane ROBERT",
    "age": 29,
    "adresse": {
        "rue": "456 avenue des Champs",
        "ville": "Lyon",
        "code_postal": "69001"
    }
}
'''

# Conversion en objet Python
donnees = json.loads(texte_json)
print(donnees)
```

Dans cet exemple, `donnees` est un dictionnaire Python contenant les données de la chaîne `texte_json`.

**Résumé :**

* `json.load` : Lit un fichier JSON et le convertit en objet Python.
* `json.loads` : Convertit une chaîne de caractères JSON en objet Python.

## Lecture d'une réponse JSON d'une API

Section intitulée « Lecture d'une réponse JSON d'une API »

Cette section montre comment envoyer une requête à **JSONPlaceholder**, puis lire et manipuler la réponse **JSON** en Python.

**JSONPlaceholder** est une API publique de test qui fournit des données factices au format **JSON**. Elle est idéale pour expérimenter et comprendre comment interagir avec des **API** dans un programme **Python**. Vous allez utiliser la librairie **requests**, qui simplifie l’envoi de requêtes HTTP et la manipulation des réponses.

### Installation de la librairie `requests`

Section intitulée « Installation de la librairie requests »

Si la librairie `requests` n’est pas encore installée, vous pouvez l’ajouter en utilisant la commande suivante :

Fenêtre de terminal

```
pip install requests
```

### Envoyer une requête à JSONPlaceholder

Section intitulée « Envoyer une requête à JSONPlaceholder »

**JSONPlaceholder** propose différentes ressources pour obtenir des données factices, comme `/users` pour des informations d’utilisateurs, `/posts` pour des articles, ou `/comments` pour des commentaires. Vous allez interroger l'endpoint `/users` pour obtenir une liste de profils utilisateurs.

Voici comment envoyer une requête GET pour obtenir la liste des utilisateurs :

```
import requests

# Envoyer une requête GET pour obtenir les utilisateurs
reponse = requests.get('https://jsonplaceholder.typicode.com/users')

# Vérifier que la requête a réussi (code 200)
if reponse.status_code == 200:
    print("Requête réussie !")
else:
    print("Erreur lors de la requête :", reponse.status_code)
```

Ici, la méthode `requests.get` envoie une requête GET vers l’API. La réponse est ensuite stockée dans la variable `reponse`. Vous vérifiez le code de statut pour vous assurer que la requête a réussi (statut 200 signifie "succès").

### Lire la réponse JSON

Section intitulée « Lire la réponse JSON »

L'[API](/docs/developper/api-rest/) JSONPlaceholder renvoie les données au format **JSON**, ce qui est pratique pour les manipuler en Python. La méthode `reponse.json()` convertit automatiquement le contenu JSON en objet Python, généralement une liste de dictionnaires.

```
# Récupérer et afficher les données JSON de la réponse
utilisateurs = reponse.json()
print(utilisateurs)
```

Ici, `utilisateurs` est une liste de dictionnaires, chaque dictionnaire représentant un utilisateur. Vous pouvez maintenant manipuler ces données comme un objet **Python** standard.

### Manipuler les données de la réponse JSON

Section intitulée « Manipuler les données de la réponse JSON »

Avec les données JSON récupérées, vous pouvez parcourir la liste et accéder aux informations de chaque utilisateur. Par exemple, pour afficher le nom et l’email de chaque utilisateur :

```
# Parcourir la liste d'utilisateurs et afficher certaines informations
for utilisateur in utilisateurs:
    print("Nom :", utilisateur['name'])
    print("Email :", utilisateur['email'])
    print("Ville :", utilisateur['address']['city'])
    print("---")
```

Dans cet exemple, vous accédez aux clés `'name'`, `'email'` et `'address'` pour chaque utilisateur. Notez que `address` est un dictionnaire imbriqué, donc pour accéder à la ville, vous utilisez `utilisateur['address']['city']`.

### Enregistrer les données dans un fichier JSON

Section intitulée « Enregistrer les données dans un fichier JSON »

Une fois les données récupérées et manipulées, vous pouvez les enregistrer dans un fichier JSON pour une utilisation ultérieure. Cela peut être utile pour garder une copie locale des données de l’API.

```
import json

# Sauvegarder les utilisateurs dans un fichier JSON
with open('utilisateurs.json', 'w', encoding='utf-8') as fichier:
    json.dump(utilisateurs, fichier, indent=4, ensure_ascii=False)
```

Ici, vous utilisez `json.dump` pour écrire la liste `utilisateurs` dans un fichier nommé `utilisateurs.json`, avec une indentation pour rendre le fichier plus lisible et `ensure_ascii=False` pour conserver les accents.

### Plus loin

Section intitulée « Plus loin »

Il est également recommandé de gérer les erreurs si l'API est inaccessible ou renvoie une réponse inattendue. On peut utiliser une simple vérification sur `reponse.status_code`, comme dans l'exemple et afficher un message d’erreur ou utiliser [une gestion d'exceptions](/docs/developper/programmation/python/exceptions/) plus avancée pour un programme en production.

## Manipuler des données JSON en Python

Section intitulée « Manipuler des données JSON en Python »

Une fois les données **JSON** chargées dans un programme **Python**, que ce soit depuis un fichier ou une réponse d’API, vous pouvez les manipuler pour extraire ou modifier des informations. Le format JSON est directement compatible avec les structures de données Python (dictionnaires et listes), ce qui rend la manipulation de ces données simple et intuitive.

Cette section montre comment accéder aux informations d'une structure JSON, comment ajouter, modifier ou supprimer des éléments, et enfin comment filtrer les données pour répondre à un besoin précis.

### Accéder aux données JSON

Section intitulée « Accéder aux données JSON »

En général, les données **JSON** sont chargées en tant que dictionnaires ou listes de dictionnaires en Python. Vous pouvez utiliser les clés pour accéder aux valeurs de ces dictionnaires, comme dans cet exemple de profil utilisateur JSON :

```
utilisateur = {
    "nom": "Stéphane ROBERT",
    "age": 29,
    "adresse": {
        "rue": "456 avenue des Champs",
        "ville": "Lyon",
        "code_postal": "69001"
    },
    "hobbies": ["photographie", "voyage", "musique"]
}

# Accéder à des valeurs spécifiques
nom = utilisateur["nom"]
ville = utilisateur["adresse"]["ville"]
premier_hobby = utilisateur["hobbies"][0]

print("Nom :", nom)
print("Ville :", ville)
print("Premier hobby :", premier_hobby)
```

Dans cet exemple, vous accédez à la clé `"nom"` pour obtenir le nom de l’utilisateur, puis à `"ville"` dans l’adresse et enfin au premier hobby dans la liste `"hobbies"`.

### Modifier des données JSON

Section intitulée « Modifier des données JSON »

Vous pouvez modifier les valeurs dans la structure JSON en les assignant directement, comme pour un dictionnaire ou une liste en Python.

```
# Modifier le nom et la ville
utilisateur["nom"] = "Stéphane Dupuis"
utilisateur["adresse"]["ville"] = "Marseille"

print(utilisateur)
```

Ici, vous avez changé le nom de l’utilisateur et sa ville d’habitation. La structure JSON étant maintenant en mémoire sous forme de dictionnaire, vous pouvez facilement effectuer ces modifications.

### Ajouter des données à la structure JSON

Section intitulée « Ajouter des données à la structure JSON »

Pour enrichir les données JSON, il suffit d'ajouter de nouvelles clés et valeurs au dictionnaire ou d'ajouter des éléments à une liste existante.

```
# Ajouter un nouvel attribut et un nouveau hobby
utilisateur["email"] = "stephane.dupuis@laposte.net"
utilisateur["hobbies"].append("lecture")

print(utilisateur)
```

Dans cet exemple, vous ajoutez une clé `"email"` au dictionnaire principal et un nouveau hobby `"lecture"` à la liste des hobbies. Python met à jour la structure immédiatement.

### Supprimer des données de la structure JSON

Section intitulée « Supprimer des données de la structure JSON »

Pour supprimer des données, vous utilisez l’instruction `del` pour retirer des clés de dictionnaires ou des éléments de liste.

```
# Supprimer l'âge et le premier hobby
del utilisateur["age"]
del utilisateur["hobbies"][0]

print(utilisateur)
```

Ici, vous avez supprimé l’âge de l’utilisateur et le premier hobby de la liste. `del` fonctionne pour enlever des clés ou des éléments sans laisser de traces.

### Filtrer et transformer les données JSON

Section intitulée « Filtrer et transformer les données JSON »

Il peut être utile de filtrer des données ou de sélectionner des informations spécifiques. Si vous récupérez une liste d’utilisateurs, vous pouvez appliquer une condition pour extraire uniquement certains profils.

Exemple avec une liste de plusieurs utilisateurs :

```
utilisateurs = [
    {"nom": "Stéphane ROBERT", "age": 29, "ville": "Lyon"},
    {"nom": "Marie Durand", "age": 25, "ville": "Marseille"},
    {"nom": "Pierre Martin", "age": 40, "ville": "Paris"}
]

# Filtrer les utilisateurs de moins de 30 ans
jeunes_utilisateurs = [user for user in utilisateurs if user["age"] < 30]

print(jeunes_utilisateurs)
```

Dans cet exemple, vous utilisez une **compréhension de liste** pour créer une liste `jeunes_utilisateurs` contenant uniquement les utilisateurs de moins de 30 ans. Ce type de filtrage est très utile pour travailler avec des grandes quantités de données JSON.

### Exemple complet : Transformer et enregistrer les données modifiées

Section intitulée « Exemple complet : Transformer et enregistrer les données modifiées »

Pour illustrer toutes ces manipulations, imaginons que vous voulez :

1. Charger des données JSON d’un fichier.
2. Ajouter un email à chaque utilisateur.
3. Enregistrer la liste mise à jour dans un nouveau fichier.

Exemple de code :

```
import json

# Charger les utilisateurs depuis un fichier JSON
with open('utilisateurs.json', 'r', encoding='utf-8') as fichier:
    utilisateurs = json.load(fichier)

# Ajouter un email fictif à chaque utilisateur
for utilisateur in utilisateurs:
    utilisateur["email"] = utilisateur["nom"].replace(" ", ".").lower() + "@laposte.net"

# Enregistrer les utilisateurs mis à jour dans un nouveau fichier
with open('utilisateurs_mis_a_jour.json', 'w', encoding='utf-8') as fichier:
    json.dump(utilisateurs, fichier, indent=4, ensure_ascii=False)
```

Dans cet exemple, vous ajoutez un email fictif à chaque utilisateur en utilisant son nom, puis vous sauvegardez la liste mise à jour dans un nouveau fichier JSON.

## Manipuler des données JSON en Python avec JMESPath

Section intitulée « Manipuler des données JSON en Python avec JMESPath »

**JMESPath** est une bibliothèque puissante pour effectuer des requêtes et extraire des données spécifiques à partir de structures **JSON** complexes en **Python**. Elle est particulièrement utile lorsque l'on travaille avec des **données JSON imbriquées** et que l'on souhaite filtrer ou transformer ces données de manière élégante et concise.

**JMESPath** permet de naviguer dans des structures de données JSON en utilisant une syntaxe similaire à celle des expressions XPath pour le XML. Avec **JMESPath**, vous pouvez accéder aux clés, aux éléments de liste et appliquer des filtres conditionnels pour extraire uniquement les données pertinentes.

### Installation de JMESPath

Section intitulée « Installation de JMESPath »

Pour utiliser **JMESPath** en **Python**, vous devez installer la bibliothèque `jmespath` via pip :

Fenêtre de terminal

```
pip install jmespath
```

Une fois installée, vous pouvez l'importer dans votre programme et l'utiliser pour interroger des structures **JSON**.

### Accéder aux données simples avec JMESPath

Section intitulée « Accéder aux données simples avec JMESPath »

Imaginons que vous avez des données JSON avec des informations sur un utilisateur :

```
import jmespath

utilisateur = {
    "nom": "Stéphane ROBERT",
    "age": 29,
    "adresse": {
        "rue": "456 avenue des Champs",
        "ville": "Lyon",
        "code_postal": "69001"
    },
    "hobbies": ["photographie", "voyage", "musique"]
}

# Extraire le nom de l'utilisateur
nom = jmespath.search("nom", utilisateur)
print("Nom :", nom)

# Extraire la ville de résidence
ville = jmespath.search("adresse.ville", utilisateur)
print("Ville :", ville)
```

Dans cet exemple, `jmespath.search` permet de récupérer le nom et la ville de l’utilisateur de manière très concise.

### Extraire des éléments d'une liste

Section intitulée « Extraire des éléments d'une liste »

Si votre JSON contient une liste d’utilisateurs, vous pouvez utiliser **JMESPath** pour extraire des informations spécifiques de chaque utilisateur.

```
utilisateurs = [
    {"nom": "Stéphane ROBERT", "age": 29, "ville": "Lyon"},
    {"nom": "Marie Durand", "age": 25, "ville": "Marseille"},
    {"nom": "Pierre Martin", "age": 40, "ville": "Paris"}
]

# Extraire tous les noms d'utilisateurs
noms = jmespath.search("[].nom", utilisateurs)
print("Noms :", noms)
```

Ici, `[].nom` signifie "sélectionner le champ `nom` pour chaque élément de la liste". Cela renvoie une liste avec tous les noms des utilisateurs.

### Filtrer les données avec JMESPath

Section intitulée « Filtrer les données avec JMESPath »

**JMESPath** permet également de filtrer les données JSON selon des conditions. Si vous voulez extraire uniquement les utilisateurs de moins de 30 ans, vous pouvez le faire en une seule ligne.

```
# Filtrer les utilisateurs de moins de 30 ans
jeunes_utilisateurs = jmespath.search("[?age < `30`]", utilisateurs)
print("Utilisateurs de moins de 30 ans :", jeunes_utilisateurs)
```

Dans cette expression `"[?age < `30`]"`, `?` est utilisé pour filtrer et `age < 30` est la condition de filtrage. Les guillemets inversés (\`) entourent le nombre pour l’interpréter correctement.

### Combiner des filtres et des projections

Section intitulée « Combiner des filtres et des projections »

**JMESPath** devient encore plus puissant lorsqu’il s’agit de combiner filtres et projections. Vous pouvez par exemple extraire uniquement les noms des utilisateurs vivant à Paris.

```
# Extraire les noms des utilisateurs habitant à Paris
noms_parisiens = jmespath.search("[?ville == 'Paris'].nom", utilisateurs)
print("Noms des utilisateurs à Paris :", noms_parisiens)
```

Cette expression combine un filtre `ville == 'Paris'` avec une projection `.nom`, ce qui renvoie une liste des noms des utilisateurs parisiens uniquement.

### Transformation des données

Section intitulée « Transformation des données »

JMESPath permet également de transformer les données en calculant des valeurs. Imaginons un JSON de produits avec des prix et des quantités ; vous pouvez extraire le total de chaque produit.

```
produits = [
    {"nom": "Produit A", "prix": 10, "quantite": 3},
    {"nom": "Produit B", "prix": 5, "quantite": 10},
    {"nom": "Produit C", "prix": 20, "quantite": 2}
]

resultats = jmespath.search("[].{nom: nom, prix: prix, quantite: quantite}", produits)

# Calculer le total pour chaque produit
totaux = [{"nom": item["nom"], "total": item["prix"] * item["quantite"]} for item in resultats]

print("Totaux par produit :", totaux)
```

## Sécurité : charger du JSON sans risque

Section intitulée « Sécurité : charger du JSON sans risque »

Contrairement à d'autres formats, le module **`json`** est **sûr par conception** : il ne lit que des **données** et n'exécute **jamais** de code. C'est une différence majeure avec **`eval()`** ou le module **`pickle`**, qui peuvent lancer du code arbitraire lors du chargement.

L'erreur à ne jamais commettre est de parser du JSON avec `eval()`. Le module `json` refuse tout ce qui n'est pas une donnée valide :

```
import json

# json refuse le code : il lève une exception, rien n'est exécuté
json.loads('__import__("os").system("rm -rf /")')   # JSONDecodeError
```

La règle est absolue : **toujours `json.loads()`**, **jamais `eval()`** pour lire du JSON, même s'il semble venir d'une source de confiance.

Le seul risque avec une **source non fiable** est le **déni de service** : un fichier **énorme** ou aux objets **profondément imbriqués** peut saturer la mémoire au moment du décodage. Avant de traiter des données externes, **limitez la taille** acceptée et **validez la structure** attendue (par exemple avec un schéma). Le parsing lui-même reste sûr, c'est la **quantité** de données qui doit être encadrée.

## Contrôle de connaissances

Section intitulée « Contrôle de connaissances »

Vérifiez que l'essentiel de ce guide est acquis. Les questions portent uniquement sur ce qui vient d'être expliqué ici.

### Contrôle de connaissances

Validez vos connaissances avec ce quiz interactif

**6** questions

**6** min.

**70%** requis

#### Informations

* Le chronomètre démarre au clic sur *Démarrer*
* Questions à choix multiples, vrai/faux et réponses courtes
* Vous pouvez naviguer entre les questions
* Les résultats détaillés sont affichés à la fin

Démarrer le quiz

Lance le quiz et démarre le chronomètre

## À retenir

Section intitulée « À retenir »

* Le module **`json`** de la bibliothèque standard suffit pour lire et écrire du JSON, sans dépendance externe.
* **`dumps`/`loads`** travaillent sur des **chaînes** ; **`dump`/`load`** sur des **fichiers**. Le `s` final veut dire *string*.
* Précisez toujours **`encoding="utf-8"`** et **`ensure_ascii=False`** pour un fichier JSON français lisible.
* **`indent=4`** produit une sortie aérée ; sans lui, le JSON est compact sur une ligne.
* Le JSON se mappe directement sur les **dictionnaires** et **listes** Python : on le manipule comme n'importe quelle structure native.
* **JMESPath** interroge et filtre du JSON imbriqué en une ligne, sans boucles.
* Le module `json` est **sûr** : ne parsez **jamais** du JSON avec `eval()`, et **encadrez la taille** des données non fiables.

## FAQ : JSON en Python

Section intitulée « FAQ : JSON en Python »

Comment lire un fichier JSON en Python ?

Ouvrez le fichier dans un bloc with en mode lecture et encodage UTF-8, puis appelez json.load(fichier). La fonction renvoie un dictionnaire ou une liste Python selon le contenu. Pour lire une chaîne JSON déjà en mémoire plutôt qu'un fichier, utilisez json.loads à la place.

Quelle différence entre json.dump et json.dumps ?

json.dump(objet, fichier) écrit directement l'objet Python dans un fichier ouvert. json.dumps(objet) renvoie une chaîne de caractères JSON sans toucher de fichier, pratique pour l'envoyer à une API ou l'afficher. Le s final de dumps signifie string.

Comment convertir un dictionnaire Python en JSON ?

Passez le dictionnaire à json.dumps pour obtenir une chaîne JSON, ou à json.dump pour l'écrire dans un fichier. L'option indent=4 rend le résultat lisible et sort\_keys=True trie les clés. Les dictionnaires et listes Python correspondent directement aux objets et tableaux JSON.

Comment écrire un fichier JSON avec des accents en Python ?

Ajoutez ensure\_ascii=False à json.dump et ouvrez le fichier en encoding utf-8. Par défaut, json échappe les caractères accentués en séquences \uXXXX ; ensure\_ascii=False conserve les accents lisibles. La combinaison des deux options produit un fichier propre en français.

Est-il dangereux de charger du JSON non fiable en Python ?

Le module json est sûr : il ne lit que des données et n'exécute jamais de code, contrairement à eval ou pickle. Ne parsez donc jamais du JSON avec eval. Le seul risque d'une source non fiable est un déni de service via un fichier énorme ou très imbriqué ; validez la taille et la structure attendues.

Comment interroger des données JSON imbriquées en Python ?

Pour un accès simple, enchaînez les clés du dictionnaire, comme data\['adresse']\['ville']. Pour des structures complexes, la bibliothèque jmespath permet des requêtes concises : jmespath.search('\[?age < \`30\`].nom', liste) filtre et projette en une ligne, sans boucles imbriquées.

## Pour aller plus loin

Section intitulée « Pour aller plus loin »

Le JSON est rarement une fin en soi : on le reçoit depuis une API ou on le lit depuis un fichier.

* [Appeler une API avec requests](/docs/developper/programmation/python/requests/) : envoyer des requêtes HTTP et exploiter les réponses JSON en Python.

Soutenez-moi !

---

Powered by [curl.md](https://curl.md)