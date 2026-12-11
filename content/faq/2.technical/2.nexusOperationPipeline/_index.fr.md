---
title: "Lancer une commande pyCGM2 comme opération d'un pipeline Nexus"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 2
---

{{< notice "info" >}}
**En bref :** ajoutez une *Run Python Operation* à votre pipeline, pointez-la vers le script de la commande `pyCGM2`, tapez les arguments de la commande et indiquez le fichier batch qui active votre environnement pyCGM2.
{{< /notice >}}

Le plus simple est de copier une opération du [pipeline pyCGM2 pré-configuré]({{< relref "/NexusQualisys/Vicon Apps/1pipelines" >}}) : ses champs sont déjà remplis. Pour configurer une opération vous-même :

1. Insérez une **Run Python Operation** dans votre pipeline et passez en **mode avancé**.
2. **Python script file** : `rullThemAllCommands.py`, le script de la commande `pyCGM2`, dans le dossier `pyCGM2/Apps/Commands` de votre installation de pyCGM2.
3. **Script arguments** : les arguments de la commande, sans `pyCGM2`, par ex. `NEXUS CGM1.0 Calibration` pour calibrer un essai statique avec le CGM1.0.
4. **Environment activation** : le fichier batch qui active votre environnement pyCGM2. `pyCGM2-generate_pyCGM2_Nexus` l'écrit dans `%APPDATA%\pyCGM2`, par ex. `pyCGM2-5.0rc2-py3.10-pycgm310-NEXUS_activate.bat`.

{{< fig src="Nexus_pipelineOpSettings.png" alt="Réglages d'une Run Python Operation dans Nexus" caption="Les champs d'une *Run Python Operation* (capture d'une version antérieure de pyCGM2 : le script et l'environnement diffèrent)." >}}

{{< collapse "Écrire soi-même le fichier batch d'activation" >}}
Créez un fichier, par ex. `environmentActivation.bat`, avec un éditeur de texte, avec le contenu suivant :

```bash
@echo off
rem chemin de votre installation Miniconda
set "CONDA_PATH=C:\Users\<vous>\miniconda3"
rem nom de votre environnement pyCGM2
set "ENV_NAME=pycgm310"
call "%CONDA_PATH%\Scripts\activate.bat" %ENV_NAME%
```

Modifiez `CONDA_PATH` (voir [Trouver mon chemin conda]({{< relref "/faq/2.technical/1.condaPath" >}})) et `ENV_NAME`, puis enregistrez le fichier.
{{< /collapse >}}

{{< notice "tip" >}}
Les arguments de chaque commande sont listés sur la page [référence des arguments]({{< relref "/NexusQualisys/Vicon Apps/3argumentReferences" >}}).
{{< /notice >}}
