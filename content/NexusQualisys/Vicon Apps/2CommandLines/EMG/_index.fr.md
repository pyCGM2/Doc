---
title: "EMG"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 5
---

{{< notice "info" >}}
Avant de lancer une commande, activez votre environnement pyCGM2 (`conda activate pycgm310`).
{{< /notice >}}

Comme les [graphiques de marche]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/Gait Plots" >}}), les commandes EMG tracent l'EMG de l'essai chargé dans Nexus ou des essais marqués dans Eclipse.

```bash
pyCGM2 NEXUS Plots EMG -h
```

| Commande | Graphique |
|---|---|
| `pyCGM2 NEXUS Plots EMG Temporal` | EMG sur tout l'essai chargé dans Nexus |
| `pyCGM2 NEXUS Plots EMG Normalized` | enveloppes EMG normalisées sur le cycle (essai chargé dans Nexus ou *n* essais marqués dans Eclipse) |
| `pyCGM2 NEXUS Plots EMG Comparison` | comparaison des enveloppes EMG normalisées de deux essais marqués dans Eclipse |

{{< notice "warning" >}}
Sauf le graphique *Temporal*, les commandes EMG nécessitent des événements de marche. Utilisez `-ige` pour les ignorer.
{{< /notice >}}


## Réglages préalables

### Nommer les voies analogiques

Les commandes EMG cherchent des voies analogiques nommées `EMG1` à `EMG16`. Nommez vos voies EMG ainsi dans Nexus :

{{< fig src="nexusEMGconfig.jpg" alt="Voies EMG dans Nexus" caption="Voies analogiques EMG nommées EMG1 à EMG16 dans Nexus." >}}


### Éditer les réglages EMG de la session

Le fichier `emg.settings` associe chaque voie à un muscle, à un côté (`Context`) et à un profil d'activité normale tracé en arrière-plan. Pour le créer et l'éditer, chargez un essai de la session dans Nexus, puis tapez :

```bash
pyCGM2 SETTINGS RemoteEmg
```

Cette commande copie le fichier `emg.settings` par défaut dans le dossier de la session (s'il n'y est pas déjà) et l'ouvre. Sans Nexus, une fenêtre vous demande de choisir le dossier. Dans le pipeline pré-configuré, la même commande correspond à l'opération *pyCGM2-Edit-EMG*.

La configuration par défaut est :

| Voie EMG | Muscle | Côté |
|:-------------:|:-----------------:|:-------:|
| EMG1 | droit fémoral (RECFEM) | Gauche |
| EMG2 | droit fémoral (RECFEM) | Droit |
| EMG3 | vaste latéral (VASLAT) | Gauche |
| EMG4 | vaste latéral (VASLAT) | Droit |
| EMG5 | semi-tendineux (SEMITE) | Gauche |
| EMG6 | semi-tendineux (SEMITE) | Droit |
| EMG7 | tibial antérieur (TIBANT) | Gauche |
| EMG8 | tibial antérieur (TIBANT) | Droit |
| EMG9 | soléaire (SOLEUS) | Gauche |
| EMG10 | soléaire (SOLEUS) | Droit |
| EMG11 à EMG16 | non définies | |

La liste des profils d'activité normale disponibles est donnée en tête du fichier `emg.settings`.


## Options

| Argument | Commandes | Description |
|---|---|---|
| `-bpf`, `--BandpassFrequencies` | toutes | fréquences du filtre passe-bande, par ex. `-bpf 20 200` |
| `-elf`, `--EnvelopLowpassFrequency` | toutes | fréquence de coupure du filtre passe-bas de l'enveloppe |
| `-r`, `--raw` | Temporal | trace le signal non redressé |
| `-ina`, `--ignoreNormalActivity` | Temporal | ne trace pas l'activité normale en arrière-plan |
| `-c`, `--consistency` | Normalized, Comparison | trace tous les cycles au lieu de la moyenne et de l'écart-type |
| `-ige`, `--ignoreGaitEvent` | Normalized, Comparison | ignore les événements de marche |

```bash
pyCGM2 NEXUS Plots EMG Temporal -r -bpf 20 200
pyCGM2 NEXUS Plots EMG Normalized -c -bpf 20 200 -elf 6
```

Documentation de l'API : [EMG](https://pycgm2.github.io/pyCGM2/Apps/nexus.html#pyCGM2-NEXUS-Plots-EMG).
