---
title: "Événements"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 2
---


{{< notice "info" >}}
Avant de lancer une commande, activez votre environnement pyCGM2 (`conda activate pycgm310`) et chargez l'essai de marche dans Nexus.
{{< /notice >}}

Trois méthodes détectent les contacts du pied (*foot strike*) et les décollements du pied (*foot off*) de l'essai chargé dans Nexus. Les événements sont écrits dans la barre de temps de Nexus : vérifiez-les, corrigez-les à la main si besoin, puis enregistrez l'essai.

```bash
pyCGM2 NEXUS Events -h
```

| Commande | Méthode | Marqueurs nécessaires |
|---|---|---|
| `pyCGM2 NEXUS Events Zeni` | cinématique ([Zeni et al. 2008](https://doi.org/10.1016/j.gaitpost.2007.07.007)) | LPSI, RPSI, LHEE, LTOE, RHEE, RTOE |
| `pyCGM2 NEXUS Events Oconnor` | cinématique ([O'Connor et al. 2007](https://doi.org/10.1016/j.gaitpost.2006.05.016)) | LHEE, LTOE, RHEE, RTOE |
| `pyCGM2 NEXUS Events Intellevent` | deep learning ([Dumphart et al. 2023](https://doi.org/10.1371/journal.pone.0288555)) | LHEE, LTOE, RHEE, RTOE |


## Zeni

```bash
pyCGM2 NEXUS Events Zeni
```

Deux arguments décalent tous les événements détectés d'un nombre fixe de frames, des deux côtés :

- `-fso`, `--footStrikeOffset` : décalage des contacts du pied,
- `-foo`, `--footOffOffset` : décalage des décollements du pied.

```bash
pyCGM2 NEXUS Events Zeni -fso 5
```
=> ajoute 5 frames à chaque contact du pied détecté.


## O'Connor

```bash
pyCGM2 NEXUS Events Oconnor
```

Aucun argument.


## IntellEvent

```bash
pyCGM2 NEXUS Events Intellevent
```

Aucun argument. IntellEvent utilise des modèles de deep learning pré-entraînés.

Documentation de l'API : [Events](https://pycgm2.github.io/pyCGM2/Apps/nexus.html#pyCGM2-NEXUS-Events).
