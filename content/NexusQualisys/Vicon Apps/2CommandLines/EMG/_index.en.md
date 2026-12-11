---
title: "EMG"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 5
---

{{< notice "info" >}}
Before running any command, activate your pyCGM2 environment (`conda activate pycgm310`).
{{< /notice >}}

Like the [gait plots]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/Gait Plots" >}}), the EMG commands plot the EMG of the trial loaded in Nexus or of the trials marked in Eclipse.

```bash
pyCGM2 NEXUS Plots EMG -h
```

| Command | Plot |
|---|---|
| `pyCGM2 NEXUS Plots EMG Temporal` | EMG along the trial loaded in Nexus |
| `pyCGM2 NEXUS Plots EMG Normalized` | time-normalized EMG envelopes (trial loaded in Nexus or *n* trials marked in Eclipse) |
| `pyCGM2 NEXUS Plots EMG Comparison` | comparison of the time-normalized EMG envelopes of two trials marked in Eclipse |

{{< notice "warning" >}}
Except the *Temporal* plot, the EMG commands need gait events. Use `-ige` to ignore them.
{{< /notice >}}


## Preliminary settings

### Label the analog channels

The EMG commands look for analog channels named `EMG1` to `EMG16`. Label your EMG channels in Nexus accordingly:

{{< fig src="nexusEMGconfig.jpg" alt="EMG channels in Nexus" caption="EMG analog channels labelled EMG1 to EMG16 in Nexus." >}}


### Edit the EMG settings of the session

The file `emg.settings` maps each channel to a muscle, a side (`Context`) and a normal activity pattern plotted in the background. To create and edit it, load a trial of the session in Nexus, then type:

```bash
pyCGM2 SETTINGS RemoteEmg
```

This command copies the default `emg.settings` into the session folder (if it is not there yet) and opens it. Without Nexus, a dialog asks for the folder. In the pre-configured pipeline, the same command is the *pyCGM2-Edit-EMG* operation.

The default configuration is:

| EMG channel | Muscle | Side |
|:-------------:|:-----------------:|:-------:|
| EMG1 | rectus femoris (RECFEM) | Left |
| EMG2 | rectus femoris (RECFEM) | Right |
| EMG3 | vastus lateralis (VASLAT) | Left |
| EMG4 | vastus lateralis (VASLAT) | Right |
| EMG5 | semitendinosus (SEMITE) | Left |
| EMG6 | semitendinosus (SEMITE) | Right |
| EMG7 | tibialis anterior (TIBANT) | Left |
| EMG8 | tibialis anterior (TIBANT) | Right |
| EMG9 | soleus (SOLEUS) | Left |
| EMG10 | soleus (SOLEUS) | Right |
| EMG11 to EMG16 | not set | |

The list of available normal activity patterns is given at the top of `emg.settings`.


## Options

| Argument | Commands | Description |
|---|---|---|
| `-bpf`, `--BandpassFrequencies` | all | bandpass filter frequencies, e.g. `-bpf 20 200` |
| `-elf`, `--EnvelopLowpassFrequency` | all | cut-off frequency of the low-pass filter of the envelope |
| `-r`, `--raw` | Temporal | plot the non-rectified signal |
| `-ina`, `--ignoreNormalActivity` | Temporal | do not plot the normal activity in the background |
| `-c`, `--consistency` | Normalized, Comparison | plot all cycles instead of the mean and standard deviation |
| `-ige`, `--ignoreGaitEvent` | Normalized, Comparison | ignore the gait events |

```bash
pyCGM2 NEXUS Plots EMG Temporal -r -bpf 20 200
pyCGM2 NEXUS Plots EMG Normalized -c -bpf 20 200 -elf 6
```

API documentation: [EMG](https://pycgm2.github.io/pyCGM2/Apps/nexus.html#pyCGM2-NEXUS-Plots-EMG).
