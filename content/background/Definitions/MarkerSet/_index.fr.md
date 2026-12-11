---
title: "Placement des marqueurs"
date: 2018-12-29T11:02:05+06:00
description: ""
weight: 3
---

{{< notice "info" >}}
**En bref** – Grâce à l'hypothèse de rotule, chaque segment ne nécessite que deux marqueurs plus le centre articulaire du segment proximal. Les centres articulaires sont estimés à partir de mesures anthropométriques relevées lors d'un bref examen clinique.
{{< /notice >}}

Une fois les segments définis à partir de l'anatomie sous-jacente, on peut déterminer comment placer les marqueurs pour connaître la position et l'orientation de ces segments. Il faut en général au moins trois points pour définir un segment, mais l'hypothèse d'articulations en rotule permet que l'un de ces points soit le centre articulaire défini dans le segment proximal. Lors du développement du modèle, c'était indispensable pour limiter le nombre de marqueurs, vu le petit nombre de marqueurs que les systèmes de mesure de l'époque pouvaient détecter. Cela reste utile pour réduire le temps de pose des marqueurs.

L'estimation de la position des centres articulaires dans les segments repose sur plusieurs mesures anthropométriques réalisées lors d'un bref examen clinique avant l'acquisition. Un autre document, en préparation, décrira plus en détail comment réaliser ces mesures.

Le CGM nécessite des marqueurs sur baguette (*wand*) pour les segments fémur et tibia. Ces dernières années, on a eu tendance à les remplacer par des marqueurs cutanés placés à peu près aux mêmes endroits. Ces marqueurs peuvent se trouver très près de la ligne joignant les deux autres marqueurs du segment, ce qui rend la définition du segment très sensible aux artefacts des tissus mous et aux erreurs de placement. Des baguettes mal fixées peuvent « osciller », mais on l'évite en général en scotchant leur embase sur toute la circonférence de la cuisse ou du mollet.

### Principe du placement des marqueurs
Les paragraphes ci-dessous donnent un aperçu du principe de placement des marqueurs. Un guide plus pratique du placement des marqueurs est en préparation.

#### Bassin

{{< fig src="PelvisMarkers.png" width="200" >}}

Les marqueurs sont placés sur les deux EIAS et les deux EIPS, de sorte qu'ils se trouvent dans le plan contenant ces repères anatomiques.

Un ensemble d'équations sert à estimer la position du centre articulaire de la hanche dans le repère du bassin.

#### Fémur

{{< fig src="FemurMarkers.png" width="100" >}}

Le centre articulaire de la hanche dans le fémur coïncide avec celui défini dans le bassin.

Un marqueur est placé sur l'épicondyle fémoral latéral et un autre sur une baguette, sur la face latérale de la cuisse, de sorte que les deux marqueurs et le centre articulaire de la hanche soient dans le plan frontal du fémur.

Le centre articulaire du genou est défini de sorte que lui, le centre articulaire de la hanche et le marqueur de l'épicondyle forment un triangle rectangle dans le plan frontal du fémur, de base égale à la moitié de la largeur du genou mesurée.

#### Tibia

{{< fig src="TibiaMarkers.png" width="100" >}}

Le centre articulaire du genou dans le tibia coïncide avec celui défini dans le fémur.

Un marqueur est placé sur la malléole latérale et un autre sur une baguette, sur la face latérale de la jambe, de sorte que les deux marqueurs et le centre articulaire du genou soient dans le plan frontal du tibia.

Le centre articulaire de la cheville est défini de sorte que lui, le centre articulaire du genou et le marqueur malléolaire forment un triangle rectangle dans le plan frontal du tibia, de base égale à la moitié de la largeur de la cheville mesurée.

#### Pied

{{< fig src="FootMarkers.png" width="300" >}}

Le centre articulaire de la cheville dans le pied coïncide avec celui défini dans le tibia.

Un marqueur est placé sur l'avant-pied.

Un autre est placé à l'arrière du talon pour l'essai statique, de sorte que la ligne entre les deux marqueurs soit parallèle à l'axe longitudinal du pied. On calcule les angles, dans les plans sagittal et horizontal, entre cette ligne et la ligne allant du centre articulaire de la cheville au marqueur de l'avant-pied.
Le marqueur du talon n'est pas utilisé pendant les essais de marche, mais ces offsets servent à estimer l'orientation de l'axe longitudinal du pied à partir de la ligne entre le centre articulaire de la cheville et le marqueur de l'avant-pied.
