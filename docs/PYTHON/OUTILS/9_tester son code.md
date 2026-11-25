---
title: "Tester son code Python : unittest, pytest et TDD"
description: "Apprenez à tester votre code Python : pourquoi tester, types de tests, TDD, et les outils unittest et pytest. Le point de départ pour des projets fiables."
url: https://blog.stephane-robert.info/docs/developper/programmation/python/tests/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.1.4
author: Stéphane Robert
publish_date: 2024-11-03T00:00:00.000Z
---

Aller au contenu

Développement medium

# Tester son code Python : unittest, pytest et TDD

![Photo de Stéphane Robert](/stephane-robert-avatar.png)

[Stéphane Robert ](/docs/equipe/)DevOps Engineer

Mis à jour le 21 septembre 2026 Publié le 3 novembre 2024

Glossaire : activé

20 min de lecture

![logo python](/_astro/logo-python.BBifYTul_ZTiPsy.webp)

**Tester son code [Python](/docs/developper/programmation/python/), c'est vérifier automatiquement qu'il fait ce qu'on attend, et qu'il continue à le faire après chaque modification.** Un **test automatisé** est un petit programme qui exécute votre code avec des entrées connues et compare le résultat à la valeur attendue. Cette page pose les bases : **pourquoi** tester, les grands **types de tests**, la méthode **TDD**, et les deux outils phares, **unittest**, intégré à Python, et **pytest**, de très loin le plus répandu dans l'écosystème. Elle sert de point d'entrée vers les guides pratiques.

Elle s'adresse aux débutants qui n'ont jamais écrit de test comme à celles et ceux qui veulent intégrer les tests dans un pipeline **CI/CD**. Les **tests automatisés** agissent comme des fondations : ils garantissent que votre code fonctionne dès le départ et **reste stable** après chaque changement, sans repasser tout à la main.

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* **Pourquoi** les tests automatisés sont indispensables, en développement comme en [DevOps](/docs/devops/fondamentaux/).
* Distinguer les **types de tests** : unitaires, intégration, fonctionnels.
* Le principe du **TDD** (développement piloté par les tests).
* Choisir entre **unittest** et **pytest** selon votre contexte.
* Par où **continuer** pour écrire vos premiers tests.

## L'importance des tests dans le DevOps

Section intitulée « L'importance des tests dans le DevOps »

Dans un environnement **DevOps**, les tests ne sont pas seulement une étape du développement, mais un élément central du processus. Pourquoi ? Parce que l'un des piliers du DevOps est de livrer des applications rapidement et de manière fiable. Sans tests solides, chaque modification de code devient une prise de risque.

### Pourquoi les tests sont essentiels en DevOps

Section intitulée « Pourquoi les tests sont essentiels en DevOps »

1. **Détection rapide des erreurs** Les tests automatisés permettent d’identifier les bugs dès les premières phases de développement, avant qu'ils ne se propagent aux environnements de staging ou, pire, de production. Une erreur détectée tôt coûte toujours moins cher à corriger.

2. **Sécurité des déploiements continus** Dans un pipeline **CI/CD** (Intégration Continue / Déploiement Continu), chaque commit de code déclenche une série de tests automatisés. Ces tests agissent comme une vérification systématique pour s’assurer que la nouvelle version est stable et fonctionnelle avant qu’elle ne soit déployée.

3. **Confiance dans les modifications** Les développeurs sont souvent réticents à modifier du code critique par peur d’introduire des bugs. Une suite de tests complète et fiable supprime cette incertitude, car elle garantit que chaque modification est validée automatiquement.

4. **Réduction des interventions manuelles** Tester manuellement est non seulement fastidieux, mais aussi sujet aux erreurs. Les tests automatisés réduisent ces efforts humains tout en assurant une couverture uniforme.

### Les tests dans le workflow DevOps

Section intitulée « Les tests dans le workflow DevOps »

Un bon pipeline DevOps intègre plusieurs types de tests pour garantir une qualité constante :

* **Tests unitaires** : Vérifient que chaque fonction ou module individuel fonctionne correctement.
* **Tests d’intégration** : Assurent que les différents modules interagissent bien ensemble.
* **Tests de bout en bout (E2E)** : Simulent les scénarios réels pour valider l’expérience utilisateur globale.

Ces tests sont exécutés automatiquement à chaque exécution du pipeline, réduisant ainsi le risque d’introduire des régressions ou des problèmes inattendus.

## Les bases des tests logiciels

Section intitulée « Les bases des tests logiciels »

Quand on parle de **tests logiciels**, on évoque une méthode simple, mais redoutablement efficace pour valider que votre code fonctionne comme prévu. Mais attention, il ne s'agit pas uniquement de s'assurer que "ça marche". Les tests permettent aussi de garantir que tout continuera à fonctionner même après avoir modifié ou étendu votre code.

### Les différents types de test

Section intitulée « Les différents types de test »

Les tests peuvent être divisés en plusieurs catégories. Voici les plus courants :

1. **Tests unitaires** Ce sont les tests les plus simples. Ils se concentrent sur une petite unité de code, comme une fonction ou une méthode. Par exemple, si vous avez une fonction qui additionne deux nombres, vous testerez qu’elle renvoie bien 4 pour 2 + 2.

2. **Tests d'intégration** Ils vérifient que plusieurs composants de votre code fonctionnent bien ensemble. Par exemple, tester qu’une fonction interagit correctement avec une base de données.

3. **Tests fonctionnels** Ces tests évaluent une fonctionnalité complète telle qu'elle serait utilisée par un utilisateur. Par exemple, vérifier qu’un formulaire de connexion accepte les bons identifiants et rejette les mauvais.

### Pourquoi préférer les tests automatisés ?

Section intitulée « Pourquoi préférer les tests automatisés ? »

Si tester à la main peut sembler plus rapide au début, imaginez devoir refaire ces vérifications chaque fois que vous modifiez votre code. Ça devient vite une perte de temps énorme. Les tests automatisés, eux, peuvent être relancés des centaines de fois sans effort, garantissant que votre code reste fonctionnel sans vous épuiser.

Section intitulée « Comment débuter ? »

Tester, c’est comme apprendre à cuisiner : il vaut mieux commencer par des recettes simples. Voici quelques principes à garder en tête :

* **Un test = un objectif précis**. Ne testez pas tout en même temps.
* **Gardez vos tests clairs et indépendants**. Si un test échoue, vous saurez exactement d’où vient le problème.
* **Soyez méthodique**. Testez les cas normaux, les erreurs possibles et même les scénarios absurdes.

Les tests logiciels sont une forme d'**assurance** : ils protègent votre code et permettent de le modifier sans crainte. L'effort initial est vite rentabilisé dès qu'un projet grossit ou qu'une équipe travaille dessus.

## Le Test-Driven Development (TDD) : une philosophie de développement

Section intitulée « Le Test-Driven Development (TDD) : une philosophie de développement »

Si je devais vous parler d'une méthode qui change complètement la façon d'aborder le développement logiciel, ce serait le **Test-Driven Development (TDD)**. Cette approche, largement adoptée par les développeurs soucieux de la qualité, consiste à écrire les tests **avant même** d’écrire le code. Oui, vous avez bien lu : avant de coder quoi que ce soit.

### Qu’est-ce que le TDD ?

Section intitulée « Qu’est-ce que le TDD ? »

Le **TDD**, ou **développement piloté par les tests**, repose sur un cycle simple mais puissant : écrire un test, écrire juste assez de code pour que le test passe, puis améliorer le code tout en vérifiant que le test reste valide. Ce processus, souvent appelé *Red-Green-Refactor*, est au cœur de cette méthode.

1. **Red** : Vous commencez par écrire un test qui échoue (normal, le code n’existe pas encore). L’échec confirme que le test est bien en place et détecte l’absence de la fonctionnalité.

2. **Green** : Vous écrivez le code minimal pour faire passer le test. Pas de perfection ici, juste ce qu’il faut pour transformer l’échec en succès.

3. **Refactor** : Une fois le test réussi, vous améliorez le code pour qu’il soit plus propre, tout en garantissant que le test continue à passer.

### Les avantages du TDD

Section intitulée « Les avantages du TDD »

Adopter le TDD, c’est un peu comme s’offrir un copilote attentif qui vous guide et vérifie votre route à chaque étape. Voici pourquoi tant de développeurs en sont fans :

* **Conception claire** : En écrivant d'abord les tests, vous définissez ce que votre code doit faire avant de le créer. Cela encourage une réflexion approfondie sur la logique et les objectifs.
* **Réduction des bugs** : Les tests écrits à l’avance capturent immédiatement les erreurs. Le risque d’introduire des bugs diminue drastiquement.
* **Documentation vivante** : Les tests servent de documentation sur les fonctionnalités de votre code. Vous (ou vos collègues) pouvez voir exactement ce que chaque partie est censée faire.
* **Confiance accrue** : Modifier du code existant devient moins effrayant. Avec une suite de tests exhaustive, vous êtes alerté immédiatement si quelque chose casse.

### Les limites du TDD

Section intitulée « Les limites du TDD »

Cela dit, soyons honnêtes, le TDD n’est pas toujours une solution miracle :

* **Investissement initial** : Écrire des tests avant d’avoir du code fonctionnel peut sembler fastidieux, surtout au début.
* **Complexité pour les juniors** : Si vous débutez, il peut être difficile de visualiser ce que votre test doit couvrir.
* **Pas adapté à tout** : Dans des projets exploratoires ou très créatifs, où les besoins évoluent rapidement, le TDD peut ralentir l’avancée.

#### Pourquoi adopter le TDD ?

Section intitulée « Pourquoi adopter le TDD ? »

À mon avis, le TDD est un outil redoutable pour améliorer à la fois votre code et votre manière de travailler. Cela demande un peu de discipline et une phase d’apprentissage, mais les bénéfices à long terme en valent largement la peine. Même si vous ne l’appliquez pas systématiquement, comprendre cette approche enrichira vos compétences de développeur.

Si vous êtes intrigué par cette méthode, je vous encourage à essayer, même sur un petit projet ou une fonctionnalité simple. Une fois adopté, le TDD peut transformer votre manière de coder pour de bon !

## Découverte des outils : unittest et pytest

Section intitulée « Découverte des outils : unittest et pytest »

Pour tester efficacement en **Python**, deux outils sont incontournables : **unittest** et **pytest**. Si vous ne les connaissez pas encore, rassurez-vous, ils sont faciles à prendre en main. L’un est intégré directement dans Python, et l’autre offre une grande simplicité et flexibilité. Voyons ce qu’ils ont dans le ventre !

### unittest : le classique

Section intitulée « unittest : le classique »

**unittest** est une bibliothèque standard de Python, ce qui signifie qu’elle est prête à l’emploi dès que Python est installé. Elle suit une approche traditionnelle, inspirée de frameworks comme JUnit (Java). Avec **unittest**, vous structurez vos tests dans des classes et utilisez des méthodes spécifiques pour valider vos attentes.

Voici un petit exemple pour illustrer :

```
import unittest

def addition(a, b):
    return a + b

class TestMathOperations(unittest.TestCase):
    def test_addition(self):
        self.assertEqual(addition(2, 3), 5)
        self.assertEqual(addition(-1, 1), 0)

if __name__ == '__main__':
    unittest.main()
```

Lancez ce script et **unittest** exécutera automatiquement les tests.

### pytest : la simplicité moderne

Section intitulée « pytest : la simplicité moderne »

Si vous préférez une solution plus légère et intuitive, **pytest** est votre meilleur allié. Ce framework, bien que non intégré par défaut, est extrêmement populaire pour sa flexibilité et sa syntaxe simplifiée. Pas besoin de classes, vous écrivez directement des fonctions pour tester votre code.

Voici un exemple avec pytest :

```
def addition(a, b):
    return a + b

def test_addition():
    assert addition(2, 3) == 5
    assert addition(-1, 1) == 0
```

Pour exécuter vos tests, installez **pytest** dans un **environnement virtuel**, puis lancez la commande :

Fenêtre de terminal

```
python3 -m venv .venv
source .venv/bin/activate
pip install pytest
pytest
```

**L'environnement virtuel n'est pas une précaution de style.** Depuis la **PEP 668**, une distribution peut déclarer son Python **« externally managed »** pour empêcher `pip` d'écraser des paquets gérés par `apt` ou `dnf`, et c'est le cas de Debian 12 et suivantes, d'Ubuntu 23.04 et suivantes et de Fedora récent. Un `pip install pytest` lancé hors environnement virtuel y répond :

```
error: externally-managed-environment
```

Sur une **Debian 13** neuve, le scénario complet est même plus abrupt : `pip` n'est pas installé du tout, et `python3 -m pip` répond d'abord `No module named pip`. Créer un environnement virtuel règle les deux cas d'un coup, et isole vos dépendances de test du reste du système.

### unittest ou pytest : que choisir ?

Section intitulée « unittest ou pytest : que choisir ? »

* Utilisez **unittest** si vous travaillez sur un projet qui suit les normes classiques ou si vous ne voulez pas installer de bibliothèque supplémentaire.
* Optez pour **pytest** si vous recherchez un outil moderne, rapide à écrire et à lire.

Personnellement, j’ai une préférence pour **pytest** : il est plus intuitif et me fait gagner un temps fou. Mais dans certains cas, **unittest** reste un excellent choix, surtout si vous travaillez en équipe avec des développeurs habitués à des structures plus formelles.

## À retenir

Section intitulée « À retenir »

* Un **test automatisé** exécute votre code avec des entrées connues et vérifie le résultat attendu.
* Les tests **détectent les régressions tôt** et sécurisent chaque modification, en développement comme en **CI/CD**.
* On distingue les tests **unitaires** (une fonction), d'**intégration** (plusieurs composants) et **fonctionnels** (une fonctionnalité complète).
* Le **TDD** écrit le test avant le code, selon le cycle **Red-Green-Refactor**.
* **unittest** est intégré à Python ; **pytest** est plus concis et **très largement adopté**, sans être pour autant une norme du langage.
* pytest **exécute aussi** les tests unittest, la migration peut être progressive.

## FAQ : tester en Python

Section intitulée « FAQ : tester en Python »

Pourquoi écrire des tests pour son code Python ?

Les tests automatisés vérifient que le code fait ce qu'on attend et le prouvent à nouveau après chaque modification. Ils détectent les régressions tôt, sécurisent les changements, servent de documentation vivante et sont indispensables en CI/CD où chaque commit doit être validé avant déploiement.

Quelle différence entre test unitaire, d'intégration et fonctionnel ?

Un test unitaire vérifie une seule unité isolée, comme une fonction. Un test d'intégration vérifie que plusieurs composants fonctionnent ensemble, par exemple une fonction et sa base de données. Un test fonctionnel valide une fonctionnalité complète du point de vue de l'utilisateur.

unittest ou pytest : lequel choisir en Python ?

unittest est intégré à Python et structure les tests en classes ; pytest s'installe mais se contente de fonctions et du mot-clé assert. Pour un nouveau projet, pytest est recommandé car plus concis. Il exécute aussi les tests unittest, ce qui facilite la transition.

Qu'est-ce que le TDD (Test-Driven Development) ?

Le TDD, ou développement piloté par les tests, consiste à écrire le test avant le code. Le cycle Red-Green-Refactor enchaîne un test qui échoue, le code minimal pour le faire passer, puis l'amélioration du code sans casser le test. Cela clarifie la conception et réduit les bugs.

Comment lancer ses tests en Python ?

Avec pytest, lancez la commande pytest à la racine : elle découvre et exécute tous les fichiers test\_\*.py. Avec unittest, lancez python -m unittest ou python -m unittest discover. Dans un pipeline CI/CD, cette même commande est exécutée automatiquement à chaque commit pour valider le code.

## Pour aller plus loin

Section intitulée « Pour aller plus loin »

* [Les tests unitaires avec unittest](/docs/developper/programmation/python/tests/unittest-1/) : Le framework intégré à Python, en classes, sans dépendance externe.
* [Simuler des dépendances avec les mocks](/docs/developper/programmation/python/tests/mock/) : Isoler vos tests des API et bases de données avec `unittest.mock`.
* [Tox : tester sur plusieurs versions](/docs/developper/programmation/python/tests/tox/) : Lancer automatiquement vos tests sur plusieurs versions de Python.

Soutenez-moi !

---

Powered by [curl.md](https://curl.md)