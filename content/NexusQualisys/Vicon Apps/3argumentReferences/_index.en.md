---
title: "Input argument references"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 3
---

{{< notice "info" >}}
<strong>This page is a summary.</strong> It gathers the main elements of the <a href="https://pycgm2.github.io/pyCGM2/Apps/nexus.html#nexus-section">NEXUS sub-command page of the pyCGM2 API documentation</a>, which details every command and argument and is generated from the code. If this page and the API documentation differ, the <a href="https://pycgm2.github.io/pyCGM2/Apps/nexus.html#nexus-section">API documentation</a> is the reference.
{{< /notice >}}

This page lists the arguments of the `pyCGM2 NEXUS` commands of pyCGM2 5.0rc2. The same arguments are typed in the *Script arguments* field of a [pipeline operation]({{< relref "/NexusQualisys/Vicon Apps/1pipelines" >}}), without `pyCGM2`.

Add `-h` to any command to display its arguments (e.g. `pyCGM2 NEXUS CGM2.3 Fitting -h`).

Arguments without a value (flags) are noted *flag*. When no default is given, the value comes from the setting file of the model (see the [FAQ]({{< relref "/faq/2.technical/3.cgmDefaultSettings" >}})).


{{< cards >}}
{{< card icon="ti-layers" title="CGM" link="#cgm" more="Go" >}}Calibration, Fitting, CGM2.6.{{< /card >}}
{{< card icon="ti-flag-alt" title="Events" link="#events" more="Go" >}}Zeni, Oconnor, Intellevent.{{< /card >}}
{{< card icon="ti-paint-bucket" title="Gaps" link="#gaps" more="Go" >}}Kalman, Gloersen, Rigid.{{< /card >}}
{{< card icon="ti-bar-chart" title="Plots" link="#plots" more="Go" >}}Temporal, normalized, comparison, STP, MAP, EMG.{{< /card >}}
{{< card icon="ti-more-alt" title="Other commands" link="#other-commands" more="Go" >}}System DeviceDetails.{{< /card >}}
{{< /cards >}}

## CGM

### Calibration

`pyCGM2 NEXUS CGMx.x Calibration`, with `CGMx.x` = `CGM1.0`, `CGM1.1`, `CGM2.1`, `CGM2.2`, `CGM2.3`, `CGM2.4` or `CGM2.5`.

| CGM | Long option | Short | Value | Description |
|---|---|---|---|---|
| all | `--leftFlatFoot` | `-l` | `0` or `1` | left flat foot option |
| all | `--rightFlatFoot` | `-r` | `0` or `1` | right flat foot option |
| all | `--headFlat` | `-hf` | `0` or `1` | head flat option |
| all | `--markerDiameter` | `-md` | mm | marker diameter |
| all | `--pointSuffix` | `-ps` | text | suffix of the model outputs |
| all | `--check` | | flag | use the model name (e.g. `cgm1`) as suffix of the model outputs |
| all | `--resetMP` | | flag | reset the optional anthropometric parameters |
| all | `--forceMP` | | flag | force the use of the anthropometric offsets to compute the knee and ankle joint centres |
| all | `--anomalyException` | `-ae` | flag | stop with an error if an anomaly is detected |
| all | `--offline` | | `SUBJECT STATIC.c3d` | process a c3d file without Nexus |
| CGM2.1+ | `--forceLHJC` | | `x y z` | position of the left hip joint centre in the pelvic coordinate system |
| CGM2.1+ | `--forceRHJC` | | `x y z` | position of the right hip joint centre in the pelvic coordinate system |
| CGM2.2, CGM2.3 | `--musculoSkeletalModel` | `-msm` | flag | enable the musculoskeletal computation |
| CGM2.2+ | `--noIk` | | flag | disable the inverse kinematics |

**Examples**

```bash
pyCGM2 NEXUS CGM1.0 Calibration -l 0 -r 1 -md 16 --check
```
=> disables the left flat foot option, keeps the right one, uses 16 mm markers and suffixes the model outputs with *cgm1*.

```bash
pyCGM2 NEXUS CGM2.1 Calibration --forceLHJC 30 50 60
```
=> places the left hip joint centre at (30, 50, 60) in the pelvic coordinate system.


### Fitting

`pyCGM2 NEXUS CGMx.x Fitting`, with `CGMx.x` = `CGM1.0` to `CGM2.5`.

| CGM | Long option | Short | Value | Description |
|---|---|---|---|---|
| all | `--markerDiameter` | `-md` | mm | marker diameter |
| all | `--pointSuffix` | `-ps` | text | suffix of the model outputs |
| all | `--check` | | flag | use the model name as suffix of the model outputs |
| all | `--anomalyException` | `-ae` | flag | stop with an error if an anomaly is detected |
| all | `--frameInit` | `-fi` | frame | first frame to process |
| all | `--frameEnd` | `-fe` | frame | last frame to process |
| all | `--offline` | | `SUBJECT GAIT.c3d MFPA` | process a c3d file without Nexus (MFPA: force plate assignment, e.g. `LRX`) |
| all | `--c3d` | `-c3d` | file | read this c3d file instead of the Nexus API (save the trial first) |
| all | `--proj` | | `Distal`, `Proximal`, `Global`, `JCS` (CGM1.1+) | segment in which the joint moments are projected |
| CGM2.2, CGM2.3 | `--musculoSkeletalModel` | `-msm` | flag | enable the musculoskeletal computation |
| CGM2.2+ | `--accuracy` | `-a` | number | accuracy of the inverse kinematics |
| CGM2.2+ | `--noIk` | | flag | disable the inverse kinematics |

**Example**

```bash
pyCGM2 NEXUS CGM1.0 Fitting -md 16 --proj Proximal -ps test
```
=> uses 16 mm markers, projects the joint moments in the proximal segment and suffixes the model outputs with *test*.


### CGM2.6

`pyCGM2 NEXUS CGM2.6 SARA` and `pyCGM2 NEXUS CGM2.6 2DOF` share the same arguments.

| Long option | Short | Value | Description |
|---|---|---|---|
| `--side` | `-s` | `Left` or `Right` | side of the knee to calibrate |
| `--frameInit` | `-fi` | frame | first frame to process |
| `--frameEnd` | `-fe` | frame | last frame to process |

```bash
pyCGM2 NEXUS CGM2.6 SARA -s Right -fi 300 -fe 600
```
=> calibrates the right knee from frame 300 to frame 600.


## Events

### Zeni

| Long option | Short | Value | Description |
|---|---|---|---|
| `--footStrikeOffset` | `-fso` | frames | offset added to every foot strike, both sides |
| `--footOffOffset` | `-foo` | frames | offset added to every foot off, both sides |

```bash
pyCGM2 NEXUS Events Zeni -fso 5
```

### Oconnor and Intellevent

No argument.

```bash
pyCGM2 NEXUS Events Oconnor
pyCGM2 NEXUS Events Intellevent
```


## Gaps

### Kalman and Gloersen

| Long option | Value | Description |
|---|---|---|
| `--markers` | marker names | markers to fill (default: all markers) |

```bash
pyCGM2 NEXUS Gaps Kalman
pyCGM2 NEXUS Gaps Gloersen --markers LASI RASI LKNE
```
=> fills the gaps of all markers with the Kalman method, then only those of LASI, RASI and LKNE with the Gloersen method.

### Rigid

| Long option | Value | Description |
|---|---|---|
| `--target` | marker name | **required**: marker to reconstruct |
| `--trackingMarkers` | marker names | **required**: markers of the same segment |
| `--static` | file | static c3d file (default: the ` Cal ` c3d file of the session folder) |
| `--begin` | frame | first frame |
| `--last` | frame | last frame |

```bash
pyCGM2 NEXUS Gaps Rigid --target LKNE --trackingMarkers LTHI LTHAP LTHAD --static "static Cal 01.c3d"
```


## Plots

A plot command is built as `pyCGM2 NEXUS Plots <quantity> <representation>`:

- **quantity**: `Kinematics`, `Kinetics`, `Reaction` (ground reaction forces) or `EMG`,
- **representation**:
  - `Temporal`: the quantity along the whole trial loaded in Nexus, frame by frame (no gait event needed),
  - `Normalized`: the quantity cut into gait cycles and normalized from 0 to 100 % of the cycle (trial loaded in Nexus or trials marked in Eclipse),
  - `Comparison`: the time-normalized cycles of two trials marked in Eclipse, superimposed.

| Quantity | Temporal | Normalized | Comparison |
|---|:---:|:---:|:---:|
| `Kinematics` | ✓ | ✓ | ✓ |
| `Kinetics` | ✓ | ✓ | ✓ |
| `Reaction` | ✓ | ✓ | ✓ |
| `EMG` | ✓ | ✓ | ✓ |

Two other plots summarize the gait cycles: `STP` (spatio-temporal parameters) and `Kinematics MAP` (Movement Analysis Profile).

{{< notice "warning" >}}
`Normalized`, `Comparison`, `STP` and `MAP` need gait events.
{{< /notice >}}


### Temporal plots

```bash
pyCGM2 NEXUS Plots Kinematics Temporal
pyCGM2 NEXUS Plots Kinetics Temporal
pyCGM2 NEXUS Plots Reaction Temporal -ps test
```

Plot the quantity along the trial loaded in Nexus. The last line plots the ground reaction forces of the model outputs suffixed *test*.

| Long option | Short | Value | Description |
|---|---|---|---|
| `--pointSuffix` | `-ps` | text | plot the model outputs with this suffix |


### Time-normalized plots

```bash
pyCGM2 NEXUS Plots Kinematics Normalized
pyCGM2 NEXUS Plots Kinetics Normalized
pyCGM2 NEXUS Plots Kinematics Normalized -c -ps test -nd Schwartz2008 -ndm VerySlow
```

Plot the gait cycles normalized from 0 to 100 %, with the mean and standard deviation of the cycles, and a normative dataset in the background. The last line plots all cycles of the model outputs suffixed *test*, with the *VerySlow* modality of the Schwartz2008 dataset.

| Long option | Short | Value | Default | Description |
|---|---|---|---|---|
| `--normativeData` | `-nd` | `Schwartz2008` or `Pinzone2014` | `Schwartz2008` | normative dataset |
| `--normativeDataModality` | `-ndm` | Schwartz2008: `VerySlow`, `Slow`, `Free`, `Fast`, `VeryFast` - Pinzone2014: `CentreOne`, `CentreTwo` | `Free` | modality of the normative dataset |
| `--pointSuffix` | `-ps` | text | | plot the model outputs with this suffix |
| `--consistency` | `-c` | flag | | plot all cycles instead of the mean and standard deviation |


### Comparison plots

```bash
pyCGM2 NEXUS Plots Kinematics Comparison
pyCGM2 NEXUS Plots Kinetics Comparison -c
```

Superimpose the time-normalized cycles of the **two trials marked in Eclipse**, to compare two conditions (e.g. barefoot and with orthoses). The second line plots all cycles of both trials.

The arguments are the same as for the time-normalized plots (`-nd`, `-ndm`, `-ps`, `-c`).


### Spatio-temporal parameters and MAP

```bash
pyCGM2 NEXUS Plots STP
pyCGM2 NEXUS Plots Kinematics MAP -nd Schwartz2008 -ndm Free
```

`STP` plots the spatio-temporal parameters (speed, cadence, stride length...). `Kinematics MAP` plots the Movement Analysis Profile against the normative dataset.

| Long option | Short | Value | Commands | Description |
|---|---|---|---|---|
| `--pointSuffix` | `-ps` | text | STP, MAP | plot the model outputs with this suffix |
| `--normativeData` | `-nd` | `Schwartz2008` or `Pinzone2014` | MAP | normative dataset (default: `Schwartz2008`) |
| `--normativeDataModality` | `-ndm` | see above | MAP | modality of the normative dataset (default: `Free`) |


### EMG

```bash
pyCGM2 NEXUS Plots EMG Temporal -r -bpf 20 200
pyCGM2 NEXUS Plots EMG Normalized -c -bpf 20 200 -elf 6
pyCGM2 NEXUS Plots EMG Comparison
```

The same three representations apply to EMG: raw or rectified signal along the trial (`Temporal`), envelopes over the gait cycle (`Normalized`), envelopes of two trials (`Comparison`). The first line plots the non-rectified signal with a 20-200 Hz bandpass filter; the second plots all cycles with a 20-200 Hz bandpass filter and a 6 Hz envelope. EMG channels must be set first (see [EMG]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/EMG" >}})).

| Long option | Short | Value | Commands | Description |
|---|---|---|---|---|
| `--BandpassFrequencies` | `-bpf` | `low high` (Hz) | all | bandpass filter |
| `--EnvelopLowpassFrequency` | `-elf` | Hz | all | cut-off frequency of the envelope |
| `--raw` | `-r` | flag | Temporal | non-rectified signal |
| `--ignoreNormalActivity` | `-ina` | flag | Temporal | do not plot the normal activity |
| `--consistency` | `-c` | flag | Normalized, Comparison | plot all cycles |
| `--ignoreGaitEvent` | `-ige` | flag | Normalized, Comparison | ignore the gait events |


## Other commands

| Command | Arguments | Description |
|---|---|---|
| `pyCGM2 NEXUS System DeviceDetails` | none | shows the devices of the Nexus trial |
