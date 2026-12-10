---
title: "Gaps filling"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 3
---


{{< notice "info" >}}
Before running any command, activate your pyCGM2 environment (`conda activate pycgm310`) and load the gait trial in Nexus.
{{< /notice >}}

Three methods fill the gaps of the marker trajectories of the trial loaded in Nexus. Check the filled trajectories in Nexus, then save the trial.

```bash
pyCGM2 NEXUS Gaps -h
```


## Kalman

Gap filling with a Kalman filter ([Burke and Lasenby 2016](https://doi.org/10.1016/j.jbiomech.2016.04.016)).

```bash
pyCGM2 NEXUS Gaps Kalman
pyCGM2 NEXUS Gaps Kalman --markers LASI RASI LKNE
```

`--markers`: markers to fill. Without it, all markers are filled.


## Gloersen

Gap filling with the method of [Gløersen and Federolf 2016](https://doi.org/10.1371/journal.pone.0152616).

```bash
pyCGM2 NEXUS Gaps Gloersen
pyCGM2 NEXUS Gaps Gloersen --markers LASI RASI LKNE
```

`--markers`: markers to fill. Without it, all markers are filled.


## Rigid

Reconstructs **one** marker from three markers of the same segment. The segment is calibrated on a static trial.

```bash
pyCGM2 NEXUS Gaps Rigid --target LKNE --trackingMarkers LTHI LTHAP LTHAD
```

| Argument | Required | Description |
|---|---|---|
| `--target` | yes | marker to reconstruct |
| `--trackingMarkers` | yes | markers of the same segment, separated by spaces |
| `--static` | no | static c3d file. Without it, pyCGM2 looks for a c3d file containing ` Cal ` in its name in the session folder, and asks you to choose if there are several |
| `--begin`, `--last` | no | first and last frames to reconstruct |

API documentation: [Gaps](https://pycgm2.github.io/pyCGM2/Apps/nexus.html#pyCGM2-NEXUS-Gaps).
