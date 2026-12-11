---
title: "Le pipeline pyCGM2 pré-configuré"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 1
---

{{< fig src="nexus-pipelineAdvanced.png" alt="Pipeline pyCGM2 dans Nexus" caption="Le pipeline pyCGM2 pré-configuré et les champs d'une opération pyCGM2." >}}

### Présentation

`pyCGM2-generate_pyCGM2_Nexus` (ou `pyCGM2 NEXUS Install Pipelines`) écrit le pipeline `pyCGM2-<environnement>-CGM23.Pipeline`, décrit sur cette page, dans `C:\Users\Public\Documents\Vicon\Nexus2.x\Configurations\Pipelines`.

`<environnement>` est le nom de l'environnement conda actif au moment de la génération du pipeline. Toutes les opérations pyCGM2 du pipeline s'exécutent dans cet environnement. Pour l'import dans Nexus, voir les [instructions d'installation]({{< relref "/Installation/vicon nexus" >}}).

{{< notice "tip" >}}
Après une mise à jour de pyCGM2 ou la création d'un autre environnement, relancez `pyCGM2-generate_pyCGM2_Nexus` depuis le nouvel environnement et réimportez le pipeline.
{{< /notice >}}


### Les opérations

Toutes les opérations sont décochées par défaut. Cochez celles dont vous avez besoin, puis lancez le pipeline.

| Opération | Type | Rôle |
|---|---|---|
| Combined Processing | Vicon | reconstruction et labellisation Nexus |
| pyCGM2- Calibration Operation | pyCGM2 | `NEXUS CGM2.3 Calibration -msm` : calibre le CGM2.3 sur l'essai statique |
| Auto Crop Trial | Vicon | recadre l'essai |
| Filter Trajectories - Woltring | Vicon | filtre les trajectoires des marqueurs |
| pyCGM2-Gaps-Gloersen Operation | pyCGM2 | `NEXUS Gaps Gloersen` : comble les trous de tous les marqueurs |
| pyCGM2-Fitting Operation | pyCGM2 | `NEXUS CGM2.3 Fitting -msm` : applique le CGM2.3 à un essai de marche |
| pyCGM2-Events-Zeni | pyCGM2 | `NEXUS Events Zeni` : détecte les contacts et décollements du pied (méthode cinématique) |
| pyCGM2-Intell-Events | pyCGM2 | lance IntellEvent (deep learning) pour détecter les contacts et décollements du pied |
| pyCGM2-Plots-Kinematics | pyCGM2 | `NEXUS Plots Kinematics Normalized` : cinématique normalisée sur le cycle |
| pyCGM2-Plots-Kinetics | pyCGM2 | `NEXUS Plots Kinetics Normalized` : cinétique normalisée sur le cycle |
| pyCGM2-Edit-EMG | pyCGM2 | `SETTINGS RemoteEmg` : ouvre le fichier `emg.settings` de la session |
| pyCGM2-Plots-EMG | pyCGM2 | `NEXUS Plots EMG Temporal` : EMG sur tout l'essai |
| Export C3D | Vicon | enregistre l'essai en c3d |

{{< notice "info" >}}
L'argument `-msm` des opérations de calibration et de fitting active le calcul musculo-squelettique du CGM2.3 (longueurs muscle-tendon).
{{< /notice >}}


### Usages courants

- **Calibrer un essai statique avec le CGM2.3** : cochez *pyCGM2- Calibration Operation* et *Export C3D*.
- **Appliquer le CGM2.3 à un essai de marche** : cochez *pyCGM2-Gaps-Gloersen Operation* (pour combler les trous), *pyCGM2-Fitting Operation* et *Export C3D*.
- **Détecter les événements de marche** : cochez *pyCGM2-Events-Zeni* ou *pyCGM2-Intell-Events*, puis *Export C3D*. Vérifiez les événements dans la barre de temps de Nexus.
- **Tracer la cinématique normalisée** : une fois les événements posés, cochez *pyCGM2-Plots-Kinematics*.
- **Tracer l'EMG** : cochez une première fois *pyCGM2-Edit-EMG* pour définir vos voies EMG, puis *pyCGM2-Plots-EMG* (voir [EMG]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/EMG" >}})).


### Le contenu d'une opération pyCGM2

Chaque opération pyCGM2 est une *Run Python Operation* de Nexus avec trois champs :

- **Python script file** : `pyCGM2/Apps/Commands/rullThemAllCommands.py`, le script derrière la commande `pyCGM2`.
- **Script arguments** : les arguments de la commande, sans `pyCGM2`, par ex. `NEXUS CGM2.3 Fitting -msm`. Taper `pyCGM2 NEXUS CGM2.3 Fitting -msm` dans l'Anaconda Prompt fait exactement la même chose.
- **Activation de l'environnement** (*PythonPreScript*) : un fichier batch écrit dans `%APPDATA%\pyCGM2` (par ex. `pyCGM2-5.0rc2-py3.10-pycgm310-NEXUS_activate.bat`), qui active votre environnement pyCGM2 avant le lancement du script.

L'opération *pyCGM2-Intell-Events* fait exception : elle appelle directement le script `pyCGM2/Apps/ViconApps/Events/intelleventDetector.py`, sans argument.

Pour changer de modèle ou d'option, modifiez le champ *Script arguments*. Par exemple :

- `NEXUS CGM1.0 Calibration` et `NEXUS CGM1.0 Fitting` pour traiter le CGM1.0 au lieu du CGM2.3,
- `NEXUS CGM2.3 Fitting -msm --proj Proximal` pour projeter les moments articulaires dans le segment proximal,
- `NEXUS Plots Kinematics Normalized -nd Schwartz2008 -ndm Slow` pour changer de données normatives.

{{< notice "info" >}}
Les utilisateurs avancés de Vicon Nexus peuvent copier le contenu de ces champs dans leur propre pipeline.
{{< /notice >}}

{{< notice "tip" >}}
Les arguments de chaque commande sont listés sur la page [référence des arguments]({{< relref "/NexusQualisys/Vicon Apps/3argumentReferences" >}}).
{{< /notice >}}
