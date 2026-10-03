<!--
SPDX-License-Identifier: GPL-3.0-or-later
Copyright (C) 2026 Claire Ivanenka <claire@gnu-ai.org>

This file is part of the GNU AI stack and is free software: you can
redistribute it and/or modify it under the terms of the GNU General
Public License as published by the Free Software Foundation, either
version 3 of the License, or (at your option) any later version.
-->

# WIP — Besoins d'évolution de GNU/Hurd pour GNU AI

Document de travail (work in progress) : ce que la pile GNU AI
demande au système, au-delà de ce que GNU/Hurd fournit déjà
aujourd'hui. Chaque item précise qui en bénéficie dans la pile et
à quel palier de déploiement il débloque l'accès
(nœud unique → petit cluster SSH → datacenter).

La règle reste celle des PLAN.md : la pile ne demande pas à Hurd
de devenir Linux — elle demande à Hurd de rester Hurd, avec plus
de cœurs, de vrais drivers et, un jour, des GPU.

## 1. SMP mature dans GNU Mach — priorité haute

- **Besoin** : support multi-cœurs fiable et performant (aujourd'hui
  expérimental). Les chemins chauds de `neuron-translator`
  (forward pass) et l'agrégation de l'orchestrateur se
  parallélisent naturellement ; la pile est déjà conçue avec
  verrous explicites et zéro état global mutable.
- **Débloque** : le throughput par nœud du cluster (palier 2) et
  la densité de calcul du datacenter (palier 3).

## 2. Durcissement du port amd64 — priorité haute

- **Besoin** : le port 64 bits (pré-release aujourd'hui) doit
  atteindre la maturité du port i386 : stabilité long-terme,
  fiabilité des translators en exécution prolongée.
- **Débloque** : la levée du plafond mémoire par nœud, le
  matériel de cluster contemporain, les gros `training_data`
  (`content` paginés de data-base-translator).

## 3. Couche GPU pour Mach — le grand chantier

- **Besoin** : une couche GPU dans Mach (ou, en version modeste,
  un compute translator GPU derrière le même contrat gelé). C'est
  la seule évolution qui lève le plafond de taille des modèles
  (aujourd'hui CPU-only : petits modèles, MLP, 9B-class au
  mieux).
- **Architecture** : aucun changement de contrat — le
  `neuron-translator` est remplaçable par `settrans`, et le trio
  JSON ne dit rien de la façon de calculer. Un backend
  transformer entrerait comme un composant monté de plus.
- **Débloque** : le palier 3 (grands modèles de langage sur
  cluster bare-metal).

## 4. Couverture de drivers (DDE) — priorité moyenne

- **Besoin** : élargir les drivers réseau et stockage enveloppés,
  pour que du vrai matériel de cluster (NIC récentes, SSD) soit
  utilisables sans virtualisation.
- **Débloque** : le passage de QEMU au bare-metal (paliers 2 et 3).

## 5. Robustesse long-terme des translators — priorité moyenne

- **Besoin** : exercice en longue durée : fuites mémoire des
  serveurs libports/libtrivfs, survie des nœuds passifs, reprise
  après crash de translator. Rien de tout cela n'est éprouvé à
  l'échelle d'une flotte.
- **Débloque** : le mode cluster dès la phase 3 (supervisor et
  failover reposent sur des instances qui restent saines des
  heures durant).

## 6. Observabilité système minimale — priorité basse

- **Besoin** : la pile est entièrement `cat`-able, mais il
  manquera vite un outillage minimal (compteurs Mach par
  translator, latences IPC) pour piloter un cluster.
- **Débloque** : l'exploitation quotidienne du palier 2 et au-delà.

## Où en parler

Chacun de ces besoins est déjà mentionné dans les PLAN.md
(décisions de conception, phases 3 et 5) et dans les documents de
`correspondance/` (faisabilité cluster, synthèse LLM). Ce WIP.md
est la liste de veille unique : à mettre à jour au fil des
progrès d'Hurd — SMP, amd64, drivers — et à re-discuter sur
bug-hurd@gnu.org le moment venu.

Claire Ivanenka — claire@gnu-ai.org
GNU AI — https://gnu-ai.org
