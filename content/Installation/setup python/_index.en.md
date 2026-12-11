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

1. Go to the Miniconda [download page](https://docs.conda.io/en/latest/miniconda.html).
2. Download one of the latest 64-bit Windows Python 3 installers.

   {{< fig src="miniconda-installation.jpg" alt="Miniconda download page" caption="The Miniconda download page." >}}

3. Run the downloaded file and follow the installation with the default options.

Once installed, you will see **Anaconda (64-bit)** in your Start menu. This directory contains the **anaconda prompt (miniconda)** which will be used to run our python scripts.

{{< fig src="anacondaConsole.png" alt="Anaconda Prompt in the Start menu" caption="The Anaconda Prompt (miniconda) in the Start menu." >}}

## Learning Python

- [learning python for biomechanics](https://kineticstoolkit.uqam.ca/doc/python_intro.html) written by Félix Chénier (UQAM, Montréal).

## Next step

➡️ [Install pyCGM2]({{< relref "/Installation/pycgm2_installation" >}}).
