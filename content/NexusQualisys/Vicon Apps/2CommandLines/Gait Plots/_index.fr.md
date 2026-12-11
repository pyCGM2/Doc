---
title: "Graphiques de marche"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 4
---


{{< notice "info" >}}
Avant de lancer une commande, activez votre environnement pyCGM2 (`conda activate pycgm310`).
{{< /notice >}}

Pour lister les commandes de graphiques, tapez :

```bash
pyCGM2 NEXUS Plots -h
```

| Commande | Graphique |
|---|---|
| `pyCGM2 NEXUS Plots STP` | paramètres spatio-temporels |
| `pyCGM2 NEXUS Plots Kinematics Temporal` | cinématique sur tout l'essai |
| `pyCGM2 NEXUS Plots Kinematics Normalized` | cinématique normalisée sur le cycle de marche |
| `pyCGM2 NEXUS Plots Kinematics Comparison` | comparaison de la cinématique normalisée de deux essais |
| `pyCGM2 NEXUS Plots Kinematics MAP` | Movement Analysis Profile |
| `pyCGM2 NEXUS Plots Kinetics Temporal` | cinétique sur tout l'essai |
| `pyCGM2 NEXUS Plots Kinetics Normalized` | cinétique normalisée sur le cycle de marche |
| `pyCGM2 NEXUS Plots Kinetics Comparison` | comparaison de la cinétique normalisée de deux essais |
| `pyCGM2 NEXUS Plots Reaction Temporal` | forces de réaction du sol sur tout l'essai |
| `pyCGM2 NEXUS Plots Reaction Normalized` | forces de réaction du sol normalisées sur le cycle de marche |
| `pyCGM2 NEXUS Plots Reaction Comparison` | comparaison des forces de réaction du sol normalisées de deux essais |

Les graphiques EMG sont décrits sur la [page EMG]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/EMG" >}}).

{{< notice "warning" >}}
Sauf les graphiques *Temporal*, toutes les commandes nécessitent des événements de marche (voir [Événements]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/Events" >}})).
{{< /notice >}}


## Quels essais sont tracés ?

- Les graphiques **Temporal** utilisent l'essai chargé dans Nexus.
- Les graphiques **Normalized**, **STP** et **MAP** utilisent l'essai chargé dans Nexus, ou les essais marqués dans le gestionnaire de données Vicon Eclipse.
- Les graphiques **Comparison** utilisent **deux** essais marqués dans Eclipse.

<div style="max-height: 800px; overflow-y: auto;">
<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid align="left" theme="neutral" >}}
flowchart LR
  id0[essai de marche chargé dans Nexus, avec sorties du modèle et événements]
  id01[deux essais de marche marqués dans Eclipse]
  id02[n essais de marche marqués dans Eclipse]

  subgraph Synthese[Synthèse]
    id1[pyCGM2 NEXUS Plots STP]
    id11[pyCGM2 NEXUS Plots Kinematics MAP]
  end

  subgraph Temporal
    id21[pyCGM2 NEXUS Plots Kinematics/Kinetics/Reaction Temporal]
  end

  subgraph Normalized
    id22[pyCGM2 NEXUS Plots Kinematics/Kinetics/Reaction Normalized]
  end

  subgraph Comparison
    id23[pyCGM2 NEXUS Plots Kinematics/Kinetics/Reaction Comparison]
  end

  id0--->Synthese
  id0--->Temporal
  id0--->Normalized
  id02--->Synthese
  id02--->Normalized
  id01--->Comparison
{{< /mermaid >}}

</div>
</div>


## Options

- `-ps`, `--pointSuffix` : trace les sorties du modèle portant ce suffixe (toutes les commandes),
- `-nd`, `--normativeData` : données normatives, `Schwartz2008` (par défaut) ou `Pinzone2014` (Normalized, Comparison, MAP),
- `-ndm`, `--normativeDataModality` : `VerySlow`, `Slow`, `Free` (par défaut), `Fast`, `VeryFast` pour Schwartz2008, `CentreOne` ou `CentreTwo` pour Pinzone2014 (Normalized, Comparison, MAP),
- `-c`, `--consistency` : trace tous les cycles au lieu de la moyenne et de l'écart-type (Normalized, Comparison).

```bash
pyCGM2 NEXUS Plots Kinematics Normalized -c -nd Schwartz2008 -ndm Slow
pyCGM2 NEXUS Plots Kinematics MAP -ps test
```

Tous les arguments : [référence des arguments]({{< relref "/NexusQualisys/Vicon Apps/3argumentReferences#graphiques" >}}) ou [documentation de l'API](https://pycgm2.github.io/pyCGM2/Apps/nexus.html#pyCGM2-NEXUS-Plots).
