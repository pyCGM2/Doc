---
title: "Qualisys QTM"
#date: 2026-12-07T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 4
---

{{< install-steps current="3" >}}

Cette page configure le **projet QTM pyCGM2**, qui lance les Conventional Gait Models de pyCGM2 avec le Project Automation Framework (PAF) de QTM, et active le **menu pyCGM2** dans QTM.

**Prérequis :**

- Windows.
- **QTM 2026.2 ou plus récent** : le menu pyCGM2 utilise l'interface de scripting de QTM. Le workflow est testé avec QTM 2026.3.
- pyCGM2 5.0 ou plus récent, installé dans un environnement conda (voir [Installer pyCGM2]({{< relref "/Installation/pycgm2_installation" >}})).
- Microsoft Word, ou un autre lecteur de .docx, pour ouvrir le rapport.

Les étapes de configuration de pyCGM2 avec QTM :
<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid align="left" theme="neutral" >}}
flowchart LR
  id0[télécharger le projet QTM pyCGM2]
  id1[l'ouvrir dans QTM]
  id2[ajouter le script pyCGM2]
  id3[choisir l'interpréteur Python]
  id0-->id1-->id2-->id3
{{< /mermaid >}}

</div>

### 1. Télécharger le projet QTM pyCGM2

Téléchargez ou clonez le [projet QTM pyCGM2](https://github.com/pyCGM2/qualisys_CGM2_workflow) (qualisys_CGM2_workflow), puis ouvrez-le dans QTM : *File > Open project*, et sélectionnez le dossier téléchargé.

Le projet contient déjà tout ce dont le workflow a besoin : modèles AIM, marker set, réglages du projet QTM et modèles de fichiers `.bat`.

### 2. Ajouter le script pyCGM2

- ouvrez *Project Options*,
- dans l'arborescence, allez dans *Miscellaneous > Scripting* et ajoutez un script,
- sélectionnez le script `pycgm2-scripting.py`, situé dans le dossier `pyCGM2\Apps\QtmApps\qtm-scripting\` de votre installation pyCGM2,
- cochez le script et appliquez.

{{< fig src="qtm_pycgm2menu.png" alt="pyCGM2 menu in QTM" caption="Ajout du script pyCGM2 dans les options du projet QTM." >}}

Un menu **pyCGM2** apparaît dans la barre de menus de QTM.

{{< notice "tip" >}}
Avec une installation conda (mode utilisateur), le script se trouve dans `<votre environnement conda>\Lib\site-packages\pyCGM2\Apps\QtmApps\qtm-scripting\`, par ex. `C:\Users\VotreNom\miniconda3\envs\pycgm310\Lib\site-packages\pyCGM2\Apps\QtmApps\qtm-scripting\`.
{{< /notice >}}

### 3. Choisir l'interpréteur Python

À faire une seule fois : dans le menu pyCGM2, choisissez *Python interpreter...* et sélectionnez le `python.exe` de votre environnement conda pyCGM2.

Ce choix est enregistré dans `%APPDATA%\pyCGM2\qtm-menu.json`. Il est lu par le menu pyCGM2 et par les fichiers `Templates/*.bat` du projet : aucun chemin n'est à modifier dans ces fichiers.

{{< notice "tip" >}}
Pour trouver le chemin de `python.exe`, ouvrez l'Anaconda Prompt, tapez `conda activate pycgm310`, puis `where python`.
{{< /notice >}}

### Étape suivante

Le projet est prêt. Les événements de marche se posent depuis le menu pyCGM2 (*Gait events > Zeni / O'Connor / IntellEvent*), puis l'analyse *CGM2 Full workflow* lance la modélisation et le traitement, et écrit un rapport Word dans le dossier de la session. Pour plus de détails, voir la page [QTM]({{< relref "/NexusQualisys/Qtm Apps" >}}) et le [README du projet](https://github.com/pyCGM2/qualisys_CGM2_workflow).
