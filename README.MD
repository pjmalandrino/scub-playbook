# SCUB Playbook

Playbook d'entreprise pour le développement assisté par Claude.

Ce repo est la **source de vérité** des règles et processus que Claude doit suivre
dans **tous** nos projets : production de code, expression du besoin, tests, infra.

Il est pensé pour deux échelles :

- **Entreprise** : on définit le comportement **générique** (commun à tous les projets).
- **Projet** : chaque projet tire une branche et y ajoute ses règles **spécifiques**.

---

## 1. À quoi sert ce repo

Deux briques, deux rôles :

| Dossier | Rôle | Exemple |
|---|---|---|
| `commands/` | **Les processus métier** de production. Ce sont les « commandes » que Claude exécute. | `engineering/feature-development` |
| `structure/` | **Les règles plus fines**, réutilisables, référencées *par* les commandes (contexte technique, archi, framework, lib). | `frameworks/react` |

Une commande **référence** des structures. C'est la colle entre « comment on travaille »
(processus) et « les règles qui s'appliquent » (contexte).

```
commands/engineering/feature-development.md
   └── uses → structure/arch-applicative/hexagonal.md
   └── uses → structure/frameworks/react.md
```

### Arborescence

```
.
├── README.MD                  ← ce fichier
├── MAPS.md                    ← carte de routage (GÉNÉRÉE — voir §5)
├── _templates/                ← gabarits à copier (exclu du dispatch et des branches projet)
│   ├── command.template.md
│   └── structure.template.md
├── commands/                  ← processus métier, par domaine
│   ├── _meta/
│   │   └── dispatch.md        ← la commande /dispatch (outillage, exclu du dispatch normal)
│   ├── engineering/
│   │   └── feature-development.md   ← EXEMPLE complet
│   ├── infra/
│   ├── product/
│   └── testing/
└── structure/                 ← règles réutilisables, par type
    ├── arch-applicative/
    ├── arch-system/
    ├── frameworks/
    │   └── react.md           ← EXEMPLE complet
    └── libraries/
```

> **Convention** : tout dossier ou fichier préfixé par `_` (`_templates`, `_meta`)
> est de l'**outillage du playbook**. Il n'est pas soumis au découpage générique/spécifique
> et n'est **pas** matérialisé par `/dispatch`.

---

## 2. Le découpage GENERIC / SPECIFIC

**Chaque** fichier de `commands/` et `structure/` contient **deux zones**, dans **un seul fichier** :

```markdown
<!-- GENERIC:START — Propriété entreprise. Géré sur `main`. Ne pas éditer sur une branche projet. -->

... règles communes à toute l'entreprise ...

<!-- GENERIC:END -->


<!-- SPECIFIC:START — Propre au projet. À remplir sur la branche du projet. -->

... règles propres à CE projet (ajouts, écarts, précisions) ...

<!-- SPECIFIC:END -->
```

- La zone **GENERIC** appartient à l'entreprise. Elle vit sur `main`. **On ne la modifie pas** sur une branche projet.
- La zone **SPECIFIC** appartient au projet. Elle est remplie **sur la branche du projet**.

Les marqueurs sont des commentaires HTML : invisibles dans le rendu Markdown, mais
greppables (`GENERIC:START`, `SPECIFIC:START`) pour un outillage futur.

> **Pourquoi un seul fichier ?** Parce qu'on veut que l'évolution du générique soit
> **vue et arbitrée** par chaque projet au moment de la mise à jour (voir §4). Le conflit
> git n'est pas un accident à éviter : c'est le **point de revue** voulu.

---

## 3. Le modèle git : `main` = générique, une branche par projet

```
main ─────●────────●────────●───────────▶   (GENERIC : maintenu par l'entreprise)
           \                  \
   projet-A ●──●──●            (rebase / merge de main pour récupérer le générique à jour)
            (SPECIFIC du projet A)
```

- **`main`** : seul le **GENERIC** y est rempli. Le SPECIFIC reste un gabarit vide.
- **Branche projet** (`projet-<nom>`) : le projet remplit **uniquement** sa zone **SPECIFIC**.
- Quand le générique évolue sur `main`, le projet **rebase ou merge** `main` dans sa branche.

### Le conflit comme revue (voulu)

- Si un projet n'a touché **que** sa zone SPECIFIC, récupérer un nouveau générique se fait
  **sans conflit** : git rejoue les commits SPECIFIC par-dessus le nouveau GENERIC.
- Un **conflit** n'apparaît que là où le projet et l'entreprise ont modifié des lignes
  proches → c'est exactement là qu'une **décision humaine** est nécessaire.
  **On veut que les gens checkent et résolvent.** C'est le mécanisme de gouvernance.

> Rebase **ou** merge : peu importe, la résolution est la même. Choisissez votre git-flow.

---

## 4. `/dispatch` : installer le playbook dans un projet

Le playbook est la **source**. Pour qu'un projet l'utilise, on le **matérialise** dans le
repo cible avec la commande [`/dispatch`](commands/_meta/dispatch.md).

Analogie : le playbook est un **package**, `/dispatch` est le `install`, et la copie locale
est **gitignorée** — comme `node_modules`. Le repo du dev reste propre ; l'artefact est
régénérable.

`/dispatch` (lancé **depuis le repo cible**) :

1. lit le playbook **sur la branche du projet** ;
2. copie les `.md` de `commands/` et `structure/` dans le projet, sous `.claude/playbook/`
   (l'arborescence est conservée) ;
3. **génère** `.claude/playbook/MAPS.md` (voir §5) ;
4. ajoute `.claude/playbook/` au `.gitignore` du projet ;
5. affiche le rapport d'installation.

Résultat côté projet :

```
mon-projet/
├── .gitignore                 ← contient « .claude/playbook/ »
└── .claude/
    └── playbook/              ← GÉNÉRÉ, gitignoré, régénérable
        ├── MAPS.md
        ├── commands/...
        └── structure/...
```

---

## 5. `MAPS.md` : routage et économie de tokens

`MAPS.md` est un **index** : pour chaque ressource, son `title`, sa `description` et son
chemin. Il permet à Claude de **trouver la bonne ressource sans scanner tout l'arbre**
→ moins de navigation, **moins de tokens**.

- Il est **généré** (par `/dispatch`) à partir des frontmatter — **jamais écrit à la main**
  (sinon il dérive du réel).
- Il est **hiérarchique** : une carte racine par domaine, pour que Claude ne charge que la
  tranche utile (principe de divulgation progressive, comme les descriptions de skills).

Le `MAPS.md` à la racine de ce repo est un **exemple du format cible**.

---

## 6. Conventions de fichier

Chaque `.md` de `commands/` ou `structure/` commence par un frontmatter :

```yaml
---
id: <domaine-ou-type>/<nom>      # identifiant stable, = chemin sans extension
title: <Titre lisible>            # affiché dans MAPS.md
description: <Une ligne>          # sert au routage / au choix de la ressource
type: command | structure
uses:                             # (commands uniquement) structures référencées
  - structure/frameworks/react
---
```

- **Référencer une structure** dans le corps : `@structure/<type>/<nom>`
  (ex. `@structure/frameworks/react`). Claude n'ouvre le fichier ciblé que **si besoin**.
- Repartir d'un **gabarit** : [`_templates/command.template.md`](_templates/command.template.md)
  ou [`_templates/structure.template.md`](_templates/structure.template.md).

---

## 7. Démarrer

### Côté entreprise (sur `main`)

1. Copier un gabarit de `_templates/` vers le bon dossier.
2. Remplir **uniquement** la zone `GENERIC`. Laisser la zone `SPECIFIC` en gabarit vide.
3. Renseigner le frontmatter (`id`, `title`, `description`, `uses`).
4. Commit sur `main`.

### Côté projet

1. `git checkout -b projet-<nom>` à partir de `main`.
2. Remplir **uniquement** les zones `SPECIFIC` des fichiers concernés.
3. Commit sur la branche projet.
4. Dans le repo du projet cible : lancer `/dispatch` pour matérialiser le playbook.
5. Quand `main` évolue : `git rebase main` (ou `merge`), résoudre les éventuels conflits
   (= revue), puis relancer `/dispatch`.

---

## 8. Hors périmètre de ce POC (évolutions prévues)

- **Versioning & détection de dérive** : stamper le SHA source dans les fichiers
  matérialisés, `/dispatch --check`, et une CI qui compare générique/spécifique de chaque
  branche pour **suggérer des adaptations** ou **lever des alertes**. (Gardé pour plus tard.)
- **Bootstrap de `/dispatch`** : première installation de la commande dans un projet
  (ensuite `/dispatch` peut se relancer lui-même).
- **Génération réelle de `MAPS.md`** par le script de dispatch (ici fourni en exemple).

---

## État du POC

Fourni comme base à compléter par l'équipe :

- ✅ README (ce document)
- ✅ Gabarits `command` / `structure`
- ✅ Exemple complet : `commands/engineering/feature-development.md`
- ✅ Exemple complet : `structure/frameworks/react.md`
- ✅ Commande `/dispatch` (spéc. exécutable)
- ✅ Exemple de `MAPS.md`
- ⬜ Remplir les autres domaines (`infra`, `product`, `testing`) et types
  (`arch-applicative`, `arch-system`, `libraries`)
