---
title: "Set-up python"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 1
---

{{< install-steps current="1" >}}

{{< notice "info" >}}
pyCGM2 5.0 requires **python 3.10 or python 3.11** and runs on **Microsoft Windows**.
{{< /notice >}}

First, we recommend installing the **Miniconda** python distribution. A conda environment is **required**: pyCGM2 depends on btk and OpenSim, which are distributed through conda. You will create this environment on the [next page]({{< relref "/Installation/pycgm2_installation" >}}).

## Miniconda installation

### 1. Download the installer

1. Go to [anaconda.com/download](https://www.anaconda.com/download).
2. In the **Build With Python** block, select **Miniconda**, then click **Get Started With Miniconda**. No registration is needed.

   {{< fig src="miniconda-download-page.jpg" alt="anaconda.com download page with Miniconda selected" caption="Select Miniconda, then click Get Started With Miniconda." >}}

3. On the **Choose Your Download** page, keep the **Windows** tab and, under **Miniconda**, click **Windows 64-bit (x86_64) graphical installer**. Choose the *arm64* installer only if your PC has an Arm processor (e.g. Snapdragon X).

   {{< fig src="miniconda-choose-installer.jpg" alt="Choose Your Download page, Miniconda column" caption="Download the Windows 64-bit (x86_64) graphical installer from the Miniconda column." >}}

### 2. Run the installer

1. Double-click the downloaded `.exe` (in your *Downloads* folder).
2. Accept the license agreement (**I Agree**).
3. Choose **Just Me (Recommended)**: no administrator rights are required.
4. Keep the default destination folder (avoid paths with spaces or special characters).
5. In the advanced options, keep the defaults: **Create shortcuts** checked, **Add Miniconda3 to my PATH** *unchecked*.
6. Click **Install**, then **Next** and **Finish**.

{{< notice "note" >}}
Miniconda ships with a recent python in its `base` environment. This does not matter: pyCGM2 is installed in a dedicated environment with python 3.10 or 3.11, created on the next page.
{{< /notice >}}

### 3. Check the installation

Open the Start menu and type **Anaconda Prompt**: the **Anaconda Prompt (miniconda3)** console is the one you will use to run the pyCGM2 commands.

{{< fig src="anacondaConsole.png" alt="Anaconda Prompt in the Start menu" caption="The Anaconda Prompt (miniconda) in the Start menu." >}}

The prompt starts with `(base)`, which means conda is active. You can check it with:

```
conda --version
```

## Learning Python

- [learning python for biomechanics](https://kineticstoolkit.uqam.ca/doc/python_intro.html) written by Félix Chénier (UQAM, Montréal).

## Next step

➡️ [Install pyCGM2]({{< relref "/Installation/pycgm2_installation" >}}).
