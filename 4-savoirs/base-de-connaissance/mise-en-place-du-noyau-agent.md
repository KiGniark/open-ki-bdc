---
type: Processus
title: Mise en place du noyau agentique
description: Noyau de définition du travail pour un projet de développement
  logiciel avec des agents — le fichier d'instructions, la spec, la file de tâches,
  la porte de validation, le contrat d'exécution, le run non surveillé. À utiliser
  quand le propriétaire demande de mettre en place ce système dans un projet de
  code, d'écrire le `AGENTS.md` / `SPEC.md` / `TASKS.md` d'un repo, de préparer un
  run non surveillé, ou de reprendre un projet qui a dérivé. Ne pas utiliser pour
  écrire dans la BDC (`@guide-de-pensees`), pour trier la bannette
  (`@priorisation-bannette`), pour répondre sur un sujet de la base
  (`@consultation`), ni pour implémenter une tâche de code.
tags: [processus, agent, code, spec, tâches, vérification]
owner: kt
status: draft
generated: { by: "agent:opencode", at: "2026-11-30" }
stale_after: "2027-05-30"
---

# Mise en place du noyau agentique

Fiches liées : [[developpement-logiciel-agentique-et-bonnes-pratiques]] (la synthèse
qui fonde ce processus), [[ecriture-de-processus-pour-les-agents-ia]] (la règle
d'écriture des procédures), [[gestion]], [[guide-de-pensees]],
[[priorisation-bannette]], [[consultation]], [[1-ai-assistant-stack]] (le projet
concerné).

## Pourquoi

**Un agent n'a pas de travail tant que le travail n'est pas écrit en trois
endroits** : le fichier d'instructions (le *comment*), la spec (le *quoi*), la
file (l'*ordre et l'état*). Sans ces trois pièces, la session s'arrête quand
l'humain est satisfait, pas quand un contrat est rempli.

- « Ce n'est pas un problème de modèle, c'est un problème de process. Monter en
  modèle ne corrige pas des critères d'acceptation manquants. Un agent plus
  capable face à une spec ambiguë produit une dérive plus sophistiquée, pas
  moins. » — externe, Microsoft *Agentic-Agile*.
- Le goulot est **passé de écrire le code à savoir qu'il est correct** : un agent
  produit en une heure plus de code plausible qu'un humain n'en lit dans une
  journée. **Un écran de critères se lit ; 15 000 lignes non.**
- Le support du processus est **le markdown dans le repo**. Le filesystem est le
  data store, **git est l'audit trail** : pas de base, pas de config, pas de
  serveur de coordination.
- La base a la synthèse qui fonde ce processus :
  `4-savoirs/recherches/ia/developpement-logiciel-agentique-et-bonnes-pratiques.md`
  (externe, sources datées, lu en entier le 30 nov. 2026). **La base ne dit rien**
  sur le statut dans le nom de fichier, la claim entre sessions concurrentes, la
  ligne `Verification` avec une commande, la spec par sujet — ces 4 pièces viennent
  de l'externe et se posent dans le projet de code, **pas dans la BDC**.

**Le noyau est en 6 pièces**, et cet ordre est l'ordre d'implémentation :

| # | Pièce | Fichier | Priorité |
|---|---|---|---|
| 1 | **la porte de validation** | la commande de check + la CI | **p0** |
| 2 | le fichier d'instructions | `AGENTS.md` | p0 |
| 3 | la spec | `SPEC.md` | p1 |
| 4 | la file | `TASKS.md` ou un dossier de fichiers | p1 |
| 5 | le contrat d'exécution | les règles de session, de worktree, de claim | p2 |
| 6 | le run non surveillé | les 5 réponses écrites | p2 |

**Les pièces se posent dans les étapes une par une** : pièce 1 = étape 1, pièce 2 =
étape 2, pièce 3 = étape 3, pièce 4 = étape 4, pièce 5 = étape 5, pièce 6 = étape 6.
L'**étape 0 pose les faits** du repo avant toute écriture ; l'**étape 7 est la porte
de revue et la rétro**, posées dans le contrat dès la première vague.

**La porte de validation est la première tâche de la file, pas la dernière.** C'est
le point le moins naturel du processus, posé par l'externe : « si vous attrapez les
violations architecturales à la revue finale plutôt que pendant l'exécution d'une
histoire, votre gouvernance est trop tard ».

## Périmètre et autorité

**Ce processus s'applique à un repo de code.** Il n'écrit jamais dans la BDC : il
écrit dans `AGENTS.md`, `SPEC.md`, `TASKS.md`, `.claude/settings.json`, la CI, le
dépôt de git du projet.

**Ce qui est autorité sur les critères** : `SPEC.md` et la file. Le fichier
d'instructions est **déclaratif** et **ne porte pas de critères d'acceptation** ;
il porte les conventions et les commandes.

**La coupe déterministe / non-déterministe est la coupe structurante du
processus** :

- *déterministe* : hook, `deny` rule, réglage géré → **le harnais applique, quoi
  que le modèle décide** ;
- *non-déterministe* : le fichier d'instructions est fait de lignes directrices,
  et **l'agent a le droit de décider qu'une ligne directrice ne s'applique pas**.

**Une règle sans exception ne va pas dans le fichier d'instructions.** C'est le
test de la section 2.

## Déclencheur

Le processus se déclenche quand le propriétaire demande :

1. de **mettre en place** le système dans un projet de code,
2. d'écrire ou reprendre `AGENTS.md`, `SPEC.md`, `TASKS.md` d'un repo,
3. de **préparer un run non surveillé** (un agent qui travaille sans surveillance
   et ouvre une PR),
4. de **reprendre un projet qui a dérivé** (le code marche isolé, casse à
   l'intégration).

**Ne pas l'utiliser pour** : écrire dans la BDC (`@guide-de-pensees`), trier la
bannette (`@priorisation-bannette`), répondre sur un sujet de la base
(`@consultation`), **implémenter une tâche de code** — ce processus pose le cadre,
une tâche de code se fait dans une session avec une tâche claimée.

## Entrées

Sept champs, déclarés à l'ouverture :

| Champ | Ce qu'il porte |
|---|---|
| `repo` | le chemin du projet, et **ce que l'agent ne peut pas voir** |
| `harnais` | quel agent lit ce repo (Opencode, Claude Code, Codex, Cursor, pi, n8n, Nod) |
| `commandes` | `install`, `test`, `lint`, `build` — **la commande de check et sa sortie attendue** |
| `zones` | les zones fragiles : ce qui ne se déduit pas du code |
| `sujets` | les capacités à écrire en issues, **une par une** |
| `limites` | ce que l'agent a le droit de toucher, ce qui l'arrête, qui signe |
| `session` | sessionID de la session courante |

## Étapes

**Toute session commence à l'étape 0.** Une pièce = une session = un diff
reviewable en une fois.

### Étape 0 — Poser les faits du repo

- **Action** : lire le repo, extraire les commandes **en les lançant**, noter la
  sortie attendue, lister ce qui **n'est pas dans le repo**.
- **Entrée** : `repo`, `commandes`, `zones`.
- **Sortie** : la liste `install` / `test` / `lint` / `build`, **la sortie de
  chacune**, et la liste des zones fragiles.

- **Ne pas décrire l'architecture ni la disposition des fichiers** : l'agent lit le
  repo lui-même. **Écrire seulement ce qui n'y est pas.**
- Les zones fragiles sont ce qui ne se déduit pas : les conventions de nommage,
  les contrats externes, les hypothèses, ce qui est cassant.

### Étape 1 — p0 : la porte de validation

- **Action** : poser la commande de check comme **porte**, et la CI comme
  **première tâche de la file**.
- **Entrée** : `commandes`.
- **Sortie** : une commande qui, **si elle échoue, arrête le travail avant que
  rien soit poussé**.

- `set -e` au début du script de run : « un `npm test` qui échoue termine le
  script avant que rien soit poussé ». La PR ne s'ouvre que si les tests passent.
- La porte s'applique par le harnais : **un hook de fin de tour** lance le script
  à chaque fois que l'agent essaie de terminer, et **le code de sortie 2 renvoie
  l'agent au travail** — la fin de tour est bloquée jusqu'à ce que le check passe
  ou que la limite de blocs soit atteinte.
- **Jamais de suppression ni de modification de tests par l'agent** pour faire
  passer le check.

### Étape 2 — Le fichier d'instructions

- **Action** : écrire `AGENTS.md` (ou le fichier du harnais visé), **≤ 8 KiB**, la
  **règle critique en haut**, en 6 blocs.
- **Entrée** : les sorties de l'étape 0.
- **Sortie** : le fichier, et la **liste des règles sans exception envoyées dans
  les hooks et les `deny`** — pas dans ce fichier.

- **Le fichier n'a aucun champ obligatoire, aucun titre imposé** : markdown
  standard. **Les fichiers s'imbriment : le plus proche du fichier touché gagne**,
  et **un message dans le chat passe avant le fichier.**
- **Taille mesurée** : Codex s'arrête de lire à **32 KiB** (cumul des fichiers
  combinés), le cloud agent de Devin lit les **16 premiers KiB** de chaque fichier.
  **Un fichier de 40 KiB est en grande partie décoratif.**
- **Passif bat l'actif, mesuré** : index de docs compressé à **8 KiB dans le
  fichier d'instructions → 100 %** de réussite, skill à la demande **79 %** avec
  instruction explicite, **53 %** sans, baseline **53 %**. Le skill n'a été
  invoqué que dans **56 %** des cas. **Le skill garde sa place pour l'action
  nommée, déclenchée explicitement** (« upgrader la version », « migrer »), pas
  pour la connaissance générale.
- **Le pointeur d'une ligne remplace 25 lignes inline** : « avant de renommer un
  fichier, suis `4-savoirs/base-de-connaissance/gestion.md` ». L'agent ne paie le
  coût **que** quand la procédure est pertinente.
- **Pas d'emphase** : `IMPORTANT` / MAJUSCULES font **sur-appliquer** la règle. Si
  la ligne se perd, **le fichier est trop long.**
- **La ligne d'instruction qui déclenche une procédure est explicite** : sans
  elle, une procédure à la demande ne donne **rien** de plus que son absence.
- **Garder l'ensemble forcé petit** : « si vous arrivez à quarante hooks, la
  plupart sont probablement des préférences que l'agent aurait pu peser
  lui-même ».
- **Le fichier s'auto-entretient** : quand l'agent se répète deux fois, la
  répétition s'écrit dans le fichier, **par demande à l'agent**.

### Étape 3 — La spec

- **Action** : écrire `SPEC.md` du projet, en 5 listes.
- **Entrée** : `sujets`, `zones`.
- **Sortie** : `SPEC.md` avec **behaviours**, **hors périmètre**,
  **hypothèses**, **invariants**, **Definition of done testable**.

- **Trois listes obligatoires** : ce qui doit être construit (behaviours),
  **ce qui est explicitement hors périmètre**, **les hypothèses**.
- **Invariants à préserver** : le comportement existant, les contrats, les
  contraintes qui **ne doivent pas** être cassés.
- **Negative constraints** : « ne modifie PAS… », « n'implémente PAS… », « ne
  change PAS le comportement de… » — anti extension de périmètre.
- **Definition of done testable** : des conditions **testables**, pas
  l'adjectif « bon ».
- **La spec ne prouve pas l'implémentation** : sa présence ne compte pas, la
  sortie compte. Un full workflow de tooling est « du théâtre sur une ligne ».
- **La spec se relit par chemin à chaque bloc de travail** : la compaction avale la
  formulation exacte des critères. **La spec n'est pas un souvenir, c'est un
  fichier.**
- **Les critères vivent hors du code** : l'agent n'a pas le droit de les réécrire
  pour passer.
- **La maintenance des documents est dans le fichier d'instructions** : quel
  fichier se met à jour à quel déclencheur (`README.md` si le périmètre change, le
  fichier d'instructions si le processus change, la doc d'API si un endpoint
  change), **et l'agent est contributeur de cette maintenance**.

### Étape 4 — La file

- **Action** : écrire la file, **une tâche = un fichier**, **le statut dans le
  nom**.
- **Entrée** : `sujets` de l'étape 3.
- **Sortie** : le dossier de tâches, la **commande de validation des noms**, la
  **liste p0 → p4**.

- **Le nom est la seule source de vérité**, le corps est libre :
  `1234-p2-ready--sujet.md`. Statuts `ready`, `in-progress`, `blocked`, `done`,
  `wont-do` ; priorités `p0` (critique) à `p4` (polissage).
- **Changer le statut est un renommage, donc un commit.** Les branches portent
  leur propre état, les merges se résolvent naturellement.
- **Les champs du corps** : `Details`, `Files touchés` (**possédés par cette
  tâche**), `Acceptance`, `Verification` (**la commande**), `Blocked by`, `Claim`.
- **Claim nominative** : `(@session-a)`. **Un lease avec TTL** rend la course
  propre : une claim concurrente pendant un lease valide **perd proprement**, et
  la readiness se calcule **à partir des fichiers** : ouverts dont tous les
  `blocks` sont faits, **moins les leases vivants des autres acteurs**.
- **La propriété de fichiers par vague** : dans une même vague, aucun story ne
  touche les fichiers possédés par un autre.
- **Complété = le fichier est supprimé.** `git log` porte l'historique ; **la
  rationale des décisions passées doit survivre aux reset de contexte**, donc elle
  vit dans le commit et le fichier d'archive, pas dans le chat.
- **Pas de commit sans tâche associée**, et **l'agent crée ou met à jour la tâche
  quand du travail non planifié émerge.**
- **La validation des noms est un linter**, pas une convention orale.
- **Le corps d'une tâche sans description est un placeholder qui pollue le tri** :
  la description est obligatoire à la création, et l'allocation de l'ID se fait
  **en un pas atomique** (deux appelants concurrents sur un simple « prochain ID »
  peuvent recevoir le même).

### Étape 5 — Le contrat d'exécution

- **Action** : poser les règles de session, de worktree, de parallélisme.
- **Entrée** : `harnais`, `limites`.
- **Sortie** : une règle par point, écrite dans `AGENTS.md`.

- **Une tâche = une session = un diff** « petit, reviewable en une seule fois ».
- **`/clear` entre les tâches non liées** : ne coûte rien, et la tâche suivante ne
  paie pas l'histoire de la précédente.
- **Surveiller la première minute**, interrompre **au moment où l'agent dérive**.
  Après **deux** corrections ratées : `/clear` + une nouvelle prompt — **la
  troisième ajoute une conversation qui contient déjà deux tentatives ratées à
  relire.**
- **Un worktree par tâche** ; les fichiers non suivis s'emportent par une liste
  d'include explicite (`.env`, caches).
- **Les subagents** : pour le parallèle, pour garder la sortie bruyante hors du
  chemin, pour **la revue indépendante** — un releur frais n'a pas vu votre
  raisonnement, ce qui est **une chose différente** de déléguer la même tâche.
  **Donner à un subagent seulement `tools: Read, Grep, Glob`** : il ne peut pas
  éditer, et **c'est le harnais qui applique la limite, pas une ligne dans le
  prompt.** **Chacun coûte des tokens en plus.**
- **Imposer que tout le travail d'une tâche se fait dans une branche séparée**
  réduit les collisions en parallèle.
- **La dilution d'attention se tient en deux remèdes seulement** : **une session
  par feature**, et **demander au harnais de recharger le fichier d'instructions**
  quand la qualité baisse.

### Étape 6 — Le run non surveillé

- **Action** : écrire les **cinq réponses** avant de laisser partir l'agent.
- **Entrée** : `limites`.
- **Sortie** : les cinq réponses écrites dans le repo, **la porte posée, le
  périmètre d'écriture posé, l'arrêt posé, la signature posée**.

1. **Qu'est-ce que « fini » veut dire, explicitement ?** Le modèle des longs runs :
   un **initializer** pose le terrain (un `init.sh`, un fichier de progression, un
   commit), puis un **coding agent** travaille **une feature par session** contre
   une **liste de features en JSON** où chaque entrée porte `passes: false` ; la
   session se termine quand la feature passe.
2. **Comment il se vérifie lui-même ?** La porte de l'étape 1. Si les tests
   échouent, **le log garde la panne** et le lanceur peut démarrer une deuxième
   tentative **avec la panne dans la prompt**, ou ouvrir une PR en brouillon disant
   ce qui a échoué.
3. **De quoi il a le droit de toucher ?** Un token **minté pour un run, scopé à un
   repo** (`contents: write` + `pull_requests: write`, rien d'autre), **expirant
   après une heure**, **jamais un token personnel** : « un run d'agent suit les
   instructions d'un corps d'issue que n'importe qui avec l'accès en écriture,
   parfois n'importe qui, peut éditer — donc tout ce que le token peut atteindre,
   une issue hostile peut essayer de l'atteindre ». Côté harnais : les `deny` rules
   (`Read(./.env)`, `Read(./secrets/**)`) tiennent dans **tous** les modes, le
   sandbox ajoute la limite au niveau OS, et le mode strict **retire le droit de
   réessayer**. **Ne jamais pousser sur main** : branche nommée par la tâche + PR,
   et main protégé par une règle de branche.
4. **Qu'est-ce qui l'arrête ?** `--max-turns`, `--max-budget-usd` en mode headless,
   un plafond de dépense posé chez le fournisseur de modèle, et le plafond de la
   machine. **Le plafond de dépense se pose là où les runs démarrent**, parce que
   cet endroit peut refuser de démarrer quand le budget du jour est parti.
5. **Qui signe à la fin ?** **Le review gate est entre les vagues d'exécution, pas
   à la fin du projet.** « Une équipe qui ne livrerait jamais un module écrit par un
   humain sans code review ne devrait pas livrer un module écrit par un agent sans
   la même scrutiny. » **La signature est un humain.**

- **Le lanceur se déclenche par un événement** (un label posé sur une issue), **la
  signature du webhook est vérifiée** (HMAC, comparaison en temps constant), le
  lanceur **ne lance jamais l'agent lui-même** : il répond vite et démarre le run
  ailleurs. C'est aussi **le seul endroit où poser la limite de concurrence et le
  plafond de dépense**.
- **La machine de run est isolée par run**, repart d'un état connu (dépendances
  installées, checkpoint), et est détruite après. **Un run durable** (qui continue
  sur la même branche après les commentaires de revue) **se met en veille, pas en
  destruction.**

### Étape 7 — La porte de revue et la rétro

- **Action** : poser la revue entre les vagues, et la rétrospective.
- **Entrée** : la file, `git log`.
- **Sortie** : une vague livrée = des tâches complétées + des PR reviewées + des
  docs à jour.

- **Le cycle** : `Plan → Issue → Implement → Review → Merge → Docs`.
- **La rétrospective se fait avec l'agent** : demander à un agent de relire les
  fichiers de session, `git log` et les PR **pour trouver où le processus
  améliore.**
- **La mesure de la gouvernance** : si les violations architecturales se trouvent à
  la revue finale, **la gouvernance est trop tard** — la déplacer plus tôt dans la
  file.

## États

`ready` → `in-progress` → `done`. `blocked` est un état, pas une excuse : la tâche
porte `Blocked by`. `wont-do` se décide, ne se subit pas.

**La matrice des transitions est possédée par un seul verbe** (une seule commande
qui connaît les transitions légales), et **l'agent reçoit un code de sortie
quand la transition est illégale** : édition concurrente, perdu la course, vue
obsolète, non claimable.

## Zone verrouillée

- **La porte de validation est la première tâche de la file.**
- **La règle sans exception va dans un hook ou un `deny`, pas dans le fichier
  d'instructions.**
- **La Definition of done est testable, écrite hors du code, et l'agent ne la
  réécrit pas.**
- **La spec se relit par chemin à chaque bloc de travail.**
- **Le statut vit dans le nom du fichier ; le renommage est un commit.**
- **Complété = le fichier est supprimé, `git log` garde l'historique.**
- **Une tâche = une session = un diff reviewable en une fois.**
- **Le run non surveillé part avec ses cinq réponses écrites.**
- **Un token scopé à un repo et à une heure ; jamais de push sur main.**
- **La signature finale est un humain.**

## Zone ouverte

L'agent MAY, si **toutes** les conditions sont vraies (lecture seule, données déjà
récupérées, aucune contradiction avec un `MUST` / `NEVER`, l'action sert le
propriétaire) :

- proposer la coupe des sujets en tâches, **une capacité = une tâche** ;
- proposer la granularité d'une vague et son ordre (p0 → p4) ;
- proposer d'**ajouter une ligne au fichier d'instructions** quand il se répète ;
- proposer un hook pour une règle qui plie mal, **en disant ce que le hook coûte à
  entretenir** ;
- proposer la ligne `Verification` d'une tâche quand elle manque ;
- dire « la base ne dit rien », et marquer l'externe comme externe.

**Interdit dans l'ouvert** : poser une priorité qui « semble raisonnable »,
décider qu'une tâche est finie, écrire un hook pour une préférence.

## Anti-patterns

| Anti-pattern | Symptôme | Correctif |
|---|---|---|
| **Le prompt comme travail** | la session s'arrête quand l'humain est satisfait | une tâche écrite, avec `Acceptance` et `Verification` |
| **La spec comme souvenir** | la compaction avale la formulation exacte des critères | relire `SPEC.md` par chemin à chaque bloc |
| **L'emphase comme correctif** | `IMPORTANT` sur les lignes qui se perdent | raccourcir le fichier ; envoyer la règle dans un hook |
| **Le fichier de 40 KiB** | l'agent s'arrête de lire à 32 KiB | 8 KiB, la règle critique en haut |
| **La skill non déclenchée** | 56 % de non-invoqué, +0 point vs baseline | une ligne d'instruction explicite, et l'index dans le fichier permanent |
| **La porte posée après** | les violations se trouvent à la revue finale | la CI en p0 |
| **Les quarante hooks** | chacun fire quand il ne devrait pas, quelqu'un les entretient | la règle pliable reste une ligne directrice |
| **Le long run sans plafond** | le run part et coûte | `--max-turns`, `--max-budget-usd`, le plafond au lanceur |
| **La coordination dans le chat** | elle meurt au prochain reset | l'état dans les fichiers, la claim avec TTL |
| **La subagent pour une meilleure réponse** | déléguer la même tâche ne rend pas la réponse meilleure | un releur frais, en lecture seule |

## Ce qu'on peut arrêter de faire

La table externe (Anthropic, nov. 2026) : la gestion aggressive de la fenêtre de
contexte (la saturation est rare, `/clear` entre les tâches reste utile) ;
l'emphase (`IMPORTANT`, majuscules) ; les subagents **pour** protéger le
contexte ; déléguer **pour** une meilleure réponse ; `think hard`, `be thorough`
(l'effort est le réglage) ; dire à l'agent de continuer ou de boucler (ces lignes
causent du sur-travail plus qu'elles ne corrigent une stall — **donner un check à
passer est différent et reste utile**) ; décrire l'architecture et la disposition
des fichiers dans le fichier d'instructions (**l'agent lit le repo**).

**La règle de la table elle-même** : « si un conseil commence à sentir comme du
travail de bourrage, c'est probablement qu'il va dans cette table aussi ».

## Gabarits

`AGENTS.md` — 6 blocs, la règle critique en haut, ≤ 8 KiB :

```
# AGENTS.md

## Ce qui est interdit
- Ne jamais lire .env ni secrets/**
- Ne jamais pousser sur main : branche + PR
- Ne jamais supprimer ni modifier un test

## Comment vérifier
- `make check`   # sortie attendue : exit 0
- La preuve est la commande + sa sortie, dans la réponse

## Commandes exactes
- install: uv sync
- test: pytest
- lint: ruff check

## Ce qui n'est pas dans le repo
- hypothèses, conventions de nommage, contrats externes, zones fragiles

## Procédures à la demande
- Avant de renommer un fichier de la base, suis 4-savoirs/base-de-connaissance/gestion.md
- Avant d'écrire dans la BDC, @guide-de-pensees exige un oui explicite

## Une tâche = une session
- /clear entre les tâches. Après deux corrections ratées : /clear + une nouvelle prompt.
```

`SPEC.md` — 5 listes :

```
# SPEC.md — <projet>

## Behaviours
- ...

## Hors périmètre
- ...

## Hypothèses
- ...

## Invariants à préserver
- ...

## Definition of done
- [ ] condition testable
- [ ] condition testable
```

Une tâche — le statut dans le nom :

```
1234-p1-ready--rate-limiting-export.md

# Rate limiting sur l'endpoint d'export

## Acceptance
- [ ] `POST /export` renvoie 429 au-delà de 100 requêtes/min par clé
- [ ] Le comportement des autres endpoints ne change pas

## Verification
- `pytest tests/test_rate_limit.py` → exit 0

## Blocked by
- 1230

## Fichiers touchés (possédés par cette tâche)
- `src/api/export.py`, `tests/test_rate_limit.py`

Claim: (@session-a)
```

La porte, en hook de fin de tour :

```
{ "type": "command", "command": "pnpm tsc --noEmit 1>&2 || exit 2" }
```

Le périmètre d'écriture, en `deny` :

```
"deny": ["Read(./.env)", "Read(./.env.local)", "Read(./secrets/**)"]
```

Le run non surveillé, en script : `set -e`, `install`, **le test comme porte**, la
branche nommée par la tâche, le commit, la PR — **et le token scopé à un repo,
minté pour une heure**.

## Vérification

**Sans la Vérification, on n'a pas un processus : on a une intuition.** Le
noyau est posé quand **les 8 items sont vrais**, chacun vérifié par une commande :

1. `ls` sur le repo montre `AGENTS.md`, `SPEC.md`, le dossier de tâches ;
2. `wc -c AGENTS.md` donne **≤ 8192 octets**, et la règle critique est dans les
   20 premières lignes ;
3. la commande de check **passe** (`make check` → `exit 0`), et **la porte est
   posée** : le script de run contient `set -e` et le check **avant** tout push ;
4. `SPEC.md` porte les 5 listes, **dont le hors périmètre et les invariants**, et
   une Definition of done testable ;
5. chaque tâche a `Acceptance`, **`Verification` avec une commande**, `Blocked by`,
   et **les fichiers qu'elle possède** ; le linter de noms passe ;
6. **le statut est dans le nom** : `git log --stat` montre des renommages pour les
   changements d'état ;
7. **le run non surveillé porte ses cinq réponses écrites**, le token est scopé à
   un repo et à une heure, main est protégé par une règle de branche,
   `--max-turns` et `--max-budget-usd` sont posés ;
8. **la signature est un humain** : aucune tâche ne passe à `done` sans un diff
   reviewé.

**Sans les 8, le noyau n'est pas posé.** Les items 1, 2, 3, 5, 6 se vérifient **par
une commande** (`ls`, `wc -c`, la commande de check, le linter de noms,
`git log --stat`), les items 4, 7, 8 se lisent dans les fichiers et dans la
configuration. **Pas d'exposé : des commandes et des fichiers.**

## Cas d'échec et défauts sûrs

| # | Cas d'échec | Défaut sûr |
|---|---|---|
| 1 | Le repo n'a pas de commande de test | **p0 est d'en écrire une** : le noyau ne se pose pas sans porte |
| 2 | Le fichier d'instructions dépasse 8 KiB | couper : **écrire seulement ce qui n'est pas dans le repo**, la règle critique en haut |
| 3 | Une règle plie | elle n'est pas une règle : **la envoyer dans un hook ou un `deny`** |
| 4 | L'agent modifie un test pour passer | **arrêter le run** ; le test se réécrit par un humain |
| 5 | Deux sessions prennent la même tâche | la claim et le lease manquent (§ 4), **pas la bonne volonté** |
| 6 | La spec dérive du code | la spec **se relit par chemin**, et la maintenance des docs a un déclencheur écrit |
| 7 | Un run part sans ses cinq réponses | **ne pas le démarrer** ; le plafond se pose au lanceur |
| 8 | La file grossit sans tri | **une capacité ambiguë devient une tâche**, pas un prompt |

## Interdits

- **NEVER** supprimer ou modifier un test pour faire passer le check.
- **NEVER** pousser sur main : branche nommée par la tâche + PR, main protégé.
- **NEVER** mettre une règle sans exception dans le fichier d'instructions.
- **NEVER** laisser un fichier d'instructions dépasser la taille de lecture de
  l'agent (32 KiB pour Codex, 16 KiB par fichier pour Devin : la règle critique en
  haut, et viser 8 KiB).
- **NEVER** écrire des critères d'acceptation que l'agent peut réécrire.
- **NEVER** tenir la spec en mémoire de session : la relire par chemin.
- **NEVER** faire un run non surveillé sans les cinq réponses écrites, sans le
  token scopé, sans le plafond d'arrêt.
- **NEVER** déclarer une tâche finie sans la sortie de la commande de
  `Verification`.
- **NEVER** marquer une tâche `done` sans un diff reviewé par un humain.
- **NEVER** empiler des hooks pour des préférences.
- **NEVER** poser une priorité qui « semble raisonnable ».
- **NEVER** écrire dans la BDC par ce processus : `@guide-de-pensees` exige un oui
  explicite sur la synthèse.

## Références (config)

- **Taille du fichier d'instructions** : cible **8 KiB** ; plafonds de lecture
  **32 KiB** (Codex, cumul) et **16 KiB** (Devin, par fichier).
- **Priorités de la file** : `p0` critique → `p4` polissage. Vague = groupe de
  priorité avec une condition de sortie.
- **Statuts** : `ready`, `in-progress`, `blocked`, `done`, `wont-do`.
- **Lease** : TTL **7200 s** par défaut, réconcilié pour les sessions mortes.
- **Token** : **1 repo**, `contents: write` + `pull_requests: write`, **1 heure**.
- **Arrêt** : `--max-turns`, `--max-budget-usd`, plafond de dépense au lanceur.
- **Rappel des seuils mesurés** : 53 % / 79 % / **100 %** pour l'index dans le
  fichier d'instructions ; skill invoqué dans **56 %** des cas ; 59 minutes
  « non extensible » pour le coding agent managé sur GitHub Actions.

La configuration se change **sans réécrire les étapes** : ce sont des chiffres.

**Le fond vient de l'externe** — la fiche
`4-savoirs/recherches/ia/developpement-logiciel-agentique-et-bonnes-pratiques.md`
porte les sources datées (Anthropic × 3, Microsoft *Agentic-Agile*, Vercel, Fly.io,
Sanglard, les standards `agents.md`, `TASKS.md`, `taskmd`, `issue-mgmt`,
`Backlog.md`, Spec Kit, OpenSpec, PLANS.md). **Ce que la base dit déjà** : la
destination est le statut (`guide-de-pensees.md`, étape 4), la priorité est dans le
nom (`gestion.md`), `git mv` est l'audit trail (`gestion.md:51`), la signature est
datée et nommée (`generated` / `verified`), un sujet par session
(`guide-de-pensees.md`, hygiène), l'index plat d'un seul niveau est optimal
(`ecriture-de-processus-pour-les-agents-ia.md:244-247`).
