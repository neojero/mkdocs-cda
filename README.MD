Installer le plugin de chiffrement

Le plugin adapté est 
mkdocs-encryptcontent-plugin 
. Il prend en charge les niveaux de protection, avec un mot de passe distinct pour chaque niveau. Le contenu des pages est chiffré lors de la génération et déchiffré dans le navigateur après saisie du mot de passe. 
GitHub
+1

Dans ton terminal, à la racine du projet MkDocs :
bash

pip install mkdocs-encryptcontent-plugin

2. Configurer les niveaux d'accès

Dans mkdocs.yml, ajoute le plugin :
yaml

plugins:
  - search: {}
  - encryptcontent:
      password_file: passwords.yml
      remember_keys: false
      remember_password: false

Si tu as déjà une section plugins, conserve tes plugins existants et ajoute simplement encryptcontent.

Crée ensuite un fichier passwords.yml à côté de mkdocs.yml :
yaml

niveau2: "Remplacer-par-un-vrai-secret-2"
niveau3: "Remplacer-par-un-vrai-secret-3"

Ces deux mots de passe sont des exemples : remplace-les par des secrets robustes. Le niveau 1 ne nécessite pas de mot de passe.

La configuration password_file et les noms de niveaux sont documentés par le plugin. 
GitHub

Important : ajoute passwords.yml à ton .gitignore si ton projet est versionné, et ne le communique pas au stagiaire.
3. Attribuer un niveau à chaque page

Voici un exemple d'organisation de ton dossier docs/ :
text

```mermaid
type graph
docs/
├── index.md
├── niveau1/
│   ├── installation.md
│   └── outils.md
├── niveau2/
│   ├── architecture.md
│   └── developpement.md
└── niveau3/
    ├── deploiement.md
    └── administration.md
```

Dans chaque fichier Markdown, ajoute un en-tête YAML (front matter) correspondant au niveau.

Dans docs/niveau1/installation.md, aucun niveau n'est nécessaire : la page reste accessible sans mot de passe.

Dans docs/niveau2/architecture.md :
yaml

---
level: niveau2
---

# Architecture du projet

Contenu réservé au niveau 2.

Dans docs/niveau3/deploiement.md :
yaml

---
level: niveau3
---

# Déploiement

Contenu réservé au niveau 3.

Le nom après level: doit correspondre exactement à une clé de passwords.yml. 
GitHub
4. Débloquer les niveaux progressivement

Tu peux ensuite gérer l'avancement du stage manuellement :

Moment du stage
	

Action de ta part

Jour 1
	

Tu communiques uniquement les documents du niveau 1.

Après quelques jours
	

Tu donnes le mot de passe du niveau 2.

Quand le stagiaire est prêt
	

Tu lui communiques celui du niveau 3.

Le plugin ne gère pas automatiquement les dates de déblocage : c'est toi qui décides quand transmettre les mots de passe.
5. Lancer la documentation sur ton PC

Dans le dossier du projet :
bash

mkdocs serve

Par défaut, le site est accessible sur ton PC à l'adresse http://127.0.0.1:8000. 
MkDocs

Si le stagiaire doit consulter le site depuis un autre ordinateur de ton réseau local, il faudra adapter l'adresse d'écoute et vérifier le pare-feu.
6. La limite importante à connaître

Cette solution est pratique pour organiser un parcours pédagogique, mais ce n'est pas un système de contrôle d'accès équivalent à une authentification côté serveur.

    Le chiffrement protège le contenu contre une consultation directe triviale.

    Le mot de passe d'un niveau permet de déchiffrer les pages associées à ce niveau.

    Le plugin ne peut pas empêcher quelqu'un qui a accès aux fichiers sources de lire directement les fichiers Markdown.

    Si le stagiaire utilise ton PC avec le même compte système et peut parcourir les dossiers, il pourra potentiellement consulter les sources et les fichiers de configuration.

Si tu veux une séparation plus stricte, je recommande de conserver les contenus des niveaux 2 et 3 dans des dossiers auxquels le stagiaire n'a pas accès, puis de générer et de publier uniquement les niveaux autorisés.

Ma recommandation : commence avec mkdocs-encryptcontent-plugin si ton but est surtout de guider le stagiaire dans sa progression. Si tu veux qu'il soit techniquement impossible d'accéder aux niveaux suivants sans ton autorisation, privilégie une protection côté serveur et une séparation des fichiers.