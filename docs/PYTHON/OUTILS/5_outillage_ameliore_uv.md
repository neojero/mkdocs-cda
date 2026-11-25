---
title: "uv Python : remplacer pip et Poetry (uvx, lockfile, Docker)"
description: "Guide uv (Astral) : installation, migration depuis pip/Poetry, gestion du lockfile (uv.lock), exécution d’outils via uvx et intégration Docker/CI pour des installs très rapides."
url: https://blog.stephane-robert.info/docs/developper/programmation/python/uv/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.1.4
author: Stéphane Robert
publish_date: 2024-11-25T00:00:00.000Z
---

Aller au contenu

Développement medium

# uv Python : remplacer pip et Poetry (uvx, lockfile, Docker)

![Photo de Stéphane Robert](/stephane-robert-avatar.png)

[Stéphane Robert ](/docs/equipe/)DevOps Engineer

Mis à jour le 29 juillet 2026 Publié le 25 novembre 2024

Glossaire : activé

70 min de lecture

![logo uv](/_astro/logo-uv.BNAdqFW7_1vfT66.webp)

**uv est un gestionnaire de paquets et de projets [Python](/docs/developper/programmation/python/) écrit en [Rust](/docs/developper/programmation/rust/) par Astral, 10 à 100 fois plus rapide que pip.** Il remplace à lui seul **pip**, **pip-tools**, **virtualenv**, **[pyenv](/docs/developper/programmation/python/pyenv/)** et **[pipx](/docs/developper/programmation/python/pipx/)** : installation des dépendances, environnements virtuels, versions de Python, **lockfile reproductible** (`uv.lock`) et exécution d'outils. Ce guide, pour développeurs **débutants et intermédiaires**, couvre l'installation, la création de projet, la gestion des dépendances, **`uvx`** et l'intégration **[Docker](/docs/conteneurs/moteurs-conteneurs/docker/)**.

## Le problème : trop d'outils pour gérer Python

Section intitulée « Le problème : trop d'outils pour gérer Python »

Si vous avez déjà travaillé sur un projet Python, vous connaissez probablement ces frustrations :

* **pip est lent** : installer des dépendances prend parfois plusieurs minutes
* **Pas de lock file natif** : impossible de garantir les mêmes versions entre développeurs sans pip-tools ou [poetry](/docs/developper/programmation/python/poetry/)
* **Jongler entre les outils** : pip pour les paquets, virtualenv pour les environnements, pyenv pour les versions Python, pipx pour les outils CLI...
* **Conflits de dépendances** : le fameux "dependency hell" où deux paquets demandent des versions incompatibles

**uv résout tous ces problèmes** avec un seul outil, écrit en Rust, qui est **10 à 100 fois plus rapide que pip**.

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

Ce guide vous accompagne pas à pas pour :

1. **Comprendre pourquoi uv change la donne** face à pip et poetry
2. **Installer uv** sur votre système ([Linux](/docs/admin-serveurs/linux/), macOS, Windows)
3. **Créer votre premier projet** avec une structure propre
4. **Gérer vos dépendances** de façon reproductible avec le lock file
5. **Exécuter des outils CLI** sans polluer votre système (uvx)
6. **Écrire des scripts autonomes** avec leurs dépendances intégrées
7. **Optimiser vos images Docker** avec uv

## Pourquoi choisir uv plutôt que pip ou poetry ?

Section intitulée « Pourquoi choisir uv plutôt que pip ou poetry ? »

Avant de plonger dans l'installation, comprenons ce qui rend uv différent.

### La vitesse : un vrai changement au quotidien

Section intitulée « La vitesse : un vrai changement au quotidien »

Quand vous installez des dépendances avec pip, vous attendez. Sur un projet avec beaucoup de dépendances comme Django ou un projet data science avec pandas, numpy et scikit-learn, l'attente peut durer plusieurs minutes.

Avec uv, la même opération prend quelques secondes. Cette différence vient de plusieurs optimisations :

* **Résolution parallèle** : uv télécharge et analyse plusieurs paquets simultanément
* **Cache intelligent** : les paquets déjà téléchargés sont réutilisés instantanément
* **Code Rust** : pas d'interpréteur Python à démarrer, exécution native

### Un seul outil au lieu de cinq

Section intitulée « Un seul outil au lieu de cinq »

Avant uv, un développeur Python typique devait installer et apprendre plusieurs outils :

* **pip** pour installer des paquets
* **pip-tools** ou **poetry** pour verrouiller les versions
* **virtualenv** ou **venv** pour créer des environnements isolés
* **pyenv** pour gérer plusieurs versions de Python
* **pipx** pour installer des outils CLI globalement

uv remplace tous ces outils. Vous n'avez qu'une seule commande à apprendre, une seule documentation à consulter, et tout fonctionne ensemble de façon cohérente.

## Installation de uv

Section intitulée « Installation de uv »

L'installation de uv est simple et ne nécessite pas Python au préalable. C'est un binaire autonome qui fonctionne immédiatement.

* mise (recommandé)
* Script officiel
* pip
* Homebrew (macOS/Linux)
* Docker

Si vous utilisez [**mise**](/docs/outils/systeme/mise/) pour gérer vos outils, c'est la méthode la plus propre : le binaire est téléchargé et vérifié, sans exécuter de script distant, et la version est épinglée par projet.

Fenêtre de terminal

```
mise use -g uv@latest
```

`mise which uv` confirme le chemin du binaire installé. Cette méthode évite le pipe vers le shell tout en gardant uv à jour.

### Vérifier l'installation

Section intitulée « Vérifier l'installation »

Une fois installé, vérifiez que uv fonctionne :

Fenêtre de terminal

```
uv --version
```

Vous devriez voir quelque chose comme `uv 0.11.x` (ou plus récent). Si vous obtenez `command not found`, vérifiez que le dossier d'installation est dans votre PATH.

## Gérer plusieurs versions de Python

Section intitulée « Gérer plusieurs versions de Python »

Un problème courant en Python : votre projet nécessite Python 3.11, mais votre système a Python 3.9. Ou vous travaillez sur plusieurs projets qui demandent des versions différentes.

Traditionnellement, on utilisait **pyenv** pour gérer ça. Avec uv, plus besoin d'un outil séparé : uv télécharge et gère les versions Python pour vous.

### Voir les versions disponibles

Section intitulée « Voir les versions disponibles »

Commencez par lister ce qui est disponible sur votre système et ce que uv peut télécharger :

Fenêtre de terminal

```
uv python list
```

La sortie montre deux types d'entrées :

```
cpython-3.13.0-linux-x86_64-gnu    <download available>   # Peut être téléchargé
cpython-3.12.3-linux-x86_64-gnu    /usr/bin/python3.12    # Déjà installé
cpython-3.11.10-linux-x86_64-gnu   <download available>   # Peut être téléchargé
```

uv détecte automatiquement les versions Python déjà présentes sur votre système (installées par le gestionnaire de paquets de votre OS, par exemple). Les versions marquées `<download available>` peuvent être installées par uv.

### Installer une version spécifique

Section intitulée « Installer une version spécifique »

Supposons que votre projet nécessite Python 3.11 et que vous ne l'avez pas. Installez-le simplement :

Fenêtre de terminal

```
uv python install 3.11
```

uv télécharge une version précompilée depuis le registre Python. C'est beaucoup plus rapide que de compiler depuis les sources comme le fait pyenv.

### Fixer la version pour un projet

Section intitulée « Fixer la version pour un projet »

Pour garantir que tous les développeurs utilisent la même version de Python, fixez-la dans le projet :

Fenêtre de terminal

```
cd mon-projet
uv python pin 3.11
```

Cette commande crée un fichier `.python-version` contenant simplement `3.11`. Quand quelqu'un clone le projet et exécute `uv sync` ou `uv run`, uv utilise automatiquement cette version (et la télécharge si nécessaire).

C'est un fichier standard reconnu aussi par pyenv et d'autres outils, donc même si vos collègues n'utilisent pas uv, ils sauront quelle version utiliser.

## Créer et structurer un projet

Section intitulée « Créer et structurer un projet »

Maintenant que uv est installé, créons un vrai projet Python. uv génère une structure de fichiers propre et moderne.

### Votre premier projet avec uv

Section intitulée « Votre premier projet avec uv »

La commande **`uv init`** crée l'ossature du projet mais ne construit **pas** l'environnement virtuel : celui-ci n'apparaît qu'au premier `uv run` ou `uv sync`. Les trois étapes ci-dessous partent d'un dossier vide et se terminent sur une exécution réussie.

1. **Créer le projet**

   Placez-vous dans le dossier où vous rangez vos projets et lancez :

   Fenêtre de terminal

   ```
   uv init mon-projet
   cd mon-projet
   ```

   uv crée cette structure :

   ```
   mon-projet/
   ├── pyproject.toml    # Configuration du projet et dépendances
   ├── README.md         # Documentation
   ├── .python-version   # Version Python à utiliser
   └── main.py           # Script d'exemple
   ```

2. **Comprendre pyproject.toml**

   Ce fichier centralise le nom du projet, sa version et la liste de ses dépendances. Regardons son contenu :

   Fenêtre de terminal

   ```
   cat pyproject.toml
   ```

   ```
   [project]
   name = "mon-projet"
   version = "0.1.0"
   description = "Add your description here"
   readme = "README.md"
   requires-python = ">=3.11"
   dependencies = []
   ```

   Le fichier `pyproject.toml` est un standard Python (PEP 621) que comprennent pip, poetry, et uv. Vos dépendances seront listées dans `dependencies`.

3. **Tester que tout fonctionne**

   Exécutez le script d'exemple :

   Fenêtre de terminal

   ```
   uv run main.py
   ```

   Vous devriez voir `Hello from mon-projet!`. uv a créé automatiquement l'environnement virtuel et exécuté le script dedans.

### Quel type de projet choisir ?

Section intitulée « Quel type de projet choisir ? »

uv propose trois templates selon ce que vous construisez :

**Application simple** (par défaut), pour un script ou un service :

Fenêtre de terminal

```
uv init mon-script
```

C'est le choix pour la plupart des cas : un outil en ligne de commande, un bot, un service web, etc.

**Application packagée**, pour une application à distribuer :

Fenêtre de terminal

```
uv init --package mon-app
```

Crée une structure avec un dossier `src/` et un système de build. Utile si vous voulez installer votre application comme un paquet ou la publier.

**Bibliothèque**, pour un package à publier sur PyPI :

Fenêtre de terminal

```
uv init --lib ma-lib
```

Similaire à `--package`, mais configuré pour être importé par d'autres projets plutôt qu'exécuté directement.

## Gérer les dépendances de votre projet

Section intitulée « Gérer les dépendances de votre projet »

Les dépendances sont les bibliothèques externes dont votre code a besoin. Par exemple, si vous faites des requêtes HTTP, vous utiliserez probablement `requests`. Si vous faites du web, peut-être `flask` ou `fastapi`.

### Ajouter une dépendance

Section intitulée « Ajouter une dépendance »

Pour ajouter une bibliothèque à votre projet :

Fenêtre de terminal

```
uv add requests
```

Que se passe-t-il ? uv fait trois choses :

1. **Télécharge** le paquet et ses sous-dépendances
2. **Met à jour** `pyproject.toml` avec la nouvelle dépendance
3. **Génère/met à jour** `uv.lock` avec les versions exactes

Vous verrez `requests` apparaître dans votre `pyproject.toml` :

```
[project]
dependencies = [
    "requests>=2.32.0",
]
```

### Dépendances de développement

Section intitulée « Dépendances de développement »

Certaines dépendances ne sont utiles que pendant le développement : les outils de test, les linters, les formateurs de code. Elles ne doivent pas être installées en production.

uv les distingue avec l'option `--dev` :

Fenêtre de terminal

```
uv add --dev pytest ruff mypy
```

Ces dépendances apparaissent dans une section séparée et ne seront pas installées quand vous déployez en production avec `uv sync --no-dev`.

### Spécifier une version

Section intitulée « Spécifier une version »

Parfois vous avez besoin d'une version précise, par exemple pour éviter un bug ou assurer la compatibilité :

Fenêtre de terminal

```
# Au moins la version 2.28
uv add 'requests>=2.28'

# Exactement cette version
uv add 'requests==2.28.0'

# Entre deux versions
uv add 'requests>=2.28,<3.0'
```

### Supprimer une dépendance

Section intitulée « Supprimer une dépendance »

Pour retirer une dépendance devenue inutile :

Fenêtre de terminal

```
uv remove requests
```

uv met à jour `pyproject.toml`, `uv.lock`, et désinstalle le paquet de l'environnement.

### Synchroniser l'environnement avec uv sync

Section intitulée « Synchroniser l'environnement avec uv sync »

La commande `uv sync` est fondamentale. Elle garantit que votre environnement correspond exactement à ce qui est déclaré dans `uv.lock` :

Fenêtre de terminal

```
uv sync
```

Concrètement, `uv sync` :

* Crée l'environnement virtuel `../../../.venv` s'il n'existe pas
* Installe les dépendances aux versions exactes du lock file
* **Supprime** les paquets qui ne sont plus déclarés

C'est la commande à lancer quand vous clonez un projet ou après un `git pull` qui a modifié les dépendances.

### Mettre à jour les dépendances

Section intitulée « Mettre à jour les dépendances »

`uv add` et `uv sync` respectent les versions déjà verrouillées : ils ne font **jamais** monter une dépendance d'eux-mêmes. Pour récupérer des versions plus récentes, il faut demander explicitement une **relecture des contraintes** avec `uv lock --upgrade`, qui recalcule tout le graphe dans les limites fixées par `pyproject.toml`. L'option `--upgrade-package` limite ce recalcul à un seul paquet, ce qui évite d'embarquer des dizaines de changements non désirés dans la même revue de code.

Fenêtre de terminal

```
# Regénérer le lock file
uv lock --upgrade

# Mettre à jour un paquet spécifique
uv lock --upgrade-package requests
```

### Dépendances conditionnelles

Section intitulée « Dépendances conditionnelles »

Pour installer un paquet uniquement sur certaines plateformes :

Fenêtre de terminal

```
uv add 'pywin32; sys_platform == "win32"'
uv add 'uvloop; sys_platform != "win32"'
```

### Auditer les vulnérabilités avec uv audit

Section intitulée « Auditer les vulnérabilités avec uv audit »

Depuis **uv 0.11**, la commande **`uv audit`** vérifie si vos dépendances (celles du `uv.lock`) contiennent des **vulnérabilités connues**, à la manière de `pip-audit`. C'est un réflexe utile avant de livrer.

Fenêtre de terminal

```
uv audit
```

La sortie résume les paquets analysés et les failles éventuelles :

```
Resolved 12 packages in 0.90ms
Found no known vulnerabilities and no adverse project statuses in 11 packages
```

## Exécution de commandes avec uv run

Section intitulée « Exécution de commandes avec uv run »

`uv run` exécute une commande dans l'environnement du projet :

Fenêtre de terminal

```
# Exécuter un script
uv run python script.py

# Lancer un module
uv run python -m http.server

# Exécuter un outil installé en dépendance dev
uv run pytest
uv run ruff check .
```

### Scripts personnalisés

Section intitulée « Scripts personnalisés »

Définissez des raccourcis dans `pyproject.toml` :

```
[tool.uv.scripts]
serve = "python -m http.server"
test = "pytest -v"
lint = "ruff check ."
format = "ruff format ."
```

Puis exécutez-les :

Fenêtre de terminal

```
uv run serve
uv run test
```

## Exécuter des outils sans les installer avec uvx

Section intitulée « Exécuter des outils sans les installer avec uvx »

Il y a des outils Python que vous utilisez occasionnellement : un formateur de code pour un projet ponctuel, un générateur de documentation, un outil de migration. Les installer globalement encombre votre système et crée des conflits de versions.

**uvx** résout ce problème. Il télécharge l'outil, l'exécute, et le garde en cache pour la prochaine fois. Rien n'est installé globalement.

### Exemple concret

Section intitulée « Exemple concret »

Vous voulez formater du code Python avec Black, mais vous ne l'avez pas installé :

Fenêtre de terminal

```
uvx black mon_fichier.py
```

La première fois, uvx télécharge Black. Les fois suivantes, il utilise le cache et l'exécution est instantanée.

### Utiliser une version spécifique

Section intitulée « Utiliser une version spécifique »

Vous pouvez demander une version précise avec `@` :

Fenêtre de terminal

```
uvx ruff@0.5.0 check .
```

C'est utile pour reproduire exactement le comportement d'une CI ou comparer le résultat entre deux versions.

### Quand le nom du paquet diffère de la commande

Section intitulée « Quand le nom du paquet diffère de la commande »

Parfois le nom du paquet PyPI n'est pas le même que la commande. Par exemple, le paquet `httpie` fournit la commande `http`. Utilisez `--from` :

Fenêtre de terminal

```
uvx --from httpie http GET https://httpbin.org/get
```

### Outils courants à utiliser avec uvx

Section intitulée « Outils courants à utiliser avec uvx »

Voici quelques outils que vous pouvez lancer sans les installer :

Fenêtre de terminal

```
# Formater du code
uvx black .
uvx isort .

# Analyser la qualité du code
uvx ruff check .
uvx mypy .

# Générer un projet depuis un template
uvx cookiecutter gh:user/mon-template

# Servir de la documentation
uvx mkdocs serve
```

## Scripts avec dépendances inline

Section intitulée « Scripts avec dépendances inline »

uv permet de définir les dépendances **directement dans un script Python**, sans projet ni `pyproject.toml`. Idéal pour les scripts autonomes.

### Syntaxe

Section intitulée « Syntaxe »

Les dépendances se déclarent dans un **bloc de commentaires normalisé** par la PEP 723, délimité par `# /// script` et `# ///`. uv lit ce bloc avant de lancer le script et fabrique à la volée un environnement isolé qui les contient. La ligne `#!/usr/bin/env -S uv run` rend le fichier directement exécutable : l'option `-S` d'`env` est indispensable pour que `uv run` soit traité comme deux arguments et non comme un nom de commande unique.

```
#!/usr/bin/env -S uv run
# /// script
# requires-python = ">=3.11"
# dependencies = [
#   "requests",
#   "rich",
# ]
# ///

import requests
from rich import print

response = requests.get("https://httpbin.org/get")
print(response.json())
```

### Exécution

Section intitulée « Exécution »

Deux façons de lancer le script : le rendre **exécutable** pour profiter de la ligne shebang, ou passer par `uv run` qui fonctionne même sans bit d'exécution. Dans les deux cas, l'environnement est construit à la volée et **rien n'est installé** dans le Python système.

Fenêtre de terminal

```
# Rendre exécutable
chmod +x mon_script.py

# Exécuter (uv installe les dépendances automatiquement)
./mon_script.py
# ou
uv run mon_script.py
```

### Exemple avancé

Section intitulée « Exemple avancé »

Le format tient aussi avec des dépendances lourdes. Le script ci-dessous interroge l'API GitHub et met en forme les cinq dernières versions de uv, en s'appuyant sur **pandas** et **tabulate** sans qu'aucun de ces paquets ne soit installé sur la machine. Le premier lancement paie le téléchargement, les suivants repartent du cache.

```
#!/usr/bin/env -S uv run
# /// script
# requires-python = ">=3.11"
# dependencies = [
#   "httpx",
#   "pandas",
#   "tabulate",
# ]
# ///

import httpx
import pandas as pd

# Récupérer des données
response = httpx.get("https://api.github.com/repos/astral-sh/uv/releases")
releases = response.json()

# Créer un DataFrame
df = pd.DataFrame([
    {"version": r["tag_name"], "date": r["published_at"][:10]}
    for r in releases[:5]
])

print(df.to_markdown(index=False))
```

## Utiliser uv dans Docker

Section intitulée « Utiliser uv dans Docker »

Les builds Docker Python sont souvent lents : pip télécharge et installe les dépendances à chaque build, même si rien n'a changé. Avec uv, les builds sont beaucoup plus rapides, et on peut optimiser le cache Docker.

### Pourquoi uv change tout pour Docker

Section intitulée « Pourquoi uv change tout pour Docker »

Deux avantages majeurs :

1. **Vitesse** : uv installe les dépendances en quelques secondes au lieu de minutes
2. **Cache Docker optimisé** : en copiant `uv.lock` avant le code source, Docker réutilise le cache tant que les dépendances ne changent pas

### Exemple de Dockerfile optimisé

Section intitulée « Exemple de Dockerfile optimisé »

Voici un Dockerfile qui tire parti de ces avantages :

```
# Étape 1 : Construction
FROM python:3.12-slim AS builder

# Récupérer le binaire uv depuis l'image officielle
# Pas besoin de l'installer avec pip !
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/uv

WORKDIR /app

# Copier SEULEMENT les fichiers de dépendances d'abord
# Astuce : si le code change mais pas les dépendances,
# Docker réutilise cette couche en cache
COPY pyproject.toml uv.lock ./

# Installer les dépendances (sans le code source)
# --frozen : échoue si uv.lock n'est pas à jour (sécurité)
# --no-dev : pas de dépendances de développement en production
RUN uv sync --frozen --no-dev --no-install-project

# Maintenant copier le code source
COPY src ./src

# Installer le projet lui-même
RUN uv sync --frozen --no-dev

# Étape 2 : Image finale (plus légère)
FROM python:3.12-slim@sha256:57cd7c3a7a273101a6485ba99423ee568157882804b1124b4dd04266317710de

WORKDIR /app

# Copier uniquement l'environnement virtuel, pas uv ni les sources
COPY --from=builder /app/.venv /app/.venv

# Ajouter l'environnement au PATH
ENV PATH="/app/.venv/bin:$PATH"

CMD ["python", "-m", "mon_app"]
```

### Comprendre les options importantes

Section intitulée « Comprendre les options importantes »

**`--frozen`** fait échouer le build si `uv.lock` n'est pas synchronisé avec `pyproject.toml`. C'est une sécurité : vous savez exactement ce qui est installé.

**`--no-dev`** exclut pytest, ruff et autres outils de développement. Votre image de production est plus légère et plus sécurisée.

**`--no-install-project`** dans la première commande `uv sync` installe uniquement les dépendances, pas votre code. Cela maximise l'utilisation du cache Docker.

## Migration depuis pip ou poetry

Section intitulée « Migration depuis pip ou poetry »

Passer à uv ne demande pas de réécrire le projet : le format `pyproject.toml` est un **standard commun** aux trois outils, et uv sait aussi consommer un `requirements.txt` classique. La migration consiste donc surtout à produire un `uv.lock` et à retirer l'ancien fichier de verrouillage. Prévoyez de lancer la suite de tests juste après : les versions résolues par uv peuvent différer de celles que pip avait installées, faute de contraintes explicites dans l'ancien projet.

### Depuis pip + requirements.txt

Section intitulée « Depuis pip + requirements.txt »

Un `requirements.txt` n'est qu'une liste de contraintes, sans notion de dépendance directe ou transitive. Le réinjecter via `uv add` reconstruit un `pyproject.toml` propre ; le mode compatibilité `uv pip install` reste utile pour un dépannage rapide, mais il ne produit **aucun lockfile**.

Fenêtre de terminal

```
# Initialiser le projet
uv init

# Importer les dépendances existantes
uv add $(cat requirements.txt | grep -v '^#' | tr '\n' ' ')

# Ou utiliser le mode compatibilité pip
uv pip install -r requirements.txt
```

### Depuis poetry

Section intitulée « Depuis poetry »

Le projet ayant déjà un `pyproject.toml`, un simple `uv sync` suffit à résoudre les dépendances et à écrire un `uv.lock`. Le `poetry.lock` existant est **ignoré**, pas converti.

Fenêtre de terminal

```
# uv lit directement pyproject.toml de poetry
uv sync
```

uv comprend le format `pyproject.toml` de poetry et génère son propre `uv.lock`.

## Construction et distribution

Section intitulée « Construction et distribution »

Publier un paquet Python suppose de produire deux artefacts : une **wheel** (archive précompilée, installée sans exécuter de code) et une **distribution source** (archive `.tar.gz` contenant le code et le script de build). uv sait générer les deux, et déclenche pour cela le backend de build déclaré dans `pyproject.toml`. Cette section ne concerne que les projets créés avec `--package` ou `--lib` : une application simple n'a pas de configuration de build.

### Construire le projet

Section intitulée « Construire le projet »

Sans option, `uv build` produit les **deux formats** dans un dossier `dist/` créé au besoin.

Fenêtre de terminal

```
uv build
```

Génère dans `dist/` :

```
dist/
├── mon_projet-0.1.0-py3-none-any.whl
└── mon_projet-0.1.0.tar.gz
```

### Options de build

Section intitulée « Options de build »

Deux drapeaux permettent de ne produire qu'un seul artefact, par exemple quand la CI répartit les formats sur des jobs différents.

Fenêtre de terminal

```
# Distribution source uniquement
uv build --sdist

# Wheel uniquement
uv build --wheel
```

## Espaces de travail (monorepo)

Section intitulée « Espaces de travail (monorepo) »

Pour les projets avec plusieurs packages liés, uv supporte les **workspaces** (inspiré de Cargo).

### Configuration

Section intitulée « Configuration »

Dans le `pyproject.toml` racine :

```
[tool.uv.workspace]
members = ["packages/*"]
exclude = ["packages/experimental"]
```

### Dépendances entre membres

Section intitulée « Dépendances entre membres »

Déclarer un package interne dans `dependencies` ne suffit pas : uv irait le chercher sur PyPI. La table **`[tool.uv.sources]`** redirige la résolution vers le membre local du workspace, ce qui permet de travailler sur les deux packages en même temps sans publier ni réinstaller.

```
[project]
dependencies = ["mon-package-interne"]

[tool.uv.sources]
mon-package-interne = { workspace = true }
```

## Résoudre les problèmes courants

Section intitulée « Résoudre les problèmes courants »

Quatre pannes couvrent la quasi-totalité des tickets sur uv : un **PATH** mal configuré, un **lockfile désynchronisé**, un **conflit de versions** et un **cache abîmé**. Aucune n'exige de réinstaller l'outil. Le réflexe commun consiste à relire le message complet, uv nommant systématiquement le paquet ou le fichier en cause.

### "uv: command not found"

Section intitulée « "uv: command not found" »

Le système ne trouve pas uv. Le binaire est probablement installé mais pas dans votre PATH.

**Solution** : Ajoutez le dossier d'installation au PATH. Si vous avez utilisé le script officiel :

Fenêtre de terminal

```
export PATH="$HOME/.local/bin:$PATH"
```

Ajoutez cette ligne à votre `~/.bashrc` ou `~/.zshrc` pour que ce soit permanent.

### "Lock file is not up to date"

Section intitulée « "Lock file is not up to date" »

Le fichier `uv.lock` ne correspond plus à `pyproject.toml`. Quelqu'un a probablement modifié les dépendances sans régénérer le lock.

**Solution** : Régénérez le lock file :

Fenêtre de terminal

```
uv lock
```

Puis commitez le nouveau `uv.lock`.

### Conflits de versions

Section intitulée « Conflits de versions »

Deux dépendances demandent des versions incompatibles d'un même paquet.

**Solution** : Essayez de mettre à jour toutes les dépendances vers leurs dernières versions compatibles :

Fenêtre de terminal

```
uv lock --upgrade
```

Si le conflit persiste, uv affiche quels paquets sont en conflit. Vous devrez peut-être choisir une version différente d'une de vos dépendances directes.

### Le cache semble corrompu

Section intitulée « Le cache semble corrompu »

Rarement, le cache de uv peut se corrompre (coupure pendant un téléchargement, par exemple).

**Solution** : Videz le cache et recommencez :

Fenêtre de terminal

```
uv cache clean
uv sync
```

### Commandes utiles pour diagnostiquer

Section intitulée « Commandes utiles pour diagnostiquer »

Trois commandes couvrent l'essentiel du diagnostic. **`uv tree`** est la plus utile en cas de conflit : elle affiche le graphe complet et montre quel paquet direct tire la sous-dépendance problématique.

Fenêtre de terminal

```
# Voir la version de uv et où il est installé
uv --version
which uv

# Voir l'arbre complet des dépendances
# (utile pour comprendre d'où vient une sous-dépendance)
uv tree

# Lister ce qui est installé dans l'environnement
uv pip list
```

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

1. **uv remplace pip, pip-tools, virtualenv, pyenv et pipx** en un seul outil
2. **10-100x plus rapide** que pip grâce à Rust et au cache intelligent
3. **`uv sync`** installe exactement ce qui est dans `uv.lock`
4. **`uvx`** exécute des outils CLI sans les installer globalement
5. **Scripts inline** avec `# /// script` pour des scripts autonomes
6. **Docker** : copier le binaire depuis `ghcr.io/astral-sh/uv:latest`
7. **Migration facile** depuis pip ou poetry

## FAQ : questions fréquentes

Section intitulée « FAQ : questions fréquentes »

Les réponses courtes ci-dessous couvrent les questions les plus recherchées sur **uv**. Les commandes sont testées sur **uv 0.11**.

C'est quoi uv en Python ?

uv est un gestionnaire de paquets et de projets Python écrit en Rust par Astral, 10 à 100 fois plus rapide que pip. Il remplace à lui seul pip, pip-tools, virtualenv, pyenv et pipx : dépendances, environnements virtuels, versions de Python, lockfile et exécution d'outils.

Comment installer uv ?

La méthode la plus propre est un gestionnaire d'outils : mise use -g uv\@latest, ou brew install uv sur macOS. uv est un binaire autonome qui ne nécessite pas Python au préalable. Vérifiez avec uv --version. Évitez le pipe curl vers le shell quand vous pouvez utiliser un gestionnaire de paquets.

Quelle est la différence entre uv et pip ?

pip installe des paquets dans un environnement. uv couvre tout le cycle : dépendances, environnements virtuels, versions de Python, lockfile reproductible et outils CLI, le tout 10 à 100 fois plus vite grâce à Rust. uv garde une compatibilité pip via uv pip install.

Quelle différence entre uv run et uvx ?

uv run exécute une commande dans l'environnement de votre projet, avec accès aux dépendances de pyproject.toml. uvx crée un environnement isolé et temporaire pour lancer un outil ponctuel (comme black ou ruff) sans l'installer ni voir les dépendances du projet.

À quoi sert le fichier uv.lock ?

uv.lock enregistre les versions exactes de toutes les dépendances, y compris les sous-dépendances. Il garantit que les développeurs, la CI et la production installent exactement les mêmes versions. On le génère avec uv add ou uv lock, et on le versionne avec Git.

Comment migrer de pip ou Poetry vers uv ?

Depuis pip, faites uv init puis uv pip install -r requirements.txt (ou uv add). Depuis Poetry, uv lit le pyproject.toml existant : lancez uv sync pour générer uv.lock, puis supprimez poetry.lock car les deux formats de lock sont incompatibles.

## Pour aller plus loin

Section intitulée « Pour aller plus loin »

* [Ruff : linter et formateur](/docs/developper/programmation/python/ruff/) : L'autre outil d'Astral, dédié au linting et au formatage.
* [Publier un paquet sur PyPI](/docs/developper/programmation/python/packaging-pypi/) : Construire et diffuser le projet que uv maintient sous verrou.
* [tox : tester sur plusieurs versions](/docs/developper/programmation/python/tests/tox/) : Valider le projet sur chaque version de Python que uv sait installer.

Soutenez-moi !

---

Powered by [curl.md](https://curl.md)