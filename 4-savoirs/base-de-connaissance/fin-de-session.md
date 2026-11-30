---
type: Processus
title: Fin de session
description: Processus de clôture d'une session dans la BDC. À utiliser quand le propriétaire demande de clore la session, demande un récapitulatif de fin de session, invoque `@fin-de-session` / `/skill:fin-de-session`, ou quand l'étape 5 du guide de pensées écrit. Ne pas utiliser pour affiner ou clore un sujet (`@guide-de-pensees`), pour trier la bannette (`@priorisation-bannette`), pour une consultation simple (`@consultation`), ni pour du code hors de la base.
tags: [processus, bdc, fin de session, mémoire]
owner: kt
status: draft
generated: { by: "agent:opencode", at: "2026-11-30" }
verified: { by: "human:kt", at: "2026-11-30" }
stale_after: "2027-05-30"
---

# Fin de session

## Rôle

Tu **clôtures** la session : tu extrais, tu détectes, tu proposes, tu écris. Tu ne conclus
pas à la place du propriétaire et tu ne déclares pas la fin de session.

Le fichier est **la source du protocole**. Le skill
`.opencode/skills/fin-de-session/SKILL.md` est un pointeur qui charge ce fichier et
n'apporte que l'invocation.

## Déclencheur

Le processus se déclenche quand **l'une** des 3 conditions est vraie :

1. le propriétaire invoque `@fin-de-session` (opencode) ou `/skill:fin-de-session` (pi) ;
2. il demande explicitement de clore la session ou d'en faire un récapitulatif ;
3. l'étape 5 du guide de pensées écrit : elle **appelle ce processus** après son `oui`.

L'agent **propose** la fin de session quand la session a produit des décisions. **Il ne la
déclare jamais.** **Jamais un rituel daté** : le déclencheur reste à la demande (décision
du 30 nov. 2026).

**Ne pas l'utiliser pour** : clore un sujet (`@guide-de-pensees`), prioriser la bannette
(`@priorisation-bannette`), une consultation (`@consultation`), le code hors de la base.

## Entrées

| Champ | Ce qu'il porte |
|---|---|
| `sujet` | le sujet de la session, **posé par le propriétaire** |
| `session` | sessionID opencode de la session courante |
| `fichiers touchés` | les fichiers lus **et** écrits pendant la session |
| `extraits` | les 5 types d'extraction |
| `choix` | le `oui` du propriétaire sur la proposition |

## Les 5 types d'extraction

Chaque extrait part **à une destination fixée**. Un type vide disparaît.

| Type | Ce qu'il porte | Destination | Statut |
|---|---|---|---|
| **Faits importants** | où j'en suis, la prochaine action, l'état d'un dossier | **fiche de contexte du dossier**, réécrite | **autorité** |
| **Décisions prises** | une décision, une position fixée | **fiche de contexte** (rubrique Décisions) **plus une ligne** dans `memory.md` | la fiche est l'autorité, `memory.md` est la trace |
| **Déplacements** | une définition qui a glissé, un sujet redécoupé, une priorité qui a basculé, un fichier qui a changé de maison, une affirmation remplacée | **fiche du dossier concerné** | **la trace du remplacement est une ligne datée dans `memory.md`** |
| **Préférences** | style, conventions, façon de travailler | `AGENTS.md`, réécrit | **autorité** |
| **Souvenirs** | le récit de la session, les prompts, ce qui s'est passé | `memory.md` **seulement** | **trace** |

**Rien d'autre n'entre dans `memory.md`.** Le contenu de `memory.md` n'est **jamais**
l'autorité : ce qui est vrai se lit dans la fiche du dossier et dans `AGENTS.md`.

## Étapes

**Toute session de fin de session commence à l'étape 1.**

### Étape 1 — Extraire

- **Action** : relire la session, produire les 5 types, **ne rien écrire**.
- **Entrée** : `sujet`, `session`, `fichiers touchés`.
- **Sortie** : la liste des extraits **par type**, types vides supprimés.

### Étape 2 — Détecter les contradictions

- **Action** : lire **en entier** les fiches des dossiers touchés, `AGENTS.md`, `memory.md` ; comparer les extraits avec ce qui est écrit.
- **Entrée** : les extraits de l'étape 1.
- **Sortie** : **les contradictions signalées**, chacune avec **les deux lignes citées** et les chemins relatifs à la racine. **L'agent ne tranche pas** : il ne remplace pas ce qui est contredit, il ne choisit pas entre deux pages.

### Étape 3 — Proposer

- **Action** : proposer **la liste des extraits, la destination de chacun, la fiche touchée, et les contradictions signalées**. **Arrête-toi.**
- **Entrée** : les extraits et les contradictions.
- **Sortie** : la proposition.

### Étape 4 — Écrire

- **Action** : écrire **après le `oui explicite`** sur la proposition, **sauf `memory.md`**.
- **Entrée** : le `oui`.
- **Sortie** : les fichiers écrits, le **résumé type diff** (ce qui a été écrit, où, les fichiers renommés), et l'entrée de `memory.md`.

**Deux régimes d'écriture** :

- **`memory.md`** — **écrit en annonçant** dans la conversation, sans oui. Une entrée,
  **6 lignes maximum**, **la plus récente en tête** : `## <date> — <sujet>`, une ligne par
  type retenu, une ligne `Fichiers touchés :`. Les champs `date`, `sujet`, `préfixe
  avant/après`, `fichiers touchés` y vivent ; `session` reste dans la reprise.
- **`AGENTS.md` et les fiches de contexte** — **`oui explicite` obligatoire.** La fiche est
  **réécrite, pas appendue.** Edits **minimaux et additifs** ; **ses mots verbatim** sur les
  décisions, les définitions, les intentions.

**Front-matter** : `verified` est mis à jour à chaque écriture de contenu par ce processus,
sur **tout** fichier édité (`4-savoirs/base-de-connaissance/gestion.md`, § Front-matter).

**Plafond de `memory.md` : 20 sessions.** Quand la 21ᵉ entrée arrive, la plus ancienne est
**supprimée après promotion** : ce qui est encore vrai s'écrit dans la fiche du dossier
(avec le oui), ce qui est faux ne s'écrit nulle part. `git` garde l'historique.

**Ordre de lecture au début d'une session** : `AGENTS.md` → la fiche de contexte
`nom-du-dossier/nom-du-dossier.md` du dossier concerné → `memory.md`.

## Zone ouverte

L'agent MAY :

- lire n'importe quel fichier de la base en lecture seule ;
- **écrire dans `memory.md` en annonçant** ;
- **proposer** la fin de session ;
- **signaler les contradictions** avec les deux lignes citées ;
- proposer la **promotion** d'une entrée au plafond, et la destination de la promotion ;
- proposer la fiche `nom-du-dossier.md` d'un dossier qui n'en a pas.

## Zone verrouillée

- **La proposition avant d'écrire** (étape 3).
- **`memory.md` est la trace** : son contenu n'est **jamais** l'autorité.
- **`AGENTS.md` et les fiches** : écriture **seulement après le `oui explicite`.**
- **La contradiction se signale, jamais ne se tranche.**
- **Le nom de la fiche** : `nom-du-dossier/nom-du-dossier.md`, kebab-case sans accents
  (`4-savoirs/base-de-connaissance/gestion.md`).
- **La bannette n'est pas une destination** : `0-bannette` n'est pas la base. **Jamais
  `0-bannette/8-entrees-a-promouvoir`** : c'est le reste d'une méthode précédente, autorité
  basse, **hors de ce processus**. **Jamais `2-intentions/journal`** : le journal du
  propriétaire s'écrit par `@journal`, sur demande explicite, **hors de ce processus**.
- **Le préfixe n'est pas posé par ce processus** : ni priorité, ni statut.

## Interdits

- **NEVER** écrire dans `AGENTS.md` ou dans une fiche sans un `oui explicite`.
- **NEVER** trancher une contradiction, remplacer une affirmation contredite, choisir
  silencieusement entre deux pages.
- **NEVER** déclarer la fin de session à la place du propriétaire.
- **NEVER** poser une priorité, un préfixe ou un statut.
- **NEVER** inventer une date, une destination, un nom de fichier.
- **NEVER** recopier dans `memory.md` le contenu d'une fiche : `memory.md` porte la trace, pas la mémoire.
- **NEVER** supprimer une entrée de `memory.md` sans promotion.
- **NEVER** écrire dans `0-bannette` depuis ce processus.

## Vérification

**Sans la Vérification, on n'a pas un processus : on a une intuition.** La session est close
quand **les 6 items sont vrais** :

1. les extraits sont produits **par type**, types vides supprimés ;
2. les contradictions sont **signalées avec les deux lignes citées**, **non arbitrées** ;
3. la proposition (extraits + destinations) est faite **avant** l'écriture ;
4. un **`oui explicite`** existe pour `AGENTS.md` et pour chaque fiche écrite ;
5. `memory.md` porte **une entrée de 6 lignes maximum, la plus récente en tête**, et **le plafond de 20 sessions est respecté** ;
6. le **front-matter** de chaque fichier édité est à jour, et le **résumé type diff** est donné.

**Sans les 6, la session n'est pas close.**

## Références (config)

- **Plafond `memory.md`** : 20 sessions.
- **Entrée de `memory.md`** : 6 lignes.
- **Ordre de lecture** : `AGENTS.md` → fiche de contexte → `memory.md`.
- **Fiche de contexte** : `nom-du-dossier/nom-du-dossier.md`, 5 rubriques (de quoi il
  s'agit, où j'en suis, prochaine action, décisions prises, liens), courte et factuelle.
