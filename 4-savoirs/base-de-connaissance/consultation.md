---
type: Processus
title: Consultation de la BDC
description: Consultation de la BDC comme source d'information principale. À utiliser
  quand une question porte sur un sujet de la base — la vie, un projet, une intention,
  un savoir, une pratique, un coaching, un concept, un historique, un choix, l'état
  d'un système — et que l'agent va répondre. Ne pas utiliser pour trier la bannette
  (`@priorisation-bannette`), pour clarifier ou clore un sujet (`@guide-de-pensees`), pour du
  code hors de la base, ni pour lire un fichier que l'utilisateur écrit sous ses yeux.
tags: [processus, bdc, consultation]
owner: kt
status: stable
generated: { by: "human:kt", at: "2026-11-29" }
verified: { by: "human:kt", at: "2026-11-30" }
stale_after: "2027-05-30"
---

# Consultation de la BDC

## Pourquoi

**La base est la source d'information principale.** L'agent a des connaissances
générales et un accès au web. Sans cette règle, il répond de sa tête : il récite
une page obsolète avec la même assurance qu'une page à jour, il garde la meilleure
matchante entre deux pages qui se contredisent et ignore l'autre silencieusement.

- **La base avant, toujours.** Ouvrir le fichier est l'acte qui autorise la réponse.
- **Une page lue sur le web ne devient pas une règle** parce qu'elle a persisté
  dans un fichier. Le web est un **complément marqué externe**, pas une autorité.
- **Le support est pré-conclusif** : l'agent produit des analyses intermédiaires,
  des comparaisons, des écarts. Il ne produit pas une réponse finale qu'il
  recommande et défend.
- **L'agent dit « la base ne dit rien là-dessus ».** C'est une exigence de la
  méthode, pas une option.

Le fichier est **la source du protocole**. Le skill
`.opencode/skills/consultation/SKILL.md` est un pointeur qui charge ce fichier
et n'apporte que l'invocation.

## Périmètre et autorité

**La base** : `1-projets`, `2-intentions`, `3-concepts`, `4-savoirs`,
`5-accomplissements`. Le chiffre du dossier racine **est une priorité** héritée
sur tout son contenu (`4-savoirs/base-de-connaissance/gestion.md`).

**`0-bannette` n'est pas la base** : ce sont des sujets en suspens. La bannette se
lit pour savoir **ce qui est en cours de priorisation** et ce qui **manque** ; elle a une
autorité basse. Une affirmation de la bannette se cite comme *en suspens*.

**Les règles de la base** : `AGENTS.md` et
`4-savoirs/base-de-connaissance/gestion.md`. Les processus sont
`4-savoirs/base-de-connaissance/guide-de-pensees.md` (sujets),
`4-savoirs/base-de-connaissance/priorisation-bannette.md` (priorités) et
`4-savoirs/base-de-connaissance/fin-de-session.md` (clôture de session et trace).

**Le point d'entrée d'un dossier est sa fiche** `nom-du-dossier/nom-du-dossier.md`
(`4-savoirs/base-de-connaissance/gestion.md`, § Fiche de contexte). L'ordre de lecture
au début d'une session est : `AGENTS.md` → la fiche du dossier concerné →
`memory.md`. **`memory.md` est la trace des sessions : son contenu n'est jamais
l'autorité.** Ce qui est vrai se lit dans la fiche et dans `AGENTS.md`.

**Statuts à lire, pas à déduire** : un texte n'a pas d'autorité parce qu'il est
écrit dans la base. Le plus récent **n'est pas le plus autoritaire** : une note
spéculative d'aujourd'hui n'écrase pas une décision posée il y a six mois. La
supersession n'est pas écrite dans la BDC, donc **la contradiction se signale,
jamais ne se tranche** par l'agent.

**La file d'autorité est posée le 30 nov. 2026** : **humain > recherche > date de
modification**, pondérée à la marche de recherche (`1-projets` > `2-intentions` >
`3-concepts` > `4-savoirs` > `5-accomplissements` > `0-bannette` > externe). La date
est **en dernier** : elle départage, elle ne tranche pas. La file se lit dans
`1-projets/0-bdc/autorite-des-elements-de-la-base.md` (statut `draft` — le sens de
« humain » n'est pas tranché). **Elle ne change pas la règle ci-dessus : elle la
renforce.** Ce qui autorise une fiche est le `oui explicite` du propriétaire, pas sa
date ; le préfixe de la racine est un **rang de triage**, pas une autorité.

## Déclencheur

**Quand une question porte sur un sujet de la base** : la vie, un projet, une
intention, un savoir, une pratique, un coaching, un concept, un choix, un
historique, un état d'un système. Le skill se charge **avant** de répondre.

**Ne pas l'utiliser pour** : la priorisation de la bannette (`@priorisation-bannette`), la
clarification d'un sujet à affiner ou clore (`@guide-de-pensees`), la clôture d'une
session (`@fin-de-session`), le code hors de
la base, la lecture d'un fichier que l'utilisateur vient d'écrire sous ses yeux.

**Toute session de consultation est en lecture seule.** Écrire dans la base se
fait par `@guide-de-pensees` (sujets), `@priorisation-bannette` (priorités) ou
`@fin-de-session` (clôture de session), jamais par ce processus.

## Étapes

### Étape 1 — Qualifier la demande

Dire en une ligne : **le sujet** et **la racine soupçonnée**. Si la demande est un
tri, si c'est une réflexion à clarifier → passer le processus (`@priorisation-bannette`,
`@guide-de-pensees`) et STOP.

### Étape 2 — Cadrer les termes

Extraire les termes du sujet **dans le vocabulaire de la base** : bannette,
entrant, intention, savoir, pratique, projet, accomplissement, concept, préfixe,
tri, clore, en suspens. Un terme = un concept : ne pas traduire, ne pas
synonymiser.

**Deux graphies, deux outils — ne pas les confondre.** Le nom des fichiers est
translittéré (`é è ê → e`, `à â → a`, `ç → c`, apostrophe supprimée, espaces →
tirets) ; **le contenu des fichiers garde la graphie d'origine**. La recherche sur
les noms se fait translittérée, la recherche sur le contenu se fait **avec les
accents**, et les deux graphies se tentent.

Piège mesuré : `grep -ril "systeme de coaching"` ne trouve **rien**, alors que
`2-intentions/coaching/systeme-de-coaching.md` existe et s'intitule
« Système de coaching ». Translittérer le contenu rate la réponse.

### Étape 3 — Chercher avec les outils natifs

Chercher par `grep`, `glob`, `ls`. **Pas de RAG, pas d'index vectoriel** : le
corpus se parcourt en quelques sauts, c'est la condition posée
(`4-savoirs/recherches/ia/ecriture-de-processus-pour-les-agents-ia.md`).

**L'index est l'arborescence, pas le graphe de liens.** Mesuré : 66 liens
`[[...]]` dans 19 fichiers sur 116. Les liens existent, ils ne routent pas la
base. L'ordre des recherches est donc :

1. **Les noms** : `find <racine> -name "*<terme translittéré>*"`. Le préfixe de
   priorité porte le routage, le nom porte le sujet.
2. **Le contenu, avec la graphie d'origine** :
   `grep -ril "<terme>" --include="*.md" <racine>` — sur **les racines**, pas sur
   un dossier isolé. Retenter sans accents si la première passe est vide.
3. **Les liens `[[...]]`** : `grep -rn "\[\[<nom>" --include="*.md"` — un lien
   pointe sur le **nom exact** (`[[base-de-connaissance-conjointe-humain-agent]]`).
   Un nom de fiche se cherche exact, jamais tronqué.
4. **La racine soupçonnée** : `ls` sur les 6 racines, lire les noms des dossiers.
   Un sujet peut vivre dans 2 racines (`coaching` est dans `2-intentions` **et**
   `5-accomplissements`).

**La recherche sur les noms est précise, la recherche sur le contenu est bruyante.**
Mesuré : `find -iname "*nora*` donne 3 hits exacts ; `grep -ril "nora"` remonte
les journaux (`0-bannette/8-entrees-a-promouvoir/`), les archives et des mentions
d'auteurs. Le contenu trouvé sert à **déclencher une lecture**, pas à désigner un
sujet. `8-entrees-a-promouvoir`, `8-archives` et `2-intentions/journal/` sont **autorité
basse** : une mention y existe, le sujet n'y vit pas.

### Étape 4 — Lire en entier

**Un fichier = un sujet.** Les fichiers trouvés se lisent **en entier**. Le passage
collant ne fait pas une réponse : la section d'à côté porte souvent la condition,
l'exception, la date.

**La fiche `nom-du-dossier/nom-du-dossier.md` se lit en premier** dans un dossier
touché : elle porte de quoi il s'agit, où j'en suis, la prochaine action, les décisions
prises et les liens.

2 à 3 sauts de liens maximum. Au-delà, dire « la base est plus profonde ici » et
demander.

### Étape 5 — Croiser et signaler

S'il y a **plusieurs fichiers sur le même sujet**, les lire tous et **présenter les
deux** quand elles se contredisent : « `X` dit A, `Y` dit B, rien ne dit laquelle
supersède l'autre ». **NEVER trancher silencieusement.**

Signaler l'écart : ce que la base dit, ce qu'elle ne dit pas, ce qu'elle dit
**depuis** (date, journal, `git log -- <chemin>` quand la fraîcheur compte).

### Étape 6 — Répondre

**La réponse est en 3 blocs**, dans cet ordre :

1. **Ce que dit la base** — chemins relatifs à la racine, et **les lignes exactes**
   citées. Une affirmation par bloc = un chemin.
2. **Ce que la base ne dit pas** —  Si ce bloc est vide, la recherche
   n'a pas été faite.
3. **Ce qui est externe** — web, connaissance générale, calcul. **Marqué comme
   externe, à chaque fois.**

### Étape 7 — Si la base est muette

Dire « la base ne dit rien là-dessus », nommer **la fiche qui manque** (racine,
nom kebab-case pressenti), proposer `@guide-de-pensees` pour l'écrire. **Charger le
web seulement après**, en complément marqué, sur demande ou avec accord.

## Zone ouverte

L'agent MAY, en lecture seule, sur les données **déjà récupérées** :

- relier deux sujets que le propriétaire n'a pas reliés, proposer le lien `[[...]]` ;
- comparer des versions, des dates, des priorités ;
- reformuler dans son vocabulaire, pas dans une doctrine importée ;
- proposer une structure (quel fichier, dans quelle racine) pour ce qui manque.

Le support s'arrête là : proposition, pas décision.

## Zone verrouillée

- Lire **avant** de répondre sur un sujet de la base.
- Citer les chemins relatifs à la racine **et les lignes exactes**.
- Marquer l'externe comme externe.
- Signaler les contradictions.
- Dire « la base ne dit rien ».

## Interdits

- **NEVER** répondre de mémoire sur un sujet de la base sans avoir ouvert le fichier.
- **NEVER** écrire, renommer, déplacer, préfixer un fichier pendant une consultation.
- **NEVER** inventer une valeur, une date, un nom, un chiffre de priorité.
- **NEVER** promouvoir une page web, un résumé, une observation en règle de la base.
- **NEVER** choisir silencieusement entre deux pages qui se contredisent.
- **NEVER** supposer la vie, les intentions ou l'historique du propriétaire ; la base
  porte ce qu'il y a écrit, rien d'autre.
- **NEVER** partir d'une doctrine Zettelkasten/PKM comme si c'était son intention.

## Vérification

Une consultation est finie quand :

- chaque affirmation du bloc 1 porte un chemin relatif à la racine ;
- le bloc 2 « ce que la base ne dit pas » est écrit, vide ou rempli ;
- le bloc 3 marque son externe ;
- aucun fichier n'a été modifié (`git status` propre).

## Évaluation

**10 questions réelles**, posées, vérifiées sur deux choses : **réponse correcte ?
bonne page ?** Les recherches **sans bon résultat** désignent la fiche qui manque.
Garder le tableau et mesurer l'effet de chaque correction.

Tableau de test (le 29 nov. 2026, à compléter jusqu'à 10) :

| Question | Bonne page trouvée ? | Réponse correcte ? | Ce que le test a révélé |
|---|---|---|---|
| « Système de coaching » | `2-intentions/coaching/systeme-de-coaching.md` | oui, **après correction** | `grep` translittéré ne trouve **rien** : le contenu garde les accents. La translittération ne s'applique qu'aux **noms**. |
| « Mélatonine » | `4-savoirs/recherches/sommeil/hormones/melatonine.md` | oui | les deux graphies (`mélatonine`, `melatonine`) tombent sur les 4 mêmes fichiers : le contenu est mixte, tenter les deux. |
| « Routage par les liens `[[...]]` » | — | non | **66 liens dans 19 fichiers sur 116** : le graphe de liens ne routent pas la base, l'arborescence et les noms sont l'index. |

La boucle se lit dans les traces : **trop de « la base ne dit rien » = la base est
incomplète** ; **une réponse hors de la base = le protocole n'a pas été suivi**.

