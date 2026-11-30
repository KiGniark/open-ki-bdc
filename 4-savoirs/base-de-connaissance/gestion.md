---
type: Règle
title: Gestion de la BDC
description: Règles de format des noms et de préfixe de priorité de la BDC
  (kebab-case, translittération, dates ISO, héritage de la priorité, sortie de la
  bannette, voyage du préfixe, fiche de contexte, front-matter). À utiliser avant de
  créer, nommer, renommer, préfixer ou déplacer un fichier ou un dossier. Ne pas
  utiliser pour trier la bannette (`@priorisation-bannette`), pour répondre sur un
  sujet de la base (`@consultation`), pour mener une réflexion
  (`@guide-de-pensees`), ni pour clore une session (`@fin-de-session`).
tags: [règle, bdc, noms, préfixe, front-matter, fiche de contexte]
owner: kt
status: stable
generated: { by: "human:kt", at: "2026-11-29" }
verified: { by: "human:kt", at: "2026-11-30" }
stale_after: "2027-05-30"
---

# Gestion de la BDC

## Format des noms

Le préfixe se pose devant un nom. Le nom lui-même suit une règle stricte.

**Règle** : tout nom de fichier et de dossier est en **kebab-case** — minuscules,
mots séparés par des tirets, **sans espace, sans accent, sans ponctuation**.

- **Espaces** → tirets : `Business plan` → `business-plan`.
- **Accents** → lettre sans accent : `é è ê → e`, `à â → a`, `î ï → i`, `ô → o`,
  `û → u`, `ç → c`. (`Schéma de pensée` → `schema-de-pensee`)
- **Apostrophe** → supprimée : `Notes d'intention` → `notes-d-intention`.
- **Virgule** → tiret : `Apprentissage, Liaison et Intégration` →
  `apprentissage-liaison-et-integration`.
- **Tirets déjà présents** → gardés, pas doublés : `Barbara Parvi - Lève-toi` →
  `barbara-parvi-leve-toi`.
- **Dates** → format ISO en préfixe, séparées par des tirets :
  `2026-11-24-coaching-nora`.

Le préfixe se colle devant le nom, séparé par un tiret : `2-jonglerie-balles`.

**Pourquoi** : un nom sans espace ni accent se manipule sans échappement (shell,
git, liens Obsidian, URL), il est stable entre OS, et il se cherche d'un coup
par `grep` sans variante typographique. Les liens `[[...]]` d'Obsidian pointent
sur le nom exact : un nom court et stable limite les liens cassés.

**Conventions** :

- Le nom porte le **sujet**, pas la priorité (voir « Le nom suffit » plus bas).
- Les noms propres se gardent, translittérés : `Simon Charpente` →
  `simon-charpente`.
- Renommer se fait avec `git mv` (pour garder l'historique) et en vérifiant
  d'abord les liens entrants : `grep -rn "\[\[<nom>" --include="*.md"`.

## Préfixe de nommage

Le préfixe sert à **repérer un sujet rapidement à partir de l'arborescence de
fichiers, sans avoir à rentrer dans chaque fichier pour avoir sa priorité.**

### Périmètre

- Il s'applique aux **sous-dossiers** et aux **fichiers**.
- Les 6 dossiers racines (`0-bannette`, `1-projets`, `2-intentions`,
  `3-concepts`, `4-savoirs`, `5-accomplissements`) sont des **exceptions** :
  ce sont des dossiers spéciaux, le préfixe n'a pas à être posé dessus.
  **Le chiffre du dossier racine est une priorité** : `0-bannette` 0, `1-projets` 1,
  `2-intentions` 2, `3-concepts` 3, `4-savoirs` 4, `5-accomplissements` 5. Il compte
  comme un préfixe posé sur tout le contenu du dossier.
- Le préfixe sera principalement présent dans **la bannette et les projets**.

### Le préfixe

Format : `PRIORITÉ`, collé en préfixe du nom.

- **Priorité** — chiffre de `0` à `9`. `0` = haute, `9` = basse.

### Préfixe optionnel

Le préfixe est **optionnel** : un seul chiffre.

- `2-jonglerie-balles` → préfixe posé sur `jonglerie-balles`

### Héritage de la priorité

**La priorité s'hérite des dossiers marqués** : « tout sujet dans un dossier marqué
comme prioritaire compte ». Cela comprend la priorité des dossiers de la bannette, et
si je rajoute une priorité sur le dossier d'un projet, **tous les fichiers du projet
deviennent des sujets potentiels**.

- **Sujet actif** : préfixe posé sur le fichier.
- **Sujet potentiel** : hérité du dossier.
- **Le sujet actif est prioritaire sur les sujets potentiels.**
- **Un fichier est rangé 2 fois** quand son propre préfixe et le rang hérité diffèrent :
  il compte à son préfixe **et** au rang hérité.
- **Le rang le plus profond est considéré en premier pour les actifs** : « si y'a un
  rang 0 sur le fichier dans un dossier de rang 3, alors il est classé 0 ». Le préfixe
  posé sur le fichier place le sujet dans la file des actifs ; le rang hérité en fait
  un potentiel.

### Sens du préfixe

- **Sans préfixe** : le sujet n'est pas prioritaire.
- **Poser le préfixe est l'acte qui active le sujet** : sujet à traiter activement
  ou à planifier.
- Dans la bannette, le préfixe forme une **file active priorisée**.
- **Tri de la file des actifs** : « le tri compare la priorité, seulement, ensuite par
  ordre chronologique de modification, du plus ancien au plus récent, sans le
  préfixe ». **5 est un plafond** : « une liste plus courte » quand il y a moins d'actifs.
- **Le nom suffit** : le fichier ne répète pas la priorité.
  « Il suffit de lire le nom. »
- Pas de moment particulier pour poser le préfixe.

### Sortie de la bannette

Un fichier quitte la bannette quand :

- il est vide, ou
- je supprime / demande de supprimer le fichier de la bannette.

Poser un préfixe ne fait pas sortir un fichier de la bannette.

### Voyage du préfixe

Le préfixe voyage avec le fichier vers `1-projets` / `2-intentions`. « Il est
gardé sauf mention du contraire. »

### La bannette est en suspens

« Ce sont des sujets en suspens qui sont à traiter avant de faire partie de la
base de connaissance. » La bannette n'est pas la base de connaissance.

## Processus de la base

Le processus de guide de pensées est un processus de la base. Sa source est
`4-savoirs/base-de-connaissance/guide-de-pensees.md`.

La priorisation de la bannette est un processus de la base. Sa source est
`4-savoirs/base-de-connaissance/priorisation-bannette.md`.

La consultation de la base est un processus de la base — la base comme source
d'information principale. Sa source est
`4-savoirs/base-de-connaissance/consultation.md`.

La fin de session est un processus de la base — la clôture d'une session et
l'écriture de la trace. Sa source est
`4-savoirs/base-de-connaissance/fin-de-session.md`.

Le journal est un processus de la base — la pratique personnelle du propriétaire
(journaling), dont les entrées vivent dans `2-intentions/journal/`. Sa source est
`4-savoirs/base-de-connaissance/journal.md`.

## Fiche de contexte

**Règle posée le 30 nov. 2026** : chaque dossier porte une fiche
`nom-du-dossier/nom-du-dossier.md`. Elle se lit **en premier** dans le dossier.

- **5 rubriques** : de quoi il s'agit, où j'en suis, prochaine action, décisions
  prises, liens.
- **Elle est l'autorité du dossier** : ce qui est vrai se lit là, pas dans la
  trace.
- **Elle est réécrite, pas appendue** (`4-savoirs/base-de-connaissance/fin-de-session.md`).
- **Elle est courte et factuelle.**

Un projet qui est un fichier devient un dossier portant sa fiche :
`1-projets/0-bdc/0-bdc.md`. Le nom du fichier **ne change pas**, les liens
`[[...]]` gardent leur valeur.

Les 6 dossiers racines ne portent pas de fiche : ce sont des dossiers spéciaux
(§ Préfixe de nommage, Périmètre).

## Front-matter

Le front-matter porte les statuts d'un fichier : `type`, `title`, `description`, `tags`,
`owner`, `status`, `generated`, `verified`, `stale_after`.

**Règle posée le 30 nov. 2026** : **un front-matter est ajouté ou mis à jour à chaque
fois qu'un fichier est édité par un des processus de la base de connaissance.** Tout
fichier édité par `@guide-de-pensees`, `@priorisation-bannette` ou `@fin-de-session`
porte les 8 champs, et `verified` bouge à l'écriture.

**`verified` se met à jour quand le contenu change ; `status` se met à jour quand le contenu
a été utilisé.** Règle posée le 30 nov. 2026 — la base ne la disait pas.

- `verified: { by, at }` — la dernière fois que le contenu a été tenu pour vrai. Il bouge à
  chaque écriture de contenu. Le vérificateur est le propriétaire (`human:kt`) : les décisions
  sont les siennes.
- `status` (`draft` → `stable`) — il bouge **après** que la forme a tourné une fois, pas après
  l'écriture.
- `generated` ne bouge pas : l'origine du fichier ne change pas.
- `stale_after` ne bouge pas : la date de périmption n'est pas une date de révision.

**Le front-matter est la trace de la source humaine.** La file d'autorité
(`1-projets/0-bdc/autorite-des-elements-de-la-base.md`) : **humain > recherche >
date de modification** ; `verified: { by: "human:kt" }` est la trace que le contenu a
été tenu pour vrai par le propriétaire. Ce qui rend un fichier autoritaire **n'est pas
sa date**, c'est le `oui explicite` du propriétaire qui a autorisé son écriture.

**La pondération des racines** (`1-projets` > `2-intentions` > `3-concepts` >
`4-savoirs` > `5-accomplissements` > `0-bannette` > externe) **ordonne la marche de
recherche, pas l'autorité**. Le chiffre de la racine reste un **rang de triage**.
