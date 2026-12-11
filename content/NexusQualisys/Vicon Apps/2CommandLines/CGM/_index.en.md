---
title: "CGM"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 1
---

{{< notice "info" >}}
Before running any command, activate your pyCGM2 environment (`conda activate pycgm310`) and load the trial in Nexus.
{{< /notice >}}


Running a CGM in Nexus is a **two-step process**: first **calibrate** the model on the static trial, then **fit** the model on each gait trial.

{{< notice "info" >}}
For Vicon Plug-in Gait users, *Calibration* and *Fitting* are the equivalents of *Process static Plug-in Gait model* and *Process dynamic Plug-in Gait model*.
{{< /notice >}}

See the [CGM pages]({{< ref "CGM" >}}) for the details of each model.

CGM1.0 to CGM2.5 share the same commands. The CGM2.6 adds a functional knee calibration between the two steps.


## CGM1.0 to CGM2.5

<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid align="left" theme="neutral" >}}
flowchart LR
  subgraph Calibration
    id11[Load a static trial into Nexus]
    id12[pyCGM2 NEXUS CGMx.x Calibration]
  end

  subgraph Fitting
    id21[Load a gait trial into Nexus]
    id22[pyCGM2 NEXUS CGMx.x Fitting]
  end

  id11-->id12
  id21-->id22
  Calibration--->Fitting
{{< /mermaid >}}

</div>


### Calibration

{{< notice "warning" >}}
The calibration does not accept gaps: crop the static trial or fill its gaps first.
{{< /notice >}}

```bash
pyCGM2 NEXUS CGM1.0 Calibration
pyCGM2 NEXUS CGM1.1 Calibration
pyCGM2 NEXUS CGM2.1 Calibration
pyCGM2 NEXUS CGM2.2 Calibration
pyCGM2 NEXUS CGM2.3 Calibration
pyCGM2 NEXUS CGM2.4 Calibration
pyCGM2 NEXUS CGM2.5 Calibration
```

<div class="notices warning">
  <p><strong>By default, the calibration:</strong></p>
  <ul>
  <li>aligns the longitudinal foot axis with the ground (<i>flat foot</i> option, familiar to Plug-in Gait users: the heel marker is moved to the height of the toe marker),</li>
  <li>aligns the medio-lateral axis of the head with the ground (<i>head flat</i> option),</li>
  <li>uses a 14 mm marker diameter.</li>
  </ul>
</div>

The main options:

- `-l 0` / `-r 0`: disable the left / right flat foot option,
- `-md 16`: 16 mm markers,
- `--forceLHJC x y z` / `--forceRHJC x y z` (CGM2.1+): force the hip joint centre position in the pelvic coordinate system,
- `-msm` (CGM2.2, CGM2.3): enable the musculoskeletal computation,
- `--noIk` (CGM2.2+): disable the inverse kinematics,
- `--offline SUBJECT STATIC.c3d`: process a c3d file without Nexus.

```bash
pyCGM2 NEXUS CGM2.3 Calibration -l 0 -md 16 -msm
```


### Fitting

```bash
pyCGM2 NEXUS CGM1.0 Fitting
pyCGM2 NEXUS CGM1.1 Fitting
pyCGM2 NEXUS CGM2.1 Fitting
pyCGM2 NEXUS CGM2.2 Fitting
pyCGM2 NEXUS CGM2.3 Fitting
pyCGM2 NEXUS CGM2.4 Fitting
pyCGM2 NEXUS CGM2.5 Fitting
```

<div class="notices warning">
  <p><strong>By default:</strong></p>
  <ul>
  <li>like the Plug-in Gait, the CGM1.0 projects the joint moments in the distal segment,</li>
  <li>the CGM1.1 to CGM2.5 project the joint moments in the joint coordinate system (JCS).</li>
  </ul>
</div>

The main options:

- `--proj Distal|Proximal|Global` (and `JCS` for CGM1.1+): segment in which the joint moments are projected,
- `-fi` / `-fe`: first and last frames to process,
- `-c3d FILE`: read the saved c3d file instead of the Nexus API (save the trial first),
- `-a`: accuracy of the inverse kinematics (CGM2.2+),
- `-msm` (CGM2.2, CGM2.3): enable the musculoskeletal computation.

```bash
pyCGM2 NEXUS CGM2.3 Fitting -msm --proj Proximal
```

{{< notice "tip" >}}
Use the same marker diameter (`-md`) and suffix (`-ps`) for the calibration and the fitting. Default settings can also be changed in the setting files, see the [FAQ]({{< relref "/faq/2.technical/3.cgmDefaultSettings" >}}).
{{< /notice >}}

All arguments: [argument reference]({{< relref "/NexusQualisys/Vicon Apps/3argumentReferences#cgm" >}}) or [API documentation](https://pycgm2.github.io/pyCGM2/Apps/nexus.html#pyCGM2-NEXUS-CGM1.0).


## CGM2.6

The CGM2.6 refines the knee joint axis of a CGM2.3 (or later) model with a **functional knee calibration**.

{{< notice "warning" >}}
We recommend recording a left and a right functional knee calibration trial separately.
{{< /notice >}}

<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid align="left" theme="neutral" >}}
flowchart LR
  subgraph Calibration
    id11[Load a static trial into Nexus]
    id12[pyCGM2 NEXUS CGM2.3 Calibration]
  end

  subgraph KneeCalibration
    id21[Load the left knee functional trial]
    id22[pyCGM2 NEXUS CGM2.6 SARA -s Left]
    id23[Load the right knee functional trial]
    id24[pyCGM2 NEXUS CGM2.6 SARA -s Right]
  end

  subgraph Fitting
    id31[Load a gait trial into Nexus]
    id32[pyCGM2 NEXUS CGM2.3 Fitting]
  end

  id11-->id12
  Calibration--->KneeCalibration
  id21-->id22
  id22-->id23
  id23-->id24
  KneeCalibration--->Fitting
  id31-->id32
{{< /mermaid >}}

</div>

```bash
pyCGM2 NEXUS CGM2.6 SARA -s Left
pyCGM2 NEXUS CGM2.6 2DOF -s Right -fi 300 -fe 600
```

*SARA* and *2DOF* refer to the methods of [Ehrig et al. 2007](https://doi.org/10.1016/j.jbiomech.2006.10.026) and [Baker et al. 1999](https://doi.org/10.1016/S0167-9457%2899%2900027-5). Both take `-s` (side: `Left` or `Right`), `-fi` and `-fe` (first and last frames).

All arguments: [argument reference]({{< relref "/NexusQualisys/Vicon Apps/3argumentReferences#cgm26" >}}) or [API documentation](https://pycgm2.github.io/pyCGM2/Apps/nexus.html#pyCGM2-NEXUS-CGM2.6).
