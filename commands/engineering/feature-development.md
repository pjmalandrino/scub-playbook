---
id: engineering/feature-development
title: Développement d'une fonctionnalité
description: Processus de bout en bout pour concevoir, implémenter et livrer une feature.
type: command
uses:
  - structure/arch-applicative/hexagonal
  - structure/frameworks/react
---

<!-- GENERIC:START — Propriété entreprise. Géré sur `main`. Ne pas éditer sur une branche projet. -->

## Objectif

Encadrer la livraison d'une fonctionnalité, de l'expression du besoin jusqu'à la mise en
production, de façon homogène dans toute l'entreprise.

## Quand l'utiliser

Dès qu'une demande métier nécessite du nouveau code applicatif (et non un simple correctif).

## Étapes

1. **Cadrage** — reformuler le besoin, identifier les cas limites, écrire un court design doc.
2. **Branche** — créer une branche `feat/<ticket>-<slug>` à partir de `main`.
3. **Conception** — respecter l'architecture applicable : voir @structure/arch-applicative/hexagonal.
4. **Implémentation** — TDD : test rouge → code → refactor. Pour le front, suivre @structure/frameworks/react.
5. **Revue** — ouvrir une PR : description claire, lien vers le ticket, checklist remplie.
6. **Livraison** — merge après CI verte + revue, puis déploiement selon le process infra.

## Règles applicables

- @structure/arch-applicative/hexagonal — structuration du code applicatif
- @structure/frameworks/react — conventions front

<!-- GENERIC:END -->


<!-- SPECIFIC:START — Propre au projet. À remplir sur la branche du projet. -->

> _Aucune spécificité projet pour l'instant._
> _Exemples de contenu attendu ici : convention de nommage de branche imposée par l'outillage
> du projet, étape de migration de données spécifique, contrainte de conformité d'un client, etc._

<!-- SPECIFIC:END -->
