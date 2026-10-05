<!--
SPDX-License-Identifier: GPL-3.0-or-later
Copyright (C) 2026 Claire Ivanenka <claire@gnu-ai.org>

This file is part of the GNU AI stack and is free software: you can
redistribute it and/or modify it under the terms of the GNU
General Public License as published by the Free Software Foundation,
either version 3 of the License, or (at your option) any later version.
-->

# GNU Hurd (suivi GNU AI) — Projet et feuille de route

Ce dépôt est **le système lui-même** : le GNU Hurd — GNU Mach, les
servers et les translators du système — sur lequel repose la pile
GNU AI, suivi par le projet et fait vivre par lui. Ce n'est pas un
translator de la pile : c'est le socle. La veille de ce que la pile
demande au système vit dans le [`WIP.md`](WIP.md) de ce dépôt ; ce
PLAN.md situe ce suivi dans la feuille de route d'ensemble.

La règle reste celle des PLAN.md : la pile ne demande pas à Hurd de
devenir Linux — elle demande à Hurd de **rester Hurd**, avec plus de
cœurs, de vrais drivers et, un jour, des GPU.

---

## 1. Rôle et positionnement

La pile GNU AI est un ensemble de translators montés par `settrans`
au-dessus de ce système : chaque responsabilité reste dans un
translator dédié, le système n'a jamais besoin de connaître la pile.

| Composant | Ce qu'il demande au système | Lien |
|---|---|---|
| `neuron-translator` | SMP (forward pass), mémoire amd64 (arena `float32` de 100K+ neurones) | gnu-ai/neuron-translator |
| `orchestrator-translator` | translators sains des heures durant (failover), IPC fiable | gnu-ai/orchestrator-translator |
| `inference-translator` | sessions distantes stables (mode cluster SSH) | gnu-ai/inference-translator |
| `httpfs-translator` | drivers réseau (DDE) dès le bare-metal | gnu-ai/httpfs-translator |
| `data-base-translator` | exécution prolongée sans fuite, gros contenus paginés | gnu-ai/data-base-translator |
| `mistral-vm-debian-hurd` | images Debian GNU/Hurd préinstallées boots en headless | gnu-ai/mistral-vm-debian-hurd |

### Les trois paliers de déploiement

Chaque besoin système est évalué contre les paliers de la pile :
**nœud unique** (aujourd'hui) → **petit cluster SSH** (palier 2) →
**datacenter bare-metal** (palier 3). Le `WIP.md` précise, item par
item, quel palier chaque évolution débloque.

## 2. Ce que la pile demande au système

Reprise synthétique du [`WIP.md`](WIP.md) — la liste de veille
détaillée, avec priorités et paliers, vit dans ce fichier :

1. **SMP mature dans GNU Mach** (priorité haute) — le support
   multi-cœurs doit passer d'expérimental à fiable ; les chemins
   chauds de la pile se parallélisent naturellement. Débloque le
   throughput par nœud (paliers 2 et 3).
2. **Durcissement du port amd64** (priorité haute) — le port 64
   bits, pré-release aujourd'hui, doit atteindre la maturité du
   port i386. Débloque le plafond mémoire, le matériel de cluster,
   les gros `training_data`.
3. **Couche GPU pour Mach** (le grand chantier) — ou, en version
   modeste, un compute translator GPU derrière le même contrat gelé.
   Seule évolution qui lève le plafond de taille des modèles
   (CPU-only aujourd'hui). Débloque le palier 3.
4. **Couverture de drivers (DDE)** (priorité moyenne) — élargir
   les drivers réseau et stockage enveloppés pour le vrai matériel
   de cluster. Débloque le passage de QEMU au bare-metal.
5. **Robustesse long-terme des translators** (priorité moyenne) —
   fuites libports/libtrivfs, survie des nœuds passifs, reprise
   après crash, à l'échelle d'une flotte. Débloque le mode cluster
   dès la phase 3 de l'orchestrateur.
6. **Observabilité système minimale** (priorité basse) — compteurs
   Mach par translator, latences IPC. Débloque l'exploitation
   quotidienne du palier 2.

## 3. Décisions de conception

### Rester Hurd, pas devenir Linux

La pile s'appuie sur ce qui fait Hurd : translators remplaçables
montés par `settrans`, contrats gelés, tout `cat`-able. Aucune
demande de la pile n'impose de changer cette architecture — les
contrats JSON de la pile ne disent rien de la façon dont le système
calcule, stocke ou transporte.

### Amont d'abord

Ce dépôt suit le GNU Hurd amont ; les correctifs propres sont
minimisés et les évolutions pertinentes se discutent sur
bug-hurd@gnu.org. Le `WIP.md` est la liste de veille unique, à
mettre à jour au fil des progrès d'Hurd — SMP, amd64, drivers.

### Tout translator est éprouvé dans le sandbox

Chaque composant de la pile est construit et testé sur le vrai
système via
[mistral-vm-debian-hurd](https://github.com/gnu-ai/mistral-vm-debian-hurd)
avant tout autre engagement : ce dépôt est ce « vrai système »,
y compris dans son évolution.

### Le système n'est jamais un chantier bloquant

La pile avance sur le palier 1 (nœud unique, QEMU) pendant que
mûrissent SMP et amd64 : aucun PLAN.md de translator n'attend une
évolution du système pour ses phases 0–2. Les paliers 2 et 3
seuls en dépendent.

## 4. Phases

### Phase 0 — Suivi amont et veille (permanente)

Synchronisation avec le GNU Hurd amont, tenue du `WIP.md`,
revue des besoins de la pile à chaque évolution du système.

### Phase 1 — Validation quotidienne (en place)

Build et tests de bout en bout des translators de la pile dans le
sandbox QEMU ; remontée des anomalies système (fuites, crashes de
translator) vers le veilleur et bug-hurd@gnu.org.

### Phase 2 — SMP mature dans GNU Mach (priorité haute)

Support multi-cœurs fiable et performant ; les verrous explicites
et l'absence d'état global mutable de la pile en profitent sans
changement de contrat.

### Phase 3 — Durcissement du port amd64 (priorité haute)

Le port 64 bits au niveau du port i386 : stabilité long-terme,
fiabilité des translators en exécution prolongée, levée du
plafond mémoire par nœud.

### Phase 4 — Couverture de drivers DDE (priorité moyenne)

Drivers réseau et stockage enveloppés pour le matériel de cluster
contemporain : passage de QEMU au bare-metal (paliers 2 et 3).

### Phase 5 — Couche GPU pour Mach (le grand chantier)

Couche GPU dans Mach, ou compute translator GPU derrière le même
contrat gelé : le plafond de taille des modèles saute (palier 3,
grands modèles de langage sur cluster bare-metal).

### Phase 6 — Observabilité minimale (priorité basse)

Compteurs Mach par translator, latences IPC : piloter un cluster
au quotidien.

## 5. Jalons synthétiques

| Phase | Contenu | Priorité | Débloque (palier) |
|---|---|---|---|
| 0 | Suivi amont + `WIP.md` | permanente | toute la pile |
| 1 | Validation quotidienne sandbox | en place | CI des translators |
| 2 | SMP mature dans GNU Mach | haute | 2 (cluster), 3 (datacenter) |
| 3 | Durcissement amd64 | haute | 2, 3 |
| 4 | Drivers DDE | moyenne | 2, 3 (bare-metal) |
| 5 | Couche GPU pour Mach | grand chantier | 3 |
| 6 | Observabilité minimale | basse | 2 |

Les phases 2 et 3 peuvent avancer en parallèle ; la phase 5
s'appuie sur tout le reste. D'ici là, la pile vit saine sur le
palier 1 : ce dépôt garantit seulement que, quand Hurd franchit
chacun de ces jalons, la pile peut monter d'un palier sans changer
un seul de ses contrats.

Claire Ivanenka — claire@gnu-ai.org
GNU AI — https://gnu-ai.org
