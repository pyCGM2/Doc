---
title: "CGM #i"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card"
description: "spécifications techniques"
# type dont remove or customize
type : "docs"
weight: 2
---

Cette section présente les spécifications techniques des différents modèles CGM #i.
Elle commence par le CGM1.0, le clone du Plug-in Gait de Vicon, puis traite chacune de ses limites dans une nouvelle version.

{{< notice "tip" >}}
Chaque version CGM2.x **s'appuie sur la précédente** et y ajoute une seule évolution. La calibration fonctionnelle du genou du CGM2.6 peut toutefois s'appliquer aussi aux autres versions.
{{< /notice >}}

### Les versions en un coup d'œil

Les cellules en **gras** indiquent ce que chaque version introduit.

<style>.cgm-versions table{min-width:780px;margin-bottom:0}.cgm-versions td{white-space:nowrap}</style>
<div class="cgm-versions" style="overflow-x:auto;font-size:0.9em;margin-bottom:1.5rem;">

| Version | Centre de hanche | Pose des segments | Marqueurs cuisse et jambe | Pied | Haut du corps | Axe du genou |
|---|---|---|---|---|---|---|
| [CGM1.0]({{< relref "/CGM/CGM1.0" >}}) | Davis | Algèbre vectorielle | Baguettes | 1 segment | PiG | Baguette ou KAD |
| [CGM1.1]({{< relref "/CGM/CGM1.1" >}}) | Davis | Algèbre vectorielle | Baguettes | 1 segment | PiG | **+ épicondyle médial** |
| [CGM2.1]({{< relref "/CGM/CGM2.1" >}}) | **Hara** | Algèbre vectorielle | Baguettes | 1 segment | PiG | Épicondyle médial ou KAD |
| [CGM2.2]({{< relref "/CGM/CGM2.2" >}}) | Hara | **Cinématique inverse** | Baguettes | 1 segment | PiG | Épicondyle médial ou KAD |
| [CGM2.3]({{< relref "/CGM/CGM2.3" >}}) | Hara | Cinématique inverse | **Marqueurs cutanés** | 1 segment | PiG | Épicondyle médial ou KAD |
| [CGM2.4]({{< relref "/CGM/CGM2.4" >}}) | Hara | Cinématique inverse | Marqueurs cutanés | **2 segments** | PiG | Épicondyle médial ou KAD |
| [CGM2.5]({{< relref "/CGM/CGM2.5" >}}) | Hara | Cinématique inverse | Marqueurs cutanés | 2 segments | **Thorax, tête, bras** | Épicondyle médial ou KAD |
| [CGM2.6]({{< relref "/CGM/CGM2.6" >}}) | Hara | Cinématique inverse | Marqueurs cutanés | 2 segments | Thorax, tête, bras | **Fonctionnelle** |

</div>

### Les versions

<style>.cgm-card .card-body{padding:1rem}.cgm-card i.cgm-ico{font-size:1.4rem;color:#ff0043}.cgm-card .card-title{margin:0.5rem 0 0.25rem}.cgm-card .card-text{font-size:0.85em;line-height:1.4;margin-bottom:0.5rem}.cgm-card a.stretched-link::after{position:absolute;top:0;right:0;bottom:0;left:0;z-index:1;content:""}</style>

<p class="mt-4 mb-2"><strong>CGM1 – la référence clinique</strong></p>
<div class="row">
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM1.0</h3>
        <p class="card-text">Le modèle Plug-in Gait de Vicon, cloné en Python.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM1.0" >}}">Lire <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM1.1</h3>
        <p class="card-text">Le Plug-in Gait tel qu'il devrait fonctionner.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM1.1" >}}">Lire <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
</div>

<p class="mt-4 mb-2"><strong>CGM2 – une amélioration à la fois</strong></p>
<div class="row">
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM2.1</h3>
        <p class="card-text">Modification du centre articulaire de la hanche.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM2.1" >}}">Lire <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM2.2</h3>
        <p class="card-text">La cinématique inverse comme algorithme de pose.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM2.2" >}}">Lire <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM2.3</h3>
        <p class="card-text">Suppression des marqueurs sur baguette.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM2.3" >}}">Lire <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM2.4</h3>
        <p class="card-text">Un modèle de pied à deux segments.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM2.4" >}}">Lire <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM2.5</h3>
        <p class="card-text">Modèle du membre supérieur mis à jour.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM2.5" >}}">Lire <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card cgm-card h-100 position-relative">
      <div class="card-body">
        <i class="cgm-ico ti-layers"></i>
        <h3 class="card-title h6">CGM2.6</h3>
        <p class="card-text">Calibration fonctionnelle du genou.</p>
        <a class="stretched-link small" href="{{< relref "/CGM/CGM2.6" >}}">Lire <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
</div>
