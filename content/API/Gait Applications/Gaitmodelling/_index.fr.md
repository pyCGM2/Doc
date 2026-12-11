---
title: "Appliquer un Conventional Gait Model"
#date: 2018-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description:
# type dont remove or customize
type :
weight: 1
---

{{< notice "info" >}}
**En bref :** ce script calibre le CGM2.1 sur un essai statique, l'applique à un essai de marche, puis enregistre l'essai de marche avec les sorties du modèle.
{{< /notice >}}

## Ce que fait le script

1. Lit les fichiers c3d statique et de marche comme instances `btk.Acquisition`.
2. Charge les réglages du CGM2.1 et en extrait les options du modèle (par ex. l'option `Left flat foot`).
3. Définit les paramètres anthropométriques.
4. Calibre le CGM2.1 sur l'essai statique.
5. Applique le CGM2.1 à l'essai de marche (fitting) pour obtenir la cinématique et la cinétique.
6. Exporte les sorties du CGM2.1 dans un nouveau fichier c3d suffixé `-modelled.c3d`.

{{< notice "tip" >}}
Le même processus s'applique à tous les CGM : seuls les arguments d'entrée des fonctions de calibration et de fitting changent (voir la [documentation de l'API](https://pycgm2.github.io/pyCGM2/)).
{{< /notice >}}

## Le script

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


# données
DATA_PATH = "C:\\myPATH\\"
staticFile ="03367_05136_20200604-SBNNN-VDEF-02.c3d" # essai statique
trialName = "03367_05136_20200604-GBNNN-VDEF-01.c3d" # essai de marche


# réglages
settings = files.loadModelSettings(DATA_PATH,"CGM2_1-pyCGM2.settings")

# CALIBRATION DU CGM2.1
#----------------------

acqStatic = btkTools.smartReader(DATA_PATH+staticFile) # construit l'instance btk.Acquisition

# options de calibration issues des réglages
leftFlatFoot = settings["Calibration"]["Left flat foot"]
rightFlatFoot= settings["Calibration"]["Right flat foot"]
headFlat= settings["Calibration"]["Head flat"]
translators = settings["Translators"]
markerDiameter = settings["Global"]["Marker diameter"]
HJC = settings["Calibration"]["HJC"]
pointSuffix = settings["Global"]["Point suffix"]

# paramètres anthropométriques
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

# fonction de calibration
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

# FITTING DU CGM2.1
#------------------

# options de fitting issues des réglages
momentProjection = enums.enumFromtext(settings["Fitting"]["Moment Projection"],enums.MomentProjection)
pointSuffix = settings["Global"]["Point suffix"]

# affectation des plateformes de force
acq = btkTools.smartReader(DATA_PATH+trialName) # instance btk.Acquisition
mfpa = forceplates.matchingFootSideOnForceplate(acq) # détecte quel pied contacte chaque plateforme

# fonction de fitting

acqGait,detectAnomaly = cgm2_1.fitting(model,DATA_PATH, trialName,
    translators,
    markerDiameter,
    pointSuffix,
    mfpa,
    momentProjection,
    frameInit= None, frameEnd= None )# acqGait mis à jour avec les sorties du CGM2.1 (cinématique et cinétique)

# EXPORT
# -------
btkTools.smartWriter(acqGait, DATA_PATH+trialName[:-4]+"-modelled.c3d") # enregistre l'instance btk.Acquisition dans un nouveau c3d suffixé "-modelled"

```

{{< notice "note" >}}
Le script lit les réglages dans le fichier `CGM2_1-pyCGM2.settings`. Si votre dossier de données ne contient pas ce fichier, le fichier par défaut `pyCGM2/Settings/CGM2_1-pyCGM2.settings` est chargé.
{{< /notice >}}

### Étape suivante

[Détecter les événements de marche]({{< relref "/API/Gait Applications/gaitEvent" >}}) →
