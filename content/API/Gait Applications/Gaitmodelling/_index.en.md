---
title: "Application of a conventional Gait model"
#date: 2018-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description:
# type dont remove or customize
type :
weight: 1
---

{{< notice "info" >}}
**In short:** this script calibrates the CGM2.1 on a static trial, fits it on a gait trial, then saves the gait trial with the model outputs.
{{< /notice >}}

## What the script does

1. Reads the static and gait c3d files as `btk.Acquisition` instances.
2. Loads the CGM2.1 settings and reads the model options from them (e.g. the `Left flat foot` option).
3. Sets the anthropometric parameters.
4. Calibrates the CGM2.1 on the static trial.
5. Fits the CGM2.1 on the gait trial to get kinematics and kinetics.
6. Exports the CGM2.1 outputs into a new c3d file with the suffix `-modelled.c3d`.

{{< notice "tip" >}}
The same process applies to every CGM: only the input arguments of the calibration and fitting functions change (see the [API documentation](https://pycgm2.github.io/pyCGM2/)).
{{< /notice >}}

## The script

```python
# -*- coding: utf-8 -*-
import os
import pyCGM2
from pyCGM2.Utils import files
from pyCGM2.Tools import btkTools
from pyCGM2.ForcePlates import forceplates
from pyCGM2 import enums
from pyCGM2.Lib.CGM import cgm2_1

LOGGER = pyCGM2.LOGGER


# data
DATA_PATH = "C:\\myPATH\\"
staticFile ="03367_05136_20200604-SBNNN-VDEF-02.c3d" # static trial
trialName = "03367_05136_20200604-GBNNN-VDEF-01.c3d" # gait trial


# setting
settings = files.loadModelSettings(DATA_PATH,"CGM2_1-pyCGM2.settings")

# CGM2.1 CALIBRATION
#-------------------

acqStatic = btkTools.smartReader(DATA_PATH+staticFile) # construct the btk.Acquisition instance

# calibration options from settings
leftFlatFoot = settings["Calibration"]["Left flat foot"]
rightFlatFoot= settings["Calibration"]["Right flat foot"]
headFlat= settings["Calibration"]["Head flat"]
translators = settings["Translators"]
markerDiameter = settings["Global"]["Marker diameter"]
HJC = settings["Calibration"]["HJC"]
pointSuffix = settings["Global"]["Point suffix"]

# anthropometric parameters
required_mp = dict()
required_mp["Bodymass"] = 75.0
required_mp["Height"]= 1750
required_mp["LeftLegLength"] = 800
required_mp["LeftKneeWidth"] = 90
required_mp["RightLegLength"] = 800
required_mp["RightKneeWidth"] = 90
required_mp["LeftAnkleWidth"] = 60
required_mp["RightAnkleWidth"] = 60
required_mp["LeftSoleDelta"] = 0
required_mp["RightSoleDelta"] = 0
required_mp["LeftShoulderOffset"] = 0
required_mp["LeftElbowWidth"] = 0
required_mp["LeftWristWidth"] = 0
required_mp["LeftHandThickness"] = 0
required_mp["RightShoulderOffset"] = 0
required_mp["RightElbowWidth"] = 0
required_mp["RightWristWidth"] = 0
required_mp["RightHandThickness"]= 0

optional_mp = dict()
optional_mp["InterAsisDistance"]= 0
optional_mp["LeftAsisTrocanterDistance"]= 0
optional_mp["LeftTibialTorsion"]= 0
optional_mp["LeftThighRotation"]= 0
optional_mp["LeftShankRotation"]= 0
optional_mp["RightAsisTrocanterDistance"]= 0
optional_mp["RightTibialTorsion"]= 0
optional_mp["RightThighRotation"]= 0
optional_mp["RightShankRotation"]= 0

# calibrate function
model,finalAcqStatic,error = cgm2_1.calibrate(DATA_PATH,
    staticFile,
    translators,
    required_mp,
    optional_mp,
    leftFlatFoot,
    rightFlatFoot,
    headFlat,
    markerDiameter,
    HJC,
    pointSuffix)

# CGM2.1 FITTING
#----------------

# fitting options from settings
momentProjection = enums.enumFromtext(settings["Fitting"]["Moment Projection"],enums.MomentProjection)
pointSuffix = settings["Global"]["Point suffix"]

# force plate assignment
acq = btkTools.smartReader(DATA_PATH+trialName) # btk.Acquisition instance
mfpa = forceplates.matchingFootSideOnForceplate(acq) #detect correct foot contact with a force plate

# fitting function

acqGait,detectAnomaly = cgm2_1.fitting(model,DATA_PATH, trialName,
    translators,
    markerDiameter,
    pointSuffix,
    mfpa,
    momentProjection,
    frameInit= None, frameEnd= None )# acqGait updated with CGM2.1 outputs (kinematics and kinetics)

# EXPORT
# -------
btkTools.smartWriter(acqGait, DATA_PATH+trialName[:-4]+"-modelled.c3d") # save the btk.Acquisition instance as a new c3d with the suffix "-modelled"

```

{{< notice "note" >}}
The script reads the settings of the file `CGM2_1-pyCGM2.settings`. If your data folder does not contain this file, the default file `pyCGM2/Settings/CGM2_1-pyCGM2.settings` is loaded.
{{< /notice >}}

### Next step

[Detect gait events]({{< relref "/API/Gait Applications/gaitEvent" >}}) →
