---
title: "CGM 2.6"
#date: 2018-12-29T11:02:05+06:00
weight: 8
draft: false
---

{{< notice "info" >}}
**En bref** – S'appuie sur le [CGM2.5]({{< relref "/CGM/CGM2.5" >}}). Ajoute une calibration fonctionnelle de l'axe du genou à partir d'un essai dynamique dédié – une méthode qui peut aussi s'appliquer aux autres versions.
{{< /notice >}}

### Proposition

Le CGM 2.6 intègre une calibration fonctionnelle du genou, fondée sur un essai de calibration fonctionnelle dynamique réalisé après la calibration statique et avant le fitting du modèle sur les essais de marche. Le logiciel fonctionne sur tout essai .c3d comportant une amplitude de mouvement du genou suffisante pour la calibration, mais les recommandations cliniques portent sur une flexion du genou sans appui, réalisée avec ou sans l'aide de l'analyste.

### Contexte

La difficulté de définir le plan frontal de la cuisse a été discutée pour la première fois par [Ramakrishnan et al. 1991](https://doi.org/10.1016/0021-9290%2891%2990175-M) et reste depuis un défi pour les analystes cliniques de la marche. Bien que les preuves soient moins solides, on suppose en général que les modèles fondés sur la technique CAST ([Cappozzo et al. 1995](https://doi.org/10.1016/0268-0033%2895%2991394-T)) sont plus robustes à cette erreur que le CGM. L'autorisation d'un marqueur de calibration sur l'épicondyle médial, introduite dans le CGM1.1, devrait donc aligner le CGM sur les autres modèles. Vu l'importance de la rotation de hanche dans de nombreuses analyses cliniques, cela ne suffira probablement pas.

Dans le CGM, le plan frontal du fémur est défini comme celui qui contient les épicondyles médial et latéral, mais il est bien établi que l'axe transépicondylien est aligné sur l'axe fonctionnel de flexion du genou, à la précision près atteignable par l'analyse de la marche à marqueurs : la calibration fonctionnelle semble donc offrir une solution. Plusieurs approches ont été proposées ([Baker et al. 1999](https://doi.org/10.1016/S0167-9457%2899%2900027-5) ; [Schwartz & Rozumalski, 2005](https://doi.org/10.1016/j.jbiomech.2004.03.009) ; [Ehrig et al, 2007](https://doi.org/10.1016/j.jbiomech.2006.10.026)). Jusqu'à récemment, elles n'avaient été validées que par des mesures essentiellement techniques, sans référence à un gold standard.

{{< fig src="CGM26Knees.png" caption="Analyse de différentes méthodes de calibration du genou ([Sauret et al. 2016](https://doi.org/10.1016/j.gaitpost.2016.09.008))" >}}

Trois études très récentes ([Passmore & Sangeux, 2016](https://doi.org/10.1016/j.gaitpost.2016.02.006) ; [Sangeux et al. 2016](https://doi.org/10.1016/j.jbiomech.2016.10.049) et [Sauret et al. 2016](https://doi.org/10.1016/j.gaitpost.2016.09.008)) ont toutefois comparé ces techniques à des données anatomiques de référence. Toutes ont confirmé l'efficacité de la calibration fonctionnelle, et que la méthode la plus simple (minimiser l'écart-type du *cross-talk* dans le plan frontal, [Baker et al. 1999](https://doi.org/10.1016/S0167-9457%2899%2900027-5)) était au moins aussi efficace que les méthodes plus récentes.
