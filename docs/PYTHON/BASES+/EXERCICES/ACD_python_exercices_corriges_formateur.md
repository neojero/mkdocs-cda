# Python pour administrateurs système : corrigés et notes du formateur

> **Document réservé au formateur.** Il accompagne le document d'énoncés (`ACD_python_exercices_enonces.md`).
> Statut : **proposition à valider**.

---

## 1. Avant de diffuser : ce qui a été vérifié, ce qui reste à valider

| Élément | État |
| --------- | ------ |
| Corrigés des étapes 1 à 7, API simulée, `pytest`, `ruff` | **Exécutés sous Linux** (Python 3.12) : résultats conformes aux énoncés, 18 tests `pytest` passés, `ruff` sans alerte avec la configuration par défaut |
| Logique du ping (`ping_hote`, `ping`) | Testée avec une **commande `ping` simulée** (la commande réelle n'existait pas dans mon environnement de test) |
| Exécution sous **Windows** | **Non testée ici.** À valider sur votre poste avant diffusion : activation du `venv` PowerShell, `ping -n 1 -w`, accents dans la console, pare-feu |

**Points à contrôler sur Windows** (ce sont les endroits où l'écart avec Linux est le plus probable) :

1. Activation du `venv` bloquée par la stratégie d'exécution de PowerShell (solution dans l'énoncé).
2. `ping` : vérifier que `127.0.0.11` répond et que `192.0.2.20` retourne bien un code non nul. Sinon, appliquer le contrôle de la chaîne `TTL` dans la sortie.
3. Pare-feu : `api_simulee.py` écoute sur `127.0.0.1` uniquement, donc en principe aucune demande d'autorisation, mais à confirmer sur vos postes.
4. Accents dans la console : préférer Windows Terminal ; enregistrer les scripts en **UTF-8**.
5. Poste d'entreprise : un antivirus ou une politique peut bloquer `ping` ou l'écoute locale.

---

## 2. Couverture des thèmes de la carte mentale

| Thème de la carte | Exercice(s) |
| ------------------- | ------------- |
| Environnement (`venv`, `pip`) | E1.1 |
| Syntaxe, variables, types, f-strings | E1.2 |
| Conditions | E1.3 |
| Boucles | E1.4 |
| Listes et dictionnaires | E2.1, E2.3 |
| Fonctions | E2.2 |
| Fichiers (`open`, `pathlib`) | E3.1, E3.2 |
| Erreurs (`try / except`, codes de retour) | E3.3 |
| JSON | E3.4 |
| YAML | E3.5 |
| `argparse` | E4.1 |
| Modules, imports, bibliothèque standard | E2.2 (import), E4.2, E4.6 |
| Variables d'environnement | E4.3 |
| `subprocess` | E4.4 |
| `logging` | E4.5 |
| Expressions régulières | E4.6 |
| API REST avec `requests` | E5.1, E5.2 |
| Tests (`pytest`) | E6.1 |
| Qualité (PEP 8, lint) | E6.2 |
| Gestion des secrets | E5.1, E6.3, E6.5 |
| Compréhensions de listes | E6.4 |
| Tout assembler | **TP récapitulatif** |

*(Git est travaillé en E6.3 et dans le TP ; il a aussi son propre module dans le parcours général.)*

---

## 3. Corrigés par exercice

> Les corrigés sont des **propositions** : d'autres écritures sont valables. Jugez le résultat et la lisibilité, pas la ressemblance.

### Étape 1

#### E1.1
Commandes (Windows PowerShell, puis Linux) :

```powershell
mkdir tp_python; cd tp_python
py -m venv .venv
.venv\Scripts\Activate.ps1
python --version
python -m pip install requests pyyaml pytest ruff
python -m pip freeze > requirements.txt
deactivate
python -c "import requests"      # hors venv : ModuleNotFoundError si absent du système
```

```bash
mkdir tp_python && cd tp_python
python3 -m venv .venv
source .venv/bin/activate
python --version
python -m pip install requests pyyaml pytest ruff
python -m pip freeze > requirements.txt
```

**Réponse** : un environnement virtuel isole les dépendances **par projet** (versions différentes sans conflit, installation reproductible grâce à `requirements.txt`) et évite de modifier le Python du système, sur lequel s'appuient parfois des outils de la machine (c'est notamment le cas sous Linux, où les distributions récentes protègent d'ailleurs l'installation globale).

#### E1.2

```python
import os
import platform

nom_machine = platform.node()
systeme = platform.system()
ram_texte = "16"
ram_go = int(ram_texte)
ram_mo = ram_go * 1024
print(f"Poste {nom_machine} ({systeme} {platform.release()}) : "
      f"{ram_go} Go soit {ram_mo} Mo de RAM, {os.cpu_count()} processeurs")
print(type(ram_texte), type(ram_go))
```

Sortie type : `Poste vm (Linux 6.18.44-fc-v880) : 16 Go soit 16384 Mo de RAM, 1 processeurs` puis `<class 'str'> <class 'int'>`.
*À observer* : l'erreur classique est de multiplier la chaîne `"16"` (qui se répète au lieu de calculer).

#### E1.3

```python
import shutil
from pathlib import Path

racine = Path.home().anchor          # "C:\" sous Windows, "/" sous Linux
total, utilise, libre = shutil.disk_usage(racine)
pct = utilise / total * 100

if pct >= 90:
    etat = "CRITIQUE"
elif pct >= 70:
    etat = "AVERTISSEMENT"
else:
    etat = "OK"

print(f"{racine} : {pct:.1f} % utilisé -> {etat}")
```

*Points d'attention* : opérateurs `>=` (les valeurs 70 et 90 doivent donner AVERTISSEMENT et CRITIQUE) ; ordre des tests (du plus grave au moins grave).

#### E1.4

```python
serveurs = ["srv-web01", "srv-web02", "srv-db01", "srv-ad01"]
for numero, nom in enumerate(serveurs, start=1):
    print(f"{numero}. {nom}")

for dernier_octet in range(10, 16):          # 16 exclu
    print(f"192.168.1.{dernier_octet}")

tentative = 0
service_pret = False
while not service_pret and tentative < 5:
    tentative += 1
    print(f"Tentative {tentative}...")
    if tentative == 3:
        service_pret = True
print("Service prêt" if service_pret else "Échec : service non démarré")
```

*À observer* : `range(10, 16)` s'arrête **avant** 16 ; une boucle `while` sans compteur borné peut tourner indéfiniment.

### Étape 2

#### E2.1

```python
parc = [
    {"nom": "srv-web01", "os": "windows", "role": "web", "actif": True},
    {"nom": "srv-web02", "os": "linux", "role": "web", "actif": True},
    {"nom": "srv-db01", "os": "linux", "role": "base", "actif": True},
    {"nom": "srv-ad01", "os": "windows", "role": "annuaire", "actif": True},
    {"nom": "srv-bkp01", "os": "linux", "role": "sauvegarde", "actif": False},
]
parc.append({"nom": "srv-mail01", "os": "linux", "role": "messagerie", "actif": True})

for s in parc:
    print(s["nom"], s["os"])

actifs = []
for s in parc:
    if s["actif"]:
        actifs.append(s["nom"])

par_os = {}
for s in parc:
    par_os[s["os"]] = par_os.get(s["os"], 0) + 1

par_role = {}
for s in parc:
    par_role.setdefault(s["role"], []).append(s["nom"])
```

Résultat après ajout : `{'windows': 2, 'linux': 4}` et `{'web': ['srv-web01', 'srv-web02'], 'base': ['srv-db01'], ...}`.
*À observer* : l'oubli de `.get(..., 0)` provoque une `KeyError` au premier passage.

#### E2.2 et E2.3 : `outils.py`

```python
"""Fonctions réutilisables des exercices."""


def statut(pourcentage, avertissement=70, critique=90):
    """Retourne OK, AVERTISSEMENT ou CRITIQUE selon les seuils."""
    if pourcentage >= critique:
        return "CRITIQUE"
    if pourcentage >= avertissement:
        return "AVERTISSEMENT"
    return "OK"


def compter_par(elements, cle):
    """Compte les éléments (dictionnaires) selon la valeur d'une clé."""
    resultat = {}
    for e in elements:
        resultat[e[cle]] = resultat.get(e[cle], 0) + 1
    return resultat


def filtrer_actifs(serveurs):
    """Retourne uniquement les serveurs dont la clé 'actif' est vraie."""
    actifs = []
    for s in serveurs:
        if s["actif"]:
            actifs.append(s)
    return actifs


def compter_niveaux(lignes):
    """Compte les lignes de log par niveau (INFO, ERROR...)."""
    compteur = {}
    for ligne in lignes:
        morceaux = ligne.split(maxsplit=3)
        if len(morceaux) < 3:
            continue
        niveau = morceaux[2]
        compteur[niveau] = compteur.get(niveau, 0) + 1
    return compteur
```

Dernier message ERROR (E2.3, question 3) :

```python
dernier_message = None
for ligne in lignes:
    morceaux = ligne.split(maxsplit=3)
    if len(morceaux) == 4 and morceaux[2] == "ERROR":
        dernier_message = morceaux[3]
print(dernier_message)
```

**Réponse (E2.2)** : `print` **affiche** à l'écran (et la fonction renvoie `None`) ; `return` **renvoie une valeur** que l'appelant peut réutiliser, tester ou écrire dans un fichier. Une fonction qui ne fait que `print` ne se teste pas facilement.

### Étape 3

#### E3.1

```python
import csv
from pathlib import Path

chemin = Path("data") / "inventaire.csv"
with open(chemin, encoding="utf-8", newline="") as f:
    serveurs = list(csv.DictReader(f))

actifs = [s for s in serveurs if s["actif"] == "oui"]

with open("rapport_inventaire.txt", "w", encoding="utf-8") as f:
    for s in actifs:
        f.write(f"{s['nom']} ({s['ip']})\n")
```

*Piège* : lancé depuis un autre dossier, le chemin relatif échoue. Variante robuste (pour aller plus loin) : `Path(__file__).parent.parent / "data" / "inventaire.csv"`.
*Remarque* : la compréhension `[s for s in ... if ...]` apparaît ici avant l'exercice E6.4 ; vous pouvez demander une boucle `for` classique à ce stade.

#### E3.2

```python
from pathlib import Path

from outils import compter_niveaux

lignes = Path("data/app.log").read_text(encoding="utf-8").splitlines()
print(compter_niveaux(lignes))
# {'INFO': 4, 'WARNING': 2, 'ERROR': 3, 'CRITICAL': 1}
```

*Piège* : `from outils import ...` échoue si le script d'exercice est dans `exercices/` et lancé sans que la racine soit dans le chemin. Deux solutions : placer ces exercices à la racine, ou lancer avec `PYTHONPATH` (Linux : `PYTHONPATH=. python3 exercices/e3_2.py` ; PowerShell : `$env:PYTHONPATH = "."`). À trancher en amont pour ne pas perdre de temps en séance.

#### E3.3

```python
import sys


def lire_lignes(chemin):
    """Retourne les lignes d'un fichier texte."""
    with open(chemin, encoding="utf-8") as f:
        return f.read().splitlines()


def main():
    try:
        lignes = lire_lignes("data/absent.log")
    except FileNotFoundError:
        print("Erreur : fichier introuvable : data/absent.log", file=sys.stderr)
        return 1
    print(f"{len(lignes)} lignes lues")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Bonus (`ValueError`) :

```python
while True:
    saisie = input("Pourcentage : ")
    try:
        pourcentage = int(saisie)
        break
    except ValueError:
        print("Veuillez saisir un nombre entier.")
```

**Réponse** : un `except` précis ne masque pas les autres bugs (faute de frappe, `KeyError`…) ; un `except:` nu attrape **tout**, y compris l'interruption au clavier, et rend les pannes invisibles.
*Choix pédagogique* : la fonction **laisse remonter** l'exception et c'est `main()` qui décide quoi faire. C'est ce qui rend la fonction testable.

#### E3.4

```python
import csv
import json
from pathlib import Path

from outils import compter_niveaux

with open("data/inventaire.csv", encoding="utf-8", newline="") as f:
    serveurs = list(csv.DictReader(f))
with open("inventaire.json", "w", encoding="utf-8") as f:
    json.dump(serveurs, f, indent=2, ensure_ascii=False)

with open("inventaire.json", encoding="utf-8") as f:
    donnees = json.load(f)
for s in donnees:
    if s["nom"] == "srv-bkp01":
        s["actif"] = "oui"
with open("inventaire.json", "w", encoding="utf-8") as f:
    json.dump(donnees, f, indent=2, ensure_ascii=False)

lignes = Path("data/app.log").read_text(encoding="utf-8").splitlines()
with open("rapport_log.json", "w", encoding="utf-8") as f:
    json.dump(compter_niveaux(lignes), f, indent=2)
```

**Réponse** : `{}` JSON ↔ `dict` Python ; `[]` JSON ↔ `list` Python.

#### E3.5

```python
import yaml

from outils import statut

with open("data/config.yaml", encoding="utf-8") as f:
    config = yaml.safe_load(f)

seuils = config["seuils"]["disque"]
print(seuils)                                   # {'avertissement': 70, 'critique': 90}
print(statut(75, seuils["avertissement"], seuils["critique"]))   # AVERTISSEMENT
```

*Point de sécurité à dire à voix haute* : `yaml.load` sur un fichier non maîtrisé peut, selon la version et le chargeur utilisés, instancier des objets arbitraires. **`safe_load` par défaut, toujours.**

### Étape 4

#### E4.1 : `verif_disque.py`

```python
import argparse
import shutil
import sys
from pathlib import Path

from outils import statut

CODES = {"OK": 0, "AVERTISSEMENT": 1, "CRITIQUE": 2}


def main():
    p = argparse.ArgumentParser(description="Vérifie l'espace disque d'un chemin")
    p.add_argument("chemin", nargs="?", default=Path.home().anchor)
    p.add_argument("--avertissement", type=int, default=70)
    p.add_argument("--critique", type=int, default=90)
    args = p.parse_args()
    try:
        total, utilise, _ = shutil.disk_usage(args.chemin)
    except FileNotFoundError:
        print(f"Chemin introuvable : {args.chemin}", file=sys.stderr)
        return 3
    pct = utilise / total * 100
    etat = statut(pct, args.avertissement, args.critique)
    print(f"{args.chemin} : {pct:.1f} % utilisé -> {etat}")
    return CODES[etat]


if __name__ == "__main__":
    sys.exit(main())
```

Vérifications : `python verif_disque.py` → code 0 ; `--avertissement 1 --critique 2` → code 2 ; chemin inexistant → code 3.

#### E4.2 : `nettoyage_logs.py`

```python
import argparse
import sys
import time
from pathlib import Path


def main():
    p = argparse.ArgumentParser(description="Repère (et supprime) les anciens fichiers .log")
    p.add_argument("dossier")
    p.add_argument("--jours", type=int, default=30)
    p.add_argument("--supprimer", action="store_true",
                   help="supprime réellement (sinon simple simulation)")
    args = p.parse_args()

    dossier = Path(args.dossier)
    if not dossier.is_dir():
        print(f"Dossier introuvable : {dossier}", file=sys.stderr)
        return 1

    maintenant = time.time()
    limite = maintenant - args.jours * 86400
    libere_ko = 0
    for fichier in sorted(dossier.glob("*.log")):
        info = fichier.stat()
        age = (maintenant - info.st_mtime) / 86400
        taille_ko = info.st_size / 1024
        action = ""
        if info.st_mtime < limite:
            libere_ko += taille_ko
            if args.supprimer:
                fichier.unlink()
                action = "supprimé"
            else:
                action = "à supprimer (simulation)"
        print(f"{fichier.name:<15} {taille_ko:>7.0f} Ko {age:>5.0f} j  {action}")
    print(f"Espace concerné : {libere_ko:.0f} Ko")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Résultat avec `data/logs` préparé et `--jours 30` : trois fichiers marqués (35, 60 et 90 jours, soit 500 Ko). Sans `--supprimer`, **rien n'est supprimé** ; avec, il ne reste que `app_10j.log` et `app_2j.log`.
*À faire verbaliser* : une opération destructrice doit être **explicitement demandée**. Faire remarquer aussi que le script ne parcourt que le dossier indiqué, pas ses sous-dossiers.

#### E4.3

```python
import getpass
import os

utilisateur = getpass.getuser()
env = os.environ.get("TP_ENV", "dev")
print(f"Utilisateur {utilisateur}, environnement {env}")
if env == "prod":
    print("Attention : mode production")
```

*À montrer* : `os.environ["X"]` lève une `KeyError` si la variable est absente, alors que `os.environ.get("X", valeur)` donne une valeur par défaut. Les deux ont leur usage (obligatoire contre optionnelle).

#### E4.4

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


print(ping_hote("127.0.0.1"), ping_hote("192.0.2.20"))     # True False
nom = subprocess.run(["hostname"], check=False, capture_output=True,
                     text=True).stdout.strip()
print(nom)
```

**Réponses**
- **Liste** : les arguments sont transmis tels quels au programme, sans interprétation par un interpréteur de commandes. Une chaîne obligerait à passer par ce dernier.
- **`shell=True`** : la chaîne est interprétée par le shell. Si une partie vient de l'utilisateur (`hote = "x; commande-dangereuse"`), cette commande supplémentaire s'exécute : c'est une **injection de commande**.

*Unités à ne pas confondre* : `-w` de Windows est en **millisecondes**, `-W` de Linux en **secondes**.

#### E4.5

```python
import csv
import logging
import platform
import subprocess

LOGGER = logging.getLogger("sante")
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s",
    handlers=[logging.FileHandler("sante.log", encoding="utf-8"),
              logging.StreamHandler()],
)

# ... fonction ping_hote de l'exercice E4.4 ...

with open("data/inventaire.csv", encoding="utf-8", newline="") as f:
    for s in csv.DictReader(f):
        if ping_hote(s["ip"]):
            LOGGER.info("%s répond", s["nom"])
        else:
            LOGGER.error("%s ne répond pas", s["nom"])
```

**Réponse** : horodatage automatique, niveaux filtrables (on réduit ou on augmente la verbosité sans toucher au code), plusieurs destinations (fichier, console), format homogène exploitable ensuite.
*Remarque* : on passe les valeurs en paramètres (`"%s répond", nom`) plutôt que de construire la chaîne soi-même.

#### E4.6

```python
import re
from pathlib import Path

motif = re.compile(r"refusee depuis (\d{1,3}(?:\.\d{1,3}){3})")
refus = {}
for ligne in Path("data/app.log").read_text(encoding="utf-8").splitlines():
    m = motif.search(ligne)
    if m:
        ip = m.group(1)
        refus[ip] = refus.get(ip, 0) + 1
for ip, nombre in refus.items():
    print(f"{ip} : {nombre} refus")
```

Sortie : `10.0.0.15 : 2 refus` puis `10.0.0.23 : 1 refus`.
*Honnêteté pédagogique* : ce motif capte aussi des « adresses » comme `999.1.1.1` (il ne vérifie pas les valeurs). Pour de l'extraction dans un log de confiance c'est suffisant ; pour de la validation, il faudrait le module `ipaddress`.

### Étape 5

#### E5.1

```python
import os

import requests

jeton = os.environ["TP_TOKEN"]
reponse = requests.get("http://127.0.0.1:8000/serveurs",
                       headers={"Authorization": f"Bearer {jeton}"}, timeout=3)
print(reponse.status_code)      # 200
print(reponse.json())           # ['srv-web01', 'srv-web02', 'srv-db01', 'srv-ad01']
```

Avec un mauvais jeton : code **401** et contenu `{"erreur": "jeton invalide"}`.

#### E5.2

```python
import os

import requests

URL = "http://127.0.0.1:8000"


def lire_serveur(nom, jeton):
    """Retourne les mesures d'un serveur, ou None en cas de problème."""
    try:
        reponse = requests.get(f"{URL}/serveurs/{nom}",
                               headers={"Authorization": f"Bearer {jeton}"},
                               timeout=3)
        reponse.raise_for_status()
        return reponse.json()
    except requests.HTTPError as erreur:
        print(f"{nom} : erreur HTTP {erreur.response.status_code}")
    except requests.RequestException as erreur:
        print(f"{nom} : API injoignable ({erreur.__class__.__name__})")
    return None


def main():
    jeton = os.environ.get("TP_TOKEN")
    if not jeton:
        print("Définissez la variable TP_TOKEN")
        return 1
    for nom in ["srv-web01", "srv-web02", "srv-inconnu"]:
        mesures = lire_serveur(nom, jeton)
        if mesures:
            print(f"{nom} : cpu {mesures['cpu']} % / ram {mesures['ram']} % / "
                  f"disque {mesures['disque']} %")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Sortie : deux lignes de mesures puis `srv-inconnu : erreur HTTP 404`. API arrêtée : `API injoignable (ConnectionError)`.
**Point clé** : `except requests.HTTPError` doit être placé **avant** `except requests.RequestException`, car `HTTPError` est un cas particulier de `RequestException`. Faire inverser l'ordre aux apprenants pour qu'ils constatent que le premier `except` capte tout.

### Étape 6

#### E6.1 : `test_outils.py`

```python
import pytest

from outils import compter_niveaux, compter_par, statut


@pytest.mark.parametrize("valeur, attendu", [
    (10, "OK"), (69, "OK"), (70, "AVERTISSEMENT"),
    (89, "AVERTISSEMENT"), (90, "CRITIQUE"), (100, "CRITIQUE"),
])
def test_statut(valeur, attendu):
    assert statut(valeur) == attendu


def test_compter_niveaux():
    lignes = ["2026-11-02 08:15:01 INFO a",
              "2026-11-02 08:15:07 ERROR b",
              "2026-11-02 08:16:00 ERROR c"]
    assert compter_niveaux(lignes) == {"INFO": 1, "ERROR": 2}


def test_compter_niveaux_ignore_lignes_vides():
    assert compter_niveaux(["", "abc"]) == {}


def test_compter_par_liste_vide():
    assert compter_par([], "os") == {}


def test_lecture_fichier_temporaire(tmp_path):
    fichier = tmp_path / "t.log"
    fichier.write_text("2026-11-02 08:15:01 INFO a\n", encoding="utf-8")
    lignes = fichier.read_text(encoding="utf-8").splitlines()
    assert compter_niveaux(lignes) == {"INFO": 1}
```

Lancement : `python -m pytest -v` (sous Windows comme sous Linux).

#### E6.2
Commande : `python -m ruff check .` (alertes typiques : `F401` import inutilisé, `F841` variable inutilisée, `F541` f-string sans variable, `E722` `except` nu).
*Remarque* : selon la configuration de `ruff` (un fichier `pyproject.toml` ou `ruff.toml` peut activer davantage de règles), des alertes supplémentaires peuvent apparaître, par exemple sur `subprocess.run` sans `check`. Les corriger est une bonne pratique, pas un piège.

#### E6.3
Séquence de référence :

```bash
git init
# créer .gitignore (contenu de l'énoncé)
git add .
git commit -m "Initialisation du projet et des outils de base"
git switch -c feature/rapport-json
# modification
git add .
git commit -m "Ajoute le rapport JSON des niveaux de log"
git switch main
git merge feature/rapport-json
git log -p -S "tp-secret"        # ne doit rien montrer dans les scripts des apprenants
```

*Détail* : sur d'anciennes versions de Git, `git switch` n'existe pas ; utiliser `git checkout -b` / `git checkout`. La branche par défaut peut s'appeler `master` selon la configuration.
*À surveiller* : un apprenant qui a committé `rapport_sante.json`, `.venv/` ou un jeton avant de créer `.gitignore`. C'est l'occasion d'enseigner que **retirer un fichier du dernier commit ne l'efface pas de l'historique**.

#### E6.4

```python
actifs = [s["nom"] for s in parc if s["actif"]]
ip_par_nom = {s["nom"]: s["ip"] for s in serveurs}
```

**Réponse** : la boucle classique reste préférable dès que la logique devient longue (plusieurs conditions imbriquées, plusieurs actions, gestion d'erreurs à l'intérieur). Une compréhension doit tenir en **une ligne lisible**.

#### E6.5 : audit du script

| # | Défaut | Gravité | Correction |
| --- | -------- | --------- | ------------ |
| 1 | Jeton écrit en dur dans le code | Critique | Variable d'environnement |
| 2 | `shell=True` avec une saisie utilisateur concaténée (injection de commande) | Critique | Liste d'arguments, validation du nom d'hôte |
| 3 | Saisie `input()` non validée | Élevée | Contrôle du format (expression régulière) |
| 4 | `except:` nu suivi de `pass` : toutes les erreurs avalées, aucune trace | Élevée | Exceptions précises, journalisation |
| 5 | Pas de `timeout` sur la requête | Élevée | `timeout=3` |
| 6 | Code HTTP non vérifié (un 404 produit une `KeyError` masquée par le `except`) | Élevée | `raise_for_status()` |
| 7 | `ping -n` propre à Windows | Moyenne | Choix selon `platform.system()` |
| 8 | Résultat du `ping` ignoré | Moyenne | Exploiter le code de retour |
| 9 | `print` au lieu de `logging`, message « alerte » sans contexte | Moyenne | Journal avec niveau et détail |
| 10 | URL et seuil « magiques » en dur | Faible | Constantes nommées |
| 11 | Pas de fonction testable (rien n'est retourné), pas de docstring, code exécuté dès l'import | Faible | `return`, docstring, `if __name__ == "__main__"` |

Version corrigée :

```python
import logging
import os
import re
import sys

import requests

URL = "http://127.0.0.1:8000"
SEUIL_CPU = 90
LOGGER = logging.getLogger(__name__)


def verifier(hote, jeton):
    """Retourne True si le CPU de l'hôte est sous le seuil, False sinon."""
    if not re.fullmatch(r"[a-z0-9-]+", hote):
        LOGGER.error("Nom d'hôte invalide : %r", hote)
        return False
    try:
        reponse = requests.get(f"{URL}/serveurs/{hote}",
                               headers={"Authorization": f"Bearer {jeton}"},
                               timeout=3)
        reponse.raise_for_status()
    except requests.RequestException as erreur:
        LOGGER.error("API en erreur pour %s : %s", hote, erreur)
        return False
    cpu = reponse.json()["cpu"]
    if cpu > SEUIL_CPU:
        LOGGER.warning("%s : CPU à %d %%", hote, cpu)
        return False
    LOGGER.info("%s : CPU à %d %%", hote, cpu)
    return True


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    sys.exit(0 if verifier(input("hote : "), os.environ["TP_TOKEN"]) else 1)
```

Test possible, **sans réseau**, grâce à la validation placée en premier :

```python
def test_hote_invalide_est_refuse():
    assert verifier("x; commande-dangereuse", "jeton") is False
```

*Dans cette version*, l'appel à `ping` a été retiré : l'API suffit pour la mesure. Si vous souhaitez le conserver, reprenez `ping_hote` (E4.4).

---

## 4. TP récapitulatif : solution de référence

### `sante_parc.py`

```python
"""Rapport de santé du parc de serveurs.

Contrôle chaque serveur actif de l'inventaire (ping + mesures via l'API de
supervision), évalue les seuils, écrit un rapport JSON et un journal.
Codes de retour : 0 = tout va bien, 1 = avertissement, 2 = critique ou
injoignable, 3 = erreur d'exécution du script.
"""
import argparse
import csv
import json
import logging
import os
import platform
import subprocess
import sys
from datetime import datetime

import requests
import yaml

LOGGER = logging.getLogger("sante_parc")

OK, AVERTISSEMENT, CRITIQUE = "OK", "AVERTISSEMENT", "CRITIQUE"
INJOIGNABLE, INCONNU = "INJOIGNABLE", "INCONNU"
GRAVITE = {OK: 0, AVERTISSEMENT: 1, CRITIQUE: 2, INJOIGNABLE: 2, INCONNU: 2}


def statut(valeur, avertissement, critique):
    """Retourne le statut d'une mesure (en %) selon deux seuils."""
    if valeur >= critique:
        return CRITIQUE
    if valeur >= avertissement:
        return AVERTISSEMENT
    return OK


def lire_inventaire(chemin):
    """Lit l'inventaire CSV et retourne la liste des serveurs actifs."""
    with open(chemin, encoding="utf-8", newline="") as f:
        serveurs = list(csv.DictReader(f))
    return [s for s in serveurs if s["actif"] == "oui"]


def lire_config(chemin):
    """Lit le fichier de configuration YAML."""
    with open(chemin, encoding="utf-8") as f:
        return yaml.safe_load(f)


def ping(ip, delai=2):
    """Retourne True si l'hôte répond à un ping (Windows ou Linux)."""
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


def mesures_serveur(nom, config, jeton):
    """Interroge l'API de supervision et retourne les mesures du serveur."""
    url = f"{config['api']['url']}/serveurs/{nom}"
    reponse = requests.get(url, headers={"Authorization": f"Bearer {jeton}"},
                           timeout=config["api"]["timeout"])
    reponse.raise_for_status()
    return reponse.json()


def evaluer(mesures, seuils):
    """Retourne le statut de chaque mesure et le pire statut."""
    detail = {nom: statut(mesures[nom], s["avertissement"], s["critique"])
              for nom, s in seuils.items()}
    pire = max(detail.values(), key=GRAVITE.get)
    return detail, pire


def verifier_serveur(serveur, config, jeton):
    """Contrôle un serveur et retourne son résultat sous forme de dictionnaire."""
    resultat = {"nom": serveur["nom"], "ip": serveur["ip"]}
    if not ping(serveur["ip"]):
        LOGGER.error("%s : injoignable (ping)", serveur["nom"])
        resultat["statut"] = INJOIGNABLE
        return resultat
    try:
        mesures = mesures_serveur(serveur["nom"], config, jeton)
    except requests.RequestException as erreur:
        LOGGER.error("%s : API en erreur (%s)", serveur["nom"], erreur)
        resultat["statut"] = INCONNU
        return resultat
    detail, pire = evaluer(mesures, config["seuils"])
    resultat["mesures"] = {nom: mesures[nom] for nom in config["seuils"]}
    resultat["detail"] = detail
    resultat["statut"] = pire
    return resultat


def code_retour(resultats):
    """Retourne le code de sortie : la gravité la plus élevée du parc."""
    return max((GRAVITE[r["statut"]] for r in resultats), default=0)


def ecrire_rapport(resultats, chemin):
    """Écrit le rapport JSON."""
    rapport = {"genere_le": datetime.now().isoformat(timespec="seconds"),
               "serveurs": resultats}
    with open(chemin, "w", encoding="utf-8") as f:
        json.dump(rapport, f, indent=2, ensure_ascii=False)


def analyser_arguments():
    """Lit les arguments de la ligne de commande."""
    p = argparse.ArgumentParser(description="Rapport de santé du parc de serveurs")
    p.add_argument("--inventaire", default="data/inventaire.csv")
    p.add_argument("--config", default="data/config.yaml")
    p.add_argument("--sortie", default="rapport_sante.json")
    return p.parse_args()


def main():
    """Point d'entrée : retourne le code de sortie."""
    args = analyser_arguments()
    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(message)s",
        handlers=[logging.FileHandler("sante_parc.log", encoding="utf-8"),
                  logging.StreamHandler()],
    )
    jeton = os.environ.get("TP_TOKEN")
    if not jeton:
        LOGGER.error("Variable d'environnement TP_TOKEN absente")
        return 3
    try:
        serveurs = lire_inventaire(args.inventaire)
        config = lire_config(args.config)
    except (FileNotFoundError, yaml.YAMLError) as erreur:
        LOGGER.error("Lecture impossible : %s", erreur)
        return 3
    resultats = [verifier_serveur(s, config, jeton) for s in serveurs]
    for r in resultats:
        LOGGER.info("%-10s %s", r["nom"], r["statut"])
    ecrire_rapport(resultats, args.sortie)
    code = code_retour(resultats)
    LOGGER.info("Terminé, code de retour %d", code)
    return code


if __name__ == "__main__":
    sys.exit(main())
```

### `test_sante_parc.py`

```python
import pytest

from sante_parc import code_retour, evaluer, lire_inventaire, statut


@pytest.mark.parametrize("valeur, attendu", [
    (10, "OK"), (70, "AVERTISSEMENT"), (89, "AVERTISSEMENT"),
    (90, "CRITIQUE"), (100, "CRITIQUE"),
])
def test_statut(valeur, attendu):
    assert statut(valeur, 70, 90) == attendu


def test_evaluer_retourne_le_pire_statut():
    seuils = {"cpu": {"avertissement": 70, "critique": 90},
              "ram": {"avertissement": 75, "critique": 90}}
    detail, pire = evaluer({"cpu": 95, "ram": 10}, seuils)
    assert detail == {"cpu": "CRITIQUE", "ram": "OK"}
    assert pire == "CRITIQUE"


def test_code_retour():
    assert code_retour([{"statut": "OK"}, {"statut": "AVERTISSEMENT"}]) == 1
    assert code_retour([{"statut": "INJOIGNABLE"}]) == 2
    assert code_retour([]) == 0


def test_lire_inventaire_ne_garde_que_les_actifs(tmp_path):
    fichier = tmp_path / "inv.csv"
    fichier.write_text(
        "nom,ip,os,role,actif\na,1.1.1.1,linux,web,oui\nb,1.1.1.2,linux,web,non\n",
        encoding="utf-8")
    assert [s["nom"] for s in lire_inventaire(fichier)] == ["a"]
```

### Résultat constaté avec le jeu de données fourni

| Serveur | Statut | Explication |
| --------- | -------- | ------------- |
| `srv-web01` | OK | CPU 35, RAM 62, disque 48 |
| `srv-web02` | CRITIQUE | CPU 91 (≥ 90) ; RAM 85 et disque 71 en avertissement |
| `srv-db01` | INJOIGNABLE | `192.0.2.20` ne répond pas : l'API n'est pas appelée |
| `srv-ad01` | OK | CPU 12, RAM 40, disque 35 |
| `srv-bkp01` | (ignoré) | Inactif |

Code de sortie : **2**. Variable `TP_TOKEN` absente ou inventaire inexistant : code **3**. Huit tests : tous passés.

### Remarques de conception à partager
- **Une fonction, un rôle** : `statut` et `evaluer` sont pures (pas de réseau, pas de fichier), donc triviales à tester. Les fonctions qui touchent le réseau ou le système sont isolées.
- **Les seuils et l'URL viennent de la configuration**, pas du code.
- **Les statuts d'erreur (`INJOIGNABLE`, `INCONNU`) ont une gravité** : l'absence d'information n'est pas « OK ».
- **Choix à discuter avec les apprenants** : `INCONNU` est classé au même niveau que `CRITIQUE` (code 2). C'est un choix de supervision (« en cas de doute, on alerte »), pas une vérité universelle.
- **Limites assumées** (à dire) : contrôle séquentiel (pas de parallélisme), un seul essai de ping, pas de réessai. Ce sont d'excellentes pistes « pour aller plus loin ».

---

## 5. Erreurs fréquentes à anticiper

| Où | Erreur observée | Ce qu'il faut leur faire comprendre |
| ---- | ----------------- | -------------------------------------- |
| E1.2 | `"16" * 1024` au lieu d'un calcul | Le type d'une valeur change le sens d'une opération |
| E1.3 | `>` à la place de `>=` | Les cas limites doivent être testés |
| E2.1 | `KeyError` sur le premier comptage | Le dictionnaire n'a pas la clé tant qu'on ne l'a pas créée |
| E3.x | Chemin relatif qui échoue selon le dossier de lancement | Le dossier courant dépend de l'endroit où l'on lance le script |
| E3.2 | `ModuleNotFoundError: outils` | Python cherche les modules dans son chemin de recherche |
| E4.2 | Suppression lancée sans simulation préalable | Toujours simuler d'abord |
| E4.4 | `shell=True` par réflexe | Risque d'injection, liste d'arguments |
| E4.4 | Confusion `-w` (millisecondes) / `-W` (secondes) | Lire la documentation de chaque système |
| E5.2 | `except RequestException` placé avant `except HTTPError` | L'ordre des `except` compte : du plus précis au plus général |
| E6.3 | `.gitignore` créé après un secret ou un `.venv` déjà commités | L'historique garde tout |
| TP | Aucun test sur les erreurs | Un test qui ne teste que le cas heureux rassure à tort |
| TP | Code généré par une IA non relu | Voir la grille ci-dessous |

---

## 6. Conseils d'animation

1. **Annoncer le fil rouge dès l'étape 1** : « à la fin, vous aurez un outil de supervision ». La motivation vient de l'utilité.
2. **Démonstration puis pratique** : montrez l'exercice terminé (10 secondes) avant de laisser les apprenants coder.
3. **Provoquez des pannes** : API arrêtée, mauvais jeton, fichier absent, serveur injoignable. C'est le quotidien d'un administrateur, et le diagnostic est une compétence centrale du titre.
4. **Binômes mixtes** pour les étapes 4 à 7 (un apprenant à l'aise avec le code, un autre avec le système).
5. **Gardez l'IA en dehors des étapes 1 à 3**, puis introduisez l'exercice E6.5 (audit) *avant* d'autoriser l'IA sur le TP : c'est ce qui les rend capables de la relire.
6. **Prévoyez des solutions de repli** si le réseau ou le poste bloque le `ping` : une version du TP avec un faux `ping` (fonction remplaçable) permet de ne pas bloquer la séance.
7. **Faites évaluer par les pairs** : chaque binôme relit le script d'un autre avec la grille de la section 7.

---

## 7. Grille de relecture et d'évaluation du TP

Elle reprend le barème de l'énoncé et ajoute des repères d'observation.

| Critère | Points | Indicateurs de réussite | Signaux d'alerte |
| --------- | -------- | ------------------------- | ------------------ |
| Fonctionnement | 5 | Résultat conforme sur les 7 scénarios de la liste de recette | Fonctionne uniquement sur le cas nominal |
| Robustesse | 3 | Chaque panne prévue donne un message clair et le bon code | Traces d'erreur brutes, arrêt brutal |
| Sécurité | 3 | Jeton en variable d'environnement, pas de `shell=True`, `timeout` partout | Secret dans le code ou dans Git |
| Tests | 3 | Au moins 4 tests, cas limites, `tmp_path` | Tests qui ne vérifient rien (`assert True`) |
| Qualité | 2 | Fonctions courtes, docstrings, `ruff` propre | Une seule fonction de 150 lignes |
| Git | 2 | Au moins 5 commits parlants, branche fusionnée, `.gitignore` | Un seul commit « final » |
| Documentation | 2 | README exécutable tel quel sous Windows **et** Linux, 2 sources officielles citées | README décrivant un seul système |

**Si l'IA a été utilisée** : demandez le journal (demandé, corrigé, vérifié). Un apprenant qui sait **expliquer chaque ligne** de son script et **justifier** ses corrections démontre la compétence attendue, quelle que soit l'origine du premier jet.

---

## 8. Prochaines étapes possibles (à choisir)

- [ ] Transformer la **liste de recette** du TP en fiche de contrôle à cocher.
- [ ] Préparer une **version du TP « sans réseau »** (faux `ping`, fausse API) pour les postes bloqués.
- [ ] Concevoir le **test de positionnement** à partir des exercices de l'étape 1.
- [ ] Détailler le **déroulé pédagogique** de l'étape 1 (objectifs, durée indicative, animation, évaluation).
- [ ] Tester les scripts sur **vos postes Windows** et me transmettre les écarts éventuels pour ajuster.
