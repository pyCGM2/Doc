---
title: "Working with OpenSim files in pandas"
date: 2026-12-14
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: "Read, edit and write OpenSim mot and sto files as pandas dataframes"
Authors: Fabien Leboeuf
# type dont remove or customize
weight: 3
---

<p class="text-muted small"><i class="ti-user"></i> Fabien Leboeuf &nbsp;·&nbsp; <i class="ti-calendar"></i> December 2026</p>

{{< notice "info" >}}
**In short:** the pyCGM2 class `OpensimDataFrame` loads a `.mot` or `.sto` file into a pandas dataframe, and writes it back in the OpenSim format with its original header. Check the time axis and the header whenever you change the size of the table.
{{< /notice >}}

OpenSim exchanges almost all its time series through *storage* files: inverse kinematics, ground reaction forces, inverse dynamics, muscle lengths, and so on. The `.mot` and `.sto` extensions share the same structure: a header closed by `endheader`, a row of labels, then a table whose first column is `time`.

```text
Coordinates
version=1
nRows=344
nColumns=32
inDegrees=yes
...
endheader
time    pelvis_tilt    pelvis_list    pelvis_rotation    ...
```

In other words, a dataframe in all but name. The module `pyCGM2.Model.Opensim.opensimIO` converts it both ways:

<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid >}}
graph LR
  A[.mot / .sto file] -- OpensimDataFrame --> B[pandas.DataFrame]
  B -- pandas, numpy, scipy --> B
  B -- save --> C[.mot / .sto file]
{{< /mermaid >}}

</div>

The examples use the files that pyCGM2 writes in the `musculoskeletal_modelling` folder of the session when the musculoskeletal computation of the CGM2.3 is enabled (`-msm` argument). Their names are shortened here. The class reads files produced directly by OpenSim in the same way.

### Read a file

```python
from pyCGM2.Model.Opensim import opensimIO

DATA_PATH = "C:/data/session/musculoskeletal_modelling/"

mot = opensimIO.OpensimDataFrame(DATA_PATH, "gait1.mot")
df = mot.getDataFrame()

print(df[["time", "hip_flexion_r", "knee_flexion_r", "ankle_flexion_r"]].head(3))
```

```text
   time  hip_flexion_r  knee_flexion_r  ankle_flexion_r
0  0.00    18.42709874    -40.89001488       6.38506071
1  0.01    19.49419945    -37.65149465       7.24109959
2  0.02    20.90487495    -34.19897397       9.19274614
```

The path and the filename are simply concatenated: `DATA_PATH` must **end with a separator**.

| Member | Role |
|---|---|
| `getDataFrame()` | returns the dataframe: `time` as the first column, then one column per label |
| `dataFrameToDict()` | returns a dictionary `{label: numpy array}`, without `time` |
| `save(outDir=None, filename=None)` | writes the dataframe in the OpenSim format. Without arguments, **the original file is overwritten** |
| `m_header` | the original header, as text |

### Check the quality of an inverse kinematics

Once in pandas, a common question takes one line. For example, what is the worst marker error of the inverse kinematics, and when does it occur?

```python
errors = opensimIO.OpensimDataFrame(DATA_PATH, "gait1_ik_marker_errors.sto").getDataFrame()

# m -> mm
print((errors[["marker_error_RMS", "marker_error_max"]].max() * 1000).round(1))

worst = errors["marker_error_max"].idxmax()
print(errors.loc[worst, "time"])
```

In this trial, the RMS error stays below 1.3 mm, and the worst error is 3.1 mm, at 0.02 s.

### Edit and write a mot file

`getDataFrame()` returns the dataframe itself, not a copy: `save()` takes into account any change made in place. Here, we filter all the coordinates with a 6 Hz zero-lag low-pass Butterworth filter:

```python
from scipy.signal import butter, filtfilt

fs = 1 / (df["time"].iloc[1] - df["time"].iloc[0])
b, a = butter(2, 6 / (fs / 2))

coordinates = df.columns.drop("time")
df[coordinates] = filtfilt(b, a, df[coordinates].to_numpy(), axis=0)

mot.save(filename="gait1_filtered.mot")
```

You can then load `gait1_filtered.mot` in OpenSim like any other motion file.

{{< notice "tip" >}}
pyCGM2 relies on this mechanism internally: before computing the muscle lengths, the CGM2.3 replaces the three OpenSim ankle angles of the mot file with those of the CGM, then calls `save()`.
{{< /notice >}}

### Normalize muscle lengths

Muscle-tendon lengths are easier to interpret relative to a reference posture. pyCGM2 also writes the lengths in the standing posture (`pose_standstill` folder). As both dataframes have the same labels, pandas aligns the muscles by itself:

```python
gait = opensimIO.OpensimDataFrame(DATA_PATH, "gait1_MuscleAnalysis_Length.sto").getDataFrame()
reference = opensimIO.OpensimDataFrame(DATA_PATH, "standstill_MuscleAnalysis_Length.sto").getDataFrame()

muscles = ["semimem_r", "rect_fem_r", "psoas_r", "med_gas_r"]
normalized = gait[muscles] / reference[muscles].mean()
normalized.insert(0, "time", gait["time"])

normalized.plot(x="time", ylabel="Length / standing length")
```

{{< fig src="muscleLengths.png" alt="Normalized muscle-tendon lengths of four muscles during gait" caption="Muscle-tendon lengths of the right limb during gait, relative to the standing posture (dashed line)." >}}

### Synchronize kinematics and forces

The ground reaction force file is sampled at the analog frequency (1000 Hz here), the kinematics at the camera frequency (100 Hz). `merge_asof` matches each frame with the closest force sample:

```python
import pandas as pd

kinematics = opensimIO.OpensimDataFrame(DATA_PATH, "gait1.mot").getDataFrame()
grf = opensimIO.OpensimDataFrame(DATA_PATH, "gait1_grf.mot").getDataFrame()

merged = pd.merge_asof(kinematics, grf, on="time", direction="nearest", tolerance=0.0005)
```

In the `_grf.mot` files of pyCGM2, the `ground_force_*` and `ground_torque_*` columns belong to the **right foot**, and the same names prefixed with `1_` to the **left foot**. The vertical component is `vy`, because the Y axis of OpenSim is vertical.

### Pitfalls

#### Time restarts from zero

`OpensimDataFrame` does not keep the `time` column of the file: it rebuilds it from 0, with the step measured between the first two rows. This has no effect on the files of pyCGM2, which start at 0. But a file that starts at 1.5 s is read, **then written back**, with a time that starts at 0: it is no longer synchronized with the force file of the same trial. To restore the offset:

```python
import opensim

mot = opensimIO.OpensimDataFrame(DATA_PATH, "trial.mot")
mot.getDataFrame()["time"] += opensim.Storage(DATA_PATH + "trial.mot").getFirstTime()
```

{{< notice "warning" >}}
This fix assumes a constant time step. Do not use `OpensimDataFrame` on a file with a **variable step**, such as some dynamic simulation results (forward dynamics, CMC): its time values would be wrong. Resample it to a constant step first.
{{< /notice >}}

#### The header is not updated

`save()` copies the original header, including `nRows` and `nColumns`. Changing values is safe, but changing the size of the table is not:

| Change | Reading back with `opensim.Storage` without updating the header |
|---|---|
| adding a column | the data are shifted and the file is unusable |
| adding rows | the rows beyond `nRows` are ignored, without any message |
| removing rows | the file is read correctly, but `nRows` is wrong |

So update the header before writing:

```python
import re

def updateHeader(storage):
    nRows, nColumns = storage.getDataFrame().shape
    storage.m_header = re.sub(r"nRows=\d+", f"nRows={nRows}", storage.m_header)
    storage.m_header = re.sub(r"nColumns=\d+", f"nColumns={nColumns}", storage.m_header)
```

For example, to export only the window from 1 to 2 s. Selecting rows creates a new dataframe, which you must assign back to `m_dataframe`:

```python
mot = opensimIO.OpensimDataFrame(DATA_PATH, "gait1.mot")
mot.m_dataframe = mot.m_dataframe[mot.m_dataframe["time"].between(1.0, 2.0)]

updateHeader(mot)
mot.save(filename="gait1_crop.mot")
```

#### No missing values

A `NaN` is written as is in the file, and OpenSim stops reading there. Interpolate (`df.interpolate()`) or remove the rows concerned before `save()`, and check with `df.isna().any().any()`.

### Going further

The same module holds two other classes: `TrcDataFrame`, the equivalent for marker trajectories (`.trc`), and `ImuStorageFile`, which writes the quaternions of inertial sensors in the format expected by OpenSense.
