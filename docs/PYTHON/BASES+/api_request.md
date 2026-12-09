# Appeler une API REST en Python avec requests (GET, POST)

---

Les **API REST** sont aujourd'hui omniprésentes : services de géolocalisation, paiements en ligne, données météorologiques, réseaux sociaux... La capacité à communiquer avec ces interfaces depuis Python est devenue essentielle pour tout développeur. Qu'il s'agisse d'automatiser des processus métier, de récupérer des données externes ou d'intégrer des services tiers dans vos applications, les API REST constituent le pont qui relie votre code au monde extérieur. La bibliothèque **`requests`** de Python transforme cette communication en une tâche intuitive et élégante, permettant d'effectuer des **requêtes HTTP** complexes avec seulement quelques lignes de code.

## Ce que vous allez apprendre

!!! question "Comment ?"
    - **Installer `requests`** et lire vos secrets depuis un fichier `.env`
    - **Appeler une API** avec `GET`, `POST`, `PUT`, `PATCH` et `DELETE`
    - **Gérer les erreurs** avec `raise_for_status()` et un **timeout** systématique
    - **Authentifier** vos appels (Basic, clé API, jeton Bearer, OAuth2, `Session`)
    - **Sécuriser** : ne jamais coder un secret en dur, exiger HTTPS et **ne jamais désactiver la vérification TLS**

## Comprendre les bases d’une API REST

Avant d’écrire la moindre ligne de code, il est essentiel de bien comprendre **comment fonctionne une API REST**. Ces interfaces permettent à des programmes d’**échanger des données** en s'appuyant sur le **protocole HTTP**, celui-là même qui fait fonctionner le **web**.

### Ressources et endpoints

Une API REST expose des **ressources** (utilisateurs, machines, services…) accessibles via des **endpoints** (URL).

### Méthodes HTTP

Chaque opération est liée à une **méthode HTTP** spécifique, qui décrit l'**intention** de l'appel :

- **GET** : lire des données
- **POST** : créer une ressource
- **PUT** : remplacer une ressource existante
- **PATCH** : modifier partiellement une ressource
- **DELETE** : supprimer une ressource

Ces méthodes sont utilisées pour décrire l’intention de l’appel.

### Structure JSON

La majorité des API REST échangent des données au format **JSON**, **lisible** et **léger**. Exemple de réponse :

```json
{
  "id": 42,
  "name": "webserver-prod",
  "status": "running"
}
```

### Codes de retour HTTP

À chaque appel, l’API renvoie un **code de statut** qui indique le résultat :

- `200 OK` : requête réussie
- `201 Created` : ressource créée
- `204 No Content` : suppression réussie, sans contenu
- `400 Bad Request` : syntaxe incorrecte
- `401 Unauthorized` : clé ou jeton manquant/invalide
- `404 Not Found` : ressource introuvable
- `500 Internal Server Error` : erreur côté serveur

### Authentification

Pour des raisons de sécurité, la majorité des API nécessitent une **clé d’API** ou un **jeton Bearer** :

```sh
Authorization: Bearer eyJhbGciOiJIUzI1...
```

Ces éléments doivent être transmis dans les **headers HTTP**, et ne jamais être **codés en dur** dans les scripts.

## Préparer son environnement Python

Avant de consommer des **API REST** en **Python**, il faut configurer un environnement propre, **sécurisé** et prêt pour l'**automatisation**. Voici les étapes à suivre.

### Créer un environnement virtuel

Créez un **environnement virtuel** avec **`venv`** pour isoler vos **dépendances** :

```sh linenums="1" title="Fenêtre de terminal"
python -m venv venv
source venv/bin/activate
```

### Installer la bibliothèque `requests`

Le module **`requests`** est la bibliothèque la plus simple et la plus utilisée pour faire des **appels HTTP** en Python. Pour l’installer :

```sh linenums="1" title="Fenêtre de terminal"
pip install requests
```

Ce module gère les **méthodes HTTP**, les **entêtes**, les erreurs, l’**encodage JSON**, etc.

### Créer une structure de script claire

Organisez vos scripts avec une **structure modulaire**, séparant le **point d'entrée** des fonctions réutilisables :

```sh title="Fenêtre de terminal"
mon_script_api/
├── main.py
├── api_utils.py
└── .env
```

- `main.py` : point d’entrée du script
- `api_utils.py` : fonctions réutilisables (authentification, requêtes)
- `.env` : fichier contenant les **clés d’API** ou les jetons d’accès

### Utiliser un fichier `.env` pour les secrets

Pour éviter de stocker des **identifiants** directement dans le code, placez-les dans un fichier **`.env`** :

```sh title="Fenêtre de terminal"
API_KEY=sk_test_abc123
BASE_URL=https://api.mon-cloud.fr
```

Et lisez-les dans votre script avec la bibliothèque `python-dotenv` :

```sh title="Fenêtre de terminal"
pip install python-dotenv
```

```py title=""
from dotenv import load_dotenv
import os

load_dotenv()
api_key = os.getenv("API_KEY")
```

Pour éviter de **commettre** ce fichier dans **Git**, ajoutez `.env` à votre **`.gitignore`**.

## Utiliser la bibliothèque `requests`

La bibliothèque `requests` simplifie les **appels HTTP** en Python. Voici comment l'utiliser pour interagir avec une **API REST**.

Pour apprendre à l'utiliser, nous allons utiliser **JSONPlaceholder**. C’est une **API REST** factice gratuite qui simule des endpoints courants.

### Lire une ressource avec GET

Pour récupérer une ressource, utilisez la méthode `GET` :

```py title=""
import requests

url = "https://jsonplaceholder.typicode.com/todos/1"
response = requests.get(url)
print(response.json())
```

```sh title="Résultat attendu"
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false
}
```

### Créer une tâche avec POST

Pour créer une nouvelle ressource, utilisez la méthode `POST` :

```py linenums="1"
payload = {
    "userId": 1,
    "title": "Créer un playbook Ansible",
    "completed": False
}

response = requests.post("https://jsonplaceholder.typicode.com/todos", json=payload)
print(response.json())
```

Même si la création est fictive, l’API renvoie un **objet JSON** contenant un **ID simulé**.

```json
{
  "userId": 1,
  "title": "Créer un playbook Ansible",
  "completed": false,
  "id": 201
}
```

### Modifier une tâche avec PUT

Pour remplacer une ressource existante, utilisez la méthode `PUT` :

```py linenums="1"
update = {
    "userId": 1,
    "title": "Tâche mise à jour",
    "completed": True
}
response = requests.put("https://jsonplaceholder.typicode.com/todos/1", json=update)
print(response.json())
```

Vous devriez obtenir une réponse similaire à celle-ci :

```json
{
  "userId": 1,
  "id": 1,
  "title": "Tâche mise à jour",
  "completed": true
}
```

### Mise à jour partielle avec PATCH

Pour modifier partiellement une ressource, utilisez la méthode `PATCH` :

```py linenums="1"
partial = {"completed": False}
response = requests.patch("https://jsonplaceholder.typicode.com/todos/1", json=partial)
print(response.json())
```

La réponse contiendra uniquement les champs modifiés :

```json
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false
}
```

### Supprimer une tâche avec DELETE

Pour supprimer une ressource, utilisez la méthode `DELETE` :

```py linenums="1"
response = requests.delete("https://jsonplaceholder.typicode.com/todos/1")
print(f"Code de statut : {response.status_code}")
```

En général, l’API renvoie un **204 No Content** ou **200 OK** sans contenu.

## Gérer les erreurs et exceptions

Lorsque vous consommez des API, il est essentiel de **gérer les erreurs** pour rendre vos scripts **robustes**, surtout dans un environnement d’**infrastructure automatisé**. Cela évite que des **appels échoués** passent inaperçus ou génèrent des comportements inattendus.

### Vérifier les codes de statut HTTP

Chaque réponse d’API contient un **code de statut HTTP**. Utilisez-le pour **détecter les erreurs** avant de traiter la réponse :

```py linenums="1"
response = requests.get("https://jsonplaceholder.typicode.com/todos/1")
if response.status_code == 200:
    print("Succès :", response.json())
elif response.status_code == 404:
    print("Ressource non trouvée.")
else:
    print(f"Erreur : {response.status_code}")
```

Ou utilisez directement :

```py linenums="1"
if response.ok:                 # True si le code est dans la plage 2xx
    donnees = response.json()
```

`response.ok` vaut `True` si le code de statut est dans la plage 2xx.

### Lever automatiquement les erreurs

Pour simplifier la détection, utilisez `raise_for_status()` :

```py linenums="1"
try:
    response = requests.get("https://api.mon-cloud.fr/data")
    response.raise_for_status()
    print(response.json())
except requests.exceptions.HTTPError as e:
    print(f"Erreur HTTP : {e}")
```

Cette méthode déclenche une **exception** si le code HTTP n'est pas dans la **plage 2xx**.

Ici, le code lève une exception **`HTTPError`** si la requête échoue, ce qui permet de capturer les **erreurs réseau** ou de statut HTTP sans avoir à vérifier manuellement le code de statut.

```sh linenums="1" title="Fenêtre de terminal"
Erreur HTTP : 410 Client Error: Gone for url: https://api.mon-cloud.fr/data
```

### Capturer les erreurs réseau

Les problèmes de **réseau** ou d’**URL incorrectes** doivent être capturés avec **`RequestException`** :

```py linenums="1"
try:
    response = requests.get("https://mauvaise-url")
    response.raise_for_status()
except requests.exceptions.ConnectionError:
    print("Erreur de connexion")
except requests.exceptions.Timeout:
    print("Délai d’attente dépassé")
except requests.exceptions.RequestException as e:
    print(f"Erreur générale : {e}")
```

Ce code gère les **erreurs de connexion**, les **délais d’attente** et les autres **exceptions** liées aux requêtes.

```sh linenums="1" title="Fenêtre de terminal"
Erreur de connexion
```

### Ajouter des délais d'attente (`timeout`)

Pour éviter que votre script ne reste **bloqué** en cas d’**API lente**, imposez un **`timeout`** :

```py linenums="1" title="Fenêtre de terminal"
requests.get("https://jsonplaceholder.typicode.com/todos/1", timeout=5)
```

Cela déclenche une exception après 5 secondes d'attente.

### Journaux d’erreur (logging)

Dans un script d’**automatisation**, **loguez les erreurs** dans un fichier au lieu de simplement les afficher :

```py linenums="1"
import logging
logging.basicConfig(filename='api.log', level=logging.ERROR)

try:
    r = requests.get("https://api.mon-cloud.fr/data")
    r.raise_for_status()
except requests.exceptions.RequestException as e:
    logging.error(f"Appel échoué : {e}")
```

## Travailler avec des API sécurisées

Lorsqu’on consomme des **API REST**, la gestion de l’**authentification** est primordiale. Elle garantit que seules les **entités autorisées** peuvent accéder aux **ressources**. Python, via `requests`, permet de gérer plusieurs types d’authentification. Voici les modèles les plus courants, du plus simple au plus avancé.

### Authentification HTTP Basic

Le schéma **Basic** envoie un couple `utilisateur:motdepasse` encodé en **Base64** dans un **entête HTTP** :

```sh
Authorization: Basic base64(utilisateur:motdepasse)
```

Python gère automatiquement cette **conversion Base64** via le module **`requests.auth`** :

```py linenums="1"
from requests.auth import HTTPBasicAuth
import requests

auth = HTTPBasicAuth("admin", "motdepasse")
response = requests.get("https://api.mon-cloud.fr/serveurs", auth=auth)
```

Cela génère automatiquement le header :

```sh linenums="1"
Authorization: Basic YWRtaW46bW90ZGVwYXNzZQ==
```

### Authentification par clé API (API Key)

De nombreuses APIs utilisent une **clé d’authentification unique**, transmise de deux façons :

#### Dans les en-têtes HTTP

```py linenums="1"
headers = {
    "x-api-key": "sk_test_ABC123"
}
response = requests.get("https://api.mon-cloud.fr/instances", headers=headers)
```

#### En paramètre de requête

```py linenums="1"
params = {
    "api_key": "sk_test_ABC123"
}
response = requests.get("https://api.mon-cloud.fr/instances", params=params)
```

> Ce type d’authentification est simple mais sensible à l’exposition de la clé. Elle donne un accès complet aux endpoints autorisés.

### Jeton Bearer (OAuth2, JWT)

La méthode **Bearer** consiste à transmettre un **jeton d’accès temporaire** dans l’en-tête HTTP :

```sh linenums="1"
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

```py linenums="1" title="En Python"
headers = {
    "Authorization": "Bearer VOTRE_JETON",
    "Accept": "application/json"
}
response = requests.get("https://api.mon-cloud.fr/vms", headers=headers)
```

Ce jeton est souvent obtenu via un **login initial** ou une authentification **OAuth2**, et **expire** généralement après un certain temps.

### OAuth2, Jeton via identifiants client

De nombreuses APIs ([GitLab](/docs/services/devops/gitlab/presentation/), [Azure](/docs/cloud/azure/), etc.) imposent un échange initial pour obtenir un **jeton d’accès temporaire**, en envoyant un **`client_id`** et un **`client_secret`** :

```py linenums="1" title="En Python"
url = "https://auth.mon-cloud.fr/oauth/token"
data = {
    "grant_type": "client_credentials",
    "client_id": "votre_id",
    "client_secret": "votre_secret"
}

response = requests.post(url, data=data)
access_token = response.json()["access_token"]
```

Puis utilisation du jeton :

```py linenums="1" title="En Python"
headers = {"Authorization": f"Bearer {access_token}"}
requests.get("https://api.mon-cloud.fr/data", headers=headers)
```

### Sessions persistantes avec `requests.Session`

Pour éviter de dupliquer les **headers d’authentification** sur plusieurs appels, réutilisez un objet **`Session`** :

```py linenums="1" title="En Python"
session = requests.Session()
session.headers.update({
    "Authorization": "Bearer VOTRE_JETON",
    "Accept": "application/json"
})

response = session.get("https://api.mon-cloud.fr/monitoring")
```

Cela améliore la **lisibilité** et la **maintenabilité** du code dans les scripts plus longs.

## Bonnes pratiques pour sécuriser l’authentification API

Utiliser une **authentification sécurisée** dans vos scripts Python ne suffit pas : il faut également adopter des **bonnes pratiques** pour éviter les **fuites** d’informations sensibles, protéger vos infrastructures, et garantir la **maintenabilité** de vos scripts d’automatisation.

### Ne jamais coder en dur une clé ou un mot de passe

Évitez d’insérer vos **API keys**, **tokens**, ou **mots de passe** directement dans le script.  :

!!! failure "Exemple à **éviter absolument**"
    ```py linenums="1" title="En Python"
    # Mauvais exemple
    headers = {"Authorization": "Bearer sk_live_tres_secret"}
    ```

    En cas de **fuite** (GitHub, partage de fichier…), cela donne un **accès direct** à vos ressources.

### Utiliser un fichier `.env` pour stocker les secrets

Créez un fichier `.env` :

```sh linenums="1" title="Fenêtre de terminal"
API_KEY=sk_prod_xxxxxx
BEARER_TOKEN=eyJhbGciOiJIUzI1...
```

Ajoutez ensuite ce fichier à `.gitignore` :

```sh linenums="1" title="Fenêtre de terminal"
.env
```

Dans votre script Python, chargez les variables avec `python-dotenv` :

```sh linenums="1" title="Fenêtre de terminal"
pip install python-dotenv
```

```py linenums="1"
import os
from dotenv import load_dotenv

load_dotenv()
api_key = os.getenv("API_KEY")
headers = {"x-api-key": api_key}
```

### Chiffrer les échanges (HTTPS obligatoire)

Tous les appels API doivent être faits sur des **URLs HTTPS**. Le **chiffrement TLS** :

- Protège les données en transit (auth, payload)
- Évite les attaques de type man-in-the-middle

### Ne jamais désactiver la vérification TLS

Par défaut, `requests` **vérifie le certificat TLS** du serveur : c'est ce qui garantit que vous parlez bien au vrai serveur et non à un attaquant. Désactiver cette vérification avec **`verify=False`** rouvre grand la porte aux attaques **man-in-the-middle**, même en HTTPS. À **proscrire** :

```py linenums="1"
# À NE JAMAIS FAIRE en production
requests.get("https://api.mon-cloud.fr/data", verify=False)
```

Si vous devez joindre une API interne avec une **autorité de certification (CA) d'entreprise**, ne désactivez pas la vérification : pointez `requests` vers le **certificat de la CA** :

```py linenums="1"
requests.get("https://api.interne/data", verify="/etc/ssl/certs/ca-entreprise.pem")
```

### Stocker les logs d’erreurs sans exposer les secrets

Lorsque vous tracez des **appels API échoués**, **n’incluez jamais les clés ou tokens** dans les logs :

```py linenums="1"
import logging

try:
    response = requests.get("https://api.mon-cloud.fr/infra")
    response.raise_for_status()
except requests.exceptions.RequestException as e:
    logging.error(f"Erreur API : {e}")
```

### Revoir et sécuriser les dépôts Git

- Toujours ajouter `.env` à `.gitignore`
- Scanner votre historique Git avec [`truffleHog`](/docs/securiser/analyser-code/trufflehog/) ou [`gitleaks`](/docs/securiser/analyser-code/gitleaks/) pour détecter les fuites
- Utiliser GitHub Secrets ou Vault pour injecter les valeurs dynamiquement

## À retenir

!!! example "A retenir"
    - **`requests.get/post/put/patch/delete`** couvrent les cinq méthodes HTTP ; `response.json()` décode la réponse JSON.
    - **Vérifiez toujours le résultat** : `response.raise_for_status()` lève une exception sur un code d'erreur, à envelopper dans un `try/except`.
    - **Un `timeout` sur chaque requête** évite qu'un serveur lent ne bloque votre script indéfiniment.
    - **`requests.Session`** réutilise les en-têtes d'authentification sur plusieurs appels.
    - **Secrets** : jamais en dur, chargez-les depuis un `.env` (via `python-dotenv`) ajouté au `.gitignore`.
    - **TLS** : exigez HTTPS et **ne désactivez jamais `verify`** (`verify=False` rouvre la porte au man-in-the-middle) ; pour une CA interne, `verify="/chemin/ca.pem"`.
