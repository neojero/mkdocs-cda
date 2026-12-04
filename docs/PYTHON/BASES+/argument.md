# Ecrire des scripts qui acceptent des arguments (`sys.argv` et `argparse`)

---

## Ce que vous allez apprendre

!!! question "Comment ?"
    - expliquer ce qu'est un **argument** de ligne de commande et distinguer argument positionnel, option et indicateur ;
    - lire les arguments reçus par un script avec `sys.argv` et comprendre ses limites ;
    - écrire un script paramétrable avec **`argparse`** ;
    - obtenir gratuitement une **aide** (`--help`) et des **messages d'erreur** ;
    - retourner un **code de sortie** adapté ;
    - lancer un script avec des arguments sous **Windows et Linux**, y compris avec des espaces dans les valeurs.

**Prérequis** : fonctions, conditions, boucles, `if __name__ == "__main__"` 

## Pourquoi des arguments ?

Comparez deux versions d'un même outil.

**Script « figé »** : pour vérifier un autre dossier ou changer un seuil, il faut **modifier le code**.

```sh
chemin = "C:\\"
seuil = 90
```

**Script « paramétrable »** : le code ne change pas, c'est celui qui l'utilise qui choisit.

```sh
python verif_disque.py D:\ --critique 80
```

C'est exactement ce que font les commandes que vous utilisez déjà :

| Commande | Programme | Arguments |
|----------|-----------|-----------|
| `ping -n 1 127.0.0.1` | `ping` | option `-n` avec la valeur `1`, puis la cible `127.0.0.1` |
| `ls -l /var/log` | `ls` | option `-l`, puis le dossier |
| `git commit -m "texte"` | `git` | sous-commande `commit`, option `-m` avec sa valeur |

!!! infos "Idée-clé"
    Un bon script d'administration est un **outil** qu'on peut réutiliser sans l'ouvrir. Ses arguments sont son mode d'emploi.

    Autres avantages : le script s'intègre dans une **tâche planifiée**, un **pipeline** ou un autre script ; il se **teste** plus facilement ; il ne contient **ni valeur codée en dur ni secret**.

## Anatomie d'une ligne de commande

```sh
python verif_disque.py  D:\  --critique 80  --avertissement 60
  │           │          │        │              │
  │           │          │        └─ option avec valeur
  │           │          └─ argument positionnel
  │           └─ le script
  └─ l'interpréteur
```

| Terme | Définition | Exemple |
|-------|------------|---------|
| **Argument positionnel** | Valeur identifiée par sa **position** | `D:\` |
| **Option** (ou paramètre nommé) | Valeur identifiée par un **nom** préfixé de `-` ou `--` | `--critique 80` |
| **Indicateur** (*flag*) | Option **sans valeur** : sa simple présence active un comportement | `--supprimer` |
| **Forme courte / longue** | `-n` ou `--nombre` : deux écritures de la même option | `-h` / `--help` |

!!! infos "Convention"
    Sous Linux, on écrit `--option` (longue) et `-o` (courte). Certains outils Windows historiques utilisent `/option` (`robocopy /E`), mais **Python et `argparse` utilisent `-` et `--`** sur les deux systèmes.

## Première approche : `sys.argv`

Python range tous les mots de la ligne de commande dans une liste, `sys.argv`. Le **premier élément est le nom du script**.

```py linenums="1"
import sys

print(sys.argv)
```

!!! success "Lancement"

    | Windows (PowerShell) | Linux |
    |----------------------|-------|
    | `py args1.py a b "c d"` | `python3 args1.py a b "c d"` |

    ```sh
    ['args1.py', 'a', 'b', 'c d']
    ```

!!! infos "Observations"
    - C'est une **liste** de chaînes : un nombre `5` arrive sous la forme `"5"`.
    - Les guillemets servent à **regrouper** `c d` en un seul argument ; ils disparaissent dans la liste.
    - Sans argument : `['args1.py']`.

### Un script utilisable avec `sys.argv`

```py linenums="1"
import sys

def main():
    if len(sys.argv) != 2:
        print("Usage : python bonjour_argv.py NOM", file=sys.stderr)
        return 1
    print(f"Bonjour {sys.argv[1]} !")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

### Les limites de `sys.argv`

Dès qu'on veut des options, on doit tout écrire soi-même :

- vérifier le nombre d'arguments ;
- reconnaître `--fois`, trouver sa valeur, la convertir en entier ;
- gérer l'ordre libre (`--fois 3 Alice` ou `Alice --fois 3`) ;
- fabriquer un message d'aide ;
- gérer les erreurs (`--fois abc`).

C'est long, répétitif et source de bugs. **`argparse` fait tout cela pour vous.**

## La solution : `argparse`

`argparse` fait partie de la **bibliothèque standard** : rien à installer.

### Les 4 étapes

1. **Créer** un analyseur : `argparse.ArgumentParser(...)`
2. **Déclarer** chaque argument : `add_argument(...)`
3. **Lire** la ligne de commande : `parse_args()`
4. **Utiliser** les valeurs : `args.nom`, `args.fois`…

### Premier exemple complet : `bonjour.py`

```py linenums="1"
import argparse


def analyser_arguments():
    """Lit les arguments de la ligne de commande."""
    parser = argparse.ArgumentParser(description="Dit bonjour")
    parser.add_argument("nom", help="nom de la personne")
    parser.add_argument("--fois", type=int, default=1,
                        help="nombre de répétitions (défaut : 1)")
    parser.add_argument("--fort", action="store_true",
                        help="affiche le message en majuscules")
    return parser.parse_args()


def main():
    args = analyser_arguments()
    message = f"Bonjour {args.nom} !"
    if args.fort:
        message = message.upper()
    for _ in range(args.fois):
        print(message)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

!!! sucess "Lecture ligne par ligne"
    | Ligne | Rôle |
    |-------|------|
    | `ArgumentParser(description=...)` | Crée l'analyseur ; la description apparaît dans l'aide |
    | `add_argument("nom", ...)` | Argument **positionnel**, obligatoire |
    | `add_argument("--fois", type=int, default=1, ...)` | **Option** avec valeur ; `type=int` convertit et **refuse** un texte ; `default` est utilisé si l'option est absente |
    | `add_argument("--fort", action="store_true")` | **Indicateur** : `True` si présent, `False` sinon |
    | `parse_args()` | Lit `sys.argv`, vérifie, convertit, et retourne un objet `args` |
    | `args.nom`, `args.fois`, `args.fort` | Les valeurs, accessibles par nom |

### Ce que vous obtenez gratuitement

```sh
python bonjour.py Alice --fois 2 --fort
```

```sh
BONJOUR ALICE !
BONJOUR ALICE !
```

Une aide automatique avec `--help` (ou `-h`) :

```sh
usage: bonjour.py [-h] [--fois FOIS] [--fort] nom

Dit bonjour

positional arguments:
  nom          nom de la personne

options:
  -h, --help   show this help message and exit
  --fois FOIS  nombre de répétitions (défaut : 1)
  --fort       affiche le message en majuscules
```

*(Les intitulés fixes, « positional arguments », « options », sont en anglais ; vos textes `help` sont dans la langue de votre choix.)*

Des erreurs claires, **sans code à écrire** :

```sh
python bonjour.py
→ bonjour.py: error: the following arguments are required: nom

python bonjour.py Alice --fois abc
→ bonjour.py: error: argument --fois: invalid int value: 'abc'
```

Dans les deux cas, le script **s'arrête avec le code de sortie 2**.

### L'ordre est libre pour les options

`python bonjour.py Alice --fois 3` et `python bonjour.py --fois 3 Alice` donnent le même résultat. Seul l'ordre des arguments **positionnels** entre eux compte.

### Le nom de l'option devient le nom de l'attribut

Les tirets deviennent des soulignés : `--max-lignes` se lit `args.max_lignes`.

## 6. Les cas à connaître

| Besoin | Déclaration | Remarque |
|--------|-------------|----------|
| Positionnel obligatoire | `add_argument("nom")` | |
| Positionnel **facultatif** | `add_argument("chemin", nargs="?", default="C:\\")` | Le `?` rend l'argument optionnel |
| **Plusieurs** positionnels | `add_argument("hotes", nargs="+")` | `args.hotes` est une **liste** (au moins un) |
| Option avec valeur | `add_argument("--fois", type=int, default=1)` | |
| Option **obligatoire** | `add_argument("--env", required=True)` | À réserver aux vrais besoins |
| Indicateur oui/non | `add_argument("--supprimer", action="store_true")` | Faux par défaut |
| Valeurs **limitées** | `add_argument("--unite", choices=["o", "ko", "mo"])` | Refuse tout le reste |
| Forme courte et longue | `add_argument("-n", "--nombre", type=int)` | |
| Convertir en chemin | `add_argument("dossier", type=Path)` | Nécessite `from pathlib import Path` |
| Nom affiché dans l'aide | `add_argument("--fois", metavar="N")` | Purement cosmétique |

### Exemple avec `choices` : `taille_fichier.py`

```py linenums="1"
import argparse
import sys
from pathlib import Path

DIVISEURS = {"o": 1, "ko": 1024, "mo": 1024 ** 2}


def main():
    parser = argparse.ArgumentParser(description="Affiche la taille d'un fichier")
    parser.add_argument("chemin", help="fichier à mesurer")
    parser.add_argument("--unite", choices=DIVISEURS, default="ko",
                        help="unité d'affichage (défaut : ko)")
    args = parser.parse_args()

    fichier = Path(args.chemin)
    if not fichier.is_file():
        print(f"Fichier introuvable : {fichier}", file=sys.stderr)
        return 1
    taille = fichier.stat().st_size / DIVISEURS[args.unite]
    print(f"{fichier.name} : {taille:.1f} {args.unite}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

!!! success "Remarquez répartition des rôles"
    - `argparse` vérifie la **forme** (unité autorisée, nombre entier…) ;
    - votre code vérifie le **fond** (le fichier existe-t-il ?).

### Exemple avec `nargs="+"` : `liste_hotes.py`

```py linenums="1"
import argparse


def main():
    parser = argparse.ArgumentParser(description="Affiche une liste de serveurs")
    parser.add_argument("hotes", nargs="+", help="un ou plusieurs noms de serveurs")
    parser.add_argument("--prefixe", default="", help="texte ajouté devant chaque nom")
    args = parser.parse_args()
    for numero, hote in enumerate(args.hotes, start=1):
        print(f"{numero}. {args.prefixe}{hote}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

`python liste_hotes.py web01 web02 --prefixe srv-` affiche :

```sh
1. srv-web01
2. srv-web02
```

## Codes de sortie

Tout programme termine avec un **code de sortie** : un entier lu par celui qui l'a lancé (un autre script, une tâche planifiée, un pipeline).

| Convention de base | Signification |
|--------------------|---------------|
| `0` | Succès |
| Autre valeur | Échec ou situation particulière |

```py linenums="1" title="Le motif à retenir"
def main():
    ...
    return 0           # ou 1, 2, 3 selon la situation

if __name__ == "__main__":
    sys.exit(main())   # transmet le code au système
```

!!! tip "Lire le code après exécution"
    | Windows (PowerShell) | Linux |
    |----------------------|-------|
    | `echo $LASTEXITCODE` | `echo $?` |

!!! warning "Point d'attention"
    `argparse` termine lui-même avec le code **2** quand les arguments sont invalides. Dans l'exercice E4.1 et le TP, nous donnons aussi un sens au code `2` (« critique »). Ce n'est pas bloquant, car une erreur d'utilisation s'accompagne d'un message explicite, mais c'est un bon sujet de discussion : plusieurs outils de supervision utilisent `0` = OK, `1` = avertissement, `2` = critique, `3` = inconnu.

## La structure type d'un script

```py linenums="1"
"""Description courte du script (ce qu'il fait)."""
import argparse
import sys

SEUIL_PAR_DEFAUT = 90            # 1. constantes

def faire_le_travail(chemin, seuil):   # 2. fonctions (testables)
    """Docstring d'une ligne."""
    ...

def analyser_arguments():              # 3. lecture des arguments
    """Lit les arguments de la ligne de commande."""
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("chemin")
    parser.add_argument("--seuil", type=int, default=SEUIL_PAR_DEFAUT)
    return parser.parse_args()

def main():                            # 4. orchestration
    """Point d'entrée : retourne le code de sortie."""
    args = analyser_arguments()
    ...
    return 0

if __name__ == "__main__":             # 5. lancement
    sys.exit(main())
```

!!! infos "Pourquoi"
    `if __name__ == "__main__"` ?** Quand le fichier est **lancé** directement, ce bloc s'exécute. Quand il est **importé** (par un test ou un autre script), il ne s'exécute pas : le fichier peut donc servir de bibliothèque sans lancer le programme.

## 9. Lancer un script avec des arguments : Windows et Linux

| | Windows (PowerShell) | Linux (bash) |
|---|----------------------|--------------|
| Lancer | `py script.py arg1 --option 5` | `python3 script.py arg1 --option 5` |
| Valeur avec espace | `py script.py "C:\Mon dossier"` | `python3 script.py "/mon dossier"` |
| Code de sortie | `echo $LASTEXITCODE` | `echo $?` |
| Aide | `py script.py --help` | `python3 script.py --help` |

!!! warning "Pièges fréquents"
    - **Espaces** : sans guillemets, `Mon dossier` devient **deux** arguments.
    - **Chemins Windows** : les `\` sont des caractères normaux dans une chaîne saisie sur la ligne de commande. Dans le code Python, en revanche, pensez au `\\` ou aux chaînes brutes `r"C:\dossier"`.
    - **Barre oblique inverse finale** : sous Windows, un chemin entre guillemets qui se termine par `\` (`"C:\dossier\"`) peut être mal interprété (le `\"` est lu comme un guillemet échappé). **À vérifier sur votre poste** ; le plus simple est d'écrire `"C:\dossier"` sans barre finale.
    - **Python choisi** : une fois l'environnement virtuel activé, `python` désigne le bon interpréteur.

## Bonnes pratiques

1. **Un nom d'option explicite** : `--critique` plutôt que `-c` seul ; ajoutez la forme courte seulement si elle est très courante.
2. **Toujours un `help`** : c'est la documentation que l'utilisateur lira en premier.
3. **Des valeurs par défaut sûres** : un script qui supprime doit être en **simulation par défaut** (`--supprimer` pour agir réellement, comme en E4.2).
4. **Laisser `argparse` valider la forme** (`type`, `choices`) et valider le **fond** soi-même.
5. **Ne jamais passer un secret en argument** (mot de passe, jeton, clé d'API) : il apparaît dans l'**historique du terminal** et dans la **liste des processus**. Utilisez une **variable d'environnement** (voir E4.3 et l'étape 5).
6. **Ne pas multiplier les options** : si un script en a plus d'une dizaine, il fait probablement trop de choses.
7. **Documenter l'usage** dans le README (exemples de commandes).

### Rendre les arguments testables

On peut fournir une liste à `parse_args` : le test n'a plus besoin de lancer un terminal.

```py linenums="1"
import argparse


def analyser_arguments(argv=None):
    """Lit les arguments (ceux de la ligne de commande, ou une liste de test)."""
    parser = argparse.ArgumentParser(description="Dit bonjour")
    parser.add_argument("nom", help="nom de la personne")
    parser.add_argument("--fois", type=int, default=1,
                        help="nombre de répétitions (défaut : 1)")
    parser.add_argument("--fort", action="store_true",
                        help="affiche le message en majuscules")
    return parser.parse_args(argv)
```

```py linenums="1"
import pytest

from bonjour import analyser_arguments


def test_valeurs_par_defaut():
    args = analyser_arguments(["Alice"])
    assert args.nom == "Alice"
    assert args.fois == 1
    assert args.fort is False


def test_options():
    args = analyser_arguments(["Alice", "--fois", "3", "--fort"])
    assert args.fois == 3
    assert args.fort is True


def test_argument_manquant_quitte_avec_le_code_2():
    with pytest.raises(SystemExit) as erreur:
        analyser_arguments([])
    assert erreur.value.code == 2
```

## Mini-exercices

Ils sont **volontairement courts**. Faites-les dans l'ordre, dans votre dossier `exercices/`.

### P1 : Observer `sys.argv` ★
1. Créez `args1.py` qui affiche `sys.argv`.
2. Lancez-le quatre fois : sans argument ; avec `a b c` ; avec `"a b" c` ; avec `--fois 3`.
3. Répondez : combien d'éléments dans chaque cas ? De quel type est le `3` ?

### P2 : Un script avec `sys.argv` ★
1. Écrivez `bonjour_argv.py` : il affiche `Bonjour NOM !` à partir du premier argument.
2. Si le nombre d'arguments est incorrect, il affiche un message d'usage sur la **sortie d'erreur** et retourne **1**.
3. Vérifiez le code de sortie avec `echo $LASTEXITCODE` (Windows) ou `echo $?` (Linux).

### P3 : La même chose avec `argparse` ★★
1. Écrivez `bonjour.py` avec : l'argument positionnel `nom`, l'option `--fois` (entier, défaut 1), l'indicateur `--fort`.
2. Testez : l'aide (`--help`), l'oubli du nom, `--fois abc`, `--fois 3 Alice`.
3. Comparez avec P2 : qu'est-ce qui a disparu de votre code ?

### P4 : Taille d'un fichier ★★
1. Écrivez `taille_fichier.py` : argument `chemin`, option `--unite` limitée à `o`, `ko`, `mo` (défaut `ko`).
2. Si le fichier n'existe pas : message sur la sortie d'erreur, code **1**.
3. Testez avec un fichier **dont le nom contient un espace** (guillemets).
4. Testez `--unite go` : que se passe-t-il, et qui a produit le message ?

### P5 : Plusieurs valeurs ★★
1. Écrivez `liste_hotes.py` : un ou plusieurs noms de serveurs, option `--prefixe`.
2. Affichez les serveurs numérotés avec le préfixe.
3. Testez sans aucun serveur. Quel code de sortie obtenez-vous ?

### Pont vers la suite
Vous êtes prêts pour **E4.1** (`verif_disque.py`) et **E4.2** (`nettoyage_logs.py`). Vous y réutiliserez : argument positionnel facultatif (`nargs="?"`), options entières, indicateur `store_true`, codes de sortie.

## Aide-mémoire

```py linenums="1"
import argparse
import sys

def analyser_arguments(argv=None):
    parser = argparse.ArgumentParser(description="Ce que fait le script")
    parser.add_argument("cible", help="argument obligatoire")
    parser.add_argument("chemin", nargs="?", default=".", help="facultatif")
    parser.add_argument("--seuil", type=int, default=90, help="option avec valeur")
    parser.add_argument("--niveau", choices=["INFO", "ERROR"], default="INFO")
    parser.add_argument("--supprimer", action="store_true", help="indicateur")
    return parser.parse_args(argv)

def main():
    args = analyser_arguments()
    ...
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

| Je veux… | J'écris… |
|----------|----------|
| Obligatoire | `add_argument("x")` |
| Facultatif | `nargs="?", default=...` |
| Plusieurs | `nargs="+"` |
| Option + valeur | `"--x", type=int, default=...` |
| Oui/non | `action="store_true"` |
| Valeurs limitées | `choices=[...]` |
| Lire la valeur | `args.x` (tirets → soulignés) |
| Retourner un code | `return n` puis `sys.exit(main())` |

## Pour aller plus loin (facultatif)

- `--version` : `parser.add_argument("--version", action="version", version="1.0")`.
- **Sous-commandes** (`git commit`, `git push`) avec `add_subparsers` : un seul programme, plusieurs actions.
- **Groupes mutuellement exclusifs** : deux options qui ne peuvent pas être utilisées ensemble.
- **Bibliothèques plus confortables** : `click` et `typer` (à installer), une fois `argparse` maîtrisé.
- Documentation officielle (en anglais) : rechercher « argparse Python documentation » et lire la page *Argparse Tutorial*.
