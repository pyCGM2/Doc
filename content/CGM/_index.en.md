---
title: "CGM #i"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card"
description: "technical specifications"
# type dont remove or customize
type : "docs"
weight: 2
---

This section presents the technical specifications of the different CGM #i models.
It starts with the CGM1.0, the Vicon Plug-in Gait clone, then addresses each of its limitations in a new version.

{{< notice "tip" >}}
Each CGM2.x version **builds on the previous one** and adds a single change. The functional knee calibration of CGM2.6, however, can also be applied to the other versions.
{{< /notice >}}

### Versions at a glance

Cells in **bold** show what each version introduces.

<style>.cgm-versions table{min-width:780px;margin-bottom:0}.cgm-versions td{white-space:nowrap}</style>
<div class="cgm-versions" style="overflow-x:auto;font-size:0.9em;margin-bottom:1.5rem;">

| Version | Hip joint centre | Segment pose | Thigh & shank markers | Foot | Upper body | Knee axis |
|---|---|---|---|---|---|---|
| [CGM1.0]({{< relref "/CGM/CGM1.0" >}}) | Davis | Vector algebra | Wands | 1 segment | PiG | Wand or KAD |
| [CGM1.1]({{< relref "/CGM/CGM1.1" >}}) | Davis | Vector algebra | Wands | 1 segment | PiG | **+ medial epicondyle** |
| [CGM2.1]({{< relref "/CGM/CGM2.1" >}}) | **Hara** | Vector algebra | Wands | 1 segment | PiG | Medial epicondyle or KAD |
| [CGM2.2]({{< relref "/CGM/CGM2.2" >}}) | Hara | **Inverse kinematics** | Wands | 1 segment | PiG | Medial epicondyle or KAD |
| [CGM2.3]({{< relref "/CGM/CGM2.3" >}}) | Hara | Inverse kinematics | **Skin markers** | 1 segment | PiG | Medial epicondyle or KAD |
| [CGM2.4]({{< relref "/CGM/CGM2.4" >}}) | Hara | Inverse kinematics | Skin markers | **2 segments** | PiG | Medial epicondyle or KAD |
| [CGM2.5]({{< relref "/CGM/CGM2.5" >}}) | Hara | Inverse kinematics | Skin markers | 2 segments | **Thorax, head, arms** | Medial epicondyle or KAD |
| [CGM2.6]({{< relref "/CGM/CGM2.6" >}}) | Hara | Inverse kinematics | Skin markers | 2 segments | Thorax, head, arms | **Functional** |

</div>

### The versions

<style>.cgm-card .card-body{padding:1rem}.cgm-card i.cgm-ico{font-size:1.4rem;color:#ff0043}.cgm-card .card-title{margin:0.5rem 0 0.25rem}.cgm-card .card-text{font-size:0.85em;line-height:1.4;margin-bottom:0.5rem}.cgm-card a.stretched-link::after{position:absolute;top:0;right:0;bottom:0;left:0;z-index:1;content:""}</style>

<p class="mt-4 mb-2"><strong>CGM1 – the clinical reference</strong></p>
<div class="row">
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM1.0</h3>
        <p class="card-text">The Vicon Plug-in Gait model, cloned in Python.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM1.0" >}}">Read <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM1.1</h3>
        <p class="card-text">The Plug-in Gait model as it should work.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM1.1" >}}">Read <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
</div>

<p class="mt-4 mb-2"><strong>CGM2 – one improvement at a time</strong></p>
<div class="row">
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM2.1</h3>
        <p class="card-text">Hip joint centre alteration.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM2.1" >}}">Read <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM2.2</h3>
        <p class="card-text">Inverse kinematics as segmental pose algorithm.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM2.2" >}}">Read <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM2.3</h3>
        <p class="card-text">Wand marker removal.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM2.3" >}}">Read <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM2.4</h3>
        <p class="card-text">A two-segment foot model.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM2.4" >}}">Read <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM2.5</h3>
        <p class="card-text">Upper limb model updated.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM2.5" >}}">Read <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM2.6</h3>
        <p class="card-text">Functional knee calibration.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM2.6" >}}">Read <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
</div>
