---
title: "Process your gait data"
#date: 2018-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description:
# type dont remove or customize
type :
weight: 2
---

{{< notice "info" >}}
**In short:** from c3d files containing **CGM outputs** and **gait events**, `analysis.makeAnalysis` builds an `analysis` instance. The plot and export functions take this instance as input.
{{< /notice >}}

An `analysis` instance holds the time-normalized results of one condition (e.g. barefoot spontaneous gait, fast gait with shoes...): spatio-temporal parameters, kinematics, kinetics and EMG envelopes.

## Basic process

```python
from pyCGM2.Report import normativeDatasets
from pyCGM2.Lib import analysis
from pyCGM2.Lib import plot

# data
DATA_PATH = "C:\\myPATH\\"
modelledFilenames = ["gait Trial 01.c3d", "gait Trial 02.c3d"] # two gait trials with gait events and CGM outputs

analysisInstance = analysis.makeAnalysis(DATA_PATH, modelledFilenames,
                                          emgChannels=None) # construction of the analysis instance
normativeDataset = normativeDatasets.NormativeData("Schwartz2008","Free") # selected normative dataset

# plots
plot.plot_DescriptiveKinematic(DATA_PATH,analysisInstance,"LowerLimb",normativeDataset)
plot.plot_DescriptiveKinetic(DATA_PATH,analysisInstance,"LowerLimb",normativeDataset)
plot.plot_spatioTemporal(DATA_PATH,analysisInstance)

# export as spreadsheet
analysis.exportAnalysis(analysisInstance,DATA_PATH,"spreadsheet")
```

The script:

1. time-normalizes all model outputs of the two trials (kinematics and kinetics) and returns an `analysis` instance,
2. plots the kinematics, the kinetics and the spatio-temporal parameters, with the Schwartz 2008 normative dataset in the background,
3. exports the results to an Excel spreadsheet.

{{< notice "tip" >}}
`emgChannels=None` skips the EMG. To include it, see [Work with EMG]({{< relref "/API/Gait Applications/GaitEmg" >}}).
{{< /notice >}}

## Advanced use

### Add metadata

Information about the subject, the experiment or the model is given as simple dictionaries. Each entry appears as a column in every sheet of the exported spreadsheet.

```python
analysisInstance = analysis.makeAnalysis(DATA_PATH,
                    modelledFilenames,
                    emgChannels= None,
                    subjectInfo={"Name":"Hannibal"},
                    experimentalInfo={"Context":"Post-Toxin"},
                    modelInfo={"model":"CGM"},
                    )
```

### Process specific model outputs

Instead of time-normalizing all CGM outputs, the code below processes only some kinematic and kinetic outputs.

```python
analysisInstance = analysis.makeAnalysis(DATA_PATH,
                    modelledFilenames,
                    kinematicLabelsDict = {"Left":["LHipAngles","LKneeAngles"],"Right":["RHipAngles","RKneeAngles"]},
                    kineticLabelsDict   = {"Left":["LHipMoment","LKneePower"],"Right":["RHipMoment","RKneePower"]},
                    emgChannels = None,
                    subjectInfo={"Name":"Hannibal"},
                    experimentalInfo={"Context":"Post-Toxin"},
                    modelInfo={"model":"CGM"},
                    )
```

`kinematicLabelsDict` and `kineticLabelsDict` have two keys, `Left` and `Right`, which set the gait events used to time-normalize each output:

| Key | Kinematic outputs | Kinetic outputs | Normalized with |
|---|---|---|---|
| `Left` | `LHipAngles`, `LKneeAngles` | `LHipMoment`, `LKneePower` | left gait events |
| `Right` | `RHipAngles`, `RKneeAngles` | `RHipMoment`, `RKneePower` | right gait events |

### Use different c3d files for each output

A gait analyst may need to compute the spatio-temporal parameters, the kinematics and the kinetics from different trials. Set the file list to `None` and give one list per output:

```python
analysisInstance = analysis.makeAnalysis(DATA_PATH,
                    None,
                    kinematicLabelsDict = {"Left":["LHipAngles","LKneeAngles"],"Right":["RHipAngles","RKneeAngles"]},
                    kineticLabelsDict   = {"Left":["LHipMoment","LKneePower"],"Right":["RHipMoment","RKneePower"]},
                    emgChannels = None,
                    subjectInfo={"Name":"Hannibal"},
                    experimentalInfo={"Context":"Post-Toxin"},
                    modelInfo={"model":"CGM"},
                    pstfilenames = ["Gait1.c3d","Gait2.c3d"],
                    kinematicfilenames = ["Gait3.c3d","Gait4.c3d"],
                    kineticfilenames = ["Gait5.c3d","Gait6.c3d"]
                    )
```

| Keyword argument | Results | Files in the example |
|---|---|---|
| `pstfilenames` | spatio-temporal parameters | `Gait1.c3d`, `Gait2.c3d` |
| `kinematicfilenames` | kinematics | `Gait3.c3d`, `Gait4.c3d` |
| `kineticfilenames` | kinetics | `Gait5.c3d`, `Gait6.c3d` |
| `emgfilenames` | EMG envelopes | (not used) |

### Next step

[Work with EMG]({{< relref "/API/Gait Applications/GaitEmg" >}}) →
