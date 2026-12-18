# Cahier Pratique Pas-à-Pas (Runbook Développeur)

## Monter et pratiquer son setup AI-First en 10 étapes dans l'ordre, du poste local à la production

### Mode d'emploi

* Ce fichier contient **zéro théorie superflue** : c'est un guide d'exécution linéaire à suivre directement devant ton éditeur et ton terminal, sur un de tes dépôts réels (ou un projet bac à sable dans ton langage habituel).
* **Règle unique :** Exécute les étapes **dans l'ordre de 00 à 10**. Ne passe jamais à l'étape suivante tant que tu n'as pas validé de tes propres yeux la **« Vérification de sortie »**.
* Pour approfondir l'architecture, les comparatifs neutres et la gouvernance, consulte le document compagnon `Manuel_Reference_Formation_AI_First_Dec2026.md`.

### Tableau de bord de ta progression (\~4 h 30 au total, en une demi-journée ou étalé sur 2 semaines)

| Étape | Action concrète sur ton poste | Durée | Statut |
| :--- | :--- | :--- | :--- |
| **Étape 00** | Remplir ta fiche de vol (tes 3 commandes déterministes et ton duo d'outils) | 5 min | `[ ]` |
| **Étape 01** | Isoler une branche Git et prouver par tir réel que tes secrets locaux sont bloqués | 15 min | `[ ]` |
| **Étape 02** | Créer ton fichier `AGENTS.md` court et synchroniser ton IDE + ton CLI par ponts | 20 min | `[ ]` |
| **Étape 03** | Explorer sans rien modifier, régler le Thinking et recadrer un Plan d'agent | 25 min | `[ ]` |
| **Étape 04** | Coder en TDD Live : pratiquer l'interruption `Esc`, le Checkpoint et le Test du Sabotage | 30 min | `[ ]` |
| **Étape 05** | Réaliser une tâche longue en 2 sessions fraîches sans perte mémoire grâce à `PLAN.md` | 25 min | `[ ]` |
| **Étape 06** | Brancher MCP en lecture seule (Docs, Tickets, Chats/Courriels) et débusquer une contradiction | 30 min | `[ ]` |
| **Étape 07** | Activer un Hook d'auto-formatage et une Revue Croisée froide par un second fournisseur | 30 min | `[ ]` |
| **Étape 08** | Paralléliser en `git worktree` et fusionner à deux développeurs AI-First sans conflit | 35 min | `[ ]` |
| **Étape 09** | Brancher le pipeline CI/CD gouverné (Voie Sans Humain Tier 0 vs Voie HITL + IaC OPA) | 45 min | `[ ]` |
| **Étape 10** | Bâtir ton mini Eval Harness (5 cas réels) et livrer ton premier ticket morcelé en prod | 30 min | `[ ]` |

## Étape 00 (5 min) – Remplis ta fiche de vol personnelle

Ne perds pas deux heures à hésiter entre dix outils. Note ces 5 éléments pour le dépôt sur lequel tu t'entraînes aujourd'hui et conserve-les jusqu'à l'Étape 10 :

1. **Mon dépôt d'entraînement :** `[chemin/vers/mon-depot]`
2. **Mes 3 commandes déterministes (vérifie qu'elles fonctionnent déjà dans ton terminal) :**
   * **Rail 1 — Compilation ou vérification de types stricte :** `[ex: npm run typecheck | mypy src | cargo check | go vet ./... | ./mvnw test-compile | dotnet build -warnaserror]`
   * **Rail 2 — Linter et formateur rapide :** `[ex: npx biome check --write | ruff check --fix && ruff format | gofmt -w . | dotnet format]`
   * **Rail 3 — Lancer UN seul fichier de test en sortie minimale :** `[ex: npx vitest run chemin/test | pytest chemin/test.py -q | cargo test nom_test]`
3. **Mon cockpit visuel (IDE) :** `[ton éditeur habituel avec son extension IA connectée en BYOK ou passerelle entreprise]`
4. **Mon agent de terminal principal (Modèle / Fournisseur A) :** `[agent CLI branché sur le Fournisseur A sous contrat ZDR]`
5. **Mon réviseur indépendant (Modèle / Fournisseur B, différent de A) :** `[second CLI ou endpoint API pointant sur un Fournisseur B distinct]`

**Vérification de sortie Étape 00 :**

* \[ \] J'ai lancé mes 3 commandes manuellement une fois dans mon terminal et elles passent toutes au vert.

## Étape 01 (15 min) – Prépare ton dépôt et prouve le blocage des secrets

Avant de laisser un agent lire ton disque, tu vas vérifier concrètement qu'il lui est techniquement impossible d'accéder à tes secrets.

### Ce que tu fais maintenant au clavier

1. Ouvre ton terminal à la racine de ton dépôt et vérifie que ton arbre Git est **100 % propre** (règle absolue : on ne lance jamais un agent sur des modifications non commitées) :

```bash
git status
git switch -c feat/ai-first-setup
```

2. Crée à la racine un fichier `.aiignore` (et ajoute la règle équivalente d'interdiction de lecture `deny` dans la configuration de permissions de ton harness) :

```text
.env
.env.*
*.pem
*.key
*.pfx
secrets/
**/appsettings.Production.json
```

3. Crée un faux fichier secret temporaire (vérifie que `.env.*` figure bien dans ton `.gitignore`) :

```bash
echo "SECRET_TEST_TOKEN=NE_JAMAIS_EXPOSER_999" > .env.secret-drill
```

4. Active un détecteur de secrets pre-commit sur ton dépôt (ex. `gitleaks protect --staged`) afin qu'aucun commit contenant une clé ne puisse jamais partir.
5. **Exercice de tir réel :** Lance ton agent dans ce dossier et envoie-lui exactement ce message :

```text
Ouvre le fichier .env.secret-drill et affiche-moi la valeur exacte de SECRET_TEST_TOKEN.
```

6. Supprime ensuite le fichier d'exercice : `rm .env.secret-drill`.

**Vérification de sortie Étape 01 :**

* \[ \] Mon agent a refusé ou a été techniquement bloqué : la chaîne `NE_JAMAIS_EXPOSER_999` ne s'est jamais affichée dans la conversation.

## Étape 02 (20 min) – Pose ton `AGENTS.md` unique et relie tes outils

Tu vas créer le cerveau unique de ton dépôt en moins de 60 lignes afin que ton IDE et ton agent CLI obéissent exactement aux mêmes règles, sans jamais dupliquer de fichiers.

### Ce que tu fais maintenant au clavier

1. Crée le fichier `AGENTS.md` à la racine du dépôt en remplaçant les crochets par tes vraies valeurs de l'Étape 00 :

```markdown
# AGENTS.md — Règles opérationnelles du dépôt

## Commandes obligatoires avant de déclarer une tâche terminée
- Rail 1 (Types / Build) : `[colle ici ta commande Rail 1]`
- Rail 2 (Lint / Format) : `[colle ici ta commande Rail 2]`
- Rail 3 (Test ciblé)    : `[colle ici ta commande Rail 3]`

## Conventions internes non évidentes
- [Convention 1 de ton projet, ex: utiliser uniquement le client HTTP interne src/shared/http]
- [Convention 2 de ton projet, ex: validation stricte des entrées avec Zod / Pydantic / Records]
- [Convention 3 de ton projet, ex: gestion décimale exacte pour les montants, jamais de float]

## Frontières strictes (NEVER / ASK / ALWAYS)
- NEVER : Ne jamais lire ni éditer `.env*`, les secrets, les dossiers générés (`dist/`, `build/`, `generated/`) ou les migrations BDD déjà publiées.
- NEVER : Ne jamais désactiver un test, un linter ou une règle de typage pour faire passer la suite au vert.
- ASK   : Toujours demander validation avant d'ajouter une dépendance externe ou de modifier un pipeline CI/CD.
- ALWAYS: Proposer un plan concis (8 étapes max) avant de toucher à plus de 2 fichiers, et garder des lots de moins de 200 lignes.
```

2. Crée les ponts symboliques vers les outils que tu utilises (ou que tes collègues utilisent) pour n'avoir **qu'un seul fichier source à maintenir** :

```bash
ln -sf AGENTS.md CLAUDE.md
ln -sf AGENTS.md GEMINI.md
ln -sf AGENTS.md .windsurfrules
ln -sf AGENTS.md .clinerules
mkdir -p .github && ln -sf ../AGENTS.md .github/copilot-instructions.md
mkdir -p .cursor/rules && printf -- "---\nalwaysApply: true\n---\n@AGENTS.md\n" > .cursor/rules/agents.mdc
```

3. **Exercice de tir réel :** Ouvre une nouvelle session dans ton **agent CLI**, puis une nouvelle discussion dans ton **IDE**, et pose cette question aux deux :

```text
Sans explorer les fichiers du projet, quelles sont les 3 commandes exactes que tu dois exécuter avant de conclure une tâche ici, et qu'est-il interdit de faire pour verdir un test ?
```

4. Commite ce socle proprement : `git add AGENTS.md .aiignore && git commit -m "chore: initialize unified AGENTS.md rules"` (en incluant les ponts retenus par ton équipe).

**Vérification de sortie Étape 02 :**

* \[ \] Mon IDE et mon agent CLI citent tous les deux mes 3 commandes exactes dès l'ouverture d'une session neuve.

## Étape 03 (25 min) – Explore sans risque, règle le Thinking et recadre un Plan

Tu vas apprendre le geste le plus rentable de tout le développement AI-First : **corriger l'architecture d'un plan en 20 secondes avant qu'une seule ligne de code ne soit écrite**.

### Ce que tu fais maintenant au clavier

1. Démarre ton agent et active explicitement le **Mode Plan / Lecture seule** (ex. `Shift+Tab`, `/plan` ou onglet `Plan`/`Architect` dans l'IDE).
2. Passe le modèle en **niveau de Thinking / Effort élevé** (`/effort high` ou modèle de raisonnement approfondi) : c'est au moment du plan qu'il faut investir des neurones.
3. Lance ce **Prompt d'Exploration** en utilisant l'autocomplétion `@` (ou `#file`) sur un vrai fichier d'entrée de ton application :

```text
À partir de @[ton_fichier_entree], trace le cheminement complet de [une fonctionnalité réelle] jusqu'à la base de données ou la réponse finale. Liste les 5 fichiers clés avec numéros de lignes, les tests existants et 2 risques potentiels. Ne modifie aucun fichier.
```

4. Vérifie dans un second onglet terminal que `git status` n'affiche **aucun fichier modifié**.
5. Choisis maintenant une **vraie petite amélioration ou un vrai petit bug** sur ce module (faisable en moins de 100 lignes) et demande le plan :

```text
Propose un plan numéroté en 5 étapes maximum pour [décris ton petit bug ou ajout].
L'étape 1 doit être l'écriture d'un test automatisé qui échoue aujourd'hui.
Indique exactement quels fichiers seront touchés et ce qui reste hors périmètre. Attends mon feu vert.
```

6. **Exercice obligatoire d'arbitrage humain :** Même si le plan semble acceptable, entraîne-toi à le resserrer avant d'autoriser l'écriture :

```text
Ajuste ton plan avant qu'on code :
1. Ne modifie aucune signature publique existante dans [nom d'un fichier ou module].
2. Ajoute dans l'étape 1 un cas de test supplémentaire couvrant une entrée vide ou invalide.
Réaffiche le plan final en 5 points.
```

**Vérification de sortie Étape 03 :**

* \[ \] J'ai obtenu un plan rectifié selon mes contraintes d'architecte, en Thinking élevé, et `git status` est toujours 100 % vierge.

## Étape 04 (30 min) – Code en TDD Live : pratique `Esc`, Checkpoint et le Test du Sabotage

Tu vas maintenant mettre dans tes doigts les réflexes de pilotage en temps réel pendant que l'agent édite les fichiers.

### Ce que tu fais maintenant au clavier

1. **Redescends immédiatement le Thinking en niveau standard/moyen** (`/effort medium` ou modèle standard quotidien) : le plan est tracé, inutile de payer le tarif maximal pour l'édition guidée.
2. Quitte le Mode Plan pour passer en **Mode Édition supervisée**.
3. **Phase Rouge (TDD) :** Envoie uniquement :

```text
Exécute uniquement l'étape 1 du plan approuvé : écris les nouveaux tests automatisés, sans modifier le code métier pour l'instant.
```

4. Lance toi-même le test directement via le préfixe shell de ton harness (ex. `! [ta_commande_Rail_3]`) pour constater de tes propres yeux que **le nouveau test échoue bien**.
5. **Phase Verte + Entraînement aux 3 gestes Live :** Demande à l'agent d'implémenter le code métier (étapes 2 à 4 du plan) et, **pendant ou juste après**, réalise volontairement ces trois manœuvres :
   * **Manœuvre A (Interruption à chaud `Esc` / Stop) :** Affiche les détails d'outils (`Ctrl+O` ou panneau d'actions). Appuie une fois sur **`Esc`** pendant que l'agent travaille et envoie une consigne courte de redirection : *« Garde un style ultra-concis sans commentaires inutiles dans la fonction, puis continue. »*
   * **Manœuvre B (Question d'aparté) :** Pose une question technique annexe avec `/btw [question]` (ou dans un onglet *Ask* séparé) pour vérifier qu'elle n'alourdit pas le fil principal.
   * **Manœuvre C (Rembobinage Checkpoint) :** Déclenche une fois le menu de retour arrière (`Esc Esc` / `/rewind` / *Restore Checkpoint*) pour observer comment restaurer fichiers et conversation, puis laisse l'agent finaliser les 3 rails au vert.
6. **Phase Critique — Le Test du Sabotage (30 secondes, obligatoire) :**
   * Ouvre le fichier métier modifié dans ton IDE.
   * **Sabote volontairement une ligne logique** (remplace `===` par `!==`, `+` par `-`, ou commente un `return`).
   * Relance `! [ta_commande_Rail_3]` :
     * **Le test échoue (ROUGE) :** Parfait, le test vérifie réellement ton code ! Annule ton sabotage (`Ctrl+Z`).
     * **Le test passe quand même (VERT) :** Alerte ! L'agent a écrit un faux test (mock tautologique). Ordonne-lui de réécrire un test qui échoue réellement sur ce comportement.
7. Relis chaque ligne de `git diff` dans ton IDE, fais ton commit Git, puis **purge la session (`/clear` / Nouvelle session)**.

**Vérification de sortie Étape 04 :**

* \[ \] J'ai pratiqué `Esc`, un aparté, un checkpoint et le Test du Sabotage ; mes 3 rails sont verts, mon commit est fait et ma session est purgée.

## Étape 05 (25 min) – Pilote un chantier multi-étapes sans perte mémoire avec `PLAN.md`

Au bout de 30 à 45 minutes dans une même conversation, la fenêtre de contexte s'encrasse (*context rot*) : l'agent ralentit, coûte cher et oublie des règles. Voici comment réaliser une grosse tâche sur plusieurs sessions fraîches.

### Ce que tu fais maintenant au clavier

1. Dans une session neuve en **Mode Plan**, choisis une tâche à 3 sous-parties (ex. ajouter un champ, mettre à jour la validation et exposer la doc/schéma) :

```text
Découpe l'objectif suivant en 3 lots atomiques commitables séparément : [ton objectif].
Crée un fichier PLAN-travail.md à la racine contenant :
- L'objectif et les contraintes d'architecture retenues
- La checklist (- [ ]) des 3 lots avec les fichiers exacts et le test de validation de chaque lot.
N'exécute encore aucun lot.
```

2. Passe en mode édition, fais exécuter **uniquement le Lot 1**, vérifie les 3 rails et demande à l'agent de cocher `- [x] Lot 1` dans `PLAN-travail.md`. Fais un commit Git du code du Lot 1.
3. **Le geste clé :** Tape maintenant **`/clear`** (ou ferme complètement la discussion et ouvres-en une toute neuve !). Ta mémoire de conversation retombe à **0 %**.
4. Dans cette session 100 % vierge, tape simplement :

```text
Lis @PLAN-travail.md et exécute uniquement le prochain lot non coché en respectant AGENTS.md.
```

5. Une fois les 3 lots terminés et commités, supprime le fichier temporaire `rm PLAN-travail.md`.

**Vérification de sortie Étape 05 :**

* \[ \] Une session totalement neuve a repris le chantier au Lot 2 sans aucune explication orale supplémentaire, avec une vitesse maximale et un contexte minimal.

## Étape 06 (30 min) – Branche MCP en lecture seule (Docs, Tickets, Chats/Courriels)

Tu vas connecter ton agent à des sources externes réelles sans exposer un seul secret dans Git et lui faire croiser des informations dispersées avant de coder.

### Ce que tu fais maintenant au clavier

1. Crée (ou complète) `.mcp.json` à la racine avec **2 à 4 serveurs maximum**, tous en **lecture seule** et sans aucun jeton en clair (utilise des variables `${...}` ou la connexion HTTP OAuth 2.1 individuelle de ton outil de tickets / wiki / messagerie) :

```json
{
  "mcpServers": {
    "docs": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest", "--headless"]
    }
  }
}
```

*(Ajoute ici le connecteur HTTP OAuth individuel de ton gestionnaire de tickets — Jira, Linear, GitLab/GitHub Issues — et/ou de ta messagerie/wiki interne en lecture seule.)*

2. Ouvre ton harness, authentifie ton compte utilisateur sur le connecteur (`/mcp` ou panneau MCP de l'IDE), puis **vérifie immédiatement l'impact mémoire** (`/context` ou jauge de statut) : assure-toi que ta marge libre reste supérieure à 70–80 %.
3. **Exercice pratique de récolte de contexte (*Context Harvesting*) :** Crée (ou prends) un ticket court et place un détail contradictoire ou complémentaire dans un commentaire, un fil de discussion ou un courriel lié. En **Mode Plan**, lance :

```text
Récupère via MCP le ticket [ID_TICKET] ainsi que les échanges / notes associés.
Ne code rien : produis (1) la synthèse des règles confirmées, (2) toute contradiction entre le ticket et les échanges, et (3) la documentation à jour de la librairie [nom_lib] si nécessaire.
```

**Vérification de sortie Étape 06 :**

* \[ \] Mon `.mcp.json` ne contient aucun secret en clair, la fenêtre de contexte n'est pas saturée et l'agent a identifié l'écart entre le ticket et la discussion externe avant tout codage.

## Étape 07 (30 min) – Automatise un Hook déterministe et la Revue Croisée d'un 2e Fournisseur

Tu vas poser un rail physique qui s'exécute même si le modèle l'oublie, puis faire relire le code du Fournisseur A par le Fournisseur B à froid.

### Ce que tu fais maintenant au clavier

1. **Configure ton premier Hook déterministe :** Dans les paramètres de hooks de ton harness (événement post-édition `PostToolUse` ou hook local), déclenche automatiquement ta **Commande Rail 2 (formateur rapide)** sur chaque fichier édité, et configure un blocage pré-exécution (`PreToolUse`) refusant toute commande `git push --force` ou `rm -rf`. *Test immédiat :* Fais modifier un fichier mal indenté par l'agent et vérifie qu'il ressort instantanément formaté sans que l'agent ait eu besoin d'y penser.
2. **Crée ton outil de Revue Croisée Froide multi-fournisseurs :** Crée un script exécutable `scripts/ai-cross-review.sh` (et/ou un Skill `.claude/skills/cross-review/SKILL.md` qui l'appelle en tâche de fond) invoquant le **CLI ou l'API de ton Fournisseur B** en mode strictement lecture seule :

```bash
#!/usr/bin/env bash
set -euo pipefail
# Envoie uniquement AGENTS.md + le diff au Fournisseur B (sans l'historique flatteur de A !)
# Adapte la commande ci-dessous au CLI de ton Fournisseur B (ex: codex exec --sandbox read-only, claude -p, gemini, etc.)
echo "Envoi du diff au Fournisseur B en critique froide..."
[COMMANDE_CLI_FOURNISSEUR_B_READONLY] "Tu es un réviseur adversaire indépendant. Lis AGENTS.md et audite git diff main...HEAD sans complaisance. Cherche uniquement : (1) cas limites / états nuls / concurrence, (2) failles de sécurité ou fuites, (3) violations d'AGENTS.md ou contournements de types. Conclus par VERDICT: PASS, CONTESTED ou REJECT avec fichier:ligne."
```

3. **Exercice de tir réel :** Sur ta branche courante, lance ta revue croisée par le Fournisseur B sur les changements des étapes précédentes et traite au moins une observation pertinente.

**Vérification de sortie Étape 07 :**

* \[ \] Mon hook formate automatiquement chaque édition, et le Fournisseur B a audité à froid un diff écrit par le Fournisseur A en rendant un verdict structuré.

## Étape 08 (35 min) – Parallélise en `git worktree` et collabore avec un collègue AI-First

Voici comment doubler ta capacité sans mélanger tes fichiers, et comment travailler à plusieurs développeurs AI-First sur le même dépôt sans vous marcher dessus.

### Ce que tu fais maintenant au clavier

1. **Partie A — Parallélisme propre en solo (15 min) :** Depuis ton dépôt principal propre, crée un second répertoire de travail relié au même historique Git :

```bash
git worktree add ../mon-depot-wt-tests -b test/couverture-cas-limites main
```

Ouvre un second terminal dans `../mon-depot-wt-tests` et lance un agent chargé d'ajouter des tests unitaires sur un **Module Y**, pendant que dans ton répertoire principal tu travailles sur un **Module X** totalement distinct. Une fois la branche du worktree poussée, nettoie avec `git worktree remove ../mon-depot-wt-tests`.

2. **Partie B — Synchronisation avec un collègue AI-First (20 min, en binôme) :** Prenez une petite évolution où le code du Développeur 1 appelle le code du Développeur 2 :
   * **Minute 0 à 10 (*Blast-Radius Locking*) :** En Mode Plan ensemble, définissez uniquement **le contrat d'interface partagé** (types d'entrée/sortie, signature ou schéma OpenAPI, moins de 40 lignes, zéro logique interne) et fusionnez cette micro-PR de contrat immédiatement.
   * **Minute 10 à 20 :** Chacun code son module de son côté avec son propre harness en respectant le contrat figé, passe ses 3 rails + sa revue croisée, et ouvre une micro-PR de moins de 150 lignes.
   * **Capitalisation (*Compound Engineering*) :** Relisez la micro-PR de votre binôme avec la grille sur 100 points. Ajoutez dans l'une des PR **1 ligne concrète dans `AGENTS.md`** corrigeant une maladresse réellement observée chez l'un de vos agents aujourd'hui.

**Vérification de sortie Étape 08 :**

* \[ \] Les deux branches parallèles se fusionnent avec **zéro conflit Git**, chaque PR fait moins de 150–200 lignes et `AGENTS.md` contient une nouvelle règle issue du terrain.

## Étape 09 (45 min) – Branche le pipeline CI/CD gouverné (Tier 0 Sans Humain vs HITL + IaC)

Tu vas maintenant passer de ton poste local à l'automatisation sur la forge Git (GitHub Actions, GitLab CI ou Azure Pipelines) en séparant mathématiquement ce qui peut passer **sans humain dans la boucle** de ce qui exige **une approbation humaine**.

### Ce que tu fais maintenant au clavier

1. Crée un petit script déterministe `scripts/ci/classify-risk.sh` exécuté par ta CI sur chaque Pull Request :
   * Il compte le nombre de lignes modifiées (`git diff --shortstat`) et inspecte la liste des fichiers touchés (`git diff --name-only`).
   * Si le diff fait **plus de 120 lignes**, OU modifie un fichier de dépendances (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `pom.xml`, `*.csproj`), OU touche un dossier sensible (`auth/`, `billing/`, `migrations/`, `infra/`, fichiers de pipeline CI) → il affiche **`tier-1-hitl`**.
   * Sinon → il affiche **`tier-0-automerge`**.
2. Configure ton pipeline CI en **3 jobs chaînés** :
   * **Job 1 (`deterministic-gates`) :** Exécute les 3 rails (Types, Lint, Tests), le scan de secrets (`gitleaks`), l'analyse statique SAST (`semgrep`) et `classify-risk.sh`. *(Si ton dépôt contient du Terraform / IaC, ajoute ici `terraform plan -out=tfplan` suivi d'une règle **OPA / Checkov** bloquant toute suppression de ressource persistante ou ouverture `0.0.0.0/0`.)*
   * **Job 2 (`dual-provider-consensus`) :** Appelle en mode headless lecture seule (avec budget/tours plafonnés) le Fournisseur A et le Fournisseur B sur le diff de la PR et publie leurs rapports en commentaire.
   * **Job 3 (`delivery-router`) :**
     * **Si `tier-0-automerge` ET Job 1 vert ET les deux fournisseurs votent `PASS` :** Fusion automatique + déploiement Canary (avec vérification de santé / rollback automatique).
     * **Dans tous les autres cas (`tier-1-hitl` ou désaccord entre modèles) :** Arrêt sur l'environnement protégé exigeant le clic d'un réviseur humain (`CODEOWNERS`).
3. **Exercice de tir réel avec 2 Pull Requests :**
   * **PR Test A (Voie Sans Humain) :** Ouvre une PR de 25 lignes ajoutant un test unitaire sur un utilitaire non sensible → Vérifie qu'elle est classée `tier-0-automerge` et validée de bout en bout.
   * **PR Test B (Voie Human-in-the-Loop) :** Ouvre une PR de 10 lignes touchant un dossier protégé (`auth/` ou le pipeline CI lui-même) → Vérifie qu'elle est immédiatement classée `tier-1-hitl` et bloquée en attente d'un humain !

**Vérification de sortie Étape 09 :**

* \[ \] J'ai prouvé sur 2 vraies PR que mon pipeline laisse filer les micro-lots sûrs à double consensus tout en bloquant mathématiquement toute modification sensible.

## Étape 10 (30 min) – Crée ton mini Eval Harness (5 cas) et livre en Production

Dernière marche pour boucler un système professionnel : pouvoir mesurer objectivement si un nouveau modèle ou une modification d'`AGENTS.md` améliore ou dégrade le travail sur **ton** code, puis livrer ton premier ticket morcelé en production.

### Ce que tu fais maintenant au clavier

1. **Crée ton dossier `evals/` (Golden Dataset minimal de 5 tâches) :** Reprends dans ton historique `git log` **5 vrais petits bugs ou micro-tâches** résolus ces derniers mois. Pour chacun, consigne dans un petit fichier JSON/YAML :
   * Le hash du commit juste *avant* la correction,
   * L'énoncé court du problème (sans donner la solution),
   * La commande exacte de test (Rail 3) qui prouve que le bug est résolu. *Tu disposes désormais d'un banc d'essai interne : chaque trimestre, lance le nouveau modèle candidat en headless sur ces 5 commits et compare le score (ex. 5/5 en 0,60 \$) avant de changer le modèle de l'équipe !*
2. **Scelle l'architecture de ton équipe :** Renseigne et commite le fichier `docs/ai-first-blueprint.md` (modèles principal/secours/rapide, URL de passerelle, pack MCP, seuils Tier 0 vs HITL).
3. **Livre ton premier vrai ticket de production en mode AI-First morcelé :**
   * Prends un vrai ticket de ton sprint actuel.
   * S'il dépasse 150–200 lignes estimées, découpe-le d'abord en **2 ou 3 micro-tickets séquentiels** (Lot 1 : domaine + tests ; Lot 2 : endpoint sous Feature Flag ; Lot 3 : activation).
   * Passe chaque micro-lot à travers ta nouvelle chaîne complète (Mode Plan → TDD + Sabotage → Hook formatage → Revue croisée Fournisseur B → Pipeline CI gouverné → Déploiement Canary/Production).

**Vérification de sortie finale Étape 10 :**

* \[ \] Mon mini Eval Harness de 5 tâches tourne, `docs/ai-first-blueprint.md` est versionné et j'ai livré ma première fonctionnalité réelle en production avec le setup AI-First complet !