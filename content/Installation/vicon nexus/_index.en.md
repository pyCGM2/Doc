---
title: "Vicon Nexus"
#date: 2026-12-07T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 3
---

{{< install-steps current="3" >}}

This page connects pyCGM2 to **Vicon Nexus** and creates a ready-to-use CGM2.3 pipeline.

**Prerequisites:**

- Vicon Nexus is installed.
- pyCGM2 is installed in a conda environment (see [Install pyCGM2]({{< relref "/Installation/pycgm2_installation" >}})).
- The Anaconda Prompt is open with your pyCGM2 environment **activated**:
  ```bash
  conda activate pycgm310
  ```
  Both commands below work on the active environment: run them from another environment and Nexus will not use the right one.

### 1. Install the Vicon packages

```bash
pyCGM2-setup_NexusPackages
```

This command looks for the most recent Nexus installed on your computer and installs the two Python packages distributed by Vicon, `viconnexusapi` and `viconnexusutils`, from its SDK folder (`C:\Program Files\Vicon\Nexus<version>\SDK\Win64\Python`) **into your pyCGM2 environment**.

{{< notice "warning" >}}
This command may require running the Anaconda Prompt in **administrator mode**.
{{< /notice >}}

### 2. Generate the Nexus pipelines

```bash
pyCGM2-generate_pyCGM2_Nexus
```

This command:

- writes a script activating your pyCGM2 environment in `%APPDATA%\pyCGM2` (e.g. `pyCGM2-5.0rc2-py3.10-pycgm310-NEXUS_activate.bat`),
- creates two pipelines in `C:\Users\Public\Documents\Vicon\Nexus2.x\Configurations\Pipelines`:
  - `pyCGM2-pycgm310-CGM23.Pipeline`: the CGM2.3 pipeline,
  - `pyCGM2-FLOW-pycgm310-CGM23.Pipeline`: the same pipeline for the flow workflow.

The environment name in the file names is the one of your active environment.

{{< notice "tip" >}}
Run this command again after creating another environment or updating pyCGM2: the pipelines point to the environment that was active when they were generated.
{{< /notice >}}

### 3. Import the pipeline into Nexus

- restart Nexus,
- go to your Nexus pipeline panel and select import

{{< fig src="nexus_import.png" alt="Nexus pipeline import" caption="Importing a pipeline from the Nexus pipeline panel." >}}

- select `pyCGM2-pycgm310-CGM23.Pipeline` in `C:\Users\Public\Documents\Vicon\Nexus2.x\Configurations\Pipelines`

This pipeline includes pre-configured operations for running CGM2.3, gait event detection algorithms, and gap filling.

{{< fig src="nexus_CGM23_pipeline.JPG" alt="CGM2.3 pipeline" caption="The CGM2.3 pipeline imported into Nexus." >}}

### Next step

To learn how to use pyCGM2 within Nexus, see [Vicon Apps]({{< relref "/NexusQualisys/Vicon Apps" >}}).
