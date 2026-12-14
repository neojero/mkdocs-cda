# Exercice 13 : Débogage et tests simples

> **Niveau** : intermédiaire · **Durée estimée** : 60 minutes · **Prérequis** : exercices 8, 9 et 10

---

## 1. Objectifs

- Adopter une méthode pour trouver un bug.
- Lire un traceback.
- Utiliser `print`, `assert` et le débogueur (`breakpoint()` / éditeur).
- Écrire des tests avec `assert`, puis avec `pytest`.

---

## 2. Rappels de cours

### Les trois familles d'erreurs

| Famille | Exemple | Détection |
|---------|---------|-----------|
| Syntaxe | parenthèse manquante | Python refuse de démarrer |
| Exécution | `ZeroDivisionError` | plantage avec traceback |
| **Logique** | mauvais calcul | aucune erreur, mais résultat faux |

Les erreurs logiques sont les plus difficiles : il faut des tests.

### Méthode de débogage

1. **Reproduire** le bug de façon fiable.
2. **Lire** le message (dernière ligne = type d'erreur, lignes du dessus = chemin).
3. **Formuler une hypothèse**.
4. **Vérifier** (print, débogueur) et corriger **une chose à la fois**.
5. **Ajouter un test** pour que le bug ne revienne pas.

### Outils

```python
print(f"{variable=}")        # affiche nom et valeur
assert x > 0, "x doit être positif"
breakpoint()                  # lance le débogueur pdb
```

Commandes `pdb` : `n` (ligne suivante), `s` (entrer dans la fonction), `c` (continuer), `p variable` (afficher), `q` (quitter).

Dans VS Code, un clic dans la marge pose un **point d'arrêt** et F5 lance le débogage.

### Tests avec `pytest`

```text
projet/
├── src/calculs.py
└── tests/test_calculs.py
```

```python
# tests/test_calculs.py
from calculs import calculer_ttc

def test_ttc_standard():
    assert calculer_ttc(100, 0.20) == 120

def test_ttc_zero():
    assert calculer_ttc(0, 0.20) == 0
```

Installation : `pip install pytest`. Lancement : `pytest` (les fichiers `test_*.py` et fonctions `test_*` sont détectés automatiquement). Pour tester une exception : `with pytest.raises(ValueError):`.

---

## 3. Énoncé

### Partie A : Chasse aux bugs

Voici cinq fonctions contenant chacune un bug. **Ne les corrige pas à l'œil** : applique la méthode.

```python
def moyenne(nombres):
    return sum(nombres) / len(nombres) + 1

def est_majeur(age):
    return age > 18

def dernier_element(liste):
    return liste[len(liste)]

def compter_mots(texte):
    return len(texte.split(" "))   # essaie avec "a  b" (deux espaces)

def doubler_tous(liste):
    for x in liste:
        x = x * 2
    return liste
```

Pour chacune : écris le test qui **échoue**, explique la cause en commentaire, corrige, vérifie que le test passe.

### Partie B : Débogueur

Choisis une de tes fonctions des exercices précédents, place un `breakpoint()` (ou un point d'arrêt dans ton éditeur) et exécute-la pas à pas en observant les variables.

### Partie C : Tests avec `assert`

Pour trois fonctions de l'exercice 8, écris 3 tests chacune : cas normal, cas limite (0, vide, négatif), cas d'erreur.

### Partie D : `pytest`

1. Installe `pytest` dans ton venv.
2. Transforme tes `assert` en fonctions `test_*` dans `tests/`.
3. Lance `pytest -v`, provoque un échec volontaire, lis le rapport.
4. Teste qu'une fonction **lève bien** une exception attendue.
5. Découvre `@pytest.mark.parametrize` pour tester plusieurs entrées en une fois.

---

## 4. Pistes

- Pour importer `src/` dans les tests, lance `pytest` depuis la racine du projet et ajoute un fichier `conftest.py` vide ou configure `pythonpath` dans `pyproject.toml`.
- Un bon test est **petit, indépendant et nommé clairement**.
- Teste les **cas limites** : liste vide, zéro, valeurs négatives, `None`.

---

## 5. Bonnes pratiques

1. Un bug trouvé = un test ajouté.
2. Ne corrige pas plusieurs choses à la fois.
3. Préfère le débogueur à une pluie de `print`, et retire les `print` de debug ensuite.
4. Les `assert` servent à tester et à vérifier des hypothèses internes, pas à valider la saisie utilisateur (utilise `raise` pour ça).
5. Lance les tests **souvent**.

---

## 6. Critères de réussite

- [ ] Les 5 bugs sont corrigés, chacun avec un test
- [ ] J'ai utilisé le débogueur au moins une fois
- [ ] `pytest -v` passe entièrement
- [ ] Je sais écrire un test d'exception et un test paramétré

---

## 7. Pour aller plus loin

- Mesure la couverture avec `pytest-cov`.
- Découvre `logging` et les linters (`ruff`, `flake8`).

*Prochaine étape : **14 · TP final : liste de courses (CRUD)**.*
