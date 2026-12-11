---
title: "Gait Plots"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 4
---


{{< notice "info" >}}
Before running any command, activate your pyCGM2 environment (`conda activate pycgm310`).
{{< /notice >}}

To list the plot commands, type:

```bash
pyCGM2 NEXUS Plots -h
```

| Command | Plot |
|---|---|
| `pyCGM2 NEXUS Plots STP` | spatio-temporal parameters |
| `pyCGM2 NEXUS Plots Kinematics Temporal` | kinematics along the trial |
| `pyCGM2 NEXUS Plots Kinematics Normalized` | time-normalized kinematics |
| `pyCGM2 NEXUS Plots Kinematics Comparison` | comparison of the time-normalized kinematics of two trials |
| `pyCGM2 NEXUS Plots Kinematics MAP` | Movement Analysis Profile |
| `pyCGM2 NEXUS Plots Kinetics Temporal` | kinetics along the trial |
| `pyCGM2 NEXUS Plots Kinetics Normalized` | time-normalized kinetics |
| `pyCGM2 NEXUS Plots Kinetics Comparison` | comparison of the time-normalized kinetics of two trials |
| `pyCGM2 NEXUS Plots Reaction Temporal` | ground reaction forces along the trial |
| `pyCGM2 NEXUS Plots Reaction Normalized` | time-normalized ground reaction forces |
| `pyCGM2 NEXUS Plots Reaction Comparison` | comparison of the time-normalized ground reaction forces of two trials |

EMG plots are described on the [EMG page]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/EMG" >}}).

{{< notice "warning" >}}
Except the *Temporal* plots, all commands need gait events (see [Events]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/Events" >}})).
{{< /notice >}}


## Which trials are plotted?

- **Temporal** plots use the trial loaded in Nexus.
- **Normalized**, **STP** and **MAP** plots use the trial loaded in Nexus, or the trials marked in the Vicon Eclipse data manager.
- **Comparison** plots use **two** trials marked in Eclipse.

<div style="max-height: 800px; overflow-y: auto;">
<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid align="left" theme="neutral" >}}
flowchart LR
  id0[gait trial loaded in Nexus, with model outputs and events]
  id01[two gait trials marked in Eclipse]
  id02[n gait trials marked in Eclipse]

  subgraph Summary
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

  id0--->Summary
  id0--->Temporal
  id0--->Normalized
  id02--->Summary
  id02--->Normalized
  id01--->Comparison
{{< /mermaid >}}

</div>
</div>


## Options

- `-ps`, `--pointSuffix`: plot the model outputs with this suffix (all plot commands),
- `-nd`, `--normativeData`: normative dataset, `Schwartz2008` (default) or `Pinzone2014` (Normalized, Comparison, MAP),
- `-ndm`, `--normativeDataModality`: `VerySlow`, `Slow`, `Free` (default), `Fast`, `VeryFast` for Schwartz2008, `CentreOne` or `CentreTwo` for Pinzone2014 (Normalized, Comparison, MAP),
- `-c`, `--consistency`: plot all cycles instead of the mean and standard deviation (Normalized, Comparison).

```bash
pyCGM2 NEXUS Plots Kinematics Normalized -c -nd Schwartz2008 -ndm Slow
pyCGM2 NEXUS Plots Kinematics MAP -ps test
```

All arguments: [argument reference]({{< relref "/NexusQualisys/Vicon Apps/3argumentReferences#plots" >}}) or [API documentation](https://pycgm2.github.io/pyCGM2/Apps/nexus.html#pyCGM2-NEXUS-Plots).
