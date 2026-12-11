---
title: "Segments"
date: 2018-12-29T11:02:05+06:00
description: ""
weight: 2
---

{{< notice "info" >}}
**En bref** – Chaque segment est défini par un axe principal reliant ses deux centres articulaires et par un point de référence qui fixe la rotation autour de cet axe – on peut donc se représenter chaque segment comme un triangle.
{{< /notice >}}

En modélisation biomécanique, chaque segment est défini par un repère orthogonal. Les trois axes sont mathématiquement équivalents, mais le modèle se comprend mieux si l'on considère que chaque segment a un axe principal (entre les deux articulations qui le relient aux segments voisins dans la chaîne cinématique) et un axe secondaire, orthogonal au premier et défini par un repère anatomique précis, qui sert de point de référence pour les rotations autour de l'axe principal.

Chaque segment est donc défini conceptuellement par son axe principal et son point de référence secondaire. Une ligne et un point définissant un triangle, chaque segment peut être visualisé comme un triangle.

### Bassin

{{< fig src="PelvisSegment.png" width="200" >}}

L'**axe principal** est l'axe médio-latéral, qui va d'un centre articulaire de hanche à l'autre. Dans la plupart des applications cliniques, on suppose le bassin symétrique, et donc cet axe parallèle à la ligne joignant les deux épines iliaques antéro-supérieures (EIAS).

Le **point de référence** pour la rotation autour de cet axe est le milieu des épines iliaques postéro-supérieures (EIPS).
Le triangle du segment est donc formé par :

- la ligne joignant les deux EIAS, et
- le milieu des EIPS.

### Fémur

{{< fig src="FemurSegment.png" width="100" >}}

L'**axe principal** va du centre articulaire de la hanche au centre articulaire du genou.
Le **point de référence** est l'épicondyle latéral.
Pour la validation :

- le centre articulaire de la hanche est le centre géométrique d'une sphère ajustée sur la surface articulaire de la tête fémorale,
- le centre articulaire du genou est le milieu des épicondyles médial et latéral. Ceux-ci sont toutefois souvent difficiles à palper ; dans certains cas, on suppose la ligne qui les joint parallèle à celle qui relie les points les plus postérieurs des condyles fémoraux.

### Tibia

{{< fig src="TibiaSegment.png" width="100" >}}

L'**axe principal** va du centre articulaire du genou au centre articulaire de la cheville.
Le **point de référence** est la malléole latérale.
Pour la validation :

- le centre articulaire de la cheville est supposé être le milieu des malléoles médiale et latérale.

### Pied

{{< fig src="FootSegment.png" width="300" >}}

L'**axe principal** part du point le plus postérieur du calcanéum, suit le deuxième rayon et est parallèle à la surface plantaire du pied.
La rotation autour de cet axe n'est pas définie.
