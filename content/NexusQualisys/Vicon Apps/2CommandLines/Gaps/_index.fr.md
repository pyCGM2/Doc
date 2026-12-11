---
title: "Comblement des trous"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 3
---


{{< notice "info" >}}
Avant de lancer une commande, activez votre environnement pyCGM2 (`conda activate pycgm310`) et chargez l'essai de marche dans Nexus.
{{< /notice >}}

Trois méthodes comblent les trous des trajectoires de marqueurs de l'essai chargé dans Nexus. Vérifiez les trajectoires comblées dans Nexus, puis enregistrez l'essai.

```bash
pyCGM2 NEXUS Gaps -h
```


## Kalman

Comblement par filtre de Kalman ([Burke and Lasenby 2016](https://doi.org/10.1016/j.jbiomech.2016.04.016)).

```bash
pyCGM2 NEXUS Gaps Kalman
pyCGM2 NEXUS Gaps Kalman --markers LASI RASI LKNE
```

`--markers` : marqueurs à combler. Sans cet argument, tous les marqueurs sont comblés.


## Gloersen

Comblement par la méthode de [Gløersen and Federolf 2016](https://doi.org/10.1371/journal.pone.0152616).

```bash
pyCGM2 NEXUS Gaps Gloersen
pyCGM2 NEXUS Gaps Gloersen --markers LASI RASI LKNE
```

`--markers` : marqueurs à combler. Sans cet argument, tous les marqueurs sont comblés.


## Rigid

Reconstruit **un** marqueur à partir de trois marqueurs du même segment. Le segment est calibré sur un essai statique.

```bash
pyCGM2 NEXUS Gaps Rigid --target LKNE --trackingMarkers LTHI LTHAP LTHAD
```

| Argument | Obligatoire | Description |
|---|---|---|
| `--target` | oui | marqueur à reconstruire |
| `--trackingMarkers` | oui | marqueurs du même segment, séparés par des espaces |
| `--static` | non | fichier c3d statique. Sans cet argument, pyCGM2 cherche un fichier c3d contenant ` Cal ` dans son nom dans le dossier de la session, et vous demande de choisir s'il y en a plusieurs |
| `--begin`, `--last` | non | première et dernière frames à reconstruire |

Documentation de l'API : [Gaps](https://pycgm2.github.io/pyCGM2/Apps/nexus.html#pyCGM2-NEXUS-Gaps).
