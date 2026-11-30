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
verified: { by: "human:kt", at: "2026-11-29" }
stale_after: "2027-05-30"
---

# Priorisation de la bannette

## Pourquoi

Trier la bannette, c'est **mettre des priorités sur chaque élément de la bannette**. Un
élément, c'est **les deux** : fichiers **et** sous-dossiers.

**Le but est de prioriser les éléments dans la bannette, plutôt que de suivre l'ordre IPCRA
d'Eliott.** Le processus ne range pas : il pose des priorités. La question du statut
(projet / intention / savoir / accomplissement) n'est pas dans ce processus.

**Où vit la question du statut** : à l'étape 4 du guide de pensées, « Où enregistrer »
(`4-savoirs/base-de-connaissance/guide-de-pensees.md`) — la destination d'une sortie est le
statut. La sortie de la bannette garde ses 2 règles
(`4-savoirs/base-de-connaissance/gestion.md`, « Sortie de la bannette »). Le `git mv` de
l'étape 2 est un **renommage dans la bannette**, pas une sortie.

Le tri fabrique la file active de la bannette : poser une priorité sur un fichier rend
le sujet actif (`4-savoirs/base-de-connaissance/gestion.md`, « Sens du préfixe »).

**La bannette est priorisée quand tous les éléments sont préfixés.**

## Processus

**Étape 1 — proposer un élément à trier**

Propose **le fichier dont la date de modification est la plus ancienne**. En cas
d'égalité de date, range par **ordre alphabétique**.

Le pool des candidats :

- les **fichiers non préfixés** ;
- les **dossiers non préfixés** ;
- **jamais la racine `0-bannette`** : les 6 dossiers racines sont l'exception des
  préfixes, leur chiffre est la priorité portée sur tout leur contenu.

**Un élément préfixé sort du pool : il est trié.** Fichier préfixé = sujet actif rangé
dans la file. Dossier préfixé = rang posé sur le dossier, son contenu est **potentiel**
et reste dans le pool tant qu'il n'est pas préfixé lui-même.

**Étape 2 — enregistrer cet élément avec sa priorité**

**Tu proposes et je corrige.** La proposition s'appuie sur **ce que je lis dans le
fichier** et sur la **comparaison des priorités des thématiques similaires** dans la
base de connaissance.

La forme posée est un **chiffre de priorité** (`4-savoirs/base-de-connaissance/gestion.md`).

Enregistrer se fait avec `git mv` (l'historique), en vérifiant d'abord les liens
entrants : `grep -rn "\[\[<nom>" --include="*.md"`.

**Étape 3** — revenir à l'étape 1.

**Arrêt** — quand l'utilisateur demande d'arrêter la session, **fais une synthèse des
changements**.
