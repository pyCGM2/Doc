---
title: "Vicon Nexus"
#date: 2026-12-07T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 3
---

{{< install-steps current="3" >}}

Cette page connecte pyCGM2 à **Vicon Nexus** et crée un pipeline CGM2.3 prêt à l'emploi.

**Prérequis :**

- Vicon Nexus est installé.
- pyCGM2 est installé dans un environnement conda (voir [Installer pyCGM2]({{< relref "/Installation/pycgm2_installation" >}})).
- L'Anaconda Prompt est ouvert et votre environnement pyCGM2 est **activé** :
  ```bash
  conda activate pycgm310
  ```
  Les deux commandes ci-dessous agissent sur l'environnement actif : lancées depuis un autre environnement, Nexus n'utilisera pas le bon.

### 1. Installer les packages Vicon

```bash
pyCGM2-setup_NexusPackages
```

Cette commande cherche la version de Nexus la plus récente installée sur votre ordinateur, puis installe les deux packages Python distribués par Vicon, `viconnexusapi` et `viconnexusutils`, depuis son dossier SDK (`C:\Program Files\Vicon\Nexus<version>\SDK\Win64\Python`), **dans votre environnement pyCGM2**.

{{< notice "warning" >}}
Cette commande peut nécessiter de lancer l'Anaconda Prompt en **mode administrateur**.
{{< /notice >}}

### 2. Générer les pipelines Nexus

```bash
pyCGM2-generate_pyCGM2_Nexus
```

Cette commande :

- écrit un script d'activation de votre environnement pyCGM2 dans `%APPDATA%\pyCGM2` (par ex. `pyCGM2-5.0rc2-py3.10-pycgm310-NEXUS_activate.bat`),
- crée deux pipelines dans `C:\Users\Public\Documents\Vicon\Nexus2.x\Configurations\Pipelines` :
  - `pyCGM2-pycgm310-CGM23.Pipeline` : le pipeline CGM2.3,
  - `pyCGM2-FLOW-pycgm310-CGM23.Pipeline` : le même pipeline pour le workflow flow.

Le nom d'environnement dans les noms de fichiers est celui de votre environnement actif.

{{< notice "tip" >}}
Relancez cette commande après avoir créé un autre environnement ou mis à jour pyCGM2 : les pipelines pointent vers l'environnement actif au moment de leur génération.
{{< /notice >}}

### 3. Importer le pipeline dans Nexus

- redémarrez Nexus,
- dans le panneau des pipelines de Nexus, choisissez *Import*

{{< fig src="nexus_import.png" alt="Nexus pipeline import" caption="Importer un pipeline dans le panneau Pipeline de Nexus." >}}

- sélectionnez `pyCGM2-pycgm310-CGM23.Pipeline` dans `C:\Users\Public\Documents\Vicon\Nexus2.x\Configurations\Pipelines`

Ce pipeline contient des opérations pré-configurées pour le CGM2.3, la détection des événements de marche et le comblement des trous de trajectoires.

{{< fig src="nexus_CGM23_pipeline.JPG" alt="CGM2.3 pipeline" caption="Le pipeline CGM2.3 importé dans Nexus." >}}

### Étape suivante

Pour utiliser pyCGM2 dans Nexus, voir la page [Nexus]({{< relref "/NexusQualisys/Vicon Apps" >}}).
