---
title: "Méthodes des chaînes Python : split, join, strip, replace"
description: "Manipulez le texte en Python avec les méthodes de chaînes : découper (split), assembler (join), nettoyer (strip), remplacer (replace), changer la casse. Guide testé."
url: https://blog.stephane-robert.info/docs/developper/programmation/python/chaines/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.1.4
author: Stéphane Robert
publish_date: 2026-07-02T00:00:00.000Z
---

Aller au contenu

Développement medium

# Méthodes des chaînes Python : split, join, strip, replace

 

  

Publié le 2 juillet 2026

Glossaire : activé

30 min de lecture

![logo python](../../img.png)

**Les chaînes de caractères [Python](/docs/developper/programmation/python/) offrent des dizaines de méthodes pour manipuler du texte : découper, assembler, nettoyer, remplacer, changer la casse.** Ce sont les opérations les plus fréquentes dans un script, du traitement de logs à la lecture de fichiers CSV. Ce guide couvre les méthodes essentielles, **`split`** et **`join`** (découper et assembler), **`strip`** (nettoyer), **`replace`** (remplacer), les méthodes de **casse** (`upper`, `lower`), la **recherche** dans une chaîne, et les modernes **`removeprefix`/`removesuffix`**.

Il s'adresse aux débutants qui manipulent du texte et à celles et ceux qui automatisent du traitement de données. Un point structure tout le reste : en Python, les chaînes sont **immuables**, donc ces méthodes renvoient toujours une **nouvelle chaîne**. Pour le [formatage](/docs/developper/programmation/python/formatage-chaine/) (f-strings) et le [découpage par tranches](/docs/developper/programmation/python/slicing/), voir les guides dédiés. Tous les exemples ont été exécutés avec **Python 3.12**.

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* **Découper** une chaîne avec `split` et la **reconstruire** avec `join`.
* **Nettoyer** les espaces avec `strip`, `lstrip`, `rstrip`.
* **Remplacer** du texte avec `replace`.
* Changer la **casse** et **rechercher** dans une chaîne.
* Retirer proprement un **préfixe** ou **suffixe** avec `removeprefix`/`removesuffix`.

## Les chaînes sont immuables

Section intitulée « Les chaînes sont immuables »

Avant tout, une règle qui explique le comportement de **toutes** les méthodes : une chaîne Python ne peut **pas être modifiée** après sa création. Chaque méthode renvoie donc une **nouvelle chaîne**, sans toucher à l'originale.

```
mot = "python"
majuscule = mot.upper()

print(mot)         # 'python'  → inchangé
print(majuscule)   # 'PYTHON'  → nouvelle chaîne
```

Conséquence pratique : pour conserver le résultat, il faut le **réassigner** (`mot = mot.upper()`) ou le stocker dans une variable. Une méthode appelée sans récupérer son retour ne sert à rien.

## Changer la casse

Section intitulée « Changer la casse »

Les méthodes de **casse** transforment les majuscules et minuscules. Elles servent souvent à **normaliser** un texte avant de le comparer.

```
"python".upper()        # 'PYTHON'
"PYTHON".lower()        # 'python'
"bonjour".capitalize()  # 'Bonjour'  (première lettre)
"jean dupont".title()   # 'Jean Dupont'  (chaque mot)
```

Le cas d'usage le plus courant est la **comparaison insensible à la casse** : on met les deux chaînes en minuscules avant de les comparer.

```
reponse = "OUI"
if reponse.lower() == "oui":
    print("Confirmé")
```

## Nettoyer avec strip

Section intitulée « Nettoyer avec strip »

**`strip()`** retire les espaces (et sauts de ligne) au **début et à la fin** d'une chaîne. C'est indispensable pour nettoyer une saisie utilisateur ou une ligne lue dans un fichier.

```
"  Bonjour le Monde  ".strip()    # 'Bonjour le Monde'
"  texte".lstrip()                # 'texte'   (gauche seulement)
"texte  ".rstrip()                # 'texte'   (droite seulement)
```

Ces méthodes acceptent aussi un **ensemble de caractères** à retirer, ce qui mène à un piège fréquent détaillé plus bas.

## Rechercher et tester

Section intitulée « Rechercher et tester »

Pour savoir si un texte **contient**, **commence** ou **finit** par un motif, plusieurs outils existent. Le plus simple est l'opérateur **`in`**.

```
"Py" in "Python"                    # True
"rapport.pdf".endswith(".pdf")      # True
"http://x".startswith("http")       # True
"abcabc".find("c")                  # 2  (position, ou -1 si absent)
"abcabc".count("a")                 # 2  (nombre d'occurrences)
```

* **`in`** teste la simple présence.
* **`startswith`/`endswith`** vérifient le début ou la fin (parfait pour filtrer des extensions de fichiers).
* **`find`** renvoie la **position** (ou `-1` si absent) ; `index` fait pareil mais lève une erreur si absent.

## Remplacer avec replace

Section intitulée « Remplacer avec replace »

**`replace()`** remplace **toutes** les occurrences d'un texte par un autre.

```
"chat chat".replace("chat", "chien")    # 'chien chien'
"a a a".replace("a", "b", 2)            # 'b b a'  (limité à 2)
```

Un troisième argument **limite** le nombre de remplacements. Pour remplacer par **motif** plutôt que par texte exact, passez aux [expressions régulières](/docs/developper/programmation/python/expressions-regulieres/) avec `re.sub`.

## Découper et assembler : split et join

Section intitulée « Découper et assembler : split et join »

C'est le duo le plus utilisé pour traiter des données. **`split()`** transforme une chaîne en **liste**, **`join()`** fait l'inverse.

```
# split : chaîne -> liste
"2026-07-02".split("-")        # ['2026', '07', '02']
"Python est génial".split()    # ['Python', 'est', 'génial']  (sur les espaces)

# join : liste -> chaîne (appelé sur le séparateur)
"-".join(["2026", "07", "02"])  # '2026-07-02'
```

Sans argument, `split()` coupe sur les **espaces** et ignore les espaces multiples, ce qui est idéal pour découper une phrase en mots. Pour découper un texte **en lignes**, **`splitlines()`** gère tous les types de retours à la ligne :

```
"ligne1\nligne2\nligne3".splitlines()   # ['ligne1', 'ligne2', 'ligne3']
```

## Tester le contenu d'une chaîne

Section intitulée « Tester le contenu d'une chaîne »

Plusieurs méthodes renvoient un booléen selon la **nature** des caractères, utiles pour valider une saisie.

```
"42".isdigit()      # True   (que des chiffres)
"abc".isalpha()     # True   (que des lettres)
"abc123".isalnum()  # True   (lettres ou chiffres)
"   ".isspace()     # True   (que des espaces)
```

## Retirer un préfixe ou un suffixe

Section intitulée « Retirer un préfixe ou un suffixe »

Voici le **piège** le plus courant avec les chaînes. On croit souvent que `strip("motif")` retire le mot `motif`. En réalité, **`strip` retire des caractères**, pas une sous-chaîne : il enlève **chaque caractère** de l'ensemble fourni.

```
"template.py".strip("template")   # '.py'  → surprise !
# strip a enlevé t, e, m, p, l, a un par un depuis les bords
```

Pour retirer un **préfixe ou un suffixe exact**, Python 3.9 a introduit **`removeprefix`** et **`removesuffix`**, qui traitent la chaîne **entière** :

```
"img_photo.png".removeprefix("img_")   # 'photo.png'
"rapport.pdf".removesuffix(".pdf")     # 'rapport'
```

## Aligner et remplir

Section intitulée « Aligner et remplir »

Pour produire des sorties alignées (tableaux, identifiants), quelques méthodes complètent une chaîne à une largeur donnée.

```
"42".zfill(5)        # '00042'   (zéros à gauche)
"gauche".ljust(10)   # 'gauche    '
"droite".rjust(10)   # '    droite'
```

## Contrôle de connaissances

Section intitulée « Contrôle de connaissances »

Vérifiez que l'essentiel de ce guide est acquis. Les questions portent uniquement sur ce qui vient d'être expliqué ici.

### Contrôle de connaissances

Validez vos connaissances avec ce quiz interactif

**6** questions

**6** min.

**70%** requis

#### Informations

* Le chronomètre démarre au clic sur *Démarrer*
* Questions à choix multiples, vrai/faux et réponses courtes
* Vous pouvez naviguer entre les questions
* Les résultats détaillés sont affichés à la fin

Démarrer le quiz

Lance le quiz et démarre le chronomètre

## À retenir

Section intitulée « À retenir »

* Les chaînes sont **immuables** : chaque méthode renvoie une **nouvelle chaîne**, à réassigner.
* **`split`** découpe une chaîne en **liste**, **`join`** assemble une liste en chaîne (appelé sur le séparateur).
* **`strip`/`lstrip`/`rstrip`** nettoient les **espaces** aux bords.
* **`replace`** remplace toutes les occurrences ; un 3ᵉ argument limite le nombre.
* **`upper`/`lower`** normalisent la casse, souvent avant une **comparaison**.
* **`in`**, **`startswith`/`endswith`**, **`find`** cherchent dans une chaîne.
* **Piège** : `strip("mot")` retire des **caractères**, pas le mot ; utilisez **`removeprefix`/`removesuffix`** (3.9).
* Pour le formatage, voir les **f-strings** ; pour les motifs, les **expressions régulières**.

## FAQ : les méthodes de chaînes en Python

Section intitulée « FAQ : les méthodes de chaînes en Python »

Comment découper une chaîne en Python ?

Utilisez la méthode split(separateur), qui renvoie une liste des morceaux. Par exemple "a,b,c".split(",") donne \['a', 'b', 'c']. Sans argument, split() découpe sur les espaces et ignore les espaces multiples. Pour découper un texte en lignes, utilisez splitlines().

Comment assembler une liste en une chaîne en Python ?

Utilisez la méthode join, appelée sur le séparateur : "-".join(\["2026", "07", "02"]) donne 2026-07-02. C'est l'opération inverse de split. Attention, tous les éléments de la liste doivent être des chaînes, sinon join lève une TypeError.

Comment supprimer les espaces d'une chaîne en Python ?

strip() retire les espaces au début et à la fin d'une chaîne. lstrip() et rstrip() ne retirent que d'un côté. Ces méthodes acceptent aussi un ensemble de caractères à retirer. Comme les chaînes sont immuables, elles renvoient une nouvelle chaîne sans modifier l'originale.

Comment remplacer du texte dans une chaîne en Python ?

Utilisez replace(ancien, nouveau), qui remplace toutes les occurrences et renvoie une nouvelle chaîne. Un troisième argument limite le nombre de remplacements. Pour des remplacements par motif plutôt que par texte exact, utilisez le module re et re.sub.

Comment mettre une chaîne en majuscules ou minuscules en Python ?

upper() met toute la chaîne en majuscules, lower() en minuscules. capitalize() met la première lettre en majuscule, title() chaque mot. Ces méthodes servent souvent à normaliser un texte avant comparaison, par exemple comparer deux chaînes sans tenir compte de la casse avec lower().

Quelle différence entre strip et removeprefix en Python ?

strip retire des caractères, pas une sous-chaîne : "template.py".strip("template") donne .py car il enlève chaque caractère t, e, m, p, l, a. Pour retirer un préfixe ou un suffixe exact, utilisez removeprefix et removesuffix, ajoutés en Python 3.9, qui traitent la chaîne entière.

## Pour aller plus loin

Section intitulée « Pour aller plus loin »

* [Les expressions régulières](/docs/developper/programmation/python/expressions-regulieres/) : rechercher et remplacer par motif quand replace ne suffit plus.
* [Lire et écrire des fichiers](/docs/developper/programmation/python/fichiers/) : appliquer ces méthodes ligne par ligne sur de vrais fichiers.

Soutenez-moi !

---

Powered by [curl.md](https://curl.md)