---
title: "CGM 2.1"
#date: 2018-12-29T11:02:05+06:00
weight: 3
draft: false
---

{{< notice "info" >}}
**En bref** – S'appuie sur le [CGM1.1]({{< relref "/CGM/CGM1.1" >}}). Le centre articulaire de la hanche est estimé à partir de la longueur du membre inférieur, avec la régression de Hara et al. (2016).
{{< /notice >}}

### Proposition

Le **CGM 2.1** est une version du CGM qui utilise les équations de régression de [Hara et al. 2016](https://doi.org/10.1038/srep37707) pour estimer la position du centre articulaire de la hanche à partir d'une longueur de membre inférieur calculée avec la position des marqueurs mesurée pendant l'essai de calibration statique.

Une étude de validation de [Leboeuf et al. 2019](https://doi.org/10.1016/j.jbiomech.2019.02.010) quantifie les différences que cela entraîne sur les sorties cinématiques et cinétiques, par rapport au CGM 1 et à la position du centre articulaire de la hanche déterminée par échographie, en réanalysant les données utilisées à l'origine dans les études de [Sangeux et al. 2011](https://doi.org/10.1016/j.gaitpost.2011.05.019) et [Peters et al. 2012](https://doi.org/10.1016/j.gaitpost.2012.03.011).

### Contexte

[Leardini et al. 1999](https://doi.org/10.1016/S0021-9290%2898%2900148-1) ont été les premiers à suggérer que les équations originales d'estimation du centre articulaire de la hanche proposées par [Davis et al. 1991](https://doi.org/10.1016/0167-9457%2891%2990046-Z) placent la hanche au mauvais endroit. Cela a été confirmé par [Hicks and Richards 2005](https://doi.org/10.1016/j.gaitpost.2004.08.004).
Les deux articles présentaient des données suggérant que la calibration fonctionnelle était une meilleure méthode pour estimer la position du centre articulaire de la hanche.

En 2007, cependant, [Harrington et al.](https://doi.org/10.1016/j.jbiomech.2006.02.003) ont proposé un autre jeu d'équations prédictives, fondé sur un grand nombre d'IRM. Des travaux ultérieurs ont montré qu'elles sont presque aussi performantes que la calibration fonctionnelle chez l'adulte sain ([Sangeux et al. 2011](https://doi.org/10.1016/j.gaitpost.2011.05.019) ; [Sangeux et al. 2014](https://doi.org/10.1016/j.gaitpost.2014.01.024)) et meilleures chez l'enfant paralysé cérébral ([Peters et al. 2012](https://doi.org/10.1016/j.gaitpost.2012.03.011)). Il semble donc que le problème d'origine venait des équations utilisées, et non du principe même des équations prédictives.

{{< fig src="Sangeux2014.png" caption="Exactitude de la localisation du centre articulaire de la hanche : équations prédictives (vert) et quatre méthodes de calibration fonctionnelle ([Sangeux et al. 2014](https://doi.org/10.1016/j.gaitpost.2014.01.024))" >}}

Les équations de Harrington reposent sur la largeur du bassin (distance entre les deux EIAS) et sa profondeur (distance entre le milieu des EIAS et celui des EIPS), deux mesures parfois difficiles, en particulier chez les personnes corpulentes. Une étude récente ([Hara et al. 2016](https://doi.org/10.1038/srep37707)) a montré qu'on peut prédire la position de la hanche avec une exactitude similaire à partir de la seule longueur du membre inférieur. Cela présente des avantages considérables. D'abord, la longueur du membre inférieur est une mesure assez facile, et moins sensible aux erreurs d'estimation de la position des repères du bassin. L'approche permet aussi d'estimer les dimensions du bassin indépendamment du placement des marqueurs, ce qui fournit une information précieuse pour le fitting cinématique. Elle devrait aussi permettre une mise à l'échelle du segment bassin cohérente avec la géométrie osseuse des modèles musculo-squelettiques plus avancés.

L'inexactitude des équations originales de position de la hanche du CGM préoccupe depuis longtemps. Un article de [Stagni et al. 2000](https://doi.org/10.1016/S0021-9290%2800%2900093-2) prédisait que les erreurs suffisent à modifier nettement la cinétique de la hanche en particulier, mais des études préliminaires sur le CGM suggèrent que ni la cinétique ni la cinématique ne sont très sensibles à la méthode de calcul du centre articulaire de la hanche. Une analyse de sensibilité plus rigoureuse est nécessaire, mais si cela se confirme, on pourra probablement considérer que les sorties d'une version du CGM utilisant les équations de Hara sont compatibles avec la version antérieure pour la plupart des usages cliniques (et la validation devrait permettre d'apprécier les différences détaillées attendues).

### Jeu de marqueurs

{{< fig src="CGM21and22_markerset.png" alt="CGM2.1 marker set" caption="Jeu de marqueurs du CGM2.1." >}}

{{< cgm-markers kad="true" >}}

### Paramètres anthropométriques

{{< cgm-anthropometrics >}}
