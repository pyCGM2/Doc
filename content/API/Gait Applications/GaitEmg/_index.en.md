---
title: "Work with EMG"
#date: 2018-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description:
# type dont remove or customize
type :
weight: 4
---

{{< notice "info" >}}
**In short:** describe your EMG channels in `emg.settings`, process them with `emg.processEMG`, then plot either the temporal traces or the time-normalized envelopes.
{{< /notice >}}

## 1. Configure the EMG channels

pyCGM2 reads the EMG configuration of your data collection in the file `emg.settings`. By default, it uses the file of the folder `pyCGM2/Settings`. Here is an extract:

```yaml
CHANNELS:
    Voltage.EMG1 :
        Muscle : RECFEM
        Context : Left
        NormalActivity : RECFEM

    Voltage.EMG2 :
        Muscle : RECFEM
        Context : Right
        NormalActivity : RECFEM
    ...
    Voltage.EMG16 :
        Muscle :
        Context :
        NormalActivity :
```

16 channels are predefined, named `Voltage.EMG1` to `Voltage.EMG16`. These names must match the analog labels of your c3d files. Each channel has three items:

| Item | Content |
|---|---|
| `Muscle` | label of the muscle, free text |
| `Context` | side of the muscle, `Left` or `Right` |
| `NormalActivity` | muscle whose normal activity is plotted in the background, chosen from the list below |

{{< collapse "List of NormalActivity labels" >}}
ADDBRE, ADDLON, ADDMAG, BICFEM, CALF, EXTDIGLON, EXTHALLON, FLEDIGLON, FLEHALLON, GASTRO, GLUMAX, GLUMED, GLUMIN, GRACIL, HAMSTR, HIPABD, HIPADD, HIPEXT, HIPFLE, ILIACU, ILIOPS, LATHAM, LATQUA, MEDHAM, MEDQUA, PERBRE, PERLON, POPLIT, RECFEM, SARTOR, SEMIME, SEMITE, SOLEUS, TENFACLAT, TIBANT, TIBPOS, VASINT, VASLAT, VASMEDLON, VASMEDOBL
{{< /collapse >}}

{{< notice "tip" >}}
Edit the `emg.settings` file of `pyCGM2/Settings` to set up your usual EMG routine. If one data collection does not follow it, copy `emg.settings` into the data folder and edit the copy: pyCGM2 uses the file of the data folder first.
{{< /notice >}}

## 2. Plot the rectified EMG

This script plots the temporal traces of the EMG of one trial.

```python
from pyCGM2.Lib import plot
from pyCGM2.Lib import emg

# data
DATA_PATH = "C:\\myPATH\\"
trialNames = ["03367_05136_20200604-GBNNN-VDEF-01.c3d"]

# load the emg manager (reads emg.settings)
emgManager = emg.loadEmg(DATA_PATH)

# process the emg channels
emg.processEMG(DATA_PATH, trialNames, emgManager.getChannels(),
    highPassFrequencies=[20,200],
    envelopFrequency=6.0)

# plot
plot.plotTemporalEMG(DATA_PATH, trialNames[0],
        rectify = True)
```

## 3. Plot the time-normalized EMG envelopes

Instead of the temporal traces, this script plots the EMG envelopes normalized on the gait cycle. It needs gait events and an `analysis` instance (see [Process your gait data]({{< relref "/API/Gait Applications/gaitProcessing" >}})).

```python
from pyCGM2.Lib import plot
from pyCGM2.Lib import emg
from pyCGM2.Lib import analysis

# data
DATA_PATH = "C:\\myPATH\\"
trialNames = ["03367_05136_20200604-GBNNN-VDEF-01.c3d", "03367_05136_20200604-GBNNN-VDEF-02.c3d"]

# emg manager
emgManager = emg.loadEmg(DATA_PATH)

# process the emg channels
emg.processEMG(DATA_PATH, trialNames, emgManager.getChannels(),
    highPassFrequencies=[20,200],
    envelopFrequency=6.0)

# construct the analysis instance
analysisInstance = analysis.makeAnalysis(DATA_PATH,
                    trialNames,
                    emgChannels = emgManager.getChannels())

# descriptive and consistency plot panels
plot.plotDescriptiveEnvelopEMGpanel(DATA_PATH,analysisInstance)
plot.plotConsistencyEnvelopEMGpanel(DATA_PATH,analysisInstance)
```

{{< notice "note" >}}
`highPassFrequencies` sets the bounds of the band-pass filter and `envelopFrequency` the cut-off frequency of the low-pass filter of the envelope.
{{< /notice >}}

### Back to

[Work with the API]({{< relref "/API" >}}) ←
