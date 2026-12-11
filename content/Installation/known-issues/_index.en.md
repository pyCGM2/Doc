---
title: "Known issues"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 5
---

Something went wrong during the installation? Find your symptom below and click it to see the fix.

{{< notice "warning" >}}
If you face any other issue, please report it through the [GitHub issue page](https://github.com/pyCGM2/pyCGM2/issues).
{{< /notice >}}

### SSL errors

{{< collapse "SSL error with the conda command" >}}
You may face an **SSL ERROR** when you run `conda`. You can deactivate SSL security for `conda`:

* open the **miniconda prompt**,
* type `conda config --set ssl_verify False`.

If your network blocks anaconda.org itself (SSL inspection by a secure proxy), install pyCGM2 from another network.
{{< /collapse >}}

{{< collapse "SSL warning with the pip install command" >}}
Under a secure proxy, the command `pip install -e . --no-deps` may return an SSL warning.

To deactivate SSL checking when you install a package with pip, add the following arguments to your command: `--trusted-host pypi.org --trusted-host files.pythonhosted.org`.

For instance:

* type `pip install -e . --no-deps --trusted-host pypi.org --trusted-host files.pythonhosted.org`
{{< /collapse >}}

### Vicon Nexus

{{< collapse "ModuleNotFoundError: viconnexusapi or viconnexusutils" >}}
This error indicates that the two Vicon-made packages are not installed in your python environment: `pyCGM2-setup_NexusPackages` was not run, or failed (see [Vicon Nexus]({{< relref "/Installation/vicon nexus" >}})).

**Fix 1: run the command again**

* open your **miniconda prompt** in administrator mode,
* activate your environment (e.g. `conda activate pycgm310`),
* type `pyCGM2-setup_NexusPackages`.

**Fix 2: install the packages manually** (administrator rights might be necessary: open the miniconda console in admin mode)

These packages are located in the folder `C:\Program Files\Vicon\Nexus2.x\SDK\Win64\Python` (replace `Nexus2.x` with your version of Nexus).

* open your **miniconda prompt**,
* activate your environment (e.g. `conda activate pycgm310`),
* go to the folder `C:\Program Files\Vicon\Nexus2.x\SDK\Win64\Python`,
* type `install_vicon_nexus_api.bat` then `install_vicon_nexus_utils.bat`.

This will install the packages in your site-packages folder (`\Miniconda3\envs\(virtualEnvName)\Lib\site-packages`).
{{< /collapse >}}
