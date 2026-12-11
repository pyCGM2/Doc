---
title: "Detect gait events"
#date: 2018-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description:
# type dont remove or customize
type :
weight: 3
---

{{< notice "info" >}}
**In short:** load your gait trial as a `btk.Acquisition` instance, run one of the detectors of the `eventDetector` module, then save the trial.
{{< /notice >}}

The `pyCGM2.Lib.eventDetector` module offers three detectors. Each one takes a `btk.Acquisition` instance, writes the foot strikes and foot offs into it, and returns the acquisition and the state of the detection.

| Function | Method | Required markers |
|---|---|---|
| `zeni` | kinematic ([Zeni et al. 2008](https://doi.org/10.1016/j.gaitpost.2007.07.007)) | LPSI, RPSI, LHEE, LTOE, RHEE, RTOE |
| `oconnor` | kinematic ([O'Connor et al. 2007](https://doi.org/10.1016/j.gaitpost.2006.05.016)) | LHEE, LTOE, RHEE, RTOE |
| `intellEvent` | deep learning ([Dumphart et al. 2023](https://doi.org/10.1371/journal.pone.0288555)) | LHEE, LTOE, RHEE, RTOE |

Select the tab of the detector you want to use:

{{< tabs >}}
{{% tab "Zeni" %}}

```python
from pyCGM2.Lib import eventDetector
from pyCGM2.Tools import btkTools

DATA_PATH = "C:\\myPATH\\"
trialName = "03367_05136_20200604-GBNNN-VDEF-01.c3d"

acqGait = btkTools.smartReader(DATA_PATH + trialName)
acqGait, state = eventDetector.zeni(acqGait)
btkTools.smartWriter(acqGait, DATA_PATH + trialName[:-4] + "-event.c3d")
```

`footStrikeOffset` and `footOffOffset` shift all detected events by a number of frames, e.g. `eventDetector.zeni(acqGait, footStrikeOffset=5)`.

{{% /tab %}}
{{% tab "O'Connor" %}}

```python
from pyCGM2.Lib import eventDetector
from pyCGM2.Tools import btkTools

DATA_PATH = "C:\\myPATH\\"
trialName = "03367_05136_20200604-GBNNN-VDEF-01.c3d"

acqGait = btkTools.smartReader(DATA_PATH + trialName)
acqGait, state = eventDetector.oconnor(acqGait)
btkTools.smartWriter(acqGait, DATA_PATH + trialName[:-4] + "-event.c3d")
```

{{% /tab %}}
{{% tab "IntellEvent" %}}

```python
from pyCGM2.Lib import eventDetector
from pyCGM2.Tools import btkTools

DATA_PATH = "C:\\myPATH\\"
trialName = "03367_05136_20200604-GBNNN-VDEF-01.c3d"

acqGait = btkTools.smartReader(DATA_PATH + trialName)
acqGait, state = eventDetector.intellEvent(acqGait)
btkTools.smartWriter(acqGait, DATA_PATH + trialName[:-4] + "-event.c3d")
```

IntellEvent uses the pre-trained models shipped with pyCGM2.

{{% /tab %}}
{{< /tabs >}}

{{< notice "tip" >}}
Check the detected events before processing the trial: open the new c3d file (`-event.c3d`) in your motion capture software.
{{< /notice >}}

{{< notice "note" >}}
Contributions of new detectors are welcome.
{{< /notice >}}

### Next step

[Process your gait data]({{< relref "/API/Gait Applications/gaitProcessing" >}}) →
