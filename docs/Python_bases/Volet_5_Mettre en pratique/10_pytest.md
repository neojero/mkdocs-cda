---
title: "pytest : écrire et lancer des tests en Python"
description: "Testez votre code Python avec pytest : premier test, assert, options de lancement, paramétrage, fixtures, exceptions et couverture. Le guide pratique du standard."
url: https://blog.stephane-robert.info/docs/developper/programmation/python/tests/pytest/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.1.4
author: Stéphane Robert
publish_date: 2026-07-01T00:00:00.000Z
---

Aller au contenu

Développement medium

# pytest : écrire et lancer des tests en Python

![Photo de Stéphane Robert](/stephane-robert-avatar.png)

[Stéphane Robert ](/docs/equipe/)DevOps Engineer

Mis à jour le 5 juillet 2026 Publié le 1 juillet 2026

Glossaire : activé

50 min de lecture

![logo python](/_astro/logo-python.BBifYTul_ZTiPsy.webp)

**pytest est le framework de test le plus utilisé en [Python](/docs/developper/programmation/python/).** Il permet d'écrire un test avec une simple fonction et le mot-clé **`assert`**, sans classe ni cérémonie. Ce guide part de zéro : **installer** pytest, écrire un **premier test**, le **lancer**, puis monter en puissance avec le **paramétrage**, les **fixtures**, le test des **exceptions** et la **couverture** de code. Tous les exemples ont été exécutés avec **pytest 9.1**.

Il s'adresse aux développeurs qui veulent des **scripts fiables** et à celles et ceux qui intègrent des tests dans un pipeline **CI/CD**. À la différence de [unittest](/docs/developper/programmation/python/tests/unittest-1/), intégré à Python mais plus verbeux, **pytest** privilégie la **concision** : moins de code pour le même résultat, ce qui explique son adoption massive.

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* **Installer** pytest et écrire un premier test avec `assert`.
* **Lancer** vos tests et lire un rapport d'échec.
* **Paramétrer** un test pour couvrir plusieurs cas sans le dupliquer.
* Factoriser la préparation avec des **fixtures**.
* Vérifier qu'une fonction **lève bien une exception**.
* Mesurer la **couverture** de votre code testé.

## Pourquoi pytest plutôt qu'un autre outil

Section intitulée « Pourquoi pytest plutôt qu'un autre outil »

Python fournit déjà **unittest** dans sa bibliothèque standard. Alors pourquoi installer autre chose ? Parce que **pytest** réduit drastiquement le code à écrire. Là où unittest impose une **classe** héritant de `TestCase` et des méthodes comme `assertEqual`, pytest se contente d'une **fonction** et du mot-clé natif **`assert`**. Le même test tient en deux fois moins de lignes et se lit d'un coup d'œil.

pytest apporte aussi un **paramétrage** élégant, un système de **fixtures** puissant pour préparer les données, des **messages d'échec très détaillés** (il montre les valeurs comparées), et un immense écosystème de **plugins** (couverture, tests asynchrones, Django). C'est aujourd'hui le **standard de fait** dans la communauté Python.

## Installer pytest

Section intitulée « Installer pytest »

pytest s'installe dans un [environnement virtuel](/docs/developper/programmation/python/environnements-virtuels/), pour ne pas polluer votre Python système.

* pip
* uv

Fenêtre de terminal

```
pip install pytest
```

Vérifiez l'installation. La sortie doit afficher la version installée :

Fenêtre de terminal

```
pytest --version
# pytest 9.1.1
```

## Écrire et lancer un premier test

Section intitulée « Écrire et lancer un premier test »

Prenons un module à tester, `calculs.py` :

calculs.py

```
def addition(a, b):
    return a + b
```

Le test vit dans un fichier dont le nom **commence par `test_`**, avec une fonction dont le nom commence aussi par **`test_`**. On y utilise le mot-clé **`assert`** :

test\_calculs.py

```
from calculs import addition


def test_addition():
    assert addition(2, 3) == 5
```

Lancez la commande **`pytest`** à la racine du projet. Il **découvre** automatiquement les fichiers et fonctions `test_*` :

Fenêtre de terminal

```
pytest
```

```
========================= test session starts =========================
collected 1 item

test_calculs.py .                                               [100%]

========================== 1 passed in 0.01s ==========================
```

Le point vert signale le test réussi. Cette **découverte automatique** est un des grands conforts de pytest : pas de liste de tests à maintenir.

## Lire un échec

Section intitulée « Lire un échec »

L'intérêt d'un test est de **signaler une régression**. Si `addition` renvoyait un résultat faux, pytest afficherait précisément l'écart :

```
    def test_addition():
>       assert addition(2, 3) == 5
E       assert 6 == 5
E        +  where 6 = addition(2, 3)

test_calculs.py:5: AssertionError
========================== 1 failed in 0.02s ==========================
```

pytest montre la **ligne fautive**, les **valeurs comparées** (`6 == 5`) et **d'où vient** la valeur. Pas besoin d'ajouter des `print()` : le rapport contient déjà l'essentiel pour comprendre.

Quelques options utiles au quotidien :

Fenêtre de terminal

```
pytest -v                 # détaille chaque test (verbose)
pytest -q                 # sortie compacte
pytest test_calculs.py    # un seul fichier
pytest -k addition        # seulement les tests dont le nom contient "addition"
pytest -x                 # s'arrête au premier échec
```

## Couvrir plusieurs cas avec parametrize

Section intitulée « Couvrir plusieurs cas avec parametrize »

Tester `addition` sur une seule paire de valeurs est insuffisant. Plutôt que d'écrire un test par cas, le décorateur **`@pytest.mark.parametrize`** rejoue la même fonction avec plusieurs jeux de données :

```
import pytest

from calculs import addition


@pytest.mark.parametrize("a, b, attendu", [
    (2, 3, 5),
    (-1, 1, 0),
    (0, 0, 0),
])
def test_addition(a, b, attendu):
    assert addition(a, b) == attendu
```

pytest compte alors **trois tests distincts**, un par ligne, et nomme chacun par ses valeurs :

```
test_calculs.py::test_addition[2-3-5] PASSED
test_calculs.py::test_addition[-1-1-0] PASSED
test_calculs.py::test_addition[0-0-0] PASSED
```

Si un cas échoue, vous savez **immédiatement lequel**. C'est la façon idiomatique de couvrir les cas limites sans dupliquer le code.

## Factoriser avec les fixtures

Section intitulée « Factoriser avec les fixtures »

Une **fixture** prépare un contexte réutilisable (des données, une connexion, un fichier temporaire) et l'injecte dans les tests qui en ont besoin. On la déclare avec **`@pytest.fixture`**, et un test la reçoit simplement en la nommant dans ses **paramètres** :

```
import pytest


@pytest.fixture
def utilisateur():
    return {"nom": "Alice", "roles": ["admin"]}


def test_droits_admin(utilisateur):
    assert "admin" in utilisateur["roles"]


def test_nom(utilisateur):
    assert utilisateur["nom"] == "Alice"
```

Chaque test reçoit une **instance fraîche** de la fixture, ce qui garantit leur **indépendance** : un test ne peut pas polluer l'autre. pytest fournit aussi des fixtures intégrées très utiles, comme **`tmp_path`** pour un dossier temporaire propre à chaque test.

## Vérifier qu'une exception est levée

Section intitulée « Vérifier qu'une exception est levée »

Tester le **chemin d'erreur** est aussi important que le cas nominal. Le gestionnaire de contexte **`pytest.raises`** vérifie qu'un bloc lève bien l'exception attendue, et `match` contrôle le message :

```
import pytest

from calculs import diviser


def test_division_par_zero():
    with pytest.raises(ValueError, match="division par zéro"):
        diviser(10, 0)
```

Pour comparer des **nombres flottants**, dont l'égalité stricte est piégeuse, utilisez **`pytest.approx`** :

```
def test_resultat_flottant():
    assert diviser(10, 3) == pytest.approx(3.3333, rel=1e-3)
```

## Mesurer la couverture de code

Section intitulée « Mesurer la couverture de code »

La **couverture** indique quelle part de votre code est réellement exécutée par les tests. Le plugin **`pytest-cov`** l'ajoute à pytest :

Fenêtre de terminal

```
pip install pytest-cov
pytest --cov=calculs --cov-report=term-missing
```

```
Name         Stmts   Miss  Cover   Missing
------------------------------------------
calculs.py       6      0   100%
------------------------------------------
TOTAL            6      0   100%
```

La colonne **`Missing`** liste les lignes **jamais exécutées** par un test, donc non vérifiées.

## Organiser ses tests

Section intitulée « Organiser ses tests »

Sur un vrai projet, on **sépare le code des tests** dans un dossier `tests/` dédié. Les fixtures communes vont dans un fichier **`conftest.py`**, que pytest charge automatiquement pour tout le dossier.

* Répertoiremon\_projet/

  * calculs.py

  * Répertoiretests/

    * conftest.py
    * test\_calculs.py

Ce découpage garde le projet lisible et permet de lancer toute la suite d'une seule commande **`pytest`**. Intégrée dans un pipeline **CI/CD**, cette commande devient un **filet de sécurité** : chaque modification est validée automatiquement avant d'être fusionnée ou déployée.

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

* pytest teste avec une simple **fonction `test_*`** et le mot-clé **`assert`**, sans classe.
* La commande **`pytest`** **découvre** seule les fichiers et fonctions de test.
* En cas d'échec, le rapport montre les **valeurs comparées** et la **ligne fautive**.
* **`@pytest.mark.parametrize`** rejoue un test sur plusieurs cas sans le dupliquer.
* Une **fixture** prépare un contexte réutilisable et **indépendant** entre tests.
* **`pytest.raises`** vérifie les exceptions, **`pytest.approx`** compare les flottants.
* **`pytest-cov`** mesure la couverture, mais 100 % ne garantit pas l'absence de bugs.
* pytest exécute aussi les tests **unittest** : la migration peut être progressive.

## FAQ : pytest en Python

Section intitulée « FAQ : pytest en Python »

Qu'est-ce que pytest et à quoi sert-il ?

pytest est le framework de test le plus utilisé en Python. Il permet d'écrire des tests avec de simples fonctions et le mot-clé assert, sans classe ni configuration. Il sert à vérifier automatiquement que votre code fonctionne, en local comme dans un pipeline CI/CD.

Comment écrire un test avec pytest en Python ?

Créez un fichier dont le nom commence par test\_, avec une fonction dont le nom commence aussi par test\_, puis utilisez le mot-clé assert pour vérifier le résultat. Lancez la commande pytest à la racine : elle découvre et exécute automatiquement tous les tests, sans classe ni configuration.

Quelle différence entre pytest et unittest ?

unittest est intégré à Python et impose des classes héritant de TestCase avec des méthodes comme assertEqual. pytest, à installer, se contente de fonctions et du mot-clé assert, avec des messages d'échec détaillés. pytest exécute aussi les tests unittest existants, ce qui facilite la migration.

Comment lancer un seul test ou filtrer avec pytest ?

Passez le fichier (pytest test\_calculs.py), ou ciblez un test précis avec la syntaxe fichier::fonction. L'option -k filtre par motif de nom (pytest -k addition), -v détaille chaque test, -x arrête au premier échec. Ces options se combinent pour cibler rapidement pendant le développement.

À quoi sert une fixture dans pytest ?

Une fixture, déclarée avec le décorateur pytest.fixture, prépare un contexte réutilisable et l'injecte dans les tests qui la nomment en paramètre. Chaque test reçoit une instance fraîche, ce qui garantit leur indépendance. Les fixtures communes se placent dans conftest.py.

Comment tester qu'une fonction lève une exception avec pytest ?

Utilisez le gestionnaire de contexte pytest.raises autour du code attendu en erreur : with pytest.raises(ValueError). L'argument match vérifie en plus le message par une expression régulière. Le test réussit si l'exception attendue est levée, et échoue si elle ne l'est pas.

Comment mesurer la couverture de code avec pytest ?

Installez le plugin pytest-cov puis lancez pytest --cov=mon\_module --cov-report=term-missing. Le rapport indique le pourcentage de lignes exécutées et lesquelles non. Attention : 100 % de couverture prouve que les lignes sont exécutées, pas que les assertions vérifient le comportement.

## Pour aller plus loin

Section intitulée « Pour aller plus loin »

* [tox : tester sur plusieurs versions](/docs/developper/programmation/python/tests/tox/) : lancer automatiquement pytest sur plusieurs versions de Python.

Soutenez-moi !

---

Powered by [curl.md](https://curl.md)