---
title: "Traiter vos données de marche"
#date: 2018-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description:
# type dont remove or customize
type :
weight: 2
---

{{< notice "info" >}}
**En bref :** à partir de fichiers c3d contenant les **sorties d'un CGM** et les **événements de marche**, `analysis.makeAnalysis` construit une instance `analysis`. Les fonctions de graphiques et d'export prennent cette instance en entrée.
{{< /notice >}}

Une instance `analysis` contient les résultats normalisés sur le cycle d'une condition (par ex. marche spontanée pieds nus, marche rapide avec chaussures...) : paramètres spatio-temporels, cinématique, cinétique et enveloppes EMG.

## Traitement de base

```python
from pyCGM2.Report import normativeDatasets
from pyCGM2.Lib import analysis
from pyCGM2.Lib import plot

# données
DATA_PATH = "C:\\myPATH\\"
modelledFilenames = ["gait Trial 01.c3d", "gait Trial 02.c3d"] # deux essais de marche avec événements et sorties du CGM

analysisInstance = analysis.makeAnalysis(DATA_PATH, modelledFilenames,
                                          emgChannels=None) # construction de l'instance analysis
normativeDataset = normativeDatasets.NormativeData("Schwartz2008","Free") # données normatives choisies

# graphiques
plot.plot_DescriptiveKinematic(DATA_PATH,analysisInstance,"LowerLimb",normativeDataset)
plot.plot_DescriptiveKinetic(DATA_PATH,analysisInstance,"LowerLimb",normativeDataset)
plot.plot_spatioTemporal(DATA_PATH,analysisInstance)

# export en tableur
analysis.exportAnalysis(analysisInstance,DATA_PATH,"spreadsheet")
```

Le script :

1. normalise sur le cycle toutes les sorties du modèle des deux essais (cinématique et cinétique) et renvoie une instance `analysis`,
2. trace la cinématique, la cinétique et les paramètres spatio-temporels, avec les données normatives de Schwartz 2008 en arrière-plan,
3. exporte les résultats dans un tableur Excel.

{{< notice "tip" >}}
`emgChannels=None` ignore l'EMG. Pour l'inclure, voir [Travailler avec l'EMG]({{< relref "/API/Gait Applications/GaitEmg" >}}).
{{< /notice >}}

## Utilisation avancée

### Ajouter des métadonnées

Les informations sur le sujet, l'expérimentation ou le modèle sont données sous forme de dictionnaires simples. Chaque entrée apparaît en colonne dans chaque feuille du tableur exporté.

```python
analysisInstance = analysis.makeAnalysis(DATA_PATH,
                    modelledFilenames,
                    emgChannels= None,
                    subjectInfo={"Name":"Hannibal"},
                    experimentalInfo={"Context":"Post-Toxin"},
                    modelInfo={"model":"CGM"},
                    )
```

### Traiter certaines sorties du modèle

Au lieu de normaliser toutes les sorties du CGM, le code ci-dessous ne traite que certaines sorties cinématiques et cinétiques.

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

`kinematicLabelsDict` et `kineticLabelsDict` ont deux clés, `Left` et `Right`, qui fixent les événements de marche utilisés pour normaliser chaque sortie :

| Clé | Sorties cinématiques | Sorties cinétiques | Normalisées avec |
|---|---|---|---|
| `Left` | `LHipAngles`, `LKneeAngles` | `LHipMoment`, `LKneePower` | les événements gauches |
| `Right` | `RHipAngles`, `RKneeAngles` | `RHipMoment`, `RKneePower` | les événements droits |

### Utiliser des fichiers c3d différents pour chaque sortie

L'analyste peut avoir besoin de calculer les paramètres spatio-temporels, la cinématique et la cinétique à partir d'essais différents. Passez `None` comme liste de fichiers et donnez une liste par sortie :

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

| Argument nommé | Résultats | Fichiers dans l'exemple |
|---|---|---|
| `pstfilenames` | paramètres spatio-temporels | `Gait1.c3d`, `Gait2.c3d` |
| `kinematicfilenames` | cinématique | `Gait3.c3d`, `Gait4.c3d` |
| `kineticfilenames` | cinétique | `Gait5.c3d`, `Gait6.c3d` |
| `emgfilenames` | enveloppes EMG | (non utilisé) |

### Étape suivante

[Travailler avec l'EMG]({{< relref "/API/Gait Applications/GaitEmg" >}}) →
