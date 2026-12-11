---
title: "Installation"
#date: 2018-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: "installer python et pyCGM2"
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

pyCGM2 a été développé pour fonctionner avec **Vicon Nexus** et **Qualisys QTM**. Il y a deux façons de l'utiliser.

<div class="row mt-4">
  <div class="col-md-6 mb-3">
    <div class="card inst-card h-100">
      <div class="card-body">
        <span class="inst-badge">Sans installation</span>
        <h3 class="card-title h5"><i class="inst-ico ti-package mr-2"></i>Version intégrée</h3>
        <p class="card-text">pyCGM2 est déjà intégré comme package tiers dans Vicon Nexus et Qualisys QTM. L'utilisateur de Nexus (resp. QTM) peut se référer à la documentation officielle pour savoir comment l'utiliser.</p>
        <a href="https://help.vicon.com/space/Nexus220/897714935/Modeling+with+CGM2">Documentation Vicon <i class="ti-arrow-right"></i></a><br>
        <a href="https://docs.qualisys.com/clinical-gait/en/index.html">Documentation Qualisys <i class="ti-arrow-right"></i></a>
      </div>
    </div>
  </div>
  <div class="col-md-6 mb-3">
    <div class="card inst-card recommended h-100">
      <div class="card-body">
        <span class="inst-badge">Recommandé</span>
        <h3 class="card-title h5"><i class="inst-ico ti-rocket mr-2"></i>pyCGM2 complet</h3>
        <p class="card-text">La version intégrée ne donne pas accès à toutes les possibilités de pyCGM2 (graphiques, API…), ni à la dernière version disponible sur GitHub. Pour profiter de toutes les fonctionnalités de la dernière version, installez pyCGM2 séparément : c'est ce que décrit ce guide.</p>
        <a href="#étapes-dinstallation">Suivre les étapes ci-dessous <i class="ti-arrow-down"></i></a>
      </div>
    </div>
  </div>
</div>

{{< notice "warning" >}}
**Prérequis** – Cette section décrit la **release candidate de pyCGM2 5.0 (5.0rc2)**, qui nécessite **Python 3.10 ou 3.11** et fonctionne uniquement sous **Windows**. Les versions précédentes sont disponibles sur la page des [releases GitHub](https://github.com/pyCGM2/pyCGM2/releases).
{{< /notice >}}

## Étapes d'installation

<div class="row mt-3">
  <div class="col-6 col-md-4 mb-3">
    <div class="card inst-card inst-step h-100 position-relative"><div class="card-body">
      <span class="num">1</span> <span class="inst-badge ml-1">Tout le monde</span>
      <h3 class="card-title h6">Installer Python</h3>
      <p class="card-text">Installer Miniconda.</p>
      <a class="stretched-link small" href="{{< relref "/Installation/setup python" >}}">Commencer <i class="ti-arrow-right"></i></a>
    </div></div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card inst-card inst-step h-100 position-relative"><div class="card-body">
      <span class="num">2</span> <span class="inst-badge ml-1">Tout le monde</span>
      <h3 class="card-title h6">Installer pyCGM2</h3>
      <p class="card-text">Créer un environnement conda et installer pyCGM2.</p>
      <a class="stretched-link small" href="{{< relref "/Installation/pycgm2_installation" >}}">Installer <i class="ti-arrow-right"></i></a>
    </div></div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card inst-card inst-step h-100 position-relative"><div class="card-body">
      <span class="num">3</span> <span class="inst-badge ml-1">Utilisateurs Vicon</span>
      <h3 class="card-title h6">Vicon Nexus</h3>
      <p class="card-text">Connecter pyCGM2 à Nexus et importer le pipeline CGM2.3.</p>
      <a class="stretched-link small" href="{{< relref "/Installation/vicon nexus" >}}">Connecter <i class="ti-arrow-right"></i></a>
    </div></div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card inst-card inst-step h-100 position-relative"><div class="card-body">
      <span class="num">3</span> <span class="inst-badge ml-1">Utilisateurs Qualisys</span>
      <h3 class="card-title h6">Qualisys QTM</h3>
      <p class="card-text">Ouvrir le projet QTM pyCGM2 et activer le menu pyCGM2.</p>
      <a class="stretched-link small" href="{{< relref "/Installation/qualisys qtm" >}}">Configurer <i class="ti-arrow-right"></i></a>
    </div></div>
  </div>
  <div class="col-6 col-md-4 mb-3">
    <div class="card inst-card inst-step h-100 position-relative"><div class="card-body">
      <span class="num">?</span> <span class="inst-badge ml-1">Si besoin</span>
      <h3 class="card-title h6">Problèmes connus</h3>
      <p class="card-text">En cas de problème : erreurs SSL, packages Vicon manquants…</p>
      <a class="stretched-link small" href="{{< relref "/Installation/known-issues" >}}">Dépanner <i class="ti-arrow-right"></i></a>
    </div></div>
  </div>
</div>

<hr>

{{< notice "info" >}}
L'utilisation externe de pyCGM2 fait partie de notre pratique clinique quotidienne en analyse de la marche : les bugs éventuels sont corrigés rapidement, afin que pyCGM2 reste à jour pour un usage clinique et de recherche. Si votre entreprise souhaite intégrer pyCGM2 à son logiciel, nous serons ravis de vous accompagner : contactez-nous via le formulaire de contact.
{{< /notice >}}
