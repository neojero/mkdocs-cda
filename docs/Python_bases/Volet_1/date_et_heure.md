---
title: "Dates et heures en Python : datetime, timedelta, fuseaux"
description: "Manipulez les dates en Python avec le module datetime : obtenir maintenant, calculer avec timedelta, convertir une chaîne (strptime) et gérer les fuseaux (zoneinfo)."
url: https://blog.stephane-robert.info/docs/developper/programmation/python/datetime/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.1.4
author: Stéphane Robert
publish_date: 2026-07-02T00:00:00.000Z
---

Aller au contenu

Développement medium

# Dates et heures en Python : datetime, timedelta, fuseaux

 

  

Publié le 2 juillet 2026

Glossaire : activé

30 min de lecture

![logo python](../../img.png)

**Le module standard `datetime` gère tout ce qui touche aux dates et aux heures en [Python](/docs/developper/programmation/python/) : créer une date, calculer une échéance, mesurer un écart, convertir une chaîne en date.** Il fournit quatre classes clés : **`date`** (une date), **`time`** (une heure), **`datetime`** (les deux) et **`timedelta`** (une durée). Ce guide couvre l'obtention de la **date actuelle**, l'**arithmétique** avec `timedelta`, la **conversion** texte-date avec `strptime`, et la gestion des **fuseaux horaires** avec `zoneinfo`.

Il s'adresse aux développeurs qui horodatent des logs, calculent des échéances ou lisent des dates depuis un fichier. Un concept structure tout : une date peut être **naïve** (sans fuseau) ou **consciente** (avec fuseau). Pour le **formatage** détaillé d'une date en texte, voir le guide [formatage de chaînes](/docs/developper/programmation/python/formatage-chaine/). Tous les exemples ont été exécutés avec **Python 3.12**.

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* Distinguer les classes **`date`**, **`time`**, **`datetime`** et **`timedelta`**.
* Obtenir la **date et l'heure actuelles** proprement.
* **Calculer** des échéances et des écarts avec `timedelta`.
* **Convertir** une chaîne en date avec `strptime`.
* Gérer les **fuseaux horaires** avec `zoneinfo` et UTC.

## Les classes date, time et datetime

Section intitulée « Les classes date, time et datetime »

Le module propose **quatre** classes complémentaires. On choisit selon ce que l'on manipule : un jour, un horaire, un instant complet ou une durée.

```
from datetime import date, time, datetime, timedelta

date(2026, 7, 2)                  # une date : 2026-07-02
time(14, 30)                      # une heure : 14:30:00
datetime(2026, 7, 2, 14, 30)      # date + heure : 2026-07-02 14:30:00
timedelta(days=7)                 # une durée : 7 jours
```

Une fois un objet `datetime` créé, on accède à ses composants par des attributs :

```
dt = datetime(2026, 7, 2, 14, 30)
print(dt.year, dt.month, dt.day)   # 2026 7 2
print(dt.hour, dt.minute)          # 14 30
```

## Obtenir la date et l'heure actuelles

Section intitulée « Obtenir la date et l'heure actuelles »

Pour l'instant présent, **`datetime.now()`** renvoie la date et l'heure **locales**, et **`date.today()`** la date seule.

```
from datetime import datetime, date, timezone

datetime.now()                  # 2026-07-02 14:30:12.345
date.today()                    # 2026-07-02
datetime.now(timezone.utc)      # même instant, en UTC
```

## Calculer avec timedelta

Section intitulée « Calculer avec timedelta »

Un **`timedelta`** représente une **durée**. On l'ajoute ou on le soustrait à une date pour obtenir une **échéance**.

```
from datetime import datetime, timedelta

maintenant = datetime.now()

dans_une_semaine = maintenant + timedelta(days=7)
il_y_a_deux_heures = maintenant - timedelta(hours=2)
echeance = maintenant + timedelta(days=1, hours=12)   # combinable
```

Inversement, **soustraire deux dates** donne un `timedelta`, ce qui répond à la question « combien de temps entre A et B ? ».

```
from datetime import date

ecart = date(2026, 12, 25) - date(2026, 7, 2)
print(ecart.days)             # 176  → jours avant Noël
```

L'attribut **`.days`** donne le nombre de jours entiers, et **`.total_seconds()`** la durée totale en secondes, pratique pour convertir en heures ou minutes.

## Convertir entre texte et date

Section intitulée « Convertir entre texte et date »

Les dates arrivent souvent sous forme de **texte** (fichier, API, saisie). La méthode **`strptime`** (*string parse time*) lit une chaîne selon un **format** décrit par des codes.

```
from datetime import datetime

saisie = "02/07/2026 14:30"
dt = datetime.strptime(saisie, "%d/%m/%Y %H:%M")
print(dt)     # 2026-07-02 14:30:00
```

Les codes de format sont standards : **`%d`** jour, **`%m`** mois, **`%Y`** année (4 chiffres), **`%H`** heure, **`%M`** minute, **`%S`** seconde. L'opération **inverse**, produire du texte à partir d'un `datetime`, se fait avec **`strftime`** :

```
dt.strftime("%d/%m/%Y")         # '02/07/2026'
```

## Gérer les fuseaux horaires

Section intitulée « Gérer les fuseaux horaires »

Une date **naïve** ignore le fuseau ; une date **consciente** (*aware*) le connaît. Dès qu'un programme touche plusieurs régions, il faut des dates **conscientes**. Depuis **Python 3.9**, le module **`zoneinfo`** fournit les fuseaux, sans dépendance externe.

```
from datetime import datetime, timezone
from zoneinfo import ZoneInfo

paris = datetime(2026, 7, 2, 14, 0, tzinfo=ZoneInfo("Europe/Paris"))
print(paris)                        # 2026-07-02 14:00:00+02:00

en_utc = paris.astimezone(timezone.utc)
print(en_utc)                       # 2026-07-02 12:00:00+00:00
```

On attache un fuseau à la création avec **`tzinfo`**, puis **`astimezone`** convertit vers un autre fuseau. `zoneinfo` remplace l'ancienne bibliothèque tierce `pytz`.

## Les timestamps Unix

Section intitulée « Les timestamps Unix »

Un **timestamp** est le nombre de secondes écoulées depuis le 1er janvier 1970 (UTC). C'est le format d'échange le plus universel entre systèmes. On convertit dans les deux sens :

```
from datetime import datetime, timezone

dt = datetime(2026, 7, 2, tzinfo=timezone.utc)
ts = dt.timestamp()                          # 1782950400.0
datetime.fromtimestamp(ts, timezone.utc)     # retour à un datetime
```

### Gestion des dates et heures avec les f-strings

En Python, la gestion des **dates et heures** est une tâche courante, que ce soit pour afficher des horodatages, générer des journaux d'activité ou formater des rapports. Les f-strings simplifient considérablement le formatage des dates en permettant d'intégrer directement les objets de type `datetime` dans une chaîne et de les formater selon vos besoins.

#### Le module `datetime`

Avant d’entrer dans les détails du formatage avec les f-strings, il faut d’abord rappeler que la gestion des dates et heures en Python passe par le module `datetime`. Il permet de créer des objets représentant des dates et des heures, que vous pouvez ensuite manipuler ou formater.

Voici un exemple basique pour créer une date et une heure avec ce module :

```py
from datetime import datetime

maintenant = datetime.now()
print(maintenant)
```

Cela affiche la date et l’heure actuelles sous la forme d’un objet `datetime`, comme `2024-10-05 14:23:45.678912`.

#### Formatage simple avec les f-strings

L’un des grands avantages des f-strings est leur capacité à formater directement les objets `datetime` en spécifiant le **format d'affichage** à l’intérieur des accolades `{}`. Vous pouvez utiliser la syntaxe suivante pour afficher une date dans le format de votre choix :

```py
from datetime import datetime

maintenant = datetime.now()
message = f"Nous sommes le {maintenant:%d/%m/%Y}"
print(message)
```

Dans cet exemple, vous spécifiez le format de la date à l’aide de `:%d/%m/%Y`, ce qui signifie :

* `%d` pour le jour du mois sur deux chiffres,
* `%m` pour le mois sur deux chiffres,
* `%Y` pour l'année sur quatre chiffres.

Le résultat sera quelque chose comme :

```py
Nous sommes le 05/10/2024
```

#### Formatage complet : date et heure

Vous pouvez également formater une date avec l'heure en utilisant des spécificateurs supplémentaires. Par exemple, pour afficher la date avec l'heure complète en heures, minutes et secondes, vous pouvez écrire :

```py
message = f"La date et l'heure actuelles sont {maintenant:%d/%m/%Y %H:%M:%S}"
print(message)
```

Ici, les spécificateurs `:%H:%M:%S` ajoutent respectivement l’heure (`%H`), les minutes (`%M`) et les secondes (`%S`). Le résultat serait :

```py
La date et l'heure actuelles sont 05/10/2024 14:23:45
```

Cela est extrêmement pratique pour **générer des horodatages** dans des journaux ou des rapports.

#### Formats personnalisés

L’un des grands avantages du formatage avec les f-strings est la flexibilité offerte par les spécificateurs de format de **datetime**. Je peux créer des formats très personnalisés selon vos besoins. Par exemple, si vous voulez afficher la date sous la forme « Samedi, 05 Octobre 2024 », vous pouvez le faire ainsi :

```py
message = f"Aujourd'hui, c'est {maintenant:%A, %d %B %Y}"
print(message)
```

* `%A` affiche le nom complet du jour de la semaine,
* `%B` affiche le nom complet du mois.

Le résultat sera :

```py
Aujourd'hui, c'est Samedi, 05 Octobre 2024
```

Vous pouvez ajuster ces spécificateurs selon le besoin, par exemple pour raccourcir les noms des jours ou des mois avec `%a` pour le jour en version abrégée et `%b` pour le mois en version abrégée.

#### Manipuler des objets `timedelta`

Le module `datetime` permet aussi de travailler avec des durées, représentées par des objets `timedelta`. Cela vous permet, par exemple, de calculer des intervalles de temps, puis d'afficher le résultat avec une f-string.

Voici comment ajouter un **délai** de 7 jours à la date actuelle et l'afficher :

```py
from datetime import timedelta

dans_une_semaine = maintenant + timedelta(days=7)
message = f"Dans une semaine, nous serons le {dans_une_semaine:%d/%m/%Y}"
print(message)
```

Cela permet d'afficher la date d’aujourd’hui plus 7 jours, tout en utilisant le même formatage que précédemment.

#### Conversion de fuseaux horaires

Si vous travaillez avec des **fuseaux horaires**, vous pouvez aussi manipuler les dates et heures avec le module `pytz` ou la classe `timezone` de Python. Voici comment afficher l'heure actuelle dans un fuseau horaire différent avec une f-string :

```py
from datetime import timezone

utc = maintenant.astimezone(timezone.utc)
message = f"L'heure actuelle en UTC est {utc:%Y-%m-%d %H:%M:%S %Z}"
print(message)
```

Le spécificateur `%Z` permet d'afficher le **nom du fuseau horaire** (`UTC` dans ce cas).

## À retenir

Section intitulée « À retenir »

* Le module `datetime` fournit **`date`**, **`time`**, **`datetime`** et **`timedelta`** ; on choisit selon le besoin.
* **`datetime.now()`** donne l'instant local ; **`datetime.now(timezone.utc)`** l'instant en UTC.
* **`datetime.utcnow()`** est **déprécié** (3.12) : préférez `now(timezone.utc)`.
* **`timedelta`** exprime une durée : on l'ajoute à une date, et soustraire deux dates en renvoie une.
* **`strptime`** lit une chaîne en date, **`strftime`** fait l'inverse (codes `%d`, `%m`, `%Y`).
* Depuis Python 3.9, **`zoneinfo`** gère les fuseaux sans dépendance (remplace `pytz`).
* Règle d'or : **stocker en UTC**, convertir à l'affichage.
