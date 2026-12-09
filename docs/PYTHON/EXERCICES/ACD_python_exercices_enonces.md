# Python pour administrateurs système : exercices et TP récapitulatif

> **Énoncés à distribuer aux apprenants.** Les corrigés sont dans un document séparé réservé au formateur.
> Environnement de référence : **Windows (PowerShell)**, avec l'équivalent **Linux (bash)** indiqué à chaque fois que la commande diffère.
> Niveau de difficulté : ★ facile, ★★ intermédiaire, ★★★ exigeant.
> Statut : **proposition à valider**.

---

## 1. Mode d'emploi

- Chaque exercice correspond à un **thème de la carte mentale**. Les thèmes sont regroupés en 7 étapes, la dernière étant le **TP récapitulatif**.
- Tous les exercices partent de la même situation : vous êtes **administrateur système de la société Acme** et vous automatisez des contrôles sur son parc de serveurs.
- **Tapez le code vous-même** (pas de copier-coller) et lisez les messages d'erreur : ils sont vos meilleurs indices.
- **Pas d'IA pour écrire le code** des étapes 1 à 3. Vous pouvez l'utiliser pour faire expliquer un message d'erreur.
- Écrivez toujours `encoding="utf-8"` quand vous ouvrez un fichier texte : c'est la garantie que votre script se comporte pareil sous Windows et sous Linux.
- Les exercices sont **sans danger** : ils travaillent uniquement dans votre dossier `tp_python` et sur la machine locale.

### Prérequis
- Python 3.9 ou plus récent installé.
- Un éditeur de code (par exemple VS Code) et un terminal (PowerShell sous Windows).
- Git installé (étape 6).

---

## 2. Windows / Linux : les équivalents

Le code Python lui-même est identique. Seules les **commandes du terminal** changent.

| Action | Windows (PowerShell) | Linux (bash) |
|--------|----------------------|--------------|
| Lancer Python | `py` ou `python` | `python3` |
| Créer l'environnement virtuel | `py -m venv .venv` | `python3 -m venv .venv` |
| Activer l'environnement | `.venv\Scripts\Activate.ps1` | `source .venv/bin/activate` |
| Définir une variable (session en cours) | `$env:TP_TOKEN = "tp-secret-123"` | `export TP_TOKEN=tp-secret-123` |
| Afficher une variable | `echo $env:TP_TOKEN` | `echo $TP_TOKEN` |
| Voir le code de retour du dernier programme | `echo $LASTEXITCODE` | `echo $?` |
| Appeler une API en ligne de commande | `curl.exe` (avec `.exe`) | `curl` |
| Racine du disque | `C:\` | `/` |
| Ping d'un seul paquet | `ping -n 1 -w 1000 hote` | `ping -c 1 -W 1 hote` |
| Séparateur de chemin | `\` | `/` |

### Python venv cheat sheet

| Task | Windows | macOS and Linux |
| ---- | ------- | --------------- |
| Create a venv | python -m venv .venv | python3 -m venv .venv |
| Activate (start) it | ***cmd***: .venv\Scripts\activate.bat - ***PowerShell***: .venv\Scripts\Activate.ps1 | source .venv/bin/activate |
| Exit (deactivate) it | deactivate | deactivate |
| Check which Python runs | Get-Command python | which python |
| Delete it | ***cmd***: rmdir /s .venv - ***PowerShell***: rm -r .venv | rm -r .venv |


**Remarques Windows**
- Si PowerShell refuse d'activer l'environnement (stratégie d'exécution), tapez d'abord `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned`. Ce changement ne vaut que pour la fenêtre en cours. En entreprise, demandez à votre administrateur si une stratégie particulière s'applique.
- Avec l'ancienne invite de commandes (`cmd`) : `.venv\Scripts\activate.bat`, `set TP_TOKEN=tp-secret-123`, `echo %ERRORLEVEL%`.
- Dans PowerShell, `curl` est un alias d'une autre commande. Utilisez `curl.exe`.

**Remarque Linux**
- Sur Debian/Ubuntu, il peut manquer le paquet `python3-venv` (`sudo apt install python3-venv`).

> **Règle de portabilité** : dans vos scripts, utilisez `pathlib` pour les chemins, `platform.system()` pour détecter le système, et ne codez jamais `C:\...` ou `/var/...` en dur.

---

## 3. Fichiers fournis

### 3.1 Arborescence

```yaml
tp_python/
├── .venv/                  (créé à l'exercice E1.1)
├── data/
│   ├── inventaire.csv
│   ├── app.log
│   └── config.yaml
├── exercices/              (vos scripts d'exercices)
├── api_simulee.py          (fourni)
├── preparer_logs.py        (fourni)
└── outils.py               (vous le construisez aux étapes 2 et suivantes)
```

### 3.2 `data/inventaire.csv`

Les adresses `127.0.0.x` sont des adresses de la machine locale (elles répondent au ping). L'adresse `192.0.2.20` est réservée à la documentation : elle ne répond **jamais**, ce qui simule un serveur en panne.

```csv
nom,ip,os,role,actif
srv-web01,127.0.0.11,windows,web,oui
srv-web02,127.0.0.12,linux,web,oui
srv-db01,192.0.2.20,linux,base de donnees,oui
srv-ad01,127.0.0.5,windows,annuaire,oui
srv-bkp01,127.0.0.30,linux,sauvegarde,non
```

### 3.3 `data/app.log`

```
2026-11-02 08:15:01 INFO service demarre
2026-11-02 08:15:07 WARNING disque presque plein sur /data
2026-11-02 08:17:42 ERROR connexion base de donnees refusee depuis 10.0.0.15
2026-11-02 08:18:03 INFO utilisateur admin connecte
2026-11-02 08:21:55 ERROR connexion base de donnees refusee depuis 10.0.0.23
2026-11-02 08:22:10 WARNING temps de reponse eleve
2026-11-02 08:25:30 INFO sauvegarde terminee
2026-11-02 08:31:12 ERROR connexion base de donnees refusee depuis 10.0.0.15
2026-11-02 08:40:00 CRITICAL service arrete
2026-11-02 08:41:15 INFO service demarre
```

Format d'une ligne : `date heure NIVEAU message`.

### 3.4 `data/config.yaml`

```yaml
seuils:
  cpu:    {avertissement: 70, critique: 90}
  ram:    {avertissement: 75, critique: 90}
  disque: {avertissement: 70, critique: 90}
api:
  url: http://127.0.0.1:8000
  timeout: 3
```

### 3.5 `preparer_logs.py`

Crée cinq faux fichiers `.log` d'âges différents dans `data/logs` (utile à l'exercice E4.2).

```py
"""Crée des fichiers .log d'âges et de tailles variés dans data/logs."""
import os
import time
from pathlib import Path

dossier = Path("data/logs")
dossier.mkdir(parents=True, exist_ok=True)
for jours, taille_ko in [(2, 5), (10, 50), (35, 120), (60, 300), (90, 80)]:
    fichier = dossier / f"app_{jours}j.log"
    fichier.write_text("x" * (taille_ko * 1024), encoding="utf-8")
    t = time.time() - jours * 86400
    os.utime(fichier, (t, t))
print("Jeu de logs prêt :", dossier)
```

### 3.6 `api_simulee.py`

Une petite **API de supervision** fictive, qui n'utilise que la bibliothèque standard. Elle écoute uniquement sur votre machine (`127.0.0.1`) et exige un jeton. Elle sert aux étapes 5 et 7.

```python
"""Mini API de supervision pour les TP (bibliothèque standard uniquement)."""
import json
from http.server import BaseHTTPRequestHandler, HTTPServer

SERVEURS = {
    "srv-web01": {"cpu": 35, "ram": 62, "disque": 48},
    "srv-web02": {"cpu": 91, "ram": 85, "disque": 71},
    "srv-db01": {"cpu": 55, "ram": 78, "disque": 93},
    "srv-ad01": {"cpu": 12, "ram": 40, "disque": 35},
}
JETON = "tp-secret-123"


class Handler(BaseHTTPRequestHandler):
    def _repondre(self, code, contenu):
        corps = json.dumps(contenu).encode("utf-8")
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(corps)))
        self.end_headers()
        self.wfile.write(corps)

    def do_GET(self):
        if self.headers.get("Authorization") != f"Bearer {JETON}":
            self._repondre(401, {"erreur": "jeton invalide"})
            return
        if self.path == "/serveurs":
            self._repondre(200, list(SERVEURS))
        elif self.path.startswith("/serveurs/"):
            nom = self.path.split("/")[-1]
            if nom in SERVEURS:
                self._repondre(200, {"nom": nom, **SERVEURS[nom]})
            else:
                self._repondre(404, {"erreur": "serveur inconnu"})
        else:
            self._repondre(404, {"erreur": "route inconnue"})


if __name__ == "__main__":
    print("API simulée sur http://127.0.0.1:8000 (Ctrl+C pour arrêter)")
    HTTPServer(("127.0.0.1", 8000), Handler).serve_forever()
```

Pour la lancer, ouvrez un **second terminal** (l'API occupe le premier) :

| Windows | Linux |
|---------|-------|
| `py api_simulee.py` | `python3 api_simulee.py` |

Test rapide :

| Windows (PowerShell) | Linux |
|----------------------|-------|
| `curl.exe -H "Authorization: Bearer tp-secret-123" http://127.0.0.1:8000/serveurs` | `curl -H "Authorization: Bearer tp-secret-123" http://127.0.0.1:8000/serveurs` |

Résultat attendu : `["srv-web01", "srv-web02", "srv-db01", "srv-ad01"]`.

---

# ÉTAPE 1 : Prise en main

## E1.1 : Préparer l'espace de travail ★
**Thème** : environnement (`venv`, `pip`)

**À faire**
1. Créez le dossier `tp_python` et placez-vous dedans.
2. Créez un environnement virtuel `.venv` et activez-le (voir tableau section 2). Le terminal doit afficher `(.venv)` au début de la ligne.
3. Affichez la version de Python utilisée.
4. Installez les bibliothèques du TP : `python -m pip install requests pyyaml pytest ruff`
5. Enregistrez la liste des paquets installés dans `requirements.txt` : `python -m pip freeze > requirements.txt`
6. Désactivez l'environnement (`deactivate`) puis testez `python -c "import requests"`. Réactivez-le et refaites le test. Que constatez-vous ?

**Question** : pourquoi ne pas installer les bibliothèques directement dans le Python du système ?

---

## E1.2 : Fiche d'identité du poste ★
**Thème** : syntaxe, variables, types, f-strings

**À faire** : écrivez `exercices/e1_2_fiche_poste.py`.
1. Récupérez avec le module `platform` le nom de la machine (`platform.node()`), le système (`platform.system()`) et sa version (`platform.release()`). Avec `os.cpu_count()`, le nombre de processeurs.
2. Déclarez `ram_texte = "16"` (une chaîne de caractères). Convertissez-la en entier, puis calculez la RAM en Mo (1 Go = 1024 Mo).
3. Affichez avec une **f-string** :
   `Poste NOM-MACHINE (Windows 11) : 16 Go soit 16384 Mo de RAM, 8 processeurs`
4. Affichez le **type** de `ram_texte` puis celui de la valeur convertie (`type(...)`).

---

## E1.3 : Seuil d'alerte disque ★
**Thème** : conditions

**À faire** : écrivez `exercices/e1_3_seuil_disque.py`.
1. Partez d'une variable `pct = 82` (pourcentage d'espace utilisé). Affichez :
   - `OK` si moins de 70 ;
   - `AVERTISSEMENT` de 70 à 89 ;
   - `CRITIQUE` à partir de 90.
2. Testez avec les valeurs 10, 70, 89, 90 et 100. **Les cas limites (70 et 90) sont ceux où l'on se trompe le plus souvent.**
3. Remplacez la valeur fixe par l'espace réellement utilisé sur votre disque :

```python
import shutil
from pathlib import Path

racine = Path.home().anchor          # "C:\" sous Windows, "/" sous Linux
total, utilise, libre = shutil.disk_usage(racine)
```
   Calculez le pourcentage utilisé et affichez par exemple : `C:\ : 54.3 % utilisé -> OK`

**Linux** : le script est identique, `Path.home().anchor` vaut `/`.

---

## E1.4 : Parcourir des serveurs ★

**Thème** : boucles (`for`, `while`, `range`)

**À faire** : écrivez `exercices/e1_4_boucles.py`.
1. Avec la liste `["srv-web01", "srv-web02", "srv-db01", "srv-ad01"]`, affichez les noms numérotés : `1. srv-web01`, `2. srv-web02`… (indice : `enumerate`).
2. Avec `range`, affichez les adresses de `192.168.1.10` à `192.168.1.15`.
3. Simulez le démarrage d'un service : une boucle `while` effectue au plus **5 tentatives** ; le service devient prêt à la **3e**. Affichez `Tentative 1...`, `Tentative 2...`, puis `Service prêt`. Si les 5 tentatives échouent, affichez `Échec`.

---

# ÉTAPE 2 : Les données

## E2.1 : L'inventaire en mémoire ★★

**Thème** : listes et dictionnaires

Voici l'inventaire sous forme de liste de dictionnaires :

```python
parc = [
    {"nom": "srv-web01", "os": "windows", "role": "web",       "actif": True},
    {"nom": "srv-web02", "os": "linux",   "role": "web",       "actif": True},
    {"nom": "srv-db01",  "os": "linux",   "role": "base",      "actif": True},
    {"nom": "srv-ad01",  "os": "windows", "role": "annuaire",  "actif": True},
    {"nom": "srv-bkp01", "os": "linux",   "role": "sauvegarde", "actif": False},
]
```

**À faire** (sans fonction pour l'instant) : `exercices/e2_1_inventaire.py`.
1. Affichez le nom de chaque serveur et la valeur de son OS.
2. Construisez la liste des noms des serveurs **actifs**.
3. Construisez un dictionnaire qui **compte les serveurs par OS** : `{"windows": 2, "linux": 3}`.
4. Construisez un dictionnaire qui regroupe les noms **par rôle** : `{"web": ["srv-web01", "srv-web02"], ...}`.
5. Ajoutez un nouveau serveur `srv-mail01` (linux, rôle `messagerie`, actif) puis refaites les comptages.

---

## E2.2 : Premières fonctions ★★
**Thème** : fonctions (`def`, `return`, valeurs par défaut, docstring)

**À faire** : créez le fichier **`outils.py`** à la racine du projet (il grandira au fil des exercices).
1. `statut(pourcentage, avertissement=70, critique=90)` : retourne `"OK"`, `"AVERTISSEMENT"` ou `"CRITIQUE"` (reprise de E1.3).
2. `compter_par(elements, cle)` : retourne un dictionnaire de comptage (reprise de E2.1, question 3). Elle doit fonctionner pour la clé `"os"` comme pour `"role"`.
3. `filtrer_actifs(serveurs)` : retourne la liste des serveurs actifs.
4. Chaque fonction a une **docstring** d'une ligne.
5. Dans `exercices/e2_2_fonctions.py`, importez ces fonctions (`from outils import ...`) et testez-les.

**Question** : quelle différence entre `print` et `return` dans une fonction ?

---

## E2.3 : Analyser des lignes de log ★★
**Thème** : listes, dictionnaires, fonctions

Voici quelques lignes de log :

```python
lignes = [
    "2026-11-02 08:15:01 INFO service demarre",
    "2026-11-02 08:15:07 WARNING disque presque plein sur /data",
    "2026-11-02 08:17:42 ERROR connexion base de donnees refusee depuis 10.0.0.15",
    "2026-11-02 08:18:03 INFO utilisateur admin connecte",
    "2026-11-02 08:21:55 ERROR connexion base de donnees refusee depuis 10.0.0.23",
]
```

**À faire**
1. Dans `outils.py`, écrivez `compter_niveaux(lignes)` qui retourne le nombre de lignes par niveau : `{"INFO": 2, "WARNING": 1, "ERROR": 2}`.
   *Indice* : `ligne.split(maxsplit=3)` découpe en `[date, heure, niveau, message]`.
2. Ignorez proprement une ligne vide ou mal formée (sans faire planter le programme).
3. Affichez aussi le **message de la dernière ligne ERROR**.

---

# ÉTAPE 3 : Fichiers, erreurs, formats de données

## E3.1 : Lire l'inventaire CSV et écrire un rapport ★★
**Thème** : fichiers (`open`, `pathlib`)

**À faire** : `exercices/e3_1_inventaire_csv.py`. Lancez-le **depuis la racine** `tp_python`.
1. Lisez `data/inventaire.csv` avec le module `csv` (`csv.DictReader`) en construisant le chemin avec `Path("data") / "inventaire.csv"`.
2. Gardez uniquement les serveurs dont `actif` vaut `"oui"`.
3. Écrivez `rapport_inventaire.txt` avec une ligne par serveur actif : `srv-web01 (127.0.0.11)`.
4. Utilisez `with open(...)` et `encoding="utf-8"` (et `newline=""` à la lecture du CSV).

---

## E3.2 : Analyser le vrai fichier de log ★★
**Thème** : fichiers + fonctions

**À faire** : `exercices/e3_2_log.py`.
1. Lisez `data/app.log` ligne par ligne (`Path.read_text(...).splitlines()`).
2. Réutilisez **votre** fonction `compter_niveaux` de `outils.py`.
3. Affichez le résultat. Attendu : `{'INFO': 4, 'WARNING': 2, 'ERROR': 3, 'CRITICAL': 1}`.

---

## E3.3 : Quand ça se passe mal ★★
**Thème** : gestion des erreurs (`try / except`, codes de retour)

**À faire** : `exercices/e3_3_erreurs.py`.
1. Écrivez `lire_lignes(chemin)` qui retourne les lignes d'un fichier **sans** gérer l'erreur.
2. Dans une fonction `main()`, appelez-la avec `data/absent.log` : attrapez `FileNotFoundError`, affichez un message clair sur la sortie d'erreur (`print(..., file=sys.stderr)`) et **retournez 1**. Sans erreur, retournez 0.
3. Terminez par `if __name__ == "__main__": sys.exit(main())`.
4. Vérifiez le code de retour dans le terminal (`echo $LASTEXITCODE` ou `echo $?`).
5. **Bonus** : demandez à l'utilisateur un pourcentage avec `input()`. S'il tape `abc`, attrapez `ValueError` et redemandez.

**Question** : pourquoi vaut-il mieux attraper `FileNotFoundError` que d'écrire un simple `except:` ?

---

## E3.4 : Produire du JSON ★★
**Thème** : JSON

**À faire** : `exercices/e3_4_json.py`.
1. Convertissez l'inventaire CSV en fichier `inventaire.json` (`json.dump`, avec `indent=2` et `ensure_ascii=False`).
2. Relisez ce fichier (`json.load`), passez `srv-bkp01` à `actif = "oui"` puis réécrivez-le.
3. Produisez `rapport_log.json` contenant le résultat de `compter_niveaux` sur `app.log`.

**Question** : à quelle structure Python correspondent un objet JSON `{}` et un tableau JSON `[]` ?

---

## E3.5 : Lire une configuration YAML ★★
**Thème** : YAML

**À faire** : `exercices/e3_5_yaml.py`.
1. Chargez `data/config.yaml` avec `yaml.safe_load`. **N'utilisez jamais `yaml.load`** sur un fichier dont vous n'êtes pas l'auteur.
2. Affichez les seuils du disque, puis testez `statut(75, ...)` avec ces seuils lus dans le fichier (plus de valeurs codées en dur).
3. Modifiez le seuil critique du disque dans le YAML (par exemple 80) et vérifiez que le résultat change **sans toucher au code**.

---

# ÉTAPE 4 : Interagir avec le système

## E4.1 : Un vrai outil en ligne de commande ★★
**Thème** : `argparse`, codes de retour

**À faire** : `verif_disque.py`.
1. Le script accepte un argument optionnel `chemin` (par défaut la racine du disque) et deux options `--avertissement` et `--critique` (entiers, défauts 70 et 90).
2. Il affiche : `C:\ : 54.3 % utilisé -> OK`.
3. Il retourne **0** (OK), **1** (avertissement), **2** (critique), **3** (chemin introuvable).
4. Vérifiez l'aide automatique : `python verif_disque.py --help`.
5. Testez avec des seuils très bas (`--avertissement 1 --critique 2`) pour provoquer chaque code.

---

## E4.2 : Repérer et nettoyer les vieux logs ★★★
**Thème** : modules, bibliothèque standard (`pathlib`, `time`), sécurité des actions

**Préparation** : lancez `python preparer_logs.py`.

**À faire** : `nettoyage_logs.py`.
1. Arguments : `dossier`, `--jours` (défaut 30) et l'option `--supprimer` (`action="store_true"`).
2. Le script parcourt les `*.log` du dossier et affiche pour chacun : nom, taille en Ko et âge en jours.
3. **Par défaut, il ne supprime rien** : il indique `à supprimer (simulation)` pour les fichiers plus vieux que `--jours`.
4. Avec `--supprimer`, il supprime réellement ces fichiers (`Path.unlink`).
5. Il affiche en fin l'espace concerné.
6. Si le dossier n'existe pas, il le dit et retourne un code d'erreur.

> **Bonne pratique à retenir** : tout script qui supprime doit proposer un mode **simulation** (« dry-run ») et l'utiliser par défaut.

---

## E4.3 : Variables d'environnement ★
**Thème** : `os.environ`

**À faire** : `exercices/e4_3_env.py`.
1. Affichez l'utilisateur courant avec `getpass.getuser()` (fonctionne sous Windows et Linux).
2. Lisez la variable `TP_ENV` avec `os.environ.get("TP_ENV", "dev")`.
3. Si elle vaut `prod`, affichez `Attention : mode production`.
4. Lancez le script trois fois : sans variable, avec `TP_ENV=dev`, avec `TP_ENV=prod` (commandes dans le tableau de la section 2).

---

## E4.4 : Lancer une commande système ★★★
**Thème** : `subprocess`

**À faire** : `exercices/e4_4_ping.py`.
1. Écrivez `ping_hote(ip, delai=2)` qui retourne `True` ou `False`.
   - Construisez la commande **sous forme de liste** : `["ping", "-n", "1", "-w", "2000", ip]` sous Windows, `["ping", "-c", "1", "-W", "2", ip]` sous Linux (choix avec `platform.system()`).
   - Utilisez `subprocess.run(commande, check=False, capture_output=True, text=True, errors="replace", timeout=delai + 3)`.
   - Le succès est `returncode == 0`.
   - Gérez `subprocess.TimeoutExpired` et `FileNotFoundError` (commande absente) en retournant `False`.
2. Testez sur `127.0.0.1` (attendu `True`) puis sur `192.0.2.20` (attendu `False`).
3. Récupérez le nom de la machine en lançant la commande `hostname` (identique sous Windows et Linux) et affichez-le.

**Questions**
- Pourquoi la commande est-elle une **liste** et pas une chaîne ?
- Pourquoi ne faut-il pas écrire `shell=True` quand une partie de la commande vient de l'utilisateur ?

> **Piège Windows (à vérifier dans votre environnement)** : dans certains cas, `ping` peut retourner 0 alors que la réponse est « Hôte de destination inaccessible » venant d'un routeur. Si vous l'observez, ajoutez un contrôle : la sortie doit contenir `TTL`.

---

## E4.5 : Un journal à la place de `print` ★★
**Thème** : `logging`

**À faire** : copiez `e4_4_ping.py` en `e4_5_ping_journal.py`.
1. Configurez `logging.basicConfig` avec le niveau `INFO`, le format `%(asctime)s %(levelname)s %(message)s` et **deux sorties** : le fichier `sante.log` et la console.
2. Pour chaque ping d'un hôte de l'inventaire, journalisez `INFO` si l'hôte répond, `ERROR` sinon.
3. Vérifiez le contenu de `sante.log`.

**Question** : citez deux avantages de `logging` sur `print`.

---

## E4.6 : Extraire des informations avec une expression régulière ★★★
**Thème** : `re`

**À faire** : `exercices/e4_6_regex.py`.
1. Dans `data/app.log`, repérez les lignes `connexion ... refusee depuis <adresse IP>`.
2. Avec `re`, extrayez l'adresse IP (motif : `\d{1,3}(?:\.\d{1,3}){3}`).
3. Comptez les refus **par adresse IP** (dictionnaire).
4. Attendu : `10.0.0.15 : 2 refus` et `10.0.0.23 : 1 refus`.

---

# ÉTAPE 5 : Interroger une API

> Lancez `api_simulee.py` dans un second terminal et définissez la variable `TP_TOKEN` (voir section 2) dans le terminal où vous exécutez vos scripts.

## E5.1 : Premier appel d'API ★★
**Thème** : `requests`, JSON, secrets

**À faire** : `exercices/e5_1_api.py`.
1. Lisez le jeton dans la variable d'environnement `TP_TOKEN` (jamais dans le code).
2. Appelez `GET http://127.0.0.1:8000/serveurs` avec l'en-tête `Authorization: Bearer <jeton>` et un **timeout** de 3 secondes.
3. Affichez le code de statut puis le contenu (`.json()`).
4. Testez avec un mauvais jeton : que devient le code de statut ?
5. Testez la même requête avec `curl` (voir section 3.6) et comparez.

---

## E5.2 : Superviser plusieurs serveurs sans planter ★★★
**Thème** : `requests`, gestion des erreurs

**À faire** : `exercices/e5_2_supervision.py`.
1. Écrivez `lire_serveur(nom, jeton)` : appelle `GET /serveurs/<nom>`, retourne le dictionnaire de mesures, ou `None` en cas de problème.
2. Gérez séparément :
   - une **erreur HTTP** (401, 404) avec `raise_for_status()` et `requests.HTTPError`, en affichant le code ;
   - un **problème réseau** (`requests.RequestException` : API arrêtée, timeout).
3. Interrogez `srv-web01`, `srv-web02` et `srv-inconnu`. Attendu : deux lignes de mesures et un message d'erreur 404 **sans arrêt du programme**.
4. Arrêtez l'API (Ctrl+C dans son terminal) et relancez votre script : le message doit rester propre.

---

# ÉTAPE 6 : Qualité

## E6.1 : Écrire des tests ★★
**Thème** : tests (`assert`, `pytest`)

**À faire** : `test_outils.py` à la racine, à côté de `outils.py`.
1. Testez `statut` avec `pytest.mark.parametrize` sur les valeurs : 10, 69, 70, 89, 90, 100.
2. Testez `compter_niveaux` sur une petite liste de lignes écrite dans le test.
3. Testez `compter_par` sur une **liste vide** (cas limite).
4. Lancez `python -m pytest -v`. Provoquez volontairement un échec (changez une valeur attendue) pour lire le rapport, puis corrigez.
5. **Bonus** : testez une fonction qui lit un fichier avec la fixture `tmp_path` de pytest (fichier temporaire).

---

## E6.2 : Faire propre avec un linter ★★
**Thème** : qualité (PEP 8, lint)

**À faire**
1. Lancez `python -m ruff check .` sur votre projet.
2. Corrigez toutes les alertes (imports inutilisés, variables jamais utilisées, f-strings sans variable…).
3. Si l'outil signale `subprocess.run` sans `check`, ajoutez `check=False` : c'est une manière d'écrire **explicitement** votre intention.
4. Relancez jusqu'à `All checks passed!`.

---

## E6.3 : Versionner avec Git ★★
**Thème** : Git et secrets

**À faire** (les commandes sont identiques sous Windows et Linux)
1. `git init`, puis créez un fichier `.gitignore` contenant :
   ```
   .venv/
   __pycache__/
   .pytest_cache/
   .ruff_cache/
   .env
   sante_parc.log
   sante.log
   rapport_*.json
   data/logs/
   ```
2. Faites un premier commit avec un message clair (`git add`, `git commit -m "..."`).
3. Créez la branche `feature/rapport-json`, ajoutez une modification, commitez, revenez sur `main` et **fusionnez** (`git merge`).
4. **Contrôle de sécurité** : vérifiez qu'aucun secret n'est dans l'historique : `git log -p -S "tp-secret"`. Rien ne doit apparaître dans **vos** scripts (seul `api_simulee.py` contient légitimement le jeton côté serveur).
5. **Bonus (en binôme)** : provoquez un conflit en modifiant la même ligne sur deux branches, puis résolvez-le.

---

## E6.4 : Écrire plus court ★★
**Thème** : compréhensions de listes

**À faire**
1. Réécrivez `filtrer_actifs` et la liste des noms actifs de E2.1 avec une **compréhension de liste**.
2. Construisez avec une **compréhension de dictionnaire** `{nom: ip}` à partir de l'inventaire CSV.
3. Comparez la lisibilité des deux écritures : dans quels cas la boucle classique reste-t-elle préférable ?

---

## E6.5 : Auditer un script douteux ★★★
**Thème** : sécurité, qualité, relecture de code (compétence clé face à du code généré par une IA)

Voici un script écrit « à toute vitesse » :

```python
import subprocess
import requests

TOKEN = "tp-secret-123"

def verifier(hote):
    try:
        r = requests.get("http://127.0.0.1:8000/serveurs/" + hote,
                         headers={"Authorization": "Bearer " + TOKEN})
        data = r.json()
        print(data)
        subprocess.run("ping -n 1 " + hote, shell=True)
        if data["cpu"] > 90:
            print("alerte")
    except:
        pass

verifier(input("hote : "))
```

**À faire**
1. **Sans exécuter le script**, listez au moins **8 défauts** (sécurité, robustesse, portabilité, lisibilité, qualité).
2. Classez-les par gravité.
3. Réécrivez le script corrigé, avec un test `pytest` sur au moins une fonction.

---

# ÉTAPE 7 : TP récapitulatif — « Rapport de santé du parc »

## Contexte

Chaque matin, l'équipe d'Acme veut savoir en un coup d'œil si les serveurs du parc vont bien. Vous automatisez ce contrôle dans un script `sante_parc.py`, que l'on pourra ensuite planifier (tâche planifiée Windows ou `cron` sous Linux) ou brancher sur un pipeline.

## Travail demandé

Le script doit :

| Réf. | Exigence |
|------|----------|
| F1 | Lire l'inventaire CSV et ne conserver que les serveurs **actifs** |
| F2 | Lire les **seuils** et les paramètres de l'API dans `config.yaml` |
| F3 | Pour chaque serveur : tester le **ping** (Windows et Linux). S'il ne répond pas, statut `INJOIGNABLE` et pas d'appel d'API |
| F4 | Sinon, interroger l'**API** (jeton lu dans la variable d'environnement `TP_TOKEN`) pour obtenir CPU, RAM et disque |
| F5 | Évaluer chaque mesure (`OK`, `AVERTISSEMENT`, `CRITIQUE`) et retenir **le pire** statut du serveur. Si l'API est en erreur : statut `INCONNU` |
| F6 | **Journaliser** les opérations et les erreurs (fichier `sante_parc.log` et console) |
| F7 | Produire un **rapport JSON** (`rapport_sante.json`) contenant la date de génération et le résultat de chaque serveur |
| F8 | Accepter des **arguments** : `--inventaire`, `--config`, `--sortie` (valeurs par défaut sensées) |
| F9 | Retourner un **code de sortie** : `0` tout va bien, `1` au moins un avertissement, `2` au moins un critique/injoignable/inconnu, `3` erreur du script (fichier absent, jeton absent…) |

### Contraintes de qualité

| Réf. | Contrainte |
|------|------------|
| Q1 | Aucun secret dans le code ni dans Git |
| Q2 | Pas de `shell=True`, pas de `except:` nu, **timeout** sur chaque appel réseau |
| Q3 | Des **fonctions courtes** avec docstring ; un `main()` et `if __name__ == "__main__"` |
| Q4 | Au moins **4 tests pytest** (dont un cas limite et un fichier temporaire avec `tmp_path`) |
| Q5 | `ruff check .` sans alerte |
| Q6 | Projet **versionné avec Git**, historique lisible (au moins 5 commits, une branche fusionnée) |
| Q7 | Un `README.md` : but, prérequis, installation et exécution **sous Windows et sous Linux**, signification des codes de sortie |
| Q8 | Dans le README, citez **deux informations tirées de la documentation officielle** (en anglais) de `requests`, `argparse` ou `pytest`, avec le lien |

### Résultat attendu avec le jeu de données fourni

Console (extrait) :

```
... INFO srv-web01   OK
... INFO srv-web02   CRITIQUE
... INFO srv-db01    INJOIGNABLE
... INFO srv-ad01    OK
... INFO Terminé, code de retour 2
```

Extrait de `rapport_sante.json` :

```json
{
  "genere_le": "2026-11-30T09:12:45",
  "serveurs": [
    {
      "nom": "srv-web01",
      "ip": "127.0.0.11",
      "mesures": {"cpu": 35, "ram": 62, "disque": 48},
      "detail": {"cpu": "OK", "ram": "OK", "disque": "OK"},
      "statut": "OK"
    },
    {
      "nom": "srv-db01",
      "ip": "192.0.2.20",
      "statut": "INJOIGNABLE"
    }
  ]
}
```

(`srv-bkp01` est inactif : il n'apparaît pas.)

### Lancer le script

| | Windows (PowerShell) | Linux (bash) |
|---|----------------------|--------------|
| Définir le jeton | `$env:TP_TOKEN = "tp-secret-123"` | `export TP_TOKEN=tp-secret-123` |
| Lancer | `py sante_parc.py` | `python3 sante_parc.py` |
| Code de retour | `echo $LASTEXITCODE` | `echo $?` |

### Jalons conseillés

1. **Jalon A** : lecture de l'inventaire et de la configuration, journalisation, arguments.
2. **Jalon B** : ping et appel d'API pour un serveur, puis pour tous.
3. **Jalon C** : évaluation des seuils, rapport JSON, code de sortie.
4. **Jalon D** : tests, lint, Git, README.

### Scénarios à tester (liste de recette)

- Tous les serveurs sains (changez les seuils dans le YAML) : code `0`.
- Un seul avertissement : code `1`.
- Cas fourni (un critique, un injoignable) : code `2`.
- API arrêtée : statut `INCONNU` pour les serveurs qui répondent au ping, **pas de plantage**.
- Variable `TP_TOKEN` absente : message clair, code `3`.
- Inventaire inexistant (`--inventaire nope.csv`) : message clair, code `3`.
- Mauvais jeton : erreur gérée, statut `INCONNU`.

### Pour aller plus loin (facultatif)

- Ajoutez une option `--format texte|json`.
- Remplacez les valeurs d'un test par une **fausse réponse d'API** (`monkeypatch`) pour tester sans réseau.
- Planifiez le script (planificateur de tâches Windows ou `cron`).
- Ajoutez un mode `--serveur NOM` pour ne contrôler qu'une machine.

---

## Barème du TP (sur 20, à adapter)

| Critère | Points | Ce qui est regardé |
|---------|--------|--------------------|
| Fonctionnement | 5 | F1 à F9, résultat conforme sur la liste de recette |
| Robustesse | 3 | Erreurs prévues et gérées, messages clairs, codes de sortie |
| Sécurité | 3 | Pas de secret en dur, pas de `shell=True`, timeouts, entrées vérifiées |
| Tests | 3 | Pertinence, cas limites, tests qui passent |
| Qualité du code | 2 | Fonctions courtes, noms clairs, docstrings, `ruff` propre |
| Git | 2 | Historique lisible, `.gitignore` correct, aucun secret versionné |
| Documentation | 2 | README exploitable sous Windows et Linux, sources officielles citées |

*Si une IA a été utilisée pour une partie du travail, joindre un court journal : ce qui a été demandé, ce qui a été corrigé, comment le résultat a été vérifié. Un code généré non compris et non testé ne rapporte pas de points.*
