# Exercice 9 : Gestion des erreurs

> **Niveau** : intermédiaire · **Durée estimée** : 45 à 60 minutes · **Prérequis** : exercices 4 et 8

---

## 1. Objectifs

- Lire et comprendre un message d'erreur.
- Utiliser `try / except / else / finally`.
- Lever ses propres exceptions avec `raise`.
- Rendre une saisie utilisateur robuste.

---

## 2. Rappels de cours

### Exceptions courantes

| Exception | Cause typique |
|-----------|---------------|
| `ValueError` | `int("abc")` |
| `TypeError` | `"a" + 1` |
| `ZeroDivisionError` | `1 / 0` |
| `IndexError` | `liste[10]` hors limites |
| `KeyError` | clé absente d'un dict |
| `FileNotFoundError` | fichier inexistant |

### Structure complète

```python
try:
    n = int(saisie)
except ValueError:
    print("Nombre invalide")
except (TypeError, KeyError) as e:
    print(f"Autre problème : {e}")
else:
    print("Aucune erreur")      # exécuté si pas d'exception
finally:
    print("Toujours exécuté")   # nettoyage
```

### Lever une exception

```python
def retirer(solde, montant):
    if montant > solde:
        raise ValueError("Solde insuffisant")
```

### Exception personnalisée

```python
class ArticleIntrouvableError(Exception):
    """Levée quand un article n'existe pas."""
```

### Principe EAFP

« Il vaut mieux demander pardon que la permission » : on tente l'opération et on gère l'échec, plutôt que de tout tester avant.

---

## 3. Énoncé

Crée `ex09_erreurs.py`.

1. **Provoquer** : déclenche volontairement 5 exceptions différentes de la liste ci-dessus, lis chaque *traceback* et note le type et la ligne fautive en commentaire.
2. **Conversion sûre** : écris `convertir_en_entier(texte)` qui retourne l'entier, ou `None` si la conversion est impossible.
3. **Division** : `diviser(a, b)` qui gère la division par zéro avec un message clair (retour ou exception, à toi de choisir et de justifier).
4. **Saisie robuste** : reprends `saisir_entier` de l'exercice 8 avec `try/except` au lieu de `isdigit` (il doit accepter `-5` et refuser `abc`).
5. **Accès sécurisé** : lis un élément de liste par index et une clé de dict avec gestion de `IndexError` et `KeyError`.
6. **Exception personnalisée** : crée `QuantiteInvalideError` et une fonction `valider_quantite(q)` qui la lève si `q <= 0`.
7. **`finally`** : écris un exemple où `finally` affiche « Fin du traitement » même quand une erreur survient.
8. **Programme complet** : une boucle de saisie qui additionne des nombres jusqu'à ce que l'utilisateur tape `fin`, en ignorant poliment les saisies invalides.

---

## 4. Pistes

- Pour attraper plusieurs exceptions : `except (A, B):`.
- `except Exception as e` donne accès au message via `e`.
- Pour voir la chaîne complète d'une erreur : `traceback.print_exc()`.

---

## 5. Bonnes pratiques

1. **Capture des exceptions précises**, jamais un `except:` nu.
2. Ne masque pas les erreurs avec `pass` : au minimum, journalise ou affiche.
3. Garde le bloc `try` **le plus court possible**.
4. Utilise `raise` pour signaler un problème plutôt que de retourner un code d'erreur flou.
5. Utilise `finally` ou `with` pour libérer les ressources.

---

## 6. Critères de réussite

- [ ] Je sais lire un traceback de bas en haut
- [ ] Mes fonctions ne plantent pas sur des entrées invalides
- [ ] J'ai créé et levé une exception personnalisée
- [ ] Je sais expliquer `else` et `finally`

---

## 7. Pour aller plus loin

- Découvre `raise ... from ...` (chaînage d'exceptions).
- Explore le module `logging` pour remplacer `print` dans les erreurs.

*Prochain exercice : **10 · Modules et imports**.*
