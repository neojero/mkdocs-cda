---
title: "Panorama IA : LLM, RAG, agents et MCP"
description: "Comprendre l'écosystème IA générative en 15 minutes : LLM, RAG, agents, MCP et tool calling. Vue d'ensemble pour savoir qui fait quoi avant de coder."
url: https://www.stephane-robert.info/docs/developper/programmation/python/ia-panorama/
site: Stéphane ROBERT - DevSecOps
generator: Astro v7.3.5
author: Stéphane Robert
publish_date: 2026-02-16T00:00:00.000Z
---

Aller au contenu

# Panorama IA : LLM, RAG, agents et MCP

* 45 min
* Quiz · 6 questions

Par [Stéphane Robert](/docs/equipe/) mis à jour le 30 octobre 2026

Glossaire : activé désactivé

Améliorer cette page

Que voulez-vous signaler ?

* [**Erreur dans la page** Une commande fausse, une explication inexacte](https://github.com/stephrobert/blog-roadmap/issues/new?template=page-error.yml\&title=%5BPage%5D+Panorama+IA+%3A+LLM%2C+RAG%2C+agents+et+MCP\&page-title=Panorama+IA+%3A+LLM%2C+RAG%2C+agents+et+MCP\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fprogrammation%2Fpython%2Fia-panorama%2F\&page-id=docs%2Fdevelopper%2Fprogrammation%2Fpython%2Fia-panorama\&locale=fr)
* [**Contenu obsolète** Une version dépassée, un comportement qui a changé](https://github.com/stephrobert/blog-roadmap/issues/new?template=outdated-content.yml\&title=%5BObsol%C3%A8te%5D+Panorama+IA+%3A+LLM%2C+RAG%2C+agents+et+MCP\&page-title=Panorama+IA+%3A+LLM%2C+RAG%2C+agents+et+MCP\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fprogrammation%2Fpython%2Fia-panorama%2F\&page-id=docs%2Fdevelopper%2Fprogrammation%2Fpython%2Fia-panorama\&locale=fr)
* [**Lien cassé** Un lien qui ne répond plus](https://github.com/stephrobert/blog-roadmap/issues/new?template=broken-link.yml\&title=%5BLien%5D+Panorama+IA+%3A+LLM%2C+RAG%2C+agents+et+MCP\&page-title=Panorama+IA+%3A+LLM%2C+RAG%2C+agents+et+MCP\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fprogrammation%2Fpython%2Fia-panorama%2F\&page-id=docs%2Fdevelopper%2Fprogrammation%2Fpython%2Fia-panorama\&locale=fr)
* [**Amélioration** Le contenu est juste, la forme peut être meilleure](https://github.com/stephrobert/blog-roadmap/issues/new?template=improvement.yml\&title=%5BAm%C3%A9lioration%5D+Panorama+IA+%3A+LLM%2C+RAG%2C+agents+et+MCP\&page-title=Panorama+IA+%3A+LLM%2C+RAG%2C+agents+et+MCP\&page-url=https%3A%2F%2Fwww.stephane-robert.info%2Fdocs%2Fdevelopper%2Fprogrammation%2Fpython%2Fia-panorama%2F\&page-id=docs%2Fdevelopper%2Fprogrammation%2Fpython%2Fia-panorama\&locale=fr)

L’issue s’ouvre déjà remplie avec le titre et l’adresse de cette page.

Vous voulez créer un assistant qui répond aux questions sur votre documentation interne, exécute des commandes sur vos serveurs et génère des rapports. Par où commencer ? Quelles briques utiliser ? Ce guide vous donne en 15 minutes une **vue d'ensemble structurée** de l'écosystème IA générative.

## Ce que vous allez apprendre

Section intitulée « Ce que vous allez apprendre »

* LLM : qu'est-ce qu'un modèle de langage et comment il génère du texte
* RAG : comment augmenter un LLM avec vos propres données
* Tool calling : comment un LLM appelle des fonctions
* Agents : comment un LLM peut agir sur le monde réel via des outils
* MCP : le standard qui connecte agents et outils
* Où se placent les outils : [LiteLLM](/docs/developper/programmation/python/litellm/), [Ollama](/docs/developper/programmation/python/ollama/), LangGraph dans l'architecture

Section intitulée « Comment choisir (en 30 secondes) »

Avant d'entrer dans le détail de chaque brique, ce tableau donne la correspondance directe entre un **besoin** et la **technique** adaptée. Lisez-le comme un aiguillage : identifiez d'abord ce que vous voulez faire, la colonne de droite vous renvoie vers la section qui l'explique. Les quatre lignes ne sont pas exclusives, un assistant complet combine souvent RAG, tool calling et une boucle d'agent.

| Vous voulez... | Utilisez... |
| --- | --- |
| Répondre sur vos docs internes | RAG (recherche + injection de contexte) |
| Déclencher une action externe (API, DB, shell) | Tool calling |
| Enchaîner plusieurs étapes / boucler jusqu'au résultat | Agent (LangGraph, CrewAI...) |
| Réutiliser vos outils dans Claude Desktop, [VS Code](/docs/developper/autres-outils/ide/visual-studio-code/), etc. | MCP (standard d'interopérabilité) |

## LLM : la génération de texte

Section intitulée « LLM : la génération de texte »

Un **LLM (Large Language Model)** est un programme qui prédit le **token** suivant dans une séquence. Un token n'est pas forcément un mot : c'est un morceau de texte (mot, partie de mot, ponctuation). À partir du texte déjà présent, le modèle calcule pour chaque token possible une probabilité d'être le suivant, choisit l'un d'eux, l'ajoute à la séquence, puis recommence. En répétant cette prédiction des milliers de fois, il produit des paragraphes entiers.

Concrètement, un LLM peut :

* Générer du texte : articles, emails, code, scripts
* Répondre à des questions : en synthétisant ce qu'il a "appris"
* Résumer des documents : en extrayant l'essentiel
* Traduire : en transposant les patterns d'une langue à l'autre
* Reformuler : en changeant le style ou le niveau de complexité

Section intitulée « Comment ça fonctionne concrètement »

Le LLM a été **entraîné sur des milliards de textes** (livres, sites web, code source, conversations). Pendant cet entraînement, il a "appris" les patterns statistiques du langage : quels mots suivent quels autres, dans quel contexte.

[Source](/_astro/llm-prediction.NRbLrrNE.mmd) · [SVG](/_astro/llm-prediction.Q-XPd7AR.svg)

Le LLM choisit le token suivant selon des probabilités, puis répète le processus jusqu'à générer une réponse complète. Cette génération token par token explique pourquoi on parle de "coût par token" et de "context window" (fenêtre de contexte).

### Ce qu'un LLM sait et ne sait pas

Section intitulée « Ce qu'un LLM sait et ne sait pas »

| Le LLM sait | Le LLM ne sait pas |
| --- | --- |
| La syntaxe du langage | Les événements après sa date d'entraînement |
| Les patterns courants | Le contenu de vos documents internes |
| Générer du code valide | La vérité (il "hallucine" parfois) |
| Suivre des instructions | Agir sur le monde réel |

### Les principales familles de LLM (30 octobre 2026)

Section intitulée « Les principales familles de LLM (30 octobre 2026) »

| Famille | Exemples | Particularité |
| --- | --- | --- |
| GPT (OpenAI) | GPT-6 Astra, GPT-6.1 Sol, GPT-6.1 Terra, GPT-6 Luna | API cloud, gamme du plus capable au plus économe, raisonnement |
| Claude (Anthropic) | Claude Fable 5.1, Opus 5.5, Sonnet 5.5, Haiku 5.5 | Contexte de 1M tokens, API et clouds partenaires |
| Meta (Llama, Muse) | Muse Spark Open | Open-weights ; la page développeurs de Meta ne présente plus Llama parmi ses modèles courants |
| Mistral | Mistral Large 4, Medium 3.5, Small 4, Codestral 25.08 | Éditeur européen, plusieurs modèles open-weights à licences variées |
| Gemini (Google) | gemini-4-argon, gemini-3.8-flash | Gamme texte, image, audio et temps réel |
| Qwen (Alibaba) | Qwen3.8 (27B, 2.4T-A95B) | Poids publiés sur Hugging Face et ModelScope, licence à vérifier |

→ Approfondir : [Anatomie d'un LLM](/docs/developper/programmation/python/llm/)

## RAG : augmenter le LLM avec vos données

Section intitulée « RAG : augmenter le LLM avec vos données »

Vous avez un LLM, mais il ne connaît pas vos documents internes. Comment lui faire répondre à "Quelle est notre politique de congés ?" ou "Comment déployer sur notre infrastructure ?" C'est là qu'intervient **RAG (Retrieval-Augmented Generation)**.

### Le principe en 4 étapes

Section intitulée « Le principe en 4 étapes »

RAG tient en une idée : au lieu de demander au LLM ce qu'il « sait », on lui fournit les bons passages de vos documents au moment de la question, et on lui demande de répondre à partir de ce texte. Les quatre étapes ci-dessous se lisent dans l'ordre, mais deux se déroulent à des moments différents : l'indexation se fait **une fois à l'avance**, tandis que chercher, injecter et générer s'enchaînent à chaque question posée.

1. Indexer : transformer vos documents en vecteurs numériques (détaillé plus bas)
2. Chercher : quand une question arrive, trouver les passages pertinents
3. Injecter : ajouter ces passages dans le prompt du LLM
4. Générer : le LLM répond en se basant sur ce contexte

[Source](/_astro/rag-pipeline.Bx4hXPrh.mmd) · [SVG](/_astro/rag-pipeline.C9oGxXk5.svg)

### Pourquoi RAG plutôt que fine-tuning ?

Section intitulée « Pourquoi RAG plutôt que fine-tuning ? »

| Approche | Avantages | Inconvénients |
| --- | --- | --- |
| RAG | Pas de réentraînement, données à jour, traçabilité (citations) | Dépend de la qualité de la recherche |
| Fine-tuning | Comportement personnalisé, pas de latence de recherche | Coûteux, données figées, risque d'oubli |

### Les étapes d'un pipeline RAG (expliquées)

Section intitulée « Les étapes d'un pipeline RAG (expliquées) »

Voici le détail des six opérations qui transforment un tas de documents en réponses sourcées. Les quatre premières (extraction, chunking, embeddings, indexation) constituent la phase de **préparation**, exécutée une seule fois. Les deux dernières (retrieval, génération) forment la phase d'**exécution**, rejouée à chaque question. Repérez l'étape de **chunking** : la taille des morceaux qu'on y choisit conditionne à elle seule la pertinence de tout le reste.

1. **Extraction** : Récupérer le contenu brut de vos sources (HTML, PDF, [Markdown](/docs/developper/autres-langages/markdown/)). C'est le "web scraping" ou "parsing" de vos documents.

2. **Chunking** : Découper en morceaux de 500-1000 tokens. Pourquoi ? Parce que le LLM a une fenêtre de contexte limitée, et parce qu'un passage court est plus pertinent qu'un document entier.

3. **Embeddings** : Convertir chaque chunk en **vecteur numérique** (une liste de nombres). Chaque vecteur situe le chunk dans un espace à plusieurs centaines de dimensions où deux textes de sens proche obtiennent des coordonnées proches, ce qui rend leur similarité mesurable par un simple calcul de distance.

4. **Indexation** : Stocker ces vecteurs dans une **base vectorielle** (ChromaDB, FAISS). C'est une base de données optimisée pour chercher "le vecteur le plus proche".

5. **Retrieval** : Quand une question arrive, la convertir aussi en vecteur, puis chercher les chunks les plus proches. C'est la "recherche sémantique".

6. **Génération** : Injecter les chunks trouvés dans le prompt du LLM. Il répond en se basant sur ce contexte, pas sur sa mémoire.

### Ce qui fait la différence en production

Section intitulée « Ce qui fait la différence en production »

Un RAG "démo" fonctionne vite. Un RAG **production-ready** nécessite 3 éléments supplémentaires :

1. **Métadonnées & filtres** : chaque chunk porte des infos (source, date, produit, ACL). Sinon impossible de filtrer par équipe, restreindre par droits, ou dater les réponses.

2. **Hybrid retrieval + reranking** : combiner recherche dense (embeddings) et lexicale (BM25), puis re-classer les résultats avec un modèle de reranking. Gain de pertinence significatif.

3. **Citations / traçabilité** : renvoyer à l'utilisateur les extraits utilisés avec leurs liens ou IDs. Sans ça, impossible de vérifier ni d'auditer.

→ Approfondir : [Introduction au RAG](/docs/developper/programmation/python/rag-introduction/)

## Agent : un LLM qui agit

Section intitulée « Agent : un LLM qui agit »

Jusqu'ici, le LLM ne fait que parler. Mais si vous voulez qu'il agisse, réserver un vol, déployer un service, envoyer un email, il lui faut des outils et une boucle de décision. C'est ce qu'on appelle un **agent**.

Concrètement, un agent peut :

* Appeler des API : météo, Slack, GitHub, votre backend
* Exécuter du code : [Python](/docs/developper/programmation/python/), shell, SQL
* Lire/écrire des fichiers : logs, configs, rapports
* Interroger des bases de données : [PostgreSQL](/docs/services/bdd/relationnelles/postgresql/), MongoDB, Elasticsearch
* Naviguer sur le web : scraper, remplir des formulaires

### La boucle agent (expliquée)

Section intitulée « La boucle agent (expliquée) »

L'agent fonctionne en **boucle** jusqu'à ce que la tâche soit terminée :

[Source](/_astro/agent-loop.CdrIkDoY.mmd) · [SVG](/_astro/agent-loop.BXfl6MIZ.svg)

Chaque étape a un rôle précis :

1. PERCEIVE : L'agent reçoit la demande ("Déploie la version 2.1 sur staging")
2. THINK : Le LLM analyse la situation et décide quoi faire ("Je dois d'abord vérifier si staging est disponible")
3. ACT : Il appelle un outil (`check_status("staging")`)
4. OBSERVE : Il lit le résultat ("staging: OK, prêt")
5. Recommencer ? : Si la tâche n'est pas finie, retour à THINK ("Maintenant je peux déployer")

### Agent vs Chatbot

Section intitulée « Agent vs Chatbot »

| Chatbot simple | Agent |
| --- | --- |
| Répond à une question | Accomplit une tâche |
| Une seule interaction LLM | Plusieurs itérations |
| Pas d'action externe | Appelle des outils |
| Déterministe | Autonome (et risqué) |

### Patterns d'agents courants

Section intitulée « Patterns d'agents courants »

| Pattern | Description | Use-case |
| --- | --- | --- |
| ReAct | Raisonnement + Action alternés | Tâches complexes multi-étapes |
| Plan-Execute | Planifier d'abord, exécuter ensuite | Tâches avec dépendances |
| Reflection | Auto-critique et correction | Améliorer la qualité |
| Router | Orienter vers le bon sous-agent | Spécialisation par domaine |

→ Approfondir : [Patterns agentiques : ReAct, Plan-and-Execute, Reflexion](/docs/developper/programmation/python/agents-patterns/)

## Tool calling : le LLM appelle des fonctions

Section intitulée « Tool calling : le LLM appelle des fonctions »

Vous vous demandez peut-être : "Comment le LLM sait-il appeler une API ?" La réponse : **il ne le fait pas vraiment**. Le LLM génère du texte structuré (JSON) qui décrit quelle fonction appeler et avec quels paramètres. C'est votre code qui exécute réellement l'action.

C'est le **tool calling** (ou function calling) : une convention où le LLM "demande" d'appeler une fonction, et votre code l'exécute.

Section intitulée « Comment ça fonctionne concrètement »

1. Vous définissez des outils avec leurs schémas (nom, description, paramètres)
2. L'utilisateur pose une question
3. Le LLM décide quel outil appeler et avec quels paramètres
4. Votre code exécute l'outil et retourne le résultat
5. Le LLM intègre le résultat dans sa réponse

```
# Définition d'un outil
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "Obtenir la météo d'une ville",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {"type": "string", "description": "Nom de la ville"},
                    "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
                },
                "required": ["city"]
            }
        }
    }
]

# Le LLM génère ceci (pas le résultat, juste l'appel) :
# {"name": "get_weather", "arguments": {"city": "Paris", "unit": "celsius"}}

# Votre code exécute get_weather("Paris", "celsius") → "18°C, nuageux"
# Le LLM répond : "Il fait 18°C à Paris, avec un ciel nuageux."
```

Ne confondez pas les deux briques :

* RAG : injecter du contexte statique (documents)
* Tool calling : déclencher des actions dynamiques (API, code)

Les deux sont complémentaires : un agent peut utiliser RAG pour chercher des infos, puis tool calling pour agir.

→ Approfondir : [Function calling : connecter un LLM à de vrais outils](/docs/developper/programmation/python/agents-function-calling/)

## MCP : le standard pour connecter les outils

Section intitulée « MCP : le standard pour connecter les outils »

Vous avez créé un outil "get\_weather" pour votre agent LangGraph. Super ! Mais maintenant vous voulez l'utiliser dans Claude Desktop, VS Code [Copilot](/docs/developper/autres-outils/ide/visual-studio-code/github-copilot/) et votre chatbot Chainlit. Vous allez réécrire l'intégration 3 fois ? C'est exactement le problème que **MCP (Model Context Protocol)** résout.

### Le problème N×M (avant MCP)

Section intitulée « Le problème N×M (avant MCP) »

Sans standard commun, chaque application (Claude Desktop, VS Code, votre chatbot) doit être connectée à chaque outil par une intégration sur mesure. Avec N applications et M outils, cela fait **N×M intégrations** à écrire et à maintenir. Le schéma ci-dessous illustre ce que MCP change : en s'intercalant comme protocole commun, il ramène ce coût à **N+M**, chaque application et chaque outil ne parlant plus qu'à un seul interlocuteur standard.

[Source](/_astro/mcp-before-after.x2nlgAh3.d2) · [SVG](/_astro/mcp-before-after.D09z899-.svg)

### Architecture MCP

Section intitulée « Architecture MCP »

MCP répartit les rôles en trois composants qu'il faut distinguer pour lire n'importe quelle documentation du protocole. Le point souvent mal compris est la place du **client** : il ne s'agit pas de l'utilisateur, mais d'une bibliothèque logée dans l'application hôte, dont le seul travail est de maintenir la connexion vers les serveurs qui exposent les outils.

| Composant | Rôle | Exemple |
| --- | --- | --- |
| Host | L'application utilisateur | Claude Desktop, VS Code, Chainlit |
| Client | Maintient la connexion aux serveurs | Bibliothèque MCP |
| Server | Expose ressources, outils, prompts | Votre serveur MCP |

### Les 3 primitives MCP

Section intitulée « Les 3 primitives MCP »

| Primitive | Description | Exemple |
| --- | --- | --- |
| Resources | Données contextuelles (read-only) | Fichiers, entrées de DB |
| Tools | Fonctions appelables par le LLM | `check_status()`, `deploy()` |
| Prompts | Templates réutilisables | "Résume cet incident" |

MCP a été annoncé le 25 novembre 2024 par [Anthropic](https://www.anthropic.com/news/model-context-protocol). C'est un **protocole** (pas un framework) qui s'appuie sur JSON Schema pour décrire les outils.

L'écosystème évolue rapidement, consultez la [spécification officielle](https://modelcontextprotocol.io/specification/latest) pour les dernières évolutions.

→ Approfondir : [Comprendre le Model Context Protocol (MCP)](/docs/developper/programmation/python/mcp/)

## Exemple concret : un assistant DevOps

Section intitulée « Exemple concret : un assistant DevOps »

Pour bien comprendre comment tout s'assemble, prenons un **assistant [DevOps](/docs/devops/fondamentaux/culture-devops/)** complet :

### Le besoin

Section intitulée « Le besoin »

Vous voulez un assistant qui peut :

* Répondre aux questions sur votre documentation interne (procédures, [runbooks](/docs/documenter/concevoir/runbooks/))
* Vérifier l'état de vos services
* Récupérer des logs
* Créer des tickets d'incident

### La solution, brique par brique

Section intitulée « La solution, brique par brique »

Ce tableau est la synthèse de tout le guide : chaque besoin de l'assistant se traduit par une brique vue précédemment. Lisez-le de haut en bas comme un plan de construction. Remarquez que le **tool calling** revient trois fois : dès que l'assistant doit agir sur un système réel (vérifier un service, lire des logs, créer un ticket), c'est toujours lui qui est à l'oeuvre, l'agent ne faisant qu'orchestrer ces appels. Côté inférence, **LiteLLM** est une bibliothèque open source qui appelle plus d'une centaine de LLM derrière une même interface : changer de fournisseur, ou passer à un modèle local servi par Ollama, ne demande pas de réécrire le code.

| Besoin | Brique IA | Implémentation |
| --- | --- | --- |
| Répondre sur la doc interne | RAG | ChromaDB avec vos runbooks indexés |
| Vérifier l'état des services | Tool calling | Outil `check_status(service)` |
| Récupérer des logs | Tool calling | Outil `get_logs(service, lines)` |
| Créer un ticket | Tool calling | Outil `create_ticket(title, body)` |
| Orchestrer tout ça | Agent | LangGraph avec boucle de décision |
| Standardiser les outils | MCP | Serveur MCP "devops-tools" |
| Interface utilisateur | - | Chainlit ou Slack bot |
| Inférence | LLM | un modèle OpenAI via LiteLLM (avec fallback Claude), ou un modèle open-weights servi par Ollama derrière le même LiteLLM |

### Architecture résultante

Section intitulée « Architecture résultante »

[Source](/_astro/devops-assistant.BMrBZAMc.d2) · [SVG](/_astro/devops-assistant.BXuV6qAj.svg)

## Erreurs fréquentes

Section intitulée « Erreurs fréquentes »

Pour finir, voici quatre confusions courantes et la bonne approche pour chacune :

| Erreur | Pourquoi c'est faux | Bonne approche |
| --- | --- | --- |
| "RAG = fine-tuning" | RAG injecte du contexte à la volée ; fine-tuning modifie les poids du modèle | Utilisez RAG pour des données changeantes, fine-tuning pour un comportement personnalisé permanent |
| "Un agent = un chatbot" | Un chatbot répond ; un agent agit (boucle, outils, autonomie) | Chatbot si Q\&A simple, agent si tâches multi-étapes |
| "MCP sécurise mes outils" | MCP est un protocole d'interopérabilité, pas de sécurité | Ajoutez sandbox, allowlist, audit par-dessus MCP |
| "Le LLM appelle l'API" | Le LLM génère du JSON ; votre code exécute l'appel | Validez toujours le JSON avant exécution |

## À retenir

Section intitulée « À retenir »

1. **LLM = génération** : prédit le token suivant. Base de tout. Mais ne sait que ce qu'il a appris.

2. **RAG = contexte** : augmente le LLM avec vos données. Recherche + injection dans le prompt.

3. **Tool calling = interface** : le LLM génère du JSON, votre code exécute. Validez toujours.

4. **Agent = action** : LLM + boucle + outils. Autonome mais risqué. Garde-fous obligatoires.

5. **MCP = standard** : connecte apps et outils. Évite le N×M. Resources, Tools, Prompts.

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

---

Powered by [curl.md](https://curl.md)