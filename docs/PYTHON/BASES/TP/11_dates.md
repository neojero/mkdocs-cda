# Exercice 11 : Dates et manipulation

> **Niveau** : intermédiaire · **Durée estimée** : 45 minutes · **Prérequis** : exercices 5, 9 et 10

---

## 1. Objectifs

- Créer et afficher des dates et heures avec `datetime`.
- Convertir texte ↔ date (`strptime` / `strftime`).
- Calculer avec `timedelta`.
- Comparer des dates et gérer les formats invalides.

---

## 2. Rappels de cours

### Les classes principales (module `datetime`)

| Classe | Contenu |
|--------|---------|
| `date` | année, mois, jour |
| `time` | heure, minute, seconde |
| `datetime` | date + heure |
| `timedelta` | une durée |

```python
from datetime import date, datetime, timedelta

aujourdhui = date.today()
maintenant = datetime.now()
noel = date(2026, 12, 25)
```

### Formater (date → texte) et analyser (texte → date)

```python
maintenant.strftime("%d/%m/%Y %H:%M")
datetime.strptime("25/12/2026", "%d/%m/%Y")
```

| Code | Sens |
|------|------|
| `%d` `%m` `%Y` | jour, mois, année (4 chiffres) |
| `%H` `%M` `%S` | heure, minute, seconde |
| `%A` `%B` | nom du jour, du mois (selon la langue du système) |

### Calculs

```python
demain = date.today() + timedelta(days=1)
ecart = noel - date.today()     # un timedelta
ecart.days
```

### Format ISO 8601

`date.today().isoformat()` donne `2026-12-11` : format idéal pour stocker (et trier) des dates, notamment en JSON.

### Fuseaux horaires

`datetime.now()` est « naïf » (sans fuseau). Pour un fuseau explicite : module `zoneinfo`.

---

## 3. Énoncé

Crée `ex11_dates.py`.

1. **Aujourd'hui** : affiche la date du jour au format `JJ/MM/AAAA` puis au format ISO.
2. **Âge** : demande une date de naissance au format `JJ/MM/AAAA` et calcule l'âge en années (attention à l'anniversaire pas encore passé cette année).
3. **Compte à rebours** : nombre de jours restants avant le 1er janvier de l'année prochaine.
4. **Jour de la semaine** : trouve le jour de la semaine d'une date saisie (en toutes lettres, en français : prévois ta propre liste de noms).
5. **Ajout** : à partir d'une date saisie, calcule la date +30 jours, +1 semaine, −90 jours.
6. **Validation** : écris `parser_date(texte)` qui retourne un objet `date` ou `None`. Vérifie la **forme** avec une regex (exercice 5), puis la **validité réelle** avec `strptime` (teste `31/02/2026` et `29/02/2028`).
7. **Tri** : trie une liste de dates saisies au format texte, de la plus ancienne à la plus récente.
8. **Dates limites** : pour une liste `[("Lait", "15/12/2026"), ("Pain", "01/12/2026")]`, affiche les produits **périmés** par rapport à aujourd'hui et ceux qui périment dans moins de 3 jours.

---

## 4. Pistes

- Âge : `annee_actuelle - annee_naissance`, moins 1 si l'anniversaire n'est pas encore passé : compare `(mois, jour)`.
- `date.weekday()` renvoie 0 pour lundi.
- Un `ValueError` est levé par `strptime` en cas de date invalide.
- On peut comparer directement deux dates avec `<`, `>`, `==`.

---

## 5. Bonnes pratiques

1. **Stocke** en ISO, **affiche** au format de l'utilisateur.
2. Ne manipule jamais les dates comme du texte ou des nombres.
3. Gère toujours l'échec de `strptime`.
4. Pour les durées, utilise `timedelta` plutôt que des calculs à la main.
5. Pense aux fuseaux horaires dès qu'une application est utilisée dans plusieurs pays.

---

## 6. Critères de réussite

- [ ] Mon calcul d'âge est exact le jour d'anniversaire et la veille
- [ ] `31/02/2026` est refusée, `29/02/2028` acceptée
- [ ] Mes dates sont triées chronologiquement et non alphabétiquement
- [ ] Je sais passer de date à texte et inversement

---

## 7. Pour aller plus loin

- Découvre `dateutil` (`relativedelta`) pour « +1 mois ».
- Explore `zoneinfo` pour convertir entre fuseaux.

*Prochain exercice : **12 · Lecture et écriture de fichiers**.*
