# Historique du contrôle de version : de RCS à Git

**Git est un système de contrôle de version distribué.** Mais pour comprendre ce que « distribué » signifie (et pourquoi c'est un avantage), il faut connaître ses **prédécesseurs**. Ce guide retrace l'évolution en **trois générations**, locale, centralisée, distribuée, pour que vous compreniez les **choix de conception** de Git.

## Ce que vous allez apprendre

!!! question "Comment ?"
    - Les **3 générations** de systèmes de contrôle de version
    - **Pourquoi** chaque génération a corrigé les limites de la précédente
    - Les **objectifs de conception** de Git, et sa place face à Subversion, CVS et Mercurial

## Qu'est-ce que le contrôle de version ?

Le **contrôle de version** (VCS, Version Control System) est un système qui **enregistre les modifications** apportées à un ensemble de fichiers au fil du temps : il permet de revenir à une version précédente, de comparer deux versions, de savoir qui a modifié quoi, et de travailler à plusieurs. Ces garanties ont été détaillées dans la leçon précédente, Pourquoi versionner : celle-ci raconte comment les outils les ont conquises, **génération après génération**.

## Génération 1 : les VCS locaux

Les premiers outils de versioning fonctionnaient **sur un seul ordinateur**. Le plus connu est **RCS** (Revision Control System, 1982).

Le principe : RCS range l'historique d'un fichier dans un **fichier spécial** sur votre disque (suffixe `,v`). Il y garde la **dernière révision en entier** et stocke, pour les précédentes, des **différences inversées** : chacune décrit comment revenir à la version d'avant. Pour reconstituer une version ancienne, il part de la plus récente et **applique ces différences** les unes après les autres, en remontant le temps.

| Avantage | Limite |
| --- | --- |
| Simple à utiliser | Un seul développeur à la fois |
| Pas de réseau nécessaire | Aucune sauvegarde distante |
| Rapide (tout est local) | Pas de collaboration possible |

Le problème fondamental : **impossible de travailler à plusieurs**. Si votre disque dur lâche, tout l'historique est perdu.

## Génération 2 : les VCS centralisés

Pour permettre la **collaboration**, les VCS centralisés placent l'historique sur **un serveur unique**. Les développeurs récupèrent la **dernière version**, travaillent, puis renvoient leurs modifications au serveur.

Les outils emblématiques de cette génération :

* **CVS** (Concurrent Versions System, 1990)
* **Subversion / SVN** (2000), successeur de CVS
* **Perforce** (1995), commercial, encore utilisé dans le jeu vidéo : la documentation d'**Unreal Engine** consacre une page à Perforce comme gestionnaire de sources, dont le **verrouillage de fichiers** convient aux ressources binaires

| Avantage | Limite |
| --- | --- |
| Collaboration possible | **Serveur = point unique de panne** |
| Administration centralisée | Ni commit ni historique hors-ligne |
| Permissions par dossier | Opérations lentes (réseau requis) |

### Workflow typique en SVN

```sh
Développeur A                Serveur SVN              Développeur B
     │                           │                          │
     ├── svn checkout ──────────▶│                          │
     │                           │◀──── svn checkout ───────┤
     │   (travaille)             │            (travaille)   │
     ├── svn commit ────────────▶│                          │
     │                           │◀──── svn commit ─────────┤
     │                           │   (conflit possible !)   │
```

Le point clé : tout ce qui touche à l'**historique** passe par le réseau. Sans connexion au serveur, pas de **commit**, pas de `svn log`, pas de comparaison avec une révision passée. Seules les opérations sur la **copie de travail** restent possibles : d'après le [SVN Book](https://svnbook.red-bean.com/en/1.7/svn.tour.cycle.html), `svn status`, `svn diff` et `svn revert` fonctionnent hors connexion, parce que Subversion garde en local une **copie intacte** de chaque fichier récupéré. Vous voyez donc vos propres modifications, mais rien de ce qui s'est passé avant elles.

## Génération 3 : les VCS distribués

Les VCS distribués résolvent le problème du **serveur central** en donnant à **chaque développeur une copie complète** de l'historique. Pas seulement la dernière version, **tout l'historique depuis le début du projet**.

Les outils de cette génération :

* **Git** (2005), créé par Linus Torvalds pour Linux
* **Mercurial** (2005), même modèle distribué que Git, toujours maintenu
* **Bazaar** (2005), qui était soutenu par Canonical (Ubuntu) : sa dernière version, la 2.7.0, date de janvier 2016, et un projet dérivé (fork), **Breezy**, a pris le relais en 2017

| Avantage | Détail |
| --- | --- |
| **Travail hors-ligne complet** | Chaque copie contient tout l'historique |
| **Pas de point unique de panne** | Si le serveur tombe, un clone à jour permet de republier l'historique des branches qu'il contient |
| **Opérations ultra-rapides** | commit, log, diff, branch, tout est local |
| **Branches légères** | Créer une branche ne coûte presque rien |
| **Workflows flexibles** | Dépôt central partagé, fork, pull request… tout est possible |

Un clone n'est pas pour autant une **sauvegarde complète** du serveur. Il ne contient que les **branches** qu'il a récupérées, et rien de ce que la **forge** GitLab, GitHub ajoute autour du dépôt : protections de branches, **merge requests**, tickets, réglages d'accès. Le modèle distribué protège l'**historique du code**, pas le reste du projet, qui se sauvegarde à part.

### Pourquoi Git a gagné

Git a été créé en 2005 par **Linus Torvalds** pour gérer le code source du **noyau Linux**, après un conflit de licence avec **BitKeeper** (un VCS propriétaire). Les objectifs de conception étaient clairs :

* **Vitesse** : les opérations courantes doivent être instantanées
* **Intégrité** : chaque objet (contenu de fichier, arborescence, commit) est identifié et vérifié par son empreinte SHA
* **Support des branches** : créer et fusionner des branches doit être simple et rapide
* **Distribution** : chaque développeur a une copie complète

Git s'est imposé très largement. L'[édition 2022 du **Stack Overflow Developer Survey**](https://survey.stackoverflow.co/2022/#section-version-control-version-control-systems) est la dernière à avoir posé la question des outils de contrôle de version : **93,9 %** des 71 379 personnes ayant répondu à la question citent **Git** parmi leurs systèmes de contrôle de version. Sur ce même ensemble de répondants, **SVN** suit à 5,2 % et **Mercurial** à 1,1 % : ils sont devenus **marginaux**. Chez les seuls **développeurs professionnels**, l'écart se creuse encore, avec 96,7 % pour Git.

## Comparatif des 3 générations

Le tableau résume chaque génération par son outil emblématique. La ligne **intégrité** demande une lecture attentive, car les trois outils ne protègent pas la même chose. **RCS** ne calcule aucune empreinte de ses révisions. **Subversion** contrôle ses données par des **sommes de contrôle**, et `svnadmin verify` relit tout le dépôt pour y détecter une révision corrompue. Ce qui lui manque, c'est le **chaînage** : dans Git, l'empreinte de chaque commit inclut celle de son parent, si bien qu'une réécriture d'une révision ancienne change tous les identifiants qui la suivent et se voit dès qu'on la compare à un **clone** plus ancien.

| Critère | Local (RCS) | Centralisé (SVN) | Distribué (Git) |
| --- | --- | --- | --- |
| Collaboration | Non | Oui | Oui |
| Travail hors-ligne | Oui | Partiel (copie de travail seulement) | Oui |
| Point unique de panne | Oui (disque local) | Oui (serveur) | Non |
| Vitesse des opérations | Rapide | Lent (réseau) | Rapide (local) |
| Branches | Inexistant | Copie légère côté serveur (dossier `branches/`), réseau requis | Légères (pointeur local) |
| Intégrité | Aucune empreinte | Sommes de contrôle (`svnadmin verify`), sans chaînage | Empreinte SHA de chaque objet, chaînée de commit en commit |

## À retenir

!!! example "A retenir"
    - Le contrôle de version enregistre l'évolution de vos fichiers dans le temps
    - Les VCS **locaux** (RCS) ne permettent pas la collaboration
    - Les VCS **centralisés** (SVN) dépendent d'un serveur unique
    - Les VCS **distribués** (Git) donnent à chaque développeur une copie complète de l'historique : travail hors-ligne, opérations rapides, aucun point unique de panne pour le code (mais un clone n'est pas une sauvegarde de la forge)
    - SVN détecte une **corruption** par sommes de contrôle ; Git rend en plus toute **réécriture** visible, grâce à des empreintes chaînées
    - **Git domine** très largement (93,9 % des répondants du Stack Overflow Developer Survey 2022) grâce à sa vitesse, ses branches légères et son modèle distribué
  