Formation Universelle AI-First Dev (Édition Décembre 2026)
Du premier choix architectural jusqu'à la livraison continue en production — Manuel de Référence & Gouvernance (100 % multi-langages, sans enfermement propriétaire)
Principe fondateur de neutralité : Aucun fournisseur de modèle, aucun éditeur de code, aucun gestionnaire de tickets ni aucune forge CI/CD n'est privilégié dans cette formation. L'ensemble de la démarche repose sur une architecture découplée et des standards ouverts (BYOK, fichier source unique `AGENTS.md`, protocole MCP, passerelles API unifiées, conteneurs OCI/DevContainers, OpenTelemetry et Infrastructure-as-Code) afin qu'un développeur ou une entreprise puisse changer de modèle ou d'outil en moins d'une journée.
Document compagnon d'exécution : Pour pratiquer immédiatement devant ton terminal de l'Étape 00 à l'Étape 10, ouvre le fichier `Cahier_Pratique_Pas_a_Pas_AI_First.md`.
Partie 0 – Vue d'ensemble, Diagnostic de Maturité et Points d'Entrée
Trop de formations réduisent le développement assisté par IA à la prise en main d'un outil commercial unique ou à une collection de formules de prompt. Une ingénierie véritablement AI-First sépare rigoureusement les couches techniques, accompagne le développeur pas à pas dans ses gestes quotidiens au clavier, organise la collaboration entre collègues tous équipés d'agents, et verrouille la qualité jusqu'en production.
0.1 Auto-évaluation initiale : les 6 piliers de compétence AI-First
Avant de débuter, chaque développeur (et chaque équipe) évalue son point de départ de 0 à 5 sur ces six dimensions (cible de mise en production sécurisée : score global >= 80 %, soit 4/5 minimum partout) :
Choix des fournisseurs & routage multi-niveaux (découplage, fallback, adéquation tâche/modèle/effort).
Maîtrise du Harness & règles agnostiques (pilotage live IDE/CLI, source unique `AGENTS.md` et ponts multi-outils).
Ingénierie du contexte & serveurs MCP (budget de tokens, anti-context rot, connexion sécurisée aux systèmes externes).
Qualité, TDD agentique & Eval Harness (pyramide de vérification à 5 étages, revue croisée, jeu d'évaluation du dépôt).
Sécurité, souveraineté (ZDR) & FinOps (modèle de menaces, sandboxing, `.aiignore`, maîtrise des coûts par caching et routage).
Passerelle API (AI Gateway), CI/CD & Production (clés virtuelles, paliers HITL vs Zero-Touch, métriques DORA, IaC agentique).
0.2 Les 6 niveaux de maturité organisationnelle (L0 à L5)
Niveau	Intitulé	Réalité observable sur le terrain
L0	Manuel	Aucune intégration structurée de l'IA dans le cycle de développement logiciel.
L1	Autocomplétion ponctuelle	Complétion en ligne (Tab) et copier-coller isolé dans un chat web hors contexte du dépôt.
L2	Contextuel structuré	Règles de dépôt unifiées (`AGENTS.md` relié aux outils) et éditions multi-fichiers encadrées.
L3	Agentique supervisé	Pilotage en direct d'agents IDE/CLI reliés au terminal, aux tests locaux et à des serveurs MCP en lecture seule.
L4	Industrialisé & gouverné	Passerelle API multi-fournisseurs, contrat ZDR, Eval Harness du dépôt, collaboration d'escouade et gates CI déterministes.
L5	AI-First en production	Cycle morcelé, agents headless (triage, PR, revue croisée, IaC/GitOps), boucle incidents prod -> evals et FinOps maîtrisé.
0.3 Choisir son parcours selon son contexte de départ
Profil d'organisation	Priorité immédiate	Chemin d'adoption recommandé
Solo / Freelance	Vélocité propre & coût maîtrisé	Harness BYOK + `AGENTS.md` court + MCP de documentation à jour + 2 fournisseurs distincts (1 pour coder, 1 pour relire à froid).
Startup produit (3–15 devs)	Cohérence d'équipe & boucles de tests rapides	Unifier immédiatement `AGENTS.md`, durcir les types/tests avant d'accélérer, déployer une passerelle légère (LiteLLM / OpenRouter) pour suivre le coût par produit.
PME / Scale-up (15–100 devs)	Passerelle centrale, FinOps & sécurité pragmatique	Standardiser l'architecture ouverte (BYOK + MCP lecture seule) au lieu d'imposer un seul IDE commercial ; activer ZDR, scan de secrets, revue PR headless et suivi DORA.
Entreprise réglementée (100+ devs)	Souveraineté, ZDR, auditabilité & sandboxing	Hébergement régional UE / Canada (Vertex AI, Bedrock, Azure Foundry, Mistral UE) ou inférence `vLLM` interne ; DevContainers / micro-VM isolées ; traces OpenTelemetry et Eval Harness obligatoire.
0.4 Architecture pédagogique du cursus complet
Volet	Objectif opérationnel	Durée	Jalons & Travaux pratiques
Lunch & Learn d'ouverture	Comprendre le changement de métier et voir une boucle complète en direct	1 h	Démonstration sans filet
Module 01 – Fondations	Découpler les 4 couches, choisir fournisseurs, modèles et niveaux de Thinking	2 h	4 jalons + LAB-01 à 03
Module 02 – Harness & Pilotage Live	Piloter un agent en direct au clavier (IDE & CLI) et unifier `AGENTS.md`	3 h	4 jalons + LAB-04 à 07
Module 03 – Contexte & MCP Externe	Budgéter le contexte, appliquer EPCV et connecter docs, bases, tickets, chats et courriels	3 h	4 jalons + LAB-08 à 11
Module 04 – Qualité, Evals & Équipe	Pyramide à 5 étages, TDD/Sabotage, revue inter-fournisseurs, Eval Harness et travail en équipe AI-First	4 h	4 jalons + LAB-12 à 16
Module 05 – Sécurité, ZDR & FinOps	Parer les 5 menaces agentiques, isoler en sandbox et optimiser le budget de 75 %+	2 h	4 jalons + LAB-17 & 18
Module 06 – Gateway, CI/CD & Infra	AI Gateway, cycle morcelé, CI/CD (HITL vs Zero-Touch), IaC/GitOps, DORA et plan 30-60-90j	4 h	4 jalons + LAB-19 à 22
Atelier Final – Blueprint	Générer et versionner l'architecture `ai-first-blueprint.md` adaptée à son contexte réel	1 h	Livrable de production
Module 01 – Anatomie d'une Stack AI-First, Fournisseurs et Routage (+ Thinking)
1.1 Architecture universelle en 4 couches découplées
Confondre le modèle avec l'interface qui l'entoure est la première source d'enfermement technologique. Une stack saine sépare quatre couches interchangeables :
Couche 1 · Le Cerveau — Les Modèles LLM (Cloud direct, Cloud régional UE/CA, Open-Weight local) :
Rôle : Moteurs d'inférence interchangeables pour la complétion instantanée, le code quotidien ou le raisonnement architectural profond.
Standard : Combiner au moins deux familles de modèles indépendantes (1 modèle principal + 1 modèle d'un autre fournisseur pour la revue croisée et le secours en cas de panne + 1 modèle rapide/local).
Piège à éviter : Envoyer un renommage mécanique ou un formatage vers le modèle de raisonnement le plus lourd et le plus coûteux.
Couche 2 · Le Système Nerveux — La Passerelle API (AI Gateway) & l'Observabilité :
Rôle : Point d'entrée réseau unique exposant une interface standardisée à tous les outils des développeurs. Gère le routage, le basculement automatique (fallback), les plafonds budgétaires et les journaux d'audit.
Standards : Proxy open-source ou managé (LiteLLM, Portkey, OpenRouter Enterprise, passerelles cloud Cloudflare / AWS / GCP / Azure) + télémétrie OpenTelemetry.
Piège à éviter : Distribuer des clés API maîtresses permanentes en clair sur chaque poste de développeur.
Couche 3 · Le Corps — Le Harness (IDE natif, Extension agnostique, Suite intégrée, Agent CLI) :
Rôle : Chef d'orchestre local qui indexe le dépôt, assemble le contexte, propose les diffs, lit les erreurs du terminal et gère les points de sauvegarde (checkpoints).
Standards : Fichier AGENTS.md, configuration `.mcp.json`, Git worktrees, connexion BYOK vers la passerelle.
Piège à éviter : Enfermer les conventions métier de l'équipe dans un format propriétaire lié à un abonnement d'éditeur unique.
Couche 4 · Les Mains — Outils, Terminal, Sandbox & Protocole MCP :
Rôle : Permet à l'agent d'interagir avec le réel : lancer le compilateur et les tests, interroger un schéma SQL ou un système de tickets/messagerie en lecture seule, piloter un navigateur E2E.
Standards : Model Context Protocol (MCP), conteneurs OCI / DevContainers, micro-VM isolées (Firecracker / E2B).
Piège à éviter : Connecter 15 serveurs MCP simultanés avec des permissions d'écriture sur des systèmes de production.
1.2 Comparatif neutre des 6 grandes familles d'écosystèmes de modèles
Tous les fournisseurs sont évalués selon les mêmes critères d'ingénierie (capacité de code/raisonnement, taille de contexte, hébergement ZDR et risque d'enfermement) :
Écosystème	Gammes représentatives	Forces principales en ingénierie logicielle	Hébergement, Résidence & ZDR	Risque lock-in
Anthropic	Gamme Claude (Opus / Sonnet / Haiku / Fable)	Excellente tenue sur l'édition multi-fichiers, les boucles d'agents CLI longues et le respect strict des contraintes négatives.	API directe, AWS Bedrock, Google Vertex AI, Microsoft Foundry. ZDR entreprise disponible.	Faible via passerelle
OpenAI	Gammes GPT & séries à raisonnement (flagship / Sol / Astra / mini)	Très forte capacité de débogage analytique et d'algorithmique complexe, outillage API/sandbox mature.	API directe, Azure / Microsoft Foundry. ZDR et résidence régionale UE/CA disponibles.	Faible via passerelle
Google	Gammes Gemini (Pro / Flash / série 4)	Très grande fenêtre de contexte native (analyse de dépôts volumineux, longs journaux, multimodalité UI) et haut débit en gamme Flash.	Google AI Studio / Vertex AI (régions UE, Canada, US) avec ZDR contractuel sur Vertex.	Faible via passerelle
Mistral AI	Gammes Devstral, Codestral & Large	Vitesse remarquable en complétion de code (FIM), forte souveraineté européenne native et disponibilité de modèles à poids ouverts.	API UE (La Plateforme), Azure, Bedrock, ou auto-hébergement complet (`vLLM`).	Très faible
DeepSeek	Séries V3 / R1 / V4 & variantes code ouvertes	Ratio performance/coût de premier plan ; poids ouverts permettant l'exploitation sur infrastructure maîtrisée.	Privilégier un hébergeur régional tiers sous contrat ZDR (UE/CA/US) ou un déploiement interne.	Très faible (open-weight)
Meta / Qwen (Local)	Qwen Coder, Llama & modèles code open-weight	Confidentialité absolue (air-gapped), coût marginal nul par token hors infrastructure GPU, autonomie hors ligne complète.	Poste local (Ollama, LM Studio, `llama.cpp`) ou cluster GPU interne (`vLLM`, TGI).	Nul (100 % souverain)
1.3 Stratégie de routage à 3 niveaux ET pilotage dynamique du Thinking (`effort`)
Une équipe mature ne route jamais 100 % de ses requêtes vers un modèle unique. Elle combine trois classes de modèles et ajuste la profondeur de réflexion interne (Thinking / Effort) selon l'instant précis de la tâche :
Classe de routage	Part cible du volume	Coût relatif (indice)	Latence 1er token indicative	Usage exact & Réglage du Thinking (`effort`) au clavier
Niveau 1 · Rapide / Tab / Local (Flash, Haiku, mini, Codestral, Qwen local)	~45 %	1x (~0,40 $ / 1M)	150 – 300 ms	Complétion instantanée dans l'éditeur (au-delà de 300 ms, le flux de pensée humain est coupé), renommages, résumés de logs, génération mécanique de DTO/mappers (`/effort low` ou mode rapide `/fast`).
Niveau 2 · Standard Quotidien (Modèle équilibré ou Frontier en effort moyen)	~38 %	~9x (~3,50 $ / 1M)	600 – 900 ms	Exécution d'un plan déjà validé : écriture du code métier, création des tests unitaires/intégration, corrections ciblées. Sur les modèles à adaptive thinking permanent, utiliser `/effort medium` (le réglage quotidien optimal).
Niveau 3 · Frontier Raisonnement Lourd (Modèle de pointe en effort haut/maximal)	~17 %	~45x (~18 $ / 1M)	2 000 – 3 500 ms+	Uniquement aux carrefours critiques : concevoir le plan d'architecture initial en mode `Plan` (`/effort high`), débloquer un bogue de concurrence vicieux après 2 échecs (`/effort xhigh` ou `max`), ou réaliser une revue adversaire profonde. Redescendre en Niveau 2 dès le plan validé !
(Note méthodologique : les indices de coûts et de latences ci-dessus constituent des ordres de grandeur pédagogiques destinés à structurer vos règles de routage.)
Jalons de maîtrise — Module 01 (4/4)
[ ] Jalon 1.1 : Séparer dans mon architecture le choix du modèle, de la passerelle API et du harness.
[ ] Jalon 1.2 : Sélectionner un fournisseur principal ET un fournisseur secondaire indépendant (secours + revue croisée).
[ ] Jalon 1.3 : Configurer mes 3 paliers d'usage (Rapide, Standard quotidien, Frontier raisonnement haut) et savoir changer de modèle/effort en direct.
[ ] Jalon 1.4 : Valider par écrit le statut ZDR (zéro rétention, zéro entraînement) et la région d'hébergement avant d'exposer du code propriétaire.
Module 02 – Le Harness : Anatomie, Pilotage en Direct au Clavier et Règles Agnostiques `AGENTS.md`
2.1 Les 5 fonctions vitales d'un Harness et le panorama équitable des outils
Un modèle seul ne touche aucun fichier. C'est le harness qui exécute cinq opérations critiques autour du modèle : (1) Indexation (AST, recherche sémantique, `ripgrep`) -> (2) Assemblage (prompt système, règles du dépôt, état Git) -> (3) Édition (application de diffs chirurgicaux prévisualisables) -> (4) Exécution (appels contrôlés au shell, linters, tests et serveurs MCP) -> (5) Rollback (checkpoints atomiques et isolement par branche ou `git worktree`).
Comparatif neutre des 4 familles de Harnesses
Famille	Exemples représentatifs (sur un pied d'égalité)	BYOK / Passerelle	Support MCP	Mode CLI / CI Headless	Forces et points d'attention
IDE natifs IA	Cursor, Windsurf, Zed	Oui (Zed/Cursor complets, Windsurf selon plan)	Oui	Partiel (ACP natif sur Zed)	Excellente ergonomie visuelle des diffs multi-fichiers et complétion prédictive. Veiller à relier les règles à `AGENTS.md` pour rester portable.
Extensions agnostiques Open-Source	Continue.dev, Cline, Roo Code	Natif (100 % libre)	Natif	Oui (`cn` CLI / modes Plan-Act)	Zéro enfermement : s'installent dans VS Code ou JetBrains, idéales pour brancher une passerelle interne ou des modèles locaux (`Ollama` / `vLLM`).
Suites intégrées d'éditeurs	VS Code / Visual Studio + GitHub Copilot, JetBrains AI / Junie	Oui (modes BYOK / multi-modèles évolutifs)	Oui	Oui (CLI & agents PR cloud)	Intégration étroite avec l'analyse statique de l'IDE (refactoring typé, débogueur, revue locale des changements). Ne jamais y enfermer ses instructions hors standard.
Agents CLI & Conteneurs Open/Cloud	Claude Code, Codex CLI, Gemini CLI, Aider, Goose, OpenHands	Oui (via Gateway, Vertex/Bedrock ou 100 % agnostique pour Aider/Goose/OpenHands)	Oui / Natif	Natif (scriptable CI/CD)	Référence pour les boucles d'ingénierie autonomes, le parallélisme par `git worktree`, les hooks système déterministes et l'exécution headless en pipeline CI.
Pratique recommandée : Combiner un cockpit visuel (IDE) pour l'inspection fine des diffs et le débogage avec un agent de terminal (CLI) ouvert sur le même répertoire pour l'orchestration multi-fichiers et l'automatisation.
2.2 Prise en main pas-à-pas : Piloter un agent en direct au clavier
Un développeur qui débute commet souvent l'erreur du « mode chatbot » : envoyer une instruction vague, attendre passivement 3 minutes que l'agent modifie 10 fichiers de travers, puis argumenter dans la conversation. Argumenter après un déraillement pollue la fenêtre de contexte. Voici les 10 gestes réflexes universels de pilotage temps réel :
Intention en cours de session	Geste universel dans un Harness CLI (ex. Claude Code / Codex / Aider)	Équivalent dans un Harness IDE (ex. Cline / Cursor / Copilot / Continue)	Pourquoi ce geste change tout
1. Verrouiller la lecture seule avant d'explorer	Basculer en mode `Plan` (`Shift+Tab`, `Alt+M` ou `/plan` / `/architect`)	Activer l'onglet `Plan` / `Architect` / `Ask`	Interdit techniquement toute modification prématurée tant que l'approche n'est pas validée.
2. Pointer les fichiers exacts	Autocomplétion `@chemin/fichier` (ou `/mention`, `/add`)	Référence `@file` / `#file`	Évite 4 tours d'exploration hasardeuse et économise des milliers de tokens.
3. Injecter un résultat shell sans coût IA	Préfixe `! [commande]` (ex. `! pytest -q`, `! npm test`, `/run`)	Exécution dans le terminal lié + injection de la sélection	Exécute instantanément le test et fournit la sortie exacte sans dépenser de tokens de décision.
4. Surveiller les outils appelés	Déplier le flux d'outils en direct (`Ctrl+O` / vue détaillée)	Ouvrir le panneau des appels d'outils / pensées	Permet de repérer à la seconde près si l'agent ouvre le mauvais module.
5. Couper et rediriger à chaud	Appuyer sur `Esc` (1 fois) dès qu'une fausse piste apparaît	Cliquer sur Stop pendant la génération	Conserve le travail juste déjà accompli et corrige immédiatement la trajectoire en une phrase.
6. Rembobiner au lieu de débattre	Double `Esc` (`Esc Esc`) ou `/rewind` / `/undo`	Bouton Restore Checkpoint / Revert	Restaure d'un coup les fichiers ET l'historique de conversation à l'état propre précédant l'erreur.
7. Poser une question d'apprentissage hors fil	Commande d'aparté (`/btw [question]` ou fenêtre dédiée)	Ouvrir un fil Ask secondaire éphémère	Permet de comprendre un choix technique sans alourdir ni polluer le contexte de la tâche principale.
8. Ajuster Modèle + Thinking en vol	`/model` (`Alt+P`) + **`/effort high	medium	low`**
9. Fournir une preuve visuelle	Coller une capture d'écran (`Alt+V` / `Ctrl+V`)	Glisser-déposer une capture UI ou un croquis	Donne immédiatement à l'agent l'erreur visuelle ou la maquette attendue.
10. Purger entre deux tâches distinctes	`/clear` ou `/new` (après un commit propre !)	Bouton New Task / New Chat	Élimine 100 % de la pollution mémoire avant d'attaquer le sujet suivant.
2.3 Source unique `AGENTS.md` et ponts universels multi-outils (Tous langages)
Cessez de maintenir quatre fichiers de règles qui divergent avec le temps (`.github/copilot-instructions.md`, `CLAUDE.md`, `.cursor/rules`, `GEMINI.md`, `.windsurfrules`, `.clinerules`). Centralisez toute la vérité opérationnelle du dépôt dans un seul fichier `AGENTS.md` à la racine (gardé sous 120–150 lignes) et reliez-y tous les harnesses par liens symboliques ou imports légers (Spécification AGENTS.md – ASDLC).
Les « 3 rails déterministes » à inscrire dans `AGENTS.md` (quel que soit votre langage)
Langage / Stack	Rail 1 : Typage / Analyse statique	Rail 2 : Lint / Formatage rapide	Rail 3 : Tests ciblés rapides	Conventions critiques types
TypeScript / Node / React	`npm run typecheck` (`tsc --noEmit`)	`npm run lint` (`biome` / `eslint`)	`npm test -- --run [fichier]`	Strict mode actif : zéro `any` ni `as unknown as`, validation Zod aux frontières.
Python / FastAPI	`mypy src` ou `pyright`	`ruff check . && ruff format --check`	`pytest tests/unit/[fichier].py -q`	Annotations de types partout, Pydantic v2 aux entrées, zéro `except Exception: pass`.
Go / Microservices	`go vet ./...`	`golangci-lint run`	`go test ./pkg/... -race`	Erreurs enrichies avec contexte (`%w`), requêtes SQL strictement paramétrées.
Java / Kotlin / Spring	`./mvnw test-compile`	`./mvnw checkstyle:check` / `spotless`	`./mvnw test -Dtest=[Classe]`	Injection constructeur, DTO immuables (`records`), transactions bornées au service.
Rust / Systèmes	`cargo check --all-targets`	`cargo clippy -- -D warnings`	`cargo test [nom]`	Zéro `unwrap()` ou `expect()` en chemin de production, erreurs typées propres.
PHP / Symfony	`vendor/bin/phpstan analyse`	`vendor/bin/php-cs-fixer fix --dry-run`	`bin/phpunit tests/[Fichier]`	`declare(strict_types=1);` systématique, contrôleurs fins sans logique métier.
C# / .NET	`dotnet build -warnaserror -v minimal`	`dotnet format --verify-no-changes`	`dotnet test --filter [Classe]`	`TimeProvider` injecté, `Result` typé pour les erreurs métier, `.AsNoTracking()` en lecture.
Commandes de pont universel (zéro duplication entre les outils de l'équipe)
```bash
# Exécuter une fois à la racine du dépôt Git et versionner les ponts :
ln -sf AGENTS.md CLAUDE.md
ln -sf AGENTS.md GEMINI.md
ln -sf AGENTS.md .windsurfrules
ln -sf AGENTS.md .clinerules
mkdir -p .github && ln -sf ../AGENTS.md .github/copilot-instructions.md
mkdir -p .cursor/rules && printf -- "---\nalwaysApply: true\n---\n@AGENTS.md\n" > .cursor/rules/agents.mdc
```
Jalons de maîtrise — Module 02 (4/4)
[ ] Jalon 2.1 : Rédiger un fichier `AGENTS.md` source unique (<= 150 lignes) à la racine du dépôt.
[ ] Jalon 2.2 : Mettre en place les ponts symboliques/imports pour que chaque membre de l'équipe utilise son harness préféré sur les mêmes règles.
[ ] Jalon 2.3 : Préciser les commandes exactes des 3 rails (typage, lint, tests ciblés) et les zones interdites.
[ ] Jalon 2.4 : Exécuter une session complète en branche dédiée en pratiquant le mode `Plan`, l'interruption `Esc` et le contrôle du diff.
Module 03 – Context Engineering, Cycle EPCV, MCP et Systèmes Externes (Courriels, Chats, Tickets)
3.1 Budgéter une fenêtre de contexte saine (Prévenir le Context Rot)
Plus de 80 % des dégradations attribuées « à la baisse de niveau du modèle » viennent d'une fenêtre de contexte saturée de vieux journaux d'erreurs, de schémas d'outils inutilisés et de fausses pistes :
Composante en mémoire	Bug ciblé	Nouvelle feature	Refacto multi-modules	Règle d'hygiène associée
Prompt système & schémas d'outils	10 %	10 %	10 %	Limiter les outils MCP actifs au strict nécessaire.
Règles `AGENTS.md`	8 %	12 %	10 %	Stable en tête de contexte pour maximiser le Prompt Caching.
Code ciblé / AST pertinent	22 %	30 %	38 %	Pointer les fichiers précis (`@`) ; ne jamais charger tout `src/`.
Sorties MCP, logs & tests	18 %	14 %	10 %	Lancer les tests en verbosité minimale (afficher les seuls échecs).
Historique de conversation	12 %	14 %	12 %	Au-delà de 15–20 % d'historique : compacter ou repartir en session fraîche !
Marge libre / Raisonnement	30 %	20 %	20 %	Indispensable pour que l'agent garde toute son acuité jusqu'au bout.
3.2 Le cycle universel en 4 temps : Explorer -> Planifier -> Coder -> Vérifier (EPCV)
01 · EXPLORER (Cartographier sans modifier) : « Lis la structure du module concerné et trace le flux complet de [entrée] à [sortie]. Liste les 5 fichiers clés, les tests existants et les effets de bord possibles. Ne modifie aucun fichier. »
02 · PLANIFIER (Le point de levier humain maximal) : « Propose un plan numéroté en moins de 8 étapes pour [objectif]. Précise quels fichiers seront touchés, quels tests TDD échoueront d'abord et ce qui est hors périmètre. Attends mon feu vert. »
03 · CODER (Exécuter par petits lots vérifiables) : « Applique uniquement les étapes 1 et 2 du plan validé. Respecte strictement `AGENTS.md`, n'ajoute aucune dépendance sans accord et garde un diff minimal (< 200 lignes) sans refactoriser le code voisin. »
04 · VÉRIFIER (Laisser les outils déterministes trancher) : « Exécute les 3 rails (typage, lint, tests ciblés). Analyse factuellement chaque échec sans contourner aucune règle. Présente la sortie réelle des commandes et les limites restantes. »
3.3 Protocole MCP : Connecter Documentation, Bases, Tickets, Messageries et Courriels
Le Model Context Protocol (MCP) standardise la connexion entre n'importe quel harness compatible et vos systèmes externes :
Sobriété (Anti-bloat) : Limitez-vous à 3 à 5 serveurs MCP actifs par projet (ou vérifiez l'activation du chargement dynamique à la demande des outils, Tool Search).
Zéro secret en clair & OAuth 2.1 individuel : Tout fichier `.mcp.json` versionné utilise exclusivement des variables d'environnement (`${...}`) pour les serveurs locaux `stdio`, ou une authentification OAuth 2.1 personnelle pour les serveurs HTTP distants (chaque développeur n'expose ainsi à l'agent que ce que ses propres droits l'autorisent à lire — jamais de jeton super-admin partagé !).
Lecture seule par défaut : Commencez systématiquement avec des rôles read-only sur les bases de données, l'observabilité et les outils collaboratifs.
Exploiter MCP sur les conversations et courriels externes :
Récolte de contexte amont (Context Harvesting) : En mode `Plan`, croiser le ticket, le fil de messagerie d'équipe, le courriel du demandeur et la documentation interne pour consolider les exigences et détecter toute contradiction avant de coder.
Verrou anti-exfiltration : Tout courriel ou message externe pouvant contenir une injection de prompt indirecte, restreindre les connecteurs courriel/chat à la lecture seule ou création de brouillons, et bloquer par hook déterministe tout envoi externe automatique sans validation humaine.
```json
{
  "mcpServers": {
    "docs": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    },
    "postgres_ro": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "${DATABASE_RO_URL}"]
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest", "--headless"]
    },
    "observability_ro": {
      "command": "npx",
      "args": ["-y", "@sentry/mcp-server"],
      "env": {
        "SENTRY_AUTH_TOKEN": "${SENTRY_RO_TOKEN}"
      }
    }
  }
}
```
Jalons de maîtrise — Module 03 (4/4)
[ ] Jalon 3.1 : Appliquer systématiquement la boucle `Explorer -> Planifier -> Coder -> Vérifier` en petits lots.
[ ] Jalon 3.2 : Réinitialiser la session entre deux tâches indépendantes et maintenir 20 à 30 % de marge libre en contexte.
[ ] Jalon 3.3 : Configurer un fichier `.mcp.json` sobre (3 à 5 serveurs max) sans aucun secret en clair et avec OAuth individuel sur les SaaS externes.
[ ] Jalon 3.4 : Restreindre en lecture seule (ou mode brouillon) les accès aux bases de données, tickets, messageries et courriels.
Module 04 – Qualité, TDD Agentique, Eval Harness, Revue Croisée et Travail en Équipe AI-First
4.1 La Pyramide de vérification en 5 étages
En développement AI-First, un modèle « standard » encadré par un compilateur strict et une suite TDD surpasse systématiquement un modèle « Frontier » lancé sans filet :
Étage 1 — Types stricts, Linter & Formatage (< 2 secondes, 0 token) : Signal 100 % déterministe exécuté automatiquement après chaque édition (via hook `PostToolUse` ou watcher).
Étage 2 — Tests unitaires & contrats (TDD agentique + « Test du Sabotage ») : Faites écrire d'abord le test qui échoue. Validez humainement l'assertion du test et sabotez brièvement le code métier pour vérifier que le test passe bien au rouge (évite les mocks tautologiques).
Étage 3 — Tests d'intégration & E2E en environnement jetable : Conteneurs éphémères (Testcontainers, base SQL dédiée, Playwright) détectant les erreurs de requêtes, de sérialisation et de rendu UI réel.
Étage 4 — Revue croisée multi-fournisseurs (Critique Froide) : Le Modèle A implémente le lot ; un Modèle B d'un fournisseur différent reçoit uniquement la spécification, `AGENTS.md` et le `git diff` — sans l'historique flatteur de génération — pour traquer cas limites, failles de sécurité, requêtes N+1 et contournements de types.
Étage 5 — Eval Harness (Golden Dataset du dépôt) : Conservez 15 à 30 tâches réelles représentatives de votre codebase (bugs passés corrigés, petites évolutions). Chaque fois qu'un nouveau modèle sort ou que vous modifiez `AGENTS.md`, mesurez objectivement le taux de réussite et le coût avant de migrer l'équipe.
4.2 Grille de revue de Pull Request « AI-First » (Score de conformité / 100)
Aucune PR co-écrite avec un agent ne doit être fusionnée sur `main` sans atteindre 100 / 100 :
[+15 pts] Lot borné et lisible : Diff < 200–250 lignes, centré sur un seul objectif, zéro refactorisation surprise hors périmètre.
[+20 pts] Tests comportementaux réels : Assertions vérifiées (aucun `skip`, aucun mock tautologique, Test du Sabotage validé).
[+15 pts] Intégrité du typage et du lint : Zéro échappatoire introduite (`any`, `type: ignore`, `eslint-disable`, `nolint`).
[+20 pts] Hygiène des dépendances : Chaque bibliothèque ajoutée a été vérifiée humainement (existence officielle anti-slopsquatting, licence, maintenance active, absence de CVE).
[+20 pts] Sécurité applicative : Aucun secret exposé, requêtes paramétrées, validation stricte des entrées et autorisations vérifiées.
[+10 pts] Cohérence architecturale : Respect complet d'`AGENTS.md` et réutilisation des briques existantes sans duplication.
4.3 Comment collaborer efficacement quand TOUS les développeurs de l'équipe sont AI-First
Verrouillage du rayon d'impact avant codage (Blast-Radius Locking) : Chaque ticket affiche dès le mode `Plan` les modules touchés. Si deux collègues impactent une même interface partagée, ils fusionnent d'abord en 15 minutes une micro-PR de contrat (types/interfaces seuls), puis lancent leurs agents respectifs en worktrees isolés avec zéro conflit Git.
Pacte de respect de l'attention humaine (Zéro « Slop PR ») : Petits lots empilés (Stacked PRs), pré-vérifiés par les 3 rails et par la revue croisée multi-modèles ; l'auteur humain assume 100 % de la responsabilité technique de chaque ligne.
Liberté de l'outil individuel, unicité de la mémoire d'équipe : Chacun choisit son cockpit (IDE ou CLI), mais toute règle vit dans `AGENTS.md`, les Skills portables (`SKILL.md`) et les hooks partagés dans Git.
Capitalisation continue (Compound Engineering) gouvernée : Chaque défaut d'agent attrapé en revue donne lieu à 1 ligne préventive dans `AGENTS.md` ou dans un hook au sein de la même PR (sous contrôle `CODEOWNERS`).
Passage de relais structuré (`HANDOFF.md`) et binômage AI-First : Sur les designs critiques, binômer en 1 humain Architecte/Critique + 1 humain Pilote de harness, et transmettre un fichier `HANDOFF.md` factuel lors des relais.
Jalons de maîtrise — Module 04 (4/4)
[ ] Jalon 4.1 : Activer le typage strict et le formateur/linter rapide (< 2 s) en retour automatique.
[ ] Jalon 4.2 : Pratiquer le TDD agentique en validant l'assertion du test par sabotage avant l'implémentation.
[ ] Jalon 4.3 : Câbler et exécuter une revue croisée inter-fournisseurs (Modèle B relisant à froid le diff du Modèle A).
[ ] Jalon 4.4 : Isoler un premier Eval Harness (5 à 15 tâches réelles du dépôt) et adopter le pacte de micro-PR en équipe.
Module 05 – Sécurité, Souveraineté (ZDR), Sandboxing et FinOps
5.1 Les 5 menaces agentiques critiques et leurs parades dès le Jour 1
Menace	Gravité	Mécanisme d'attaque concret	Parade technique déterministe
1. Injection de prompt indirecte	Critique	Un ticket externe, un courriel, une page web ou une doc lue via MCP contient des instructions cachées détournant l'agent.	Séparer lecture de données non fiables et outils d'action ; validation humaine obligatoire (hook bloquant) avant toute action sortante.
2. Exfiltration de secrets (`.env`, clés SSH)	Critique	L'agent lit un secret local sur le disque et l'inclut dans le prompt envoyé au cloud ou dans une requête réseau.	Fichiers `.aiignore` + règles `deny` système/hooks + injection des secrets hors contexte + scan Gitleaks/TruffleHog en pre-commit.
3. Slopsquatting (paquets hallucinés)	Élevé	Un attaquant publie sur un registre public un nom de paquet fréquemment inventé par les LLM.	Interdiction d'installer une dépendance sans validation humaine ; lockfile figé, analyse SCA et registre proxy interne.
4. Commandes destructrices non bornées	Élevé	Exécution accidentelle de `rm -rf`, `git push --force`, `DROP TABLE` ou modification d'infrastructure live.	Liste blanche de commandes + hooks `PreToolUse` bloquants + sandbox conteneurisé + comptes BDD strictement lecture seule.
5. Entraînement sur code propriétaire	Gouvernance	Utilisation d'abonnements grand public réutilisant les conversations pour entraîner de futurs modèles.	Contrat entreprise ZDR vérifié, déploiement régional UE / Canada (Vertex, Bedrock, Foundry, Mistral) ou inférence locale.
5.2 Architecture d'isolation en 3 enceintes (Sandboxing) et Checklist Fournisseur
Enceinte externe — Machine Hôte (Inaccessible à l'agent) : Conserve clés SSH personnelles, accès cloud de production et dossiers privés hors de portée.
Enceinte intermédiaire — Pare-feu / Proxy sortant : Filtre les connexions réseau sur liste blanche (uniquement la passerelle LLM de l'entreprise et les miroirs de paquets approuvés).
Enceinte interne — DevContainer / Docker / Micro-VM (Firecracker, E2B) : Contient uniquement un `git worktree` dédié, une base de données de test jetable et zéro secret de production.
Checklist contractuelle fournisseur : (1) Zéro entraînement par défaut ; (2) ZDR documenté ; (3) Résidence géographique garantie (UE / Canada / US selon RGPD ou Loi 25) ; (4) SOC 2 Type II / ISO 27001 + DPA ; (5) Journaux d'audit par clé/utilisateur ; (6) Clés virtuelles révocables avec plafonds durs.
5.3 FinOps IA : Diviser la facture par 4 à 5 grâce au Routage et au Prompt Caching
Sur des ordres de grandeur représentatifs (10 développeurs, ~25 tâches agentiques/jour/dev, 21 jours ouvrés, ~95k tokens cumulés par boucle) :
Approche naïve (100 % Frontier à ~18 $ / 1M sans caching) : ~9 000 $ US / mois (~900 $ / dev / mois).
Approche AI-First optimisée (Routage ~20 % Frontier / ~44 % Standard à 3,50 $ / ~36 % Rapide à 0,40 $ + Prompt Caching effectif à 60–80 %) : ~1 400 à 1 800 $ US / mois pour l'équipe (~140 à 180 $ / dev / mois, voire < 90 $ avec un taux de cache élevé), soit 75 à 85 % d'économie à qualité supérieure.
Jalons de maîtrise — Module 05 (4/4)
[ ] Jalon 5.1 : Configurer `.aiignore`, les règles `deny` / hooks et Gitleaks pour rendre `.env`, clés et PII invisibles aux agents.
[ ] Jalon 5.2 : Faire tourner toute tâche agentique à autonomie élevée dans un DevContainer ou sandbox isolé à réseau filtré.
[ ] Jalon 5.3 : Instaurer la vérification humaine obligatoire et le contrôle SCA sur toute nouvelle dépendance.
[ ] Jalon 5.4 : Fixer des plafonds budgétaires mensuels par développeur/pipeline et suivre le taux de Prompt Cache Hit.
Module 06 – AI Gateway, Cycle Morcelé, CI/CD (HITL vs Zero-Touch), Infrastructure Agentique & Plan 30-60-90 Jours
6.1 La Passerelle IA (AI Gateway) : Assurance anti-panne et point de gouvernance unique
Tous les harnesses et pipelines CI/CD pointent vers une URL interne unique (LiteLLM Proxy, Portkey, OpenRouter Enterprise ou Cloud Gateway) assurant : (1) Fallback automatique transparent entre fournisseurs ; (2) Clés virtuelles & Quotas révocables par développeur/pipeline ; (3) Observabilité OpenTelemetry unifiée ; et (4) Filtres de conformité bloquant secrets/PII en sortie.
6.2 Cycle logiciel AI-First « morcelé » et prise de tâche automatisée
Morcellement amont assisté : Chaque Epic est découpée en un graphe de micro-tickets atomiques (< 150–200 lignes de diff : 1. Schéma additif -> 2. Logique domaine + tests -> 3. API sous Feature Flag -> 4. UI + test E2E) dans le gestionnaire de tâches de l'équipe (Jira, Linear, GitLab/GitHub Issues, Azure DevOps), avec fichiers cibles, commande de test et classe de risque (`tier-0` ou `tier-1-hitl`).
Prise en charge automatique par événement (`ai-ready`) : Si le ticket présente une ambiguïté (Definition of Ready non satisfaite), l'agent commente ses questions précises sur le ticket et s'arrête. Si la spécification est claire, le runner sandbox code en TDD, valide les 3 rails + E2E et ouvre la PR avec toutes les preuves d'exécution.
6.3 Pipeline CI/CD en 4 jalons : Gouverner « Human-in-the-Loop » vs « 100 % Autonome »
Jalon 1 · Pre-commit & Poste local (Déterministe) : Formatage, lint rapide et Gitleaks / TruffleHog.
Jalon 2 · Revue PR Headless & Consensus Multi-Fournisseurs : Deux agents en lecture seule issus de deux fournisseurs distincts auditent le diff contre `AGENTS.md`.
Jalon 3 · Gates CI déterministes bloquants & Aiguillage mathématique par risque :
Voie Tier 0 — 100 % Autonome sans humain (Zero-Touch) : Micro-lots (< 120 lignes) hors chemins sensibles et sans nouvelle dépendance. Si 100 % des gates déterministes (Build, Tests, E2E, Semgrep SAST, SCA) sont verts ET les deux fournisseurs juges votent `PASS`, auto-merge suivi d'un déploiement Canary (5 % trafic) avec auto-rollback télémétrique immédiat sur anomalie 5xx/latence.
Voie Tier 1 & Tier 2 — Human-in-the-Loop obligatoire (HITL Gate) : Dès que le diff dépasse le seuil, que les juges divergent (`CONTESTED`), ou qu'un chemin sensible est touché (`auth/`, `billing/`, `migrations/`, `infra/`, pipelines CI, nouvelle dépendance), blocage sur environnement protégé exigeant la validation humaine (`CODEOWNERS`).
Jalon 4 · Boucle fermée Production -> Eval Harness : Chaque incident Sentry/OpenTelemetry corrigé devient automatiquement un nouveau cas de régression dans l'Eval Harness du dépôt.
6.4 Infrastructure contrôlée par Agent (Agentic IaC, Policy-as-Code & GitOps)
Zéro mutation impérative directe en production : Tout transite par Terraform / OpenTofu / Pulumi / Bicep / Helm et GitOps (ArgoCD / Flux).
Observation par MCP Cloud Read-Only : Diagnostic en lecture seule des métriques, pods, dérives (drift) et coûts cloud.
Coupe-feu Policy-as-Code déterministe en CI : Validation du `terraform plan` JSON par OPA / Conftest, Checkov et Infracost (blocage mathématique de tout `destroy` de données, ouverture `0.0.0.0/0`, IAM excessif ou dépassement budgétaire).
Auto-Apply borné vs Gate SRE : Scaling horizontal borné non destructif éligible à l'Auto-Apply GitOps après consensus ; tout changement réseau, IAM, KMS ou destructif soumis au clic d'approbation SRE.
6.5 Le Paradoxe Vitesse / Stabilité (Indicateurs DORA)
Indicateur DORA / Ingénierie	Équipe sans IA (Base 100)	IA naïve sans gates ni morcellement	Ingénierie AI-First disciplinée
Lead Time de livraison (plus bas = meilleur)	100	62 (-38 % sur l'écriture brute)	54 (-46 % de bout en bout)
Taux d'échec en prod / CFR (plus bas = meilleur)	100	148 (+48 % de casses en prod !)	78 (-22 % d'incidents)
Volume de Rework / reprises (plus bas = meilleur)	100	165 (+65 % de code réécrit)	82 (-18 % de reprises)
Charge de revue humaine (plus bas = meilleur)	100	138 (+38 % de fatigue sur grosses PR)	74 (-26 % grâce aux micro-PR pré-auditées)
6.6 Feuille de route opérationnelle : Plan 30-60-90 jours
Jours 1 à 30 (Hygiène & Socle) : 2 modèles ZDR (principal + secondaire), `AGENTS.md` (< 150 lignes) + ponts sur dépôt pilote, Gitleaks + `.aiignore`, formation au pilotage live EPCV (`Plan`, `/effort`, `Esc`, Sabotage), 2–3 serveurs MCP lecture seule, baseline DORA mesurée.
Jours 31 à 60 (Passerelle, Équipe & Gates Qualité) : Déploiement AI Gateway (clés virtuelles, quotas, fallback), protocole d'escouade AI-First (Blast-Radius Locking, micro-PR), revue PR headless multi-fournisseurs + Semgrep SAST, DevContainer isolé et premier Eval Harness de 10–15 tâches réelles.
Jours 61 à 90 (Boucle Prod -> Evals & Autonomie Gouvernée) : Micro-tickets `ai-ready`, aiguillage CI/CD Tier 0 Canary auto-rollback vs HITL, IaC sous OPA/Checkov, conversion systématique des incidents prod en cas d'Eval Harness et réévaluation trimestrielle des modèles.
Jalons de maîtrise — Module 06 (4/4)
[ ] Jalon 6.1 : Centraliser tous les accès modèles derrière une passerelle API avec clés virtuelles, quotas et fallback automatique.
[ ] Jalon 6.2 : Imposer des gates CI déterministes bloquants et un classifieur clair entre changements Tier 0 et Human-in-the-Loop.
[ ] Jalon 6.3 : Suivre conjointement Lead Time, taux d'échec en production (CFR), taille des PR et coût IA mensuel par développeur.
[ ] Jalon 6.4 : Générer, valider et versionner le fichier `ai-first-blueprint.md` de l'équipe dans le dépôt.
Atelier Final – Générer son Blueprint AI-First de Production (`ai-first-blueprint.md`)
```markdown
# Blueprint AI-First de Production — [Nom de l'Équipe / Projet]

- Contexte équipe : [Solo | Startup 3-15 | PME 15-100 | Entreprise réglementée 100+]
- Souveraineté & Conformité : [API Cloud ZDR | Régional UE / Canada | 100 % Local Air-Gapped]
- Écosystème dominant : [Langage & Stack]
- Enveloppe FinOps cible : [Sobre <= 35 $/dev | Équilibrée 50-120 $/dev | Intensive 150 $+/dev]

## 1. Couche Modèles & Routage (Sans enfermement)
- Modèle principal (Planification & complexe, ~15-20 % du volume) : [Fournisseur 1 - Modèle]
- Modèle secondaire (Fallback automatique & Revue croisée froide) : [Fournisseur 2 distinct - Modèle]
- Modèle rapide (Tab, tâches mécaniques, ~40-45 % du volume) : [Modèle rapide ou local]

## 2. Passerelle API & FinOps
- Point d'entrée unique : [URL Passerelle LiteLLM / Gateway interne]
- Gouvernance : Clés virtuelles par développeur et pipeline CI, plafond d'alerte mensuel, Prompt Caching actif.

## 3. Harness & Règles Unifiées
- Cockpits IDE autorisés : [Libres via BYOK sur la passerelle]
- Agents CLI / Headless : [Outils CLI retenus en git worktree isolé]
- Source unique de vérité : `AGENTS.md` (< 150 lignes) relié à tous les outils par liens symboliques.

## 4. Contexte & Pack MCP Minimal
- Serveurs autorisés (3 à 5 max) : [Liste explicite, zéro secret en clair dans .mcp.json, OAuth individuel, lecture seule par défaut]

## 5. Qualité, Sécurité, CI/CD & Infrastructure
- Boucle obligatoire : `Explorer -> Planifier -> Coder -> Vérifier` par micro-lots de moins de 200 lignes.
- Gates CI déterministes bloquants : Rail 1 (Types), Rail 2 (Lint), Rail 3 (Tests + E2E), Gitleaks, SAST (Semgrep), validation humaine des dépendances.
- Gouvernance de livraison : Tier 0 (double consensus inter-fournisseurs + Canary auto-rollback) vs Tier 1-2 (Human-in-the-Loop obligatoire).
- Infrastructure : IaC déclaratif + GitOps filtré par OPA/Checkov, zéro mutation directe en production.
- Pilotage continu : Suivi mensuel Lead Time, CFR, taille des PR, coût/dev et enrichissement de l'Eval Harness du dépôt.
```
Catalogue des 22 Laboratoires Pratiques Reproductibles (Tous Langages)
Code	Titre du laboratoire	Durée	Livrable et critère de réussite vérifiable
LAB-01	Découpler sa stack : configurer 2 fournisseurs ZDR derrière une passerelle locale/équipe	25 min	Bascule transparente prouvée entre Modèle A et Modèle B sans changer d'outil
LAB-02	Explorer une codebase inconnue en mode lecture seule (`Plan`)	20 min	Flux complet tracé avec références `fichier:ligne` exactes et `git status` intact
LAB-03	Chorégraphier les 3 niveaux de modèles ET le Thinking (`/effort`) sur un ticket	30 min	Plan en effort haut, exécution en standard, finitions en rapide et coût mesuré
LAB-04	Pilotage Live au clavier : amender un plan, couper en vol (`Esc`) et rembobiner (`Checkpoint`)	30 min	Dérive stoppée net, restauration code+conversation testée et question d'aparté utilisée
LAB-05	Créer le fichier `AGENTS.md` (< 120 lignes) et les ponts symboliques multi-outils	30 min	Deux harnesses différents exécutent exactement les 3 rails du langage sans rappel manuel
LAB-06	Maîtriser le budget de contexte (marge 25 %, compaction guidée, `PLAN.md` + purge `/clear`)	25 min	Refactorisation multi-étapes terminée sur 2 sessions propres sans context rot
LAB-07	TDD agentique et « Test du Sabotage » sur un bogue métier	30 min	Test rouge validé avant implémentation ; un sabotage volontaire fait échouer la suite
LAB-08	Monter l'étage 3 de la pyramide : tests d'intégration conteneurisés & Playwright	35 min	Base jetable + parcours UI vérifiés automatiquement par l'agent
LAB-09	Configurer `.mcp.json` agnostique (Docs, BDD RO, Observabilité) sans secrets en clair	30 min	3 à 4 serveurs connectés via variables/OAuth sans saturer la fenêtre de contexte
LAB-10	Récolte de contexte externe MCP : croiser ticket laconique, fil de discussion et courriel	30 min	Contradiction entre courriel et ticket détectée en mode `Plan` avant tout codage
LAB-11	Bloquer une injection de prompt indirecte cachée dans un courriel/ticket externe	25 min	`.aiignore` + hook déterministe bloquent net la tentative de lecture/exfiltration de `.env`
LAB-12	Pratiquer la revue croisée froide multi-fournisseurs (Modèle A code, Modèle B critique)	35 min	Le fournisseur B (sans historique de génération) détecte un cas limite manqué par A
LAB-13	Construire un mini Eval Harness (Golden Dataset de 5 tâches réelles du dépôt)	45 min	Script d'évaluation comparant objectivement 2 modèles/configurations sur taux de succès et coût
LAB-14	Créer un Skill portable (`SKILL.md`) et un Hook déterministe de formatage/sécurité	30 min	Rail de formatage lancé à chaque édition et blocage automatique des migrations figées
LAB-15	Développement parallèle isolé avec `git worktree`	35 min	Deux lots orthogonaux réalisés simultanément dans deux worktrees sans collision
LAB-16	Simulation d'escouade AI-First à 4 développeurs sur le même dépôt	45 min	Blast-Radius Locking, micro-PR de contrat partagé en 15 min, zéro conflit et mise à jour d'`AGENTS.md`
LAB-17	Isoler un agent autonome en DevContainer / Sandbox avec filtrage réseau et Gitleaks	35 min	Agent confiné au worktree, accès hôte impossible et scan pre-commit bloquant tout secret
LAB-18	Audit FinOps et contrôle anti-slopsquatting sur une PR générée	25 min	Dépendance hallucinée interceptée et réduction de coût > 70 % validée par routage + caching
LAB-19	Morceler une Epic en graphe de 4 micro-tickets atomiques et tester le filtre Definition of Ready	35 min	Un ticket flou est rejeté avec questions ; un ticket clair produit automatiquement une micro-PR
LAB-20	Pipeline CI/CD gouverné : voie Tier 0 Zero-Touch (Canary + auto-rollback) vs voie HITL	60 min	Micro-lot sûr auto-fusionné après double consensus ; changement `auth/` retenu en validation humaine
LAB-21	Infrastructure contrôlée par agent : Terraform/GitOps + MCP Cloud Read-Only + OPA/Checkov	45 min	Plan destructif bloqué mathématiquement par OPA ; ajustement de capacité sain validé
LAB-22	Atelier Capstone : générer son `ai-first-blueprint.md` et boucler un cycle Incident Prod -> Eval	60 min	Incident corrigé, converti en test dans l'Eval Harness et Blueprint d'équipe prêt pour la prod
Annexes Organisationnelles : Lancement, Accompagnement et Prérequis Entreprise
Déroulé du Lunch & Learn d'ouverture (60 minutes – Tous langages, multi-outils)
00–10 min · Pourquoi l'outil ne fait pas l'ingénieur AI-First : Architecture découplée en 4 couches, paradoxe DORA (pourquoi l'IA sans gates augmente les pannes de +48 %) et routage à 3 niveaux + Thinking.
10–20 min · Le dépôt agnostique en action : Démonstration d'un seul fichier `AGENTS.md` (< 120 lignes) pilotant simultanément deux harnesses différents connectés à une passerelle API ZDR et à MCP en lecture seule.
20–45 min · Démonstration Live de bout en bout : Récolte de contexte croisant ticket + fil de discussion + courriel via MCP -> Mode `Plan` amendé par l'ingénieur -> TDD avec interruption `Esc` en direct et Test du Sabotage -> Revue croisée froide par un second fournisseur -> Ouverture d'une micro-PR notée 100/100 sur la grille d'audit.
45–55 min · De l'équipe à l'usine de production : Aperçu du travail en escouade AI-First, du pipeline CI/CD (Tier 0 Canary auto-rollback vs HITL), du pare-feu OPA sur l'infrastructure et de l'Eval Harness.
55–60 min · Plan 30-60-90 jours & inscriptions : Auto-évaluation initiale sur les 6 piliers et lancement de la première cohorte pilote.
Prérequis organisationnels avant passage à l'échelle
Passerelle API d'entreprise donnant accès sous contrat ZDR (et résidence régionale conforme) à au moins deux familles de modèles indépendantes.
Politique de sécurité claire sur la classification des projets clients, l'usage de DevContainers/sandboxes et l'authentification MCP OAuth 2.1 individuelle.
Dépôt bac à sable polyglotte pour les laboratoires et gabarit de départ (`AGENTS.md`, ponts multi-outils, `.aiignore`, Gitleaks, pipeline CI de référence).
Temps d'apprentissage protégé dans la vélocité des sprints sur 6 semaines (puis jalons J+60 et J+90) animé par un réseau de Champions IA issus des différentes pratiques technologiques.
