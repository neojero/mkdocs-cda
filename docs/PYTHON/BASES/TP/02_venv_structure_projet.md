# Exercice 2 : Environnement `venv` et structure de projet

> **Niveau** : débutant · **Durée estimée** : 45 minutes · **Prérequis** : exercice 1

---

## 1. Objectifs

- Comprendre **pourquoi** on isole les dépendances d'un projet.
- Créer, activer et désactiver un environnement virtuel (`venv`) sous Windows et Linux.
- Utiliser `requirements.txt` pour reproduire un environnement.
- Organiser un projet avec une arborescence propre.
- Comprendre le rôle de `if __name__ == "__main__":`.

---

## 2. Rappels de cours

### Pourquoi un environnement virtuel ?

Deux projets peuvent avoir besoin de versions différentes d'une même bibliothèque. Un `venv` est un dossier contenant un Python et des paquets **propres à un seul projet**. Cela évite les conflits et protège le Python du système.

### Commandes essentielles

| Action | Windows (PowerShell) | Linux |
|--------|----------------------|-------|
| Créer | `python -m venv .venv` | `python3 -m venv .venv` |
| Activer | `.venv\Scripts\Activate.ps1` | `source .venv/bin/activate` |
| Désactiver | `deactivate` | `deactivate` |
| Exporter les paquets | `pip freeze > requirements.txt` | `pip freeze > requirements.txt` |
| Réinstaller | `pip install -r requirements.txt` | `pip install -r requirements.txt` |

!!! info "Windows"
    Si PowerShell refuse l'activation (politique d'exécution), utilise `cmd` avec `.venv\Scripts\activate.bat`, ou cherche la commande `Set-ExecutionPolicy` pour l'utilisateur courant.

Quand le venv est actif, l'invite affiche `(.venv)` au début de la ligne.

### Structure type d'un petit projet

```text
mon_projet/
├── .venv/              # environnement virtuel (jamais versionné)
├── src/
│   └── main.py         # point d'entrée
├── tests/              # tests (plus tard)
├── requirements.txt    # dépendances
├── .gitignore          # fichiers à ignorer par Git
└── README.md           # description du projet
```

### `if __name__ == "__main__":`

```python
def main():
    print("Le programme démarre")

if __name__ == "__main__":
    main()
```

Ce bloc ne s'exécute que si le fichier est **lancé directement**, pas s'il est importé par un autre fichier (utile à l'exercice 10).

---

## 3. Énoncé

### Partie A : Création du projet

1. Crée un dossier `liste_courses` avec l'arborescence ci-dessus (sans `tests/` rempli pour l'instant). Ce sera le projet du TP final.
2. Place-toi dans `liste_courses` et crée un venv nommé `.venv`.
3. Active-le et vérifie qu'il est bien actif (invite modifiée, et chemin renvoyé par `where python` / `which python`).

### Partie B : Dépendances

1. Dans le venv actif, installe `rich`.
2. Vérifie avec `pip list` que le venv ne contient que quelques paquets (comparé au Python global).
3. Génère `requirements.txt`.
4. **Test de reproductibilité** : supprime le dossier `.venv`, recrée-le, active-le puis réinstalle depuis `requirements.txt`.

### Partie C : Premier programme structuré

Dans `src/main.py` :
1. Écris une fonction `main()` qui affiche un message de bienvenue (avec `rich` si tu veux).
2. Protège son appel avec `if __name__ == "__main__":`.
3. Lance-le depuis la racine du projet.

### Partie D : Fichiers d'accompagnement

1. Écris un `.gitignore` qui ignore au minimum `.venv/` et `__pycache__/`.
2. Écris un `README.md` de 5 lignes : nom du projet, but, comment créer le venv, comment lancer.

---

## 4. Pistes

- **Créer** : le module à appeler avec `-m` s'appelle `venv`.
- **Reproductibilité** : `pip freeze` écrit sur la sortie standard, la redirection `>` l'envoie dans un fichier.
- **Suppression du dossier** : `rmdir /s /q .venv` (Windows), `rm -rf .venv` (Linux).
- **`.gitignore`** : une ligne par motif, par exemple `dossier/`.

---

## 5. Bonnes pratiques

1. **Un venv par projet**, jamais partagé.
2. **Ne versionne jamais** `.venv/` : seul `requirements.txt` fait foi.
3. Installe toujours après activation (vérifie l'invite `(.venv)`).
4. Nomme le dossier `.venv` : c'est la convention reconnue par les éditeurs.
5. Mets le code dans `src/` et garde la racine légère.

---

## 6. Critères de réussite

- [ ] `.venv` créé et activé sans erreur
- [ ] `requirements.txt` généré et réinstallable
- [ ] `main.py` s'exécute et n'appelle `main()` que via le bloc `__main__`
- [ ] `.gitignore` et `README.md` présents
- [ ] Je sais expliquer pourquoi on n'installe pas dans le Python global

---

## 7. Pour aller plus loin

- Compare `pip freeze` et `pip list`.
- Cherche à quoi sert `pip install --upgrade pip`.
- Découvre `pyproject.toml` (format moderne de configuration).

*Prochain exercice : **03 · Typage et manipulation**.*
