---
title: "Command-lines"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 2
---

The command line runs the same operations as the Nexus pipeline. It is convenient to test options, to process a trial step by step, or to automate a workflow.

The commands act on the trial **loaded in Nexus** and on the **active subject**: Nexus must be open.

{{< cards >}}
{{< card icon="ti-layers" title="CGM" link="/NexusQualisys/Vicon Apps/2CommandLines/CGM" >}}Calibrate and fit the CGM1.0 to CGM2.6.{{< /card >}}
{{< card icon="ti-flag-alt" title="Events" link="/NexusQualisys/Vicon Apps/2CommandLines/Events" >}}Detect foot strikes and foot offs.{{< /card >}}
{{< card icon="ti-paint-bucket" title="Gaps filling" link="/NexusQualisys/Vicon Apps/2CommandLines/Gaps" >}}Fill the gaps of marker trajectories.{{< /card >}}
{{< card icon="ti-bar-chart" title="Gait Plots" link="/NexusQualisys/Vicon Apps/2CommandLines/Gait Plots" >}}Kinematics, kinetics, STP, MAP.{{< /card >}}
{{< card icon="ti-pulse" title="EMG" link="/NexusQualisys/Vicon Apps/2CommandLines/EMG" >}}Temporal, normalized and compared EMG.{{< /card >}}
{{< card icon="ti-list" title="Argument reference" link="/NexusQualisys/Vicon Apps/3argumentReferences" >}}The arguments of every command.{{< /card >}}
{{< /cards >}}

## Getting started

1. Open Nexus and load your static trial.
2. Open the **Anaconda Prompt** and activate your pyCGM2 environment:
   ```bash
   conda activate pycgm310
   ```
3. Calibrate the CGM1.0 on the static trial:
   ```bash
   pyCGM2 NEXUS CGM1.0 Calibration
   ```
4. Load a gait trial in Nexus, fit the CGM1.0, detect the gait events and plot the time-normalized kinematics:
   ```bash
   pyCGM2 NEXUS CGM1.0 Fitting
   pyCGM2 NEXUS Events Zeni
   pyCGM2 NEXUS Plots Kinematics Normalized
   ```

The video below shows these steps. It was recorded with an earlier version, which used `pyCGM2.exe` and an environment named `pycgm39`: the commands are unchanged.

{{< youtube tOKeB5vLhe4 >}}

## Commands

To list the commands for Nexus, type:

```bash
pyCGM2 NEXUS -h
```

| Command | Sub-commands | Page |
|---|---|---|
| `CGM1.0`, `CGM1.1`, `CGM2.1` ... `CGM2.5` | `Calibration`, `Fitting` | [CGM]({{< relref "CGM" >}}) |
| `CGM2.6` | `2DOF`, `SARA` | [CGM]({{< relref "CGM" >}}) |
| `Events` | `Zeni`, `Oconnor`, `Intellevent` | [Events]({{< relref "Events" >}}) |
| `Gaps` | `Kalman`, `Gloersen`, `Rigid` | [Gaps filling]({{< relref "Gaps" >}}) |
| `Plots` | `STP`, `Kinematics`, `Kinetics`, `Reaction` | [Gait Plots]({{< relref "Gait Plots" >}}) |
| `Plots EMG` | `Temporal`, `Normalized`, `Comparison` | [EMG]({{< relref "EMG" >}}) |
| `System` | `DeviceDetails` | shows the devices of the Nexus trial |
| `Install` | `Pipelines` | writes the pyCGM2 Nexus pipelines again (same as `pyCGM2-generate_pyCGM2_Nexus`) |

Add `-h` to any command to list its arguments, e.g. `pyCGM2 NEXUS CGM2.3 Fitting -h`. All arguments are gathered on the [argument reference page]({{< relref "../3argumentReferences" >}}) and in the [API documentation](https://pycgm2.github.io/pyCGM2/Apps/nexus.html).
