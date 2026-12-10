---
title: "Events"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 2
---


{{< notice "info" >}}
Before running any command, activate your pyCGM2 environment (`conda activate pycgm310`) and load the gait trial in Nexus.
{{< /notice >}}

Three methods detect the foot strikes and foot offs of the trial loaded in Nexus. The events are written in the Nexus time bar: check them, correct them by hand if needed, then save the trial.

```bash
pyCGM2 NEXUS Events -h
```

| Command | Method | Required markers |
|---|---|---|
| `pyCGM2 NEXUS Events Zeni` | kinematic ([Zeni et al. 2008](https://doi.org/10.1016/j.gaitpost.2007.07.007)) | LPSI, RPSI, LHEE, LTOE, RHEE, RTOE |
| `pyCGM2 NEXUS Events Oconnor` | kinematic ([O'Connor et al. 2007](https://doi.org/10.1016/j.gaitpost.2006.05.016)) | LHEE, LTOE, RHEE, RTOE |
| `pyCGM2 NEXUS Events Intellevent` | deep learning ([Dumphart et al. 2023](https://doi.org/10.1371/journal.pone.0288555)) | LHEE, LTOE, RHEE, RTOE |


## Zeni

```bash
pyCGM2 NEXUS Events Zeni
```

Two arguments shift all detected events by a fixed number of frames, on both sides:

- `-fso`, `--footStrikeOffset`: foot strike offset,
- `-foo`, `--footOffOffset`: foot off offset.

```bash
pyCGM2 NEXUS Events Zeni -fso 5
```
=> adds 5 frames to every detected foot strike.


## O'Connor

```bash
pyCGM2 NEXUS Events Oconnor
```

No argument.


## IntellEvent

```bash
pyCGM2 NEXUS Events Intellevent
```

No argument. IntellEvent uses pre-trained deep learning models.

API documentation: [Events](https://pycgm2.github.io/pyCGM2/Apps/nexus.html#pyCGM2-NEXUS-Events).
