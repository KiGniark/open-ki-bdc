# Gestion de la BDC

## Format des noms

Le trigramme est un préfixe posé sur un nom. Le nom lui-même suit une règle stricte.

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

Le trigramme se colle devant le nom, séparé par un tiret : `2jg-jonglerie-balles`.

**Pourquoi** : un nom sans espace ni accent se manipule sans échappement (shell,
git, liens Obsidian, URL), il est stable entre OS, et il se cherche d'un coup
par `grep` sans variante typographique. Les liens `[[...]]` d'Obsidian pointent
sur le nom exact : un nom court et stable limite les liens cassés.

**Conventions** :

- Le nom porte le **sujet**, pas le diagnostic (voir « Le nom suffit » plus bas).
- Les noms propres se gardent, translittérés : `Simon Charpente` →
  `simon-charpente`.
- Renommer se fait avec `git mv` (pour garder l'historique) et en vérifiant
  d'abord les liens entrants : `grep -rn "\[\[<nom>" --include="*.md"`.

## Trigramme de nommage

Le trigramme sert à **repérer un sujet rapidement à partir de l'arborescence de
fichiers, sans avoir à rentrer dans chaque fichier pour avoir sa priorité et son
diagnostic.**

### Périmètre

- Il s'applique aux **sous-dossiers** et aux **fichiers**.
- Les 6 dossiers racines (`0-bannette`, `1-projets`, `2-intentions`,
  `3-concepts`, `4-savoirs`, `5-accomplissements`) sont des **exceptions** :
  ce sont des dossiers spéciaux, le trigramme n'a pas à être posé dessus.
  **Le chiffre du dossier racine est une priorité** : `0-bannette` 0, `1-projets` 1,
  `2-intentions` 2, `3-concepts` 3, `4-savoirs` 4, `5-accomplissements` 5. Il compte
  comme un trigramme posé sur tout le contenu du dossier.
- Le trigramme sera principalement présent dans **la bannette et les projets**.

### Les trois caractères

Format : `PRIORITÉ` + `TEMPS` + `EFFORT`, collés en préfixe du nom.

- **Priorité** — chiffre de `0` à `9`. `0` = haute, `9` = basse.
- **Temps** — l'**ampleur** de la tâche/projet :
  - `m` minute
  - `h` heure
  - `j` jour
  - `s` semaine
- **Effort** — l'**énergie que je dois avoir pour entamer le sujet** :
  - `p` petit
  - `m` moyen
  - `g` grand

### Préfixe optionnel

Le préfixe est **optionnel**. On retire des caractères, mais **le temps et
l'effort restent ensemble** : jamais de préfixe à 2 caractères.

- `2-jonglerie-balles` → priorité seule
- `2jg-jonglerie-balles` → complet

Un préfixe est donc soit **priorité seule**, soit **complet** : pas d'estimation
tronquée.

### Héritage de la priorité

**La priorité s'hérite des dossiers marqués** : « tout sujet dans un dossier marqué
comme prioritaire compte ». Cela comprend la priorité des dossiers de la bannette, et
si je rajoute une priorité sur le dossier d'un projet, **tous les fichiers du projet
deviennent des sujets potentiels**.

- **Sujet actif** : préfixe posé sur le fichier. Un préfixe à **priorité seule compte**.
- **Sujet potentiel** : hérité du dossier.
- **Le sujet actif est prioritaire sur les sujets potentiels.**
- **Un fichier est rangé 2 fois** quand son propre préfixe et le rang hérité diffèrent :
  il compte à son préfixe **et** au rang hérité.

### Sens du préfixe

- **Sans préfixe** : le sujet n'est pas prioritaire et n'est pas estimé.
- **Avec un préfixe** : c'est un sujet à traiter activement ou à planifier.
- **Tout sujet peut être estimé, et il devient alors un élément actif à traiter.**
  L'estimation est l'acte qui active un sujet.
- Dans la bannette, le préfixe forme une **file active priorisée**.
- **Le nom suffit** : le fichier ne répète ni la priorité ni le diagnostic.
  « Il suffit de lire le nom. »
- Pas de moment particulier pour poser le préfixe.

### Sortie de la bannette

Un fichier quitte la bannette quand :

- il est vide, ou
- je supprime / demande de supprimer le fichier de la bannette.

L'estimation (poser un préfixe) ne fait pas sortir un fichier de la bannette.

### Voyage du préfixe

Le préfixe voyage avec le fichier vers `1-projets` / `2-intentions`. « Il est
gardé sauf mention du contraire. »

### La bannette est en suspens

« Ce sont des sujets en suspens qui sont à traiter avant de faire partie de la
base de connaissance. » La bannette n'est pas la base de connaissance.

## Posé

### Qui pose le préfixe et à quel moment

Pas de moment particulier pour poser le préfixe.

### Le sens des `x`

« Le x peut être retiré et toutes mentions de ce x. Il provient d'un ancien
processus. »

### Le sort des fichiers préfixés quand ils quittent la bannette

« Il est gardé sauf mention du contraire. »

### Le contenu d'un fichier préfixé

« Il suffit de lire le nom. »

## Processus de la base

Le processus de thinking-partner est un processus de la base. Sa source est
`4-savoirs/base-de-connaissance/thinking-partner.md`.
