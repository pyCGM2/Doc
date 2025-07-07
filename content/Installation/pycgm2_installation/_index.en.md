---
title: "Install pyCGM2"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 2
---

{{< notice "info" >}}
  pyCGM2 is implemented for **python 3.9 to python 3.11**.  
  Development and testing are primarily conducted with Python 3.10


{{< /notice >}}

This flowchart presents the different installation stages whether you are a Vicon or a QTM user.


<center>
<figure>
{{< mermaid align="left" theme="neutral" >}}
flowchart LR
   id00[setup python]
   id0[create a virtual environment]
   id00-->id0
   subgraph pyCGM2_Install
    id1[install pycgm2 from conda]
    subgraph developper
    direction TB
    id2[download source code]
    id3[install pyCGM2]
    end
   end 
   id2-->id3
   id1---|or|developper
   id0-->pyCGM2_Install
   subgraph ViconUser
   id4[install nexus API]
   end
   pyCGM2_Install-->ViconUser
   subgraph QTMUser
   id5[setup QTM project]
   end
   pyCGM2_Install-->QTMUser
{{< /mermaid >}}
</center>


### create your virtual environment

Launch the **anaconda prompt (miniconda)**, then, for creating a python 3.10 virtual environment, names `pycgm310` , type the commands :

```bash
conda create --name pycgm310 python=3.10
conda activate pycgm310
```

the second line activate the `pycgm310` environement


Find out more about virtual environment :

 * [why-you-should-use-a-virtual-environment](https://towardsdatascience.com/why-you-should-use-a-virtual-environment-for-every-python-project-c17dab3b0fd0) for every python project

### pyCGM2 Installation

A ready to install package is available in the [pyCGM2 conda channel](https://anaconda.org/pyCGM2), 

To install it, Launch the **anaconda prompt (miniconda)**,  type the commands :

```bash
conda activate pycgm310
conda install -c pycgm2 pycgm2
```

The former command installs the package in the folder `PATH_TO_MINICONDA\envs\pycgm310\Lib\site-packages`

#### developper mode

First, you need to download the pyCGM2 source code on your laptop. you have 2 options

 * download  the last  [release]( https://github.com/pyCGM2/pyCGM2/releases) , then unzipping it 
or
 * clone the github [master branch](https://github.com/pyCGM2/pyCGM2) with your subversion software (github desktop, sourceTree, ...)

Launch the **anaconda prompt (miniconda)**,  type the commands :

```bash
cd path/to/my/pycgm2/folder
conda env create -f environment.yml
conda activate pycgm310
pip install -e .
```

`pip install -e .` is used to install a Python package through pip in "editable" mode. The -e flag indicates that the package should be installed in a way that any changes made to its source code will immediately affect the installed version. The . (dot) signifies that the package to be installed is located in the current directory. This is especially useful for developers who want to test changes to a package without repeatedly reinstalling it



### For vicon users -  install the Nexus API

If you are a **Vicon Nexus User**, type the command below to enable interaction with Vicon Nexus

```bash
pyCGM2-setup_NexusPackages.exe
pyCGM2-generate_pyCGM2_Nexus.exe
```

 - The first command installs the Vicon-distributed Python packages into Nexus’s internal SDK folder.
 - The second command creates a ready-to-use CGM2.3 pipeline that can be imported into Nexus. It is configured to activate your pyCGM2 environment using a script located in `C:/Users/YourName/AppData/pycgm2`.


{{< notice "warning" >}}
the first command may require to run in **administrator mode** the anaconda console
{{< /notice >}}

Afterwards, you can import the ready-to-use pyCGM23-{EnvironmentName}-CGM23.Pipeline into Nexus.
This pipeline includes pre-configured operations for running CGM2.3, gait event detection algorithms, and gap filling.

![nexuspipelines](nexus_CGM23_pipeline.JPG)



### For QTM users -  setup a pyCGM2 project

{{< notice "warning" >}}
pyCGM2-QTM interactions leverages from [QTM scripting](https://qualisys.github.io/qtm-scripting/2023.3/index.html) and is only available from pyCGM2 version 4.3-rc3. The implementation  may be subject to modifications. 
{{< /notice >}}


Here is the flowchart to configure pyCGM2 with QTM
<center>
<figure>
{{< mermaid align="left" theme="neutral" >}}
flowchart LR
  id0[download/clone a pycgm2 QTM project]

  subgraph Configure_QTM
    id1[add event shortcuts]
    id2[configure c3d export]
    id3[enable pycgm2 menu]
  end
  id1-->id2-->id3
  id0--->Configure_QTM


{{< /mermaid >}}
</center>


#### Download/clone a pycgm2 QTM project

Download or clone a [pyCGM2 QTM project](https://github.com/pyCGM2/qualisys_CGM2_workflow)

Once install, you need to amend each bat file of the *template*  folder 
* open the downloaded project folder in your file explorer
* go to the folder **Template**
* edit and change `CONDA_PATH` and ENV_NAME 

{{< notice "tip" >}} 
  if you do not know where is *CONDA_PATH*, open a conda console and type `conda info`
{{< /notice >}}


#### Configure_QTM

**add event shorcuts**

  - go to *Tools/project options*.
  - in the tree view, go to *Miscellaneous/Events* and add event shorcuts as described in this image 

  ![qtmeventShortcuts](qtm_eventShorcuts.png)

**configure c3d export**

  - go to *Tools/project options*.
  - in the tree view, go to *Processing/C3d export* and amend the settings to match those described in this image 

  ![qtmc3dexport](qtm_c3dExport.png)

  **enable pycgm2 menu**

  - go to *Tools/project options*.
  - in the tree view, go to *Miscellaneous/Scripting* , add a script
  - add the script `pycgm2-scripting.py` located in the folder `pyCGM2\Apps\QtmApps\qtm-scripting\`
  - tick the script and apply it

  ![qtmpycgm2menu](qtm_pycgm2menu.png)

eventually, the pycgm2 menu will appear in the menu toolbar.