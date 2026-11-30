---
type: Processus
title: Priorisation de la bannette
description: Priorisation de la bannette de la BDC — poser la priorité sur chaque fichier et
  sous-dossier non préfixé. À utiliser quand le propriétaire demande de trier la
  bannette, de poser des priorités, de vider la bannette, ou invoque `@priorisation-bannette`
  / `/skill:priorisation-bannette`. Ne pas utiliser pour affiner ou clore un sujet
  (`@guide-de-pensees`), pour une consultation simple (`@consultation`), ni pour du
  code hors de la base.
tags: [processus, bdc, bannette, priorité]
owner: kt
status: draft
generated: { by: "human:kt", at: "2026-11-29" }
verified: { by: "human:kt", at: "2026-11-30" }
stale_after: "2027-05-30"
---

# Priorisation de la bannette

## Pourquoi

**Prioriser la bannette**, c'est **mettre des priorités sur chaque élément de la bannette**. Un
élément, c'est **les deux** : fichiers **et** sous-dossiers.

**Le but est de prioriser les éléments dans la bannette, plutôt que de suivre l'ordre IPCRA
d'Eliott.** Le processus ne range pas : il pose des priorités. La question du statut
(projet / intention / savoir / accomplissement) n'est pas dans ce processus.

**Où vit la question du statut** : à l'étape 4 du guide de pensées, « Où enregistrer »
(`4-savoirs/base-de-connaissance/guide-de-pensees.md`) — la destination d'une sortie est le
statut. La sortie de la bannette garde ses 2 règles
(`4-savoirs/base-de-connaissance/gestion.md`, « Sortie de la bannette »). Le `git mv` de
l'étape 2 est un **renommage dans la bannette**, pas une sortie.

La priorisation fabrique la file active de la bannette : poser une priorité sur un fichier rend
le sujet actif (`4-savoirs/base-de-connaissance/gestion.md`, « Sens du préfixe »).

**La bannette est priorisée quand tous les éléments sont préfixés.**

## Périmètre et autorité

**La bannette `0-bannette` seulement.** Les 6 dossiers racines portent le rang hérité et ne
se préfixent pas (`AGENTS.md`). `1-projets` → `5-accomplissements` ne se préfixent **pas** par
ce processus : le rang y est posé à l'étape 4 du guide de pensées.

**Règle d'autorité** : poser un préfixe ne fait pas sortir un fichier de la bannette
(`4-savoirs/base-de-connaissance/gestion.md`, « Sortie de la bannette »).

## Déclencheur

**`@priorisation-bannette` (opencode) / `/skill:priorisation-bannette` (pi)**, ou la demande
explicite du propriétaire de prioriser la bannette.

**Jamais un rituel daté** (décision du 30 nov. 2026). **Ne pas l'utiliser pour** : clore un
sujet (`@guide-de-pensees`), une consultation simple (`@consultation`), du code hors de la
base.

## Entrées nommées

- la liste des fichiers et sous-dossiers **non préfixés** de `0-bannette`, avec leur date de
  modification ;
- `AGENTS.md` et `4-savoirs/base-de-connaissance/gestion.md` : règles de préfixe, actif /
  potentiel, plafond 5 ;
- les priorités déjà posées sur les thématiques similaires dans la base.

## Processus

**Étape 1 — proposer un élément à prioriser**

Propose **le fichier dont la date de modification est la plus ancienne**. En cas
d'égalité de date, range par **ordre alphabétique**.

Le pool des candidats :

- les **fichiers non préfixés** ;
- les **dossiers non préfixés** ;
- **jamais la racine `0-bannette`** : les 6 dossiers racines sont l'exception des
  préfixes, leur chiffre est la priorité portée sur tout leur contenu.

**Un élément préfixé sort du pool : il est priorisé.** Fichier préfixé = sujet actif rangé
dans la file. Dossier préfixé = rang posé sur le dossier, son contenu est **potentiel**
et reste dans le pool tant qu'il n'est pas préfixé lui-même.

**Étape 2 — enregistrer cet élément avec sa priorité**

**Tu proposes et je corrige.** La proposition s'appuie sur **ce que je lis dans le
fichier** et sur la **comparaison des priorités des thématiques similaires** dans la
base de connaissance.

La forme posée est un **chiffre de priorité** (`4-savoirs/base-de-connaissance/gestion.md`).

Enregistrer se fait avec `git mv` (l'historique), en vérifiant d'abord les liens
entrants : `grep -rn "\[\[<nom>" --include="*.md"`.

**Branche — doublon** : `IF` le fichier lu répond à la même question qu'un fichier **déjà
préfixé** de la base → **signaler les deux chemins**, et proposer la fusion comme sortie
pour `@guide-de-pensees` (`4-savoirs/base-de-connaissance/guide-de-pensees.md`, étape 4
« Où enregistrer », fichier existant préféré). **Défauts sûrs** : la priorité se pose
quand même sur l'entrant ; pas de fusion, pas de suppression, pas de dépréfixation.
La priorisation **signale**, elle ne fusionne jamais.

**Étape 3** — revenir à l'étape 1.

**Arrêt** — quand l'utilisateur demande d'arrêter la session, **fais une synthèse des
changements**.

## Zone ouverte

- les chiffres `0`-`9` posés sur les fichiers et sous-dossiers **non préfixés** de `0-bannette` ;
- la file de priorisation de la bannette ;
- le signalement des doublons (branche de l'étape 2).

## Zone verrouillée

- `1-projets` → `5-accomplissements` : la priorisation n'y écrit pas ;
- la racine `0-bannette` ;
- le contenu des fichiers : la priorisation **lit pour proposer**, elle n'écrit pas ;
- le statut d'une sortie (`4-savoirs/base-de-connaissance/guide-de-pensees.md`, § Étape 4) ;
- les liens du fichier déplacé : ils se **vérifient** avant le `git mv`, ils ne se réécrivent
  pas dans ce processus.

## Interdits

- `NEVER` préfixer la racine `0-bannette`.
- `NEVER` écrire dans `1-projets` → `5-accomplissements`.
- `NEVER` fusionner, supprimer, dépréfixer.
- `NEVER` poser un statut : la priorisation pose des chiffres.
- `NEVER` poser une priorité sans que le propriétaire corrige (« **Tu proposes et je
  corrige** », étape 2).
- `NEVER` `git mv` sans avoir vérifié les liens entrants :
  `grep -rn "\[\[<nom>" --include="*.md"`.

## Vérification

**La session est vérifiée si** : chaque élément non préfixé de `0-bannette` proposé a reçu un
chiffre **ou** un refus explicite du propriétaire ; chaque déplacement est un `git mv` fait
**après** le `grep` des liens entrants ; et la bannette est priorisée (§ Pourquoi).
