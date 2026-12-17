---
title: "Getting started with Eclipse, the Nexus data manager"
date: 2026-12-17
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: "Understand and use Eclipse, the Vicon Nexus data manager: database, patients, sessions, trials and marked nodes"
Authors: Fabien Leboeuf
# type dont remove or customize
weight: 4
---

<p class="text-muted small"><i class="ti-user"></i> Fabien Leboeuf &nbsp;·&nbsp; <i class="ti-calendar"></i> December 2026</p>

{{< notice "info" >}}
**In short:** Eclipse is the *Data Management* window of Vicon Nexus. It shows a database → patient → session → trial tree that is nothing more than **folders on disk**, each described by a small `.enf` text file. Organize your data from Eclipse rather than from Windows Explorer, and mark the trials you want to process: pyCGM2 reads those marks. The `pyCGM2.Nexus.eclipse` module reads, edits and saves `.enf` files from Python.
{{< /notice >}}

When you start with Nexus, Eclipse is easy to overlook: you capture, you process, and the files "end up somewhere". This post is for beginners. It explains what Eclipse is, how it stores the data, how to use it day to day without losing trials or breaking a session, and then [how pyCGM2 interacts with it](#interacting-with-eclipse-from-pycgm2).

### What Eclipse is

Eclipse is the **data manager** of Nexus (the name comes from the older Vicon software it derives from). It opens with the **Data Management** button of the Nexus toolbar, in a separate window you can keep open next to the main window.

You use it to:

- **organize** the data: create a database, patients, sessions;
- **choose where** new captures are saved;
- **open** a trial in Nexus;
- **describe** trials, sessions and patients (trial type, notes, force plate assignment…);
- **mark** trials to process them in batch or to compare them.

### A four-level hierarchy

Data are stored in a fixed tree:

<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid >}}
graph TD
  A[Database] --> B["Patient classification (optional)"]
  B --> C[Patient]
  A --> C
  C --> D[Session]
  D --> E[Static trial]
  D --> F[Gait trial 1]
  D --> G[Gait trial 2]
{{< /mermaid >}}

</div>

| Level | What it represents | Example |
|---|---|---|
| **Database** | all your data, often one per lab or per project | `GaitLab` |
| **Patient classification** | an optional grouping (condition, study…) | `Cerebral palsy` |
| **Patient** | one person. Their details (height, weight…) are entered here. | `Patient01` |
| **Session** | one visit to the lab: same day, same marker placement | `2026-12-17 Barefoot` |
| **Trial** | one capture: a static, a walking trial… | `Walk03` |

The golden rule: **one session = one marker placement**. If you remove and replace the markers, or switch from barefoot to orthoses with a new static, create a new session.

### What is on disk

Eclipse does not keep anything in a hidden database: every node of the tree is a **Windows folder**, and every level has an `.enf` file (*Eclipse Node File*) describing it. A session looks like this:

```text
GaitLab\
└── Patient01\
    ├── Patient01.Patient.enf
    └── Session 1\
        ├── Session 1.Session.enf
        ├── Patient01.vsk
        ├── Static.Trial.enf
        ├── Static.c3d
        ├── Static.x1d / .x2d / .xcp / .system ...
        ├── Walk03.Trial.enf
        ├── Walk03.c3d
        └── Walk03.x1d / .x2d / .xcp / .system ...
```

A trial is therefore not a file but a **group of files sharing the same name**: the raw camera data (`.x1d`, `.x2d`), the calibration (`.xcp`), the system configuration, the `.c3d` once the trial is processed and saved, and the `.Trial.enf` that makes it show up in Eclipse. A c3d copied into a folder without its `.Trial.enf` does not appear in Eclipse.

An `.enf` is a plain text file you can open with Notepad:

```ini
[Node Information]
TYPE=TRIAL
[TRIAL_INFO]
CREATIONDATEANDTIME=2019,6,5,9,38,6
SUBJECTS=Colton
FP1=Left
FP2=Invalid
```

This is where Eclipse stores everything you type in its columns: notes, description, force plate assignment (`FP1`, `FP2`…), and the fields you add yourself.

### Starting a capture session

1. **Open or create the database.** In Eclipse, open the existing database, or create a new one by choosing its folder. Only one database is open at a time.
2. **Create the patient.** Select the database (or a classification) and create a new patient. Give them an anonymized name, without accents or special characters.
3. **Create the session.** Select the patient and create a session with an explicit name (date, condition).
4. **Make the session active.** New captures are saved in the active session. Before the first capture, check the save folder in the Nexus *Capture* pane: this is the most frequent mistake (patient B's trials end up in patient A's session).
5. **Capture.** Each capture creates a new trial in the session, immediately visible in Eclipse.

{{< notice "tip" >}}
Enter the patient's details (height, weight, leg lengths…) on the *Patient* node or in the Nexus *Subject Parameters* before running the model. A mistake at this stage skews all kinematics and kinetics.
{{< /notice >}}

### Working with trials

- **Open a trial**: double-click it. Nexus loads it in its workspace. Save the current trial before opening another one.
- **Describe a trial**: click a cell of the trial's row (notes, description, force plates…) to edit it. The value is written to the `.Trial.enf`.
- **Rename a trial**: do it **from Eclipse**, which renames every file of the group together. In Windows Explorer you would rename a single file and break the trial.
- **Delete a failed trial**: delete it from Eclipse, which removes all its files. Better still, keep it and write in the notes why it is not usable.

### Marking trials

Next to each node, Eclipse shows a **mark checkbox**. Marking a trial does not change it: it flags it for a later operation, for example processing several trials in batch with a pipeline, or comparing them.

Marks are saved in the file `C:\Users\Public\Documents\Vicon\Eclipse\CurrentlyMarkedNodes.xml`. This is the file pyCGM2 reads: the **Normalized**, **STP** and **MAP** plot commands use the marked trials if there are any, and the **Comparison** plots need exactly **two** marked trials (see [gait plots]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/Gait Plots" >}})).

{{< notice "warning" >}}
Marks persist from one session to the next, even after Nexus is closed. If a pyCGM2 plot shows an unexpected trial, it is almost always a forgotten mark: **unmark everything** after each use.
{{< /notice >}}

### Good practice

- **Do not move folders in Explorer while Nexus is open.** Moving, renaming or deleting files behind Eclipse's back puts the display out of sync. Close Nexus first, or go through Eclipse.
- **Copy a whole session**, the complete folder, never a lone c3d: the `.enf` files, the `.vsk` and the calibration are part of the data.
- **Avoid accents and special characters** in names and notes. Some tools, pyCGM2 included, can fail to read a badly encoded `.enf`.
- **Back up the database** regularly: it is a folder, a plain sync tool is enough.
- **One database per project** if your data must stay separate (clinical study, anonymized research data).

### Interacting with Eclipse from pyCGM2

Eclipse has no API: there is no Nexus function to "read the Notes column". But since everything it displays comes from the `.enf` files and the marks file, reading and writing those files is enough. This is what the `pyCGM2.Nexus.eclipse` module does, without Nexus even being open.

<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid >}}
graph LR
  A[.enf file] -- "XxxEnfReader(path, enf)" --> B[reader object]
  B -- "get / getXxxInfos" --> C[Python values]
  B -- "set / remove" --> B
  B -- save --> A
  D[CurrentlyMarkedNodes.xml] -- getCurrentMarkedNodes --> E["list of [folder, file]"]
{{< /mermaid >}}

</div>

Three classes match the three levels, each tied to one section of the file:

| Class | File | Section read and written |
|---|---|---|
| `PatientEnfReader` | `<patient>.Patient.enf` | `[SUBJECT_INFO]` |
| `SessionEnfReader` | `<session>.Session.enf` | `[SESSION_INFO]` |
| `TrialEnfReader` | `<trial>.Trial.enf` | `[TRIAL_INFO]` |

They all work the same way: **open** the file, **read** with `get`, **edit** with `set` or `remove`, and **save** with `save`.

#### Finding the files

`getEnfFiles(folder, type)` looks for the `.enf` files of a folder. For a session or a patient, it returns **one** filename (and raises an error if there are two, the sign of a badly configured database). For trials, it returns the **list** of `.Trial.enf` files.

The `.Patient.enf` sits in the patient folder, i.e. the **parent** folder of the session:

```python
import os
from pyCGM2 import enums
from pyCGM2.Nexus import eclipse

session_path = "C:\\data\\GaitLab\\Patient01\\Session 1\\"
patient_path = os.path.abspath(os.path.join(session_path, os.pardir)) + "\\"

patientEnf = eclipse.getEnfFiles(patient_path, enums.EclipseType.Patient)
sessionEnf = eclipse.getEnfFiles(session_path, enums.EclipseType.Session)
trialEnfs  = eclipse.getEnfFiles(session_path, enums.EclipseType.Trial)
```

{{< notice "warning" >}}
The readers build the full path by plain concatenation `path + enfFile`. The folder must therefore **end with a separator** (`\\`), otherwise the file is not found.
{{< /notice >}}

#### Reading

```python
patient = eclipse.PatientEnfReader(patient_path, patientEnf)
session = eclipse.SessionEnfReader(session_path, sessionEnf)

print(patient.get("PatientID"))
print(session.get("CREATIONDATEANDTIME"))   # "2026,12,17,9,38,6"

for enf in trialEnfs:
    trial = eclipse.TrialEnfReader(session_path, enf)
    print(enf, trial.get("FP1"), trial.get("FP2"), trial.getC3d(), trial.isC3dExist())

# the whole section at once, as a dictionary
infos = trial.getTrialInfos()   # getPatientInfos() / getSessionInfos() for the other levels
```

A few rules:

- **Field names are case-sensitive**: `get("FP1")` works, `get("fp1")` returns `None`.
- `get` returns `None` when the field does not exist, so you can test for it.
- Values are converted when read: `true`/`false` become the booleans `True`/`False`, an empty value becomes `None` (as does the text `None` for a trial). Everything else stays a **string**: convert numbers yourself, e.g. `float(session.get("Age"))`.
- Fields you add as columns in Eclipse are read exactly like the standard ones. The pyCGM2 *flow* relies on such custom fields: `TrialType` (`Static`, `Motion`…), `CalibID`, `LeftFlatFoot`, `RightFlatFoot`, `PatientID`, `SessionID`, `Age`.

To start from a c3d rather than an `.enf`, `getC3d_enfTrialMetadata` returns the details of the matching trial directly:

```python
name, infos = eclipse.getC3d_enfTrialMetadata(session_path, "Walk03.c3d")
# infos is None (with a warning) if Walk03.Trial.enf does not exist
```

#### Writing

`set(field, value)` changes a field, or **creates** it if it does not exist. `remove(field)` deletes it and returns `True` if it existed.

```python
trial = eclipse.TrialEnfReader(session_path, "Walk03.Trial.enf")

trial.set("TrialType", "Motion")
trial.set("Notes", "barefoot, self-selected speed")
trial.remove("OldField")
```

{{< notice "warning" >}}
The value must be a **string**. Write `trial.set("CalibID", "1")`, not `trial.set("CalibID", 1)`, and `"true"` rather than `True`.
{{< /notice >}}

Force plates have their own `TrialEnfReader` methods. `setForcePlates` takes one letter per plate: `L` (left), `R` (right), `X` (invalid), `A` (auto).

```python
trial.setForcePlates("LRX")   # FP1=Left, FP2=Right, FP3=Invalid
print(trial.getForcePlateAssigment())   # "LRX" (also reads the c3d to count the plates)
```

#### Saving

Nothing is written to disk until you call `save()`:

```python
trial.save()
```

`save()` rewrites **the whole file** in the Eclipse format (`key=value`, no spaces), keeping the case of field names. Sections the reader does not handle, such as `[Node Information]`, are kept.

{{< notice "warning" >}}
Close Nexus before writing `.enf` files from a script: if Eclipse rewrites the same file meanwhile (an edited cell, a saved trial), one version overwrites the other. Reopen the database afterwards to see the new values. And copy the session before running a script that edits a whole database.
{{< /notice >}}

#### Reading the marked trials

Marks are not in the `.enf` files but in `CurrentlyMarkedNodes.xml`. Two functions read it:

```python
nodes = eclipse.getCurrentMarkedNodes()   # [["C:\\...\\Session 1\\", "Walk03.Trial.enf"], ...] or None
names = eclipse.getCurrentMarkedEnfs()    # ["Walk03.Trial.enf", ...] or None

if nodes is None:
    print("no trial marked")
else:
    for folder, enf in nodes:
        c3d = enf.replace(".Trial.enf", ".c3d")
        trial = eclipse.TrialEnfReader(folder, enf)
        print(folder, c3d, trial.get("TrialType"))
```

Each marked node is given by its folder and its **`.Trial.enf`**: replace the extension to get the c3d, or open the `.enf` directly with `TrialEnfReader`. Both functions return `None` when nothing is marked: always test that case. This is exactly what the pyCGM2 plot commands do before choosing between the trial loaded in Nexus and the marked trials. The module only **reads** the marks: to mark or unmark, use Eclipse. Reading the XML needs the `beautifulsoup4` and `lxml` packages, both in the pyCGM2 conda environment (`environment.yml`).

#### A complete example

The following script prepares a session for the pyCGM2 *flow*: it sets the type of each trial from its name, assigns the force plates of the walking trials, then prints a summary.

```python
"""Fill TrialType and force plates of every trial of an Eclipse session."""
from pyCGM2 import enums
from pyCGM2.Nexus import eclipse

SESSION = "C:\\data\\GaitLab\\Patient01\\Session 1\\"

for enf in eclipse.getEnfFiles(SESSION, enums.EclipseType.Trial):
    trial = eclipse.TrialEnfReader(SESSION, enf)

    if enf.lower().startswith("static"):
        trial.set("TrialType", "Static")
    else:
        trial.set("TrialType", "Motion")
        if trial.get("FP1") is None:      # do not overwrite an existing assignment
            trial.setForcePlates("LR")

    trial.save()
    print(f"{enf:30} {trial.get('TrialType'):8} c3d: {trial.isC3dExist()}")
```

Run it with Nexus closed, then reopen the database: the matching columns are filled in Eclipse.
