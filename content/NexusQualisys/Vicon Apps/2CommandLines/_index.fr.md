---
title: "Lignes de commande"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 2
---

La ligne de commande lance les mêmes opérations que le pipeline Nexus. Elle est pratique pour tester des options, traiter un essai pas à pas ou automatiser un traitement.

Les commandes agissent sur l'essai **chargé dans Nexus** et sur le **sujet actif** : Nexus doit être ouvert.

{{< cards >}}
{{< card icon="ti-layers" title="CGM" link="/NexusQualisys/Vicon Apps/2CommandLines/CGM" >}}Calibrer et appliquer les CGM1.0 à CGM2.6.{{< /card >}}
{{< card icon="ti-flag-alt" title="Événements" link="/NexusQualisys/Vicon Apps/2CommandLines/Events" >}}Détecter les contacts et décollements du pied.{{< /card >}}
{{< card icon="ti-paint-bucket" title="Comblement des trous" link="/NexusQualisys/Vicon Apps/2CommandLines/Gaps" >}}Combler les trous des trajectoires.{{< /card >}}
{{< card icon="ti-bar-chart" title="Graphiques de marche" link="/NexusQualisys/Vicon Apps/2CommandLines/Gait Plots" >}}Cinématique, cinétique, STP, MAP.{{< /card >}}
{{< card icon="ti-pulse" title="EMG" link="/NexusQualisys/Vicon Apps/2CommandLines/EMG" >}}EMG temporel, normalisé et comparé.{{< /card >}}
{{< card icon="ti-list" title="Référence des arguments" link="/NexusQualisys/Vicon Apps/3argumentReferences" >}}Les arguments de chaque commande.{{< /card >}}
{{< /cards >}}

## Premiers pas

1. Ouvrez Nexus et chargez votre essai statique.
2. Ouvrez l'**Anaconda Prompt** et activez votre environnement pyCGM2 :
   ```bash
   conda activate pycgm310
   ```
3. Calibrez le CGM1.0 sur l'essai statique :
   ```bash
   pyCGM2 NEXUS CGM1.0 Calibration
   ```
4. Chargez un essai de marche dans Nexus, appliquez le CGM1.0, détectez les événements de marche et tracez la cinématique normalisée :
   ```bash
   pyCGM2 NEXUS CGM1.0 Fitting
   pyCGM2 NEXUS Events Zeni
   pyCGM2 NEXUS Plots Kinematics Normalized
   ```

La vidéo ci-dessous montre ces étapes. Elle a été enregistrée avec une version antérieure, qui utilisait `pyCGM2.exe` et un environnement nommé `pycgm39` : les commandes sont les mêmes.

{{< youtube tOKeB5vLhe4 >}}

## Commandes

Pour lister les commandes disponibles pour Nexus, tapez :

```bash
pyCGM2 NEXUS -h
```

| Commande | Sous-commandes | Page |
|---|---|---|
| `CGM1.0`, `CGM1.1`, `CGM2.1` ... `CGM2.5` | `Calibration`, `Fitting` | [CGM]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/CGM" >}}) |
| `CGM2.6` | `2DOF`, `SARA` | [CGM]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/CGM" >}}) |
| `Events` | `Zeni`, `Oconnor`, `Intellevent` | [Événements]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/Events" >}}) |
| `Gaps` | `Kalman`, `Gloersen`, `Rigid` | [Comblement des trous]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/Gaps" >}}) |
| `Plots` | `STP`, `Kinematics`, `Kinetics`, `Reaction` | [Graphiques de marche]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/Gait Plots" >}}) |
| `Plots EMG` | `Temporal`, `Normalized`, `Comparison` | [EMG]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/EMG" >}}) |
| `System` | `DeviceDetails` | affiche les appareils de l'essai Nexus |
| `Install` | `Pipelines` | réécrit les pipelines Nexus de pyCGM2 (comme `pyCGM2-generate_pyCGM2_Nexus`) |

Ajoutez `-h` à n'importe quelle commande pour lister ses arguments, par ex. `pyCGM2 NEXUS CGM2.3 Fitting -h`. Tous les arguments sont regroupés sur la page [référence des arguments]({{< relref "/NexusQualisys/Vicon Apps/3argumentReferences" >}}) et dans la [documentation de l'API](https://pycgm2.github.io/pyCGM2/Apps/nexus.html).
