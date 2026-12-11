---
title: "Commandes Vicon et QTM"
#date: 2018-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: "lancer les applications pyCGM2 depuis votre logiciel de capture du mouvement"
# type dont remove or customize
type : "docs"
weight: 4
---

{{< notice "warning" >}}
Cette section décrit la <strong>release candidate de pyCGM2 5.0 (5.0rc2)</strong>. Elle ne couvre pas la version de pyCGM2 intégrée à Vicon Nexus ou distribuée par Qualisys : pour celles-ci, référez-vous aux documentations officielles de Vicon et de Qualisys.
{{< /notice >}}

## Quel logiciel utilisez-vous ?

{{< cards cols="2" >}}
{{< card title="Vicon Nexus" icon="ti-desktop" badge="Pipeline Nexus et ligne de commande" link="/NexusQualisys/Vicon Apps" more="Commandes Nexus" >}}Le [pipeline pré-configuré]({{< relref "/NexusQualisys/Vicon Apps/1pipelines" >}}) lance pyCGM2 depuis Nexus sans rien taper. Les mêmes opérations sont disponibles en [ligne de commande]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines" >}}).{{< /card >}}
{{< card title="Qualisys QTM" icon="ti-video-camera" badge="Dans QTM et ligne de commande" link="/NexusQualisys/Qtm Apps" more="Workflow QTM" >}}Tout le workflow se déroule dans QTM, depuis le menu pyCGM2 et l'analyse *CGM2 Full workflow* du projet QTM pyCGM2.{{< /card >}}
{{< /cards >}}

## La commande `pyCGM2`

Une seule commande, `pyCGM2`, donne accès à toutes les applications du package. Elle est installée avec pyCGM2 (voir [Installation]({{< relref "/Installation" >}})) et se lance depuis l'Anaconda Prompt, une fois votre environnement pyCGM2 activé :

```bash
conda activate pycgm310
pyCGM2 -h
```

{{< notice "info" >}}
`pyCGM2` et `pyCGM2.exe` sont la même commande. Pour les développeurs, elle pointe vers la fonction `main` de `pyCGM2/Apps/Commands/rullThemAllCommands.py`.
{{< /notice >}}

La commande `pyCGM2` a trois sous-commandes :

| Sous-commande | Description |
|---|---|
| `SETTINGS` | modifie les réglages de pyCGM2 (par ex. `pyCGM2 SETTINGS RemoteEmg`, voir [EMG]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/EMG" >}})) |
| `NEXUS` | lance les commandes Vicon Nexus (voir [Nexus]({{< relref "/NexusQualisys/Vicon Apps" >}})) |
| `QTM` | lance les commandes Qualisys Track Manager (QTM) (voir [QTM]({{< relref "/NexusQualisys/Qtm Apps" >}})) |

Ajoutez `-h` à n'importe quelle sous-commande pour lister ses commandes et ses arguments, par ex. `pyCGM2 NEXUS -h`, `pyCGM2 NEXUS CGM2.3 Fitting -h` ou `pyCGM2 QTM CGM Processing -h`.

Deux autres commandes configurent l'intégration avec Vicon Nexus, `pyCGM2-setup_NexusPackages` et `pyCGM2-generate_pyCGM2_Nexus` (voir [installation Vicon Nexus]({{< relref "/Installation/vicon nexus" >}})).

{{< notice "tip" >}}
La référence complète de chaque commande et de chaque argument est générée à partir du code dans la [documentation de l'API pyCGM2](https://pycgm2.github.io/pyCGM2/Apps/apps.html).
{{< /notice >}}
