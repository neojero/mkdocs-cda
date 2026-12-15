# Git : comprendre les fondements

---

## 1. Pourquoi versionner

Un serveur web tombe à 3 h du matin après une modification de `nginx.conf`. Sans gestion de version, l'astreinte trouve `nginx.conf`, `nginx.conf.bak` et `nginx.conf.old2`, sans savoir lequel fonctionnait ni qui a changé quoi. Avec un dépôt, elle compare la version de la veille à celle du jour, repère la ligne fautive et restaure l'état précédent en quelques minutes.

**Versionner, c'est enregistrer chaque état d'un ensemble de fichiers avec son auteur, sa date et un message qui explique le changement.** Ce n'est pas une simple sauvegarde : une sauvegarde conserve des copies, la gestion de version conserve des copies **reliées entre elles**, avec la raison de chaque écart. Elle s'applique à tout fichier texte : code, scripts, configurations, documentation, infrastructure as code.

### Les quatre garanties

| Garantie | Ce qu'elle apporte |
| --- | --- |
| **Traçabilité** | Chaque modification est reliée à un auteur, une date et une raison |
| **Réversibilité** | On peut restaurer n'importe quelle version enregistrée |
| **Travail en parallèle** | Plusieurs personnes modifient les mêmes fichiers sans s'écraser ; les conflits sont signalés |
| **Intégrité** | Toute altération de l'historique se voit |

!!! success "À retenir côté pratique"
    Un message comme « correction » ne trace rien. Écrivez plutôt « augmenter le délai d'attente du proxy à 60 s pour l'export nocturne » : il répond à la question avant qu'on la pose.

    **Limite à connaître.** L'auteur et la date d'une révision sont simplement déclarés par celui qui l'enregistre. Pour qu'un historique serve de preuve lors d'un audit, il faut y ajouter des commits signés, une branche principale protégée contre la réécriture et le journal d'audit de la forge (GitHub, GitLab).

## 2. D'où vient Git

Les outils se classent en trois générations, chacune corrigeant les limites de la précédente.

| | Locale (RCS, 1982) | Centralisée (SVN, 2000) | Distribuée (Git, 2005) |
| --- | --- | --- | --- |
| Collaboration | Non | Oui | Oui |
| Travail hors-ligne | Oui | Partiel (copie de travail seulement) | Oui |
| Point unique de panne | Le disque local | Le serveur | Non |
| Vitesse | Rapide | Lente (réseau) | Rapide (tout est local) |
| Branches | Aucune | Copies côté serveur | Légères (simple pointeur) |
| Intégrité | Aucune empreinte | Sommes de contrôle, sans chaînage | Empreintes SHA chaînées |

Git est né en 2005 : Linus Torvalds l'a créé pour le noyau Linux après un conflit de licence avec BitKeeper. Ses objectifs : **vitesse**, **intégrité**, **branches simples** et **copie complète de l'historique chez chaque développeur**. Il domine aujourd'hui : 93,9 % des répondants du Stack Overflow Developer Survey 2022 l'utilisent. SVN (5,2 %) et Mercurial (1,1 %) sont devenus marginaux.

## 3. Comment Git pense

**Git ne stocke pas des différences entre fichiers : il prend un snapshot (instantané) complet du projet à chaque commit.** Les systèmes anciens comme RCS fonctionnent par différences successives. Git photographie l'ensemble.

## 4. Vocabulaire minimal

| Terme | Ce qu'il désigne |
| --- | --- |
| **Dépôt** (repository) | L'espace où vivent les fichiers suivis et tout leur historique |
| **Commit** (révision) | Un état enregistré du projet, avec auteur, date et message |
| **Branche** (branch) | Une ligne de travail parallèle, isolée de la ligne principale |
| **Fusion** (merge) | L'intégration des changements d'une branche dans une autre |
| **Tag** (étiquette) | Un nom fixe posé sur un commit, souvent un numéro de version |
| **HEAD** | Le pointeur vers la branche active, qui pointe elle-même vers son dernier commit |

---

## 5. Limites et bonnes pratiques

### Ce que Git ne fait pas

- **Ce n'est pas une sauvegarde complète** : ce qui n'a jamais été enregistré, comme les bases de données ou les fichiers exclus, reste à sauvegarder ailleurs.
- **Ce n'est pas un coffre à secrets** : un mot de passe committé reste lisible dans l'historique même après suppression du fichier. Le premier geste est de le **révoquer** (changer le mot de passe, invalider la clé), car une fois poussé il a pu être copié. Purger l'historique vient ensuite.
- **Ce n'est pas une garantie de qualité** : une configuration fausse, bien versionnée, reste fausse. Relecture et tests restent indispensables.

### Cinq bonnes pratiques

1. **Commiter petit et souvent** : une révision qui mélange trois sujets ne se relit pas et ne s'annule pas proprement.
2. **Écrire des messages qui expliquent le pourquoi**, pas seulement le quoi.
3. **Récupérer les changements des autres avant de modifier**, et partager les siens sans attendre.
4. **Faire relire chaque changement** avant son arrivée sur la branche principale (pull request ou merge request).
5. **Fusionner régulièrement** : plus une branche vit longtemps, plus elle diverge et plus les conflits se multiplient.

---

## À retenir

!!! example "A retenir"
    - Versionner, c'est conserver chaque état des fichiers avec son auteur, sa date et sa raison.
    - Quatre garanties : traçabilité, réversibilité, travail en parallèle, intégrité.
    - Git est **distribué** : chaque copie contient tout l'historique.
    - Git pense en **snapshots**, et vos fichiers passent par **trois zones** : working directory, staging, repository.
    - Un clone n'est pas une sauvegarde de la forge, et un secret committé se **révoque** d'abord.
    - La valeur de l'historique dépend de la discipline de l'équipe.