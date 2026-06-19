---
id: _meta/dispatch
title: /dispatch — Installer le playbook dans le projet courant
description: Matérialise les .md du playbook (branche projet) dans le repo cible, génère MAPS.md et met à jour .gitignore.
type: meta
---

# /dispatch

Tu installes le playbook d'entreprise dans le **projet courant** (le repo cible, distinct du
repo playbook). Cette commande se lance **depuis le repo cible**.

## Pré-requis

- Le repo playbook est accessible localement : chemin passé en argument, sinon variable
  d'environnement `PLAYBOOK_PATH`.
- La **branche** du playbook à utiliser correspond à ce projet (par convention, son nom =
  nom du projet). **Ne change pas de branche toi-même** : si elle n'existe pas, signale-le
  et arrête-toi.

## Étapes

1. **Lire la source.** Dans le repo playbook (sur sa branche projet), parcourir `commands/`
   et `structure/`. **Ignorer** tout dossier ou fichier préfixé par `_` (`_meta`, `_templates`).
2. **Matérialiser.** Copier chaque `.md` dans le projet courant sous `.claude/playbook/`,
   en conservant l'arborescence
   (`.claude/playbook/commands/...`, `.claude/playbook/structure/...`).
   Ajouter en tête de chaque fichier copié la bannière :
   `<!-- GÉNÉRÉ PAR /dispatch — NE PAS ÉDITER. Source de vérité : repo playbook. -->`
3. **Générer la carte.** Produire `.claude/playbook/MAPS.md` à partir des frontmatter
   (`id`, `title`, `description`, `uses`) de chaque fichier : un index hiérarchique par
   domaine. **Ne pas l'écrire à la main.**
4. **Nettoyer le repo du dev.** S'assurer que `.gitignore` contient la ligne
   `.claude/playbook/` (l'ajouter sinon). Le playbook matérialisé ne doit **jamais** être
   commité dans le repo cible.
5. **Rapport.** Afficher la liste des fichiers installés et l'emplacement de la carte.

## Notes

- `/dispatch` est **idempotent** : relancer écrase la copie locale par la version courante
  de la branche.
- Versioning, détection de dérive et `--check` : **hors périmètre de ce POC**
  (voir README, §8 « Hors périmètre »).
