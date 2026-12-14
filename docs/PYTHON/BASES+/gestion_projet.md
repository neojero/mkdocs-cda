# Poetry : gérer les dépendances et packager en Python

**Poetry est un outil qui gère les dépendances, l'environnement virtuel et le packaging d'un projet Python à partir d'un seul fichier `pyproject.toml`.** Il remplace le trio `pip` + `requirements.txt` + `virtualenv` par une commande unique, verrouille les versions exactes dans un `poetry.lock` reproductible, et publie vos paquets sur PyPI.

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

!!! question "Comment ?"
    - **Installer Poetry** proprement et l'ajouter au `PATH`
    - **Initialiser un projet** et comprendre `pyproject.toml`
    - **Ajouter, mettre à jour et retirer** des dépendances, par groupe
    - **Gérer l'environnement virtuel** (`poetry env activate`, `poetry run`)
    - **Verrouiller les versions** avec `poetry.lock` et sécuriser la supply chain
    - **Construire et publier** un paquet sur PyPI

## Un peu d'Histoire

**Poetry** est né d’un constat simple : gérer les projets **Python** devenait un véritable parcours du combattant. Entre les environnements virtuels à créer à la main, les fichiers `requirements.txt` souvent bancals et les outils existants comme **pip** ou **pipenv**, il manquait un outil tout-en-un, simple et fiable. C'est là qu'intervient **Sébastien Eustace**, un développeur qui, en 2018, décide de prendre les choses en main et de créer Poetry.

Son idée ? Proposer une alternative qui regroupe le meilleur des deux mondes : la **gestion des dépendances** et des **environnements virtuels**, tout en intégrant des pratiques modernes comme le fichier **pyproject.toml** introduit par **PEP 518**. En quelques années, Poetry a séduit la communauté Python grâce à son approche élégante et efficace.

Aujourd’hui, Poetry est maintenu par une **communauté active** et se positionne comme une **référence** incontournable. Ce succès témoigne d’un besoin clair dans l’écosystème Python : des outils simples qui permettent de se concentrer sur l’essentiel, c’est-à-dire **coder**.

## Fonctionnalités de Poetry

Voici les principales fonctionnalités qui rendent Poetry indispensable :

- **Gestion des dépendances intelligente** : Ajout, suppression et mise à jour des bibliothèques avec gestion automatique des conflits de versions.
- **Fichier `pyproject.toml`** : Centralisation des dépendances, des métadonnées du projet et des configurations de build.
- **Environnements virtuels intégrés** : Création et gestion automatique d’environnements isolés pour chaque projet.
- **Packaging pour PyPI** : Génération et publication de packages prêts à être distribués sur la plateforme PyPI.
- **Versionnement sémantique** : Gestion simplifiée des versions du projet, avec incréments automatiques selon les règles de versionnement sémantique.
- **Support des environnements multiples** : Organisation des dépendances par groupe, selon les besoins (développement, production, tests, etc.).
- **Scripts intégrés** : Automatisation des tâches avec des commandes configurables directement dans le fichier de projet.

Avec ces fonctionnalités, Poetry s'impose comme un outil complet et polyvalent pour tout projet Python.

### Installation

L'installation de Poetry est rapide et accessible, **quel que soit votre système**. Voici un guide détaillé pour vous accompagner **pas à pas**.

### Prérequis

Avant d’installer Poetry, assurez-vous d’avoir :

- **Python 3.10 ou supérieur** : les métadonnées publiées de Poetry 2.5.1 sur PyPI déclarent `requires_python = ">=3.10,<4.0"`. Sur une version antérieure, `pip` refuse l'installation. Vérifiez la vôtre avec :

  ```sh
  python3 --version
  ```

- **Un gestionnaire de téléchargement** : Soit **curl** (pour les commandes shell), soit **pip** (préinstallé avec Python).

### Méthode standard

La manière la plus simple et universelle d’installer Poetry est d'utiliser le script officiel. Exécutez la commande suivante :

=== "Linux, macOS, Windows (WSL)"
    ```sh title="fenêtre terminal"
    curl -sSL https://install.python-poetry.org | python3 -
    ```

=== "Windows (Powershell)"
    ```sh title="fenêtre terminal"
    (Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
    ```

Ce script **télécharge et configure** Poetry pour qu’il soit utilisable sur votre machine. Par défaut, il installe Poetry dans **`~/.local/bin`** sur Linux/MacOS ou **`%APPDATA%\Python\Scripts`** sur **Windows**.

### Vérification de l’installation

Pour vérifier que l’installation s’est bien déroulée, lancez :

Fenêtre de terminal

```sh
poetry --version
```

Si tout fonctionne, vous verrez un message indiquant la version installée de Poetry.

Si la commande `poetry` **n’est pas reconnue**, il se peut que son **emplacement** ne soit pas dans le **PATH** de votre système. Voici comment l’ajouter :

- **Linux/MacOS** : Ajoutez cette ligne dans votre fichier `~/.bashrc` ou `~/.zshrc` :

  ```sh title="Fenêtre de terminal"
  export PATH="$HOME/.local/bin:$PATH"
  ```
  
  Rechargez ensuite votre shell avec :

  ```sh title="Fenêtre de terminal"
  source ~/.bashrc
  ```

- **Windows** : Ajoutez `%APPDATA%\Python\Scripts` au PATH via les paramètres système.

## Utilisation de base

Maintenant que Poetry est **installé**, il est temps de **passer à l’action** et de **découvrir** les bases de son utilisation. Que vous souhaitiez initialiser un projet, ajouter des dépendances, ou gérer vos environnements virtuels, Poetry rend tout cela simple et fluide.

### Initialiser un projet

La première étape pour utiliser Poetry est de créer un projet. Poetry configure tout pour vous, générant un fichier `pyproject.toml` pour centraliser la configuration.

```sh title="Fenêtre de terminal"
poetry init
```

Vous serez guidé à travers une série de questions interactives :

- Nom du projet
- Version initiale
- Description
- Auteur(s)
- Dépendances et compatibilité Python

Si vous préférez sauter les questions, utilisez l’option `--no-interaction` pour une initialisation rapide avec des valeurs par défaut.

### Ajouter des dépendances

Besoin d’ajouter une bibliothèque à votre projet ? Poetry rend cela incroyablement simple. Par exemple, pour installer **Flask** :

```sh title="Fenêtre de terminal"
poetry add flask
Creating virtualenv test-poetry-wuC4HPt9-py3.12 in /home/bob/.cache/pypoetry/virtualenvs
Using version ^3.1.0 for flask

Updating dependencies
Resolving dependencies... (0.4s)

Package operations: 7 installs, 0 updates, 0 removals

  - Installing markupsafe (3.0.2)
  - Installing blinker (1.9.0)
  - Installing click (8.1.7)
  - Installing itsdangerous (2.2.0)
  - Installing jinja2 (3.1.4)
  - Installing werkzeug (3.1.3)
  - Installing flask (3.1.0)

Writing lock file
```

Quelques points à noter :

- Poetry télécharge automatiquement la version compatible la plus récente.
- Les dépendances sont ajoutées au fichier `pyproject.toml`.
- Vous pouvez spécifier une version particulière ou un intervalle, comme `flask@^2.0`.

Pour des dépendances spécifiques à un environnement (par exemple, des outils de développement) :

```sh title="Fenêtre de terminal"
poetry add pytest --group dev

Using version ^8.3.3 for pytest

Updating dependencies
Resolving dependencies... (0.2s)

Package operations: 4 installs, 0 updates, 0 removals

  - Installing iniconfig (2.0.0)
  - Installing packaging (24.2)
  - Installing pluggy (1.5.0)
  - Installing pytest (8.3.3)

Writing lock file
```

Poetry crée un fichier **`poetry.lock`**, qui verrouille les versions exactes des bibliothèques installées pour garantir la reproductibilité.

### Gestion des environnements virtuels

Un des avantages majeurs de Poetry est sa gestion intégrée des environnements virtuels.

- **Activer l’environnement virtuel** :

  ```sh title="Fenêtre de terminal"
  poetry env activate
  ```

  Cette commande affiche, ou lance, la commande d'activation de l'**environnement du projet**. Elle **remplace `poetry shell`**, retiré du cœur de Poetry en **2.x** : la sous-commande n'existe plus, vérifié sur la **2.5.1**. Le plugin `poetry-plugin-shell` la rétablit si vous tenez à l'ancien comportement.

- **Lancer une commande dans l’environnement sans l’activer** :

  ```sh title="Fenêtre de terminal"
  poetry run python script.py
  ```

- **Vérifier où est situé l’environnement virtuel** :

  ```sh title="Fenêtre de terminal"
  poetry env info
  Virtualenv
  Python:         3.12.3
  Implementation: CPython
  Path:           /home/bob/.cache/pypoetry/virtualenvs/test-poetry-wuC4HPt9-py3.12
  Executable:     /home/bob/.cache/pypoetry/virtualenvs/test-poetry-wuC4HPt9-py3.12/bin/python
  Valid:          True

  Base
  Platform:   linux
  OS:         posix
  Python:     3.12.3
  Path:       /usr
  Executable: /usr/bin/python3.12
  ```

Poetry crée automatiquement un environnement virtuel pour chaque projet, sauf si vous le désactivez via :

```sh title="Fenêtre de terminal"
poetry config virtualenvs.create false
```

### Supprimer une dépendance

Pour désinstaller une bibliothèque, utilisez simplement :

```sh title="Fenêtre de terminal"
poetry remove flask
```

Cela met à jour automatiquement les fichiers `pyproject.toml` et `poetry.lock`.

### Mettre à jour les dépendances

Besoin de mettre vos bibliothèques à jour vers les dernières versions compatibles ? Poetry s’en charge :

```sh title="Fenêtre de terminal"
poetry update
```

Pour une bibliothèque spécifique :

```sh title="Fenêtre de terminal"
poetry update flask
```

### Vérifier l’état des dépendances

Pour une vue d’ensemble des bibliothèques installées et de leurs versions :

```sh title="Fenêtre de terminal"
poetry show
```

Vous pouvez également voir les bibliothèques obsolètes avec :

```sh title="Fenêtre de terminal"
poetry show --outdated
```

### Gérer les scripts

Si votre projet comporte des scripts ou des commandes spécifiques, vous pouvez les configurer dans le fichier `pyproject.toml`. Par exemple :

```txt
[tool.poetry.scripts]
# nom_de_commande = "nom_du_package.nom_du_module:nom_de_la_fonction"
run = "mon_projet.main:run"
```

Ensuite, exécutez-les simplement avec :

```sh title="Fenêtre de terminal"
poetry run run
```

Le nom du **script** et la commande `run` se répètent ici, ce qui peut **surprendre** : `poetry run` lance une commande dans l’**environnement du projet**, et `run` est le **nom du script** défini plus haut.

Avec ces **commandes de base**, vous êtes **déjà bien équipé** pour vos projets Python. La suite couvre les **groupes de dépendances**, le **verrouillage** des versions et la **publication** sur PyPI.

## Utilisation avancée de Poetry

Après avoir maîtrisé les **bases** de Poetry, vous pouvez passer à ses **fonctionnalités avancées** : **groupes de dépendances**, contraintes de compatibilité, **verrouillage** par empreinte et publication. Elles prennent leur sens sur un projet à plusieurs, pas sur un script isolé.

### Travailler avec des bibliothèques locales

Lors du développement d’un projet qui dépend d’un autre module local, Poetry peut le gérer facilement :

- Ajouter une dépendance locale :

  ```sh title="Fenêtre de terminal"
  poetry add ../mon_autre_projet
  ```

Cela crée un lien symbolique vers le projet local.

### Gestion avancée des versions

Poetry **facilite** le versionnement grâce à la **commande `version`**, qui suit le **versionnement sémantique** (SemVer). Vous pouvez incrémenter automatiquement les parties majeures, mineures ou correctives de votre version :

```sh title="Fenêtre de terminal"
poetry version patch   # Incrémente 1.0.0 -> 1.0.1
poetry version minor   # Incrémente 1.0.0 -> 1.1.0
poetry version major   # Incrémente 1.0.0 -> 2.0.0
```

Cela met à jour la version dans le fichier `pyproject.toml`.

### Dépendances spécifiques à un environnement

Poetry permet de scinder vos dépendances en groupes, comme **développement**, **tests** ou **production**. Cela vous permet d’éviter d’installer des outils inutiles en production.

- Ajouter une dépendance pour le développement :

  ```sh title="Fenêtre de terminal"
  poetry add black --group dev
  ```

- Installer uniquement un groupe spécifique :

  ```sh title="Fenêtre de terminal"
  poetry install --with dev
  ```

- Ignorer certains groupes, par exemple en production :

  ```sh title="Fenêtre de terminal"
  poetry install --without dev
  ```

### Définir des contraintes de compatibilité

Pour un contrôle précis des versions de vos dépendances, Poetry utilise des opérateurs tels que :

- **^** : Compatible avec cette version (par exemple `^2.0` inclut `2.x` mais pas `3.0`).
- **\~** : Permet les mises à jour dans la même version mineure (par exemple `~2.1` inclut `2.1.x` mais pas `2.2`).

Dans `pyproject.toml`, une contrainte pourrait ressembler à ceci :

```sh title="Fenêtre de terminal"
[tool.poetry.dependencies]
flask = "^2.0"
```

### Verrouillage des versions exactes

Le fichier `poetry.lock` garantit que tous les membres de l’**équipe** utilisent les **mêmes versions** de bibliothèques. Pour synchroniser l'environnement **exactement** sur le lock (et retirer les paquets qui n'y sont plus), utilisez la commande `poetry sync` (qui remplace l'ancien `poetry install --sync`) :

```sh title="Fenêtre de terminal"
poetry sync
```

### Sécuriser la supply chain

Au-delà de la reproductibilité, `poetry.lock` enregistre l'**empreinte (hash)** de chaque paquet : Poetry rejette un artefact qui ne correspond pas, donc **altéré** ou **substitué** sur un miroir compromis. Trois réflexes renforcent cette protection.

**Auditez avant d'installer, pas après.** Un paquet malveillant peut exécuter du code **pendant** l'installation (via `setup.py` d'une archive source) : scanner **après** coup est déjà trop tard. Auditez d'abord le lock, installez ensuite.

```sh title="Fenêtre de terminal"
# Auditer les vulnérabilités connues à partir du lock
pipx run pip-audit
```

**Forcez les wheels** pour éviter toute exécution de code au build. Un wheel est une archive précompilée qui n'exécute rien à l'installation, contrairement à une archive source :

```sh title="Fenêtre de terminal"
poetry config installer.only-binary :all:
```

**Publiez avec un jeton API**, jamais un mot de passe (PyPI ne l'accepte plus) : le nom d'utilisateur est `__token__` et le mot de passe le jeton `pypi-...`.

```sh title="Fenêtre de terminal"
poetry config pypi-token.pypi pypi-XXXXXXXX
```

### Publier un package sur PyPI

Vous souhaitez partager votre projet avec la communauté ? Poetry simplifie le packaging et la publication.

1. **Construire le package** :

   ```sh title="Fenêtre de terminal"
   poetry build
   ```

   Cela génère des fichiers `.tar.gz` et `.whl` prêts à être envoyés sur PyPI.

2. **Publier sur PyPI** avec le **jeton API** configuré plus haut (PyPI n'accepte plus le mot de passe) :

   ```sh title="Fenêtre de terminal"
   poetry publish
   ```

   Testez d'abord sur **TestPyPI** en déclarant le dépôt `poetry config repositories.testpypi https://test.pypi.org/legacy/`, puis `poetry publish -r testpypi`.

### Configurations globales

Poetry propose des options de configuration globale pour personnaliser son comportement. Par exemple, pour désactiver la création d’environnements virtuels globaux :

```sh title="Fenêtre de terminal"
poetry config virtualenvs.create false
```

Vous pouvez voir toutes les configurations en cours avec :

```sh title="Fenêtre de terminal"
poetry config --list
```

### Déboguer avec Poetry

Lorsque des problèmes surviennent, utilisez ces commandes pour obtenir des informations utiles :

- Voir les dépendances et leurs relations :

  ```sh title="Fenêtre de terminal"
  poetry show --tree
  black 24.10.0 The uncompromising code formatter.
  ├── click >=8.0.0
  │   └── colorama *
  ├── mypy-extensions >=0.4.3
  ├── packaging >=22.0
  ├── pathspec >=0.9.0
  └── platformdirs >=2
  flask 3.1.0 A simple framework for building complex web applications.
  ├── blinker >=1.9
  ├── click >=8.1.3
  │   └── colorama *
  ├── itsdangerous >=2.2
  ├── jinja2 >=3.1.2
  │   └── markupsafe >=2.0
  └── werkzeug >=3.1
      └── markupsafe >=2.1.1
  pytest 8.3.3 pytest: simple powerful testing with Python
  ├── colorama *
  ├── iniconfig *
  ├── packaging *
  └── pluggy >=1.5,<2
  ```

- Obtenir des informations sur l’environnement virtuel :

  ```sh title="Fenêtre de terminal"
  poetry env info
  ```

### Utilisation avec Docker

Si vous travaillez avec Docker, intégrez Poetry directement dans vos images :

1. Installez Poetry dans le Dockerfile :

   ```sh title="Fenêtre de terminal"
   RUN pip install --no-cache-dir "poetry==2.5.1"
   ```

   L'**installateur officiel** s'obtient par `curl -sSL https://install.python-poetry.org | python3 -`. Cette forme fait exécuter au conteneur un **script téléchargé à chaud**, sans vérification et **sans version figée** : le build n'est ni **reproductible**, ni auditable. L'installation par **pip avec une version épinglée** donne le même résultat et se rejoue à l'identique.

2. Assurez-vous d’utiliser l’option `--no-root` dans vos commandes pour éviter les conflits liés aux environnements.

Avec ces **fonctionnalités avancées**, Poetry devient un **outil essentiel** pour les **projets Python** complexes ou collaboratifs. Une fois maîtrisé, il simplifie non seulement la gestion des dépendances, mais aussi le développement et la publication de vos applications.

## À retenir

!!! example "A retenir"
    - **Poetry centralise tout** dans `pyproject.toml` : dépendances, métadonnées, build ; Poetry 2.x supporte le format standard **`[project]`** (PEP 621).
    - **`poetry add` / `remove` / `update`** gèrent les dépendances et mettent à jour **`poetry.lock`** (versions exactes + hashes).
    - **`poetry env activate`** remplace `poetry shell` (retiré en 2.x) ; **`poetry run`** lance une commande sans activer.
    - **Les groupes** (`--group dev`) séparent dev, test et production (`poetry install --without dev`).
    - **Supply chain** : auditez le lock **avant** d'installer (`pip-audit`), forcez les **wheels** (`installer.only-binary`) pour éviter l'exécution de code au build.
    - **Publier** se fait avec **`poetry build`** puis **`poetry publish`** authentifié par **jeton API**, jamais par mot de passe.
  