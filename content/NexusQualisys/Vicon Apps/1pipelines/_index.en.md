---
title: "The pre-configured pyCGM2 pipeline"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 1
---

![nexusAdvancedPipeline](nexus-pipelineAdvanced.png)

### Overview

`pyCGM2-generate_pyCGM2_Nexus` (or `pyCGM2 NEXUS Install Pipelines`) writes two pipelines in `C:\Users\Public\Documents\Vicon\Nexus2.x\Configurations\Pipelines`:

- `pyCGM2-<environment>-CGM23.Pipeline`: the CGM2.3 pipeline described on this page,
- `pyCGM2-FLOW-<environment>-CGM23.Pipeline`: the operations of the flow workflow (`FLOW Edit`, `FLOW Prepare`, `FLOW Populate`, `FLOW Report`).

`<environment>` is the name of the conda environment that was active when the pipelines were generated. Every pyCGM2 operation of the pipeline runs in this environment. For the import into Nexus, see the [installation instructions]({{< relref "/Installation/vicon nexus" >}}).

{{< notice "tip" >}}
After updating pyCGM2 or creating another environment, run `pyCGM2-generate_pyCGM2_Nexus` again from the new environment and re-import the pipeline.
{{< /notice >}}


### The operations

All operations are unticked by default. Tick the ones you need, then run the pipeline.

| Operation | Type | What it does |
|---|---|---|
| Combined Processing | Vicon | Nexus reconstruction and labelling |
| pyCGM2- Calibration Operation | pyCGM2 | `NEXUS CGM2.3 Calibration -msm`: calibrates the CGM2.3 on the static trial |
| Auto Crop Trial | Vicon | crops the trial |
| Filter Trajectories - Woltring | Vicon | filters the marker trajectories |
| pyCGM2-Gaps-Gloersen Operation | pyCGM2 | `NEXUS Gaps Gloersen`: fills the gaps of all markers |
| pyCGM2-Fitting Operation | pyCGM2 | `NEXUS CGM2.3 Fitting -msm`: fits the CGM2.3 on a gait trial |
| pyCGM2-Events-Zeni | pyCGM2 | `NEXUS Events Zeni`: detects foot strikes and foot offs (kinematic method) |
| pyCGM2-Intell-Events | pyCGM2 | runs IntellEvent (deep learning) to detect foot strikes and foot offs |
| pyCGM2-Plots-Kinematics | pyCGM2 | `NEXUS Plots Kinematics Normalized`: time-normalized kinematics |
| pyCGM2-Plots-Kinetics | pyCGM2 | `NEXUS Plots Kinetics Normalized`: time-normalized kinetics |
| pyCGM2-Edit-EMG | pyCGM2 | `SETTINGS RemoteEmg`: opens the `emg.settings` file of the session |
| pyCGM2-Plots-EMG | pyCGM2 | `NEXUS Plots EMG Temporal`: EMG along the trial |
| Export C3D | Vicon | saves the trial as c3d |

{{< notice "info" >}}
The `-msm` argument of the calibration and fitting operations enables the musculoskeletal computation of the CGM2.3 (muscle-tendon lengths).
{{< /notice >}}


### Typical usage

- **Calibrate a static trial with the CGM2.3**: tick *pyCGM2- Calibration Operation* and *Export C3D*.
- **Fit a gait trial with the CGM2.3**: tick *pyCGM2-Gaps-Gloersen Operation* (to fill gaps), *pyCGM2-Fitting Operation* and *Export C3D*.
- **Detect gait events**: tick *pyCGM2-Events-Zeni* or *pyCGM2-Intell-Events*, then *Export C3D*. Check the events in the Nexus time bar.
- **Plot time-normalized kinematics**: once gait events are set, tick *pyCGM2-Plots-Kinematics*.
- **Plot EMG**: tick *pyCGM2-Edit-EMG* once to set your EMG channels, then *pyCGM2-Plots-EMG* (see [EMG]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/EMG" >}})).


### Inside a pyCGM2 operation

Each pyCGM2 operation is a Nexus *Run Python Operation* with three fields:

- **Python script file**: `pyCGM2/Apps/Commands/rullThemAllCommands.py`, the script behind the `pyCGM2` command.
- **Script arguments**: the arguments of the command, without `pyCGM2`, e.g. `NEXUS CGM2.3 Fitting -msm`. Typing `pyCGM2 NEXUS CGM2.3 Fitting -msm` in the Anaconda Prompt runs exactly the same thing.
- **Environment activation** (*PythonPreScript*): a batch file written in `%APPDATA%\pyCGM2` (e.g. `pyCGM2-5.0rc2-py3.10-pycgm310-NEXUS_activate.bat`) which activates your pyCGM2 environment before the script runs.

The *pyCGM2-Intell-Events* operation is the exception: it calls the script `pyCGM2/Apps/ViconApps/Events/intelleventDetector.py` directly, with no argument.

To change the model or an option, edit the *Script arguments* field. For example:

- `NEXUS CGM1.0 Calibration` and `NEXUS CGM1.0 Fitting` to process the CGM1.0 instead of the CGM2.3,
- `NEXUS CGM2.3 Fitting -msm --proj Proximal` to project the joint moments in the proximal segment,
- `NEXUS Plots Kinematics Normalized -nd Schwartz2008 -ndm Slow` to change the normative dataset.

{{< notice "info" >}}
Advanced Vicon Nexus users can copy the content of these fields into their own pipeline.
{{< /notice >}}

{{< notice "tip" >}}
The arguments of every command are listed on the [argument reference page]({{< relref "/NexusQualisys/Vicon Apps/3argumentReferences" >}}).
{{< /notice >}}
