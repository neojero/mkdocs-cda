# Cours : lancer des commandes système depuis Python avec `subprocess`

---

## Ce que vous allez apprendre

!!! question "Comment ?"
    - dire **quand** lancer une commande depuis Python et quand l'éviter ;
    - utiliser `subprocess.run` pour exécuter un programme et **récupérer sa sortie et son code de retour** ;
    - expliquer pourquoi on passe la commande **sous forme de liste** et pourquoi **`shell=True` est dangereux** ;
    - gérer les trois situations d'échec : commande **introuvable**, **code de retour non nul**, **délai dépassé** ;
    - écrire du code qui fonctionne sous **Windows et Linux** ;
    - appliquer les règles de **sécurité** liées à l'exécution de commandes.

**Prérequis** : fonctions, `try / except`, listes, codes de sortie (vu avec `argparse`), `platform.system()`.

## Pourquoi lancer une commande depuis Python ?

Un administrateur dispose d'une multitude d'outils en ligne de commande : `ping`, `git`, `docker`, `kubectl`, `terraform`, `ansible`… Un script Python peut les **piloter**, enchaîner leurs résultats et **décider** à partir de ce qu'ils retournent : c'est l'automatisation.

!!! warning "Règle d'or"
    Si Python sait faire la chose nativement, on n'appelle pas de commande.

| Besoin | Solution Python native (à préférer) | Commande externe |
|--------|-------------------------------------|------------------|
| Espace disque | `shutil.disk_usage` | `df` / `Get-PSDrive` |
| Lister, copier des fichiers | `pathlib`, `shutil` | `ls`, `dir`, `cp`, `copy` |
| Appeler une API | `requests` | `curl` |
| Processus et mémoire | `psutil` (à installer) | `ps`, `tasklist` |
| Nom de la machine | `platform.node()` | `hostname` |
| **Tester si un hôte répond** | Pas d'équivalent simple (l'ICMP demande des droits) | **`ping`** |
| **Piloter un outil sans bibliothèque** | Souvent aucune bibliothèque officielle | **`terraform`, `kubectl`, `git`…** |

Pourquoi préférer le natif ? C'est **plus portable** (Windows / Linux), **plus rapide**, **plus sûr** (pas de texte à interpréter) et **plus facile à tester**.

## Ce qui se passe quand on lance un programme

Lancer une commande crée un **processus** : un programme **enfant**, distinct de votre script.

```sh
   votre script Python  ─── lance ───▶  programme enfant (ping, git…)
          ▲                                      │
          │         sortie standard (stdout)  ◀──┤
          │         sortie d'erreur (stderr)  ◀──┤
          └──────── code de retour  ◀────────────┘
```

| Élément | Rôle | Équivalent que vous connaissez |
|---------|------|--------------------------------|
| **stdout** | Résultat normal du programme | Ce qui s'affiche dans le terminal |
| **stderr** | Messages d'erreur | `2>` en Bash |
| **Code de retour** | `0` = succès, autre = problème | `$?` (Linux), `$LASTEXITCODE` (PowerShell) |

`subprocess` permet à votre script de **lire** ces trois informations, au lieu qu'elles se perdent à l'écran.

## `subprocess.run` : l'outil à connaître

### Premier exemple

```py linenums="1"
import subprocess

resultat = subprocess.run(["hostname"], check=False, capture_output=True, text=True)
print("code retour :", resultat.returncode)
print("sortie      :", repr(resultat.stdout))
print("erreur      :", repr(resultat.stderr))
print("nom         :", resultat.stdout.strip())
```

```sh title="Sortie constatée"
code retour : 0
sortie      : 'vm\n'
erreur      : ''
nom         : vm
```

!!! infos "Ce que fait chaque élément"
    | Élément | Rôle |
    |---------|------|
    | `["hostname"]` | La commande, **sous forme de liste** (voir section 5) |
    | `check=False` | Ne **pas** lever d'exception si le code de retour est non nul : c'est à **vous** de le tester. On l'écrit explicitement pour que l'intention soit lisible |
    | `capture_output=True` | Récupère stdout **et** stderr au lieu de les afficher |
    | `text=True` | Reçoit des **chaînes** (`str`) au lieu d'octets (`bytes`) |
    | `resultat.returncode` | Le code de retour |
    | `resultat.stdout` / `.stderr` | Ce que le programme a écrit |
    | `.strip()` | Retire le saut de ligne final |

### Les paramètres utiles

| Paramètre | Usage | Exemple |
|-----------|-------|---------|
| `capture_output=True` | Capturer stdout et stderr | |
| `text=True` | Obtenir du texte | |
| `check=True` | Lever `CalledProcessError` si le code est non nul | Quand l'échec doit **arrêter** le script |
| `timeout=N` | Limiter la durée, en **secondes** | `timeout=10` |
| `cwd=...` | Dossier de travail du programme | `cwd="/tmp"` |
| `env=...` | Variables d'environnement du programme | Voir section 9 |
| `input="..."` | Texte envoyé sur l'entrée standard | |
| `errors="replace"` | Remplace les caractères illisibles au lieu de planter | Utile sous Windows |

### Texte ou octets ?

Sans `text=True`, la sortie est de type `bytes` :

```sh
<class 'bytes'> b'Python 3.12.3\n'
```

!!! Tips "Tips"
    Pour des scripts d'administration, utilisez presque toujours `text=True`.

### Un programme qui est toujours là : Python lui-même

Pour s'entraîner **sans dépendre du système**, on lance l'interpréteur courant, désigné par `sys.executable` :

```py linenums="1"
import subprocess
import sys

r = subprocess.run([sys.executable, "--version"], check=False,
                   capture_output=True, text=True)
print(r.returncode, r.stdout.strip())      # 0 Python 3.12.3
```

C'est la même chose sous Windows et sous Linux : parfait pour apprendre et pour **tester**.

## Liste ou chaîne ? Et `shell=True` ?

### La bonne forme : une liste

```py linenums="1"
subprocess.run(["ping", "-c", "1", "127.0.0.1"], ...)   # Linux
subprocess.run(["ping", "-n", "1", "127.0.0.1"], ...)   # Windows
```

Chaque **élément** de la liste est **un argument**. Python lance le programme **directement**, sans passer par un interpréteur de commandes. Les espaces et les caractères spéciaux n'ont donc **aucun effet particulier**.

### La forme dangereuse : `shell=True`

Avec `shell=True`, la commande est une **chaîne** confiée à un interpréteur (`cmd.exe` sous Windows, `sh` sous Linux), qui l'**interprète**. Si une partie de la chaîne vient de l'utilisateur, il peut y glisser **ses propres commandes**.

Démonstration inoffensive : le « pirate » demande seulement d'afficher `INTRUS`.

```py linenums="1"
import subprocess
import sys

hote = "web01; echo INTRUS"        # Linux ; sous Windows (cmd) : "web01 & echo INTRUS"

print("--- avec shell=True (DANGEREUX)")
subprocess.run(f"echo ping de {hote}", shell=True, check=False)

print("--- avec une liste (sûr) : l'argument reste un simple texte")
subprocess.run([sys.executable, "-c", "import sys; print('ping de', sys.argv[1])", hote],
               check=False)
```

```sh title="Sortie constatée"
--- avec shell=True (DANGEREUX)
ping de web01
INTRUS
--- avec une liste (sûr) : l'argument reste un simple texte
ping de web01; echo INTRUS
```

Avec `shell=True`, la commande `echo INTRUS` s'est **exécutée**. Remplacez-la par une commande destructrice : c'est une **injection de commande**.

!!! success "Règle"
    `shell=True` est interdit dès qu'une valeur ne vient pas de vous de façon certaine (saisie, argument, fichier, API, nom d'hôte…). En pratique, **n'en utilisez pas** : il existe presque toujours une alternative avec une liste.

### Les commandes « intégrées » de Windows

Certaines commandes Windows ne sont **pas des programmes** mais des fonctions internes de `cmd.exe` : `dir`, `echo`, `type`, `copy`… On ne peut pas les lancer avec une simple liste. Deux solutions :

1. **La meilleure** : faire la même chose avec Python (`pathlib`, `shutil`).
2. Passer par l'interpréteur de façon explicite : `["cmd", "/c", "dir"]`.

## Les trois façons d'échouer

| Situation | Ce qui se passe | Comment la détecter |
|-----------|-----------------|---------------------|
| **La commande n'existe pas** | Python lève `FileNotFoundError` | `try / except FileNotFoundError` (ou `shutil.which`) |
| **La commande échoue** | Elle se termine avec un code ≠ 0 | `resultat.returncode != 0` (avec `check=False`) |
| **Elle ne se termine pas** | Elle bloque indéfiniment | `timeout=N` → `subprocess.TimeoutExpired` |

### Commande introuvable

```py linenums="1"
import shutil
import subprocess

print(shutil.which("commande-inexistante"))       # None : introuvable dans le PATH
try:
    subprocess.run(["commande-inexistante"], check=False)
except FileNotFoundError as erreur:
    print("FileNotFoundError :", erreur)
```

`shutil.which("nom")` retourne le chemin complet du programme, ou `None` : pratique pour **vérifier qu'un outil est installé** avant de l'utiliser.

### Code de retour non nul

```py linenums="1"
r = subprocess.run([sys.executable, "-c", "import sys; sys.exit(3)"],
                   check=False, capture_output=True, text=True)
print("code :", r.returncode)          # 3
```

Deux philosophies :

| Style | Code | À choisir quand… |
|-------|------|------------------|
| **Vérifier soi-même** | `check=False` puis `if r.returncode != 0:` | L'échec est un **résultat normal** (un `ping` sans réponse n'est pas une panne du script) |
| **Exception automatique** | `check=True` et `except subprocess.CalledProcessError` | L'échec doit **interrompre** le traitement |

```py linenums="1"
try:
    subprocess.run([sys.executable, "-c", "import sys; sys.exit(3)"],
                   check=True, capture_output=True, text=True)
except subprocess.CalledProcessError as erreur:
    print("CalledProcessError, code", erreur.returncode)
```

### Délai dépassé

**Tout appel de commande doit avoir un `timeout`** : sinon, un programme bloqué fige votre script, parfois pour toujours.

```py linenums="1"
try:
    subprocess.run([sys.executable, "-c", "import time; time.sleep(5)"],
                   check=False, timeout=1)
except subprocess.TimeoutExpired:
    print("Délai dépassé")
```

Quand le délai est dépassé, `subprocess.run` **arrête** le programme enfant puis lève `TimeoutExpired`.

## Une fonction réutilisable : `executer`

Pour ne pas répéter trois `try / except` à chaque appel, on **enveloppe** `subprocess.run` dans une fonction qui ne lève pas d'exception liée au lancement et retourne un résultat uniforme.

```py linenums="1"
import subprocess


def executer(commande, delai=10):
    """Lance une commande et retourne un dictionnaire de résultat.

    Ne lève jamais d'exception liée au lancement : l'appelant lit 'ok'.
    """
    try:
        r = subprocess.run(commande, check=False, capture_output=True,
                           text=True, errors="replace", timeout=delai)
    except FileNotFoundError:
        return {"ok": False, "code": None, "sortie": "",
                "erreur": f"commande introuvable : {commande[0]}"}
    except subprocess.TimeoutExpired:
        return {"ok": False, "code": None, "sortie": "",
                "erreur": f"délai dépassé ({delai} s)"}
    return {"ok": r.returncode == 0, "code": r.returncode,
            "sortie": r.stdout.strip(), "erreur": r.stderr.strip()}
```

Utilisation et résultats constatés :

```python
import sys
from executer import executer

print(executer([sys.executable, "--version"]))
# {'ok': True, 'code': 0, 'sortie': 'Python 3.12.3', 'erreur': ''}

print(executer([sys.executable, "-c", "import sys; sys.exit(3)"]))
# {'ok': False, 'code': 3, 'sortie': '', 'erreur': ''}

print(executer(["commande-inexistante"]))
# {'ok': False, 'code': None, 'sortie': '', 'erreur': 'commande introuvable : commande-inexistante'}

print(executer([sys.executable, "-c", "import time; time.sleep(5)"], delai=1))
# {'ok': False, 'code': None, 'sortie': '', 'erreur': 'délai dépassé (1 s)'}
```

**Pourquoi c'est une bonne conception** : une seule fonction concentre la gestion des erreurs ; le reste du programme se contente de lire `resultat["ok"]`. Elle est aussi **facile à tester**.

## Windows et Linux : écrire du code portable

### Les commandes ne portent pas le même nom

| Besoin | Windows | Linux |
|--------|---------|-------|
| Nom de la machine | `hostname` | `hostname` |
| Ping d'un paquet | `ping -n 1 -w 2000 hote` (délai en **millisecondes**) | `ping -c 1 -W 2 hote` (délai en **secondes**) |
| Configuration réseau | `ipconfig` | `ip addr` |
| Liste des processus | `tasklist` | `ps aux` |
| Statut d'un service | `sc query NOM` | `systemctl is-active NOM` |

> Dans PowerShell, `sc` est un **alias** d'une autre commande : à la main, on tape `sc.exe`. Depuis Python, avec une liste, `["sc", "query", ...]` appelle bien le programme.

### Le motif à retenir

Isoler la différence dans **une seule fonction** :

```py linenums="1"
import platform


def commande_ping(ip, delai=2):
    """Retourne la commande ping adaptée au système."""
    if platform.system() == "Windows":
        return ["ping", "-n", "1", "-w", str(delai * 1000), ip]
    return ["ping", "-c", "1", "-W", str(delai), ip]
```

Le reste du programme n'a plus à se soucier du système.

### Lancer une commande PowerShell (Windows)

```py linenums="1"
subprocess.run(["powershell", "-NoProfile", "-Command", "Get-Service | Select-Object -First 3"],
               check=False, capture_output=True, text=True, timeout=30)
```

Le texte après `-Command` est interprété par PowerShell : il ne doit **jamais** contenir de valeur non maîtrisée. *(À vérifier sur votre poste.)*

### Accents et jeu de caractères sous Windows

Certaines commandes Windows écrivent dans un jeu de caractères de console (« page de codes » OEM, par exemple `cp850` en France) différent de celui que Python utilise par défaut pour lire (souvent `cp1252`) : les accents peuvent s'afficher de travers.

- `errors="replace"` évite le plantage (un caractère illisible est remplacé).
- `encoding="cp850"` peut corriger l'affichage pour ces commandes.
- La commande `chcp` indique la page de codes active.

### Le piège du `ping` sous Windows

Pour décider si un hôte répond, on teste le **code de retour** (`0` = a répondu). Dans certains cas, `ping` peut retourner `0` alors que la réponse est « Hôte de destination inaccessible » envoyée par un routeur. Si vous l'observez, ajoutez un contrôle : la sortie doit contenir `TTL`. *(À vérifier dans votre environnement.)*

## Transmettre des informations au programme

| Besoin | Paramètre | Exemple |
|--------|-----------|---------|
| Choisir le dossier de travail | `cwd` | `subprocess.run([...], cwd="/tmp")` |
| Envoyer du texte sur l'entrée standard | `input` | `subprocess.run([...], input="bonjour", text=True)` |
| Passer une variable d'environnement | `env` | voir ci-dessous |

```py linenums="1"
import os
import subprocess
import sys

env = {**os.environ, "TP_SECRET": "valeur-secrete"}
r = subprocess.run([sys.executable, "-c", "import os; print(len(os.environ['TP_SECRET']))"],
                   check=False, capture_output=True, text=True, env=env)
print(r.stdout.strip())        # 14
```

`{**os.environ, "X": "y"}` copie les variables actuelles **et** ajoute la vôtre. Si vous passez `env={"X": "y"}` seul, le programme perd toutes les autres variables (dont `PATH`).

!!! infos "Pourquoi par l'environnement ?"
    Un secret passé **en argument** (`["outil", "--token", "abc"]`) est visible dans la liste des processus et dans l'historique. Une variable d'environnement est moins exposée. C'est aussi la règle pour votre propre script.

## 10. Sécurité : les règles à retenir

!!! example "A retenir"
    1. **Pas de `shell=True`**, et jamais avec une valeur venant de l'extérieur.
    2. **Une liste d'arguments**, pas une chaîne construite par concaténation.
    3. **Valider** les valeurs externes avant de les utiliser (nom d'hôte : lettres, chiffres, tirets, par exemple avec une expression régulière).
    4. **Toujours un `timeout`.**
    5. **Pas de secret dans les arguments** ni dans les journaux : variable d'environnement, et ne pas écrire la commande complète dans le journal si elle contient un secret.
    6. **`check` écrit explicitement** (`check=False` ou `check=True`) : l'intention est lisible. Certains outils de contrôle de qualité (par exemple `ruff` avec des règles étendues) l'exigent.
    7. **Moindre privilège** : ne lancez pas un script en administrateur (`root`, « Exécuter en tant qu'administrateur ») sans nécessité.
    8. **Traiter la sortie comme une donnée non fiable** : ne jamais la repasser telle quelle à une autre commande sans la vérifier.
    9. **Vérifier que l'outil existe** (`shutil.which`) quand il est facultatif.

## 11. Retour sur `ping_hote`

```python
import platform
import subprocess


def ping_hote(ip, delai=2):
    """Retourne True si l'hôte répond à un ping."""
    if platform.system() == "Windows":
        commande = ["ping", "-n", "1", "-w", str(delai * 1000), ip]
    else:
        commande = ["ping", "-c", "1", "-W", str(delai), ip]
    try:
        resultat = subprocess.run(commande, check=False, capture_output=True,
                                  text=True, errors="replace", timeout=delai + 3)
    except (subprocess.TimeoutExpired, FileNotFoundError):
        return False
    return resultat.returncode == 0
```

À vous de **justifier chaque ligne** :

| Élément | Pourquoi |
|---------|----------|
| `platform.system()` | Les options de `ping` diffèrent selon le système |
| `str(delai * 1000)` | `-w` Windows en millisecondes ; `-W` Linux en secondes |
| Liste d'arguments | Pas de `shell`, pas d'injection |
| `check=False` | Un hôte muet est un **résultat**, pas une erreur du script |
| `capture_output=True` | Rien ne s'affiche à l'écran |
| `errors="replace"` | Pas de plantage sur un caractère illisible |
| `timeout=delai + 3` | Marge au-dessus du délai du `ping` lui-même, pour ne jamais bloquer |
| `except (TimeoutExpired, FileNotFoundError)` | Délai dépassé ou `ping` absent : « n'a pas répondu » |
| `returncode == 0` | Succès signifie que l'hôte a répondu |

## Mini-exercices préparatoires

Dans votre dossier `exercices/`. Les exercices S1 à S5 sont **portables** : ils n'utilisent que l'interpréteur Python (`sys.executable`) et `hostname`.

### S1 : Premier appel ★
1. Lancez `hostname` avec `subprocess.run`, en capturant la sortie.
2. Affichez le code de retour, la sortie brute avec `repr(...)`, puis le nom nettoyé avec `.strip()`.
3. Que contient `stderr` ?

### S2 : Réussir, échouer, être arrêté ★★
1. Lancez `[sys.executable, "--version"]` : affichez le code et la sortie.
2. Lancez `[sys.executable, "-c", "import sys; sys.exit(3)"]` avec `check=False` : quel code obtenez-vous ?
3. Refaites-le avec `check=True` dans un `try / except subprocess.CalledProcessError`. Affichez le code reçu.
4. Retirez `text=True` : quel type a `stdout` ?

### S3 : Commande introuvable ★★
1. Lancez `["commande-inexistante"]` **sans** gérer l'erreur et lisez le message.
2. Gérez `FileNotFoundError` proprement.
3. Écrivez une fonction `outil_present(nom)` qui retourne `True` ou `False` avec `shutil.which`.

### S4 : Le délai ★★
1. Lancez `[sys.executable, "-c", "import time; time.sleep(5)"]` avec `timeout=1`.
2. Gérez `subprocess.TimeoutExpired` et affichez `Délai dépassé`.
3. Mesurez la durée réelle (module `time`) : le script a-t-il attendu 5 secondes ?

### S5 : Votre fonction `executer` ★★★
1. Écrivez `executer(commande, delai=10)` qui retourne un dictionnaire `{"ok", "code", "sortie", "erreur"}` et ne lève jamais d'exception liée au lancement (section 7).
2. Testez-la sur les **cinq cas** : succès, code 3, commande introuvable, délai dépassé, programme qui écrit sur `stderr` et retourne 1.

### S6 : Pourquoi pas `shell=True` ? ★★ (observation)
1. Reproduisez la démonstration de la section 5.2. Sous Windows (`cmd`), remplacez `;` par `&`.
2. Expliquez avec vos mots pourquoi la deuxième version est sûre.
3. Proposez une règle de validation pour un nom d'hôte.

### Pont vers la suite
Vous êtes prêts pour **E4.4** (`ping_hote`) et pour le **TP** (`ping` et `verifier_serveur`). Vous y réutiliserez : `platform.system()`, liste d'arguments, `check=False`, `timeout`, gestion des trois échecs.

## Aide-mémoire

```py linenums="1"
import subprocess

r = subprocess.run(
    ["programme", "arg1", "arg2"],   # liste, jamais une chaîne
    check=False,                     # on teste returncode soi-même
    capture_output=True,             # récupère stdout et stderr
    text=True,                       # chaînes de caractères
    errors="replace",                # pas de plantage sur un caractère illisible
    timeout=10,                      # toujours un délai
)
r.returncode    # 0 = succès
r.stdout        # sortie normale
r.stderr        # messages d'erreur
```

| Problème | Exception | Réflexe |
|----------|-----------|---------|
| Commande absente | `FileNotFoundError` | `shutil.which` ou `try / except` |
| Délai dépassé | `subprocess.TimeoutExpired` | `timeout=` |
| Code ≠ 0 avec `check=True` | `subprocess.CalledProcessError` | `.returncode`, `.stderr` |

**Les interdits** : `shell=True` avec une valeur externe ; un secret en argument ; un appel sans `timeout`.

## Pour aller plus loin (facultatif)

- **`subprocess.Popen`** : version de bas niveau, pour lire une sortie **au fil de l'eau** (suivre un journal) ou dialoguer avec un programme. À réserver aux besoins que `run` ne couvre pas.
- **Paralléliser** : tester plusieurs hôtes à la fois avec `concurrent.futures`.
- **Bibliothèques spécialisées** qui évitent d'appeler la ligne de commande : `psutil` (processus et système), `docker` (conteneurs), `kubernetes` (cluster), `paramiko` (SSH).
- **Documentation officielle** (en anglais) : rechercher « subprocess Python documentation », section *Frequently Used Arguments* et *Security Considerations*.
