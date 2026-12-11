---
title: "Variantes"
date: 2018-12-29T11:02:05+06:00
description: ""
weight: 5
---

{{< notice "info" >}}
**En bref** – Au fil des années, les centres ont adapté le CGM de nombreuses façons – KAD, marqueurs médiaux, calibration dynamique du genou, pied 3D, option pied à plat… Peu de ces variantes ont été formellement décrites ou validées.
{{< /notice >}}

Plusieurs équipes ont proposé diverses variantes du CGM, mais peu ont été formellement décrites ou validées dans la littérature scientifique.

### Knee Alignment Device (KAD)

L'implémentation du modèle original supposait que les baguettes de la cuisse et de la jambe pouvaient être placées avec précision, ce qui s'est révélé très difficile en pratique. Pour y remédier, on a développé un gabarit d'alignement, posé sur les genoux du patient debout, de sorte qu'une tige dépassant latéralement (la flèche jaune sur la figure ci-dessous) soit parallèle à l'axe articulaire du genou.

{{< fig src="KAD.png" width="200" >}}

Si le KAD est détecté, plusieurs offsets peuvent être calculés à partir de l'essai de calibration statique, puis appliqués au modèle pour tous les essais de marche suivants.

- L'**offset de rotation du fémur** indique de quel angle le marqueur de la baguette de cuisse sort du plan frontal du fémur.
- L'**offset de rotation de la jambe** indique de quel angle le marqueur de la baguette tibiale sort du plan frontal du tibia. Pour le calculer, le système doit connaître la **torsion tibiale** (angle entre l'axe articulaire du genou et celui de la cheville, projeté dans le plan transversal du tibia). Elle est mesurée lors d'un bref examen clinique avant la séance.

### Marqueurs de l'épicondyle et de la malléole médiaux

Le KAD a été développé à une époque où le petit nombre de caméras ne permettait pas de détecter des marqueurs médiaux au genou et à la cheville. Une fois cela devenu possible, placer des marqueurs sur les épicondyles et les malléoles médiaux et latéraux est devenu une alternative raisonnable pour repérer les axes du genou et de la cheville pendant la calibration statique, et calculer ainsi les mêmes offsets qu'avec le KAD.

Certains centres utilisant déjà le KAD s'en servaient pour définir l'axe du genou, et d'un marqueur malléolaire médial pour définir l'axe de la cheville. La torsion tibiale pouvait ainsi être calculée à partir des marqueurs, en remplacement ou en confirmation de la mesure de l'examen clinique.

### Calibration dynamique du genou

Une alternative au KAD consiste à analyser le mouvement du genou lors d'un essai de calibration dynamique pour localiser l'axe articulaire physiologique du genou. [Baker et al. 1999](https://doi.org/10.1016/S0167-9457%2899%2900027-5) ont proposé de chercher l'offset de rotation de la cuisse qui minimise la variance de la courbe d'abduction/adduction du genou, une technique appelée DynaKAD. D'autres techniques plus sophistiquées ont été proposées depuis (par ex. [Schwartz and Rozumalski, 2005](https://doi.org/10.1016/j.jbiomech.2004.03.009) ; [Ehrig et al.](https://doi.org/10.1016/j.jbiomech.2006.10.026)). Des études de validation récentes suggèrent que DynaKAD est la méthode la plus proche à la fois de l'échographie ([Passmore and Sangeux, 2016](https://doi.org/10.1016/j.gaitpost.2016.02.006)) et des mesures radiographiques biplanaires basse dose de l'axe anatomique du genou ([Sauret et al. 2016](https://doi.org/10.1016/j.gaitpost.2016.09.008)).

### Largeur du bassin à partir des marqueurs des EIAS

Dans la description originale, la largeur du bassin (distance entre les deux EIAS) était mesurée lors de l'examen clinique. Une alternative est de mesurer la distance entre les marqueurs correspondants. La précision dépend évidemment de celle du placement des marqueurs.

### Segment pied tridimensionnel

Le marqueur du talon servait à l'origine uniquement au calcul des offsets du pied lors de l'essai de calibration statique. Le laisser en place pendant la marche fournit cependant un point de référence qui permet de calculer l'inversion/éversion du pied (rotation autour de son axe longitudinal).

### Pied à plat et inclinaison de la chaussure

Il n'est pas nécessaire de placer le marqueur du talon à la bonne hauteur pour calculer l'offset de flexion plantaire lors de l'essai statique si le patient peut se tenir pied à plat au sol. Dans ce cas, calculer l'offset par rapport au vrai plan horizontal est plus précis et souvent utilisé. Pour les personnes chaussées, une variante consiste à mesurer ou estimer l'inclinaison de la chaussure (angle entre la surface plantaire du pied dans la chaussure et la semelle extérieure) et à la saisir comme offset, prise en compte lors du calcul de la flexion plantaire par rapport au plan horizontal.

### Modèle du haut du corps

Comme indiqué plus haut, Vicon a publié un modèle du haut du corps dans le PiG. Il n'a jamais été validé correctement et sort du cadre de cette documentation.
