---
title: "Install pyCGM2"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 2
---

{{< install-steps current="2" >}}

{{< notice "info" >}}
pyCGM2 5.0 supports **python 3.10 and python 3.11**.  
Development and tests use Python 3.10.
{{< /notice >}}

You can install pyCGM2 in two different ways, depending on your needs:

- **User mode:**  
  This option is recommended if you simply want to use pyCGM2 without modifying its source code. pyCGM2 is installed as a conda package.

- **Developer mode:**  
  Choose this option if you plan to contribute to pyCGM2 or need to make changes to the source code. You will download the source code and install pyCGM2 in "editable" mode, so any changes you make are immediately reflected.

Select the tab that best fits your use case and follow its steps.

{{< tabs >}}
{{% tab "User mode" %}}

To install pyCGM2 as a regular user, follow these steps:

1. **Open the Anaconda Prompt (Miniconda)**  
   You can find it in your Start menu or by searching "Anaconda Prompt".

2. **Create a Python 3.10 virtual environment**  
   Type the following command to create a new environment named `pycgm310`:
   ```bash
   conda create --name pycgm310 python=3.10
   ```
   This step ensures that pyCGM2 runs in an isolated environment with the correct Python version.

3. **Activate your new environment**  
   Enable the environment with:
   ```bash
   conda activate pycgm310
   ```

4. **Install pyCGM2 from the pyCGM2 conda channel**  
   Run:
   ```bash
   conda install -c pyCGM2/label/rc -c opensim-org -c conda-forge pycgm2
   ```
   The `pyCGM2/label/rc` channel holds the release candidates of pyCGM2. The `opensim-org` and `conda-forge` channels provide OpenSim, btk and the scientific stack pyCGM2 depends on.

After installation, pyCGM2 will be available in your environment.  
You can find the installed package in:  
`PATH_TO_MINICONDA\envs\pycgm310\Lib\site-packages`

💡 **Tip:** Using a virtual environment helps keep your Python projects organized and avoids conflicts.

{{% /tab %}}
{{% tab "Developer mode" %}}

If you want to contribute to pyCGM2 or make changes to its source code, follow these steps to install pyCGM2 in developer mode:

1. **Download the pyCGM2 source code**  
   You have two options:
   - Download the [v5.0rc2 release](https://github.com/pyCGM2/pyCGM2/releases) and unzip it,  
     **or**
   - Clone the [master branch](https://github.com/pyCGM2/pyCGM2) from GitHub using your preferred version control tool (GitHub Desktop, Sourcetree, etc.).

2. **Open the Anaconda Prompt (Miniconda)**  
   You can find it in your Start menu or by searching "Anaconda Prompt".

3. **Navigate to the pyCGM2 folder**  
   Use the `cd` command to go to the folder where you downloaded or cloned pyCGM2:
   ```bash
   cd path/to/my/pycgm2/folder
   ```

4. **Create the pre-configured Python environment**  
   Run:
   ```bash
   conda env create -f environment.yml
   ```
   This will create a Python 3.10 virtual environment named `pycgm310`, with all the dependencies of pyCGM2.  
   If you want to use a different name, use:
   ```bash
   conda env create -f environment.yml -n newName
   ```

   {{< notice "info" >}}
   This command may require few minutes to check the compatibility of the provided environment
   {{< /notice >}}

5. **Activate your environment**  
   ```bash
   conda activate pycgm310
   ```

6. **Install pyCGM2 in editable mode**  
   Run:
   ```bash
   pip install -e . --no-deps
   ```
   The `-e` flag ("editable" mode) means any changes you make to the source code will be immediately available in your environment, without needing to reinstall.

{{< notice "warning" >}}
Do not forget `--no-deps`. The dependencies of pyCGM2 come from conda only (`environment.yml`): btk and OpenSim are built against **numpy 1.25** (and **opensim 4.5.2**), and pip would install another numpy that breaks them.
{{< /notice >}}

{{< notice "warning" >}}
If you move or rename the pyCGM2 package folder after installation, it will no longer be found by Python.
{{< /notice >}}

{{% /tab %}}
{{< /tabs >}}

### Optional configuration

Some optional paths (moveck, flow gait-lab folder, test data) are read from a `pyCGM2/.env` file. You only need it if you use these features: a missing moveck path only gives a warning.

### Next step

- **Vicon Nexus users:** [connect pyCGM2 to Nexus]({{< relref "/Installation/vicon nexus" >}}).
- **Qualisys QTM users:** [set up the pyCGM2 QTM project]({{< relref "/Installation/qualisys qtm" >}}).
