---
title: "Installation"
#date: 2018-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: "setup python and install pyCGM2 "
# type dont remove or customize
type : "docs"
weight: 3
---

pyCGM2 was implemented to interact with Vicon Nexus and Qualisys QTM.  

{{< notice "info" >}}
"If your company is interested in integrating PyCGM2 in your software, we would be delighted to assist you and invite you to contact us through the contact form."
{{< /notice >}}


pyCGM2 is already integrated as third-party package in Vicon Nexus and Qualisys QTM. 
Therefore, no need to install pycgm2, the nexus ( resp. QTM) operator can refer to the official documentation :    

* [Vicon](https://help.vicon.com/space/Nexus220/897714935/Modeling+with+CGM2) documentation 
* [Qualisys](https://docs.qualisys.com/clinical-gait/en/index.html)  documents

to know how to use the package.

Although the integrated version was tested by Vicon and Qualisys developers, the integrated package does not allow for the full utilization of PyCGM2's capabilities, such as graphical plotting, use of the API, etc. It also does not provide access to the latest version available on Github. If you want to take advantage of all the features of the latest version of PyCGM2, we recommend installing pyCGM2 separately. It is what we cover in this website.
 
{{< notice "info" >}}
Users have to know that the external use of pyCGM2 is part of my clinical gait analysis routine. Any potential bugs or issues are quickly adressed to ensure pyCGM2 up-to-date for clinical and research use.
{{< /notice >}}

<hr>

{{< notice "warning" >}}
This section documents **pyCGM2 5.0 release candidate (5.0rc2)**. Earlier versions are available from the [GitHub releases](https://github.com/pyCGM2/pyCGM2/releases) page.
{{< /notice >}}

{{< notice "warning" >}}
pyCGM2 5.0 requires **Python 3.10 or 3.11** and runs on **Windows** only.
{{< /notice >}}

## Installation steps

1. [Set up Python]({{< relref "/Installation/setup python" >}}): install Miniconda. *Everybody.*
2. [Install pyCGM2]({{< relref "/Installation/pycgm2_installation" >}}): create a conda environment and install pyCGM2. *Everybody.*
3. [Vicon Nexus]({{< relref "/Installation/vicon nexus" >}}): connect pyCGM2 to Nexus and import the CGM2.3 pipeline. *Vicon users.*
4. [Qualisys QTM]({{< relref "/Installation/qualisys qtm" >}}): open the pyCGM2 QTM project and enable the pyCGM2 menu. *Qualisys users.*
5. [Known issues]({{< relref "/Installation/known-issues" >}}): if something fails.
