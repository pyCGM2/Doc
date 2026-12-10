---
title: "Known issues"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 5
---


{{< notice "warning" >}}
  If you face with any issues , please report it through the [github issue page](https://github.com/pyCGM2/pyCGM2/issues)  
{{< /notice >}}

## Known-issues

### SSL error

**with the conda command**

You may face with **SSL ERROR** when you run `conda`. 

You can deactivate SSL security.  

For `conda`  :

* open the **miniconda prompt**
* type  `conda config --set ssl_verify False`.   

If your network blocks anaconda.org itself (SSL inspection by a secure proxy), install pyCGM2 from another network.

**SSL error with the pip install command**

Under a secure proxy, the command  `pip install -e . --no-deps` may return an SSL warning. 

To deactivate SSL checking, when you want to install a package with pip, add the following argument to your command :    `--trusted-host pypi.org --trusted-host files.pythonhosted.org`.

for instance:

 * type `pip install -e . --no-deps --trusted-host pypi.org --trusted-host files.pythonhosted.org`


###  'viconnexusapi' installation failed

The error **ModuleNotFoundError** for `viconnexusapi` or `viconnexusutils` indicates that the two Vicon-made packages are not installed in your python environment: `pyCGM2-setup_NexusPackages` was not run, or failed (see [Vicon Nexus]({{< relref "/Installation/vicon nexus" >}})).

**Fix 1: run the command again**

 * open your **miniconda prompt** in administrator mode
 * activate your environment (e.g `conda activate pycgm310`)
 * type `pyCGM2-setup_NexusPackages`

**Fix 2: install the packages manually**

{{< notice "warning" >}}
  Administrator rights might be necessary. Open the miniconda console in admin mode.      
{{< /notice >}}

These packages are located in the folder `C:\Program Files\Vicon\Nexus2.x\SDK\Win64\Python` (replace `Nexus2.x` with your version of Nexus). 

 * open your **miniconda prompt**
 * activate your environment (e.g `conda activate pycgm310`)
 * go to the folder `C:\Program Files\Vicon\Nexus2.x\SDK\Win64\Python`
 * type `install_vicon_nexus_api.bat` then `install_vicon_nexus_utils.bat`

this will install the packages in your site-packages folder (`\Miniconda3\envs\(virtualEnvName)\Lib\site-packages`)
