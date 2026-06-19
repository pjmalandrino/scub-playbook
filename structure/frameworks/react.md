---
id: frameworks/react
title: Conventions React
description: Standards entreprise pour les applications React (structure, état, tests).
type: structure
---

<!-- GENERIC:START — Propriété entreprise. Géré sur `main`. Ne pas éditer sur une branche projet. -->

## Règle

Toute application React respecte les conventions ci-dessous, sauf écart documenté dans la
zone SPECIFIC du projet.

## Détails

- **Composants** : fonctionnels uniquement, un composant par fichier, nommage `PascalCase`.
- **État** : état local par défaut ; état serveur via une lib de data-fetching dédiée ;
  pas de state manager global sans justification.
- **Dossiers** : `components/`, `hooks/`, `pages/` (ou l'équivalent du framework retenu).
- **Tests** : Testing Library — on teste le comportement rendu, pas l'implémentation.

## À faire / À éviter

- ✅ Petits composants composables.
- ✅ Hooks personnalisés pour la logique réutilisable.
- ❌ Logique métier dans les composants de présentation.
- ❌ `any` en TypeScript.

<!-- GENERIC:END -->


<!-- SPECIFIC:START — Propre au projet. À remplir sur la branche du projet. -->

> _Aucune spécificité projet pour l'instant._
> _Exemples : version de React imposée, lib d'état retenue (Zustand / Redux / …),
> design system maison, contraintes de perf spécifiques, etc._

<!-- SPECIFIC:END -->
