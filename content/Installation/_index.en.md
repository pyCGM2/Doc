---
title: "Installation"
#date: 2018-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: "setup python and install pyCGM2 "
# type dont remove or customize
type : "docs"
weight: 3
---

<style>
.inst-card .card-body{padding:1.1rem}
.inst-card .card-title{margin:.4rem 0 .35rem}
.inst-card .card-text{font-size:.88em;line-height:1.45;margin-bottom:.6rem}
.inst-card i.inst-ico{font-size:1.4rem;color:#FF0043}
.inst-card.recommended{border:2px solid #FF0043}
.inst-badge{display:inline-block;white-space:nowrap;font-size:.7rem;font-weight:600;text-transform:uppercase;letter-spacing:.03em;padding:.1rem .5rem;border-radius:1rem;background:#f4f4f6;color:#5c5c77}
.inst-card.recommended .inst-badge{background:#FF0043;color:#fff}
.inst-step .num{display:inline-flex;align-items:center;justify-content:center;width:1.7rem;height:1.7rem;border-radius:50%;background:#FF0043;color:#fff;font-weight:600;font-size:.9rem}
.inst-step a.stretched-link::after{position:absolute;top:0;right:0;bottom:0;left:0;z-index:1;content:""}
</style>

pyCGM2 was implemented to interact with **Vicon Nexus** and **Qualisys QTM**. There are two ways to use it.

<div class="row mt-4">
  <div class="col-md-6 mb-3">
    <div class="card inst-card h-100">
      <div class="card-body">
        <span class="inst-badge">No installation</span>
        <h3 class="card-title h5"><i class="inst-ico ti-package mr-2"></i>Integrated version</h3>
        <p class="card-text">pyCGM2 is already integrated as a third-party package in Vicon Nexus and Qualisys QTM. The Nexus (resp. QTM) operator can refer to the official documentation to know how to use it.</p>
        <a href="https://help.vicon.com/space/Nexus220/897714935/Modeling+with+CGM2">Vicon documentation <i class="ti-arrow-right"></i></a><br>
        <a href="https://docs.qualisys.com/clinical-gait/en/index.html">Qualisys documentation <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
  <div class="col-md-6 mb-3">
    <div class="card inst-card recommended h-100">
      <div class="card-body">
        <span class="inst-badge">Recommended</span>
        <h3 class="card-title h5"><i class="inst-ico ti-rocket mr-2"></i>Full pyCGM2</h3>
        <p class="card-text">The integrated package does not allow for the full use of pyCGM2's capabilities (graphical plotting, the API…), nor give access to the latest version available on GitHub. To take advantage of all the features of the latest version, install pyCGM2 separately: this is what this guide covers.</p>
        <a href="#installation-steps">Follow the steps below <i class="ti-arrow-down"></i></a>
      </div>
    </div>
  </div>
</div>

{{< notice "warning" >}}
**Requirements** – This section documents **pyCGM2 5.0 release candidate (5.0rc2)**, which requires **Python 3.10 or 3.11** and runs on **Windows** only. Earlier versions are available from the [GitHub releases](https://github.com/pyCGM2/pyCGM2/releases) page.
{{< /notice >}}

## Installation steps

<div class="row mt-3">
  <div class="col-6 col-md-4 mb-3">
    <div class="card inst-card inst-step h-100 position-relative"><div class="card-body">
      <span class="num">1</span> <span class="inst-badge ml-1">Everybody</span>
      <h3 class="card-title h6">Set up Python</h3>
      <p class="card-text">Install Miniconda.</p>
      <a class="stretched-link small" href="{{< relref "/Installation/setup python" >}}">Start <i class="ti-arrow-right"></i></a>
    </div></div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card inst-card inst-step h-100 position-relative"><div class="card-body">
      <span class="num">2</span> <span class="inst-badge ml-1">Everybody</span>
      <h3 class="card-title h6">Install pyCGM2</h3>
      <p class="card-text">Create a conda environment and install pyCGM2.</p>
      <a class="stretched-link small" href="{{< relref "/Installation/pycgm2_installation" >}}">Install <i class="ti-arrow-right"></i></a>
    </div></div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card inst-card inst-step h-100 position-relative"><div class="card-body">
      <span class="num">3</span> <span class="inst-badge ml-1">Vicon users</span>
      <h3 class="card-title h6">Vicon Nexus</h3>
      <p class="card-text">Connect pyCGM2 to Nexus and import the CGM2.3 pipeline.</p>
      <a class="stretched-link small" href="{{< relref "/Installation/vicon nexus" >}}">Connect <i class="ti-arrow-right"></i></a>
    </div></div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card inst-card inst-step h-100 position-relative"><div class="card-body">
      <span class="num">3</span> <span class="inst-badge ml-1">Qualisys users</span>
      <h3 class="card-title h6">Qualisys QTM</h3>
      <p class="card-text">Open the pyCGM2 QTM project and enable the pyCGM2 menu.</p>
      <a class="stretched-link small" href="{{< relref "/Installation/qualisys qtm" >}}">Set up <i class="ti-arrow-right"></i></a>
    </div></div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card inst-card inst-step h-100 position-relative"><div class="card-body">
      <span class="num">?</span> <span class="inst-badge ml-1">If needed</span>
      <h3 class="card-title h6">Known issues</h3>
      <p class="card-text">If something fails: SSL errors, missing Vicon packages…</p>
      <a class="stretched-link small" href="{{< relref "/Installation/known-issues" >}}">Troubleshoot <i class="ti-arrow-right"></i></a>
    </div></div>
  </div>
</div>

<hr>

{{< notice "info" >}}
The external use of pyCGM2 is part of our clinical gait analysis routine: any potential bugs or issues are quickly addressed to keep pyCGM2 up to date for clinical and research use. If your company is interested in integrating pyCGM2 in your software, we would be delighted to assist you: contact us through the contact form.
{{< /notice >}}
