---
title: "Run a pyCGM2 command as a Nexus pipeline operation"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 2
---

{{< notice "info" >}}
**In short:** add a *Run Python Operation* to your pipeline, point it to the script behind the `pyCGM2` command, type the command arguments, and give the batch file that activates your pyCGM2 environment.
{{< /notice >}}

The simplest way is to copy an operation of the [pre-configured pyCGM2 pipeline]({{< relref "/NexusQualisys/Vicon Apps/1pipelines" >}}): its fields are already filled in. To configure an operation yourself:

1. Insert a **Run Python Operation** into your pipeline and switch to **advanced mode**.
2. **Python script file**: `rullThemAllCommands.py`, the script behind the `pyCGM2` command, in the folder `pyCGM2/Apps/Commands` of your pyCGM2 installation.
3. **Script arguments**: the arguments of the command, without `pyCGM2`, e.g. `NEXUS CGM1.0 Calibration` to calibrate a static trial with the CGM1.0.
4. **Environment activation**: the batch file that activates your pyCGM2 environment. `pyCGM2-generate_pyCGM2_Nexus` writes it in `%APPDATA%\pyCGM2`, e.g. `pyCGM2-5.0rc2-py3.10-pycgm310-NEXUS_activate.bat`.

{{< fig src="Nexus_pipelineOpSettings.png" alt="Run Python Operation settings in Nexus" caption="The fields of a *Run Python Operation* (screenshot of an earlier pyCGM2 version: the script file and the environment differ)." >}}

{{< collapse "Write the activation batch file yourself" >}}
Create a file such as `environmentActivation.bat` with a text editor, with the following content:

```bash
@echo off
rem path to your Miniconda installation
set "CONDA_PATH=C:\Users\<you>\miniconda3"
rem name of your pyCGM2 environment
set "ENV_NAME=pycgm310"
call "%CONDA_PATH%\Scripts\activate.bat" %ENV_NAME%
```

Edit `CONDA_PATH` (see [How to find my conda path]({{< relref "/faq/2.technical/1.condaPath" >}})) and `ENV_NAME`, then save the file.
{{< /collapse >}}

{{< notice "tip" >}}
The arguments of every command are listed on the [argument reference]({{< relref "/NexusQualisys/Vicon Apps/3argumentReferences" >}}) page.
{{< /notice >}}
