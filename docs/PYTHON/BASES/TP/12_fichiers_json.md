# Exercice 12 : Lecture et écriture de fichiers (texte et JSON)

> **Niveau** : intermédiaire · **Durée estimée** : 60 minutes · **Prérequis** : exercices 7, 9, 10 et 11

---

## 1. Objectifs

- Lire et écrire des fichiers texte avec `with open(...)`.
- Choisir le bon mode (`r`, `w`, `a`) et l'encodage.
- Sérialiser et désérialiser du **JSON**.
- Gérer les chemins avec `pathlib`.
- Sauvegarder des dates en JSON.

---

## 2. Rappels de cours

### Ouvrir un fichier : toujours avec `with`

```python
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("Ligne 1\n")

with open("notes.txt", "r", encoding="utf-8") as f:
    contenu = f.read()          # tout
    # ou : for ligne in f:      # ligne par ligne
```

| Mode | Effet |
|------|-------|
| `"r"` | lecture (erreur si absent) |
| `"w"` | écriture, **écrase** le contenu |
| `"a"` | ajout en fin de fichier |

> **Toujours préciser** `encoding="utf-8"` : sinon Windows et Linux peuvent se comporter différemment avec les accents.

### `pathlib`

```python
from pathlib import Path
dossier = Path("data")
dossier.mkdir(exist_ok=True)
fichier = dossier / "courses.json"   # "/" fonctionne sur Windows ET Linux
fichier.exists()
```

### JSON

```python
import json

donnees = {"articles": [{"nom": "Pain", "qte": 2}]}

with open("courses.json", "w", encoding="utf-8") as f:
    json.dump(donnees, f, indent=2, ensure_ascii=False)

with open("courses.json", "r", encoding="utf-8") as f:
    donnees = json.load(f)
```

Types JSON gérés nativement : `dict`, `list`, `str`, `int`, `float`, `bool`, `None`. **Pas** les `date` ni les `set` : il faut les convertir (par exemple `date.isoformat()` à l'écriture, `date.fromisoformat()` à la lecture).

---

## 3. Énoncé

Crée `ex12_fichiers.py`, dans un dossier `data/` créé par le programme.

### Partie A : Fichier texte

1. Écris 5 lignes dans `data/notes.txt` (avec accents), puis relis-les une par une avec leur numéro.
2. Ajoute une 6e ligne **sans écraser** le contenu.
3. Affiche le nombre de lignes et de mots du fichier.

### Partie B : Chemins

Avec `pathlib`, vérifie l'existence de `data/notes.txt`, affiche son nom, son extension, la taille en octets, puis liste tous les fichiers `.txt` du dossier.

### Partie C : JSON

1. Sauvegarde une liste d'articles (`nom`, `quantite`, `date_ajout`) dans `data/courses.json`.
2. Recharge-la et affiche-la.
3. Ajoute un article, puis resauvegarde.
4. **Dates** : stocke `date_ajout` au format ISO et reconvertis-la en objet `date` au chargement.

### Partie D : Robustesse

Écris deux fonctions :
- `charger(chemin)` : retourne la liste ; si le fichier n'existe pas, retourne une liste vide ; si le JSON est corrompu, signale l'erreur proprement.
- `sauvegarder(chemin, donnees)` : crée le dossier parent si besoin.

Teste avec : fichier absent, fichier vide, JSON volontairement cassé.

---

## 4. Pistes

- Erreurs à gérer : `FileNotFoundError`, `json.JSONDecodeError`.
- `Path.read_text(encoding=...)` et `write_text` simplifient les petits fichiers.
- `ensure_ascii=False` conserve les accents lisibles dans le JSON.
- Écrire d'abord dans un fichier temporaire puis renommer évite de corrompre les données en cas de plantage (idée avancée).

---

## 5. Bonnes pratiques

1. **Toujours** `with` : le fichier est fermé même en cas d'erreur.
2. **Toujours** `encoding="utf-8"`.
3. Construis les chemins avec `pathlib`, pas avec des `+` de chaînes.
4. Attention au mode `"w"` : il efface sans prévenir.
5. Sépare la **logique** (fonctions) de la **persistance** (fichiers).

---

## 6. Critères de réussite

- [ ] Les accents sont préservés dans les fichiers
- [ ] Mon programme fonctionne sous Windows **et** Linux (chemins)
- [ ] Les dates survivent à l'aller-retour JSON
- [ ] Fichier absent, vide ou corrompu : aucun plantage

---

## 7. Pour aller plus loin

- Découvre les formats `csv` et `sqlite3`.
- Compare `json.dump` et `json.dumps`.

*Prochain exercice : **13 · Débogage et tests simples**.*
