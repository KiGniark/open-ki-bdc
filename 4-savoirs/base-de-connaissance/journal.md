---
type: Processus
title: Journal
description: Processus de journal de la BDC — la pratique personnelle du propriétaire
  (journaling). À utiliser quand le propriétaire demande d'écrire dans son journal, de
  relire ses entrées, ou invoque `@journal` / `/skill:journal`. Ne pas utiliser pour
  trier la bannette (`@priorisation-bannette`), pour affiner ou clore un sujet
  (`@guide-de-pensees`), pour une consultation (`@consultation`), ni pour clore une
  session (`@fin-de-session`).
tags: [processus, bdc, journal, pratique]
owner: kt
status: draft
generated: { by: "agent:opencode", at: "2026-11-30" }
verified: { by: "human:kt", at: "2026-11-30" }
stale_after: "2027-05-30"
---

# Journal

## Rôle

Le journal est **la pratique personnelle du propriétaire** : écrire sur son ressenti, ses
projets, ce qui bloque, ce qu'il veut garder. **5ᵉ processus de la base.** Sa source est ce
fichier. Le skill `.opencode/skills/journal/SKILL.md` est un pointeur qui n'apporte que
l'invocation.

## Invocation

`@journal` (opencode) ou `/skill:journal` (pi).

## Emplacement et nom

`2-intentions/journal/AAAA-MM-JJ.md` — une entrée par jour, date ISO, le nom ne répète pas
la priorité (« Le nom suffit », `4-savoirs/base-de-connaissance/gestion.md` § Sens du
préfixe). Le rang de `2-intentions` est hérité : **potentiel**. Un préfixe posé sur le
fichier rend l'entrée active.

**Rythme** : **irrégulier, à la disponibilité du propriétaire.** Pas de file, pas de créneau
imposé, pas d'obligation.

## Format d'une entrée

Le titre est la date. Puis, dans cet ordre :

1. **Ressenti du moment**
2. **Ce qui avance dans les projets**
3. **Ce qui bloque**
4. **Ce que je veux garder**
5. **Métriques 1-10** — énergie, clarté mentale, alignement
6. **Victoires et opportunités**
7. **Obstacles et apprentissages**

Les 4 premières rubriques sont posées par le propriétaire. Les 3 dernières viennent d'une
source **externe** (Eliott Meunier, revue hebdomadaire, `eliottmeunier.com/routines` et
`youtube.com/watch?v=2N15-bKYtCc`), gardées parce qu'elles nourrissent la rétrospective.
**Garder les sections utiles, supprimer celles qui ne servent pas** : une entrée de 2
rubriques est une entrée valide.

## Écriture

- **Le propriétaire écrit.** L'agent écrit dans le journal **seulement sur demande
  explicite**, jamais de sa propre initiative.
- **L'agent lit.** Les entrées sont **autorité basse** : une mention y existe, le sujet n'y
  vit pas (`4-savoirs/base-de-connaissance/consultation.md` § Les outils natifs). L'agent
  **ne tranche pas** d'après une entrée.
- **La fiche `2-intentions/journal/journal.md` se lit en premier** dans le dossier.

## Promotion

**Une entrée n'est pas une destination.** Ce qui est écrit dans le journal se promote dans
la base par le **processus de rétrospective**, activé par le propriétaire au besoin. La
rétrospective n'est **pas encore écrite** : c'est la prochaine action de la fiche
`2-intentions/journal/journal.md`.

**La promotion est obligatoire.** Une rétrospective qui ne promote rien laisse le journal
sans usage : c'est le défaut mesuré de l'ancienne méthode (20 entrées de février à octobre
2026, 2 entrées vides, trous de 5 à 11 semaines, **aucune promotion** — les 120 lignes de
`0-bannette/8-entrees-a-promouvoir/8-2026-09-20.md` n'ont jamais rejoint `1-projets`).

## Zone verrouillée

- L'écriture dans le journal est **demandée par le propriétaire**, jamais décidée par l'agent.
- **Le journal n'est pas une autorité** : l'agent ne tranche pas d'après une entrée.
- **Le préfixe de priorité n'est pas posé par ce processus.**
- Les 20 fichiers de `0-bannette/8-entrees-a-promouvoir/` **ne sont pas le journal** : ils
  sont la bannette, entrée à promouvoir par `@guide-de-pensees`.

## Interdits

- **NEVER** écrire dans `2-intentions/journal/` sans une demande explicite du propriétaire.
- **NEVER** conclure à partir d'une entrée du journal, ni la citer comme autorité.
- **NEVER** poser une priorité, un préfixe ou un statut.
- **NEVER** réécrire, reclasser ou inventorier les entrées du journal.
- **NEVER** écrire dans `0-bannette/8-entrees-a-promouvoir/` depuis ce processus.

## Vérification

La session de journal est tenue quand **les 4 items sont vrais** :

1. l'entrée est écrite **par le propriétaire**, ou par l'agent **sur demande explicite** ;
2. seules les rubriques écrites restent dans l'entrée ;
3. rien n'a été écrit dans le journal **sans** la demande explicite ;
4. la promotion est **nommée** : la rétrospective est la sortie de la pratique.

## Références

- `2-intentions/journal/journal.md` — la fiche de contexte, autorité du dossier
- `4-savoirs/base-de-connaissance/gestion.md` — noms, préfixe, fiche de contexte
- `4-savoirs/base-de-connaissance/consultation.md` — autorité basse des journaux
- `4-savoirs/base-de-connaissance/fin-de-session.md` — `memory.md`, la trace des sessions
- Externe : `eliottmeunier.com/routines` · `eliottmeunier.com/intro-pdv` ·
  `youtube.com/watch?v=2N15-bKYtCc` — la revue hebdomadaire et les notes de journaling
  d'une phase de vie
