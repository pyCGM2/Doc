---
title: "Qualisys QTM"
#date: 2026-12-07T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 4
---

{{< install-steps current="3" >}}

This page sets up the **pyCGM2 QTM project**, which runs the Conventional Gait Models of pyCGM2 with the Project Automation Framework (PAF) of QTM, and enables the **pyCGM2 menu** inside QTM.

**Requirements:**

- Windows.
- **QTM 2026.2 or later**: the pyCGM2 menu uses the scripting interface of QTM. The workflow is tested with QTM 2026.3.
- pyCGM2 5.0 or later, installed in a conda environment (see [Install pyCGM2]({{< relref "/Installation/pycgm2_installation" >}})).
- Microsoft Word, or another .docx reader, to open the report.

Here is the flowchart to configure pyCGM2 with QTM
<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid align="left" theme="neutral" >}}
flowchart LR
  id0[download the pyCGM2 QTM project]
  id1[open it in QTM]
  id2[add the pyCGM2 script]
  id3[choose the Python interpreter]
  id0-->id1-->id2-->id3
{{< /mermaid >}}

</div>

### 1. Download the pyCGM2 QTM project

Download or clone the [pyCGM2 QTM project](https://github.com/pyCGM2/qualisys_CGM2_workflow) (qualisys_CGM2_workflow), then open it in QTM: *File > Open project*, and select the downloaded folder.

The project already contains what the workflow needs: AIM models, marker set, QTM project settings and `.bat` templates.

### 2. Add the pyCGM2 script

- go to *Project Options*,
- in the tree view, go to *Miscellaneous > Scripting* and add a script,
- select the script `pycgm2-scripting.py`, located in the folder `pyCGM2\Apps\QtmApps\qtm-scripting\` of your pyCGM2 installation,
- tick the script and apply it.

{{< fig src="qtm_pycgm2menu.png" alt="pyCGM2 menu in QTM" caption="Adding the pyCGM2 script in the QTM project options." >}}

A **pyCGM2** menu appears in the QTM menu bar.

{{< notice "tip" >}}
With a conda installation (user mode), the script is in `<your conda environment>\Lib\site-packages\pyCGM2\Apps\QtmApps\qtm-scripting\`, e.g. `C:\Users\YourName\miniconda3\envs\pycgm310\Lib\site-packages\pyCGM2\Apps\QtmApps\qtm-scripting\`.
{{< /notice >}}

### 3. Choose the Python interpreter

Do it once: in the pyCGM2 menu, select *Python interpreter...* and choose the `python.exe` of your pyCGM2 conda environment.

The choice is stored in `%APPDATA%\pyCGM2\qtm-menu.json`. It is read by the pyCGM2 menu and by the `Templates/*.bat` files of the project: there is no path to edit in the templates.

{{< notice "tip" >}}
To find the path of `python.exe`, open the Anaconda Prompt, type `conda activate pycgm310`, then `where python`.
{{< /notice >}}

### Next step

The project is ready. Gait events are set from the pyCGM2 menu (*Gait events > Zeni / O'Connor / IntellEvent*), then the *CGM2 Full workflow* analysis runs the modelling and the processing and writes a Word report in the session folder. See [QTM Apps]({{< relref "/NexusQualisys/Qtm Apps" >}}) and the [README of the project](https://github.com/pyCGM2/qualisys_CGM2_workflow) for details.
