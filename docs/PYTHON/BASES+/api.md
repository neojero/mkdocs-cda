# Appeler une API REST avec Python et requests

**Appeler une API REST depuis un outil, c'est envoyer une requête HTTP et lire une réponse, avec trois précautions que `curl` à la main fait oublier :** le jeton dans un en-tête, un délai maximal, et une erreur transformée en message clair. Elle utilise `requests`, la bibliothèque Python la plus répandue pour ce travail.

## Ce que vous allez apprendre

!!! question "Comment ?"
    - Lire une **requête** et une **réponse** HTTP : méthode, URL, en-têtes, corps, code.
    - Citer les **principes de REST** : client-serveur, sans état, cache, interface uniforme, couches.
    - Appeler une API avec `requests` et lire sa réponse **JSON**.
    - Envoyer le **jeton** dans l'en-tête `Authorization`, jamais dans l'URL.
    - Fixer un **délai maximal** et traduire une erreur HTTP en **code de sortie**.
    - **Chercher avant de créer** pour ne pas dupliquer un ticket.

## Prérequis

* Lire du Python court.
* Savoir ce qu'est le JSON : des objets entre accolades, des listes entre crochets.

## Qu'est-ce qu'une API REST pour un outil ?

**Une API REST est un service web qu'un programme appelle en HTTP.** Elle expose des **ressources** (un ticket, un serveur), chacune à une URL, et le client agit dessus avec une méthode : `GET` pour lire, `POST` pour créer. Les données voyagent le plus souvent en JSON. Une requête comme une réponse se découpent en quatre éléments : la ligne de départ, les **en-têtes** (des métadonnées), une ligne vide, puis un corps facultatif.

## Quels sont les principes de REST ?

**REST est un style d'architecture, défini par Roy Fielding dans sa thèse de 2000, et non un protocole ni une norme.** Il ne fixe aucun format de message : il pose des contraintes que doit respecter un service web pour rester simple à faire évoluer et à multiplier. Fielding les décrit au [chapitre 5 de sa thèse](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm).

**Client-serveur.** Le client et le serveur  sont deux programmes séparés, qui ne se connaissent que par l'interface HTTP.

**Sans état (stateless).** Chaque requête porte tout ce dont le serveur a besoin pour la traiter : le serveur ne garde aucun état de session entre deux appels.

**Cache.** Le serveur déclare si une réponse peut être réutilisée, et pendant combien de temps, avec l'en-tête `Cache-Control` (le cache HTTP est décrit par la RFC 9111). Un en-tête `ETag` identifie une version de la ressource : le client la renvoie dans `If-None-Match`, et le serveur répond `304` sans corps si rien n'a changé. Cela évite de retélécharger une longue liste de tickets inchangée. La réponse à un `GET` peut être mise en cache ; celle d'un `POST` qui crée un ticket ne l'est pas, sauf cas particulier.

**Interface uniforme.** Toutes les ressources se manipulent de la même façon. Chacune est identifiée par une URL (les tickets d'un dépôt, un ticket précis), on la lit ou la modifie par une représentation (le JSON échangé), et l'action se dit par la méthode HTTP : `GET` pour lire, `POST` pour créer. Un outil qui sait appeler une API de ce style sait en appeler une autre sans tout réapprendre. Fielding ajoute deux règles : chaque message se décrit lui-même (l'en-tête `Content-Type` indique le format du corps), et la réponse contient des liens vers les actions suivantes.

**Système en couches.** Entre le client et le serveur final peuvent se trouver un proxy, un répartiteur de charge ou une passerelle d'API. Le client voit une seule adresse et ne sait pas combien de machines répondent derrière. Ces intermédiaires peuvent filtrer, mettre en cache ou répartir la charge.

**Code à la demande.** Seule contrainte facultative : le serveur peut envoyer du code que le client exécute, par exemple du JavaScript dans un navigateur.

Beaucoup d'API dites REST n'appliquent pas toutes ces contraintes. La plupart respectent le client-serveur, le sans-état et les méthodes HTTP, et ignorent le reste, notamment les liens que la réponse devrait fournir pour guider le client vers l'étape suivante. Pour un Ops, ce qui compte est de savoir ce qu'une contrainte promet : le sans-état permet de multiplier les serveurs, le cache évite des appels inutiles.

## Comment appeler une API avec requests ?

**Un appel `requests` tient en quatre lignes : la méthode, l'URL, l'en-tête, le délai.** `requests` n'est pas dans la bibliothèque standard de Python : on la déclare comme n'importe quelle dépendance. Elle utilise `params=` pour construire la partie `?state=open&type=issues` de l'URL, et `reponse.json()` pour décoder le JSON reçu en liste de dictionnaires Python.

Le paramètre `json=` encode le dictionnaire en JSON et ajoute l'en-tête `Content-Type`. 

`requests.get` et `requests.post` sont deux raccourcis d'une même **forme générique**, `requests.request(methode, url, ...)`, où la méthode HTTP est le premier argument (`"GET"`, `"POST"`, `"PATCH"`...). Elle accepte les mêmes paramètres (`params=`, `json=`, `headers=`, `timeout=`) et sert pour les méthodes qui n'ont pas de raccourci écrit dans cette leçon.

## Où mettre le jeton d'accès ?

**Le jeton voyage dans l'en-tête `Authorization`, jamais dans l'URL.** Un jeton (*token*) est un mot de passe d'application : il prouve votre identité à l'API. Une URL est écrite partout, dans les journaux du serveur et des intermédiaires réseau, dans l'historique du shell, dans le message d'erreur de votre propre outil. Un jeton passé dans l'URL doit ensuite être **révoqué**.

## Pourquoi fixer un délai maximal ?

**Sans délai, `requests` attend indéfiniment une réponse qui ne vient pas.** Le paramètre `timeout=` pose une limite en secondes. Contre un serveur muet, `timeout=1` lève au bout d'une seconde une exception `ReadTimeout`, dont le message ressemble à :

Fixez toujours `timeout=` **sur chaque appel** : `requests` **n'en impose aucun** par défaut. Un délai de 5 secondes est un point de départ raisonnable pour une API interne. La forge qui ne répond jamais donne alors une erreur franche en quelques secondes, que l'outil peut transformer en message et en code de sortie.

## Que faire quand l'API répond une erreur ?

**Une erreur HTTP ne lève rien toute seule : c'est `raise_for_status()` qui la transforme en exception.** Sans cet appel, une réponse `401` serait traitée comme une réponse normale et `reponse.json()` décoderait le message d'erreur comme s'il s'agissait de données. Avec lui, tout code `4xx` ou `5xx` lève une `HTTPError`. Le délai dépassé et le réseau coupé lèvent d'autres exceptions, mais toutes héritent de `requests.RequestException` : un seul `except` suffit à les attraper.

Le schéma suit un appel de haut en bas. Regardez les deux sorties d'erreur : le **délai dépassé** et le code `4xx` ou `5xx` rejoignent **la même capture**, qui produit un message sur la sortie d'erreur et un code de sortie précis. Seul le code `2xx` mène à la lecture des données.

![schéma](../../asset/Appeler%20une%20API%20REST%20avec%20Python%20et%20requests.png)

Le tableau donne le sens des codes que vous croiserez le plus souvent avec une forge, et ce que l'erreur demande de corriger.

| Code | Signification | Ce qu'il faut corriger |
| --- | --- | --- |
| `401` | jeton absent, périmé ou refusé | le jeton |
| `403` | jeton valide mais droit insuffisant | les droits du jeton |
| `404` | dépôt ou ressource introuvable | l'URL |
| `503` | serveur indisponible | rien chez vous : réessayer après un délai |

## À retenir

!!! example "A retenir"
    - Une **API REST** se lit comme une requête (méthode, URL, en-têtes, corps) et une réponse (code de statut, en-têtes, corps) : `2xx` réussi, `4xx` requête fautive, `5xx` serveur défaillant.
    - **REST** est un style d'architecture (Fielding, 2000), pas un protocole : client-serveur, **sans état** (le jeton accompagne chaque requête), cache, interface uniforme, couches. Beaucoup d'API n'en appliquent qu'une partie.
    - `requests` appelle l'API en une instruction ; `reponse.json()` décode le JSON reçu.
    - Le **jeton** voyage dans l'en-tête `Authorization`, jamais dans l'URL, et vient d'une variable d'environnement.
    - Chaque appel porte un `timeout=` : sans lui, une forge muette bloque l'outil.
    - `raise_for_status()` transforme un `4xx` ou un `5xx` en exception ; un seul `except requests.RequestException` attrape aussi le délai et le réseau coupé.
    - Une panne d'API a son **propre code de sortie** (3), distinct de l'alerte métier (1).
    - `POST` n'est pas idempotent : un outil relancé **cherche avant de créer**, avec un titre constant comme clé.
