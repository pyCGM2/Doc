---
title: "Working with Vicon Nexus and BTK"
date: 2026-12-10
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: "Pull a Nexus trial into a BTK acquisition, add a new point, and push it back to Nexus"
Authors: Fabien Leboeuf
# type dont remove or customize
weight: 2
---

<p class="text-muted small"><i class="ti-user"></i> Fabien Leboeuf &nbsp;·&nbsp; <i class="ti-calendar"></i> December 2026</p>

{{< notice "info" >}}
**In short:** pull the Nexus trial into a BTK acquisition, process it with BTK and pyCGM2, then push the results back to Nexus. The example adds a `MIDASIS` marker.
{{< /notice >}}

Every pyCGM2 operation run from Vicon Nexus follows the same three steps:

{{< cards >}}
{{< card num="1" title="Pull" link="#pull-build-the-btk-acquisition" more="Details" >}}Read the trial loaded in Nexus through the Nexus Python API and build a [BTK](http://biomechanical-toolkit.github.io) acquisition in memory.{{< /card >}}
{{< card num="2" title="Process" link="#process-add-a-new-point" more="Details" >}}Work on the BTK acquisition with BTK and pyCGM2. Nexus is not involved.{{< /card >}}
{{< card num="3" title="Push" link="#push-send-the-point-to-nexus" more="Details" >}}Send the results back to Nexus through its API, so that they appear in the Nexus workspace.{{< /card >}}
{{< /cards >}}

No c3d file is written or read in between: Nexus and BTK exchange data in memory. This post shows how to use this pattern in your own script, with a simple example: creating a new point and displaying it in Nexus.

<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid >}}
graph LR
  A[Trial in Vicon Nexus] -- Pull --> B[btk.btkAcquisition]
  B -- Process --> B
  B -- Push --> A
{{< /mermaid >}}

</div>

### Pull: build the BTK acquisition

The filter `NexusConstructAcquisitionFilter` (module `pyCGM2.Nexus.nexusFilters`) builds a `btk.btkAcquisition` from the trial loaded in Nexus. Its `build()` method appends, in this order:

- the **events** (foot strike, foot off, general events, `Start`/`End`),
- the **marker trajectories** of the subject,
- the **force plates** (local forces and moments, with the `FORCE_PLATFORM` metadata),
- the **analog channels** (e.g. EMG),
- the **model outputs** already computed by Nexus (angles, forces, moments, powers and modeled markers).

```python
from pyCGM2.Nexus import nexusFilters

nacf = nexusFilters.NexusConstructAcquisitionFilter(NEXUS, DATA_PATH, filename, subject)
acq = nacf.build()
```

A few points are worth knowing:

- Only the **region of interest** (ROI) of the trial is imported. The first frame of the acquisition (`acq.GetFirstFrame()`) is the first frame of the ROI, not necessarily frame 1.
- The argument `analogChannels` selects the analog channels: `None` (default) imports all of them, `[]` imports none, and a list such as `["EMG1", "EMG2"]` imports only these ones. Force plates are not affected. When you only need marker trajectories, `analogChannels=[]` makes the pull faster.
- A frame where a marker is missing in Nexus is stored with a **residual of -1** and coordinates set to 0. This matters as soon as you compute a new point (see below).
- `nacf.exportC3d()` writes the acquisition to a c3d file, which is convenient for debugging a script outside Nexus.

### Process: add a new point

Once the acquisition is built, you work with BTK as you would with an acquisition read from a c3d file. The function `btkTools.smartAppendPoint` adds a point, or replaces it if the label already exists.

In this example, we compute the midpoint of the two anterior superior iliac spines, `LASI` and `RASI`, and add it as a new marker named `MIDASIS`:

```python
from pyCGM2.Tools import btkTools

lasi = acq.GetPoint("LASI")
rasi = acq.GetPoint("RASI")

values = (lasi.GetValues() + rasi.GetValues()) / 2.0

# keep only the frames where both markers exist
valid = (lasi.GetResiduals()[:, 0] >= 0) & (rasi.GetResiduals()[:, 0] >= 0)
values[~valid, :] = 0.0

btkTools.smartAppendPoint(acq, "MIDASIS", values, PointType="Marker")
```

The frames set to (0, 0, 0) are flagged as missing by `smartAppendPoint` (residual of -1).

{{< notice "warning" >}}
Do not skip the check on the residuals. A missing marker has coordinates (0, 0, 0) in the acquisition: without the check, the midpoint of a gap is computed with a zero vector and ends up halfway to the origin of the lab.
{{< /notice >}}

`PointType` also accepts `"Angle"`, `"Force"`, `"Moment"`, `"Power"` and `"Scalar"`, which lets you add other kinds of outputs in the same way.

### Push: send the point to Nexus

The module `pyCGM2.Nexus.nexusTools` sends a point of the BTK acquisition back to Nexus. Choose the function according to what the point is in Nexus:

| Function | Use it for |
|---|---|
| `appendModelledMarkerFromAcq` | a new marker computed by a model. It is created as a **modeled marker** if it does not exist. |
| `setTrajectoryFromAcq` | updating the trajectory of a marker **already defined in the subject's labeling skeleton** (VSK), e.g. after gap filling. An error is raised if the label is not in the VSK. |
| `appendAngleFromAcq`, `appendForceFromAcq`, `appendMomentFromAcq`, `appendPowerFromAcq` | angles, forces, moments and powers, shown as model outputs |

`MIDASIS` is not part of the VSK, so we send it as a modeled marker:

```python
from pyCGM2.Nexus import nexusTools

nexusTools.appendModelledMarkerFromAcq(NEXUS, subject, "MIDASIS", acq)
```

These functions place the values at the right frames of the Nexus trial, using the first frame of the acquisition, so a trial processed on its ROI only is handled correctly. The frames whose values are (0, 0, 0) are sent as missing.

### The complete script

```python
"""Add the midpoint of LASI and RASI to the trial loaded in Vicon Nexus."""
import pyCGM2; LOGGER = pyCGM2.LOGGER
from pyCGM2.Nexus import nexusFilters
from pyCGM2.Nexus import nexusTools
from pyCGM2.Tools import btkTools

from viconnexusapi import ViconNexus


def main():
    NEXUS = ViconNexus.ViconNexus()
    if not NEXUS.Client.IsConnected():
        raise Exception("Vicon Nexus is not running")

    DATA_PATH, filename = nexusTools.getTrialName(NEXUS)
    subject = nexusTools.getActiveSubject(NEXUS)

    # ---- pull ----
    nacf = nexusFilters.NexusConstructAcquisitionFilter(
        NEXUS, DATA_PATH, filename, subject, analogChannels=[])
    acq = nacf.build()

    # ---- process ----
    lasi = acq.GetPoint("LASI")
    rasi = acq.GetPoint("RASI")
    values = (lasi.GetValues() + rasi.GetValues()) / 2.0

    valid = (lasi.GetResiduals()[:, 0] >= 0) & (rasi.GetResiduals()[:, 0] >= 0)
    values[~valid, :] = 0.0

    btkTools.smartAppendPoint(acq, "MIDASIS", values, PointType="Marker")

    # ---- push ----
    nexusTools.appendModelledMarkerFromAcq(NEXUS, subject, "MIDASIS", acq)
    LOGGER.logger.info("MIDASIS sent to Nexus")


if __name__ == "__main__":
    main()
```

### Run it from Nexus

Save the script, for example as `midAsis.py`, then add a *Run Python Operation* to a Nexus pipeline:

- **Python script file**: the path to `midAsis.py`,
- **Script arguments**: none,
- **Environment activation**: the same batch file as the pyCGM2 operations, so that the script runs in your pyCGM2 environment (see [Inside a pyCGM2 operation]({{< relref "/NexusQualisys/Vicon Apps/1pipelines" >}})).

Run the operation on a labeled trial: `MIDASIS` appears in the *Modeled Markers* of the subject. Save the trial to keep it.

{{< notice "tip" >}}
pyCGM2 ships a template of this kind of script, `pyCGM2/Apps/BtkInterface/btkTemplate.py`. It shows other examples of processing: placing a point on an axis with `modelDecorator.midPoint`, and rebuilding a marker from a rigid cluster of tracking markers.
{{< /notice >}}
